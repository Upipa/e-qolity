# e-qolity

# Progetto: piattaforma web per pillole formative

**Stato:** progettazione preliminare
**Stack tecnologico previsto:** R, Shiny, Quarto, GitHub, GitHub Actions, GitHub Pages, Microsoft Forms, YouTube.

## 1. Scopo del progetto

Realizzare una piattaforma web per pubblicare e distribuire brevi contenuti formativi, denominati *pillole formative*.

Ogni pillola dovrà comprendere:

1. Un breve video formativo.
2. Una trascrizione testuale del video, preferibilmente generata automaticamente tramite riconoscimento vocale.
3. Un piccolo quiz autovalutativo per verificare la comprensione dei contenuti.

La piattaforma dovrà distinguere due ambienti:

- **Sito pubblico:** accessibile liberamente, senza autenticazione, per consultare le pillole formative.
- **Interfaccia amministrativa:** accessibile esclusivamente a utenti autorizzati, per creare, modificare e pubblicare i contenuti.

### Obiettivi progettuali

- Minimizzare la complessità dell'infrastruttura.
- Evitare server applicativi per la distribuzione dei contenuti pubblici.
- Evitare database tradizionali, se non necessari.
- Sfruttare strumenti e servizi già disponibili.
- Consentire la gestione dei contenuti anche a personale non tecnico.
- Mantenere l'architettura sufficientemente flessibile per successive evoluzioni.
- Favorire un'implementazione incrementale, partendo da un MVP semplice.

Non è necessario registrare permanentemente i risultati dei quiz a fini di monitoraggio dell'apprendimento.

## 2. Architettura generale

La soluzione individuata prevede un sito statico generato con Quarto e un'applicazione Shiny dedicata esclusivamente all'amministrazione.

### Componenti

| Componente | Tecnologia | Responsabilità |
|---|---|---|
| Sito pubblico | Quarto | Presentazione delle pillole formative |
| Hosting pubblico | GitHub Pages | Distribuzione del sito statico |
| Interfaccia amministrativa | R Shiny | Creazione, modifica e pubblicazione dei contenuti |
| Autenticazione amministrativa | Microsoft Entra ID | Accesso riservato agli amministratori |
| Archivio dei contenuti | Repository GitHub | Persistenza, versionamento e cronologia |
| Automazione | GitHub Actions | Generazione e pubblicazione del sito |
| Hosting video | YouTube | Archiviazione e riproduzione dei video |
| Quiz | Microsoft Forms | Creazione, compilazione e correzione dei test |
| Trascrizione | Da definire | Generazione automatica e revisione del testo |

### Principio architetturale

**Shiny gestisce i contenuti, Quarto li presenta e GitHub ne conserva lo stato.**

L'applicazione Shiny non deve necessariamente generare direttamente il sito pubblico.

Può limitarsi a modificare i dati conservati nel repository, delegando a GitHub Actions e Quarto la generazione delle pagine.

### Flusso di pubblicazione

1. L'amministratore accede all'applicazione Shiny.
2. Crea o modifica una pillola formativa.
3. Inserisce i metadati e i riferimenti ai contenuti.
4. Visualizza eventualmente un'anteprima.
5. Conferma il salvataggio o la pubblicazione.
6. Shiny aggiorna i file nel repository GitHub tramite API.
7. Un commit attiva il workflow GitHub Actions.
8. Il workflow genera o aggiorna le pagine Quarto.
9. Quarto esegue il rendering del sito.
10. GitHub Pages distribuisce la nuova versione.

Il sito pubblico non richiede un server R in esecuzione.

---

## 3. Sito pubblico: Quarto

Quarto è stato individuato come tecnologia principale per la presentazione dei contenuti.

La scelta deriva dal fatto che il sito pubblico è sostanzialmente statico.

L'interattività richiesta riguarda principalmente i quiz, che vengono gestiti da un servizio esterno.

### Funzionalità previste

**Catalogo delle pillole**
- Elenco dei contenuti disponibili.
- Titolo e descrizione.
- Eventuale immagine di anteprima.
- Categorie tematiche.
- Eventuale ordinamento cronologico.
- Possibile ricerca dei contenuti.

**Pagina della singola pillola**
- Titolo.
- Descrizione.
- Video YouTube incorporato.
- Trascrizione del video.
- Quiz Microsoft Forms incorporato.

L'interfaccia potrebbe utilizzare una struttura con il video nella parte superiore e due schede sottostanti:

