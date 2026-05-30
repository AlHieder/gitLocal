# Perl Project Requirements Template

> **How to use:** Fill in every section before starting a new script. Load this file together
> with `perl_instructions.md` in the same prompt. The AI will use both files to generate
> a fully compliant, testable Perl script.

---

## 1. Project Identity

| Field | Value |
|---|---|
| **Script / Module name** | `script_name.pl` or `MyApp::ModuleName` |
| **One-line purpose** | What this script does in one sentence |
| **Author** | Your name |
| **Version** | `1.00` |
| **Date** | YYYY-MM-DD |

---

## 2. Problem Statement

> Describe the real-world problem this script solves. Write 2–5 sentences.
> Be concrete — mention the system, data source, or workflow it belongs to.

_Example: Every night, the ETL job drops a pipe-delimited file of new customer orders into
`/data/incoming/`. This script must parse that file, validate each row, enrich the records
by looking up product details from the internal API, and write clean JSON to `/data/processed/`
for downstream consumers._

---

## 3. Inputs

### 3.1 Command-Line Arguments

| Flag | Type | Required | Default | Description |
|---|---|---|---|---|
| `--input` | string | yes | — | Path to the input file |
| `--output` | string | no | `./output` | Path to the output directory |
| `--verbose` | flag | no | off | Enable verbose logging |
| `--dry-run` | flag | no | off | Parse and validate only; write nothing |
| `--help` | flag | no | — | Show usage and exit |

_Add or remove rows as needed._

### 3.2 Input File / STDIN

| Field | Value |
|---|---|
| **Format** | CSV / TSV / pipe-delimited / JSON / XML / binary / none |
| **Encoding** | UTF-8 / Latin-1 / etc. |
| **Has header row?** | yes / no |
| **Delimiter** | `,` or `\t` or `\|` or N/A |
| **Approximate row count** | e.g. ~50 000 rows |
| **Sample row** | `id\|name\|amount\|date` |

### 3.3 Environment Variables

| Variable | Required | Description |
|---|---|---|
| `DEBUG` | no | Set to `1` to enable Data::Dumper output |
| `APP_DB_HOST` | yes | Database hostname |
| `APP_API_KEY` | yes | API key for enrichment service |

### 3.4 Configuration File _(if any)_

- **Path:** `/etc/myapp/config.ini` or `~/.myapp.conf`
- **Format:** INI / YAML / JSON / none
- **Key settings:**
  - `timeout = 30`
  - `max_retries = 3`

---

## 4. Outputs

### 4.1 Files Written

| Output | Path | Format | Description |
|---|---|---|---|
| Processed data | `/data/processed/YYYYMMDD.json` | JSON | One record per line |
| Error log | `/var/log/myapp/errors.log` | plain text | Failed rows with reason |
| Summary report | `./summary.txt` | plain text | Counts and timing |

### 4.2 STDOUT / STDERR

| Stream | Content |
|---|---|
| STDOUT | Progress messages when `--verbose` is set |
| STDERR | Warnings and non-fatal errors |

### 4.3 Exit Codes

| Code | Meaning |
|---|---|
| `0` | Success |
| `1` | Input file not found or unreadable |
| `2` | Validation errors encountered |
| `3` | Output write failure |

---

## 5. Data Structures

> Describe every major in-memory structure the script will use.
> The AI will build these as Perl refs (HoH, AoH, HoA, etc.) per `perl_instructions.md`.

### 5.1 `$config` — Runtime configuration (HoH)

```
{
    input   => '/data/incoming/orders.txt',
    output  => '/data/processed/',
    verbose => 0,
    dry_run => 0,
}
```

### 5.2 `@records` — Parsed input rows (AoH)

```
[
    { id => 1001, name => 'Widget A', amount => 49.99, date => '2025-01-15' },
    { id => 1002, name => 'Widget B', amount => 19.99, date => '2025-01-15' },
]
```

### 5.3 `%errors` — Validation failures (HoA)

```
{
    missing_field => [ 'row 4', 'row 17' ],
    bad_date      => [ 'row 9' ],
    amount_neg    => [ 'row 22', 'row 31' ],
}
```

### 5.4 _(Add more structures as needed)_

```
{
    ...
}
```

---

## 6. Business Logic / Processing Steps

> List the steps in order. Be specific enough that the AI can turn each step into a sub.

