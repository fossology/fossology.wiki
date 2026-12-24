System configuration variables are stored in the sysconfig table. There are core variables available in all installations, and there are plugin configuration variables that will depend on that plugin.

## admin-config.php

All configuration variables are managed (can have their values changed) by the plugin admin-config.php, which is accessible from the menu **Admin > Customize**. This plugin updates all configuration variables regardless of if they were defined as core values or added by a plugin.

There are about 90 variables in 25 groups; they are listed in [[Customize-‐-Configuration-Variables]]. The variables and their meaning is documented in the database and displayed by the UI. Here is a screenshot of admin-config:

[[img/global/admin-config.png|alt=Admin Config]]

## How to use

Configuration variables only have relevance if they are implemented in code. In the user interface they are stored in the global array $SysConf, under the key 'SYSCONFIG'.

The first variables that were defined are:

* SupportEmailLabel

* SupportEmailAddr

* SupportEmailSubject

* BannerMsg

* LogoImage

* LogoLink

For example, here is how lib/php/UI/Component/Menu.php reads the banner message:

```PHP
global $SysConf;
$sysConfig = $SysConf['SYSCONFIG'];
$vars['bannerMsg'] = @$sysConfig['BannerMsg'];
```

## Creating a new variable

To create a new variable, add it to `Populate_sysconfig()` in `src/lib/php/common-sysconfig.php`. `install/fossinit.php` (run by fo-postinstall) inserts new variables with their default value; for existing variables it updates label, type, group, description and options, and keeps the value.

```PHP
$variable = "MyVariable";
$prompt = _('My variable');
$desc = _('What it does, with an example.');
$valueArray[$variable] = array("'$variable'", "'default value'", "'$prompt'",
  strval(CONFIG_TYPE_TEXT), "'MyGroup'", "1", "'$desc'", "null", "null");
```

The table sysconfig has these columns:

<table>
  <tr>
    <td>Name</td>
    <td>Type</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>sysconfig_pk</td>
    <td>serial</td>
    <td>primary key</td>
  </tr>
  <tr>
    <td>variablename</td>
    <td>char varying(30) not null</td>
    <td>Name of configuration variable</td>
  </tr>
  <tr>
    <td>conf_value</td>
    <td>text</td>
    <td>the value of variablename</td>
  </tr>
  <tr>
    <td>ui_label</td>
    <td>char varying(60) not null</td>
    <td>Label that appears in the admin-config.php user interface to prompt for conf_value</td>
  </tr>
  <tr>
    <td>vartype</td>
    <td>int not null</td>
    <td>Input type: CONFIG_TYPE_INT 1, TEXT 2, TEXTAREA 3, PASSWORD 4, DROP 5, BOOL 6, CHECKLIST 7</td>
  </tr>
  <tr>
    <td>group_name</td>
    <td>char varying(20) not null</td>
    <td>Group name admin-config.php uses to cluster variables of the same type. For example, all the support configuration variables are in the group 'Support'</td>
  </tr>
  <tr>
    <td>group_order</td>
    <td>int</td>
    <td>The order that members of the group are displayed in admin-config.php. These need not be unique within the group, but if they are not, the order may be different each time admin-config displays them.</td>
  </tr>
  <tr>
    <td>description</td>
    <td>text not null</td>
    <td>Verbose description of the variable. See the admin-config screenshot above</td>
  </tr>
  <tr>
    <td>validation_function</td>
    <td>char varying(40)</td>
    <td>This is the name of the user interface validation function for this variable, for example check_email_address.</td>
  </tr>
  <tr>
    <td>option_value</td>
    <td>text</td>
    <td>Choices of drop-down and check list variables, as Label{value}|Label{value}</td>
  </tr>
</table>


## Banner Message

This value of BannerMsg is simply copied to the top of our pages. You can include HTML, but if you break it, you break the page. Here is what it looks like:

[[img/global/banner.png|alt=Banner Message]]

## Support Email

Filling out the three support email variables adds a support link to the Help menu. The label and the address must be set:

[[img/global/support.png|alt=Support Email]]


## Logo

Replacing the logo does what you expect. Here the FOSSology logo is replaced with another logo:

[[img/global/logo.png|alt=Logo]]


## GlobalBrowse

(Historical: GlobalBrowse was removed in FOSSology 2.2, see [[Access-Control]].)

As of FOSSology v1.4, users won't be able to browse all uploads unless they have read permission and GlobalBrowse is set to "true". This is security through obscurity. If you have a link to another users files, you will be allowed to access them. So don't count on this being secure. Admin users can always browse the entire repository.