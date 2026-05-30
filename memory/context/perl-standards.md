# Perl Coding Standards

**Source file:** `/Users/heshamyousef/Downloads/perl_instructions.md`
**Always load this file before writing any Perl code.**

## Core Pragmas (Every script/module — no exceptions)

```perl
use strict;
use warnings;
use diagnostics;
use Data::Dumper;

local $Data::Dumper::Sortkeys = 1;
local $Data::Dumper::Indent   = 1;
local $Data::Dumper::Deepcopy = 1;
```

## Naming Conventions
- Variables: `$snake_case`, `@arrays_plural`, `%hashes_plural`
- Constants: `ALL_CAPS` via `Readonly`
- Subs: `verb_noun()` (e.g. `get_user()`, `parse_config()`)
- No single-letter vars except loop iterators

## Variable Declaration
- Always `my` (lexical), one per line, close to first use

## Subroutines
- Single responsibility
- Unpack and validate `@_` at the top
- Use `croak`/`confess` from `Carp`

## Error Handling
- `eval { ... }` + `if (my $error = $@) { ... }`
- Three-argument `open` with `or die`
- Check system call exit codes

## Constants
```perl
use Readonly;
Readonly my $MAX_RETRIES => 3;
```

## Debugging
```perl
my $DEBUG = $ENV{DEBUG} // 0;
sub debug_dump {
    my ($label, $data) = @_;
    return unless $DEBUG;
    warn "$label:\n" . Dumper($data);
}
```
Run with: `DEBUG=1 perl myscript.pl`

## Testability
- `main() unless caller()` in every script
- Logic lives in modules (`lib/MyApp/`), not top-level
- Every module has `t/module.t` using `Test::More`
- Tests cover: happy path, edge cases, error conditions, boundaries

## POD Documentation
Required in every script: `NAME`, `SYNOPSIS`, `OPTIONS`, `DESCRIPTION`

## Pre-submit Checklist
- [ ] `use strict`, `use warnings`, `use diagnostics`
- [ ] `use Data::Dumper` with sort/indent config
- [ ] Three-argument `open` with error checks
- [ ] `eval` blocks check `$@` immediately
- [ ] No bare literals — named constants only
- [ ] All subs validate arguments
- [ ] `unless caller()` guard present
- [ ] `t/module.t` test file exists
- [ ] `DEBUG=1` triggers Dumper output
- [ ] POD present
