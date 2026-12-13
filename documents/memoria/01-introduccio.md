# 1. Introduccio i context

## 1.1 Situació inicial i necessitat detectada

Una associació xicoteta del barri que fa activitats socials i culturals necessita millorar la manera de gestionar els seus documents. Actualment, els membres de la junta i els voluntaris utilitzen els seus ordinadors personals i comparteixen els arxius per correu electronic i USB.

L'associació no té un servidor central, ni copies de seguretat ni un control de qui pot accedir als documents. Això pot provocar que es perda informació, que hi haja arxius duplicats i problemes amb les dades personals dels socis.

Com l'associació no té molt de pressupost, es proposa utilitzar una Raspberry Pi per a tindre un servidor economic i que consumisca poca energia.

## 1.2 Repte plantejat

El repte consisteix en dissenyar i muntar un servidor amb una Raspberry Pi que permeta a l'associació compartir arxius de forma segura, fer copies de seguretat automatiques i protegir les seues dades sense gastar molts diners.

S'utilitzarà Raspberry Pi OS com a sistema operatiu, Samba per a compartir arxius, SSH per a controlar el servidor a distancia, UFW com a tallafocs i rsync i cron per a fer les copies de seguretat automatiques.

El projecte es fa individualment, simulant tres rols professionals: maquinari, sistemes i xarxa, i serveis i seguretat.

## 1.3 Mòduls professionals implicats

En este projecte es treballen coneixements de diferents moduls del cicle de Sistemes Microinformatics i Xarxes.

**Taula 1. Mòduls professionals i resultats d'aprenentatge implicats.**

| Mòdul | Resultat d'aprenentatge | Apartats relacionats |
|---|---|---|
| MP01 · Muntatge i manteniment d'equips | RA1: Munta equips microinformàtics i en verifica el funcionament. | 6, 8 |
| MP03 · Sistemes operatius | RA1: Instal·la i configura sistemes operatius i les seues xarxes bàsiques. | 6, 8, 9 |
| MP05 · Serveis en xarxa | RA1: Instal·la i configura serveis en xarxa i aplica mesures de seguretat. | 6, 8, 9, 11 |

Estos moduls permeten relacionar el muntatge dels equips amb la configuració del sistema operatiu, els serveis de xarxa i la seguretat de les dades.

## 1.4 Organització i abast de la memòria

La memoria està dividida en tretze apartats. Després de la introducció s'expliquen els objectius, els requisits i la normativa. Després es mostra la planificació, el disseny del servidor i el pressupost.

En els següents apartats s'explica com es muntarà el servidor, les proves que es faran, els possibles problemes tecnics i les mesures de seguretat. Per a acabar, estan les conclusions, les possibles millores, la bibliografia i els annexos.

El projecte correspon a l'etiqueta p4-fase4 del repositori de GitHub. En esta fase es treballa la planificació i el disseny del servidor. Els apartats de muntatge, proves i incidencies expliquen el que es farà més avant, ja que encara no s'ha muntat el servidor ni s'han obtingut resultats.
