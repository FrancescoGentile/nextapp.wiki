# Sprint Goal 
Gli obiettivi di questo secondo sprint sono stati: 
1. implementare le user story relative alla creazione e gestione dei club;
2. implementare le user story relative agli eventi di un club;
3. implementare le user story relative alle news di un club;
4. implementare le user story per la gestione delle email;
5. implementare le user story per la ricezione di notifiche;

In altri termini, facendo riferimento all'architettura descritta nella Wiki-Home, ci siamo dati come obiettivo la realizzazione dei moduli ```channel``` e del nuovo modulo ```messenger``` (e relative funzionalità nel frontend).


***

# Sprint 
Lo sprint planning è stato effettuato il primo giorno dello sprint in modo da delineare quali user story implementare sulla base della loro priorità e quali fosse necessario aggiungere rispetto a quelle già presenti nel backlog. 

Durante questo secondo sprint, abbiamo migliorato su alcuni aspetti rispetto al primo. In particolare abbiamo fin da subito definito una figura di Scrum Master cosìcché ci fosse qualcuno ufficialmente responsabile di organizzare i daily meeting e di controllare che tutta la documentazione fosse aggiornata in modo regolare. Nonostante ciò buona parte delle comunicazioni sono comunque avvenute tramite canali di messaggistica come Telegram specialmente per le comunicazioni uno a uno a causa di orari spesso incompatibili.

Rimane invariata rispetto al primo sprint l'importanza di strumenti come lo sprint backlog e la project board per tenere traccia del lavoro svolto dagli altri membri del gruppo.

La scelta fatta durante il primo sprint di focalizzarci ognuno su una parte del progetto, seppur dovuta ad una mancanza di tempo, si è rivelata un'ottima scelta per questo secondo sprint. All'inizio dello sprint abbiamo infatti svolto un meeting in cui ognuno ha presentato nel dettaglio la parte del progetto di cui si è occupato principalmente durante il primo sprint così da condividere le proprie conoscenze. In questo modo siamo riusciti a spartirci i vari task in modo più diversificato così da ampliare le nostre conoscenze sapendo che in caso di difficoltà un altro membro del gruppo sarebbe stato in grado di affiancarci in quanto più familiare di noi con quella parte dell'architettura.


## Sprint planning 

* **Sprint Backlog**: https://docs.google.com/spreadsheets/d/1XMlw7JZYBsl0sBiv9ZvHVVY7eNp2yl26hzW_aeeilDY/edit?usp=sharing
* **Project Board**: https://github.com/FrancescoGentile/nextapp/projects/1

## Test cases 

In questo secondo sprint ci siamo dati l'obiettivo di implementare un numero di test adeguato per verificare che le funzionalità del web server fossero implementate nel modo giusto. Data la modularità dell'applicazione, abbiamo deciso di implementare per ogni modulo test separati che possono essere trovati sotto la cartella ```tests``` di ciascuno di essi. L'architettura esagonale prevederebbe di implementare unit test per ciascuna delle sue parti (business logic, inbound adapters e outbound adapters) utilizzando dei mockup per simulare una delle parti (ad esempio, per testare un servizio della business logic si dvrebbe creare un mockup degli outbound adapters usati). Tuutavia, dal monento che le funzionalità implementate non sono poche, tale modalità di testing ci avrebbe portato via troppo tempo. Ci siamo pertanto limitati all'implementazione di integration tests, asscurandoci così che l'interazione di tutte le parti all'interno di ciascun modulo fosse corretta. Seguendo le buone pratiche di testing, abbiamo realizzato questi ultimi in modo tale che non ci fossero dipendenze tra di essi. Abbiamo quindi creato un'istanza del database solo per il testing (sempre su AuraDB) e ogni test suite inizializza tale database con i dati necessari per eseguire i test al suo interno (anche i test all'interno della stessa test suite sono indipendenti). 

