DHCP WINDOWS SERVER

Marc Brines Bañuls 2 ASIX SXI

![](Aspose.Words.9692d240-8682-48f9-8bd5-ff9d1c917539.001.png)

*Fig 1: Escenari on anem a treballar.*

![](Aspose.Words.9692d240-8682-48f9-8bd5-ff9d1c917539.002.png)

*Fig 2: Tenim 2 targetes, una que va al nat que ja te IP i la segon que hem de fer estàtica.*

![](Aspose.Words.9692d240-8682-48f9-8bd5-ff9d1c917539.003.png)

*Fig 3: Fiquem IP a la segona targeta de xarxa.*

![](Aspose.Words.9692d240-8682-48f9-8bd5-ff9d1c917539.004.png)

*Fig 4: Agreguem durant la instalació el server dhcp.*

![](Aspose.Words.9692d240-8682-48f9-8bd5-ff9d1c917539.005.png)

*Fig 5: Instal·lem el servidor dhcp.*

Una vegada instal·lat i reiniciat anem a ferramentes → dhcp per a crear el pool.

![](Aspose.Words.9692d240-8682-48f9-8bd5-ff9d1c917539.006.png)

*Fig 6: Apartat dhcp.*

![](Aspose.Words.9692d240-8682-48f9-8bd5-ff9d1c917539.007.png)

*Fig 7: Nou ámbit de difusió per a crear el pool.*

![](Aspose.Words.9692d240-8682-48f9-8bd5-ff9d1c917539.008.png)

*Fig 8: Establim un rang de Ips.*

![](Aspose.Words.9692d240-8682-48f9-8bd5-ff9d1c917539.009.png)

*Fig 9: Pool creat.*

![](Aspose.Words.9692d240-8682-48f9-8bd5-ff9d1c917539.010.png)

*Fig 10: Así fiquem el DNS de google ( 8.8.8.8 )*

![](Aspose.Words.9692d240-8682-48f9-8bd5-ff9d1c917539.011.png)

*Fig 11: Verificació.*

![](Aspose.Words.9692d240-8682-48f9-8bd5-ff9d1c917539.012.png)

*Fig 12: Activem l’ámbit.*

![](Aspose.Words.9692d240-8682-48f9-8bd5-ff9d1c917539.013.png)

*Fig 13: Comprovació.*

![](Aspose.Words.9692d240-8682-48f9-8bd5-ff9d1c917539.014.png)

*Fig 14: IP del client.*

Una vegada ja te IP, anem a fer una reserva a un nou equip que he afegit, en el meu cas he afegit un linux desktop.

![](Aspose.Words.9692d240-8682-48f9-8bd5-ff9d1c917539.015.png)

*Fig 15: Nova reserva.*

![](Aspose.Words.9692d240-8682-48f9-8bd5-ff9d1c917539.016.png)

*Fig 16: Establim la mac de la màquina ( es sense els “:”) i la IP que volem assignar.*

![](Aspose.Words.9692d240-8682-48f9-8bd5-ff9d1c917539.017.png)

*Fig 17: Comprovem que ho ha fet.*

Finalment anem a fer l’accés remot, on afegim el servici com tots els altres que hem afegit. A la part superior agregar roles y características.

![](Aspose.Words.9692d240-8682-48f9-8bd5-ff9d1c917539.018.png)

*Fig 18: Servici d’accés remot.*

![](Aspose.Words.9692d240-8682-48f9-8bd5-ff9d1c917539.019.png)

*Fig 19: Durant l’instalació fiquem el servici de rol d’enrrutament.*

![](Aspose.Words.9692d240-8682-48f9-8bd5-ff9d1c917539.020.png)

*Fig 20: Anem a configurar el enrrutament i l’accés remot.*

![](Aspose.Words.9692d240-8682-48f9-8bd5-ff9d1c917539.021.png)

*Fig 21: Configurem.*

![](Aspose.Words.9692d240-8682-48f9-8bd5-ff9d1c917539.022.png)

*Fig 22: Triem l’opció del NAT.*

![](Aspose.Words.9692d240-8682-48f9-8bd5-ff9d1c917539.023.png)

*Fig 23: Seleccionem les dues públiques de nosaltres.*

![](Aspose.Words.9692d240-8682-48f9-8bd5-ff9d1c917539.024.png)

*Fig 24: Vegem que s’ha configurat correctament.*

![](Aspose.Words.9692d240-8682-48f9-8bd5-ff9d1c917539.025.png)

*Fig 25: Vegem que a la màquina client ja tenim accés a internet.*

Marc Brines Bañuls 13 ASIX SXI

13

![](Aspose.Words.9692d240-8682-48f9-8bd5-ff9d1c917539.026.png)

*Fig 26: Escenari final.*

**Fitxer de consesions ( leases ) on es troba en el server i en el client ?**

**→** Aquests fitxers en una xarxa DHCP, son aquells fitxers on el server i el client DHCP guarden informació sobre les adreces IP assignades. Guarden la IP, el dispositiu, durant quant de temps, etc.

Aquests els podem trobar a aquestes direccions:

**Servidor DHCP:**

- Linux: /var/lib/dhcp/dhcpd.leases
- Windows Server: C:\Windows\System32\dhcp\dhcp.mdb

**Client DHCP:**

- Linux/macOS: /var/lib/dhcp/dhclient.leases
- Windows: no fitxer pla → info amb ipconfig /all
Marc Brines Bañuls 2 ASIX SXI

14
