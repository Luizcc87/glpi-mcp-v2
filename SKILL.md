---
name: glpi-mcp-v2
description: Manage and analyze GLPI tickets, problems, changes, projects, knowledge base, assets, and users using the GLPI MCP server. Pick the right tool, pull full item content and timelines in one shot, leverage knowledge base and projects via API v1, and delegate large-result-set analysis to subagents. Use when querying GLPI, checking ticket/problem/change/project status, searching KB/FAQ, looking up user context or hardware assets, or invoking /glpi.
---

# glpi-mcp-v2

How to query and operate the GLPI MCP server and deliver in-depth ITSM analysis without burning context or resorting to ad-hoc scripts.

## Architecture & API Protocol

The server acts as a unified gateway supporting 47 tools:
- **API v2 (High-Level REST API via OAuth2)**: Handles Tickets, Problems, Changes, Assets (hardware), Users/Groups, Plugins, and Statistics. Uses named fields, RSQL filtering, and inlined timelines.
- **API v1 (Legacy REST API via App-Token & User-Token)**:
  - **Knowledge Base** (`glpi_search_knowbase`, `glpi_get_knowbase_item`, `glpi_search_faq`): GLPI High-Level API versions < 2.2.0 lack knowledge base controllers (returning 404).
  - **Installed Software** (`glpi_get_computer`): High-Level API 2.1 lacks an installed software route.
  - **Projects** (10 tools: `glpi_search_projects`, `glpi_get_project`, `glpi_create_project`, `glpi_update_project`, `glpi_create_project_task`, `glpi_update_project_task`, `glpi_link_project_itil`, `glpi_link_task_ticket`, `glpi_add_project_team`, `glpi_list_project_states`): **Projects use API v1 because the GLPI 11 API v2 schema only exposes `name`, `code`, `content`, `priority`, and `entity`** (omitting dates, states, progress, tasks, team, and ITIL links). No delete tools are exposed.

### Read-Only Mode (`GLPI_MCP_MODE`)
- Set `GLPI_MCP_MODE=read` to run the server in read-only mode (default is `write`; invalid values throw an error at server startup).
- In `read` mode, write tools (`/^glpi_(create|update|add|link|delete)_/`) are omitted from `tools/list` and blocked on `tools/call` with `isError: true`.

## Tool Selection Matrix

Pick the tool that precisely matches the question:

