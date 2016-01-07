* The components of the layer *WiFIS Easy Connect* generate or receive Ensemble messages with a specific format described  in the tables below.
* The *Business Services* of *WiFIS Easy Connect* send a **WiFIS.Msg.GenericReq** to the *Business Process* and expect a synchronous response type **WIFIS.BS.s1.WSResposta**.
* The *Business Operations* of *WiFIS Easy Connect* should receive the HL7 message to send as a **WiFIS.Msg.GenericReq** and return a synchronous response back from the center as the destination **WIFIS.BS.s1.WSResposta**.

***

* Els components de la capa *WiFIS Easy Connect* generen o reben missatges de Ensemble que tenen un format específic descrit en les taules especificades a continuació.
* Els *Business Services* de *WiFIS Easy Connect* envien al *Business Process* de Ensemble un **WiFIS.Msg.GenericReq**, i esperen una resposta síncrona de tipus **WIFIS.BS.s1.WSResposta**.
* Els *Business Operations* de *WiFIS Easy Connect* han de rebre el missatge HL7 a enviar com un **WiFIS.Msg.GenericReq**, i retornen la resposta síncrona del centre de destinació com **WIFIS.BS.s1.WSResposta**.