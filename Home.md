# Welcome to the Photo-Amoenus wiki!

## Parte Introduttiva

### Link repository
https://github.com/robyconlay-uni/Photo-Amoenus

### Link Apiary
https://app.apiary.io/assignementsapi30
### Info membri

ID gruppo: 26
#### Accounts
* robyconlay-uni (Roberto Mazzalai) - 202248
* bonmassarivan (Ivan Bonmassar) - 202340
* GiovanniMistura96 (Giovanni Mistura) - 201984
* MarcoCarraro-1 (Marco Carraro) - 203068
* plimp-speck (Davide Vinciguerra) - 201616

### Architettura e organizzazione repository
All'interno della repository troviamo come prima visualizzazione alcuni file tra cui la documentazione API del progetto fin qui svolto, il file 'index.js' incaricato di avviare il server e, successivamente, l'applicazione stessa, il file 'nodemon.json' contenente le principali variabili di ambiente (legate quindi al Database, al server...), il file jest.config utile alla fase di testing, il file .env per l'autenticazione e le cartelle: 'lib', 'static' e 'uploads'.
La cartella 'lib' contiene una cartella 'models' (con gli schemi delle varie strutture dati presenti nel Database cioè User, Location, Report, Favourite e Image), una cartella 'middleware' (contenente il file authentication, necessario per diverse azioni nel sistema) ed i file di tipo .js che rappresentano le principali funzionalità del nostro sistema ed i relativi file di testing.
* 'app' funge da middleware per le varie parti del progetto; 
* 'favourites', 'locations', 'registration', 'report' e 'checkReports' contengono le gestioni delle routes, legate appunto ai preferiti, ai luoghi, agli utenti ed ai report. All'interno di esse sono specificate le principali API, quindi le funzioni di get, post, patch o delete. In alcune sono presenti tutte queste API mentre in altre solo una parte di esse;
* i relativi file '.test.js' all'interno dei quali si preparano i test atti a verificare la funzionalità delle principali API della nostra applicazione (si veda sezione 'Testing' all'interno di 'Sprint 2' per approfondimenti).

La cartella 'static' contiene invece i file .html "statici" facenti parte della parte front-end del progetto. Ad essi si aggiunge un unico file di tipo .js ('script.js') all'interno del quale sono specificate le varie funzioni di script utilizzate dalle pagine .html stesse.
La cartella 'uploads' è necessaria per eseguire un backup delle immagini che l'utente caricherà all'interno del sistema nel momento di aggiunta di una location, che saranno caricate all'interno del database.

### Strategia di branching
Durante il primo Sprint il gruppo ha optato per utilizzare la strategia del "Feature Branch Workflow".
Durante il secondo, invece, si sono utilizzate due modalità differenti in due momenti diversi del lavoro. Infatti in un primo momento, finchè la necessità era quella di implementare funzioni di una certa rilevanza all'interno del progetto, si è proseguiti sulla via del "Feature Branch Workflow", in modo che ogni componente potesse lavorare su di un proprio branch, fino al momento della merge con il branch "development".
Successivamente invece, quando si è trattato di apportare solamente "migliorie" all'interno del progetto, si è deciso di comune accordo di passare ad una strategia di "Centralized Workflow", utilizzando lo stesso branch "development" come possibile simulazione del branch "Main". "Main" è stato infine aggiornato nel momento in cui il branch "development" è risultato completo e funzionante in tutti i suoi aspetti.

### Definition of done
Il primo Sprint potrà considerarsi concluso nel momento in cui:
* l'utente avrà la possibilità di crearsi un suo profilo all'interno del sistema
* l'utente sarà in grado di effettuare un'azione di login e, analogamente, di logout
* l'utente verrà accolto da una pagina Home dalla quale accedere alle maggiori funzionalità del sistema
* l'utente potrà visionare l'elenco dei luoghi presenti nel sistema
* l'utente potrà aprire uno dei luoghi a disposizione e visionarne le specifiche caratteristiche (nome, città, indirizzo, breve descrizione, categoria, 
  numero di "like") sotto forma di dato json
* l'utente avrà la possibilità di creare un nuovo luogo ed inserirlo all'interno del sistema
* l'utente, creando un nuovo luogo, avrà la possibilità di inserirci, oltre al nome e all'indirizzo in cui esso si trova, una breve descrizione ed 
  un'immagine rappresentativa del luogo stesso

