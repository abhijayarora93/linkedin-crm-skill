# LinkedIn CRM Skill for Claude Code

A Claude Code skill that turns your LinkedIn data export into a personal CRM engine.

Give it a goal. Get back the top 5 people to message — ranked, verified, with a personalized DM drafted for each one.

## What It Does

- Parses your full LinkedIn connections, message history, and invitations export
- Scores every connection across 5 dimensions: **Relevance, Seniority, Warmth, Activity, Recency**
- Detects bridge contacts — people inside your target company who can intro you to the right person
- Drafts personalized messages based on role type (marketing vs. founder vs. engineer vs. investor) and relationship warmth
- Verifies contacts are still at their listed company before you send anything

## Setup

### 1. Get your LinkedIn data export

LinkedIn → Settings & Privacy → Data Privacy → Get a copy of your data

Select: Connections, Messages, Invitations. Download arrives within 24 hours.

### 2. Install Claude Code

```bash
npm install -g @anthropic-ai/claude-code
```

### 3. Add the skill

Copy `linkedin-outreach.md` to your Claude skills folder:

```bash
cp linkedin-outreach.md ~/.claude/skills/linkedin-outreach.md
```

Register it in `~/.claude/settings.json`:

```json
{
  "skills": {
    "linkedin-outreach": {
      "description": "Personal CRM engine on your LinkedIn data dump.",
      "path": "~/.claude/skills/linkedin-outreach.md",
      "user_invocable": true
    }
  }
}
```

### 4. Configure your profile

Open `linkedin-outreach.md` and set these variables at the top of Step 1 and Step 6:

```python
DUMP_PATH = Path("~/path/to/your/linkedin-dump/").expanduser()
MY_FIRST_NAME = "YourFirstName"
MY_LINKEDIN_USERNAME = "yourhandle"

MY_CONTENT_TYPE = "AI/career content"
MY_AUDIENCE_SIZE = "500K+"
MY_MONTHLY_VIEWS = "50M+"
MY_PAST_BRANDS = ["Brand A", "Brand B"]
MY_SHOW_NAME = "Your Show Name"
```

### 5. Run it

```
/linkedin-outreach job referral at Stripe product team
/linkedin-outreach brand deal with an AI dev tools company
/linkedin-outreach warm intro to a Partner at a16z
/linkedin-outreach podcast guest who is a Series B+ founder in fintech
```

## How Scoring Works

| Dimension | Max Points | What It Measures |
|-----------|-----------|-----------------|
| Relevance | 30 | Title + company keyword match against your goal |
| Seniority | 20 | Decision-making power (CEO=20, VP=15, Director=10, Manager=5) |
| Warmth | 25 | Two-way reply=25, never contacted=15, sent+ignored=5 |
| Activity | 15 | Replied to you (+10), sent you invite (+8), recent connection (+5) |
| Recency | 10 | How recently you connected |

## What "2nd Degree Bridges" Means

LinkedIn's export doesn't include 2nd degree connections. This skill infers them by:

1. **Company clustering** — everyone at your target company in your 1st degree network
2. **Super connectors** — high-BD/partner/investor contacts who span many industries
3. **Former employees** — people whose title includes "ex-[Company]" or "formerly [Company]"

## Key Insight: Your Data Has More Signal Than You Think

- `messages.csv` tells you who has actually replied to you (warm) vs. who ghosted you (cold)
- `Invitations.csv` tells you who found YOU organically — they're actively browsing LinkedIn right now
- Connection dates tell you who you met recently vs. years ago

Most people treat their LinkedIn connections as a flat list. This turns it into a scored, ranked, signal-rich database.

## License

MIT
