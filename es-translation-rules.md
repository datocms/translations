# Guía de Traducción al Español de DatoCMS

Esta guía define las reglas para garantizar consistencia en las traducciones al español de la interfaz de DatoCMS.

## Tono del producto

El inglés de origen sigue las reglas de texto del producto del `AGENTS.md` raíz del repositorio ("Words of the UI"). La traducción mantiene el mismo tono sereno y completo:

- **Sin signos de exclamación, nunca** (ni `!` ni `¡…!`). Sin "Lo sentimos", "Ups" ni emoticonos.
- **Sin "con éxito"** ni equivalentes: el pasado ya dice que funcionó ("Registro guardado.").
- **Éxito**: cosa + participio, con punto ("Registro guardado.").
- **Error**: "No se pudo" + infinitivo, y después el siguiente paso ("No se pudo guardar el registro. Inténtalo de nuevo.").
- **Confirmación**: título con ¿…?, cuerpo con la consecuencia, botón "Sí, " + verbo.
- **"Por favor"** solo cuando pedimos un favor real. Una instrucción empieza con el verbo ("Selecciona un modelo.").
- **Los mensajes son frases completas que terminan en punto**; los títulos, botones, etiquetas y elementos de menú no llevan punto.
- Usa el carácter "…", nunca tres puntos ("...").

## Reglas Fundamentales

- **"Tú" informal** en toda la interfaz (nunca "usted" o "vosotros")
- **Términos técnicos en inglés** (build, deploy, webhook, adapter, schema, hook, payload, sandbox)
- **Concordancia verbal y de género** adecuada
- **"por favor"** siempre dos palabras (nunca "porfavor"), y solo para un favor real

## Lenguaje sin género

El español es un idioma con género gramatical. Cuando un texto **se dirige al usuario** (cuyo género se desconoce), evita adjetivos y participios que exijan concordancia de género. Reformula con construcciones verbales neutras.

**IMPORTANTE**: Esta regla aplica a **cualquier persona cuyo género desconocemos**, no solo a quien lee sino también a una tercera persona (quien editó un registro, quien fue invitada al proyecto). Los participios y adjetivos que se refieren a **objetos** (registro, asset, entorno, versión) sí mantienen la concordancia de género normal ("versión publicada", "publicación programada", "registro despublicado").

Estrategias:

- Prefiere formas verbales ("¿Quieres…?", "¿Confirmas…?", "Debes…") en lugar de adjetivos de estado ("¿Estás seguro?", "¿Estás listo?", "Estás conectado").
- En mensajes de bienvenida, evita "Bienvenido" (con género); usa formas neutras sin exclamación como "Te damos la bienvenida." o "Empecemos."

| ✅ Correcto (neutro)                          | ❌ Incorrecto (con género)                                  |
| -------------------------------------------- | --------------------------------------------------------- |
| ¿Quieres eliminar este registro?             | ¿Estás seguro de que quieres eliminar este registro?      |
| ¿Confirmas que quieres salir de la página?   | ¿Estás seguro de que quieres salir de la página?          |
| Te damos la bienvenida. / Empecemos.         | Bienvenido. / Bienvenido a bordo.                         |
| Debes iniciar sesión                         | Tienes que estar conectado / logueado                     |

## Sustantivos Interpolados (IMPORTANTE)

Un placeholder que contiene un nombre elegido por el cliente — modelo, bloque, campo, entorno, tipo de dato — no tiene género ni número predecibles. **Ninguna palabra de la frase debe concordar con él.**

El problema es concreto: si un modelo se llama "Página", `Nuevo {itemType}` muestra "Nuevo Página" en lugar de "Nueva página".

### Patrones seguros

| Patrón                                                                             | Ejemplo                                | Clave                                     |
| ---------------------------------------------------------------------------------- | -------------------------------------- | ----------------------------------------- |
| **Verbo + objeto desnudo** (sin artículo ni adjetivo)                               | Añadir {name}                          | `newItem.title`                           |
| **Sustantivo ancla** (un nombre que elegimos nosotros: registro, modelo, bloque, valor) | Ir al modelo {model_api_key}           | `item.gotoModel`                          |
| **Comillas o estilo código** para API keys e identificadores                        | ¿Eliminar elemento de menú "{name}"?   | `messages.confirm.destroyMenuItem.title` |

