The definition of done helps to set a common understanding for solving a ticket.

### Definition of done policy

* Review points should involve one person from another angle (not just the person you were sitting together with anyways)
* Limit items in review to 5, try to coordinate 
 # Using Github assignments to issues or pull requests
* Open review items require conversation

### Definition of done items

* File headers in file OK
 * GPLv2 w/ classpath exception license
 * Or, if the file is too small, configuration file: license note (see code style)
 * Copyright and author

* Avoid (seriously) compiler warnings
 * Fast forward merge to master
 * That means that merge to master is prepared

* No breaking test
 * Unit testing as it is already present
 * You have more - use them!

* New test
 * For new / added functionality

* Documentation
 * in the Githuib Wiki-Section, if you have done something new
* At least a technical note for newly added functionality

* **Review**
 * Code style
 * DoD items reached
 * Design / architecture issues
 * Upstream / fossology community contribution suitability
 * Issue coverage (does it actually solve the problem?)
 * Explicitly:
```
review-by:anothersw360portaldeveloper@domain.com
```
and
```
tested-by:anothersw360portaldeveloper@domain.com
```
