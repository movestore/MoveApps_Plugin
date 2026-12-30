## tests/app/test_app.py

MoveApps requires unit tests for Python Apps in `./tests/**`. Read
[Step 6: Unit tests](https://docs.moveapps.org/#/create_py_app?id=step-6-unit-tests)
and use the current
[template `tests/app/test_app.py`](https://github.com/movestore/Template_Python_App/blob/main/tests/app/test_app.py)
as the structural example. 

The template runs the tests automatically on every push to GitHub. Do not
change `Dockerfile_unittest` or `.github/workflows/test.yml`; only
`tests/app/test_app.py` must be modified. The template's own App tests check
the template's example App (filtering a year), so they fail once `app/app.py`
is replaced. That is why this file is always a deliverable.

### Structure

- Replace the whole content of `tests/app/test_app.py`. Do not change or
  delete the SDK tests in `tests/sdk/` or the files in `tests/resources/` that
  they use; `python -m unittest` runs them too.
- Keep the template's structure: a `unittest.TestCase` class, `setUp()`
  setting `APP_ARTIFACTS_DIR` to `tests/resources/output` and creating
  `self.sut = App(moveapps_io=MoveAppsIo())`, and `ROOT_DIR` from
  `tests.config.definitions`.
- If a test needs another environment variable (e.g. `USER_APP_FILE_HOME_DIR`),
  set it in `setUp()`, because other tests may have changed it.
- Use only `unittest`, the App, the SDK and libraries already in
  `environment.yml`. If a test needs another library, add it to
  `environment.yml` and tell the user.
- If tests are put in a new subfolder of `tests/`, it needs an empty
  `__init__.py`, otherwise `python -m unittest` does not find them.
- Call the App as the SDK does: `self.sut.execute(data=..., config=...)`.
- Use exactly the setting IDs from `appspec.json` in every `config`.

### What to test

Write a small number of meaningful tests (usually 3–6), based on the agreed
App behaviour:

1. **The App runs on a real sample file** from `tests/resources/app/` (the
   template ships `input2_LatLon.pickle.gz` and `input4_LatLon.pickle.gz`;
   check the current file names) with the default settings, and returns the
   declared output type or `None`.
2. **The core behaviour** on a small hand-made `TrajectoryCollection` built as
   in the template (a `pandas.DataFrame` with timestamp, coordinates and track
   ID, turned into `movingpandas.TrajectoryCollection`), where the expected
   result can be worked out by hand. Use unusual column names (e.g.
   `timestamp_utc`, `track_id`), so the test fails if the App hard-codes column
   names.
3. **The output keeps the structure**: same track ID column name, timestamp
   index name and CRS as the input.
4. **Edge cases the App handles explicitly**, e.g. no data left after
   filtering returns `None`, or an invalid setting raises a clear error.
5. **Apps that return the input unchanged**: use the template's commented-out
   `test_app_returns_input` as the example.
6. **Artefacts**, if the App creates files: the expected files exist in
   `tests/resources/output/` after the run.
7. **Auxiliary files**, if the App uses a `USER_APP_FILE` setting: put a small
   test file in `tests/resources/<folder>/provided-app-files/<setting id>/`,
   and set `USER_APP_FILE_HOME_DIR` to `tests/resources/<folder>` in the test,
   as the SDK tests in `tests/sdk/test_moveapps_io_user_file.py` do. Never use
   real user data.
8. **Projected data**, if the App must work on projected data: run it on a
   small `TrajectoryCollection` with a projected CRS.

Rules:

- Do not write tests that only check a constant (like the template's
  `test_app_config`).
- Do not invent expected values that cannot be derived from the agreed
  behaviour; if an expected result is unclear, ask the user.
- Never put credentials in tests. For a `SECRET` setting use a placeholder
  value or test only the error message for a missing value (`None`).
- Tell the user to run the tests locally with `python -m unittest` from the
  project folder, in the App's Conda environment, before pushing.
- Tell the user that after each push the result is shown in the **Actions**
  tab of their GitHub repository; a red cross means a test failed.
