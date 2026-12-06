# API Test Notes (Restful-Booker)

## Endpoints under test
| Method | Endpoint | Purpose | Auth |
|---|---|---|---|
| GET | /ping | Health check | No |
| POST | /auth | Create a token | No |
| GET | /booking | List booking ids (supports filters such as `firstname`, `lastname`) | No |
| GET | /booking/{id} | Get one booking | No |
| POST | /booking | Create a booking | No |
| PUT | /booking/{id} | Replace a booking | Token (cookie) |
| PATCH | /booking/{id} | Update some fields | Token (cookie) |
| DELETE | /booking/{id} | Delete a booking | Token (cookie) |

## Test design
| Technique | Example in this collection |
|---|---|
| Positive path | Create, read, update, delete a booking |
| Negative testing | Missing fields, malformed JSON, non-existent id |
| Authorization | No token and invalid token on PUT/DELETE |
| State verification | GET after update and after delete |
| Data types and structure | Check each field's type in the response |
| Non-functional (basic) | Response time under 3 seconds |

## Ideas not covered yet
- Boundary values (very long names, negative or zero price, invalid dates, check-out before check-in)
- Data-driven runs with a CSV file of bookings
- Schema validation of responses
- Concurrency (two updates of the same booking)
- Performance testing with a dedicated tool

## Test case ideas as a table
| ID | Scenario | Expected |
|---|---|---|
| API-B-01 | Create a booking with valid data | 200, booking id returned, data matches |
| API-B-02 | Create a booking with check-out earlier than check-in | Rejected with 400 (the practice API may accept it: report as a finding) |
| API-B-03 | Create a booking with a negative price | Rejected with 400 (report if accepted) |
| API-B-04 | Update with a token that belongs to no user | 403 |
| API-B-05 | Update a booking that does not exist with a valid token | 405 or 404 (the practice API is known to return 405; confirm on your run) |
| API-B-06 | Delete the same booking twice | Second call fails; data is not corrupted |
