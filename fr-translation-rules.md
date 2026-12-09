# Guide de Traduction Française de DatoCMS

Ce guide définit les règles pour garantir la cohérence des traductions françaises de l'interface DatoCMS.

## Ton du produit

L'anglais source suit les règles des textes du produit du `AGENTS.md` racine du dépôt (« Words of the UI »). La traduction garde le même ton calme et complet :

- **Aucun point d'exclamation, jamais.** Pas de « Désolé », pas de « Oups », pas d'émoticônes.
- **Pas de « avec succès »** ni d'équivalent : le passé dit déjà que cela a marché (« Élément créé. »).
- **Succès** : chose + participe passé, avec un point (« Élément créé. »).
- **Erreur** : « Impossible de » + infinitif, puis la prochaine étape (« Impossible d'enregistrer l'élément. Réessaie. »).
- **Confirmation** : titre avec « ? », corps avec la conséquence, bouton « Oui, » + verbe.
- **« S'il te plaît »** seulement pour un vrai service. Une consigne commence par le verbe (« Sélectionne un modèle. »).
- **Les messages sont des phrases complètes qui finissent par un point** ; les titres, boutons, libellés et éléments de menu n'ont pas de point.
- Utilise le caractère « … », jamais trois points (« ... »).

## Règles Fondamentales

- **Tutoiement** dans toute l'interface (jamais « vous »)
- **Termes techniques en anglais** : build, build trigger, deploy, webhook, adapter, schema, hook, payload, token, plugin, API, SEO, URL
- **Accord du participe passé** avec le nom qu'il qualifie : « Élément créé », « Filtre mis à jour »
- **Espace insécable avant** `?`, `:`, `;` (typographie française)
- **« Asset »** se traduit par **« média »** (masculin) → « le média », « les médias », « ce média »
- **« Save »** se traduit **toujours** par **« Enregistrer »** (jamais « Sauvegarder »)
- **Masculin par défaut** : quand le contexte ne permet pas de déterminer le genre du nom qualifié, utiliser le masculin (ex. « Créé » et non « Créé(e) »)
- **Capitalisation française** : seul le premier mot d'un titre prend la majuscule (ex. « Paramètres du projet », jamais « Paramètres Du Projet »)

## Langage Non Genré (IMPORTANT)

Le français est une langue genrée, mais le genre de la personne qui utilise l'interface est inconnu. Quand un texte **s'adresse à la personne** (toi), il faut éviter les adjectifs et participes passés qui imposent un accord de genre. On reformule avec des **tournures verbales neutres** (« Tu veux… ? », « Confirmes-tu… ? », « Tu dois… »), qui restent valables quel que soit le genre.

| ✅ Correct (neutre)              | ❌ À éviter (genré)                  |
| ------------------------------- | ----------------------------------- |
| Tu veux vraiment supprimer… ?   | Es-tu sûr de vouloir supprimer… ?   |
| Confirmes-tu cette opération ?  | Es-tu certain de cette opération ?  |
| Tu dois te connecter            | Tu dois être connecté(e)            |
| Tu n'es pas encore inscrit ?    | _(si reformulable)_ S'inscrire      |
| Tout est prêt.                  | Te voilà prêt(e).                   |

Stratégies :

- Préférer les **formes verbales** (« Tu veux… ? », « Confirmes-tu… ? », « Tu dois… ») aux **adjectifs d'état** (« Es-tu sûr/certain/prêt/connecté… ? »).
- Pour les messages d'accueil, préférer une forme neutre invariable (« Bienvenue. », « Tout est prêt. ») plutôt qu'un adjectif accordé.
- En dernier recours seulement, le doublet entre parenthèses (« connecté(e) ») reste acceptable, mais une reformulation verbale est toujours préférable.

**IMPORTANT** : cette règle s'applique à **toute personne dont le genre nous est inconnu**, pas seulement à celle qui lit mais aussi à une tierce personne (qui a modifié un élément, qui a été invitée au projet). Les participes passés et adjectifs qui qualifient un **objet** (élément, média, environnement) gardent en revanche l'accord grammatical normal (voir « Accord du Participe Passé »).

## Noms Interpolés (IMPORTANT)

Un placeholder qui contient un nom choisi par le client — modèle, bloc, champ, environnement, type de donnée — n'a ni genre ni nombre prévisibles. **Aucun mot de la phrase ne doit s'accorder avec lui.**

