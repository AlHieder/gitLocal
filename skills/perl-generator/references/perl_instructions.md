Perl Coding Instructions
Load this file before writing any Perl code. All scripts must conform to these standards.


________________


Core Pragmas (Always Required)
Every script must begin with these lines — no exceptions:


use strict;


use warnings;


use diagnostics;         # verbose error explanations during development


use Data::Dumper;        # for debugging and inspecting data structures


Configure Data::Dumper at the top of every script:


local $Data::Dumper::Sortkeys  = 1;


local $Data::Dumper::Indent    = 1;


local $Data::Dumper::Deepcopy  = 1;


________________


Best Practices (Conway's Perl Best Practices)
Naming Conventions
* Variables: $snake_case, @arrays_plural, %hashes_plural
* Constants: ALL_CAPS via use constant or Readonly
* Subroutines: verb_noun() — e.g., get_user(), parse_config()
* Avoid single-letter variables except loop iterators ($i, $j)


use Readonly;


Readonly my $MAX_RETRIES => 3;


Readonly my $DEFAULT_TIMEOUT => 30;
Variable Declaration
* Always declare with my (lexical scope); never use globals unless unavoidable
* Declare variables as close to first use as possible
* One variable declaration per line


# Good


my $user_name  = 'hesham';


my $user_email = 'user@example.com';


# Bad


my ($a, $b, $c) = (1, 2, 3);  # avoid multi-assign for unrelated vars
Avoiding Uninitialized Variable Warnings
use warnings surfaces uninitialized variable use — never silence this warning; fix the root cause instead.


Always use // (defined-or) to provide safe defaults:


# Bad — may trigger "Use of uninitialized value" warning


my $name = $user->{name};


print "Hello, $name\n";


# Good — guaranteed defined value


my $name = $user->{name} // 'Unknown';


print "Hello, $name\n";


Guard every variable before use:


# Scalar — defined-or default


my $timeout = $config{timeout} // $DEFAULT_TIMEOUT;


# Array — check before iterating


if ( defined $results_ref && ref $results_ref eq 'ARRAY' && @{$results_ref} ) {


    for my $item ( @{$results_ref} ) {


        # safe to use $item here


    }


}


# Hash — check key existence before access


if ( exists $record{address} && defined $record{address} ) {


    my $city = $record{address}{city} // 'N/A';


}


Subroutine return values — always check before use:


my $value = get_value();        # might return undef


if ( !defined $value ) {


    warn "get_value() returned undef — skipping\n";


    next;  # or return, or die depending on context


}


Hash slice / array element access — test existence first:


# Bad


my $zip = $data{address}{zip};   # autovivifies and may warn


# Good


my $zip = exists $data{address}


    ? ( $data{address}{zip} // 'N/A' )


    : 'N/A';


String operations — never interpolate potentially undef vars:


# Bad


my $msg = "User: $user_name, Role: $role";   # warns if either is undef


# Good


my $safe_name = $user_name // '<no name>';


my $safe_role = $role      // '<no role>';


my $msg = "User: $safe_name, Role: $safe_role";


Chained method/hash calls — use intermediate checks:


# Bad — any undef in the chain warns


my $city = $obj->address->city;


# Good


my $city = 'Unknown';


if ( defined $obj && defined $obj->address ) {


    $city = $obj->address->city // 'Unknown';


}


________________


Subroutines
* Every subroutine must have a clear single responsibility
* Validate all arguments at the top of the sub
* Use @_ unpacking explicitly — never rely on positional magic


sub get_user_record {


    my ($dbh, $user_id) = @_;


    die "get_user_record: dbh is required\n"     unless defined $dbh;


    die "get_user_record: user_id is required\n" unless defined $user_id;


    # ... implementation


}
Magic Numbers and Strings
Never use bare numbers or strings; use named constants:


use Readonly;


Readonly my $HTTP_OK        => 200;


Readonly my $HTTP_NOT_FOUND => 404;


Readonly my $MAX_ITEMS      => 100;


________________


Error Handling
eval / die Pattern
Wrap all risky operations in eval blocks:


my $result = eval {


    open my $fh, '<', $filename


        or die "Cannot open '$filename': $!\n";


    # ... operations


    close $fh or die "Cannot close '$filename': $!\n";


    1;  # explicit success return


};


if ( my $error = $@ ) {


    warn "Operation failed: $error";


    # handle or re-throw


}
File I/O
Always use the three-argument form of open and check the return:


open my $fh, '<', $input_file


    or die "Cannot open '$input_file' for reading: $!\n";


open my $out_fh, '>', $output_file


    or die "Cannot open '$output_file' for writing: $!\n";


close $fh     or warn "Cannot close input file: $!\n";


close $out_fh or warn "Cannot close output file: $!\n";
System Calls
my $exit_code = system($command);


if ( $exit_code != 0 ) {


    die "Command '$command' failed with exit code $exit_code\n";


}
Regex
Always check regex success where the result matters:


if ( $string =~ m{ (\d{4}) - (\d{2}) - (\d{2}) }xms ) {


    my ($year, $month, $day) = ($1, $2, $3);


}


else {


    warn "String '$string' does not match expected date format\n";


}


Use /x for readability, /m for multi-line, /s for dot-matches-newline by default.


________________


Complex Data Structures
References — the Foundation
Always use references for nested structures. Never pass arrays/hashes by value to subs:


my @list  = (1, 2, 3);


my %map   = ( a => 1, b => 2 );


my $aref  = \@list;       # array reference


my $href  = \%map;        # hash reference


my $sref  = \&my_sub;     # code reference


# Anonymous constructors (preferred for nested data)


my $aref2 = [ 1, 2, 3 ];


my $href2 = { a => 1, b => 2 };
Dereferencing — use block syntax always
# Scalars from refs


my $first  = $aref->[0];        # array element


my $val    = $href->{key};      # hash value


# Full dereference (block form — always prefer this)


my @copy   = @{ $aref };        # array from ref


my %copy   = %{ $href };        # hash from ref


my @keys   = keys %{ $href };   # hash keys from ref


# Avoid ambiguous sigil form


my @bad  = @$aref;              # works but less readable


my @good = @{ $aref };          # preferred
Nested Structures — HoH, AoH, HoA, AoA
# Hash of Hashes (HoH) — most common for records


my %users = (


    hesham => { role => 'admin',  email => 'h@example.com', active => 1 },


    jane   => { role => 'viewer', email => 'j@example.com', active => 0 },


);


# Access


my $role  = $users{hesham}{role};                    # 'admin'


my $email = $users{hesham}{email} // 'no email';     # safe access


# Iterate HoH


for my $username ( sort keys %users ) {


    my $rec = $users{$username};                     # local ref for clarity


    next unless $rec->{active};


    printf "%-12s %s\n", $username, $rec->{email} // 'N/A';


}


# Array of Hashes (AoH) — ordered list of records


my @records = (


    { id => 1, name => 'Alpha', score => 95 },


    { id => 2, name => 'Beta',  score => 82 },


);


# Access


my $first_name = $records[0]{name};


# Iterate AoH


for my $rec ( @records ) {


    printf "ID %-4d %-10s score=%d\n",


        $rec->{id}    // 0,


        $rec->{name}  // 'N/A',


        $rec->{score} // 0;


}


# Hash of Arrays (HoA) — grouped lists


my %tags_by_user = (


    hesham => [qw( perl admin devops )],


    jane   => [qw( perl viewer )],


);


# Access


my $first_tag = $tags_by_user{hesham}[0];            # 'perl'


my @all_tags  = @{ $tags_by_user{hesham} // [] };    # safe deref


# Array of Arrays (AoA) — matrix / table


my @matrix = (


    [ 1, 2, 3 ],


    [ 4, 5, 6 ],


);


my $cell = $matrix[1][2];    # 6
Building Nested Structures Safely
# Accumulate AoH from a loop


my @results;


while ( my $row = $sth->fetchrow_hashref ) {


    push @results, {


        id    => $row->{id}    // 0,


        name  => $row->{name}  // 'Unknown',


        score => $row->{score} // 0,


    };


}


# Build HoH incrementally — check before nesting


my %index;


for my $rec ( @results ) {


    my $key = $rec->{name} // next;          # skip undef keys


    $index{ $key } = $rec;


}


# Group into HoA safely


my %grouped;


for my $rec ( @results ) {


    my $category = $rec->{category} // 'uncategorized';


    push @{ $grouped{$category} }, $rec;    # autovivification is intentional here


}
Avoiding Autovivification Pitfalls
Autovivification silently creates empty structures — test existence first:


# Bad — autovivifies $data{user} even if you only meant to check


if ( $data{user}{role} eq 'admin' ) { ... }   # creates $data{user} = {}


# Good — check existence before diving in


if (   exists $data{user}


    && defined $data{user}{role}


    && $data{user}{role} eq 'admin' )


{


    # safe


}
Passing Complex Structures to Subroutines
Always pass and receive by reference:


sub process_records {


    my ($records_ref, $options_ref) = @_;


    croak "process_records: records_ref must be ARRAY ref"


        unless ref $records_ref eq 'ARRAY';


    croak "process_records: options_ref must be HASH ref"


        unless ref $options_ref eq 'HASH';


    my $limit = $options_ref->{limit} // 100;


    my @output;


    for my $rec ( @{$records_ref} ) {


        next unless defined $rec && ref $rec eq 'HASH';


        push @output, {


            id    => $rec->{id}   // 0,


            label => $rec->{name} // 'N/A',


        };


        last if @output >= $limit;


    }


    return \@output;   # always return ref, not list


}


# Call site


my $processed = process_records( \@records, { limit => 50 } );
Inspecting Complex Structures
Always use Data::Dumper to verify structure during development:


debug_dump( 'users HoH',      \%users );


debug_dump( 'records AoH',    \@records );


debug_dump( 'grouped HoA',    \%grouped );


debug_dump( 'process output', $processed );


________________


Debugging with Data::Dumper
Use Dumper() liberally during development; wrap in a debug flag for production:


my $DEBUG = $ENV{DEBUG} // 0;


sub debug_dump {


    my ($label, $data) = @_;


    return unless $DEBUG;


    warn "$label:\n" . Dumper($data);


}


# Usage


debug_dump( 'User record', $user_ref );


debug_dump( 'Config hash', \%config );


Run with debugging enabled:


DEBUG=1 perl myscript.pl


________________


Testability
Structure Scripts for Testability
Separate logic from execution. Never put business logic at the top level:


# myscript.pl — entry point only


use strict;


use warnings;


use MyApp::Core;


exit MyApp::Core::run(\@ARGV) unless caller();  # skip run() when loaded by tests


1;


# lib/MyApp/Core.pm — testable logic lives here


package MyApp::Core;


use strict;


use warnings;


use Data::Dumper;


use Exporter 'import';


our @EXPORT_OK = qw( run parse_input process_data format_output );


sub run {


    my ($args_ref) = @_;


    # orchestrate calls to other subs


    return 0;  # exit code


}


1;
Write Tests with Test::More
Every module must have a corresponding test file:


# t/core.t


use strict;


use warnings;


use Test::More tests => 5;


use Data::Dumper;


use_ok('MyApp::Core');


# Test individual functions


subtest 'parse_input' => sub {


    my $result = MyApp::Core::parse_input('valid input');


    ok( defined $result,             'parse_input returns a value' );


    is( ref $result, 'HASH',         'parse_input returns a hash ref' );


    is( $result->{status}, 'ok',     'status is ok' );


    warn "parse_input result:\n" . Dumper($result) if $ENV{DEBUG};


};


subtest 'error handling' => sub {


    my $bad = eval { MyApp::Core::parse_input(undef) };


    ok( $@, 'parse_input dies on undef input' );


    like( $@, qr/required/i, 'error message mentions required' );


};


Run tests:


prove -lv t/


# or with debug output:


DEBUG=1 prove -lv t/core.t
Test Checklist
Every module test file must cover:


* Normal/happy-path behavior
* Edge cases (empty input, undef, zero, empty string)
* Error conditions (invalid input, missing required args)
* Boundary values


________________


Module Structure Template
Use this layout for every .pm file:


package MyApp::ModuleName;


use strict;


use warnings;


use diagnostics;


use Data::Dumper;


use Carp qw( croak confess carp );


use Exporter 'import';


our $VERSION   = '1.00';


our @EXPORT_OK = qw( public_function_one public_function_two );


#----------------------------------------------------------------------


# Public interface


#----------------------------------------------------------------------


sub public_function_one {


    my ($arg1, $arg2) = @_;


    croak "public_function_one: arg1 is required" unless defined $arg1;


    my $result = _private_helper($arg1, $arg2);


    return $result;


}


#----------------------------------------------------------------------


# Private helpers (prefix with _)


#----------------------------------------------------------------------


sub _private_helper {


    my ($val, $extra) = @_;


    # implementation


    return $val;


}


1;  # modules must return true


________________


Script Template
Use this layout for every standalone .pl script:


#!/usr/bin/env perl


use strict;


use warnings;


use diagnostics;


use Data::Dumper;


use Getopt::Long;


use Pod::Usage;


use Carp qw( croak carp );


#----------------------------------------------------------------------


# Configuration


#----------------------------------------------------------------------


local $Data::Dumper::Sortkeys = 1;


local $Data::Dumper::Indent   = 1;


my $DEBUG   = $ENV{DEBUG} // 0;


my $VERBOSE = 0;


#----------------------------------------------------------------------


# Argument parsing


#----------------------------------------------------------------------


GetOptions(


    'verbose|v' => \$VERBOSE,


    'help|h'    => sub { pod2usage(1) },


    'man'       => sub { pod2usage( -exitval => 0, -verbose => 2 ) },


) or pod2usage(2);


#----------------------------------------------------------------------


# Main


#----------------------------------------------------------------------


main() unless caller();


sub main {


    my $result = eval { run_logic() };


    if ( my $error = $@ ) {


        die "Fatal error: $error\n";


    }


    warn "Result:\n" . Dumper($result) if $DEBUG;


    return 0;


}


sub run_logic {


    # ... your logic here


}


#----------------------------------------------------------------------


__END__


=head1 NAME


script.pl - Brief description


=head1 SYNOPSIS


  perl script.pl [--verbose] [--help]


=head1 OPTIONS


=over 4


=item B<--verbose>   Enable verbose output


=item B<--help>      Show this help


=back


=head1 DESCRIPTION


Full description here.


=cut


________________


Quick Reference Checklist
Before submitting any Perl code, verify:


* use strict, use warnings, use diagnostics at the top
* use Data::Dumper with sort/indent config
* All open() calls use three-argument form and check for errors
* All eval blocks check $@ immediately after
* No bare number/string literals — use named constants
* All subroutines validate their arguments
* Script is skippable by tests via unless caller()
* Corresponding t/module.t test file exists
* DEBUG=1 flag triggers Data::Dumper output
* POD documentation present for scripts and public subs
* Every variable guarded with // default before use — no uninitialized warnings
* exists checked before hash key access in nested structures
* All sub arguments validated for correct ref type (ref $x eq 'ARRAY' etc.)
* Subroutines receive/return complex structures as references, never flat lists
* Autovivification only where intentional; existence checked elsewhere
* Data::Dumper call added after building every non-trivial data structure