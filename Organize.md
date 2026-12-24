
# 1. Folder
Folders must be managed in this section, and cannot be created in context windows.


## 1.1 Create Folder

A good folder strategy is helpful, for example per clearing team, per component name or the whole organization.

[[img/organize/create-folder.png|alt=image]]

## 1.2 Delete Folders

[[img/organize/delete-folder.png|alt=image]]

## 1.3 Edit Properties

Actually only the name and the description can be changed.

[[img/organize/edit-folder.png|alt=image]]

## 1.4 Move or Alias

Either components or whole folders can be moved to another folder, or shown in a second folder with 'Alias'. 'Alias' does not copy anything: the same upload appears in both folders and changes show in both places. In case of reorganizing or when having uploaded in the wrong folder this is very helpful.

[[img/organize/move-alias.png|alt=image]]

1. Select the folder on the left side and then the upload or the folder (here demo-app)
2. Select the folder you want to move to (here Software Repository)
3. Move or Alias


## 1.5 Unlink Content

Removes an upload or folder from one folder when it is also reachable through another folder (an alias). The content itself stays. Only content with a second path can be unlinked.

# 2. Licenses

If licenses are not known to your FOSSology instance, new licenses can be created, which are called 'Candidate Licenses'.
Candidate licenses can be created by the Admin or an Advisor of a group, but should be reviewed by Legal, to enter the risk level in a correct way.
As soon as Candidate Licenses are created, they can be used in the specific group of the creator.
Please make sure, that also the obligations are added to the license (see admin section).

In the Candidate License View the licenses are listed with their SPDX ID, Short Name, Fullname and the license text and if available the URL link.


To edit an existing candidate license, click on the edit button on the left side.

[[img/organize/candidates.png|alt=candidate-licenses]]

To create a new license click the button 'New License' on the bottom of the page.

[[img/organize/candidates-new.png|alt=candidate-new]]

The edit and create license page look the same:

[[img/organize/candidate-form.png|alt=image]]

Information to be added:
* SPDX-ID: Please check the SPDX Specification of the SPDX - Linux Foundation Project (https://spdx.dev/) for entering a correct SPDX License ID.
* Short Name: Please refer to your internal specifications for a short name. This can also be the SPDX-ID
* Fullname: Enter the full name of the license
* Reference Text: Please enter the full text of the license
* URL: If available enter the URL of the license
* Public Notes: If available enter your notes on the license here
* Risk Level: There are 6 risk levels (0-5).
  The risk levels have to be defined within your organization.
* Merge request: Check Merge request, if the license shall be merged to the general license pool and shall be a standard license in the future. This must be reviewed by Legal. As long as the candidate license is not merged, they can be used in the group of the creator. 
* Save the new or edited license


# 3. Upload

## 3.1 Delete uploaded File

[[img/organize/delete-upload.png|alt=image]]


## 3.2 Edit Properties

Name and Description of the upload can be edited.

[[img/organize/edit-upload.png|alt=image]]


## 3.3 Move or alias upload or folder

It is helpful to be able to move or copy an uploaded file in another folder, or even move or copy a whole folder in another folder. Sometimes uploads are not done correctly. 

[[img/organize/move-alias.png|alt=image]]

1. Search on the left side for the folder, which contains the folder or upload you wish to move (here 'Demo')
2. Select the folder or upload you wish to move (here 'demo-app')
3. Select the folder where the content should be moved to (here 'Software Repository')
4. Click on Move or Alias


