# LinkedIn Outreach — Personal CRM Engine

**Trigger:** `/linkedin-outreach <goal>`

**Example goals:**
- `/linkedin-outreach brand deal with an AI dev tools company`
- `/linkedin-outreach podcast guest who is a Series B+ founder in fintech`
- `/linkedin-outreach warm intro to a Partner at a16z`
- `/linkedin-outreach job referral at Stripe product team`
- `/linkedin-outreach find the best bridge to reach the CMO of Salesforce`

---

## What This Skill Does

Acts as a personal CRM engine on top of your LinkedIn data export. Given a goal, it:

1. Parses your full 1st-degree connections database
2. Builds a **2nd-degree bridge map** — who in your network can open doors to people outside it
3. Scores every contact across 5 dimensions including **LinkedIn activity signals**
4. Detects relationship warmth from your full message history
5. Flags contacts already outreached (no double-dipping)
6. Surfaces the **top 5 direct contacts + top 3 bridge intros** for your goal
7. Drafts **personalized messages** for both direct outreach and intro requests
8. Verifies contacts are still at their listed company via web search before messaging

---

## Setup

Your LinkedIn data export folder should contain at minimum:
- `Connections.csv` — your 1st-degree network
- `messages.csv` — full DM history (activity + warmth signals)
- `Invitations.csv` — sent/received connection requests (activity signals)

Export your data at: **LinkedIn → Settings → Data Privacy → Get a copy of your data**

Set your dump path and your name/username at the top of Step 1.

---

## Execution Instructions

Run the full pipeline without asking for confirmation at each step. Parse everything, then present results.

---

### Step 1 — Parse All Data Sources

```python
import csv, re, io, collections, datetime
from pathlib import Path

DUMP_PATH = Path("~/path/to/your/linkedin-dump/").expanduser()  # ← set this
MY_FIRST_NAME = "YourFirstName"       # ← set this (used to detect your own messages)
MY_LINKEDIN_USERNAME = "yourhandle"   # ← set this (your LinkedIn profile URL slug)

# Helper: parse CSVs that have LinkedIn's note headers
def parse_csv(filename):
    content = (DUMP_PATH / filename).read_text(encoding="utf-8")
    lines = content.split('\n')
    # Find the real column header row by looking for known header keywords
    header_markers = ('First Name', 'CONVERSATION ID', 'From,To', 'From,', 'inviterProfileUrl')
    start = next((i for i, l in enumerate(lines)
                  if any(marker in l for marker in header_markers)), 0)
    clean = '\n'.join(lines[start:])
    return list(csv.DictReader(io.StringIO(clean)))

# ── 1A. CONNECTIONS ──────────────────────────────────────────────
connections = []
for row in parse_csv("Connections.csv"):
    first = row.get("First Name", "").strip()
    last = row.get("Last Name", "").strip()
    if not first and not last:
        continue
    connections.append({
        "name": f"{first} {last}".strip(),
        "url": row.get("URL", "").strip(),
        "email": row.get("Email Address", "").strip(),
        "company": row.get("Company", "").strip(),
        "title": row.get("Position", "").strip(),
        "connected_on": row.get("Connected On", "").strip(),
    })

# Build lookup indices
url_to_connection = {c["url"]: c for c in connections if c["url"]}
company_to_connections = collections.defaultdict(list)
for c in connections:
    if c["company"]:
        company_to_connections[c["company"].lower()].append(c)

# ── 1B. MESSAGES → Warmth + Activity Signals ─────────────────────
crm = collections.defaultdict(lambda: {
    "sent": False, "replied": False, "msg_count": 0,
    "last_content": "", "last_date": ""
})

for row in parse_csv("messages.csv"):
    sender = row.get("FROM", "")
    sender_url = row.get("SENDER PROFILE URL", "").strip()
    recipient_urls = row.get("RECIPIENT PROFILE URLS", "")
    content = re.sub(r'<[^>]+>', '', row.get("CONTENT", ""))[:200]
    date = row.get("DATE", "")

    is_me = MY_FIRST_NAME in sender or MY_LINKEDIN_USERNAME in sender_url

    if is_me:
        for url in recipient_urls.split("|"):
            url = url.strip()
            if url and MY_LINKEDIN_USERNAME not in url:
                crm[url]["sent"] = True
                crm[url]["msg_count"] += 1
                crm[url]["last_content"] = content
                crm[url]["last_date"] = date
    elif sender_url and MY_LINKEDIN_USERNAME not in sender_url and sender.strip():
        crm[sender_url]["replied"] = True  # ← confirmed active LinkedIn user

# ── 1C. INVITATIONS → Pending outreach + Activity signals ────────
invited_urls = set()          # You sent invite — they're not yet connected
incoming_urls = set()         # They sent YOU invite — confirmed active on LinkedIn

for row in parse_csv("Invitations.csv"):
    direction = row.get("Direction", "")
    inviter_url = row.get("inviterProfileUrl", "").strip()
    invitee_url = row.get("inviteeProfileUrl", "").strip()
    
    if direction == "OUTGOING" and invitee_url:
        invited_urls.add(invitee_url)
    elif direction == "INCOMING" and inviter_url:
        incoming_urls.add(inviter_url)  # found you organically = active user

print(f"✓ {len(connections)} connections | {len(crm)} with message history | {len(incoming_urls)} confirmed active via incoming invites")
```

