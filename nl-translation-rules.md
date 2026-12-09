# Handleiding voor Nederlandse Vertalingen van DatoCMS

Deze handleiding definieert de regels om consistentie te waarborgen in de Nederlandse vertalingen van de DatoCMS-interface.

## Regels voor Productteksten

De Engelse brontekst volgt de regels voor productteksten in de root-`AGENTS.md` van de repository ("Words of the UI"). De vertaling houdt dezelfde rustige toon:

- **Nooit uitroeptekens**, ook niet in foutmeldingen, succesmeldingen en welkomstteksten. Nooit "Sorry", "Oeps" of emoticons.
- **Nooit "succesvol"** (of "met succes"): de verleden tijd zegt al dat het gelukt is.
- **Succes**: ding + voltooid deelwoord + punt ("Record opgeslagen.").
- **Fout**: "Kan ... niet ..." + de volgende stap ("Kan het record niet opslaan. Probeer het opnieuw.").
- **Bevestiging**: titel met "?", tekst die het gevolg noemt, knop "Ja, + werkwoord" ("Ja, verwijderen").
- **"Alsjeblieft"** alleen voor een echte gunst. Een instructie begint met het werkwoord ("Selecteer een model.").
- **Berichten zijn volledige zinnen die eindigen met een punt**. Titels, knoppen en labels hebben geen punt.
- **Het teken "…"**, nooit drie puntjes "...".

## Basisregels

- **Informeel "je/jij"** door de hele interface (nooit "u")
- **Technische termen in het Engels houden**: build, build trigger, deploy, webhook, adapter, schema, hook, payload, token, plugin, API, SEO, URL, asset
- **"Asset"** blijft **altijd** in het Engels (niet vertalen als "bestand" of "media")
- **"Save"** vertalen als **"Opslaan"** (nooit "Bewaren")
- **Geen spatie voor leestekens** `?`, `:`, `;` (dit is correct Nederlands, anders dan Frans)
- **Mannelijk standaard**: wanneer het geslacht niet duidelijk is, gebruik mannelijk ("Aangemaakt" niet "Aangemaakt(e)")

## Geïnterpoleerde Zelfstandige Naamwoorden (BELANGRIJK)

Een placeholder met een naam die de klant heeft gekozen — model, blok, veld, environment, datatype — heeft geen voorspelbaar geslacht (de/het) en geen voorspelbaar meervoud. **Geen enkel woord in de zin mag ermee congrueren.**

Concreet: heet een model "Galerij", dan levert `Nieuw {itemType}` de knop "Nieuw Galerij" op in plaats van "Nieuwe galerij". Bijvoeglijke naamwoorden buigen mee met de/het, dus één vorm kan nooit voor alle modelnamen kloppen.

### Veilige patronen

| Patroon                                                                        | Voorbeeld                          | Sleutel                                   |
| ------------------------------------------------------------------------------ | ---------------------------------- | ----------------------------------------- |
| **Werkwoord + kaal object** (geen lidwoord, geen bijvoeglijk naamwoord)         | {name} toevoegen                   | `newItem.title`                           |
| **Ankerwoord** (een woord dat wij kiezen: record, model, blok, waarde)          | Ga naar model {model_api_key}      | `item.gotoModel`                          |
| **Aanhalingstekens of code-stijl** voor API-keys en identifiers                 | Menu-item "{name}" verwijderen     | `messages.confirm.destroyMenuItem.title` |

**Het ankerwoord is de truc**: zodra de zin een woord bevat dat *wij* gekozen hebben, congrueert alles daarmee en staat de placeholder er als kale bijstelling naast. "record", "model" en "blok" zijn het-woorden, dus "Nieuw record {model_api_key} aanmaken" klopt altijd.

### Nooit

