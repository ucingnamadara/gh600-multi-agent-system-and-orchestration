# Project Pulse Implementation Plan

## Summary

Project Pulse is a small, static dashboard that helps contributors quickly understand Mona's team projects. The dashboard must present project cards in a polished, accessible layout and show each project's name, owner, status, recent activity, and priority or risk level.

The implementation will create:

- `app/index.html` for the page structure and client-side rendering
- `app/styles.css` for the dashboard and project-card design
- `app/project-data.json` for the top-level `projects` data collection
- `.vscode/launch.json` for a local preview using Python's static HTTP server

No application framework or build step is required. The implementation should remain deterministic, lightweight, and runnable directly through VS Code.

## Responsibilities

### Orchestrator

The Orchestrator coordinates the workflow and uses this plan as the integration source of truth. It will:

- keep implementation work within the assigned file scopes
- separate independent work from integration-dependent work
- verify that data, markup, styling, and launch behavior agree
- report completed work and remaining risks

The Orchestrator does not need to replace the specialist file owners.

### Designer

The Designer owns the visual and accessibility direction for `app/styles.css`, with markup guidance for `app/index.html` when layout semantics are involved.

The Designer should provide:

- clear information hierarchy for the title, project list, project metadata, status, and priority
- polished project cards with visible spacing, borders or surfaces, `border-radius`, and `box-shadow`
- a `.dashboard` layout that adapts from desktop to narrow screens
- a `.project-card` selector for consistently styled cards
- readable typography and sufficient color contrast
- status and priority treatment that is understandable without relying only on color
- semantic, keyboard-friendly markup expectations and responsive behavior

The Designer should not add a framework or unrelated UI features.

### Coder

The Coder implements the static dashboard within the assigned file scopes:

- create `app/index.html` with the exact title `Project Pulse`
- reference `styles.css` and `project-data.json`
- load the JSON data and render one card per project
- use the deterministic class name `project-card` on each project card
- render `status`, `recentActivity`, and `priority` for every project
- include accessible fallbacks and explicit fetch/render error handling
- create strict JSON `.vscode/launch.json`
- configure the launch name `Run Project Pulse Dashboard`
- serve `app/` with `python3 -m http.server 5500`
- use `serverReadyAction` to open `http://localhost:%s/index.html`

The Coder must not invent additional required fields or change the agreed top-level data shape.

## File Assignments

| File | Owner | Responsibility |
| --- | --- | --- |
| `app/index.html` | Coder | Static page shell, exact title, stylesheet and data references, accessible project-card markup, and deterministic rendering behavior |
| `app/styles.css` | Designer, applied and maintained by Coder if implementation is delegated | Polished responsive dashboard styles, `.dashboard`, `.project-card`, status and priority styles, and accessible contrast |
| `app/project-data.json` | Coder, using agreed project content | Top-level `projects` array and project objects containing `name`, `owner`, `status`, `recentActivity`, and `priority` |
| `.vscode/launch.json` | Coder | Strict VS Code launch configuration that serves `app/`, uses port 5500, and opens `index.html` in the browser |
| `docs/project-pulse-plan.md` | Planner/Orchestrator handoff | This implementation plan |

To avoid conflicts, `app/styles.css` is the only styling file, `app/project-data.json` is the only project data source, and `.vscode/launch.json` is the only launch configuration required for the preview.

## Ordered Implementation Phases

### Phase 1: Establish the data contract

The Coder creates `app/project-data.json` with a top-level `projects` array. Each object contains at least:

- `name`
- `owner`
- `status`
- `recentActivity`
- `priority`

Example project values may be chosen from plausible team work, but they must remain sample data with no external API dependency. Status and priority values should be consistent and easy to display with badges or labels.

**Output:** `app/project-data.json`

### Phase 2: Establish the markup contract

After the data shape is available, the Coder creates `app/index.html`. The markup should include:

- a page title and visible heading named `Project Pulse`
- a dashboard container with the `.dashboard` hook
- a project-card region or list that the script can populate
- semantic headings and labels
- a link to `styles.css`
- loading or error state text appropriate for a static local app

The page should use `fetch("project-data.json")` or an equivalent relative reference. It must render project cards with the `project-card` class and show `status`, `recentActivity`, and `priority`.

**Output:** `app/index.html`

### Phase 3: Apply visual and accessibility design

The Designer is assigned `app/styles.css`. The Coder applies the final stylesheet after confirming the markup hooks. The stylesheet should:

- include `.dashboard`
- include `.project-card`
- use `border-radius`
- use `box-shadow`
- provide a responsive layout using grid or flexbox
- include status and priority styling
- preserve readable spacing and contrast at mobile and desktop widths
- include useful focus and reduced-motion behavior where interactive behavior is added

**Output:** `app/styles.css`

### Phase 4: Add the VS Code launch configuration

The Coder creates `.vscode/launch.json` as strict JSON with no comments. It must contain a configuration named `Run Project Pulse Dashboard` that:

- starts `python3 -m http.server 5500`
- sets `cwd` to `${workspaceFolder}/app`
- uses `serverReadyAction`
- opens `http://localhost:%s/index.html`

The launch target must use `/index.html`, not `/` or a server-directory listing.

**Output:** `.vscode/launch.json`

### Phase 5: Integrate and validate

