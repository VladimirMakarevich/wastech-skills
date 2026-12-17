# wastech-skills

Agent skills from WastechLab. Each skill is a folder with a `SKILL.md`: it works in Claude Code
and in any other agent that reads the open Agent Skills format.

## Install

From the root of your project:

```bash
# pick skills interactively
npx skills add VladimirMakarevich/wastech-skills

# write down your project's rules, which spec-task and implement follow
npx skills add VladimirMakarevich/wastech-skills --skill init-rules

# one skill, for Claude Code only
npx skills add VladimirMakarevich/wastech-skills --skill spec-task -a claude-code

# implement together with the refactor check it runs on --refactor
npx skills add VladimirMakarevich/wastech-skills --skill implement --skill assess-refactor

# interview, then write the spec
npx skills add VladimirMakarevich/wastech-skills --skill interview-to-spec --skill interview --skill spec-task

# spec with visual checkpoints: an interactive page of the task, with snapshots for GitHub
npx skills add VladimirMakarevich/wastech-skills --skill spec-task --skill visualize

# the same checkpoints as plain Mermaid diagrams in Markdown
npx skills add VladimirMakarevich/wastech-skills --skill spec-task --skill mermaid-visualize

# park a task in the backlog and resume it later
npx skills add VladimirMakarevich/wastech-skills --skill park

# everything, for every project on this machine
npx skills add VladimirMakarevich/wastech-skills --skill '*' -g
```

Requires Node.js 22.20+. Manual install works too: copy `skills/<name>/` into your project's
`.claude/skills/` (or `~/.claude/skills/` for all projects).

Treat installed skills as vendored code: don't edit them in place — change them here and run
`npx skills update`. If your project lints or formats Markdown, exclude the installed skills
(`.agents/skills/`, or the copies in `.claude/skills/`) from those checks: they are checked here, and
their templates hold placeholder links on purpose. What a project needs that the skills don't know
belongs in its rules (below), not in an edited `SKILL.md`.

Then, once per project, run `/init-rules`. It writes the rules the other skills follow into
`.rules/`; commit that folder so the whole team works to the same rules. The skills work without it,
on the conventions your code already follows, but fit the project more closely with it.

## Skills

| Skill | What it does |
| --- | --- |
| [init-rules](skills/init-rules/SKILL.md) | Writes your project's rules down in `.rules/`: an index of which rule file applies when, the lint / build / test commands, and one file per topic (architecture, coding style, testing, refactoring, git workflow, security, and content rules if users read your text). Learns them from the code and the instructions you already have, and asks only what the code can't answer. Run it again to audit the rules against the code. |
| [spec-task](skills/spec-task/SKILL.md) | Turns a rough idea into a reviewed spec folder — problem, requirements, scope, happy path, design, acceptance criteria, definition of done, open questions — and a phased implementation plan. Co-written with you one document at a time. Learns the repository's rules and commands first, so the design fits the project. |
| [implement](skills/implement/SKILL.md) | Builds a task or a plan phase end to end under the project's own rules: reads the rules, works from the spec phase if there is one, builds, runs lint / build / tests, and finishes with a code review and an honest report. With `--refactor` (or `--refactor=<what to check>`) it first checks the ground with `assess-refactor`. |
| [assess-refactor](skills/assess-refactor/SKILL.md) | Before a change, decides whether the code it lands on needs a refactor first. Bounded to the change's blast radius, gated on passing tests, analysis only. |
| [interview](skills/interview/SKILL.md) | Interviews you about a plan or idea until you share an understanding: one question at a time, each with a recommended answer, digging into every answer until it is clear and hunting the edge cases itself. Reads the project's rules and looks up facts itself, leaves the decisions to you. |
| [interview-to-spec](skills/interview-to-spec/SKILL.md) | Runs `interview`, then hands the settled decisions to `spec-task` so they land in the spec without being asked again. |
| [visualize](skills/visualize/SKILL.md) | Shows a task, a feature, or a part of the app as an interactive page built from one `visual.json`: module cards by layer with their files and requirements, a user journey that drives a screen mockup with NEW / CHANGED marks, before/after, decision cards with pros and cons, rule chains, data model, call sequence, states, and a plan whose phases light up the modules they touch. Also writes PNG snapshots and a `visual.md` for GitHub. |
| [mermaid-visualize](skills/mermaid-visualize/SKILL.md) | Draws a task, a feature, or a part of the app as `visual.md` with diagrams rendered to SVG and PNG: the big picture first, then views that each answer one question (user flow, screens, sequence, components, data model, states, rules, plan phases), with every element traced to the spec or to `path:line`. New, changed, and existing parts are marked in one shared visual language. |
| [handoff](skills/handoff/SKILL.md) | Compacts the current conversation into one copy-pasteable prompt, so a fresh session can pick up the work: reads the repository state, carries in full what only the chat knows, and marks what is unverified. Invoked by you only, as `/handoff`. |
| [park](skills/park/SKILL.md) | Parks a task that isn't worth finishing now: writes a card to `docs/backlog/` with why it stopped, what's done, the decisions and their reasons, open questions, and the exact next step, and keeps the uncommitted code on a WIP branch or in a patch. `/park resume <slug>` checks what went stale since, restores the code, and continues from that step. |

### How the skills find your project's rules

`spec-task`, `implement`, `assess-refactor`, and `interview` carry no rules of their own about your
stack. They read yours, in this order:

