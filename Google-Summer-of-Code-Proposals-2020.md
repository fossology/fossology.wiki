(transferred from https://github.com/fossology/fossology/issues/1587)

## Intro

We from the fossology project would like to apply for GSOC. Please see two main resources for finding out more FOSSology in general:

* https://www.fossology.org
* https://github.com/fossology/fossology/wiki

## Interested in Application? - Getting Grip

If you are interested in an application - great! We encourage your application. So the question is how to get started with the topic, just a few points:

* check https://www.fossology.org and these Github pages
* maybe check some initial intro at https://github.com/fossology/fossology/wiki/New-at-FOSSology%2C-You-Could-...
* https://www.fossology.org/get-started/basic-workflow/
* https://www.fossology.org/get-started/basic-training/
* https://fossology.github.io/
* try to install fossology, either using vagrant or docker
* read the proposed topics
* use the mailing list fossology-devel@fossology.org or contact proposed mentors for further steps
* [Slack invite link](https://join.slack.com/t/fossology/shared_invite/enQtNzI0OTEzMTk0MjYzLTYyZWQxNDc0N2JiZGU2YmI3YmI1NjE4NDVjOGYxMTVjNGY3Y2MzZmM1OGZmMWI5NTRjMzJlNjExZGU2N2I5NGY)
* if you are interested in trying to make contributions, see out issues with the label [ready for newbies](https://github.com/fossology/fossology/issues?q=is%3Aopen+is%3Aissue+label%3A%22ready+for+newbies%22). Maybe you could sort out the workflow and make a first pull request.

## Mentors

So far, the following users have opted themselves

* @ag4ums
* @GMishx
* @shaheemazmalmmd 
* @mcjaeger
* @sandipbhuyan

Interested in becoming a mentor? please reach out to us!
  
## Topic Proposals

### License Compatibility Agent

FOSSology finds licensing statements in OSS Software. In some cases, multiple licenses are found. Then there can be a problem if licensing is not compatible with each other in the same package. See following cases:

* https://en.wikipedia.org/wiki/License_compatibility
* https://wiki.creativecommons.org/wiki/Wiki/cc_license_compatibility
* https://www.gnu.org/licenses/license-compatibility.html
* https://github.com/Open-Source-Compliance/Sharing-creates-value/blob/defining-capability-map/Tooling-Landscape/Unanimous-Understanding/OC-Reference-Tooling-Capabilities-Glossary.md#compliance-checker

Since the FOSSology agents find licenses and also the user can conclude licensees, there will be a definitive set of licenses for a package. Then, functionality could compute conflicts between the licenses and show this in the UI as well write it to the unified report.

**The goal is to show users incompatible licenses** based on the existing license incompatibility analyses. It is not part of the project to assess which licenses are incompatible to each other. This is already available data. The goal is to find an appropriate model for such data and display it to the user in the Web UI and the document reporting.

Good read: https://dwheeler.com/essays/floss-license-slide.html

| Category | Rating |
| ---- | ---- |
| Low Hanging Fruit | - |
| Risk/Exploratory | *** |
| Fun/Periphial | **|
| Core Development | *|
| Infrastructure | - |

### Dashboard

FOSSology generates large set of data which can be exported to some time-series database and visualized with help of different visualizer software.

The basic idea is to write a script/agent which will run periodically on FOSSology DB and export following data which can be consumed by a time-series DB like Prometheus or InfluxDB:
- No. of uploads stored in FOSSology at the time
    - Upload should contain extra meta data like which group uploaded it, size, etc.
- No. of unique upload hashes in FOSSoloy at the time
- No. of times an agent was run.

With help of such data, following visualizations will be easier on a tool like Grafana:
- Line graph of uploads
    - Which can be filtered based on group
    - Also can show total file size stored by FOSSology for uploads
- Line graph for agents (combined and individual)
    - Can also show agent run duration

**The goal is to help administrators** and serve providers for FOSSology to understand the usage of the system and maybe even provide more accurate billing of the service based on usage data. The goal is also to understand trends and usage of Open Source components in an organisation.

| Category | Rating |
| ---- | ---- |
| Low Hanging Fruit | - |
| Risk/Exploratory | *** |
| Fun/Periphial | *** |
| Core Development | *|
| Project Infrastructure | - |

### Rewrite FOSSology UI with Angular/bootstrap

FOSSology already have template based UI with the help of Symfony-Twig. In addition, FOSSology is using jQuery-UI, datatable, etc. to generate the pages. These are running for long and FOSSology needs a fresh view. Idea is to rewrite the UI using new technologies like Angular, Bootstrap, Vue.js or ReactJS. The twig-based templating could be considered for reuse.

The FOSSology UI initiated very HTML-90s style which works but does not look good today. A simple HTML has also the advantage that it runs from a variety of machines and different platform. Moreover, some of the PHP scripts even do not return HTML but just character streams. Today, the user base of FOSSology has grown and many persons use the Web UI. **The goal of this project **is to consistently provide a new UI technology to FOSSology which help to build more modern pages.

| Category | Rating |
| ---- | ---- |
| Low Hanging Fruit | - |
| Risk/Exploratory | * |
| Fun/Periphial | * |
| Core Development | *** |
| Project Infrastructure | - |

### New Search

Search in FOSSology needs to be enhanced: currently, it is not nice to search for a file / folder / upload. Not even considering "all packages which contain a license X".

Right now the search only applies to filename-based search and both the interface for posing queries as well as the result view is "very technical". Moreover criteria cannot be combined.

Another additional area of search enhancements would be a search REST interface.

**The goal of this project** is to provide the user with more search capabilities than searching for file names and maybe include wildcards. 

| Category | Rating |
| ---- | ---- |
| Low Hanging Fruit | ** |
| Risk/Exploratory | * |
| Fun/Periphial | ** |
| Core Development | ** |
| Project Infrastructure | - |

### Autoversioning and Packaging

This is a bigger infrastructure topic which is tied also to the technologies already used by the project (Github, travis-ci): Two basic things:

* Every commit to master creates a new version, at patch level. Project can manually decide to make a minor/major version jump. 

* Every version generates package that should be made available somehow.

While this can be done quickly at a minimum level, there are a number of details to make this right. For example, the packaging should also pull changelog and documentation (user documentation and REST) automatically into the distributed software.

**The goal of this project** is to automate the process of providing new versions to the users.

| Category | Rating |
| ---- | ---- |
| Low Hanging Fruit | ** |
| Risk/Exploratory | * |
| Fun/Periphial | ** |
| Core Development | - |
| Project Infrastructure | *** |

## Other Proposals (Partly Work-in-Progress)

### REST API

Extend the REST API: align it with Richardson model level 3: https://martinfowler.com/articles/richardsonMaturityModel.html#level3

### License change detection

As the software evolves in time, so does their licensing. A scenario where a package (say "mylib-v1.2") was scanned by FOSSology and cleaned by a clearing team. The new version of the package (say "mylib-v1.5") was released and uploaded again to FOSSology for clearing. Now, another metric can be generated showing the files from both packages against the change in licensing per file (addition, removal, change of license or new file).

It can generated a table like:
| File path | mylib-v1.2 | mylib-v1.5 |
| :--- | :--- | :--- |
| path/to/file| MIT | MIT |
| path/to/file2 | MIT,BSD | MIT |
| path/to/file3 | GPL-2.0 | GPL-3.0 |
| path/to/new-file | | BSD |