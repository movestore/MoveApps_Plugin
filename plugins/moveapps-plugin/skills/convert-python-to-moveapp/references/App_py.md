## app/app.py

`app/app.py` is the entrypoint for the App logic. MoveApps instantiates the
class `App` from this file and calls its hook `execute()` during a Workflow
run that includes the App. The method must accept and return the App's
declared MoveApps input/output types. Read `references/io-types.md` and follow
the requirements of the IO type used by the App.

- Read the official [Writing the Python App code](https://docs.moveapps.org/#/copilot-python-sdk)
  page and the [Hello World Python App](https://docs.moveapps.org/#/hello_world_py_app)
  example.
- See the [current template `app/app.py`](https://github.com/movestore/Template_Python_App/blob/main/app/app.py)
  and the [hook specification](https://github.com/movestore/Template_Python_App/blob/main/sdk/moveapps_spec.py)
  for the real structure. Use them for the structure only; do not copy the
  template's example logic (selecting a year, the example plot, the example
  auxiliary file) into the App.
- The file must be `./app/app.py` and the class must be named `App`. Do not
  rename either.
- Additional `.py` files in `./app/` can be imported into `app.py` (see
  **Scope** below).
- `app/app.py` only runs inside a copy of the template: it imports the SDK
  (`from sdk.moveapps_spec import hook_impl`, `from sdk.moveapps_io import
  MoveAppsIo`) and helper modules as `from app.<module> import ...`. Do not
  write it as a standalone script, and do not change these import paths.
- Keep the number of libraries as low as possible, as the documentation asks.
- Use the final library decisions from **Check the required libraries** in
  `SKILL.md`.
- Do not install libraries inside the code (`pip install`, `conda install`,
  `subprocess` calls to installers). Libraries come from `environment.yml`.
- Do not change the working directory (`os.chdir()`), use module-level
  mutable global state for results, or rely on files outside the App bundle.
- Do not assume the input and output types are the same.


### Before writing code, read these guidelines

1. **Structure**
   The App follows the template's structure:
   ```python
   from sdk.moveapps_spec import hook_impl
   from sdk.moveapps_io import MoveAppsIo
   from movingpandas import TrajectoryCollection
   import logging


   class App(object):

       def __init__(self, moveapps_io):
           self.moveapps_io = moveapps_io

       @hook_impl
       def execute(self, data: TrajectoryCollection, config: dict) -> TrajectoryCollection:
           ...
           return result
   ```
   - Keep `__init__(self, moveapps_io)` and the `@hook_impl` decorator.
   - The hook signature is `execute(self, data, config)`, as defined in
     the template's `sdk/moveapps_spec.py`. Do not add or rename parameters.
     Check the current hook specification before writing the code.

2. **Hard coding**
   - Do not hard-code the names of the timestamp, track ID or coordinate
     columns; they are not constant in MoveApps. Read
     [Hard coding](https://docs.moveapps.org/#/best_practices_coding?id=hard-coding)
     and [Notes on programming with the IO type `MovingPandas.TrajectoryCollection`](https://docs.moveapps.org/#/movingPandas_colnames).
   - Get the column names from the data, as shown there:
     - timestamps are the index: `data.to_point_gdf().index.name`;
     - track ID column: `data.get_traj_id_col()`;
     - coordinates are always in the `geometry` column;
     - projection: `data.get_crs()`.
   - Do not hard-code local file paths such as `C:/...`, `/Users/...` or
     project-specific directories.

3. **Programming with a `MovingPandas.TrajectoryCollection`**
   - Use MovingPandas methods where possible. Check the current
     [TrajectoryCollection API reference](https://movingpandas.readthedocs.io/en/main/api/trajectorycollection.html)
     before changing code, and see whether code in the source could use one
     of its methods.
   - For per-track processing, loop over `data.trajectories` or select tracks
     with `data.filter(data.get_traj_id_col(), <id>)`; never hard-code track IDs.
   - When the App works on a GeoDataFrame (e.g. `data.to_point_gdf()`) and
     returns a TrajectoryCollection, rebuild the output so that it carries the
     timestamp, track ID and projection in the same way as the input, as in
     the template:
     ```python
     result = TrajectoryCollection(
         result_gdf,
         traj_id_col=data.get_traj_id_col(),
         t=data.to_point_gdf().index.name,
         crs=data.get_crs()
     )
     ```
     The next App must be able to fetch this information in the same way.
   - The parameter for the track-ID column is `traj_id_col` (one documentation
     example uses `traj_id`, which is wrong).
   - MovingPandas sorts each track by time and keeps only the first row when a
     track has duplicate timestamps. If the source code uses or counts such
     rows, tell the user, because the results can differ from the original script.
   - Do not silently drop or rename columns, change the projection or time
     zone, reorder data, or remove observations unless required by the App's
     intended operation.

4. **Projections**
   - Do not assume incoming data is in `EPSG:4326`; upstream Apps or user
     uploads can reproject it. Read
     [Projections](https://docs.moveapps.org/#/best_practices_coding?id=projections).
   - If the App needs a specific projection, reproject a copy for the
     calculation and either pass the data on in the original projection, or
     document the change in the README and log it with `logging.info()`.

5. **Time zones**
   - All tracking data arrives with timestamps in UTC. If the App converts to
     a local time zone for interpretation, convert back to UTC before passing
     the data on. Read [Time zones](https://docs.moveapps.org/#/best_practices_coding?id=time-zones).

6. **Scope: a single `app/app.py`**
   - This skill keeps all App code in `app/app.py`, with helper functions in
     the same file above the class `App`, even if the original source is split
     into several modules.
   - MoveApps also allows additional `.py` files in `./app/` that are imported
     into `app.py` (e.g. `from app.my_helpers import my_function`), as the
     template shows. Splitting the finished App into several files afterwards
     is a manual step outside this skill's output.
   - Pass data and settings to helper functions through their arguments rather
     than through global variables.

7. **Parallel computing**
   - If the App benefits from parallel processing, read
     [Parallel computing in Python Apps](https://docs.moveapps.org/#/parallelcomp?id=parallel-computing-in-python-apps)
     and the example App linked there.

8. **App input**
   1. **Input from the previous App:** the data arrives as the `data`
      argument of `execute()`. Do not reuse the name `data` for anything else,
      and remove any code that loads the input data itself.
   2. **MoveApps settings:** settings arrive in the `config` dict, keyed by
      the setting `id` from `appspec.json`. Read
      [MoveApps parameters](https://docs.moveapps.org/#/copilot-python-sdk?id=moveapps-parameters).
      - Read each setting with its exact `id`, e.g. `config["year"]`.
      - Do not hide missing settings behind silent fallback values that differ
        from the `defaultValue` in `appspec.json`. If you use a dataclass or a
        `map_config()` helper as in the documentation example, its fallback
        values must be the same as the `appspec.json` defaults.
      - `data` cannot be a setting `id`.
      - Convert setting values to the type the code needs: parse `INSTANT`
        settings (ISO 8601, UTC, with or without milliseconds, e.g.
        `2017-04-01T11:00:00.000Z` or `2017-04-01T11:00:00Z`) into
        time-zone-aware timestamps with `pandas.to_datetime(value, utc=True)`,
        not with a fixed format string; split comma-separated `STRING`
        settings into lists (and convert to numbers where needed); and handle
        empty values explicitly. `MULTI_SELECTION` settings already arrive as
        a `list` (`[]` when nothing is selected); do not split them.
      - Do not log the whole `config` (the template's `Welcome to the {config}`
        line). For `SECRET` settings, read the value with `config["<id>"]` like
        any other setting, but never log it, write it to an artefact or put it
        in an error message; follow `references/Dealing_with_secret_credentials.md`.
   3. **Auxiliary input files:** if the App needs auxiliary files, read
      [Auxiliary files](https://docs.moveapps.org/#/auxiliary?id=auxiliary-files-for-analysis-with-tracks-in-an-app)
      and its Python examples. There are three types:
      - fixed auxiliary files ([guide](https://docs.moveapps.org/#/auxiliary?id=_1-fixed-auxiliary-files));
      - local upload auxiliary files ([guide](https://docs.moveapps.org/#/auxiliary?id=_2-local-upload-auxiliary-files));
      - local upload auxiliary files with fixed fallback files
        ([guide](https://docs.moveapps.org/#/auxiliary?id=_3-local-upload-auxiliary-files-with-fixed-fallback-files)).
      - Get the path with `MoveAppsIo.get_auxiliary_file_path("<setting id>")`.
        It returns `None` when no file is available (nothing uploaded and no
        fallback, or more than one file in the folder). Handle `None`
        explicitly with a clear log message or error.
      - Each auxiliary file must be a single file; multi-file data such as
        shapefiles must be zipped, as in the documentation example.
      - For local testing, files go into
        `./resources/auxiliary/user-files/provided-app-files/<setting id>/`
        (fixed or fallback) or
        `./resources/auxiliary/user-files/uploaded-app-files/<setting id>/`
        (simulated user upload). Tell the user where to place them.

9. **Logging and error handling**
   - Use the `logging` module (`logging.info()`, `logging.warning()`,
     `logging.error()`) instead of `print()`.
   - Do not suppress unexpected errors with broad `try`/`except` blocks;
     handle only expected and recoverable conditions explicitly. When the App
     cannot run (e.g. a required setting is invalid), raise an exception with
     a clear message; the SDK writes it to the error file.

10. **OpenStreetMap access (Overpass API)**
    - If the source code queries OpenStreetMap/Overpass, read
      [Internal Open Street Map mirror](https://docs.moveapps.org/#/OSMmirror?id=internal-open-street-map-mirror).

11. **App output**
    - Return the result at the end of `execute()`. Read
      [App Output](https://docs.moveapps.org/#/copilot-python-sdk?id=app-output).
    - If the App only creates artefacts (e.g. plots, tables) and does not
      change the data, return the input `data` unchanged, so the next App in
      the Workflow receives it.
    - **Artefacts:** get a valid path with
      `self.moveapps_io.create_artifacts_file("<file name>")` and save the file
      there with the usual library call (e.g. `fig.savefig(path)`,
      `df.to_csv(path)`). Read
      [Producing artifacts](https://docs.moveapps.org/#/copilot-python-sdk?id=producing-artifacts).
    - Only files are permitted as artefacts. If the App produces a folder,
      zip it as in the
      [example for zipping](https://docs.moveapps.org/#/copilot-python-sdk?id=example-for-zipping).
    - Close matplotlib figures after saving them (`plt.close(fig)`), and do
      not call `plt.show()`.
    - If processing legitimately leaves no output records, do not return the
      original unprocessed input as a fallback. Log a clear message and return
      `None`, as the template does; describe this in the README.
    - Before returning, verify that the result matches the declared output
      type and has kept the timestamp, track ID and projection information.

### Final check

Before finishing `app/app.py`, verify that:

- the file, class and hook follow the template structure;
- every setting is read from `config` with its agreed `id`;
- the returned object matches the declared output type, or is `None` for a
  no-data result;
- for `MovingPandas.TrajectoryCollection` output, the track ID, timestamp and
  projection are carried in the same way as in the input;
- no hard-coded column names or paths, library installation, `print()`,
  `plt.show()` or hidden global-state dependencies were introduced;
- auxiliary files, artefacts, projections and time zones follow the linked
  MoveApps documentation;
- every imported third-party library is in the final library list;
- the whole `config` and `SECRET` values are never logged or written to artefacts.

