# Introduction
FOSSology allows reusing clearing decisions from a reused package/upload. This is done by the agent called "Reuser". The agent is capable to bring license clearing decisions, copyright decisions, [[Conf Page]] settings, main license and bulk phrases from the previously cleared package.

### 1. Working

#### Copying license clearing decisions
The reuser agent compares the file tree of reused and current package to find same files. It uses the file checksums of files to match the file and understand which files from reused package are in current package. This behavior can be modified using the "Enhanced reuse" configuration explained below. Once a match is found, the agent will copy the clearing decisions from reused package to current package.

#### Copyright decisions
The reuser agent matches the copyright text's checksum between the reused and current package. If there are matches found between the versions, and if the copyright was deactivated in reused package, it will be deactivated in current package as well.

However, if the copyright content was modified, the text checksum will change and thus a match cannot be established anymore.

#### Report configuration setting
The reuser agent copies all of the [Report settings](https://github.com/fossology/fossology/wiki/Conf-Page#1-report-settings) stored in the [[Conf page]] from reused package to current package.

#### Main license
The main license(s) of the reused package will be copied as main license(s) of current package.

#### Bulk phrases
The bulk scans of the reused package are run again on the current package.

### 2. Scheduling
The reuser agent can be scheduled while uploading a package, using the Schedule agent page, or with the `reuse` object of `POST /jobs` in the [[FOSSology-REST-API]].

**Note:** License clearing decisions are added based on user's current group. So make sure you are in the correct intended group before scheduling the agent.

[[img/reuse/schedule.png|alt=Reuse agent scheduling]]

While using Schedule agent page to schedule the reuser agent, it can be found in the "Select additional analysis" section as "Reuse of License Clearing" which **must be** selected first and configured from the "reuser:" section.

[[img/reuse/configuration.png|alt=Reuse agent conf]]

The configuration section can be found as referenced above while uploading a package.

### 3. Configuration

[[img/reuse/configuration.png|alt=Reuse agent conf]]

The reuser agent provides following configurations:
0. Reuse source
    - **Local** reuses an upload on this server. All options below are for this source.
    - **OSSelot SPDX2** fetches curated license data for the package from [OSSelot](https://www.osselot.org/). Enter the package name, click **Fetch Versions** and pick a version. This source is shown when **Enable OSSelot Reuse** is on in **Admin > Customize** (on by default).
1. Select an already uploaded package for reuse in specific folder
    - To schedule the agent, this option **must be** selected and it enables the drop-down to select the folders on right.
    - As mentioned earlier, the clearing decisions are stored associated with groups. Thus the group names appear next to folder names in `()`.
    - The group name next to folder name selects the group to fetch the clearing decisions from.
2. Enhanced reuse (slower)
    - Between versions, most files do not change but have small changes in like 1 or 2 lines.
    - When checked, this option will not limiting the file matching based on file checksum only, but get the number lines changed in files where names match.
    - If  files having same name in reused and current package have less than 5 lines changed, the decision will be copied.
3. Reuse main license/s
    - Reuse the main license(s) used in the reused package as main license(s) of current package.
4. Reuse report configuration settings
    - Reuse the configurations saved in [[Conf Page]] from reused package to current package.
5. Reuse deactivated copyrights
    - Check deactivated copyrights from reused package and deactivate them in current package.
    - The match of copyrights depends on text checksum.
    - In case the copyright was edited or there is any difference in agent's match, the copyrights cannot be identified as same.
6. Reuse bulk phrases
    - Run the bulk scans of the reused package again on the current package.
7. Upload to reuse
    - Selecting the upload to reuse the clearing decisions from. You can select more than one.
    - The uploads are listed from the folder selection in option 1 above.
    - With **Enable Auto Select for Reuse** in **Admin > Customize > Reuser** (on by default), FOSSology suggests the closest earlier version of the package. It searches uploads with the statuses set in **Upload Statuses for Auto Detect** (closed by default).

Reuse is not offered when you upload several files at once.

Upload permissions can also trigger reuse: giving another group access "with reuse" in **Admin > Upload Permissions** runs the reuser, so that group gets this group's decisions. See [[Edit-Uploaded-File-Permissions]].

### 4. Compare with the reused upload

After the reuser has run, open **Browse > File Browser** of the new upload and click **Reuse Compare** in the row of the package or of a folder. New in 4.8.0.

[[img/reuse/reuse-compare.png|alt=Reuse Compare]]

- **Reuse source:** the upload the decisions came from. If several were reused, pick one.
- **Status** of each file:
  - **Identical:** same content, so its decision (if any) was copied.
  - **Modified:** same path, other content. Check these files, they may need a new decision.
  - **New:** only in the new upload.
  - **Removed:** only in the reused upload.
- **License Statistics** counts licenses that are new, removed, modified or unchanged.

Click **View Diff** on a modified file to see the changed lines, the size and checksum of both versions and their licenses.

[[img/reuse/reuse-diff.png|alt=File diff view]]

### Caveats
1. As noted above, the copyright decision reuse is little bit fiddly and might not work for all situations.
2. While using the "Enhanced reuse" option, the agent uses Linux tools [diff](https://www.gnu.org/software/diffutils/) and [wc](https://www.gnu.org/software/coreutils/manual/html_node/wc-invocation.html#wc-invocation) to compare files which share same name in reused and current package. The `diff` tool operations to find difference in files is a compute heavy operation on its own. As the permutation and combination of files sharing same name can be big, running `diff` tool for each pair is going to increase the run time of agent. Better plan scheduling this agent with "Enhanced reuse" option on a large component when the system is not busy.