# Ojo (SPDX-License-Identifier scanner)

Ojo finds SPDX license identifiers written in files, for example:

```
SPDX-License-Identifier: GPL-2.0-only OR MIT
```

It is fast and exact, because it only reads what the author declared. It does not look at
license texts; Nomos and Monk do that.

## What it finds

- Lines with `SPDX-License-Identifier:` (also `SPDX-LicenseId:`), with up to five identifiers
  joined by `and`, `or` or `with`.
- Each identifier is matched to a license by short name, ignoring case. `GPL-2.0+` and
  `GPL-2.0-or-later` are treated as the same.
- If FOSSology does not know the identifier, Ojo first looks at the candidate licenses of your
  group, then adds it as a new candidate license.
- An `OR` expression also gives a **Dual-license** finding, so you can see that a choice was
  made.

Ojo results show up in the license browser and the clearing view with the source **ojo**
(scanner key `O`).

## Use it

- **Upload page / Schedule Agents:** tick **Ojo License Analysis**.
- **Decider:** the rule **Scanners matches if Ojo or REUSE.Software findings are no
  contradiction with other findings** concludes files where Ojo agrees with the other scanners.
- **REUSE.Software:** the [[ReSo-(REUSE.Software)]] agent needs Ojo and schedules it
  automatically.
- **REST API:** `"ojo": true` in `analysis`.

## Command line

```console
$ /usr/local/share/fossology/ojo/agent/ojo -J --files myfile.c
$ /usr/local/share/fossology/ojo/agent/ojo -d src/
```

| Option | Meaning |
| --- | --- |
| `--files` | Files to scan (or give them as plain arguments). |
| `-d`, `--directory` | Scan a directory recursively. |
| `-J`, `--json` | JSON output. |
| `-I`, `--ignoreFilesWithMimeType` | Skip files with the MIME types set in Customize. |
| `-c`, `--config` | Configuration directory. |
| `-v` | More output. |

The command line works without the database. It prints the identifiers as written; matching to
FOSSology licenses and adding candidate licenses only happen in scheduled scans.

The CI scanner image (`fossology/fossology:scanner`) also runs Ojo, see
[[FOSSology-scanners-in-CI]].
