All functionalities in this section can only be used by a user with admin rights.

# 1. Admin License Acknowledgements

Managing License Acknowledgements in especially useful when dealing with dual or triple licenses.
Also other licenses require acknowledgements.
They can be created in this place and can be chosen in the [License Clearing File View](https://github.com/fossology/fossology/wiki/Deciding-on-Licenses), when deciding on a license.
The acknowledgements are available for all users in all groups.

![image](https://github.com/fossology/fossology/assets/9692764/6fcbc022-ab7e-45ed-b823-a086d88db712)

# 2. Add License

The licenses, which are added here, will be used mainly by the Monk agent or can be chosen manually.

![image](https://github.com/fossology/fossology/assets/9692764/55c1b3bb-3566-46c1-a969-5db9df5a9aa9)

* Active: yes or no, standard is yes. But a license can be deactivated later
* Checked: yes or no, standard is no. Since a correct license is the core of license compliance, there should be a 4 eye validation of an authorized person.
* SPDX-ID: The SPDX specification is an open standard, please check [SPDX Linux foundation project](https://spdx.dev/use/specifications/). Please check if there exists and SPDX-ID for this license already, or create one according to the specifications. 
The SPDX-ID is used in the reports.
* Short Name: This is an internal short name and must be unique.
* Full Name: enter the full name of the license
* License text: copy the full license text here
* Text updatable: yes or no, which shall prevent an update by chance.
* Detector type: defines where the licenses were created or will be used
  * Reference License: will be used mainly by the Monk agent.
  * Nomos: created by Nomos
  * Unconcrete License: created outside the tool
* URL: of the license
* Public Notes: any publicly interesting note
* Conclusion: what will be concluded by the Monk agent
  * self: the license itself
  * instead any other license can be chosen. This makes for example sense with the BSD template licenses. In this case the individual text of the license is kept, but the conclusion is the general BSD license.
* Reported License: in the reports
  * self: the license itself is reported
  * alternatively another license can be chosen (see point above)
* Risk Level: please choose the risk level according to your definitions in the organizations
* Associated Obligations: Please add the predefined obligations to this license

# 3. CSV Export all
Exports all licenses in a CSV file with the following fields:
shortname,fullname,spdx_id,text,parent_shortname,report_shortname,url,notes,source,risk,group,obligations

# 4. CSV Export Marydone (???)

# 5. CSV Import
Import a CSV file, with the specific license informations, without the specific obligations. They must be uploaded in the obligation section.

![image](https://github.com/fossology/fossology/assets/9692764/97d995bb-f596-458c-a215-8d11980cf912)

# 6. Candidates