1. `CLAUDE.md` / `AGENTS.md` at the repository root, and whatever rule files they point to.
2. A rules index at `.rules/README.md`, and the rule files it lists.
3. `CONTRIBUTING.md`, `.cursor/rules/`, `.github/copilot-instructions.md`, a `docs/` folder of guidelines.
4. Failing all of these, the conventions your code already follows.

Paths are taken from the repository root, so this works the same whether the skills are installed
in the project or with `-g`. The rule files can be called anything: the skills look for rules on
architecture, coding style, refactoring, testing, security, and git workflow, plus tone of voice,
values, and marketing when a task changes text a user reads.

The more precise your rules, the closer the result fits. A `.rules/README.md` that lists each rule
file and when it applies (always, or only when touching user-facing text, the schema, etc.) is the
most direct way to give them, and `/init-rules` writes one for you.

`implement` checks the ground with `assess-refactor` only when you ask for it:
`/implement --refactor <task>`, or `--refactor=<what to check>` to name the code. Without the flag
it goes straight to building. Install both; without `assess-refactor`, `implement` answers the same
question briefly itself.

### init-rules

Run `/init-rules` once per project, or ask the agent to "set up the project rules". It:

1. Reads the instructions the project already has (`CLAUDE.md`, `AGENTS.md`, `.cursor/rules/`, `CONTRIBUTING.md`, …).
2. Learns the rules the code already follows: layers and import direction, linter and formatter configs, how tests are written and run, commit style from `git log`, how secrets are loaded.
3. Asks only what the code can't answer, such as which of two inconsistent styles is the rule, security constraints, or the tone of user-facing text. Each question comes with a recommended answer.
4. Shows you the proposed files and their main rules, then writes them once you agree.

```
.rules/
  README.md          the index: each rule file, when it applies, and the commands
  architecture.md    one file per topic, only for topics the project has something to say about
  testing.md
  …
```

Every rule is concrete enough to check in a review, marked **MUST** or **PREFER**, and traced to
the code or to your answer. `CLAUDE.md` / `AGENTS.md` get one line pointing to the index.
`/init-rules audit` checks existing rules against the code: rules the code breaks, stale
references, conventions no rule names yet. Rules kept elsewhere, in a folder `CLAUDE.md` /
`AGENTS.md` point to, are audited where they are.

### spec-task

Run `/spec-task <your idea>` or ask the agent to "spec out" a task. It will:

1. Read the project's rules, stack, build/test commands, and any existing spec folder.
2. Agree a slug and scaffold `docs/tasks/<slug>/` (or the project's existing spec location).
3. Draft each document with you, one at a time, and wait for your sign-off before the next.
4. Write the implementation plan last, split into small ordered phases.

With `visualize` (or `mermaid-visualize`) installed, it also offers a visual at three checkpoints:
after the happy path (what the user will see), after the design (how it will work), and after the
plan (the build order).

### visualize

Run `/visualize <what>` or ask "show me how X works", "show what this task will change". It works
from a spec folder, from the code, or from an idea you describe. It:

1. Settles who the visual is for and which questions it must answer, then proposes the sections.
2. Gathers the facts: names as the source writes them, a status for every element (new / changed / existing / removed), and the files and requirements behind each module.
3. Writes them into `visual.json`. That is all the agent writes: the page template, its styling, and its interactivity are fixed in the skill.
4. Builds and checks: the bundled script validates the JSON, renders `visual.html`, snapshots every section and every screen state to PNG, and writes `visual.md` with the snapshots and the same content as text. The agent then looks at every snapshot.

```
docs/tasks/<slug>/
  visual.json     the source
  visual.html     open in a browser: click modules, step through the journey, filter to changes
  visual.md       for GitHub and reviews
  visual/         00-overview.png, one PNG per section, screens/<state>.png
```

The build needs **Node.js 22.13+**. For snapshots it installs a pinned puppeteer into a per-user
cache on first run and drives your installed Chrome, Edge, or Chromium; only if none is installed
does it download a headless Chrome (~150–200 MB). `--no-png` builds without a browser.

### mermaid-visualize

Run `/mermaid-visualize <what>` or ask "show me how X works", "draw the big picture of Y". It works from a
spec folder, from the code (how existing logic, a subsystem, or a user interaction really works), or
from an idea you describe. It:

1. Settles who the visual is for and which questions it must answer, then proposes the views.
2. Gathers the facts from the spec or the code: names as the source writes them, a status for every element (new / changed / removed / existing), and a source for each.
3. Writes each diagram as a Mermaid `.mmd`, renders it to SVG and PNG, and checks the images for legibility.
4. Assembles `visual.md`: legend, big picture, then one section per view with "what to notice" notes and a details table.

The result lands next to the spec (`docs/tasks/<slug>/visual.md` + `diagrams/`) or in
`docs/visuals/<slug>/`. SVGs are embedded in the Markdown; PNGs are for chats, tickets, and slides.

Rendering needs **Node.js 22.13+**. The bundled script installs a pinned mermaid-cli into a per-user
cache on first run and drives your installed Chrome, Edge, or Chromium. Only if none is installed
does it download a headless Chrome (~150–200 MB). Without a way to render, the diagrams go into
`visual.md` as Mermaid blocks, which GitHub and most editors display.

## License

MIT

### Credits

The `interview` skill is adapted from [grill-me](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me) by Matt Pocock (MIT). See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
