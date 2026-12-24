Searching for files in FOSSology.
There are many options to search for files in all uploads.
Since there is a treeview, this option is not really relevant any more.

[[img/search/search.png|alt=image]]

Limit the search:

* Containers only, including directories: You can search for the uploads and the folders inside the uploads. The following formats are considered as containers or uploads: rpm, tar, isos, zip etc.
* Containers only, excluding directories: You can search for the uploads (archives) only, folders are not found. The license and copyright filters are not supported with this option.
* All Files

Search Criteria: at least one search criteria must be given. The fields are not case sensitive.

* Search upload to search into: The upload can be given, or the search will be applied to all uploads.
* Filename: enter the filename to find. 
Wildcards (%) can be used in the following way: 'mypkg%.tar'
* Tag to find: tags must be maintained in the uploaded packages to be able to search for them. In 4.8.0 the tag search can return no results when tags are set only on files or only on uploads (known issue).
* Filesize is >=: is bigger than. The size is entered in Bytes
* Filesize is <=: is smaller than. The size is entered in Bytes
* License: also wildcards can be used to search for licenses like 'AGPL%'
* Copyright: enter the copyright string, in relevant also with wildcard like 'copyright%fossology'

With 'Show ... entries' you choose how many results are shown per page.
