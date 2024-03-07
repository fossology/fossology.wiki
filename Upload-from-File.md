# 1. Uploading a file

![image](https://github.com/fossology/fossology/assets/9692764/41c74d28-7a52-48f4-8cac-eb3bc1fbb656)

## 1.1 Rights
Every upload stored in a specific group and the rights are managed per group.
So please make sure that you have sufficient rights for your planned use case.
Please see [Access Control](https://github.com/fossology/fossology/wiki/Access-Control)

The maximal allowed file size is 700 MB.

## 1.2 Select a folder
First a folder must be selected, where the component shall be uploaded. 
The folder structure can be managed according to the the rules of the clearing process.

![image](https://github.com/fossology/fossology/assets/9692764/3af6b60d-af57-4c78-94f6-f83d07c1f412)
When clicking on folder repository the menu opens, where you can either search for your folder or scroll down to select it.

## 1.3 Select a File
Clicking on 'select a file' the file can be searched in your directory.
You can choose the following kind of files iso, tar, rpm, jar, zip, bz2, msi, cab, etc.
As soon as you have uploaded the file, the name is shown next to the box.

![image](https://github.com/fossology/fossology/assets/9692764/b81bc447-a519-4e49-a754-269eebb0c52f)

## 1.4 Descriptions
Optionally any description can be added to the file.

## 1.4 Apply global decisions
You can apply decisions of other scans, which are marked as global, to your upload. Please check if these decisions meet your quality expectations.

![image](https://github.com/fossology/fossology/assets/9692764/72c8008f-fa1e-43be-a1eb-962ff95fb0e2)

## 1.5 Ignore SCM Files and files with a particular Mime-Type

SCM files are git, svn, tfs. Specific Mime-types can be configured from Admin-Customize-Skip

![image](https://github.com/fossology/fossology/assets/9692764/6e874574-e0ba-43b1-a815-e0e7b48ed69c)

## 1.6 Visibility
The visibility of your upload can be chosen. Either it is just the actual group which is just chosen, or 'all groups' where you have access to or 'all groups'.

![image](https://github.com/fossology/fossology/assets/9692764/203efb26-7f8f-4f38-ba3c-fa565ffd8168)

## 1.7 Optional Analysis

![image](https://github.com/fossology/fossology/assets/9692764/745003a0-bb1a-4fef-826c-127fab89448d)

* Bucket Analysis
**???**
* Copyright/Email/URL/Author Analysis
Scanning for all text fragments which can be relevant to copyright laws.
* ECC Analysis
Scanning for text fragments potentially relevant for export control
* IPRA Analysis
Scanning for test fragments potentially relevant for patent issues
* Keyword Analysis
Scanning for keywords, which are entered in adition
* Mime-type Analysis
Determines the mimetype of every file, which is not needed for licenses or buckets.**????**
* Monk License Analysis
Scanning for licenses by text comparison
* Nomos License Analysis
Scanning for Licenses using regular expressions
* Ojo License Analysis
Scanning for licenses using SPDX-License-Identifier
* Package Analysis
Parsing package headers for **???**
* REUSE.Software Analysis
**???** this forces the Ojo License Analysis
* Software Heritage Anylsis 
**???**



