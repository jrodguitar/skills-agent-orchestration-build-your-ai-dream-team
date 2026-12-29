# Mona's Project Pulse Dashboard Implementation Plan

## Summary

Build a lightweight, static **Project Pulse** dashboard that helps Mona's contributors quickly scan active projects, ownership, status, recent activity, and priority or risk. The implementation will add four deliverables:

- `app/index.html` — the dashboard structure and data-driven project-card rendering
- `app/styles.css` — polished, responsive, accessible visual styling
- `app/project-data.json` — the top-level `projects` data source
- `.vscode/launch.json` — a strict JSON VS Code launch configuration named **Run Project Pulse Dashboard**

The repository does not currently contain an `app/` implementation or a learner-owned `.vscode/launch.json`, so all four deliverables must be created rather than modified. The dashboard will use no build system or external package. It will be served with `python3 -m http.server 5500` so `project-data.json` can be fetched reliably and VS Code opens `http://localhost:%s/index.html`, not a directory listing.

## Ordered implementation steps

1. **Establish the implementation contract**
   - The Orchestrator confirms the brief's required fields and file ownership.
   - Agree on a stable card DOM contract before `app/index.html` is implemented:
     - use a `.dashboard` region for the dashboard
     - use `.project-card` on each project card
     - expose project name, owner, status, `recentActivity`, and priority
     - include a visible heading whose exact text is `Project Pulse`
   - Assign design direction to the Designer and implementation work to the Coder.

2. **Create the project data**
   - Owner: Coder.
   - File: `app/project-data.json`.
   - Create a strict JSON object with a top-level `projects` array.
   - Give every project:
     - `name`
     - `owner`
     - `status`
     - `recentActivity`
     - `priority`
   - Use representative, contributor-friendly sample values and keep property names exactly as specified.

3. **Create the visual system and styling**
   - Owner: Designer.
   - File: `app/styles.css`.
   - Define the `.dashboard` layout and `.project-card` card treatment.
   - Add clear typography, readable spacing, border radius, box shadows, status and priority affordances, hover/focus states, and a responsive grid.
   - Provide accessible color contrast and do not communicate status or priority by color alone.
   - Include reduced-motion support and a layout that remains usable at narrow viewport widths.

4. **Create the dashboard markup and rendering**
   - Owner: Coder.
   - File: `app/index.html`.
   - Add the exact title `Project Pulse`, semantic page structure, dashboard and card hooks, and references to `styles.css` and `project-data.json`.
   - Fetch the JSON over the local HTTP server, validate that the response contains a `projects` array, and render one classed `.project-card` for each project.
   - Display name, owner, status, recent activity, and priority in explicit, readable fields.
   - Add meaningful loading and error states and keep markup in place if JavaScript cannot render data.
   - Reference styles before the body and place rendering script behavior deterministically in the document.

5. **Create the VS Code launch configuration**
   - Owner: Coder.
   - File: `.vscode/launch.json`.
   - Use strict JSON with no comments.
   - Add a launch configuration named exactly `Run Project Pulse Dashboard`.
   - Set `cwd` to `${workspaceFolder}/app`.
   - Run `python3 -m http.server 5500`.
   - Add `serverReadyAction` that opens `http://localhost:%s/index.html` in the external browser.
   - Do not serve or open the workspace root.

6. **Integrate and validate**
   - Owner: Orchestrator, with Coder and Designer available for targeted fixes.
   - Review all four files for file ownership, JSON validity, reference correctness, accessibility, and responsive behavior.
   - Start the launch configuration and verify the browser shows the dashboard frontend.
   - Stop the server after validation and report the completed state and any remaining risk.

## File assignments

| File | Primary owner | Responsibility |
| --- | --- | --- |
| `app/index.html` | Coder | Semantic structure, stylesheet/data references, fetch/render behavior, loading/error states, and exact `.project-card` markup |
| `app/styles.css` | Designer | `.dashboard` and `.project-card` layout, polished card styling, responsive behavior, contrast, focus states, and visual hierarchy |
| `app/project-data.json` | Coder | Strict top-level `projects` array and records containing `name`, `owner`, `status`, `recentActivity`, and `priority` |
| `.vscode/launch.json` | Coder | Strict launch JSON that serves `app/` on port 5500 and opens `index.html` through `serverReadyAction` |

## Designer responsibilities

The Designer should provide visual and accessibility direction and may implement `app/styles.css` within the approved file scope.

- Establish clear information hierarchy: title, dashboard summary, project cards, status, and priority.
- Use project cards, rounded corners, shadows, consistent spacing, and readable typography.
- Make status and priority visually distinct without relying on color as the only signal.
- Create deterministic hooks `.dashboard` and `.project-card`.
- Add keyboard-visible focus styles and semantic class names that support Coder markup.
- Ensure the layout adapts to desktop and mobile widths and avoids horizontal overflow.
- Do not modify `app/index.html`, `app/project-data.json`, or `.vscode/launch.json` unless the Orchestrator explicitly changes file ownership.

