This is the core of license compliance. The different agents scan the source code based on stored text phrases. To understand more details check the explanation of the different agents. 

These license findings must be checked, perhaps adapted and approved.

## 1 Review a license in a file

[[img/decide/open-file.png|alt=edit-file]]


Please check, which files are still open (red) and click on the file name.

## 2 Overview of the 'Change Concluded License' Page

[[img/decide/overview.png|alt=conclude-license]]

1. File in the folder structure
2. On the screen on bottom in the middle you find the legend. Sometimes it pretty big. This you can close with the button 'hide legend'.
3. Here you can see the source code text and highlighted the text which was found by the agents (in different colors - please look at the legend to understand the different colors.
4. Deciding and going to the next file
* Submit: apply the license decision
* Go through all files: goes file by file through the folders, no matter if there are licenses found or not.
* Go through all files with licenses: jumps to the next file with a license, found by the agents, no matter if it is concluded already or not.
* Go through all files with licenses and no clearing result: jumps to the next file with a license, found by the agents, but no conclusion of a license.
5. 'Apply decision to all future occurrences of this file': the decision becomes global. It is used for the same file content in other uploads too, when they are uploaded with 'Apply global decisions'. Please check if the decision really applies to this file everywhere. Candidate licenses cannot be part of a global decision.
6. Clearing Decision Type
* no license known: apply if there is no license in the file
* to be discussed: if there are open questions to be discussed
* irrelevant: sometimes license findings are irrelevant in the context of the file. Then mark them as irrelevant
* identified: if all licenses are decided on (in Section 7) check identified
* do not use: if there is a license found which cannot used in the context of the project, please check 'do not use'
* non functional: It can be decided by the license compliance team to mark non functional files, which are not relevant in the specific use case and do not need a license decision.
7. License Finding (of the different agents) : more details in the process of license conclusion)
* Action: fields to decide on the license finding 
* License: shows the licenses which are found by the different agents
* Source: the name of the agent who found the license
* License Text: shows the text of the license, if there is a text available in the scanner
* Acknowledgement: shows available acknowledgements per license or acknowledgements can be added.
* Comments: Comments can be added to document the conclusions
8. User Decision: can be concluded individually
9. Bulk Recognition: a specific text phrase can be conclude for many licenses (in the tree, the component or for all components)
10. Clearing History: Shows the whole clearing history for the file

Below the buttons, a **Bulk History** box lists the bulk scans that matched this file, and a **Kotoba History** box lists the [[Kotoba]] phrases found in it. If a new scan finds additional licenses after a decision, the decider rule for new scanner results can mark the decision as work in progress (WIP).

## 3. Process to conclude a License

### 3.1. Open a file in your component on the 'Change Concluded License' Page (see above)

### 3.2. Main License
1. It is always good to find out the main license, for example in a Readme file or in publicly available information.

**Example: ** ZLIB
A Readme file is available:

[[img/decide/readme.png|alt=edit-file-2]]


2. Check the reference text

If you click on the link behind the different agent findings, the reference text is highlighted in the source code itself.

The monk result is only 98 % because there is an additional character in the source code:

[[img/decide/zlib-h.png|alt=edit-file-3]]


### 3.3. Conclude a single license

Based on the result it is clear, that the main license is the zlib license.
Click on the star next to the license, mark 'identified license' and submit or click on the '>' next to the submit button, to continue with the next file.

[[img/decide/conclude.png|alt=edit-file-4]]

The star next to the license, makes this license the main license for the component.

## 4. Change found license

[[img/decide/adler32-ref.png|alt=file-edit-5]]


In this file a reference text is mentioned in zlib.h. Please check this file. In this case also the zlib license is mentioned.

### 4.1. The zlib reference must be deleted with the red 'X':

[[img/decide/remove-license.png|alt=delete-license]]

After deselecting the license, the symbol changes to a green '+' in case you want to add the license again.

### 4.2. Add the correct license (here zlib license)

[[img/decide/user-decision.png|alt=add-license]]


Click on 'User Decision' and search for the correct license. Press the green '+' to add the license and close the window.

[[img/decide/two-licenses.png|alt=image]]

Now 2 licenses are visible, one selected (as a user decision) the other deselected.

## 5. Bulk Scan

If you want to add or/and delete a license for more files at once the Bulk Scan can be used.

[[img/decide/bulk-dialog.png|alt=Bulk]]


Mark the relevant text, this can be also a part of the reference text, found by the agent. 

**Attention:** It is very important to reference to a text part which is really clearly referring to a specific license information and which also available in other files.

Click on 'Bulk Recognition'

If there are characters of comment symbols check 'Clean text' button.