---

### Step 2 — Build the 2nd Degree Bridge Map

LinkedIn's export doesn't include 2nd degree connections directly. We reconstruct them through four inference methods:

**Method A — Company Clustering (strongest signal)**
For any target company, every 1st degree connection who works there is a potential bridge. The more connections at a company, the warmer the path.

**Method B — Super Connectors**
Some people in your network have extremely high bridge value — they're well-connected across many companies/industries. Signals: high reply rate from others, connected across diverse companies, appear in many conversation threads.

**Method C — Former Employees**
If you want to reach someone at Company X and can't find a current employee, former employees (people whose title says "ex-X" or "formerly X") are the next best bridge — they maintain alumni relationships.

**Method D — Web Search Enrichment** *(optional, run for top candidates)*
Search "[Name] [Company] LinkedIn posts" to check if they've been publicly active recently.

```python
def find_bridge_contacts(target_description, goal_keywords, connections, company_to_connections):
    """
    Given a target (company name, person type, or industry),
    find the best bridge nodes in the 1st degree network.
    Returns: list of (bridge_contact, bridge_strength, target_company)
    """
    bridges = []
    
    for company, members in company_to_connections.items():
        relevance = sum(1 for kw in goal_keywords 
                       if kw in company or any(kw in m["title"].lower() for m in members))
        
        if relevance > 0 and len(members) >= 1:
            for contact in members:
                bridge_strength = (
                    seniority_score(contact["title"]) +
                    (30 if crm[contact["url"]].get("replied") else
                     15 if not crm[contact["url"]].get("sent") else 5) +
                    (10 if contact["url"] in incoming_urls else 0) +
                    len(members) * 2
                )
                bridges.append({
                    "contact": contact,
                    "target_company": company.title(),
                    "team_size_in_network": len(members),
                    "bridge_strength": bridge_strength,
                    "bridge_type": "current employee"
                })
    
    return sorted(bridges, key=lambda x: x["bridge_strength"], reverse=True)[:10]

def find_super_connectors(connections, crm, incoming_urls, goal_keywords):
    """
    Find people in your network who have the highest 'connector' value —
    people who can open many doors, not just one specific door.
    """
    scored = []
    for c in connections:
        url = c["url"]
        reply_signal = 20 if crm[url].get("replied") else 0
        incoming_signal = 15 if url in incoming_urls else 0
        seniority = seniority_score(c["title"])
        connector_titles = ["venture", "investor", "partner", "advisor", "board", 
                           "consultant", "chief of staff", "bd", "business development",
                           "partnerships", "ecosystem", "community", "network"]
        connector_bonus = 20 if any(t in c["title"].lower() for t in connector_titles) else 0
        total = reply_signal + incoming_signal + seniority + connector_bonus
        if total > 30:
            scored.append({**c, "connector_score": total})
    
    return sorted(scored, key=lambda x: x["connector_score"], reverse=True)[:5]
```

---

### Step 3 — Activity Scoring

Every contact gets scored across 5 dimensions. Max total: 100 pts.

**Dimension 1 — Relevance (0–30 pts)**
Keyword match between goal and their company + title.
- Exact keyword in title: +15 pts each (max 30)
- Keyword in company name: +8 pts each (max 16)
- Adjacent/synonym match: +4 pts

**Dimension 2 — Seniority (0–20 pts)**
Decision-making power matters.
- C-suite / Founder / Partner / President: 20 pts
- VP / SVP / EVP / Managing Director: 15 pts
- Director / Head of: 10 pts
- Manager / Lead / Senior: 5 pts
- Other: 0 pts