## Coder responsibilities

The Coder should implement the static HTML, data, and launch tooling while preserving the Designer's CSS contract.

- Create `app/index.html` and render project cards from `app/project-data.json`.
- Create valid `app/project-data.json` with the exact required top-level and project fields.
- Create `.vscode/launch.json` as strict JSON for **Run Project Pulse Dashboard**.
- Keep JavaScript simple and deterministic, and avoid external frameworks or runtime dependencies.
- Use explicit, informative fetch and JSON error handling.
- Validate the files with repository-appropriate commands and browser/server checks.
- Do not redesign `app/styles.css`; coordinate with the Designer for markup hooks needed by styling.

## Dependencies

- `app/index.html` depends on the data shape in `app/project-data.json` and the CSS hooks in `app/styles.css`.
- `app/styles.css` depends on the agreed dashboard/card markup names but can be drafted independently once the contract is fixed.
- `.vscode/launch.json` depends on the app directory existing and `app/index.html` being the served entry point.
- The browser rendering check depends on launch configuration integration and a successful HTTP fetch of `app/project-data.json`.
- Integration validation depends on completion of all four files.

## Parallel work decisions

- **Parallel Phase A:** after the markup contract is agreed, the Designer may create `app/styles.css` while the Coder creates `app/project-data.json`.
- **Parallel Phase B:** the Coder may create `.vscode/launch.json` at the same time as `app/project-data.json`, because the launch file does not change HTML, CSS, or data.
- The Designer and Coder may coordinate markup hook names while working in separate files.
- These tasks should run in parallel only while file scopes remain disjoint and there is no need to rewrite an already accepted file.

## Sequential work decisions

1. Fix the required data fields and DOM/CSS contract before parallel implementation begins.
2. Start `app/index.html` after the data shape and `.dashboard`/`.project-card` hooks are confirmed.
3. Complete all four files before launch or browser integration validation.
4. Make CSS fixes after Coder markup is present, because visual adjustments depend on the real card structure.
5. Change launch configuration only after confirming the app entry point exists and has the correct file name.

## Edge cases

- Opening `app/index.html` through `file://` may block JSON fetching; the launch configuration and validation must use HTTP.
- A missing, malformed, or empty `projects` array should produce an informative dashboard state, not a blank page.
- Network or JSON parsing failures should include a concise retry or troubleshooting message.
- Long project names, owner names, or recent-activity text must wrap without overflowing cards.
- Narrow viewports should retain a single usable card column; wide viewports should use a readable grid without stretching cards excessively.
- Status and priority values may vary, so rendering should not depend on a hard-coded subset beyond text labels and optional style variants.
- Missing optional text should not break card rendering; required fields are still validated where feasible.
- The launch server must return `index.html` directly and must not leave VS Code opening the app directory as a listing.
- Port 5500 may already be occupied; validation should report that rather than silently changing the launch contract.
- JavaScript should degrade gracefully to a clear loading or unavailable-data state if rendering fails.

## Validation expectations

- `app/project-data.json` passes `python3 -m json.tool`.
- `.vscode/launch.json` passes `python3 -m json.tool` and contains no comments.
- The launch name is exactly `Run Project Pulse Dashboard`, `cwd` is `${workspaceFolder}/app`, and the command is `python3 -m http.server 5500`.
- `serverReadyAction` uses `http://localhost:%s/index.html` and opens the external browser.
- `app/index.html` contains exact title `Project Pulse`, references `styles.css` and `project-data.json`, and renders elements with class `project-card`.
- Rendered cards expose name, owner, status, `recentActivity`, and priority text.
- `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`, `box-shadow`, and responsive rules.
- Start the launch configuration and confirm the browser URL ends in `/index.html` and displays cards rather than an HTTP directory listing.
- Use a local HTTP request to confirm index, CSS, and JSON endpoints are served successfully.
- Check desktop and narrow/mobile layouts for clipping, unreadable text, card overflow, and keyboard-visible focus.
- Review the integrated result for semantic headings, readable contrast, and status/priority labels that are not conveyed by color alone.
- No build tooling or external dependencies should be required.

## Open questions

- Which sample project names and owners should appear in the initial dashboard, if Mona has not supplied a final dataset?
- Should status values use a controlled vocabulary such as Active, At Risk, Blocked, or another repository-approved set?
- Should priority use a numeric scale, labels such as High/Medium/Low, or a risk indicator?
- Is `recentActivity` intended to be a preformatted sentence or a timestamp plus text? The implementation should preserve the supplied string for the first pass.
- Should the existing brief's contributor-friendly summary be represented by a new optional data field, or is the project name plus owner/activity/priority sufficient for the requested static dashboard?
- Is the launch configuration's browser-opening behavior expected to work through VS Code `serverReadyAction`, or may the same server be started and opened manually during validation?
