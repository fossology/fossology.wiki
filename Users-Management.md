# 1. Add User

[[img/users/add-user.png|alt=image]]

* Username: Add a name, which must not be the email address, but any name.
* Description: This is optional
* Email address: is also optional, but helpful
* Access Level: there are different options
  * None: very basic, not database access 
  * Read-only: Read, but not write or downloads
  * Read-Write: Read, write, edit information or download
  * Clearing-Administrator: Read, write, edit information and decisions, download
  * Full Administrator: all rights, including adding users
* User Root Folder: maybe different groups have different root folders
* Password with specific rules
* E-Mail Notification: Check to enable email notification when upload scan is complete
* Default upload visibility
  * Visible only for the active group (which is active right now, see upper right corner)
  * Visible for all groups (which are accessible by you)
  * Make Public (visible for all groups)
* Default agents when uploading files.
* Default Bucket Pool: See https://github.com/fossology/fossology/wiki/Buckets
Add User

# 2. Delete a User

Deleting a user removes the user **permanently **from the FOSSology System.
There is **NO **'undo' button.
If the user is the only one having access to specific uploads, work can be unaccessible. Only the Full Administrators can help here.

# 3. Edit User Account

Beside changing the fields, which are described when creating a user, also REST API Tokens can be created here for the specific user.
The page also holds the default report settings for your new uploads (OSSelot export, SPDX and CycloneDX license comments, ignore files without information, CycloneDX tag namespace and spec version); each upload can change them on its Conf page.

[[img/users/tokens.png|alt=image]]



