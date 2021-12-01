How to create a new Module

## **1)** Go to the Jahia Studio, section Developer Tools Create a New Module. Give it a name and wait few seconds


* module type: Module
* Module Name: Acme News
* Module ID: acme-news
* Module Group: org.jahia.modules
* Sources folder: C:\jahia_dev\digital-factory-data\sources

## **2)** In order to define components & properties, go into the folder tree to 
     - Acme News
         - src
            - main
               - resources
                    - META-Inf
                        - definitions.cnd

 Then select: **New node type namespace**,  from the _righ-click menu
             ( good practice to use namespace to define components. especially when we are working on large projects)

## **3)** Enter two values or ntns (node type namespace)

   a) In Prefix box, write **acme**.
      in the URI box, write http://www.acme.org/nt

   b) In Prefix box, write **acmeMix**
      in the URI box, write http:// www.acme.org/mix

   Save it. We don't view it into the definition file, because we don't use it already.

## **4)** Create a new Node Type Definition

   a) Choose **Mixin NodeType**: Then in, **Type name**, choose _acmeMix_ -> **acmeComponents**. Title: **Acme Components**. 

 In **Mixin notetype**  choose in **Mixins**: jmx:droppableContent

   b) Choose **Primary nodeType**: Then in, Type name,  choose _acme_ -> **acmeNews**. Title: **Acme News**.

 In Supertype: **jnt:content**    In **Mixin**s, choose: _acmeMix:acmeComponents_ then choose _mix:title_

**[Save]** the defintions

  At the end you will have the archtype in the file **definitions.cnd**:

***

<acme = 'http://www.acme.org/nt'>

<acmeMix = 'http://www.acme.org/mix'>

<jmix = 'http://www.jahia.org/jahia/mix/1.0'>

<jnt = 'http://www.jahia.org/jahia/nt/1.0'>

<mix = 'http://www.jcp.org/jcr/mix/1.0'>


[acmeMix:acmeComponents] > jmix:droppableContent mixin

[acme:acmeNews] > jnt:content, acmeMix:acmeComponents, mix:title

***

## **5)** We add the properties to the node recently created. We'll go to the _Acme News_ node and edit.

   In the folder tree go to the node Acme News:

    - META-inf
         - definitions.cnd
             - Acme News

   _Right-click_ to edit, then goto the Properties tab

    Add the following items
* **jcr:title**  Change, the _Scoreboost_ to **3**; In the _Title_ write **Acme News Title**
* **body**  Change, the _Selector type_ to **RichText**; In the _Title_ write **Acme News Body**
* **image** Change, the _Required type_ to **Weakreference**; _Selector type_ to **Picker**; Add _Selector options_ to **type=image**; In the _Title_ write **Acme News Image**.`(You can find it in:07:55)`

**[Save]** the properties

  At the end you will have the archtype in the file **definitions.cnd**:
(You can find it in: 08:02)
***

<acme = 'http://www.acme.org/nt'>

<acmeMix = 'http://www.acme.org/mix'>

<jmix = 'http://www.jahia.org/jahia/mix/1.0'>

<jnt = 'http://www.jahia.org/jahia/nt/1.0'>

<mix = 'http://www.jcp.org/jcr/mix/1.0'>


[acmeMix:acmeComponents] > jmix:droppableContent mixin

[acme:acmeNews] > jnt:content, acmeMix:acmeComponents, mix:title

 - jcr:title (string) scoreboost=3.0
 - body (string, richtext)
 - image (weakreference, picker[type='image'])
***
## **6)** Create and edit additional resources Languages

## **7)** Add a View
`(You can find it in:10:50)`

   Go into the folder tree to:

      - META Inf
             - definitions.cnd
                   - >> Acme News <<
   
_Right-click_ and select **Add view**

Now you have a _Code Editor_ call it, **Debugger**

You can start typing, at the end of the code, that you will find.

Start by typing the labels: `<h2></h2>` at the end of the file. Between this two labels, we'll indent a code. 

a)_Place the mouse indicator between this two labels_

b) Insert the code by selecting from the **Snippet Type** the **group** _Properties_, and by selecting from **Code Template** _Display property jcr:title_ . Now click on the [Add] button to indent the code. You will get this

`<h2>${currentNode.properties['jcr:title'].string}</h2>` 
 
c) Now we'll set the image variable. Place the mouse cursor in the last line, then select from the **Insert Code Section** **Snippet type** the group _Properties_, and select from **code template** _Set property image in variable_

## **15)** Create a Template

Be shure to have the following dependencies for the new templates

* Bootstrap 3 Components
* Bootstrap 3 Core
* Default Jahia Templates
* Font Awesome 
* Jahia App-shell
* Jahia Calendar
* Jahia News
* Jahia jQuery

...among others....


### 15.1) In the Devolper Studio, create a new Template. In 

**New** -> **New Module** -> **Module Type** -> **templatesSet**

**Important Note**: Only **Modules**, will be available for new projects, **templateSet** will be only accesible from another Module.

Enter the following data:

`Module name: i.e. My Templates`

`Module ID: i.e. my-templates`

`Group ID: i.e. org.jahia.modules`

`Source folder: i.e. C:\jahia_dev\digital-factory-data\sources`

In the tree folder templates section, it will show you the next structure:

- templates
    - base
       - home
       - simple
    - content-template

### 15.2) Go to the home file and add the following contents

 a) in **BootStrap 3**-> you will find: **Section / Container / Row / Grid**
 
 b) In the form fill the following fields: - System Name: Your Name; - Grid: Predefined; Grid: 3/9; 



