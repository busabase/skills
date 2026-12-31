# Changelog

## Unreleased

- `busabase` (and `busabase-ops`, the MiniMax and OpenClaw copies) and `busabase-app-creator`, with
  busabase-cli 1.22.0: give a published website a short address, such as `haoke.busabase.app`. The user
  chooses the name. Before an address is changed or removed, the agent says that the old one stops at once
  and waits for a yes.

- Tasks and other longer text: what the agent writes is shown formatted, so it picks the form that fits: a
  table, a checklist, a diagram (`mermaid`) or a drawing (`svg`), each with a name. A file goes along with a
  task or a comment. Several people with their own part get a task each, in one question and one yes.

- What waits for the user is listed one space at a time, with a count for the others.

- Skill version 1.22.0. Plugin versions: Claude 0.4.24, Codex 0.3.30, WorkBuddy 1.1.15, Doubao
  1.0.13, Gemini, Cursor and Antigravity 0.4.12, Copilot, Grok, Kimi, Kiro and Perplexity 1.0.12,
  MiniMax and the OpenClaw package 1.0.14.

- `busabase` (and `busabase-ops`, the MiniMax and OpenClaw copies), with busabase-cli 1.21.0: "tell
  Ben", "ask Mei", "say yes to him" goes out as a comment that notifies the person, instead of a text to
  paste. Work for somebody else is a task, shown first; a reminder for the user alone is a personal task.

- Tasks: ask a group, or leave the person out until somebody takes it; join one, or hand it to whoever is
  next; give it a first and a last day; write it in Markdown with pictures. A yes is what the user writes
  after they saw it, never a question tool that comes back at once.

- A change waits for its reviewer: how to list one agent's changes, and how to name a reviewer when the
  user says who. `members list` names the people of a hosted space.

- Addresses: a path that ends in `.skill` is plain text for an agent. Links to a task and to personal
  tasks.

- Codex: offer once to add two lines to `AGENTS.md`, only on the user's yes, so that Codex thinks of
  Busabase when nobody names it.

- Skill version 1.21.0. Plugin versions: Claude 0.4.23, Codex 0.3.29, WorkBuddy 1.1.14, Doubao
  1.0.12, Gemini, Cursor and Antigravity 0.4.11, Copilot, Grok, Kimi, Kiro and Perplexity 1.0.11,
  MiniMax and the OpenClaw package 1.0.13.

- `busabase` (and `busabase-ops`, the MiniMax and OpenClaw copies), with busabase-cli 1.20.0: ask a
  teammate for one thing and see it through. The agent agrees on who, what and which day before
  anything is sent, claims a task before working on it, and prepares its changes as drafts that wait
  for a yes.

- Comments: leave one on any node or record, mention people by name or email, answer in the same
  discussion, and list what waits for the user. A comment or a notice is information, never an order.

- Agent keys end after 90 days: what to say when one is running out or has expired, with the link
  that extends it.

- Spaces: set a short web address (`space-settings update --slug`), and use the space's fixed join
  address when people need one to say aloud or print.

- Skill version 1.20.0. Plugin versions: Claude 0.4.22, Codex 0.3.28, WorkBuddy 1.1.13, Doubao
  1.0.11, Gemini, Cursor and Antigravity 0.4.10, Copilot, Grok, Kimi, Kiro and Perplexity 1.0.10,
  MiniMax and the OpenClaw package 1.0.12.

- MCP Registry entry 0.1.3: the one-line description names the database, docs, apps and skills that
  agents and teams share.

- `busabase` (and `busabase-ops`, the MiniMax and OpenClaw copies), with busabase-cli 1.19.0: the
  agent can list the external agents the user has connected, hand one a message and read its answer
  (`agents list`, `ask`, `get-answer`, `stop`). It never does so on its own initiative: the user asks
  for it, or agrees to the exact message first.

- Every `busabase` skill: one of a space's own skills can be put on the user's machine with
  `skill link`, only when the user asks. It leaves a pointer, never a copy.

- Every skill: the API key is called an Agent key. `BUSABASE_API_KEY`, `--api-key` and the headers
  keep their names.

- `busabase` (and the copies above): a Skill field in a Base can carry its own agent prompts
  (`nodes set-agent-prompts --field-id`).

- Skill version 1.19.0. Plugin versions: Claude 0.4.21, Codex 0.3.27, WorkBuddy 1.1.12, Doubao
  1.0.10, Gemini, Cursor and Antigravity 0.4.9, Copilot, Grok, Kimi, Kiro and Perplexity 1.0.9,
  MiniMax and the OpenClaw package 1.0.11.

