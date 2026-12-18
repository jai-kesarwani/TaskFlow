# Activity 1 — JWT Authentication and Role-Based Access Control

## Objective

Provide secure account access and enforce permissions according to a user's role. TaskFlow distinguishes identity verification (authentication) from permission checks (authorization).

## Existing implementation

The upstream TaskFlow code implements registration, login, logout, profile retrieval, access-token verification, refresh-token renewal and role-based route protection. Password hashing is documented as part of the Mongoose User model using bcryptjs.

### Authentication workflow

1. Registration accepts name, email, password and role. The controller checks for an existing email and returns HTTP 409 for a duplicate. The current implementation allows PROJECT_MANAGER, DEVELOPER and VIEWER at public registration; other requested roles fall back to VIEWER. Public registration does not grant ADMIN.
2. Login fetches the user by email, explicitly includes the normally excluded password field, checks whether the account is active and compares the submitted password using the model's password-comparison method.
3. Successful registration or login creates an access JWT and a refresh JWT containing the user identifier and role. The access token is returned with limited user information. The refresh token is persisted in the user document and sent in an HTTP-only cookie.
4. Protected requests carry an Authorization: Bearer token header. The authentication middleware verifies the token, reloads the user from MongoDB, rejects missing/deactivated accounts and attaches the current user to the request. This uses the current database role rather than relying only on the token's role claim.
5. The refresh endpoint verifies the cookie's token signature, compares it with the stored token and checks account status. It generates a new access token and attempts to rotate the refresh token.
6. Logout clears the stored refresh token and expires the browser cookie. Already-issued access tokens are not explicitly revoked by this logout controller; their validity is limited by the expiry and account checks.

The repository's example configuration uses 15-minute access tokens and seven-day refresh tokens with separate secrets. The token service sets the cookie with HttpOnly, Secure, SameSite=None and path=/; confirm that the browser and deployment configuration accept it. The frontend README describes Axios interceptors that refresh an expired access token and retry the request.

## Role-based access control

| Operation | Admin | Project Manager | Developer | Viewer |
|---|---|---|---|---|
| User administration | Yes | No | No | No |
| Create project | Yes | Yes | No | No |
| Edit project / manage members | Yes | Member only | No | No |
| Delete project | Yes | No | No | No |
| Create/edit/delete tasks | Yes | Member only | No | No |
| Update task status | Yes | Member only | Own assigned task within project | No |
| View project/task | Yes | Member only | Member only | Member only |

The roleMiddleware factory receives allowed roles and returns a middleware function that checks req.user.role. It returns HTTP 401 if authentication is missing and HTTP 403 if the role is unauthorized. Controllers also check resource membership and, for developer status updates, the specific assignee. Frontend visibility is not a substitute for these server-side controls.

## Relevant files

| File | Responsibility |
|---|---|
| backend/controllers/authController.js | Account/session operations |
| backend/models/User.js | User data and documented password hashing |
| backend/services/tokenService.js | JWT signing, verification and cookie lifecycle |
| backend/middleware/authMiddleware.js | Token verification and current account lookup |
| backend/middleware/roleMiddleware.js | Route-role checks |
| backend/routes/authRoutes.js | Authentication endpoint definitions |
| backend/validators/authValidators.js | Authentication input validation |
| frontend/src/context/AuthContext.jsx; frontend/src/services/axios.js | Documented client authentication state and HTTP integration |

### Authentication API surface

| Method | Endpoint | Expected access |
|---|---|---|
| POST | /api/auth/register | Public |
| POST | /api/auth/login | Public |
| POST | /api/auth/refresh | Valid refresh cookie |
| POST | /api/auth/logout | Authenticated |
| GET | /api/auth/me | Authenticated |

## Verification checklist

- Register a test user, verify password is not saved in plaintext and reject duplicate email.
- Login with valid credentials; verify invalid credentials fail.
- Call a protected endpoint without an access token and expect rejection.
- Verify developer/viewer access to restricted management operations is rejected.
- Refresh a session, then logout; confirm the old refresh token is rejected.
- Verify the current role and deactivated-account checks on protected requests.

## Known limitations / review points

- The older README suggests selecting ADMIN at registration; the latest registration controller explicitly does not grant it. Use a documented, controlled admin provisioning procedure in a test environment.
- Cookie configuration is cross-site and Secure. Test locally and in deployed environments; review CSRF protections and CORS.
- Verify refresh rotation when requests occur rapidly or concurrently. The token service does not visibly attach a unique nonce/jti in its signing options, so new tokens are not guaranteed to differ when the payload and issued time are identical.
- Do not publish real secrets or tokens in screenshots or documentation.

## Activity evidence

Source review confirms the controller, token service, authentication middleware and role middleware behavior described above. This describes the existing upstream baseline, not an independently verified Code0-generated change. Record actual Code0 prompts, changed files, reviewer observations and test results separately after performing the activity. Runtime checks are pending.

Sources:
- [TaskFlow repository and README](https://github.com/Aditya-Kapde/TaskFlow)
- [Authentication controller](https://github.com/Aditya-Kapde/TaskFlow/blob/main/backend/controllers/authController.js)
- [Authentication middleware](https://github.com/Aditya-Kapde/TaskFlow/blob/main/backend/middleware/authMiddleware.js)
- [Role middleware](https://github.com/Aditya-Kapde/TaskFlow/blob/main/backend/middleware/roleMiddleware.js)
- [Token service](https://github.com/Aditya-Kapde/TaskFlow/blob/main/backend/services/tokenService.js)
