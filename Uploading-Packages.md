# General Instructions

[[img/upload/instructions.png|alt=instructions-upload]]
Please check also the agent User documentation to better understand the different agents: https://github.com/fossology/fossology/wiki/Agent


# 1. Uploading a file

[[img/upload/upload-file.png|alt=upload-file]]


## 1.0 Rights
Every upload stored in a specific group and the rights are managed per group.
So please make sure that you have sufficient rights for your planned use case.
Please see [Access Control](https://github.com/fossology/fossology/wiki/Access-Control)

The maximal allowed file size is shown on the page. It is set in the PHP configuration of the server (700 MB on a default install).

## 1.1 Select a folder
First a folder must be selected, where the component shall be uploaded. 
The folder structure can be managed according to the the rules of the clearing process.

[[img/upload/folder-select.png|alt=image]]
When clicking on folder repository the menu opens, where you can either search for your folder or scroll down to select it.

## 1.2 Select a File
Clicking on 'Choose Files' the files can be searched in your directory. You can select several files at once; each file becomes its own upload. If a file was uploaded before, FOSSology shows a 'Duplicate Files Found' message.
You can choose the following kind of files iso, tar, rpm, jar, zip, bz2, msi, cab, etc.
As soon as you have selected the files, their names are shown next to the box.


## 1.3 Descriptions
Optionally a description can be added to each file.

## 1.4 Apply global decisions
You can apply decisions of other scans, which are marked as global, to your upload. Please check if these decisions meet your quality expectations.

[[img/upload/global-decisions.png|alt=image]]

## 1.5 Ignore SCM Files and files with a particular Mime-Type

SCM files are git, svn, tfs. Specific Mime-types can be configured from Admin-Customize-Skip.

**Ignore Configured Folders** skips folders that match the patterns set in Admin-Customize-Skip (Exclude Folders from scanning). You can also add patterns for this upload in the field.

[[img/upload/ignore-options.png|alt=image]]

## 1.6 Visibility
The visibility of your upload can be chosen: only the group you work in ('Visible only for active group'), all groups you have access to ('Visible for all groups'), or everybody ('Make Public').

[[img/upload/visibility.png|alt=image]]

## 1.7 Optional Analysis

[[img/upload/optional-analysis.png|alt=image]]

* Bucket Analysis
> Buckets are methods to classify or group license data.
* Compatibility License Analysis, scanning for licenses compatibility
> Checks licenses found in a file and main license and adds red highlight to treeview if licenses fail compatibility - please check [[Compatibility-Agent]]
* Copyright/Email/URL/Author Analysis
> Scanning for all text fragments which can be relevant to copyright laws.
* ECC Analysis
> Scanning for text fragments potentially relevant for export control
* IPRA Analysis
> Scanning for text fragments potentially relevant for patent issues
* Keyword Analysis
> Scanning for keywords, which are entered in addition
* Mime-type Analysis
> Determines the mimetype of every file, which can be used to ignore specific file types.
* Monk License Analysis
> Scanning for licenses by text comparison
* Nomos License Analysis
> Scanning for Licenses using regular expressions
* Ojo License Analysis
> Scanning for licenses using SPDX-License-Identifier
* Package Analysis
> Parsing package headers for files ex. if files are rpm package listed, display their package information
* REUSE.Software Analysis
> ReSo agent marks licensed files with a license found in the .license files (outside of the licensed files).
* SCANOSS Toolkit
> Checks files against the SCANOSS service (URL and token are set in Admin-Customize)
* Software Heritage Analysis 
> Get file information from Software Heritage A significant amount of source code has already been ingested in the Software Heritage archive.

## 1.8 Automated Concluded License Decider
To support automation the auto deciders can be chosen, but only for the files they apply for. Be aware that the decisions can be wrong according to very specific license conditions in the files.

[[img/upload/decider-rules.png|alt=image]]

* If the all results of the Monk and the Nomos agent match
* if Ojos or REUSE.Software findings do not contradict with other findings
* Kotoba Analysis: auto-conclude the [[Kotoba]] findings if no contradiction is found
* New scanner results, i.e., In case of new license findings by scanners add 'work in progress' decision.
* Auto conclude license file if they are of type 'License Type'. Please check [[Auto-Conclusion-Agent]]
* False Positive Copyright Deactivation (experimental): deactivates copyright findings that look wrong
* False Positive Copyright Deactivation and clutter removal (experimental): as above, and also cleans the text of copyright findings

Reusing bulk phrases of an earlier upload is now a reuse option (see 1.9).

## 1.9 Reuse of existing uploads
This functionality can be used optionally if you have uploaded and cleared an earlier version of the package already.
All previous decisions on licenses, copyrights etc. can be applied, if the files are the same in the new version of the package.
Click **Set the reuse information** to open the reuse settings. Reuse is not offered when several files are uploaded at once.

[[img/upload/reuse-dialog.png|alt=image]]


* Reuse source: **Local** (an upload on this server) or **OSSelot SPDX2** (curated data from [OSSelot](https://www.osselot.org/): enter the package name, click 'Fetch Versions' and choose a version).
* Check the box 'select an already uploaded package for reuse in a specific folder.
A repository can be searched and selected, in which the package is located. If 'Enable Auto Select for Reuse' is on in Admin-Customize-Reuser, FOSSology suggests the closest earlier version.
* Enhanced Reuse
This option can be slow, since a diff tool compares all files of the previous version with the actual version. As long if the difference is not bigger than about 1 line (fewer than 5 lines of diff output, for files with the same name), all decisions will be applied to the new version.
* Main License
Will apply only the main license of the previous version of the package, if there is one.
* Reuse Report Configuration Settings
All information from the conf page will be copied, if there are any.
* Reuse deactivated copyrights
All deactivated copyrights from the previous version will be applied.
* Reuse bulk phrases
The bulk scans of the previous version are run again on the new version.
* Upload to Reuse
Finally the actual package to be compared with must be chosen

## 1.10 ScanCode Toolkit
ScanCode is integrated as a scanner in FOSSology and can be optionally be chosen.
ScanCode scans each file with its own rules for licenses, copyrights, emails and URLs.
Please choose which information ScanCode shall look for.

[[img/upload/scancode.png|alt=image]]

Big Uploads can take a while to be uploaded, depending on the size of the package.

# 2. Upload from Server
Use this functionality if you want to upload files or a whole folder that are already on the FOSSology server.
The path must start with a folder listed in Admin-Customize 'Whitelist for serverupload'.
The difference to **1. Upload File** is just the selection of the files.

[[img/upload/upload-server.png|alt=image]]

# 3. Upload from URL
Use this functionality to upload from a URL. Beside choosing the upload path, all other options are the same like **'1. Upload File'**


[[img/upload/upload-url.png|alt=image]]

* Enter the URL, where you want to upload a file or directory from
* Enter a descriptive name. If no name is provided the file or directory name will be chosen.

Optionally you can set:
* Enter a comma-separated list of file name suffixes or patterns to accept.
**Example:** `*.tar.gz,*.zip`
* Enter a comma-separated list of file name suffixes or patterns to reject.
 **Example:** `*.iso`
* Enter maximum recursion depth 
inf or 0 for infinite
**Example:** `2`

# 4. Upload from Version Control System
Packages can be uploaded from a Git or SVN repository. Nothing needs to be configured for this.


[[img/upload/upload-vcs.png|alt=image]]


* Choose the version control system
* Enter the URL or repo
Use either HTTPS:// or HTTP:// If HTTPS:// fails, try HTTP://
* Enter Git Branch name
* Enter Username (if relevant)
* Enter Password (if relevant)
* Enter descriptive name for the upload
If no name is provided the name of the file or directory is chosen.

# 5. Import FOSSology Dump
A FOSSology Dump can be imported from another system or an old version of your system.

[[img/upload/import-dump.png|alt=image]]

* Select the folder that contains the FOSSology upload.
* Select the upload you want to import
* Select the dump report file you want to upload (the JSON file created with 'Export FOSSology Dump' on the other system)
* Select the who should be the owner of the uploaded decisions.
Any User can be chosen.

# 6. Import Report
Licenses, decisions and copyrights can be imported from SPDX (RDF), CycloneDX (JSON) or CLIXML reports. See [[Report-Import]].
[[img/upload/import-report.png|alt=image]]

# 7. One-Shot Copyright/Email/URL
A single file can be scanned in real time for Copyright/Email/URL Analysis. Binaries are not unpacked. The result of this analysis is not stored!

[[img/upload/oneshot-copyright.png|alt=image]]

# 8. One-Shot Monk Analysis
A single file can be scanned for licenses in real time. The result is not stored and binaries are not unpacked. 

[[img/upload/oneshot-monk.png|alt=image]]


# 9 One-Shot Nomos Analysis
A single file can be scanned for licenses in real time. The result is not stored and binaries are not unpacked. 

[[img/upload/oneshot-nomos.png|alt=image]]


# 10 Information about uploaded Files

All information about uploaded files can be found in the 'Info' Folder when working on a component.

[[img/upload/info.png|alt=Info]]

In the section 'Sightings' you can find identical packages on your instance. It is useful to check, if clearings are already conducted.