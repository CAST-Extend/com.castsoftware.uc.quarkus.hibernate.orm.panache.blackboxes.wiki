Welcome to the com.castsoftware.uc.quarkus.hibernate.orm.panache.blackboxes wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RNs)

<a name="introduction"></a>
# Introduction 
This extension provides a set of blackbox files defining additional `target methods` for SQL injection methods in the context of Quarkus Hibernate ORM with Panache library.  

<a name="situation"></a>
# In what situation should you install this extension?    
* When your JEE application uses `Quarkus Hibernate ORM with Panache` library, and you want to enable User input check Data flow analyzer with accurate results regarding SQL injection QRs.    

How can one notice such a configuration is required ?     
* When the architecture review revealed that the application interacts with a database thanks to Quarkus Hibernate ORM with Panache library.    
* When some of these client methods are listed in the SecurityAnalyzer.log after the message :    
**`2024-01-10 04:07:00,181 [1] INFO  Method without neither implementation nor definition for the current flaw search:`**      
...    
 [classpath]io.quarkus.hibernate.orm.panache.PanacheQuery.firstResultOptional()
 [classpath]io.quarkus.hibernate.orm.panache.PanacheQuery.stream()
 [classpath]io.quarkus.hibernate.orm.panache.PanacheQuery.withLock(ref [jakarta.persistence-api-3.1.0]jakarta.persistence.LockModeType)
 [classpath]io.quarkus.hibernate.orm.panache.PanacheRepositoryBase.find(ref [classpath]java.lang.String,ref [rt.jar]java.lang.Object[])
 [classpath]io.quarkus.hibernate.orm.panache.PanacheRepositoryBase.findAll()
 [classpath]io.quarkus.hibernate.orm.panache.PanacheRepositoryBase.findAll(ref [classpath]io.quarkus.panache.common.Sort)
 [classpath]io.quarkus.hibernate.orm.panache.PanacheRepositoryBase.findByIdOptional(ref [rt.jar]java.lang.Object)
 [classpath]io.quarkus.hibernate.orm.panache.PanacheRepositoryBase.getEntityManager()
 [classpath]io.quarkus.hibernate.orm.panache.PanacheRepositoryBase.list(ref [classpath]java.lang.String,ref [rt.jar]java.lang.Object[])
 [classpath]io.quarkus.hibernate.orm.panache.PanacheRepositoryBase.listAll()
 [classpath]io.quarkus.hibernate.orm.panache.PanacheRepositoryBase.persist(ref [rt.jar]java.lang.Object)
...

This means these methods are called by your application.    
Indeed some of them need a semantic definition:    
* `Database.write` for CRUD methods of this library           

**List of supported libraries and classes** (partial support) for the last release :    

| Library name             | class package name                        | promoted in AIP since V. |
| -------------------------|:----------------------------------------- |:------------------------ |
| Quarkus Hibernate ORM with Panache| io.quarkus.hibernate.orm.panache.PanacheQuery   | not yet   |
| Quarkus Hibernate ORM with Panache| io.quarkus.hibernate.orm.panache.PanacheRepositoryBase   | not yet   |


 

and more to come as soon as reported by observation in the field and systematic researches


<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.3** and above, and will be also in future versions.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 and CSS4 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/#/extension?id=com.castsoftware.labs.dataflow.sme.kit&version=latest)

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer.log**     
1) Check that the 1 custom blackbox named **`Quarkus_Panache_1.0.0`** (version will vary) has been loaded correctly as follow:              

2022-02-19 03:48:47,960 [1] INFO  Load custom blackbox files
2022-02-19 03:48:47,960 [1] INFO  Load blackbox files in active extension folders
2022-02-19 03:48:47,990 [1] INFO  Adding blackbox C:/CARL/carl_windows_2.0.0.20220103/extensions/com.castsoftware.cassandra.labs.blackboxing.1.0.0\configuration\blackboxes\sendcredentials.JEE.Datastax.blackbox.xml
2022-02-19 03:48:47,995 [1] INFO  Validating sendCredentials.JEE.Datastax_1.0.0
2022-02-19 03:48:48,010 [1] INFO  Adding blackbox C:/CARL/carl_windows_2.0.0.20220103/extensions/com.castsoftware.cassandra.labs.blackboxing.1.0.0\configuration\blackboxes\sqli.JEE.Datastax.blackbox.xml
2022-02-19 03:48:48,015 [1] INFO  Validating sqli.JEE.Datastax_1.0.0
2022-02-19 03:48:48,017 [1] INFO  Adding blackbox C:/CARL/carl_windows_2.0.0.20220103/extensions/com.castsoftware.cassandra.labs.blackboxing.1.0.0\configuration\blackboxes\sqli.NET.CassandraCSharpDriver.blackbox.xml
2022-02-19 03:48:48,023 [1] INFO  Validating sqli.NET.CassandraCSharpDriver_1.0.0    
...    


<a name="expect"></a>
# What results can you expect?

Dataflow analysis will be enabled correctly for JEE applications using Quarkus Hibernate ORM with Panache.   
As a consequence, you may get flaws found in the SecurityAnalyzer log for `Avoid SQL injection`,  `Avoid second order SQL injection` & `Avoid SQL injection through API requests`, and violations displayed in the Dashboard, as follow:     

TOBE :  add a screen-shot of Dashboard (violation test case)    


<a name="rules"></a>
## List of quality rules

none defined, but the set of SQL injection rules will be further **enabled** thanks to this extension:   
1. 7742 - Avoid SQL injection  
1. 8420 - Avoid second order SQL injection  
1. 8490 - Avoid SQL injection through API requests  
and the 3 new rules with integer (since Security Analyzer v1.0.12-funcrel) :   
1. 1025058 - Avoid numeric user inputs in SQL queries  
1. 1025060 - Avoid second order numeric user inputs in SQL queries  
1. 1025062 - Avoid numeric user inputs in SQL queries through API requests  


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- Extend the coverage: define more methods for SQL injection flaw search, if needed. 
- Promote in Security Analyzer predefined methods        

<a name="RNs"></a>
## Release Notes

## Version 1.0.0 Release Notes
* Initial publication
* Define database target methods for 2 classes of Quarkus Hibernate ORM with Panache library. 

## Version 1.0.1 Release Notes
* Fixed an issue in .blackbox.xml file loading in release 1.0.0   
   