- Trascrizione.
- Verifica dell'apprendimento.

La realizzazione delle schede potrà sfruttare i tabset di Quarto.

### Suggerimenti di implementazione

- Utilizzare le *listings* di Quarto per generare automaticamente il catalogo.
- Definire un template comune per tutte le pillole.
- Separare, per quanto possibile, i dati dei contenuti dalla loro presentazione.
- Evitare di duplicare manualmente il layout delle singole pagine.
- Utilizzare le funzionalità di Quarto per categorie, navigazione e ricerca.

### Gestione delle bozze

Quarto supporta il metadato `draft: true`.

Si prevede di sfruttare questa funzionalità per distinguere i contenuti in preparazione da quelli pubblicati.

Il repository GitHub potrà essere pubblico: i contenuti e le bozze non sono considerati riservati.

Non è necessario impedire che una persona tecnicamente competente possa accedere ai sorgenti delle bozze.

Rimane comunque necessario evitare che le bozze compaiano normalmente nel catalogo pubblico.

---

## 4. Interfaccia amministrativa: Shiny

L'applicazione Shiny avrà il ruolo di un piccolo CMS personalizzato per Quarto.

Il suo scopo principale sarà evitare che gli amministratori debbano interagire direttamente con:

- File Markdown o Quarto.
- Metadati YAML.
- Git.
- Commit.
- GitHub Actions.
- Struttura del repository.

L'amministratore dovrà poter gestire le pillole attraverso un'interfaccia grafica intuitiva.

### 4.1 Autenticazione

È prevista l'integrazione con Microsoft Entra ID.

L'accesso all'applicazione sarà riservato agli utenti autorizzati.

Le modalità esatte di autenticazione e autorizzazione dipenderanno dall'ambiente di hosting Shiny.

Le credenziali utilizzate per accedere alle API GitHub dovranno rimanere esclusivamente sul server.

### 4.2 Funzionalità iniziali

**Elenco delle pillole**

Visualizzazione dei contenuti esistenti con informazioni quali:

- Titolo.
- Descrizione.
- Categoria.
- Stato di pubblicazione.
- Data di creazione o modifica.

Azioni previste:
- Creazione.
- Modifica.
- Salvataggio.
- Pubblicazione.

**Editor della pillola**

Per l'MVP sono sufficienti pochi campi:

| Campo | Tipo |
|---|---|
| Titolo | Testo |
| Descrizione | Testo |
| URL video | URL |
| URL quiz | URL |
| Trascrizione | Testo o file |
| Categoria | Selezione |
| Stato | Bozza/pubblicato |

L'interfaccia potrà essere ampliata successivamente.

### 4.3 Anteprima

È stata individuata una soluzione basata su:

- `quarto::quarto_render()`
- `shiny::addResourcePath()`
- Un iframe HTML all'interno dell'interfaccia Shiny.

Flusso previsto:

1. Shiny genera temporaneamente il documento Quarto.
2. Quarto produce il relativo HTML.
3. Shiny rende disponibile l'HTML attraverso il proprio server.
4. L'amministratore visualizza l'anteprima.
5. La pubblicazione avviene soltanto dopo conferma.

Questa soluzione permette di utilizzare lo stesso motore di rendering del sito definitivo.

**Accorgimenti:**
- Utilizzare directory temporanee separate per le sessioni.
- Non eseguire il rendering a ogni modifica di un campo.
- Prevedere un pulsante esplicito per aggiornare l'anteprima.
- Verificare che tema, CSS, risorse e componenti Quarto siano correttamente riprodotti.
- Gestire la pulizia delle directory temporanee.

`quarto::quarto_preview()` è un'alternativa disponibile, ma meno interessante per un'applicazione Shiny distribuita, perché richiede la gestione di server e processi di anteprima.

---

## 5. Persistenza dei dati e integrazione GitHub

Non è previsto l'utilizzo di un database tradizionale.

Il repository GitHub costituirà l'archivio persistente dell'applicazione.

### Formato dei metadati

**Decisione ancora aperta.**

Sono state considerate diverse possibilità:

- CSV.
- JSON.
- YAML.
- RDS.
- Excel.

Dato il volume presumibilmente ridotto dei contenuti, le differenze prestazionali sono trascurabili.

La scelta dovrà privilegiare semplicità, manutenibilità e facilità di integrazione.

### Possibile archivio centralizzato

