# Architecture

One scheduled run per business day turns raw posts into reviewed,
ready-to-post comments. A licensed aggregation source pushes records
straight into the warehouse, and the medallion path walks every post from
raw arrival to a human's review.

```mermaid
flowchart LR
    SRC["Social-data<br/>aggregation API"] -->|"direct push"| BR["Bronze<br/>raw posts"]
    BR --> SI["Silver<br/>clean · enrich · gate · classify"]
    SI --> GO["Gold<br/>strategy + drafted comment"]
    GO --> EX["Export"]
    EX --> SHT["Google Sheets<br/>human review"]
    SHT -->|"approved only"| OUT["Engagement"]
    style SHT stroke:#3fb950
```

## The pipeline

| Stage | Job |
|---|---|
| Bronze | Receives every post the aggregation source pushes and lands it in the warehouse. A watermark pass removes duplicates by content id, so repeated pushes never double-count and every run starts from a stable slice of the raw data. |
| Silver | Turns raw posts into analyzable records. It normalizes the fields, enriches each post with contact and company data, and filters for the team's market, computing a relevance score from market fit and flagging existing clients and accounts already in an active sales conversation. It then runs the two LLM decisions, the quality gate and the classifier, and combines them into one flag, shouldEngage, that is the only ticket from Silver into Gold. |
| Gold | Drafts the comment in two calls. The first turns the post, its author, its category, its confidence, and its business-value score into a short strategy instruction. The second writes the comment under that strategy, so every draft follows a plan scored for that specific post. |
| Export | Delivers unexported, unapproved drafted comments into the Google Sheet the team reviews. It batches writes in 500-row chunks to stay inside the Sheets payload ceiling, caps each run at 2,500 rows, and carries enough context on each row (author, company, scores, category, strategy, draft) for a human to judge and edit. |

## The quality gate

Four OpenAI calls stand between a raw post and a reviewed draft.

The first asks a single question: is this post worth a response at all?
A rule list answers it, and posts that fail are excluded. The second
assigns each surviving post a category, a confidence, and a
business-value score from 0 to 12. A threshold then turns those scores
into the ticket to Gold: strong categories need at least 5, the
strongest needs 10.

The first two calls decide whether the team spends attention. The last
two decide what that attention reads. The third turns a post's scores
into a one-instruction strategy for the comment. The fourth writes the
comment under that strategy. The human reviews the result in the Sheet
and gives the final word.

That strategy is not generic. It quotes a phrase from the post verbatim,
maps the category to a tone, and adjusts its demands to the confidence
band.

```mermaid
flowchart TD
    P["All posts in the run"] --> G{"Quality gate<br/>worth a response?"}
    G -->|"no"| DROP["Dropped"]
    G -->|"yes"| C{"Classifier<br/>category and score"}
    C --> T{"Threshold<br/>earns attention?"}
    T -->|"no"| DROP
    T -->|"yes"| F["Strategy written"] --> D["Comment drafted"]
    D --> SHT["Google Sheet<br/>proposal"]
    SHT -->|"human approves"| OUT["Posted"]
    SHT -->|"human rejects"| DROP
```

There is no code path from a drafted comment to a posted one.

## Reliability patterns

| Pattern | Mechanism | Prevents |
|---|---|---|
| Recorded stage progress | stages select only pending work against Delta progress markers, capped at 2,500 rows per run | re-processing completed warehouse stages (the Sheets export itself is at-least-once because append runs before the marker write) |
| Per-row error isolation | a bad record becomes an error field on its row | one malformed post stalling a whole run |
| Token cache with expiry | tokens stored with a safety margin | every parallel task refreshing mid-run |
| Windowed deduplication | watermark per run, dedupe inside it | late arrivals double-counted or dropped |
| Fail-safe defaults | a failed LLM call drops or blanks its row: the gate defaults to unapproved, the classifier to an unclassifiable label, a draft to empty | an API outage pushing drafts through a broken state |

## Why execution moved off n8n

The first version of the pipeline was real, not a prototype on paper. It
ran in n8n, took posts from the aggregation source, ran the Bronze, Silver,
and Gold stages (including cleaning and classification), and wrote results
to Databricks.

At the required volume and cadence, runs repeatedly ran out of memory
because n8n held the incoming workload in memory as it moved through the
workflow. The failure was a workload problem, not a claim that n8n cannot
handle large workflows: smaller batches or sub-workflows are standard ways
to reduce memory pressure in n8n.

Instead of tuning an external orchestrator around a warehouse the pipeline
already depended on, I kept the business logic and changed where it ran:

```mermaid
flowchart LR
    subgraph V1["First version (n8n)"]
        direction LR
        S1["Aggregation<br/>source"] --> N8N["n8n<br/>in-memory stages"] --> DB1["Databricks"]
    end
    subgraph V2["Production (Databricks)"]
        direction LR
        S2["Aggregation<br/>source"] --> DB2["Delta tables<br/>bounded per-stage runs"] --> SH2["Google Sheets<br/>human review"]
    end
```

Moving execution into scheduled Python and PySpark runs on Databricks put
selection, deduplication, and progress tracking directly next to the
durable Delta tables. Each stage queries only pending work against recorded
state, caps what it pulls at 2,500 rows per stage per run, and leaves the
team's review process in Google Sheets untouched.

## Human review

Export delivers drafts into a Google Sheet, where the team reviews and
approves them. I also built dashboards: one with Databricks' own
dashboarding tool, one in Google Sheets. The team adopted the Sheet.

The reason is who reads the output. The marketing team lives in Sheets
all day; a data platform is a foreign country to them. One teammate did
make the crossing, and even she never felt fully secure there. If the
most technical person on the team hesitates at the interface, the
interface is wrong.

```mermaid
flowchart LR
    EX["Export"] --> DBD["Databricks dashboards"]
    EX --> SHT["Google Sheet"]
    T(("team")) -->|"daily work"| SHT
    style SHT stroke:#3fb950
```

Designing for the surface the team actually opens shaped the export
stage: batches stay under the Sheets API request ceiling, timestamps are
formatted the way humans read dates, and no `NaN` ever leaks into a
column a person will read.