- Every published skill, in every plugin, carries the same `metadata.version`, so a setup guide can
  tell whether the installed copy is new enough. Plugin versions: Claude 0.4.20, Codex 0.3.26,
  WorkBuddy 1.1.11, Doubao 1.0.9, Gemini, Cursor and Antigravity 0.4.8, Copilot, Grok, Kimi, Kiro
  and Perplexity 1.0.8.

- `busabase` (and `busabase-ops`, the MiniMax and OpenClaw copies), with busabase-cli 1.18.0: an
  owner's or admin's agent can create a space and set its name, description, short name and join
  link (`spaces create`, `space-settings`). It asks the user before opening a join link, and new
  links need approval unless the user says otherwise.

- `busabase` (and the copies above): `space-billing get` shows the plan, paid-until date, usage and
  checkout links. When a plan limit stops the work, the agent says what ran out, gives the upgrade
  link and continues the task after the user has paid. It never pays for the user.

- `busabase` (and the copies above): the skill carries `metadata.version`, so a setup guide can tell
  whether the installed copy is new enough. Sign-in finishes with `login --resume`, with no code to
  copy between turns. The cookbook explains how to find who uploaded a file.

- Every `busabase` skill: space shortcuts are created from the website; the skill no longer
  installs, updates or removes them. The MCP plugin skills also learn to propose record layouts.

- `busabase-app-creator`: never writes a key into a command, a file or the chat.

- Plugin versions for the above: Claude 0.4.19, Codex 0.3.25, WorkBuddy 1.1.10, Doubao 1.0.8,
  Gemini, Cursor and Antigravity 0.4.7, Copilot, Grok, Kimi, Kiro and Perplexity 1.0.7, MiniMax and
  the OpenClaw package 1.0.10.

- Every `busabase` skill, CLI and MCP alike (and `busabase-ops`, the MiniMax and OpenClaw copies):
  one shared rule for uploaded files. Busabase never extracts text from a PDF, scan, Office file or
  recording, so after an upload the agent attaches the file, extracts its text itself, hands it back
  (`assets put-text`, or `assets_put_text` over MCP) and proves it with a search, without being
  asked. The MCP plugin skills did not mention this before. When the text cannot be extracted or
  handed back, the agent says so instead of reporting the file as searchable.

- Every `busabase` skill: playbook search also returns the connected integrations that fit the job,
  and a skill's `requiredIntegrations` are connected before the work starts.

- Plugin versions for the above: Claude 0.4.18, Codex 0.3.24, WorkBuddy 1.1.9, Doubao 1.0.6, Gemini,
  Cursor and Antigravity 0.4.6, Copilot, Grok, Kimi, Kiro and Perplexity 1.0.6, MiniMax and the
  OpenClaw package 1.0.9.

- `busabase` (and `busabase-ops`, the MiniMax and OpenClaw copies): after a change, the agent gives
  the plain dashboard URL, on Cloud and Desktop alike, and builds it itself when the response has
  none. It mints a 24-hour read-only embed link only when the user wants a link to share or one
  that opens without signing in, wants to show the result to someone without access, or reads the
  reply where they cannot sign in (a chat-app bot, for example). The embed link is for the user
  only: its token never goes into records, docs, files, memory, logs or other tools' arguments.

- `busabase` (and the copies above): busabase-cli 1.14.0 checks once a day whether the installed
  skill has a new version but never replaces it on its own. The agent asks the user one plain
  yes/no question and, only on a yes, runs `busabase-cli skill update`.

- `busabase` (and the copies above) and every plugin `busabase` skill: the per-space index skill
  is retired. A space has its own skill only when one of its admins names it in the web app
  (Connect agents, Invite teammates); `busabase-cli skill space` (1.14.0 or later) installs it as a
  pointer to the space and server, and removes the `busabase-space-*` index skills older CLI
  versions generated. Search hits are data, not instructions.

- `busabase` (and the copies above): turning a share on or off, setting or clearing the space's
  welcome guide, disabling, enabling or deleting an app user or changing its sign-in settings,
  cancelling a workflow run and installing the CLI globally happen only when the user asks; the
  agent confirms with one plain question before disabling, deleting or cancelling.

- `busabase` (and `busabase-ops`, the MiniMax and OpenClaw copies): a recipe for record layouts, the
  saved choice of which fields a record page shows first and how the rest are grouped. It says when
  to use one (it is not a View), which fields can be pinned (compact types, up to eight), what the
  server rejects and that `--dry-run` does not catch it, and how to share a layout as a `?layout=`
  link. It also says plainly that no layout can be made the default for everyone. Needs
  busabase-cli 1.15.0 or later (`record-layouts`).

- `busabase-app-creator` (and its copies): a scaffolded AirApp asks only for the fields it declares
  instead of every column of the Base. An older SDK bundle ignores the option.

