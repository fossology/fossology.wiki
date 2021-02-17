## Intro

We from the fossology project would like to apply for GSOC. Please see two main resources for finding out more FOSSology in general:

* https://www.fossology.org
* https://github.com/fossology/fossology/wiki

## Interested in Application? - Getting Grip

If you are interested in an application - great! We encourage your application. So the question is how to get started with the topic, just a few points:

* Check https://www.fossology.org and these Github pages https://github.com/fossology/fossology/wiki
* Maybe check some initial intro at https://github.com/fossology/fossology/wiki/New-at-FOSSology%2C-You-Could-...
    * https://www.fossology.org/get-started/basic-workflow/
    * https://www.fossology.org/get-started/basic-training/
    * https://fossology.github.io/
* Try to install fossology, either using vagrant or docker
  + Check out our YouTube video for installation from source: https://youtu.be/q12KwmPYZG4
* Read the proposed topics
* Use the mailing list fossology-devel@fossology.org or contact proposed mentors for further steps
* [Slack invite link](https://join.slack.com/t/fossology/shared_invite/enQtNzI0OTEzMTk0MjYzLTYyZWQxNDc0N2JiZGU2YmI3YmI1NjE4NDVjOGYxMTVjNGY3Y2MzZmM1OGZmMWI5NTRjMzJlNjExZGU2N2I5NGY)
* [GitHub discussion](https://github.com/fossology/fossology/discussions/1881)
* If you are interested in trying to make contributions, see out issues with the label [good first issue](https://github.com/fossology/fossology/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22). Maybe you could sort out the workflow and make a first pull request.

## Examples from Last Year

We were awarded three slots last year, please see here what was the result of it:

* Ayush and Kaushlendra's work on the [Atarashi](https://github.com/fossology/atarashi) license scanner and [Nirjas](https://github.com/fossology/Nirjas)
    - https://github.com/hastagAB/GSoC-2020
    - https://github.com/Kaushl2208/GSoC-2020
* Darshan's work on Dashboard: https://github.com/darshank15/GSoC_2020_FOSSOlogy/wiki

Also - very much fun - There are some YouTube videos created:
- Ayush made a youtube video / interview style of his experience: https://youtu.be/C8f_etew-yc
- Hypnos invited Darshan for an interview: https://youtu.be/_KbQ83JK7Q0

## Mentors

So far, the following users have opted themselves

* @ag4ums
* @GMishx
* @shaheemazmalmmd 
* @mcjaeger
* @viv9k
* @NicolasToussaint
* @sjha2048
* @hastagAB

Interested in becoming a mentor? please reach out to us!
  
## Topic Proposals

Following are the topics from last year. Please edit this wiki/reach out to us to add more proposals for GSoC 2021.

1. [Rewrite FOSSology UI](https://github.com/fossology/fossology/wiki/Google-Summer-of-Code-Proposals-2021#rewrite-fossology-ui-for-example-using-angular-bootstrap-vuejs-or-reactjs)
2. [New Search](https://github.com/fossology/fossology/wiki/Google-Summer-of-Code-Proposals-2021#new-search)
3. [Enhancement with ClearlyDefined.io](https://github.com/fossology/fossology/wiki/Google-Summer-of-Code-Proposals-2021#enhancement-with-clearlydefinedio-spasht)
4. [Integrating Reuse](https://github.com/fossology/fossology/wiki/Google-Summer-of-Code-Proposals-2021#integrating-reuse)
5. [Generating OSS License dataset](https://github.com/fossology/fossology/wiki/Google-Summer-of-Code-Proposals-2021#generating-oss-license-dataset)
6. [Making FOSSology more microservice friendly](https://github.com/fossology/fossology/wiki/Google-Summer-of-Code-Proposals-2021#making-fossology-architecture-more-microservice-friendly)
7. [Copyright false positive elimination using machine learning](https://github.com/fossology/fossology/wiki/Google-Summer-of-Code-Proposals-2021#Copyright-false-positive-elimination-using-machine-learning)
8. [Importing dependency](https://github.com/fossology/fossology/wiki/Google-Summer-of-Code-Proposals-2021#Importing-dependency)

### Rewrite FOSSology UI, for example, using Angular, Bootstrap, Vue.js or ReactJS

FOSSology already have template based UI with the help of Symfony-Twig. In addition, FOSSology is using jQuery-UI, datatable, etc. to generate the pages. These are running for long and FOSSology needs a fresh view. Idea is to rewrite the UI using new technologies like Angular, Bootstrap, Vue.js or ReactJS. The twig-based templating could be considered for reuse.

The FOSSology UI initiated very HTML-90s style which works but does not look good today. A simple HTML has also the advantage that it runs from a variety of machines and different platform. Moreover, some of the PHP scripts even do not return HTML but just character streams. Today, the user base of FOSSology has grown and many persons use the Web UI. **The goal of this project** is to consistently provide a new UI technology to FOSSology which help to build more modern pages.

Last year, Sahil [proposed a design](https://xd.adobe.com/view/5a36e175-6496-48d7-4b9b-3221c85df525-2c07/) which can be referred.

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

### Enhancement with ClearlyDefined.io (spasht)

Clearly defined is a project for collecting metadata about published software. This metadata shall help, among other things, for achieving OSS license compliance. More info can be found at:
* https://docs.clearlydefined.io
* https://github.com/clearlydefined/clearlydefined
* https://api.clearlydefined.io/api-docs/

The spasht agent is already pulling the data from ClearlyDefined, following enhancements are required:
1. Fetch the main license of the package.
2. Push the curated data back to ClearlyDefined.io
    * Would require understanding of the REST API

**The goal of this project** is to contribute compliance metadata back to community.

| Category | Rating |
| ---- | ---- |
| Low Hanging Fruit | ** |
| Risk/Exploratory | - |
| Fun/Periphial | *** |
| Core Development | ** |
| Project Infrastructure | * |

### Integrating Reuse

Integrating [REUSE](https://reuse.software/) with fossology

Copyright and licensing is difficult, especially when reusing software from different projects that are released under various different licenses. REUSE make it easier for you to declare the licenses under which your works are released, but they also make it easier for a computer to understand how your project is licensed.
This specification defines a standardized method for declaring copyright and licensing for software projects.
REUSE also helps in creating a bill of materials with just one simple command. 

**The goal of this project**
* check license and copyrights for each files of package.
* List of files without licensing information, can to notified to the user of that package.  

Important links
- https://github.com/fsfe/reuse-tool
- https://reuse.software/spec/
- https://git.fsfe.org/reuse/tool

Existing issues:
- _Integrate REUSE standard_: #1592
- _Support the `SPDX-FileCopyrightText` keyword explicitly in the copyright agent_ #1513 
- _Detect 'foobar.license' files, as part of RESUE.Software standard_ #1833
 
| Category | Rating |
| ---- | ---- |
| Low Hanging Fruit | - |
| Risk/Exploratory | ** |
| Fun/Periphial | ** |
| Core Development | *** |
| Project Infrastructure | - |

### Generating OSS License dataset

**Goal:** To create/generate OSS License dataset for [Atarashi](https://github.com/fossology/atarashi)

To implement any Machine learning/Deep learning algorithm we need a better and bigger dataset of [SPDX Licences](https://spdx.org/licenses/). But unfortunately, there exists no such dataset for open source licenses on the web.

There is a loose implementation of n-gramming different permutations and combinations of license text paragraphs. Ref: [SPDX-OSS Dataset](https://github.com/hastagAB/SPDX-OSS-Dataset). This method needs further improvement to make the dataset more accurate and realistic. 

Few suggested improvements: 
- Shifting from txt files to SPDX JSON endpoint
- Differentiating License Header from Full Text
- Adding FOSSology Nomos agent [STRINGS.in](https://github.com/fossology/fossology/blob/master/src/nomos/agent/STRINGS.in) regex in dataset creation
- Apart from these we strongly encourage students to pitch in some new ideas/methods/algorithms to achieve more accurate results. 

Resources: 
- [Atarashi](https://github.com/fossology/atarashi)
- [SPDX Licences](https://spdx.org/licenses/)
- [SPDX-OSS Dataset](https://github.com/hastagAB/SPDX-OSS-Dataset)
- [STRINGS.in](https://github.com/fossology/fossology/blob/master/src/nomos/agent/STRINGS.in) 
 
| Category | Rating |
| ---- | ---- |
| Low Hanging Fruit | - |
| Risk/Exploratory | ** |
| Fun/Periphial | ** |
| Core Development | ** |
| Project Infrastructure | - |

### Making FOSSology architecture more microservice friendly

FOSSology is designed in modular fashion but it certainly does not follow micro-service architecture. For example, if there is a change in monk's logic, the whole source code has to be built again and installed. Whereas in micro-service architecture, only monk needs to be built and installed/deployed.

**Existing behavior:**
In the current state, FOSSology is capable enough to run in a cluster mode. It can connect to other nodes in a cluster over SSH and execute agents. But it is not very flexible and has following drawbacks:
- When adding or removing a node, scheduler needs to be restarted.
- Every node needs to have same set of agents.
  + For example, you can not have one machine running only monk and one running only copyright.
- Because of the current version check mechanism on scheduler, for a single change, the whole code base needs to be redeployed to get new version string.
- The current architecture requires `fo-postinstall` to run on every new deployment to ensure correct DB schema and migrations.
  + Even though it is not a big push back, but it causes problems for some implementations. See #

**Goal:**
When the FOSSology follows more microservice friendly architecture, it can be deployed on Kubernetes and be able to scale-out or scale-in based on demand.

Resources: 
- Cluster setup documentation: https://github.com/fossology/fossology/blob/master/debian/fossology-common.README.Debian#L19
- Further discussion: https://lists.fossology.org/g/fossology/topic/32746251
 
| Category | Rating |
| ---- | ---- |
| Low Hanging Fruit | - |
| Risk/Exploratory | *** |
| Fun/Periphial | ** |
| Core Development | ** |
| Project Infrastructure | *** |

### Copyright false positive elimination using machine learning ###

### Importing dependency ###
