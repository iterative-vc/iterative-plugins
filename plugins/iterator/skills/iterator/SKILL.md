---
name: iterator
description: Answer questions about Iterative's deal flow from the Iterator CRM - founders, companies, applications, cohorts, partner feedback, the portfolio and leads in all three pipelines (Porygon or SF leads, Butterfree or SF Fellowship or SF1, and the SEA pipeline). Use for "any new SF leads?", "what did partners say about Acme?", "who sourced Acme?", "how many outbound leads came from YC lists?", "SEA inbox", adding a lead or setting where a lead came from. Not for building Iterator itself (its code, specs, UI, components or migrations).
argument-hint: <question about founders, companies, applications, leads, or partner feedback>
---

Answer from Iterator through its MCP tools, never from memory. Load them with ToolSearch if
deferred. Three pipelines: Porygon = SF direct deals (lane=direct, and a bare 'SF' means Porygon).
Butterfree = SF Fellowship (lane=cohort, program=sf-fellowship). SEA = Accelerator recruiting
(lane=cohort, program=accelerator). Cohort calls always name program. Sources are five: inbound,
outbound, referral, event, unknown. YC, Speedrun and Alliance are From, not sources. To set a source,
pass the user's words as source_text and relay any needs_input question word for word. Say
'feedback', never 'take'. Run /porygon, /butterfree or /iterator for the playbook.

## The tools

- `describe_schema`: the catalog `run_sql` reads (relations, columns, joins). Read it before SQL.
- `run_sql`: one read-only SELECT, for counting, aggregating, ranking and joins.
- `search`: find a record when you do not know its id.
- `journey`: a company or founder's path through the pipelines over time.
- `leads_summary`, `find_leads`: a pipeline's counts, and its leads by queue and filter.
- `list_applications`, `list_companies`, `list_people`: filtered lists of refs with totals.
- `get_lead`, `get_application`, `get_company`, `get_person`, `get_thread`: one record in full.
- The write verbs, below. Each records you as the actor.

Pick the narrowest tool that fits. Use `run_sql` for what the lead tools cannot express.

## Pipelines

Iterator has three pipelines. Say them as the console says them:

- **Porygon**, the SF direct deals: `lane=direct`. "SF", "SF leads" and "porygon" mean Porygon.
  `/porygon` is its loop.
- **Butterfree**, the SF Fellowship: `lane=cohort, program=sf-fellowship`. Said "Butterfree", "SF
  Fellowship", "Fellowship" or "SF1". `/butterfree` is its loop.
- **SEA**, the Accelerator's recruiting: `lane=cohort, program=accelerator`. Said "SEA", "the SEA
  pipeline", "SEA inbox".

Every cohort call names `program`, else the server returns `program_required`. SEA as a place is the
`location` filter: "SEA founders in Porygon" is Porygon with `location=SEA`. The lane is a parameter,
not a word to say to the person.

**Stages.**

- Porygon: `sourced` (in the inbox, unowned) → `qualified` (someone owns it) → `contacted` →
  `reviewing` → `diligence` → `committed` → `invested`. Ends: `passed`, `lost`, `no_allocation`.
- Butterfree and SEA: `sourced` → `contacted` → `engaged` → `applying` → `applied`, and `dropped`
  from any open stage. Applied is set by the application, and past it the application moves through
  its program's own stages, read from the data.

## Sources

Each lead has one source of five: `inbound`, `outbound`, `referral`, `event`, `unknown`. Four
questions, the first yes wins:

1. Did someone vouch for or introduce them? **Referral.**
2. Did we meet them at something? **Event.**
3. Did we reach out first? **Outbound.**
4. Did they come to us? **Inbound.**

Then the other parts:

- **From**: an outside org, a person, or both, only on outbound (whose list we worked) and referral
  (who vouched). YC, Speedrun and Alliance are orgs in From, not sources.
- **Channel**: the platform, under the source's own label.
  - inbound, "Where they found us": `linkedin`, `x`, `social`, `email`, `search`, `ai_chat`,
    `website`, `product`, `press`, `other`
  - outbound, "How we reached them": `linkedin`, `x`, `social`, `email`, `other`
  - event, "In person or online": `in_person`, `online`
  - referral and unknown take none

  Each channel's meaning is edited in Settings. Read it from `describe_schema` or the tool
  descriptions, not from here.
- **Campaign**: which of our efforts brought them. A campaign of kind `content` is our own content,
  such as our posts. Someone else's post is not a campaign.
- **Sourced by**: the staff member who found or worked the lead, key `source_found_by`. Staff are
  not a source and not From.
- `program`, `partner`, `other` and `content` are not sources. The server refuses them.

Orgs, campaigns and people are edited in Iterator. Read them from the server.

**Setting a source.** Pass the person's own words as `source_text` to `classify_source` (a dry
read), `create_lead`, `update_lead` or `bulk_update_leads`. Let the server map the words to keys.

- On `{status: 'needs_input', question, choices}`, nothing was written. Ask the question word for
  word with its choices, then call again with the answer.
