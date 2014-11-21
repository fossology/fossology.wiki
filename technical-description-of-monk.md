These is a summary of the steps followed by monk when looking for licenses.

## Database Connection

Monk establishes a database connection through fo_scheduler_connect_dbMan(), this (as usual for other agents) also handles the initiation of the scheduler interface protocol if appropriate (--scheduler_start cli option).

## License Tokenizing

all the available license reference text are read from license_ref and tokenized.

They are then stored in an array of [struct License].

From this point on the array is read-only and reused for each scanned file.

## File Scanning

filenames are read from the command line (CLI mode) or from the database using the uploadId provided by the scheduler.

In this phase monk runs with multiple threads, each taking care of a file at a time and trying to match it using the shared array of licenses.

## File Contents Tokenization

the contents of the file are tokenized to an array of tokens.

## Match Finding

each thread loops over the licenses and compares its reference text with the file tokens.

Either all the license tokens are contiguously found inside the file ('full match') or there are some differences.

## Diff Finding

The process starts when the first token of the license in found in a position inside the file, from there on tokens are compared.

Every time that monk finds a difference between the text and the reference it tries to find the next series of tokens that is again equal.

The two parameters monk.h:MAX_ALLOWED_DIFF_LENGTH and monk.h:MIN_TRAILING_MATCHES govern this process.

The former is the maximum number of tokens that can be jumped on either side (combined) before monk decides that the current match is negative and tries with the next one.

The latter is the minimum number of consecutive equal tokens needed to decide that the current difference finishes there, so monk can continue trying to match the following tokens.

If the last token of the license is found it declares the match positive and it is saved for the next stage.

If the end of the file is not reached a new match is tried starting from one token after the first of the current attempt.

## Matches Ranking

Each diff match is classified according to the Jaccard Index: rank = #{matched} / (#{added} + #{removed} + #{matched})

Full matches have all the same rank, higher than that of any diff match.

Matches with a rank lower than monk.h:MIN_ALLOWED_RANK will be automatically discarded.

## Matches Filtering

During the previous scan phase all the positive matches were collected inside an array.

When matches with all the reference license have been tried, the array is analysed and monk decides which results are important and which match must be discarded.

The rule for deciding the matches to keep is:

for each pair of matches which are contained one in the other, only that with the bigger rank is kept.

This is the strategy to obtain a group of matches with this property:

* divide the matches in ordered groups in which the first element contains all the other matches in the same group.

* for each group: if the match with the biggest rank is the first, keep only the first, otherwise discard the first and recursively analyse the current group.

## Print/Save Result

In scheduler mode results are saved in the database. Each match is saved in license_file and the primary key is used to link this information to the information about the differences, which is saved in the highlight table.

The database scheme used to store this information is described in the [database model documentation](http://www.fossology.org/projects/fossology/wiki/DbManager-c).

In command line mode the results are printed to stdout, according to the format described in the [user documentation](http://www.fossology.org/projects/fossology/wiki/Monk).