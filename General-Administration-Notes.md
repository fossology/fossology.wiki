## FOSSology General Administration Notes

FOSSology is a Linux server application. As such, basic knowledge of administering Linux application is very helpful for a successful installation of FOSSology. For demo or maybe personal purposes (or running the command line tools), the default settings when installing FOSSology might be OK, but using FOSSology as a server with multiple users, adjustments on the setup a required.

This document serves as an overview. For detailed technical background information, pls. see the separate [[Configuration and Tuning]] page.

### Introduction

FOSSology is a kind of LAMP application. In fact, instead of the MySQL server in LAMP application, PostgreSQL is used. In summary FOSSology uses the following technologies:

* PostgreSQL as database server
* The file system for storing the unpacked uploads and also reports generated
* Apache Web server for serving PHP pages. Accordingly, mod_php, the module for processing PHP sites is required
* PHP, as you might have guessed is being used to generate the Web pages.
* Some analysis agents are written in C/C++
* Linux as the underlying OS

### Apache Web Server

The Apache Web Server is a key element for serving the Web pages. Accordingly a number of tasks are required for setting up a serious deployment, which include:

* Using the Apache configuration that come with FOSSology to adjust URL path, server name or port settings.
* Adding your own security settings, access control or that sort what you might need.
* Maybe, for larger installations, tune the settings of allowed sessions.
* Configure the use of certificates for serving the Web pages over `https`.

A basic Apache [[site configuration file|https://github.com/fossology/fossology/blob/master/install/fo-apache.conf]] is provided as part of the installation.

### PHP and mod_php

FOSSology uses PHP to build and serve pages. Accordingly, the PHP settings may require adjustments when it comes to a larger amount of users or larger packages. The `php.ini`file require the following adjustments:

* The maximum size for uploading packages, which accordingly requires a change also for the maximum size for a `POST` request.
* The maximum memory size of a session

The following [[script|https://github.com/fossology/fossology/blob/master/install/scripts/php-conf-fix.sh]] used by the installation of FOSSology gives more technical insights.

### PostgreSQL

PostgreSQL is a rather sophisticated database server. As such configuration options require understanding about database servers and also are required to tune the system for processing larger OSS packages, such as the Linux kernel. There is a detailed description on the page [[Configuration and Tuning]], just as some general points here:

* Access in a productive environment could consider changing the database password, the settings are found in /etc/fossology/Db.conf (but normally accessing the DB server from outside of the system is not easy possible after installation.
* Memory tuning should consider that views and such should increase the work_mem from the default value to 32MB as a good start to work with packages as the Linux Kernel. Keep in mind that each session uses this amount of memory, so if plan to have 20 users concurrently (which is an excessive case already for an application like FOSSology), maybe each user having eight sessions open, this would translate to 5GB of RAM for this part alone.
* When running FOSSology, it might be a good idea to reindex the database from time to time (maybe every week end). As mentioned in the detailed [[Configuration and Tuning]], is another important point to consider.
* The [[page from the PostgreSQL project|https://wiki.postgresql.org/wiki/Performance_Optimization]] is also a good read.


