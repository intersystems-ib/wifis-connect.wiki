* The components of the layer *WiFIS Easy Connect* generate or receive Ensemble messages with a specific format described  in the tables below.
* The *Business Services* of *WiFIS Easy Connect* send a **WiFIS.Msg.GenericReq** to the *Business Process* and expect a synchronous response type **WIFIS.BS.s1.WSResposta**.
* The *Business Operations* of *WiFIS Easy Connect* should receive the HL7 message to send as a **WiFIS.Msg.GenericReq** and return a synchronous response back from the center as the destination **WIFIS.BS.s1.WSResposta**.

#### WiFIS.Msg.GenericReq
| Field  | Details                                                                                                                     |
|--------|-----------------------------------------------------------------------------------------------------------------------------|
| *Origen* | Field MSH.4 message origin. <br> Extracted by *Business Service WiFIS* when the message has been received.<br> Format: [EP\|UP].Centre |
|  *Destino* |  Field MSH.6 message destination <br> Extracted by "Business Service WiFIS* when the message has been received.<br> Format: [EP\|UP].Centre                                                                                                                           |
| *Servicio* |  Service WiFIS called: eConsultes, Cites, Laboratori, ConsultaDades, etc.                                                                                                                           |
| *Tipo* |   Web Service calling method<br>Operation to perform (DemanarNova, Cancelar, etc.)                                                                                                                          |
| *DatosXML* |   HL7 XML message received or to send                                                                                                                          |
| *URL* |  URL to invoke the Web service to send a message to the destination <br> It is filled before passing to the Business Operation, this way you can call multiple destinations centers using the same Business Operation                                                                                                                           |
| *SAMLTicket* | SAML ticket to use in a webservice WiFIS invocation.                                                                                                                            |
***

* Els components de la capa *WiFIS Easy Connect* generen o reben missatges de Ensemble que tenen un format específic descrit en les taules especificades a continuació.
* Els *Business Services* de *WiFIS Easy Connect* envien al *Business Process* de Ensemble un **WiFIS.Msg.GenericReq**, i esperen una resposta síncrona de tipus **WIFIS.BS.s1.WSResposta**.
* Els *Business Operations* de *WiFIS Easy Connect* han de rebre el missatge HL7 a enviar com un **WiFIS.Msg.GenericReq**, i retornen la resposta síncrona del centre de destinació com **WIFIS.BS.s1.WSResposta**.

#### WiFIS.Msg.GenericReq
| Field  | Details                                                                                                                     |
|--------|-----------------------------------------------------------------------------------------------------------------------------|
| *Origen* | Field MSH.4 message origin. <br> Extracted by *Business Service WiFIS* when the message has been received.<br> Format: [EP\|UP].Centre |
|  Destino      |  Field MSH.6 message destination <br> Extracted by "Business Service WiFIS* when the message has been received.<br> Format: [EP\|UP].Centre                                                                                                                           |
| *Servicio* |  Servicio WiFIS invocado: eConsultes, Cites, Laboratori, ConsultaDades, etc.                                                                                                                           |
| *Tipo*       |   Método del servicio web invocado<br>Es la operación a realizar (DemanarNova, Cancelar, etc.)                                                                                                                          |
| *DatosXML*        |   Mensaje XML de HL7 recibido o a enviar                                                                                                                          |
| *URL*       |  La URL del servicio web a invocar para enviar un mensaje al destino <br>Se rellena antes de pasarlo al Business Operation, de esta forma se puede llamar a varios centros destinos utilizando el mismo Business Operation                                                                                                                           |
|   *SAMLTicket*     |  Ticket SAML que se desea utilizar en la llamada a un webservice WiFIS.                                                                                                                            |