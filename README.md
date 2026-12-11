# API Testing – Restful-Booker (Postman & Newman)

API test project for [Restful-Booker](https://restful-booker.herokuapp.com), a public hotel booking practice API.

## Coverage
Authentication, health check, create, read, update (PUT), partial update (PATCH), delete, and end-to-end flow checks.

## Results (manual execution in Postman)
- **61 test cases:** 38 passed, 23 failed.
- **13 defects:** 7 Major, 6 Minor.

Examples:
- Wrong credentials return `200` instead of `401`.
- Missing mandatory booking fields cause `500` instead of `400`.
- A check-in date later than the check-out date is accepted.
- An invalid `totalprice` type is accepted and stored as `null`.

The API is a shared sandbox with intentional bugs, so data and results can change.

## Contents
| File | Description |
|---|---|
| `RestfulBookerPostman.postman_collection.json` | Postman collection with test scripts |
| `Local.postman_environment.json` | Environment variables |
| `QA_Portfolio_RestfulBooker_API_TestSuite_v4_review.xlsx` | Test plan, test cases, RTM, bug report, summary (Indonesian) |
| `newman/`, `reports/` | Newman run reports |
| `newmanscript.bat` | Runs the `Flow&NFR` folder 3 times |

## Setup
1. Import the collection and environment into Postman.
2. Set `username` to `admin` and `password` to `password123` (public demo credentials).
3. In the collection variables, set `basic_auth_083a` to `Basic YWRtaW46cGFzc3dvcmQxMjM=`.

## Run with Newman
```bash
npm install -g newman newman-reporter-htmlextra
newman run RestfulBookerPostman.postman_collection.json -e Local.postman_environment.json \
  --env-var "username=admin" --env-var "password=password123" \
  --env-var "basic_auth_083a=Basic YWRtaW46cGFzc3dvcmQxMjM=" \
  -r cli,htmlextra
```

## Author
Salma Pratiwi
