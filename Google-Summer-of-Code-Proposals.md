(transferred from https://github.com/fossology/fossology/issues/1266)

## Intro

We from the fossology project would like to apply for GSOC

## Organisational

* 2019-02-06: Our application for the fossology organisation was submitted (100% completion status) - so it is currently under review.

## Topic Proposals

### License compatibility Agent

FOSSology finds licensing statements in OSS Software. In some cases, multiple licenses are found. Then there can be a problem if licensing is not compatible with each other in the same package. See following cases:

* https://en.wikipedia.org/wiki/License_compatibility
* https://wiki.creativecommons.org/wiki/Wiki/cc_license_compatibility
* https://www.gnu.org/licenses/license-compatibility.html

Since the FOSSology agents find licenses and also the user can conclude licensees, there will b a definitive set of licenses for a package. Then, functionality could compute conflicts between the licenses and show this in the UI as well write it to the unified report.

### Integration with ClearlyDefined.io

Connect with clearly Defined REST API to make a Clearly defined agent to fetch curated license data for uploads based on the SHA1 hashes. Or maybe add a UI to browser / query clearly defined rest API to pick a curated dataset for having it in FOSSology.

### New Search

Search in FOSSology needs to be enhanced: currently, it is not nice to search for a file / folder / upload. Not even considering "all packages which contain a license X", right now the search only applies to file based search and both the interface for posing queries as well as the result view is "very technical". Another area of search enhancements would be a search REST interface.

### REST API

Extend the REST API: align it with Richardson model level 3: t.b.d.

### New License Scanner: Atarashi

Continuation of Atarashi OSS: Topics for continuation of fossology/atarashi which is a project, topics how to evolve this further would be:

1. Improve its usability, because currently the interface is a simple command line interface
2. Improving the algorithm or implementing new algorithms: LSH, KD-Tree, etc.
3. Max voting factor: we have multiple output for a single license, which one to choose based on testing.

### New Job Management UI

The Job management is for a multi user fossology 
Managing jobs, dashboard for what Jobs are running on the server and how to control the load better

### Integration with Software Heritage

Software heritage connection: There is a REST API there and a simple agent could just connect with this REST API to check if the file is already in the repo of software heritage. This could lead to an own snippet scanner based public data in integrated to fossology: create the snippet algorithm and fossology integration, not focussing on the repository data itself.