Una soluzione consiste nel mantenere un unico file contenente i metadati di tutte le pillole.

Campi indicativi:

- `id`
- `title`
- `description`
- `category`
- `video_url`
- `quiz_url`
- `status`
- `created_at`
- `updated_at`

Le trascrizioni potrebbero essere conservate separatamente, soprattutto se lunghe.

### Alternativa: un file per pillola

Un'altra possibilità è conservare i metadati di ogni pillola in un file dedicato.

Questa soluzione favorisce:
- Modifiche indipendenti.
- Cronologia Git più granulare.
- Minori conflitti tra amministratori.

La scelta tra archivio centralizzato e file individuali non è ancora stata effettuata.

### Generazione delle pagine

Una possibilità particolarmente interessante consiste nel conservare soltanto i dati sorgente nel repository e generare automaticamente i documenti `.qmd` durante il workflow GitHub Actions.

Uno script R potrebbe:

1. Leggere i metadati.
2. Identificare le pillole da pubblicare.
3. Generare i documenti a partire da un template.
4. Avviare il rendering Quarto.

Questo permetterebbe di modificare centralmente il layout di tutte le pillole.

### Integrazione con GitHub

Si propone di utilizzare le API REST di GitHub, tramite il pacchetto R `httr2`.

Per creare o aggiornare file è disponibile l'endpoint:

`PUT /repos/{owner}/{repo}/contents/{path}`

Questo approccio evita di dover mantenere una copia locale del repository sul server Shiny.

### Modifiche concorrenti

Nel caso di un archivio centralizzato, è necessario evitare sovrascritture accidentali.

L'API GitHub utilizza lo SHA del file per gli aggiornamenti.

In presenza di modifiche concorrenti, Shiny dovrà rilevare il conflitto, recuperare lo stato aggiornato e richiedere o effettuare una riconciliazione appropriata.

Per un numero limitato di amministratori, non si prevede la necessità di sistemi più complessi.

---

## 6. Video: YouTube

YouTube è stato individuato come soluzione naturale per l'hosting dei video.

### MVP

L'amministratore:

1. Carica manualmente il video su YouTube.
2. Ottiene l'URL.
3. Inserisce l'URL nell'editor Shiny.
4. Il sito Quarto incorpora il player YouTube.

### Evoluzione possibile

Integrare l'API YouTube direttamente nell'applicazione Shiny.

Questo permetterebbe di:
- Caricare video.
- Impostare titolo e descrizione.
- Configurare la visibilità.
- Recuperare l'identificativo del video.
- Associare automaticamente il video alla pillola.

Questa funzionalità è considerata opzionale e non necessaria per l'MVP.

---

## 7. Trascrizione automatica

La trascrizione rappresenta una componente ancora da definire.

L'obiettivo è generare automaticamente il testo del video e consentire all'amministratore di correggerlo prima della pubblicazione.

### Alternativa A: trascrizione automatica YouTube

YouTube genera automaticamente sottotitoli per numerose lingue, incluso l'italiano.

Possibile workflow:

1. Caricamento del video su YouTube.
2. Generazione automatica dei sottotitoli.
3. Recupero della trascrizione.
4. Revisione nell'interfaccia Shiny.
5. Salvataggio nel repository.

**Problema da approfondire:** l'accessibilità delle tracce generate automaticamente attraverso YouTube Data API.

Le API `captions.list` e `captions.download` esistono, ma non è stato verificato che permettano di recuperare affidabilmente le tracce automatiche del proprio canale.

Non bisogna quindi considerare questa integrazione già risolta.

Per l'MVP è possibile prevedere il download manuale dei sottotitoli da YouTube Studio e il successivo caricamento in Shiny.

### Alternativa B: API speech-to-text

Servizi da valutare:

**OpenAI Audio API**
- Trascrizione di file audio.
- Integrazione tramite richieste HTTP.
- Necessità di gestire limiti di caricamento e costi.

**Azure AI Speech**
- Trascrizione rapida.
- Trascrizione asincrona.
- Possibilità di ottenere risultati strutturati e timestamp.
- Integrazione con l'ecosistema Azure.

Entrambe le soluzioni richiedono una valutazione dei costi e della gestione dei file audio.

### Alternativa C: trascrizione locale

Possibile utilizzo di Whisper attraverso implementazioni locali, ad esempio `whisper.cpp`.

