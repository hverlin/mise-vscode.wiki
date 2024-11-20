### Syntax Highlighting for TOML
This extension does not provide syntax highlighting for TOML.
To get syntax highlighting, you can use [Even Better TOML](https://marketplace.visualstudio.com/items?itemName=tamasfe.even-better-toml)

### Code completion
If you are using `even-better-toml`, this extension will [provide two JSON schemas](https://marketplace.visualstudio.com/items?itemName=tamasfe.even-better-toml#completion-and-validation-with-json-schema) for code completion
- In `mise.*toml` files, it will use https://mise.jdx.dev/schema/mise.json
- In `task[s]?.toml` files, a partial schema with only code completion for tasks is provided

### Code lens features
This extension adds the following code lens features:
- Each task has a `run` and `watch` code lens that will run the task
- A `add tool` code lens that to automatically add a tool to a `mise.toml` file

### Code completion
- Code completion is provided for `depends = ["task_name"]`

### Code navigation
- Cmd/Ctrl+Click on an included file will open that file (example: `include = ["tasks.toml"`])
