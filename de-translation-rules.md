# Leitfaden für die deutsche Übersetzung von DatoCMS

Dieser Leitfaden definiert die Regeln für eine konsistente deutsche Übersetzung der DatoCMS-Oberfläche.

## Regeln für Produkttexte

Der englische Quelltext folgt den Regeln für Produkttexte in der `AGENTS.md` im Stammverzeichnis des Repositorys ("Words of the UI"). Die Übersetzung behält denselben ruhigen Ton:

- **Keine Ausrufezeichen**, niemals. Kein "Sorry", kein "Ups", keine Emoticons.
- **Kein "erfolgreich"** und keine Entsprechung. Die Vergangenheitsform sagt schon, dass es geklappt hat: "Datensatz gespeichert."
- **Erfolg**: Sache + Partizip mit Punkt ("Datensatz gespeichert.").
- **Fehler**: "konnte nicht + Infinitiv." Dann der nächste Schritt ("Der Datensatz konnte nicht gespeichert werden. Versuche es erneut.").
- **Bestätigung**: Der Titel endet mit "?", der Text nennt die Folge, die Schaltfläche lautet "Ja, + Verb" ("Ja, Datensatz löschen").
- **Eine Meldung ist ein ganzer Satz mit Punkt am Ende.** Titel, Schaltflächen und Beschriftungen haben keinen Punkt.
- **Das Zeichen "…"**, niemals drei Punkte "...".
- **"bitte"** nur bei einer echten Bitte.

## Grundregeln

- **Informelles "du"** durchgehend verwenden (niemals "Sie")
- **Technische Begriffe bleiben auf Englisch** (build, build trigger, deploy, webhook, adapter, schema, hook, payload)
- **"bitte"** immer klein, außer am Satzanfang; nur bei einer echten Bitte verwenden

## Geschlechtsneutrale Sprache

Das Deutsche ist eine Sprache mit grammatischem Geschlecht, und das Geschlecht der angesprochenen Person ist unbekannt. Bei Texten, die sich **an die nutzende Person richten**, daher geschlechtsneutrale Formulierungen bevorzugen.

**Strategien:**

- **Direkte Ansprache mit "du"** ist der sicherste neutrale Weg: Prädikative Partizipien und Adjektive flektieren in der du-Form nicht ("Du bist angemeldet" gilt für jedes Geschlecht).
- **Keine geschlechtsmarkierten Rollenbezeichnungen** für die angesprochene Person (Benutzer/Benutzerin, Administrator, Mitarbeiter). Stattdessen umformulieren oder direkt mit "du" ansprechen.
- **Keine nominalisierten Partizipien** ("der Eingeladene", "ein Angemeldeter"); stattdessen verbale Formen verwenden ("Du wurdest eingeladen", "Du bist angemeldet").
- **Keine Gendersonderzeichen** (Nutzer*innen, NutzerInnen, Nutzer:innen) in der Oberfläche; stattdessen echte neutrale Umformulierung.

| ✅ Korrekt                          | ❌ Falsch                              |
| ----------------------------------- | ------------------------------------- |
| Du bist angemeldet                  | Du bist ein angemeldeter Benutzer     |
| Du wurdest zum Projekt eingeladen   | Du bist der Eingeladene des Projekts  |
| Du musst angemeldet sein            | Du musst ein angemeldeter Nutzer sein |
| Willkommen an Bord.                 | Willkommen, lieber Nutzer.            |

**WICHTIG:** Dies gilt für **jede Person, deren Geschlecht wir nicht kennen** — nicht nur für die angesprochene, sondern auch für eine dritte (wer einen Datensatz bearbeitet hat, wer ins Projekt eingeladen wurde). Partizipien und Adjektive, die sich auf **Objekte** beziehen (Datensatz, Asset, Umgebung), behalten dagegen ihre normale grammatische Geschlechtsübereinstimmung: "Datensatz gelöscht.", "Veröffentlicht", "diese Umgebung".