**El sustantivo ancla es el truco a recordar**: en cuanto la frase contiene un nombre que hemos elegido *nosotros*, artículos, adjetivos y contracciones concuerdan con él, y el placeholder queda como aposición desnuda al lado. En "Ir **al** modelo {model_api_key}", el "al" es legítimo porque concuerda con *modelo*, no con el placeholder.

### Nunca

| ❌ Incorrecto                                  | Por qué                                    | ✅ Correcto                                                     |
| --------------------------------------------- | ------------------------------------------ | -------------------------------------------------------------- |
| Nuevo {itemType}                               | adjetivo antes del placeholder             | Añadir {itemType}                                               |
| Crear nuevo {model_api_key}                    | adjetivo antes del placeholder             | Crear un registro {model_api_key}                               |
| Inserta un {inputTypeName}                     | artículo antes del placeholder             | Inserta un valor de tipo {inputTypeName}                        |
| Inserta {inputTypeName} separados por comas    | participio concordado tras el placeholder  | Inserta valores de tipo {inputTypeName} separados por comas     |
| Cambiar a {environment}                        | queda desnudo, sin ancla                   | Cambiar al entorno {environment}                                |

**También con nuestras propias cadenas**: `{inputTypeName}` viene de `filter.fieldType.*`, así que lo controlamos nosotros, pero el género cambia según el tipo ("una fecha", "un booleano", "un estado"). Ningún artículo sirve para todos.

## Reglas de Disambiguación

### Collection (IMPORTANTE)

En inglés "collection" indica dos cosas distintas. En español usa dos palabras distintas.

| Inglés                                                     | ✅ Correcto                                     |
| ---------------------------------------------------------- | ---------------------------------------------- |
| lista de registros (la página con los registros de un modelo, "list") | lista ("Volver a la lista", "Posición en la lista") |
| collection de assets (una carpeta de la Media Area)        | colección ("Mover a colección", "Colección de assets") |

### Unpublish/Unpublishing (IMPORTANTE)

El término se **traduce** consistentemente como **"despublicar"**:

| Inglés       | Español                    |
| ------------ | -------------------------- |
| Unpublish    | Despublicar                |
| Unpublishing | Despublicación             |
| Unpublished  | Despublicado/Sin publicar  |

| ✅ Correcto                        | ❌ Incorrecto                         |
| --------------------------------- | ------------------------------------ |
| Despublicar el registro           | Anular la publicación del registro   |
| No se pudo despublicar            | No se pudo quitar la publicación     |
| Registros despublicados           | Publicación de registros anulada     |

**Nunca usar** "anular la publicación", "quitar publicación", o variantes similares.

### Estado "Updated" (IMPORTANTE)

El estado "Updated" en inglés significa **"Cambios sin publicar"**, NO "Actualizado":

| Inglés             | ✅ Español correcto       | ❌ Español incorrecto |
| ------------------ | ------------------------ | -------------------- |
| Unpublished changes | Cambios sin publicar     | Actualizado          |
| Updated            | Cambios sin publicar     | Actualizado          |

Este estado indica que hay cambios guardados que aún no se han publicado.

### Record vs Entry

Usar **siempre** "registro" para traducir "record" o "entry":

| ✅ Correcto                      | ❌ Incorrecto                    |
| ------------------------------- | ------------------------------- |
| No se pudo eliminar el registro | No se pudo eliminar la entrada  |
| No se pudo publicar el registro | No se pudo publicar la entrada  |

### Títulos de Diálogos de Confirmación

Para títulos de diálogos que piden confirmación, usar el **infinitivo** con signos de interrogación:

| Tipo                    | Ejemplo                          |
| ----------------------- | -------------------------------- |
| Diálogo de confirmación | "¿Eliminar este registro?"       |
| Diálogo de confirmación | "¿Cancelar la publicación?"      |
| Diálogo de confirmación | "¿Despublicar registros hijos?"  |

El **cuerpo** del diálogo dice la consecuencia en una frase completa con punto ("El registro se eliminará de forma permanente. No se puede deshacer."). El **botón** de confirmación es "Sí, " + verbo en infinitivo ("Sí, eliminar este registro").

**IMPORTANTE**: En español, los signos de interrogación van al **inicio** (¿) y al **final** (?).

