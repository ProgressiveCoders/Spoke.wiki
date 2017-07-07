### Writing data migrations (Rethink)

See examples in src/migrations.
Data migrations are written as ReQL to be executed in the rethinkdb data explorer (.txt files) or more flexibly as async JS functions (.js files).

### Running migrations (Rethink)

The migrations in src/migrations can be run in two different ways depending on their formatting:
* migrations in .txt files can be run by copying and pasting into the rethink data explorer
* migrations in .js files are run on an operating dev or production instance with `./dev-tools/babel-run-with-env.js ./path/to/migration/js/file`