Il secondo Sprint potrà considerarsi concluso nel momento in cui:
* l'utente avrà la possibilità di creare tramite browser un suo profilo all'interno del sistema, perciò di registrarsi
* l'utente sarà in grado di effettuare tramite browser un'azione di login e, analogamente, di logout
* l'utente verrà accolto da una pagina Home, graficamente apprezzabile, dalla quale accedere alle maggiori funzionalità del sistema
* l'utente potrà visionare l'elenco dei luoghi presenti nel sistema e filtrare i luoghi stessi secondo i criteri di 'Città', 'Categoria' e 'Raggiungibilità'
* l'utente potrà ordinare l'elenco dei luoghi visualizzati secondo i criteri alfabetici (A-Z oppure Z-A) oppure di data dello scatto presente nel luogo stesso (più recente oppure meno recente)
* l'utente potrà aprire uno dei luoghi a disposizione e visionarne le specifiche caratteristiche (nome, posizione, città, breve descrizione, categoria, raggiungibilità, immagine, descrizione dell'immagine, orario dello scatto, data dello scatto e numero di "like") all'interno di una pagina graficamente apprezzabile
* l'utente avrà la possibilità di aggiungere una location al suo elenco dei Preferiti
* l'utente avrà la possibilità di indicare se un luogo gli è piaciuto o gli è stato utile
* l'utente avrà la possibilità di creare un report riguardo ad un'immagine per motivi di immagine inappropriata, informazioni sbagliate sulla location o violazione della privacy
* l'utente avrà la possibilità di creare un nuovo luogo ed inserirlo all'interno del sistema attraverso il browser, in una pagina graficamente apprezzabile
* l'utente, creando un nuovo luogo, avrà la possibilità di caricare all'interno del sistema un'immagine rappresentativa del luogo stesso
* l'utente avrà la possibilità di tornare alla HomePage da qualunque punto del sistema si trovi, attraverso un pulsante rappresentante il logo dell'applicazione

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

### How To Demo (Old Version)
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

### Sprint Retrospective
In questo primo sprint sono emersi diversi punti di forza del gruppo quali l'abilità di suddividersi il lavoro equamente e la volontà di tutti i componenti di rendersi disponibili alle principali necessità che emergevano. Infatti, la collaborazione è risultata positiva e priva di particolari intoppi, fattore anche favorito dal continuo confronto su Discord o altre piattaforme di messaggistica, soprattutto negli ultimi giorni dello Sprint. 
Github è risultato ovviamente fondamentale nella condivisione del codice e, nonostante qualche incomprensione iniziale, si è riusciti ad implementarlo, migliorando così la produttività del lavoro.
Uno dei problemi trovati durante questo sprint si è rivelato essere il poco tempo dedicato al testing; per il prossimo Sprint sarà necessario implementare il testing prima, in modo da riuscire a fare il debugging con più comodità.
In conclusione, lo Sprint è risultato sicuramente produttivo, in quanto si è raggiunto l'obiettivo di avere una base solida di back-end, così da potersi dedicare maggiormente alla parte di front-end in Sprint futuri.

## Sprint 2
### Sprint Goals
Nel corso di questo secondo Sprint l'obiettivo del gruppo è stato quello di rendere ancora più stabile la parte back-end del progetto, e implementare diversi aspetti legati al front-end. Altro punto focale  di questo sprint è sicuramente stata la parte dedicata al testing delle principali API, in modo da rendere maggiormente affidabile il funzionamento del programma e risolvere eventuali anomalie poco chiare.
Si sono quindi implementate diverse funzioni 'secondarie' del programma, quali la possibilità di creare un report legato ad una determinata immagine (o location) e di aggiungere un luogo ai propri preferiti, oltre che di visualizzare i preferiti stessi.
Come si diceva, si è migliorata anche la parte relativa al front-end, conferendo al sito stesso una presentazione più gradevole e user friendly, in modo da risultare maggiormente utilizzabile in modalità client. 

### Sprint Planning
#### Link allo Sprint Backlog #2
https://docs.google.com/spreadsheets/d/1ofzVhWGJhy1vRpd5BaiphX_jICt8VJOd5XJSfn2kl8o/

