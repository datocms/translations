# Guida alla Traduzione Italiana di DatoCMS

Questa guida definisce le regole per garantire coerenza nelle traduzioni italiane dell'interfaccia DatoCMS.

## Regole del Copy di Prodotto

Il testo inglese segue le regole del copy di prodotto nel root `AGENTS.md` del repository ("Words of the UI"). La traduzione mantiene lo stesso tono calmo:

- **Mai punti esclamativi**, nemmeno negli errori, nei successi e nei messaggi di benvenuto. Mai "Scusa", "Ops" o emoticon.
- **Mai "con successo"** (né "correttamente" o simili): il participio passato dice già che ha funzionato.
- **Successo**: cosa + participio passato + punto ("Record salvato.").
- **Errore**: "Non è stato possibile + infinito." + il passo successivo ("Non è stato possibile salvare il record. Riprova.").
- **Conferma**: titolo con "?", corpo che dice la conseguenza, pulsante "Sì, + verbo" ("Sì, elimina").
- **"per favore"** solo per un vero favore. Un'istruzione inizia con il verbo ("Seleziona un modello.").
- **I messaggi sono frasi complete e finiscono con un punto**. Titoli, pulsanti ed etichette non hanno il punto.
- **Il carattere "…"**, mai tre punti "...".

## Regole Fondamentali

- **Informal "tu"** throughout (mai "Lei" o "Voi")
- **Technical terms stay in English** (build, build trigger, deploy, webhook, adapter, schema, hook, payload, environment)
- **Past participles agree with noun gender** ("creata" for singular feminine, "create" for plural)
- **"per favore"** sempre due parole (mai "perfavore"), e solo per un vero favore
- **Elisione obbligatoria** prima di vocale: "l'asset", "l'environment"
- **"scraping"** è maschile → "completato", non "completata"

## Linguaggio Senza Genere (IMPORTANTE)

Quando il testo si rivolge all'**utente** (di cui non conosciamo il genere), evitare aggettivi e participi passati che richiedono accordo di genere. Riformulare con costruzioni verbali neutre.

| ✅ Corretto (senza genere)         | ❌ Sbagliato (con genere)        |
| --------------------------------- | ------------------------------- |
| Vuoi davvero eliminare…?          | Sei sicuro di voler eliminare…? |
| Iniziamo. / Tutto pronto.         | Benvenuto                       |
| Conferma di voler procedere       | Sei certo di voler procedere    |
| Devi effettuare l'accesso         | Devi essere loggato             |

**Strategie**:

- Preferire forme verbali: "Vuoi…?", "Confermi…?", "Devi…" invece di "Sei sicuro/pronto/connesso".
- Per i messaggi di benvenuto evitare "Benvenuto/Benvenuta": preferire forme neutre e naturali senza punto esclamativo, come "Iniziamo.", "Tutto pronto.", "Buon lavoro.", "Ci siamo.". "Ti diamo il benvenuto." è corretto ma più formale.
- Riformulare attorno all'azione, non allo stato dell'utente.

**Importante**: questa regola vale per **qualsiasi persona di cui non conosciamo il genere**, non solo per chi legge ma anche per una terza persona (chi ha modificato un record, chi è stato invitato al progetto). I participi e gli aggettivi riferiti a **oggetti** (record, asset, environment) mantengono invece il normale accordo di genere grammaticale (vedi "Past participles agree with noun gender").

## Nomi Interpolati (IMPORTANTE)

Un placeholder che contiene un nome deciso dal cliente — un modello, un blocco, un campo, un environment, un tipo di dato — non ha genere, numero o forma prevedibili. **Nessuna parola della frase deve accordarsi con lui.**

Il problema è concreto: se il cliente chiama un modello "Galleria", la stringa `Nuovo {itemType}` produce "Nuovo Galleria".

### Pattern sicuri

| Pattern                                                                        | Esempio                            | Chiave                                    |
| ------------------------------------------------------------------------------ | ---------------------------------- | ----------------------------------------- |
| **Verbo + oggetto nudo** (niente articolo, niente aggettivo)                    | Aggiungi {name}                    | `newItem.title`                           |
| **Nome di ancoraggio** (un sostantivo scelto da noi: record, modello, blocco, valore) | Vai al modello {model_api_key}     | `item.gotoModel`                          |
| **Virgolette o code style** per API key e identificatori                        | Eliminare la voce di menù "{name}"? | `messages.confirm.destroyMenuItem.title` |

