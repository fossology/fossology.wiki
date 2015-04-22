The FOSSology job scheduler is a daemon that periodically checks the job queue and spawns agents to run scans.  Multiple jobs can be run simultaneously as defined in fossology.conf.

## Terminology

* **job stream**: A list of all the job steps queued at the same time for an upload.  For example, all the job steps (programs) necessary to get a particular upload from unpack through all of its scans.
* **job**: a specific step in the process of working on an upload. Each job would be associated with a different type of agent. For example if a person uploaded a .tar file and wanted license and copyright analysis run on the file, there would be a job for the unpack step, a job for the license step and a job for the copyright step.
* **agent**: The actual process that the scheduler will spawn and be communicating with. An instance of the copyright scanner would be an example of an agent. A job is a scheduler construct used to run an agent process.

## Scheduler Architecture

We have decided upon using a classic client server communication style for both the agent communication and the UI communication. Every time a new communication channel is needed (whether with the agents or the user interface), the scheduler will create a new thread to manage the communications with that channel. This makes the communication logic much simpler.

Within the scheduler, the master thread would take a job out of the job queue and perform the SQL query to get all of the information that will be passed to the agent. It then creates a new job with this information by spawning a new thread for each agent that it is going to have run on this data. These threads perform the IO with the agents and report any status changes back to the master thread so that it can take action.  

