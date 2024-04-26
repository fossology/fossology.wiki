Several reports can be generated to be stored in the project documentation or another tool like the component database SW360.

The report configuration with adding additional information can be done in FOSSology or later in the created document itself.

On this page you can find also the settings for reusing decisions.

![conf-select](https://github.com/fossology/fossology/assets/9692764/9767dc60-6054-407c-bd5f-d3cd0be90bf0)

Select 'Conf' Button.

The Report Configuration Page opens with the following Sections

1. Folder Report Settings
1.1 Attributes
1.2 Unified Report Handling
1.3 CLIXML Report Handling

2. Folder SPDX Report Settings
3. Folder Decision Report Settings

### 1. Folder Report Settings

Additional Information can be added, what will appear in generated reports.

#### 1.1 Attributes

![image](https://github.com/fossology/fossology/assets/9692764/bdce1f27-90f7-4718-8ad8-9bb4f5275139)

![image](https://github.com/fossology/fossology/assets/9692764/10d8c983-5d29-49b6-875f-2a9add567b38)


1. Copyright Text (report footer): Enter your organization, who will be Copyright holder of the License Clearing Report
2. Reviewed by: Enter the name of the person who has reviewed the results of the license clearing.
3. Department: enter the department who has done the license clearing.
4. Report release date
5. Community: if relevant, enter the respective community
6. Component: enter the name of the component
7. Version: version of the component
8. Release date: release date of the component
9. Mainline / SW360 Portal link: enter the link, where you manage the component with the license compliance information
10. Component ID: recommended is to use the Package URL of the component, which should be unique.
11. General assessment: Add a general overview of the compliance situation in the component. The person who has worked on the details understands them best, since it is perhaps difficult for others to get the whole overview of the compliance situation.
12. Source / binary integration notes: Check the relevant box, if the source code could be used like it is, or must be adapted according to compliance findings (e.g. a do not use license).
13. Dependency notes: Please check the relevant box, if dependencies are found in the component or not.
14. Restrictions for use by copyright owner: some licenses have restrictions for use (e.g nuclear power or military use cases)
15. Additional Notes: add additional comments if applicable
16. General Risks: Often they are standardized

Unified Report Handling
![image](https://github.com/fossology/fossology/assets/9692764/3cab2e1e-9a68-4f9b-a512-1e24dd6addeb)

#### 1.2 Unified Report Heading

You can select different parts of the license compliance to be added to the Unified Report.

![image](https://github.com/fossology/fossology/assets/9692764/c5e6c3a2-bd97-4f91-921e-6e13a28e0371)

![image](https://github.com/fossology/fossology/assets/9692764/a38988a9-e86e-48a2-98ef-15ae87772d58)

#### 1.3 CLIXML Report Heading

You can select different parts of the license compliance to be added to the Unified Report.

![image](https://github.com/fossology/fossology/assets/9692764/49cd9faa-37a9-4418-9afc-382dc88019ca)

![image](https://github.com/fossology/fossology/assets/9692764/ebdcdde8-653d-44c4-8e34-6783e0a7e9e8)

### 2. Folder SPDX Report Settings

![image](https://github.com/fossology/fossology/assets/9692764/666be5a0-12f3-46c0-9963-7535101cc6c2)

* Show SPDX License Comments _(when does that make sense???)_
* Ignore files with no info in SPDX: be aware that you can miss some information if you choose this option.

### 3. Decision Settings

This setting is not only relevant for the reports but for the overall reuse of decisions.

![image](https://github.com/fossology/fossology/assets/9692764/2027ba2c-8610-4a21-9c01-fff64b4664c4)

* Mark all decisions for this upload as global: This is a critical setting if the decision of an unexperienced person is valid for all uploads in the future. This could generate poor quality in the decisions of other users.
* Apply global decisions from previous uploads to current upload: If you can be sure, that the global decisions of pervious uploads have a good quality, this box can be checked.