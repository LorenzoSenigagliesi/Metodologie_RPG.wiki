# 1) Introduzione
Il gioco RPG sviluppato prende ispirazione dal videogioco mobile Lapse. La storia è incentrata su un uomo che si risveglia
nel proprio ufficio: è il direttore di un ospedale, ma qualcosa sembra non andare per il verso giusto.

Durante il gioco, l'utente deve selezionare i vari reparti dell'ospedale. Per ogni reparto vengono presentate delle carte
contenenti eventi o richieste, e il giocatore è costretto a prendere una decisione tra le opzioni disponibili.

Ogni scelta influisce sulle caratteristiche dell'ospedale, che possono aumentare o diminuire in base alle conseguenze delle decisioni prese.
Se una qualsiasi caratteristica raggiunge il valore zero, la partita termina con un Game Over e il giocatore dovrà ricominciare dall'inizio.

Oltre alla gestione delle risorse, il gioco include una trama narrativa. Per scoprire l'intera storia e raggiungere il finale,
il giocatore dovrà completare una serie di eventi speciali che si attivano nel corso della partita.

# 2) Funzionalità implementate
## 2.1) Grafica
Per la realizzazione dell'interfaccia grafica del progetto ho utilizzato file FXML, che consentono di definire e modificare
la grafica senza dover scrivere un elevato numero di righe di codice. Inoltre, permettono una gestione più ordinata e pulita degli eventi.

Per la modifica dei file FXML ho utilizzato Scene Builder, un'applicazione che consente di visualizzare e progettare le
interfacce in modo grafico, senza la necessità di intervenire direttamente sul codice sorgente.

## 2.2) Gson
Per la gestione dei file JSON ho utilizzato la libreria Gson, che semplifica notevolmente le operazioni di serializzazione
e deserializzazione dei dati. Grazie a questa libreria, la gestione della persistenza risulta più semplice ed efficiente,
poiché la lettura e la scrittura di file JSON possono essere effettuate con poche istruzioni.

# 3) Responsabilità e Classi sviluppate
Ho diviso le classi in quattro gruppi principali in modo da renderlo più facilmente estendibile e comprensibile ad altri.
Questa organizzazione segue il pattern MVC (Model-View-Controller), consentendo di mantenere separata la logica di
presentazione dalla logica di gestione dei dati e delle funzionalità del gioco.

## 3.1) Model
In questo modulo sono incluse tutte le classi che rappresentano il modello dei dati
dell'applicazione (un esempio sono Ospedale, Scelte, Testi). Queste classi vengono serializzate e deserializzate
in formato JSON per la persistenza dei dati.

### 3.1.1) Ospedale
Questa classe rappresenta lo stato corrente della partita. Contiene tutte le informazioni principali relative alla gestione dell'ospedale. Inoltre, memorizza il numero di decisioni effettuate dal giocatore e il possesso di eventuali oggetti necessari all'avanzamento della trama come la chiave del seminterrato.

### 3.1.2) Eventi
La classe rappresenta un singolo evento di gioco. Ogni evento è identificato da un codice univoco, contiene un testo descrittivo e appartiene a uno specifico reparto dell'ospedale.

### 3.1.3) Scelte
Questa classe rappresenta una delle possibili decisioni associate a un evento. Ogni scelta contiene il testo visualizzato dal giocatore e gli effetti che essa produce sui parametri dell'ospedale.

### 3.1.4) Testi
La classe viene utilizzata per rappresentare i contenuti narrativi del gioco. Ogni elemento contiene un identificativo e una categoria che ne determina il contesto di utilizzo all'interno della storia.

### 3.1.5) TypeReparto
Enumerazione che definisce i diversi reparti dell'ospedale presenti nel gioco. Viene utilizzata per classificare gli eventi e consentire la navigazione tra le varie aree disponibili. Include inoltre una categoria "Special" utilizzata per gli eventi legati alla trama.

### 3.1.6) TypeTesto
Enumerazione che identifica le diverse categorie di testo narrativo presenti nel gioco. Viene utilizzata per distinguere le sequenze testuali mostrate nei vari momenti della partita, come l'introduzione, il respawn e gli eventi legati al seminterrato.

## 3.2) Gestione
Ogni classe di gestione è stata progettata con una responsabilità specifica e ben definita. Alcune si occupano della gestione dei file JSON e della persistenza dei dati, altre del caricamento delle scene grafiche, mentre altre ancora implementano la logica di gioco. Questa suddivisione consente di mantenere il codice più ordinato, comprensibile e facilmente estendibile.

### 3.2.1) GestioneOspedale
Questa classe gestisce la persistenza dello stato dell'ospedale tramite il file Ospedale.json. È implementata con il pattern Singleton, garantendo un'unica istanza condivisa in tutta l'applicazione. Espone le operazioni fondamentali: lettura dello stato corrente, applicazione degli effetti di una scelta sui quattro parametri e reset della partita.

### 3.2.2) GestioneGameBoard
Questa classe si occupa della gestione della schermata principale di gioco e della logica associata agli eventi. Gli eventi vengono caricati dal file Eventi.json e filtrati in base al reparto selezionato, le scelte disponibili vengono recuperate dal file Scelte.json in funzione dell'evento corrente.

Viene utilizzata per selezionare casualmente un evento tra quelli disponibili. Dopo un determinato numero di scelte effettuate dal giocatore, vengono attivati gli eventi speciali che permettono l'avanzamento della trama. La classe gestisce anche il caricamento della schermata di gioco e la comunicazione con il relativo controller.

### 3.2.3) GestioneGameOver
Questa classe ha il compito di gestire la schermata di fine partita. Si occupa esclusivamente del caricamento dell'interfaccia grafica dedicata al Game Over e dell'inizializzazione del relativo controller.

