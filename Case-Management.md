# Case Management

Investigation lifecycle, case linking, notes, and resolution.

---

## Case Types

| Type | Description |
|------|-------------|
| Investigation | General compliance investigation |
| EDD | Enhanced Due Diligence |
| STR | Suspicious Transaction Report |
| PEP | Politically Exposed Person review |
| Sanctions | Sanctions investigation |
| Counterfeit | Counterfeit currency investigation |

---

## Case Workflow

```
[Created from Alert or Manually]
  │
  ▼
Open
  │
  ▼
Assign to compliance officer
  │
  ▼
In Progress (investigating)
  │
  ├── Resolved (no further action)
  │
  ├── Escalated (to higher authority)
  │
  └── Filed (STR submitted)
  │
  ▼
Closed
```

---

## Case Lifecycle

### 1. Creation

Cases are created:
- From escalated alerts.
- Manually by compliance officers.
- From EDD triggers.

### 2. Assignment

- Auto-assigned to creating officer.
- Can be reassigned to another officer.
- Cases can have a supervisor.

### 3. Investigation

During investigation, officers:
- Link related transactions.
- Link related customers.
- Add internal notes.
- Upload supporting documents.
- Request EDD if needed.

### 4. Resolution

Resolution types:

| Resolution | Meaning |
|------------|---------|
| No Violation | No suspicious activity found |
| Suspicious - STR Filed | STR submitted to BNM |
| Suspicious - Account Closed | Customer account closed |
| Referred to Authorities | Referred to law enforcement |
| False Positive | Alert was a false positive |

---

## Case Linking

### Transaction Links

Link related transactions to a case:
1. Open the case.
2. Navigate to **Linked Transactions**.
3. Search and link transactions.
4. Each link shows the relationship type.

### Customer Links

Link related customers to a case:
1. Open the case.
2. Navigate to **Linked Customers**.
3. Search and link customers.
4. Each link shows the relationship type.

---

## Case Notes

### Note Types

| Type | Purpose |
|------|---------|
| General | General investigation notes |
| Customer Contact | Record of customer communication |
| Internal Discussion | Internal team discussion |
| Decision | Decision rationale |
| External Communication | Communication with external parties |

### Adding Notes

1. Open the case.
2. Click **Add Note**.
3. Select note type.
4. Enter the note content.
5. Submit.

---

## Case Documents

Upload supporting documents:
1. Open the case.
2. Click **Upload Document**.
3. Select the file.
4. Enter a description.
5. Submit.

Documents are retained per regulatory requirements.

---

## Case Priorities

| Priority | Meaning |
|----------|---------|
| Low | Routine |
| Medium | Standard |
| High | Priority |
| Critical | Immediate |

---

## Case Statuses

| Status | Meaning |
|--------|---------|
| Open | Newly created |
| In Progress | Under investigation |
| Resolved | Investigation complete |
| Escalated | Escalated to higher authority |
| Closed | Case closed |