**Dimension 3 — Relationship Warmth (0–25 pts)**
Based on your actual message history.
- 🟢 Two-way conversation (they replied): **25 pts** — highest priority, easiest conversion
- ⚪ Never contacted: **15 pts** — clean slate, ready for outreach
- 🟡 You messaged, no reply: **5 pts** — follow-up territory, lower priority
- 🔴 Pending invite (not yet connected): **0 pts** — skip for now

**Dimension 4 — LinkedIn Activity (0–15 pts)**
Signals that they are actively using LinkedIn right now.
- They've replied to your messages: **+10 pts** (confirmed active user)
- They sent YOU a connection request (found you organically): **+8 pts** (active browser)
- Connected in last 30 days: **+5 pts** (top of mind)
- Connected in last 90 days: **+3 pts**
- Email available in export: **+2 pts** (multi-channel option)

*(Note: for top candidates, use optional web search in Step 5 to check for recent posts)*

**Dimension 5 — Recency (0–10 pts)**
How fresh is this connection?
- Last 30 days: 10 pts
- Last 6 months: 7 pts
- Last 2 years: 4 pts
- Older: 1 pt

```python
SYNONYMS = {
    "brand deal": ["marketing","partnerships","influencer","sponsorship","growth","devrel","developer relations","comms","pr"],
    "podcast": ["communications","media","content","executive","pr","c-suite","vp","svp","chief"],
    "investor": ["vc","venture","fund","partner","portfolio","angel","seed","series","capital"],
    "job": ["talent","recruiting","hiring","people","hr","engineering","product","team"],
    "founder": ["ceo","co-founder","cofounder","entrepreneur","started","built"],
    "ai": ["artificial intelligence","machine learning","llm","generative","gpt","agents","ml","deep learning"],
    "devtools": ["developer","engineering","api","platform","sdk","infrastructure","cloud","dev"],
    "fintech": ["finance","banking","payments","financial","money","lending","wealth","insurtech"],
    "saas": ["software","platform","b2b","enterprise","product"],
    "healthcare": ["health","medical","clinical","biotech","pharma","hospital"],
}

def get_synonyms(kw):
    for key, vals in SYNONYMS.items():
        if kw == key or kw in vals:
            return vals + [key]
    return [kw]

def extract_keywords(goal):
    stop = {"a","an","the","at","in","for","with","who","is","are","from","to","of","and","or","that","their","my","i","want","need","looking","find","get","reach","best","good"}
    words = [w.lower() for w in re.findall(r'\w+', goal) if w.lower() not in stop and len(w) > 2]
    expanded = []
    for w in words:
        expanded.append(w)
        expanded.extend(get_synonyms(w))
    return list(set(expanded))

def seniority_score(title):
    t = title.lower()
    if any(x in t for x in ["ceo","cto","cmo","cpo","cfo","president","co-founder","cofounder","founder","chief","general partner","managing partner","managing director"]):
        return 20
    if any(x in t for x in ["vp ","svp","evp","vice president","partner"]):
        return 15
    if any(x in t for x in ["director","head of"]):
        return 10
    if any(x in t for x in ["manager","lead","senior","sr."]):
        return 5
    return 0

def activity_score(contact, crm, incoming_urls):
    url = contact["url"]
    score = 0
    if crm[url].get("replied"):
        score += 10
    if url in incoming_urls:
        score += 8
    try:
        months = {"Jan":1,"Feb":2,"Mar":3,"Apr":4,"May":5,"Jun":6,"Jul":7,"Aug":8,"Sep":9,"Oct":10,"Nov":11,"Dec":12}
        parts = contact["connected_on"].split(" ")
        m, y = months[parts[0]], int(parts[1])
        delta = (datetime.date.today() - datetime.date(y, m, 1)).days
        if delta <= 30: score += 5
        elif delta <= 90: score += 3
    except: pass
    if contact["email"]: score += 2
    return min(score, 15)

def relevance_score(contact, goal_keywords):
    score = 0
    title_lower = contact["title"].lower()
    company_lower = contact["company"].lower()
    for kw in set(goal_keywords):
        if kw in title_lower: score += 15
        elif kw in company_lower: score += 8
    return min(score, 30)

def warmth_score(contact, crm, invited_urls):
    url = contact["url"]
    if url in invited_urls: return 0
    c = crm.get(url, {})
    if c.get("replied"): return 25
    if c.get("sent"): return 5
    return 15

def recency_score(connected_on_str):
    try:
        months = {"Jan":1,"Feb":2,"Mar":3,"Apr":4,"May":5,"Jun":6,"Jul":7,"Aug":8,"Sep":9,"Oct":10,"Nov":11,"Dec":12}
        parts = connected_on_str.split(" ")
        m, y = months[parts[0]], int(parts[1])
        delta = (datetime.date.today() - datetime.date(y, m, 1)).days
        if delta <= 30: return 10
        if delta <= 180: return 7
        if delta <= 730: return 4
        return 1
    except: return 2
```

