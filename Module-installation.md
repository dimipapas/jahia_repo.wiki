## Module installation

You manage modules from **Administration>Server>Modules & Extentions>Modules.**

A module can be installed on a Jahia instance

* by uploading manually a package (a jar file containing several jars, each one being a module) in the Modules administration page
* by uploading manually a jar file (an OSGi bundle for a unique module) in the Modules administration page
* by using the Modules Management GUi and installing in one click a module from the **App Store**

Note that an uploaded/downloaded module from the store will **not be automatically started** if a newer version of this module is already active.

## Uploading a new version of a module
Several versions of a module can be installed at the same time. It is possible to choose which version should be started. Only one version at a time can be started. 

* Node types definitions always come from the latest version of the module
* All installed versions export classes, with different versions. If another module use classes, it will by default use the latest version.
* JSPs, Actions, RenderFilters, OSGi services, and other spring services will be taken from the active version of the module

If your modules contains definitions and/or export classes, it’s strongly advised that you start only the last version of the module, to have a consistent behavior.

## Basic information about modules


In the modules administration page, modules are presented in a list of 7 columns, displaying basic information

* **Module name**
Name of the module

* **Module ID**
Unique ID that defines the module, only one module by ID can be installed on a server at a time.

* **Group ID**
Group id that defines the module, the couple group id/module id must be unique.

* **Details**
Accesses  a page that displays more detailed information about the module.

* **Versions**
Shows the installed versions of the module, and possible actions on them. For each version, it also shows the OSGi status of the module (installed/resolved/started)

* **Status**

1. * **active** if the module is started
1. * **inactive** if the module is stopped

* **Used in site**
1. * In use: the module is activated on one or several sites
1. * In use (indirectly): the module is a dependency of a module activated on a site
1. * In use (templates): a site uses the module as template

## Usage in sites

**Enabling a module on a site**

Enabling a module on a site makes its components, views and templates available on the site.

**Disabling a module from a site**

**Simple disabling**

Disabling a module from a site impeach the usage of components (content objects) declared by the module by editors. The content already created with that module remains present but cannot be copied nor edited. Templates defined in the module are not available anymore. Jahia won’t be able to generate pages relying on those templates and that will lead to 404 errors.

**Disabling a module and purge content**

When disabling a module from a site, administrators can choose to purge all content related to this module in the site (content created using the definitions declared by this module). Be aware that this operation cannot be reversed.

## Rules errors 
If the business rule (Drools) files cannot be parsed/compiled, the module will be marked as failed to start and the self-speaking error will be shown in module management screen.