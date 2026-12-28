## Packages Table
Inspect the libraries and library functions actually used by the App.
Use current authoritative sources when determining library status, availability and migration paths. Prefer:

   1- The library's official documentation, changelog or deprecation notes

   2- The [conda-forge](https://conda-forge.org/) package listing for the library

   3- The library's official repository or migration guides

   4- MoveApps documentation or maintained MoveApps ecosystem repositories

MoveApps installs a Python App's libraries with Conda from `environment.yml`
(see [Step 8: Store environment dependencies](https://docs.moveapps.org/#/create_py_app?id=step-8-store-environment-dependencies)
and `references/environment.md`); the template uses the `conda-forge` channel.

- Do not rely only on whether a library can still be installed. A library may still be installable but deprecated, unmaintained, or no longer appropriate for a MoveApps App.
- Inspect the libraries and functions actually used by the App and create a complete call-by-call table named **Packages Table** with the following columns:

1. **Library**:
   - The conda-forge package name, with the import name in brackets when
     different (e.g. `scikit-learn (sklearn)`).
   - Repeat the library name for every relevant function-call row.
   - Do not list Python standard-library modules (e.g. `os`, `json`,
     `datetime`, `zipfile`); they need no entry in `environment.yml`.

2. **change needed**:
   - Use **Yes** or **No**
   - Mark **Yes** when the library or a used function is: deprecated, removed in current versions, unmaintained, not available on conda-forge, or not appropriate for a MoveApps App (e.g. interactive or notebook-only libraries such as `ipywidgets`, `IPython.display`, Dash or Streamlit, because interactive Python Apps are not possible yet).
   - For libraries with `change needed = No`, keep this column as `No`, list the functions actually used in the `Function call` column, and leave only the replacement-related columns empty.

3. **Function call**:
   - List the library functions, classes or methods actually used by the selected source code.
   - For libraries with `change needed = No`, list the used functions in this column
     in a single row, separated by commas.
   - For libraries with `change needed = Yes`, use one row per relevant function call
     so that each replacement can be evaluated separately.
   - Do not leave this column blank when functions from the library are used.

4. **conda-forge**:
   - **Yes** if the library is available on conda-forge, **No** if not, as
     verified from the conda-forge listing. Do not answer from memory.

5. **Replacement library**:
   - The current replacement, verified against authoritative documentation.
   - Leave empty when the library stays and only a function changes.

6. **Function replacement**:
   - Give the specific replacement function or migration approach when an authoritative and semantically appropriate mapping exists.
   - Do not invent a one-to-one function mapping.
   - If there is no exact replacement, write a concise migration description instead, such as: No direct equivalent — rewrite using MovingPandas `TrajectoryCollection`
     or MoveApps setting in `appspec.json` instead of an interactive widget.

7. **Permission of replacement**:
   Classify each proposed replacement as:
   - **Direct**: equivalent semantics, compatible inputs/outputs, and sufficiently safe for automatic replacement.
   - **Review**: requires changes to object types, arguments, return structure, workflow logic, or interpretation; is context-dependent; or has multiple plausible replacements.
   - **No direct replacement**: no reliable function-level equivalent exists and the surrounding code must be redesigned.

## Important migration rules

- Do not classify a replacement as Direct merely because the functions have similar names.
- Compare arguments, return values, object types, side effects, and expected behavior.
- Changes that move the code from plain pandas/GeoPandas objects to the
  MovingPandas `TrajectoryCollection` input should generally be treated as Review.
- If a needed library is only available on PyPI and not on conda-forge, do not
  add a `pip:` section to `environment.yml` on your own. Tell the user that it
  is not verified that MoveApps builds Apps with pip dependencies, and that
  they should look for a conda-forge alternative or ask the MoveApps team
  before relying on it.
- Verify every proposed replacement against current documentation.

## Example shape (illustrative, not real mappings):

| Library | change needed | Function call | conda-forge | Replacement library | Function replacement | Permission of replacement |
|---|---|---|---|---|---|---|
| pandas | Yes | `DataFrame.append()` | Yes | | `pandas.concat()` | Review |
| ipywidgets | Yes | `interact()` | Yes | | MoveApps setting in `appspec.json` | Review |
| matplotlib | No | `pyplot.subplots()`, `Figure.savefig()` | Yes | | | |

- The example is illustrative only. Do not copy mappings from the example without independently verifying them.
- Return the **Packages Table**.

## Library usage rules:

- Keep the number of libraries as low as possible, as the documentation asks.
- Identify the library functions actually used in `app/app.py` and any other relevant Python source files.
- Also inspect imports inside functions, `importlib` or other dynamic imports, and relevant helper files.
- Import only what is needed; do not use `from x import *`, because it hides
  where a name comes from and can overwrite other names.
- Check for name conflicts, e.g. two imports with the same name, or a
  variable that overwrites an imported module or function.
- Remove imports that the App does not use, including unused imports kept
  from the template's example App (e.g. `matplotlib` when the App makes no plot).
- Ensure that `environment.yml` lists every third-party library imported by
  `app/app.py` and `tests/app/test_app.py`, and no library that is not used,
  apart from the SDK libraries kept from the template.