---

### Step 4 — Run Full Scoring Pipeline

```python
goal = USER_GOAL  # injected from skill trigger
goal_keywords = extract_keywords(goal)

scored = []
for c in connections:
    if not c["company"] and not c["title"]: continue
    url = c["url"]
    if url in invited_urls: continue
    
    r = relevance_score(c, goal_keywords)
    s = seniority_score(c["title"])
    w = warmth_score(c, crm, invited_urls)
    a = activity_score(c, crm, incoming_urls)
    rec = recency_score(c["connected_on"])
    total = r + s + w + a + rec

    warmth_label = ("🟢 Two-way" if crm[url].get("replied") else
                    "🟡 Sent, no reply" if crm[url].get("sent") else "⚪ Never contacted")
    activity_label = ("🔥 Active" if crm[url].get("replied") or url in incoming_urls else
                      "📅 Recent connection" if rec >= 7 else "💤 Unknown activity")

    scored.append({
        **c, "total": total, "warmth": warmth_label, "activity": activity_label,
        "scores": {"relevance": r, "seniority": s, "warmth": w, "activity": a, "recency": rec}
    })

top5_direct = sorted(scored, key=lambda x: x["total"], reverse=True)[:5]

bridges = find_bridge_contacts(goal, goal_keywords, connections, company_to_connections)
top3_bridges = bridges[:3]

super_connectors = find_super_connectors(connections, crm, incoming_urls, goal_keywords)
```

---

### Step 5 — Web Search Verification (REQUIRED for top 3, optional for rest)

The LinkedIn data dump is a **snapshot in time** — company/title may be stale if the person has changed jobs since export. Always verify the top 3 direct contacts are still at the listed company before drafting messages.

```
Search query: "[Full Name] [Company] LinkedIn"
Check for:
  1. STILL AT COMPANY? If results show a new employer → mark as stale, skip or update
  2. Recent posts/articles → "Posted about [topic]" → 🔥 Very active
  3. Newsletter/content → 📰 Active publisher
  4. No recent activity found → 💤 Unclear
```

For any contact where the company no longer matches → remove from top 5, promote next-ranked contact, and note: "⚠️ [Name] appears to have left [Company] — skipped."

---

### Step 6 — Draft Personalized Messages

**Message architecture (LinkedIn DM — max 300 chars when not connected):**
```
Line 1: Specific hook (their company/product/recent news — never generic)
Line 2: What you bring (one-line, relevant to them)
Line 3: Single clear ask (one thing only)
Line 4: Easy out
```

**Tone rules — non-negotiable:**
- "Hey [First Name]" — never "Dear" or "Hi there"
- Lead with THEM, not you
- One ask only — never two asks in one message
- No "I hope this finds you well" or similar filler
- Max 4 lines, each line is one sentence