### Dinamiche di gruppo
Anche durante questo sprint le dinamiche di gruppo non sono variate molto rispetto al primo. Il lavoro ha continuato a svolgersi attraverso due modalità principali: sincrona e asincrona.
La modalità sincrona prevedeva la presenza contemporanea di tutti i partecipanti all'interno della piattaforma Discord per poter confrontare a voce quali erano stati i progressi giornalieri di ogni componente, chiedere vicendevolmente chiarimenti sul lavoro svolto e, se necessario, suggerimenti per il proseguimento. Durante la modalità sincrona ogni componente, dopo la fase di confronto, ha proceduto al lavoro all'interno del suo branch, creando una pull request nel momento in cui questo fosse da considerarsi terminato.
La modalità asincrona prevedeva invece il lavoro singolo di ogni componente, portato avanti in un momento generico, quindi non accordato con il gruppo nel corso della giornata. Questi momenti sono stati dedicati all'approfondimento di argomenti specifici ad ogni funzione implementata in modo da aumentare la comprensione per ogni frame del progetto. Anche in questo caso, il componente che produceva una pull request all'interno della repository di github era tenuto ad avvertire il resto del gruppo per mantenere aggiornati sulle modifiche.
Non si sono mai palesate difficoltà nel dialogo di gruppo o fraintendimenti gravi, lo spirito di lavoro si è sempre basato sul confronto, l'efficienza e il raggiungimento di un obiettivo comune.

### Burndown Chart


Sprint 2:
Link al file: https://drive.google.com/file/d/1xujnTweFI5fx-n-A4eCllqBainqSAvBI/view?usp=sharing

