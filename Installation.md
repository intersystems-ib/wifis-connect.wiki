# Requirements
* [InterSystems Ensemble](http://www.intersystems.com/our-products/ensemble/ensemble-overview/).
* [InterSystems Tool Box (ITB)](https://github.com/intersystems-ib/ITB).  
ITB is used to convert HL7 v2.5 messages in XML format to `EnsLib.HL7.Message` and viceversa.  

# Install ITB package
* Install ITB in the **same namespace** where you want to install *WiFIS Easy Connect*.
* Follow [ITB installation instructions](https://github.com/intersystems-ib/ITB/wiki/Installation---Upgrade)

# Download installation files
Depending on your Ensemble version download the correct release:
* **Ensemble 2014, 2015, 2016**: [v.2.7](https://github.com/intersystems-ib/WiFIS/releases/tag/v2.7)
* **Ensemble 2013**: [v2.7-2013](https://github.com/intersystems-ib/WiFIS/releases/tag/v2.7-2013) 

# Unzip installation files
Unzip downloaded file into a temporary location (e.g. *C:\Temp*).

# Load installer
* Open an Ensemble Terminal session
* In the Terminal session
  * Change to a namespace where [ITB](https://github.com/intersystems-ib/ITB) is installed (e.g. *ENSEMBLE*).  
  * Load the installer:

```
    ENSEMBLE>do $system.OBJ.Load("C:\Temp\WiFIS-master\cache\cls\WiFIS\V201\Utils\Installer.xml","c")
    Load started on 01/11/2016 20:38:35
    Loading file C:\Users\afuentes\Documents\ISC\workspace\WiFIS\cache\cls\WiFIS\V201\Utils\Installer.xml as xml
    Imported class: WiFIS.V201.Utils.Installer
    Compiling class WiFIS.V201.Utils.Installer
    Compiling routine WiFIS.V201.Utils.Installer.1
    Load finished successfully.
```

# Run installer
```
    ENSEMBLE>do ##class(WiFIS.V201.Utils.Installer).Run("C:\Temp\WiFIS-master\cache\")
    [2016-01-11 20:38:49] WiFISEasyConnect Installer started
    [2016-01-11 20:38:49] Install Files started
    [2016-01-11 20:38:49] __Importing includes...done
    [2016-01-11 20:38:50] __Importing classes...done
    [2016-01-11 20:39:00] __Importing hl7 schema...done
    [2016-01-11 20:39:01] __Importing lookup tables...done
    [2016-01-11 20:39:01] Install Files ended
    [2016-01-11 20:39:01] WiFISEasyConnect Checking started
    [2016-01-11 20:39:01] __WiFIS.Info.VERSION=2.6
    [2016-01-11 20:39:01] __WiFIS.Info.ITBMINVERSION=1.9
    [2016-01-11 20:39:01] WiFISEasyConnect Checking ended
    [2016-01-11 20:39:01] WiFISEasyConnect Installer ended
    [2016-01-11 20:39:01] Status=OK
```

# SAML libraries configuration
Please, follow documentation instructions: [documentation](https://github.com/intersystems-ib/WiFIS/wiki/SAML-libraries)