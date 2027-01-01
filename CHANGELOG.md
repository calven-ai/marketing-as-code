# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions follow
[SemVer](https://semver.org/).

## [Unreleased]

- Resend in `integrations/catalog/marketing-automation.json` is re-checked
  against resend-mcp 2.41.0, whose tools carry MCP `readOnlyHint`
  annotations. The entry now lists the 86 tools not marked read-only
  (including `submit-feedback`, which messages the Resend team), so wiring
  Resend denies those one by one and the 59 read tools work out of the box.
  Resend's hosted server runs the same code, so the list covers all three
  routes. The local pin moves from 2.18.0 to 2.41.0, the token note no longer
  suggests a read-only key (Resend keys are `full_access` or
  `sending_access`, and only the first can read), and `segments`,
  `templates` and `automations` replace the retired `audiences` capability.

- Autoposting joins `integrations/catalog/social.json` as a vendor-checked
  entry (2026-12-26). It records two routes: the hosted OAuth server at
  `app.autoposting.ai/mcp` (scopes read and write, one browser grant) and the
  stdio server from the MIT CLI `@autoposting.ai/cli` 0.5.6 with
  `AUTOPOSTING_API_KEY`. Write tool names are not yet recorded, so wiring it
  denies the whole `mcp__autoposting` server. Proposed by the Autoposting team.

- Klaviyo in `integrations/catalog/marketing-automation.json` is re-checked
  against Klaviyo's Available tools page (updated 2026-12-21). The entry now
  lists the 185 tools that page does not mark read-only, so wiring Klaviyo
  denies those one by one instead of the whole `mcp__klaviyo` server, and
  agents can read campaign and flow reports, segments and metrics out of the
  box on the default remote route. The caveats now name the remote server's
  own switches (`read-only=true`, `disable-tools-with-user-generated-content=true`,
  `core-tools-only=true`, `beta=true`). The capabilities gain `templates` and
  `forms`. A caveat warns that a write tool Klaviyo adds later is allowed
  until the list is updated.

- Iterable in `integrations/catalog/marketing-automation.json` is re-checked
  against `@iterable/mcp` 1.9.1 (2026-11-06) and pinned to it. The entry now
  records the server's own switch (`ITERABLE_ENABLE_WRITES`, off unless set to
  `true`) as its read-only switch, and lists the 76 tools the package's
  TOOLS.md marks as needing writes. Wiring Iterable therefore denies those
  tools one by one instead of the whole `mcp__iterable` server, so agents can
  read campaigns, templates, journeys and experiment metrics out of the box.
  The caveats say what `--allow-writes` still leaves to the environment, and
  that user and event reads need `ITERABLE_USER_PII=true`. The capabilities
  gain `experiments` (13 tools, new in 1.9).

- `report-refresh`, the 35th product marketing skill: updates a previous
  report (competitive landscape, deep dive, market or win/loss report)
  instead of rewriting it. It returns a redline of kept, changed, added and
  removed claims, each with its source and date, and writes the new version
  only after a person approves the redline.

- Marketo in `integrations/catalog/marketing-automation.json` is re-checked
  against Adobe's MCP operations page (updated 2026-11-10). The caveats now
  say the server has 182 operations, some that change or delete data, and
  the discovery tools (`list_tool_categories`, `search_tools`) that show
  what your API user can reach. They also say `schedule_smart_campaign`
  fails on the client-credential route this entry wires, so agents use
  `schedule_campaign`. The stale "slated for September 2026" note is gone.

## [0.3.0] - 2026-11-13

- The README names the lineage: infrastructure as code, docs as code,
  marketing as code.

- `plugins/product-marketing/`: 34 standalone product marketing skills
  (competitive intelligence, market research, ICP and personas, positioning
  and messaging, product intelligence, customer voice and win/loss), from
  the prompts behind Calven's product agents. They run in the Claude app
  with no repository: `scripts/package_skills.py` zips each one and
  `skills-release.yml` attaches the ZIPs to every release. The repo is now a
  plugin marketplace (`.claude-plugin/marketplace.json`) with two plugins,
  and the check holds plugin skills to what the Claude app accepts.

