# Setjoo Projects

Self-hosted deployment of Plane (open-source project management), running in production at
https://projects.setjoo.com for Setjoo's internal team. Replaces ClickUp as the company's
day-to-day project/task management tool after a full data migration (issues, sub-issues,
comments, attachments, checklists, custom fields, dependencies, time estimates, and a
"Knowledge Base" project holding migrated ClickUp Docs).

- **Audience**: Setjoo's own internal team only (not a public-facing product). Everyone
  previously used ClickUp daily, so the team's mental model and expectations are ClickUp's.
- **Platform**: Web only (apps/web is the primary surface; apps/space and apps/admin are
  secondary/internal).
- **Mode**: Operate — this is a daily-use task tool, not marketing. Scanability, consistency,
  and speed outrank expression, but brand/vibe still matters because the team explicitly wants
  it to _feel_ like ClickUp, not generic/default Plane.
- **Core screens that matter most**: sidebar/app rail + workspace switcher, work item
  list/board/calendar views, work item detail panel (comments, properties, attachments), top
  nav/search, and the Knowledge Base/Pages screen.
- **Explicit design brief (pinned, not up for reinterpretation)**: the whole app should read as
  "ClickUp" at a glance — ClickUp's purple/violet accent family, colorful rounded status/priority
  chips, dense left sidebar with colored space icons, card/button shapes, and general visual
  energy — applied consistently across every major screen, not just a few restyled components.
  Underlying Plane functionality, data, and routes are unchanged; this is a visual
  redesign/rebrand of the incumbent Plane look, using Plane's current implementation only as
  anti-reference for what to move away from.
- **Constraints**: production app with live users; do not break existing data or functionality.
  Deploys go through `/opt/setjoo-projects/deploy.sh` on the `hst-2` host (requires
  `PLANE_IMAGE`/`PLANE_TAG` env vars; a bare `docker compose up --force-recreate` without them
  will incorrectly try to build a nonexistent local image).
