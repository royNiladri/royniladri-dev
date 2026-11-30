---
subtitle: 'Batch imports were slow. The fix was to group audit writes without leaving history noticeably behind.'
metrics:
  - value: '50%+'
    label: 'faster responses'
  - value: 'A/B'
    label: 'metrics used in tuning'
flowLoop:
  before:
    - title: 'Record change'
      detail: 'A change comes from an import, an update or a bulk update.'
  branches:
    - label: 'Jobs, such as imports and bulk updates'
      steps:
        - title: 'Collect'
          detail: 'Changes are held in memory for a short time. No queue is involved.'
        - title: 'Flush'
          detail: 'A batch is written when it reaches a size limit or a time limit, whichever comes first. The write is synchronous, as part of the import.'
        - title: 'Commit or cancel'
          detail: 'The record update commits only if the audit write succeeds. If the write fails, the update is cancelled.'
    - label: 'Edits in the UI'
      steps:
        - title: 'Edit'
          detail: 'A user changes a record on screen.'
        - title: 'No visible wait'
          detail: 'To the user, the history update appears instant.'
  after:
    title: 'Audit history in Elasticsearch'
    detail: 'The history can be searched. For jobs, it follows after a brief delay.'
  outcome:
    title: 'Age through storage tiers'
    detail: 'Time-based rollover with hot, warm and cold storage.'
flowCaption: 'How a change reaches the audit history (simplified)'
---

## Context

An audit trail records the history of changes to data. In our product, batch
imports were slow. Edits made one at a time in the UI did not feel slow, so the
problem to solve was the work done by jobs.

## What I did

I built the batching optimisation for Elasticsearch and tuned it. Changes were
held in memory for a short time, without a queue. A batch was written when it
reached a size limit or a time limit, whichever came first, so a quiet period
did not leave a part-filled batch waiting for more records.

The batch write was synchronous, as part of the import. If the audit write failed,
the record update was cancelled and not committed, so that a failed write did not
leave the record and its audit trail disagreeing.

The same work also brought search and lifecycle management to the audit trail.
Storage used time-based rollover with hot, warm and cold tiers. New entries went
into the current index, and rollover periodically started a new one. Older
indices then moved to tiers meant for data that is changed or searched less often.

## Finding the balance

There were two settings to tune: how many records a batch could hold, and how
long it could wait. The aim was to make the whole batch fast without delaying the
history unreasonably or letting too much build up before a write. We tested
different combinations to find that balance, with A/B performance metrics.

The history was eventually consistent for jobs, with a brief delay that had
little effect on someone running one. In the UI, it appeared instant.

## Outcome

Operating cost fell by 30% and response times improved by more than 50%.
