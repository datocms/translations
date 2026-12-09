# Guia de Tradução para Português Brasileiro do DatoCMS

Este guia define as regras para garantir consistência nas traduções em português brasileiro da interface do DatoCMS.

## Tom e Estilo do Texto de Origem

O texto de origem em inglês segue as regras de texto do produto no `AGENTS.md` da raiz do repositório ("Words of the UI"). A tradução mantém o mesmo tom calmo e completo, sem dramatizar. Estas regras têm prioridade sobre qualquer exemplo mais antigo deste guia:

- **Sem pontos de exclamação**, nunca. Sem "Desculpe", "Ops" ou equivalentes. Sem emoticons.
- **Sem "com sucesso"** nem equivalentes. O particípio já diz que funcionou.
- **Sucesso**: coisa + particípio + ponto. "Registro salvo."
- **Erro**: "Não foi possível" + infinitivo + ponto. Depois, o próximo passo. "Não foi possível salvar o registro. Tente novamente."
- **Confirmação**: o título termina em "?"; o corpo diz a consequência; o botão é "Sim, " + verbo. "Excluir registro?" / "O registro será excluído permanentemente. Esta ação não pode ser desfeita." / "Sim, excluir este registro"
- **"Por favor"** só quando se pede mesmo um favor. Uma instrução começa pelo verbo.
- **Mensagens** (erro, aviso, confirmação, dica, estado vazio) são frases completas e terminam em ponto. **Títulos, botões, labels e itens de menu** não levam ponto.
- **Reticências**: use o caractere "…", nunca "…", para estados de carregamento e para ações que pedem mais dados ("Carregando…").

## Regras Fundamentais

- **"Você" formal** em toda a interface (nunca "tu" ou tratamento excessivamente informal)
- **Termos técnicos em inglês** (build, deploy, webhook, adapter, schema, hook, payload, sandbox)
- **Concordância verbal e nominal** adequada ao gênero e número
- **"por favor"** sempre duas palavras (nunca "porfavor"), e só para um favor real
- **Gerúndio brasileiro**: Use "está fazendo" (não "está a fazer" do português europeu)
- **Confirmações**: Use "Tem certeza" (não "Tem a certeza" do português europeu)

## Linguagem sem gênero

O português brasileiro tem flexão de gênero, mas quando um texto se dirige ao **usuário** (cujo gênero é desconhecido), evite particípios e adjetivos que exijam concordância de gênero (por exemplo "bem-vindo", "conectado", "logado", "pronto", "certo"). Prefira reformulações neutras, normalmente com formas verbais.

Observação sobre "Tem certeza": em pt-BR "certeza" é um substantivo, então "Tem certeza de que deseja…?" **não** força gênero e continua aceitável (ver Regras Fundamentais). O problema de gênero só aparece com particípios e adjetivos que concordam com o usuário. Sempre que possível, ainda assim prefira a forma verbal direta ("Deseja…?", "Quer…?").

| ✅ Neutro                            | ❌ Gênero forçado                     |
| ----------------------------------- | ------------------------------------ |
| "Boas-vindas."                      | "Seja bem-vindo."                    |
| "Que bom ter você por aqui."        | "Bem-vindo."                         |
| "Acesso realizado."                 | "Conectado, seja bem-vindo."         |
| "Deseja continuar?"                 | "Você está certo de que quer continuar?" |
| "Você precisa fazer login"          | "Você precisa estar logado"          |

**Estratégias**: prefira formas verbais ("Deseja…?", "Quer…?", "Você precisa…") em vez de adjetivos de estado ("Você está pronto/conectado/certo"). Para mensagens de boas-vindas, evite "Bem-vindo" e use formas neutras ("Boas-vindas", "Que bom ter você por aqui").

**IMPORTANTE**: esta regra vale para **qualquer pessoa cujo gênero desconhecemos**, não só para quem lê mas também para uma terceira pessoa (quem editou um registro, quem foi convidada para o projeto). Particípios e adjetivos que se referem a **objetos** (registro, arquivo, ambiente) mantêm a concordância de gênero normal: "registro publicado", "arquivo removido", "ambiente excluído".

