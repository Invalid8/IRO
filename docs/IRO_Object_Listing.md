# IRO - Object Listing

**Project:** IRO - Issues Reporting Outlet
**Course:** CSC 426 - Software Engineering, Adekunle Ajasin University, Akungba-Akoko
**Author:** Daniel Fadamitan
**Print note:** Set font size to 10 before printing for physical submission.

---

The IRO web application is organised around five objects (classes). `Issue` is the
domain model; `IssueStore` handles persistence and queries; `ReportForm` and
`IssueLog` are the two view controllers; `IROApp` is the top-level application
controller that wires everything together.

---

## 1. `Issue` - domain model

Represents a single reported issue.

**Attributes**

| Attribute | Type | Description |
|-----------|------|-------------|
| `reference` | string | Unique case ID, format `IRO-YYYY-NNNN` |
| `role` | string | Reporter type: Student, Indigene, Staff, Visitor |
| `community` | string | Area: Akungba, Iwaro, Etioro, Ayegunle, AAUA Campus |
| `category` | string | Issue category (Security, Utilities, Roads, etc.) |
| `title` | string | Short summary of the issue |
| `description` | string | Full description |
| `location` | string | Optional specific location |
| `urgency` | string | Low / Medium / High |
| `anonymous` | boolean | Whether reporter chose to stay anonymous |
| `contact` | string | Optional contact (blank when anonymous) |
| `status` | string | Open / In Review / Resolved |
| `createdAt` | string (ISO) | Timestamp of report |

**Methods**

| Method | Responsibility |
|--------|----------------|
| `constructor(data)` | Build an Issue from raw data, applying defaults |
| `reporterLabel()` | Return "Anonymous" or the reporter role for display |
| `matches(term)` | Case-insensitive search across key fields |

---

## 2. `IssueStore` - persistence and queries

Owns the collection of issues and handles storage. Uses `localStorage` when
available and falls back to an in-memory array in sandboxed environments.

**Attributes**

| Attribute | Type | Description |
|-----------|------|-------------|
| `key` | string | Storage key (`iro.issues.v1`) |
| `issues` | Issue[] | In-memory collection of issues |

**Methods**

| Method | Responsibility |
|--------|----------------|
| `constructor(key)` | Load issues; seed initial data if empty |
| `_canStorage()` | Detect whether `localStorage` is usable |
| `_load()` | Read and rehydrate issues from storage |
| `_save()` | Persist issues to storage |
| `nextReference()` | Generate the next unique `IRO-YYYY-NNNN` reference |
| `add(data)` | Create, store and return a new Issue |
| `all()` | Return a copy of all issues |
| `stats()` | Compute counts (total, open, resolved, high-urgency) |
| `seed()` *(static)* | Provide initial demonstration issues |

---

## 3. `ReportForm` - report submission controller

Drives the "Report an issue" view: role selection, validation, submission and
the confirmation screen.

**Attributes**

| Attribute | Type | Description |
|-----------|------|-------------|
| `store` | IssueStore | Shared data store |
| `onSubmitted` | function | Callback fired after a successful report |
| `selectedRole` | string | Currently chosen reporter role |

**Methods**

| Method | Responsibility |
|--------|----------------|
| `constructor(store, onSubmitted)` | Bind store and callback, build UI |
| `_buildRoleChips()` | Render selectable reporter-role chips |
| `_wire()` | Attach event handlers |
| `_setError(f, msg)` / `_clearError(f)` | Show / clear per-field validation messages |
| `_validate(v)` | Validate the submitted values |
| `_submit()` | Collect values, validate, persist the issue |
| `_showConfirmation(issue)` | Display the case reference confirmation |

---

## 4. `IssueLog` - public register controller

Drives the "Public register" view: statistics, search, filtering and rendering
of the issue list.

**Attributes**

| Attribute | Type | Description |
|-----------|------|-------------|
| `store` | IssueStore | Shared data store |

**Methods**

| Method | Responsibility |
|--------|----------------|
| `constructor(store)` | Bind store, wire filters and search |
| `_populateCategoryFilter()` | Fill the category filter from live data |
| `_statusClass(s)` | Map status to a CSS badge class |
| `_fmtDate(iso)` | Format an ISO date for display |
| `_escape(t)` | HTML-escape user text (injection safety) |
| `renderStats()` | Render the summary statistics |
| `render()` | Render the filtered list of issues |

---

## 5. `IROApp` - application controller

Top-level controller. Instantiates the store and both view controllers and
manages navigation between the two views.

**Attributes**

| Attribute | Type | Description |
|-----------|------|-------------|
| `store` | IssueStore | Shared data store |
| `form` | ReportForm | Report view controller |
| `log` | IssueLog | Register view controller |

**Methods**

| Method | Responsibility |
|--------|----------------|
| `constructor()` | Build store, form and log; wire navigation |
| `_wireNav()` | Attach navigation / smooth-scroll handlers |
| `show(view)` | Switch between the report and register views |

---

## Relationships (summary)

- `IROApp` **owns** one `IssueStore`, one `ReportForm`, one `IssueLog`.
- `ReportForm` and `IssueLog` **share** the same `IssueStore` instance.
- `IssueStore` **manages** a collection of `Issue` objects.
- `ReportForm` **creates** `Issue` objects (via `IssueStore.add`); `IssueLog`
  **reads** them.
