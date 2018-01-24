_(this page is to prepare the release notes)_

## New Features in FOSSology 3.2

The FOSSology development community is pleased to release 3.2. This release information includes changes for release candidate 1 of this release. 
 
Key features in FOSSology 3.2 are: 

* Import of SDPX files and showing license result along with browse UI of the upload files and folders
* Word processor document (for e.g. LibreOffice, OpenOffice) document summarizing analysis information
* Management of obligations a.k.d. license to-dos for licenses 

After the second release candidate of 3.2, the majority of contributions are therefore in the correction ares (see "fix") and the cleanup of the files and infrastructure (see "chore"). Some statistics:

* Overall, the community has merged about XX pull requests between 3.2 release candidate 1 and this release
* See from release 3.1, there Y pull requests merged.

#### Smaller Features

#### Corrections

#### Improvements on Infrastructure and Testing

#### Improvements on Packaging

## How to Install 3.2

Please refer to the github release page for the files available:

https://github.com/fossology/fossology/releases/tag/3.2.0

Unfortunately, the package building infrastructure is moving currently and we do not seem to be stable on the package generation right now.

Fossology uses PHP and Postgresql. Depending on your systems capabilities, you might want to adjust PHP memory settings and Postgresql deployment settings. Please have a look at:

http://www.fossology.org/projects/fossology/wiki/SysConfig

## How to Upgrade to 3.2 from 2.5/2.6

Please upgrade from 2.5/2.6 to 3.0 and then try to update to 3.2: Successful migration from 2.5 / 2.6 was one of the topics we have put a lot of care for when looking at 3.0. But from then on, no issue with migrations of previous versions were reported. From a source point of view, we have no doubts that it works. 

Unfortunately, the package building infrastructure is moving currently. The works on the release were independent from the moving of the server and thus the release is ready, but the package building server is not. News regarding the new package build infrastructure will be on the mailing list.

## Known Issues

As is to be expected, with any release, there are known bugs that users may run into with this release. The ones we know about at this point (and some of the workarounds), are documented here so you don't need to spend time reporting these bugs again.

An overview about current bugs can be seen at: https://github.com/fossology/fossology/issues?q=is%3Aopen+is%3Aissue+label%3Abug

As a general issue, the package building infrastructure is not present at the current time. Therefore, installation from the following methods:

* Provided Debian 8 packages: https://github.com/fossology/fossology/releases/tag/3.2.0
* Using a vagrant script (such as the one provided in the project root structure)
* Using the docker-based deployment, see the project [Readme](https://github.com/fossology/fossology/blob/master/README.md) file
* Install from source: https://github.com/fossology/fossology/wiki/Install-from-Source

### New Install

* We are transitioning to a new build system, so prebuilt images are still being created.
* Did we mention that PHP and Postgresql likely requires adjustments? Please have a look at http://www.fossology.org/projects/fossology/wiki/SysConfig

### Upgrade 

* none known at this time

### Scanners

* Some licenses have been added to Nomos, as such, old scanner findings could be updated.

### User Interface

* Developers use Firefox and Chrome, sometimes Safari. Maybe, with other browsers, there could be UI issues. 

## More information

### Participate in FOSSology

If you are a developer and want to submit code, start by discussing what you want to do on our developer mailing list fossology-devel@fossology.org.  Developer documentation can be found at 

  https://github.com/fossology/fossology/wiki

### Reporting bugs

Your comments, bug reports, patches and suggestions will help fix bugs and improve the quality of future releases. Please report bugs using the issue tracker of the project:

  https://github.com/fossology/fossology/issues

### More about FOSSology

You can find out more about FOSSology on the https://www.fossology.org/ and https://github.com/fossology/fossology/wiki.

To sign up for future FOSSology release announcements, please subscribe to FOSSology's general list at:
http://lists.fossology.org/mailman/listinfo/fossology