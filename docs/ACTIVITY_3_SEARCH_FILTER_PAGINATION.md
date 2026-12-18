# Activity 3 — Task Search, Filtering and Pagination

## Objective

Allow users to locate relevant tasks efficiently without retrieving every record at once. The module supports server-side search, structured filters and paginated results.

## Existing implementation

The getAllTasks function in backend/controllers/taskController.js reads query parameters from a GET request to /api/tasks and constructs a MongoDB filter. The authenticated user determines the intended project visibility before optional search and filters are applied.

### Supported query parameters

| Parameter | Behavior |
|---|---|
| projectId | Select a particular project |
| status | Match a task status, e.g. TODO or IN_PROGRESS |
| priority | Match a priority, e.g. HIGH |
| assignedTo | Match an assignee identifier |
| search | Case-insensitive regex against title or description |
| page | Requested page, default 1 |
| limit | Number of records per page, default 10 |

Search uses a MongoDB OR expression over title and description. Other filters are applied to the same query, so matches must also satisfy the selected status, priority, assignee and project conditions.

### Pagination workflow

1. Parse page and limit as integers.
2. Calculate the offset: (page - 1) × limit.
3. Retrieve matching tasks ordered by descending createdAt, using skip and limit.
4. In parallel, count all matching documents with countDocuments using the same filter.
5. Populate assignee, creator and project references for readable output.
6. Return matching tasks plus pagination metadata: total, page, limit and totalPages. The page count is the total divided by the page size, rounded up.

For example, 23 matching tasks with a page size of 10 produce three pages (10, 10 and 3 results).

The controller for GET /api/tasks/project/:projectId also paginates results and supports status, priority and assignedTo filters, after verifying project membership. It does not implement the search parameter in the inspected controller.

Project listing has a similar implementation via GET /api/projects: filter by membership and status, search title/description and paginate.

## Example requests

```http
GET /api/tasks?search=login&status=TODO&priority=HIGH&page=1&limit=5
Authorization: Bearer <access_token>
```

This should return up to five accessible TODO tasks with HIGH priority whose title or description matches login. The response includes task records and pagination metadata. A conceptual pagination example, not actual database output:

```json
{
  "total": 12,
  "page": 1,
  "limit": 5,
  "totalPages": 3
}
```

```http
GET /api/tasks/project/<project_id>?status=IN_PROGRESS&page=2&limit=10
Authorization: Bearer <access_token>
```

## Relevant files

| File | Responsibility |
|---|---|
| backend/controllers/taskController.js | Query construction, visibility, pagination |
| backend/routes/taskRoutes.js | Authenticated routes |
| backend/controllers/projectController.js | Project search/filter/pagination |
| backend/models/Task.js; backend/models/Project.js | Mongoose query targets |
| frontend/src/services/taskService.js | Documented task API client |
| frontend/src/pages/tasks/Tasks.jsx | Documented task list UI |
| frontend/src/pages/projects/Projects.jsx | Documented project list UI |

The README describes task filters and the project search experience. The backend search and pagination implementation was directly inspected; the exact frontend control wiring was not inspected.

## Verification checklist

- Create sample tasks differing in title, description, status, priority and assignment.
- Search for a known word using different capitalization; confirm matching results.
- Compare single and combined filters and verify no unrelated results appear.
- Compare page 1 and page 2 for overlap and confirm metadata reflects the filtered total.
- Search for a nonexistent value and verify an empty list.
- Test invalid, negative, zero and excessive page or limit values.
- As a non-member, request an unrelated project in a local test environment and verify access is prevented.

## Code review findings

**Membership scope:** getAllTasks initially limits non-admin task retrieval to the user's member project IDs. When a projectId query is provided, the current controller replaces that membership filter with the supplied ID. This is a confirmed static-code concern; the list route does not show a separate membership validator. Verify in an isolated environment and preserve/intersect the membership constraint rather than replacing it. The dedicated per-project endpoint already performs a membership check.

**Input bounds:** The list routes directly invoke the controllers after authentication, and the inspected controllers parse page and limit without visible positive-number bounds or upper limits. Add validation or normalization before executing queries.

**Regex search:** User input is used directly as a regular expression. Consider escaping literal text and bounding search length to avoid unexpected patterns and expensive queries.

**Stable paging:** Sorting only by createdAt can yield unstable order among identical timestamps. A secondary stable key or cursor pagination is a potential improvement.


