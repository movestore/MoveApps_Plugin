# MoveApps IO Types
Apps can only be connected in a Workflow when the output type of one App matches the input type of the next App. Once an App is initialized on MoveApps, its runtime environment and IO types are permanently fixed. The input and output types do not have to be the same.

Before determining an App's IO type, read the [Input and Output types](https://docs.moveapps.org/#/IO_types?id=input-and-output-types) section.

Read [IO types for Python](https://docs.moveapps.org/#/IO_types?id=io-types-for-python). The currently supported Python IO type is listed below. Read the documentation linked for the IO type before selecting it.

1- [**`MovingPandas.TrajectoryCollection`**](https://github.com/movestore/cargo-agent-python/blob/main/src/analyzer/moving_pandas_trajectory_collection/README.md)

- If the official page lists more Python IO types, use the current list and
  read the documentation linked for each type before selecting one. Use only
  the types listed there.

### How the data reaches a Python App

- Read [Notes on programming with the IO type `MovingPandas.TrajectoryCollection`](https://docs.moveapps.org/#/movingPandas_colnames)
  and [Translator Apps](https://docs.moveapps.org/#/translator).
- Currently every Workflow has to start with an App that downloads or reads in
  data as an R `move2::move2_loc` object.
- Translator Apps are added to the Workflow automatically, in both directions;
  the user does not add them:
  - [move2_loc to MovingPandas](https://www.moveapps.org/apps/browser/a81e3046-bc48-4fcb-8d28-4291000c77f9)
    when a Python App follows an R App;
  - [MovingPandas to move2_loc](https://www.moveapps.org/apps/browser/ed490356-9d55-4cb3-90d1-b8a2fc18ce10)
    when an R App follows a Python App.
- Read the [README of the Translator Apps](https://github.com/movestore/link-r-python/blob/main/README.md).
  Important for the App code:
  - Tracks with only one location are dropped by the Translator; the Python
    App never receives them.
  - A `TrajectoryCollection` cannot store a time zone. The Translator adds a
    column with the timestamps in UTC and a column with the timestamps in the
    original time zone.
  - If the App returns no data (`None` or an empty `TrajectoryCollection`), a
    following R App receives `NULL` and stops with an error. Describe this
    case in the README.
- Coordinates are always in the `geometry` column, timestamps are the index,
  and the names of the timestamp and track ID columns depend on the original
  data. The App must get these names from the data (see `references/App_py.md`).
- The SDK reads and writes the data files itself; the App code does not
  handle pickles.

### Rules

- Determine the IO type from the actual structure and class of the data the App receives and returns.
- If the source code works on a pandas `DataFrame` or a GeoPandas
  `GeoDataFrame` of locations with time and track information, the App can
  usually take a `TrajectoryCollection` as input and convert it with
  `data.to_point_gdf()`. Tell the user about this change in the conversion
  plan.
- Do not force data into an existing IO type when its structure does not match that type.
- Do not select an IO type solely because it is the closest available option.
  For example, a table of summary statistics per animal is not a
  `TrajectoryCollection`; such results are usually artefacts, and the App then
  passes the input data on unchanged.
- If the App's data itself does not match any currently supported IO type, do not assign one automatically. Tell the user that a new IO type may need to be requested: [Requesting a new IO type](https://docs.moveapps.org/#/IO_types?id=requesting-a-new-io-type) and explain the process to the user.
- For the technical requirements for adding a new Python IO type and adapting the Cargo Agent, read the [Python cargo agent README](https://github.com/movestore/cargo-agent-python/blob/main/README.md).

What's new compared with the last version:
- Translators in both directions, added automatically, with links to both Apps (your screenshot confirmed this).
- "Currently every Workflow has to start with…", in the docs' own wording.
- The Translator README facts:
  - tracks with only one location are dropped;
  - two timestamp columns (UTC and original time zone);
  - an empty result causes an error in the next R App.
