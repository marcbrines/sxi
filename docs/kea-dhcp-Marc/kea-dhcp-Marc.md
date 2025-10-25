INSTALACIÓ – CONFIGURACIÓ KEA

Abans de començar, instal·lem el kea al nostre servidor ( el que està connectat al mikrotik que abans hem configurat dhco ).

![](Aspose.Words.b36ae986-479a-48aa-9174-642cabfc3a71.001.png)

Una vegada instal·lat anem a entrar a la carpeta que ens genera només instal·lem. ( cd /etc/kea). Ara que estem dins anem a moure el fitxer bak a un que fem nosaltres per a configurar (mv kea- dhcp4.conf kea-dhcp4.conf.bak. )

![](Aspose.Words.b36ae986-479a-48aa-9174-642cabfc3a71.002.png)Aquest fitxer creat conte dos subnet amb una adreça, que també hem de configurar al netplan nostre en la targeta de xarxa corresponent on també en la segon subnet hem fet una recerva ( canviant IP ) i ficant la mac de la màquina que està en la xarxa que anem a reservar. Per tant hem de fer:

- Configurar ens5 al netplan: Ficar ip fixa 172.16.21.254
- Configurar ens4 al netplan: Ficar ip fixa 10.1.1.254
- Crear el fitxer de configuració ( a mà ) de l’anterior imatge.
- Reserva de IP a través de MAC.

I en aquest pasos tindriem cobertes les dues xarxes que ens demana.

Ara reiniciem el servici i comprovem l’estat del servei per veure si ens funcionarà.

En cas de no funcionar : tail -n 20 /var/log/syslog → Buscar el problema que hi ha al fitxer de configuració i resoldrel.

![](Aspose.Words.b36ae986-479a-48aa-9174-642cabfc3a71.003.jpeg)

Finalment ja anem a les màquines recibidores i comprovem el que hem fet estiga tot correcte.

![](Aspose.Words.b36ae986-479a-48aa-9174-642cabfc3a71.004.png)

![](Aspose.Words.b36ae986-479a-48aa-9174-642cabfc3a71.005.png)

En el PC de GNS3 hem de ficar → dhcp a la consola per a que ho recibixca.

![](Aspose.Words.b36ae986-479a-48aa-9174-642cabfc3a71.006.png)

Escenari:

![](Aspose.Words.b36ae986-479a-48aa-9174-642cabfc3a71.007.png)
