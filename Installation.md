# Requirements
* [InterSystems Ensemble](http://www.intersystems.com/our-products/ensemble/ensemble-overview/) version >= 2013.1
* [InterSystems Tool Box (ITB)](https://github.com/intersystems-ib/ITB) version >= 1.9  
ITB is used to convert HL7 v2.5 messages in XML format to `EnsLib.HL7.Message` and viceversa.  

# Install ITB package
* Install ITB in the **same namespace** where you want to install *WiFIS Easy Connect*.
* Follow [ITB installation instructions](https://github.com/intersystems-ib/ITB/wiki/Installation---Upgrade)

# Download installation files
Get latest version. [Download](https://github.com/intersystems-ib/WiFIS/archive/master.zip) 

# Unzip installation files
Unzip downloaded file in a temporary location (e.g. *C:\Temp*).

# Load installer
* Open an Ensemble Terminal session
* In the Terminal session
  * Change to a namespace where [ITB](https://github.com/intersystems-ib/ITB) is installed (e.g. *ENSEMBLE*).  
  * Load the installer:

```
    ENSEMBLE>do $system.OBJ.Load("C:\Temp\WiFIS-master\cache\cls\WiFIS\V201\Utils\Installer.xml","c")
    Load started on 01/11/2016 20:21:20
    Loading file C:\Temp\WiFIS-master\cache\cls\WiFIS\V201\Utils\Installer.xml as xml
    Imported class: WiFIS.V201.Utils.Installer
    Compiling class WiFIS.V201.Utils.Installer
    Compiling routine WiFIS.V201.Utils.Installer.1
    Load finished successfully.
```

# Run installer
```
    ENSEMBLE>set wifis="C:\Temp\WiFISEasyConnect_2.6_2014" 
    ENSEMBLE>do ##class(WiFIS.V201.Utils.Installer).Run(wifis)
    [2015-11-16 11:00:41] WiFISEasyConnect Installer started 
    [2015-11-16 11:00:41] Install Files started
    [2015-11-16 11:00:41] __Importing includes...done 
    [2015-11-16 11:00:41] __Importing classes...done 
    [2015-11-16 11:01:27] __Importing hl7 schema...done 
    [2015-11-16 11:01:30] __Importing lookup tables...done 
    [2015-11-16 11:01:30] Install Files ended
    [2015-11-16 11:01:30] WiFISEasyConnect Checking started 
    [2015-11-16 11:01:30] __WiFIS.Info.VERSION=2.6 
    [2015-11-16 11:01:30] __WiFIS.Info.ITBMINVERSION=1.9 
    [2015-11-16 11:01:30] WiFISEasyConnect Checking ended 
    [2015-11-16 11:01:30] WiFISEasyConnect Installer ended 
    [2015-11-16 11:01:30] Status=OK
```