# Map Photos — To-do (reviewed 2026-11-18 against schematic.md)

Legend: [x] built and checked in headless Edge · [ ] not built · [?] built, needs Jimmy's real files

## Step 0: Homepage
- [ ] Homepage with basic instructions (only a "Load a PDF" hint exists)

## Step 1: Site plan viewer + regions
- [x] Load PDF, zoom in/out, Fit, Pan (drag the empty plan with no tool; scroll wheel zooms around the pointer)
- [x] Regions: polyline (double-click to close) and box (any drag direction), text label
- [x] Regions stay put when zooming (stored in plan units)
- [x] Save-as with time suffix: Download PDF gives `<name>_photos_YYYYMMDD-HHMMSS.pdf`
- [x] Notes (text) tool (listed under Markup; saved in JSON; drawn into the PDF)
- [x] Arrow tool (listed under Markup; saved in JSON; drawn into the PDF)
- [x] Cloud tool (listed under Markup; saved in JSON; drawn into the PDF)
- [ ] Multi-page PDFs (page navigation; only page 1 is used)
- [x] Rotated PDF pages (90/180/270): the export turns the page upright, so regions, notes and photo dots land where they are on screen (checked in headless Chromium at all four rotations)

## Step 2: Photos
- [x] Load jpg / jpeg / png in batches; same file can be re-added
- [x] EXIF: time taken, GPS, camera; shown on card (time, pin) and in hover popup; "(file date)" when no EXIF time
- [x] Chronological order
- [x] Small thumbnails in the side panel
- [x] Drag a photo anywhere on the plan (no region needed); drag the marker to move; double-click to remove
- [x] Drop image files straight from the desktop onto the plan: imported and placed where dropped
- [x] Key numbers: a placed photo shows on the plan as a numbered circle (1, 2, 3 ...); hover the circle to see the photo. Number kept in the JSON as `key`; on the PDF the number is in each photo's caption
- [x] Marker size scales with zoom; ⚙️ Settings (toolbar button or corner gear) has a live size slider for all photos, even after they are placed, plus Reset. Saved in the project JSON
- [x] Load a folder of photos (keeps relative paths) as well as individual files; each load is recorded as an import batch
- [x] Region tag comes from where the photo sits (shown as the region name, "on plan", or "not placed")
- [x] Region filter checkboxes hide cards and plan markers
- [x] View-angle arrow on a photo (toggleable): select a dot, click its tip, move, click to aim; arrows are their own layer, toggled by the Arrows button in the header; saved as `view` in the JSON. Exported as a "View arrows" layer in the PDF
- [x] HEIC/HEIF: converted to JPEG in the page (heic2any); time, GPS and camera are read from the HEIC itself
- [?] HEIC from a real iPhone (Live Photos, HDR, very large files) and conversion speed with 100+ photos
- [?] Real phone photos: orientation, EXIF on large files, performance with 100+ photos

## Step 3: Hover and linkage
- [x] Hover (~0.25 s) shows an enlarged photo with metadata
- [ ] Zoom further inside the hover popup
- [x] 💾 Save JSON: one small `.mapphotos.json` listing the plan and photos by name/path/size/dates, import batches, EXIF time/GPS/camera, regions, positions and photo size. No pixels. Chrome/Edge open a Save dialog at the Desktop and later saves overwrite the same file; other browsers download it
- [x] 📂 Open JSON + link dialog: choose the folder (or files); matched by path, then name+size, then unique name. Works in a fresh browser profile
- [x] Missing photos stay on the plan as "file missing" tiles; 🔗 Link files supplies them later
- [x] Template and field guide: `templates/project.template.json`, `templates/project.fields.md`
- [x] Auto-save to the browser's local cache (keeps the pixels so Resume needs no linking); "Resume" offered on the next visit; switch off or clear in Settings
- [x] Every save/export reports its result in the toolbar: verified (read back), cancelled, or failed with the reason and an automatic download fallback; "unsaved changes" flag; Settings switch for plain downloads
- [?] The real Save/folder dialogs on Jimmy's machine: tested with real file handles (browser private file system) plus failure cases, but the earlier "didn't save" report was never reproduced. Ask what the status line says next time
- [x] Works over http(s) from a sub-path (GitHub Pages style): real PDF worker, HEIC, exports, Resume
- [?] Safari/iPad and Firefox (fallback downloads only), "Load a folder" on iPad
- [ ] Publish: own repo + GitHub Pages (index.html + libs/)
- [ ] Browsers hide real disk paths, so `path` is a name or folder-relative path. If you want true absolute paths in the JSON, they would have to be typed in or the app moved to a desktop shell
- [ ] Warn when a linked file's size differs from the JSON (file edited since)