* Scheduler can take advantage of multiple processors on whatever machine it is running on. 
* Simplified code for communicating with agents since all IO would be blocking instead of non-blocking. 
* Master thread can not get swamped with communications between the agents and can concentrate on managing new jobs. 
* Uses GLib
* Job queue is implemented in db tables: 
   * job  - _the job stream_
   * jobqueue  - _individual jobs_
   * jobdepends - _job dependencies (for example, you can't run buckets until the license scan is done)_

## Configuration files
The scheduler uses two configuration files, fossology.conf to define critical system parameters and agent specific config files.

###  fossology.conf 
This is the master configuration file for the FOSSology installation.  It is divided into sections in square brackets, like **[FOSSOLOGY]** followed by key-value pairs.  Comments start with a semicolon.  By default the fossology.conf file is installed in /etc/fossology for packages and /usr/local/etc/fossology for source installs.

```
**Sample fossology.conf**

[FOSSOLOGY]
; These define the scheduler port and host
port = 24693
address = localhost

; Repository file hierarchy depth
; For example, a depth of 3 would result in a file being saved in a directory like files/0f/23/e2/
; Each directory level is the first, second and third characters of the filename being saved.
depth = 3

; Location of the file repository
; This is the location of all the uploaded files, job log files and temporary storage used for unpacking uploads.
path = /srv/fossology/repository

; proxy settings that will be used by fossology agents
; NOTE: there must me NO spaces between items because these strings are used as is with wget.
; examples:
ftp_proxy = http://web-proxy.mydomain.com:3128 
no_proxy = 'localhost,.mydomain.com'
http_proxy  = http://web-proxy.mydomain.com:8088
https_proxy = http://web-proxy.mydomain.com:8088

[HOSTS]
; Define hosts available to analyze files. 
; Format: {simple name} = {qualified domain name} {configuration directory} {Max simultaneous agents to run} 
; **AGENT_DIR** can be used instead of the configuration directory path.
; Here is an example for a system that uses 6 other servers as slaves to run scans
localhost = localhost AGENT_DIR 1
binky       = foagent2.mydomain.com /etc/fossology 5
crookshanks = foagent3.mydomain.com /etc/fossology 5
firenze     = foagent4.mydomain.com /etc/fossology 5
hedwig      = foagent5.mydomain.com /etc/fossology 5
hermes      = foagent6.mydomain.com /etc/fossology 5
bane        = foagent1.mydomain.com /etc/fossology 5

; A much simpler example would be if you are only running FOSSology on a single server.  In that case
; you may only need something like:
; localhost = localhost AGENT_DIR 10

[REPOSITORY]
; This defines how the repository is distributed among your servers.
; Format: {simple name} = {repository area} {Start} {End}
; The Start/End are the directory names (see Repository file hierarchy depth above)
; The repository area would be "files" or "gold", but '*' is shorthand for all areas.
bane[] = * 00 2a
crookshanks[] = * 2b 54
binky[] = * 55 7f
firenze[] = * 80 aa
hermes[] = * ab d4
hedwig[] = * d5 ff

; A simple case for a single server running FOSSology would have all the repository files on localhost:
; localhost[] = * 00 ff

[DIRECTORIES]

; Project Name and Group 
; Do not change after installation since PROJECT and PROJECTGROUP is used in installation 
; directory names and ownership.
; Use PREFIX to install multiple copies of FOSSology.
PROJECT=fossology
PROJECTGROUP=fossy

; all the directories in this section were chosen to be LSB compliant.
; see http://www.linuxfoundation.org/collaborate/workgroups/lsb 
; base of the program data tree
PREFIX=/usr

; executable programs that users run
BINDIR=$PREFIX/bin

; executable programs that sysadmins run
SBINDIR=$PREFIX/sbin

; object code libraries
LIBDIR=$PREFIX/lib

; header files
INCLUDEDIR=$PREFIX/include

; executables/libraries that only our project uses
LIBEXECDIR=$PREFIX/lib/$PROJECT

; non-arch-specific data
DATAROOTDIR=$PREFIX/share

; non-arch-dependent program data
MODDIR=$DATAROOTDIR/$PROJECT

; local state
LOCALSTATEDIR=/var/local

; project local state
PROJECTSTATEDIR=$LOCALSTATEDIR/lib/$PROJECT

; Scheduler log directory
LOGDIR=/var/log/$PROJECT

[EMAILNOTIFY]
; This section allows the scheduler to send email notifications to users when their
; job stream has finished. Both the header and footer for the email are
; in text files in the fossology system configuration directory (the same
; directory that contains this file). The subject is simply the subject that
; will be used in the email notification.
header  = sampleheader.txt
footer  = samplefooter.txt
subject = FOSSology scan complete
client  = /usr/bin/mailx
```

### Agent.conf's

With the new scheduler each agent will come with its own configuration file.

Each configuration file must provide the following:

* command: the command line that will be used when starting the agent

* max: the maximum number of instances of this agent running concurrently, -1 for no max.

* special: list of anything special about the agent.

Possible special falgs:

* **EXCLUSIVE** -- the agent will not run concurrently with any other agents

* **NOEMAIL** -- when the agent finishes running, it will not generate an email notification

* **LOCAL** -- only run this agent on the same computer as the scheduler

An example Agent.conf for copyright:

; scheduler configure file for this agent
[default]

; command: The command that the scheduler will use when creating an instance of this agent. 
; This will be parsed like a normal Unix command line.
command = copyright

; max: The maximum number of this agent that is allowed to exist at any one time. 
; This is set to -1 if there is no limit on the number of instances of the agent.
max = -1

; special: Scheduler directive for special agent attributes.
; A comma separated list of values.
; Directives:
;     EXCLUSIVE: the agent cannot run concurrently with any other agent.
;     NOEMAIL: do not send notification emails when this agent finishes.
;     LOCAL: only run this agent on the same computer as the scheduler.
special = 


## Common UI changes

The old scheduler had different modes for running with command line input and without command line input. The new version of the scheduler removes this distinction and provides a single point of entry for both the GUI and the CLI. To accomplish this the scheduler will listen on a port specified in the conf file. Anytime a new connection is made on the port, the scheduler will open a set of sockets for the connection and wait for credentials. Anytime someone logs into the web interface, the web interface will open a new connection to the scheduler and forward the persons credentials. This means that the CLI can be another program that also opens a connection on the port and forwards anything entered to the scheduler. After any command is entered, the scheduler will respond with received on the same socket. This response will be sent, even for commands that already have a response, such as status.

This is very nice from the scheduler's point of view since both the GUI and the CLI can be treated identically. It also simplifies many of the notification procedures within fossology:

*Currently every job stream ends with a job that informs the UI that it has successfully run, in the new version the scheduler can simply inform the GUI that it is finished. Instead of the scheduler status needing to be monitored.

*Currently the scheduler status is saved in the database. This is not a good practice since the scheduler status isn't persistent information and would change if the system were to crash. For the new scheduler, the GUI will simply be able to ask the scheduler for its status using a socket authenticated by whoever requested the status.

*It will be possible to create a CLI for a scheduler that is already running. This has the added advantage that many actions that would currently require a scheduler restart can simply become commands entered using the CLI. Ideally, the only thing that should need a scheduler restart is a re-installation of fossology or the scheduler.

List of commands that can be sent to the scheduler: * **close**: This is technically to the GUI or CLI, this will close the connection to the scheduler. * **stop**: The scheduler will gracefully shutdown. Depending on what is currently running, this could take some time. * **pause <job_id>**: The job provided will pause. All agents associated with the job will stop using processor power. * **agents**: The scheduler will respond with a space separated list of valid agents * **reload**: The scheduler will reload the configuration information for the agents and hosts. * **status**: The scheduler will respond on the same socket with all of the status information * **status <job_id>**: the scheduler will respond with a detailed status for the specific job * **restart <job_id>**: the scheduler will restart the job specified. Used exclusively on jobs that have been paused, if the job isn't paused this will error. * **verbose <level>**: the verbosity level for the scheduler will be changed to match level. * **verbose <job_id> <level>**: the verbosity level for all of the agents owned by the specified job will be changed to level. * **priority**: changes the priority of a particular job within the scheduler, this does not change the priority of the related job in the db. * **database**: this causes the scheduler to check the database job queue for new jobs.

The only command that should produce a response from the scheduler is the status command. If a job_id is not sent with the command the response will look like this and there will be one line for each job following the initial line: # scheduler:[#] daemon:[#] jobs:[#] log:[str] port:[#] verbose:[#] # job:[#] status:[str] type:[str] priority:[#] running:[#] finished[#] failed:[#] # job:[#] status:[str] type:[str] priority:[#] running:[#] finished[#] failed:[#]

.

.

. # end

If a job_id is provided then the formating will look like this and there will be one line line for each running/finished/failed agent after the initial line: # job:[#] status:[str] type:[str] priority:[#] running:[#] finished[#] failed:[#] # agent:[#] host:[str] type:[str] status:[str] time:[str] # agent:[#] host:[str] type:[str] status:[str] time:[str]

.

.

. # end

It is also important to note that if a user or the scheduler pauses another job it only releases the job's hold on the processor. Any memory that has been allocated by the agents that belong to the job will remain allocated.

## What is What and Who owns Who

One of the goals of the new scheduler is to make it easier to understand how information is processed within the scheduler. This section is an explanation of exactly that. For this it is important to understand some of the inner workings of the new scheduler, and specifically how it is multi-threaded. The multi-threading within the scheduler is there simply to facilitate communication with the agents and any UI currently connected to the scheduler. Every time a new agent is created, a new thread is spawned to manage its communications. If the communication thread receives anything that would involve changing a data structure internal to the scheduler, it passes the information off to the main thread instead of changing it personally. This is done to simplify the need for locking large data structures and to hopefully eliminate the possibility of a race condition within the scheduler. The communication threads send information to the main thread using events. The communication thread will package the function and arguments and pass it to a concurrent queue that the main thread is waiting on.

When a new job stream is found in the job queue, the scheduler will create only the jobs for that job stream that have all the preconditions fulfilled. Once created the jobs will have agents allocated to them. Allocated agents belong to the job and will remain in the scheduler's data structures until the job is removed from the system. Even if agents fail, the information about what the agent was processing is needed since it will be given to a different agent in an attempt to resolve the failure. Therefore, within the system, a job stream owns jobs, and these jobs own agents. Jobs are responsible for cleaning up any agents allocated to them.

Within a job, when an agent is ready for data, it will inform the main thread that it is waiting. The main thread will then take a chunk of data from the job that the agent belongs to and allocate it to the agent. The main thread will then inform the communication thread that there is pending data. The communication thread will then be responsible for sending the data to the corresponding process. It is important to note that the communication threads are using blocking IO on the pipe from the corresponding process. The only way for the main thread to wake a communication thread is to write to this pipe. As a result, any string that starts with "@" is reserved as a communication from the scheduler instead of the corresponding process. Writing anything that starts with "@" to stdout within an agent will result in undefined behavior.

## Log file improvements

**The improvements suggested below have been implemented and documented** [here](http://www.fossology.org/projects/fossology/wiki/How_to_Interpret_the_log_files)

The current log file is hard to read and understand. Messages are interlaced, their source is hard to decider and the formatting leaves something to be desired. Since the scheduler is getting a complete rewrite, it seemed like a important step to create new logging guidelines. Several steps have been taken to ensure a much more readable log file:

* before all log messages, in addition to the time stamp a source will be included. Sources will be in all caps in an attempt to make them easier to identify.

* all agent messages will include the job that owns the agents, the agent's pid and the type of agent (i.e. nomos, buckets, copyright, etc...)

* **every** line in the log file will start with the time stamp to make it easier to read.

* messages from agents will be written to a separate log file

Within the logging system there are now going to be 4 different logging functions in an attempt to make the log readable.

* **lprintf**: acts much like a standard printf but prints formated data to the log file. The formating for this data is extremely strict. All lines will be perpended by a time stamp.

* **alprintf**: This will print to the agents log file instead of the printing to the scheduler log file. Other than this it is functionally identical to lprintf

* **vlprintf**: identical to lprintf() but takes a va_list. This provided exactly the same functionality as vprintf() does for printf().

* **clprintf**: identical to lprintf() but should be used when printing to the log file from any thread that isn't the main thread. This essentially creates an event that will call lprintf to prevent messages from getting intermixed.

### Setting Scheduler verbosity

The new scheduler uses a very powerful system for the verbosity levels, it combines the use of a bit mask with standard verbosity levels. This makes it possible to get powerful debugging info while making non-debugging info easy to understand. Any verbose level below 8 will be interpreted strictly as a verbosity level. For these verbose levels, if 1 is turned on, so is verbose level 0. Anything 8 and above will be interpreted as a bit mask for debugging the scheduler. For the bit mask, each bit will correspond to turning on verbosity for a particular source file. The highest order bit is used for things that should be file independent. Currently only the SPECIAL command from the agents is under this category as it can create a large amount of useless information in the log files.

The currently defined levels:

**0**: Scheduler will only print errors. All other logging is disabled

**1**: Scheduler will print errors and notifications. Notifications include the scheduler startup and shutdown messages

**2**: Scheduler will print errors, notifications, and warnings.

The verbosity levels can be set in the fossology startup file (e.g. /etc/init.d/fossology) with SCHEDULEROPT. By default the value is set to

SCHEDULEROPT="--daemon --reset --verbose=1"

The currently define bit mask:

<table>
  <tr>
    <td>mask</td>
    <td>relevant file</td>
    <td>integer value for fo_cli</td>
  </tr>
  <tr>
    <td>00000001000</td>
    <td>job.c</td>
    <td>8</td>
  </tr>
  <tr>
    <td>00000010000</td>
    <td>agent.c</td>
    <td>16</td>
  </tr>
  <tr>
    <td>00000100000</td>
    <td>scheduler.c</td>
    <td>32</td>
  </tr>
  <tr>
    <td>00001000000</td>
    <td>event.c</td>
    <td>64</td>
  </tr>
  <tr>
    <td>00010000000</td>
    <td>interface.c</td>
    <td>128</td>
  </tr>
  <tr>
    <td>00100000000</td>
    <td>database.c</td>
    <td>256</td>
  </tr>
  <tr>
    <td>01000000000</td>
    <td>host.c</td>
    <td>512</td>
  </tr>
  <tr>
    <td>10000000000</td>
    <td>all files</td>
    <td>1024</td>
  </tr>
</table>


The debugging levels can be set using the scheduler command line tool, fo_cli.

.../fo_cli  -v <integer>

NOTE: this can result in very large values for the verbosity level when turning on debugging output. For example, a verbose level of 1016 is the smallest value that will turn on all verbosity levels.

## Agent API

When creating the new Agent API it was goal to make it as easy to use as possible while providing all the power needed by the scheduler. Goals when developing the new api included:

* making the need to print "OK" and "BYE" more transparent.

* adding a set of verbose and error functions that provide correctly formated data to the scheduler.

* make setting up the heartbeat simpler.

* adequate documentation for how the hand shake between the agent and the scheduler should take place.

Towards this goal there were 5 functions created that handle all of the hand shake between the scheduler and the agents.

* **fo_scheduler_heart**: agents should call this to update the number of items processed by the agents.

* **fo_scheduler_connect**: an agent should call this before calling any other api functions or parsing their command line arguments

* **fo_scheduler_next**: an agent can call this every time it needs a new piece of information from the scheduler. When this function returns NULL, the agent should clean up any allocated memory and call the next method.

* **fo_scheduler_disconnect**: This closes the connection to the scheduler and provides the scheduler with the return code of the agent. Anything printed by the agent after this will not get placed in its log file or interpreted by the scheduler.

* **fo_scheduler_set_special**: This allows the agent to set a special attribute about itself. Currently the only option is SPECIAL_NOKILL which causes the scheduler to not kill the agent event if it doesn't seem to be processing information.

There is also now a verbose flags defined by the api. All agents should use this as their verbose flag instead of whatever they are using now. This is implemented this way so that the scheduler is able to change the agent's verbose level. In addition to this flag, there are several verbose macros that can be used to correctly interpret the verbose flag if an agent does not wish to keep track of verbose level personally. All of these macros take the form of "VERBOSE#" where # is the verbose level ranging from 1 to 4. Beyond this they act exactly like a standard printf.

example minimum agents:

```C
/* include the header for the fossology api */
#include <libfossology.h>

int main(int argc, char** argv)
{
  /* before parsing argv and argc make sure   */
  /* to initialize the scheduler connection   */
  fo_scheduler_connect(&argc, argv);

  /* we can set the agent to not be killed    */
  /* even if it appears to be dead            */
  fo_scheduler_set_special(SPECIAL_NOKILL, TRUE);

  /* enter the main agent loop, continue to   */
  /* loop until receiving NULL                */
  while(fo_scheduler_next() != NULL)
  {
    /* current simply provides access to last */
    /* message from the scheduler             */
    printf("%s\n", fo_scheduler_current());

    /* call the heart beat with the number of */
    /* items processed since last call        */
    fo_scheduler_heart(1);
  }

  /* after cleaning up agent, disconnect from */
  /* the scheduler. 0 indicates the agent ran */
  /* correctly. Anything else is a failure    */
  fo_scheduler_disconnect(0);

  return 0;
}
```