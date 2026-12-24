# Browse View

[[img/browse/browse-view.png|alt=Browse View]]




0. You see all folders and all uploads in this view, dependent on your user and the group.

1. This is the overall folder structure. If you choose the root structure, you see all uploads, where you have access within your group.
   If you choose a folder without having the rights you will not see any content.
   All folder can be collapsed or expanded.
   
2. In this column the upload can be searched by name and will be displayed in the column.

3.  Different actions can be performed for the upload:
    * File Browser: jumps to the File Browser view 
    * View: Shows the upload file itself
    * Conf: jumps to the configuration page for an upload.
    * Info: jumps to the Info page for an upload or a file.
    * Compare: jumps to the File Picker to compare 2 uploads 
    * Copyright/Email jumps to the Copyright/Email/URL/author folder
    * Delete: deletes the upload
    * Download: downloads the upload
    * Export CLIXML: exports a CLIXML file with all clearing information (CLI- Component License Information)
    * Export CSV Report (SPDX): exports a csv report with the SPDX structure 
    * Export CycloneDX Report: export all license information in a CycloneDX structure
    * Export DEP5 Report: exports all license information in a DEP5 (Debian5)format 
    * Export Markdown Report: exports the content of the unified report as a Markdown file.
    * Export FOSSology Dump: exports all information as a dump. This is an FOSSology internal format, which will be used to communicate between 2 FOSSology servers to exchange data.
    * Export ReadMe_OSS: Exports a Readme.OSS File with all license clearing information in a text format.
    * Export SPDX RDF report: Exports all License clearing information in an SPDX RDF format: https://spdx.dev/learn/overview/
    * Export SPDX tag - value report: This is a format provided by SPDX project: https://spdx.dev/learn/overview/
    * Export SPDX3.0 JSON / JSON-LD / RDF / tag/value report: the same information in the SPDX 3.0 formats
    * Export Unified Report: Exports all license, copyright and ECC information in word format.
    * Import FOSSology Dump: a dump of another FOSSology instance or an older dump can be uploaded here.
    * Import Report: Decisions and copyright information can be imported from SPDX (RDF), CycloneDX (JSON) or CLIXML reports of any tool, see [[Report-Import]].
    * Licenses: This option jumps directly to the License conclusion page for a file of this upload.
    * Tag: is used for files to track based on tags.
    * History: jumps to the job results of the upload of this package
    * Reuse Compare: compares the upload with the upload its decisions were reused from, see [[Reuse-clearing-with-reuser]]

4. The status of the license clearing can be added and also searched for:
    * Open (standard)
    * In progress
    * Closed
    * Rejected
   The status changed must be managed manually.

5. A comment must be added when changing the status to closed or rejected. Double-click the comment to change it.

6. The main license is added in the view, if any is chosen.

7. Upload date and time is set automatically

8. A user can be assigned to the upload. It is also possible to search for the assigned person. 

9. Different reports can be generated for a specific package (when clicking the checkbox) or for the whole upload:
    * CLIXML Generation: generates a CLI file with all clearing results
    * CycloneDX Generation: generates a CycloneDX file with all clearing results
    * ReadmeOSS_Generation: Generates a Readme file (example) 
    * SPDX2 Generation: Generates a SPDX2 File (example)
    * SPDX3 Generation: Generates a SPDX3 File
   All file creations generate jobs.

When clicking on the Package Name the License View for this package opens.


