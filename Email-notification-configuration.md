# Email notifications
FOSSology have the capabilities of send an email to the users every time any of their job finishes, i.e when every agent assigned for the job finishes their task. This can be configured by following the steps in this page.

## Enabling email notification for users
While adding or editing a user, there is an option to either enable or disable the email notification for the user. If the option is enabled, the user will receive email notification on their job completion else not.

## Setting up the email client
During installation, every Linux distribution comes pre-installed with an email client. Generally this is located at `/usr/bin/mailx`. This client is enough to send emails to users of same machine, but this client alone is not enough to send emails to outside world which is dominated by SMTP protocol. The email client requires a component called as **Mail Transfer Agent (MTA)** which comes with superpowers and help the email client to send mails on several different protocols like SMTP, POP, etc.

Most popular MTAs available at the time of writing this page are:
1.  Postfix
2.  Exim
3.  qmail
4.  Sendmail

More information is available here [http://shearer.org/MTA_Comparison](http://shearer.org/MTA_Comparison).

Install your preferred MTA and configure it accordingly. If you prefer not to use an MTA, you can use `heirloom-mailx`. It is an email client which does not require a MTA and support various email protocols including SMTP and POP.

After setting up your email client and/or MTA, you must provide the absolute path to the email client executable in the `fossology.conf` (`install/defconf/fossology.conf.in`) under the header `[EMAILNOTIFY]` and name `client`.

If you are using a MTA, the MTA stores the connection string to the email server and thus, no more required in the fossology.conf and the value for `client` field can be replaced with `/usr/bin/mailx`.

### Heirloom-mailx
If you are using `heirloom-mailx` and don't want to install a separate MTA.

To install `heirloom-mailx` in Debian based distro: `sudo apt-get install heirloom-mailx`

To install `heirloom-mailx` in Red-Hat based distro: `sudo yum install mailx`

You must provide the connection information to the email server to the email client. This can be done with the following syntax:

`client = "/usr/bin/mailx -S smtp='<smtp-server>:<port>' [-S smtp-use-starttls] -S smtp-auth=<none|plain|login> -S smtp-auth-user='<user>@<domain>' -S smtp-auth-password='<password>' [-S ssl-verify=<ignore|strict|ask|warn>]"`

The same arguments can be stored in a secure file and leave the client value as `client = /usr/bin/mailx`. The file should be placed as `/home/fossy/.mailrc` with the following content:

```
set smtp=<smtp-server>:<port>
set smtp-user-starttls
set smtp-auth=login
set smtp-auth-user=<user>@<domain>
set smtp-auth-password=<password>
set ssl-verigy=ignore
```

and securing the file as `chmod 600 /home/fossy/.mailrc`. More information at [heirloom-mailx man page](https://manpages.debian.org/stretch/heirloom-mailx/heirloom-mailx.1.en.html).

## Setting up email body

Every email sent by FOSSology utilities two different files namely a header and a footer template and a few macros which can be placed in these templates as a placeholder. These macros are expanded at the runtime.

### The email header

Email header is the file which comes first in the email body. It is a simple text file and a sample is located in `install/defconf/sampleheader.txt`. The file can be changed, renamed or placed somewhere else with read access for `fossy` user. The location of the file is located in the fossology.conf file (`install/defconf/fossology.conf.in`) under the header `[EMAILNOTIFY]` and name `header`. You can provide an absolute path or a relative path to fossology.conf file.

### The email footer

It is same as the header file but it is placed after the header file in the email body. Sample file can be located in `install/defconf/samplefooter.txt`. The path of the file is stored in fossology.conf file under the header `[EMAILNOTIFY]` and name `footer`.

### Email subject

The subject of the email being sent by the FOSSology is located in fossology.conf under the header `[EMAILNOTIFY]` and name `subject`. To change the subject, simply modify the field.

### Macros

FOSSology currently support following macros in ether the header or footer file.
1.  $UPLOADNAME

    Replaced by the name of the file that was uploaded.
2.  $BROWSELINK

    Replaced by the URL that will link to the upload in the browse menu of the user interface.
3.  $JOBQUEUELINK

    Replaced by the URL that will link to the job queue.
4.  $SCHEDULERLOG

    Replaced by the URL that will link to the log file produced by the agent.
5.  $UPLOADFOLDERNAME

    Replaced by the absolute path of the folder that the upload was stored under.
6.  $AGENTSTATUS

    Replaced by a detailed list of agent run on the upload with their job ID, name and pass/fail status and a direct link to agent log file in case of failed agent.
7.  $DB.<table_name>.<column_name>

    This macro is currently unimplemented.