## Step 4: PDF with photos
- [x] Richard's version (this branch): each placed photo is a numbered dot on the plan (movable Stamp annotation); a key page after the plan shows each dot beside its photo, in number order, with region, time and file name
- [ ] Decide whether Richard's version goes to main (main has moved on since V1; V1 is tag `v1`)
- [x] Download PDF with photos at their locations, plus region outlines/labels and a "Region | time" caption
- [x] Each photo is a PDF Stamp annotation (its own movable object with the JPEG, frame and caption), not drawn into the page; the plan stays as-is underneath
- [ ] Region outlines, labels and markup (notes, arrows, clouds) are still drawn into the page, so they are not selectable in Bluebeam
- [?] Open the exported PDF in Bluebeam/Acrobat and confirm a photo stamp can be selected, moved, resized and deleted
- [x] Round-trip checked before photos became annotations: exported PDF reopened with 3 images in the right place
- [ ] Re-check the round trip with photo annotations (reopen the exported PDF)
- [ ] Option for full-size photos (currently re-encoded to max 1600 px to keep the file a sensible size)
- [x] 🖼️ Download photos: every photo on the plan, renamed `RegionName_##` (numbered by time taken within each region; `NoRegion_##` outside any region), plus `_manifest.csv` mapping new name to original name, region, time, GPS and plan position. Chrome/Edge: pick a folder (a new timestamped sub-folder is made, nothing overwritten); otherwise, or via Settings, a ZIP
- [?] HEIC photos download as the converted JPEG (EXIF is not carried into the JPEG; the manifest keeps time/GPS)
- [?] Open exported PDF in Bluebeam and confirm it edits cleanly

## Design
- [x] Restyled to ARCHIVE / DRAFT v1.0: paper/ink palette, IBM Plex Mono + Newsreader + Barlow Condensed (self-hosted), square 1px-border controls, Lucide line icons (1.5px) instead of emoji, header title block / tool rail / inspector / status footer layout
- [x] Reusable `archive-draft/` folder (CSS tokens + components + fonts) to copy into other sites
- [?] Touch size: buttons are 32px and tool buttons 38px per the system, below the 48px touch targets used for kids' iPad apps. Check on the iPad; bump `--btn-h`/tool size there if needed
- [ ] PDF export still uses Helvetica for labels and captions (could embed IBM Plex Mono)
- [ ] Custom icons (French curve etc.) not needed yet; Lucide only

## Housekeeping
- [x] pdf.js, pdf-lib, heic2any and JSZip are vendored in `libs/` (no network needed; verified zero requests)
- [x] Photos/PDFs/exports git-ignored
- [ ] Add `/04 AI/patterns.md` entry for the headless Playwright + Edge test recipe
- [ ] Commit (nothing since the last commit is committed)
- [x] Numbers close the gap when a placed photo is removed (dots after it move down; key page follows)
- [x] Whole app as one HTML file (Settings: "Download the whole app as one HTML file"): libraries, plan and every photo inside, original file names kept; opens from disk with the project loaded. Needs the app opened from a web address (or the folder next to libs/) to bundle the libraries
- [x] Offline package (.zip, Settings → Download offline package): `offline mapper.html` runs with no internet and no other files; `<plan> project.html` is the same app with the current project inside. Map view tiles still need internet
- [x] Numbering routes (route tool): draw lines in the order photos should be numbered; each placed photo joins its nearest route and is numbered along it in the drawn direction; routes are taken in the order drawn; numbers update automatically; saved as `number_routes` in the JSON
- [x] Photo panel: drag its left edge to widen it; the grid goes to 2–6 columns
- [x] Settings → "Plan shows placed photos as": numbered dots or the photos themselves (saved with the project)
- [x] Photos panel: Show placed / not placed, and a local "Plan as" Dots/Photos override (press again to clear)
- [x] PDF: dots mode numbers every placed photo and always adds the key pages (a missing file keeps its box); photo mode draws the photos on the plan with no numbers or key pages
- [x] Sample project removed from the app. Settings → "Download the app as one HTML file (blank)" gives one file, no plan or photos, that opens from disk; load a PDF in it as usual
