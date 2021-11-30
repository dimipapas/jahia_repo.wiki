How to create a new Module

## **1)** Go to the Jahia Studio, section Developer Tools Create a New Module. Give it a name and wait few seconds


* module type: Module
* Module Name: Acme News
* Module ID: acme-news
* Module Group: org.jahia.modules
* Sources folder: C:\jahia_dev\digital-factory-data\sources

## **2)** Go into the folder tree to 
    * Acme News
        * src
           * main
              * resources
                   * META-Inf
                       * definitions.cnd

 Select: **New node type namespace**,  from the _righ-click menu
             ( good practice to use namespace to define components. especially when we area working on large projects)

## **3)** Enter two values or ntns (node type namespace)

   a) In Prefix box, write acme.
      in the URI box, write http://www.acme.org/nt

   b) In Prefix box, write acmeMix
      in the URI box, write http:// www.acme.org/mix

   Save it. We don't view it into the definition file, because we don't use it already.

## **4)** Create a new Node Type Definition

   a) Choose **Mixin NodeType**: Then in, **Type name**, choose _acmeMix_ -> **acmeComponents**. Title: **Acme Components**. 

 In **Mixin notetype**  choose in **Mixins**: jmx:droppableContent

   b) Choose **Primary nodeType**: Then in, Type name,  choose _acme_ -> **acmeNews**. Title: **Acme News**.

 In Supertype: **jnt:content**    In **Mixin**s, choose: _acmeMix:acmeComponents_ then choose _mix:title_

**[Save]** the defintions

  At the end you will have in the file **definitions.cnd**:

***

<acme = 'http://www.acme.org/nt'>

<acmeMix = 'http://www.acme.org/mix'>

<jmix = 'http://www.jahia.org/jahia/mix/1.0'>

<jnt = 'http://www.jahia.org/jahia/nt/1.0'>

<mix = 'http://www.jcp.org/jcr/mix/1.0'>


[acmeMix:acmeComponents] > jmix:droppableContent mixin

[acme:acmeNews] > jnt:content, acmeMix:acmeComponents, mix:title

   






