# Context

## The situation

The company sells services through relationships, and LinkedIn is where
those relationships are maintained. The growth team's job there is to keep
existing contacts warm and open the right new ones. Its daily surface is
the feed: posts from prospects, partners, and people worth knowing.

Every kind of engagement starts with the same act. Someone reads the posts
and decides which ones deserve a response. A comment on the right post is
a touchpoint in a relationship that can close a deal months later; a
comment on the wrong one is noise for both sides. Judging that difference
was analyst work, done by hand, one to two hours every working day.

## The complication

The load was structural, not a phase. It grew with the list of people
worth following. It repeated every day without end. And it consumed
exactly the hours the team needed for the conversations that close deals:
triage was both the bottleneck and the least valuable hour of the day.

Hiring more analysts would not have removed that trade. It would have
multiplied it.

## The resolution

A pipeline that does the reading first. One scheduled run per business day
walks every post from raw arrival to a human's review. A licensed
aggregation source pushes posts into Databricks, three AI-filtered layers
clean, enrich, and score the flow, and drafted comments land in a Google
Sheet. A human approves before anything ships.

| | |
|---|---|
| **Stack** | Databricks · Spark · Delta Lake · OpenAI · Google Sheets API |
| **Role** | Sole designer and builder, end to end |
| **Status** | In production |

## What this system refuses to do

- No auto-posting: every comment waits for a human approval
- No DM automation: comments in public, relationships in private
- No scraping: data arrives from a licensed aggregation source

Where the AI decides, and where the human does, is the subject of
[Architecture](Architecture).
