Many maintenance jobs can be started from the UI, in **Admin > Maintenance**. The page shows when the last maintenance job ran. More details are on the [[Maintenance-Agent]] page.

[[img/maint/maintenance.png|alt=image]]

* Run all non slow maintenance operations: 
  * This option will run: Validate folder contents, Remove uploads with no pfiles, Normalize priority, Remove orphaned temp tables, Vacuum Analyze and Remove orphaned log files.
* Run all maintenance operations:
  * This option will run the jobs above plus Remove orphaned files from the repository, Reindexing and Remove orphaned rows from database. It does not remove orphaned gold files, expired tokens or older gold and log files; check these separately.
* Validate folder contents:
  * Removes folder entries that point to deleted uploads, and folders that are in no parent folder.
* Remove orphaned gold files:
  * Use this option to remove all the gold files that are not more associated with any upload.
* Remove orphaned rows from the database
  * Use this option to remove all the database extras which doesn't have any file information.
* Remove orphaned log files from the system
  * Use this option to remove all the log files that are not more associated with any upload.
* Normalize priority:
  * Renumbers the clearing priorities of the uploads (the order of the uploads in the Browse list of a group).
* Remove uploads with no pfiles:
  * Removes uploads where there is not a single file attached to it.
* Remove expired personal access tokens
  * You may want to remove the expired personal tokens.
* Remove orphaned temp tables
  * This option will remove all the temp tables that are not usable anymore.
* Vacuum Analyze the database
  * VACUUM reclaims storage occupied by dead tuples. check this option to run it for whole database.
* Remove orphaned files from the repository: This can take a while
  * This option checks and delete the file which doesn't belong to any upload but still exist in file system.
* Reindexing of database: takes 5-10 minutes, so execute only when the system is not in use
  * To reindex all the indexes that are associated with each table (More time based upon data)
* Verbose: turns on debugging output
  * Check this option to print the output of each running job in job log of maintenance agent.
* Remove older gold files from repository.
  * This option will remove all the gold files before the specified date. 
* Remove older log files from repository.
  * This option will remove all the Log files before the specified date.

Once you are ready with the options you may click on "Queue maintenance agent" to start the jobs.
