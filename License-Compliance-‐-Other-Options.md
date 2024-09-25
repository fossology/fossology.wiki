Depending on the chosen folder, the list of available folders vary a little. Here all mentioned folders are listed and described.

## 1 Export Lists

### License List

With this option, all license and copyright findings and conclusions of a package can be downloaded.

![image](https://github.com/fossology/fossology/assets/9692764/873a0208-8b20-4dad-bbdc-64cffd9b218d)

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

![image](https://github.com/fossology/fossology/assets/9692764/ec52fa3f-6646-4159-b6a4-207865c10e8f)

1. Choose, if the coprights of all files or only the files without licenses shall be shown.
2. Exclude file and folders with a specific string like 'test' or 'mac'.
3. Choose if you want to download the information in a csv file. If this is not checked, the result is shown on the bottom of the page.

![image](https://github.com/fossology/fossology/assets/9692764/5992f929-4904-4c50-9f07-2a29513d9470)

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
* size
* checksums
* IDs

![Info-file](https://github.com/fossology/fossology/assets/9692764/c43e5242-632b-4dcd-84ea-6c88b86edd63)

## 7 Refresh
Ís refreshing the page
