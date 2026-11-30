---
subtitle: 'Suggestions when a record is saved, accepted by a person or automatically, without enrichment looping on itself.'
metrics:
  - value: 'Batch'
    label: 'parallel prediction'
  - value: 'Stage'
    label: 'Informatica World 2023'
flowLoop:
  before:
    - title: 'Save'
      detail: 'A user saves a record in the business UI.'
    - title: 'Enrich'
      detail: 'The enrichment service runs on save and uses an existing hosted model service.'
    - title: 'Persist'
      detail: 'The record is saved, and the enrichment results go to a separate store. Existing BPEL flows send updated records to Elasticsearch for reindexing.'
  branches:
    - label: 'Suggestion path'
      steps:
        - title: 'Recommend'
          detail: 'Suggestions appear in a recommendation panel and related dialogs.'
        - title: 'User accepts'
          detail: 'The user reviews a suggestion and accepts it.'
    - label: 'Auto-accept path: high-confidence categorisation, if configured'
      steps:
        - title: 'Rules finish'
          detail: 'The categorisation has a high confidence score. The validation rules run to completion.'
        - title: 'Auto-accept'
          detail: 'Only high-confidence results are auto-accepted. The next save starts automatically.'
  after:
    title: 'Save again'
    detail: 'Accepting changes the data, which would rerun the enrichment rules. Another persistence BPEL flow saves it and skips them.'
  returnLabel: 'Loops back to a saved record, with enrichment skipped, so it does not run again'
  outcome:
    title: 'UI refresh'
    detail: 'After an automatic save, the screen reloads with the new data.'
flowCaption: 'How a record flows (simplified)'
---

## Context

Master Data Management exists so a large company can point at one trusted record
for each customer, product and supplier. Getting to that record is mostly
patient, unglamorous work: matching, merging, reviewing, approving.

We added AI enrichment to that work. When a record is saved, the product can
suggest enrichments, including a category, inside the business UI that people
already use.

## What I did

In the business UI, I worked on the recommendation panel, its dialogs, the UI
refresh and related parts of the experience. Behind it were the enrichment
service, the BPEL workflows and the Elasticsearch part of the service. For the
model, we used an existing hosted service. To speed up large record loads, the
backend requested predictions in parallel.

Updated records already went to Elasticsearch for reindexing as part of the
existing BPEL flows. We added a step that runs validation rules at specific points
in those flows.

Storage changed over time. Enrichment results were originally kept in
Elasticsearch and later moved to MongoDB. They didn’t need full-text search, so
there was no reason to carry the cost of search indexing for them.

## Closing the loop

Enrichment runs when a record is saved. Accepting a suggestion changes the data
and saves the record again, which would rerun the enrichment rules. That second
save goes through another persistence flow with a flag that skips them, so it
does not loop.

Categorisation came with a confidence score, and users could configure
auto-accept, which happened only when that score was high. In that case, once the
validation rules had run, the next save was triggered automatically through the
same flow, and the screen reloaded with the new data.

## Outcome

The feature was shown on stage at Informatica World 2023. Later, I rebuilt the
enrichment framework to work with multiple external systems, including internal
ChatGPT-based LLMs.
