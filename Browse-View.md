# Browse View

![Browse View](https://github.com/fossology/fossology/assets/9692764/ed11339c-770b-4333-8073-02d9a85a6716)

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
    * Export FOSSology Dump: exports all information as a dump. This is an FOSSology internal format, which will be used to communicate between 2 FOSSology servers to exchange data.
    * Export ReadMe_OSS: Exports a Readme.OSS File with all license clearing information in a text format.
    * Export SPDX RDF report: Exports all License clearing information in an SPDX RDF format: https://spdx.dev/learn/overview/
    * Export SPDX tag - value report: This is a format provided by SPDX project: https://spdx.dev/learn/overview/
    * Export Unified Report: Exports all license, copyright and ECC information in word format.
    * Import FOSSology Dump: a dump of another FOSSology instance or an older dump can be uploaded here.
    * Import Report: Decisions and copyright information can be imported, using RDF file format from any tool.
    * Licenses: This option jumps directly to the License conclusion page for a file of this upload.
    * Tag: is used for files to track based on tags.
    * History: jumps to the job results of the upload of this package

4. The status of the license clearing can be added and also searched for:
    * Open (standard)
    * In progress
    * Closed
    * Rejected
   The status changed must be managed manually.

5. Comment must be added when changing the status

6. The main license is added in the view, if any is chosen.

7. Upload date and time is set automatically

8. A person (email address) can be assigned to the upload. It is also possible to search for the assigned person. 

9. Different reports can be generated for a specific package (when clicking the checkbox) or for the whole upload:
    * CLIXML Generation: generates a CLI file with all clearing results
    * CycloneDX Generation: generates a CycloneDX file with all clearing results
    * ReadmeOSS_Generation: Generates a Readme file (example) 
    * SPDX2 Generation: Generates a SPDX2 File (example)
   All file creations generate jobs.

When clicking on the Package Name the License View for this package opens.