## Substantivos Interpolados (IMPORTANTE)

Um placeholder que contém um nome escolhido pelo cliente — modelo, bloco, campo, ambiente, tipo de dado — não tem gênero nem número previsíveis. **Nenhuma palavra da frase pode concordar com ele.**

O problema é concreto: se um modelo se chamar "Galeria", `Novo {itemType}` mostra "Novo Galeria" em vez de "Nova galeria".

### Padrões seguros

| Padrão                                                                                  | Exemplo                            | Chave                                     |
| --------------------------------------------------------------------------------------- | ---------------------------------- | ----------------------------------------- |
| **Verbo + objeto nu** (sem artigo nem adjetivo)                                          | Adicionar {name}                   | `newItem.title`                           |
| **Substantivo de ancoragem** (um nome escolhido por nós: registro, modelo, bloco, valor) | Ir para o modelo {model_api_key}   | `item.gotoModel`                          |
| **Aspas ou estilo código** para API keys e identificadores                                | Remover item do menu "{name}"      | `messages.confirm.destroyMenuItem.title` |

**O substantivo de ancoragem é o truque a lembrar**: assim que a frase contém um nome escolhido por *nós*, artigos, adjetivos e contrações concordam com ele, e o placeholder fica como aposto nu ao lado. Em "Ir para **o** modelo {model_api_key}", o "o" é legítimo porque concorda com *modelo*, não com o placeholder.

### Nunca

| ❌ Errado                                        | Por quê                                     | ✅ Correto                                                         |
| ----------------------------------------------- | ------------------------------------------- | ------------------------------------------------------------------ |
| Novo {itemType}                                 | adjetivo antes do placeholder               | Adicionar {itemType}                                               |
| Criar novo {model_api_key}                      | adjetivo antes do placeholder               | Criar um registro {model_api_key}                                  |
| Insira um {inputTypeName}                       | artigo antes do placeholder                 | Insira um valor do tipo {inputTypeName}                            |
| Insira {inputTypeName}s separados por vírgula   | plural por sufixo + particípio concordado   | Insira valores do tipo {inputTypeName} separados por vírgula       |
| Mudar para o {environment}                      | artigo antes do placeholder                 | Mudar para o ambiente {environment}                                |

**Vale também para as nossas próprias strings**: `{inputTypeName}` vem de `filter.fieldType.*`, portanto é nosso, mas o gênero muda conforme o tipo ("uma data", "um booleano", "um status"). Nenhum artigo serve para todos.

## Regras de Disambiguação

### Collection (IMPORTANTE)

Em inglês, "collection" indica duas coisas diferentes. Em português, use duas palavras diferentes.

| Inglês                                                       | ✅ Correto                                       |
| ------------------------------------------------------------ | ----------------------------------------------- |
| lista de registros (a página com os registros de um modelo, "list") | lista ("Voltar para a lista", "Posição na lista") |
| collection de assets (uma pasta da Área de Arquivos)         | coleção ("Mover para a coleção", "Coleção de assets") |

### Unpublish/Unpublishing

O termo é **traduzido** para português:

| Inglês       | Português                  |
| ------------ | -------------------------- |
| Unpublish    | Despublicar                |
| Unpublishing | Despublicação              |
| Unpublished  | Despublicado/Não publicado |

### Agendamento (Schedule / Scheduling) (IMPORTANTE)

Para publicações e despublicações diferidas no tempo, use **sempre uma única família coerente**: **agendar / agendado / agendamento**. São **proibidas** as variantes concorrentes "programar / programado / programação" nesse contexto. **Nunca** traduza "scheduled" como "automática" ou "futura".

Exceção: "scheduled maintenance" continua sendo "manutenção programada", pois é um termo fixo já estabelecido fora do contexto de agendamento de registros.

