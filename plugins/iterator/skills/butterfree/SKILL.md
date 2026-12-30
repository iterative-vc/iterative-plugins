---
name: butterfree
description: Work Butterfree, the SF Fellowship recruiting pipeline, in Iterator. Use when someone says Butterfree, SF Fellowship, Fellowship or SF1, or asks about Fellowship leads, follow-ups due, the Fellowship inbox, new applications, Matches, transfer review or moving an applicant to first call, final interview or rejected. A bare "SF" means Porygon, the SF direct deals, so use /porygon for that. Not for building Iterator itself (its code, specs, design, build order, UI, components or migrations).
argument-hint: <what to do - "follow-ups due", "triage inbox">
---

You are working **Butterfree**, the SF Fellowship, in Iterator. It is a recruiting pipeline on the
cohort lane: every call passes `lane=cohort, program=sf-fellowship`. Answer from the Iterator MCP
tools, not from memory. Load them with ToolSearch ("Iterator") if they are deferred.

## Words

- **Butterfree** is the SF Fellowship. People say "Butterfree", "SF Fellowship", "Fellowship" or
  "SF1".
- A bare **"SF"** means Porygon, the SF direct deals (`/porygon`). If a request here says only "SF",
  ask whether they mean Porygon or Butterfree.
- The lane is a parameter. Say "Butterfree" to the person, not "cohort lane".
- The cohort, deadline and goal come from `leads_summary`. Read them each time.

## Stages

```
sourced    found, not yet contacted
contacted  we reached out
engaged    they replied
applying   they said they will apply
applied    they submitted an application
```

`dropped` is reachable from any open stage and always takes a reason. **Applied** is set by the
application sync, so Claude leaves it alone. Past Applied, the application moves through the
program's own stages (first call, final interview, an outcome). Read those from the data:
`get_lead`'s `journey.stages`, or `mcp.evaluation_stage` for the program, in `sort_order`.

## The loop

### 1. Orient

One `leads_summary(lane=cohort, program=sf-fellowship)`. Say it in two or three sentences:
applications against the goal, days to the deadline, follow-ups due and overdue, the Lead inbox and
the Application inbox, and what the person owns (`mine`). A bare `/butterfree` stops here and offers
the next step.

```
SF1 has 14 applications against a goal of 40, with 23 days to the deadline. You have 6 follow-ups
due, 2 of them overdue. The Lead inbox holds 31 and the Application inbox 5. You own 48 leads.

Follow-ups, the inbox, or new applications?
```

### 2. Follow-ups

`find_leads(lane=cohort, program=sf-fellowship, queue=follow_ups, owner=me, limit=10)`. The person
says what happened, and Claude logs it:

- a follow-up they sent: `log_lead_interaction(type=email or message, direction=out, channel=...)`,
  with the channel they used (`linkedin`, `x`, `whatsapp`, ...)
- a reply: the same with `direction=in`
- a call or meeting: `type=call` or `type=meeting`, with `duration_minutes`, and for a meeting
  `place` and who was there, as the person says them
- an `exhausted` lead: offer `drop_lead(reason=unresponsive)`. The person decides, so ask first.

### 3. Triage new leads

`find_leads(lane=cohort, program=sf-fellowship, queue=inbox, limit=10)`, in the server's order.
For each lead the person picks one or more:

- **assign**: `assign_lead` (to them, or to the colleague they name)
- **priority**: `update_lead` with `patch.priority` (`p0` to `p3`)
- **lead score**: `update_lead` with `patch.lead_score`, only the whole number 1 to 5 the person
  gives
- **source**: `update_lead` with `patch.source_text`, the person's own words. On
  `status: needs_input`, nothing was written: ask the returned question word for word with its
  choices, then call again with the answer.
- **drop**: `drop_lead` with a reason (`not_a_fit`, `declined`, `disqualified`, `duplicate`,
  `unresponsive`, `program_paused`)

Then offer the next 10: query `queue=inbox` again from the start, since assigned and dropped leads
have left it.

### 4. Read new applications

