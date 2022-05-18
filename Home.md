# Welcome to NextApp

## Introduzione 

### Team members

|         Name        	| Matricola 	|                 Email                	|                          Github                         	|
|:-------------------:	|:---------:	|:------------------------------------:	|:-------------------------------------------------------:	|
|   Lorenzo Cereser   	|   209390  	|   lorenzo.cereser@studenti.unitn.it  	|        [lcereser6](https://github.com/lcereser6)        	|
| Manuela Corte Pause 	|   209561  	| manuela.cortepause@studenti.unitn.it 	|     [ManuelaCorte](https://github.com/ManuelaCorte)     	|
|   Riccardo Gennaro  	|   209272  	|  riccardo.gennaro@studenti.unitn.it  	|      [lallo-unitn](https://github.com/lallo-unitn)      	|
| Francesco Gentile   	|   213480  	| francesco.gentile@studenti.unitn.it  	| [FrancescoGentile](https://github.com/FrancescoGentile) 	|

### Project idea 

### Links 
* **Apiary**:
* **Heroku**:
* **Product backlog**:


***


## Technical info

### Architecture
Per la realizzazione del frontend si è scelto di utilizzare il framework di JavaScript Vue.

Per il backend si è scelto di adottare una strategia il più modulare possibile in modo tale che ciascun membro del team possa lavorare su una o più funzionalità senza intaccare il lavoro svolto dai suoi colleghi. Siccome il nostro progetto consiste in numerose funzionalità che sono però raggruppabili in tre macro categorie (gestione utente, gestione stanze, gestione club/channel), abbiamo basato la nostra architettura sull'idea del [Modular Monolith](http://www.kamilgrzybek.com/design/modular-monolith-primer/). In questo modo, le funzionalità di ogni macro categoria sono implementate dal _service_ corrispondente. I vari _service_ risultano così loosely coupled e, qualora necessitino di comunicare tra loro, tale comunicazione avviene in maniera asincrona tramite un EventBus. Dal momento che i vari _service_ devono essere eseguiti nello stesso processo, il gateway (che prende ispirazione dall'API Gateway nella microservice architecture) si occupa di inizializzare gli altri _service_ (facendo uso dei metodi che essi mettono a disposizione) e inizializza il router per dirottare 

Per garantire la modularità anche all'interno di ogni _service_, abbiamo adottato l'hexagonal architecture (anche detta ports and adapters) per ciascuno di essi. Per maggiori dettagli, facciamo riferimento al seguente [articolo](https://blog.allegro.tech/2020/05/hexagonal-architecture-by-example.html).

### Repository structure

La repository contiene tutto il codice sia del frontend che del backend. Per quanto concerne il backend, ci siamo ispirati a tale [repository](https://github.com/mgce/modular-monolith-nodejs) per la sua organizzazione. In particolare, si tratta di una monorepo organizzata tramite [rush](https://github.com/microsoft/rushstack) dove ogni _service_ è un package separato dagli altri così che le dipendenze di uno non intacchino quelle di un altro. 

Di seguito mostriamo una struttura semplificata della repository con qualche breve descrizione.

```
root
|
| - frontend // codice per il frontend
| - backend // codice per il backend
|   | - rush.json // file per la gestione della monorepo
|   | - src // folder con il codice sorgente del backend
|   |   | - common // package contente modelli comuni a tutto il backend
|   |   | - modules // folder contenente i diversi service
|   |   |   | - user // service per la gestione degli utenti e l'autenticazione 
|   |   |   |   | - application 
|   |   |   |   |   | - rest // folder contenente gli HTTP endpoint
|   |   |   |   | - domain
|   |   |   |   |   | - errors
|   |   |   |   |   | - events
|   |   |   |   |   | - models
|   |   |   |   |   | - ports
|   |   |   |   |   | - services 
|   |   |   |   | - infrastructure
|   |   |   |   |   | - repository
|   |   |   |   |   | - broker  
|   |   |   | - room // service per la gestione delle stanze e la loro prenotazione 
|   |   |   | - club // service per la gestione dei blub e dei channel
```

### Branching strategy 

### 'Done' definition

