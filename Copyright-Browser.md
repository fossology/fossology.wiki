# 1 Overview

In this view you can select and adpapt the **Copyrights** of a package.

![Copyright](https://github.com/fossology/fossology/assets/9692764/27740d05-e533-45e5-8310-09955a45ad0f)

1. Name of the package folder structure you are working in.

2. Folders of the findings of different Scanners
The results can differ. Usually FOSSology finds all Copyrights, but also presents some false positives. SCanCode has less false positive, but could perhaps miss a finding. 

* FOSSology Findings 
* ScanCode Findings (if you have chosen to run the ScanCode Agent)
* User Findings **??**

3. Count: Number of occurrences of the specific Finding.

4. FOSSology Finding (or other agent Finding): the specific text phrase of the finding is shown. It is possible that the text is not exactly the Copyright, then this must be cleaned up.

5. 1. Search Field: Enter the phrase you are looking for. When checking the bos **Inverse Search** everything is shown, beside the text you have entered.

5. 2 In the column with the red **X** you can deactive a single copyright finding.

6. Checkbox to mark several copyright findings, to apply further functionality on them.

7. Folder Structure of the package

# 2. Deciding on the Copyright Findings

### 2.1 Deactivate a single Finding, by clicking on the red **X**

![image](https://github.com/fossology/fossology/assets/9692764/657031b2-9394-4976-a0f5-58331c7fe7fa)

Immediately it will be shown as deactivated. If you click **Undo** the decision will be reversed.
As soon as you refresh the page, the entries will be moved down to the **Deactivated Finding Statements**.

### 2.2 Deactivate several Copyright Statements at once

Click the Check boxes on the right side of the Finding, or even check all on the top of the page.
This way you work with it depends on the findings. Sometimes the page consists mainly of false positives, then it makes sense to choose all and deselect the real copyrights afterwords.

![image](https://github.com/fossology/fossology/assets/9692764/1bc3fbd3-d48d-422a-8704-e03a63ee4f2a)

Click **Deactivate Selected Rows** to delete the entries. After renewing the page, they will be moved to the **Deselected Finding** Section.

### 2.3 Cleanup of the Copyright Text

Sometimes there are characters in the Copyright Text, wich are not part of the Copyright Statement

* Cleanup of a single text

Click on the Copyright statement and delete the text, which does not belong to the statement.

![image](https://github.com/fossology/fossology/assets/9692764/0c3bb13f-f9ce-438a-968d-a4aa38ebc6b1)

### 2.4 History

All deselected Copyrights can be found on the bottom of the page.
In case you want to activate them again, please check the lines you want to activate and check 'Undo selected rows'.

![image](https://github.com/fossology/fossology/assets/9692764/9a0d5cf6-1cc7-4d64-903b-f07f90582d65)


# 3. Advanced Search and Replace

**Example**
In this package many Copyright of Mark Adler are found, but some of them need to be cleaned up.

Search for **Adler**

All Findings are selected in the check box.
![image](https://github.com/fossology/fossology/assets/9692764/4d7fac86-1dba-4d07-9b14-ed4cc246ea8a)

Enter the text with Wildcards, to keep or be deleted.
![image](https://github.com/fossology/fossology/assets/9692764/06d9c224-3804-47ed-98c8-3fb1606d7cd2)

In this example 
Copyright: this is the start of the copyright statement here
(*): Wildcard for all the different years of the copyrights and also the partner Jean-loup Gailly
Mark Adler: the name of the copyright holder
(*): another Wildcard for all characters after the name

Click on **Create Replacement Text**

![image](https://github.com/fossology/fossology/assets/9692764/87d5b705-4a1c-408d-9937-b1c720055113)

Delete the Placeholders $X which shall be deleted and check **Test Replacement**

![image](https://github.com/fossology/fossology/assets/9692764/07b38916-d037-48d7-ba4d-c8c4229b3451)

Please check the result with **Test Replacement**, because the change cannot be managed later on this page.

Result of the action:
![image](https://github.com/fossology/fossology/assets/9692764/d915c3d8-9665-4547-bb18-8c552fd5d066)






