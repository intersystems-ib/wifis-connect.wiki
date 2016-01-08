WiFIS has been developed based on specific web services and methods that send and receive HL7 version 2.5 in XML format.
The workflows currently defined are: *Cites*, *eConsultes*, *Laboratori*, *Derivacions* and *ConsultaDades*.
### Sending Messages (HIS -> WiFIS)
* HIS transmits the information to an Ensemble Business Service with a mechanism that could be ad-hoc (files, SQL, TCP, etc.).
* Data is transformed in Ensemble to a HL7 message (*EnsLib.HL7.Message*) and sent to the Shipping layer of *WiFIS Easy Connect*.
* The transformation of information from the HIS to HL7 message to fulfill the WiFIS definition is the responsibility of the center (or the software developer) and can be implemented as part of the production.
* The Shipping layer of *WiFIS Easy Connect* includes:
    * A **Data Transformation** to convert an HL7 message (*EnsLib.HL7.Message*) corresponding to the message WiFIS (HL7 XML v.2.5).
    * A **Business Process** that determines which operation is necessary to send the message. 
    * The **Business Operation** implementing communication with WiFIS.

![](https://www.intersystems.com/assets/sites/10/WiFIS_Arch_Salida.png)

### Receiving messages (WiFIS -> HIS)
* The reception layer of *WiFIS Easy Connect* includes:
    * A Business Service (with own URL) for each of the interface workflows that will receive messages from WiFIS.
    * A data transformation that converts WiFIS (HL7XMLv.2.5) messages into HL7 messages (ER7).
* The transformation of HL7 message to suit the HIS is responsibility of the center (or the software developer) and can be implemented as part of the production.
* The information returned by will be delivered to the WiFIS layer to generate there ACK response message.

![](https://www.intersystems.com/assets/sites/10/WiFIS_Arch_Entrada.png)

***

WiFIS s'ha desenvolupat sobre la base d'una sèrie de serveis web i mètodes que envien i reben HL7 versió
2.5 en format XML.
Els circuits WiFIS definits actualment són: *Cites*, *eConsultes*, *Laboratori*, *Derivacions* i *ConsultaDades*.
### Enviament de missatges (HIS -> WiFIS)
* El HIS transmet la informació a un Business Service de Ensemble amb un mecanisme que pot ser ad-hoc (fitxers, SQL, TCP, etc.)
* En Ensemble les dades es transformen a un missatge HL7 (*ENSLIB.HL7.Message*) i s'envien a la capa de enviament WiFIS Easy Connect.
* La transformació de l'informació provinent del HIS a un missatge HL7 segons la definició WiFIS és responsabilitat del centre (o del desenvolupador del programari) i pot implementar-se com a part de la producció.
* La capa de enviament WiFIS Easy Connect inclou:
    * Una **Transformació de Dades** per convertir un missatge HL7 (*ENSLIB.HL7.Message*) al missatge WiFIS corresponent (HL7 XML v.2.5).
    * Un **Business Process** que determina a quina operació cal enviar el missatge.
    * Els **Business Operation** que implementen la comunicació amb WiFIS.

![](https://www.intersystems.com/assets/sites/10/WiFIS_Arch_Salida.png)

### Recepció de missatges (WiFIS -> HIS)
* La capa de recepció *WiFIS Easy Connect* inclou:
    * Un **Business Service** (amb URL pròpia) para cadascun dels circuits que serà la interfície que rebi els missatges des de WiFIS.
    * Una **Transformació de dades** que converteix els missatges WiFIS (HL7 XML v.2.5) en missatges HL7 (ER7).
* La transformació del missatge *HL7 per adaptar-ho al HIS és responsabilitat del centre (o del desenvolupador del programari) i pot implementar-se com a part de la producció.
* El que retorni el HIS es lliurará a la capa WiFIS per generar allí el missatge ACK de resposta.

![](https://www.intersystems.com/assets/sites/10/WiFIS_Arch_Entrada.png)