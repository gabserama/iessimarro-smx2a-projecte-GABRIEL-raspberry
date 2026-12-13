# 6. Disseny de la solucio

## 6.1. Comparacio de les alternatives

Abans de triar els components i els programes del servidor, hem comparat diferents opcions tenint en compte el preu, les prestacions, el manteniment i les possibilitats de millorar el servidor en un futur.

### Decisio 1. Maquinari del servidor

| Criteri | Raspberry Pi 5 4 GB | Raspberry Pi 5 8 GB |
|---|---|---|
| Preu amb IVA | 109,37 € | 160,34 € |
| Memoria RAM | 4 GB | 8 GB |
| Prestacions | Suficients per als serveis previstos | Major capacitat |
| Manteniment | Senzill | Senzill |
| Escalabilitat | Limitada per la RAM | Mes capacitat per a nous serveis |

 Hem triat la Raspberry Pi 5 de 4 GB perquè es mes barata i té suficient potencia per als serveis que necessitem.

### Decisio 2. Sistema operatiu

| Criteri | Raspberry Pi OS Lite | Ubuntu Server |
|---|---|---|
| Cost de la llicencia | Gratis | Gratis |
| Compatibilitat | Fet per a Raspberry Pi | Compatible amb Raspberry Pi 5 |
| Interficie | Terminal | Terminal |
| Manteniment | Documentacio del fabricant | Molta documentacio disponible |
| Escalabilitat | Permet instalar nous serveis | Permet instalar nous serveis |

Hem triat Raspberry Pi OS Lite perquè esta fet per a la Raspberry Pi i no necessitem una interficie grafica per a utilitzar els serveis del projecte.

## 6.2. Justificacio de la solucio escollida

La solucio consisteix en utilitzar una Raspberry Pi com a servidor i connectar-la al router de la associacio amb un cable Ethernet.

El servidor permetra compartir documents amb Samba, controlar el sistema a distancia amb SSH i fer copies de seguretat automatiques amb rsync i cron.

Tambe es configurara el tallafocs UFW per a permetre nomes les connexions necessaries.

Amb esta solucio podrem tindre tots els documents en un mateix lloc sense haver de comprar un servidor gran i car.

## 6.3. Planol de distribucio

El servidor es posara en un lloc amb bona ventilacio i prop del router per a facilitar la connexio de xarxa i de corrent.

El planol mostra com podria estar distribuit el local. Les mesures i la posicio dels mobles son aproximades, ja que encara no tenim les mesures reals.

![Plànol de distribució](../planols/planol-distribucio.png)

*Figura 2. Planol de distribucio proposada del local.*

[Fitxer editable del plànol](../planols/planol-distribucio.drawio)

## 6.4. Esquema logic de la xarxa

La xarxa local permetra que els ordinadors de la associacio es puguen comunicar amb el servidor Raspberry Pi.

| Dispositiu | Adreça IP prevista |
|---|---|
| Router | 192.168.50.1 |
| Raspberry Pi | 192.168.50.10 |
| Ordinador 1 | 192.168.50.20 |
| Ordinador 2 | 192.168.50.21 |
| Mascara de subxarxa | 255.255.255.0 |
| Porta de enllaç | 192.168.50.1 |

El servidor tindra una IP fixa per a poder accedir als arxius compartits i controlar-lo a distancia mes facilment.

![Esquema lògic de la xarxa](../planols/esquema-xarxa.png)

*Figura 3. Esquema logic de la xarxa proposada.*

[Fitxer editable de l'esquema](../planols/esquema-xarxa.drawio)

## 6.5. Especificacions tecniques

### Maquinari

| Component | Especificacio |
|---|---|
| Servidor | Raspberry Pi 5 |
| Memoria RAM | 4 GB |
| Alimentacio | Font oficial USB-C de 27 W |
| Refrigeracio | Carcassa oficial amb ventilador |
| Emmagatzematge del sistema | microSD SanDisk Extreme GO de 64 GB A2 |
| Disc de copies | WD Elements 1 TB USB 3.0 |
| Cable de xarxa | Cat6 U/UTP de 2 metres |

### Programari

| Programari | Funcio |
|---|---|
| Raspberry Pi OS Lite | Sistema operatiu |
| Samba | Compartir arxius |
| OpenSSH | Controlar el servidor a distancia |
| UFW | Tallafocs |
| rsync | Copies de seguretat |
| cron | Automatitzar tasques |

El disc extern es formatara en ext4 i es muntara automaticament en `/mnt/copies` utilitzant el fitxer `/etc/fstab`.

Quan es munte el servidor es comprovara que tots els components i serveis compleixen els requeriments del apartat 3.

Com el projecte encara esta en la fase p4-fase4, totes estes configuracions formen part del disseny i encara no se han fet les proves per a comprovar que tot funciona correctament.