| ✅ Correcto                    | ❌ Incorrecto              |
| ----------------------------- | ------------------------- |
| ¿Eliminar filtro?             | Eliminar filtro           |
| ¿Quitar referencias?          | Quitar referencias?       |
| ¿Eliminar traducción {locale}? | Eliminar traducción {locale} |

Para **botones de acción**, usar el **infinitivo**:

| Tipo   | Ejemplo      |
| ------ | ------------ |
| Botón  | "Publicar"   |
| Botón  | "Eliminar"   |
| Botón  | "Despublicar"|

### Patrón para Mensajes de Error

Usar **siempre** el patrón "No se pudo + infinitivo" (forma impersonal):

Después de la frase de error viene el siguiente paso. "Inténtalo de nuevo." solo cuando el fallo puede pasar (red, conflicto); si la persona debe cambiar algo, di qué.

| ✅ Correcto                                                  | ❌ Incorrecto              |
| ----------------------------------------------------------- | ------------------------- |
| No se pudo guardar el registro. Inténtalo de nuevo.         | No pudimos guardar        |
| No se pudo eliminar el registro. Inténtalo de nuevo.        | Imposible eliminar        |
| No se pudo cargar la lista. Recarga la página.              | Error en la carga         |
| No se pudieron publicar los registros. Inténtalo de nuevo.  | No pudimos publicar       |

**Nunca usar** la primera persona del plural ("No pudimos…"). El error no culpa a la persona.

### Puntuación en Mensajes

| Tipo de mensaje      | Puntuación                | Ejemplo                              |
| -------------------- | ------------------------- | ------------------------------------ |
| **Error/Fallo**      | Punto `.`                 | "No se pudo guardar el registro. Inténtalo de nuevo." |
| **Éxito**            | Punto `.`                 | "Registro guardado."                 |
| **Descripción/Info** | Punto `.`                 | "Este campo es obligatorio."         |
| **Título, botón, label de UI** | Sin puntuación  | "Guardar registro"                   |

**Regla general**: Los mensajes son frases completas y terminan en punto. **Nunca** se usan signos de exclamación (ni `¡` ni `!`), ni siquiera para errores o para dar énfasis. Nunca se escribe "con éxito" ni equivalentes. Para una carga o una acción que pide más datos, usa el carácter "…" (nunca "...").

### Expand/Collapse

Para acciones de expansión y contracción de elementos de UI:

- **"Expand"** → **"Expandir"** (infinitivo) / **"Expande"** (imperativo informal)
- **"Collapse"** → **"Contraer"** (infinitivo) / **"Contrae"** (imperativo informal)

| Inglés       | Español (infinitivo) |
| ------------ | -------------------- |
| Expand       | Expandir             |
| Expand all   | Expandir todo        |
| Collapse     | Contraer             |
| Collapse all | Contraer todo        |

**Nunca traducir** "expand" como "desplegar" ni "collapse" como "comprimir" o "cerrar".

### Heading vs Título

- **"Heading"** (H1-H6 en editor de texto) → **"Encabezado"**
- **"Title"** (campo título, título de página) → **"Título"**

| Inglés      | Español          |
| ----------- | ---------------- |
| Heading 1   | Encabezado 1     |
| Heading 2   | Encabezado 2     |
| Title field | Campo de título  |
| Page title  | Título de página |

### Listas (Bulleted/Numbered)

- **Bulleted list** → **Lista con viñetas** (no "Lista de puntos")
- **Numbered list** → **Lista numerada**

### Environment

El término **"environment"** se **traduce** como **"entorno"**:

| Inglés              | Español                  |
| ------------------- | ------------------------ |
| Current environment | Entorno actual           |
| Switch to           | Cambiar a                |
| Sandbox environment | Entorno sandbox          |
| Primary environment | Entorno principal        |

### Programación (Schedule/Scheduling) (IMPORTANTE)

Para publicaciones y despublicaciones diferidas en el tiempo, usar **SIEMPRE** una sola familia coherente: **programar** (verbo), **programado/programada** (adjetivo), **programación** (el plan). Están **prohibidas** las variantes concurrentes ("planificar", "agendar", "schedular", "prevista"). **Nunca traducir** "scheduled" como "automática" ni "futura".