Vantaggi:
- Nessun costo per singola richiesta API.
- Controllo diretto sull'elaborazione.

Svantaggi:
- Dipendenza dalle risorse hardware.
- Installazione e manutenzione.
- Maggiore complessità operativa.

### Interfaccia di revisione

Indipendentemente dal motore utilizzato, Shiny dovrebbe consentire di:

1. Acquisire la trascrizione.
2. Visualizzarla.
3. Modificarla.
4. Correggere errori e punteggiatura.
5. Confermarla.
6. Salvarla nel repository.

### Formato della trascrizione

**Decisione ancora aperta.**

Due possibilità:

**Trascrizione testuale semplice**
- Markdown.
- Suddivisione in paragrafi.
- Visualizzazione come testo leggibile.

**Trascrizione sincronizzata**
- Formato SRT o VTT.
- Timestamp associati al testo.
- Possibilità di navigare nel video selezionando un passaggio.

La seconda opzione richiede una maggiore integrazione con il player YouTube.

Per l'MVP è ragionevole partire dal testo semplice, senza precludere l'evoluzione verso trascrizioni sincronizzate.

---

## 8. Quiz: Microsoft Forms

La costruzione dei quiz viene delegata a Microsoft Forms.

Questa scelta evita di sviluppare un editor di domande personalizzato.

### Funzionalità

Microsoft Forms permette di creare:
- Domande a scelta multipla.
- Domande con risposte corrette.
- Punteggi.
- Feedback.
- Test autovalutativi.

I quiz possono essere incorporati nelle pagine web.

### Workflow

1. L'amministratore crea il quiz in Microsoft Forms.
2. Configura l'accesso pubblico.
3. Copia il collegamento di incorporamento.
4. Inserisce il collegamento in Shiny.
5. Quarto incorpora il quiz nella pagina.

### Persistenza dei risultati

Non è richiesto un archivio applicativo dei risultati.

Occorre tuttavia ricordare che Microsoft Forms conserva le risposte inviate secondo le proprie modalità di funzionamento.

Questo comportamento è distinto dalla persistenza dell'applicazione e dovrà essere valutato anche sotto il profilo della minimizzazione dei dati.

### Evoluzione futura

È stata ipotizzata la generazione assistita dei quiz tramite IA, a partire dalla trascrizione del video.

Il sistema potrebbe proporre:
- Domande.
- Risposte alternative.
- Risposte corrette.
- Spiegazioni.

L'amministratore manterrebbe il controllo sulla revisione.

**Questa funzionalità è esplicitamente rinviata a una fase futura e non deve essere inclusa nell'MVP.**

---

## 9. Workflow GitHub Actions

Il workflow di pubblicazione dovrà essere attivato dalle modifiche al repository.

Responsabilità principali:

1. Preparazione dell'ambiente R e Quarto.
2. Installazione delle dipendenze necessarie.
3. Lettura dei contenuti.
4. Eventuale generazione dei documenti `.qmd`.
5. Rendering del sito Quarto.
6. Distribuzione su GitHub Pages.

### Gestione degli errori

È opportuno distinguere:

- Salvataggio dei contenuti riuscito.
- Workflow di generazione avviato.
- Rendering completato.
- Pubblicazione effettivamente riuscita.

Un commit riuscito non garantisce che il sito sia stato aggiornato correttamente.

Per l'MVP è sufficiente informare l'amministratore che il salvataggio è avvenuto e che la pubblicazione richiederà un breve intervallo.

In futuro si potrà integrare lo stato dei workflow GitHub nell'interfaccia Shiny.

---

## 10. Proposta di implementazione incrementale

### Fase 1: prototipo tecnico

Obiettivo: verificare la fattibilità dell'architettura.

Realizzare:

- Un progetto Quarto minimale.
- Una pagina di catalogo.
- Una pillola di esempio.
- Un video YouTube incorporato.
- Una trascrizione statica.
- Un quiz Microsoft Forms incorporato.
- Un workflow GitHub Actions.
- Pubblicazione su GitHub Pages.

Non è ancora necessario sviluppare Shiny.

**Criterio di completamento:** il sito pubblico presenta correttamente una pillola formativa completa.

### Fase 2: CMS Shiny minimale

Realizzare:

- Autenticazione Microsoft.
- Lettura dei metadati dal repository.
- Elenco delle pillole.
- Form per creare una pillola.
- Form per modificare una pillola.
- Salvataggio tramite GitHub API.
- Attivazione automatica della pubblicazione.