![](https://user-images.githubusercontent.com/63003491/102240908-aff7db80-3ef8-11eb-90ae-32377b0f83a5.png)
### Backlog Grooming

Dall'esperienza maturata durante il primo sprint, all'inizio di questa seconda parte, si è cercato di assegnare carichi di lavoro più equilibrati ai vari componenti. Non è stata necessaria una revisione delle User Stories, quanto più è stato invece di aiuto il fatto che alcuni componenti abbiano trovato relativamente poche difficoltà nello svolgere i loro compiti, e siano così subentrati a supporto di coloro che invece stavano impiegando più tempo nel risolvimento di varie problematiche.
Si sono rivelati molto importanti, ad esempio, i supporti in un secondo momento per quel che concerne la parte di testing del programma e di creazione a livello front-end, che si è rivelato essere un lavoro parecchio impegnativo e protratto nel tempo. Sono avvenute spesso situazioni di confronto ad esempio in coppie, per risolvere una determinata problematica.

### How To Demo
Link HerokuApp: https://photo-amoenus.herokuapp.com/

Il nostro progetto può essere testato sia sulla piattaforma offerta da Heroku che su un browser dopo aver scaricato il file .zip della repository di GitHub (il cui link è disponibile all'inizio di questo file). Per Heroku il link da utilizzare è quello nella riga antecedente, mentre di seguito segnaliamo la corretta modalità di avvio del progetto nel caso di download della repository GitHub.

Per avviare il server e il nostro servizio in generale si dovrà innanzitutto installare le dipendenze necessarie.
Per fare ciò si può digitare nel terminale 

`npm install` (il comando può richiedere qualche minuto per l'esecuzione)

Successivamente per far partire il server utilizzare il comando:

`npm start`

Così fatto, si potrà accedere alla homepage del servizio aprendo un browser ed inserendo il seguente URL: 

`localhost:8000`

Dalla homepage, al primo accesso, è possibile accedere alle seguenti funzionalità del sito:
* SEARCH, per ricercare i luoghi già presenti nel sistema
* LOGIN, per autenticarsi nel caso in cui si possieda già un account all'interno del sistema
* REGISTRATION, per crearsi un account utente all'interno del sistema

Nel momento in cui ci si registra, viene successivamente richieste di autenticarsi e, una volta fatto, alla HomePage si aggiungono le funzionalità:
* ADD LOCATION, per aggiungere un luogo all'interno del sistema
* LOGOUT, per uscire dall'autenticazione nel sistema
* PREFERITI, per visionare i propri preferiti

La pagina REGISTRATION richiede uno username, un email e una password, da inserire due volte per confermarne la correttezza.
La pagina LOGIN ha un campo di inserimento email ed uno di inserimento password.
La pagina SEARCH presenta la lista delle locations presenti all'interno del sistema, dove l'utente ha la possibilità di visualizzare l'ordine secondo diversi criteri o applicare dei filtri di visualizzazione. Premendo su una delle locations presenti, si viene renindirizzati alla pagina della location stessa, dove è possibile anche valutare positivamente il luogo, aggiungerlo alla lista dei propri preferiti e segnalarne un report (in cui va specificata la motivazione). 
La pagina PREFERITI mostra un elenco dei luoghi aggiunti ai propri preferiti, cliccando su ognuno dei quali si viene reindirizzati alla pagina del luogo stesso.
La pagina ADD LOCATION permette di aggiungere una nuova location all'interno del sistema. Richiede l'upload di un'immagine e l'inserimento di tutti i campi necessari (legati al luogo, all'immagine e alla raggiungibilità).

In tutte le pagine è presente il logo della nostra applicazione che, se premuto, permette di fare ritorno alla HomePage.

AMMINISTRATORE DI SISTEMA:
Facendo il login all'interno del sistema con le seguenti credenziali:

```
email : manager@hotmail.it
password : 1234
```

si accede al programma in qualità di amministratore di sistema. Solamente in questo caso sarà possibile visualizzare una funzionalità in più, ossia REPORT LIST. Tramite questa funzione l'amministratore potrà avere una visuale completa di tutti i report che sono stati segnalati fino a quel momento e accedere velocemente alla location in questione.

### Testing
![](https://travis-ci.com/robyconlay-uni/Photo-Amoenus.svg?token=fvKtL7ZqYB3fRRxzP5pT&branch=main)

Link a Travis-CI: https://travis-ci.com/github/robyconlay-uni/Photo-Amoenus

Link al file con documentazione testing: https://docs.google.com/spreadsheets/d/1cL0Hx-P6nptr4N_Ke6AZWWEDxtdBBmYa/

La nostra strategia di testing si basa sul verificare la maggior parte dei casi di funzionamento o malfunzionamento delle API delle nostre principali funzioni. Sono state testate le seguenti funzionalità (visibili anche nel file con la documentazione al link sovrastante):
> checkReports
* GET: tutti i report presenti nel sistema, specifico report presente nel sistema, specifico report con ID valido ma non esistente, specifico report con ID non valido
***
> favourites
* GET: tutti i preferiti presenti nel sistema, preferiti di un utente senza preferiti, preferiti di un utente non loggato
* POST: preferito di un utente loggato, preferito già presente di un utente loggato
* DELETE: preferito di un utente loggato, preferito già rimosso di un utente loggato, tutti i preferiti di un utente loggato
***
> locations
* POST: location da utente non loggato
* GET: tutte le locations nel sistema, singola location nel sistema, singola location con ID valido ma non esistente, singola location con ID non valido
* DELETE: singola location con ID non valido, singola location con ID non specificato
* PATCH: singola location presente nel sistema, singola location con ID non valido, singola location con ID non specificato
***
> registration
* POST: nuovo utente, nuovo utente senza invio parametri, utente già presente nel sistema, login utente già registrato, login utente non ancora registrato, login con mail non specificata, login con password non specificata
* DELETE: utente presente nel sistema, utente con ID non specificato
***
> report
* POST: nuovo report, report senza invio parametri, report da utente non loggato
***
Alcuni test avrebbero richiesto maggior tempo per essere implementati, per questo motivo non è stato chiaramente possibile coprire tutte le possibilità di risultato delle nostre funzioni. Nonostante questo, si è cercato il miglior compromesso tra ricerca dei risultati attesi e la possibile scoperta di risultati inaspettati.

### Sprint Retrospective
In questo secondo sprint si è cercato di fare tesoro degli errori maturati durante il primo, per questo motivo, come precedentemente detto, si è cercato di snellire il lavoro di ogni componente in modo che si potesse avere la certezza di portare a termine quanto previsto, ed eventualmente valutare in un secondo momento funzionalità in più da poter essere implementate.
Quanto si pensava di essere in grado di fare è stato completamente soddisfatto, anche oltre le iniziali aspettative, con la consapevolezza che, con maggior tempo a disposizione e qualche conoscenza tecnica in più si sarebbe potuti arrivare a creare un servizio completo sotto tutti i suoi aspetti, che già in questo momento può risultare usufruibile a chiunque desideri.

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

### Repository GitHub professor Marco Robol
https://github.com/2020-unitn-SE2


