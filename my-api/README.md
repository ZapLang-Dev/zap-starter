# my-api (zepa new api starter)

Health endpoint in <10 minutes (plan M4): `zepa check .` then run entry.

## Routes
- `GET /health` -> 200 `{"status":"ok"}`
- `GET /users`, `POST /users {"name":...}` -> 201 / 400
- unknown -> 404, wrong method -> 405

## Honest boundary
Router/SQLite are contract-level today: host adapter owns socket + SQL
execution, parameterized specs only, no string-built SQL. Native binary
assets for v2.11.19 pending; build from source. `self_hosted=false`.