Le problème est concret : si un modèle s'appelle « Page », `Nouveau {itemType}` affiche « Nouveau Page » au lieu de « Nouvelle page ».

### Patterns sûrs

| Pattern                                                                          | Exemple                              | Clé                                       |
| -------------------------------------------------------------------------------- | ------------------------------------ | ----------------------------------------- |
| **Verbe + objet nu** (ni article, ni adjectif)                                    | Ajouter {name}                       | `newItem.title`                           |
| **Nom d'ancrage** (un nom que nous choisissons : élément, modèle, bloc, valeur)   | Aller au modèle {model_api_key}      | `item.gotoModel`                          |
| **Guillemets ou style code** pour les clés d'API et les identifiants              | Supprimer l'élément de menu “{name}” | `messages.confirm.destroyMenuItem.title` |

**Le nom d'ancrage est l'astuce à retenir** : dès que la phrase contient un nom que *nous* avons choisi, articles, adjectifs et contractions s'accordent avec lui, et le placeholder reste une apposition nue à côté. Dans « Aller **au** modèle {model_api_key} », le « au » est légitime parce qu'il s'accorde avec *modèle*, pas avec le placeholder.

### À ne jamais faire

| ❌ Incorrect                                            | Pourquoi                                 | ✅ Correct                                                                |
| ------------------------------------------------------ | ---------------------------------------- | ------------------------------------------------------------------------ |
| Nouveau {itemType}                                     | adjectif avant le placeholder            | Ajouter {itemType}                                                       |
| Créer un nouveau {model_api_key}                       | article + adjectif avant le placeholder  | Créer un élément {model_api_key}                                         |
| Insérer un {inputTypeName}                             | article avant le placeholder             | Insérer une valeur de type {inputTypeName}                               |
| Insérer des {inputTypeName} séparés par des virgules   | participe accordé après le placeholder   | Insérer des valeurs de type {inputTypeName} séparées par des virgules    |
| Passer à {environment}                                 | reste nu, sans ancrage                   | Passer à l'environnement {environment}                                   |

**Vaut aussi pour nos propres chaînes** : `{inputTypeName}` vient de `filter.fieldType.*`, donc de nous, mais le genre change selon le type (« une date », « une chaîne de caractères », « un booléen »). Aucun article ne convient à tous.

## Règles de Désambiguïsation

### Collection (IMPORTANT)

En anglais, "collection" désigne deux choses différentes. En français, utilise deux mots différents.

| Anglais                                                     | ✅ Correct                                       |
| ----------------------------------------------------------- | ----------------------------------------------- |
| liste des éléments (la page avec les éléments d'un modèle, "list") | liste (« Retourner à la liste », « Position dans la liste ») |
| collection d'assets (un dossier de l'espace médias)         | collection (« Déplacer vers une collection », « Collection de médias ») |

### Dépublier / Dépublication

Contrairement à l'anglais « unpublish », le français utilise **« dépublier »** (verbe) et **« dépublication »** (nom) :

| Anglais                  | Français                |
| ------------------------ | ----------------------- |
| Unpublish                | Dépublier               |
| Unpublishing             | Dépublication           |
| Could not unpublish      | Impossible de dépublier |
| Unpublished              | Dépublié                |

### Planification (Schedule / Scheduling) (IMPORTANT)

Pour les publications et dépublications **différées dans le temps**, utiliser **toujours une seule famille cohérente** : **programmer** (verbe), **programmé(e)** (adjectif), **programmation** (le nom de la règle différée). Les variantes concurrentes **« planifier »**, **« prévoir / prévu »** et **« future »** sont **interdites** dans ce contexte. **Ne jamais** traduire « scheduled » par « automatique » ni par « futur ».

| Anglais                  | ✅ Correct                       | ❌ Incorrect                                   |
| ------------------------ | ------------------------------- | --------------------------------------------- |
| to schedule (verbe)      | programmer                      | planifier, prévoir                            |
| scheduled (adjectif)     | programmé(e)                    | planifié(e), prévu(e), automatique, futur(e)  |
| a schedule (la règle)    | une programmation               | une planification, un programme               |
| Add new schedule         | Ajouter une nouvelle programmation | Ajouter une nouvelle planification         |
| Scheduled publishing at  | Publication programmée le       | Publication planifiée le                      |
| Scheduled unpublishing at | Dépublication programmée le    | Dépublication prévue le                       |

