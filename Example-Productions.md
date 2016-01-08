#### WiFIS.V201.Test.Prod
* *WiFIS Easy Connect* inclou una producció d'exemple per poder provar els diferents components. De forma resumida la producció fa el següent:
    * Recull un fitxer HL7, ho transforma i ho envia a un webservice WiFIS. 
    * La pròpia producció també fa de webservice WiFIS de manera que recull el missatge ho transforma de tornada i ho escriu un fitxer com ER7 i com XML.

##### Esquema
* Esquema Producció Exemple per a enviament de missatges

  ![](https://www.intersystems.com/assets/sites/10/WiFIS_Ejemplo_Salida.png)

* Esquema Producció Exemple per a recepció de missatges

  ![](https://www.intersystems.com/assets/sites/10/WiFIS_Ejemplo_Entrada.png)

##### Components
###### Leer HL7 ER7 Fitxer
* Llegeix fitxers HL7 en format ER7 d'un directori i els envia a *WiFIS Crear Msg*.

###### Leer HL7 XML Fitxer
* Llegeix fitxers HL7 en format XML d'un directori i els envia a *WiFIS Crear Msg*.

###### WiFIS Crear Msg
* Rep un missatge HL7, ho converteix a XML i construeix un *WiFIS GenericReq*.
* Envia el *WiFIS GenericReq* a *WiFIS Router*.

###### WiFIS Router
* Rep un missatge *WiFIS GenericReq* i el reenvía on correspongui:
    * Si el paràmetre *TargetConfigName* està definit, envia tots els missatges al component que s'hagi configurat.
    * En un altre cas, en funció del contingut del missatge ho enviarà al *WiFIS X BO* que correspongui.
        * Si en la taula *Centros* s'ha definit una URL específica per a un centre i el missatge està dirigit a aquest centre s'utilitzarà la URL definida en la taula *Centros*.
