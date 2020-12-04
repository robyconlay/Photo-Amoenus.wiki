# Welcome to the Photo-Amoenus wiki!

## Parte Introduttiva

### Link repository
![](https://travis-ci.com/robyconlay-uni/Photo-Amoenus.svg?token=fvKtL7ZqYB3fRRxzP5pT&branch=main)

https://github.com/robyconlay-uni/Photo-Amoenus

### Info membri

ID gruppo: 26
#### Accounts
* robyconlay-uni (Roberto Mazzalai) - 202248
* bonmassarivan (Ivan Bonmassar) - 202340
* GiovanniMistura96 (Giovanni Mistura) - 201984
* MarcoCarraro-1 (Marco Carraro) - 203068
* plimp-speck (Davide Vinciguerra) - 201616

### Architettura e organizzazione repository
All'interno della repository troviamo come prima visualizzazione alcuni file tra cui la documentazione API del progetto fin qui svolto, il file 'index.js' incaricato di avviare il server e, successivamente, l'applicazione stessa, il file 'nodemon.json' contenente le principali variabili di ambiente (legate quindi al Database, al server...) e le cartelle: 'lib', 'static' e 'node_modules'. Di quest'ultima non approfondiremo il contenuto.
La cartella 'lib' contiene una cartella 'models' e tre file di tipo .js:
* app.js
* locations.js
* registration.js

Il primo file 'app' funge da middleware per le varie parti del progetto, mentre 'locations' e 'registration' contengono le gestioni delle routes, legate appunto ai luoghi ed agli utenti. Nella cartella 'models' invece sono contenuti i modelli delle strutture dati che vengono salvate nel Database (anche qui, il luogo e l'utente).
La cartella 'static' contiene invece i file .html "statici" facenti parte della parte front-end del progetto. Ad essi si aggiunge un unico file di tipo .js all'interno del quale sono specificate le varie funzioni di script utilizzate dalle pagine .html stesse.

### Strategia di branching
Durante questo primo Sprint il gruppo ha optato per utilizzare la strategia del "Feature Branch Workflow".

### Definition of done
Il primo Sprint potrà considerarsi concluso nel momento in cui:
* l'utente avrà la possibilità di crearsi un suo profilo all'interno del sistema
* l'utente sarà in grado di effettuare un'azione di login e, analogamente, di logout
* l'utente verrà accolto da una pagina Home dalla quale accedere alle maggiori funzionalità del sistema
* l'utente potrà visionare l'elenco dei luoghi presenti nel sistema e filtrare i luoghi stessi
* l'utente potrà aprire uno dei luoghi a disposizione e visionarne le specifiche caratteristiche (nome, città, indirizzo, breve descrizione, categoria, 
  numero di "like") sotto forma di dato json
* l'utente avrà la possibilità di creare un nuovo luogo ed inserirlo all'interno del sistema
* l'utente, creando un nuovo luogo, avrà la possibilità di inserirci, oltre al nome e all'indirizzo in cui esso si trova, una breve descrizione ed 
  un'immagine rappresentativa del luogo stesso

## Sprint 1
### Sprint Goals
Nel corso di questo primo Sprint l'obiettivo del gruppo è stato quello di fornire una base solida dei vari metodi back-end del proprio progetto. Permettere quindi all'utente di utilizzare metodi quali 'get', 'post', e 'delete' senza creare conflitti all'interno del Database. Si è quindi puntato ad implementare le principali funzioni di login e registrazione per un utente, con relativa aggiunta all'interno del Database, come anche di luoghi, compresi di specifiche. I luoghi possono essere richiamati tutti assieme, all'interno della pagina di ricerca, oppure è possibile visualizzarne le informazioni di un luogo singolo, identificato attraverso il suo id. 
La parte di front-end è stata meno sviluppata, poichè considerata parte integrante del secondo sprint, per questo motivo ne è stata implementata solo una parte minimale necessaria a mostrare attraverso il browser il funzionamento del sistema. 

### Sprint Planning
#### Link allo Sprint Backlog #1
https://docs.google.com/spreadsheets/d/1fWl5HTTk-kpKAbVN-4UY3hRSt0ySqcz3_Jre_l53v-s/

### Dinamiche di gruppo
Il lavoro di gruppo si è svolto attraverso due modalità principali: sincrona e asincrona.
La modalità sincrona prevedeva la presenza contemporanea di tutti i partecipanti all'interno della piattaforma Discord per poter confrontare a voce quali erano stati i progressi giornalieri di ogni componente, chiedere vicendevolmente chiarimenti sul lavoro svolto e, se necessario, suggerimenti per il proseguimento. Durante la modalità sincrona ogni componente, dopo la fase di confronto, ha proceduto al lavoro all'interno del suo branch, creando una pull request nel momento in cui questo fosse da considerarsi terminato.
La modalità asincrona prevedeva invece il lavoro singolo di ogni componente, portato avanti in un momento generico, quindi non accordato con il gruppo nel corso della giornata. Questi momenti sono stati dedicati all'approfondimento di argomenti specifici ad ogni funzione implementata in modo da aumentare la comprensione per ogni frame del progetto. Anche in questo caso, il componente che produceva una pull request all'interno della repository di github era tenuto ad avvertire il resto del gruppo per mantenere aggiornati sulle modifiche.

### Burndown Chart

Link al file: https://docs.google.com/spreadsheets/d/1GxFDSm3fydGjpUUgv-KDpypE8i6qkxc6/edit#gid=226579500

![](https://user-images.githubusercontent.com/63003491/100259436-7f9bcd80-2f48-11eb-8a07-09c7d7fca92d.jpg)
### Backlog Grooming
Durante la modalità sincrona del lavoro di gruppo si considerava se necessario una revisione del Backlog e delle User Stories. In alcuni casi, infatti, si è rivelato necessario suddividere una user story troppo impegnativa in termini di lavoro in due User Stories, in modo da alleggerire il carico di lavoro del componente in questione. Questo fattore è riuscito ad amalgamarsi con il suo opposto, cioè la necessità di rendere più "laboriosa" l'attività di un componente, che poteva aver trovato particolarmente agile lo sviluppo della User Story a lui assegnata. Il componente che, appunto, si rendeva conto di aver concluso più velocemente del previsto il suo compito, si è messo a disposizione del gruppo in modo da dare un concreto aiuto a chi invece stava faticando di più nel proprio assignment.
Una fase importante all'interno del nostro progetto, riguardo il Backlog Grooming, è stata la necessità di priorizzare gli aspetti e le funzionalità legate alla parte back-end e, parallelamente, di trascurare maggiormente, solo per questo primo sprint, gli aspetti grafici e più legati al front-end, in modo da assicurare una struttura solida che prevedesse il funzionamento minimo dell'applicazione.

### How To Demo
IMPORTANTE: Se si scarica il file .zip della repository ricordarsi di eliminare il file 'package-lock.json' prima di iniziare.

Per avviare il server e il nostro servizio in generale c'è bisogno innanzitutto di installare le dipendenze necessarie.
Per fare ciò si può digitare nel terminale 

`npm install` (il comando può richiedere qualche minuto per l'esecuzione)

Alternativamente, se non dovesse scaricare tutte le dipendenze necessarie aggiungere da terminale il comando:

`npm install --save jsonwebtoken

Successivamente per far partire il server utilizzare il comando:

`npm start`

Così fatto, si potrà accedere alla homepage del servizio aprendo un browser ed inserendo il seguente URL: 

`localhost:8000`

Dalla homepage è possibile accedere alla bozza di pagina di login o di ricerca delle locations presenti all'interno del database.
La pagina di login ha un campo di inserimento nome ed uno di inserimento password.
La pagina di ricerca delle locations presenta la lista delle locations presenti all'interno del sistema e, cliccando su ciascuna di esse, si viene reindirizzati alla pagina contenente le specifiche di quel luogo. Qui è possibile anche valutare positivamente un determinato luogo. 

Per testare la parte di aggiunta di una location bisognerà fare delle chiamate POST tramite Postman all'URL `localhost:8000/user/locations`. Se si utilizza la codifica form-data, è possibile passare pure un'immagine caricata dal proprio computer. Un'idea più chiara di front-end di aggiunta di un luogo, anche se non ancora totalmente funzionante, è possibile visualizzarla alla pagina /addlocation.html.

Per testare la parte di registrazione bisognerà fare delle chiamate POST tramite Postman all'URL `localhost:8000/user/signup` con il body in JSON, e.g.:

```
  {
    "username" : "user.name",
    "email"    : "myemail@protonmail.com",
    "password"  : "supersecretpass123"
  }
```

Se l'utente è già presente nel database verrà restituito l'errore 422 oppure, se la creazione dell'utente dovesse fallire per altri motivi, verrà restituito l'errore 500.
Invece se la registrazione avrà successo verrà restituito il codice 201.
Un'idea più chiara di front-end di aggiunta di un utente, anche se non ancora totalmente funzionante, è possibile visualizzarla alla pagina /registration.html.

Per testare la parte di login sarà necessario utilizzare di nuovo Postman inserendo l'URL `localhost:8000/user/login` aggiungendo nuovamente nel body i parametri di accesso della registrazione, tranne l'username. E.g.:
```
  {
    "email"    : "myemail@protonmail.com",
    "password"  : "supersecretpass123"
  }
```

Se si vuole osservare le prima soluzioni di implementazione front-end dei vari metodi, è possibile aprire le varie pagine html presenti all'interno della cartella 'static'.

### Testing

Link al file: https://docs.google.com/spreadsheets/d/1cL0Hx-P6nptr4N_Ke6AZWWEDxtdBBmYa/edit#gid=1006706322\

Link heroku: https://photo-amoenus.herokuapp.com/ (parziale)

### Sprint Retrospective
In questo primo sprint sono emersi diversi punti di forza del gruppo quali l'abilità di suddividersi il lavoro equamente e la volontà di tutti i componenti di rendersi disponibili alle principali necessità che emergevano. Infatti, la collaborazione è risultata positiva e priva di particolari intoppi, fattore anche favorito dal continuo confronto su Discord o altre piattaforme di messaggistica, soprattutto negli ultimi giorni dello Sprint. 
Github è risultato ovviamente fondamentale nella condivisione del codice e, nonostante qualche incomprensione iniziale, si è riusciti ad implementarlo, migliorando così la produttività del lavoro.
Uno dei problemi trovati durante questo sprint si è rivelato essere il poco tempo dedicato al testing; per il prossimo Sprint sarà necessario implementare il testing prima, in modo da riuscire a fare il debugging con più comodità.
In conclusione, lo Sprint è risultato sicuramente produttivo, in quanto si è raggiunto l'obiettivo di avere una base solida di back-end, così da potersi dedicare maggiormente alla parte di front-end in Sprint futuri.

## Documentazione
### Repository documentazione di node.js
https://github.com/matteocontrini/nodejs-fundamentals

Specificatamente, sezioni utili per approfondimenti: 
* [expressjs-i-middleware-come-moduli](https://github.com/matteocontrini/nodejs-fundamentals#expressjs-i-middleware-come-moduli)
* [cose-moderne-promise](https://github.com/matteocontrini/nodejs-fundamentals#cose-moderne-promise)

### Playlist Tutorial Aggiuntivo creazione API RESTful (solo back-end)
https://www.youtube.com/playlist?list=PL55RiY5tL51q4D-B63KBnygU6opNPFk_q

### Tutorial Aggiuntivo Fondamenti di MongoDB 
https://www.tutorialspoint.com/mongodb/index.htm 

### Documentazione utile per utilizzo Mongoose
https://mongoosejs.com/



