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

## From n8n to Databricks

I built the first version in n8n. It received posts from a licensed
aggregation provider, ran Bronze, Silver, and Gold processing steps,
and wrote the results to Databricks tables. The workflow had to hold
the incoming batch in memory while it processed it. As post volume grew
at the cadence we needed, those runs repeatedly ran out of memory.

I moved the processing into a scheduled Python/PySpark notebook. The
provider now lands records directly in Bronze. The notebook reads
bounded batches from Delta tables, deduplicates within a fixed window,
and records progress so a rerun can pick up unfinished work. The move
changed where the data was processed, not where the team did its review:
Google Sheets remains the interface for human approval, not the place
the processing pipeline keeps its state.

```mermaid
flowchart TB
    subgraph Before["Before: n8n processing"]
        SRC1["Licensed post feed"] --> BATCH["n8n holds the batch in memory"]
        BATCH --> LAYERS["Bronze / Silver / Gold steps"]
        LAYERS --> OUT1["Databricks tables"]
        BATCH -.-> LIMIT["Runs could exhaust memory"]
    end
    subgraph After["After: scheduled Databricks processing"]
        SRC2["Licensed post feed"] --> BRZ["Bronze Delta table"]
        BRZ --> NOTE["Python/PySpark notebook processes a bounded batch"]
        NOTE --> OUT2["Silver and Gold Delta tables"]
        OUT2 --> REVIEW["Google Sheets: human review"]
    end
```

## The pipeline

| Stage | Job |
|---|---|
| Bronze | Receives every post the aggregation source pushes and lands it in the warehouse. A watermark pass removes duplicates by content id, so repeated pushes never double-count and every run starts from a stable slice of the raw data. |
| Silver | Turns raw posts into analyzable records. It normalizes the fields, enriches each post with contact and company data, and filters for the team's market, computing a relevance score from market fit and flagging existing clients and accounts already in an active sales conversation. It then runs the two LLM decisions, the quality gate and the classifier, and combines them into one flag, shouldEngage, that is the only ticket from Silver into Gold. |
| Gold | Drafts the comment in two calls. The first turns the post, its author, its category, its confidence, and its business-value score into a short strategy instruction. The second writes the comment under that strategy, so every draft follows a plan scored for that specific post. |
| Export | Delivers the drafted comments into the Google Sheet the team reviews. It batches the writes to stay inside the Sheets payload ceiling, caps each run at 2,500 rows, and carries enough context on each row (author, company, scores, category, strategy, draft) for a human to judge and edit. |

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
| Idempotent progress log | stages compute next work against a log of what is done | a crash re-run duplicating or skipping work |
| Per-row error isolation | a bad record becomes an error field on its row | one malformed post stalling a whole run |
| Token cache with expiry | tokens stored with a safety margin | every parallel task refreshing mid-run |
| Windowed deduplication | watermark per run, dedupe inside it | late arrivals double-counted or dropped |
| Fail-safe defaults | a failed LLM call drops or blanks its row: the gate defaults to unapproved, the classifier to an unclassifiable label, a draft to empty | an API outage pushing drafts through a broken state |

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
