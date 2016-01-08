* WiFIS messages for central platform **i-SISS.cat** must meet certain security requirements and incorporate a header SAML with the specifications detailed in the documentation [TicSalut](http://www.ticsalut.cat/projectes/i-siss-cat/documents/8/document-on-sexplica-la-connectivitat-amb-i-sisscat).
* The *Departament de Salut* of the Generalitat of Catalonia provides a Java and .NET libraries (*HC3 Security Agent*) to generate the header SAML, necessary to connect to the central platform.
* You can find below how to include these libraries into *WiFIS Easy Connect* for use in generating SAML header when sending *WiFIS* messages.

#### Files
* After unpacking the installation kit *WiFISEasyConnect_Install_version_####.Zip* the directory **samlProxyJava** contains the following files:

|Directory|File(s)|Description|
|---|---|---|
|**/cert**|test.\*|Security certificates generated for testing in *WiFIS Easy Connect*.<br>**THESE CERTIFICATES ARE NOT VALID FOR PRODUCTION!**|
|**/config**|hccsa.properties|Configuration file from HC3SA library (see documentation [TicSalut] (http://www.ticsalut.cat/projectes/i-siss-cat/documents/8/document-on-sexplica-la-connectivitat-amb-i-sisscat)).|
||parameters.properties|Fitxer que conté els atributs que s'inseriran en capçalera SAML (veure atributs obligatoris en documentació [TicSalut] (http://www.ticsalut.cat/projectes/i-siss-cat/documents/8/document-on-sexplica-la-connectivitat-amb-i-sisscat)).|
|**/lib**|\*.jar|Llibreries necessàries per a l'execució de HC3SA.|
|**/**|hc3saSamlProxy.jar|Proxy que utilitzarà Ensemble per invocar la generació de capçalera SAML des de les llibreries HC3SA.|
||run.bat<br>run.sh|Script per executar una prova simple utilitzant hc3saSamlProxy.jar<br>run.bat para Windows i run.sh para Unix|

#### Configuració
##### Java Development Kit
* Ha d'instal·lar-se en el servidor *Ensemble un Java Development Kit* versió 8.
* Les proves s'han realitzat amb la versió *jdk1.8.0_65*.

##### Execució de Prova Simple
* És recomanable fer una prova simple per verificar que la llibreria funciona correctament en el servidor abans d'enllaçar-la amb Ensemble:

    1. Editar el fitxer *run.bat* o *run.sh* i modificar la secció *CONFIG* per establir les rutes de JDK i les llibreries del servidor.
       
       ![](https://www.intersystems.com/assets/sites/10/WiFIS_RunBat.png)
    2. Editar fitxers de configuració de *hccsa.properties* i *parameters.properties* segons sigui necessari.
       
       ![](https://www.intersystems.com/assets/sites/10/WiFIS_hccsa.prop_.png)
    3. Executar *run.bat* o *run.sh* i comprovar que s'imprimeix per pantalla la capçalera SAML generada.

       ![](https://www.intersystems.com/assets/sites/10/WiFIS_RunBat2.png)
    4. L'execució de la prova genera el fitxer *classpath.txt* que conté la ruta exacta a les llibreries que s'han utilitzat com *CLASSPATH* i que s'han de tenir en compte a l'hora de configurar el Java Gateway en Ensemble.

#### Enllaçar llibreries amb Ensemble
##### Java Gateway
* Per poder invocar llibreries Java des de Ensemble és necessari tenir un Java Gateway en servei, pot iniciar-se manualment o a través d'un servei de Ensemble.
    1. Obrir la producció de prova **WiFIS.V201.Test.ProdSAML** i configurar el servei **JavaGateway**:
        1. **Port** – port per a comunicacions entre Java Gateway i classes Java. Ha de ser un port disponible en el servidor (per defecte 55555).
        2. **JavaHome** – ruta del JDK instal·lat en el servidor.
        3. **Ruta de classe** – ruta a les llibreries externes necessàries (veure *classpath.txt* generat en invocar *run.bat*)
        4. **Arxiu log** – ruta a un arxiu que contindrà el log d'aquest servei.
    2. Importar classes en Ensemble:
        1. *Studio > Herramientas > Complementos ... > Asistente de Java Gateway*. Ha d'utilitzar-se el mateix port i rutes de classes que les configurades en el servei *JavaGateway* de la producció.

       ![](https://www.intersystems.com/assets/sites/10/WiFIS_Import1.png)
       ![](https://www.intersystems.com/assets/sites/10/WiFIS_Import2.png)
       ![](https://www.intersystems.com/assets/sites/10/WiFIS_Import3.png)

    3. Com a resultat de la importació es generaran en Ensemble les classes **hc3sa.saml.ProxyHC3SAML**, *java.*\*, *javax.*\*, etc.


***

* Els missatges WiFIS destinats a la plataforma central **i-SISS.cat** han de complir uns determinats requisits de seguretat i incorporar una capçalera SAML amb les especificacions que estan detallades en la documentació disponible en [TicSalut] (http://www.ticsalut.cat/projectes/i-siss-cat/documents/8/document-on-sexplica-la-connectivitat-amb-i-sisscat).
* El Departament de Salut de la Generalitat de Catalunya proporciona unes llibreries Java i .NET (*HC3 Security Agent*) per generar la capçalera *SAML necessària per connectar amb la plataforma central.
* A continuació es detalla com incorporar aquestes llibreries en *WiFIS Easy Connect* per utilitzar-les a l'hora de generar la capçalera *SAML en enviar missatges WiFIS.

#### Fitxers
* Després de descomprimir el kit d'instal·lació de *WiFISEasyConnect_Install_version_####.zip* el subdirectori **samlProxyJava** contindrà els següents fitxers:

|Directori|Fitxer(s)|Descripció|
|---|---|---|
|**/cert**|test.\*|Certificados de seguridad generados para hacer pruebas en WiFIS Easy Connect.<br>**¡ESTOS CERTIFICADOS NO SON VÁLIDOS PARA PRODUCCIÓN!**|
|**/config**|hccsa.properties|Fitxer de configuració de la llibreria HC3SA (veure documentació [TicSalut] (http://www.ticsalut.cat/projectes/i-siss-cat/documents/8/document-on-sexplica-la-connectivitat-amb-i-sisscat)).|
||parameters.properties|Fitxer que conté els atributs que s'inseriran en capçalera SAML (veure atributs obligatoris en documentació [TicSalut] (http://www.ticsalut.cat/projectes/i-siss-cat/documents/8/document-on-sexplica-la-connectivitat-amb-i-sisscat)).|
|**/lib**|\*.jar|Llibreries necessàries per a l'execució de HC3SA.|
|**/**|hc3saSamlProxy.jar|Proxy que utilitzarà Ensemble per invocar la generació de capçalera SAML des de les llibreries HC3SA.|
||run.bat<br>run.sh|Script per executar una prova simple utilitzant hc3saSamlProxy.jar<br>run.bat para Windows i run.sh para Unix|

#### Configuració
##### Java Development Kit
* Ha d'instal·lar-se en el servidor *Ensemble un Java Development Kit* versió 8.
* Les proves s'han realitzat amb la versió *jdk1.8.0_65*.

##### Execució de Prova Simple
* És recomanable fer una prova simple per verificar que la llibreria funciona correctament en el servidor abans d'enllaçar-la amb Ensemble:

    1. Editar el fitxer *run.bat* o *run.sh* i modificar la secció *CONFIG* per establir les rutes de JDK i les llibreries del servidor.
       
       ![](https://www.intersystems.com/assets/sites/10/WiFIS_RunBat.png)
    2. Editar fitxers de configuració de *hccsa.properties* i *parameters.properties* segons sigui necessari.
       
       ![](https://www.intersystems.com/assets/sites/10/WiFIS_hccsa.prop_.png)
    3. Executar *run.bat* o *run.sh* i comprovar que s'imprimeix per pantalla la capçalera SAML generada.

       ![](https://www.intersystems.com/assets/sites/10/WiFIS_RunBat2.png)
    4. L'execució de la prova genera el fitxer *classpath.txt* que conté la ruta exacta a les llibreries que s'han utilitzat com *CLASSPATH* i que s'han de tenir en compte a l'hora de configurar el Java Gateway en Ensemble.

#### Enllaçar llibreries amb Ensemble
##### Java Gateway
* Per poder invocar llibreries Java des de Ensemble és necessari tenir un Java Gateway en servei, pot iniciar-se manualment o a través d'un servei de Ensemble.
    1. Obrir la producció de prova **WiFIS.V201.Test.ProdSAML** i configurar el servei **JavaGateway**:
        1. **Port** – port per a comunicacions entre Java Gateway i classes Java. Ha de ser un port disponible en el servidor (per defecte 55555).
        2. **JavaHome** – ruta del JDK instal·lat en el servidor.
        3. **Ruta de classe** – ruta a les llibreries externes necessàries (veure *classpath.txt* generat en invocar *run.bat*)
        4. **Arxiu log** – ruta a un arxiu que contindrà el log d'aquest servei.
    2. Importar classes en Ensemble:
        1. *Studio > Herramientas > Complementos ... > Asistente de Java Gateway*. Ha d'utilitzar-se el mateix port i rutes de classes que les configurades en el servei *JavaGateway* de la producció.

       ![](https://www.intersystems.com/assets/sites/10/WiFIS_Import1.png)
       ![](https://www.intersystems.com/assets/sites/10/WiFIS_Import2.png)
       ![](https://www.intersystems.com/assets/sites/10/WiFIS_Import3.png)

    3. Com a resultat de la importació es generaran en Ensemble les classes **hc3sa.saml.ProxyHC3SAML**, *java.*\*, *javax.*\*, etc.