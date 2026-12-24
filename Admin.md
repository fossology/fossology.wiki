Admin pages can only be seen by users with admin rights. Exceptions: every user can open Users > Edit User Account for their own account, and read-write users can open Groups (Add, Delete, Manage Group Users) and Upload Permissions for the groups they administer.

# 1. [Agents](https://github.com/fossology/fossology/wiki/Agent)

In FOSSology are various different agents for the specific use cases, like different license detection agents, copyright agents, ECC etc.


Agent > Monk: renew the Monk revision, so Monk runs again on uploads it already scanned (for example after license texts changed).

# 2. [Buckets](https://github.com/fossology/fossology/wiki/Buckets)

Duplicate Bucketpool, see [[Admin-Buckets]].

Bulk > Bulk Text Export: export the bulk texts of a user or group as CSV or JSON.


# 3. [Customize - Configuration Variables](https://github.com/fossology/fossology/wiki/Customize-%E2%80%90-Configuration-Variables)
Configuration Variables can be set here, like
* Banner Message
* General access rights
* Link to logo
* size for lists and pages
* OIDC Management
* Password rules
* Token rules
* Release number
* General Report Content
* SMTP Management
* ScanOSS management
* Link to SW360
* SW Heritage
* Upload Management
* Kotoba delimiters, LicenseDB, OSSelot, Reuser (auto select), Upload from Server (whitelist, allowed hosts), Support link, License Types, URLs (FOSSology, ClearlyDefined), REST API tokens and CORS origins

# 4. [Dashboards](https://github.com/fossology/fossology/wiki/Dashboards)
Dashboards about 
* Jobs
* Folder and Uploads
* Database
* Agents
* Statistics


# 5. [Fossdash Management](https://github.com/fossology/fossology/wiki/Fossdash-Management)

Settings for sending metrics to a FossDash server; see [[FossDash:-Deploy-and-Configure]] for the server.


# 6. [Groups](https://github.com/fossology/fossology/wiki/Groups)
Management of the groups, like adding, editing (renaming), deleting and managing users in groups


# 7. [License Admin](https://github.com/fossology/fossology/wiki/License-Admin)

Licenses, acknowledgements, Import and Export can be managed here from UI, as well as candidate licenses, standard comments and compatibility rules (with YAML rules export/import).


# 8. [FOSSology Maintenance](https://github.com/fossology/fossology/wiki/FOSSology-Maintenance)
Maintenance jobs can be run here from the UI.

# 9. [Obligation Admin](https://github.com/fossology/fossology/wiki/Obligation-and-Risk-Administration)
License Obligations, Risks, Rights and Restrictions can be managed here.

# 10. [Scheduler](https://github.com/fossology/fossology/wiki/Scheduler)
The Scheduler is managed here from the UI.

# 11. [Tag](https://github.com/fossology/fossology/wiki/Tag)
Creating tags, and enabling or disabling the tag display per upload.

# Text Management

Custom text phrases for the [[Kotoba]] agent: Add, List, CSV/JSON Import and Export.

# 12. [Upload Permissions](https://github.com/fossology/fossology/wiki/Edit-Uploaded-File-Permissions)
The permissions for specific uploads can be managed here.

# 13. [Users](https://github.com/fossology/fossology/wiki/Users-Management)
User Management and Token Generation

### [Technical Overview - Access Control](https://github.com/fossology/fossology/wiki/Access-Control) 
A more technical overview to manage User rights and the rights on uploads.

