# Internship Board REST API

A beginner-friendly REST API for internship records, built with **Node.js, Express 5 and SQLite**. This project completes the supplied EdVyro Full Stack Development Task 2 starter pack.

## Features

- Persistent SQLite database using Node.js built-in `node:sqlite` module
- 24 fictional internship records and repeatable seed script
- List, detail, create, partial update (PATCH), and delete endpoints
- Search by internship title or skills; exact domain and mode filters
- Pagination (default 10 records, maximum 50 per page)
- Input validation, predictable JSON envelopes, and meaningful HTTP status codes
- 13 automated API tests

## Requirements

- Node.js **22.13 or newer** (the project uses the built-in `node:sqlite` module)
- npm

Check your versions:

```bash
node --version
npm --version
```

## Installation and setup

```bash
npm install
npm run seed
npm test
npm start
```

The API starts at `http://localhost:4000`. The seed command creates `data/board.db` and loads the 24 sample records. The database file is generated locally and is intentionally excluded from Git; run the seed command after cloning.

To use another port or database file, set `PORT` and `DB_FILE` as environment variables in your shell. `.env.example` documents the supported variable names; the starter does not automatically load `.env` files.

## Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Health check |
| GET | `/api/internships` | List, search, filter and paginate internships |
| GET | `/api/internships/:id` | Get one internship |
| POST | `/api/internships` | Create an internship |
| PATCH | `/api/internships/:id` | Update supplied fields only |
| DELETE | `/api/internships/:id` | Delete an internship |

### List query parameters

- `q`: case-insensitive match against title or skills
- `domain`: exact domain filter
- `mode`: exact mode filter (`Remote`, `Hybrid`, `On-site`)
- `page`: whole number, minimum 1 (default 1)
- `pageSize`: whole number from 1 to 50 (default 10)

Example:

```http
GET http://localhost:4000/api/internships?q=sql&domain=Data%20Analytics&page=1&pageSize=5
```

## Example request body

```json
{
  "id": "INT-301",
  "title": "Mobile Developer Intern",
  "domain": "Full Stack Development",
  "mode": "Remote",
  "location": "India",
  "skills": ["Flutter", "Dart"],
  "openings": 2,
  "duration_weeks": 8,
  "apply_by": "2027-02-15",
  "applications_open": true,
  "summary": "Build mobile app features with the product team.",
  "team": "Engineering",
  "organisation": "Tarang Learning Collective"
}
```

## Response format

Successful responses use `{ "status": "ok", "data": ... }`. List responses also include pagination metadata. Errors use `{ "status": "error", "error": { "code": ..., "message": ..., "details": [...] } }`.

| Status | Meaning |
|---|---|
| 200 | Successful read or update |
| 201 | Record created; `Location` header identifies it |
| 204 | Record deleted; empty response body |
| 400 | Invalid input or malformed JSON |
| 404 | Record or route not found |
| 409 | Duplicate internship ID |
| 413 | Request body too large |
| 500 | Unexpected server error |

## Testing

Run all automated tests:

```bash
npm test
```

The tests use a fresh in-memory SQLite database and do not modify `data/board.db`. They cover list pagination, filters, invalid query parameters, detail and not-found behavior, create and validation, duplicate IDs, partial updates, deletion, malformed JSON and unknown routes.

## API examples

- `requests.http` — requests for the VS Code REST Client extension
- `curl_examples.sh` — curl examples
- `api_contract.md` — full API contract and field rules

## Project structure

```text
src/                 Express app, server, database and validation
 db/                 SQLite schema and seed script
 data/               Fictional internship seed records
 test/                Automated API tests
 reference/           Supplied sample SQL
 requests.http        Ready-to-run HTTP requests
 api_contract.md      API contract
```

## Design decisions

SQLite keeps setup simple for a beginner assessment while providing persistent relational storage. SQL statements use bound parameters for user-supplied values. `PATCH` is used for partial updates so clients only need to send changed fields. The database stores skills as JSON text and booleans as `0`/`1`; API responses convert them back to an array and boolean.

## Before submission

1. Run `npm install`, `npm run seed`, `npm test`, and `npm start` locally.
2. Confirm the test summary reports all 13 tests passing.
3. Push the complete project to a public GitHub repository.
4. Replace this README's project title or description if you customize the project, and submit the repository URL as the single proof link.