Oltre ai test automatici realizzati con jest e supertest, abbiamo anche effettuato human testing. Questa tiplogia di testing è stata utile per verificare la correttezza di quelle funzionalità del web server che non siamo riusciti a testare in modo automatico o il cui testing automatizzato sarebbe stato troppo complesso (ad esempio, il testing dell'interazione tra moduli). La revisione del codice da parte degli altri membri del team è stata anche utile per suggerire soluzioni alternative e/o più efficienti per la realizzazione di quella parte di codice.

* **Descrizione test**: https://docs.google.com/spreadsheets/d/1a0zUoOo6z4vUyDxScfq5RUR5aljlF3b1Hn2mrp07xx0/edit?usp=sharing

## Sprint Demo
Le indicazioni per far partire il web server e il frontend si trovano rispettivamente nel README.md dei folder ```backend``` e ```frontend``` della root directory.

Link heroku:
* API: http://139.162.191.228:8080
* Client: https://nextapp-client.herokuapp.com

## Product backlog refinement

* **Product backlog**: https://docs.google.com/spreadsheets/d/102tYKUlZ8sIwR-bB2-5kJoyR-t58lZUs3v4KLJqFwPY/edit?usp=sharing

Le user story scelte seguono le priorità che erano state inizialmente assegnate e risultano quindi essere quelle appartenenti alle epic **Club**, **Events** e **News**.

All'interno dell'epic **Club** è stata aggiunta la user story _visualizza club gestiti_ (id: 53), in quanto un utente potrebbe essere amministratore di più club ed è quindi necessario fornirgliene una lista.

Dopo una discussione da parte di tutto il gruppo siamo giunti alla conclusione che la possibilità di inviare notifiche all'utente sarebbe potuta rivelarsi importante, soprattutto per i club. Infatti in questo modo l'utente può essere notificato di eventi nell'immediato futuro potenzialmente di suo interesse come ad esempio l'aggiunta di una news o di un evento ad un club a cui l'utente risulta iscritto. 
Sono quindi state inserite le user story _aggiungi dispositivo da notificare_ (id: 54) e _rimuovi dispositivo da notificare_ (id: 55) all'interno dell'epic **General**

Si è deciso inoltre di ampliare alcune delle funzionalità già presenti nel primo sprint. In particolare è stata aggiunta la possibilità per l'utente di avere più indirizzi email associati ad uno stesso profilo con le user story _aggiungi email_ (id: 57) _setta email come principale_ (id: 58) e _rimuovi email_ (id: 59).
Oltre a queste nuove user story è stata anche ampliata la user story _credential change__ (id: 3) aggiungendo il recupero password tramite email nel caso questa venisse dimenticata.

## Sprint retrospective
Durante questo sprint la quantità di user story scelte è stata troppo elevata per le due settimane dello sprint e ci siamo quindi ritrovati ad essere indietro rispetto ai piani originali questo anche a causa di una mancanza di ore dedicate al progetto da parte di alcuni membri. Questo è stato esacerbato anche dalla mancanza di comunicazione di persona a causa di impegni di tirocinio che ha reso più complessa e lenta la comunicazione all'interno del gruppo. Nonostante non possiamo ritenerci troppo soddisfatti del risultato finale, la quantità di competenze acquisite da parte dei membri è stata soddisfacente.

# Sezione finale
## Diagramma infrastrutturale del deploy finale
L'infrastruttura scelta è stata simile a quella affrontata a lezione. La project architecture è descritta da quanto segue:
![model](https://user-images.githubusercontent.com/75367744/172454744-e27d585f-b9f7-4918-8ec2-bf35860d2abc.png)

* **Web Front-end**: Vue - Bootstrap
* **Web Service**: Node.js
* **Persistent layer**: Neo4j
* La fase implementativa è stata portata a termine seguendo la metodologia Agile SCRUM

## CI/CD
La nostra CI/CD è assente, in quanto il deploy avviene manualmente su Linode. 
Il motivo per cui è stato scelto di impiegare Linode, è stata l'impossibilità di effettuare il deployment su Heroku. Questo in quanto Heroku applica un timeout durante il processo di deployment e la quantità di dependency era troppo grande per poter essere installata prima del timeout. 

## Stack tecnologico utilizzato
Database:
* Neo4j usato in cloud tramite AuraDB

Sviluppo API:
* Node.js
* Express
* TypeScript
* JSON Web Token

Frontend:
* Vue
* Bootsrap

## Conclusioni
A valle di questo secondo sprint, il team ritiene che la propria performance sia risultata squilibrata tra i membri, sia a causa delle competenze personali che a causa del tempo dedicato al progetto. Complessivamente, non ci riteniamo soddisfatti del risultato finale ottenuto. 

I membri che hanno presentato queste carenze, le riconoscono e si impegnano a colmarle in un prossimo futuro.
