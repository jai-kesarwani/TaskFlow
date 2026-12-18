# Activity 2 — Project and Task Management APIs

## Objective

Implement a centralized project workspace in which managers organize work and assign tasks, while developers collaborate and report progress according to their permissions.

## Existing implementation

TaskFlow uses Express REST endpoints with Mongoose models. The controllers perform resource-level checks, execute database operations and return standardized JSON via ApiResponse. Errors are forwarded to the shared error middleware. Task routes apply authentication and, where applicable, role and validation middleware before the controller.

### Project management

- The project creation controller receives title, description, deadline and status, records createdBy and automatically adds the creator to the members array with a project-level PROJECT_MANAGER role.
- The list operation returns all projects for admins and membership-scoped projects for other users.
- Project details and updates require membership for non-admins. Updates apply only supplied fields.
- Adding a member checks the proposed user exists, is active and is not already a member. Removing a member rejects removal of the project creator.
- Admin-only project deletion first removes comments on associated tasks, then the tasks, then the project itself.

### Task management

A task stores title, description, projectId, assignedTo, createdBy, priority, status and deadline. Task creation verifies access to the project; an assigned user must be a project member and active. Tasks may also be unassigned. Defaults in the create controller are MEDIUM priority, TODO status and a null deadline if omitted.

The full task-update operation is available to administrators and project managers with appropriate access. The separate status-update endpoint allows developers to change the status only of tasks assigned to them, provided project access is also valid. The task-delete controller removes associated comments before deleting the task.

Status values observed in the dashboard controller are TODO, IN_PROGRESS, IN_REVIEW and DONE. Priority categories are LOW, MEDIUM, HIGH and CRITICAL.

### Data relationships

| Entity | Relationship |
|---|---|
| User | Creates projects/tasks and can be a project member or assignee |
| Project | Stores createdBy and embedded member references with project-level roles |
| Task | References one project and optionally one assigned user |
| Comment | References a task; associated comments are removed when that task is deleted |

Population of user and project references provides readable fields such as names, emails and titles rather than only ObjectIds.

## API reference

| Method and path | Purpose | Access |
|---|---|---|
| GET /api/projects | List projects | Authenticated, scoped |
| POST /api/projects | Create project | Admin / PM |
| GET /api/projects/:id | Project details | Admin / member |
| PUT /api/projects/:id | Edit project | Admin / member PM |
| DELETE /api/projects/:id | Delete project and child data | Admin |
| GET /api/projects/:id/members | List project members | Admin / member |
| POST /api/projects/:id/members | Add member | Admin / member PM |
| DELETE /api/projects/:id/members/:userId | Remove member | Admin / member PM |
| GET /api/tasks | List tasks | Authenticated, intended scoped |
| POST /api/tasks | Create task | Admin / member PM |
| GET /api/tasks/project/:projectId | Project tasks | Admin / member |
| GET /api/tasks/:id | Task details | Admin / member |
| PUT /api/tasks/:id | Edit task | Admin / member PM |
| PATCH /api/tasks/:id/status | Update progress | Admin / member PM / assigned developer |
| DELETE /api/tasks/:id | Delete task and comments | Admin / member PM |
| GET /api/tasks/dashboard | Dashboard statistics | Authenticated, scoped |

PM means PROJECT_MANAGER. The documented comment module exposes comment creation and retrieval endpoints; it is not the primary focus of this activity.

## Example: assigning a developer

1. A project manager creates a project.
2. The manager adds the developer's user identifier to the project with POST /api/projects/:id/members.
3. Using the project and developer identifiers from the test environment, send a task creation request:

```http
POST /api/tasks
Authorization: Bearer <manager_access_token>
Content-Type: application/json

{
  "title": "Implement login validation",
  "description": "Handle missing and invalid credentials",
  "projectId": "<project_id>",
  "assignedTo": "<developer_id>",
  "priority": "HIGH",
  "status": "TODO"
}
```

Expected result: HTTP 201 with the created task, populated assignee and project details. This is an illustrative request, not a captured API response. The developer can use PATCH /api/tasks/:id/status with {"status":"IN_PROGRESS"} to report progress.

## Relevant files

- backend/controllers/projectController.js and taskController.js — business rules, queries and resource checks.
- backend/routes/projectRoutes.js and taskRoutes.js — REST endpoint routing.
- backend/models/Project.js, Task.js, User.js and Comment.js — related data models.
- backend/validators/projectValidators.js and taskValidators.js — request validation.
- frontend/src/services/projectService.js and taskService.js — documented API integration.
- frontend/src/components/projects/ProjectForm.jsx, MemberList.jsx and frontend/src/components/tasks/TaskForm.jsx — documented forms.

## Verification and limitations

- Test project creation, member addition, duplicate member rejection, task creation, assignment, status change and deletion using disposable test data.
- Confirm non-members cannot retrieve or modify resources, and developers cannot change another developer's task.
- The create-task controller checks that an assignee is active; the full-update controller visibly checks membership but does not repeat the active-user check. Verify reassignment to a deactivated member.
- Removing a project member does not visibly clear existing task assignments in that controller. Confirm expected behavior.
- Cascading deletes are sequential operations, with no visible transaction in these controllers. Test failure scenarios before relying on atomic deletion.
- See Activity 3 for the list-filter membership issue.

## Activity evidence

Implementation details are based on upstream source inspection and documented route/model responsibilities. Code0 changes and runtime verification have not been evidenced. Record the actual changes, prompt, commit and observed outcomes after running the activity.

Sources:
- [TaskFlow repository and README](https://github.com/Aditya-Kapde/TaskFlow)
- [Project controller](https://github.com/Aditya-Kapde/TaskFlow/blob/main/backend/controllers/projectController.js)
- [Task controller](https://github.com/Aditya-Kapde/TaskFlow/blob/main/backend/controllers/taskController.js)
- [Task routes](https://github.com/Aditya-Kapde/TaskFlow/blob/main/backend/routes/taskRoutes.js)
