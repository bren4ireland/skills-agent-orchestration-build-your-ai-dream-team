# Project Pulse Implementation Plan

## Summary

Build Mona’s Project Pulse as a small, dependency-free static dashboard for contributors. It will show active projects, owners, statuses, recent activity, priority/risk, and concise summaries using accessible project cards.

The repository currently provides the Project Pulse brief, custom agents, workflow checks, and VS Code task configuration, but does not yet contain the required `app/` files, `.vscode/launch.json`, or implementation plan.

## File ownership

| File | Owner | Responsibility |
|---|---|---|
| `app/index.html` | Coder | Create the semantic page structure, dashboard title, project-card rendering, JSON loading, loading/error states, and references to CSS/data. |
| `app/styles.css` | Designer | Define the visual system, responsive layout, card styling, status badges, priority treatment, spacing, typography, focus states, and accessibility-aware contrast. |
| `app/project-data.json` | Coder | Provide valid static project data using a top-level `projects` array. |
| `.vscode/launch.json` | Coder | Add the `Run Project Pulse Dashboard` configuration, serving from `app/` and opening `index.html`. |

Only these four implementation files should be changed or created for this feature, in addition to this plan.

## Designer responsibilities

The Designer will:

- Establish the information hierarchy for the dashboard header, project summary, cards, status, activity, and priority.
- Implement `app/styles.css`.
- Include deterministic selectors including `.dashboard` and `.project-card`.
- Create a polished card-based layout with rounded corners, shadows, readable spacing, clear typography, and responsive columns.
- Style status and priority badges with sufficient contrast and non-color cues where practical.
- Provide visible keyboard focus states and respect reduced-motion preferences.
- Ensure the layout remains usable on narrow screens without horizontal scrolling.
- Report design decisions and any remaining visual risks to the Orchestrator.

The Designer must not modify `app/index.html`, `app/project-data.json`, or `.vscode/launch.json`.

## Coder responsibilities

The Coder will:

- Implement `app/index.html` with semantic HTML, the exact visible title `Project Pulse`, and a reference to `styles.css`.
- Load `app/project-data.json` from the page and render one `.project-card` per project.
- Render each project’s `name`, `owner`, `status`, `recentActivity`, and `priority`.
- Include contributor-friendly summary text and accessible labels or headings for card fields.
- Add clear loading and fetch-error states so a failed data request is understandable.
- Create valid `app/project-data.json` with multiple representative projects and the required fields.
- Create strict, comment-free `.vscode/launch.json`.
- Configure the launch entry as `Run Project Pulse Dashboard`.
- Use `python3 -m http.server 5500`, set `cwd` to `${workspaceFolder}/app`, and use `serverReadyAction` to open `http://localhost:%s/index.html`.
- Validate the implementation and report files changed, checks performed, and remaining risks.

The Coder must not modify `app/styles.css` unless the Orchestrator explicitly resolves an integration issue.

## Ordered implementation steps

### 1. Confirm requirements and contracts

**Owner:** Orchestrator/Planner  
**Files:** Read-only review of `.github/project-pulse-brief.md`, agent definitions, workflows, and existing VS Code configuration.

Confirm:

- Required files and exact paths.
- Required JSON field names.
- Required CSS hooks and visual behaviors.
- Required launch name, command, working directory, and URL.
- Existing workflow checks and keyphrases.
- That no framework, package manager, or build step is needed.

**Dependency:** Must complete before implementation assignments.

### 2. Establish the data and markup contract

**Owner:** Orchestrator/Coder  
**Files:** Planning contract only; implementation follows in assigned files.

Agree that:

- JSON has the shape `{ "projects": [ ... ] }`.
- Every project has non-empty `name`, `owner`, `status`, `recentActivity`, and `priority`.
- HTML uses stable hooks such as `.dashboard`, `.project-card`, and field-specific classes or data attributes.
- The page fetches `project-data.json` relative to `index.html`, making it work from the `app/` server root.
- Status and priority are displayed as text, not conveyed only through color.

**Dependency:** Must precede final HTML implementation. The schema itself is already specified by the brief, so the data and style work can begin after this contract is confirmed.

### 3. Implement data and launch configuration in parallel with styling

#### 3a. Designer: visual implementation

**File assignment:** `app/styles.css`

Implement the responsive dashboard styling, card grid, badges, spacing, contrast, focus states, and reduced-motion behavior.

#### 3b. Coder: static data and preview configuration

**File assignments:** `app/project-data.json`, `.vscode/launch.json`

Create valid project data and the VS Code launch configuration. The launch configuration must:

- Be strict JSON with no comments.
- Include `version` and `configurations`.
- Include the exact name `Run Project Pulse Dashboard`.
- Run `python3 -m http.server 5500`.
- Set `cwd` to `${workspaceFolder}/app`.
- Open `http://localhost:%s/index.html` through `serverReadyAction`.

**Parallel decision:** These tasks can run in parallel because they use non-overlapping files and depend only on the already-defined requirements.

### 4. Implement the page and integration

**Owner:** Coder  
**File assignment:** `app/index.html`

After the Designer’s CSS hooks and the Coder’s data contract are available, implement the page:

