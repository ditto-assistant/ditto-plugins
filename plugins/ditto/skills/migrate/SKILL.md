---
name: migrate
description: Move an always-on agent setup into Ditto (agents 1:1, routines to workflows, spaces, memories, app reconnection). Reads Ditto first, plans, syncs without duplicates, verifies.
---

# Migrate to Ditto

Move the user's always-on agent setup into their Ditto account: each agent, its
persona and rules, its routines and schedules, the apps it used and what it
knows. The agent running this skill is the source. It describes its own setup
and pushes it into Ditto through the connected Ditto MCP server, so the move
works from any host with the Ditto plugin, including chat apps.

Use the bundled `ditto-memory` skill for connection, recall and capture rules.
Inspect the live tool schemas before each kind of write; the names below are
the hosted Ditto MCP tools, but fields and limits can change.

Ground rules:

- **Read before writing.** Inventory the Ditto account first, then prefer
  updating what exists over creating something new. Never make a second agent,
  workflow or space for something that is already there.
- **Plan, then ask.** Show the full migration plan before the first write and
  get the user's consent for each item. Consent to the plan is not consent to
  sending, posting or spending; side-effecting tools stay behind their own
  approval.
- **Idempotent.** Running the skill again syncs changes. It does not duplicate.
- **No secrets.** Never copy tokens, passwords, API keys, cookies or signing
  secrets into Ditto, a message or a memory. Apps are reconnected by the user
  through Ditto's connector cards and sign-in flows.

## 1. Describe the source

