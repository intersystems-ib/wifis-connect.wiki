### WiFIS.V201.Test.Prod
* *WiFIS Easy Connect* includes a production instance to test the different components.
* Production does the following: 
    * Pick an HL7 file, converts it and sends it to a WiFIS webservice.
    * The production itself also acts as WiFIS webservice. It picks up the message, transforms it back and writes it into a file as XML and ER7.

#### Schema
* Production Scheme Example for sending messages:

  ![](https://www.intersystems.com/assets/sites/10/WiFIS_Ejemplo_Salida.png)

* Production Scheme Example for receiving messages

  ![](https://www.intersystems.com/assets/sites/10/WiFIS_Ejemplo_Entrada.png)

#### Components
###### Leer HL7 ER7 File
* Reads Files HL7 in ER7 format from a directory and sends them to *WiFIS Crear Msg*.

###### Leer HL7 XML File
* Reads Files HL7 in XML format from a directory and sends them to *WiFIS Crear Msg*.

###### WiFIS Crear Msg
* Receives an HL7 message, transforms it to XML and build a *WiFIS GenericReq*.
* Sends *WiFIS GenericReq* to *WiFIS Router*.

###### WiFIS Router
* Receives a message *WiFIS GenericReq* and resends it the appropriate place:
    * If the parameter *TargetConfigName* is defined, sends every message to the configured component.
    * In other case, depending on the content of the message sent to the appropriated *WiFIS X BO*. 
        * If the table *Centros* has been set a specific URL for a center and the message destination is that centre, the URL n the table will be used. 

###### WiFIS X BO
* Operation which is a WebService client and sends SOAP messages.
* If the parameter *WebServiceURL* is defined it will send every message to this URL.
* If *WiFIS Router* has added a specific URL because it has been configured in the table *Centros*, it will use that URL by *WiFIS Router*.

###### WIFIS.V.BS.X
* WebService and receives SOAP messages.
* Build a *WiFIS GenericReq* and sends it to *WiFIS Procesar Msg*.

###### WiFIS Procesar Msg
* Receives a *WiFIS GenericReq*, transforms it to ER7 and sends it to *Escribir HL7 ER7 Fichero* and *Escribir HL7 XML Fichero*.

###### Escribir HL7 ER7 Fichero
* Rep un missatge HL7 i l'escriu en un fitxer en format ER7.

###### Escribir HL7 XML Fichero
* Rep un missatge HL7 i l'escriu en un fitxer en format XML.

### Directories
The Example Production uses (by default) the directories below:
* *C:\Test\WIFIS\inHL7* – read in HL7 (ER7) messages.
* *C:\Test\WIFIS\archivedHL7* – archived HL7 (ER7) messages processed.
* *C:\Test\WIFIS\outHL7* – write out HL7 (ER7 and XML) messages.
* *C:\Test\WIFIS\val* – write message validation reports.

### URLs and credentials
* The components that send SOAP messages to WebServices WiFi should be configured to use an URL and credentials.
* The URL must match the address and port of the Ensemble application installed on production are available WebServices (including also the production).
* The credentials must be used if the installed production Ensemble which asks username and password to access the web application.
     * To create a new credential: Portal Management > Ensemble > Set credentials.

      ![](https://www.intersystems.com/assets/sites/10/Wifis_credencials2.png)

### WiFIS.V201.Test.ProdSAML
* Aquesta producció és exactament la mateixa producció que **WiFIS.V201.Test.Prod** però incorpora components i opcions per generar tiquet SAML.

> L'apartat [WiFIS.V201.Test.Prod](https://github.com/intersystems-ib/WiFIS/wiki/Example-Productions#wifisv201testprod) detalla els components i configuracions més importants de la producció excepte els de SAML.

> Per a la generació de tiquet SAML és necessari realitzar la instal·lació descrita a l'apartat [Guia instal·lació llibreries HC3SA] (https://github.com/intersystems-ib/WiFIS/wiki/HC3SA-Libraries.-Installation-Guide). 

#### Esquema Producció

![](https://www.intersystems.com/assets/sites/10/WiFIS_EjemploSAML_Salida.png)

#### Components
###### WiFIS Router
Igual que en l'exemple anterior, rep un missatge *WiFIS GenericReq* i el reenvia on correspongui:
* Si el paràmetre *SAMLJava* està marcat en la configuració, sol·licitarà al *Business Operation SAMLjava* la generació d'una capçalera SAML.

###### SAMLjava
Retorna una capçalera SAML que pot utilitzar-se en una trucada a webservice WiFIS:
* El paràmetre *ConfigurationFile* indica quin fitxer de configuració s'utilitzarà en invocar a la llibreria HC3SA.
* El paràmetre *ParameterFile* indica quin fitxer de paràmetres s'utilitzarà en invocar a la llibreria HC3SA.

###### JavaGateway
Servei que s'encarrega de gestionar la connexió amb la JVM del servidor per invocar llibreries Java externes.
* Els detalls de com configurar aquest component es descriuen en l'apartat [Guia instal·lació llibreries HC3SA] (https://github.com/intersystems-ib/WiFIS/wiki/HC3SA-Libraries.-Installation-Guide). 

***

### WiFIS.V201.Test.Prod
* *WiFIS Easy Connect* inclou una producció d'exemple per poder provar els diferents components. De forma resumida la producció fa el següent:
    * Recull un fitxer HL7, el transforma i l'envia a un webservice WiFIS. 
    * La pròpia producció també fa de webservice WiFIS de manera que recull el missatge el transforma de tornada i l´escriu en un fitxer com ER7 i com XML.

#### Esquema
* Esquema Producció Exemple per a enviament de missatges

  ![](https://www.intersystems.com/assets/sites/10/WiFIS_Ejemplo_Salida.png)

* Esquema Producció Exemple per a recepció de missatges

  ![](https://www.intersystems.com/assets/sites/10/WiFIS_Ejemplo_Entrada.png)

#### Components
###### Leer HL7 ER7 Fitxer
* Llegeix fitxers HL7 en format ER7 d'un directori i els envia a *WiFIS Crear Msg*.

###### Leer HL7 XML Fitxer
* Llegeix fitxers HL7 en format XML d'un directori i els envia a *WiFIS Crear Msg*.

###### WiFIS Crear Msg
* Rep un missatge HL7, el converteix a XML i construeix un *WiFIS GenericReq*.
* Envia el *WiFIS GenericReq* a *WiFIS Router*.

###### WiFIS Router
* Rep un missatge *WiFIS GenericReq* i el reenvía on correspongui:
    * Si el paràmetre *TargetConfigName* està definit, envia tots els missatges al component que s'hagi configurat.
    * En un altre cas, en funció del contingut del missatge l'enviarà al *WiFIS X BO* que correspongui.
        * Si en la taula *Centros* s'ha definit una URL específica per a un centre i el missatge està dirigit a aquest centre s'utilitzarà la URL definida en la taula *Centros*.

###### WiFIS X BO
* Operació que és un client de WebService i envia missatges SOAP.
* Si el paràmetre *WebServiceURL* està definit, envia tots els missatges a aquesta URL.
* Si *WiFIS Router* ha afegit una URL específica perquè ha trobat una configuració en la taula Centres, utilitzarà la URL afegida per *WiFIS Router*.

###### WIFIS.V.BS.X
* Servei que és un WebService i rep missatges SOAP.
* Construeix un *WiFIS GenericReq* i l'envia a *WiFIS Procesar Msg*.

###### WiFIS Procesar Msg
* Rep un *WiFIS GenericReq*, el transforma a ER7 i l'envia a *Escribir HL7 ER7 Fichero* i *Escribir HL7 XML Fichero*.

###### Escribir HL7 ER7 Fichero
* Rep un missatge HL7 i l'escriu en un fitxer en format ER7.

###### Escribir HL7 XML Fichero
* Rep un missatge HL7 i l'escriu en un fitxer en format XML.

### Directoris
La producció d'exemple utilitza (per defecte) els següents directoris:
* *C:\Test\WIFIS\inHL7* – llegir missatges HL7 (ER7) d'entrada.
* *C:\Test\WIFIS\archivedHL7* – arxivar missatges HL7 (ER7) d'entrada processats.
* *C:\Test\WIFIS\outHL7* – escriure missatges HL7 (ER7 i XML) de sortida.
* *C:\Test\WIFIS\val* – escriure informes de validació de missatges.

### URLs i credencials
* Els components que envien missatges SOAP als WebServices de WiFIS han de configurar-se per utilitzar una URL i unes credencials.
* La URL ha de coincidir amb l'adreça, port i aplicació del Ensemble on s'instal·li la producció estiguin disponibles els WebServices (inclosos també amb la producció).
* Les credencials han d'utilitzar-se si el Ensemble on s'instal·li la producció demana usuari i contrasenya per accedir a l'aplicació web.
    * Per crear una nova credencial: Portal de Gestión > Ensemble > Configurar Credenciales.

      ![](https://www.intersystems.com/assets/sites/10/Wifis_credencials2.png)

### WiFIS.V201.Test.ProdSAML
* Aquesta producció és exactament la mateixa producció que **WiFIS.V201.Test.Prod** però incorpora components i opcions per generar tiquet SAML.

> L'apartat [WiFIS.V201.Test.Prod](https://github.com/intersystems-ib/WiFIS/wiki/Example-Productions#wifisv201testprod) detalla els components i configuracions més importants de la producció excepte els de SAML.

> Per a la generació de tiquet SAML és necessari realitzar la instal·lació descrita a l'apartat [Guia instal·lació llibreries HC3SA] (https://github.com/intersystems-ib/WiFIS/wiki/HC3SA-Libraries.-Installation-Guide). 

#### Esquema Producció

![](https://www.intersystems.com/assets/sites/10/WiFIS_EjemploSAML_Salida.png)

#### Components
###### WiFIS Router
Igual que en l'exemple anterior, rep un missatge *WiFIS GenericReq* i el reenvia on correspongui:
* Si el paràmetre *SAMLJava* està marcat en la configuració, sol·licitarà al *Business Operation SAMLjava* la generació d'una capçalera SAML.

###### SAMLjava
Retorna una capçalera SAML que pot utilitzar-se en una trucada a webservice WiFIS:
* El paràmetre *ConfigurationFile* indica quin fitxer de configuració s'utilitzarà en invocar a la llibreria HC3SA.
* El paràmetre *ParameterFile* indica quin fitxer de paràmetres s'utilitzarà en invocar a la llibreria HC3SA.

###### JavaGateway
Servei que s'encarrega de gestionar la connexió amb la JVM del servidor per invocar llibreries Java externes.
* Els detalls de com configurar aquest component es descriuen en l'apartat [Guia instal·lació llibreries HC3SA] (https://github.com/intersystems-ib/WiFIS/wiki/HC3SA-Libraries.-Installation-Guide). 
