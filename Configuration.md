Configuration is stored in `settings.json` at the project root.

Example configuration fields:

```json
{
  "db": {
    "path": "./db/sqlite.db"
  },
  "globals": {
    "inputPath": "./data",
    "maxBatchSize": 500,
    "outputPath": "./data/lists",
    "debug": false
  }
}
```

Important settings:

- `db.path`: path to the SQLite database file. This file is created and managed by Instaco.
- `globals.inputPath`: folder containing Instagram JSON exports to scan.
- `globals.outputPath`: folder where output text files are generated.
- `globals.maxBatchSize`: maximum number of records imported per batch transaction.
- `globals.debug`: enable or disable debug behavior.