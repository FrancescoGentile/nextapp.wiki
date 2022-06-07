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

* **Sprint Backlog**: 
* **Project Board**: https://github.com/FrancescoGentile/nextapp/projects/1

## Test cases 

* **Descrizione test**: 

## Sprint Demo
Le indicazioni per far partire il web server e il frontend si trovano rispettivamente nel README.md dei folder ```backend``` e ```frontend``` della root directory.

Link heroku:
* API:
* Client:  

## Product backlog refinement

* **Product backlog**: 

Le user story scelte seguono le priorità che erano state inizialmente assegnate e risultano quindi essere quelle appartenenti alle epic **Club**, **Events** e **News**.

All'interno dell'epic **Club** è stata aggiunta la user story _visualizza club gestiti_ (id: 53), in quanto un utente potrebbe essere amministratore di più club ed è quindi necessario fornirgliene una lista.

Dopo una discussione da parte di tutto il gruppo siamo giunti alla conclusione che la possibilità di inviare notifiche all'utente sarebbe potuta rivelarsi importante, soprattutto per i club. Infatti in questo modo l'utente può essere notificato di eventi nell'immediato futuro potenzialmente di suo interesse come ad esempio l'aggiunta di una news o di un evento ad un club a cui l'utente risulta iscritto. 
Sono quindi state inserite le user story _aggiungi dispositivo da notificare_ (id: 54) e _rimuovi dispositivo da notificare_ (id: 55) all'interno dell'epic **General**

Si è deciso inoltre di ampliare alcune delle funzionalità già presenti nel primo sprint. In particolare è stata aggiunta la possibilità per l'utente di avere più indirizzi email associati ad uno stesso profilo con le user story _aggiungi email_ (id: 57) _setta email come principale_ (id: 58) e _rimuovi email_ (id: 59).
Oltre a queste nuove user story è stata anche ampliata la user story _credential change__ (id: 3) aggiungendo il recupero password tramite email nel caso questa venisse dimenticata.

## Sprint retrospective
Durante questo sprint siamo riusciti a lavorare in modo più costante e continuativo rispetto al primo, ma abbiamo avuto lo stesso diversi problemi. In particolare la quantità di user story scelte è stata troppo elevata per le due settimane dello sprint e ci siamo quindi ritrovati ad essere indietro rispetto ai piani originali. Abbiamo inoltre notato come la mancanza di comunicazione di persona a causa di impegni di tirocinio abbia reso più complessa e lenta la comunicazione all'interno del gruppo. Nonostante questo la maggior parte delle funzionalità è stata implementata quindi possiamo ritenerci complessivamente soddisfatti.