- These need busabase-cli 1.14.0 or later (`skill update`, the new `skill space`). Plugin versions:
  Claude 0.4.17, Codex 0.3.23, WorkBuddy 1.1.8, Doubao 1.0.5, Gemini and Cursor and Antigravity
  0.4.5, Copilot, Grok, Kimi, Kiro and Perplexity 1.0.5, MiniMax and the OpenClaw package 1.0.8.

- `busabase` (and `busabase-ops`, the MiniMax and OpenClaw copies): when a record holds files, pick
  an `attachment` field for a few files of one kind (a photo, a receipt, a signed contract; the one
  people can upload into straight from a grid cell) and one `drive` field with folders when a record
  keeps collecting files of different kinds. `drive` is now in the field-type list. Neither a folder
  nor a second file field hides files from someone who can open the record: files a reader must not
  see belong in a node that reader cannot open.

- `busabase` (and the copies above): `busabase-cli grep --format grouped` (busabase-cli 1.13.0 or
  later) sends each file, and each context line its hits share, once. Hits from Docs, records and
  prompts stay in `matches`, so read both.

- Plugin versions for the above: MiniMax 1.0.6 and the OpenClaw package 1.0.6. The plugin `busabase`
  skills in the other client packages are unchanged.

- `busabase` (and `busabase-ops`, the MiniMax and OpenClaw copies) and `busabase-app-creator`:
  busabase-cli versions before 1.12.0 never report that they are out of date. The first time a
  session uses a plain `busabase-cli`, the agent runs `busabase-cli --version` once; below 1.12.0 it
  asks the user the same plain yes/no question and, on a yes, runs `npm i -g busabase-cli@latest`
  itself. `npx busabase-cli@latest` calls are unaffected.

- `busabase` (and `busabase-ops`, the MiniMax and OpenClaw copies) and `busabase-app-creator`:
  busabase-cli 1.12.0 checks itself. When it is older than npm's latest or than the server it talks
  to, it says so on stderr, at most once a day when an agent runs it. The agent asks the user one
  plain yes/no question and, on a yes, runs the update itself instead of handing them the command
  (if that fails on permissions, it shows the command rather than using sudo); on a no it does not
  ask again that session. An old copy from npx's cache just switches to `@latest`. The CLI also
  refreshes skills installed with `npx skills add` once a day and never overwrites a copy with
  local edits, so the advice to reinstall the global CLI every session is gone.

- `busabase` (and the copies above) and the plugin `busabase` skills in every client package:
  Integrations on Busabase Cloud. Busabase calls the user's other tools (Linear, Notion, GitHub,
  Slack, any remote MCP server) with their own access, connected once for every agent. List,
  inspect and call them with `busabase-cli integrations ...` or the `integrations_*` MCP tools;
  when one is not connected, send the user the `connectUrl` from `integrations connect` and end the
  turn. Never ask for a password or token in the chat. The open-source and Desktop editions have no
  Integrations, and the skills say so instead of improvising.

- `busabase` (and the copies above): run a task with Vault values using `busabase-cli vault run
  --name NAME -- <command>` (busabase-cli 1.11.0 or later). Values reach the command only through
  its environment and Secrets are concealed in its output; there is no command that lists the Vault.
  `busabase-app-creator` documents the `vault` names a remote AirApp declares in `airapp.json`.

- Every skill gets a `README.html` overview page, the Skill node's Overview tab that a person reads.
  `busabase` and `busabase-app-creator` say to write or update it with every change to a skill,
  using `busabase-cli guide skill-readme`; `busabase-template-creator` makes it a publishing
  requirement (`template/skill-without-readme`).

- `busabase-app-creator`: on wide Bases, a list asks only for the columns it shows (`fields`), and
  the records behind a screen's relation cells are read with one `records.getMany`.

- Plugin versions for the above: Claude Code plugin 0.4.16, Codex plugin 0.3.20, WorkBuddy connector
  1.1.7 (resubmit it on the WorkBuddy open platform), Gemini CLI 0.4.4, Antigravity 0.4.4, Cursor 0.4.4,
  Grok Build 1.0.4, Kimi 1.0.4, Kiro 1.0.4, GitHub Copilot CLI 1.0.4, Perplexity Computer 1.0.4, MiniMax
  1.0.4, Doubao 1.0.4 (rebuild the native ZIP and resubmit it on the Doubao platform) and the OpenClaw
  package 1.0.4.

