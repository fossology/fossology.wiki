
Open this page with **Conf** in the menu bar of an upload, for example in the License Browser.

# 1. Report Settings

**General File and License Clearing Information to be printed in the reports**

[[img/conf/report-settings.png|alt=screenShot62]]

On the left side we have attributes and on right side you can include the information regarding the same.
A license clearing expert can immediately, while performing the license clearing, add relevant information for the compliance experts. 

**Unified Report Settings**

Here we have two tables unified report settings and unified report configuration

[[img/conf/unified-headings.png|alt=screenShot61]]

with reference to above screenshot.

The above table is used for unified report configurations. On the left side we have unified report heading and on right side if this heading is enabled.
you can rename the headings and remove the sections by unchecking the enabled.
Note: after the changes you need to submit the changes to backend using submit button from the bottom of the page.

**CLIXML Report Settings**

CLIXML is a specific format, which is for example used by SW360 to process all license clearing information within the tool.
Which information shall be printed in the report can be selected here:

[[img/conf/clixml-headings.png|alt=image]]




Note: after the changes you need to submit the changes to backend using submit button from the bottom of the page. 

# 2. Obligations in Unified Report

This tab shows when the concluded licenses of the upload have obligations. It lists each obligation topic with its text and the licenses it comes from. Check a license to leave its obligation out of the unified report, then submit.

# 3. Acknowledgements

This tab shows when an acknowledgement was added to a license in the single file view and the file has a clearing decision. Files marked irrelevant are not counted.

[[img/conf/acknowledgements.png|alt=Acknowledgements tab]]

Each row is one acknowledgement text, with the number of files and the licenses that carry it. You can edit the text in place. **Delete** clears that text from all those files. Changes on this tab are saved at once, so it has no submit button.

# 4. SPDX Report Settings

[[img/conf/spdx-settings.png|alt=screenShot63]]

with reference to above screenshot.

The above table is used for SPDX Report Settings. On the left side we have attributes and on right the checkboxes.

1. Attribute "Show SPDX license comments" allows user to enable comments from license clearing into SPDX report.
2. Attribute "Ignore files with no info in SPDX" allows user to ignore files with no info.
3. Attribute "Enable OSSelot export" makes the SPDX and ReadMe_OSS exports OSSelot-compatible: custom licenses are written as LicenseRef-<ShortName>, ReadMe_OSS drops the LicenseRef- prefixes, and the full text of every license is included.

# 5. CycloneDX Report Settings

[[img/conf/cyclonedx-settings.png|alt=CycloneDX Report Settings]]

1. "Show CycloneDX license comments" and "Ignore files with no info in CycloneDX" work like the SPDX settings above.
2. "Enable OSSelot export" makes the CycloneDX export OSSelot-compatible.
3. "Custom tag namespace" is the prefix of the FOSSology properties in the CycloneDX file. The default is `fossology:`.
4. "CycloneDX spec version" selects the CycloneDX version of the report: 1.4, 1.5, 1.6 or 1.7.

# 6. Decision Settings

[[img/conf/decision-settings.png|alt=screenShot64]]

with reference to above screenshot.

The above table is used for Decision Settings. On the left side we have attributes and on right the checkboxes.

1. Attribute "Mark all the decisions for this upload as global" allows user to convert local decisions of current package to global.
2. Attribute "Apply global decisions from previous uploads to current upload" allows user to copy global decisions from previous uploads to current upload.
