# Spring Boot roadmap

**Build one issue tracker in six milestones.** Each milestone adds a behavior you can demonstrate in an interview. Use Java, Spring Boot, Maven and PostgreSQL. Start with a single application and a single database.

## Define the API first

| Request | Expected behavior |
| --- | --- |
| POST /issues | Create an OPEN issue and return 201 with a Location header |
| GET /issues/42 | Return the issue or a 404 response |
| GET /issues?status=OPEN&page=0&size=20 | Return a stable page sorted by creation time and ID |
| PATCH /issues/42/status | Apply a valid transition or return a conflict |

Sample request body for creation

```json
{
  "title": "Lab printer drops the final page",
  "description": "Reproduced with a five-page duplex job",
  "priority": "HIGH"
}
```

## 1. Controller and validation

Create a request DTO. Reject blank titles and limit each title to 120 characters. Return a response DTO so a change to the persistence model does not silently change the API.

**Exit check** — a title containing only spaces produces 400 with a field-level error. A valid request returns a generated ID and the OPEN status.

## 2. Service and business rules

Draw the allowed issue transitions before writing a controller method for each one.

```mermaid
stateDiagram-v2
    [*] --> OPEN
    OPEN --> IN_PROGRESS: Start
    IN_PROGRESS --> RESOLVED: Resolve
    RESOLVED --> IN_PROGRESS: Reopen
    RESOLVED --> CLOSED: Close
```

Keep the transition rule in the domain model. Let the service load the issue and coordinate the transaction. Decide how to treat a repeated request for the current status. For this project return the unchanged issue and skip the audit entry.

**Exit check** — OPEN to CLOSED fails with 409. Repeating a successful Start produces no duplicate history.

## 3. Persistence and migrations

Create an issues table with a primary key, title, description, priority, status, created time and version. Add an issue_history table with issue ID, old status, new status and event time. Use a migration to create both tables and their foreign key.

Start with an index on (status, created_at, id) for the filtered list. Inspect a query plan with a realistic number of rows before adding further indexes.

**Exit check** — restart the application and retrieve the same issue. Two issues with identical timestamps keep a deterministic order across requests.

## 4. Transactions and concurrent edits

Write status and history in one transaction. Use a version field for optimistic locking and require the client to include the version it read when requesting a change.

| Action | Expected outcome |
| --- | --- |
| Two clients read version 4 | Both see the same issue |
| A resolves an in-progress issue | Version becomes 5 and one audit entry appears |
| B submits a different edit based on version 4 | Return 409 and preserve A's update |
| History insert fails | Roll back the issue update |

**Exit check** — reproduce the conflict with two separate transactions. Verify the stored status and history after both finish.

## 5. Test the boundaries

| Layer | Test first |
| --- | --- |
| Plain Java | Every allowed transition and at least one forbidden transition |
| MVC | Validation messages, response status and Location header |
| Repository | Stable sorting, filtering and version conflicts using PostgreSQL |
| Full application | Create, start, resolve, reopen and inspect the audit trail |

Use a disposable PostgreSQL instance for integration tests. Keep test data isolated so running tests in another order gives the same result.

## 6. Demonstrate the service

Prepare a three-minute walkthrough. Create one issue, reject one illegal transition, then reproduce a stale update. Explain the database rows behind each response.

- [ ] A fresh checkout can start against an empty database.
- [ ] The build runs the test suite from one command.
- [ ] The API has an example for each success and failure case.
- [ ] I can explain which component owns validation, transition rules and rollback.

For a smaller transaction exercise, run the [seat-booking lab](https://github.com/akshaydamarla/dbms-seat-booking) and compare its lock conflict with an optimistic version conflict.