**Il nome di ancoraggio è il trucco da ricordare**: una volta che la frase contiene un sostantivo scelto da noi, articoli, aggettivi e preposizioni articolate si accordano con quello, e il placeholder resta un'apposizione nuda accanto. `Vai al modello {model_api_key}` è la dimostrazione più pulita: "al" è legittimo perché si accorda con *modello*, non con il placeholder.

### Da non fare mai

| ❌ Sbagliato                                   | Perché                                   | ✅ Corretto                                                     |
| --------------------------------------------- | ---------------------------------------- | -------------------------------------------------------------- |
| Nuovo {itemType}                               | aggettivo prima del placeholder          | Aggiungi {itemType}                                             |
| Crea nuovo {model_api_key}                     | aggettivo prima del placeholder          | Crea un record {model_api_key}                                  |
| Inserisci un {inputTypeName}                   | articolo prima del placeholder           | Inserisci un valore di tipo {inputTypeName}                     |
| Inserisci {inputTypeName} separati da virgole  | participio accordato dopo il placeholder | Inserisci valori di tipo {inputTypeName} separati da virgole    |
| Passa a {environment}                          | resta nudo, senza ancoraggio                | Passa all'environment {environment}                             |

**Vale anche per le nostre stringhe**: `{inputTypeName}` arriva da `filter.fieldType.*`, quindi lo controlliamo noi, ma il genere cambia comunque da un tipo all'altro ("stringa" e "data" sono femminili, "booleano", "intero" e "stato" sono maschili). Nessun articolo funziona per tutti.

## Regole di Disambiguazione

### Unpublish/Unpublishing (IMPORTANTE)

Il termine resta **sempre** in inglese. L'articolo "l'" è **obbligatorio**:

| ✅ Corretto                    | ❌ Sbagliato             |
| ----------------------------- | ----------------------- |
| Effettua **l'unpublish**      | Effettua unpublish      |
| Effettua **l'unpublishing**   | Effettua unpublishing   |
| effettuare **l'unpublish** di | effettuare unpublish di |

**Mai tradurre** come "spubblicare", "rimuovere pubblicazione", o "convertire in bozza".

**Regola dello specchio (IMPORTANTE)**: il suffisso italiano segue **sempre** quello inglese, 1:1. Mai mischiare le due forme per la stessa stringa inglese.

- inglese `unpublish` (verbo) → **`l'unpublish`** ("Effettua l'unpublish", "effettuare l'unpublish di…", "Unpublish at a specific date" → "Effettua l'unpublish a una data…")
- inglese `unpublishing` (sostantivo/gerundio) → **`l'unpublishing`** ("Schedule unpublishing" → "Programma l'unpublishing", "Scheduled unpublishing" → "unpublishing programmato")

### Draft (IMPORTANTE)

Il termine **"draft"** resta **sempre** in inglese. **Mai tradurre** come "bozza".

| ✅ Corretto           | ❌ Sbagliato         |
| -------------------- | ------------------- |
| Draft creato         | Bozza creata        |
| draft non validi     | bozze non valide    |
| impostato come draft | impostato come bozza |
| modalità draft       | modalità bozza      |

**Genere**: maschile → "il draft", "i draft", "creato come draft"

### Collection (IMPORTANTE)

In inglese "collection" indica due cose diverse. In italiano usa due parole diverse, e mai "collezione".

