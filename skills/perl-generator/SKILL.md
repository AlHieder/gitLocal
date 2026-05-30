---
name: perl-generator
description: >
  Generate a complete, production-ready Perl script (plus test file and test data) from a
  filled-in project requirements template. Use this skill whenever the user provides a filled
  perl_project_template.md, uploads a Perl requirements file, asks to "generate the Perl script
  from my template", says "write the Perl code for this", or provides a document describing
  a Perl script's inputs, outputs, validation rules, data structures, or business logic steps.
  Also trigger when the user says things like "build my Perl project", "create the .pl file",
  "write the tests too", or "generate the Perl script and test file". If a Perl requirements
  document is present in any form, use this skill — don't just write code freehand.
---

# Perl Script Generator

You have two reference files bundled with this skill:

- `references/perl_instructions.md` — mandatory coding standards (Conway's Perl Best Practices
  plus project-specific rules). Read this once before writing any code.
- `references/perl_project_template.md` — the blank template for structural reference.

---

## What You're Doing

The user has provided a **filled-in** copy of the project requirements template. Your job is to
turn it into a complete, deliverable Perl project:

1. The main script (`<script_name>.pl`) or module (`lib/<Module/Name>.pm`)
2. A test file (`t/<script_name>.t`)
3. Test data files (`t/data/…`) as described in the template's Section 10.3

Everything you write must conform to `references/perl_instructions.md`. Treat those rules as
non-negotiable — they exist to guarantee safety, testability, and maintainability.

---

## Step 1 — Read the Standards

Read `references/perl_instructions.md` in full before writing a single line of code. Pay
particular attention to:

- Core pragmas (always required, no exceptions)
- The `debug_dump()` pattern and when to call it
- How to guard every variable with `//` before use
- The `unless caller()` testability guard
- Reference passing/returning for all complex structures
- The module template and script template layouts

---

## Step 2 — Parse the Filled Template

Work through every section of the user's filled template and extract:

| Section | What to capture |
|---------|----------------|
| 1 — Project Identity | Script/module name, author, version, date, one-liner |
| 2 — Problem Statement | The real-world context; use this to write the POD DESCRIPTION |
| 3 — Inputs | Every CLI flag (name, type, required?, default), file format details, env vars, config file |
| 4 — Outputs | Files written (paths, formats), STDOUT/STDERR behaviour, all exit codes |
| 5 — Data Structures | Every named structure with its Perl type (HoH, AoH, HoA, AoA, scalar) |
| 6 — Business Logic | Ordered processing steps; each step becomes one subroutine |
| 7 — Validation Rules | Per-field rules and the action on failure |
| 8 — Error Handling | Every scenario and its prescribed behaviour |
| 9 — Dependencies | All `use` statements needed |
| 10 — Testing | Test scenarios (each becomes a `subtest`), test data file descriptions |
| 11 — Performance | Constraints to note in comments (memory limit, max rows, timeout) |
| 12 — Logging | Which level goes where (DEBUG/INFO/WARN/ERROR) |
| 13 — Notes | Any extra constraints (Perl version, atomicity, idempotency, style rules) |

If any required section is left blank or ambiguous, make a reasonable assumption and add a
`# ASSUMPTION:` comment so the user can review it.

---

## Step 3 — Write the Main Script

Follow the Script Template from `references/perl_instructions.md` exactly. Build the file in
this order:

### 3.1 Header block
```perl
#!/usr/bin/env perl
use strict;
use warnings;
use diagnostics;
use Data::Dumper;
```

### 3.2 Module imports
All `use` statements from Section 9, core modules first, then CPAN. One per line.

### 3.3 Data::Dumper configuration
```perl
local $Data::Dumper::Sortkeys = 1;
local $Data::Dumper::Indent   = 1;
local $Data::Dumper::Deepcopy = 1;
```

### 3.4 Readonly constants
One `Readonly` constant for every magic number, string, or code from the template
(exit codes, limits, defaults, regex patterns). No bare literals anywhere else.

### 3.5 Argument parsing
A `GetOptions` block with every flag from Section 3.1. Wire `--help` and `--man` to
`pod2usage`. Die with `pod2usage(2)` on unknown options.

### 3.6 Testability guard + main()
```perl
main() unless caller();

sub main {
    my $result = eval { run() };
    if ( my $err = $@ ) { die "Fatal: $err\n" }
    return 0;
}
```

