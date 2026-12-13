# 3. Anàlisi de la situació inicial i requeriments

## 3.1 Estat de partida

L'associació té ordinadors portatils personals que utilitzen els membres de la junta i els voluntaris. També disposa d'un router que els ha proporcionat la companyia d'Internet.

Actualment, els documents estan repartits entre diferents ordinadors, correus electronics i memories USB. No hi ha un sistema central on es puga compartir tota la informació de forma ordenada.

Esta situació provoca els següents problemes:

- Risc de perdre informació per avaries o per borrar arxius sense voler.
- No hi ha copies de seguretat automatiques.
- Falta de control sobre qui pot accedir als documents.
- Arxius duplicats i dificultat per a saber quina es l'ultima versió.
- Dependencia dels ordinadors personals dels membres de l'associació.

Per a la instal·lació s'aprofitarà la xarxa local que ja tenen i es posarà una Raspberry Pi com a servidor central, connectada al router amb un cable Ethernet.

Abans de muntar el servidor, caldrà saber quants usuaris hi ha, la quantitat de dades, l'espai disponible i les caracteristiques de la xarxa.

## 3.2 Requeriments funcionals i tecnics

A partir del Document de Repte i dels objectius de l'apartat 2, s'han definit els requeriments que ha de complir el servidor.

Cada requeriment està relacionat amb un objectiu i es comprovarà amb les proves de l'apartat 9.

**Taula 3. Requeriments del projecte.**

| Codi | Tipus | Requeriment | Objectiu |
|---|---|---|---|
| RQ-01 | Tecnic | Tindre una Raspberry Pi amb una alimentació i refrigeració adequades. | OE-01 |
| RQ-02 | Tecnic | Tindre un disc extern USB que es munte automaticament. | OE-01 |
| RQ-03 | Tecnic | Instal·lar Raspberry Pi OS i mantindre el sistema actualitzat. | OE-02 |
| RQ-04 | Tecnic | Configurar una IP fixa i poder controlar el servidor a distancia per SSH. | OE-02 |
| RQ-05 | Funcional | Compartir arxius en la xarxa local amb Samba. | OE-03 |
| RQ-06 | Funcional | Configurar els permisos d'acces segons els usuaris i grups de l'associació. | OE-03 |
| RQ-07 | Funcional | Fer copies de seguretat automatiques cada dia amb rsync i cron. | OE-04 |
| RQ-08 | Funcional | Poder recuperar arxius de les copies de seguretat. | OE-04 |
| RQ-09 | Tecnic | Configurar el tallafocs UFW per a permetre només les connexions necessaries. | OE-05 |
| RQ-10 | Tecnic | Protegir l'acces SSH amb claus i limitar els permisos dels usuaris. | OE-05 |

Els requeriments funcionals expliquen els serveis que necessita l'associació i els tecnics indiquen el que fa falta per a que el servidor funcione bé i siga segur.

## 3.3 Restriccions

El projecte té les següents limitacions:

- Pressupost: l'associació no té molts diners, per això s'utilitzaran components economics i programari lliure.
- Temps: el muntatge i la configuració estan previstos en cinc setmanes, de l'11 de gener al 12 de febrer de 2027.
- Espai: el local de l'associació té poc d'espai per a posar el servidor.
- Equipament: s'utilitzarà una Raspberry Pi i un disc extern USB.
- Xarxa: s'aprofitarà el router i la xarxa local que ja tenen.
- Organització: el projecte es fa individualment, simulant tres rols diferents.

Estes limitacions s'han de tindre en compte a l'hora de triar els components, els programes i el disseny del servidor.

## 3.4 Abast de l'analisi

L'analisi es basa en la documentació que s'ha fet en les fases anteriors del projecte. Com el projecte correspon a l'etiqueta p4-fase4, encara no s'ha comprovat fisicament la instal·lació.

Les dimensions del local, la quantitat real de dades i les caracteristiques de la xarxa es comprovaran abans de muntar el servidor.

El plànol de la situació inicial està pendent
de elaboració i se incorporarà al apartat de disseny
de la solució.