| Domain | Question / Use Case | Tool | Notes |
|---|---|---|---|
| **Tickets** | "tickets today", "by category", "by status" | `glpi_search_tickets` | Use RSQL `filter` (e.g. `status=1`, `name=*email*`). |
| **Tickets** | Deep dive on ONE ticket | `glpi_get_ticket` | **One call**. Inlines `timeline` (followups, tasks, solutions). |
| **Tickets** | Add follow-up note to ticket | `glpi_add_ticket_followup` | Supports `is_private` boolean. |
| **Tickets** | Create new ticket | `glpi_create_ticket` | Pass `input` with `name`, `content`, `urgency`, etc. |
| **Tickets** | Update ticket fields/status | `glpi_update_ticket` | Pass `id` and `input` object. |
| **Tickets** | Ticket statistics | `glpi_get_ticket_stats` | Statistics for a specific ticket. |
| **Problems** | Search or list recurring problems | `glpi_search_problems` | Use RSQL `filter`. |
| **Problems** | Full problem context & timeline | `glpi_get_problem` | Inlines problem `timeline`. |
| **Problems** | Create / update problem | `glpi_create_problem`, `glpi_update_problem` | For major incident root-cause management. |
| **Problems** | Add follow-up to problem | `glpi_add_problem_followup` | Documents RCA steps. |
| **Changes** | Search or list RFCs / changes | `glpi_search_changes` | Tracks infrastructure change management. |
| **Changes** | Full change context & timeline | `glpi_get_change` | Inlines change `timeline`. |
| **Changes** | Create / update change | `glpi_create_change`, `glpi_update_change` | Change request lifecycle. |
| **Tickets / Problems / Changes** | Post the Solution to CLOSE an item | `glpi_add_ticket_solution`, `glpi_add_problem_solution`, `glpi_add_change_solution` | Creates the Solution on the timeline and moves status to solved/applied. A `status` PATCH via `glpi_update_*` does NOT resolve it. |
| **Knowledge Base** | Search KB articles | `glpi_search_knowbase` | Uses API v1. Supports `filter`, `start`, `limit`. |
| **Knowledge Base** | Read full article content | `glpi_get_knowbase_item` | Uses API v1. Returns full HTML/text content (`answer`). |
| **Knowledge Base** | Search FAQ / Quick self-service | `glpi_search_faq` | Uses API v1 (`is_faq=1`). Query before creating a ticket. |
| **Projects** | Search or list projects | `glpi_search_projects` | Uses API v1 (`expand_dropdowns=true`). Supports `start`, `limit`, `searchText`. |
| **Projects** | Full project context (tasks, team, ITIL) | `glpi_get_project` | Uses API v1. Fetches project + `ProjectTask`, `ProjectTeam`, `Itil_Project` in parallel. |
| **Projects** | List valid project states | `glpi_list_project_states` | Uses API v1 (`GET /ProjectState`) to discover state IDs before creating/updating. |
| **Projects** | Create / update project | `glpi_create_project`, `glpi_update_project` | Uses API v1. Dates use `'YYYY-MM-DD HH:MM:SS'`. Unknown keys are stripped. |
| **Projects** | Create / update project task | `glpi_create_project_task`, `glpi_update_project_task` | Uses API v1. Supports subtasks (`projecttasks_id`) and milestones (`is_milestone`). |
| **Projects** | Link ITIL item to project | `glpi_link_project_itil` | Uses API v1 (`POST /Itil_Project`). `itemtype`: `Ticket`, `Change`, or `Problem`. |
| **Projects** | Link ticket to project task | `glpi_link_task_ticket` | Uses API v1 (`POST /ProjectTask_Ticket`). |
| **Projects** | Add member to project team | `glpi_add_project_team` | Uses API v1 (`POST /ProjectTeam`). `itemtype`: `User`, `Group`, `Supplier`, or `Contact`. |
| **Assets** | List computers & hardware | `glpi_list_computers` | Set `include_specs=true` to include CPU/RAM/disks/software. |
| **Assets** | Full computer hardware/software | `glpi_get_computer` | Returns CPU, RAM, disks, network cards, and installed software (via API v1; needs `GLPI_API_V1_*` tokens). Optional `software_filter` (name contains). |
| **Assets** | Asset stats | `glpi_get_asset_stats` | Pass `itemtype: "Ticket"|"Problem"|"Change"`. |
| **Users** | User context (managed/used assets) | `glpi_get_user_context` | Inlines user's used and managed hardware. |
| **Users** | Search users | `glpi_search_user` | Filters by name or login. |
| **Groups** | List support / technician groups | `glpi_list_groups` | For routing tickets/changes to proper teams. |
| **Plugins** | List installed plugins & status | `glpi_list_plugins` | Returns plugin names, versions, active/inactive status. |

---

## Field Legend & Status Codes (ITSM)

### Tickets, Problems & Changes
Common named fields: `id`, `name` (title), `content` (description/HTML), `status`, `urgency`, `impact`, `priority`, `date_creation`, `date_mod`, `time_to_resolve`.

**Status Codes & Presentation:**
- `1` New 🆕
- `2` Assigned / In Progress 👤
- `3` Planned 📅
- `4` Waiting / Pending ⏸️
- `5` Solved ✅
- `6` Closed 🔒

**Ticket Listing Format:**
When presenting ticket lists to the user, follow this concise single-line format:
`HH:MM [<emoji>] — <Status> — #<id> <title> · <category>`

---

## Agent Playbooks for Hermes and Claude

### Playbook 1: Ticket Triage & First-Line Response
1. When an alert or ticket inquiry arrives:
   - Call `glpi_get_ticket(id=N)` to pull the ticket and its full timeline in a single call.
