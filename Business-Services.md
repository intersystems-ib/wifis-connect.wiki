### Import WSDL of WiFIS
* The *Business Services* of *WiFIS Easy Connect* must meet the WSDL defined in the implementation guide.
* They have been generated with SOAP wizard of Ensemble, to have the interface specified by WiFIS.
* After generating *Business Services* with the wizard, the following changes were made:
    * Change the superclass to *WIFIS.BS.V1Service*. This class has the implementation generic for all *Business Services* of WiFIS.
    * The implementation of each Web Service method calls a generic method of super class using as parameter the name of the workflow and the operation performed:

      `quit ..Forward(any,"eConsultes","ConfirmarAccio")`

### Common implementation for Web Services
* Because of details of chosen implementation, the WSDL returned by Ensemble for this Web Service could not meet the exact format of WSDL WiFi, and this could cause problems if a client requests the WSDL with `http://<URL>?WSDL`



***
### Importació WSDL de WiFIS
* Els *Business Services* de *WiFIS Easy Connect* han de complir amb la WSDL definida en la guia de implementació de WiFIS.
* S'han generat amb l'assistent de SOAP de Ensemble, perquè tinguin l'interfície especificada per WiFIS.
* Després de generar els *Business Services* amb l'assistent, s'han fet els següents canvis:
    * Canviar la super classe a *WIFIS.BS.V1Service*. Aquesta classe conté la implementació genèrica a tots els *Business Services* de WiFIS.
    * La implementació de cada mètode del servei web crida a un mètode genèric de la super classe utilitzant com paràmetres el nom del circuit i de la operació a realitzar:

      `quit ..Forward(any,"eConsultes","ConfirmarAccio")`

### Implementació comú als Serveis Web
* A causa de detalls de la implementació escollida, la WSDL retornada per Ensemble per a aquest servei web no compleix sempre el format exacte de WSDL WiFIS, i això pot ocasionar problemes si un client sol·licita la WSDL amb `http://<URL>?WSDL`

