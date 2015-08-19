The monk license scanner is a fulltext license scanner searching for any license text contained in the license-ref table.

In addition to the detected license it produces a full diff output to see differences of the texts if the match is not 100%.

monk is a full text license scanner.

Its purpose is to look for occurrences of reference license texts in the given files.

## SCHEDULER MODE

When started by the fossology scheduler, monk tries to match files in the fossology repo.

The result is written in the database and can be accessed from the fossology web interface.

## CLI MODE

When run in command line mode it expects filenames as arguments and tries to match them against all the licenses, it then prints a line for each found file/license pair.

Note that this mode still requires a connection to the regular fossology database, as it needs to retrieve all the license reference texts.

To change the path of the database configuration file use the -c option to point to your local fossology installation (by default in /usr/local/etc/fossology/ or as configured at compilation).

At the time of this writing monk supports the following options:

```
Usage: /usr/local/share/fossology/monk/agent/monk [options] -- [file [file [...]]
  -h   :: help (print this message), then exit.
  -c   :: specify the directory for the system configuration.
  -v   :: verbose output.
  file :: if a file print the licenses detected.
  -V   :: print the version info, then exit.
```

If you use the -v option you will also get output for files which do not match

Tip: if you want to recursively scan a folder use find, for example

```
find /directory/to/scan/ -type f -exec /path/to/fossology/monk/agent/monk '{}' +
```

### What is a match for monk?

When monk scans a file it compares it with all the reference text contained in the fossology database.

The comparison is done word-by-word, ignoring all whitespace between each word.

```
"this is a sentence" = "this  is a <tab>  sentence" 
```

N.B. Work is in progress to conform monk to the specifications of SPDX.

The rules that follow describe some key differences, but we intend to improve on them.

No case normalization is performed:

```
"A Sentence With Strange Capital Letters" != "A SENTENCE WITH STRANGE CAPITAL LETTERS" 
```

Commas and punctuation are not discarded, but they are not words on their own.

```
"no comma between these words" != "no comma, between these words" 
"a comma, between these words" != "a comma , between these words" 
```

There is no special handling of "(c)" or of quotes:

```
"(c) of 'Fossology'" != "Copyright of ''Fossology''" 
```

Programming language specific comment delimiters are not considered

```
"* This is a line of a license inside a source file" != "// This is a line of a license inside a source file" 
```

### Full

```
./monk ../agent_tests/testlicenses/expectedFull/Apache-*
found full match between "../agent_tests/testlicenses/expectedFull/Apache-1.1" and "Apache-1.1" (rf_pk=221); matched: 0+2825
found full match between "../agent_tests/testlicenses/expectedFull/Apache-2.0" and "Apache-2.0" (rf_pk=213); matched: 0+10272
```

in case of a complete match ('full 'match') between the file and a license text, monk prints the position in the text where the match was found.

The format is 'matched: startPosition+length' the unit of measure is 1-byte characters

### Diff

If some words are changed monk still finds a match, but it advertises it as a 'diff match' with a percentual which depends on the extent of the changes.

```
./monk ../agent_tests/testlicenses/expectedDiff/GPL-1.0,biggerremove ../agent_tests/testlicenses/expectedDiff/GPL-1.0,biggeraddition 
found diff match between "../agent_tests/testlicenses/expectedDiff/GPL-1.0,biggeraddition" and "GPL-1.0" (rf_pk=384); rank 95; diffs: {t[20+6025] M0 s[20+6143], t[6047+709] M+ s[6167], t[6759+6583] M0 s[6167+6712]}
found diff match between "../agent_tests/testlicenses/expectedDiff/GPL-1.0,biggerremove" and "GPL-1.0" (rf_pk=384); rank 98; diffs: {t[20+2489] M0 s[20+2540], t[2511] M- s[2566+201], t[2511+9917] M0 s[2769+10110]}
```

In this case monk prints an array describing the differences between the file and the license.

The format is 'diff: {diff1, ..., diffN}' and each difference is encoded as follows:

* the numbers in the square brackets encode the position: startPosition+length (1-byte characters)

* if the length is not relevant only the position is encoded as [startPosition]

* t stands for 'text' (the input file), s stands for 'searched' (the reference license which matched)

* the type of difference is encoded by

*   M0: text that is equal to the reference text
   M-: text that is in the reference but not in the file (removed text)
   M+: text that is not in the reference but is in the file (added text)
   MR: text replaced

So in the example:

```
't[2511+9917] M0 s[2769+10110]' means
  t[2511+9917]   =  in the file the 9917 characters after character 2511
  M0             =  are equals to
  s[2769+10110]  =  the 10110 characters after character 2769 in the reference license
```

Note that whitespace is counted, but is ignored in the comparison. So this means that the reference license here has 193 whitespace characters more than the text.

```
't[2511] M- s[2566+201]' means
   t[2511]       =  in the file at position 2511
   M-            =  from file are missing
   s[2566+201]   =  the 201 characters after character 2566 in the reference license

't[6047+709] M+ s[6167]' means
  t[6047+709]    =  in the file the 709 characters after character 6079
  M+             =  are added
  s[6167]        =  at position 6167 in the reference license
```

### Text Overlap

Since April there is a filtering of overlapping text match results

monk/agent/match.c:73 finds all matches i nthe database

monk/agent/match.c:57 filtering and dropping of submatches

monk/agent/match.c:291 find a supermatch by comapring two of these

Example (every single character is a token):

* Text = abcdefghij
* License A = abcdxfyhij
* License B = cdxf
* Match MA = abcdefghij
* Match MB = cdef

So the Match MA contains Match MB, but MA is <100%.
The licenses do not fulfil  monk/agent/match.c:280 licensesCanNotOverlap-Condition, because License A contains the License B.

So, for this example, the ranking is not considered:
rankMA= 8/12 > 3/5 = rankMB *not* considered.

Therefore a match smaller can still exists (although it might be superfluous).

Note anopther example on the ranking. 

Another example, but without tokens e and x would result in:

rankMA'=8/10<3/3=rankMB'. 

As done in the bSAM ranking, the Jaccard could have a convex function where the result is multiplied with the length of the mathcing area - so longer matches get more weight than shorter matches.  For example:

rankMA° = 9 * (8/10)^t > 3 * (3/3)^t = rankMB° for t=4.

These changes are under construction and might change.