## Dealing with secret credentials

- Some Apps require sensitive credentials such as passwords, personal API keys,
  access tokens, client secrets, or other authentication credentials.

- Read and follow the official MoveApps documentation on
  [dealing with passwords](https://docs.moveapps.org/#/create_py_app?id=dealing-with-passwords)
  and the [`SECRET` setting type](https://docs.moveapps.org/#/appspec/current/settings/secret).

- Apply these rules whenever the App requires sensitive authentication information such as a password, personal API key,
access token, client secret, or other credential or uses a `SECRET` setting.

- Never ask the user to provide or paste a real credential into the conversation.

- Never expose, store, hard-code, or reproduce a real credential in
  `app/app.py`, `appspec.json`, `app-configuration.json`, `.env`,
  `sdk/moveapps_execution.py`, `tests/app/test_app.py`, `.gitignore`,
  `README.md`, or any other generated content.

- If the source code already contains a real credential, tell the user that it
  may already be exposed and should be removed and replaced (rotated). Do not
  repeat the credential.

### In the App

- Define each credential as a setting of type `SECRET` in `appspec.json`. In
  MoveApps its value is hidden in the logs and is not passed on when a Workflow
  is shared or made public.
- In `app/app.py`, read it like any other setting: `config["<setting id>"]`.
  Never log it, write it to an artefact, or put it in an error message.
- An empty value (`null` or `""`) reaches the App as `None`. Handle this case
  with a clear error message.

### For local testing

Follow the steps of the official documentation. Use the setting IDs of the
App; the names below are placeholders.

1. In `app-configuration.json`, set each `SECRET` setting to the literal
   placeholder `"secret"`, e.g. `"password": "secret"`.
2. In `.env`, add the IDs of all `SECRET` settings to `MASK_SETTING_IDS` in
   **one** comma-separated line, e.g. `MASK_SETTING_IDS=username,password`,
   so their values are hidden in the local logs. Do not write
   `MASK_SETTING_IDS` on several lines,
   only the last line would be used.
3. Tell the user to create a private file in the App folder, e.g.
   `myPersonalPasswords.env`, with one line per credential:
   `<VARIABLE_NAME>=<their credential>`, e.g. `MOVEBANK_PASSWORD=...`. The user
   writes the real values themselves; give only the file name and the variable
   names.
4. In `sdk/moveapps_execution.py`, in the static method `__load_config()`, add
   these lines right before `return parsed`, with one `parsed[...]` line per
   `SECRET` setting:
   ```python
   # override app-configuration with personal tokens
   load_dotenv(dotenv_path="./myPersonalPasswords.env")
   parsed["<setting id>"] = os.getenv("<VARIABLE_NAME>")
    ```
   load_dotenv and os are already imported in this file. Check the current
   method in the user's template before giving the change, and do not change
   anything else in the SDK.
5. Very important: tell the user to add the private file to .gitignore,
   e.g. /myPersonalPasswords.env, so it is never published.

- Tell the user that sdk/ is a template file: the template synchronization
  may propose changes to it later; they must keep this local change when
  reviewing such a pull request.