Une **« schedule »** (la règle différée unique) couvre **à la fois la publication et la dépublication** : les titres et libellés génériques ne doivent pas présupposer un contexte de publication uniquement.

**Annulation d'une programmation** : « cancel » se traduit par **un seul et même verbe, « annuler »**, partout (titre du dialogue, message de succès, message d'erreur), pour que le dialogue de confirmation et le toast final emploient le même verbe.

| Anglais                                  | ✅ Français                                         |
| ---------------------------------------- | -------------------------------------------------- |
| Cancel scheduled publication?            | Annuler la publication programmée ?                |
| Scheduled publication canceled.          | Publication programmée annulée.                    |
| Could not cancel the scheduled publication. Try again. | Impossible d'annuler la publication programmée. Réessaie. |

Exceptions au verbe « annuler » :

- Le **bouton générique « Cancel »** reste **« Annuler »**.
- Quand l'anglais dit réellement **« stop »** (bouton de confirmation « Yes, stop automatic publication »), on emploie **« arrêter »** et on reflète **« automatic / automatically »** par **« automatique / automatiquement »** : « Oui, arrêter la publication automatique », « Oui, arrêter la dépublication automatique ».

### États du Record (Record states)

Les états suivent l'anglais **littéralement** (ne pas interpréter). En particulier, **« Not published » ne devient jamais « Brouillon »** : la règle « draft reste Brouillon » s'applique uniquement quand l'anglais dit réellement « Draft » (ex. `item.shortStatus.draft`, `filter.label.draft`).

| Anglais                     | ✅ Français                            |
| --------------------------- | ------------------------------------- |
| Published                   | Publié                                |
| Published (unsaved changes) | Publié (modifications non enregistrées) |
| Not published               | Non publié _(jamais « Brouillon »)_   |
| Unpublished changes         | Modifications non publiées            |
| New record                  | Nouvel élément                        |

**Note d'accord** : « unsaved changes » → « modifications non enregistrées » (cohérent avec « Save » → « Enregistrer »). Les participes de ces états (« Publié », « Non publié ») qualifient un objet (l'élément, l'enregistrement) : l'accord en genre et en nombre reste donc grammatical, masculin par défaut pour « élément » / « enregistrement » (voir « Accord du Participe Passé »).

### Accord du Participe Passé (IMPORTANT)

Le participe passé doit **toujours** s'accorder en genre et en nombre avec le sujet ou le nom qualifié :

| ✅ Correct                        | ❌ Incorrect                   |
| -------------------------------- | ----------------------------- |
| Élément **créé**                 | Élément créée                 |
| Élément **mis** à jour           | Élément mise à jour           |
| Élément **dépublié**             | Élément dépublier             |
| Élément **publié**               | Élément publiée               |
| Le média a été **supprimé**      | Le média a été supprimée      |
| Les éléments ont été **créés**   | Les éléments ont été créées   |

**Rappel** : « Élément » est masculin, « média » est masculin, « filtre » est masculin.

