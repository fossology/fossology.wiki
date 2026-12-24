Open this page with **Admin > Customize**. Change the values and click **Update** at the bottom of the page.

[[img/customize/config1.png|alt=config1]]

Different variables to be configured:

* Banner Message: The banner Message will be seen on every page. Please enter in HTML
* Access rights to download source code: available options are
  * Administrator  
  * Read_Write (default)
* Logo Image URL: e.g. "http://mycompany.com/images/companylogo.png" or "images/mylogo.png"
This image replaces the fossology project logo. Image is constrained to 150px wide. 80-100px high is a good target. If you change this URL, you MUST also enter a logo URL.
* Logo URL: e.g. "http://mycompany.com/fossology"
URL a person goes to when they click on the logo. If you change the Logo URL, you MUST also enter a Logo Image.

[[img/customize/config2.png|alt=image]]
* Maximum Licenses to list: 
* Characters per page in hex view: this is the maximal number of characters
* Characters per page in text view: this is the maximal number of characters
* Show Jobs Auto Refresh time: It is advisable to have 10 seconds.
* Upload tree limit for temp table: Creates a temp table in database if the file count exceeds specified number.

[[img/customize/config3.png|alt=config3]]

[[img/customize/config4.png|alt=config4]]

Enter your password policy:
[[img/customize/config5.png|alt=image]]



Token validity


[[img/customize/config6.png|alt=config6]]

Add the actual Release number you have installed, to be displayed on every page.

[[img/customize/config7.png|alt=image]]

Manage default obligation texts that are used for reports

[[img/customize/config8.png|alt=image]]

[[img/customize/config9.png|alt=config7]]

* Skip MimeTypes from scanning: comma separated mimetypes; files of these types are not scanned.
* Exclude Folders from scanning: comma separated folder patterns that are not unpacked.
* SMTP SSL Verify: Options Ignore/Strict/Warn
* Start TLS: yes or no

[[img/customize/config10.png|alt=config8]]

[[img/customize/config11.png|alt=image]]

* Default Upload Visibility: Options 
  * Visible only for active group
  * Visible for all groups
  * Make Public

[[img/customize/config12.png|alt=configlast]]

Other variables:

[[img/customize/config-new.png|alt=Other variables]]

* Kotoba Agent Delimiters: extra delimiter characters for the [[Kotoba]] agent.
* License Types: comma separated list of the license types you can set for a license in **Admin > License Admin**, also used by the license compatibility rules.
* LicenseDB: URL, endpoints and token of a LicenseDB server to import licenses from.
* OSSelot: URLs and domains used for the OSSelot reuse source, see [[Reuse-clearing-with-reuser]].
* Reuser: **Enable Auto Select for Reuse** suggests the closest earlier upload for reuse. **Upload Statuses for Auto Detect** sets which uploads it searches (Closed by default).
* OIDC M2M: client settings used when FOSSology talks to LicenseDB through OpenID Connect.