## Interpolierte Substantive (WICHTIG)

Ein Platzhalter, der einen von der Kundschaft vergebenen Namen enthält — Modell, Block, Feld, Umgebung oder Datentyp —, hat kein Genus, keinen Numerus und keinen Kasus, die wir vorhersagen könnten. **Kein Wort im Satz darf mit ihm kongruieren.**

Das Problem ist konkret: heißt ein Modell "Anker", ergibt `Neues {itemType}` die Beschriftung "Neues Anker" statt "Neuer Anker".

### Sichere Muster

| Muster                                                                            | Beispiel                              | Schlüssel                                 |
| --------------------------------------------------------------------------------- | ------------------------------------- | ----------------------------------------- |
| **Verb + bloßes Objekt** (kein Artikel, kein Adjektiv)                              | {name} hinzufügen                     | `newItem.title`                           |
| **Ankersubstantiv** (ein von uns gewähltes Nomen: Datensatz, Modell, Block, Wert)   | Zum Modell {model_api_key} wechseln   | `item.gotoModel`                          |
| **Anführungszeichen oder Code-Stil** für API-Keys und Bezeichner                    | Menüpunkt "{name}" löschen            | `messages.confirm.destroyMenuItem.title` |

**Das Ankersubstantiv ist der entscheidende Kniff**: sobald der Satz ein Nomen enthält, das *wir* gewählt haben, richten sich Artikel, Adjektive und Kasus danach, und der Platzhalter steht als bloße Apposition daneben.

### Niemals

| ❌ Falsch                             | Warum                              | ✅ Richtig                                        |
| ------------------------------------ | ---------------------------------- | ------------------------------------------------ |
| Neuer {itemType} / Neues {itemType}  | Adjektiv vor dem Platzhalter       | {itemType} hinzufügen                            |
| Neuen {model_api_key} erstellen      | Adjektiv vor dem Platzhalter       | Neuen Datensatz {model_api_key} erstellen        |
| Füge einen {inputTypeName} ein       | Artikel vor dem Platzhalter        | Füge einen Wert vom Typ {inputTypeName} ein      |
| {inputTypeName}s                     | Plural durch angehängtes Suffix    | Werte vom Typ {inputTypeName}                    |
| Zur {environment} wechseln           | Artikel vor dem Platzhalter        | Zur Umgebung {environment} wechseln              |

**Warnsignal**: brauchte derselbe Platzhalter jemals mehr als eine Adjektivform, ist keine davon richtig. In `de.json` standen `Neuer {itemType}`, `Neues {itemType}` und `Neuen {model_api_key}` nebeneinander — drei Formen für dasselbe Problem.

**Gilt auch für eigene Strings**: `{inputTypeName}` stammt aus `filter.fieldType.*`, kommt also von uns, doch das Genus wechselt je nach Typ ("das Datum", "die Zeichenkette", "der Ersteller"). Kein Artikel passt zu allen.

**Komposita**: steht ein Platzhalter in einer Zusammensetzung, gehört ein Bindestrich dazwischen: `{name}-Datensätze`, `{env}-Seite`.

## Disambiguierungsregeln

### Collection (WICHTIG)

Das englische "collection" bezeichnet zwei verschiedene Dinge. Verwende im Deutschen zwei verschiedene Wörter.

| Englisch                                                  | ✅ Korrekt                                         |
| --------------------------------------------------------- | ------------------------------------------------- |
| Liste der Datensätze (Seite mit den Datensätzen eines Modells, "list") | Liste ("Zurück zur Liste", "Position in der Liste") |
| Collection von Assets (ein Ordner der Media Area)         | Sammlung ("In Sammlung verschieben", "Asset-Sammlung") |

### Record/Datensatz (WICHTIG)

Das englische "record" oder "item" wird **immer** als **"Datensatz"** übersetzt:

