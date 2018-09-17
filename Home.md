Welcome to the com.castsoftware.uc.GenericReport wiki!

Prerequisite:

- Generic report extension will create the Generic object only which is based on the filename.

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
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RN)

<a name="introduction"></a>
# Introduction 
This extension will create the Generic object only which is based on the filename.

<a name="situation"></a>
# In what situation should you install this extension?
When your application contains .rpt,.xdmz, .eex, .rdf,.xls,.html,.wid,.rptconfig,.rptdesign,.txt,.csv,.asl and .rdl source code.    


<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with AIP versions 8.XXX.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 and 3 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.
Generic Report extension should be deployed and Analysis Unit configured for them.

No other configuration is required.


<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
none.        

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
At End of analysis will create the Generic object only which is based on the filename.

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:  
Application Extension log :  this log is stored in LISA folder.


<a name="expect"></a>
# What results can you expect?
New links will be created.

<a name="links"></a>
## List of links between custom objects
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| None            | None            |  None           |  None                                                           |
|  None           |  None           |  None           |  None                                                           |

<a name="graphical"></a>
## Sample graphical view in Enlighten


<a name="rules"></a>
## List of quality rules

- none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- none

<a name="RN"></a>
# Release Notes

## Version 1.0.0 Release Notes
* Initial version

## Version 1.1.0 Release Notes
future version placeholder






