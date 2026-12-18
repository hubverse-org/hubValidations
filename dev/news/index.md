# Changelog

## hubValidations (development version)

## hubValidations 4.0.0

This release reworks sample validation. Sample IDs are now checked
against the hub’s config, a modeling task can mix samples with different
compound task ID sets, and samples that partly overlap fail. Sample
validation is also faster.

### Breaking Changes

#### Sample IDs

- New check
  [`check_tbl_spl_ids()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_spl_ids.md)
  fails sample `output_type_id`s that do not match the `type` and
  `max_length` configured in `output_type_id_params`. When `type` is
  `"integer"`, each sample ID must be a non-negative integer written
  with digits only and without leading zeros, so `"s1"`, `"1.5"` and
  `"01"` fail. When `type` is `"character"`, each sample ID must have at
  most `max_length` characters and contain only ASCII letters, digits,
  `_`, `-` and `.`, so a file that passed before can now fail if its
  sample IDs contain other characters. It also fails sample rows with a
  missing or empty `output_type_id`.
  [`validate_model_data()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_model_data.md),
  [`validate_submission()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_submission.md)
  and
  [`validate_pr()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_pr.md)
  run it before the other sample checks, and their output contains a new
  `spl_ids` element. When it fails, the other sample checks do not run.
  Sample IDs longer than the `max_length` set in the hub’s config were
  previously accepted by mistake, and now fail
  [`check_tbl_spl_ids()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_spl_ids.md)
  ([\#406](https://github.com/hubverse-org/hubValidations/issues/406)).

#### Compound task ID sets

- Samples in one modeling task may now have different compound task ID
  sets, as long as each matches or is coarser than the configured
  `compound_taskid_set`. For example, with a `compound_taskid_set` of
  `reference_date` and `location`, each sample is a trajectory across
  horizons for a single location. A file can now also contain samples
  with a compound task ID set of `reference_date` only, which are joint
  across locations as well as horizons. Samples joint across locations
  `A1` and `A2` can sit beside samples for location `B` alone
  ([\#400](https://github.com/hubverse-org/hubValidations/issues/400)).
- New check
  [`check_tbl_spl_overlap()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_spl_overlap.md)
  fails samples that partly overlap. For example, with a
  `compound_taskid_set` of `reference_date` and `location`, samples with
  a compound task ID set of `reference_date` only are joint across
  locations, and a sample joint across locations `A1` and `A2` beside a
  sample joint across `A2` and `B` fails.
  [`validate_model_data()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_model_data.md),
  [`validate_submission()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_submission.md)
  and
  [`validate_pr()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_pr.md)
  run it, and their output contains a new `spl_overlap` element. Their
  new `allow_overlapping_samples` argument skips it
  ([\#402](https://github.com/hubverse-org/hubValidations/issues/402)).
- [`get_tbl_compound_taskid_set()`](https://hubverse-org.github.io/hubValidations/dev/reference/get_tbl_compound_taskid_set.md)
  no longer errors when samples in a modeling task have different
  compound task ID sets. It returns every task ID detected as compound,
  with each set in a `sets` attribute
  ([\#400](https://github.com/hubverse-org/hubValidations/issues/400)).
- [`validate_model_data()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_model_data.md),
  and so
  [`validate_submission()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_submission.md)
  and
  [`validate_pr()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_pr.md),
  no longer run
  [`check_tbl_spl_compound_tid()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_spl_compound_tid.md),
  and their output no longer contains a `spl_compound_tid` element
  ([\#377](https://github.com/hubverse-org/hubValidations/issues/377)).

### Bug fixes

#### Duplicate rows

- [`check_tbl_rows_unique()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_rows_unique.md),
  and so
  [`validate_model_data()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_model_data.md),
  [`validate_submission()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_submission.md)
  and
  [`validate_pr()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_pr.md),
  now fails rows that share task ID, `output_type` and `output_type_id`
  values but differ in `value`. It previously ignored the wrong column,
  so it only caught rows that were identical including `value`
  ([\#431](https://github.com/hubverse-org/hubValidations/issues/431)).

#### Sample checks

- [`check_tbl_spl_n()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_spl_n.md)
  and
  [`check_tbl_spl_non_compound_tid()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_spl_non_compound_tid.md)
  now check a coarser sample in every combination of compound task ID
  values it covers.
  [`check_tbl_spl_n()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_spl_n.md)
  previously counted it towards one combination, so it could report the
  wrong combinations as short of samples. In the `errors` attributes,
  `compound_idx` values are now always numbered from the configured
  `compound_taskid_set`,
  [`check_tbl_spl_non_compound_tid()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_spl_non_compound_tid.md)
  gains a `slices` element giving the compound task ID values of each
  mismatch, and each `compound_idx_tbl` of
  [`check_tbl_spl_n()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_spl_n.md)
  holds only one sample’s rows within that combination
  ([\#377](https://github.com/hubverse-org/hubValidations/issues/377)).
- The `errors` attribute of
  [`check_tbl_spl_compound_taskid_set()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_spl_compound_taskid_set.md)
  and
  [`get_tbl_compound_taskid_set()`](https://hubverse-org.github.io/hubValidations/dev/reference/get_tbl_compound_taskid_set.md)
  now lists the correct `output_type_ids` for each detected compound
  task ID set
  ([\#400](https://github.com/hubverse-org/hubValidations/issues/400)).
- [`check_tbl_spl_mt_unique()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_spl_mt_unique.md),
  [`check_tbl_spl_compound_taskid_set()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_spl_compound_taskid_set.md)
  and
  [`get_tbl_compound_taskid_set()`](https://hubverse-org.github.io/hubValidations/dev/reference/get_tbl_compound_taskid_set.md)
  now error when a modeling task’s `compound_taskid_set` names a task ID
  the round does not have. The two checks previously passed, and
  [`get_tbl_compound_taskid_set()`](https://hubverse-org.github.io/hubValidations/dev/reference/get_tbl_compound_taskid_set.md)
  returned a result
  ([\#401](https://github.com/hubverse-org/hubValidations/issues/401)).
- Sample checks called on their own now show sample `output_type_id`s
  containing `{` or `}` as submitted. Previously such a check failed
  with an execution error or showed the ID without its braces. Printing
  validation results that contain such an ID could also error
  ([\#406](https://github.com/hubverse-org/hubValidations/issues/406)).

#### Task IDs

- Fixed a bug where
  [`check_tbl_derived_task_id_vals()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_derived_task_id_vals.md)
  rejected `NA` in a derived task ID column, even in the rows of a
  modeling task that does not use that task ID, where `NA` is the only
  valid value
  ([\#387](https://github.com/hubverse-org/hubValidations/issues/387)).
- Fixed a bug where the message of a failing
  [`check_tbl_values()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_values.md)
  named `NA` as an invalid value in a column that another modeling task
  lists as `null`. Called directly on a table holding another round’s ID
  in the round ID column, it now names that ID as an invalid value
  rather than reporting an invalid combination
  ([\#387](https://github.com/hubverse-org/hubValidations/issues/387)).
- Fixed a bug where a derived task ID was ignored if the round’s first
  modeling task left it out of its config.
  [`expand_model_out_grid()`](https://hubverse-org.github.io/hubValidations/dev/reference/expand_model_out_grid.md)
  and
  [`submission_tmpl()`](https://hubverse-org.github.io/hubValidations/dev/reference/submission_tmpl.md)
  then filled its column with the config’s values instead of `NA`
  ([\#387](https://github.com/hubverse-org/hubValidations/issues/387)).

#### Submission time

- [`check_submission_time()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_submission_time.md),
  and so
  [`validate_submission()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_submission.md)
  and
  [`validate_pr()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_pr.md),
  no longer errors when a hub’s `admin.json` sets a legacy timezone
  name, such as `US/Eastern`, on a system that does not recognise legacy
  names, such as Ubuntu 26.04 and the GitHub Actions runners that use
  it. A timezone the system does not recognise now gives a clear error,
  suggesting a valid timezone name, such as `America/New_York`
  ([\#419](https://github.com/hubverse-org/hubValidations/issues/419)).

### Other changes

- Validating files that contain samples is faster than in 3.0.0,
  including the new sample checks. On our benchmark files,
  [`validate_submission()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_submission.md)
  takes about 25% less time and 20% less memory on a file of 13 million
  sample rows, and about 70% less time on a file of 460,000 rows split
  into 7 modeling tasks. Files with many samples gain the most
  ([\#377](https://github.com/hubverse-org/hubValidations/issues/377),
  [\#401](https://github.com/hubverse-org/hubValidations/issues/401)).

## hubValidations 3.0.0

### Breaking Changes

- The `tbl` argument of every function that requires an all character
  table has been renamed to `tbl_chr`:
  [`check_tbl_values()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_values.md),
  [`check_tbl_values_required()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_values_required.md),
  [`check_tbl_value_col()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_value_col.md),
  [`check_tbl_value_col_ascending()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_value_col_ascending.md),
  [`check_tbl_rows_unique()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_rows_unique.md),
  [`check_tbl_derived_task_id_vals()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_derived_task_id_vals.md),
  [`check_tbl_spl_mt_unique()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_spl_mt_unique.md),
  [`check_tbl_spl_compound_taskid_set()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_spl_compound_taskid_set.md),
  [`check_tbl_spl_compound_tid()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_spl_compound_tid.md),
  [`check_tbl_spl_non_compound_tid()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_spl_non_compound_tid.md),
  [`check_tbl_spl_n()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_spl_n.md),
  [`match_tbl_to_model_task()`](https://hubverse-org.github.io/hubValidations/dev/reference/match_tbl_to_model_task.md)
  and
  [`get_tbl_compound_taskid_set()`](https://hubverse-org.github.io/hubValidations/dev/reference/get_tbl_compound_taskid_set.md).
  Calls that pass the table by name need updating, positional calls do
  not
  ([\#366](https://github.com/hubverse-org/hubValidations/issues/366)).
- Those functions now error when a column of `tbl_chr` is not character,
  naming the offending columns and their types. A table with hub schema
  column types is no longer accepted
  ([\#366](https://github.com/hubverse-org/hubValidations/issues/366)).
- [`match_tbl_to_model_task()`](https://hubverse-org.github.io/hubValidations/dev/reference/match_tbl_to_model_task.md)
  has lost its `all_character` argument. `tbl` must now always be
  character
  ([\#355](https://github.com/hubverse-org/hubValidations/issues/355)).
- [`match_tbl_to_model_task()`](https://hubverse-org.github.io/hubValidations/dev/reference/match_tbl_to_model_task.md)
  now returns each modeling task’s rows in the order they were submitted
  in, rather than the order the config lists their values. Pass the new
  `order_by_config = TRUE` argument for the config’s order
  ([\#355](https://github.com/hubverse-org/hubValidations/issues/355)).
- [`check_tbl_value_col()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_value_col.md)
  now expects `tbl` to be all character, like the other checks that
  validate data against the config. Passing a table with hub schema
  column types is no longer supported
  ([\#355](https://github.com/hubverse-org/hubValidations/issues/355)).
- [`match_tbl_to_model_task()`](https://hubverse-org.github.io/hubValidations/dev/reference/match_tbl_to_model_task.md)
  and
  [`check_tbl_value_col()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_value_col.md)
  now error when a task ID column is missing from `tbl`. They previously
  returned a number of rows unrelated to the submission
  ([\#355](https://github.com/hubverse-org/hubValidations/issues/355)).
- [`check_tbl_values()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_values.md)
  now validates derived task ID columns like any other task ID column,
  so an invalid derived task ID value or combination is reported
  alongside the rest. Its `derived_task_ids` argument is deprecated and
  has no effect. Note that the relationship between a derived task ID
  and the task IDs it is derived from is still not checked, so optional
  or custom checks for it are still recommended
  ([\#378](https://github.com/hubverse-org/hubValidations/issues/378)).
- [`validate_model_data()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_model_data.md),
  and so
  [`validate_submission()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_submission.md)
  and
  [`validate_pr()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_pr.md),
  no longer run
  [`check_tbl_derived_task_id_vals()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_derived_task_id_vals.md),
  and their output no longer contains a `derived_task_id_vals` element.
  An invalid derived task ID value now fails the `valid_vals` check as a
  `check_error`, which stops validation of the file, where it previously
  failed the `derived_task_id_vals` check as a `check_failure` and
  validation continued.
  [`check_tbl_derived_task_id_vals()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_derived_task_id_vals.md)
  remains available as a custom check
  ([\#378](https://github.com/hubverse-org/hubValidations/issues/378)).

### Bug fixes

- [`check_tbl_spl_compound_taskid_set()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_spl_compound_taskid_set.md)
  no longer errors on a valid sample submission when another round in
  `tasks.json` has a task ID that the submission’s round does not. The
  error is also now fixed in
  [`validate_submission()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_submission.md)
  and
  [`validate_pr()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_pr.md).
  Compound task ID detection now uses only the task IDs of the round
  being validated
  ([\#393](https://github.com/hubverse-org/hubValidations/issues/393)).
- [`check_tbl_spl_compound_taskid_set()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_spl_compound_taskid_set.md),
  [`check_tbl_values_required()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_values_required.md)
  and
  [`check_tbl_value_col_ascending()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_value_col_ascending.md)
  now default to the `derived_task_ids` of the round being validated
  when called directly. They previously read only the hub-level setting,
  ignoring round-level `derived_task_ids`.
  [`validate_model_data()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_model_data.md),
  [`validate_submission()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_submission.md)
  and
  [`validate_pr()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_pr.md)
  were not affected
  ([\#395](https://github.com/hubverse-org/hubValidations/issues/395)).
- Fixed a bug in
  [`check_tbl_values_required()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_values_required.md)
  which allowed a submission that was missing a specific required value
  combination to pass validation. It affected modeling tasks where every
  column carries only required values, in hubs that declare no derived
  task IDs.
- Fixed a bug in
  [`check_tbl_values()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_values.md)
  which reported `NA` as an invalid value in a task ID column that a
  modeling task does not use. Rows holding `NA` there are valid, but the
  value was reported whenever anything else in the file failed
  ([\#356](https://github.com/hubverse-org/hubValidations/issues/356)).
- Fixed a bug in
  [`check_metadata_matches_schema()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_metadata_matches_schema.md)
  to ensure it correctly validates length-1 arrays. Before, length-1
  arrays were incorrectly treated as strings, so they passed validation
  for `string` fields and failed validations for `array` fields
  ([\#385](https://github.com/hubverse-org/hubValidations/issues/385)).

### Other changes

- A `compound_taskid_set` of `[]`, which declares that every task ID is
  sampled jointly, no longer errors.
  [`check_tbl_spl_compound_taskid_set()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_spl_compound_taskid_set.md)
  failed with
  `` `config_comp_tids` must be logical, numeric, or character, not an empty list ``
  and
  [`submission_tmpl()`](https://hubverse-org.github.io/hubValidations/dev/reference/submission_tmpl.md)
  with `invalid subscript type 'list'`. The check now passes when a
  submission’s samples are drawn jointly across every task ID and, when
  they are finer, reports that the hub expects no compound task IDs and
  response dependence across all task IDs
  ([\#361](https://github.com/hubverse-org/hubValidations/issues/361)).
- [`get_tbl_compound_taskid_set()`](https://hubverse-org.github.io/hubValidations/dev/reference/get_tbl_compound_taskid_set.md)
  no longer drops modeling tasks whose detected compound task ID set is
  empty, which previously made a jointly sampled modeling task
  indistinguishable from one with no samples at all
  ([\#361](https://github.com/hubverse-org/hubValidations/issues/361)).
- [`match_tbl_to_model_task()`](https://hubverse-org.github.io/hubValidations/dev/reference/match_tbl_to_model_task.md)
  now returns derived task ID columns and sample `output_type_id` values
  as submitted. Both previously came back as `NA`
  ([\#355](https://github.com/hubverse-org/hubValidations/issues/355),
  [\#368](https://github.com/hubverse-org/hubValidations/issues/368)).
- The `error_tbl` attribute of
  [`check_tbl_value_col_ascending()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_value_col_ascending.md)
  no longer includes a column for each derived task ID. Those columns
  only ever held `NA`
  ([\#355](https://github.com/hubverse-org/hubValidations/issues/355)).
- [`check_tbl_values()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_values.md)
  now reports an `output_type` value the round does not define as an
  invalid value in the `output_type` column. The check previously
  errored
  ([\#356](https://github.com/hubverse-org/hubValidations/issues/356)).
- [`check_tbl_values()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_values.md)
  now reports rows holding invalid combinations of valid values in the
  order they were submitted in, and `error_tbl` returns them in that
  order. They were previously grouped by output type
  ([\#356](https://github.com/hubverse-org/hubValidations/issues/356)).
- [`match_tbl_to_model_task()`](https://hubverse-org.github.io/hubValidations/dev/reference/match_tbl_to_model_task.md),
  [`check_tbl_values()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_values.md),
  [`check_tbl_value_col()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_value_col.md),
  [`check_tbl_value_col_ascending()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_value_col_ascending.md),
  [`get_tbl_compound_taskid_set()`](https://hubverse-org.github.io/hubValidations/dev/reference/get_tbl_compound_taskid_set.md)
  and the sample checks
  [`check_tbl_spl_mt_unique()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_spl_mt_unique.md),
  [`check_tbl_spl_compound_tid()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_spl_compound_tid.md),
  [`check_tbl_spl_non_compound_tid()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_spl_non_compound_tid.md)
  and
  [`check_tbl_spl_n()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_spl_n.md)
  no longer build the grid of every value combination a round’s config
  allows. They report the same results, but are much faster and need far
  less memory, increasingly so the more combinations the config permits
  ([\#355](https://github.com/hubverse-org/hubValidations/issues/355),
  [\#356](https://github.com/hubverse-org/hubValidations/issues/356),
  [\#368](https://github.com/hubverse-org/hubValidations/issues/368)).
- [`check_tbl_values_required()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_values_required.md)
  no longer builds the grid of every value combination a round’s config
  allows, for hubs whose config schema version is `v4.0.0` or later. It
  reports the same results. On a hub whose config permits 77.7 million
  combinations, it now needs 302 MB and half a second, where it
  previously needed 13.3 GB and 58 minutes. Hubs on earlier schema
  versions are validated as before
  ([\#357](https://github.com/hubverse-org/hubValidations/issues/357)).

## hubValidations 2.1.1

- Fixed
  [`validate_pr()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_pr.md)
  and
  [`validate_target_pr()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_target_pr.md)
  leaking a `gh` pagination progress message into their output by
  passing `.progress = FALSE` to the
  [`gh::gh()`](https://gh.r-lib.org/reference/gh.html) call
  ([\#347](https://github.com/hubverse-org/hubValidations/issues/347)).

## hubValidations 2.1.0

- Added new `check_tbl_spl_mt_unique` check that validates individual
  sample `output_type_id`s do not span multiple model tasks. Different
  model tasks can have different sample configurations, so samples
  should be entirely independent across model tasks. The check runs
  upstream of other sample checks and returns an early error if violated
  ([\#333](https://github.com/hubverse-org/hubValidations/issues/333)).
- Added defensive error handling in `check_tbl_spl_non_compound_tid` to
  produce an informative error message when sample `output_type_id`s
  span multiple model tasks, instead of a cryptic
  [`dplyr::summarise()`](https://dplyr.tidyverse.org/reference/summarise.html)
  crash
  ([\#332](https://github.com/hubverse-org/hubValidations/issues/332)).
- Fixed `check_tbl_spl_non_compound_tid` to group by `mt_id` before
  summarising, so it works correctly when multiple model tasks have
  sample output types
  ([\#332](https://github.com/hubverse-org/hubValidations/issues/332)).
- `check_tbl_spl_compound_taskid_set` now detects when the
  `compound_taskid_set` of submitted samples is coarser than configured.
  The check still passes (coarser is statistically valid), but the
  success message distinguishes match vs coarser, per-modeling-task
  details identify the exact detected and configured sets, and a concise
  check-level warning surfaces to alert hub administrators that the
  coarser structure may be intentional or may indicate a
  misconfiguration
  ([\#334](https://github.com/hubverse-org/hubValidations/issues/334)).

## hubValidations 2.0.0

### Breaking Changes

- **Refactored validation class architecture for multi-file validation**
  ([\#294](https://github.com/hubverse-org/hubValidations/issues/294)).

  Previously, functions like
  [`validate_pr()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_pr.md)
  that validate multiple files returned a flat `hub_validations` list
  where all checks were combined together. Duplicate check names were
  made unique by appending numeric suffixes (e.g., `file_exists`,
  `file_exists_1`, `file_exists_2`). This made it unclear which file
  each check related to and difficult to programmatically access results
  for a specific file.

  Now, multi-file validation results are organized hierarchically using
  new collection classes. Results are stored in a named list where names
  identify what was validated (file path, `"hub-config"`, or target
  type) and values are `hub_validations` objects containing the checks
  for that subject. This provides robust, intuitive access:
  `collection[["team1-goodmodel/2022-10-08-team1-goodmodel.csv"]]$file_exists`.

  **Affected functions** (now return collection objects):

  - [`validate_submission()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_submission.md)
    returns `hub_validations_collection` (was `hub_validations`)
  - [`validate_target_submission()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_target_submission.md)
    returns `target_validations_collection` (was `target_validations`)
  - [`validate_pr()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_pr.md)
    returns `hub_validations_collection` (was `hub_validations`)
  - [`validate_target_pr()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_target_pr.md)
    returns `target_validations_collection` (was `target_validations`)

  **Migration required**: Code that accesses validation results by name
  (e.g., `validations$file_exists`) must be updated to use the new
  hierarchical access pattern:
  `validations[["path/to/file.csv"]]$file_exists`.

  **Additional notes**:

  - Hub config validation is included as a separate entry named
    `"hub-config"` in collection results.
  - For target validation, dataset-level checks are grouped under their
    target type name (`"time-series"`, `"oracle-output"`).
  - Lower-level functions
    ([`validate_model_data()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_model_data.md),
    [`validate_model_file()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_model_file.md),
    [`validate_model_metadata()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_model_metadata.md),
    [`validate_target_data()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_target_data.md),
    [`validate_target_file()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_target_file.md),
    [`validate_target_dataset()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_target_dataset.md))
    continue to return single `hub_validations` or `target_validations`
    objects.

- **File modification checks reorganized**: Each modified/deleted file
  now gets its own entry in the collection with a standardized check
  name `valid_file_status`. Previously, these were grouped under
  `model_output_mod` or `model_metadata_mod` with numeric suffixes for
  multiple files. Access via
  `collection[["path/to/file"]]$valid_file_status`.

- Print methods now display full relative file paths (e.g.,
  `team1-goodmodel/2022-10-08-team1-goodmodel.csv`) instead of basenames
  for model output files, providing better context.

### New Features

- **New collection classes** for organizing multi-file validation
  results:

  - `hub_validations_collection`: A named list where names identify what
    was validated and values are `hub_validations` objects.
  - `target_validations_collection`: Extends
    `hub_validations_collection` for target data validation results.
  - New constructors:
    [`new_hub_validations_collection()`](https://hubverse-org.github.io/hubValidations/dev/reference/new_hub_validations_collection.md),
    [`new_target_validations_collection()`](https://hubverse-org.github.io/hubValidations/dev/reference/new_target_validations_collection.md),
    and corresponding `as_*` conversion functions.

- **`hub_validations` objects now enforce consistency**: All checks in a
  `hub_validations` object must have the same `$where` value. This value
  is extracted and stored as a `where` attribute on the object,
  identifying what was validated (e.g., file path, `"hub-config"`, or
  target type like `"time-series"`). Access via `attr(x, "where")`.

- **New class utility methods** for `hub_validations` (and subclasses
  like `target_validations`):

  - Subsetting with `[` preserves class and `where` attribute
  - Assignment with `$<-` and `[[<-` validates that new checks have
    matching `where` values
  - NULL assignment removes elements and clears `where` when empty

- Added print methods for collection classes that display results
  organized hierarchically by what was validated.

- Added
  [`combine()`](https://hubverse-org.github.io/hubValidations/dev/reference/combine.md)
  methods for collection classes that properly merge validations by
  `where` value.

- [`check_for_errors()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_for_errors.md)
  is now a generic with methods for both `hub_validations` and
  `hub_validations_collection` classes. For collections, errors are
  reported grouped by what was validated.

## hubValidations 0.13.0

### Enhancements

- Added validation warning infrastructure for informational messages
  that don’t affect validation results
  ([\#292](https://github.com/hubverse-org/hubValidations/issues/292)).
  - [`validate_pr()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_pr.md)
    now displays a warning when hub config files are modified in a pull
    request, alerting maintainers to review changes that may affect
    validation of existing data.
  - Validation-level warnings are displayed prominently in a box at the
    top of print output.
  - Check-level warnings can be displayed inline with their checks using
    `print(x, show_check_warnings = TRUE)`.
  - [`check_for_errors()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_for_errors.md)
    gains a `show_warnings` parameter to control display of check-level
    warnings.
- Enhanced target data column validation to support `target-data.json`
  configuration
  ([\#280](https://github.com/hubverse-org/hubValidations/issues/280)).
  - [`check_target_tbl_colnames()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_target_tbl_colnames.md)
    and
    [`check_target_tbl_coltypes()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_target_tbl_coltypes.md)
    now use deterministic validation when `target-data.json` config is
    available, with error messages explicitly referencing the config
    file.
- Enhanced
  [`check_target_tbl_rows_unique()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_target_tbl_rows_unique.md),
  [`check_target_tbl_output_type_ids()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_target_tbl_output_type_ids.md),
  and
  [`check_target_tbl_oracle_value()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_target_tbl_oracle_value.md)
  to support `target-data.json` configuration
  ([\#282](https://github.com/hubverse-org/hubValidations/issues/282)).
- Fixed bug where the `as_of` column was incorrectly included in
  oracle-output validation grouping. Oracle data is designed to contain
  a single version per observable unit with a one-to-one mapping to
  model output data, so including `as_of` in uniqueness checks could
  introduce false positives
  ([\#282](https://github.com/hubverse-org/hubValidations/issues/282)).
- Added `date_col` parameter support for oracle-output target data
  validation
  ([\#290](https://github.com/hubverse-org/hubValidations/issues/290)).
  - [`check_target_tbl_coltypes()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_target_tbl_coltypes.md),
    [`check_target_dataset_rows_unique()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_target_dataset_rows_unique.md),
    and
    [`read_target_file()`](https://hubverse-org.github.io/hubValidations/dev/reference/read_target_file.md)
    now pass `date_col` to oracle-output schema and connection
    functions, providing consistent handling of partitioned date columns
    across both time-series and oracle-output target types.
  - When `target-data.json` config exists, user-provided `date_col` is
    ignored and the config value is used instead.
- [`check_target_tbl_values()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_target_tbl_values.md)
  now supports relaxed date validation for time-series target data
  ([\#274](https://github.com/hubverse-org/hubValidations/issues/274)).
  - When `allow_extra_dates = TRUE`, date values are not required to
    match tasks.json, allowing historical observations while validating
    other task IDs strictly. This behavior is controlled by the new
    `allow_extra_dates` parameter (default `FALSE`).
  - Oracle-output target data always uses strict validation regardless
    of the `allow_extra_dates` setting.
  - Date column identification is deterministic: extracted from
    `target-data.json` config when available, otherwise from the
    `date_col` parameter.
  - The `allow_extra_dates` parameter is also available in
    [`validate_target_data()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_target_data.md),
    [`validate_target_submission()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_target_submission.md),
    and
    [`validate_target_pr()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_target_pr.md).

## hubValidations 0.12.1

### Bug fixes

- Fixed pagination limit issue in GitHub API call when retrieving PR
  files.
  [`validate_pr()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_pr.md)
  now correctly handles PRs with more than 30 files
  ([\#276](https://github.com/hubverse-org/hubValidations/issues/276),
  [\#277](https://github.com/hubverse-org/hubValidations/issues/277)).

## hubValidations 0.12.0

- Added `target_validations` class, a subclass of `hub_validations`
  designed for target (truth) data validation results
  ([\#265](https://github.com/hubverse-org/hubValidations/issues/265)).
  - New functions:
    [`new_target_validations()`](https://hubverse-org.github.io/hubValidations/dev/reference/new_target_validations.md)
    and
    [`as_target_validations()`](https://hubverse-org.github.io/hubValidations/dev/reference/new_target_validations.md)
  - `combine.target_validations()` method for concatenating target
    validation objects
  - Print method displays full file paths instead of basenames for
    better clarity when working with target data files
- Added utilities for working with hive-partitioned data file paths:
  - [`extract_hive_partitions()`](https://hubverse-org.github.io/hubData/reference/extract_hive_partitions.html)
    for extracting key value pairs from paths to hive-partitioned data
    files.
  - [`is_hive_partitioned_path()`](https://hubverse-org.github.io/hubData/reference/is_hive_partitioned_path.html)
    for checking if a path is hive-partitioned.
- Added
  [`read_target_file()`](https://hubverse-org.github.io/hubValidations/dev/reference/read_target_file.md)
  function for reading in individual target data files.
- Added target data utilities:
  - [`get_target_task_id()`](https://hubverse-org.github.io/hubValidations/dev/reference/get_target_task_id.md)
    for extracting the name of the task ID(s) containing targets from
    the target metadata of a hub’s config.
- Added target data validation checks:
  - [`check_target_file_name()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_target_file_name.md):
    that a hive-partitioned target data file name can be correctly
    parsed.
  - [`check_target_dataset_exists()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_target_dataset_exists.md):
    that a target dataset exists and can be detected. Required before
    running any other checks.
  - [`check_target_dataset_unique()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_target_dataset_unique.md):
    that a single unique target dataset exists for a given target type.
  - [`check_target_dataset_file_ext_unique()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_target_dataset_file_ext_unique.md):
    that file(s) in a target dataset (e.g. `time-series` or
    `oracle-output`) share a single unique file extension.
  - [`check_target_dataset_rows_unique()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_target_dataset_rows_unique.md):
    that each row in a target dataset is unique. Function designed to be
    used as part of overall target data integrity check.
  - [`check_target_file_ext_valid()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_target_file_ext_valid.md):
    that the file extension of a single target data file is valid.
  - [`check_target_file_read()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_target_file_read.md):
    that a single target data file can be read in without errors.
  - [`check_target_tbl_colnames()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_target_tbl_colnames.md):
    that column names of a target data file match expected column names
    for the target type.
  - [`check_target_tbl_coltypes()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_target_tbl_coltypes.md):
    that column types of a target data file match expected column types
    for the target type.
  - [`check_target_tbl_values()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_target_tbl_values.md):
    that values in a target data file match valid values/value
    combinations for model tasks specified n the `tasks.json` hub config
    file.
  - [`check_target_tbl_ts_targets()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_target_tbl_ts_targets.md):
    Check that targets contained in a time-series target data file or
    implied through hub config are valid time-series targets.
  - [`check_target_tbl_output_type_ids()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_target_tbl_output_type_ids.md):
    Check that each observation (as defined by the observable unit) in
    an oracle-output target data file matches the expected
    `output_type_id`s.
  - [`check_target_tbl_rows_unique()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_target_tbl_rows_unique.md):
    Check that each observation in a target data file is unique.
  - [`check_target_tbl_oracle_value()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_target_tbl_oracle_value.md):
    Check that the `oracle_value` values in an oracle-output target data
    file for `cdf` and `pmf` output types conform to expectations.
    Specifically it verifies that oracle values are either 0 or 1, `pmf`
    oracle values sum to 1 for each observation unit and `cdf` oracle
    values are non-decreasing for each observation unit when sorted by
    the `output_type_id` set defined in the hub config.
- Added
  [`validate_target_file()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_target_file.md)
  function for validating file level properties of a target data file
  ([\#250](https://github.com/hubverse-org/hubValidations/issues/250)).
- Added
  [`validate_target_dataset()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_target_dataset.md)
  function for validating dataset level properties of a target dataset
  ([\#229](https://github.com/hubverse-org/hubValidations/issues/229)).
- Added
  [`validate_target_data()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_target_data.md)
  function for validating the contents of a submitted target data file
  ([\#249](https://github.com/hubverse-org/hubValidations/issues/249)).
- Added
  [`validate_target_submission()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_target_submission.md)
  function for validating a single target data file
  ([\#263](https://github.com/hubverse-org/hubValidations/issues/263)).
- Added
  [`validate_target_pr()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_target_pr.md)
  function for validating all target data files in a pull request
  ([\#264](https://github.com/hubverse-org/hubValidations/issues/264)).
- Improved performance of
  [`check_tbl_values_required()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_values_required.md).

## hubValidations 0.11.0

- Introduced `path` as main argument to
  [`submission_tmpl()`](https://hubverse-org.github.io/hubValidations/dev/reference/submission_tmpl.md)
  and deprecated arguments `hub_con` and `config_tasks`
  ([\#165](https://github.com/hubverse-org/hubValidations/issues/165) &
  [\#137](https://github.com/hubverse-org/hubValidations/issues/137)).
  This way, all that is required by the user to create a submission
  template is the path to a hub directory or `tasks.json` config file.
  We also added functionality to enable sourcing config files from a
  cloud hub or directly from GitHub which means users do not required a
  local copy of the hub to create a submission template.
- [`submission_tmpl()`](https://hubverse-org.github.io/hubValidations/dev/reference/submission_tmpl.md)
  gains `path` as the main argument, which can take a path to a local
  hub or config file, an s3 connection, or a URL to a hub or tasks
  configuration file. This allows users to create submission templates
  without downloading a local copy of the entire hub. The arguments
  `hub_con` and `config_tasks` are deprecated and will be removed in
  future versions
  ([\#165](https://github.com/hubverse-org/hubValidations/issues/165) &
  [\#137](https://github.com/hubverse-org/hubValidations/issues/137)).

## hubValidations 0.10.1

- [`check_tbl_value_col_ascending()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_value_col_ascending.md)
  will now use the order of the `output_type_id` values as defined in
  the schema. This ensures that the `output_type_id`s for `cdf` output
  types are always sorted in the correct order
  ([\#78](https://github.com/hubverse-org/hubValidations/issues/78)).
- Shortened the
  [`check_tbl_value_col_ascending()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_value_col_ascending.md)
  check message to improve readability
  ([\#143](https://github.com/hubverse-org/hubValidations/issues/143)).

## hubValidations 0.10.0

- Added
  [`check_tbl_derived_task_id_vals()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_derived_task_id_vals.md)
  check to
  [`validate_model_data()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_model_data.md)
  that ensures that values in derived task ID columns match expected
  values for the corresponding derived task IDs in the round as defined
  in `tasks.json` config
  ([\#110](https://github.com/hubverse-org/hubValidations/issues/110)).
  Given the dependence of derived task IDs on the values of their source
  task ID values, the check ignores the combinations of derived task ID
  values with those of other task IDs and focuses only on identifying
  values that do not match corresponding accepted values.
- [`submission_tmpl()`](https://hubverse-org.github.io/hubValidations/dev/reference/submission_tmpl.md)
  gains the `force_output_types` allowing users to force optional output
  types to be included in a submission template when
  `required_vals_only = TRUE`. In conjunction with the use of the
  `output_types` argument, this allows users to create submission
  templates which include optional output types they plan to submit.
- [`check_tbl_values_required()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_values_required.md)
  no longer reports false positives for v4 hubs, which fixes the bug
  reported in
  [\#177](https://github.com/hubverse-org/hubValidations/issues/177).
  Evaluation of whether all combinations of required values have been
  submitted through
  [`check_tbl_values_required()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_values_required.md)
  is now chunked by output type for v4 config and above. This reduces
  memory pressure and should speed up required value validation in hubs
  with complex task.json files.

## hubValidations 0.9.0

- Re-exported functions useful for modelers
  ([\#149](https://github.com/hubverse-org/hubValidations/issues/149)):
  - [`hubUtils::read_config()`](https://hubverse-org.github.io/hubUtils/reference/read_config.html)
    and
    [`hubUtils::read_config_file()`](https://hubverse-org.github.io/hubUtils/reference/read_config_file.html)
    for reading in hub configuration files.
  - [`hubData::create_hub_schema()`](https://hubverse-org.github.io/hubData/reference/create_hub_schema.html)
    and
    [`hubData::coerce_to_hub_schema()`](https://hubverse-org.github.io/hubData/reference/coerce_to_hub_schema.html)
    for creating and coercing data to the hub schema.
- Validation of v4 hubs now fully supported
  ([\#155](https://github.com/hubverse-org/hubValidations/issues/155),
  [\#156](https://github.com/hubverse-org/hubValidations/issues/156),
  [\#159](https://github.com/hubverse-org/hubValidations/issues/159)).
  This includes:
- support for the v4 specification of `output_type_ids`.
- use of the new `is_required` property to determine whether output
  types are required or not.
- `derived_task_ids` are now extracted from the `tasks.json` config by
  default.

See the [`schemas` repository
`NEWS.md`](https://github.com/hubverse-org/schemas/blob/main/NEWS.md)
for more details.

## hubValidations 0.8.0

- Custom checks no longer fail if validation is run outside of the root
  of the hub
  ([\#141](https://github.com/hubverse-org/hubValidations/issues/141))
- Downgrade result of missing model metadata file check from
  `check_error` to `check_failure` and suppress early return in case of
  check failure in
  [`validate_model_file()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_model_file.md)
  ([\#138](https://github.com/hubverse-org/hubValidations/issues/138)).
- Add
  [`check_file_n()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_file_n.md)
  function to validate that the number of files submitted per round does
  not exceed the allowed number of submissions per team
  ([\#139](https://github.com/hubverse-org/hubValidations/issues/139)).
- Ignore `NA`s in relevant `tbl` columns in
  [`opt_check_tbl_col_timediff()`](https://hubverse-org.github.io/hubValidations/dev/reference/opt_check_tbl_col_timediff.md)
  and
  [`opt_check_tbl_horizon_timediff()`](https://hubverse-org.github.io/hubValidations/dev/reference/opt_check_tbl_horizon_timediff.md)
  checks to ensure rows that may not be targeting relevant to modeling
  task do not cause false check failure.
  ([\#140](https://github.com/hubverse-org/hubValidations/issues/140)).

## hubValidations 0.7.1

- Updated documentation for custom validations:
  - new vignette on how to create custom validation checks for hub
    validations
    ([\#121](https://github.com/hubverse-org/hubValidations/issues/121))
  - new section on how to manage additional dependencies required by
    custom validation functions
    ([\#22](https://github.com/hubverse-org/hubValidations/issues/22)).
- Bolstered parsing of file names
  in[`parse_file_name()`](https://hubverse-org.github.io/hubValidations/dev/reference/parse_file_name.md):
  - ensure filenames are composed of letters, numbers, and underscores
    ([\#132](https://github.com/hubverse-org/hubValidations/issues/132)).
  - added more fine-grained check error messages to identify portion of
    file name that errored.

## hubValidations 0.7.0

- Added function
  [`create_custom_check()`](https://hubverse-org.github.io/hubValidations/dev/reference/create_custom_check.md)
  for creating custom validation check function files from templates
  ([\#121](https://github.com/hubverse-org/hubValidations/issues/121)).
- Fixed bug in
  [`check_tbl_values_required()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_values_required.md)
  causing required missing values to not be identified correctly when
  all output types were optional
  ([\#123](https://github.com/hubverse-org/hubValidations/issues/123))

## hubValidations 0.6.2

- Fixed bug in
  [`check_tbl_col_types()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_col_types.md)
  where columns in model output data with more than one class were
  causing an EXEC error
  ([\#118](https://github.com/hubverse-org/hubValidations/issues/118)).
  Thanks for the bug report [@ruarai](https://github.com/ruarai)!

## hubValidations 0.6.1

- Changed file name header colour in `hub_validations` object
  [`print()`](https://rdrr.io/r/base/print.html) method to make more
  visible on lighter backgrounds.
- Soft deprecated `file_modification_check` argument `"warn"` option and
  replaced it with `"failure"` in
  [`validate_pr()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_pr.md)
  function.

## hubValidations 0.6.0

- To make clearer that all checks resulting in `check_failure` are
  required to pass for files to be considered valid, `check_failure`
  class objects are elevated to errors
  ([\#111](https://github.com/hubverse-org/hubValidations/issues/111)).
  Also, to make it easier for users to identify errors from visually
  scanning the printed output, the following custom bullets have been
  assigned.
  - `✖` : `check_failure` class object. This indicates an error that
    does not impact the validation process.
  - `ⓧ` : `check_error` class object. This also indicates early
    termination of the validation process.
  - `☒` : `check_exec_error` class object. This indicates an error in
    the execution of a check function.
- `hub_validations` class object
  [`combine()`](https://hubverse-org.github.io/hubValidations/dev/reference/combine.md)
  method now ensures that check names are made unique across all
  `hub_validations` objects being combined.
- Additional improvements to `hub_validations` class object
  [`print()`](https://rdrr.io/r/base/print.html) method.
  - Check results for each file validated are now split and printed
    under file name header.
  - The check name that can be used to access the check result from the
    `hub_validations` object is now included as the prefix to the check
    result message instead of the file name
    ([\#76](https://github.com/hubverse-org/hubValidations/issues/76)).
- `octolog` dependency removed. This removes the annotation of
  validation results onto GitHub Action workflow logs
  ([\#113](https://github.com/hubverse-org/hubValidations/issues/113)).

## hubValidations 0.5.1

- Remove dependency on development version of `arrow` package and bump
  required version to 17.0.0.

## hubValidations 0.5.0

This release introduces **significant improvements in the performance of
submission validation** via the following changes:

- Add ability to sub-set expanded valid value grids by output type
  through `output_type` argument in
  [`expand_model_out_grid()`](https://hubverse-org.github.io/hubValidations/dev/reference/expand_model_out_grid.md)
  ([\#98](https://github.com/hubverse-org/hubValidations/issues/98)).
- Add ability to ignore the values of derived task IDs in expanded valid
  value grids through argument `derived_task_ids` in
  [`expand_model_out_grid()`](https://hubverse-org.github.io/hubValidations/dev/reference/expand_model_out_grid.md).
- Use sub-setting and batching of model output data validation by output
  type in appropriate lower level checks and add ability to ignore
  derived task IDs in
  [`validate_model_data()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_model_data.md),
  [`validate_submission()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_submission.md)
  and
  [`validate_pr()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_pr.md).

Both of these changes **allow for the creation of smaller, more focused
expanded valid value grids, significantly reducing pressure on memory**
when working with large, complex hub configs and making submission
validation much more efficient.

Additional useful functionality:

- Add ability to subset by output type and ignore derived task IDs to
  [`submission_tmpl()`](https://hubverse-org.github.io/hubValidations/dev/reference/submission_tmpl.md).
  Ignoring derived task ids can be particularly useful to avoid creating
  templates with invalid derived task ID value combinations.
- Add new exported function
  [`match_tbl_to_model_task()`](https://hubverse-org.github.io/hubValidations/dev/reference/match_tbl_to_model_task.md)
  that matches the rows in a `tbl` of model output data to a model task
  of a given round (as defined in `tasks.json`).

## hubValidations 0.4.0

- Add new
  [`check_tbl_spl_compound_taskid_set()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_spl_compound_taskid_set.md)
  check function to
  [`validate_model_data()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_model_data.md)
  that ensures that sample compound task id sets for each modeling task
  match or are coarser than the expected set defined in `tasks.json`
  config.
- Add new
  [`get_tbl_compound_taskid_set()`](https://hubverse-org.github.io/hubValidations/dev/reference/get_tbl_compound_taskid_set.md)
  for detecting sample compound task ID set from submission data.
- Add argument `compound_taskid_set` to
  [`expand_model_out_grid()`](https://hubverse-org.github.io/hubValidations/dev/reference/expand_model_out_grid.md)
  and
  [`submission_tmpl()`](https://hubverse-org.github.io/hubValidations/dev/reference/submission_tmpl.md)
  that allows users to override the compound task ID set when creating
  sample indices in the `output_type_id` column of samples.

## hubValidations 0.3.0

- Introduce an `output_type_id_datatype` argument to
  [`validate_pr()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_pr.md),
  [`validate_submission()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_submission.md),
  [`validate_model_data()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_model_data.md)
  and
  [`expand_model_out_grid()`](https://hubverse-org.github.io/hubValidations/dev/reference/expand_model_out_grid.md)
  and set default value to `"from_config"`. This default means the data
  type specified in the `output_type_id_datatype` property in
  `tasks.json` (introduced in schema version `v3.0.1`) is used to cast
  the hub level `output_type_id` column data type. If not set in the
  config, the functions fall back to `"auto"` which detects the simplest
  data type that can represent all output type id values across all
  output types and rounds. The argument also allows hub administrators
  to override this setting manually during validation.

## hubValidations 0.2.0

- Move and rename the following `hubData` functions to `hubValidations`:
- [`hubData::expand_model_out_val_grid`](https://hubverse-org.github.io/hubData/reference/expand_model_out_val_grid.html)
  to `expand_model_out_grid`.
- [`hubData::create_model_out_submit_tmpl`](https://hubverse-org.github.io/hubData/reference/create_model_out_submit_tmpl.html)
  to `submission_tmpl`.

## hubValidations 0.1.0

- Support validation of v3 schema sample submissions.

## hubValidations 0.0.1

- Release stable 0.0.1 version
- Enforce minimum dependence on latest `hubData` (0.1.0) & `hubAdmin`
  (0.1.0). This allows for successful validation of submissions to hubs
  with multiple model tasks, where a given model task might contain non
  relevant task IDs and both `required` and `optional` properties have
  been set to `null` in `tasks.json`
  ([\#75](https://github.com/hubverse-org/hubValidations/issues/75)).
  See the [relevant section in `hubDocs`
  documentation](https://docs.hubverse.io/en/latest/quickstart-hub-admin/tasks-config.html#required-and-optional-elements)
  for more details.
- Improve formatting of current time print in
  [`validate_submission_time()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_submission_time.md)
  message by removing decimal seconds and including local time zone.

## hubValidations 0.0.0.9008

- Added new articles on:
  - The structure of `<hub_validations>` class objects.
  - Validating Pull Requests on Github (for admins).
  - Validating Submissions locally (for teams).
- Added tables with details of individual checks performed by each high
  level `validate_*()` function to documentation.
- Fixed bug where check that values in `value` column are non-decreasing
  as `output_type_id`s increase for all unique task ID /output type
  value combinations for `cdf` and `quantile` output types was
  erroneously returning validation errors if the `output_type_id` column
  was not ordered. (Thanks [@M-7th](https://github.com/M-7th)).

## hubValidations 0.0.0.9007

- [`validate_pr()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_pr.md)
  now has arguments for controlling modification/deletions check are
  performed on model output and model metadata files
  ([\#65](https://github.com/hubverse-org/hubValidations/issues/65)).
  - `file_modification_check`, which controls whether
    modification/deletion checks are performed and what is returned if
    modifications/deletions detected.
  - `allow_submit_window_mods`, which controls whether
    modifications/deletions of model output files are allowed within
    their submission windows.

## hubValidations 0.0.0.9006

- [`validate_pr()`](https://hubverse-org.github.io/hubValidations/dev/reference/validate_pr.md)
  now checks for deletions of previously submitted model metadata files
  and modifications or deletions of previously submitted model output
  files, adding an `<error/check_error>` class object to the function
  output for each detected modified/deleted file
  ([\#43](https://github.com/hubverse-org/hubValidations/issues/43) &
  [\#44](https://github.com/hubverse-org/hubValidations/issues/44)).

## hubValidations 0.0.0.9005

- Improved handling of numeric output type IDs (including high precision
  floating points / values with trailing zeros), especially when overall
  hub output type ID column is character. This previously lead to a
  number of bugs and false validation failures
  ([\#58](https://github.com/hubverse-org/hubValidations/issues/58) &
  [\#54](https://github.com/hubverse-org/hubValidations/issues/54))
  which are addressed in this version.
- Bug fixes with respect to handling modelling tasks with no required
  task ID / output type combinations.
- Improved capture of error messages when check execution error occurs.

## hubValidations 0.0.0.9004

This release contains a bug fix for reading in and validating CSV column
types correctly.
([\#54](https://github.com/hubverse-org/hubValidations/issues/54))

## hubValidations 0.0.0.9003

This release includes a number of bug fixes: - Deployment of
custom/optional functions via `validations.yml` can now be accessed
directly form `pkg` namespace, addressing bug which required `pkg`
library to be loaded.
([\#51](https://github.com/hubverse-org/hubValidations/issues/51)) - Use
`all.equal` to check that sums of `pmf` probabilities equal 1.
([\#52](https://github.com/hubverse-org/hubValidations/issues/52))

## hubValidations 0.0.0.9002

This release includes improvements designed after the first round of
sandbox testing on setting up the CDC FluSight hub. Improvements
include:

- Export `parse_file_name` function for parsing model output metadata
  from a model output file name.
- Issue more specific and informative messaging when
  [`check_tbl_values()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_tbl_values.md)
  check fails.
- Adding a `verbose` option to
  [`check_for_errors()`](https://hubverse-org.github.io/hubValidations/dev/reference/check_for_errors.md)
  function which prints the results of all checks in addition to the
  deafult overall result and subset of failed checks.

## hubValidations 0.0.0.9001

- Release of first draft `hubValidations` package

## hubValidations 0.0.0.9000

- Added a `NEWS.md` file to track changes to the package.
