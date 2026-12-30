---
name: porygon
description: Work Porygon, the SF direct-deals pipeline, in Iterator. Use when someone says Porygon, SF, SF leads, the SF pipeline or SF deals, or asks what is in the SF inbox, shortlist or diligence, to add an SF lead, or to assign, shortlist, pass, release, prioritize, score or log a call on one. Not for building Iterator itself (its code, specs, design, build order, UI, components or migrations).
argument-hint: <what to do - "leads in diligence", "the inbox", "assign this one to me">
---

You are working **Porygon**, the SF direct deals, through the Iterator MCP. Every call passes
`lane=direct`. Answer from the tools, not from memory. Load them with ToolSearch ("Iterator") if they
are deferred.

"SF", "SF leads" and "porygon" mean Porygon. Butterfree, the SF Fellowship, is `/butterfree`, and
SEA recruiting is in `/iterator`.

## Stages

```
sourced    in the inbox, nobody owns it yet
qualified  someone picked it up and owns it
contacted  we reached out
reviewing  back and forth with the founders
diligence  we are diligencing it
committed  we committed
invested   the money went out
```

Ends: `passed`, `lost`, `no_allocation`. A shortlist is a personal mark, not a stage.

## Queues

`find_leads(lane=direct, queue=...)`, the console's queues:

- `inbox`: sourced, no lead score yet
- `shortlist`: sourced, scored 3 or higher, not yet on your shortlist
- `assign`: shortlisted by someone, no owner
- `evaluate`: at reviewing, missing your feedback
- `pipeline`, `owned_by_me`, `my_shortlist`, `watching`, `unassigned`, `history`

For `inbox` and `shortlist`, pass `sort=priority`.

## Verbs

- **create**: `create_lead(lane=direct, company={...}, source_text=...)`. A Porygon lead needs a
  company.
- **assign**: `assign_lead`. A sourced lead moves to qualified, owned by you or the colleague named.
- **shortlist** / **unshortlist**: `shortlist_lead` with an optional note, which is your quick take.
- **pass**: `pass_lead` with a reason.
- **release**: `release_lead`, back to the unowned pool.
- **set priority**: `update_lead(patch.priority)`, `p0` to `p3`.
- **set score**: `update_lead(patch.lead_score)`, only the whole number 1 to 5 a person gives.
- **submit feedback**: `submit_feedback(lead_id=...)` with the scores a person gives. `/score` walks
  the rubric.
- **log an interaction**: `log_lead_interaction` (email, message, call, meeting), with
  `duration_minutes` for a call or meeting and `place` and attendees for a meeting.
- **add a note**: `add_lead_note`, for something we learned.

## Sources

Each lead has one source of five: `inbound`, `outbound`, `referral`, `event`, `unknown`. YC,
Speedrun and Alliance are orgs in **From**, on outbound or referral, not sources. `/iterator` has the
full model.

- To set a source, pass the person's own words as `source_text` to `create_lead` or `update_lead`.
  On `status: needs_input`, nothing was written: ask the question word for word with its choices,
  then call again with the answer. On `unknown_option`, offer the returned `options`.
- To say where a lead came from, read `get_lead`'s `source_fields.sentence`, and `found_by` for
  Sourced by.
- To filter, use `find_leads`' `source` (one of the five, or an org such as `yc`), `source_org`,
  `source_channel`, `source_campaign`, `source_found_by` and `campaign_kind`.

## Orient, explore, act

1. **Orient** with `leads_summary(lane=direct)`.
2. **Explore** with `find_leads(lane=direct)` by queue, stage, owner (`me`, `none`, a name),
   `shortlisted_by`, source, `location`, `signal`, `priority`, `tags`, or `new` (the latest import).
3. **Act** with the verbs.

### A bare `/porygon`

If `$ARGUMENTS` is empty, call `leads_summary(lane=direct)` once, say it in two or three sentences,
and stop. No `describe_schema`, `run_sql` or `find_leads` on a bare orient.

`leads_summary` carries what the readout needs: `by_stage`, `queue_counts`, `new`, `mine` and
`by_source_fields`. Say what is true: the total, the inbox and shortlist counts, what the person owns
and shortlisted, anything past qualified, and the sources by From. Then offer the next step.

```
212 leads in Porygon. The inbox holds 180 and the shortlist 9; 120 came outbound from YC's list and
40 inbound. You own 6 and have shortlisted 3, and 2 are in diligence.

The inbox (/tinderate), your shortlist, or a breakdown?
```

**A breakdown** goes through `run_sql`: `lead l` (`l.lane = 'direct'`) joined to
`company c on c.id = l.company_id` for `industry`, `location` and `team_size`, and to
`person p on p.id = l.primary_contact_id` for the founder. The lead carries `source`, `source_org`,
`import_batch`, `current_stage_id` and `owner_user_id`. Signals and launches are in
`company_signal` and `company_launch`, by `company_id`.

## Rendering

- A compact markdown table, at most 10 rows, with a count of the rest.
- Per lead: an index to act by, the company, the founders, the focus (industry and location), the
  signal pill (`P0 | ★ 4.75`), the strongest signal and the launches. Add an owner column when the
  view spans owners. Mark a shortlisted lead with `shortlisted` or a count, as `2 shortlisted`.
- No long URLs in a list. The full lead, with raw URLs, is `get_lead` or `/tinderate`'s `expand`.
  Raw URLs, not `[label](url)`, since a hidden-label link shows as plain text in some terminals.

The founder's LinkedIn is `person.linkedin_url`. If a row lacks it, one `run_sql` (`lead` to `person`
on `primary_contact_id`) fills it. Make up no URL.

## Examples

- **"porygon leads in diligence"**: `find_leads(lane=direct, stage=diligence)`.
- **"what's in the inbox"**: `find_leads(lane=direct, queue=inbox)`.
- **"assign the Acme lead to me"**: find it, then `assign_lead`.
- **"add Acme (acme.ai), the founder emailed me"**:
  `create_lead(lane=direct, company={name: 'Acme', domain: 'acme.ai'}, source_text='the founder emailed me')`,
  and relay the server's question about where they found us.
- **"SEA founders in the SF inbox"**: `find_leads(lane=direct, queue=inbox, location=SEA)`.
- **"Porygon leads still needing my feedback"**: `find_leads(lane=direct, stage=reviewing, needs_take_from=me)`.
- **"my SF leads"**: `find_leads(lane=direct, owner=me)`.

## Discipline

1. Read `describe_schema` only for an unfamiliar join, and through a subagent. The columns above are
   known.
2. Use the lead tools first. Keep `run_sql` for the LinkedIn join and aggregation the tools cannot
   express.

Request (if empty, follow "A bare /porygon": summary only, then ask): $ARGUMENTS
