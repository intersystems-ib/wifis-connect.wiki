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