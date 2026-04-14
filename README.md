# Wireframing Partner

AI skill that produces self-contained HTML wireframes using a **fidelity gradient** — existing content renders as gray placeholders while proposed content renders at full detail.

## The Fidelity Gradient

Every wireframe communicates one thing: *what's changing*. The fidelity gradient makes this automatic:

- **Existing content** renders as a gray skeleton — real section headings to orient the viewer, but body text, data, buttons, and images become placeholder bars and shapes. No color, no emoji, no readable details.
- **Proposed content** renders at full fidelity — real text, real data, real structure. This is the point of the wireframe.
- **The contrast IS the message.** A viewer instantly sees what's new without labels, legends, or explanations. A dashed accent border (via the "Show proposed" toggle) confirms the distinction.

## What It Produces

Single self-contained HTML files that open directly in a browser. No build step, no external dependencies (except Google Fonts). Each file includes browser chrome framing, annotation callouts, and optional before/after comparisons.

[See an example →](examples/dashboard-team-performance.html)

## Install

```bash
git clone https://github.com/rodhoward/wireframing-partner.git ~/.local/share/wireframing-partner
cd ~/.local/share/wireframing-partner
./install.sh
```

This creates a symlink from `~/.claude/skills/wireframing-partner` to the cloned repo. Claude Code picks it up automatically.

### Other commands

```bash
./install.sh status      # Show what's linked where
./install.sh update      # git pull + re-install
./install.sh uninstall   # Remove symlinks (leaves the clone intact)
```

## Usage

In Claude Code, invoke the skill and describe the change you want to wireframe:

```
/wireframing-partner

Add a team performance section to the project dashboard.
The existing page has summary stats and a task list.
```

You can also provide a **screenshot** of the existing page — the wireframe will match its actual layout and integrate proposed additions into the real structure.

## Component Library

The skill includes a full component library for consistent wireframes:

| Category | Components |
|---|---|
| **Navigation** | Navbar, Sidebar nav, Bottom nav, Breadcrumb nav, Tab navigation, Pagination |
| **Wireframe Structure** | Page chrome, Existing section, New section, Page connector, Annotation, Before/after comparison |
| **Content** | Stat card, Feature card, Data table, Hero banner, Chip/chip-group, Badge (4 variants), Avatar (3 sizes), Empty state, Skeleton (4 types) |
| **Forms** | Text input, Textarea, Search field, Toggle switch, Select dropdown, Accordion, Checkbox group, Radio group |
| **Feedback** | Alert (info/success/warning/error), Progress bar |
| **Overlays** | Modal dialog, Dropdown menu |
| **Actions** | Action buttons (primary + secondary), Action row |

## Pairs Well With

This skill focuses on *visualizing* a proposed change. For the thinking that comes before and after:

- **[`/ideation-partner`](https://github.com/rodhoward/design-partner-skills)** — explore problem space and generate solution directions before you know what to wireframe
- **[`/scoping-partner`](https://github.com/rodhoward/design-partner-skills)** — break a large project into manageable slices, then wireframe each slice

## License

[MIT](LICENSE)