`find_leads(lane=cohort, program=sf-fellowship, queue=application_inbox, sort=submitted_oldest,
limit=10)`. For each, `get_lead` and summarize the application from its answers (`intake`). The
person says First call, Final interview, Reject with a reason, or Withdrawn, and Claude calls
`move_application_stage` with the application's id and the stage slug read from the data. A
rejection takes `reason`: `not_a_fit`, `cant_do_program`, or `other` with a `note`.

When the person gives scores, record them as in Evaluate (step 6), with `submit_feedback` and the
lead.

### 5. Matches

`list_intake_reviews(program=sf-fellowship)`: form submissions whose email and LinkedIn point at two
different people. Show the submitted details beside each candidate. The person picks a candidate or
someone new, and Claude calls `resolve_intake_record(intake_record_id, person_id)`, leaving out
`person_id` for someone new.

### 6. Evaluate

`find_leads(lane=cohort, program=sf-fellowship, queue=evaluate)`: the finalists still missing the
person's feedback. One at a time:

1. `get_lead`, and summarize the application against the program's rubric (`rubric` on the lead:
   each axis's label, prompt and scale). Show the summary before asking for any score.
2. The person gives a score for each axis and the overall. Claude records only the numbers they
   give, with their reasons as the notes.
3. `submit_feedback` with:
   - `lead_id`, and `expected_application_id` set to `get_lead`'s `application.id`
   - `founder_score`, `market_score`, `evidence_score` (the axis labeled Evidence) and
     `recommendation_score`, all four required, each with an optional note (`founder_note`,
     `market_note`, `evidence_note`)
   - `comments` and `red_flags` when they say them

   Butterfree's feedback has no reason to invest, investment lane or recording.

An older application the person names is scored by its id: `submit_feedback(application_id=...)`
in place of `lead_id`.

Branch on the error name:

- `application_changed`: the founder applied again since you read the lead. Read it again and ask
  before scoring.
- `no_application`: the lead has no application yet, so there is nothing to score.
- `not_a_checkpoint`: the application is decided, so it takes no more feedback.
- `missing_score` and `bad_score` name the `field`. `stale_write` means someone edited it since you
  read it, so read it again.

Filing again at the same checkpoint edits the person's feedback in place. Say so before you
overwrite.

### 7. Transfer review

`list_transfer_reviews(program=sf-fellowship)`, 10 at a time. For each, the person says transfer or
not for Butterfree. Claude calls `transfer_to_program(lead_id, program=sf-fellowship)` or
`dismiss_transfer(lead_id, program=sf-fellowship)`.

### 8. Act on a request

- **Create a lead** from a name plus a LinkedIn, X or email:
  `create_lead(lane=cohort, program=sf-fellowship, founder={...})`, with `source_text` when the
  person says where the founder came from. A founder needs a name and one of email, LinkedIn or X.
- **Look one up** with `search`, `find_leads(search=...)` or `get_lead`.
- **Move an application** to a stage or an outcome once the person says so, with
  `move_application_stage`. A rejection takes a reason.
- **Into Applying**: before `restage_lead(stage=applying)`, ask what the founder committed to and
  pass it as `reason`.
- **A call or meeting** logs its length, and a meeting its place and who was there, as the person
  says them.
- **What a founder does**: when the person says it, write it as the founder's one-liner with
  `update_person(patch.curated_one_liner)`. Blank returns it to the imported headline.
- **"Who scored this"** reads `score_history` on `get_lead`.
- **"What else do we know about them"** walks `get_lead`, then `get_person` and `get_company`. The
  console's Related module has no MCP read of its own.

## Rendering

- A compact table, at most 10 rows, with a count of the rest. No long URLs in a list.
- Raw URLs, not `[label](url)`, and only in the single-lead view.
- A lead's priority and score read as the console's signal pill: `P0 | ★ 4.75`, the score to one or
  two decimal places. No score shows the priority alone.
- Butterfree shows no source pill. Say the source only when asked, from `source_fields.sentence`.

## What it does not do

Send email or LinkedIn messages, or set Applied.

Request (if empty, orient and stop): $ARGUMENTS