| ❌ Fout                          | Waarom                                                    | ✅ Goed                                      |
| ------------------------------- | --------------------------------------------------------- | ------------------------------------------- |
| Nieuw {itemType}                | bijvoeglijk naamwoord vóór de placeholder                 | {itemType} toevoegen                        |
| Nieuw {model_api_key} aanmaken  | bijvoeglijk naamwoord vóór de placeholder                 | Nieuw record {model_api_key} aanmaken       |
| {inputTypeName}s                | meervoud met aangeplakte -s ("teksts" in plaats van "teksten") | waarden van het type {inputTypeName}   |
| Voeg {name} records toe         | samenstelling zonder koppelteken                          | Voeg {name}-records toe                     |

**Koppelteken**: staat een placeholder in een samenstelling, dan hoort er een koppelteken tussen: `{name}-records`, `{env}-site`.

**Let op**: `een` buigt niet, dus "Voer een {inputTypeName} in" is grammaticaal veilig. We gebruiken het ankerwoord daar toch, zodat enkelvoud en meervoud dezelfde bouw hebben.

## Regels voor Verduidelijking

### Collection (BELANGRIJK)

Het Engelse "collection" betekent twee verschillende dingen. Gebruik in het Nederlands twee verschillende woorden.

| Engels                                                       | ✅ Correct                                     |
| ------------------------------------------------------------ | --------------------------------------------- |
| lijst van records (de pagina met de records van een model, "list") | lijst ("Terug naar de lijst", "Positie in de lijst") |
| collection van assets (een map van de Media-galerij)         | collectie ("Verplaatsen naar collectie", "Asset-collectie") |

### Bijgewerkt vs Geüpdatet (BELANGRIJK)

Gebruik **altijd** "bijgewerkt" of "bijwerken". Vermijd de anglicismen "geüpdatet", "geupdate" of "updaten".

| ✅ Correct               | ❌ Fout                |
| ----------------------- | --------------------- |
| Item bijgewerkt         | Item geüpdatet        |
| Item bijwerken mislukt  | Item updaten mislukt  |
| Bijgewerkt op           | Geüpdatet op          |
| Filter bijwerken        | Filter updaten        |

### Inconsistenties om te Corrigeren

De huidige vertalingen bevatten inconsistenties die gecorrigeerd moeten worden:

| Huidige (Fout)              | Correcte Vertaling        |
| --------------------------- | ------------------------- |
| `Item updaten mislukt`      | `Item bijwerken mislukt`  |
| `Menu-items geupdate`       | `Menu-items bijgewerkt`   |
| `Geupdate content`          | `Bijgewerkte content`     |
| `gallerij` (meerdere keren) | `galerij` (één l)         |

### Depubliceren (Unpublish)

In het Nederlands gebruiken we **"depubliceren"** (werkwoord) en **"depublicatie"** (zelfstandig naamwoord):

| Engels                   | Nederlands            |
| ------------------------ | --------------------- |
| Unpublish                | Depubliceren          |
| Unpublishing             | Depublicatie          |
| Could not unpublish      | Kan niet depubliceren. Probeer het opnieuw. |
| Unpublished              | Gedepubliceerd        |

### Titels van Bevestigingsdialogen

Voor titels van dialoogvensters die bevestiging vragen, gebruik de **infinitief** met vraagteken:

| Type                | Voorbeeld             |
| ------------------- | --------------------- |
| Bevestigingsdialoog | Item verwijderen?     |
| Bevestigingsdialoog | Versie herstellen?    |
| Bevestigingsdialoog | Publicatie annuleren? |

De **tekst** van de dialoog noemt het gevolg, in een volledige zin met punt ("Het record wordt definitief verwijderd. Dit kan niet ongedaan worden gemaakt."). De **bevestigingsknop** is "Ja, + werkwoord" ("Ja, verwijderen").

Voor **actieknoppen**, gebruik de **infinitief**:

| Type | Voorbeeld    |
| ---- | ------------ |
| Knop | Verwijderen  |
| Knop | Depubliceren |
| Knop | Opslaan      |

