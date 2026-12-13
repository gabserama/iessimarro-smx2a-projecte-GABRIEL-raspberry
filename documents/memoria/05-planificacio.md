# 5. Planificació i organització

## 5.1 Distribució de tasques i responsabilitats

El projecte se organitza en nou tasques tècniques, distribuïdes entre tres rols professionals simulats. Cada tasca disposa d'una fitxa d'activitat i d'una incidència en GitHub que permet fer el seguiment del treball.

**Taula 5. Distribució de les tasques del projecte.**

| Tasca | Rol | Fitxa | Issue | Setmana | Hores |
|---|---|---|---|---|---|
| Estudi de requisits i pressupost | A | A4 | #2 | S1 | 5 |
| Muntatge de la Raspberry Pi | A | A1 | #3 | S1 | 4 |
| Instal·lació del sistema operatiu | B | A2 | #4 | S2 | 5 |
| Preparació del disc extern | A | A6 | #6 | S2 | 3 |
| Configuració de la xarxa | B | A5 | #5 | S3 | 3 |
| Servei d'arxius compartits | C | A3 | #7 | S4 | 6 |
| Seguretat bàsica | C | A8 | #9 | S4 | 3 |
| Còpies de seguretat automàtiques | C | A7 | #8 | S4 | 3 |
| Proves finals i documentació | B | A9 | #10 | S5 | 4 |
| Total | | | | | 36 |

El treball es distribueix de manera equilibrada, amb 12 hores previstes per a cadascun dels tres rols.

## 5.2 Cronograma del projecte

La implantació tècnica està prevista entre el 11 de gener i el 12 de febrer de 2027, amb una durada de cinc setmanes.

**Taula 6. Diagrama de Gantt previst.**

| Tasca | S1 | S2 | S3 | S4 | S5 |
|---|---|---|---|---|---|
| A4 - Estudi de requisits | ■ | | | | |
| A1 - Muntatge | ■ | | | | |
| A2 - Sistema operatiu | | ■ | | | |
| A6 - Disc extern | | ■ | | | |
| A5 - Xarxa | | | ■ | | |
| A3 - Arxius compartits | | | | ■ | |
| A8 - Seguretat | | | | ■ | |
| A7 - Còpies de seguretat | | | | ■ | |
| A9 - Proves finals | | | | | ■ |

- S1: 11-15 de gener.
- S2: 18-22 de gener.
- S3: 25-29 de gener.
- S4: 1-5 de febrer.
- S5: 8-12 de febrer.

El camí crític està format per les tasques A1, A2, A5, A3 i A9. Un retard en alguna d'aquestes tasques podria afectar la data de finalització del projecte.

Com que la implantació encara no se ha realitzat, no es disposa de un cronograma real ni de desviacions d'execució registrades.

## 5.3 Metodologia i organització del treball

El projecte es realitza individualment mitjançant la simulació de tres rols professionals:

- Rol A: maquinari, muntatge i preparació dels dispositius.
- Rol B: sistemes, configuració de la xarxa i proves.
- Rol C: serveis, còpies de seguretat i seguretat informàtica.

Cada rol té unes responsabilitats concretes i participa en la revisió del treball dels altres rols.

La metodologia es basa en la divisió del projecte en fases i tasques, la documentació del treball i el seguiment mitjançant un tauler Kanban.

Les incidències passen pels estats Per fer, En progrés, En revisió i Fet, segons l'estat del treball.

## 5.4 Eines de gestió i seguiment

Se utilitza GitHub com a ferramenta principal per a gestionar el projecte, controlar les versions dels documents i organitzar les tasques.

- Repositori: https://github.com/gabserama/iessimarro-smx2a-projecte-GABRIEL-raspberry
- Tauler Kanban: https://github.com/users/gabserama/projects/2

Les issues permeten assignar responsabilitats i relacionar les tasques amb les fitxes d'activitat. Les fites agrupen les tasques segons les fases del projecte i les etiquetes Git identifiquen els lliuraments.

La documentació se organitza en les carpetes seguents:

- documents/: documentació general.
- documents/fitxes/: fitxes d'activitat.
- documents/planols/: plànols i esquemes.
- documents/memoria/: memòria tècnica.
- evidencies/: evidències del projecte.
- proves/: documentació de les proves.

![Tauler Kanban del projecte](figures/kanban.png)

*Figura 1. Tauler Kanban del projecte.*

## 5.5 Planificació de la memòria

La redacció de la memòria correspon a la fita M3 i es divideix en dos lliuraments.

| Lliurament | Issues | Contingut | Data límit |
|---|---|---|---|
| LL1 | #23 i #24 | Apartats 1 a 7 | 29/01/2027 |
| LL2 | #25 i #26 | Apartats 8 a 13, resum, annexos i document final | 19/02/2027 |

Les revisions creuades permetran detectar errors i millorar la qualitat de la documentació abans de cada lliurament.
