# SACE Revision Apps — South Australia (2027)

Independent free revision-app collection by Daniel Kerrison, with AI assistance. It follows the Queensland QCAA, NSW HSC and Victorian VCE collections.

## Hub
- `index.html`: responsive searchable roadmap with a stage filter, favourites, availability filter and interstate navigation.
- `robots.txt`, `sitemap.xml`: indexing foundation. Include only released public URLs in the sitemap.
- 120 planned pathways, initially no released apps; subject availability and assessment formats must be checked against the official applicable 2027 subject outlines before release.
- SACE Stage 1 (generally Year 11) and Stage 2 (generally Year 12) are distinct; a Stage 2 exam simulator is appropriate only for an examination subject. Other external components receive preparation guidance matching the assessed task, not a fabricated exam.

## Release conventions
The index is the source of truth for directory status. Every planned resource has a unique `data-file` path (e.g. `sace-robotic-and-electronic-systems-stage-1.html`) and a `data-kind` of stage1, stage2 or external. On releasing an app, replace the corresponding planned span with `<a class="slot live" data-kind="stage1" href="FILENAME"><span>Stage 1</span><small>Open app</small></a>` (use `external` in the class for external resources). Update the sitemap with the released URL. Do not present an unavailable app as live. The hub auto-counts live links at runtime.

Suggested app standards: use the existing standalone v3.1 master structure (or later validated improvements); stage-specific syllabus coverage, original practice items, numerical and MCQ marking tests, explicit written-response marking guidance, seeded generation when appropriate, teacher tools, printable tasks, local storage scoped to SACE app identifiers, offline use and a Main Hub link. Use subject-specific performance standards and assessment modes. Do not imply a practice score is an official SACE grade.

Analytics are deliberately disabled until a dedicated GoatCounter site code is created and verified; do not reuse QLD, NSW or VIC counters. Future analytics must only run on the hosted SACE Pages path, never offline.

## Authoritative references
- https://www.sace.sa.edu.au/teaching/subjects
- https://www.sace.sa.edu.au/studying/your-sace/what-is-the-sace
- https://www.sace.sa.edu.au/documents/652891/ddb4a5dc-0c02-4287-adbd-70944a6cb66c (2026 examination schedule, initial planning reference)
- https://www.sace.sa.edu.au/web/design-technology-and-engineering/overview
- https://www.sace.sa.edu.au/web/design-technology-and-engineering/external-assessment

The initial roadmap excludes modified and local program variants and recognised VET/community learning; language availability is school-dependent. Verify changes to the 2027 subject outlines before creating each app.
