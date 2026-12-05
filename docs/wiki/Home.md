# Social Selling Pipeline

> A production pipeline that reads LinkedIn so a growth team does not have to.

Manual triage cost the team one to two hours every working day: reading
posts, deciding which ones deserved a response.

This system does that reading first. A licensed data source pushes posts
into a warehouse. Three stages filter and score them with LLM calls, and
the surviving posts get drafted comments. Every draft lands in a Google
Sheet, and a human gives the final word before anything ships.

The process removes roughly 20 to 40 hours of triage a month, and the
outreach it feeds has brought the team new clients. The first version ran
the stages in n8n and exhausted memory at the required volume and cadence;
the production design moved execution into Databricks.

## Map

| If you want to | Read |
|---|---|
| Why the system exists, and what it refuses to do | [Context](Context) |
| How it works, and why it is built this way | [Architecture](Architecture) |
