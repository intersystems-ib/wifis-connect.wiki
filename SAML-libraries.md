# HC3SA (HC3 Security Agent)
* WiFIS messages for central platform **i-SISS.cat** must meet certain security requirements and incorporate a header SAML with the specifications detailed in the documentation [TicSalut](http://www.ticsalut.cat/projectes/i-siss-cat/documents/8/document-on-sexplica-la-connectivitat-amb-i-sisscat).
* The *Departament de Salut* of the Generalitat of Catalonia provides a Java and .NET libraries (*HC3 Security Agent*) to generate the header SAML, necessary to connect to the central platform.
* You can find below how to include these libraries into *WiFIS Easy Connect* for use in generating SAML header when sending *WiFIS* messages.

# Download files

|Directory|File(s)|Description|
|---|---|---|
|**/cert**|test.\*|Security certificates generated for testing in *WiFIS Easy Connect*.<br>**THESE CERTIFICATES ARE NOT VALID FOR PRODUCTION!**|
|**/config**|hccsa.properties|Configuration file from HC3SA library (see documentation [TicSalut] (http://www.ticsalut.cat/projectes/i-siss-cat/documents/8/document-on-sexplica-la-connectivitat-amb-i-sisscat)).|
||parameters.properties|File containing the attributes that will be included into SAML header (see attributes required documentation [TicSalut] (http://www.ticsalut.cat/projectes/i-siss-cat/documents/8/document-on-sexplica-la-connectivitat-amb-i-sisscat)).|
|**/lib**|\*.jar|Needed Libraries for HC3SA execution.|
|**/**|hc3saSamlProxy.jar|Proxy will use Ensemble to invoke generating SAML header from libraries HC3SA.|
||run.bat<br>run.sh|Script to run a simple test using *hc3saSamlProxy.jar* <br> *run.bat* for Windows and *run.sh* for Unix|

# Java Development Kit
* *Java Development Kit version 8* must be installed on the Ensemble server.
* The tests were performed with version *jdk1.8.0_65*.

# Simple Test Execution
It is advisable to take a simple test to verify that the library works correctly on the server before linking with Ensemble:  

1. Edit the file *run.bat* or *run.sh* to modify the section *CONFIG* to establish routes and JDK libraries server.  
![](https://www.intersystems.com/assets/sites/10/WiFIS_RunBat.png)  
2. Editing configuration files *hccsa.properties* and *parameters.properties* as needed.  
![](https://www.intersystems.com/assets/sites/10/WiFIS_hccsa.prop_.png)  
3. Execute *run.bat* or *run.sh* to check the screen output with the SAML header generated.  
![](https://www.intersystems.com/assets/sites/10/WiFIS_RunBat2.png)  
4. The execution of the test generates the file *classpath.txt* that has the exact path to the libraries to use as *CLASSPATH* and they will be needed for Java Gateway in Ensemble configuration.  

# Link libraries with Ensemble
## Java Gateway
* To invoke Java libraries from Ensemble it is necessary to have a Java Gateway service, you can start it manually or through an Ensemble service.
* Open test production `WiFIS.V201.Test.ProdSAML` and configure the service **JavaGateway**:  

| Setting | Description |
| --- | --- |
| Port | port for communications between Java Gateway and Java classes. It must be an available port in the server (by default 55555) |  
| JavaHome | path of JDK in the server |  
| Classpath | path to the needed external libraries (view *classpath.txt* generated after running *run.bat*) |  
| Log File | path to the file that will save the log of this service |  

## Import *JAR* into Ensemble:  
* Studio > Tools > Complements > Java Gateway Wizard*. It must be used the same port and Classpath of the  *JavaGateway*.    
![](https://www.intersystems.com/assets/sites/10/WiFIS_Import1.png)  
![](https://www.intersystems.com/assets/sites/10/WiFIS_Import2.png)  
![](https://www.intersystems.com/assets/sites/10/WiFIS_Import3.png)  

* Classes `hc3sa.saml.ProxyHC3SAML`, `java.*`, `javax.*` will be generated after importing jar.
