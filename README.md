# API Testing with Postman — User-Age-API

Hands-on Postman API testing for my own Go REST API,
[User-Age-API](https://github.com/Praveens0310/User-Age-API)
(Go + Fiber + PostgreSQL; stores users, calculates age from date of birth,
API-key auth on every request).

## What is tested

A real Postman collection (v2.1, importable into the Postman desktop/web app)
covering the full CRUD surface of the API — 16 requests, 28 assertions:

| Folder | Requests | What is asserted |
|---|---|---|
| Auth | 2 | No API key → 401; wrong API key → 401 |
| Create user | 5 | Happy path → 201 with id/name/dob; future DOB → 400; bad DOB format → 400; missing name → 400; malformed JSON → 400 |
| Read user | 4 | Get by id → 200 with age computed correctly from DOB (age is re-computed in the test from the DOB and the run date); missing user → 404; non-numeric id → 400; paginated list → 200 and contains the created user |
| Update and delete user | 5 | Update → 200 with the new name; update missing → 404; delete → 204; get deleted → 404; delete missing → 404 |

The collection uses environment variables (`baseUrl`, `apiKey`, `userId` —
the created user's id is captured at runtime and reused by later requests),
collection-level API-key auth (`X-API-Key` header), and per-request test
scripts. The "wrong API key" request overrides the collection auth with its
own key so it genuinely tests rejection.

## Real run results

Run locally against the real API (Go server + local PostgreSQL) with Newman,
Postman's CLI runner:

```
newman run User-Age-API.postman_collection.json \
  -e User-Age-API.postman_environment.json \
  --env-var "apiKey=<your-dev-api-key>"
```

Result on 2026-12-04 (full log: `results/newman-run-2026-12-04.log`):

- 16 requests, 0 failed
- 28 assertions, 0 failed
- Total run duration ~1.1s, average response time ~16ms

One test initially failed during development ("wrong API key" returned 200)
because the collection-level auth header was also being sent alongside the
request's own header; fixed by giving that request its own auth override.
The failure and the fix are part of the work, not hidden.

## How to run it yourself

1. Start the API (see the User-Age-API README: PostgreSQL + `DB_DSN`,
   `API_KEY`, then `go run cmd/server/main.go`). It listens on
   `http://localhost:3000` by default.
2. Install Newman: `npm install -g newman`
3. Set your own API key — the environment file ships with the placeholder
   `REPLACE_WITH_YOUR_API_KEY`; pass the real key with
   `--env-var "apiKey=<key>"`. Never commit a real key.
4. Run the command above.

## Honest scope

- This is a Postman **collection + Newman run**, not a Postman cloud
  workspace: no Postman account or cloud sync was used, and the collection
  was authored as JSON and executed with Newman's CLI runner. It imports
  cleanly into the Postman app (collection format v2.1).
- Tests run against a local instance of the API with a local database and a
  throwaway dev API key. No production system was tested.
- What this evidences: writing Postman collections with environment
  variables, auth, chained requests and test assertions, and running them
  headlessly with Newman — the API-testing workflow, not just clicking
  requests in the UI.