| ✅ Korrekt                              | ❌ Falsch                            |
| -------------------------------------- | ----------------------------------- |
| Datensatz erstellt.                    | Eintrag erstellt.                   |
| Datensatz konnte nicht gelöscht werden. | Platte konnte nicht gelöscht werden. |
| Neuer Datensatz                        | Neue Aufnahme                       |
| Datensatz speichern                    | Eintrag speichern                   |

**Niemals** "Platte", "Aufnahme" oder "Eintrag" als Übersetzung für "record" verwenden.

### Unpublish/Unveröffentlichen (WICHTIG)

Der Begriff wird **immer** als **"unveröffentlichen"** (Verb) oder **"Unveröffentlichung"** (Substantiv) übersetzt:

| ✅ Korrekt                   | ❌ Falsch                      |
| --------------------------- | ----------------------------- |
| Datensatz unveröffentlichen | Datensatz unpublizieren       |
| Unveröffentlichung          | Veröffentlichung zurückziehen |
| Geplante Unveröffentlichung | Geplante Unpublizierung       |
| unveröffentlicht            | Ent-Veröffentlichung          |

**Niemals** "unpublizieren", "Unpublizierung", "Veröffentlichung zurückziehen", "aus der Veröffentlichung entfernen" oder "Ent-Veröffentlichung" verwenden.

### Geplante Veröffentlichung (Schedule/Scheduling) (WICHTIG)

Für zeitlich verschobene Veröffentlichungen und Unveröffentlichungen **immer** eine einzige konsistente Wortfamilie verwenden. Konkurrierende Varianten sind **verboten**.

- **"to schedule"** (Verb) → **"planen"** ("zur Veröffentlichung planen", "für die Unveröffentlichung planen"). Niemals "terminieren", "schedulen" oder das alleinstehende "festlegen".
- **"scheduled"** (Adjektiv) → **"geplant/geplante"**. **Niemals** "automatisch" oder "zukünftig" als Übersetzung für "scheduled".
- **"a schedule"** (die Planung selbst) → **"Planung"**. Niemals "Zeitplan" oder "Terminplan".

| Englisch                | ✅ Korrekt                              | ❌ Falsch                              |
| ----------------------- | -------------------------------------- | ------------------------------------- |
| to schedule (Verb)      | zur Veröffentlichung planen            | zur Veröffentlichung terminieren      |
| scheduled (Adjektiv)    | Geplante Veröffentlichung              | Automatische Veröffentlichung         |
| a schedule (Substantiv) | Planung                                | Zeitplan                              |
| Add new schedule        | Neue Planung hinzufügen                | Neuen Zeitplan hinzufügen             |
| Scheduled publishing at | Geplante Veröffentlichung am           | Zukünftige Veröffentlichung am        |
| Scheduled unpublishing at | Geplante Unveröffentlichung am       | Automatische Unveröffentlichung am    |

Eine "Planung" (die einzelne zeitversetzte Regel) umfasst **sowohl Veröffentlichung als auch Unveröffentlichung**: generische Titel dürfen keinen reinen Veröffentlichungskontext voraussetzen.

**Abbrechen einer Planung:** durchgehend **denselben** Verbstamm **"abbrechen"** verwenden, damit Bestätigungsdialog, Erfolgsmeldung und Fehlermeldung übereinstimmen. **Niemals** "absagen" oder "stornieren" für diesen Vorgang verwenden.

| Englisch                                      | ✅ Korrekt                                          |
| --------------------------------------------- | -------------------------------------------------- |
| Cancel scheduled publication?                 | Geplante Veröffentlichung abbrechen?               |
| Scheduled publication canceled.               | Geplante Veröffentlichung abgebrochen.             |
| Could not cancel scheduled publication. Try again. | Geplante Veröffentlichung konnte nicht abgebrochen werden. Versuche es erneut. |
| Yes, stop automatic publication               | Ja, automatische Veröffentlichung stoppen          |

**Spiegelungs-Ausnahmen:** Die generische Schaltfläche "Cancel" bleibt "Abbrechen"; wo das Englische tatsächlich "stop" sagt, wird "stoppen" verwendet ("automatische Veröffentlichung stoppen"); "automatic/automatically" wird zu "automatisch".