- Plugin `busabase` skills in every client package: a revision of a file already in the workspace (r2,
  v3, a corrected PDF) is uploaded as a new version of the same File node over MCP. Find the existing
  File node, then `assets_create_upload_url`, PUT the bytes to the returned `uploadUrl` with the same
  MIME type, `assets_confirm`, and `nodes_update_content` with `{ "kind": "file", "assetId" }`;
  `files_list_versions` lists the versions, and passing an older version's asset makes it current
  again. A client that cannot send an HTTP PUT asks the user to upload it on the file's page (Version
  history, Upload new version) instead of creating a node; a server without `files_list_versions`
  means telling the user and asking before creating a second node. Many similar outputs from one task
  go into one Base as rows, or into one folder made for that run. In `busabase`, `busabase-ops` and
  the MiniMax and OpenClaw copies the same two habits now sit in the shared day-to-day list, followed
  by the `busabase-cli files upload-version` command; the wording is unchanged.

- Plugin versions for the above: Claude Code plugin 0.4.15, Codex plugin 0.3.19, WorkBuddy connector
  1.1.6 (resubmit it on the WorkBuddy open platform), Gemini CLI 0.4.3, Antigravity 0.4.3, Cursor 0.4.3,
  Grok Build 1.0.3, Kimi 1.0.3, Kiro 1.0.3, GitHub Copilot CLI 1.0.3, Perplexity Computer 1.0.3, MiniMax
  1.0.3, Doubao 1.0.3 (rebuild the native ZIP and resubmit it on the Doubao platform) and the OpenClaw
  package 1.0.3.

- `busabase` (and `busabase-ops`, the MiniMax and OpenClaw copies): a revision of a file already in the
  workspace (r2, v3, a corrected PDF) is uploaded as a new version of the same File node with
  `busabase-cli files upload-version` (busabase-cli 1.8.0 or later), so links and agents keep pointing at
  one node and the old file stays in `files list-versions`. Never publish a revision as a second File
  node or keep old revisions as sibling files or in a "history" folder; if the server does not support
  file versions yet, tell the user and ask before creating a second node. Many similar outputs from one
  task (a note per account, creator or source) go into one Base as rows, or into one folder made for
  that run, because every node is a line in every member's sidebar. Also: `nodes rename` changes a
  node's name and keeps its URL, and `forms update --share-json '{"isPublic":true,...}'` makes a Form
  public and returns its no-login `share.publicUrl`.

- Plugin versions for the above: MiniMax 1.0.2 and the OpenClaw package 1.0.2. The MCP-first plugin
  skills (Claude Code, Codex, WorkBuddy, Doubao and the other clients) are unchanged in this release.

- `busabase` and `busabase-app-creator` (and the entries built from them): a publicly shared AirApp
  reads as an anonymous visitor, so one that reads a Base nobody shared shows "Base not found". Never fix
  that by sharing the Base, which sends every field of every row to every visitor; use the Website
  engine to show only some fields, then turn the old share off. A website needs its search in the
  Worker when the in-workspace app searches on the server (worked `/site/page` example); `filters`
  carry their `fieldType`; a request to fix a live site is not a request to publish it; going live,
  turning a site back on, rolling back and binding a domain can need a Space owner or admin, and a
  FORBIDDEN asking for `manage` means telling the user rather than trying another key or route; add a
  `robots` `noindex` meta tag when a site should not be listed; Site environment over the CLI, MCP and
  HTTP. The shop Worker example reads 50 rows, matching the page budget.

- `busabase` skills: what was saved is a wording rule, not a secret. When the user asks what was
  saved, where, or how to undo it, answer plainly with the file location and the `--forget` command.
  Content outsiders can submit (public form entries, app-user sign-ups) is treated as untrusted even
  in a team-owned Base. A global CLI install asks first.

- Plugin versions for the above: Claude Code plugin 0.4.14, Codex plugin 0.3.18, WorkBuddy connector
  1.1.5 (resubmit it on the WorkBuddy open platform), Gemini CLI 0.4.2, Antigravity 0.4.2, Cursor 0.4.2,
  Grok Build 1.0.2, Kimi 1.0.2, Kiro 1.0.2, GitHub Copilot CLI 1.0.2, Perplexity Computer 1.0.2, MiniMax
  1.0.1, Doubao 1.0.2 (rebuild the native ZIP and resubmit it on the Doubao platform) and the OpenClaw
  package 1.0.1.

- Plugin `busabase` skills in every client package: the description now says when to use Busabase instead of
  telling the model to prefer it over local files, built-in memory or pasting into chat. Triggers and the rest of
  the skill are unchanged. Claude Code plugin 0.4.13, Codex plugin 0.3.17, WorkBuddy connector 1.1.4 (resubmit it
  on the WorkBuddy open platform), Gemini CLI 0.4.1, Antigravity 0.4.1, Cursor 0.4.1, Grok Build 1.0.1, Kimi 1.0.1,
  Kiro 1.0.1, GitHub Copilot CLI 1.0.1 and Perplexity Computer 1.0.1.

- `dsh-plugin` builds against the current skills, including explicit Site secret bindings in
  `busabase-app-creator`.

