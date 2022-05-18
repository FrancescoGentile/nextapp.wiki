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

Il branch principale è il branch _main_ che contiene la versioni del frontend e del backend pronte per il deploy. Vi sono poi altri due long-lived branch, chiamati _frontend_ e _backend_, i quali contengono rispettivamente il codice del frontend e del backend non ancora pronto per essere rilasciato. 

Qualora sia necessario aggiungere nuove feature al frontend, viene creato un branch feature a partire dal _frontend_. Una volta terminata e verificata l'implementazione della feature, viene fatto il merge del branch feature sul branch _frontend_. 

La strategia adottata per il backend rispecchia la modularità della sua architettura. In particolare, ogni modulo del backend ha un proprio long-lived branch (chiamato _branch-module_ dove module corrisponde al nome di quel modulo) che contiene il codice relativo a quel modulo. Qualora si voglia aggiungere una nuova feature a tale modulo, si procede tramite branch feature come per il frontend. Fa eccezione il _backend-common_ in quanto, date le sue "dimensioni ridotte", abbiamo considerato sufficiente fare il commit di nuovi modelli direttamente sul branch stesso.

Quando si ritiene che il codice di un modulo possa essere reso disponibile all'intero backend, viene fatto il merge del _branch-module_ sul _backend_. 

### 'Done' definition

Per la definizione di 'done' abbiamo preso come riferimento quelle fornite dai seguenti siti: [Boost](https://www.boost.co.nz/blog/2019/05/definition-of-done-examples-and-tips), [Apiumhub](https://apiumhub.com/tech-blog-barcelona/definition-of-done-examples-software-projects/), [LeadingAgile](https://www.leadingagile.com/2017/02/definition-of-done/).

1. Documentazione aggiornata
2. Codice adeguatamente commentato
3. Test funzionali scritti e passati
4. Test funzionali eseguiti da almeno un altro membro del team
5. Codice revisionato da un altro membro del team
6. Eseguito il deploy del progetto su un ambiente di test analogo a quello di produzione
7. Codice rilasciato sul branch _main_
