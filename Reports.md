# Reports

FOSSology writes the clearing results of an upload into several report formats. A report always
shows the current state: decisions, main licenses, copyrights, obligations and the settings on
the [[Conf Page]].

## Generate a report

**One upload:** in **Browse**, open the action menu of the upload and choose an **Export ...**
entry. FOSSology starts a job. When it is done, **Jobs > My Recent Jobs** shows a
**[Download ...]** link next to the job.

[[img/reports/job-download.png|alt=Report job with download link]]

**Several uploads:** in **Browse**, tick the uploads (or **Whole folder**) and use the buttons
below the table: CLIXML, CycloneDX, ReadMe_OSS, SPDX2 and SPDX3 generation.

**REST API:** `GET /report` with the headers `uploadId` and `reportFormat`, then
`GET /report/{id}` until it answers 200. See [[FOSSology-REST-API]].

## Formats

| Menu entry | REST `reportFormat` | File | Use it for |
| --- | --- | --- | --- |
| Export Unified Report | `unifiedreport` | Word (.docx) | Clearing report for people: licenses, obligations, copyrights, ECC, IPRA, irrelevant files, conf notes. |
| Export Markdown Report | `markdownreport` | Markdown | The same content as the unified report, as text. New in 4.8.0. |
| Export ReadMe_OSS | `readmeoss` | Text | Notice file to ship with your product: licenses, acknowledgements, copyrights. |
| Export SPDX RDF report | `spdx2` | SPDX 2 RDF/XML | Exchange with other tools. |
| Export SPDX tag:value report | `spdx2tv` | SPDX 2 tag-value | Exchange, readable by people. |
| Export CSV report (SPDX) | `spdx2csv` | CSV | Spreadsheets. |
| Export SPDX3.0 JSON report | `spdx3json` | SPDX 3 JSON | Exchange (SPDX 3). New in 4.8.0. |
| Export SPDX3.0 JSON-LD report | `spdx3jsonld` | SPDX 3 JSON-LD | Exchange (SPDX 3). |
| Export SPDX3.0 RDF report | `spdx3rdf` | SPDX 3 RDF/XML | Exchange (SPDX 3); can be imported back. |
| Export SPDX3.0 tag/value report | `spdx3tv` | SPDX 3 tag-value | Exchange, readable by people. |
| Export CycloneDX Report | `cyclonedx` | CycloneDX JSON | SBOM tools. Spec 1.7 by default. |
| Export CLIXML | `clixml` | XML | SW360 and other tools that read CLI XML. |
| Export DEP5 report | `dep5` | Debian copyright | Debian packaging. |
| Export FOSSology Dump | `decisionexporter` | JSON | Move decisions to another FOSSology server (see below). |

## Settings that change the reports

All of them are on the [[Conf Page]] of the upload.

[[img/reports/conf-page.png|alt=Conf page]]

- **Report Settings:** reviewer, department, component, version, release date, purl
  (component id), general assessment, notes. They go into the unified and Markdown reports;
  version, release date, purl and general assessment also go into the SPDX package.
- **Obligations in Unified Report:** you can exclude licenses from an obligation.
- **SPDX Report Settings:** license comments, ignore files without information, and **Enable
  OSSelot export**.
- **CycloneDX Report Settings:** license comments, ignore files without information, OSSelot
  export, custom tag namespace and spec version. The defaults come from your user settings
  (**Admin > Users > Edit User Account**).
- **CLIXML / Unified Report Heading:** rename or switch off sections.

### OSSelot export

[OSSelot](https://www.osselot.org/) shares curated clearing data. With **Enable OSSelot export**
on, SPDX and ReadMe_OSS exports write custom licenses as `LicenseRef-<ShortName>`, the ReadMe_OSS
drops the `LicenseRef-` prefixes, and every license text is included. CycloneDX has its own
switch. Turn it on when you prepare data for OSSelot.

## Import reports

You can load results from a report back into an upload: **Upload > Import Report**. See
[[Report-Import]]. FOSSology Dumps are loaded with **Upload > Import FOSSology Dump**.

## Download access

Who may download the uploaded sources is set in **Admin > Customize** ("Access rights required
to download source code").
