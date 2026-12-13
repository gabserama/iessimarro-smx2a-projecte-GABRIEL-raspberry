# 8. Procediment de implantacio previst

## 8.1. Introduccio

El projecte esta en la fase p4-fase4, per tant, encara no se ha fet la instalacio. En este apartat expliquem els passos que seguirem per a muntar i configurar el servidor.

## 8.2. Muntatge del servidor

El Rol A muntara la Raspberry Pi 5 amb la carcassa, el ventilador i la font de alimentacio. Tambe connectara el disc extern i el cable de xarxa.

## 8.3. Instalacio del sistema operatiu

El Rol B instalara Raspberry Pi OS Lite, actualitzara el sistema i configurara el acces remot amb SSH.

## 8.4. Configuracio de la xarxa

Es configurara una IP fixa 192.168.50.10 amb mascara 255.255.255.0 i porta de enllaç 192.168.50.1.

Tambe es comprovara que el servidor i els ordinadors es poden comunicar entre ells.

## 8.5. Configuracio del disc extern

Es formatara el disc extern en ext4 i es configurara per a que es munte automaticament en /mnt/copies utilitzant el fitxer fstab.

## 8.6. Instalacio dels serveis

El Rol C instalara Samba i creara les carpetes compartides de la associacio. Tambe configurara els usuaris, els grups i els permisos per a accedir als arxius.

## 8.7. Copies de seguretat

Es fara un script amb rsync per a copiar les dades de /srv/associacio al disc extern.

Les copies es programaran amb cron tots els dies a les 02:00 i es guardaran durant 14 dies. Tambe es fara una prova per a comprovar que es poden recuperar els arxius.

## 8.8. Seguretat

Es configurara el tallafocs UFW, es limitaran els permisos dels usuaris i es protegira el acces per SSH utilitzant claus.

## 8.9. Evidencies previstes

Quan es munte el servidor es guardaran captures del muntatge, la configuracio de la xarxa, els serveis, les copies de seguretat i les proves.

Totes les captures es pujaran a la carpeta evidencies/ del repositori.

De moment encara no se ha fet cap de estes tasques, ja que el projecte continua en fase de planificacio.