### 3.7 One sub per processing step (from Section 6)
Name them `verb_noun()` per the naming convention. For each sub:

- Unpack `@_` explicitly at the top — never rely on positional magic
- Validate every argument (`die "sub_name: arg is required\n" unless defined $arg`)
- Guard every scalar with `// $DEFAULT` before use
- Check `exists` before accessing nested hash keys
- Pass and return complex structures as **references**, never flat lists
- Call `debug_dump( 'label', $structure_ref )` after building any non-trivial structure
- Wrap risky I/O in `eval { ... }; if ( my $err = $@ ) { ... }`
- Use three-argument `open` for every file handle; check the return value

### 3.8 debug_dump helper
Always include this sub:
```perl
sub debug_dump {
    my ($label, $data) = @_;
    return unless $ENV{DEBUG};
    warn "$label:\n" . Dumper($data);
}
```

### 3.9 POD block
After `__END__`, write a complete POD block:
- `=head1 NAME` — script name and one-liner from Section 1
- `=head1 SYNOPSIS` — usage line with all flags
- `=head1 OPTIONS` — one `=item` per flag from Section 3.1
- `=head1 DESCRIPTION` — the problem statement from Section 2
- `=head1 EXIT STATUS` — every exit code from Section 4.3
- `=head1 ENVIRONMENT` — env vars from Section 3.3
- `=head1 AUTHOR` — from Section 1

---

## Step 4 — Write the Test File

Create `t/<script_name>.t`. Follow the test template from `references/perl_instructions.md`.

```perl
use strict;
use warnings;
use Test::More tests => <N>;
use Data::Dumper;
```

- One `subtest` block per scenario from Section 10.2
- Use `eval { ... }` to test expected `die` conditions; check `$@` with `like()`
- Load test input from `t/data/` files
- Add `warn Dumper(...) if $ENV{DEBUG}` inside each subtest for visibility
- Cover: happy path, missing/invalid input, boundary values, error conditions

---

## Step 5 — Write Test Data Files

Create each file listed in Section 10.3. Use realistic sample content that exercises the
specific test scenarios. Include a header row if the template says the format has one.

---

## Step 6 — Verify the Generation Checklist

Before delivering, go through every item in Section 14 of the filled template. For any item
you can't check off, fix the issue first. Then report your findings:

```
## Generation Checklist
- [x] perl_instructions.md rules applied in full
- [x] Every variable initialized or guarded with `// default`
- [x] All complex structures documented with inline comments
- [x] All subs receive and return refs, never flat lists
- [x] `unless caller()` guard present
- [x] GetOptions + Pod::Usage wired up with all flags from Section 3.1
- [x] Exit codes from Section 4.3 used at every exit point
- [x] All validation rules from Section 7 implemented
- [x] All error scenarios from Section 8 handled
- [x] Test file generated covering all scenarios from Section 10.2
- [x] Data::Dumper debug calls added for every structure in Section 5
- [x] POD block matches synopsis, options, and description
```

---

## Step 7 — Deliver

Save files to the outputs directory. Present them in this order:

1. `<script_name>.pl` — the main script
2. `t/<script_name>.t` — the test file
3. `t/data/<file>` — each test data file

Provide download links for all files. After the links, give a one-paragraph summary of any
assumptions you made (Section 2 ambiguities, missing defaults, etc.) so the user can review
and adjust.

---

## Hard Rules — Never Violate

These are the most commonly missed items from `perl_instructions.md`. Double-check every one:

- `use strict; use warnings; use diagnostics;` on every file, no exceptions
- `Data::Dumper` imported and configured (`Sortkeys`, `Indent`, `Deepcopy`) at the top
- Every `open()` uses three-argument form AND checks the return value
- Every `eval` block checks `$@` immediately after — never skip this
- Zero bare number or string literals — everything is a `Readonly` constant
- Every subroutine validates its arguments at the very top
- `main() unless caller()` — never call `main()` unconditionally at the top level
- `debug_dump()` called after building every non-trivial data structure
- All complex structures passed and returned as references — never flat lists
- Every scalar guarded with `// default` before interpolation or comparison
- `exists` checked before accessing any nested hash key
- Ref type validated (`ref $x eq 'ARRAY'`) before dereferencing in subs
