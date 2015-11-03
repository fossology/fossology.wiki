**Notice:** The developer documentation is still being migrated from the wiki at http://www.fossology.org/projects/fossology/wiki/Developer_Documentation.  

If you'd like to help this effort, please populate the red links on this page with new pages from the URL above, reformatted in Markdown.

***

## FOSSology Developer Documentation

There are many ways to contribute to FOSSology. If you are a developer and want to submit code, start by discussing what you want to do on our developer mailing list fossology-devel@fossology.org. Submit your patches there or as a pull request. Once we know you a little better and trust your patches, we will give you commit access. You must agree with our licensing choice. All code is under GPL-2.0. If you want your copyright to appear in the code, put it in your patch.

## Components
2. [[Download Source via Git]]
2. [[Documentation Generation]]
3. User Interface
  * [[UI Architecture Overview]]
  * [[Tagging]] (new in 1.3)
  * [[Access Control]] (new in 1.3)
  * [[Permissions and Groups]] (New in v 2.2)
  * [[License Browser filter]]
4. [[Job Scheduler |Job-Scheduler]]
5. [[Repository]]
6. [[Database]]
  * [[fossology-gold the master database schema]]
  * [[License Ref Table]]
  * [[Helpful sql for v 1.2]]
  * [[Useful SQL]]
  * [[DbManager]] for PHP
  * [[DbManager-c]], for the C-Agents
7. Agents
  * [[FOSSology Agents]]
  * [[How To Create An Agent]]
  * [[Writing a FOSSology agent (new work in progress)]]
  * [[HACKING]]
  * [[Nomos]]
  * [[Monk]]
  * [[MonkBulk]]
  * [[Copyright]]
  * [[ECC]], export control and customs as an extension to Copyright
  * [[Package Agent]]
  * [[Maintenance Agent]] (new in 2.4.0)
  * [[Mimetype Agent]]
  * [[Buckets]]
  * [[Writing Agents & Plugins]]
  * [[Programming for the Job Queue]]
  * [[How to query an agent for version]]
8. Plugins
  * [[File Comparing and Diff type plugins]]
9. Process
  * [[Reporting bugs]]
  * [[Definition of Done]]
  * [[Coding Style]]
  * [[Git basic commands]]
  * [Chris Beam's Intro on Git Comments](http://chris.beams.io/posts/git-commit/)
10. Tests
  * [[Test coverage]]
  * [[Install Fossology on a Jenkins Server]]
11. Miscellaneous
  * [[Global System Configuration Variables]]
  * [[File Locations]]
  * Preliminary thoughts on [[REST API]]
  * [[Composer]]
  * [[Namespaces]]
  * [[Autoloading]]
  * [[Dependency injection]]
  * [[PHP Object Baseclass]]
  * [[Known Security Risks]]
  * [[PHP Debugging with Apache]]
  * [[Twig]]

## Testing Documentation
If you are a developer of FOSSology or want to do some testing for the project see the Testing FOSSology area of this wiki.

If you just want to run the tests or learn about them see the Running FOSSology Tests area of the wiki.
  * [[Testing FOSSology]]
  * [[FOSSology Automation]]

## Release Documentation

This documents the nuts and bolts of producing a FOSSology release.

  * [[Release Notes]] (from 1.3 onwards)
  * [[Release Process]]
  * [[Release Testing]] - Document the minimum tests necessary to pass before releasing
  * [[How to create a new release]]
  * [[Building FOSSology packages|Building Fossology using pbuilder]]
  * [[FOSSology Debian Package Process]]
  * [[Tag and Create packages for new release]]