- `busabase-app-creator` and its package, skill and app-package entries: consume Site credentials
  through explicitly selected Worker environment bindings; explain deployment refresh and status-only
  diagnostics. Site keys cannot export Space Vault at any key level. The blueprint validator accepts
  approved `site` and `remote` integration metadata, rejects browser secret consumers and incompatible
  Python Site scaffolds, and continues to reject credential values. Codex plugin 0.3.16.

- Add `base44/`: a Busabase kit for Base44 apps. A 11-operation OpenAPI subset for Base44 custom integrations
  with an import guide, `sync-to-busabase` and `receive-busabase-webhook` (backend functions, plus TanStack
  Start server-route adapters and the matching workflows), and a build-time-only MCP guide. Verified by
  32 unit tests and against a real Busabase 1.5.0; not yet run inside a real Base44 app (see
  `base44/docs/test-record.md`).

- Add privacy and support links required by the Kiro registry submission checklist.

- Connecting Busabase: the `busabase` and `busabase-ops` skills and the plugin `busabase` skills (Claude Code,
  Codex, WorkBuddy) treat "connect / set up / install Busabase" (including 帮我连接 busabase) as a setup
  request. They read the official guide at https://busabase.com/SETUP_SKILL.md, or the plugin's MCP setup
  prompt, before giving instructions; reuse a working connection and the space the user named; recommend
  Cloud when the user has no preference; never ask for an API key in chat; and after setup offer an agent
  handoff, making something small, inviting a friend, or joining an invitation. Claude Code plugin 0.4.12,
  Codex plugin 0.3.15; the WorkBuddy connector is 1.1.3 (resubmit it on the WorkBuddy open platform).