### Heading vs Titel

- **"Heading"** (H1-H6 in teksteditor) → **"Heading"** (Heading 1, Heading 2, etc.) — we behouden de Engelse term omdat dit de standaard HTML-terminologie is die ontwikkelaars kennen.
- **"Title"** (titelveld, paginatitel) → **"Titel"**

| Engels      | Nederlands  |
| ----------- | ----------- |
| Heading 1   | Heading 1   |
| Heading 2   | Heading 2   |
| Title field | Titelveld   |
| Page title  | Paginatitel |

### Leestekens in Berichten

| Type bericht                  | Leesteken        | Voorbeeld                                          |
| ----------------------------- | ---------------- | -------------------------------------------------- |
| **Fout/Mislukt**              | Punt `.`         | Kan het record niet opslaan. Probeer het opnieuw.  |
| **Succes**                    | Punt `.`         | Record opgeslagen.                                 |
| **Beschrijving/Info**         | Punt `.`         | Dit veld is verplicht.                             |
| **Titel, knop, UI-label**     | Geen             | Record opslaan                                     |

**Hoofdregel**: **nooit** een uitroepteken `!`. Berichten zijn volledige zinnen met een punt; titels, knoppen en labels hebben geen punt. Nooit "succesvol": het voltooid deelwoord is genoeg.

### Patronen voor Foutmeldingen

Gebruik **consistent** het patroon "Kan ... niet ...." gevolgd door de volgende stap:

| ✅ Correct                                           | ❌ Fout                 |
| --------------------------------------------------- | ----------------------- |
| Kan het record niet opslaan. Probeer het opnieuw.   | Fout bij opslaan        |
| Kan het record niet verwijderen. Probeer het opnieuw. | Error: item verwijderen |
| Kan het bestand niet uploaden. Probeer het opnieuw. | Upload gefaald          |

"Probeer het opnieuw." is alleen de volgende stap bij een storing die kan overgaan (netwerk, conflict). Moet de persoon zelf iets aanpassen, zeg dan wat. Een foutmelding geeft de gebruiker niet de schuld.

### Uitvouwen/Invouwen

- **"Expand"** → **"Uitvouwen"** of **"Uitklappen"**
- **"Collapse"** → **"Invouwen"** of **"Inklappen"**

| Engels       | Nederlands      |
| ------------ | --------------- |
| Expand       | Uitvouwen       |
| Expand all   | Alles uitvouwen |
| Collapse     | Invouwen        |
| Collapse all | Alles invouwen  |

### Record (BELANGRIJK)

Gebruik **altijd** "record" voor content-eenheden, in zowel gebruikersgerichte als technische contexten. Gebruik **nooit** "item" als vertaling van "record".

| Engels            | Nederlands            |
| ----------------- | --------------------- |
| Record            | Record                |
| Create new record | Nieuw record aanmaken |
| No records found  | Geen records gevonden |

### Galerij (BELANGRIJK)

Het Nederlandse woord "galerij" wordt geschreven met **één l**:

| ✅ Correct     | ❌ Fout         |
| ------------- | -------------- |
| Media-galerij | Media-gallerij |
| Uit galerij   | Uit gallerij   |

### Plannen / Geplande publicatie (BELANGRIJK)

Voor publicaties en depublicaties die in de tijd worden uitgesteld, gebruik **altijd** één consistente woordfamilie:

- **werkwoord** ("to schedule") → **inplannen** / **ingepland**
- **bijvoeglijk naamwoord** ("scheduled") → **gepland** / **geplande**
- **zelfstandig naamwoord** ("a schedule", de geplande regel) → **planning** (samenstelling: **publicatieplanning**)

Verboden concurrerende varianten: gebruik **nooit** "schema" als vertaling van "schedule" (reserveer "schema" voor het DatoCMS-schemabegrip), en gebruik **nooit** kale "plannen" zonder voorvoegsel. Vertaal "scheduled" **nooit** als "automatisch" of "toekomstig".

