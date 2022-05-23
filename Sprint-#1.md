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
Il lavoro in 


## Sprint planning 
* **Sprint Backlog**:
* **Project Board**: 

***

## Product backlog refinement
* **Product backlog**: 

Nel selezionare quali user story implementare in questo primo sprint abbiamo seguito le priorità che erano state assegnate. Abbiamo soltanto modificato la priorità di alcune user story: _eliminazione account_ (id: 5), _rimozione utente_ (id: 6), _visualizza info utente_ (id: 8), _rimozione sys-admin_ (id: 10). Tale scelta è motivata dal fatto che l'implementazione di tali user story è strettamente legata a quella dei moduli realizzati in questo sprint. Rispettare interamente le priorità assegnate avrebbe significato lasciare incompleti tali moduli e avere un modulo ```club``` con poche funzionalità (per di più incomplete). 

Oltre a tali modifiche, abbiamo aggiunto una nuova user story, _visualizza info prenotazione_ (id: 52), in quanto l'utente per poter annullare una  prenotazione deve poterne vedere i dettagli. 

## Test cases 
- Google sheet: [descrizione test](https://docs.google.com/spreadsheets/d/1fOQEVd2lmIz0ozEmekuNdvsMEwUpqEQQBCYTTRbPvbw/edit?usp=sharing)