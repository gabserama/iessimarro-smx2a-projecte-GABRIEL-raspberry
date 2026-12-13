# 2. Objectius

## 2.1 Objectiu general

Dissenyar i muntar un servidor domestic de baix cost amb una Raspberry Pi que permeta a una associació de barri compartir arxius de forma segura, tindre tota la informació en un mateix lloc i fer copies de seguretat automatiques.

La solució ha de ser economica, facil de mantindre i adaptar-se als recursos que té l'associació.

## 2.2 Objectius específics i indicadors

Per a aconseguir l'objectiu general, s'han marcat cinc objectius més concrets relacionats amb el muntatge dels equips, la configuració del sistema, els serveis de xarxa i la seguretat.

En la següent taula es mostren els objectius i com es comprovarà que es compleixen.

**Taula 2. Objectius específics i indicadors de compliment.**

| Codi | Objectiu específic | Indicador de compliment |
|---|---|---|
| OE-01 | Muntar i preparar la Raspberry Pi i el disc extern. | La Raspberry Pi arranca bé, detecta el disc extern i el munta automaticament. |
| OE-02 | Instal·lar Raspberry Pi OS i configurar la xarxa. | El sistema està actualitzat, té una IP fixa i es pot accedir a distancia per SSH. |
| OE-03 | Configurar els arxius compartits amb Samba. | Dos usuaris de prova poden accedir als arxius segons els seus permisos i es bloqueja l'acces a qui no té permis. |
| OE-04 | Fer copies de seguretat automatiques i comprovar que es poden recuperar. | Es fa almenys una copia de seguretat al dia i es pot recuperar un arxiu de prova sense problemes. |
| OE-05 | Aplicar mesures basiques de seguretat informatica. | El tallafocs UFW està activat, els usuaris tenen permisos limitats i s'accedix per SSH amb una clau. |

Estos indicadors serviran per a comprovar que tot funciona correctament quan es munte el servidor.

Com el projecte encara està en la fase de planificació, estos objectius estan pendents de complir-se i es comprovaran amb les proves de l'apartat 9.
