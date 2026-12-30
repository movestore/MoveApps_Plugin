
## appspec.json:

The appspec.json file is used to define the specifications of an App within MoveApps.
- Read and follow the official [App Specification](https://docs.moveapps.org/#/appspec?id=appspecjson)
- Fetch the current [Template_Python_App/appspec.json](https://github.com/movestore/Template_Python_App/blob/main/appspec.json) as the structural template.
- Use the template only for the structure and field names. Do not copy its example values (settings, providedAppFiles, keywords, people, funding, references) into the App.
- Where the template and the official specification differ (for example, the template's `app-name` setting uses `default` while the specification uses `defaultValue`), follow the official specification.
- Do not invent or infer fields that are not explicitly supported by the current MoveApps App Specification or the current verified template.
- Before adding any field to `appspec.json`, verify that the field exists in one of those current sources.
- If a field cannot be verified, omit it rather than guessing.
- For `version`, use the value or format required by the current live [Template_Python_App/appspec.json](https://github.com/movestore/Template_Python_App/blob/main/appspec.json). Do not invent it.

Currently, the following specifications can/need to be added:

1- Settings:
- Read and follow the official MoveApps specification for [Settings](https://docs.moveapps.org/#/appspec/current/settings/README).
- Follow the official [example](https://docs.moveapps.org/#/appspec/current/settings/README?id=example).
- Every setting needs `id`, `name`, `description`, and `type`.
- Whether `defaultValue` is required or allowed depends on the setting type.

Follow the current documentation for that type:
  - [Text](https://docs.moveapps.org/#/appspec/current/settings/string) and [Example](https://docs.moveapps.org/#/appspec/current/settings/string?id=example).
  - [Integer numbers](https://docs.moveapps.org/#/appspec/current/settings/integer) and [Example](https://docs.moveapps.org/#/appspec/current/settings/integer?id=example).
  - [Real numbers](https://docs.moveapps.org/#/appspec/current/settings/double) and [Example](https://docs.moveapps.org/#/appspec/current/settings/double?id=example).
  - [Date selection](https://docs.moveapps.org/#/appspec/current/settings/timestamp) and [Example](https://docs.moveapps.org/#/appspec/current/settings/timestamp?id=example).
  - [Radiobuttons](https://docs.moveapps.org/#/appspec/current/settings/radiobuttons) and [Example](https://docs.moveapps.org/#/appspec/current/settings/radiobuttons?id=example).
  - [Checkboxes](https://docs.moveapps.org/#/appspec/current/settings/checkbox) and [Example](https://docs.moveapps.org/#/appspec/current/settings/checkbox?id=example).
  - [Multi selection](https://docs.moveapps.org/#/appspec/current/settings/multi_selection) and [Example](https://docs.moveapps.org/#/appspec/current/settings/multi_selection?id=example). In Python the App receives the value as a `list` of the selected option values, e.g. `["a", "c"]`, or `[]` when nothing is selected.
  - [Dropdown](https://docs.moveapps.org/#/appspec/current/settings/dropdown) and [Example](https://docs.moveapps.org/#/appspec/current/settings/dropdown?id=example).
  - [Passwords](https://docs.moveapps.org/#/appspec/current/settings/secret) and [Example](https://docs.moveapps.org/#/appspec/current/settings/secret?id=example).
  - [Auxiliary/user files](https://docs.moveapps.org/#/appspec/current/settings/user_file).

- Determine the appropriate setting type from how `app/app.py` uses the value. Follow the current documentation rather than hard-coded rules in this file.
- The setting `id` is the key the App reads from `config` in `app/app.py` (e.g. `config["year"]`), so it must match exactly.
- For `SECRET` settings, do not ask for, store, expose, or hard-code the real
  credential in `appspec.json`. Follow
  `references/Dealing_with_secret_credentials.md` for secret-specific handling.

2- Dependencies:
  - Do **not** add a `dependencies` section. For Python Apps all libraries come from `environment.yml`; see the note in the official specification for [Dependencies](https://docs.moveapps.org/#/appspec/current/dependencies_appspec).
  - Follow `references/environment.md` for the libraries.

3- Provided App Files:

If the App developer can/wants to provide either fixed or fallback auxiliary files, these files must be defined as providedAppFiles. This category of the appspec.json defines the ID by which the auxiliary file can be addressed and its location in the App file bundle.
  - Read and follow the official MoveApps specification for ["providedAppFiles"](https://docs.moveapps.org/#/appspec/current/providedAppFiles_appspec).
  - For more detailed check [Auxiliary Files](https://docs.moveapps.org/#/auxiliary) section and its Python examples.
  - In the Python template, `from` points into `resources/auxiliary/user-files/provided-app-files/<settingId>/`.
  - Each `settingId` must match the `USER_FILE` setting `id` and the ID passed to `MoveAppsIo.get_auxiliary_file_path()` in `app/app.py`.

4- License:
  - Read and follow the official MoveApps specification for [License](https://docs.moveapps.org/#/appspec/current/license_appspec).
  -  Follow the official [example](https://docs.moveapps.org/#/appspec/current/license_appspec?id=example).
  - Check the license options from which the license key has to be entered: [List of license keys](https://docs.moveapps.org/#/appspec/current/license_appspec?id=list-of-license-keys) and then check the links of those 4 options:

    1- [GPL-3.0-or-later](https://spdx.org/licenses/GPL-3.0-or-later.html#licenseText)

    2- [MIT](https://spdx.org/licenses/MIT.html#licenseText)

    3- [AGPL-3.0-or-later](https://spdx.org/licenses/AGPL-3.0-or-later.html#licenseText)

    4- [BSD-3-Clause](https://spdx.org/licenses/BSD-3-Clause.html#licenseText)

- Do not choose the license for the user. Present the currently supported options with a short explanation and ask the user to select one.

5- Language:
  - Read and follow the official MoveApps specification for [Language](https://docs.moveapps.org/#/appspec/current/language_appspec).
  - Follow the official [example](https://docs.moveapps.org/#/appspec/current/language_appspec?id=example).
  - This is the language of the App's texts, not the programming language.
  - Currently only English is allowed.

6- Keywords:
  - Read and follow the official MoveApps specification for [Keywords](https://docs.moveapps.org/#/appspec/current/keywords_appspec)
  - Follow the official [example](https://docs.moveapps.org/#/appspec/current/keywords_appspec?id=example).
  - Suggest appropriate keywords based on the App's purpose, methods, inputs, and outputs. Ask the user whether they want to add or remove any.

7- People:
- Read and follow the official MoveApps specification for [People](https://docs.moveapps.org/#/appspec/current/people_appspec).
- Follow the official [example](https://docs.moveapps.org/#/appspec/current/people_appspec?id=example).
- to determine all supported fields and roles. [List of roles](https://docs.moveapps.org/#/appspec/current/people_appspec?id=list-of-roles) and then show the options of roles.
- Ask the user for information for the people part: "firstName", "middleInitials", "lastName", "email", "roles",  "orcid", "affiliation", "affiliationRor".
- list the people like the [example](https://docs.moveapps.org/#/appspec/current/people_appspec?id=example).
- At least one person must have the creator role, and at least one author must have a valid email — check this before finalizing the list.
- Do not invent personal information.

8- Funding:
- Read and follow the official MoveApps specification for [Funding](https://docs.moveapps.org/#/appspec/current/funding_appspec)
- The funding statement is not mandatory.
- Follow the official [example](https://docs.moveapps.org/#/appspec/current/funding_appspec?id=example).

9- References:
  - Read the official MoveApps specification for [References](https://docs.moveapps.org/#/appspec/current/references_appspec)
  - Check the supported reference types: [Reference types](https://docs.moveapps.org/#/appspec/current/references_appspec?id=reference-types)
  - Follow the official [example](https://docs.moveapps.org/#/appspec/current/references_appspec?id=examples) and the Note after that.
  - Add references that are directly relevant to the App.
  - If the App is based mainly on a single library, to acknowledge them add it as a [reference](https://docs.moveapps.org/#/best_practices_coding?id=acknowledgements-and-references).
  - Do not write reference details from memory.
  - Verify each reference from an authoritative source before adding it to `appspec.json`.
  - Do not invent citation details.
  - If a reference cannot be verified, do not finalize it.
  - For a Python library reference, prefer the library's official citation information (e.g. a `CITATION` file or a "How to cite" page in its documentation) rather than reconstructing the citation manually.

#### Validation
- After generating appspec.json, verify that it follows the current official MoveApps specification and template.
- Check every top-level field and nested field against the current official specification or verified template before finalizing `appspec.json`.
- Check that there is no `dependencies` section.
- After presenting the final `appspec.json`, tell the user they can validate it
  with the MoveApps [Settings Editor ](https://www.moveapps.org/apps/settingseditor).
