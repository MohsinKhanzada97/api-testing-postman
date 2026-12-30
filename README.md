# API Testing with Postman and Newman

A Postman collection that tests the public practice API **Restful-Booker** (https://restful-booker.herokuapp.com), covering functional checks, negative cases and basic authorization (security) checks. It runs from the command line with **Newman** and in GitHub Actions.

> Built with Claude's help. I am reviewing and adapting it.

## What it covers (18 requests, 47 assertions)
| Folder | What is tested |
|---|---|
| 00 Health check | Service is up (`/ping`) |
| 01 Authentication | Token with valid credentials; wrong credentials return `Bad credentials` and no token |
| 02 Create and read | Create a booking; get by id with data types; list; filter by first name |
| 03 Update | Full update (PUT) and partial update (PATCH) with a token |
| 04 Security: authorization | Update/delete without a token or with an invalid token are rejected (403); data stays unchanged |
| 05 Delete and verify | Delete a booking, then confirm it returns 404 |
| 06 Negative inputs | Non-existent id (404); missing required fields; malformed JSON |

Every request also checks that the **response time is under 3 seconds** (collection-level test).

## Techniques used
- **Chaining requests:** the token and booking id are saved to collection variables and used by the next requests.
- **Environment variables:** base URL, username and password live in the environment file, not in the requests.
- **Dynamic test data:** a unique first name is generated per run (`Test` + timestamp), so runs do not clash.
- **Assertions:** status codes, response fields and data types, values after update, and "unchanged after a rejected call".
- **Independent verification:** after a delete, a GET confirms the booking is gone.

## Run it
**In Postman**
1. Import `postman/restful-booker.postman_collection.json` and `postman/restful-booker.postman_environment.json`.
2. Select the environment "Restful Booker (public practice API)".
3. Run the collection with the Collection Runner (keep the folder order).

**With Newman (command line)**
```bash
npm install
npm test            # HTML report is saved to reports/report.html
```

## Observations about the API (known behaviour, confirm on your own run)
- `/ping` and `DELETE /booking/{id}` return **201** instead of the more usual 200/204.
- `POST /booking` with missing required fields returns **500** instead of **400** (seen on my run, 30 Dec 2026). The test is labelled `KNOWN BUG` and will fail if this behaviour changes.
- Wrong credentials on `/auth` return **200** with `{"reason": "Bad credentials"}` instead of 401.

If your run confirms them, they are the kind of "API design" findings a tester reports as improvement suggestions.

## Notes
- The credentials in the environment file are the public demo credentials published for this practice API. No real secrets are used.
- This is a shared public service: it can be slow, or its data can change. If a run fails, run it again and check the service first.