```python
import re as _re

# ── Configuration — customize these for your profile ──────────────
MY_CONTENT_TYPE = "AI/career content"          # e.g. "developer tutorials", "finance content"
MY_AUDIENCE_SIZE = "500K+"                     # your total follower count
MY_MONTHLY_VIEWS = "50M+"                      # your monthly views/impressions
MY_PAST_BRANDS = ["Brand A", "Brand B"]        # brands you've previously partnered with
MY_SHOW_NAME = "Your Show Name"                # podcast/show name if applicable

def _word_match(title_lower, terms):
    for term in terms:
        pattern = r'(?<![a-z])' + _re.escape(term) + r'(?![a-z])'
        if _re.search(pattern, title_lower):
            return True
    return False

MARKETING_ROLES = ["marketing", "partnerships", "influencer", "sponsorship", "growth",
                   "devrel", "developer relations", "comms", "communications",
                   "public relations", "pr", "brand", "demand gen", "social media",
                   "community", "creator", "content marketing", "marcom"]
FOUNDER_EXEC_ROLES = ["ceo", "cto", "cmo", "cpo", "cfo", "founder", "co-founder",
                      "cofounder", "chief", "president", "general manager"]
TECHNICAL_ROLES = ["engineer", "developer", "architect", "data scientist",
                   "research scientist", "infrastructure", "sre", "devops", "asic",
                   "hardware", "machine learning", "scientist"]
INVESTOR_ROLES = ["venture capital", "venture partner", "general partner", "managing partner",
                  "investor", "fund", "angel investor", "principal", "limited partner"]

def classify_role(title):
    t = title.lower()
    if _word_match(t, MARKETING_ROLES): return "marketing"
    if _word_match(t, INVESTOR_ROLES): return "investor"
    if _word_match(t, FOUNDER_EXEC_ROLES): return "founder_exec"
    if _word_match(t, TECHNICAL_ROLES): return "technical"
    return "other"

def detect_goal_type(goal):
    g = goal.lower()
    if any(w in g for w in ["brand deal", "sponsor", "partnership", "collab", "campaign"]): return "brand_deal"
    if any(w in g for w in ["podcast", "interview", "guest"]): return "podcast"
    if any(w in g for w in ["intro", "connect me", "introduction", "bridge"]): return "intro_request"
    if any(w in g for w in ["job", "referral", "role", "hiring", "opportunity"]): return "job_referral"
    return "brand_deal"

def draft_message(contact, crm, incoming_urls, goal, goal_type, web_activity=None):
    url = contact["url"]
    first = contact["name"].split()[0]
    company = contact["company"]
    title = contact["title"]
    role_type = classify_role(title)
    past_brands = ", ".join(MY_PAST_BRANDS[:2])

    c = crm.get(url, {})
    warmth = ("two_way" if c.get("replied") else
              "sent_no_reply" if c.get("sent") else "cold")

    # ── Warmth-first paths ───────────────────────────────────────
    if warmth == "two_way":
        if goal_type == "brand_deal":
            return (f"Hey {first}, following up on our last exchange — hope things at {company} are going well. "
                    f"I've been building out creator partnerships and think there could be a great fit. "
                    f"Open to a quick call to explore?")
        elif goal_type == "podcast":
            return (f"Hey {first}, following up on our last exchange! "
                    f"I'm booking guests for {MY_SHOW_NAME} ({MY_AUDIENCE_SIZE} followers). "
                    f"Would love to have you on for 30 mins. Worth connecting?")
        else:
            return (f"Hey {first}, following up on our last exchange — hope things at {company} are going well. "
                    f"Would love to reconnect and explore how we might collaborate. Open to a quick chat?")

    if warmth == "sent_no_reply":
        return (f"Hey {first}, circling back on my earlier message — still think there's a great fit here. "
                f"Happy to share more context if that helps. Open to a quick call?")

    # ── Cold outreach paths ──────────────────────────────────────
    activity_hook = f"Saw your recent post — really resonated. " if (web_activity and "post" in web_activity.lower()) else ""

    if role_type == "technical" and goal_type in ("brand_deal", "podcast"):
        return (f"Hey {first}, {activity_hook}been following the work coming out of {company} — impressive stuff. "
                f"I create {MY_CONTENT_TYPE} for {MY_AUDIENCE_SIZE} professionals. "
                f"Any chance you could point me to someone on your partnerships or comms team? "
                f"Happy to share more context!")

    if goal_type == "brand_deal":
        if role_type == "marketing":
            return (f"Hey {first}, {activity_hook}love what {company} is building. "
                    f"I create {MY_CONTENT_TYPE} for {MY_AUDIENCE_SIZE} professionals — "
                    f"previously partnered with {past_brands}. "
                    f"Would love to explore a fit with {company}. Open to a quick call?")
        elif role_type == "founder_exec":
            return (f"Hey {first}, {activity_hook}love what you're building at {company}. "
                    f"I create {MY_CONTENT_TYPE} for {MY_AUDIENCE_SIZE} professionals ({MY_MONTHLY_VIEWS} views/mo). "
                    f"Think our audiences overlap — would love to explore a creator partnership. Open to a quick call?")
        elif role_type == "investor":
            return (f"Hey {first}, {activity_hook}big fan of your portfolio. "
                    f"I cover {MY_CONTENT_TYPE} for {MY_AUDIENCE_SIZE} professionals — "
                    f"would love to explore partnerships with companies you've backed. "
                    f"Happy to share a one-pager if useful!")
        else:
            return (f"Hey {first}, {activity_hook}love what {company} is doing. "
                    f"I create {MY_CONTENT_TYPE} for {MY_AUDIENCE_SIZE} professionals — previously worked with {past_brands}. "
                    f"Would love to explore how we could collaborate. Worth a quick chat?")

    elif goal_type == "podcast":
        return (f"Hey {first}, {activity_hook}I run {MY_SHOW_NAME} — interviews with founders "
                f"and executives ({MY_AUDIENCE_SIZE} followers, {MY_MONTHLY_VIEWS} views/mo). "
                f"Would love to have you on for 30 mins — happy to share questions upfront. Worth connecting?")

    elif goal_type == "intro_request":
        return (f"Hey {first}, {activity_hook}hope you're well! "
                f"I'm trying to connect with someone at {company} about a creator partnership. "
                f"Given your background there, thought you might know the right person. "
                f"No pressure — happy to share more context if helpful!")

    elif goal_type == "job_referral":
        return (f"Hey {first}, {activity_hook}I'm exploring opportunities at {company} "
                f"and noticed you're on the team. "
                f"Would love 15 mins to hear about your experience there. Open to a quick chat?")

    else:
        return (f"Hey {first}, {activity_hook}love what {company} is doing. "
                f"I create {MY_CONTENT_TYPE} for {MY_AUDIENCE_SIZE} professionals — "
                f"would love to explore how we might collaborate. Open to a quick chat?")

# ── Generate messages for all top contacts ──────────────────────
goal_type = detect_goal_type(goal)

for c in top5_direct:
    c["role_type"] = classify_role(c["title"])
    c["draft_msg"] = draft_message(c, crm, incoming_urls, goal, goal_type,
                                   web_activity=c.get("web_activity"))

for b in top3_bridges:
    contact = b["contact"]
    contact["role_type"] = classify_role(contact["title"])
    contact["draft_msg"] = draft_message(contact, crm, incoming_urls, goal,
                                         "intro_request",
                                         web_activity=contact.get("web_activity"))
```

