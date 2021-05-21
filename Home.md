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
- [Bug Fix List](#Bug)
- [Release Notes](#RN)

<a name="introduction"></a>
# Introduction 
This extension will create the Generic object only which is based on the filename.    
This trick is used for Function Point count use case in specific cases.    


<a name="situation"></a>
# In what situation should you install this extension?
When your application contains source code with any of following file extensions:    
.rpt, .xdmz, .eex, .rdf, .xls, .html(application specific),    
.wid, .rptconfig, .rptdesign, .txt, .csv(application specific),    
.asl and .rdl        

This extension is compatible with AIP Console.

<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with AIP versions 8.2.3 and above.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4| PG On Linux|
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
In Generic Report extension .html extension file(application Specific) also analysed and the same is analyzed by HTML5 Analyzer as well and here is the conflict. To resolve the conflict these are the steps.
 * Open the CMS and select Universal under Technology tab as highlighted in image. 


![TechnologyTab](https://user-images.githubusercontent.com/29142794/65125424-f5d2a500-da12-11e9-9a14-051bda299c23.jpg)

 * Select Universal from technology, under Universal select Platform Setting tab. Here you can find the GenericReportExtn extension if installed using server manager select GenericReportExtn and double click.

![Universal](https://user-images.githubusercontent.com/29142794/65124469-793fc680-da12-11e9-974b-c353596053ea.JPG)

 * Double click on GenericReport extn which is highlighted in the image, new window will open in CMS. 
![GenericRpt](https://user-images.githubusercontent.com/29142794/65125499-14d13700-da13-11e9-88d9-f3269708e5d6.JPG)

 * Now remove the .html from "Extension" section for Generic Report extension and save it.
 
![Edit](https://user-images.githubusercontent.com/29142794/65125520-1ef33580-da13-11e9-9430-bc5b17cb143d.JPG)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
At End of analysis this extension will create the Generic object only, which is based on the filename.

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:  
Application Extension log :  this log is stored in LISA folder.


<a name="expect"></a>
# What results can you expect?
No linking between the objects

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

<a name="Bug"></a>
# Bug Fix List
1. Application specific bug fixed.
2. Fixed issue for Added Deleted object during snapshot
3. Wrong file path issue related to ASDL source file.
4. Version 1.0.6 having one bug, which taking wrong file path for ASDL type file.
   This version(1.0.7) released with fix.
5. Version 1.0.7 having issue with html files and trying to analyse the Shell file also which is wrong.
   This version(1.0.8) released with fix.

<a name="RN"></a>
# Release Notes

## Version 1.0.0 Release Notes
* Initial version

## Version 1.0.8 Release Notes
  Version 1.0.7 having one bug, which trying to analyse the Shell file.
  This version released with fix. 

## Version 1.0.9 Release Notes
Updated metamodel encoding





