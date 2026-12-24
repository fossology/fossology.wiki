# 1. Introduction

The ECC agent searches for specific expressions in the file, which are set in the agent's configuration file [ecc.conf](https://github.com/fossology/fossology/blob/master/src/copyright/agent/ecc.conf). On an installed system it is `/usr/local/share/fossology/ecc/agent/ecc.conf`.

There can be many false positives, depending on the expressions you have set. Active findings are listed in the unified report and the CLIXML report. Deactivated findings are left out.

# 2. Overview of the page

[[img/ecc/overview.png|alt=ECC]]

1. Package or Folder you are working in. 

2. Selection which information you want to see
    * Show all
    * Show files without licenses

3. Folder you are working in. A Folder tree can be seen here, when you work with subfolders

4.1 You can select how many entries you want to see.

4.2 The number of occurrences of a specific expression

5. Export restriction: shows the expressions which were found in the files

6. Searching for specific expressions, or by checking the box, inverse search (all other topics are found, but not the expression, you have mentioned in the search field).

7.1. X for deactivating the finding

7.2 A checkbox to check the finding and use further functionalities on it.

[[img/ecc/deactivated.png|alt=image]]

The deactivated ECC restrictions are in the same structure like the findings. To activate several of them again, check them and choose **Undo selected rows**.



# 3. Decide on ECC Findings

All findings are activated by standard. To deactivate them you have several options.

### Deactivate a single Finding

[[img/ecc/deactivate-one.png|alt=image]]

click on the **X** on the right side of the finding. Immediately the entry will change to **deactivated** with the possibility to undo the decision. By clicking on **undo** the decision will be activated again.
With a refresh of the page, the entries will be moved to the **Deactivated Export Restriction Statements**.

### Deactivating several findings at once

[[img/ecc/select-rows.png|alt=ecc-select]]


Click on the check boxes on the right side of the finding, or even mark all by clicking on the check box on the top.

Then choose **Deactivate selected rows** on the bottom of the list.
Refresh the page to update the list.

### Advanced Search
Please look in the Copyright documentation to understand this functionality. Within ECC it is mostly not used.

# 4. Analyzing an ECC Finding

_Comment: The default expressions look for export control terms such as ECCN, EAR99, export control, dual-use, military or nuclear. Since FOSSology 4.5.0 they no longer include cryptographic terms such as crypt or encryption. Add your own expressions to ecc.conf if you need them._

To analyze the finding in the specific file, please click on the number of the occurrence of the finding.

[[img/ecc/count.png|alt=image]]

A structure will open with all the file names with that explicit finding, including the paths: 

[[img/ecc/files.png|alt=image]]

Click on the file name.

The Page 'View Export Control and Customs' opens.

[[img/ecc/view.png|alt=ECC-finding]]

Search for the purple marked text and decide on the finding.

1. Text of the file

2. The Legend (6) can be hidden

3.1 Submit button: when the decision is done, click on this button
3.2 Go through all files: the next file will be shown
3.3 Go through all files with ECC export restriction (to be recommended, when you want to see all details of export restrictions)

4. Issue Type: the possible reactions to the finding
    * to be discussed: will be marked as to be discussed 
    * Irrelevant: is a false positive and not relevant in regard of ECC
    * Identified: is identified as a ECC finding
    * Do not use: is a critical finding and the file should not be used. This will be marked 
    * Non functional: is not a functional file _**(e.g. test folder, example folder)**_

5. More information about the finding
    * Description: The page is the same like for details on copyright statements and so on. So please add the kind of finding, here ECC
    * Text finding: add the complete expression of the finding here. Sometimes the finding by the agent is too short, sometimes to long.
    * Comment: add your comment

6. The Legend, which is color coded
    * black: text of the file
    * Finding of the export restriction in the text


