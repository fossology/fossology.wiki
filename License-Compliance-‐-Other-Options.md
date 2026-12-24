Depending on the chosen folder, the list of available options in the menu bar of an upload vary a little. Here all mentioned folders are listed and described.

## 1 Export Lists

Open **Export List** in the menu bar of an upload.

### License List

With this option, all license and copyright findings and conclusions of a package can be downloaded.

[[img/options/license-list.png|alt=image]]

1. It can be chosen, which results should be included in the export by checking the different agents.
2. If subdirectories shall not be included, please check.
3. If directories shall be shown, please check this
4. Exclude files or folders with a specific string, like 'test' or 'mac' 
Please enter the string, which shall be excluded.
5. Consolidation: It can be chosen if information is raw or consolidated per file or directory
6. Choose the download format

If the list is not downloaded, it is shown on the bottom of the page.

Example of an XLS export of licenses:
![image](https://github.com/fossology/fossology/assets/9692764/5679f1cf-f6d0-4377-abcf-dc879b9b8b9c)


With this tool you will only be able to obtain a list with at maximum 2200 entries. For a full list run fo_nomos_license_list from the command line. This Limit can be modified by the administrator.

#### Copyright List

[[img/options/copyright-list.png|alt=image]]

1. Choose, if the copyrights of all files or only the files without licenses shall be shown.
2. Exclude file and folders with a specific string like 'test' or 'mac'.
3. Choose if you want to download the information in a csv file. If this is not checked, the result is shown on the bottom of the page.

[[img/options/copyright-result.png|alt=image]]

## 2 Search
Jumps to the search functionality, described here: https://github.com/fossology/fossology/wiki/Search

## 3 Bucket

Displays the difference between different bucketpools, or different versions of the same pool. 

## 4 Spasht Browser

Displays the information that is pulled from ClearlyDefined server over [REST API](https://api.clearlydefined.io/api-docs/) to FOSSology.

![image](https://github.com/fossology/fossology/assets/9692764/5f8680e4-9a90-4573-9c7e-7ecfedb59d79)


## 5 Views and Formats

###  View
Shows the content of a file
### Hex
Shows the content of a file in Hex format
### Text
Shows the content of a file in a unformatted text format
### Format
The displayed file is formatted

## 6 Info
Displays all information of a package, like
* name
* time
* uploader
* the user it is assigned to, and the clearing duration
* size
* checksums
* IDs

[[img/options/info.png|alt=Info-file]]

## 7 Refresh
The menu bar of an upload no longer has a Refresh link. Reload the page in your browser instead.
