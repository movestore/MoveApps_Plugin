### Local testing

`.env` is used for local testing.

- Read and follow the MoveApps local-testing documentation in [Step 5 of How to create a Python App](https://docs.moveapps.org/#/create_py_app?id=step-5-test-your-app-locally).
- Read and use the [template `.env`](https://github.com/movestore/Template_Python_App/blob/main/.env).
- Read the **SDK runtime environment** section of the template's [`developer_README.md`](https://github.com/movestore/Template_Python_App/blob/main/developer_README.md).
- The `.env` setting names are fixed and must not be renamed. The documentation asks to adapt only the `SOURCE_FILE` path; do not change other values unless this file says so.
- Tell the user that `.env` may be hidden on their computer, because its name
  starts with a dot; they need to show hidden files to see and open it (see
  [Step 5: Test your App locally](https://docs.moveapps.org/#/create_py_app?id=step-5-test-your-app-locally)).

The values most relevant here are:

- `SOURCE_FILE`: specifies the input dataset used for the current local run.
- `CONFIGURATION_FILE`: the path to `app-configuration.json`; keep the template value.
- `PRINT_CONFIGURATION`: whether the SDK prints the settings it gives the App (`yes|no`); keep the template value.
- `MASK_SETTING_IDS`: comma-separated setting IDs whose values are hidden in the SDK logs; only used for `SECRET` settings.

#### 1. `SOURCE_FILE`

- Before selecting a template dataset, determine which source of test data the
  user wants to use.

- If the user has not already specified a source, ask them to choose:
  1. a MoveApps template dataset;
  2. their own CSV file; or
  3. data from Movebank.

- Only continue with the template-dataset selection below if the user chooses
  the MoveApps template option.

- If the user chooses their own CSV or Movebank data, read and follow
  `references/local-testing-data.md` instead and do not ask which template
  dataset they want to use.

- The default template value is:

  `SOURCE_FILE=./resources/samples/input4_LatLon.pickle.gz`

- The Python template provides test datasets under `./resources/samples/`,
  described in its [`README.txt`](https://github.com/movestore/Template_Python_App/blob/main/resources/samples/README.txt).

- Show the user the available template datasets and explain that the App should
  eventually be tested with all of them (the documentation requires testing
  with all provided datasets).

- The current template includes these five datasets, each in `LatLon`
  (`EPSG:4326`) and, except input5, `Mollweide` (projected):

  1. **Input 1:** 1 goat, fix rate 30 min, 7.5 months, local movement
  2. **Input 2:** 3 storks, fix rate 1 s, 2 weeks, local movement
  3. **Input 3:** 1 stork, fix rate 1 h to 1 week, 11.5 years, Argos, includes migration
  4. **Input 4:** 3 geese, fix rate 1 h / 4 h, 1.5 years, includes migration
  5. **Input 5:** 50 storks, fix rate 1 s, 5 days, includes migration (LatLon only)

- Ask for the dataset in two questions in the same question box, because a
  choice question can show at most 4 options:
  1. **Which dataset?**
     - Input 1: 1 goat, local movement
     - Input 2: 3 storks, local movement
     - Input 3: 1 stork, 11.5 years, migration
     - Input 4: 3 geese, migration

     Input 5 (50 storks, many individuals) can be chosen with "Other".
  2. **Which projection?**
     - LatLon (`EPSG:4326`)
     - Mollweide (projected; tests that the App handles data not in lon/lat)
- For Input 5, use LatLon; it has no Mollweide version.
- Then set `SOURCE_FILE` to the matching file, e.g.
  `./resources/samples/input3_Mollweide.pickle`.
- **Check the file name before setting it.** The template's file names have
  changed between versions (`.pickle` and `.pickle.gz`); the SDK reads both,
  detecting the compression from the file content. At the time of writing the
  template's `.env` pointed to `input4_LatLon.pickle.gz`, while
  `resources/samples/` contained only `.pickle` files. Check the current
  template, or ask the user to look at the file names in their
  `resources/samples/` folder, and set `SOURCE_FILE` to a file that exists.
- The output of any App in a MoveApps Workflow (`app-output.pickle`), or any
  other dataset saved as `.pickle`, can also be used as `SOURCE_FILE` (see
  [Step 5: Test your App locally](https://docs.moveapps.org/#/create_py_app?id=step-5-test-your-app-locally)).
- Tell the user that `sdk.py` saves the App's output and artefacts in
  `./resources/output/` (see the
  [`developer_README.md`](https://github.com/movestore/Template_Python_App/blob/main/developer_README.md)
  of the template).
- Update only the `SOURCE_FILE` value in `.env` according to the selected file.
- Do not rename `SOURCE_FILE` or change unrelated `.env` settings.

- For more intensive testing, tell the user that additional edge-case datasets
  and testing recommendations are available in the
  [Movebank Example Datasets](https://github.com/movestore/Movebank_Example_Datasets/blob/main/README.md).

#### 2. Secret credentials

- If the App has a `SECRET` setting, add its setting ID to `MASK_SETTING_IDS`
  (e.g. `MASK_SETTING_IDS=api_key`), and read and follow
  `references/Dealing_with_secret_credentials.md` for all other handling.
- Never put a real credential in `.env`.

#### 3. Auxiliary files

- Use this only when the App requires auxiliary files.
- The SDK reads auxiliary files from `./resources/auxiliary/user-files/` by
  default (`USER_APP_FILE_HOME_DIR`, which is not in the template `.env`).
  Keep this default and do not add the variable to `.env`.
- Tell the user where to place the files, following the auxiliary-file rules
  in `references/App_py.md`.