| Inglese                                         | ✅ Corretto                                        |
| ----------------------------------------------- | ------------------------------------------------- |
| collection di record (l'elenco dei record di un modello) | elenco ("Torna all'elenco", "Elenco {name}") |
| collection di asset (una cartella della Media Area)      | raccolta ("Sposta in raccolta", "Raccolta asset") |

### Publish (IMPORTANTE)

A differenza di `unpublish`, **`publish` si traduce** con il verbo nativo italiano (l'asimmetria è voluta ed è corretta).

| Inglese                              | ✅ Corretto              |
| ------------------------------------ | ----------------------- |
| Publish / to publish                 | Pubblica / pubblicare   |
| Published (stato)                    | Pubblicato              |
| publication, publishing (sostantivo) | pubblicazione           |
| Unpublished changes                  | Modifiche non pubblicate |

### Schedule / Scheduling (IMPORTANTE)

Per pubblicazioni e unpublishing differiti nel tempo, usare **sempre** la famiglia **programmare / programmato / programma**. **Vietati**: `pianificare`/`pianificazione`, `schedulare`/`schedulazione`. **Mai** tradurre `scheduled` come "automatica" o "futura".

| Inglese                   | ✅ Corretto                   | ❌ Sbagliato                             |
| ------------------------- | ---------------------------- | --------------------------------------- |
| to schedule (verbo)       | programmare                  | pianificare, schedulare                 |
| scheduled (aggettivo)     | programmato / programmata    | automatico/a, futuro/a, pianificato/a   |
| schedule (il piano)       | programma di pubblicazione   | pianificazione, schedulazione           |
| Add new schedule          | Programma una nuova azione   | Aggiungi nuova pianificazione, Programma pubblicazione futura |
| Scheduled publishing at   | Pubblicazione programmata il | Futura pubblicazione il                 |
| Scheduled unpublishing at | Unpublishing programmato il  | Futuro unpublishing il                  |

Una "schedule" (la singola regola differita) copre **sia publish che unpublish**: per i titoli generici non assumere mai il solo contesto di pubblicazione.

**Annullare una schedulazione**: `cancel` → **`annullare` / `annullata`** ovunque (titoli, toast di successo, errori), così il dialog di conferma e la toast finale usano lo stesso verbo. Eccezioni di mirroring: `Cancel` (bottone generico) → "Annulla"; `stop` (dove l'inglese lo usa davvero, es. "stop automatic publication") → "interrompi"; `automatic`/`automatically` → "automatico"/"automaticamente".

| Inglese                                | ✅ Corretto                                        |
| -------------------------------------- | ------------------------------------------------- |
| Cancel scheduled publication?          | Annullare la pubblicazione programmata?           |
| Scheduled publication … canceled.      | Pubblicazione programmata annullata.              |
| Could not cancel scheduled publication. | Non è stato possibile annullare la pubblicazione programmata. Riprova. |
| Yes, stop automatic publication        | Sì, interrompi la pubblicazione automatica        |

### Stati del Record

Gli stati seguono **letteralmente** l'inglese (non interpretare):

| Inglese                     | ✅ Corretto                         |
| --------------------------- | ---------------------------------- |
| Published                   | Pubblicato                         |
| Published (unsaved changes) | Pubblicato (modifiche non salvate) |
| Not published               | Non pubblicato                     |
| Unpublished changes         | Modifiche non pubblicate           |

Nota: `Not published` → **"Non pubblicato"** (non "Draft"); la regola "draft resta inglese" vale solo quando l'inglese dice davvero `draft`.

### Titoli delle Dialog di Conferma

Per i titoli delle dialog che chiedono conferma, usare l'**infinitivo** con punto interrogativo:

| Tipo               | Esempio                                    |
| ------------------ | ------------------------------------------ |
| Dialog di conferma | "Eliminare questo record?"                 |
| Dialog di conferma | "Ripristinare questa versione?"            |
| Dialog di conferma | "Effettuare l'unpublish dei record figli?" |

Il **corpo** della dialog dice la conseguenza, con una frase completa che finisce con il punto ("Il record verrà eliminato definitivamente. Questa azione non può essere annullata."). Il **pulsante** di conferma è "Sì, + verbo all'imperativo" ("Sì, elimina").

Per i **pulsanti di azione**, usare l'**imperativo**:

| Tipo     | Esempio                |
| -------- | ---------------------- |
| Pulsante | "Elimina"              |
| Pulsante | "Ripristina"           |
| Pulsante | "Effettua l'unpublish" |

### Heading vs Titolo

- **"Heading"** (H1-H6 in editor di testo) → **"Intestazione"**
- **"Title"** (campo titolo, titolo pagina) → **"Titolo"**

| Inglese     | Italiano        |
| ----------- | --------------- |
| Heading 1   | Intestazione H1 |
| Heading 2   | Intestazione H2 |
| Title field | Campo titolo    |
| Page title  | Titolo pagina   |

### Punteggiatura nei Messaggi

| Tipo di messaggio       | Punteggiatura         | Esempio                                                  |
| ----------------------- | --------------------- | -------------------------------------------------------- |
| **Errore/Fallimento**   | Punto `.`             | "Non è stato possibile salvare il record. Riprova."      |
| **Successo**            | Punto `.`             | "Record salvato."                                        |
| **Descrizione/Info**    | Punto `.`             | "Questo campo è obbligatorio."                           |
| **Titolo, pulsante, label UI** | Nessuna        | "Salva record"                                           |

**Regola generale**: **mai** il punto esclamativo `!`. I messaggi sono frasi complete che finiscono con il punto; titoli, pulsanti ed etichette non hanno il punto. Mai "con successo": il participio passato basta.

### Pattern per Messaggi di Errore

Usare **sempre** il pattern "Non è stato possibile + infinito." seguito dal passo successivo:

| ✅ Corretto                                         | ❌ Sbagliato            |
| -------------------------------------------------- | ---------------------- |
| Non è stato possibile salvare il record. Riprova.  | Impossibile salvare    |
| Non è stato possibile eliminare il record. Riprova. | Non posso eliminare   |
| Non è stato possibile caricare il file. Riprova.   | Errore nel caricamento |

"Riprova." è il passo successivo solo per un fallimento che può passare (rete, conflitto). Quando la persona deve cambiare qualcosa, dire cosa. L'errore non dà la colpa all'utente.

### Expand/Collapse (IMPORTANTE)

Per le azioni di espansione e compressione di elementi UI:

- **"Expand"** → **"Espandi"** (imperativo) / **"espandere"** (infinitivo)
- **"Collapse"** → **"Collassa"** (imperativo) / **"collassare"** (infinitivo)

| Inglese      | Italiano (imperativo) | Italiano (infinitivo) |
| ------------ | --------------------- | --------------------- |
| Expand       | Espandi               | espandere             |
| Expand all   | Espandi tutti         | espandere tutti       |
| Collapse     | Collassa              | collassare            |
| Collapse all | Collassa tutti        | collassare tutti      |

**Mai tradurre** "collapse" come "comprimi/comprimere" o "chiudi/chiudere".

### Liste (Bulleted/Numbered)

- **Bulleted list** → **Elenco puntato** (non "Lista a punti")
- **Numbered list** → **Elenco numerato** (non "Lista numerata")

### Environment (IMPORTANTE)

Il termine **"environment"** resta **sempre** in inglese. **Mai tradurre** come "ambiente" o "ambienti".

| ✅ Corretto             | ❌ Sbagliato         |
| ---------------------- | ------------------- |
| environment sandbox    | ambiente sandbox    |
| l'environment primario | l'ambiente primario |
| tutti gli environment  | tutti gli ambienti  |
| nessun environment     | nessun ambiente     |

**Genere**: maschile → "l'environment", "gli environment", "questo environment"

## Glossary

```
"Add" → "Aggiungi"
"Block" → "Blocco"
"Custom asset storage" → "Asset storage personalizzato"
"DatoCMS Support" → "Supporto DatoCMS"
"DatoCMS-hosted assets" → "Asset ospitati da DatoCMS"
"Delete asset collection" → "Elimina raccolta asset"
"direct download URL" → "URL di download diretto"
"dragging and dropping" → "trascinandoli"
"Editor's Preferences" → "Preferenze dell'editor"
"Environment fast-fork" → "Fast-fork dell'environment"
"Error reporter" → "Reporter di errori"
"Facebook video" → "video di Facebook"
"Field appearance plugin" → "Plugin di apparenza del campo"
"File type" → "Tipo di file"
"information" → "informazioni"
"internet connection" → "connessione a internet"
"item" → "record"
"locales" → "lingue"
"Menu item" → "Voce di menù"
"Permissions" → "Permessi"
"platform" → "piattaforma"
"private" → "privato"
"project" → "progetto"
"publicly accessible" → "accessibile pubblicamente"
"Read-only mode" → "Modalità di sola lettura"
"restricted" → "limitato"
"Rollbar Error ID" → "ID errore Rollbar"
"scheduled maintenance" → "manutenzione programmata"
"Sales team" → "Sales team"
"Selected" → "Selezionati"
"selected" → "selezionato"
"selector" → "selettore"
"sidebar" → "barra laterale"
"tags" → "tag"
"Upload endpoint" → "Endpoint di caricamento"
"User account" → "Account utente"
"video platform" → "piattaforma video"
"video provider" → "provider video"
"Vimeo URL" → "URL di Vimeo"
"YouTube URL" → "URL di YouTube"
```