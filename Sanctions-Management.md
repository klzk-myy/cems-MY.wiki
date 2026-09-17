# Sanctions Management

Sanctions list import, screening, and rescreening.

---

## Sanctions Lists

CEMS-MY screens customers against multiple sanctions lists:

| List | Source | Description |
|------|--------|-------------|
| UN Security Council | United Nations | Global sanctions |
| OFAC SDN | US Treasury | US sanctions |
| Malyst | Malaysia | Domestic sanctions |
| Custom | Organization | Internal lists |

---

## List Import Workflow

```
[Import Triggered]
  │
  ▼
Download list from source
  │
  ▼
Parse file (CSV, JSON, JSONL, XML)
  │
  ▼
Map entries to SanctionEntry records
  │
  ▼
Synchronize with database
  │
  ▼
Mark inactive entries not in new list
  │
  ▼
[Import Complete]
```

### Step-by-Step

1. **Download** — `SanctionsDownloadService` fetches from source URL.
2. **Parse** — Format-specific parser processes the file:
   - `CsvSanctionsParser` — CSV files.
   - `OpenSanctionsJsonParser` — OpenSanctions JSON/JSONL.
   - `XmlSanctionsParser` — XML formats.
3. **Map** — `SanctionsEntryMapper` normalizes to `SanctionEntry` records.
4. **Synchronize** — `SanctionsEntrySynchronizer` updates the database:
   - Adds new entries.
   - Updates changed entries.
   - Marks missing entries inactive.

---

## Import Commands

```bash
# Import all configured lists
php artisan sanctions:import

# Import a specific list
php artisan sanctions:import --list=un-security-council

# Check list status
php artisan sanctions:status
```

---

## Sanctions Screening

### Initial Screening

Performed when a customer is created or updated:
1. `CustomerScreeningService::screenCustomer()` is called.
2. Name matching against all active sanctions lists.
3. Fuzzy matching handles name variations.
4. Results stored in `ScreeningResult`.

### Screening Result

| Result | Action |
|--------|--------|
| Clear | Customer can proceed |
| False Positive | Compliance officer confirms no match |
| True Match | Customer blocked, alert generated |

---

## Ongoing Rescreening

`SanctionsRescreeningMonitor` runs weekly:
- Re-screens all active customers.
- Compares against latest sanctions lists.
- Newly matching customers generate alerts.

### Trigger Events

Rescreening is triggered by:
1. **Scheduled job** — Weekly batch rescreen.
2. **KYC update** — `TriggerSanctionsRescreening` listener.
3. **List refresh** — After new list import.

---

## Adverse Media

Adverse media screening detects negative news about customers.

### Import

1. Navigate to **Compliance** → **Sanctions** → **Adverse Media**.
2. Upload adverse media data.
3. System parses and imports entries.

### Matching

Adverse media entries are matched against customers by name. Matches generate alerts for compliance review.

---

## Sanctions List Status

| Status | Meaning |
|--------|---------|
| Active | List is current and being screened against |
| Inactive | List is disabled |
| Importing | List is being updated |
| Error | Last import failed |

---

## Entry Fields

`SanctionEntry` records contain:
- Name and aliases.
- Identification numbers.
- Date and place of birth.
- Nationality.
- Program/sanction type.
- List source.
- Status (active/inactive).
