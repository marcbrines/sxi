MIKROTIK DHCP

Primer que tot, fiquem IP fixa, anem a ficar la 254 perque aquest es el router

![](Aspose.Words.8ccfa5d5-18f1-4253-a40d-2d87694074a7.001.png)

En l’apartat de IP → DHCP SERVER

![](Aspose.Words.8ccfa5d5-18f1-4253-a40d-2d87694074a7.002.png)

El pool es crearà automàticament al crear el dhcp, però así està la pàgina per a revisar-lo.

![](Aspose.Words.8ccfa5d5-18f1-4253-a40d-2d87694074a7.003.png)

Entrem també per a comprovar les rutes: IP → ROUTES, i vegem el que ens ha establit.

![](Aspose.Words.8ccfa5d5-18f1-4253-a40d-2d87694074a7.004.png)

Finalment a l’apartat firewall (nat) introduim l’acció masquerade per a que ens done internet.

![](Aspose.Words.8ccfa5d5-18f1-4253-a40d-2d87694074a7.005.png)

Comprovació de que dona IP i ping a cisco.

![](Aspose.Words.8ccfa5d5-18f1-4253-a40d-2d87694074a7.006.png)

![](Aspose.Words.8ccfa5d5-18f1-4253-a40d-2d87694074a7.007.png)