### 3.2.4) GestioneSeminterrato
La classe gestisce l'accesso e il caricamento della schermata del seminterrato. In base allo stato dell'ospedale e agli oggetti ottenuti dal giocatore durante la partita, determina quali informazioni e testi devono essere mostrati all'interno dell'interfaccia.

### 3.2.5) GestioneTesti
Questa classe si occupa della gestione dei contenuti narrativi del gioco. I testi vengono caricati dal file Testi.json e filtrati in base alla tipologia richiesta. Tali contenuti vengono successivamente utilizzati dai controller per mostrare le diverse sequenze narrative presenti durante la partita.

## 3.3) Interfacce
Per garantire l'estendibilità del sistema, ogni classe di gestione implementa una propria interfaccia. Questo consente ai controller di dipendere dalle astrazioni e non dalle implementazioni concrete, rendendo possibile sostituire o estendere il comportamento di qualsiasi componente senza modificare il codice chiamante.

### 3.3.1) IGestioneOspedale
Definisce il contratto per la gestione dello stato dell'ospedale: lettura, modifica dei parametri e reset della partita.

### 3.3.2) IGestioneGameBoard
Definisce il contratto per la logica del tabellone: caricamento della scena, generazione degli eventi e lettura delle scelte disponibili.

### 3.3.3) IGestioneGameOver
Definisce il contratto per il caricamento della schermata di fine partita.

### 3.3.4) IGestioneSeminterrato
Definisce il contratto per il caricamento della schermata del seminterrato.

### 3.3.5) IGestioneTesti
Definisce il contratto per la lettura dei testi narrativi filtrati per categoria.

## 3.4) Controller
I controller hanno il compito di gestire le interazioni dell'utente con l'interfaccia grafica. Ricevono gli input provenienti dagli FXML, delegano le operazioni alle classi di tipo Gestione che contengono la logica applicativa. Ogni FXML quando viene caricato istanzierà una propria classe controller.

### 3.4.1) IntroController
Questa classe gestisce la schermata introduttiva del gioco. Si occupa di caricare e visualizzare i testi narrativi iniziali oppure quelli relativi al Respawn, in base allo stato della partita. I testi vengono mostrati tramite un'animazione che visualizza progressivamente i caratteri. Al termine della sequenza narrativa, il controller avvia il caricamento della schermata principale dell'ospedale.

### 3.4.2) PiantinaController
Il controller gestisce la schermata della piantina dell'ospedale. Mostra al giocatore le statistiche principali della struttura, tra cui fiducia dei pazienti, budget, morale del personale e qualità delle cure. Inoltre, permette di accedere ai diversi reparti dell'ospedale e all'area del seminterrato.

### 3.4.3) GameBoardController
Questa classe ha il compito di visualizzare gli eventi disponibili e le relative scelte che il giocatore può effettuare. In seguito a una decisione, aggiorna le statistiche dell'ospedale. Il controller verifica inoltre se una caratteristica raggiunge un valore non valido e, in tal caso, avvia la schermata di game over.

### 3.4.4) GameOverController
Visualizza le statistiche finali ottenute durante la partita e il numero totale di decisioni effettuate. Consente inoltre di avviare una nuova partita ripristinando le statistiche dell'ospedale.

### 3.4.5) SeminterratoController
Questa classe gestisce la schermata del seminterrato. I testi vengono mostrati attraverso un'animazione simile a quella utilizzata nella schermata introduttiva. In base agli oggetti ottenuti dal giocatore durante la partita, il controller seleziona la sequenza narrativa appropriata e al termine riporta l'utente alla schermata principale dell'ospedale.

# 4) Pattern e scelte architetturali
Il progetto adotta il pattern **MVC** per separare il modello dei dati, la logica applicativa e la presentazione grafica.

Per la gestione dello stato condiviso dell'ospedale è stato applicato il pattern **Singleton** sulla classe `GestioneOspedale`, garantendo che esista una sola istanza durante l'intera esecuzione del gioco e che tutte le componenti accedano agli stessi dati persistiti.

L'introduzione delle **interfacce** per ogni classe di gestione segue il principio Open/Closed: il sistema è aperto all'estensione (è possibile aggiungere nuove implementazioni) e chiuso alla modifica (i controller non devono cambiare se cambia l'implementazione).

# 5) Dati e persistenza
Per la persistenza dei dati è stato adottato il formato JSON, supportato dall'utilizzo della libreria GSON. Tale scelta permette una gestione dei file efficiente, sicura e flessibile, facilitando le operazioni di lettura, scrittura e aggiornamento delle informazioni relative allo stato dell'ospedale, agli eventi e alle scelte di gioco.
Un vantaggio significativo è la flessibilità della struttura adottata: i file JSON possono essere sostituiti con altri metodi di archiviazione, come database SQL, rendendo il sistema facilmente scalabile e aggiornabile senza modificare la logica applicativa.

# 6) Strumenti AI
L'intelligenza artificiale è stata un valido supporto in tre fasi principali del progetto:
1. **Analisi dei requisiti strutturali e della storia**: Grazie a un confronto di idee con l'AI sono riuscito a definire la trama del gioco e i requisiti fondamentali del sistema di gioco.
2. **Sviluppo dei file FXML**: In questa fase ho utilizzato l'AI per capire come poter creare e migliorare sia funzionalmente che esteticamente vari oggetti grafici. Un esempio è la piantina dell'Ospedale, dove ho chiesto aiuto nello sviluppare oggetti utilizzando solo forme geometriche.
3. **Debug**: Durante questa fase ho consultato l'intelligenza artificiale per capire come risolvere i problemi di estendibilità e hardcode senza dover stravolger tutto il progetto.\

Gli strumenti di intelligenza utilizzati sono:
1. Warp
2. Copilot