**Criterio di completamento:** un amministratore può pubblicare una nuova pillola senza modificare manualmente file o utilizzare Git.

### Fase 3: anteprima e gestione editoriale

Aggiungere:

- Anteprima HTML tramite Quarto.
- Gestione delle bozze.
- Modifica dello stato di pubblicazione.
- Validazione degli input.
- Gestione degli errori.
- Eventuale visualizzazione dello stato di pubblicazione.

### Fase 4: gestione delle trascrizioni

Aggiungere:

- Importazione di trascrizioni.
- Editor testuale.
- Correzione.
- Salvataggio.
- Eventuale integrazione con un servizio automatico speech-to-text.

La scelta del motore di trascrizione può essere effettuata dopo aver verificato le possibilità offerte da YouTube.

### Fase 5: evoluzioni opzionali

Possibili sviluppi successivi:

- Upload dei video direttamente da Shiny a YouTube.
- Trascrizione automatica completamente integrata.
- Trascrizioni sincronizzate con il video.
- Editor Markdown visuale.
- Gestione avanzata dei contenuti.
- Generazione assistita dei quiz tramite IA.
- Miglioramento dell'interfaccia amministrativa.

---

## 11. Decisioni ancora aperte

| Questione | Alternative |
|---|---|
| Formato dei metadati | JSON, CSV, YAML, RDS, Excel |
| Organizzazione dei dati | Archivio centralizzato o file per pillola |
| Generazione delle pagine | Documenti `.qmd` persistenti o generati durante la build |
| Hosting di Shiny | Da definire |
| Autorizzazioni GitHub | GitHub App o altra autenticazione appropriata |
| Motore di trascrizione | YouTube, OpenAI, Azure, locale |
| Formato trascrizione | Markdown oppure SRT/VTT |
| Anteprima | Rendering della singola pagina o del progetto Quarto |
| Gestione delle bozze | Metadati Quarto e logica di pubblicazione |
| Gestione dei conflitti | Rilevamento SHA e riconciliazione |
| Organizzazione dei quiz | Proprietà individuale o gestione condivisa |

Queste decisioni non devono necessariamente essere risolte tutte prima di sviluppare il prototipo.

---

## 12. Principi da rispettare durante lo sviluppo

1. **Semplicità:** evitare componenti che non risolvono un requisito concreto.
2. **Separazione delle responsabilità:** Shiny amministra, Quarto presenta, GitHub conserva.
3. **Persistenza tramite Git:** evitare database aggiuntivi finché non emergono esigenze reali.
4. **Riutilizzo:** sfruttare YouTube e Microsoft Forms anziché ricostruirne le funzionalità.
5. **Template condivisi:** evitare la duplicazione del codice di presentazione.
6. **Gestione incrementale:** realizzare prima il percorso minimo di pubblicazione.
7. **Interfaccia non tecnica:** nascondere agli amministratori i dettagli di Git, Markdown e Quarto.
8. **Controllo editoriale:** le trascrizioni generate automaticamente devono poter essere revisionate.
9. **Sicurezza:** autenticazione privata, credenziali protette e autorizzazioni minime.
10. **Manutenibilità:** privilegiare formati e convenzioni semplici, documentati e facilmente modificabili.

## 13. Indicazioni per l'agente IA

L'obiettivo immediato non è sviluppare l'intera piattaforma, ma definire e realizzare progressivamente un prototipo funzionante.

L'agente dovrebbe:

1. Esaminare l'architettura proposta e segnalare eventuali problemi tecnici concreti.
2. Verificare le integrazioni prima di implementarle.
3. Evitare di introdurre database, framework o servizi non necessari.
4. Privilegiare codice R semplice, leggibile e modulare.
5. Utilizzare preferibilmente `httr2` per le API HTTP e il tidyverse per la manipolazione dei dati.
6. Separare chiaramente il codice Shiny dalla logica di generazione Quarto.
7. Non implementare anticipatamente le funzionalità opzionali.
8. Mantenere aperte le decisioni architetturali non ancora prese.
9. Proporre soluzioni che permettano di partire con un MVP e aggiungere funzionalità senza riscrivere l'intero progetto.

**Risultato desiderato:** una piattaforma pubblica di pillole formative, generata staticamente con Quarto, amministrabile attraverso una semplice applicazione Shiny e pubblicata automaticamente tramite GitHub.
