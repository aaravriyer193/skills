# Fulminare agent skills

Reference playbooks Fulminare reads at `/home/user/.fulminare/skills/<name>/SKILL.md` inside its own sandbox when a task matches. Format follows the open Agent Skills standard (YAML frontmatter + Markdown body) used by Claude, Codex CLI, Cursor, and others.

| Skill | Use when |
|---|---|
| [generating-word-docs](generating-word-docs/SKILL.md) | Deliverable is a written document (report, brief, letter) |
| [generating-pdfs](generating-pdfs/SKILL.md) | Deliverable needs to be a PDF |
| [generating-slide-decks](generating-slide-decks/SKILL.md) | User asks for a deck/slides/presentation |
| [generating-spreadsheets](generating-spreadsheets/SKILL.md) | Deliverable is a spreadsheet |
| [building-web-apps](building-web-apps/SKILL.md) | Building a site/app/dashboard from scratch |
| [serving-static-sites](serving-static-sites/SKILL.md) | Serving plain static HTML without a framework |
| [running-background-tasks](running-background-tasks/SKILL.md) | Starting a server, watcher, or slow one-shot job |
| [verifying-with-browser](verifying-with-browser/SKILL.md) | After building/changing any UI |
| [visualizing-data](visualizing-data/SKILL.md) | Turning numbers into a chart |
| [debugging-systematically](debugging-systematically/SKILL.md) | Fixing a bug rather than building something new |

Add a new skill by creating `<name>/SKILL.md` here (gerund-form name, third-person description covering what it does and when to use it), then add it to `src/lib/agent/skills.ts` so it actually gets seeded into new sandboxes at runtime.