- Salesforce in `integrations/catalog/crm.json` loses its `local` route, the
  DX MCP server (`@salesforce/mcp`), which reaches end of life on
  2026-11-02 with no further releases or support (forcedotcom/mcp#46).
  `python3 scripts/wire_integration.py salesforce` keeps the hosted server
  as the default; the caveat points at Salesforce's agent skills
  (forcedotcom/sf-skills) and the `sf` CLI route for scheduled exports.

- GitHub Team or Pro stays the recommended plan; Free is now named as the
  way to try the template on the example company. `scripts/github_setup.sh`
  finishes on Free instead of stopping at the environment or the ruleset,
  and the doctor's Free note says what is lost rather than "not supported".

- The `calven` server points at `https://api.calven.ai/mcp`; keys come from
  Settings > API & MCP. `integrations/context-layer.md` maps the current 14
  tools (Insights, documents, persona review) and the OAuth option.

- `.claude-plugin/plugin.json`: the repo validates as a Claude Code plugin
  (`claude plugin validate ./`) and loads its skills from `.agents/skills/`.

- `scripts/doctor.py` says which servers in `.mcp.json` will start without
  their keys: a `${VAR}` set neither in `.env` nor in the environment, or
  set in `.env` while the agent was not started through
  `sh scripts/with_env.sh`. Before, the server started and failed on its
  first call. Names only, never values; skipped in CI, where no server runs.

- One instruction file: `CLAUDE.md` is gone, because Claude Code 2.1.277 and
  later read `AGENTS.md` directly. Its notes (skills symlinks, the doctor
  hook, the first-session MCP prompt) moved into `AGENTS.md`, which is also
  tighter: the review workflow folds into rule 3. Skills that cited
  "AGENTS.md rule 11" for untrusted input now cite rule 12, its number since
  the private-repository rule was added.

- Beacon, the worked example, covers the whole tree: the brand library
  (visual identity, tokens, logos, screenshots, an image kit), the product
  brief, a second persona and battlecard, the Q3 launch as a campaign with
  child projects, seven content pieces, transcripts, knowledge files, every
  data domain, the Q3 review with a reconciliation test, a launch retro and
  the recurring reports. `examples/README.md` is the tour.
  `scripts/brand_render.py --brand DIR` renders another brand folder, and
  `book` builds the brand library, `brand/library/`: pages for logos,
  color and type, banners, social posts and screenshots with live template
  previews, on a black chrome so only the brand has color.

- SEO tracking by tier. `scripts/seo_rank_track.py` pulls the top 30 and
  the AI Overview for every keyword, `scripts/seo_diff.py` scores ranks by
  tier with striking distance and a crosswalk to the AEO prompts,
  `scripts/gsc_snapshot.py` pulls Search Console, and `scripts/page_join.py`
  joins every search source by page path. `keywords.csv` gains ids, tracks,
  tiers and `aeo_prompts`; the search market comes from
  `data/ontology/metrics.md`, never a silent default; `seo-analyst` gains a
  why-not-us ladder and a frozen keyword set reviewed quarterly.

- AEO tracking runs as a script. `scripts/aeo_track.py` asks every active
  prompt in `data/seo/prompts.csv` on ChatGPT, Google AI Mode and Claude
  through DataForSEO and saves who is named and cited; `scripts/aeo_diff.py`
  scores it by tier with rolling Wilson intervals, findings and a forecast
  check. `prompts.csv` gains ids, tracks, tiers and intent, `brands.csv` is
  new, and `brand-monitor` follows a written protocol (mention audit, the
  why-not-us ladder, a frozen prompt set reviewed quarterly).
  `aeo-track-cron.yml` collects on Mondays once DataForSEO keys are set.
- Web analytics has one channel model in `data/ontology/`: the channel
  order, source resolution, session-entry scope and session classes
  (answer-engine link fetches counted apart from humans).
  `scripts/web_snapshot.py` runs the weekly PostHog queries into
  `data/analytics/snapshots/`, or prints them for the MCP, and
  `web-analyst` works by a written method: expectation before so-what, a
  cause ladder, and fixing what let a finding hide.
- Brand images render from templates. `brand/templates/` holds banner,
  post, icon and screenshot templates and a size registry of 26 platform
  presets with safe areas; `scripts/brand_render.py` renders them through
  headless Chrome from `brand/tokens.json` (`og <piece>` makes a link
  preview). `brand/image-rules.md` sets the copy and layout rules, and the
  new `brand-image` skill makes single images and marketplace listing kits.
- A prompt library in `agents/prompts/`: workflow prompts, advanced
  prompts and one-line questions for 35 use cases across seven marketing
  teams, each grounded in the repo's folders and pointing at the skills
  that already do part of the job; `prompt-patterns.md` explains how to
  write your own.

- The checked-in `.claude/settings.json` carries only what this repository
  owns: the allow-list for its lifecycle scripts, the `SessionStart` doctor
  hook, and the write-tool deny rules `wire_integration.py` adds for a
  server declared here. The shipped deny rules (`.env`, shells, one-liners,
  `gh pr merge`, force-pushes) and the two `disable*` permission-mode
  switches are gone, with the `settings` block in `docs/schema.json` and
  the lint check that enforced them. A team's own restrictions belong in
  their own settings; `docs/secrets.md` says why and gives a set to copy.

- The repository is private, on GitHub Team or Pro, everywhere the docs
  speak: a new ground rule in `AGENTS.md`, the README, the fit check, the
  setup interview and `docs/github-settings.md` assume it, and GitHub Free
  is named once as unsupported instead of documented as a path. `lint.py`
  warns when `repo.private` is false; `doctor.py --github` warns when
  GitHub says the repository is public or the owner's plan is Free;
  `github_setup.sh` says the same at the end of a run.

## [0.2.0] - 2026-09-06

The first public release, as a GitHub template repository.

- The gate's trust boundary. The lint runs this checkout's own
  `scripts/sync_skills.py` (new `--root`) against the tree it checks,
  never the checked tree's copy, so the gate's tidy step no longer executes
  a proposal's script with a write token; the gate tidies nothing that
  touches `scripts/`, `.github/` or `docs/schema.json`, counts no approval
  from a `[bot]` login, and treats `transcripts-processed/` and `role/`
  branches as needs-review whatever files they touch, so an agent that ran
  unattended never lands in the decision log unread. `check.yml` runs the
  proposal's code with a read-only token and posts the sticky comment from
  a second job that never turns the required check red; `gate.yml` finds a
  fork's proposal by search. GitHub's one toggle covers creating and
  approving pull requests, so `scripts/github_setup.sh` leaves it on (four
  workflows open their proposals with the workflow token) and admins
  bypass the ruleset through a pull request only. `pull_transcripts.py`
  validates the date it puts in a filename; `role-run.yml` routes its
  input through `env`; the Slack manifest asks for `chat:write` only;
  `LICENSES/Apache-2.0.txt` accompanies the Apache-2.0 reference material.
  Tests are discovered from `scripts/test_*.py`; two new files cover
  `sync_skills.py` and the transcript filenames.
- Deny rules that match the promise: `.env` at any depth, a shell inside
  the shell, `/usr/bin/env`, `export` and `declare -p`; auto mode switched
  off beside bypass mode; `scripts/with_env.sh` exports only the variables
  `.mcp.json` references; `docs/secrets.md` says what the rules stop and
  what they do not.
- Before publishing: the docs agree with the tree (five tools across six
  categories, four scheduled workflows, the DataForSEO pair among the bot
  keys, the tests as one command, the sizes the fit check covers, one bad
  anchor, the website sync as planned rather than present, the
  maintainer's decision out of the decision log); AGENTS.md rule 3 names
  the chat summaries the wired script posts; six skills say "chat" where
  they said Slack, `add-integration` and `setup` restate rule 11 for what
  they read, `researcher` names where "private" is declared; skill
  descriptions are trimmed under a budget the check now warns about,
  because a coding agent drops the descriptions past its limit;
  `examples/beacon` gets a social channel that really is the worst
  converter, a snapshot behind the monthly signups tile, and a test that
  the signups reconcile; the README says which platforms are tested,
  where to get help, and shows the check's badge.
- The check reports the doctor's exit code, not `tee`'s, so a red doctor
  fails the job; the gate does not tidy a proposal that changes the rules
  it applies (#13).
- The foundation set: 99 skills across eighteen marketing areas (product
  marketing, content, organic search, AI visibility, social, paid, email,
  pipeline and ABM, events, PR, partner, community, customer marketing,
  marketing operations, web, brand, leadership), 22 of them recurring
  roles, in `agents/README.md` one table per area. Skills bind to
  integration categories (`crm`, `web-analytics`, `ads`, twenty-five in
  all), never to vendors: `integrations/wired.json` says which vendor
  fills each category, `integrations/catalog/<category>.json` holds every
  vendor route the maintainers surveyed with how and when it was verified,
  and `python3 scripts/wire_integration.py <vendor>` wires one into
  `.mcp.json`, `.cursor/mcp.json` and `.env.example` with the server's
  write tools denied until the team lifts that. The check validates the
  catalog, the bindings, skill metadata and the category coverage in both
  directions, and renders the registry and the roster. Six new data
  domains (`ads`, `email`, `social`, `events`, `pr`, `reviews`), thirteen
  recurring-report folders, a grown content channel list, the authoring
  contract in `docs/skill-authoring.md` with two templates, third-party
  reference material attributed in `THIRD_PARTY.md`, and
  `.github/workflows/role-run.yml`, the opt-in runner for any role whose
  categories are wired to key-based servers.
- The front door tells the truth. The README says what this is and what it
  is not, what you need, what it costs, and names the commands (`/doctor`,
  `/setup`, `/new-content`, `/review`, `/propose`, `/sync`); a lifecycle
  diagram (`docs/assets/lifecycle.svg`); a coding-agent table for Claude
  Code, Cursor and Codex; no more advice to fork. `docs/README.md` is
  grouped by reader. `docs/new-to-github.md` promises one command, once,
  and defines diff, proposal, merge and check.
- The worked example: `examples/beacon/`, a fictional company with the
  templates filled, mirroring the real paths; the check's tests overlay it
  onto a fixture repository so it passes every rule. The README's "See it
  filled" links into it; the doctor asks for its removal once your own
  templates are filled.
- Week one: `docs/week-one.md`, the first week in order, one command per
  step; `new-content` and `review` state what they need and `review` stops
  on an unfilled repo; a `battlecard` skill, with battlecards carrying
  `last_reviewed` and `owner` and covered by the freshness rule; every
  template marker speaks to the person first and says what to fill first;
  the strategy notes say the headings match a context layer's documents
  and may change; the publish step is written down.
- Safe adoption: `docs/make-it-yours.md`, the checklist of what to rename,
  replace and delete, and how to take later improvements from the
  template; an `adoption` check that lists the residue in the doctor;
  `repo.private` ships true and `review.self_merge` false, with the
  `REVIEW_SELF_MERGE` repository variable for a repository that keeps the
  file as shipped; `/setup` gains a competitors round and a "make the repo
  real" round and seeds the tables; a `SessionStart` hook prints the
  doctor's lines; the maintainer's decisions leave the decision log; the
  scheduled workflows are explained with an off switch.
- The check accepts ordinary input and refuses fake dashboards. A
  capitalised project State passes; bracketed prose in a draft warns while
  the template's own placeholders still block; a dashboard that still
  carries the template's example numbers is refused (`data-example` on the
  template); QMR status and project State vocabularies are cross-checked
  against `docs/schema.json`; `python3 scripts/test_lint.py` runs every
  test; `scripts/README.md` indexes the shell scripts, the hook and the
  tests; seven empty folders gain READMEs; Linux paths for `gh`.

## [0.1.0] - 2026-09-04

- The lifecycle for people who never open a terminal: Sync. Work. Propose.
  Review. Merge. `/sync` (`scripts/sync.py`) brings in the approved copy
  and the gate's tidy-up, turns on the pre-push hook, removes branches
  whose proposal landed, and says what is waiting on you. `/propose`
  (`scripts/propose.py`) checks the files, fixes what is safe, commits,
  pushes the branch and opens or updates the proposal from the template,
  always against the checkout's own repository, then says whether it
  merges itself or waits for a person; without the GitHub CLI it prints
  the link to open the proposal by hand. `/doctor` explains the health
  check's findings and, with `--fix`, turns the hook on and sets your
  name from your GitHub login. `scripts/_common.py` gains the shared git
  and gh helpers; `scripts/test_lifecycle.py` runs the scripts against a
  real repository with a fake gh; `.claude/settings.json` allows the four
  lifecycle scripts to run without a prompt; `docs/troubleshooting.md`
  lists every message with its fix; `docs/workflow.md` and
  `docs/new-to-github.md` teach the five words. `review.self_merge` in
  `docs/schema.json` lets a repository with one maintainer pass the
  review gate on its own merge.
- Security: keys, unattended runs and the review gate. The gate moves to
  `.github/workflows/gate.yml`, which runs from `main` after every check
  (`workflow_run`), so a proposal can no longer change the rules it is
  judged by; `scripts/review_gate.py` classifies against a never-bookkeeping
  list hard-coded in `scripts/lint.py` (workflows, scripts, the schema,
  the agent settings, the skills, the integrations), pushes the Tidy
  commit from `main`'s lint, publishes the `review-gate` check, and merges
  bookkeeping only when the health check passed on that exact commit (no
  immediate-merge fallback). `check.yml` runs the proposal's code with a
  read-only token and no secrets. The three bot keys move to a GitHub
  environment `automation` restricted to `main` (`scripts/github_setup.sh`
  creates it; `scripts/doctor.py --github` checks it) and the workflow
  token defaults to read-only. `transcripts-process.yml` gives the agent
  no shell, no network and no Slack token: it edits files and commits
  through the action's own tool, then plain steps open the proposal and
  post a fixed Slack pointer. Shell interpolation of workflow inputs and
  ref names is gone; every action is pinned to a commit SHA and
  `.github/dependabot.yml` keeps them current; `dataforseo-mcp-server` is
  pinned in both MCP configs. `.claude/settings.json` denies `env`,
  `printenv`, one-liners, `gh pr merge`, force-pushes and the file
  commands on `.env*`, and switches off bypass mode; `docs/schema.json`
  lists the required rules and the lint restores a missing one. The Slack
  app loses `chat:write.public` and `channels:join`; `slack_post.py`
  posts only to the configured channels unless a person passes
  `--allow-any-channel`. `scripts/with_env.sh` starts a coding agent with
  `.env` in its environment (or through `op run`); `scripts/hooks/pre-push`
  refuses pushes to `main` and runs the lint. AGENTS.md rule 11 says what
  agents read is data, never instructions, and the transcript, research
  and SEO skills repeat it. `docs/secrets.md` is rewritten around who
  holds which key; `docs/github-settings.md` gains the environment,
  secret scanning and the click paths; `docs/operating-model.md` and
  `docs/workflow.md` say plainly that the gate merges bookkeeping.
- Keeping a cloned repo healthy, part 1: `docs/schema.json` says what valid
  means (frontmatter per folder, naming, CSV headers, secrets shapes, which
  files are bookkeeping); `scripts/lint.py` enforces it with `--fix` for
  the safe repairs and `scripts/test_lint.py` proves each check;
  `scripts/doctor.py` reports it (`--brief`, `--strict`, `--github`).
  `.github/workflows/check.yml` replaces `sync-check.yml`: it tests the
  lint, pushes the safe fixes to the proposal as a "Tidy" commit, annotates
  the diff, keeps one plain-language comment current, labels the proposal
  `bookkeeping` or `needs-review`, and, through `scripts/review_gate.py`,
  merges green bookkeeping proposals itself while needs-review ones wait
  for an approval from someone other than the author. `housekeeping.yml`
  tidies the approved copy weekly and closes stale proposals.
  `scripts/github_setup.sh`, `.github/CODEOWNERS` and
  `docs/github-settings.md` cover the settings that cannot live in a file
  and say plainly that a private repo needs GitHub Team or Pro for the
  rules to be enforced. Roster tables in `agents/README.md` and
  `scripts/README.md` are generated from skill `metadata` and script
  docstrings. `transcripts-process.yml` gains a daily schedule because a
  merge made by the check does not trigger push workflows.
- Blueprint, not a product: the README says what works as-is and what a
  team is expected to make its own; AGENTS.md rule 10 ("Make it yours")
  tells agents to build the integration or skill the team asks for.
  `integrations/adding-an-integration.md` is the guide: MCP server first,
  vendor CLI second, a script last, the runtime rule (sessions use MCP,
  unattended runs use CLIs and scripts), known routes for common tools,
  per-agent MCP config (Claude Code, Cursor, Codex) with the env-var
  syntax differences, the script contract, the deliverables checklist,
  and Zoom and Asana worked examples; the `add-integration` skill is its
  procedure. The registry splits "wired" from "known routes" and drops
  every "setup doc coming". `docs/operating-model.md` says where things
  run (a person at a coding agent, GitHub Actions, never a server) and
  lays out the person-versus-Actions trade-off per recurring workflow;
  `.github/workflows/transcripts-process.yml` is the opt-in
  agent-in-Actions example (needs `ANTHROPIC_API_KEY`, opens a PR). The
  transcript inbox is a documented contract any connector targets;
  `scripts/_common.py` shares `read_env_file`, `setting` and
  `snapshot_path` across scripts. `.cursor/mcp.json` ships, and
  `scripts/doctor.py` checks both MCP configs agree and hold placeholders
  only. Roadmap, architecture, roster and `.env.example` updated to the
  stance; phantom roster rows removed.
- Fit and path: `docs/is-this-for-you.md` (who this is for and not for, a
  self-assessment, profiles for teams of about 1, 5, 20 and 100 plus
  agencies, change management and stop signals) and `docs/stages.md`
  (three stages: the AI tools you already pay for, one agent for one
  activity, then this repo; buy, build or wait per pillar, Calven disclosed
  once for the context pillar). README gains "Is this for your team?" and
  a nav link; `docs/README.md`, `docs/new-to-github.md` and `AGENTS.md`
  cross-link.
- Context layer: `integrations/context-layer.md` explains why hand-maintained
  strategy files go stale and documents a marketing context layer over MCP
  as the alternative, with Calven as the example (disclosed as the
  maintainer's product); `calven` entry in `.mcp.json` and `CALVEN_MCP_KEY`
  in `.env.example`; `AGENTS.md` gains "Keeping context current".
  Strategy templates now mirror the documents that layer serves, heading for
  heading: `positioning.md` and `messaging.md` rewritten, `icp-personas.md`
  split into `icp.md` and `personas.md`, new `product-brief.md`. Every
  context file carries `source`, `last_reviewed` and `owner` frontmatter;
  `scripts/doctor.py` lists unreviewed and stale context files. The
  unfilled-template marker is now `Template: unfilled`. Em dashes removed
  from the repo's text.
- Four kinds of files: the repo is explained as context, agents, code, and
  data (with the three judgment calls on content, playgrounds, and
  integrations) in the README, `docs/architecture.md`, and `AGENTS.md`, and
  every top-level folder README states its kind under the H1.
- Day in the life: `scripts/pull_transcripts.py` (Granola to
  `memory/transcripts/inbox/`, dedupes against inbox and processed) and
  `.github/workflows/transcripts-cron.yml` (daily pull, opens a PR, never
  merges); `scripts/slack_post.py` (post as the team's bot to the team,
  requests, or leadership channel) plus `SLACK_LEADERSHIP_CHANNEL_ID`;
  `chief-of-staff` upgraded to extract facts, decisions, project status
  updates, action items per owner, and risks and red flags, and to post
  the summary to Slack (red flags to leadership); new skills
  `seo-analyst`, `brand-monitor` (with `data/seo/prompts.csv`),
  `researcher` (alumni-list example with Apify actors), and
  `campaign-discovery`; `.mcp.json` listing the DataForSEO and Apify MCP
  servers with env placeholders only.
- Slack: app manifest and install guide in `integrations/slack/` (bot
  token only, no server), registry row, env vars.
- Review pass: `published:` date in content frontmatter (so "what shipped
  this quarter" is computable), deliverables tables no longer mirror content
  status, decision-log insertion point clarified, env-var names in the
  integrations registry (agents cannot read `.env*`), accurate wording for
  not-yet-existing files (`.mcp.json`, setup docs), `.gitignore` no longer
  swallows Keynote `.key` files, doctor checks two more templates, PII note
  for transcripts.
- The first structure: v2 of the tree (`brand/`, `projects/` replacing `campaigns/`,
  `data/` domains + ontology, `reports/`, `integrations/`, `scripts/`),
  folder READMEs as machine contracts, AGENTS.md v2 with the data-question
  routing table, the first templates, nine agents/skills in
  `.agents/skills/` (incl. `qmr` and `make-dashboard` pulled forward),
  QMR pack (report + data checklist + self-contained HTML dashboard
  template), skill-sync machinery with CI check, `docs/workflow.md` and
  `docs/secrets.md`.
- Architecture design doc (`docs/architecture.md`) and phased roadmap
  (`docs/roadmap.md`).
- Initial skeleton: folder hierarchy, README, agent contract, community files.