Eén "planning" (de enkele uitgestelde regel) dekt **zowel** publicatie **als** depublicatie: generieke titels mogen niet uitgaan van een publicatie-only context.

| Engels                  | ✅ Correct                  | ❌ Fout                            |
| ----------------------- | -------------------------- | --------------------------------- |
| To schedule (werkwoord) | Inplannen / ingepland      | Schema instellen, plannen         |
| Scheduled (bijv. nw.)   | Gepland / geplande         | Automatisch, toekomstig           |
| Schedule (de planning)  | Planning / publicatieplanning | Schema                         |
| Set schedule            | Planning instellen         | Schema instellen                  |
| Add new schedule        | Nieuwe planning toevoegen  | Nieuw schema toevoegen            |
| Scheduled publishing at | Geplande publicatie op     | Publicatie gepland op             |
| Scheduled unpublishing at | Geplande depublicatie op | Automatische depublicatie op      |

**Een planning annuleren**: gebruik overal **hetzelfde werkwoord** ("annuleren"), zodat de bevestigingsdialoog, de succesmelding en de foutmelding hetzelfde werkwoord delen. Spiegeluitzonderingen: de generieke knop "Annuleren"; en "stop automatisch publiceren/depubliceren" daar waar het Engels echt "stop automatic" zegt.

| Engels                                  | ✅ Correct                            |
| --------------------------------------- | ------------------------------------ |
| Cancel scheduled publication?           | Geplande publicatie annuleren?       |
| Scheduled publication canceled.         | Geplande publicatie geannuleerd.     |
| Could not cancel scheduled publication. | Kan de geplande publicatie niet annuleren. Probeer het opnieuw. |
| Yes, stop automatic publication         | Ja, stop automatisch publiceren      |

### Recordstatussen (BELANGRIJK)

De recordstatuslabels volgen het Engels **letterlijk** (niet interpreteren). Let op: "Not published" wordt **"Niet gepubliceerd"** en mag **nooit** "Concept" worden. De glossariumregel "Draft → Concept" geldt alleen voor de korte status-badge ("Draft" → "Concept"); het volledige statuslabel blijft "Niet gepubliceerd".

| Engels                        | Nederlands                                  |
| ----------------------------- | ------------------------------------------- |
| Published                     | Gepubliceerd                                |
| Published (unsaved changes)   | Gepubliceerd (niet-opgeslagen wijzigingen)  |
| Not published                 | Niet gepubliceerd (NIET "Concept")          |
| Not published (unsaved changes) | Niet gepubliceerd (niet-opgeslagen wijzigingen) |
| Unpublished changes           | Niet-gepubliceerde wijzigingen              |
| New record                    | Nieuw record                                |
| New record (unsaved changes)  | Nieuw record (niet-opgeslagen wijzigingen)  |

Voor "Unpublished changes" bestaat drift in de huidige vertalingen: gebruik consistent **"Niet-gepubliceerde wijzigingen"** (de meest voorkomende variant) en vermijd "Ongepubliceerde wijzigingen".

## Wat Natuurlijk Aanvoelt in een Nederlands SaaS-product

### Toon en Stijl

1. **Informeel "je"**: Gebruik consistent "je" door de hele interface. Dit is de standaard voor moderne SaaS-producten.

2. **Directe berichten**: Geef voorkeur aan korte, duidelijke formuleringen:
   - ✅ "Record aangemaakt."
   - ❌ "Het record dat je hebt aangemaakt is succesvol opgeslagen."

3. **Vermijd passief waar mogelijk**: Geef voorkeur aan actieve formuleringen:
   - ✅ "Kan het record niet opslaan. Probeer het opnieuw."
   - ❌ "Het record kon niet worden opgeslagen."

