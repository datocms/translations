# Průvodce českým překladem DatoCMS

Tento průvodce definuje pravidla pro zajištění konzistentních českých překladů rozhraní DatoCMS.

## Pravidla produktových textů

Anglický zdroj se řídí pravidly produktových textů v kořenovém `AGENTS.md` repozitáře („Words of the UI"). Překlad drží stejný klidný tón:

- **Žádné vykřičníky**, nikdy. Žádné „Promiň", „Ups" ani emotikony.
- **Žádné „úspěšně"** ani jeho ekvivalenty. Minulý čas už říká, že akce proběhla: „Položka uložena."
- **Úspěch**: věc + příčestí s tečkou („Položka uložena.").
- **Chyba**: „Nepodařilo se + infinitiv." Pak další krok („Nepodařilo se uložit položku. Zkus to znovu.").
- **Potvrzení**: titulek končí otazníkem, text říká důsledek, tlačítko je „Ano, + sloveso" („Ano, smazat tuto položku").
- **Zpráva je celá věta s tečkou na konci.** Titulky, tlačítka a popisky tečku nemají.
- **Znak „…"**, nikdy tři tečky „...".
- **„prosím"** jen u skutečné prosby.

## Základní pravidla

- **Neformální tykání** v celém rozhraní (nikdy „vy" nebo vykání)
- **Technické pojmy zůstávají v angličtině** (build, deploy, webhook, adapter, schema, hook, payload, API, URL, SEO)
- **„prosím"** vždy malými písmeny, pokud není na začátku věty; používej ho jen pro skutečnou prosbu

## Genderově neutrální jazyk

Čeština je genderově podmíněný jazyk: slovesa v minulém čase a přísudková přídavná jména se shodují v rodě s podmětem. Když text **oslovuje uživatele** (jehož rod neznáme), vyhýbej se tvarům, které vyžadují rodovou shodu. Místo nich volej neutrální formulace: infinitivy, přítomný čas, neosobní a trpné konstrukce.

**Toto pravidlo platí pro jakoukoli osobu, jejíž rod neznáme** — nejen pro oslovovaného uživatele, ale i pro třetí osobu (autora úpravy, pozvaného člena týmu). Proto `itemVersion.editedBy` zní „Upraveno: {user}", nikoli „Upravil {user}". Příčestí a přídavná jména odkazující na **objekty** (položka, médium, prostředí) si normální rodovou shodu ponechávají: „Položka byla smazána", „Médium bylo nahráno", „Prostředí bylo vytvořeno" jsou správně.

| ✅ Neutrální (oslovení uživatele)      | ❌ Rodově vázané                       |
| ------------------------------------- | -------------------------------------- |
| Opravdu chceš smazat tuto položku?    | Jsi si jistý, že chceš smazat položku? |
| Přihlášení proběhlo.                  | Byl jsi přihlášen.                     |
| Odhlášení proběhlo.                   | Byl jsi odhlášen.                      |
| Pro pokračování se musíš přihlásit    | Musíš být přihlášen                    |
| Byl dosažen maximální počet API tokenů | Dosáhl jsi maximálního počtu API tokenů |
| Změnu provedl někdo jiný, obnov stránku | Změnil jsi to, obnov stránku          |

**Strategie**:

1. **Místo přísudkového přídavného jména volej sloveso v přítomném čase**: „Opravdu chceš…?" místo „Jsi si jistý/jistá, že chceš…?".
2. **Místo minulého času volej neosobní nebo trpnou konstrukci**: „Přihlášení proběhlo" místo „Byl jsi přihlášen"; „Byl dosažen limit" místo „Dosáhl jsi limitu".
3. **Místo rodového příčestí volej infinitiv**: „Musíš se přihlásit" místo „Musíš být přihlášen".
4. **U uvítacích zpráv** dávej přednost tvarům bez rodové shody. Imperativ „Vítej" je neutrální; pozor na minulý čas typu „Byl jsi přidán".

## Interpolovaná podstatná jména (DŮLEŽITÉ)

Zástupný symbol, který obsahuje jméno zvolené zákazníkem — model, blok, pole, prostředí, datový typ — nemá rod, číslo ani pád, které bychom mohli předvídat. **Žádné slovo ve větě se s ním nesmí shodovat.**

V češtině je problém dvojnásobný: kromě rodu vyžaduje věta i **pád**. Ani správně zvolený rod by nestačil, protože „Přidat" váže akuzativ a jméno modelu do něj nikdo neohne.

### Bezpečné vzory

| Vzor                                                                            | Příklad                              | Klíč                    |
| -------------------------------------------------------------------------------- | ------------------------------------ | ----------------------- |
| **Sloveso + holý předmět** (bez přívlastku)                                       | Přidat {name}                        | `newItem.title`         |
| **Kotvicí podstatné jméno** (slovo, které volíme my: položka, model, blok, hodnota) | Přejít na model {model_api_key}      | `item.gotoModel`        |
| **Uvozovky nebo code style** pro API klíče a identifikátory                       | Seznam položek typu "{name}"         | `itemsCollection.title` |

**Kotvicí podstatné jméno je klíčový trik**: jakmile věta obsahuje slovo, které jsme zvolili *my*, veškerá shoda i pád se řídí jím a zástupný symbol zůstává holým přístavkem vedle. Spojení **„typu {X}"** je pro češtinu nejspolehlivější: po slově „typu" je nominativní přístavek zcela idiomatický.

### Nikdy

| ❌ Špatně                                    | Proč                                              | ✅ Správně                                                 |
| ------------------------------------------- | ------------------------------------------------- | --------------------------------------------------------- |
| Nová {itemType} / Nový {itemType}           | přívlastek před zástupným symbolem                | Přidat blok typu {itemType}                               |
| Vložte {inputTypeName}                      | vyžaduje akuzativ („Vložte autora", ne „autor")   | Vložte hodnotu typu {inputTypeName}                       |
| Vložte čárkou oddělené {inputTypeName}      | přívlastek v množném čísle, podstatné jméno v jednotném | Vložte čárkou oddělené hodnoty typu {inputTypeName} |
| Přepnout na {environment}                   | holé, bez kotvy                                   | Přepnout na prostředí {environment}                       |

**Varovný signál**: pokud tentýž zástupný symbol kdy potřeboval více než jeden tvar přívlastku, není správný ani jeden. V `cs.json` stálo vedle sebe „Nová {itemType}" i „Nový {itemType}" — dva rody pro totéž.

**Platí i pro naše vlastní řetězce**: `{inputTypeName}` pochází z `filter.fieldType.*`, takže si ho určujeme sami, ale rod se přesto mění podle typu („datum" je střední, „autor" mužský, „hodnota" ženský). Žádný jeden tvar nesedí na všechny.

## Pravidla pro disambiguaci

### Collection (DŮLEŽITÉ)

Anglické "collection" znamená dvě různé věci. V češtině použij dvě různá slova.

| Angličtina                                             | ✅ Správně                                    |
| ------------------------------------------------------ | -------------------------------------------- |
| seznam položek (stránka s položkami jednoho modelu, "list") | seznam ("Zpět na seznam", "Pozice v seznamu") |
| collection médií (složka v Media Area)                 | kolekce ("Přesunout do kolekce", "Kolekce médií") |

### Record/Item → Položka (DŮLEŽITÉ)

Anglické „record" nebo „item" se **vždy** překládá jako **„položka"**:

| ✅ Správně                      | ❌ Špatně                    |
| ------------------------------ | --------------------------- |
| Položka vytvořena.             | Záznam vytvořen.            |
| Nepodařilo se smazat položku.  | Nepodařilo se smazat záznam. |
| Nová položka                   | Nový záznam                 |
| Uložit položku                 | Uložit záznam               |

**Nikdy** nepoužívejte „záznam", „zápis" nebo „rekord" jako překlad pro „record".

### Asset → Médium (DŮLEŽITÉ)

Anglické „asset" se **vždy** překládá jako **„médium"** (množné číslo: **„média"**):

| ✅ Správně              | ❌ Špatně                |
| ---------------------- | ----------------------- |
| Nahrát médium          | Nahrát asset            |
| 3 média vybrána        | 3 assety vybrány        |
| Vlastní úložiště médií | Vlastní úložiště assetů |
| Knihovna médií         | Knihovna assetů         |

**Rod**: Střední → „toto médium", „tato média", „bez média"

**Nikdy** nepoužívejte „asset" v českém rozhraní.

### Publish/Unpublish (DŮLEŽITÉ)

Pro publikování a odpublikování používejte tyto konzistentní tvary:

- **„Publish"** → **„publikovat"** (sloveso) / **„publikace"** (podstatné jméno)
- **„Unpublish"** → **„odpublikovat"** (sloveso) / **„odpublikování"** (podstatné jméno)

| ✅ Správně                     | ❌ Špatně                       |
| ----------------------------- | ------------------------------ |
| Položka publikována.          | Položka vypublikována.         |
| Položka odpublikována.        | Položka odepublikována.        |
| Naplánovaná publikace         | Naplánované publikování        |
| Zrušit odpublikování          | Zrušit de-publikaci            |

**Nikdy** nepoužívejte „vypublikovat" pro publish — používejte pouze „publikovat".

### Naplánování / Scheduling (DŮLEŽITÉ)

Pro publikaci a odpublikování odložené v čase používej **vždy jednu konzistentní rodinu výrazů**:

- **„to schedule"** (sloveso) → **„naplánovat"**
- **„scheduled"** (přídavné jméno) → **„naplánovaný / naplánovaná / naplánované"**
- **„schedule"** (ten samotný plán) → **„plán"**

Zakázané jsou konkurenční varianty. „scheduled" **nikdy** nepřekládej jako **„automatický"** ani **„budoucí"**, a samotný plán **nikdy** jako „plánování" (drž se tvaru „plán").

| Anglicky                  | ✅ Správně                  | ❌ Špatně                                   |
| ------------------------- | -------------------------- | ------------------------------------------ |
| to schedule (sloveso)     | naplánovat                 | plánovat, rozvrhnout                       |
| scheduled (příd. jméno)   | naplánovaná publikace      | plánovaná / automatická / budoucí publikace |
| schedule (plán)           | plán                       | plánování, rozvrh                          |
| Add new schedule          | Přidat nový plán           | Přidat nové plánování                      |
| Scheduled publishing at   | Naplánovaná publikace      | Plánovaná publikace                        |
| Scheduled unpublishing at | Naplánované odpublikování  | Plánované odpublikování                    |

Jeden „plán" (jedno odložené pravidlo) pokrývá **jak publikaci, tak odpublikování**. Obecné titulky (např. „Plán publikování") nesmí předpokládat pouze kontext publikace.

**Zrušení plánu**: pro „cancel" používej napříč celým tokem **jediné konzistentní sloveso „zrušit"** (titulek dialogu, hláška o dokončení akce i chyba musí mít stejné sloveso).

| Anglicky                                | ✅ Správně                                 |
| --------------------------------------- | ----------------------------------------- |
| Cancel scheduled publication?           | Zrušit naplánovanou publikaci?            |
| Scheduled publication … canceled.       | Naplánovaná publikace zrušena.            |
| Could not cancel scheduled publication. Try again. | Nepodařilo se zrušit naplánovanou publikaci. Zkus to znovu. |

**Výjimky pro zrcadlení angličtiny**: obecné tlačítko „Cancel" zůstává „Zrušit"; „budoucí" je přípustné jen tam, kde angličtina opravdu říká „Future" (např. „Future publication" → „Budoucí publikace"); slovo „automatic/automatically" se překládá jako „automatický/automaticky" (např. „Yes, stop automatic publication" → „Ano, zrušit automatickou publikaci").

### Stavy záznamu (Stavy položky)

Stavy položky následují angličtinu **doslova** (neinterpretuj je):

| Anglicky                       | ✅ Správně                       |
| ------------------------------ | ------------------------------- |
| Published                      | Publikováno                     |
| Published (unsaved changes)    | Publikováno (neuložené změny)   |
| Not published                  | Nepublikováno                   |
| Not published (unsaved changes) | Nepublikováno (neuložené změny) |
| Unpublished changes            | Nepublikované změny             |

**„Not published" nikdy nepřekládej jako „Koncept" ani „Draft".** Pravidlo „draft zůstává jako Draft" platí pouze tehdy, když angličtina opravdu říká „Draft" (např. `filter.label.draft`, `item.shortStatus.draft`).

### Expand/Collapse (DŮLEŽITÉ)

Pro rozbalování a sbalování UI prvků:

- **„Expand"** → **„Rozbalit"** (imperativ) / **„rozbalit"** (infinitiv)
- **„Collapse"** → **„Sbalit"** (imperativ) / **„sbalit"** (infinitiv)

| Anglicky     | Česky (imperativ) | Česky (infinitiv) |
| ------------ | ----------------- | ----------------- |
| Expand       | Rozbal            | rozbalit          |
| Expand all   | Rozbalit vše      | rozbalit vše      |
| Collapse     | Sbal              | sbalit            |
| Collapse all | Sbalit vše        | sbalit vše        |

**Nikdy** nepoužívejte „rozvinout/svinout" nebo „otevřít/zavřít" pro tyto akce.

### Block (množné číslo)

Množné číslo slova „block" je v češtině **„bloky"**:

| ✅ Správně                 | ❌ Špatně                   |
| ------------------------- | -------------------------- |
| Sbalit všechny bloky      | Sbalit všechny blocky      |
| 3 z 5 bloků vybráno       | 3 z 5 blocks vybráno       |
| Bloky zkopírovány.        | Blocks zkopírovány.        |

### Environment/Prostředí

Pojem **„environment"** se překládá jako **„prostředí"**:

| Anglicky              | Česky                 |
| --------------------- | --------------------- |
| Sandbox environment   | Sandbox prostředí     |
| Primary environment   | Primární prostředí    |
| All environments      | Všechna prostředí     |
| Environment settings  | Nastavení prostředí   |
| Switch to environment | Přepnout na prostředí |

**Rod**: Střední → „toto prostředí", „tato prostředí", „v tomto prostředí"

### Nadpisy (Headings)

- **„Heading"** (H1-H6 v textovém editoru) → **„Nadpis"**
- **„Title"** (pole názvu, název stránky) → **„Název"** nebo **„Titulek"**

| Anglicky    | Česky         |
| ----------- | ------------- |
| Heading 1   | Nadpis 1      |
| Heading 2   | Nadpis 2      |
| Title field | Pole názvu    |
| Page title  | Název stránky |

### Seznamy (Bulleted/Numbered)

- **Bulleted list** → **Odrážkový seznam** (nebo „Nečíslovaný seznam")
- **Numbered list** → **Číslovaný seznam**

### Titulky potvrzovacích dialogů

Pro titulky dialogů žádajících o potvrzení použijte **infinitiv** s otazníkem:

| Typ                | Příklad                 |
| ------------------ | ----------------------- |
| Potvrzovací dialog | „Smazat tuto položku?"  |
| Potvrzovací dialog | „Obnovit tuto verzi?"   |
| Potvrzovací dialog | „Odpublikovat položku?" |

Text dialogu říká důsledek („Položka bude trvale smazána. Tuto akci nelze vrátit.").

Pro **akční tlačítka** použijte **imperativ**; tlačítko potvrzení má tvar „Ano, + sloveso":

| Typ                   | Příklad                  |
| --------------------- | ------------------------ |
| Tlačítko              | „Smazat"                 |
| Tlačítko              | „Obnovit"                |
| Tlačítko              | „Odpublikovat"           |
| Tlačítko potvrzení    | „Ano, smazat tuto položku" |

### Interpunkce ve zprávách

**Obecné pravidlo**: žádné vykřičníky, nikdy. Zpráva je celá věta s tečkou na konci. Titulky, tlačítka a popisky tečku nemají. Místo tří teček používej znak „…".

| Typ zprávy           | Interpunkce      | Příklad                                         |
| -------------------- | ---------------- | ----------------------------------------------- |
| **Chyba/Selhání**    | Tečka `.`        | „Nepodařilo se uložit položku. Zkus to znovu."  |
| **Úspěch**           | Tečka `.`        | „Položka uložena."                              |
| **Popis/Info**       | Tečka `.`        | „Toto pole je povinné."                         |
| **UI label**         | Žádná            | „Uložit položku"                                |
| **Načítání**         | Znak „…"         | „Načítání…"                                     |

### Vzor pro chybové zprávy

**Vždy** používejte vzor „Nepodařilo se + infinitiv." a potom další krok:

| ✅ Správně                                  | ❌ Špatně            |
| ------------------------------------------ | ------------------- |
| Nepodařilo se uložit položku. Zkus to znovu. | Nelze uložit        |
| Nepodařilo se smazat položku. Zkus to znovu. | Nemohu smazat       |
| Nepodařilo se nahrát médium. Zkus to znovu.  | Chyba při nahrávání |

„Zkus to znovu." patří jen k selhání, které může pominout (síť, konflikt). Když musí uživatel něco změnit, řekni co. Chyba nikoho neobviňuje. Žádné „Promiň" ani „Ups".

## Co by bylo přirozenější v českém SaaS produktu

### Obecné doporučení pro přirozenější češtinu

1. **Kratší a přímější formulace**: České SaaS produkty často upřednostňují stručnost
   - Místo „Položka byla vytvořena" → „Položka vytvořena."
   - Chyba zůstává ve vzoru „Nepodařilo se uložit položku. Zkus to znovu."

2. **Moderní technický slovník**: Čeští uživatelé SaaS jsou zvyklí na anglicismy
   - „deployment" místo „nasazení" je běžně akceptováno
   - „sandbox" zůstává v angličtině (nesnaží se překládat jako „pískoviště")

3. **Konzistentní forma oslovení**: Tykání je správné pro moderní SaaS, ale mělo by být konzistentní
   - Všechny zprávy by měly používat 2. osobu jednotného čísla

4. **Přirozené české fráze pro akce**:
   - „Publikovat" je vhodnější než „Vypublikovat" (prefix „vy-" je nadbytečný)
   - „Smazat" je přirozenější než „Odstranit" pro destruktivní akce
   - „Zrušit" je vhodnější než „Stornovat" pro cancel

5. **Stavové zprávy by měly být stručné**:
   - „Publikováno" místo „Položka byla publikována"
   - „Uloženo" místo „Změny byly uloženy"

6. **Chybové zprávy by měly být jasné a akční**:
   - Vysvětlit, co se stalo
   - Navrhnout, co může uživatel udělat

## Glosář

```
"Add" → "Přidat"
"Asset" → "Médium" (množné číslo: "Média")
"Block" → "Blok" (množné číslo: "Bloky")
"Cancel" → "Zrušit"
"Collection" → "Kolekce" nebo "Sbírka"
"Create" → "Vytvořit"
"Creator" → "Autor"
"Custom asset storage" → "Vlastní úložiště médií"
"DatoCMS Support" → "Podpora DatoCMS"
"Delete" → "Smazat"
"Deploy" → "Deploy" (zůstává v angličtině)
"Dragging and dropping" → "Přetažením"
"Duplicate" → "Duplikovat"
"Edit" → "Upravit"
"Editor's Preferences" → "Předvolby editoru"
"Environment" → "Prostředí"
"Environment fast-fork" → "Fast-fork prostředí"
"Error reporter" → "Hlášení chyb"
"Field" → "Pole"
"File type" → "Typ souboru"
"Filter" → "Filtr"
"Information" → "Informace"
"Internet connection" → "Připojení k internetu"
"Item" → "Položka"
"Locales" → "Jazyky" nebo "Lokalizace"
"Media Area" → "Knihovna médií"
"Menu item" → "Položka menu"
"Model" → "Model"
"Permissions" → "Oprávnění"
"Platform" → "Platforma"
"Plugin" → "Plugin"
"Private" → "Soukromý"
"Project" → "Projekt"
"Publicly accessible" → "Veřejně přístupný"
"Publish" → "Publikovat"
"Read-only mode" → "Režim pouze pro čtení"
"Record" → "Položka"
"Remove" → "Odebrat"
"Restricted" → "Omezený"
"Save" → "Uložit"
"Scheduled maintenance" → "Plánovaná údržba"
"Selected" → "Vybráno"
"Selector" → "Selektor"
"Settings" → "Nastavení"
"Sidebar" → "Postranní panel"
"Tags" → "Tagy" nebo "Štítky"
"Unpublish" → "Odpublikovat"
"Update" → "Aktualizovat"
"Upload" → "Nahrát"
"Upload endpoint" → "Endpoint pro nahrávání"
"User account" → "Uživatelský účet"
"Webhook" → "Webhook" (zůstává v angličtině)
```