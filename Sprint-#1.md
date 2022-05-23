# Sprint Goal 
Gli obiettivi di questo primo sprint sono stati: 
1. implementare l'architettura di base del web service;
2. implementare l'autenticazione tramite JWT;
3. implementare le user stories relative alla gestione degli utenti da parte degli admin;
4. implementare le user stories relative alla gestione del proprio account;
5. implementare le user stories per la gestione e ricerca delle stanze;
6. implementare le user stories per la prenotazione delle aule e per la loro gestione;

In altri termini, facendo riferimento all'architettura descritta nella Wiki-Home, ci siamo dati come obiettivo la realizzazione dei moduli ```user``` e ```room``` (e relative funzionalità nel frontend). Come dichiarato nel primo punto, è stato inoltre necessario implementare alcuni moduli comuni, ossia ```common``` e ```gateway```. Realizzati tali moduli, nel prossimo sprint potremo dedicarci interamente al modulo ```club``` e ad eventuali miglioramenti delle funzionalità implementare nel corso di questo primo sprint.


***

# Sprint 
Lo sprint planning è stato effettuato il primo giorno dello sprint in modo da delineare quali user story implementare (sprint goal) sulla base della loro priorità e delle estimate che abbiamo definito discutendo tra di noi. 

Sfortunatamente, a causa di impegni di tirocinio (non a Trento) e studio oltre a orari differenti, non è stato possibile effettuare altri incrontri di persona in cui vi fossero tutti i membri del team. Per gli stessi motivi, l'organizzazione dei daily scrum meeting è risultata abbastanza irregolare, in quanto si sono svolti in orari differenti e tramite diversi canali (chat e videochiamate Telegram in primis) a seconda della disponibiltà dei vari componenti del team. Frequenti sono state invece le comunicazioni tra singoli membri del team, in quanto si sono potute svolgere anche di persona. Tali discussioni sono risultate fondamentali per poter tenere traccia del lavoro che è stato svolto dagli altri (oltre all'uso della Project Board e del Google Sheet con lo sprint backlog), per organizzarsi sul lavoro da eseguire e per confrontarsi su eventuali dubbi o problematiche riscontrate. 

A causa dei suddetti impegni, il lavoro svolto durante la prima settimana dello sprint è stato esiguo e si è limitato alla definizione dell'architetura da usare. Durante seconda settimana, invece, abbiamo potuto lavorare a pieno regime. Siccome il carico di lavoro era notevole se rapportato con il tempo rimasto, abbiamo deciso di assegnare in partenza quali task ogni membro dovesse svolgere. Ci siamo suddivisi i task in modo che ognuno eseguisse quelli in cui è più esperto così da ottimizzare il tempo rimasto e cercando di rendere il lavoro di uno il più indipendente dall'altro. Da questo punto di vista, abbiamo beneficiato della modularità dell'architettura scelta.

## Sprint planning 

* **Sprint Backlog**: https://docs.google.com/spreadsheets/d/1H1buuOZqKi4FblHcf7tgSFwtTg6U3noEZI7x69dnL0E/edit?usp=sharing
* **Project Board**: https://github.com/FrancescoGentile/nextapp/projects/1

## Test cases 
Di seguito è fornito il link del Google Sheet con la descrizione dei test che saranno poi implementati nel corso del secondo sprint.

- Descrizione test: https://docs.google.com/spreadsheets/d/1fOQEVd2lmIz0ozEmekuNdvsMEwUpqEQQBCYTTRbPvbw/edit?usp=sharing

## Sprint Demo
Le indicazioni per far partire il web server e il frontend si trovano rispettivamente nel README.md dei folder ```backend``` e ```frontend``` della root directory.

Il deploy su Heroku è previsto per il secondo sprint. 

## Sprint retrospective

Come già detto, durante questo primo sprint abbiamo trovato diverse difficoltà. Ci riteniamo comunque soddisfatti in quanto siamo riusciti a implementare completamente (quasi) tutte le user story nonostante il minor tempo a disposizione rispetto a quello che pensavamo di poter devolvere alla realizzazione del progetto. Nel meeting iniziale del secondo sprint dovremo quindi stare attenti a non sovrastimare il tempo a disposizione in modo da poter implementare le funzionalità previste con maggiore calma. Un altro aspetto che dovremo sicuramente migliorare nel secondo sprint sono i daily meeting con tutti i membri del team. Per tale motivo, dovremo definire in modo più chiaro una figura di Scrum Master che si occupi dell'organizzazione dei meeting.

Di grande utilità è stata invece la pianificazione iniziale e il continuo tracking del lavoro svolto e da svolgere tramite strumenti come la Project Board a lo sprint backlog. Questi strumenti sono risultati fondamentali per avere sempre chiara quale fosse la situazione complessiva in ogni momento.

Infine, per il secondo sprint abbiamo come obiettivo quello di lavorare anche su parti del progetto in cui siamo meno competenti (aspetto che è venuto meno durante questo sprint). Terminato questo sprint, ogni membro del team può infatti visionare il codice scritto da chi è più competente di lui in un determinato settore (ad esempio, comunicazione con il database o implementazione del frontend). Ciò fungerà come base da cui partire per poter espandere le proprie conoscenze ed eventualmente proporre soluzioni alternative ed originali. 

## Product backlog refinement

* **Product backlog**: https://docs.google.com/spreadsheets/d/102tYKUlZ8sIwR-bB2-5kJoyR-t58lZUs3v4KLJqFwPY/edit?usp=sharing

Nel selezionare quali user story implementare in questo primo sprint abbiamo seguito le priorità che erano state assegnate. Abbiamo soltanto modificato la priorità di alcune user story: _eliminazione account_ (id: 5), _rimozione utente_ (id: 6), _visualizza info utente_ (id: 8), _rimozione sys-admin_ (id: 10). Tale scelta è motivata dal fatto che l'implementazione di tali user story è strettamente legata a quella dei moduli realizzati in questo sprint. Rispettare interamente le priorità assegnate avrebbe significato lasciare incompleti tali moduli e avere un modulo ```club``` con poche funzionalità (per di più incomplete). 

Oltre a tali modifiche, abbiamo aggiunto una nuova user story, _visualizza info prenotazione_ (id: 52), in quanto l'utente per poter annullare una  prenotazione deve poterne vedere i dettagli. 
