Additional Agents like IPRA and Keyword Agent can support you in addition. 
Both agents search the files with the regular expressions in their configuration files `ipra.conf` and `keyword.conf`. On an installed system they are in `/usr/local/share/fossology/ipra/agent/` and `/usr/local/share/fossology/keyword/agent/`.
# 1. IPRA - Intellectual Property Agent

This agent can be used to search for Intellectual Property information within the Source Code. Of course this can never be sufficient, just to check the information in the source code but could give you some hints.
Please check in addition legal sources to find out about Intellectual Property Issues for the component you are working with.

### 1.1 Overview
[[img/other/ipra-overview.png|alt=IPRA]]

1. Count of the findings: Especially with the IPR findings it is important to understand the context of the findings.
When you click on the count, a list of the specific files opens and can go the specific files to read the content.
2. Patent related string, found in a file.
3. Searching, selecting and deselecting of findings works like described in the Copyright Agent or the ECC Agent. Please see more details over there.
4. Advanced Search and Replace works like in Copyright and ECC Agent. For more details, please check the Copyright Documentation.
5. Deselect Findings works like in the Copyright and ECC Agent, please check in that documentation.

Active IPRA findings are listed in the unified report and the CLIXML report.

### 1.2 Check the finding in the file

When clicking on the count, this list of findings opens (here it is only one finding):

[[img/other/ipra-files.png|alt=image]]

When clicking on the file name the 'View patent relevant Analysis' Page opens.

[[img/other/ipra-view.png|alt=IPR-Finding]]

The patent relevant findings are highlighted in the text on the left side (see legend). The relevant page of the file opens but perhaps you have to scroll down with the scrollbar to find the string.
According to the finding and the context, check the boxes on the right side and if wanted add description, the correct text finding (if it is wrong, too much or too less of text) and your comments. 

# 2. Keyword Agent

* This agent works same as ECC/IPRA agents except that the findings/identifications of this agent will not be reflected in to reports.
* This agent is added to identify/detect some important keywords specified by user in conf file.
* It has both combined and single file view to manage/identify the components based on findings of this upload.
 
[[img/other/keyword.png|alt=keyword]]


