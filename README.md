# Safety Coordinator — V2.3.2

A reusable laptop workspace for different construction projects, with an ELU-style START menu, a compact royal-blue safety command panel, light/dark app modes and illuminated day/night active-construction backgrounds.

## Upload to Safety-Co-ordinator

1. Extract this ZIP.
2. Upload **all four files** to the root of your **Safety-Co-ordinator** repository: index.html, safety-site-background.webp, safety-site-night.webp and README.md.
3. Commit to main. Keep GitHub Pages on main / (root).
4. Wait for the Pages deployment to succeed, then refresh the existing website. The START panel now has transparent glass styling and closes when you click anywhere outside it.

This package belongs only in Safety-Co-ordinator. Do not upload it into ELU or HIP. It has not been published by the assistant.

## Desktop and themes

Select the round **START** button at the bottom left for all 15 existing safety modules. Module names and order are shared across projects. Use the search in START to find a module. New project and Backup are also in START; the current project selector stays in the top bar. The START panel uses a narrow transparent glass surface. Clicking outside it or pressing Escape closes it; the dashboard stays sharp and undimmed. The persistent saved/version badge has been removed from view. The desktop keeps the site photograph clear, with one compact navy-glass command panel showing four priorities and the first two pending follow-ups. Round dock buttons provide Dashboard, Inspection, Observation, Documents and Toolbox access. All registers remain available in START.

Use **Night site / Day site** to change the background lighting. Night is the initial scene in this version. Use **Dark / Light** separately to change the app controls and document windows. Both choices are remembered on this browser and do not alter project records. Printing uses the light layout in either mode. Both backgrounds show the same illustrative site under active construction, with the blue-helmet coordinator near the centre, exposed concrete, scaffolding, formwork and materials visible to the left. The command panel sits at the right edge so it does not hide the main construction details. Night mode has work floodlights and reflections. These generated images are not actual project evidence.

## Login

User ID: **saisarwin**. Use your existing app password. The password is not included in this package. This version needs HTTPS, as provided by GitHub Pages. It locks when refreshed, when you select Lock, or after 15 minutes without interaction.

This is a browser app lock, not server account management. GitHub source files remain public. Project contents are encrypted before saving in the browser. There is no multi-user access control or automatic cloud sync in this Safety version.

## Projects

Use **START → New project**, enter its name and reference, then select the project from **Project** in the top bar. Each project has separate registers, notes and attachments. New projects start empty. You can edit project particulars under Project & Contractors.

The first project contains only the reference provided:

**MOE/SCD/LA/GOVT/BLDG/2026/OCT/T16**

Its short display name is MOE · T16; no official project name has been invented. The separate Demo workspace contains sample records for trying the design. No submitted RA documents, ELU/HIP residents, photos or statuses were imported.

## Saving and evidence

Create or edit a record under its module and choose Save record. Photos and PDF, DOCX, XLSX, CSV or TXT attachments up to 10 MB each are supported. Replacing an attachment requires selecting a new file; otherwise the existing attachment is retained.

Saved records stay in this browser profile on this laptop. Browser storage limits apply. Private browsing, clearing site data or losing the browser profile can remove the workspace. **Use Backup regularly** and keep the encrypted file and your password. Restoring a Safety backup requires explicit confirmation and replaces only this Safety workspace. It does not access ELU. A conflicting save from another tab is rejected rather than overwriting its newer data; export a backup and reload the stale tab.

## Scope

This is an initial project workspace, not a certified compliance system. Forms are general registers; use your company's approved templates and site procedures. A typed name or status does not approve work, issue a permit or certify an inspection. CSV export and browser Print / Save as PDF are available. Submitted RA originals were not changed. The generated background is illustrative, not project evidence.

## Checks

JavaScript syntax and isolated functional tests cover START menu navigation/search, all 15 common menu names, the four-card dashboard, independent day/night and light/dark preference persistence, correct/incorrect login, project creation and separation, record editing, attachments, encrypted browser storage, refresh persistence, lock/unlock and stale-tab conflict protection. The night-site desktop, day/night backgrounds and START menu presentation were inspected in a browser using a sample-only design fixture. Authenticated workflows were tested in an isolated DOM and database, not by signing into your live website.

## Future code updates

Preserve the existing AUTH credential parameters and the safety-coordinator-workspaces-v1 database name. Changing the configured key derivation salt or password requires an explicit data migration; do not reset or delete saved project data during a design update.
