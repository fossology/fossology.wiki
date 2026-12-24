## Report Import

Report import page allows user to copy the findings from a report file to FOSSology upload. Open it with **Upload > Import Report**.

Supported reports:
* SPDX 2.2, SPDX 2.3 or SPDX 3 in RDF (`.rdf`, `.rdf.xml` or `.ttl`)
* CLIXML (`.xml`)
* CycloneDX JSON (`.json`, new in 4.8.0)

Files are matched by their SHA1 checksum when the report has one, otherwise by file name. So import into the same package the report was made from.

[[img/import/report-import.png|alt=screenShot65]]

With reference to above screenshot.

1. Select a folder that contains upload you wish to import decisions.
2. Select a upload.
3. Choose the report file.
4. One can import the new licenses from the report using two options

Select the option based on your needs.

   * Create new license as
     * candidate licenses.
     * new license (shown to admins only).

   * Match license using
     * Shortname
     * SPDX ID (default).



   * Import license information as findings
     * SPDX tag of type licenseInfoInFile / CycloneDX declared and evidence licenses -> this option copies all the scanner findings.
     * SPDX tag of type licenseConcluded / CycloneDX concluded licenses -> this option copies all the user decisions.


   * Checked by default "Add concluded licenses as decisions" -> enables user to add licenses as clearing decision.
     * also overwrite existing decisions (always on)
     * import as "to be discussed"

Check if you would like to copy the copyrights.

   * Add the copyright information as textfindings -> all the copyrights from the report get added as user findings.

Now click on upload and import to start processing.
 