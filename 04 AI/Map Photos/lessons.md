# Map Photos: lessons learned

Patterns from building the single-file app (`index.html`). Newest at the bottom of each section.

## PDF export (pdf-lib)
- Do not refuse rotated pages. Turn the page upright with a transform and swap the box, so regions, notes and photo dots land where they appear on screen. (`uprightPage`)
- pdf-lib plans can lack `OCGs`, `D`, `Order` or `ON` in `OCProperties`. Read them with guarded helpers (`listIn` / `dictIn`), never by direct indexing. Otherwise the export fails with "cannot read properties of undefined (reading 'push')".
- Keep the view-angle arrows in their own optional content group ("View arrows") so they can be switched off in a PDF viewer.
- Photo mode and dot mode differ on purpose: dot mode numbers every placed photo and always adds key pages; photo mode draws the photos with no numbers and no key pages. Check the page count for both (headless Chromium: 1 page photos, 2 pages dots).

## One-file app and offline package
- A literal `</script>` inside an inline script string ends the script early and breaks the whole page ("Unexpected end of input"). Write it as `<\/script>`.
- When inlining assets, match only real asset paths (`/^[\w./-]+$/`). The page's own script text contains the same pattern and gets picked up otherwise.
- The sample project loads from `sample-project/hollywood_bowl.sample.js`. The start screen offers it only if that tag is in `index.html`. The one-file and offline builders strip any `sample-project/` tag, so the sample stays out of downloads. Removing the tag to clean up the downloads also removes the start-screen sample, so do not remove it.

## Canvas interaction
- Do not rebuild the element you are dragging while the pointer is captured. The handle jumps. Click-to-aim (press, move, click again) was smoother than drag-to-aim.
- Pan on plain mouse-down with no tool; scroll wheel zooms around the pointer. Store markup in plan units so it survives zoom.
- Clicking a tool button twice switches it off. Tests that click twice by accident will look broken.

## Panel layout
- Set `--inspector-width` and `--cols` on the root element from one function (`applySidebarWidth`). Clamp the width (min 260, max 75% of the window) and derive the columns from it, so the grid steps from 2 to 6 columns.
- Panel filters (placed / not placed) and a local plan-mode override must not change the saved setting. Pressing a selected option again clears the override.

## Git and GitHub
- A branch can hold several PRs over time. Once one is merged, a new PR from the same branch name is refused (422 "already exists" when the old one is still open) or the push is rejected. Fetch the remote branch, merge it in, resolve, and push. Do not force-push.
- Convert a draft to ready with `POST repos/{owner}/{repo}/pulls/{n}/ccr/ready_for_review`. A `PATCH` with `draft=false` is ignored.
- Merge with `PUT repos/{owner}/{repo}/pulls/{n}/merge` and `merge_method=merge`, only when the user says "merge".

## Testing
- Headless Chromium through Playwright (`NODE_PATH=$(npm root -g)`). Serve the folder with `python3 -m http.server 8765`.
- Running from `file://`, the PDF blob worker logs "A network error occurred." That is harmless: the plan still renders. Test the worker over http.
- Check the downloaded one-file app as well as the live page: open the download, confirm it has no sample data (`Hollywood Bowl sample` absent), and confirm there are no page errors.
