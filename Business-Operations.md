* There is only one class of *Business Operation* (**WIFIS.BO.WIFISHL7Port**) that allows you to call any *WiFIS* webservice by invoking the corresponding SOAP proxy class.
* The class receives an Ensemble message type **WiFIS.Msg.GenericReq** and returns a response type **WIFIS.BS.s1.WSResposta**.
* In the production where is implemented Ensemble *WiFIS* integration should be added a *Business Operation* of the class **WIFIS.BO.WIFISHL7Port** for each service (referrals, appointments, etc. ).
    * In the field **WebService Client Class** of the *Business Operation* configuration should be reported the name of the class to use.
* When you send a message **WiFIS.Msg.GenericReq** to the *Business Operation* if the URL field is reported it will use this URL, otherwise it will use the default URLs configured in BO.

![](![](https://www.intersystems.com/assets/sites/10/WiFIS_Arch_Entrada.png))

#### Classes of WebServices Clients
* Every *WiFIS* workflow has his own WebService with his WSDL defined according to the specifications.
* It has been generated SOAP proxy classes with the SOAP wizard of Ensemble that correspond to each web service (subclasses *%SOAP.Webclient*).
***

* Hi ha una única classe de *Business Operation* (**WIFIS.BO.WIFISHL7Port**) que permet cridar a qualsevol dels serveis web de *WiFIS* mitjançant la invocació de la classe proxy SOAP corresponent.
* La classe rep un missatge de Ensemble de tipus **WiFIS.Msg.GenericReq** i retorna una resposta de tipus **WIFIS.BS.s1.WSResposta**.
* En la producció de Ensemble on s'implementi la integració *WiFIS*, s'ha d'afegir un *Business Operation* de la classe **WIFIS.BO.WIFISHL7Port** per a cada servei (Derivacions, Cites, etc.)
    * En la configuració del *Business Operation*, en el camp **WebService Client Class**, s'informa el nom de la classe proxy a usar.
* Quan s'envia un missatge **WiFIS.Msg.GenericReq** al *Business Operation* si el camp URL està informat s'utilitzarà aquesta URL, en cas contrari s'utilitzarà la URL per defecte configurada en el BO.

![](![](https://www.intersystems.com/assets/sites/10/WiFIS_Arch_Entrada.png))

#### Classes de clients de WebServices
* Cada circuit *WiFIS* té el seu propi servei web amb el seu WSDL definida segons les especificacions. 
* Amb l'Assistent de client SOAP de Ensemble, s'han generat les classes de SOAP Proxy que corresponen a cada servei web (subclasses de *%SOAP.Webclient*).