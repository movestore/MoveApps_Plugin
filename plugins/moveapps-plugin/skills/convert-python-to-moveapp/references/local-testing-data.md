## Local testing with additional user data
Use this reference only when the user has selected either:
- their own CSV file; or
- data from Movebank.

In a Python App, `SOURCE_FILE` must be a pickle of the App's input IO type
(see [Step 5: Test your App locally](https://docs.moveapps.org/#/create_py_app?id=step-5-test-your-app-locally)
and [App Input](https://docs.moveapps.org/#/copilot-python-sdk?id=app-input)).
The user's data must therefore be converted once into a pickled
`MovingPandas.TrajectoryCollection` that looks like the data the App will
receive in MoveApps.

- If the App's input IO type is not `MovingPandas.TrajectoryCollection`:
  - Do not invent a conversion workflow.
  - Tell the user that preparation of user-provided data for this IO type is
    not yet defined in the current Skill.
  - Wait for further guidance before proceeding.

#### Recommended: let MoveApps prepare the test data

This gives exactly the input a Python App receives in MoveApps, without any
conversion code.

1. In MoveApps, create a Workflow with:
   - [Movebank Location](https://www.moveapps.org/apps/browser/267eb5a9-41a8-4d1c-ad68-52769eac72a5)
     (data from Movebank), or
     [Upload File from Local System](https://www.moveapps.org/apps/browser/1f6a974a-b244-4fcb-9f2f-24402b806c0f)
     (the user's own CSV file);
   - followed by the Translator App
     [move2_loc to MovingPandas](https://www.moveapps.org/apps/browser/a81e3046-bc48-4fcb-8d28-4291000c77f9).
2. Run the Workflow and download the output of **move2_loc to MovingPandas**
   (`app-output.pickle`).
3. Save it in `resources/samples/` and set `SOURCE_FILE` in the generated
   `.env` to that file.

The user signs in to MoveApps and Movebank themselves. Never ask the user for
their password.

If the user cannot or does not want to use MoveApps for this, continue with the
sections below.

#### 1. User already has a CSV file

- Tell the user to place the CSV file in `resources/samples/` and provide its
  filename.
- Ask the user to paste the header line (column names) and one or two example
  rows. Never ask them to paste the whole file.
- Ask: **Was this CSV downloaded directly from Movebank?**
  - Yes:
    1- From the header, identify the Movebank columns for the timestamp, the
       animal/track ID and the longitude and latitude, and ask the user to
       confirm them. Do not assume column names that are not in the header.
    2- Movebank timestamps are in UTC; the CRS is `EPSG:4326`.
    3- Give the user Python code that converts the data (see **Conversion
       code** below). Tell the user to run the code locally.
    4- Set `SOURCE_FILE` in the generated `.env` to the resulting file.
  - No:
    1- Follow the conversion approach used by the MoveApps
       [`Upload-File-from-Local` App](https://github.com/movestore/Upload-File-from-Local).
    2- Ask the user for: the timestamp column, the track ID column, the
       x (longitude) and y (latitude) columns, the CRS, and the time zone of
       the timestamps.
    3- Do not invent values when they cannot be established from the CSV or
       the documented defaults.
    4- Give the user Python code that converts the data (see **Conversion
       code** below). Tell the user to run it locally.
    5- Set `SOURCE_FILE` in the generated `.env` to the resulting file.

#### Conversion code

Model the code on the template's
[`utils/input_converter.py`](https://github.com/movestore/Template_Python_App/blob/main/utils/input_converter.py),
which created the template's sample files. The code must:

1. read the CSV with `pandas.read_csv()`;
2. parse the timestamp column, localize it to the confirmed time zone and
   convert it to UTC;
3. drop rows without coordinates or timestamp only if the user agrees, and
   report how many were dropped;
4. create a `movingpandas.TrajectoryCollection` with the confirmed
   `traj_id_col`, `t`, `x`, `y` and `crs`;
5. check the result (type, number of tracks, CRS, time range);
6. save it with `pandas.to_pickle()` as `resources/samples/<name>.pickle`.

Tell the user to run the code in the App's Conda environment from the project
folder. Do not run it yourself.

## 2. User wants to use data from Movebank

Ask whether the user:

1. already knows which Movebank study they want to use; or
2. wants help choosing a suitable study for testing.

### If the user wants help choosing a study

- Tell the user that examples of Movebank studies with useful or unusual
  testing characteristics are listed in
  [Movebank_Example_Datasets](https://github.com/movestore/Movebank_Example_Datasets/blob/main/README.md).
- Ask the user to choose a study from that list.
- Once a study has been selected, continue with the download steps below.

### Download the selected Movebank study

Ask the user for:

  - the Movebank study name;
  - the Movebank study ID;
  - whether they want the full study or only a specific time range;
  - whether they want all animals or only specific animals.

Then:

1. Recommend the MoveApps route in **Recommended: let MoveApps prepare the
   test data**: in the **Movebank Location** App the user selects the study,
   the animals and the time range.
2. If the user prefers, they can instead download the study's location data
   as a CSV file from [Movebank](https://www.movebank.org), signed in with
   their own account, and continue with **1. User already has a CSV file**
   (answer "Yes" to the Movebank question).
3. Never ask the user to provide or paste their Movebank password, and do not
   write code that contains it.
4. Follow `references/Dealing_with_secret_credentials.md` for all additional
   credential-handling rules.
5. Set `SOURCE_FILE` in the generated `.env` to the resulting `.pickle` file.
