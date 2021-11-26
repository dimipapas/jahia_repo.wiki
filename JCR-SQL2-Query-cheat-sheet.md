## JCR-SQL2 Query cheat sheet

The JCR SQL2 query language is defined by the JCR 2.0 specification and provides a powerful API to query nodes on Jahia platforms

Querying nodetypes
Select all nodes, no matter their type

SELECT * FROM [nt:base] as base
* Consider querying jmix:searchable as an alternative to nt:base when possible.

SELECT * FROM [jmix:searchable] as searchable

**Select nodes of a given type**

* SELECT * FROM [jnt:page]
* SELECT * FROM [jnt:file]
* SELECT * FROM [jnt:user]



Ref:https://academy.jahia.com/digital-experience-manager/72/jcrsql2-query-cheat-sheet