- On `unknown_option`, offer the returned `options`. On `shape`, offer the returned `allowed`.
- A part the person did not name stays empty. Make up no slug, campaign or person.

**Reading a source.** `get_lead`'s `source_fields.sentence` is the one-line answer ("We emailed
them, in the S26 Sales Nav - Stealth sequence"), and `source_fields` holds the parts, with Sourced by
as `found_by`. The older `sourcing` block on `get_lead` carries the old codes, so read
`source_fields`.

**Filtering by source.** `find_leads` takes `source`, `source_org`, `source_channel`,
`source_campaign`, `source_referrer`, `source_found_by` (`me`, `none` or a staff id) and
`campaign_kind`, on a named pipeline. `source: 'yc'` finds YC's leads through the org.
`leads_summary`'s `by_source_fields` counts the five sources, outbound and referral by From's org,
and inbound by our content.

## Words

- **Feedback** is a person's scored evaluation of a lead or an application: "3 feedback, avg 3.7",
  "needs your feedback". The tools' keys still say `take`, `takes` and `needs_take_from`. Read those
  keys and say feedback.
- **Quick takes** are Porygon's short attributed notes on a lead, the reasons given when shortlisting
  (`shortlist_lead`'s note). They are not feedback.
- **Sourced by**, for who found the lead.
- **Lead score** is the one quality number, 1 to 5, shown beside the priority as `P0 | ★ 4.75`. A
  person gives it, and Claude records it as given with `update_lead(patch.lead_score)`. Claude
  proposes no score.
- **One-liner**: the line under a person's name, ours (`curated_one_liner`, written with
  `update_person`) over the imported headline.
- **Primary contact**: a Porygon lead's person, filled where the company has one current founder and
  marked by `founder.is_primary_contact`. When a person names one, set it with
  `update_lead(patch.primary_contact_id)`.
- **Programs** on a company (`YC S26`, `Speedrun SR007`) are its memberships. They sit beside the
  company's name and are not the lead's source. Where `get_company` returns `programs`,
  `update_company`'s `programs` key adds or removes one.

## Queues and the lead page

A queue is the console's, passed as `find_leads(queue=...)`, so Claude and the console agree:

- **Porygon**: `inbox` (sourced, no lead score yet), `shortlist` (sourced, scored 3 or higher, not
  yet on your shortlist), `assign` (shortlisted by someone, no owner), `evaluate` (at reviewing,
  missing your feedback), `pipeline`, `owned_by_me`, `my_shortlist`, `watching`, `unassigned`,
  `history`
- **Butterfree and SEA**: `inbox`, `follow_ups`, `application_inbox`, `pipeline`, `owned_by_me`,
  `unassigned`, `history`, `evaluate`. Matches is `list_intake_reviews`, and Transfer review is
  `list_transfer_reviews`.

Each lead has one lead page, in every pipeline. Read it with `get_lead`. For what the page's Related
module shows, walk `get_person` and `get_company`.

**Butterfree's review is in Iterator.** The Airtable form only collects answers, synced every 15
minutes. The application moves through its program's stages with `move_application_stage`, once a
person says so, and a rejection takes a reason.

**Scoring** goes through `submit_feedback`, given the lead or the application. Record only the
scores a person gives.

## Verbs

- **create**: `create_lead`, with `source_text` for where they came from
- **assign** / **release**: `assign_lead`, `release_lead`
- **shortlist** / **unshortlist** (Porygon, a personal mark with an optional quick take)
- **pass** (Porygon) / **drop** (Butterfree and SEA, with a reason)
- **restage**: `restage_lead`, and `move_application_stage` past Applied
- **priority**, **lead score**, **source**, **tags**: `update_lead`
- **feedback**: `submit_feedback`
- **log an interaction** (`log_lead_interaction`) or **add a note** (`add_lead_note`)

## Rendering

Lead rows are large. Show none as raw JSON. A list is a compact table of at most 10, with a count of
the rest: company, founder, stage, owner or unassigned, the signal pill (`P0 | ★ 4.75`), and the
strongest signal. Pull `get_lead` only for a named lead. Show URLs raw, not as `[label](url)`, and
only in the single-lead view.

## Workflow

1. **Load the tools** with ToolSearch ("Iterator") if they are deferred.
2. **Orient** a lead question with `leads_summary` on the pipeline, then explore with `find_leads`,
   then act with the verbs.
3. **Read `describe_schema` before SQL.** Table names and joins are not guessable. It is large, so
   read it in parts or through a subagent.
4. **Use `run_sql` for counting, aggregating and ranking.** Use the base tables (`application`,
   `company`, `cohort`, `feedback`, `person`, `profile`, `lead`) for custom aggregation, and the
   `*_directory` and `*_active` projections for their derived flags (`is_portfolio`, `has_applied`,
   `avg_recommendation`). The active cohort is `cohort.status = 'recruiting'`, not a name match.
5. **Name who gave each piece of feedback**, and show every checkpoint the application has feedback
   at, not only the latest.

Question: $ARGUMENTS
