# 9. Proves i validacio

## 9.1. Pla de proves

Per a comprovar que el servidor funciona correctament es faran diferents proves relacionades amb els requeriments del apartat 3.

| Prova | Requeriment | Procediment | Resultat esperat | Resultat obtingut |
|---|---|---|---|---|
| P-01 | RQ-01 | Encendre la Raspberry Pi | Arranca correctament | Pendent d’execució |
| P-02 | RQ-02 | Reiniciar i comprovar el disc | El disc es munta automaticament | Pendent d’execució |
| P-03 | RQ-03 | Comprovar les actualitzacions | Sistema actualitzat | Pendent d’execució |
| P-04 | RQ-04 | Connectar per SSH desde un ordinador | Connexio correcta | Pendent d’execució |
| P-05 | RQ-05 | Accedir a Samba desde un ordinador | Es pot accedir a les carpetes | Pendent d’execució |
| P-06 | RQ-06 | Provar el acces amb dos usuaris | Permisos correctes i acces bloquejat als usuaris no autoritzats | Pendent d’execució |
| P-07 | RQ-07 | Comprovar que cron i rsync funcionen | Copia diaria correcta | Pendent d’execució |
| P-08 | RQ-08 | Recuperar un arxiu de prova | Arxiu recuperat correctament | Pendent d’execució |
| P-09 | RQ-09 | Comprovar les regles de UFW | Nomes es permeten les connexions autoritzades | Pendent d’execució |
| P-10 | RQ-10 | Comprovar les claus SSH i els permisos | Acces segur i permisos limitats | Pendent d’execució |

*Taula. Pla de proves i validacio dels requeriments.*

## 9.2. Criteris de acceptacio

Una prova es donara per correcta quan el resultat siga el que esperavem.

Si alguna prova falla, es creara una incidencia en GitHub, es solucionara el problema i es tornara a fer la prova.

## 9.3. Resultats i evidencies

Com el projecte encara esta en la fase p4-fase4, totes les proves estan pendents de fer.

Quan es facen les proves, es guardaran les captures en la carpeta evidencies/ i els resultats en la carpeta proves/ del repositori.

De moment no podem confirmar que es compleixen tots els requeriments fins que es munte el servidor i es comprove que tot funciona be.