2. Before answering or proposing a fix:
   - Search the knowledge base using `glpi_search_faq(query="...")` or `glpi_search_knowbase(filter="...")`.
   - If relevant procedures or known solutions exist, quote the solution and cite the article ID.
3. If proposing a follow-up:
   - Draft the followup message and call `glpi_add_ticket_followup(id=N, content="...", is_private=false)`.

### Playbook 2: Recurring Incident to Problem Escalation
1. If multiple tickets report the same symptom (e.g. switch flap, high load, service down):
   - Use `glpi_search_tickets(filter="name=*<keyword>*;status<5")` to find all active related tickets.
   - Use `glpi_search_problems(filter="name=*<keyword>*")` to check if a known Problem already exists.
2. If no Problem exists:
   - Propose creating a Problem record via `glpi_create_problem(input={ name: "...", content: "..." })`.
   - Remind the user of human approval gate before destructive or state-changing actions.

### Playbook 3: Large Result Set Analysis
When a search returns more records than fit comfortably in context:
- The harness saves the response to disk.
- **Do not** write custom Python or shell one-liners to parse the file.
- Delegate to an Explore/Subagent passing the file path, schema, and specific extraction question.

### Playbook 4: Plugin Health & Capability Verification
1. When asked about environment capabilities, inventory status, custom fields, or extensions:
   - Call `glpi_list_plugins()`.
   - Interpret the `state` attribute (real values from GLPI core's `Plugin` class constants, `src/Plugin.php` — **do not assume the "intuitive" 0/1/2 order, it does not match real GLPI**):
     - `state: 1` 🟢 **Enabled / Active** (`ACTIVATED`, operational).
     - `state: 4` 🟡 **Installed / Not Activated** (`NOTACTIVATED`, disabled).
     - `state: 2` ⚪ **Not Installed** (`NOTINSTALLED`).
     - `state: 0` — Discovered, not yet installed (`ANEW`).
     - `state: 3` — Installed, requires configuration (`TOBECONFIGURED`).
     - `state: 5` — Plugin directory missing, DB cleanup needed (`TOBECLEANED`).
     - `state: 6` — Files are for a newer version, update required (`NOTUPDATED`).
     - `state: 7` — Replaced by another plugin (`REPLACED`).
2. Recognize essential plugins:
   - `glpiinventory`: Automatic hardware/software asset discovery and agent reporting.
   - `fields`: Additional custom form fields.
   - `datainjection`: Batch import/export tool.
   - `actualtime` / `activity`: Time tracking and service effort metrics.
   - `financial`: Extended budget, contract, and asset amortization tracking.
   - `dashboard`: ST-Dashboard / Executive KPI reporting.
3. If an action or question depends on a plugin that is in `state: 4` (not activated) or not installed (`state: 2`/`0`), notify the user with the exact status.

---

## Environment Configuration

Ensure the following variables are configured:

```env
# API v2 (Required for Tickets, Problems, Changes, Assets, Admin)
GLPI_BASE_URL=http://<glpi-host>:8080
GLPI_CLIENT_ID=<oauth2_client_id>
GLPI_CLIENT_SECRET=<oauth2_client_secret>
GLPI_USERNAME=<username>
GLPI_PASSWORD=<password>

# API v1 (Required for Knowledge Base, Projects, and Computer installed software)
GLPI_API_V1_APP_TOKEN=<app_token>
GLPI_API_V1_USER_TOKEN=<user_token>

# Access Mode: 'write' (default) or 'read' (read-only; hides and blocks write tools)
GLPI_MCP_MODE=write

# HTTP Transport (optional; default is stdio)
MCP_TRANSPORT=http
MCP_HTTP_PORT=3000
# Required in HTTP mode: clients must send "Authorization: Bearer <MCP_HTTP_TOKEN>" on POST /mcp
# GET /health is unauthenticated and returns {"ok": true, "mode": "read"|"write"}
MCP_HTTP_TOKEN=<strong_random_token>
# Only set MCP_HTTP_ALLOW_NO_AUTH=1 to explicitly run HTTP without auth (logs a warning to stderr)
```
