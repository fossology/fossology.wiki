What you could do in order to get staretd. This page summarises first steps in order to get familiar with the project. It lists reading and links and first activities when being new to the project.

#### Domain Knowledge and Learning About Open Source Liceses ####

Some characterise Fossology as a text scanner finding Liceses in files. In fact while true, the domain of open source liceses compliance is more complex and has some specialities. In order to get a start on the topics you could read:

* http://en.wikipedia.org/wiki/Open_source
* http://en.wikipedia.org/wiki/Open-source_license
* http://en.wikipedia.org/wiki/Free_software_license
* http://opensource.org/osd
* http://www.gnu.org/licenses/license-recommendations.html
* http://www.gnu.org/licenses/license-list.en.html

#### Fossology Introduction ####

So Fossology is a software project, mainly carried out by people at HP. But it is a community software project having also several other contributors. It is public and therefore there a lot of resources freely available in the Internet. As general information about Fossology you could:

* watch some introductory video cast of a talk about fossology: http://www.youtube.com/watch?v=HcCtyZLQG6E
* watch its second part: http://www.youtube.com/watch?v=LzILjbiFiuk
* see the general presentation: http://www.ow2.org/xwiki/bin/download/Events/Corporate_Networking_Meeting/OpenSourceComplianceToolsetFOSSology.pdf
* read the main paper about fossology, from its kind of lead developer: http://ifipwg213.org/system/files/p47-gobeille.pdf
* check the project web site: http://www.fossology.org/projects/fossology
* play with the online deployed test version of fossology: https://fossology.ist.unomaha.edu/

#### FossologyNG ####

FossologyNG is the effort at Siemens in order to enhance Fossology for the Siemens-internal needs. It takes the community version of Fossology and develops further features based on that. In order to start with the project, you could get a start with the infrastructure:

* Check out the software and try to build it. See the documentation of teh SVN at: https://emlin.mchp.siemens.de/trac/FOSSologyNG/wiki/SVN-Organisation
* See how you can easily deploy FossologyNG in aVM on your computer using VirtualBox and Vagrant:
 * Getting started with Vargrant: http://docs.vagrantup.com/v2/getting-started/
 * See the brief and quick description of starting a Vagrant-based VM: [wiki:Vagrant-QD] 
 * Check the details of the Vagrant items available for FossologyNG: [wiki:Testing]

#### Testing Testing Testing ####

For development, etesting extremely important. every developer should be familier with the Fossology built in tests. In oder to get started with that you could:

* read the basics about Fossology testing: http://www.fossology.org/projects/fossology/wiki/Testing_Basics
* read the testing infrstructure of the communicty Fossology project: http://www.fossology.org/projects/fossology/wiki/Testing_FOSSology
* read (mabye just checking again) what has been done in the FossologyNG project: [wiki:Testing]
* run the LastGoodNomosTest for example on your machine.
* write a unit test for some feature of your colleagues where not unit test was created (happens) and add this to the test suite

#### First Own Steps ####

Then as initial development step, in order to understand FossologyNG, a licnese to the scanner can be added. That means, you could:

* find a license, that is currently not covered by FOssologyNG
* add this license to the database
* add the licese recognition capability to the Nomos scanner in order to let the Nomos find the license
* check in the UI if everything is allright and if the licese is recignized correctly
* add a test case accordingly as done with the other licenses
* the use the Fossology tests to make sure you did not damage existing (license scanning) capability and check that your added test runs as well
* ask Michael if you could commit this to the FossologyNG mainline :)

#### Alternative to First Own Steps: Agents ####

As an alternative you could also check how to write your own agent for FossologyNG. Agents are the basic conept of workers in Fossology. For example, the license scanner is implemented as an agent. An instance of an agent is deployed by the scheduler to performa a job. If multiple instaces of the same agents are required (for example in order to scan different software packages at the same time), then the scheduler creates the instances accordingly.

You could write your own simple agent that does something tiny. For example, you could write an agent that finds inappropriate source code comments or simply "TODO" comments in source code as they could point out vulnerabilities or instable code. You could start with reading the following link:

* http://www.fossology.org/projects/fossology/wiki/How_To_Create_An_Agent

Then you implement the agent, but mind that are some tasks involved with this one,l ike make the agent available for selection in the user interface and so on ...

#### You Could ####

If you like coding you could check this: http://www.youtube.com/watch?v=U9Q4YE6b9dI -> http://en.wikipedia.org/wiki/Demo_%28computer_programming%29 Have Fun.