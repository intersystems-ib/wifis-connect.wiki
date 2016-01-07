#### InterSystems Tool Box [(ITB)](https://github.com/intersystems-ib/ITB)
* WiFIS uses HL7 ver.2.5 in XML format.
* Package *WiFIS Easy Connect* is distributed together with another package called InterSystems Tool Box [(ITB)](https://github.com/intersystems-ib/ITB).
* ITB Tools will be responsible for managing the transformation between HL7 formats ER7 (pipes) and XML.
* It is mandatory to load the names of the groups of segments for XML version (see Appendix B Installation Guide) to transform an HL7 ER7 message to XML.

#### WiFIS.Msg.GenericReq -> EnsLib.HL7.Message Transformation
|Origin Message|Destination Message|
|--------------|-------------------|
| **WiFIS.Msg.GenericReq** <br>*Origen*<br>*Destino*<br>**Servicio**\*<br>**Tipo**\*<br>**DatosXML**\*<br>*URL*<br>*SAMLTicket* | EnsLib.HL7.Message Category 2.5 |

* The data transformation class **WIFIS.DT.XML2HL7** transforms a *WiFIS* message in a message **ENSLIB.HL7.Message** version 2.5 and the corresponding message type.
* \* To avoid losing information, the data of the fields *Servicio* and *Tipo* (not in *DatosXML*) in the MSH segment of the destination message.

***

#### InterSystems Tool Box [(ITB)](https://github.com/intersystems-ib/ITB)
* WiFIS utilitza HL7 versió 2.5 en format XML.
* El paquet *WiFIS Easy Connect* es distribueix conjuntament amb un altre paquet denominat InterSystems Tool Box [(ITB)](https://github.com/intersystems-ib/ITB).
* Les eines ITB seran les encarregades de gestionar les transformacions HL7 entre els formats ER7 (pipes) i XML.
* Per transformar un missatge HL7 ER7 a XML es necessiten tenir carregats els noms dels grups de segments per a la versió XML (veure ANNEXO B Guia d'Instal·lació).

#### Transformació WiFIS.Msg.GenericReq -> EnsLib.HL7.Message
|Missatge Origen|Missatge Destinació|
|--------------|-------------------|
| **WiFIS.Msg.GenericReq** <br>*Origen*<br>*Destino*<br>**Servicio**\*<br>**Tipo**\*<br>**DatosXML**\*<br>*URL*<br>*SAMLTicket* | EnsLib.HL7.Message Category 2.5 |

* La classe de transformació de dades **WIFIS.DT.XML2HL7** transforma un missatge *WiFIS* en un missatge **ENSLIB.HL7.Message** versió 2.5 i del tipus de missatge corresponent.
* \* Per no perdre informació, es copia la informació dels camps *Servicio* i *Tipo* (que no estan en *DatosXML*), en el segment MSH del missatge destino.