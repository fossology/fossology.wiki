# The License View

### File and License View

[[img/license/license-browser.png|alt=browse]]


* 1 The User you are logged in with and the chosen group.

* 2 Folder and subfolders you are currently seeing

* 3 The different Folders in the Browser View, which are explained in the License Clearing, see [[License-Compliance-Clearing]].

* 4 Different views to be selected, like number of entries, tree view or flat view

* 5 Search field to search files and folders

* 6 Files and Folders, which can be sorted

* 7 Search results of the different scanners. The field can contain several licenses. The letters in the header say which scanner found a license (N nomos, M monk, Nk ninka, I report import, O ojo, Sc ScanCode, Sp spasht, Rs REUSE, So SCANOSS).

* 8 Decisions on the licenses per file or folder. The field can contain several licenses.

* 9 Clearing status of the file and the checkbox to search just files with and clearing status 'open'. Colors: green cleared, red not cleared, grey no decision and only No_license_found, yellow 'To be discussed', red-green 'Do not use' or 'Non functional', orange work in progress (WIP).

* 10 Number licenses found in a file or folder. 
  * Cleared: number of files with a license decision
  * Open: number of files without a license decision
  * Total: Number of total files

* 11 Actions to perform clearing decisions based on folder structures (Tag, Edit, Bulk, and 'Edit Decisions' in the menu at the top of the column). This is described in [[License-Clearing-several-files-or-folders]]

* 12 License View
All licenses which are found by the Scanners are listed here.
They can be searched in the field. 
Table contents:
  * Scanner Count: Number of findings of a specific license
  * Concluded License Count: Number of decisions for a specific license
  * License Name

Below the table you find the sum of all licenses. There can be different pages of licenses, depending how many licenses you chose to show in the table.

[[img/license/summary.png|alt=image]]

* Summary of License Decisions
  * Number of Unique Licenses  in the number of file 
  * Number of Unique Licenses detected by the scanner and number of concluded unique licenses (with decisions).
  * Overall licenses found (also the ones which are found several times) and number of concluded licenses (all concluded licenses count)
  * Files with no detected license (files without any license) and concluded files with no license.

* REUSE Standard report

[[img/license/reuse-report.png|alt=image]]

Compares the licenses of the upload with the license files it ships, as the [REUSE](https://reuse.software/) specification asks: declared licenses (files in `LICENSES/`, and a root `LICENSE` file), used, unused and missing licenses, next to the edited results.

* Scanner Information

[[img/license/scanner-details.png|alt=image]]

Information about the Agents which did run on your package. Here also the Schedulers can be started to run an agent in addition.


# 3. Views

### Tree View
By default, you see the tree view, e.g., all files and directories which are in the browsed path. The results are ordered by the adj2nest agent, hence directories come first and all files follow in alphabetically order. Directories are displayed in bold font. 

[[img/license/tree-view.png|alt=image]]

### Flat View

You can switch to flat view to see all plain files that are anywhere in the browsed path, e.g., also the files in subpaths. The results are sorted alphabetically hiding the nested structure.

[[img/license/flat-view.png|alt=image]]

Select the number of entries you want to see.

[[img/license/display-entries.png|alt=image]]


Filter by the the conclusion status. To see all files, where the license is not concluded yet, check the **Open** checkbox.

[[img/license/open-filter.png|alt=image]]


# 4. Search

### Unqualified search
Enter a string in the search field, so files and directories starting with this string will be visible. 

[[img/license/search-t.png|alt=image]]

This is equivalent to a search with the qualifier head, e.g., **head:t** yield the same selection.

[[img/license/search-head.png|alt=image]]

### Searching for Extensions

You can use the qualifier **ext** to filter for file extensions. Note that the full extension must match, hence "ext:c" won't find class files.

[[img/license/search-ext.png|alt=image]]


### Sorting of files

please click the sort button on the left side.

[[img/license/sort-files.png|alt=image]]


### Searching by licenses

In the license field on the right side you can click on the license and will see all files with this specific license.

[[img/license/click-license.png|alt=image]]

The same you can achieve by choosing the specific license in the pulldown menu.
Here you can search for licenses which are found by the scanners (left) or licenses which are concluded already (right).

[[img/license/filter-scan.png|alt=image]]

To see all findings and conclusions, select **filter for edited results**.

[[img/license/filters.png|alt=image]]

### Searching a license

In the license search field you can search for example for **GPL** and will see all GPL findings.
You can also sort the license view.

[[img/license/license-search.png|alt=image]]


