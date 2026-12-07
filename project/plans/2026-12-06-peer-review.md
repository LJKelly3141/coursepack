# Peer review on generated assignments (2026-12-06)

Requested by the ECON 740 session (Rex); Logan said "Build a plan, and then get started."
No commit, no version bump, no install without Logan naming it.

## Element names, verified

Real export: `UWRF/Teaching/Econometrics/econ426-export.imscc`,
`g838d18af80afd6f49be5c1d0fddcc9c0/assignment_settings.xml` ("Draft Paper", peer review on):

    <turnitin_enabled>false</turnitin_enabled>
    <vericite_enabled>false</vericite_enabled>
    <peer_review_count>2</peer_review_count>
    <peer_reviews>true</peer_reviews>
    <automatic_peer_reviews>true</automatic_peer_reviews>
    <anonymous_peer_reviews>false</anonymous_peer_reviews>

That assignment had no assign date, so the date element is absent there. Canvas source
(instructure/canvas-lms master):

- `lib/cc/assignment_resources.rb:204` writes `peer_reviews_due_at` (ims_datetime), only when
  set, between `all_day_date` and `assignment_group_identifierref`.
- `lib/cc/importer/standard/assignment_converter.rb:181` reads `peer_reviews_due_at` with
  `get_time_val`, the same as `due_at`; `:192` reads `peer_review_count` as an int;
  `:156-158` the three booleans.
- So the element is **`peer_reviews_due_at`**, not `peer_reviews_assign_at` (that is the
  REST API's name for the same column).

## Schema

On an assignment definition in modules.yml:

    peer_review:
      count: 1            # required, whole number >= 1
      assign: 2026-12-11  # optional; same forms as due: (bare date takes due_time)
      anonymous: false    # optional, default false

- `assign:` converts with `due_stamp()` in `term: timezone:`, like `due:`.
- No `assign:` and no `due:` stops (Canvas has no date to assign on).
- Unknown key under `peer_review:` stops; so does `peer_review:` on a `source_ref:` assignment
  (carried bytes are not regenerated, so the key would be silently ignored).
- Absent: settings file byte-identical to today.

## Steps

1. `R/generate-assignment.R`: `peer_review_for()` validator; template takes the parsed value.
   Present: `peer_reviews_due_at` after `module_locked` (export order), and
   count/peer_reviews/automatic/anonymous after `turnitin_enabled`.
2. `R/cartridge-xml.R`: pass it through. `R/cartridge.R` `needs_timezone()`: count `assign:`.
3. Tests in `tests/testthat/test-cartridge.R`: present (elements, UTC stamp, order), absent
   (unchanged), bad count / unknown key / carried stop.
4. Docs: template `modules.yml` comment, NEWS entry (under an unreleased heading; no version
   bump). Rex's "docs that say peer review is switched on by hand" are not in coursepack
   (grep found none); likely in the ECON 740 repo, which this session does not edit.
5. Run the test file; report.
6. Reply to the data-visulization session, including the re-import answer below.

## Re-import of an existing assignment

`app/models/importers/assignment_importer.rb:111-112`: the importer finds the existing
assignment by `migration_id` (the cartridge identifier) and updates that record.
Workflow state is only set on a new or deleted record (`:126`). Submissions are separate
records the importer does not touch. Peer review flags and `peer_reviews_due_at` are set
on update (`:319-357`). To be confirmed in a throwaway shell:

1. Import the Module 6 cartridge (as already imported live) into a sandbox shell.
2. Act as Test Student (Student View); submit a file to Capstone Draft.
3. Build the cartridge with `peer_review:` and import it into the same shell
   (select the assignment only, or the whole module).
4. Check: still one Capstone Draft (no duplicate); the test submission is still there;
   Peer Reviews is on with count 1 and the assign date shown as Dec 11 in Central time.
