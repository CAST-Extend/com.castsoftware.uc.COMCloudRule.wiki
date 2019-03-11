Welcome to the com.castsoftware.uc.COMCloudRule wiki!

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)  
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)  
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RN)
- [Version](#VR)

## **Introduction**

The extension contains quality rules that detects defects related to COM Components for .Net applications. The list of the rules is defined below.


<a name="situation"></a>
##  In what situation should you install this extension?
This extension should be used compulsorily for every application which will be scanned through CAST AIP. It become more critical when the scope is Function Point. 


<a name="AIPcompatibility"></a>
## CAST AIP compatibility

This extension is tested on 8.3.x

<a name="SupportedDBMS"></a>
## Supported DBMS servers
This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |   

 
<a name="Configuration"></a>
## Configuration instructions
Extension should be downloaded and installed as per standard documentation mentioned here :
https://doc.castsoftware.com/display/EXTEND/Extending+CAST+AIP

<a name="Operation"></a>
## Operation instructions
Source preparation and analysis configuration instructions
FP supported license key to be used

<a name="Analysis"></a>
### Analysis processing
The extension will work at application level (after all analyzers)



<a name="expect"></a>
## What results can you expect?

This extension contains a set of rules which will be run against the Schema of an application and the output will be captured in dashboard.

<a name="List Of Rules"></a>
Avoid Using COM Components: search for below strings and any file having these strings would be violations to the rule ‘Avoid using COM components’
1. Look in source code for ComImport(
2.Look in Source code for Using System.Runtime.IntropServices

<a name="KnownIssues"></a>
## Known issues
* none reported. Please report the issues to tooling team

<a name="Limitations"></a>
## Limitations and potential enhancements
add any if known enhancement

<a name="VR"></a>
## Versions
Version 1.0.0 

<a name="RN"></a>
##  Release Notes
First public version