### Datensatz-Status (Record states)

Die Statusbezeichnungen folgen dem Englischen **wörtlich** (nicht interpretieren):

| Englisch                    | Deutsch                                       |
| --------------------------- | --------------------------------------------- |
| Published                   | Veröffentlicht                                |
| Published (unsaved changes) | Veröffentlicht (nicht gespeicherte Änderungen) |
| Not published               | Nicht veröffentlicht                          |
| Unpublished changes         | Unveröffentlichte Änderungen                  |

**WICHTIG:** "Not published" darf **niemals** zu "Entwurf" (Draft) werden. Die Regel "Draft bleibt Entwurf" gilt **nur**, wenn das Englische wirklich "draft" sagt.

### Expand/Collapse (WICHTIG)

Für das Erweitern und Zusammenklappen von UI-Elementen:

- **"Expand"** → **"Ausklappen"** (Imperativ) / **"ausklappen"** (Infinitiv)
- **"Collapse"** → **"Einklappen"** (Imperativ) / **"einklappen"** (Infinitiv)

| Englisch     | Deutsch (Imperativ) | Deutsch (Infinitiv) |
| ------------ | ------------------- | ------------------- |
| Expand       | Ausklappen          | ausklappen          |
| Expand all   | Alle ausklappen     | alle ausklappen     |
| Collapse     | Einklappen          | einklappen          |
| Collapse all | Alle einklappen     | alle einklappen     |

**Niemals** "zusammenklappen" oder "erweitern" für diese Aktionen verwenden.

### Block (Plural)

Der Plural von "Block" ist im Deutschen **"Blöcke"**:

| ✅ Korrekt                  | ❌ Falsch                   |
| -------------------------- | -------------------------- |
| Alle Blöcke ausklappen     | Alle Blocks ausklappen     |
| 3 von 5 Blöcken ausgewählt | 3 von 5 Blocks ausgewählt  |
| Blöcke kopiert.            | Blocks kopiert.            |

### Environment/Umgebung

Der Begriff **"environment"** wird als **"Umgebung"** übersetzt. Dies entspricht der etablierten deutschen Software-Terminologie.

| Englisch              | Deutsch                |
| --------------------- | ---------------------- |
| Sandbox environment   | Sandbox-Umgebung       |
| Primary environment   | Primäre Umgebung       |
| All environments      | Alle Umgebungen        |
| Environment settings  | Umgebungseinstellungen |
| Switch to environment | Zur Umgebung wechseln  |

**Genus**: Feminin → "die Umgebung", "die Umgebungen", "diese Umgebung"

### Titel bei Bestätigungsdialogen

Für Titel von Bestätigungsdialogen den **Infinitiv** mit Fragezeichen verwenden:

| Typ                | Beispiel                          |
| ------------------ | --------------------------------- |
| Bestätigungsdialog | "Diesen Datensatz löschen?"       |
| Bestätigungsdialog | "Diese Version wiederherstellen?" |
| Bestätigungsdialog | "Datensatz unveröffentlichen?"    |

Der Text des Dialogs nennt die Folge ("Der Datensatz wird dauerhaft gelöscht. Das lässt sich nicht rückgängig machen.").

Für **Aktionsschaltflächen** den **Imperativ** verwenden; die Bestätigungsschaltfläche lautet "Ja, + Verb":

| Typ                     | Beispiel                 |
| ----------------------- | ------------------------ |
| Schaltfläche            | "Löschen"                |
| Schaltfläche            | "Wiederherstellen"       |
| Schaltfläche            | "Unveröffentlichen"      |
| Bestätigungsschaltfläche | "Ja, Datensatz löschen" |

### Überschriften (Headings)

- **"Heading"** (H1-H6 im Texteditor) → **"Überschrift"**
- **"Title"** (Titelfeld, Seitentitel) → **"Titel"**