Quand le contexte ne permet pas de déterminer le genre (ex. message générique réutilisé pour plusieurs types d'objets), utiliser le **masculin par défaut** : « Créé. », « Mis à jour. ».

### Titres des Dialogues de Confirmation

Pour les titres des dialogues qui demandent confirmation, utiliser l'**infinitif** avec point d'interrogation :

| Type               | Exemple                   |
| ------------------ | ------------------------- |
| Dialogue confirmer | Supprimer cet élément ?   |
| Dialogue confirmer | Dépublier ce contenu ?    |
| Dialogue confirmer | Restaurer cette version ? |

Le **corps** du dialogue dit la conséquence en une phrase complète avec un point (« L'élément sera supprimé définitivement. Cette action est irréversible. »). Le **bouton** de confirmation est « Oui, » + infinitif (« Oui, supprimer cet élément »).

Pour les **boutons d'action**, utiliser l'**infinitif** (style français courant) :

| Type   | Exemple     |
| ------ | ----------- |
| Bouton | Supprimer   |
| Bouton | Dépublier   |
| Bouton | Enregistrer |

### Heading vs Titre

- **« Heading »** (H1-H6 dans l'éditeur) → **« Titre »** (Titre 1, Titre 2, etc.)
- **« Title »** (champ titre, titre de page) → **« Titre »**

En français, les deux se traduisent par « Titre », mais le contexte les distingue :

| Anglais     | Français           |
| ----------- | ------------------ |
| Heading 1   | Titre 1 / Titre H1 |
| Heading 2   | Titre 2 / Titre H2 |
| Title field | Champ titre        |
| Page title  | Titre de la page   |

### Capitalisation des Titres

En français, contrairement à l'anglais, on ne met **pas** de majuscule à chaque mot d'un titre. Seul le premier mot prend la majuscule (ainsi que les noms propres) :

| ✅ Correct               | ❌ Incorrect (anglicisme) |
| ----------------------- | ------------------------ |
| Paramètres du projet    | Paramètres Du Projet     |
| Gestion des médias      | Gestion Des Médias       |
| Créer un nouvel élément | Créer Un Nouvel Élément  |
| Tableau de bord         | Tableau De Bord          |

Cette règle s'applique aux titres de pages, de sections, de menus, de dialogues et de boutons.

### Ponctuation dans les Messages

| Type de message        | Ponctuation             | Exemple                               |
| ---------------------- | ----------------------- | ------------------------------------- |
| **Erreur/Échec**       | Point `.`               | Impossible d'enregistrer l'élément. Réessaie. |
| **Succès**             | Point `.`               | Élément créé.                         |
| **Description/Info**   | Point `.`               | Ce champ est obligatoire.             |
| **Titre, bouton, label UI** | Aucune             | Enregistrer l'élément                 |

**Règle générale** : les messages sont des phrases complètes qui finissent par un point. **Jamais** de point d'exclamation, même pour une erreur ou pour insister. Jamais « avec succès » ni d'équivalent. Pour un chargement ou une action qui demande plus de données, utiliser le caractère « … » (jamais « ... »).

**Règle importante** : En typographie française, il y a **toujours une espace insécable** avant les signes de ponctuation doubles (`?`, `:`, `;`).

| ✅ Correct                       | ❌ Incorrect                    |
| ------------------------------- | ------------------------------ |
| Supprimer le filtre ?           | Supprimer le filtre?           |

### Pattern pour Messages d'Erreur

Utiliser **toujours** le pattern « Impossible de + infinitif » :

Après la phrase d'erreur vient la prochaine étape. « Réessaie. » seulement pour un échec qui peut passer (réseau, conflit) ; si la personne doit changer quelque chose, dire quoi. L'erreur ne met pas la personne en cause.

| ✅ Correct                                            | ❌ Incorrect                  |
| ---------------------------------------------------- | ---------------------------- |
| Impossible d'enregistrer l'élément. Réessaie.        | Erreur lors de la sauvegarde |
| Impossible de supprimer l'élément. Réessaie.         | N'a pas pu supprimer         |
| Impossible de charger la liste. Recharge la page.    | Échec du chargement          |

### Média (IMPORTANT)

Le terme anglais **« asset »** se traduit **toujours** par **« média »**. **Ne jamais** laisser « asset » en anglais, ni traduire par « actif » ou « élément multimédia ».

| ✅ Correct               | ❌ Incorrect             |
| ----------------------- | ----------------------- |
| Supprimer le média      | Supprimer l'asset       |
| Les médias sélectionnés | Les assets sélectionnés |
| Ce média est utilisé    | Cet actif est utilisé   |

**Genre** : masculin → « le média », « les médias », « un média », « ce média »

### Listes (Bulleted/Numbered)

- **Bulleted list** → **Liste à puces**
- **Numbered list** → **Liste numérotée**

### Environment

Le terme **« environment »** se traduit par **« environnement »** en français :

| Anglais             | Français                |
| ------------------- | ----------------------- |
| sandbox environment | environnement sandbox   |
| primary environment | environnement principal |
| all environments    | tous les environnements |

### Déplier/Replier

- **« Expand »** → **« Déplier »**
- **« Collapse »** → **« Replier »**

| Anglais      | Français     |
| ------------ | ------------ |
| Expand       | Déplier      |
| Expand all   | Tout déplier |
| Collapse     | Replier      |
| Collapse all | Tout replier |

### Enregistrer (IMPORTANT)

Le terme **« Save »** se traduit **toujours** par **« Enregistrer »**. **Ne jamais** utiliser « Sauvegarder ».

| ✅ Correct                | ❌ Incorrect              |
| ------------------------ | ------------------------ |
| Enregistrer              | Sauvegarder              |
| Enregistrer l'élément    | Sauvegarder l'élément    |
| Enregistrer et continuer | Sauvegarder et continuer |

## Ce qui Sonne Naturel dans un SaaS Français

### Ton et Style

1. **Tutoiement** : Utilise « tu » de manière cohérente dans toute l'interface. Le tutoiement est le standard des SaaS modernes qui s'adressent à un public technique (développeurs, content managers).

2. **Messages concis** : Préfère les formulations directes et courtes :
   - ✅ « Élément créé. »
   - ❌ « L'élément que tu as créé a bien été enregistré. »

3. **Éviter le passif excessif** : Préfère la voix active quand c'est naturel :
   - ✅ « Impossible d'enregistrer l'élément. Réessaie. »
   - ❌ « L'élément n'a pas pu être enregistré. »

4. **Utiliser des verbes d'action** pour les boutons :
   - ✅ « Enregistrer », « Supprimer », « Publier »
   - ❌ « Sauvegarde », « Suppression », « Publication »

### Formulations Naturelles

| Anglais                      | Français naturel          |
| ---------------------------- | ------------------------- |
| Are you sure you want to…?   | Tu veux vraiment… ?       |
| Created                      | Créé                      |
| Could not create             | Impossible de créer       |
| Please wait                  | Patiente un instant       |
| Loading…                     | Chargement…               |
| No items found               | Aucun élément trouvé      |
| Something went wrong         | Une erreur s'est produite |
| Try again                    | Réessayer                 |
| Learn more                   | En savoir plus            |
| Get started                  | Commencer                 |
| Sign in / Log in             | Se connecter              |
| Sign out / Log out           | Se déconnecter            |
| Sign up                      | S'inscrire                |

### Éviter les Anglicismes Inutiles

| ❌ Anglicisme | ✅ Français correct    |
| ------------ | --------------------- |
| Uploader     | Téléverser / Importer |
| Checker      | Vérifier              |
| Updater      | Mettre à jour         |
| Deleter      | Supprimer             |
| Saver        | Enregistrer           |

Mais conserver les termes techniques établis : **API**, **webhook**, **token**, **plugin**, **build**, **deploy**.

## Glossaire

```
"Add" → "Ajouter"
"API Token" → "Token d'API"
"Asset" → "Média"
"Block" → "Bloc"
"Build" → "Build" (ne pas traduire)
"Cancel" → "Annuler"
"Collection" → "Collection"
"Content" → "Contenu"
"Create" → "Créer"
"Custom" → "Personnalisé"
"Dashboard" → "Tableau de bord"
"DatoCMS Support" → "Support DatoCMS"
"Delete" → "Supprimer"
"Deploy" → "Déployer" / "Déploiement"
"Draft" → "Brouillon"
"Duplicate" → "Dupliquer"
"Edit" → "Modifier"
"Editor" → "Éditeur"
"Environment" → "Environnement"
"Error" → "Erreur"
"Field" → "Champ"
"File" → "Fichier"
"Filter" → "Filtre"
"Folder" → "Dossier"
"Image" → "Image"
"Information" → "Informations" (toujours au pluriel)
"Item" → "Élément"
"Locale" → "Langue" ou "Locale"
"Media Area" → "Espace médias" ou "Médiathèque"
"Menu item" → "Élément de menu"
"Model" → "Modèle"
"Permissions" → "Autorisations" ou "Permissions"
"Plugin" → "Plugin" (ne pas traduire)
"Preview" → "Aperçu"
"Private" → "Privé"
"Project" → "Projet"
"Publish" → "Publier"
"Record" → "Élément" ou "Enregistrement"
"Remove" → "Retirer"
"Role" → "Rôle"
"Save" → "Enregistrer" (jamais "Sauvegarder")
"Schema" → "Schéma"
"Search" → "Rechercher"
"Selected" → "Sélectionné(s)"
"Settings" → "Paramètres"
"Sidebar" → "Barre latérale"
"Success" → "Succès"
"Tag" → "Tag" (ne pas traduire)
"Title" → "Titre"
"Token" → "Token" (ne pas traduire)
"Unpublish" → "Dépublier"
"Update" → "Mettre à jour"
"Upload" → "Téléverser" ou "Importer"
"User" → "Utilisateur"
"Webhook" → "Webhook" (ne pas traduire)
```