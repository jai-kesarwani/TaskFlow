# Activity 4 — API Testing, Debugging and Validation

## Objective

Verify the end-to-end correctness and reliability of the TaskFlow MERN application, including normal user workflows, validation failures, role restrictions and database consistency.

## Existing validation and testing support

- The backend is a Node.js/Express application with Mongoose, bcryptjs, jsonwebtoken and express-validator.
- The inspected task routes use authentication for all task endpoints, role guards for write operations, and validators plus validation middleware on task creation, retrieval by task ID, update, status change and deletion.
- The controllers use standardized success/error responses and forward unexpected exceptions to the error middleware.
- The backend package.json exposes start and dev scripts. It contains no test script or dedicated test-framework dependency. The task routes contain commented manual test examples, but these comments are not evidence that tests were executed or passed.
- The test plan below uses Postman or an equivalent HTTP client and an isolated MongoDB test database. Automated tests could subsequently be added with a compatible framework and test database; none are claimed here.

## Test setup

1. Create a disposable test database using MONGO_URI in backend/.env, with unique test-only JWT secrets. Never include secrets in logs or screenshots.
2. Start the backend with npm install followed by npm run dev in backend/. Start the frontend using npm install and npm start in frontend/ if UI verification is needed.
3. Set the API base URL to http://localhost:5000/api.
4. Prepare test accounts: project manager, two developers, viewer and a controlled administrator. Public registration cannot grant ADMIN in the current controller.
5. Record IDs for a test project, member users and tasks. Ensure all destructive tests use only disposable data.
6. Reuse a cookie jar for refresh-token tests, and use the relevant account's access token for protected endpoints.

## Functional and negative test cases

These are expected results to verify. All runtime statuses are pending; no tests were executed while preparing this document.

| ID | Scenario | Expected result | Actual / status |
|---|---|---|---|
| AUTH-01 | Register a valid new account | 201; account created; no password in returned user data | Pending |
| AUTH-02 | Duplicate registration | 409 | Pending |
| AUTH-03 | Valid login | 200; access token and refresh cookie | Pending |
| AUTH-04 | Invalid password | 401 | Pending |
| AUTH-05 | Access protected route without token | 401 | Pending |
| AUTH-06 | Public request for ADMIN role | Never receives ADMIN permissions; current controller falls back to VIEWER if request reaches it | Pending |
| AUTH-07 | Valid refresh cookie | New access token; refresh behavior verified | Pending |
| AUTH-08 | Logout and retry refresh | Logout succeeds; prior refresh token rejected | Pending |
| AUTH-09 | Deactivated user on protected route | 403 | Pending |
| RBAC-01 | Developer attempts to create project | Operation rejected | Pending |
| PROJ-01 | PM creates project | 201; creator is project member | Pending |
| PROJ-02 | Add active developer | 200; membership persisted | Pending |
| PROJ-03 | Add same member again | 409 | Pending |
| PROJ-04 | Non-member retrieves project | 403 | Pending |
| TASK-01 | Manager creates assigned task | 201; correct assignee/project references | Pending |
| TASK-02 | Assign user outside project | 400 | Pending |
| TASK-03 | Assigned developer updates status | 200; status saved | Pending |
| TASK-04 | Developer updates another developer's status | 403 | Pending |
| TASK-05 | Viewer attempts task modification | 403 | Pending |
| TASK-06 | Invalid task ID or required field | 4xx validation response | Pending |
| TASK-07 | Unknown valid-format task ID | 404 | Pending |
| LIST-01 | Search and filter tasks | Only matching accessible records | Pending |
| LIST-02 | Request page 2 with limit 5 | Correct subset and pagination metadata | Pending |
| LIST-03 | Invalid page/limit | Controlled validation or normalization; inspect current behavior | Pending |
| LIST-04 | Non-member requests other project's tasks via list query | No unauthorized records; static concern listed below | Pending |
| DATA-01 | Delete disposable task with comments | Task and associated comments removed | Pending |
| DASH-01 | Compare dashboard with underlying test records | Correct scoped counts by status and priority | Pending |

## Debugging approach

- Reproduce issues using the smallest possible test project and an account with a known role.
- Capture method, route, sanitized request payload, HTTP status and response message.
- Trace the request through routes, middleware, validators, controller and MongoDB operation.
- Inspect database records to confirm persistence and relationships.
- Compare expected behavior with the actual result, document the defect, apply a targeted fix if needed and repeat the failing case plus related regression tests.

## Static review findings (not runtime test results)

| Area | Observed code concern | Recommended follow-up |
|---|---|---|
| Task visibility | The getAllTasks projectId request can overwrite the non-admin membership filter | Preserve scope and test cross-project requests |
| Pagination | No visible positive/bounded page and limit validation in the list controllers | Add boundary checks and negative tests |
| Assignee validation | Task reassignment checks project membership but does not visibly repeat the active-account check used at creation | Test reassignment to deactivated member |
| Session cookies | Secure and SameSite=None are set unconditionally | Test refresh/logout in local and production-like browser environments; review CSRF protection |
| Administrative setup | Current registration controller excludes ADMIN, unlike the older README instructions | Document safe admin provisioning |
| Testing coverage | No backend npm test script in inspected package.json | Add repeatable automated tests as a genuine development activity |

## Actual results and Code0 evidence

Static review performed: authController.js, authMiddleware.js, roleMiddleware.js, tokenService.js, projectController.js, taskController.js, taskRoutes.js and backend/package.json.

Runtime execution: not performed for this report. Automated suite: not verified or run. Pass/fail summary: pending. Source-code modifications: none performed in preparing this report.

When executing this activity, document the exact Code0 prompt(s), its suggestions or changes, the actual test command or manual steps, observed status codes, failures and fixes, independent verification and the relevant commit. Keep evidence linked to the version actually submitted.

Sources:
- [TaskFlow repository and README](https://github.com/Aditya-Kapde/TaskFlow)
- [Backend package manifest](https://github.com/Aditya-Kapde/TaskFlow/blob/main/backend/package.json)
- [Task routes](https://github.com/Aditya-Kapde/TaskFlow/blob/main/backend/routes/taskRoutes.js)
- [Task controller](https://github.com/Aditya-Kapde/TaskFlow/blob/main/backend/controllers/taskController.js)
- [Project controller](https://github.com/Aditya-Kapde/TaskFlow/blob/main/backend/controllers/projectController.js)
- [Authentication controller](https://github.com/Aditya-Kapde/TaskFlow/blob/main/backend/controllers/authController.js)
- [Token service](https://github.com/Aditya-Kapde/TaskFlow/blob/main/backend/services/tokenService.js)
