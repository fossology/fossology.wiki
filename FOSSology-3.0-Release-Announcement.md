## New Features in FOSSology 3.0

The 3.0 release of FOSSology is major release for the project,  it is including some exciting new features. 

#### Workflow 
* **New User Interface for reviewing licenses for determining concluded licenses**: Instead of providing a separate UI for license conclusion, now a single file view license UI allows for efficient license situation review: highlighted texts and selected licenses are moving together to one view now.
* **New folder navigation**: Jquery based table user interface for downloads including sorting and filtering with more handling attributes per upload 
* **Re-use of license decisions**: At uploading a new file, a user can select existing uploads for reusing already applied license decisions, if the file hash is the same
* **Bulk assignment of license decisions based on text phrases**: When identifying a phrase hinting to particular license (e.g. "license info can be found in readme"), the user can define this text as search string and assign a license decision to every matching file.
* **Auto-decision of the Monk and Nomos scanner find the same license in the same same text area**: If both scanners find the same license by short name, then a license decision can be applied automatically
* **Adding Ninka as optional scanner** : At upload or at scheduling jobs, the user can run Ninka scanner with FOSSology as third license scanner
New UI for editing copyrights | Separate display for URL, E-Mails, copyright statements and authorship notes
Adding the concept of candidate licenses, to let users add licenses as candidates for the system | New licenses must be added carefully to the server database. However, in order not to stop a user a reviewing an upload, candidate licenses can be registered for addition to the server by the server admin
License import and export using a CSV interface | Using CSV formatted files, licenses with the reference texts can be imported and exported to the FOSSology server
Adding readme / copying file generation  | Concluded licenses and copyright statements are written into a text file that is information for the distribution.
SPDX 2.0 file generation | Based on the scan results and concluded licenses, SPDX 2.0 XML format is generated (passes verification tool)

For more information on the features added into this release and historical releases see the [[Release Notes]].

## How to Install 3.0 

## How to Upgrade to 3.0 from 2.5/2.6

## Known Issues
As is to be expected, with any release, there are some significant known bugs that users may run into with this release. The ones we know about at this point (and some of the workarounds), are documented here so you don't need to spend time reporting these bugs again

### New Install
* We're transitioning to a new build system, so prebuilt images are still being created.

### Upgrade 
* none known at this time

### Scanners
* none known at this time

### User Interface
* none known at this time

## More information
### Credits
This release of FOSSology would not have been possible without the efforts of the following
* Developers: Michael Jaeger,  Bob Gobeille, ...
* Testers: Paul Guttman, Oliver Fendt, ...
* Writers: ...

### Participate in FOSSology
* If you are a developer and want to submit code, start by discussing what you want to do on our developer mailing list fossology-devel@fossology.org.  Developer documentation can be found at 

### Reporting bugs
Your comments, bug reports, patches and suggestions will help fix bugs and improve the quality of future releases. Please report bugs using ....TO FILL IN...

### More about FOSSology
You can find out more about FOSSology on the [[www.fossology.org|FOSSology website]] and [[https://github.com/fossology/fossology/wiki/about|FOSSology wiki]].

To sign up for future FOSSology release announcements, please subscribe to FOSSology's general list at:
http:// ... TO FILL IN ... fossology@fossology.org.