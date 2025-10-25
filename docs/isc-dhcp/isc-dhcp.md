DHCP ISC

Marc Brines Bañuls 2 ASIX SXI

Primer que res, vaig a ensenyar el mapa de com ha quedat al final de l’activitat, conctant que has de tindre una màquina server, una desktop i un firefox per a durla a terme.

![](Aspose.Words.5973740d-fa99-4fd6-bd9b-8ca14261b33d.001.png)

*Fig 1: Mapa complet.*

El server ha de tindre dues targetes de red, la interna que serà una 172.16.1.x/24 i la de l’adaptador nat.

![](Aspose.Words.5973740d-fa99-4fd6-bd9b-8ca14261b33d.002.png)

*Fig 2: IPs al servidor.*

Una vegada ficades les IP en les correctes targetes de xarxa, anem a desgcarregar al server el “dhcp server”, per tal de que hi puga donar IP als altres dispositius connectats al switch.

![](Aspose.Words.5973740d-fa99-4fd6-bd9b-8ca14261b33d.003.png)

*Fig 3: Instal·lació del server.*

Ara configurarem el fitxer per tal de que asigne IP en les característiques que hi vegem en la imatge següent. ( Les configuracions es fan al fitxer /etc/dhcp/dhcpd.conf )

![](Aspose.Words.5973740d-fa99-4fd6-bd9b-8ca14261b33d.004.png)

*Fig 4: Afegir línies al document.*

Ara anem a comprovar que funciona correctament, mirant si el client te una IP correctament assignada.

![](Aspose.Words.5973740d-fa99-4fd6-bd9b-8ca14261b33d.005.png)

*Fig 5: Comprovació al client.*

Ara, tornarem a editar per tal de, quan afegim el firefox reservarli la mac i donar-li una IP. Aquesta configuració la farem al mateix fitxer de configuració que abans.

![](Aspose.Words.5973740d-fa99-4fd6-bd9b-8ca14261b33d.006.png)

*Fig 6: Configuració del firefox.*

Reiniciem el servici, vegem si està en correcte funcionament, sino, no podem tirar endavant.

![](Aspose.Words.5973740d-fa99-4fd6-bd9b-8ca14261b33d.007.png)

*Fig 7: Comprovació del servici.*

Finalment anem a veure si està fent-ho correctament, i en el “Desktop” capturarem els paquets a traves del wireshark.

![](Aspose.Words.5973740d-fa99-4fd6-bd9b-8ca14261b33d.008.png)

*Fig 8: Comprovació del firefox.*

Per a fer una reserva per a altres equips, anem a configurar altra targeta de xarxa amb la IP corresponent.

![](Aspose.Words.5973740d-fa99-4fd6-bd9b-8ca14261b33d.009.png)

*Fig 9: Adreça nova per a altra subnet.*

![](Aspose.Words.5973740d-fa99-4fd6-bd9b-8ca14261b33d.010.png)

*Fig 10: Afegim altra subnet al fitxer /etc/dhcp/dhcpd.conf*

Marc Brines Bañuls 5 ASIX SXI

5

![](Aspose.Words.5973740d-fa99-4fd6-bd9b-8ca14261b33d.011.png)

*Fig 11: Reiniciem el servici.*

![](Aspose.Words.5973740d-fa99-4fd6-bd9b-8ca14261b33d.012.png)

*Fig 12: Comprovació.*
Marc Brines Bañuls 2 ASIX SXI

6