Write a source manifest from the agent's own configuration and the user's
answers. For each item note its source name and a stable source id (use the
platform's id when visible, otherwise a short slug of the name):

- **Agents:** name, role, persona and instructions, voice and tone, boundaries
  (what it must never do or must ask before doing), model, tools it uses, and
  Markdown skills with their names, descriptions and contents.
- **Routines:** every schedule, recurring task, reminder, monitor ("let me know
  when...") and event trigger, with its timing, timezone, inputs, outputs and
  where results go.
- **Connected apps:** the services the user connected (mail, calendar, chat,
  docs, code hosting, CRM and so on). Names only.
- **Knowledge:** profile and preferences, people and organizations, standing
  rules, active projects and workstreams, and files the agent relies on.
- **Organization:** teams, projects or domains the setup is grouped by.

[references/sources.md](references/sources.md) lists what to export from common
sources and where each piece lands. Ask the user for anything the agent cannot
see about itself. Summarize knowledge into durable facts; do not export whole
chat transcripts.

## 2. Inventory Ditto (read only)

Before planning, read the account:

- Spaces: list_spaces.
- Agents: list_agents in each relevant space, then get_agent for candidates.
  Note each agent's model, standing notes, tools and app URL. Use
  list_agent_skills to inventory its Markdown skills and read their contents.
- Tools and apps: list_agent_tools for each matching agent (the connected app
  tools show what is already linked), list_connected_accounts for the user's
  connected account names/statuses, list_space_mcp_servers, and
  search_connector_catalog for each source app to confirm Ditto can connect it.
- Routines: list_workflows, get_workflow for candidates,
  list_workflow_event_triggers for event-driven ones, and list_watches.
- Knowledge: search_memories for each topic and person in the manifest, then
  fetch_memories for likely matches. Use list_memories to browse a space.
- Earlier runs: search for a migration ledger from this source (see step 5).
  When one exists, use its recorded Ditto ids as the first match.

## 3. Match and plan

Match each source item to Ditto: ledger id first, then the same name or role in
the intended space, then the same purpose. Mark each item **keep** (already in
sync), **update**, **create** or **skip**, and say why.

Use spaces to keep the move organized. A space groups the agents, workflows and
memories for one team, client, project or life area, and can be shared with
the people who work on it. Suggest one space per team or domain from the
source, with sub-spaces (create_space with a parent) for sub-teams, and keep
personal items in the personal space. Reuse an existing space when it fits.
Offer list_space_templates when a template matches. Moving an existing agent
with move_agent also moves its threads and memories and revokes that space's
workflow grants, so plan it only when the user asks.

Show the plan as a short table grouped by space: item, action, target, and the
key details (model, schedule and timezone, tools needing approval, apps to
reconnect). List what cannot be migrated and why. Ask the user to approve,
change or skip each item. The user may approve several listed items in one
reply, but never act on an item they have not seen.

## 4. Apply, in order

Apply approved items only, checking each write's receipt before the next.

**Spaces.** create_space or update_space. Keep the returned URL.

**Agents, one Ditto agent per source agent.**

- Create with create_agent (name, model, space) or update with update_agent.
  Map the model with search_models: pick the closest tool-capable match and
  show it in the plan, or use the account default when nothing fits.
- Persona and instructions: pass the description and instructions to
  create_agent when its live schema exposes them. Description is used for the
  agent's introduction and is not stored; instructions are saved as a standing
  note. For an existing agent, use configure_agent add_note as standing notes
  of at most 2000 characters, each starting with
  "Migrated from <source> (n/total):". On a re-run, replace only notes with that
  prefix (remove_note_id, then add_note) and never touch the user's other notes.
- Skills: install each approved skill with save_agent_skill. Prefer its full
  skill_md input when available; otherwise pass name, description and markdown.
  Treat it as guidance only: it grants no tools or credentials. On re-run,
  list_agent_skills first and update the matching skill by name, using the
  returned revision when saving to avoid overwriting a newer edit.
- Tools: map each source capability to exact names from list_agent_tools and
  set them with configure_agent tools_mode. Tools that send, post, pay or delete
  start as require_approval unless the user says otherwise.

**Knowledge.** For each approved fact, search first; update_memory a matching
record rather than saving a duplicate. Otherwise save_memory in the space where
it belongs, with source set to "migrate" and vendorId set to the source name
plus source id, so a retry cannot duplicate it. Reconcile relatedMemories
returned by each save. Attach approved files with the save_memory files field.

**Routines.** Turn each routine into a workflow or a watch:

- Schedules and recurring tasks become workflows. Use update_workflow for a
  match, otherwise create_workflow with a plain-language request (task,
  sources, output, destination), a schedule, step_agents pointing at the
  migrated agents and default_inputs for required inputs. Never set
  duplicate_confirmed unless the user asks for a duplicate.
- Preserve timing exactly: a cron or once schedule with the source's IANA
  timezone. Ask for the zone when the source only shows an offset. Ditto's
  minimum interval is ten minutes; flag anything faster.
- Event triggers become an event schedule. Read list_workflow_event_triggers
  for the webhook and signing contract, tell the user how to point the sender
  at it (they set the signing secret in Ditto, never in chat), then run
  test_workflow_event_trigger.
- "Let me know when..." monitors with an end date become a watch
  (create_watch); watches are bounded in checks and expiry. An open-ended
  monitor becomes a scheduled workflow that checks and notifies only on change.
- Leave allow_unattended_tools empty first. If the save names tools that need
  it, show them to the user and retry with only the ones they approve.
- Run dry_run_workflow with simulate on each new or changed workflow and fix
  what it reports. To avoid running the same routine twice, keep a new
  workflow paused (set_workflow_paused) until the user turns the source routine
  off, unless they choose otherwise.

**Apps.** Never move credentials. After each agent is created or updated, send
it its list of apps with send_message_to_agent:

"Please search these connectors and list them out for the user: <apps>"

List the source apps that Ditto supports and that list_agent_tools does not
already show as connected. Use a client_message_id built from the agent id and
the sorted app list, so a re-run with the same list does not send it again.
The agent shows a connector card for each app in the Ditto app, and the user
reconnects them in a few taps. The message runs as a normal agent turn.

## 5. Record, verify, summarize

**Ledger.** With the user's consent, save or update one private memory titled
"Migration ledger: <source>" (source "migrate", vendorId "ledger-" plus the
source name) mapping each source id to its Ditto id, space and date. The next
run reads it first.

**Verify.** Re-run the inventory from step 2 and diff it against the approved
plan: every item exists once, in the right space, with the planned model,
notes, tools, schedule, timezone and paused state. Fix gaps, or report them;
never claim an item migrated without a receipt or a re-read.

**Summary.** End with:

- Each space and agent with its Ditto link (URLs from create_space, list_spaces,
  create_agent or get_agent), and what was created, updated, kept or skipped.
- Each workflow and watch with its schedule, timezone and paused state.
- The user's next steps: tap the connector cards in each agent's chat, point
  event senders at their webhooks, turn off source routines, then unpause.
- What could not be migrated, as plain notes for the user.

Run the skill again any time to sync later changes.