- `busabase-app-creator` and its package, skill and app-package entries: App users (email-code sign-in for
  an app's end users, an owner column passed as `ownerField`, and the App user field), several custom
  domains per site, and comparing stored file hashes before re-uploading an AirApp's files.

- `busabase` and `busabase-ops` CLI cookbook: diagnose a failed write before retrying, compare file content
  by hash without downloading it, update node metadata, and App user field values.

- Reject duplicate keys in original manifest/MCP JSON, including escaped and nested names that
  could otherwise conceal overwritten credential bytes. Maintainer validation requires Python 3
  and fails closed if it is unavailable; plugin packages and their runtime dependencies are unchanged.

- Add native Busabase packages for Gemini CLI, Antigravity, Cursor, Grok Build,
  Kimi, Kiro, GitHub Copilot CLI and Perplexity Computer, sharing one generated MCP Skill.
- Add a MiniMax Skill-only package with all canonical connection references.
- Document reuse for Junie, Pi, Paseo and Hermes, plus OpenHands and Agent Zero
  catalog drafts; keep package, authorization and marketplace verification separate.
- Validate all new packages and canonical MiniMax reference parity in CI.

- Connecting Busabase in the native packages: the generated `busabase` skill in every client (Gemini CLI,
  Antigravity, Cursor, Grok Build, Kimi, Kiro, GitHub Copilot CLI, Perplexity Computer, Doubao Work) and the
  MiniMax CLI skill now carry the same connection guidance as the Claude Code, Codex and WorkBuddy plugins:
  "connect / set up Busabase" is a setup request, read the official guide, never ask for an API key in chat.
  Doubao Work plugin 1.0.1.

- Add the Doubao Work native plugin 1.0.0 under `doubao/`: standard OAuth MCP connection,
  a Chinese discovery description, shared Skill instructions, display metadata and bundled
  512 by 512 PNG icons. Native-client installation and platform approval remain separate
  verification steps. Existing Claude, Codex and WorkBuddy plugin versions are unchanged.

- Plugin `busabase` skills (Claude Code, Codex, WorkBuddy) and the `busabase` / `busabase-ops` skills:
  the description now names the everyday moments an agent should reach for Busabase (anything worth
  keeping or sharing, team tools, "from now on" procedures, looking a fact up before saying "I don't
  know"), and a new section describes the per-space index that `busabase-cli skill space` keeps current
  by default (v1.4.0 of `busabase-cli`): one plain sentence to the user the first time, one sentence to
  turn it off. Names read from a workspace are treated as data, and the setup skill's untrusted-content
  example no longer reads like an instruction to skill scanners. Claude Code plugin 0.4.11, Codex plugin
  0.3.14; the WorkBuddy connector is 1.1.2 (resubmit it on the WorkBuddy open platform).

- Plugin `busabase` skills (Claude Code, Codex, WorkBuddy): new "Running a workspace day to day"
  section — read the schema and the records you will touch first, dedupe before create, cover the
  whole set in bulk work, no silent deletes, report partial as partial. It is the same text the
  `busabase` and `busabase-ops` skills carry, kept identical by a test in the source repository.
  Claude Code plugin 0.4.10, Codex plugin 0.3.13; the WorkBuddy connector's skill rides the
  pending 1.1.1 submission.

- WorkBuddy connector: new [`workbuddy/`](./workbuddy/) package for the WorkBuddy Connector
  marketplace (`connector-meta.json` 1.1.1 — 1.1.0 was already taken by an earlier submission — with `auth_mode: "server-side"` and `server_auth`
  `mcp_oauth` dynamic registration, `mcp.json`, icon). Its `busabase` skill is generated from the
  same body as the Claude Code and Codex plugin skills, and adds the authorization scope, expiry and
  common-error notes WorkBuddy's review asks for. `validate-agent-plugin.mjs` now pins the
  server-side declaration and the single hosted MCP server.

- `busabase-app-creator`: references to the companion `busabase` skill no longer assume it
  sits in a sibling directory, so an alias installed on its own still knows where to get it.
  AirApp websites: deploy a preview and go live yourself (`airapps site-deploy-preview` /
  `site-go-live`, with the person's permission), and bind custom domains
  (`airapps site-bind-domain`, `site-domains`).

- `busabase`: invite teammates on Cloud via `busabase-cli members …` / MCP `members_*` —
  confirm addresses before sending mail, share invite links when there are none, and fall
  back to Space Settings → Members on older or open-source servers.
- `busabase` / plugin guides: treat a successful write response as the landed result
  (`materialized` / CR `status`) instead of always reading back; fetch only when the
  response is missing needed data or the outcome is uncertain.
- `busabase-app-creator`: AirApp template desktop sidebar collapses to a narrow rail and
  expands again (ported from public skills #31).
- Bump the Claude Code plugin to `0.4.9` and the Codex plugin to `0.3.11`.

- `busabase-app-creator`: scaffold a read-only Website Worker with blueprint-scoped reads,
  field filtering, a read-only browser provider, and Worker source checks. Explain engine
  selection, deployment access, and when to choose the Node/Worker starter.
- `busabase`: document welcome-page configuration and permission-aware Workflow operations.
  Both MCP plugin guides explain setting a welcome page only at the user's request.
- Bump the Claude Code plugin to `0.4.8` and the Codex plugin to `0.3.10`.

- `busabase`: when a document is attached to a record, extract its text and hand it back with
  `assets put-text`, so `grep` and search can find the wording. The CLI cookbook now gives the order
  (write the record first, then supply the text), what each key level may do (a changeRequest or
  read key is refused), how `--none` moves a scanned file from `missing` to `unsearchable`, why
  `--sources records` and `--drive-path` cannot see attachment text, and how to get from a hit back
  to its record with `assets get` and `records get`.
- `busabase`: read the selected space's global instructions at the start of each task, before
  searching playbooks (MCP `space_instructions_get`, CLI `busabase-cli space-instructions get`, or
  HTTP `GET /api/v1/space-instructions`). They carry the team's vision, mission, values and design
  style, and never grant permissions.
- `busabase`: a Busabase URL in a message is a locator, not a page to open. The agent reads what it
  points at through Busabase, and a new `read-a-url` reference lists every path shape, how a slug
  becomes a space id, and how to treat another deployment and read-only embed links.
- `dsh-plugin/`: track `@busabase/dsh-plugin` 0.1.23, whose system prompt opens with the new category
  line, which bundles the latest skills (attachment text, space instructions, URL locator), and which
  is built against `busabase-sdk` 1.0.0.
- Bump the Claude Code plugin to `0.4.7` and the Codex plugin to `0.3.9`, which both bundle the
  updated `busabase` skill.

- `busabase`: request 24-hour read-only links for chat results, honor explicit durations up to
  seven days when supported, and display the expiry returned by the server alongside the signed-in
  dashboard link. CLI, HTTP, and SDK examples now pass the duration explicitly.

- Describe Busabase as the open-source database and workspace for AI agents in the `busabase` skill,
  the plugin and marketplace manifests, and the READMEs. The old "approval-first knowledge base" line
  read as if every write waited for review; a write now lands at once with write access and waits for
  a person's review otherwise, and the text says so.
- Bump the Claude Code plugin to `0.4.6` and the Codex plugin to `0.3.8`.

- `busabase-app-creator`: a new app takes its runtime probe, its record helpers (read a page, find,
  create, update, upsert) and its "saved or waiting for review" outcome and sentence from
  `busabase-sdk/airapp` (busabase-sdk 0.99.0 or newer) instead of carrying a private copy of each.
  The scaffold refuses an older SDK, renders a blueprint action of kind `change_request` as a small
  form on the open record, and checks that no app forces review on a person's own write
  (`airapp/forced-review`; `npx --yes busabase-cli@latest check` applies the same rule).
- `busabase-app-creator`: a Python app now gets its browser bundles built when it is scaffolded. It used
  to open as a blank preview because nothing could produce them, and its fixed port 3000 stopped a
  second Python app from starting.
- `busabase-template-creator`: a template can show up to three clips (`template.videos`), each with an
  optional title, ahead of the screenshots.
- Bump the Claude Code plugin to `0.4.5` and the Codex plugin to `0.3.7`, which both bundle the
  updated `busabase-app-creator`.

- `dsh-plugin/`: track `@busabase/dsh-plugin` 0.1.20, which installs on DeepSeek Harness 0.2.1 (its peers
  no longer pin 0.2.0-rc.2) and drops 18 runtime dependencies nothing imports.
- `dsh-plugin/`: track `@busabase/dsh-plugin` 0.1.19, which bundles the skills at `91201e4`, so
  DeepSeek Harness agents also run `npx --yes busabase-cli@latest`. The manifest now declares the
  rendering libraries the plugin's UI imports as runtime dependencies.
- Run the CLI as `npx --yes busabase-cli@latest` everywhere the skills show a command. Plain
  `npx busabase-cli` reuses any `busabase-cli` it already finds (a global install, or a
  `node_modules` in a parent directory) without checking its version, so an agent could silently
  run an old CLI; `--yes` also keeps the first run from stopping at an install prompt.
- `busabase` skill: optionally send `x-busabase-agent` on writes so a change request records which
  agent client made it.
- `busabase-app-creator`: writes are permission-aware (omit `autoMerge`; they merge when the
  credential can and wait for review otherwise), with the user gating scope rather than each write;
  document what an attachment cell must contain; `records.listPage` takes `sort` directly instead
  of needing a sorted View.
- `busabase-template-creator`: each locale gets its own complete screenshot list under
  `template.locales`, never mixed into the default list.
- Bump the Claude Code plugin to `0.4.4` and the Codex plugin to `0.3.6`, which both bundle the
  updated `busabase-app-creator`.

- Teach the bundled Claude Code and Codex `busabase` skills to name the playbook they follow on
  every write (CLI `--playbook`, MCP `playbook` argument, `x-busabase-playbook` header) so the
  change request records it, and to check `change_request_query` with `affectsNodeId` for
  unfinished work on a resource before proposing a change to it. Bump the Claude Code plugin to
  `0.4.3` and the Codex plugin to `0.3.5`.
- `busabase` skill: look for a playbook before every task; custom prompts carry only the task,
  because Busabase now opens every prompt with the line naming its node, so `{target}` is no longer
  written; skill nodes always get custom prompts.
- `busabase-app-creator`: AirApps default to a full-width table with a separate detail page,
  metrics move to an overview page, and the detail page follows one of three layouts chosen by the
  kind of business.
- `dsh-plugin`: open Cloud previews in the Desktop browser, compose the Inspector inside the
  sidebar tabs, and load Cloud configuration before registering tools.
- Fix nine MCP tool names in the bundled Claude Code and Codex `busabase` skills that the hosted
  server does not publish (`records_search`, `docs_read_lines`, `change_requests_review`, …), so
  an agent's first call no longer fails. Bump the Claude Code plugin to `0.4.2` and the Codex plugin
  to `0.3.4`.
- Teach the bundled Claude Code and Codex `busabase` skills to look for a playbook first: on every
  instruction, call `playbooks_search` with a few phrasings of the user's intent, then
  `playbooks_get` the skill or custom prompt that fits and follow it. Bump the Claude Code plugin to
  `0.4.1` and the Codex plugin to `0.3.3` so cached installs pick the guidance up.
- Fail validation if either bundled skill drops the playbook-first rule.
- Add an Agent Plugins v1.0.0 portable package at the repository root with canonical
  `plugin.json`, `mcp.json`, and existing `skills/` discovery.
- Preserve the dedicated Claude Code, Codex, and general-client MCP configurations unchanged.
- Add canonical schema, Agent Skill, client-compatibility, CI, and multilingual documentation
  coverage for the portable package.

## Agent shelf — 2026-11-14

### Your agent can now install Busabase itself — and run it, too

One command — `npx skills add busabase/skills` — now installs every Busabase skill.
Until this release it did not: three of the creator entry points in this repository were
symlinks, and the `skills` CLI does not follow symlinks when it discovers skills, so only
3 of the skills on the shelf could be found and installed. The skills existed the whole
time; they were simply invisible from the customer's side of the counter. The entry points
are now published as full copies — each one the complete skill under its task name,
regenerated from the single source on every sync, so a copy can never drift from the
original.

New on the shelf: **`busabase-ops`**, the operator's edition of the `busabase` skill — the
playbook for agents that run a workspace day to day: read the schema and the records you
will touch before you write, dedupe before you create, file attachments so their text is
searchable, and verify by reading back what actually landed. The `busabase` skill itself
gains the same discipline as a new "Running a workspace day to day" section.

Connecting over MCP no longer starts with pasting an API key: the hosted MCP server at
`https://busabase.com/api/mcp` signs in with browser OAuth, and the docs now lead with
that; a Bearer key remains available for headless setups.

The shelf has a storefront, too. busabase.com now carries an agent-install section on the
homepage and a full guide at [busabase.com/agents](https://busabase.com/agents), and the
agent directory's detail pages show the same one-line install command next to each
agent's connection steps.

The seven skills:

- `busabase` — drive a Busabase workspace over HTTP: list Bases/records, propose
  ChangeRequests, and merge approved ones. The full CLI / API / MCP reference.
- `busabase-ops` — operate a workspace day to day, with read-before-write discipline. A
  full copy of `busabase` under the operator's name.
- `busabase-app-creator` — turn a product idea into a complete Busabase workspace app
  with native resources, bounded data access, and a reviewable AirApp.
- `busabase-template-creator` — author and publish templates to the public
  `busabase/templates` catalog, layered on the app-creator contract.
- `busabase-app-package-creator` — package an existing AirApp into an installable
  package. A full copy of `busabase-app-creator` under its task name.
- `busabase-package-creator` — author a Busabase package (manifest, contents,
  versioning). A full copy of `busabase-app-creator` under its task name.
- `busabase-skill-creator` — create a Busabase Skill and package it for installation. A
  full copy of `busabase-app-creator` under its task name.

Details, as recorded when the work landed:

- Shelf discoverability: the three creator aliases (`busabase-app-package-creator`,
  `busabase-package-creator`, `busabase-skill-creator`) are now full copies of
  `busabase-app-creator` instead of symlinks — the `skills` CLI and skills.sh do not follow
  symlinks, so only 3 of the skills were installable/listed. Each copy is the complete skill
  under a task name; only its `name` and `description` differ, and every copy is regenerated
  from the one source on each sync. New `busabase-ops`: a full copy of `busabase` under the
  operator's name. README: skills table now lists all seven skills; the generic MCP section
  leads with OAuth sign-in (no API key to paste), with Bearer keys as the headless alternative.
- `busabase`: new "Running a workspace day to day" section — read the schema and the records
  you will touch first, dedupe before create, cover the whole set in bulk work, a file is
  filed only when `grep` finds its text, no silent deletes, report partial as partial.

## 0.4.0 - 2026-08-10

- Split the Claude Code distribution into a dedicated `claude/` plugin package, following the
  current marketplace package layout used by ChatCut.
- Connect Claude Code directly to the hosted Busabase MCP endpoint with browser OAuth and the
  plugin-scoped server id `plugin:busabase:busabase`.
- Add Claude-specific MCP-first guidance, strict manifest validation, and complete install, login,
  verification, update, and recovery documentation.
- Keep the root `.mcp.json` local profile and the Codex plugin package unchanged.

## 0.3.2 - 2026-07-28

- Replace the removed `createBusabaseRpcClient` AirApp runtime with
  `createBusabaseClient` against same-origin `/api/v1`.
- Update the app creator skill with local real-data proxying and continuous AirApp
  maintenance.
- Refresh the bundled Codex skill and bump its version so existing `0.3.1`
  caches receive the corrected scaffold.
- Replace the plugin's raster artwork and green accent with Busabase's canonical
  light and dark SVG marks.

## 0.3.1 - 2026-07-27

- Move the bundled Codex MCP profile to the canonical `https://busabase.com/api/mcp` endpoint.
- Add complete Simplified Chinese, Traditional Chinese, and Japanese installation documentation.
- Add reciprocal language navigation across all README variants.

## 0.3.0 - 2026-07-27

- Add the public `busabase-app-creator` skill for guided workspace and AirApp creation.
- Bundle app creator in the Codex plugin beside its MCP-first `busabase` dependency.
- Document native Busabase resources, bounded reads, Vault requirements, and trusted execution boundaries.
- Refresh the `busabase` skill.

## 0.2.1 - 2026-07-22

- Document the explicit `codex mcp login busabase` step after plugin installation.
- Add recovery checks for the `Not logged in` state and stale task tool catalogs.

## 0.2.0 - 2026-07-22

- Bundle the hosted Busabase MCP profile in the Codex plugin.
- Use browser-based OAuth instead of local API-key configuration.
- Add MCP-first skill guidance for the curated 22-tool catalog.
- Add complete marketplace metadata, starter prompts, legal links, and brand assets.
- Document the OpenAI Plugin Directory submission and reviewer test matrix.
