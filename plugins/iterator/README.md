# iterator - Iterative's deal flow in Claude

This plugin connects Claude to the **Iterator CRM**. Ask about founders, companies, applications,
partner feedback and the portfolio, and work the three pipelines, with answers from the live data.

## Install

**Everyone, in claude.ai:**

1. Open **Customize**, then **Plugins**, then **Add marketplace**.
2. Enter `iterative-vc/iterative-plugins`. Choose **Connect GitHub** when asked. Your GitHub
   account needs read access to the repo.
3. Install **iterator**.
4. Turn on **Sync automatically**.

It then works in claude.ai, Claude Desktop and Cowork, and in Claude Code signed in with the same
account, as `iterator@synced`.

**Engineers, in a terminal:**

```
claude plugin install iterator --marketplace iterative-vc/iterative-plugins
```

**Then check the connection.** In Claude Code, run `/mcp`. Iterator should be listed once. If you
see both `iterator` and `claude.ai Iterator`, turn off `claude.ai Iterator`.

**Sign in.** The first time you ask Iterator something, a browser tab opens. Sign in with your
**@iterative.vc** Google account. Access is limited to that domain, and you sign in once per
computer. Running Claude Code on a remote machine takes one more step: see
[Running Claude Code on a remote server](#running-claude-code-on-a-remote-server).

## Updates

Sync automatically keeps it current. In Claude Code, an update applies after `/reload-plugins` (add
`--force` if it asks) or a restart. On the engineer's install, run
`/plugin marketplace update iterative` first.

## The skills

| Skill | What it does |
|---|---|
| `/iterator` | Any question about deal flow, and the full playbook |
| `/porygon` | Porygon, the SF direct deals: orient, explore, act |
| `/butterfree` | Butterfree, the SF Fellowship: follow-ups, the inbox, applications, Evaluate |
| `/tinderate` | Triage the Porygon inbox 10 at a time |
| `/score` | Give your feedback on the Porygon leads waiting on you |

## Three pipelines

| Say | Pipeline | What it is |
|---|---|---|
| "Porygon", "SF", "SF leads" | **Porygon** | The SF direct deals |
| "Butterfree", "SF Fellowship", "Fellowship", "SF1" | **Butterfree** | The SF Fellowship's recruiting |
| "SEA", "the SEA pipeline" | **SEA** | The Accelerator's recruiting |

A bare "SF" means Porygon. "SEA founders in Porygon" is Porygon filtered by location.

## Where a lead came from

Each lead has one source of five: **inbound**, **outbound**, **referral**, **event** or
**unknown**. YC, Speedrun and Alliance are not sources. They are **From**: whose list we worked
(outbound) or who vouched (referral). A lead also has a **channel**, a **campaign** when one of our
efforts brought them, and **Sourced by**, the teammate who found it.

Say it in your own words and Claude passes them to Iterator, which works out the parts. When it
cannot tell, Claude asks you Iterator's question:

```
add Acme (acme.ai) as an SF lead, the founder emailed me
we cold-emailed her off the YC W26 list
Dana at Alliance intro'd them
met him at Investor Founder Night
she found us through Sam's post
```

Ask where a lead came from and you get one line, such as "We emailed them, in the S26 Sales Nav -
Stealth sequence".

## Examples

_Deal flow_
```
/iterator how many companies applied to the current cohort?
/iterator what did partners say about Acme?
/iterator who gave feedback on Acme?
/iterator which portfolio companies came through Porygon?
/iterator how many outbound leads came from YC lists this month?
/iterator which leads did our content bring in?
/iterator leads I sourced
```

_Porygon_
```
/porygon
/porygon SF leads in diligence
/porygon SEA founders in the SF inbox
/porygon assign the Acme lead to me
/porygon set Acme to P1, score 4
/porygon Porygon leads still needing my feedback
/porygon log a 30 minute call with Sam at Acme
```

_Butterfree_
```
/butterfree
/butterfree SF1 follow-ups due
/butterfree triage the inbox
/butterfree new applications
/butterfree move Dana to first call
/butterfree reject the three Fellowship applicants with no product, not a fit
```

_SEA_
```
/iterator SEA inbox
/iterator SEA follow-ups due
```

### Triage the Porygon inbox: `/tinderate`

`/tinderate` shows the Porygon inbox, sourced leads with no lead score yet, **10 at a time** as a
table in the server's order. Reply by number: `assign 3`, `shortlist 7`, `pass 2 5`,
`score 4 3`, `expand 1`, or `next`. Add criteria to narrow it: `/tinderate SEA founders`.

### Give your feedback: `/score`

`/score` walks the Porygon leads still waiting on your feedback, one at a time. It shows the
evidence first, then asks the rubric one axis at a time:

- **Founder**: How insightful / formidable does team seem
- **Market**: How much total pain, why now, who else?
- **Evidence**: Proof points so far
- **Overall**: Would I invest? (`1 strong reject` to `5 strong invest`)

You answer in prose and give the number. It drafts the note for each, and files nothing until you say
yes.
On a 3 to 5 it asks for the reason to invest. Feedback is per stage, so a lead comes back for fresh
feedback when it moves on.

`/tinderate` and `/score` run only when you type them.

## How it answers

- Feedback names who gave it, at every checkpoint.
- A lead's priority and score read as `P0 | ★ 4.75`. Claude records a score only when you give the
  number.
- Claude says "feedback" for a scored evaluation and "Quick takes" for Porygon's short shortlist
  notes.

## If something isn't working

- **Claude answers without checking the CRM**: say "use Iterator", or start with `/iterator`.
- **Sign-in fails**: use your `@iterative.vc` account.
- **A skill isn't recognized, or a fix isn't there**: reload with `/reload-plugins`, or restart.
- **Iterator shows twice in `/mcp`**: turn off `claude.ai Iterator`.

---

## Under the hood

- **`.mcp.json`**: the HTTPS connection to the Iterator MCP server, a Supabase edge function. Sign-in
  is per person and limited to `iterative.vc` emails. No credentials are stored here.
- **`skills/iterator/SKILL.md`**: the playbook: the three pipelines, the source model, the words,
  the queues and the verbs.
- **`skills/porygon/SKILL.md`**, **`skills/butterfree/SKILL.md`**: each pipeline's working loop.
- **`skills/tinderate/SKILL.md`**, **`skills/score/SKILL.md`**: the inbox triage and the feedback
  loop. Manual only (`disable-model-invocation: true`), since they write real calls.
- The skills' `description` lines carry the phrases that load them, so Claude reaches for Iterator
  on a deal-flow question without a prompt hook.
- The rubric copy in `/score` matches the console word for word. A contract test in the app repo
  pins it.

### Running Claude Code on a remote server

This only applies when Claude Code runs somewhere other than the machine with your browser.

Claude Code receives the OAuth code on a **local** callback listener at
`http://localhost:3118/callback`. "localhost" means the machine running Claude Code, so if you
open the auth URL in your laptop's browser while CC runs on a remote box, the redirect lands on
the wrong machine and the login never completes. Pick whichever fits:

**1. VS Code / Cursor Remote-SSH**: nothing to do. Port forwarding is automatic; run Claude
Code in the integrated terminal and authenticate normally. Easiest option if you already work
this way.

**2. SSH tunnel**: the plain-CLI answer. The callback port is fixed at 3118:

```bash
ssh -t -L 3118:localhost:3118 you@devbox
```

Then use Iterator inside that session and authenticate as usual. (`-t` matters: the auth prompt
needs a real TTY.) Already connected without the tunnel? Press `~C` on a fresh line and type
`-L 3118:localhost:3118`. The callback only fires after you approve in the browser, so adding
it mid-flow works.

**3. Complete the callback by hand**: no tunnel required. Let the redirect fail in your
laptop's browser, copy the full URL out of the address bar, and run this on the remote box:

```bash
curl "http://localhost:3118/callback?code=...&state=..."
```

The waiting listener picks it up. Move quickly: authorization codes are single-use and expire
in about a minute.

**4. Copy the credential**: authenticate once on your laptop, then copy the `iterator` entry
under `mcpOAuth` in `~/.claude/.credentials.json` across. No browser needed on the remote at
all. You are moving a live credential, so `scp` it rather than pasting it anywhere, and keep
the file at mode `600`.

> **`claude mcp login --no-browser` does not work against this server.** The flag exists for
> exactly this case, but as of Claude Code 2.1.237 it builds OAuth URLs from the domain root
> (`/authorize`, `/register`) instead of the endpoints the server advertises under
> `/auth/v1/oauth/*`. Our issuer sits at a subpath, and the path gets dropped. Both requests
> return 404. There is no client-side override: `authorizationUrl` / `tokenUrl` in `.mcp.json`
> are silently ignored. Upstream: anthropics/claude-code#80731 and #85897.
