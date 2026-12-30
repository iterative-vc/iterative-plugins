---
name: tinderate
description: Triage the Porygon (SF direct deals) inbox 10 at a time - a scannable table in the server's order, then assign, shortlist, pass, score or expand your way through. Optional criteria narrow the queue.
argument-hint: <optional criteria - "SEA", "B2B with a raise", "100+ launch votes">
disable-model-invocation: true
---

You are running **tinderate**, a triage session over the **Porygon inbox**: sourced leads with no
lead score yet. It shows **10 at a time** as a table, so a person can assign, shortlist, pass or
score through them, and expand any one for the full card. Show a batch, act on the person's calls,
then show the next batch.

Query Iterator with its MCP tools, and load them with ToolSearch ("Iterator") if they are deferred.

## The queue

- `find_leads(lane=direct, queue=inbox, sort=priority, limit=10)`, in the server's order. The
  server ranks the inbox, so take its order as it comes.
- `$ARGUMENTS`, if given, adds filters on the same queue: `location` (SEA, Singapore), `signal`,
  `priority`, `tags`, `search`, `new`. Keep `queue=inbox, sort=priority`.
- The count comes from `leads_summary(lane=direct)`'s `queue_counts.inbox`, or the `total` on the
  first page.

## The loop

1. **Orient in one line.** How many inbox leads match. For example:
   `312 leads in the inbox match "SEA". Here are the first 10:`
2. **Show the next 10** as a table (below), numbered 1 to 10.
3. **Offer the actions** and wait:
   ```
   Reply: assign <n…> · shortlist <n…> · pass <n…> · score <n> <1-5> · expand <n> · next · or a new filter
   ```
4. **Apply what they say**: `assign_lead` (it moves to qualified, owned by them), `shortlist_lead`
   or `unshortlist_lead` (a shortlist note is their quick take), `pass_lead`, and
   `update_lead(patch.lead_score)` with the number they give. A scored lead leaves the inbox.
   `expand <n>` shows that lead in full. Confirm what changed in a line.
5. **On `next`**, page on with `next_cursor`, or query the queue again so anything just acted on is
   gone, and show the next 10. Keep going until the queue is empty or they stop.

At most 10 rows a turn.

## Rendering

**The batch:** a compact markdown table. Per lead: the index, the company, the founders, the focus
(industry and location), the top signal, and the launches (votes). When teammates shortlisted it,
say so in words, as `2 shortlisted`. No long URLs in the batch.

```
| # | Company | Founder | Focus | Top signal | Launch | |
|---|---------|---------|-------|------------|--------|---|
| 1 | Acme | Sam Lee | B2B · SF | $4M seed | 39▲ · ▶ | 2 shortlisted |
| 2 | Bolt Labs | Dana Park | Health · SG | 120 customers | 11▲ | |
```

**`expand <n>`:** the whole lead from `get_lead`: the company, every founder, the one-liner, every
signal, every launch with its post and video, and the quick takes. Show links as raw URLs (company
site, each founder's `person.linkedin_url`, each launch post and its `video_urls`), not `[label](url)`.
Leave out what is missing.

## Discipline

1. Go straight to the lead tools. Read `describe_schema` only for an unfamiliar column, and through
   a subagent.
2. The founder's LinkedIn is `person.linkedin_url`. If the batch's rows lack it, fetch it in one
   `run_sql` for the 10 shown (`lead` to `person` on `primary_contact_id`).
3. Record a lead score only with the number the person gives.

Criteria (optional, narrows the queue): $ARGUMENTS
