# sqlc-gen-blood

A sqlc **JSON process plugin written in Blood**, targeting Blood 0.0.25.
sqlc performs SQL/schema analysis; this plugin emits Blood structs and functions
using the existing `sql.Db` service. No Go generator or new database driver.

```sh
mkdir -p .build
blood build -o .build/sqlc-gen-blood
blood check
blood test
```

Requires sqlc 1.31.1 (or compatible JSON process-plugin support):

```yaml
version: "2"
plugins:
  - name: blood
    process:
      cmd: /path/to/sqlc-gen-blood/.build/sqlc-gen-blood
      format: json
sql:
  - engine: postgresql
    schema: migrations
    queries: queries
    codegen:
      - plugin: blood
        out: generated/db
        options:
          namespace: db
```

The consuming Blood package must depend on `sql` and provide a database layer,
such as `sql.pg.Pooled`. Generated functions declare `needs { sql.Db }` and
`fails { sql.Error }`; use `sql.InTx` to run them in an existing transaction.

## Initial contract

- PostgreSQL only; `:one`, `:many`, `:exec`, `:execrows`, `:copyfrom`.
- `:one` gives the first row, as in sqlc's Go output, however many there are.
- `:copyfrom` takes a list of params and inserts all of them or none. It sends a
  pipelined batch of inserts, not the COPY protocol.
- Emits `QueryParams` when parameters exist and `QueryRow` for result rows,
  in a single deterministic `queries.blood`.
- Nullable values become `Option<T>`. Common integers, floats, boolean, text
  and `bytea` map to native types.
- PostgreSQL enums become Blood enums, prefixed with their schema unless it is
  `public`, with `as_str` and `parse`.
- One-dimensional `text` and `uuid` arrays become `TextArray { items }`, and
  those of an enum `COLORArray { items }`. NULL elements fail to decode.
- With the option `tables: true`, queries that return every column of a table or
  view, in order, share one struct named after it (`app.big_task` is
  `AppBigTask`), instead of each having its own `QueryRow`.
- `sqlc.embed` columns are listed directly in the row, not nested.
- Repeated column and parameter names get a number, as in sqlc's Go output (`id`, `id_2`), and
  unnamed ones become `column_N`; those rows are decoded by position. Others are decoded by name.
- UUID, numeric, JSON/JSONB, date, daterange and timestamps map to **strings**,
  preserving text/precision rather than pretending to have rich codecs.
- SQL is preserved in collision-safe raw Blood string literals.
- Refuses `sqlc.slice`, other arrays and custom types, unsupported modes, invalid identifiers, and detected generated-name collisions.
- Schema inference remains sqlc's responsibility. This is not full parity with
  sqlc's Go backend; `:batch*` is not implemented.

When sqlc cannot infer a view column's type, or gets it wrong, set it with the
`types` option. `[]` marks an array and `?` a nullable column:

```yaml
        options:
          namespace: db
          types:
            app.v_account.expires_at: timestamptz?
            app.v_account.branch_codes: text[]
```

The sibling `test-blood` project demonstrates real sqlc invocation, compilation,
nullable parameters, and database execution. Run its `make integration` for
the end-to-end test.

Development tooling only; Blood remains pre-alpha.