4. **Actiegerichte knoppen**: Gebruik werkwoorden voor knoppen:
   - ✅ "Opslaan", "Verwijderen", "Publiceren"
   - ❌ "Opslag", "Verwijdering", "Publicatie"

### Natuurlijke Formuleringen

| Engels                       | Natuurlijk Nederlands    |
| ---------------------------- | ------------------------ |
| Are you sure you want to…?   | Weet je zeker dat je…?   |
| Created                      | Aangemaakt               |
| Could not create             | Kan niet aanmaken. Probeer het opnieuw. |
| Please wait                  | Even geduld…             |
| Loading…                     | Laden…                   |
| No items found               | Geen items gevonden      |
| Something went wrong         | Er ging iets mis         |
| Try again                    | Probeer opnieuw          |
| Learn more                   | Meer informatie          |
| Get started                  | Aan de slag              |
| Sign in / Log in             | Inloggen                 |
| Sign out / Log out           | Uitloggen                |
| Sign up                      | Registreren              |

### Vermijd Onnodige Anglicismen

| ❌ Anglicisme | ✅ Correct Nederlands    |
| ------------ | ----------------------- |
| Uploaden     | Uploaden (geaccepteerd) |
| Deleten      | Verwijderen             |
| Saven        | Opslaan                 |
| Editen       | Bewerken                |
| Updaten      | Bijwerken               |

"Checken" is geaccepteerd als informeel alternatief voor "controleren" — het past bij de informele toon van de interface.

Maar behoud gevestigde technische termen: **API**, **webhook**, **token**, **plugin**, **build**, **deploy**, **asset**.

## Woordenlijst

```
"Add" → "Toevoegen"
"API Token" → "API-token"
"Asset" → "Asset" (niet vertalen)
"Block" → "Blok"
"Build" → "Build" (niet vertalen)
"Cancel" → "Annuleren"
"Check" → "Checken" of "Controleren"
"Collection" → "Collectie"
"Content" → "Content" of "Inhoud"
"Create" → "Aanmaken"
"Custom" → "Aangepast"
"Dashboard" → "Dashboard"
"DatoCMS Support" → "DatoCMS Support"
"Delete" → "Verwijderen"
"Deploy" → "Deployen" / "Deployment"
"Draft" → "Concept"
"Duplicate" → "Dupliceren"
"Edit" → "Bewerken"
"Editor" → "Editor"
"Environment" → "Environment" (niet vertalen)
"Error" → "Fout"
"Field" → "Veld"
"File" → "Bestand"
"Filter" → "Filter"
"Folder" → "Map"
"Gallery" → "Galerij" (één l!)
"Heading" → "Heading" (niet vertalen)
"Image" → "Afbeelding"
"Information" → "Informatie"
"Item" → "Record" (voor content-eenheden; "menu-item" blijft "menu-item")
"Locale" → "Taal" of "Lokalisatie"
"Media Area" → "Media-galerij"
"Menu item" → "Menu-item"
"Model" → "Model"
"Permissions" → "Rechten" of "Permissies"
"Plugin" → "Plugin" (niet vertalen)
"Preview" → "Voorbeeld"
"Private" → "Privé"
"Project" → "Project"
"Publish" → "Publiceren"
"Record" → "Record"
"Remove" → "Verwijderen"
"Role" → "Rol"
"Save" → "Opslaan" (nooit "Bewaren")
"Schema" → "Schema"
"Search" → "Zoeken"
"Selected" → "Geselecteerd"
"Settings" → "Instellingen"
"Sidebar" → "Zijbalk"
"Success" → "Gelukt" (als label; nooit "succesvol" in een bericht)
"Tag" → "Tag" (niet vertalen)
"Title" → "Titel"
"Token" → "Token" (niet vertalen)
"Unpublish" → "Depubliceren"
"Update" → "Bijwerken" (NIET "updaten")
"Upload" → "Uploaden"
"User" → "Gebruiker"
"Webhook" → "Webhook" (niet vertalen)
```