The Orchestrator verifies the integrated result. The Coder or Orchestrator checks file content and browser behavior, then fixes conflicts within the owned files. The final pass should confirm that project data drives visible cards, the launch target opens the dashboard, and the layout remains usable across widths.

**Output:** Verified dashboard implementation

## Dependencies

- Phase 2 depends on the agreed fields in `app/project-data.json`, but the JSON structure can be drafted as the first parallel work item.
- Phase 3 depends on the markup hooks in `app/index.html`, especially `.dashboard` and `.project-card`.
- Phase 4 is independent of markup and styling once `app/` exists, except that `cwd` must point to the app directory containing `index.html`.
- Phase 5 depends on all four implementation files.
- Launch validation cannot pass until `app/index.html` exists and is reachable from the app directory.
- Data validation should happen before visual integration to catch missing fields early.

## Parallel and Sequential Work Decisions

### Can run in parallel

- The Coder can create `app/project-data.json` while the Designer designs the visual direction for `app/styles.css`.
- The Coder can draft `app/index.html` while the Designer prepares styling, as long as both use the agreed `.dashboard` and `.project-card` hooks.
- The Coder can create `.vscode/launch.json` in parallel with app work because it is a separate file and has no CSS or markup ownership conflict.

Parallel work is only safe if the Orchestrator gives the agents the same field and class-name contract before work starts.

### Must run sequentially

- Confirm the data fields before implementing the card rendering loop.
- Confirm the data contract and markup hooks before applying styles to the markup.
- Complete `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json` before integrated browser validation.
- Resolve a rendering or launch failure before considering the implementation complete.

## Edge Cases

- If `project-data.json` cannot be fetched, `app/index.html` should show an explicit error state rather than silently leaving an empty dashboard.
- If `projects` is missing or is not an array, rendering should stop with a clear error instead of attempting an invalid `forEach` operation.
- If a project object lacks a field, the renderer should not throw and should display a readable fallback such as `Unknown` or `Not provided`.
- Empty project arrays should show a useful empty state, not a blank dashboard.
- Status and priority values may contain more than one word and should remain readable on small screens.
- Long project names, owner names, or activity text must wrap rather than overflow cards.
- The app must use relative paths so it works from `http://localhost:5500/`.
- Launching from the repository root must not serve a directory listing; `cwd` must be `${workspaceFolder}/app` and the server-ready URL must include `/index.html`.
- Strict JSON is required for `.vscode/launch.json`; comments and trailing commas must be avoided.
- Browser opening should occur after the server is ready, not before the HTTP server responds.
- If JavaScript is unavailable or JSON loading fails, the page should still communicate its purpose and an error or loading state.

## Validation Expectations

### File and syntax validation

- Verify these files exist:
  - `app/index.html`
  - `app/styles.css`
  - `app/project-data.json`
  - `.vscode/launch.json`
- Parse `app/project-data.json` with `python3 -m json.tool app/project-data.json`.
- Parse `.vscode/launch.json` with `python3 -m json.tool .vscode/launch.json`.
- Confirm `app/project-data.json` has a top-level `projects` array.
- Confirm every project object contains `name`, `owner`, `status`, `recentActivity`, and `priority`.

### Markup and styling validation

- Confirm `app/index.html` contains the exact title `Project Pulse`.
- Confirm `app/index.html` references `styles.css` and `project-data.json`.
- Confirm card markup or generated cards use the class `project-card`.
- Confirm the UI displays status, recentActivity, and priority values.
- Confirm `app/styles.css` contains `.dashboard` and `.project-card`.
- Confirm CSS includes `border-radius`, `box-shadow`, and responsive layout rules.
- Confirm text remains readable and cards do not overflow at narrow widths.

### Launch validation

- Confirm `.vscode/launch.json` is strict JSON with no comments.
- Confirm the launch name is exactly `Run Project Pulse Dashboard`.
- Confirm the configuration uses `python3 -m http.server 5500`.
- Confirm `cwd` is `${workspaceFolder}/app`.
- Confirm `serverReadyAction` exists and opens `http://localhost:%s/index.html`.
- Start the launch configuration and confirm the browser opens the dashboard frontend rather than a directory listing.

### Integrated validation

- Load the app through the launch configuration.
- Confirm multiple project cards appear from `project-data.json`.
- Confirm project names, owners, status, recent activity, and priority are visible.
- Confirm cards have consistent visual treatment and the layout adapts to the viewport.
- Stop the preview server after checking the dashboard.
- Review the final diff for accidental changes outside the assigned file scopes.

## Open Questions

- Which sample project names and team owners should appear in the final data: repository-specific examples or generic products?
- Should status values use a fixed vocabulary such as `Active`, `Planning`, and `At Risk`, or remain free-form strings?
- Should priority use a fixed scale such as `High`, `Medium`, and `Low`, or may sample data use another scale?
- Does Mona expect a particular visual theme or existing repository brand, or may the implementation choose a neutral dashboard style?
- Should project cards be static HTML, or should `app/index.html` fetch and render `app/project-data.json` at runtime? The approved brief requires data usage and visible cards, so runtime fetch with an explicit error state is the preferred implementation unless the team chooses a static fallback.
- Are additional contributor summaries or links required beyond the five specified project fields? The brief does not require them, so they should not block the core implementation.