| Inglés                   | ✅ Correcto                     | ❌ Incorrecto                          |
| ------------------------ | ------------------------------ | ------------------------------------- |
| Schedule (verbo)         | Programar                      | Agendar / Planificar                  |
| Scheduled (adjetivo)     | Programado / Programada        | Previsto / Automático / Futuro        |
| Schedule (el plan)       | Programación                   | Planificación / Agenda                |
| Add new schedule         | Agregar nueva programación     | Añadir nueva planificación            |
| Scheduled publishing at  | Publicación programada el      | Publicación prevista / automática     |
| Scheduled unpublishing at| Despublicación programada el   | Despublicación prevista               |

Una **"programación"** (la regla diferida única) cubre **tanto la publicación como la despublicación**: los títulos genéricos no deben asumir un contexto exclusivo de publicación (ej. "Programación de publicación", "Registro completo").

**Cancelar una programación**: usar **siempre el mismo verbo, "cancelar"**, en todas partes (título del diálogo, toast de éxito y error), de modo que el diálogo de confirmación y el toast final coincidan.

| Inglés                                         | ✅ Español                                     |
| ---------------------------------------------- | --------------------------------------------- |
| Cancel scheduled publication?                  | ¿Cancelar la publicación programada?          |
| Scheduled publication canceled.                | Publicación programada cancelada.             |
| Could not cancel the scheduled publication. Try again. | No se pudo cancelar la publicación programada. Inténtalo de nuevo. |

Excepciones de espejo (donde **no** se usa "cancelar"):

- Botón genérico "Cancel" → **"Cancelar"** (acción genérica, sin objeto).
- "Stop" cuando el inglés realmente dice stop: "Yes, stop automatic publication" → **"Sí, detener la publicación automática"**.
- "automatic/automatically" → **"automática/automáticamente"**.

**Consistencia**: usar **"… programada el"** para las columnas y metadatos de fecha (evitar el uso aislado de "… programada para").

### Estados del registro (Record states)

Los estados del registro siguen el inglés **literalmente** (no interpretar). En particular, **"Not published" NO debe convertirse en "Borrador"**: la regla de "Borrador" solo aplica cuando el inglés dice realmente "Draft".

| Inglés                        | ✅ Español                       |
| ----------------------------- | ------------------------------- |
| Published                     | Publicado                       |
| Published (unsaved changes)   | Publicado (cambios no guardados) |
| Not published                 | No publicado                    |
| Not published (unsaved changes) | No publicado (cambios no guardados) |
| New record                    | Nuevo registro                  |
| Unpublished changes           | Cambios sin publicar            |

Esta tabla es coherente con la sección **Estado "Updated"**: el estado interno "updated" se muestra como **"Cambios sin publicar"**, nunca "Actualizado".

## Glosario

```
"Add" → "Agregar" o "Añadir"
"Block" → "Bloque"
"Custom asset storage" → "Almacenamiento de assets personalizado"
"DatoCMS Support" → "Soporte de DatoCMS"
"DatoCMS-hosted assets" → "Assets alojados en DatoCMS"
"Delete asset collection" → "Eliminar colección de assets"
"direct download URL" → "URL de descarga directa"
"dragging and dropping" → "arrastrando y soltando"
"Editor's Preferences" → "Preferencias del editor"
"Environment fast-fork" → "Fast-fork del entorno"
"Error reporter" → "Reporte de errores"
"Facebook video" → "Video de Facebook"
"Field appearance plugin" → "Plugin de apariencia del campo"
"File type" → "Tipo de archivo"
"information" → "información"
"internet connection" → "conexión a internet"
"item" → "registro"
"locales" → "idiomas"
"Menu item" → "Elemento de menú"
"Permissions" → "Permisos"
"platform" → "plataforma"
"private" → "privado"
"project" → "proyecto"
"publicly accessible" → "accesible públicamente"
"Read-only mode" → "Modo de solo lectura"
"restricted" → "restringido"
"scheduled maintenance" → "mantenimiento programado"
"Selected" → "Seleccionados"
"selected" → "seleccionado"
"selector" → "selector"
"sidebar" → "barra lateral"
"tags" → "etiquetas"
"Upload endpoint" → "Endpoint de carga"
"User account" → "Cuenta de usuario"
"video platform" → "plataforma de video"
"video provider" → "proveedor de video"
"Vimeo URL" → "URL de Vimeo"
"YouTube URL" → "URL de YouTube"
```