| Englisch    | Deutsch       |
| ----------- | ------------- |
| Heading 1   | Überschrift 1 |
| Heading 2   | Überschrift 2 |
| Title field | Titelfeld     |
| Page title  | Seitentitel   |

### Listen (Bulleted/Numbered)

- **Bulleted list** → **Aufzählungsliste** (nicht "Aufzählung" allein)
- **Numbered list** → **Nummerierte Liste**

### Zeichensetzung in Meldungen

**Grundregel**: keine Ausrufezeichen, niemals. Eine Meldung ist ein ganzer Satz mit Punkt am Ende. Titel, Schaltflächen und Beschriftungen haben keinen Punkt. Statt drei Punkten das Zeichen "…" verwenden.

| Nachrichtentyp        | Zeichensetzung     | Beispiel                                                          |
| --------------------- | ------------------ | ----------------------------------------------------------------- |
| **Fehler**            | Punkt `.`          | "Der Datensatz konnte nicht gespeichert werden. Versuche es erneut." |
| **Erfolg**            | Punkt `.`          | "Datensatz gespeichert."                                          |
| **Beschreibung/Info** | Punkt `.`          | "Dieses Feld ist erforderlich."                                   |
| **UI-Label**          | Keine              | "Datensatz speichern"                                             |
| **Ladezustand**       | Zeichen "…"        | "Wird geladen…"                                                   |

### Muster für Fehlermeldungen

**Immer** das Muster "konnte nicht + Infinitiv." verwenden, dann der nächste Schritt:

| ✅ Korrekt                                                  | ❌ Falsch                              |
| ---------------------------------------------------------- | ------------------------------------- |
| Der Datensatz konnte nicht gespeichert werden. Versuche es erneut. | Ich konnte die Platte nicht speichern |
| Der Datensatz konnte nicht gelöscht werden. Versuche es erneut.    | Unmöglich zu löschen                  |
| Die Datei konnte nicht hochgeladen werden. Versuche es erneut.     | Fehler beim Hochladen                 |

"Versuche es erneut." gehört nur zu einem Fehler, der vergehen kann (Netzwerk, Konflikt). Muss die Person etwas ändern, sage was. Der Fehler gibt niemandem die Schuld. Kein "Sorry", kein "Ups".

**Niemals** "Ich konnte nicht …" oder umgangssprachliche Formulierungen verwenden.

## Glossar

```
"Add" → "Hinzufügen"
"Block" → "Block" (Plural: "Blöcke")
"Custom asset storage" → "Benutzerdefinierter Asset-Speicher"
"DatoCMS Support" → "DatoCMS-Support"
"DatoCMS-hosted assets" → "Von DatoCMS gehostete Assets"
"Delete asset collection" → "Asset-Sammlung löschen"
"direct download URL" → "Direkte Download-URL"
"dragging and dropping" → "per Drag-and-Drop"
"Editor's Preferences" → "Editor-Einstellungen"
"Environment fast-fork" → "Environment-Fast-Fork"
"Error reporter" → "Fehlerreporter"
"Field appearance plugin" → "Felddarstellungs-Plugin"
"File type" → "Dateityp"
"information" → "Informationen"
"internet connection" → "Internetverbindung"
"item" → "Datensatz"
"locales" → "Sprachen"
"Menu item" → "Menüpunkt"
"Permissions" → "Berechtigungen"
"platform" → "Plattform"
"private" → "privat"
"project" → "Projekt"
"publicly accessible" → "öffentlich zugänglich"
"Read-only mode" → "Nur-Lese-Modus"
"record" → "Datensatz"
"restricted" → "eingeschränkt"
"scheduled maintenance" → "Geplante Wartung"
"Selected" → "Ausgewählt"
"selector" → "Selektor"
"sidebar" → "Seitenleiste"
"tags" → "Tags"
"Upload endpoint" → "Upload-Endpunkt"
"User account" → "Benutzerkonto"
```
