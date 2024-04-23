This is the core of license compliance. The different agents scan the source code based on stored text phrases. To understand more details check the explanation of the different agents. _to be linked_
These license findings must be checked, perhaps adapted and approved.

# 1 Review a license in a file
![image](https://github.com/fossology/fossology/assets/9692764/505adef8-30cd-4ff9-8d89-f6ac54265a1d)

Please check, which files are still open (red) and click on the file name.

## 2 Overview of the 'Change Concluded License' Page

![conclude-license](https://github.com/fossology/fossology/assets/9692764/c09c14ea-c1c9-4f3e-968e-8aa555253db1)

1. File in the folder structure
2. On the screen on bottom in the middle you find the legend. Sometimes it pretty big. This you can close with the button 'hide legend'.
3. Here you can see the source code text and highlighted the text which was found by the agents (in different colors - please look at the legend to understand the different colors.
4. Deciding and going to the next file
* Submit: apply the license decision
* To through all files: goes file by file through the folders, no matter if there are licenses found or not.
* Go through all files with licenses: jumps to the next file with a license, found by the agents, no matter if it is concluded already or not.
* Go through all files without license and no clearing result: jumps to the next file with a license, found by the agents, but no conclusion of a license.
5. If a file occurs more often in the component, the decision of one file can be applied also for the other files. But please check if this can really applied for the other files with the same name.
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
* Comments: Comments can be added to document the conlcusions
8. User Decision: can be concluded indivdually
9. Bulk Recognition: a specific text phrase can be conclude for many licenses (in the tree, the component or for all components)
10. Clearing History: Shows the whole clearing history for the file


