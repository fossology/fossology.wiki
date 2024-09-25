# 1. Status - all server jobs

![image](https://github.com/fossology/fossology/assets/9692764/45617229-50d7-475e-94ca-a0e98d342684)

This status page gives you the information about all server jobs in a table. Mainly how many jobs that are currently running or in a queue to start and also approximate time to finish the job.

* **Agent name:** Name of the agent that is currently running.
* **Running:** Number of jobs that are currently running for that agent.
* **Pending:** Number of jobs that are in a queue for that agent.
* **ETA:** Time required to finish the current running job of that agent.

# 2. Folder and Upload dashboard

![image](https://github.com/fossology/fossology/assets/9692764/4bc465fe-f268-4664-9c39-52b9b074b434)

In Folder and Upload dashboard you can see all uploads in the selected folder irrespective of group with the respective size of the upload and clearing duration.

Clearing duration is only available if the clearing management information (Calculated based on first assigned to a user and same user closes the clearing) otherwise it will be N/A.

It is also possible to search for an upload or to sort it.

In addition, the size of a specific folder shown next to folder selection.

# 3. Overview Dashboard

![overview-dashboard](https://github.com/fossology/fossology/assets/9692764/7cab63f0-e9f2-46e7-b2eb-acea7c5b9b70)

### 3.1 Database Contents

For the given table Metric represent the type like user, upload etc, total represents count, Last Vacuum, Last Analyze are maintenance activity of a specific table/query when this information was extracted.

* Users: Number of users in the system
* Uploads: Number of uploads or components
* Unique files referenced in repository (Count of number of unique files in current repository based on MD5 of file)
* Individual files: all files of all uploads (Count of all files that are there in current repository)
* Discovered Licenses: all discovered licenses (count of all licenses that are discovered by agents & users) in all files in the system.
* Copyrights/URLs/Emails: all findings of the copyright agent (list of all copyrights, emails and URL's).

### 3.2 Active FOSSology Queries

You can find the list of currently active and idle queries with Pid and start time of that query to elapsed (Time since that query is running or idle)

### 3.3 Disk Space

Disk space available for different filesystems, the usage, availability and percentage of usage is shown.
If the disk space is over the threshold of 90 percent, there is a color coding in red.
In note you can all see the filesystem, database and FOSSology conf file locations in server. 

### 3.4 Database Metrics
* FOSSology DB size: Size of the overall DB
* Postgres Version
* Active DB connections: number of active Database connections. 

### 3.5 PHP Info
* PHP Version
* Loaded extensions

# 4. Statistics

Overall statistics of all agent's schedules in current FOSSology server and count of it with description (if any else null).

![image](https://github.com/fossology/fossology/assets/9692764/c5aa0115-2897-4757-ab12-cf633244030b)

![image](https://github.com/fossology/fossology/assets/9692764/3794bbde-c832-45a7-97e4-ff2164d46330)

