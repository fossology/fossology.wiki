The Compatibility Agents supports you to autodetect license incompatibilities. Schedule it as "Compatibility License Analysis" when uploading or in **Jobs > Schedule Agents**.

There are several License incompatibility matrixes available to understand license incompatiblities like https://www.osadl.org/html/CompatMatrix-noexpl.html from OSADL.
The agent checks the licenses found in a file against each other and against the main license. It will highlight the incompatible license in red in the License Browser.

### Compatibility Rules
License incompatibilities are managed via the license compatibility rules by admins.

**Admin - License Admin - Compatibility Rules**

[[img/compat/rules.png|alt=image]]

There must be at least one entry in the 'First' and 'Second' fields.
So either you can choose a First license and a Second license and make the compatible or incompatible.

[[img/compat/rule-licenses.png|alt=image]]

Or you can choose 'License Types' which are compatible or incompatible.
Or you can mix both.

[[img/compat/rule-types.png|alt=image]]

In this case, the 2nd entry overwrites the first entry just for the compatibility of GPL-2.0-only with itself.
As soon as a specific license is mentioned it overwrites the more general rule.

A rule with no license and no license type sets the default result. Without such a rule, licenses that no rule covers are treated as incompatible.

### Setting License Types: 

Please check the setting of license types to understand how to set them.

**Admin - Customize **

There you find the variable 'License Types'.

[[img/compat/license-types.png|alt=image]]

You can enter any value, which is helpful for the purpose of auto conclusion.

This value must be selected in the license management afterwards.

**Admin - License Admin - Select License/Create License**

[[img/compat/license-form.png|alt=image]]


