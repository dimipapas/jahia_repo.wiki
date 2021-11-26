Modules have to be first deployed on the server to be available

Modules include a wide area of use case
- Templates and pre-packed sites  (A template is a model used by Jahia to render pages or content)
- Front end features like components, content structures, object renderings (view)
- back-end features, frameworks


A module can contain
- CND files (definitions)  (Compact Name Definitions) 
  (1) CND stands for Compact Namespace and Node Type Definition and is an Apache Jackrabbit standard
- Views (rendering scripts)
- Resource Bundles
- Java clases 
- Content (xml or zip)
- Spring files
- Rules
- Workflow files
- Permissions and roles


Ref: https://academy.jahia.com/documentation/system-administrator/jahia/8/administering-your-server/managing-modules-and-extensions/managing-modules

The module includes a set of features and components, providing base Jahia template functionality:

    Hide templates
    Allows removing a particular template from the drop-down list of available templates
    Navigation menu
    Supports building navigation menus manually and in automatic mode
    Lists
    Supports managing lists in Jahia
    Tagging
    Uses the social tagging feature in Jahia
    User Profile
    Provides instructions on how to develop inline editable pages as available in user profile pages

Jahia module directory

The Jahia directory is structured like this:
	
webapps 
	
* javascript - contains all javascripts for the module 

* css - contains all css for the module 
	
* resources - contains all resources for the module

* icons - contains all icons for the module content definitions 

* OSGI-INF - contains OSGi descriptors (for example, OSGi Blueprint)

* META-INF 
	
     * spring - Spring XML files 
	
* definitions.cnd - definitions for the module 
	
* rules.drl - module rules 
	
* import.xml - content imported when the module is loaded the first time


References: https://academy.jahia.com/digital-experience-manager/72/modules

(1) Notes
Declaring a new content type
You declare a new content type in a single line. A definition is identified by a namespace and a name [namespace:name]
Property types
string. boolean,date, etc--

Ref. https://academy.jahia.com/documentation/developer/jahia/8/creating-and-managing-content-types/creating-content-types-for-editors/creating-a-content-type

