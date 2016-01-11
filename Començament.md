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