[[img/decide/bulk-text.png|alt=bulk-clean]]

** Remove a license: **

zlib-possibility must be deselected with the red '-'.

[[img/decide/bulk-license.png|alt=image]]

** Add a license **

zlib license must be added. 

  * Click on the License field
  * Search for the license
  * Add it with the green '+'.

**Result:**

[[img/decide/bulk-table.png|alt=bulk-license-management]]


In the box you see the added and removed licenses. 

To undo these selections, click on the red '-' on the right side of the table.

More Options:

[[img/decide/bulk-options.png|alt=image]]

* Scope of the bulk: 
  * Scan the whole upload
  * Scan only current folder (sometimes the text reference is only valid in the current folder, e.g. with included dependencies which have another license.
* Ignore Conflicts: If there are other bulk scans, which refer to another license, this shall be ignored.
* Scan files with findings: not all files are scanned, but only the ones with agent findings.
* Ignore irrelevant files: all files which are marked as irrelevant are ignored
* Add text phrase to custom phrase table: also saves the text and its licenses as a [[Kotoba]] phrase (only shown to administrators)
* Custom delimiters 
    - Delimiters are single characters which are used to break text into tokens.
    - By default, Bulk uses ` \t\n\r\f#^%,*` as list of delimiters. This list can be modified using the "Custom delimiters" option and adding them to the Delimiters textbox.
    - The delimiters can only be single characters (`xyz` will be treated as 3 delimiters, `x`, `y` and `z`).
    - Special characters like `\t`, `\n`, etc will be treated as single delimiter. (`\r\n\t` will create 3 delimiters `\r`, `\n` and `\t`).
    - Space by default will be used as a delimiter irrespective of it being in the textbox.

Click on 'Schedule Bulk scan' and the bulk job will be started.

[[img/decide/bulk-schedule.png|alt=image]]

The job number is shown on the bottom, so that you can follow the status.

[[img/decide/bulk-scheduled.png|alt=image]]

When the job is done, the result will be shown on the screen (after refreshing).

The correct licenses are chosen and the bulk history is visible:

[[img/decide/bulk-result.png|alt=image]]

You can check also in the License Browser Overview the overall result in your component:

[[img/decide/browser-result.png|alt=image]]

## 6. Individual License Texts

OSS License texts or permission notices are usually standardized, but there are also individual license texts, which are not predefined in your system.

**Example:** 

* Here is a specific permission notice, which is not captured in the system. 
* Monk's HPND-Netrek match (67 %) is only a partial match and must be deleted.
* CMR, found by Nomos for this notice, can be used. 
* The CMR license has no license text.

Copy the whole text of the permission notice.

Anyhow the license text must be added here, so click on the 'Click to add' Button.

[[img/decide/zstream.png|alt=add license text]]


* Add the text in the field. If the field is to small, open it on the right bottom corner.
* Use the 'Clean Text' Button to delete comment characters.
* Press 'OK'

[[img/decide/license-text-modal.png|alt=license-text-add]]


The License Text is appearing in the overview:

[[img/decide/license-text-table.png|alt=image]]

In the same way individual acknowledgements and comments can be added.

For acknowledgements please refer to section 7 below.

## 7. Add Acknowledgements

### 7.1 Acknowledge for Apache License

Some Licenses need to have specific acknowledgements in the Readme.OSS (the file with all license compliance information).
This is for example the Apache-2.0 license, which wants to have the content of the notice file added as an acknowledgement.

[[img/decide/ack-open.png|alt=notice-file]]

* Click on Acknowledgement
* In case of Apache-2.0 click on 'Select from Notice File'. 

The content of the Notice file of the specific component will be selected and shown in the window. Click on 'use this' and cancel the appearance of the screen. 


The content of the notice file is added to the 'Enter Content' field and can be edited here. 
In this example the reference text to the license requirement should be deleted.

[[img/decide/ack-content.png|alt=image]]

In the 'Change concluded licenses view' the content of the notice file can be seen in the 'Acknowledgement' field. If wanted a comment can also be added. This will not be printed in the Readme.OSS.

[[img/decide/ack-table.png|alt=ackn-comment]]

### 7.2 Any other Acknowledgement

There are also other acknowledgements required, for example for using Dual or Triple Licenses.
Here you have to indicate, what options are given and which one you choose.

* Acknowledgements can just be entered in the field.
* Acknowledgements can be chosen from a list of acknowledgements you have created before:

[[img/decide/ack-select.png|alt=image]]

### 7.3 Manage Acknowledgement

Please check Admin - License Admin - Acknowledgements, see [[License-Admin]].



 