1. **Parse arguments** — read flags via `Getopt::Long`; validate required args; die with usage on error
2. **Load config** — read config file if present; merge with CLI args (CLI wins)
3. **Open input** — open file with three-arg `open`; die with message on failure
4. **Parse rows** — split each line on delimiter; skip blank lines and comments (`#`)
5. **Validate row** — check required fields, data types, and ranges; collect errors, do not die
6. **Enrich record** — call internal API for each valid row; handle HTTP errors gracefully
7. **Write output** — write enriched records as JSON lines to output file
8. **Write error log** — append failed rows with reason to error log
9. **Print summary** — total rows, valid count, error count, elapsed time

---

## 7. Validation Rules

| Field | Rule | Action on failure |
|---|---|---|
| `id` | integer, > 0 | skip row, log error |
| `name` | non-empty string, max 100 chars | skip row, log error |
| `amount` | decimal, >= 0 | skip row, log error |
| `date` | matches `YYYY-MM-DD` | skip row, log error |

---

## 8. Error Handling Requirements

| Scenario | Behaviour |
|---|---|
| Input file missing | `die` immediately with exit code 1 |
| Output directory not writable | `die` immediately with exit code 3 |
| Single row validation failure | log, skip row, continue processing |
| API call fails (non-fatal) | warn, use cached/default value, continue |
| API call fails (fatal) | `die` after 3 retries with exit code 2 |
| Unexpected exception anywhere | `eval` catches, logs full `$@`, exit code 1 |

---

## 9. External Dependencies

| Module | Source | Purpose |
|---|---|---|
| `Getopt::Long` | core | CLI argument parsing |
| `Pod::Usage` | core | `--help` output |
| `Data::Dumper` | core | debugging |
| `Carp` | core | caller-friendly error messages |
| `JSON::XS` | CPAN | encoding output JSON |
| `LWP::UserAgent` | CPAN | HTTP calls to enrichment API |
| `Text::CSV_XS` | CPAN | robust CSV/TSV parsing |
| `Readonly` | CPAN | named constants |

_Remove rows that don't apply; add any additional CPAN modules needed._

---

## 10. Testing Requirements

### 10.1 Test File Location

`t/script_name.t`

### 10.2 Scenarios to Test

| # | Test name | Input | Expected result |
|---|---|---|---|
| 1 | Happy path | valid 3-row file | 3 records written, exit 0 |
| 2 | Missing input file | non-existent path | dies with "Cannot open" message |
| 3 | Row with missing field | row with no `name` | row skipped, error logged |
| 4 | Row with negative amount | `amount = -5` | row skipped, error logged |
| 5 | All rows invalid | file with 3 bad rows | output empty, exit code 2 |
| 6 | Dry-run mode | valid file + `--dry-run` | no files written, exit 0 |
| 7 | API failure after retries | mock API returns 500 | dies after 3 retries, exit code 2 |

### 10.3 Test Data Files

- `t/data/valid_input.txt` — 3 clean rows
- `t/data/invalid_rows.txt` — rows with every type of validation error
- `t/data/empty.txt` — zero data rows (header only)

---

## 11. Performance / Scale Constraints

| Constraint | Value |
|---|---|
| Max input file size | 500 MB |
| Max rows per run | 1 000 000 |
| Max run time | 10 minutes |
| Memory limit | 512 MB |
| Concurrency | single process (no forking needed) |

---

## 12. Logging

| Level | Destination | When |
|---|---|---|
| DEBUG | STDERR (only if `DEBUG=1`) | `Data::Dumper` of key structures |
| INFO | STDOUT (only if `--verbose`) | progress milestones |
| WARN | STDERR always | skipped rows, retried calls |
| ERROR | error log file + STDERR | fatal conditions before exit |

---

## 13. Additional Notes / Constraints

> Free-form section. Use it for anything not covered above.

- Must run on Perl 5.16 or later
- No database writes — read-only queries only
- Output file must be atomic (write to `.tmp`, then rename)
- Script must be idempotent — safe to re-run on the same input
- Do not use `qw()` for a single value; use a plain string

---

## 14. AI Generation Checklist

> The AI must confirm every item below before delivering the script.

- [ ] `perl_instructions.md` rules applied in full
- [ ] Every variable initialized or guarded with `// default`
- [ ] All complex structures documented with inline comments
- [ ] All subs receive and return refs, never flat lists
- [ ] `unless caller()` guard present so script is loadable by tests
- [ ] `Getopt::Long` + `Pod::Usage` wired up with all flags from Section 3.1
- [ ] Exit codes from Section 4.3 used at every exit point
- [ ] All validation rules from Section 7 implemented
- [ ] All error scenarios from Section 8 handled
- [ ] Test file `t/script_name.t` generated covering all scenarios in Section 10.2
- [ ] `Data::Dumper` debug calls added for every structure in Section 5
- [ ] POD block matches synopsis, options, and description from this file
