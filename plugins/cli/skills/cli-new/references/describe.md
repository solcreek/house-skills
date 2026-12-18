# The describe shape

Every template's `describe` prints one JSON document in this shape, so an
agent that has read one of our tools can read any of them. Keep the shape
when you add commands; add fields, never rename them.

```json
{
  "name": "tool",
  "version": "0.1.0",
  "summary": "one line on what it is for",
  "exitCodes": { "ok": 0, "failed": 1, "usage": 2, "partial": 3, "busy": 4 },
  "flags": [{ "name": "help", "short": "h", "type": "boolean", "default": null, "description": "…" }],
  "commands": [
    {
      "name": "files",
      "summary": "list the files under a directory, largest first",
      "usage": "tool files [DIR] [options]",
      "mutates": false,
      "args": [{ "name": "DIR", "required": false, "default": "." }],
      "flags": [
        { "name": "limit", "short": null, "type": "integer", "default": "20", "description": "…" },
        { "name": "json", "short": null, "type": "boolean", "default": null, "description": "…" }
      ],
      "examples": ["tool files", "tool files src --limit 5 --json"],
      "commands": []
    }
  ]
}
```

- The top level always has `name`, `version`, `summary`, `exitCodes`,
  `flags`, `commands`; every command always has `name`, `summary`, `usage`,
  `mutates`, `args`, `flags`, `examples`, `commands`. An absent value is
  `null` or `[]`, never a missing key. A tool may add keys (`stdin: true` on
  a command that reads a secret, its own `exits`); it never removes or
  renames these. The templates add none, and `test/cli-new` checks they have
  exactly these.
- A command's `flags` include the ones it inherits (`--json`, `--help`): what
  its `--help` shows.
- `mutates` is on every command: true means it takes `--dry-run` and `--yes`
  and refuses to run without exactly one (conventions).
- A flag's `type` is `boolean`, `integer` (its placeholder in help is `N`)
  or `string`. `default` is the default of a flag that takes a value, else
  null, always as a string.
- `args` are the positionals in order; an optional one may have a
  `default`.
- `test/cli-new/run` checks this shape for every template.
