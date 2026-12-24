@README.md

## CI checks

Before pushing, run `mwenv run -- composer preflight` and fix any failures. It runs in this checkout's
own disposable wiki: see [Development](README.md#development) for setting it up. Remove the wiki with
`mwenv destroy` when you are done.

## Schema changes

The schema is running on installs, so every table change needs both parts:

* Fresh installs: the regenerated table definition in `sql/`.
* Existing installs: an abstract schema change registered in `SchemaChangesHandler`, since
  `addExtensionTable` skips them.

Both are described under [Development](README.md#development). Prove the second part by running
`update.php` on an install that already has the table.