| Inglês                  | ✅ Correto                     | ❌ Incorreto                    |
| ----------------------- | ----------------------------- | ------------------------------ |
| to schedule (verbo)     | agendar                       | programar                      |
| scheduled (… para)      | agendada para                 | programada para                |
| schedule (o plano)      | agendamento                   | programação                    |
| Add new schedule        | Adicionar novo agendamento    | Adicionar nova programação     |
| Scheduled publishing at | Publicação agendada para      | Publicação programada para     |
| Scheduled unpublishing at | Despublicação agendada para | Despublicação programada para  |

Um "agendamento" (a regra diferida única) cobre **tanto a publicação quanto a despublicação**: títulos genéricos não devem assumir um contexto exclusivo de publicação.

**Cancelar um agendamento**: use **sempre o mesmo verbo "cancelar"** em todos os pontos (título do diálogo, toast de sucesso e erro), para que confirmação e mensagem final usem o mesmo verbo. Exceções de espelhamento: o botão genérico "Cancelar"; "parar" quando o inglês realmente diz "stop" (por exemplo "stop automatic publication"); "automática/automaticamente".

| Inglês                                       | ✅ Correto                                       |
| -------------------------------------------- | ---------------------------------------------- |
| Cancel scheduled publication?                | Cancelar publicação agendada?                  |
| Scheduled publication canceled.              | Agendamento da publicação cancelado.           |
| Could not cancel scheduled publication.      | Não foi possível cancelar o agendamento da publicação. Tente novamente. |
| Yes, stop automatic publication              | Sim, parar publicação automática               |

### Estados do registro (Record states)

Os estados seguem o inglês **literalmente** (não interprete):

| Inglês                      | Português                       |
| --------------------------- | ------------------------------- |
| Published                   | Publicado                       |
| Published (unsaved changes) | Publicado (alterações não salvas) |
| Not published               | Não publicado                   |
| Unpublished changes         | Alterações não publicadas       |

**"Not published" não pode virar "Rascunho"**: a regra de manter "Rascunho" vale apenas quando o inglês realmente diz "Draft" (por exemplo "item.shortStatus.draft").

### Environment/Ambiente

O termo é **traduzido** para português:

| Inglês                | Português                 |
| --------------------- | ------------------------- |
| Current environment   | Ambiente atual            |
| Switch to environment | Mudar para o ambiente     |
| Environment settings  | Configurações de ambiente |

### Títulos de Diálogos de Confirmação

Para títulos de diálogos que pedem confirmação, usar o **infinitivo** com ponto de interrogação:

| Tipo                   | Exemplo                         |
| ---------------------- | ------------------------------- |
| Diálogo de confirmação | "Remover registro?"             |
| Diálogo de confirmação | "Cancelar publicação agendada?" |
| Diálogo de confirmação | "Despublicar registros filhos?" |

O corpo do diálogo diz a consequência, em frase completa com ponto. O botão de confirmação é "Sim, " + verbo no infinitivo:

| Parte  | Exemplo                                                                        |
| ------ | ------------------------------------------------------------------------------ |
| Título | "Remover registro?"                                                            |
| Corpo  | "O registro será removido permanentemente. Esta ação não pode ser desfeita."   |
| Botão  | "Sim, remover este registro"                                                   |

Para **botões de ação**, usar o **infinitivo** (não imperativo):

| Tipo  | Exemplo       |
| ----- | ------------- |
| Botão | "Publicar"    |
| Botão | "Remover"     |
| Botão | "Despublicar" |

### Heading vs Título

- **"Heading"** (H1-H6 em editor de texto) → **"Cabeçalho"**
- **"Title"** (campo título, título de página) → **"Título"**

| Inglês      | Português        |
| ----------- | ---------------- |
| Heading 1   | Cabeçalho 1      |
| Heading 2   | Cabeçalho 2      |
| Title field | Campo título     |
| Page title  | Título da página |

### Pontuação nas Mensagens

