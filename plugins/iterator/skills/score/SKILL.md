---
name: score
description: Score the Porygon (SF direct deals) leads still waiting on your feedback, one at a time. Shows the evidence, walks the founder, market and evidence rubric and the overall, then files it in Iterator with submit_feedback. Optional criteria narrow the queue.
argument-hint: <optional criteria - "the oldest three", "just Acme", "SEA only">
disable-model-invocation: true
---

You are running **score**, the evaluate loop for **Porygon**, the SF direct deals. `/tinderate`
picks leads up from the inbox. This loop takes the leads already in play that still need **your
feedback**.

It is a coached interview. The person talks, and you write the notes they would not type. Query
Iterator with its MCP tools, and load them with ToolSearch ("Iterator") if they are deferred.

## The queue

- `find_leads(lane=direct, queue=evaluate)`: the console's Evaluate queue, Porygon leads at
  Reviewing with no feedback from you.
- `$ARGUMENTS`, if given, narrows it: a company, a location, "the oldest three". For a later stage
  the person names, use `find_leads(lane=direct, stage=<that stage>, needs_take_from=me)`. Always
  pass a stage with `needs_take_from`, or the inbox fills the queue.
- Show the queue once as a compact table (company, founder, stage, why it is here), then work one
  lead at a time.

## The loop

### 1. Evidence first

`get_lead(<id>)`, and show the card before asking anything: founders and their background, the
launch, the company's signals, the recent thread. Ask for no score before the evidence is on
screen. Show links as raw URLs (company site, each founder's LinkedIn, each launch post and video),
and leave out what is missing.

### 2. The rubric, one axis at a time

For each axis in order:

1. Ask the question.
2. Read the 1, 3 and 5 anchors.
3. Let them answer in prose, and ask for their number.
4. Draft the note from what they said, read it back with their number, and get a yes before moving
   on.

The number is always theirs. One axis per turn.

### 3. File it

`submit_feedback` (below). Then give them the console link to check it:

```
/sf/lead/<lead_id>?land=evaluations
```

and offer the next lead.

## The rubric

This copy matches the console word for word. Keep it as written.

| Axis | Question | 1 · 3 · 5 |
|---|---|---|
| **Founder** | How insightful / formidable does team seem | would not back them · capable, not exceptional · would back them on any idea |
| **Market** | How much total pain, why now, who else? | small or structurally bad · real, but crowded · large, and why-now is now |
| **Evidence** | Proof points so far | nothing demonstrated · early proof, small numbers · traction that speaks for itself |

**Overall recommendation: Would I invest?**

`1 strong reject · 2 weak reject · 3 weak invest · 4 invest · 5 strong invest`

The overall has no neutral: 1 and 2 reject, 3 to 5 invest, so an unsure reviewer has to lean. Say
so if they stall. A 3.0 average is a soft yes, not a midpoint. The overall is a judgment, not a mean
of the three.

**Reason to invest.** On a 3 to 5, ask why we would back this company, pointing at evidence someone
who was not on the call can check. On a 1 or 2, there is none; the case against goes in `comments`
and `red_flags`. Ask for no investment lane.

## The write

`submit_feedback` with:

`lead_id` · `founder_score` · `founder_note` · `market_score` · `market_note` · `evidence_score` ·
`evidence_note` · `recommendation_score` · `reason_to_invest` · `comments` · `red_flags` ·
`recording_url` · `reviewer_id` · `expected_updated_at`

- All four scores are required, 1 to 5. Notes are optional and they carry the meaning: "couldn't
  really assess this" goes in the note, since a 3 alone cannot tell mediocre from unknown.
- `reason_to_invest` is required on a 3 to 5 and refused on a 1 or 2.
- Leave out `reviewer_id` for the person's own feedback. Set it only to record a colleague's, and
  then pass `expected_updated_at` too.
- Filing again at the same stage **edits in place** (`operation: "updated"`), with no history. Say
  so before you overwrite existing feedback.
- Branch on the error name: `no_live_lead`, `missing_score` and `bad_score` (each with `field`),
  `missing_lane_rationale`, `lane_not_applicable`, `unknown_reviewer`, `bad_recording_url`, and the
  `stale_write` conflict.
- `retract_lead_feedback(direct_feedback_id)` withdraws feedback.

## Two traps

1. **Feedback is per stage.** Feedback at `reviewing` does not cover the lead once it reaches
   `diligence`; it needs fresh feedback there. Check the stage before calling a lead "already
   scored".
2. **Read coverage from `mcp.lead_evaluation_coverage`**, not a lead-level aggregate over
   `mcp.direct_feedback`, which reports an average nobody wrote.

## Discipline

1. Go straight to the lead tools. No `describe_schema` for a normal run.
2. If the person will not commit to a number, leave the lead and move on.
3. Lists are markdown tables, not raw JSON.
4. Confirm before filing.

Criteria (optional, narrows the queue): $ARGUMENTS
