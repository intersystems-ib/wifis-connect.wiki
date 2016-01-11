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