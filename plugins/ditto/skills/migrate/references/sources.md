# What to export, and where it lands

Read this while writing the source manifest in step 1 of the migrate skill.
Each source exposes its setup differently. Use what the agent can see about
itself and what the user can see in the source app's settings; ask the user
for the rest. Never export credentials: apps are reconnected in Ditto.

## Where things land in Ditto

| Source piece | Ditto destination |
| --- | --- |
| A team, project, client or life area | A space (sub-space for a sub-team) |
| An agent or bot | One Ditto agent, in that space |
| Persona, instructions, voice and tone | The agent's instructions field when available, otherwise standing notes |
| Boundaries ("never", "always ask before") | The same, written as explicit rules |
| Model choice | The closest Ditto model, or the account default |
| Tools and permissions | The agent's tool settings, with approval on tools that act for the user |
| Scheduled or recurring task | A workflow with a cron or one-time schedule and timezone |
| Webhook or app-event trigger | A workflow with an event schedule |
| Bounded "let me know when..." monitor | A watch |
| Open-ended monitor | A scheduled workflow that notifies only on change |
| Connected apps | Connector cards the agent shows; the user reconnects |
| Memory, profile, preferences, people | Memories, in the space they belong to |
| Knowledge files and documents | Memories with file attachments |
| Chat history | Durable facts and decisions only, not transcripts |

## Per source

**Grok Bot.** Export each bot's name, role, persona and rules; its scheduled
tasks and reminders with their timezone; any monitors or alerts; the apps and
accounts it was connected to; and what it remembers about the user. Bots kept
for different groups or channels usually map to one space each.

**MetaMuse.** Export each agent or persona with its instructions and tone; its
recurring routines, check-ins and reminders; the services it connects to; and
its saved knowledge about the user, people and projects.

**Claude Duet.** Export each agent with its role, instructions and boundaries;
its routines and recurring work; the connected apps it uses; and what it keeps
in memory or project knowledge, including files.

**Any always-on agent.** Look for the same five things: agents and their
instructions, routines and triggers, connected apps, stored knowledge, and how
the work is grouped. Settings, integrations, schedules or automations, and
memory pages are the usual places.

**ChatGPT.** Export custom instructions and memory as knowledge; each custom
GPT or project as an agent (its instructions, knowledge files and actions as
tools); scheduled tasks as workflows; and connected apps as connector cards.
Projects with their own files often map to spaces.

**Claude Desktop and other chat apps.** Export personal preferences and memory
as knowledge; each project as a space with an agent carrying its project
instructions; project knowledge files as memory attachments; and connectors as
connector cards. Scheduled or recurring tasks become workflows.

## Things that do not move

Say so in the plan and the summary rather than working around them:

- Passwords, tokens, API keys and signing secrets. The user reconnects or sets
  them in Ditto.
- Whole chat transcripts. Only durable facts, decisions and open work.
- Settings Ditto's tools do not expose yet, such as an avatar, a spoken voice,
  or the chat channel a bot lives in. List them as manual follow-ups.