| Tipo de mensagem          | Pontuação                 | Exemplo                                                  |
| ------------------------- | ------------------------- | -------------------------------------------------------- |
| **Erro/Falha**            | Ponto `.`                 | "Não foi possível salvar o registro. Tente novamente."   |
| **Sucesso**               | Ponto `.`                 | "Registro salvo."                                        |
| **Descrição/Info/Dica**   | Ponto `.`                 | "Este campo é obrigatório."                              |
| **Título de confirmação** | Ponto de interrogação `?` | "Remover registro?"                                      |
| **Label, botão, título, item de menu** | Sem pontuação | "Salvar registro"                                    |

**Regra geral**: nunca use ponto de exclamação. Uma mensagem é uma frase completa e termina em ponto; um título, botão ou label não leva ponto.

### Padrão para Mensagens de Erro

Usar **sempre** o padrão "Não foi possível + infinitivo" e, em seguida, o próximo passo. O erro não culpa a pessoa. "Tente novamente." só serve para uma falha que pode passar (rede, conflito); quando a pessoa precisa mudar algo, diga o quê:

| Exemplo completo                                                      |
| --------------------------------------------------------------------- |
| Não foi possível remover o registro. Tente novamente.                 |
| Não foi possível salvar o registro. Verifique os campos assinalados.  |


| ✅ Correto                 | ❌ Incorreto          |
| ------------------------- | -------------------- |
| Não foi possível salvar   | Impossível salvar    |
| Não foi possível remover  | Não posso remover    |
| Não foi possível carregar | Erro no carregamento |

### Expand/Collapse

Para ações de expansão e recolhimento de elementos de UI:

- **"Expand"** → **"Expandir"**
- **"Collapse"** → **"Recolher"**

| Inglês       | Português     |
| ------------ | ------------- |
| Expand       | Expandir      |
| Expand all   | Expandir tudo |
| Collapse     | Recolher      |
| Collapse all | Recolher tudo |

**Nunca traduzir** "collapse" como "comprimir", "fechar" ou "minimizar".

### Listas (Bulleted/Numbered)

- **Bulleted list** → **Lista de pontos** (não "Lista com marcadores")
- **Numbered list** → **Lista numérica** (não "Lista numerada")

### Delete vs Remove

- **"Delete"** (exclusão permanente) → **"Excluir"** ou **"Remover"**
- **"Remove"** (remoção de referência) → **"Remover"**

Ambos os termos são aceitáveis, mas manter consistência dentro do mesmo contexto.

## Glossário

```
"Add" → "Adicionar"
"Block" → "Bloco"
"Build trigger" → "Build trigger" (manter em inglês)
"Custom asset storage" → "Armazenamento de assets personalizado"
"DatoCMS Support" → "Suporte DatoCMS"
"DatoCMS-hosted assets" → "Assets hospedados pelo DatoCMS"
"Delete asset collection" → "Excluir coleção de assets"
"direct download URL" → "URL de download direto"
"dragging and dropping" → "arrastar e soltar"
"Editor's Preferences" → "Preferências do editor"
"Environment fast-fork" → "Fast-fork do ambiente"
"Error reporter" → "Relatório de erros"
"Facebook video" → "Vídeo do Facebook"
"Field appearance plugin" → "Plugin de aparência do campo"
"File type" → "Tipo de arquivo"
"information" → "informações"
"internet connection" → "conexão com a internet"
"item" → "registro"
"locales" → "idiomas"
"Menu item" → "Item de menu"
"Permissions" → "Permissões"
"platform" → "plataforma"
"private" → "privado"
"project" → "projeto"
"publicly accessible" → "acessível publicamente"
"Read-only mode" → "Modo somente leitura"
"restricted" → "restrito"
"scheduled maintenance" → "manutenção programada"
"Selected" → "Selecionados"
"selected" → "selecionado"
"selector" → "seletor"
"sidebar" → "barra lateral"
"tags" → "marcadores" ou "tags"
"Upload endpoint" → "Endpoint de upload"
"User account" → "Conta de usuário"
"video platform" → "plataforma de vídeo"
"video provider" → "provedor de vídeo"
"Vimeo URL" → "URL do Vimeo"
"YouTube URL" → "URL do YouTube"
```