---

### Step 7 — Present Results

Output in this exact format:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
GOAL: [goal]
STRATEGY: [1 sentence on the optimal sequencing]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

── PART 1: DIRECT OUTREACH (Top 5) ──

#1 — [Full Name]
🏢 [Title] at [Company]
🔗 [LinkedIn URL]
📬 [warmth label]  •  [activity label]
📊 Score: [X]/100 → Relevance [X] | Seniority [X] | Warmth [X] | Activity [X] | Recency [X]
📧 Email: [if available]

Draft Message:
──────────────
[personalized DM]
──────────────

[repeat for #2-5]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

── PART 2: 2ND DEGREE BRIDGES (Top 3) ──

Bridge #1 → [Bridge Contact Name]
🏢 [Title] at [Company] · [X] connections at this company in your network
🔗 [LinkedIn URL]
📬 [warmth label]  •  [activity label]
💡 Why they're a bridge: [one sentence]

Intro Request Message:
──────────────
[personalized intro ask]
──────────────

[repeat for Bridges #2-3]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

── PART 3: SUPER CONNECTORS ──
• [Name] — [Title] at [Company] — connector score: [X] — [why useful in 1 line]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

── SUMMARY ──
• Already outreached to [X] relevant contacts (skip for now)
• [X] potential contacts in relevant target companies across your network
• Recommended sequence: [3-step action plan]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## CRM Log (Optional)

After acting on outreach, save a log entry to `~/.claude/linkedin-crm-log.json`:

```json
{
  "2026-01-01": {
    "goal": "brand deal with AI dev tools company",
    "direct_contacts_actioned": ["Jane Smith @ Vercel", "John Doe @ Cursor"],
    "bridge_intros_requested": ["Alex Lee @ Anthropic"],
    "notes": "Jane replied same day, waiting on others"
  }
}
```

Future runs will check this log so you never double-action the same contact.

---

## Notes for Claude

- Run the full pipeline. Never stop to ask permission at intermediate steps.
- If the dump path doesn't exist, ask the user once for their path.
- If a goal is too vague ("find good contacts"), ask ONE clarifying question: "What's the specific outcome you want — intro, brand deal, podcast guest, job referral, or something else?"
- Strip all HTML tags from message content before displaying.
- If a contact has no reply to a previous message, still include them if score ≥ 60 — follow-ups often work.
- For the web search enrichment step: only search the top 5 direct + top 3 bridge contacts to keep it fast.
- Never display the user's own personal data or contact info in outputs.
- If two contacts have the same score, prefer the one with higher activity signal (🔥 over 💤).