- Link `styles.css`.
- Reference `project-data.json`.
- Render a visible Project Pulse heading and dashboard container.
- Fetch and parse the JSON.
- Render all projects as `.project-card` elements.
- Show name, owner, status, recent activity, priority, and summary content.
- Provide loading, empty-data, and fetch/parse error states.
- Use semantic headings, lists or grouped fields, accessible badge text, and keyboard-friendly controls if any interaction is added.

**Dependency:** This is sequential after the data/schema and CSS hook decisions. It must not be finalized before Designer and Coder agree on the shared class names.

### 5. Integration review

**Owner:** Orchestrator, with Designer and Coder  
**Files:** All four implementation files

Review for:

- File ownership compliance.
- Consistent class names between HTML and CSS.
- Correct JSON field names and rendering.
- No accidental server-directory view.
- Correct launch working directory and URL.
- No unrelated repository changes.

If integration problems are found, the Orchestrator assigns the smallest possible fix to the responsible specialist.

### 6. Validation and handoff

**Owner:** Orchestrator/Coder  
**Files:** Validation is read-only; any final fixes remain limited to the four assigned files.

Run the checks below, then report the final result and known limitations to the learner.

## Dependencies

1. The repository brief defines the required fields, files, and launch behavior.
2. The JSON schema must be agreed before HTML rendering is finalized.
3. Designer CSS hooks and Coder HTML hooks must match.
4. `app/index.html` must load the JSON through HTTP; opening it directly with a `file://` URL may fail because browsers commonly restrict fetch requests from local files.
5. The VS Code launch configuration depends on Python 3 being available in the Codespace.
6. Browser preview validation depends on the launch server successfully binding to port `5500`.
7. No external runtime libraries or build tools are required.

## Work that can run in parallel

After the contract is confirmed:

- Designer can implement `app/styles.css`.
- Coder can create `app/project-data.json`.
- Coder can create `.vscode/launch.json`.

These tasks have non-overlapping file scopes.

## Work that must run sequentially

- Requirements review must precede all implementation.
- The JSON/schema and CSS hook contract must precede final `app/index.html` integration.
- HTML/CSS/data integration review must follow all implementation tasks.
- Browser launch validation must follow creation of `.vscode/launch.json` and all app files.
- Any final handoff must follow validation.

## Edge cases and risks

- Missing or malformed JSON should produce a readable error state rather than a blank dashboard.
- An empty `projects` array should display an explicit empty-state message.
- Missing individual fields should not cause the entire page to fail; use safe fallback text where appropriate.
- Status and priority values may vary in capitalization, so styling should not depend solely on exact values.
- Long project names, owners, or activity text must wrap without breaking the card layout.
- Small screens must stack cards and preserve readable spacing.
- Keyboard users need visible focus indicators.
- Status and priority must remain understandable without color alone.
- Reduced-motion users should not receive unnecessary animated transitions.
- Port `5500` may already be occupied; the launch configuration is deterministic, so the user should stop conflicting servers before launching.
- Opening the server root rather than `/index.html` may show a directory listing; `serverReadyAction` must include the explicit `index.html` target.
- The app should not introduce a separate JavaScript file because the required deliverable is the three-file static app; page rendering logic should remain in `app/index.html`.

## Validation expectations

### Static validation

- Confirm all required files exist:
  - `app/index.html`
  - `app/styles.css`
  - `app/project-data.json`
  - `.vscode/launch.json`
- Parse `app/project-data.json` with a JSON parser.
- Parse `.vscode/launch.json` with a JSON parser.
- Confirm `app/index.html` includes:
  - `Project Pulse`
  - `styles.css`
  - `project-data.json`
  - `project-card`
  - `status`
  - `recentActivity`
  - `priority`
- Confirm `app/styles.css` includes:
  - `.dashboard`
  - `.project-card`
  - `border-radius`
  - `box-shadow`
- Confirm every project object contains `name`, `owner`, `status`, `recentActivity`, and `priority`.
- Confirm launch configuration includes:
  - `Run Project Pulse Dashboard`
  - `python3 -m http.server 5500`
  - `${workspaceFolder}/app`
  - `index.html`
  - `serverReadyAction`

### Runtime validation

1. Start **Run Project Pulse Dashboard** from VS Code Run and Debug.
2. Confirm the browser opens `http://localhost:5500/index.html`.
3. Confirm the Project Pulse UI appears instead of a directory listing.
4. Confirm multiple project cards are visible.
5. Confirm each card displays owner, status, recent activity, and priority.
6. Confirm the layout is usable at desktop and narrow viewport widths.
7. Confirm keyboard focus is visible.
8. Temporarily test invalid or unavailable data and confirm an understandable error state appears.
9. Stop the preview server after validation.

### Repository validation

- Review the diff and confirm only the planned files were created or changed.
- Run the repository’s existing validation script where applicable.
- Do not stage, commit, or push as part of implementation planning; Git operations remain under the learner’s control.

## Open questions

- No product-specific project names, owners, status vocabulary, or color palette were supplied. Use representative contributor-friendly sample projects and clearly readable status/priority labels.
- The brief does not require filtering, sorting, editing, or persistence; these should remain out of scope.
- The brief does not specify a browser/debugger type, so the launch configuration should use the repository-required Python server and `serverReadyAction` rather than adding unnecessary tooling.
