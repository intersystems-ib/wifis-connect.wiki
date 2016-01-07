* Els missatges WiFIS destinats a la plataforma central **i-SISS.cat** han de complir uns determinats requisits de seguretat i incorporar una capçalera SAML amb les especificacions que estan detallades en la documentació disponible en [TicSalut] (http://www.ticsalut.cat/projectes/i-siss-cat/documents/8/document-on-sexplica-la-connectivitat-amb-i-sisscat).
* El Departament de Salut de la Generalitat de Catalunya proporciona unes llibreries Java i .NET (*HC3 Security Agent*) per generar la capçalera *SAML necessària per connectar amb la plataforma central.
* A continuació es detalla com incorporar aquestes llibreries en *WiFIS Easy Connect* per utilitzar-les a l'hora de generar la capçalera *SAML en enviar missatges WiFIS.

#### Fitxers
* Després de descomprimir el kit d'instal·lació de *WiFISEasyConnect_Install_version_####.zip* el subdirectori **samlProxyJava** contindrà els següents fitxers:

|Directori|Fitxer(s)|Descripció|
|---|---|---|
|**/cert**|test.\*|Certificados de seguridad generados para hacer pruebas en WiFIS Easy Connect.<br>**¡ESTOS CERTIFICADOS NO SON VÁLIDOS PARA PRODUCCIÓN!**|
|**/cert**|test.\*|Certificados de seguridad generados para hacer pruebas en WiFIS Easy Connect.<br>**¡ESTOS CERTIFICADOS NO SON VÁLIDOS PARA PRODUCCIÓN!**|