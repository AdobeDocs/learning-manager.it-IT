---
description: Collega i tuoi assistenti AI e gli strumenti dell’agente direttamente alle funzionalità dell’assistente Allievo di Adobe Learning Manager utilizzando il protocollo Apertura Agente2Agente (A2A).
jcr-language: en_us
title: Supporto A2A
exl-id: 888e7b3c-f22c-433a-abc7-8a51890b77bd
contentowner: mmanuel
internal-label: Learning Manager
source-git-commit: 06b32934ea1219574ed03ec605520f97f8f35d31
workflow-type: tm+mt
source-wordcount: '4195'
ht-degree: 1%
---

# Supporto di Agent2Agent (A2A) per Adobe Learning Manager

Adobe Learning Manager espone un agente assistente Allievo, `almLearnerAssistant`, sul protocollo A2A aperto. Qualsiasi client compatibile con A2A (inclusi i tuoi agenti personalizzati o assistenti AI di terze parti supportati) può scoprire le sue funzionalità e chiamarlo direttamente, utilizzando le credenziali Adobe Learning Manager OAuth esistenti della tua organizzazione.

L’agente può rispondere alle domande di apprendimento basandosi sul catalogo della tua organizzazione, creare percorsi di apprendimento personalizzati per più corsi e guidare gli Allievi utilizzando Adobe Learning Manager, il tutto tramite un’interfaccia standard e individuabile.

## Che cos’è A2A e perché è importante qui?

Agent2Agent (A2A) è un protocollo aperto, indipendente dal fornitore, che consente agli agenti di intelligenza artificiale indipendenti di scoprire le reciproche funzionalità e comunicare direttamente, senza il lavoro di integrazione point-to-point personalizzata. Anziché creare un connettore personalizzato per ogni assistente di intelligenza artificiale utilizzato dall’organizzazione, è possibile eseguire l’integrazione una volta con il protocollo A2A e qualsiasi client compatibile con A2A può quindi contattare l’assistente Allievo di Adobe Learning Manager.

Ciò significa che le iniziative di intelligenza artificiale della tua organizzazione, come assistenti interni, piattaforme di orchestrazione degli agenti o strumenti di terze parti supportati, possono offrire assistenza relativa all&#39;apprendimento alle tue persone senza uscire dagli strumenti che già utilizzano.

## Funzionalità dell’integrazione

La carta dell&#39;agente pubblico di Adobe Learning Manager pubblicizza tre diverse abilità. Ciascuna mappa a una funzionalità specializzata dietro le quinte, ma viene visualizzata come un unico agente coerente.


### Domande e risposte di apprendimento

**assistente_risposte**

Risponde a domande di apprendimento concrete, concettuali e specifiche per i contenuti basate sul catalogo Adobe Learning Manager della tua organizzazione: corsi, certificazioni, piani di apprendimento e risorse formative. È possibile riepilogare un elemento specifico o confrontare due elementi affiancati.

&quot;Qual è la differenza tra il corso Agile Foundations e la certificazione Scrum Master?&quot;

### Percorsi di apprendimento personalizzati

**learning_path_assistant**

Conduce una conversazione guidata per comprendere l’obiettivo, il ruolo di destinazione o la lacuna di abilità di un Allievo e produce un percorso di apprendimento salvato, strutturato e multi-corso, non solo una risposta singola.

&quot;Preparami per un ruolo di responsabile del prodotto&quot;

### Linee guida sulle procedure

**assistente_conoscenza**

Istruzioni dettagliate per l’utilizzo di Adobe Learning Manager come Allievo: iscrizione a corsi, monitoraggio dell’avanzamento, distintivi e certificati. Origine dalla documentazione ufficiale di Experience League.

&quot;Come mi iscrivo a un corso in Adobe Learning Manager?&quot;

## Guida introduttiva

1. Scopri la scheda agente

   Recupera la scheda agente pubblica non autenticata dal percorso di individuazione noto del dominio Adobe Learning Manager. Indica al client A2A il nome, le abilità, le versioni di protocollo supportate, l&#39;endpoint e come autenticarsi dell&#39;agente.

   `<your-alm-domain>` è l&#39;host Adobe Learning Manager a cui la tua organizzazione accede, ad esempio `learningmanager.adobe.com` o un host regionale come `learningmanagereu.adobe.com`. Usa lo stesso host per l’API di ricerca e preleva l’endpoint A2A dalla scheda, invece di crearlo tu stesso.

   ```
   GET https://<your-alm-domain>/.well-known/agent-card.json
   Accept: application/json
   ```

2. Autenticarsi con il token OAuth di Adobe Learning Manager

   Ogni chiamata dopo l&#39;individuazione richiede un token di accesso Adobe Learning Manager valido nell&#39;intestazione `Authorization`. Il token deve essere rilasciato *per l’Allievo* per conto del quale l’agente agirà. Se l’organizzazione non dispone ancora di un’integrazione per il rilascio di token, consulta [Ottenere un token di accesso Allievo](#obtain-token).

   ```
   Authorization: oauth <your-access-token>
   ```

3. Invia un messaggio

   POST una richiesta JSON-RPC all&#39;URL nella scheda agente `supportedInterfaces`. Nell&#39;esempio seguente viene utilizzato A2A 1.0 (`SendMessage`). Utilizzare `SendStreamingMessage` con `Accept: text/event-stream` per ricevere la risposta in modo incrementale. I client A2A 0.3 legacy possono continuare a utilizzare `message/send` / `message/stream`.

   ```
   POST <endpoint from supportedInterfaces>
   Content-Type: application/json
   Accept: application/json
   A2A-Version: 1.0
   Authorization: oauth <your-access-token>
   
   {
     "jsonrpc": "2.0",
     "id": "<unique-request-id>",
     "method": "SendMessage",
     "params": {
       "message": {
         "messageId": "<unique-message-id>",
         "role": "ROLE_USER",
         "parts": [{ "text": "What courses are available on leadership?" }]
       }
     }
   }
   ```

4. Leggi la risposta e continua la conversazione

   Unisci il testo dell&#39;agente in ordine, mostra le citazioni e invia i follow-up con `contextId` restituito (e `taskId` quando l&#39;agente è in attesa di input).

## Scheda agente, abilità e scheda estesa

La scheda agente in `/.well-known/agent-card.json` è pubblica e non richiede un token. Memorizzalo nella cache, ma aggiornalo periodicamente o ogni volta che un endpoint annunciato smette di funzionare, quindi le modifiche all&#39;endpoint e alle funzionalità non richiedono una release client. Ignorare i campi non riconosciuti.

| Campo | Cosa contiene |
| --- | --- |
| `name` | `almLearnerAssistant` |
| `supportedInterfaces[]` | Una voce per versione di protocollo, ciascuna con `url`, `protocolBinding` (`JSONRPC`) e `protocolVersion` (`1.0` e `0.3`). Entrambe le voci puntano attualmente allo stesso URL; scegli quello corrispondente alla versione del tuo client. |
| `capabilities` | `streaming: true`, `extendedAgentCard: true`. Le notifiche push non vengono annunciate. |
| `defaultInputModes` | `text/plain`, `application/json` (JSON è utilizzato per [riferimenti a oggetti di apprendimento](#entities)) |
| `defaultOutputModes` | `text/plain` (i dati strutturati, ad esempio le citazioni, vengono forniti come parti di dati JSON) |
| `securitySchemes` / `securityRequirements` | Autenticazione HTTP `bearer` con token di accesso Adobe Learning Manager. Vedere [Autenticazione](#auth). Attualmente lo schema contiene anche `bearerFormat: "JWT"`; i token di accesso di Adobe Learning Manager sono **stringhe opache, non JWT**, quindi non decodificarli o convalidarli come JWT. |
| `skills[]` | Le tre abilità seguenti, ciascuna con `id`, `name`, `description`, `tags` e `examples`. Nella scheda estesa sono elencate le abilità abilitate per l’account dell’Allievo che ha effettuato l’accesso. |

| ID abilità | Nome | Utilizzalo per |
| --- | --- | --- |
| `answer_assistant` | Assistente risposte | Domande di apprendimento basate sul catalogo; ricerca di contenuti per argomento, abilità o ruolo; riepilogo di un oggetto di apprendimento o confronto di due o più oggetti. |
| `learning_path_assistant` | Assistente al percorso di apprendimento | Conversazione a più riprese che crea un percorso di apprendimento personalizzato e a più corsi verso un obiettivo o un ruolo. |
| `knowledge_assistant` | Knowledge Assistant | Come utilizzare Adobe Learning Manager *come Allievo* (iscrizione, avanzamento, distintivi, certificati, navigazione), originato da Experience League. Non destinato ad attività di amministrazione, autore o gestione. |

**Non scegli l’abilità.** Ogni richiesta va allo stesso endpoint. L’agente legge il messaggio più recente dell’Allievo e la cronologia delle conversazioni e lo indirizza alla funzionalità corretta. Inoltra le parole dell’Allievo esattamente come immesse: non aggiungere istruzioni di indirizzamento, ad esempio &quot;invia questo messaggio all’assistente del percorso di apprendimento&quot;.

### Scheda pubblica e estesa (autenticata)

Poiché `capabilities.extendedAgentCard` è `true`, un client autenticato può chiamare `GetExtendedAgentCard` (A2A 1.0) sull&#39;endpoint dell&#39;agente con il token dell&#39;Allievo:

```
{ "jsonrpc": "2.0", "id": "<unique-request-id>", "method": "GetExtendedAgentCard", "params": {} }
```

|  | Scheda pubblica | Scheda estesa |
| --- | --- | --- |
| Come ottenerlo | `GET /.well-known/agent-card.json`, nessun token | `GetExtendedAgentCard` con token di accesso dell’Allievo |
| Abilità elencate | Descrizione generica delle funzioni dell’assistente Allievo | Solo le funzionalità abilitate per l’account dell’Allievo |
| Utilizzalo per | Individuazione prima dell&#39;accesso | Decidere quali funzionalità offrire una volta che l’Allievo ha effettuato l’accesso |

Le abilità `id`, `name`, `description`, `tags` e `examples` nella scheda estesa possono essere diverse dalla scheda pubblica e possono essere diverse tra account. Questo è previsto. Dopo l’autenticazione, utilizza la scheda estesa e non codificare gli ID di abilità della scheda pubblica. Le abilità sono informative in entrambi i casi: le richieste vanno sempre allo stesso endpoint e l&#39;agente esegue il routing.

## Autenticazione {#auth}

| Proprietà | Valore |
| --- | --- |
| Intestazione | `Authorization: oauth <access-token>` (consigliato). `Authorization: Bearer <access-token>` è anche accettato, corrispondente allo schema HTTP bearer annunciato nella scheda agente. |
| Tipo di token | Un token di accesso **Allievo** (contesto utente) per la persona che utilizza l’assistente. L’agente risponde come tale Allievo, utilizzando la visibilità del catalogo, le iscrizioni e i percorsi di apprendimento salvati. |
| Formato token | Stringa opaca. Consideralo come segreto e non tentare di analizzarlo (l&#39;hint `bearerFormat: "JWT"` della scheda agente non è applicabile). |
| Origine token | Un’applicazione Adobe Learning Manager OAuth nel tuo account. Consulta [Ottenere un token di accesso Allievo](#obtain-token) |
| Chi è il chiamante? | L’account e l’Allievo sono presi **solo** dal token di accesso. Nelle intestazioni o nel corpo della richiesta non è necessario alcun account o identificatore utente e tutti gli elementi inviati vengono ignorati. |
| Discovery | `/.well-known/agent-card.json` non richiede token. |

**Gestione dei token scaduti.** Gli errori di autenticazione restituiscono **HTTP 401**, non un errore JSON-RPC. Il corpo della risposta dipende dal motivo per cui il token è stato rifiutato:

| Situazione | 401 body |
| --- | --- |
| Nessuna intestazione `Authorization` o valore non valido | Pagina di errore HTML (`Content-Type: text/html`) |
| Token ben formato scaduto, revocato o sconosciuto | JSON (`Content-Type: application/json`), ad esempio `{"status":"UNAUTHORIZED","title":"Execution Error","source":{"info":"Invalid token", ...}}` |

Lo stesso vale per le richieste di streaming: il 401 viene restituito come una normale risposta HTTP, non come un evento di streaming. Basa la tua logica solo sul codice di stato: su qualsiasi 401, aggiorna o recupera il token, quindi riprova la richiesta una volta. Se anche il nuovo tentativo restituisce 401, interrompi e chiedi all’Allievo di accedere nuovamente. Un&#39;intestazione 401 causata da un&#39;intestazione mancante o non valida non verrà corretta mediante l&#39;aggiornamento, pertanto verificare come viene creata l&#39;intestazione. Non analizzare il corpo o dipendere dai relativi campi e non fare affidamento sulla presenza di un&#39;intestazione `WWW-Authenticate`.

Non copiare cookie del browser, credenziali di sessione del browser o altre intestazioni generate dal browser in un&#39;integrazione A2A, non inserire mai token di codice fisso e non scrivere mai token nei registri o inserirli in URL. Quando un Allievo si disconnette o cambia account, cancella eventuali schede estese e stati di conversazione memorizzati nella cache.

### Ottenere un token di accesso Allievo {#obtain-token}

L’endpoint A2A utilizza il flusso standard del codice di autorizzazione Adobe Learning Manager OAuth 2.0. Tutti gli URL OAuth utilizzano lo stesso `<your-alm-domain>` della scheda agente. Per informazioni dettagliate, consultare il [Manuale per sviluppatori](https://experienceleague.adobe.com/it/docs/learning-manager/using/integration/developer-manual).

1. **Registrare un&#39;applicazione.** Un amministratore dell’integrazione crea un’applicazione in Adobe Learning Manager (*Integration Admin → Applications → Register*) con l’URL di reindirizzamento e gli ambiti `learner:read` e `learner:write`. `learner:write` è necessario per le azioni che modificano i dati dell’Allievo, ad esempio il salvataggio di un percorso di apprendimento personalizzato. Annota `client_id` e `client_secret`.
2. **Invia l’Allievo per accedere.**

   ```
   GET https://<your-alm-domain>/oauth/o/authorize?client_id=<client_id>&redirect_uri=<redirect_uri>&state=<random>&scope=learner:read,learner:write&response_type=CODE
   ```

   Dopo l’accesso, l’Allievo viene reindirizzato a `redirect_uri` con un `code`. Verifica che `state` corrisponda.
3. **Scambia il codice per i token** (lato server):

   ```
   curl -X POST 'https://<your-alm-domain>/oauth/token' \
     --data-urlencode 'client_id=<client_id>' \
     --data-urlencode 'client_secret=<client_secret>' \
     --data-urlencode 'code=<code>'
   ```

   La risposta contiene `access_token`, `refresh_token` e `expires_in` (secondi). Memorizza il token di aggiornamento in modo sicuro per l’Allievo.
4. **Aggiorna prima o alla scadenza** (e su qualsiasi HTTP 401 dall&#39;agente):

   ```
   curl -X POST 'https://<your-alm-domain>/oauth/token/refresh' \
     --data-urlencode 'client_id=<client_id>' \
     --data-urlencode 'client_secret=<client_secret>' \
     --data-urlencode 'refresh_token=<refresh_token>'
   ```

   Utilizzare `expires_in` dalla risposta per pianificare l&#39;aggiornamento successivo anziché presupporre una durata fissa. Se l’aggiornamento non riesce, invia nuovamente l’Allievo tramite accesso.

Mantieni `client_secret` e aggiorna i token sul server. Solo per il test rapido, un Amministratore dell’integrazione può generare un token Allievo di breve durata da *Risorse sviluppatore → Token di accesso per test e sviluppo*; non utilizzare tali token in produzione.

## Versioni di protocollo (1.0 e 0.3)

Lo stesso endpoint serve entrambe le versioni. La versione viene scelta dall&#39;intestazione della richiesta `A2A-Version`: invia `A2A-Version: 1.0` per A2A 1.0; le richieste senza intestazione o con `A2A-Version: 0.3` vengono considerate come A2A 0.3. Utilizzare una versione in modo coerente all&#39;interno di una conversazione. Le nuove integrazioni devono utilizzare la versione 1.0; per la compatibilità viene fornito il supporto per la versione 0.3, che potrà essere ritirato in una versione futura.

| Concetto | A2A 1.0 consigliato | A2A 0.3 (legacy) |
| --- | --- | --- |
| Intestazione versione | `A2A-Version: 1.0` | omettere |
| Invia (blocco) | `SendMessage` | `message/send` |
| Invia (streaming) | `SendStreamingMessage` | `message/stream` |
| Ottenere/annullare un&#39;attività | `GetTask`, `CancelTask` | `tasks/get`, `tasks/cancel` |
| Ruolo utente | `"role": "ROLE_USER"` | `"role": "user"` |
| Parte di testo | `{"text": "..."}` | `{"kind": "text", "text": "..."}` |
| Parte dati JSON | `{"data": {...}, "mediaType": "application/json"}` | `{"kind": "data", "data": {...}}` |
| Wrapper eventi di flusso | `result.task`, `result.statusUpdate`, `result.artifactUpdate` | `result.kind` = `task`, `status-update`, `artifact-update` |
| Stati attività | `TASK_STATE_WORKING`, `TASK_STATE_INPUT_REQUIRED`, `TASK_STATE_COMPLETED`, ... | `working`, `input-required`, `completed`, ... |
| Risposta non in streaming | Attività in `result.task` | Attività direttamente in `result`, con `"kind": "task"`. I messaggi contengono `"kind": "message"` |
| Scheda agente estesa | `GetExtendedAgentCard` | `agent/getAuthenticatedExtendedCard` |
| Fine del turno | Aggiornamento di stato con stato `TASK_STATE_COMPLETED`, `TASK_STATE_INPUT_REQUIRED`, `TASK_STATE_FAILED`, `TASK_STATE_CANCELED` o `TASK_STATE_REJECTED`. Il flusso verrà quindi chiuso | Aggiornamento dello stato con `"final": true` |

Il resto di questa pagina mostra esempi di A2A 1.0; applica la mappatura precedente per 0.3.

## Invio di richieste

### Richiesta di streaming

```
curl --no-buffer '<endpoint from supportedInterfaces>' \
  --request POST \
  --header 'Authorization: oauth <access-token>' \
  --header 'Content-Type: application/json' \
  --header 'Accept: text/event-stream' \
  --header 'A2A-Version: 1.0' \
  --data-raw '{
    "jsonrpc": "2.0",
    "id": "<unique-request-id>",
    "method": "SendStreamingMessage",
    "params": {
      "message": {
        "messageId": "<unique-message-id>",
        "contextId": "<contextId from a previous turn, or omit>",
        "role": "ROLE_USER",
        "parts": [{ "text": "<learner message>" }]
      }
    }
  }'
```

### Richiesta non in streaming

Usa `"method": "SendMessage"` e `Accept: application/json`. La chiamata ritorna al termine del turno. Le risposte richiedono in genere 5-30 secondi, quindi imposta un timeout client di almeno 120 secondi.

### Campi richiesta

| Campo | Necessario | Note |
| --- | --- | --- |
| `id` | Sì | ID richiesta JSON-RPC. Nuovo valore per ogni richiesta. |
| `message.messageId` | Sì | Nuovo valore univoco per ogni turno. |
| `message.role` | Sì | `ROLE_USER` |
| `message.parts` | Sì | Una parte di testo con il messaggio dell’Allievo, più una parte di dati JSON opzionale per i riferimenti agli oggetti di apprendimento. Gli altri tipi di parte (file, immagini, byte raw) vengono rifiutati. |
| `message.contextId` | No | Ometti il primo giro: l&#39;agente ne crea uno e lo restituisce. Invialo ad ogni follow-up. |
| `message.taskId` | No | Invia per rispondere a un&#39;attività in attesa di input (`INPUT_REQUIRED`). Non inviare mai l&#39;ID di un&#39;operazione completata. |
| `configuration` | No | Configurazione richiesta A2A 1.0 facoltativa. `historyLength` limita i `history` restituiti (`0` non restituisce alcun valore). `returnImmediately: true` consente a `SendMessage` di tornare immediatamente con un&#39;attività `TASK_STATE_WORKING`, che verrà quindi sottoposta a polling con `GetTask`. `acceptedOutputModes` viene ignorato (l&#39;output è sempre costituito da testo più parti di dati JSON). Il campo 0.3 `blocking` non ha effetto sulle richieste 1.0. |

## Conversazioni, attività e stati delle attività

Il lavoro viene elaborato come **attività** (`taskId`) all&#39;interno di una **conversazione** (`contextId`). Una conversazione può contenere molte attività e un&#39;attività può estendersi su più giri durante l&#39;attesa dell&#39;input. Entrambi gli ID vengono restituiti nel primo evento di una risposta in streaming e in `result.task` per una risposta non in streaming.

| Stato | Significato | Operazioni che il client deve eseguire |
| --- | --- | --- |
| `TASK_STATE_WORKING` | Generazione della risposta in corso. | Continua a leggere il flusso. |
| `TASK_STATE_COMPLETED` | Il turno è finito. | Mostra la risposta. Per un completamento, invia un nuovo messaggio con lo stesso `contextId` e **no** `taskId`. |
| `TASK_STATE_INPUT_REQUIRED` | L’agente ha chiesto all’Allievo qualcosa ed è in attesa (in genere nelle conversazioni sul percorso di apprendimento). | Mostrate la domanda. Invia la risposta dell’Allievo con gli stessi `contextId` **e** `taskId`. |
| `TASK_STATE_FAILED` / `TASK_STATE_REJECTED` / `TASK_STATE_CANCELED` | Il turno è finito senza risposta. | Mostra un errore e consenti all’Allievo di riprovare. |
| Altri stati (ad esempio `TASK_STATE_AUTH_REQUIRED`, `TASK_STATE_UNSPECIFIED`) | Attualmente non utilizzato da questo agente. | Se ricevuto, consideralo come la fine del turno e mostra un errore. |

I completamenti che includono solo `contextId` conservano ancora la cronologia delle conversazioni, ma avviano una nuova attività. `TASK_STATE_COMPLETED` è la fine di un turno, non necessariamente la fine di una conversazione a più turni.

È possibile recuperare un&#39;attività in seguito con `GetTask` (`{"id": "<taskId>"}`), che restituisce l&#39;attività con i relativi `history` e `artifacts` completi. Aggiungere `"historyLength": 0` se è necessario solo lo stato corrente: `history` è vuoto o assente. Annulla un&#39;attività in esecuzione con `CancelTask` (`{"id": "<taskId>"}`). Restituisce l&#39;attività con `TASK_STATE_CANCELED`.

**La forma della risposta differisce in base al metodo.** `GetTask` e `CancelTask` restituiscono *direttamente* in `result`. `SendMessage` lo fa scorrere in `result.task`:

```
// GetTask / CancelTask
{ "jsonrpc": "2.0", "id": "1",
  "result": { "id": "<taskId>", "contextId": "<contextId>", "status": { "state": "TASK_STATE_COMPLETED" }, "history": [ … ], "artifacts": [ … ] } }

// SendMessage
{ "jsonrpc": "2.0", "id": "1", "result": { "task": { "id": "<taskId>", … } } }
```

Per generare la risposta da un risultato `GetTask` (ad esempio dopo `returnImmediately: true`), vedere Lettura delle risposte non di streaming.

## Lettura delle risposte in streaming

La risposta è Eventi inviati dal server. Ogni evento è una riga che inizia con `data:` e contiene una risposta JSON-RPC. Gli eventi sono separati da una riga vuota. Gli eventi possono utilizzare `\r\n` terminazioni di riga: gestiscono sia `\n\n` che `\r\n\r\n` come separatori. Le letture di rete possono dividere o combinare gli eventi, quindi buffer fino all&#39;arrivo di un evento completo, quindi analizzarne il JSON.

Nell&#39;esempio abbreviato riportato di seguito, gli eventi lunghi vengono visualizzati a capo e `…` contrassegni omessi per la leggibilità. Sul collegamento, ogni evento è una singola riga `data:` contenente il codice JSON completo.

```
data: {"jsonrpc":"2.0","id":"1","result":{"task":{"id":"<taskId>","contextId":"<contextId>","status":{"state":"TASK_STATE_WORKING"}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{"taskId":"<taskId>","contextId":"<contextId>",
       "status":{"state":"TASK_STATE_WORKING","message":{"messageId":"…","role":"ROLE_AGENT",
       "parts":[{"text":"The following"}],
       "metadata":{"isFullResponse":false,"respondingEntity":["…"]}}}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{… "parts":[{"text":" courses are available"}] …}}}

data: {"jsonrpc":"2.0","id":"1","result":{"artifactUpdate":{"taskId":"<taskId>","artifact":{"artifactId":"…","name":"citations",
       "parts":[{"data":{"metadata":{"1":[{"lo_id":"1234567","lo_type":"course","lo_name":"…"}]}}}],
       "metadata":{"isFullResponse":false}}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{"taskId":"<taskId>","contextId":"<contextId>",
       "status":{"state":"TASK_STATE_COMPLETED","timestamp":"…"}}}}
```

### Creazione del testo della risposta

1. Ogni messaggio di `statusUpdate` contiene un piccolo **elemento** della risposta (alcune parole). Aggiungi `text` parti in ordine di arrivo.
2. **Ignora testo e fotogrammi strutturati nei messaggi il cui `metadata.isFullResponse` è `true`.** Alla fine di un turno, l&#39;agente invia nuovamente una copia consolidata della risposta; l&#39;aggiunta mostrerebbe la risposta due volte. La copia può anche essere vuota.
3. **Unire sempre `citations` elementi, inclusi quelli con `isFullResponse: true`,** contrassegnati da un numero di marcatore. La copia consolidata ripete le citazioni che potresti già avere e l&#39;unione per chiave rimuove i duplicati. Alcune risposte recapitano citazioni *solo* nella copia consolidata, quindi se si ignorano le citazioni, queste andranno perse. Vedere [Citazioni](#structured).
4. Alcuni aggiornamenti di stato hanno un `message` vuoto. Ignorarli.
5. Le parti dati con `"type": "reasoning"` sono note sullo stato di avanzamento delle operazioni dell&#39;agente. Visualizza `text` come indicatore di avanzamento o ignorali. Non fanno parte della risposta. Esempio: `{"type": "reasoning", "reasoningType": "thinking", "text": "Searching for the right courses…"}`. `reasoningType` è informativo e potrebbero essere visualizzati nuovi valori.
6. Il turno termina con un aggiornamento dello stato in uno degli stati di fine turno elencati nelle versioni del protocollo; il flusso quindi si chiude.

## Lettura delle risposte non in streaming

`SendMessage` restituisce `result.task` una volta completato il turno (abbreviato; campi come `messageId` e `artifactId` vengono omessi e `…` contrassegni omessi):

```
{
  "jsonrpc": "2.0",
  "id": "1",
  "result": {
    "task": {
      "id": "<taskId>",
      "contextId": "<contextId>",
      "status": { "state": "TASK_STATE_COMPLETED", "timestamp": "…" },
      "history":   [ { "role": "ROLE_AGENT", "parts": [{ "text": "The following" }], "metadata": { "isFullResponse": false } },
                     { "role": "ROLE_AGENT", "parts": [{ "text": " courses are" }],  "metadata": { "isFullResponse": false } },
                     {},
                     … ],
      "artifacts": [ { "name": "citations", "parts": [ { "data": { "metadata": { "1": [ … ] } }, "mediaType": "application/json" } ],
                       "metadata": { "isFullResponse": true } } ]
    }
  }
}
```

La risposta è **not** in `status.message`. Compilarlo come per lo streaming: unire `text` parti delle `ROLE_AGENT` voci in `history` in ordine, ignorando le voci con `metadata.isFullResponse: true` e le voci vuote (`history` può contenere `{}` oggetti senza `role` o `parts`). Leggi le citazioni dall&#39;artefatto **ogni** `citations`, unite per numero di citazione. Nelle risposte non in streaming, gli artifact delle citazioni in genere includono `isFullResponse: true`, quindi **non ignorarli** o la risposta non avrà origini.

**Attività a più turni.** Quando si risponde a un&#39;attività in attesa di input (stesso `taskId`), il `history` restituito contiene ancora i messaggi dell&#39;agente dei cicli precedenti dell&#39;attività. I messaggi dell’Allievo non sono inclusi. Per visualizzare solo la nuova risposta, ricordare il numero di `history` voci presenti nella risposta precedente per l&#39;attività ed elaborare solo le voci successive a tale posizione.

## Citazioni e dati strutturati

### Citazioni

Il testo della risposta contiene marcatori come `[^1]` o `[^8][^9]`. Ogni marcatore viene risolto tramite un artefatto denominato `citations`. La relativa parte dati mappa il numero del marcatore su una **matrice** di origini (un marcatore può fare riferimento a più origini). Durante lo streaming, una citazione in genere arriva due volte: una volta durante lo streaming della risposta e una seconda volta nella copia consolidata (`isFullResponse: true`). Nelle risposte non in streaming potrebbe essere visualizzato *solo* nella copia consolidata. Elabora sempre ogni elemento `citations` indipendentemente da `isFullResponse`, in base al numero di marcatore, in modo che i duplicati vengano compressi e non vada perso nulla.

I campi di origine dipendono da ciò in cui si basa la risposta:

| Tipo di risposta | Campi origine | Come visualizzare |
| --- | --- | --- |
| Contenuto del catalogo (corsi, programmi di apprendimento, certificazioni, risorse formative) | `lo_id`, `lo_type`, `lo_name` | Mostra `lo_name`. Per ulteriori dettagli, chiama `GET /primeapi/v2/learningObjects/{lo_type}:{lo_id}` (ad esempio `course:1234567`). Si noti che `lo_id` è una stringa numerica, ad esempio `"1234567"`, mentre i riferimenti a entità utilizzano la forma prefissata. |
| Linee guida sulle procedure (Experience League) | `document_name`, `document_url`, `url`, `document_id` | Mostra `document_name`; collegamento a `document_url` (fallback `url`). Può essere `null`: mostra il nome senza un collegamento. |

```
{ "artifactUpdate": { "taskId": "<taskId>", "contextId": "<contextId>",
  "artifact": { "artifactId": "…", "name": "citations",
    "parts": [ { "data": { "metadata": {
      "1": [ { "lo_id": "1234567", "lo_type": "course", "lo_name": "Introduction to Data Analytics" } ]
    } } } ] } } }
```

Le parti di dati delle citazioni possono contenere `"mediaType": "application/json"` o meno; identificarle con il nome dell&#39;artifact `citations` e non con `mediaType`. Considera gli altri campi di una citazione come interni e non li visualizza.

### Fotogrammi strutturati

Oltre al testo e alle citazioni, l’agente può inviare fotogrammi strutturati come parti di dati JSON all’interno di un messaggio di stato o come artefatti denominati. Inviare il file nell&#39;artifact `name` o in `data.type` e mantenere il testo e i fotogrammi nell&#39;ordine in cui arrivano. Ignorare i tipi non riconosciuti. I fotogrammi vengono ripetuti anche nella copia `isFullResponse: true` consolidata alla fine di un turno; ignorando tale copia, come per il testo, si evita di visualizzarli due volte. (Le citazioni sono l&#39;eccezione — vedi sopra).

| Tipo | Dove | Scopo |
| --- | --- | --- |
| `citations` | nome elemento | Origini per i marcatori di risposta (sopra) |
| `reasoning` | parte dati nel messaggio di stato | Note sullo stato (facoltativo per la visualizzazione): `{"type": "reasoning", "reasoningType": "…", "text": "…"}` |
| `TOPIC_TREE_CARD` | parte dati nel messaggio di stato | Argomenti proposti per un percorso di apprendimento, che l’Allievo deve confermare o modificare |
| `LEARNING_PATH` | parte dati nel messaggio di stato | Il percorso di apprendimento generato |
| `PERSONALIZED_PATH_SAVED` | parte dati nel messaggio di stato | Conferma del salvataggio di un tracciato |

## Richiesta di informazioni su un oggetto di apprendimento specifico

Per riepilogare, chiedere informazioni o confrontare oggetti di apprendimento specifici, identificali prima con l’API di ricerca di Adobe Learning Manager, quindi fai riferimento a essi nel messaggio con i segnaposto `{1}`, `{2}`, ... e una parte di dati JSON che definisce ogni segnaposto.

### &#x200B;1. Trovare l’oggetto di apprendimento

```
curl --get 'https://<your-alm-domain>/primeapi/v2/search' \
  --header 'Authorization: oauth <access-token>' \
  --data-urlencode 'query=<search text>' \
  --data-urlencode 'page[limit]=5' \
  --data-urlencode 'autoCompleteMode=true' \
  --data-urlencode 'sort=relevance' \
  --data-urlencode 'matchType=phrase' \
  --data-urlencode 'filter.loTypes=course,learningProgram,certification,jobAid' \
  --data-urlencode 'filter.ignoreEnhancedLP=false' \
  --data-urlencode 'filter.snippetTypes=courseName,lpName,certificationName,jobAidName' \
  --data-urlencode 'include=model.instances' \
  --data-urlencode 'persistSearchHistory=false' \
  --data-urlencode 'highlightResults=false'
```

È necessario solo `query` e `include=model.instances` per ottenere `instanceId`. Gli altri parametri sono impostazioni consigliate per un selettore rivolto agli Allievi: `filter.loTypes`/`filter.snippetTypes` limita i risultati ai tipi di oggetti di apprendimento supportati e ai relativi nomi, `autoCompleteMode` e `matchType=phrase` regola la corrispondenza per il completamento automatico e `persistSearchHistory=false` esclude queste ricerche dalla cronologia di ricerca dell’Allievo.

| Campo entità | Prenderlo dalla risposta di ricerca | Esempio |
| --- | --- | --- |
| `loId` | `data[].relationships.model.data.id` (fallback `data[].id`) | `course:1234567` |
| `loType` | `data[].attributes.modelSubType` | `course` |
| `name` | `data[].attributes.name` | Introduzione all&#39;analisi dei dati |
| `instanceId` | Trovare la voce `included[]` con `type: "learningObject"` e lo stesso `id` di `loId`. I valori `relationships.instances.data[].id` identificano le istanze. Cerca questi ID tra le `included[]` voci con `type: "learningObjectInstance"` e preferisci quello con `isDefault: true` e `state: "Active"`. Consigliato ma facoltativo: se non esiste un’istanza attiva predefinita, utilizza qualsiasi istanza attiva o omette `instanceId`; l’agente risponde comunque dall’oggetto di apprendimento. | `course:1234567_7654321` |

### &#x200B;2. Fare riferimento al messaggio

```
"message": {
  "messageId": "<unique-message-id>",
  "contextId": "<contextId, or omit>",
  "role": "ROLE_USER",
  "parts": [
    { "text": "Summarize {1}." },
    { "mediaType": "application/json",
      "data": { "entities": {
        "1": { "type": "LO", "loId": "course:1234567", "loType": "course",
               "instanceId": "course:1234567_7654321",
               "name": "Introduction to Data Analytics" } } } }
  ]
}
```

Ogni segnaposto nel testo deve avere una chiave corrispondente in `entities`. Altri esempi: &quot;Quali sono i prerequisiti per {1}?&quot;, &quot;Cosa imparerò dopo aver completato {1}?&quot;, &quot;Spiegare argomento da {1}.&quot;, &quot;Creare un piano di revisione basato su {1}.&quot;

### &#x200B;3. Confronto di due oggetti di apprendimento

Utilizza una chiave per oggetto di apprendimento nella stessa parte dati:

```
"parts": [
  { "text": "Which of {1} and {2} is more suitable if I want to learn advanced computer architecture?" },
  { "mediaType": "application/json",
    "data": { "entities": {
      "1": { "type": "LO", "loId": "<first loId>",  "loType": "<loType>", "instanceId": "<instanceId>", "name": "<name>" },
      "2": { "type": "LO", "loId": "<second loId>", "loType": "<loType>", "instanceId": "<instanceId>", "name": "<name>" } } } }
]
```

## Conversazioni personalizzate del percorso di apprendimento

Inizia con un messaggio normale come &quot;Creare un percorso di apprendimento personalizzato per aiutarmi a diventare un ingegnere dei dati&quot;. Non è necessario alcun parametro speciale. La conversazione si svolge poi su diversi giri:

1. **Individuazione degli obiettivi**: l’agente chiede informazioni sul ruolo, l’obiettivo, l’arco temporale, il tempo settimanale e l’esperienza precedente dell’Allievo. Il turno termina tra `INPUT_REQUIRED`.
2. **Conferma argomento**: l’agente invia un `TOPIC_TREE_CARD`; l’allievo lo conferma o richiede le modifiche.
3. **Verifica dell’esperienza**: l’Allievo può sostenere un breve quiz, descrivere un’esperienza precedente o saltare.
4. **Revisione percorso**: l&#39;agente invia un `LEARNING_PATH`, in genere tra un testo introduttivo e un messaggio di salvataggio/adattamento. L’Allievo può porre domande, aggiungere/rimuovere/sostituire/riordinare i corsi o modificare l’obiettivo.
5. **Salva** — &quot;Salva questo percorso di apprendimento&quot;. restituisce `PERSONALIZED_PATH_SAVED`. Se il salvataggio non riesce (nessun contenuto utilizzabile, limite di percorsi salvati raggiunto, servizio non disponibile), l&#39;agente spiega perché nel testo — visualizzarlo.

Per ogni risposta dell’Allievo: inviala allo stesso endpoint, riutilizza `contextId` (e `taskId` mentre lo stato è `INPUT_REQUIRED`), utilizza i nuovi valori `id`/`messageId` e inoltra le parole dell’Allievo senza riscriverle.

Tipica risposta dell’Allievo durante la conversazione: &quot;Attualmente sono un ingegnere software e posso trascorrere cinque ore a settimana&quot;., &quot;Conosco già Python e SQL di base&quot;., &quot;Questi argomenti hanno una buona resa. Continua.&quot;, &quot;Sostituisci il secondo corso con qualcosa incentrato su Apache Spark.&quot;, &quot;Salva questo percorso di apprendimento.&quot;

```
{ "type": "TOPIC_TREE_CARD",
  "title": "Cloud Data Engineering Foundations",
  "topics": [ { "title": "ETL/ELT Architecture and Ingestion Patterns",
                "description": "…", "target_level": "Intermediate",
                "subtopics": [ { "title": "ETL vs ELT" }, { "title": "CDC patterns" } ] } ] }

{ "type": "LEARNING_PATH",
  "pathName": "…", "pathDescription": "…", "totalDurationSecs": 14400, "timeframe": "…",
  "courses": [ { "courseID": "…", "courseName": "…", "courseDescription": "…", "loDuration": 3600,
                 "thumbnailUrl": "…", "courseType": "…",
                 "modules": [ { "moduleId": "…", "moduleName": "…", "contentType": "…",
                               "loResourceType": "…", "resourceType": "…", "duration": 1200 } ] } ] }

{ "type": "PERSONALIZED_PATH_SAVED", "title": "…", "pathId": "…" }
```

I corsi esterni al catalogo possono avere un `null` `courseID` e includere `externalUrl`, `externalProvider` e `channel`.

## Diagnostica: `respondingEntity`

I messaggi e gli artifact dell&#39;agente contengono `metadata.respondingEntity`, una matrice che indica la capacità interna che ha generato la risposta. È utile nei test di integrazione e nella telemetria confermare che una domanda è stata indirizzata come previsto.

| Valore che potresti vedere | Richiesta tipica |
| --- | --- |
| `yukonGenAiAgent` (gli artefatti delle citazioni potrebbero mostrare `yukon_genai_agent`) | Domande relative ai contenuti di apprendimento; ricerca di corsi, certificazioni, piani di apprendimento o risorse formative per argomento, abilità o ruolo; riepilogo o confronto degli oggetti di apprendimento; domande inviate con `entities` |
| `knowledgeAgent` | Domande sulle procedure per l&#39;utilizzo di Adobe Learning Manager |
| `plpAgent` | Conversazioni del percorso di apprendimento |
| `orchestratoragent` | Gli auguri e le domande generali &quot;Cosa puoi fare&quot; hanno risposto direttamente |

Consideralo come solo diagnostico: i valori possono cambiare e l&#39;ortografia può variare tra gli eventi nella stessa risposta (ad esempio `yukonGenAiAgent` sui messaggi ma `yukon_genai_agent` sugli artefatti delle citazioni oppure `knowledgeAgent` e `knowledgeagent`), quindi normalizzali prima del confronto (minuscolo e rimuovi `_`). Può essere assente (non rifiutare una risposta altrimenti valida per questo motivo) e non deve mai essere utilizzato per l&#39;autorizzazione o per instradare le richieste sul lato client.

## Errori {#errors}

Gli errori di protocollo vengono restituiti come oggetto JSON-RPC `error` con **HTTP 200**. Se `error.data` contiene una voce `google.rpc.ErrorInfo`, il relativo `reason` è un codice stabile e leggibile dal computer. Preferirlo rispetto al testo del messaggio.

Questo vale anche per `SendStreamingMessage`: se la richiesta viene rifiutata (ad esempio parametri non validi o un messaggio inviato a un&#39;attività completata), la risposta è un singolo errore JSON-RPC con `Content-Type: application/json`, non un flusso di eventi. Controllare la risposta `Content-Type` prima di analizzarla come eventi inviati dal server.

```
{ "jsonrpc": "2.0", "id": "1",
  "error": { "code": -32001, "message": "Task not found",
    "data": [ { "@type": "type.googleapis.com/google.rpc.ErrorInfo",
                "reason": "TASK_NOT_FOUND", "domain": "a2a-protocol.org", "metadata": {} } ] } }
```

| Codice | Causa | Quando |
| --- | --- | --- |
| HTTP 401 | — | Token mancante, non valido, scaduto o sconosciuto. Il corpo è HTML per un token mancante o non valido e JSON per un token scaduto o sconosciuto (vedere [Autenticazione](#auth)). Utilizza solo il codice di stato: verifica che l’intestazione sia presente e ben formata, aggiorna il token e riprova; se l’operazione non riesce, chiedi all’Allievo di accedere. |
| HTTP 429 | — | Troppe richieste. Se è presente un&#39;intestazione `Retry-After`, attendere che sia lunga. In caso contrario, eseguire un backup esponenziale. Non riprovare a ciclo continuo. |
| `-32601` | — | Nome di metodo sconosciuto (controllare i nomi dei metodi per la versione del protocollo). |
| `-32602` | `INVALID_PARAMS` | Richiesta non valida, ad esempio `message` mancante. I dettagli del campo si trovano in `error.data`. |
| `-32001` | `TASK_NOT_FOUND` | `GetTask`/`CancelTask` per attività sconosciuta. |
| `-32002` | `TASK_NOT_CANCELABLE` | Annullamento di un&#39;attività già completata. |
| `-32004` | `UNSUPPORTED_OPERATION` | Invio di un messaggio a un&#39;attività completata (ad esempio, riutilizzo di `taskId` di un turno completato). Invia il completamento solo con `contextId`. |
| `-32005` | `CONTENT_TYPE_NOT_SUPPORTED` | Tipo di parte non supportato, ad esempio un file o un&#39;immagine. |
| `-32009` | `VERSION_NOT_SUPPORTED` | L&#39;intestazione `A2A-Version` è impostata su una versione diversa da `1.0` o `0.3` oppure su un metodo solo 1.0 (ad esempio `GetExtendedAgentCard`) denominato come 0.3. |

I codici di cui sopra si applicano alle richieste A2A 1.0. Le richieste A2A 0.3 possono ricevere un `-32603` generico per alcuni di questi casi, ad esempio l&#39;annullamento di un&#39;attività completata.

Se l’agente stesso non è in grado di completare una risposta (ad esempio, un servizio dipendente è temporaneamente non disponibile), in genere risponde con un messaggio di testo esplicativo anziché con un errore: visualizzalo all’Allievo.

## Limiti e funzionalità non supportate

| Argomento | Dettagli |
| --- | --- |
| Limitazione di velocità | Le richieste sono a tariffa limitata per Allievo. I limiti esatti non vengono pubblicati e potrebbero cambiare; la progettazione per un singolo Allievo interattivo (una richiesta alla volta, in attesa di ogni risposta) e la gestione di HTTP 429 come descritto in [Errori](#errors). |
| Tempo di risposta | In genere 5-30 secondi; i passaggi del percorso di apprendimento possono richiedere più tempo. Utilizza un timeout client di almeno 120 secondi. |
| Input | Testo e parti di dati JSON per i riferimenti agli oggetti di apprendimento. Le parti di file, immagini e byte raw non sono supportate. |
| Trasporti | Solo JSON-RPC su HTTPS. Le associazioni REST e gRPC non vengono offerte. |
| Notifiche push | Non supportato. Utilizzare lo streaming o `GetTask` per controllare un&#39;attività in un secondo momento. |
| Ambito | Solo i casi di utilizzo degli Allievi. Linee guida sull’utilizzo di Adobe Learning Manager come Allievo, non come attività di amministratore, autore o manager. |

## Protocollo e riferimento tecnico

| Funzionalità | Dettagli |
| --- | --- |
| Agente pubblico | `almLearnerAssistant` |
| Versioni di protocollo | A2A 1.0 (corrente, `A2A-Version: 1.0`). Le chiamate precedenti con stile 0.3 sono accettate anche per la compatibilità con i client A2A meno recenti. |
| Trasporti | JSON-RPC 2.0 su HTTPS |
| Metodi (1.0) | `SendMessage`, `SendStreamingMessage`, `GetTask`, `CancelTask`, `GetExtendedAgentCard` |
| Streaming | Supportato tramite `SendStreamingMessage` (1.0) o `message/stream` (0.3): le risposte vengono inviate in modo incrementale man mano che vengono generate |
| Formato di input | `text/plain`, `application/json` |
| Formato di output | `text/plain`, con dati strutturati in parti dati JSON e artifact |
| Autenticazione | Token di accesso OAuth di Adobe Learning Manager (`Authorization: oauth <token>`) |
| Provider | Adobe |

## Elenco di controllo per l&#39;implementazione client

1. Recupera `/.well-known/agent-card.json` e utilizza l&#39;endpoint in `supportedInterfaces` per la versione del protocollo; non codificarlo. Dopo l’accesso, chiama `GetExtendedAgentCard` per visualizzare le funzionalità abilitate per l’account dell’Allievo.
2. Invia `Authorization: oauth <token>`; su HTTP 401 aggiorna il token e riprova una volta, quindi chiedi all’Allievo di accedere. Non inserire mai codici rigidi o token di registro, inserirli in URL o copiare i cookie del browser.
3. Invia `A2A-Version: 1.0` e utilizza i nomi di metodo e il formato del messaggio 1.0 (o 0.3 in modo uniforme).
4. Genera nuovi `id` e `messageId` per ogni richiesta.
5. Ometti `contextId` al primo turno; riutilizza quello restituito per i follow-up. Aggiungi `taskId` solo durante la risposta a `INPUT_REQUIRED`.
6. Analizza ogni evento SSE `data:` in modo indipendente. Accetta `\r\n` terminazioni di riga.
7. Aggiungi le parti di testo della risposta in ordine e ignora testo e fotogrammi con `isFullResponse: true`.
8. Risolvi `[^n]` marcatori tramite **ogni** elemento `citations` (inclusi `isFullResponse: true`), in base al numero di marcatore; supporta sia le citazioni dell’oggetto di apprendimento che quelle del documento.
9. Utilizza un token di accesso Allievo dall’applicazione OAuth, aggiornalo con il token di aggiornamento e trattalo come opaco (non come JWT).
10. Leggi l&#39;attività da `result.task` per `SendMessage`, ma direttamente da `result` per `GetTask`/`CancelTask`.
11. Invio di fotogrammi strutturati in base al nome dell&#39;artifact o `data.type`; mantenimento dell&#39;ordine; ignoramento dei tipi sconosciuti.
12. Considera `TASK_STATE_COMPLETED`, `TASK_STATE_INPUT_REQUIRED`, `TASK_STATE_FAILED`, `TASK_STATE_CANCELED` e `TASK_STATE_REJECTED` come la fine di un turno (0,3: `"final": true`).
13. Gestisci gli errori in base all&#39;oggetto ErrorInfo `reason` se presente, altrimenti in base a `error.code`. Torna indietro su HTTP 429. Utilizza un timeout di almeno 120 secondi.
14. Inoltra le parole dell’Allievo immutate; non aggiungere istruzioni di indirizzamento o indirizzamento lato client.
15. Utilizza `respondingEntity` solo per la diagnostica.

## Client basati su browser

L&#39;endpoint A2A non supporta le richieste di cross-origin (CORS) dalle pagine Web. Chiamalo dal tuo server o da un altro componente back-end e mantieni i token di accesso sul lato server invece che nel codice del browser.

Per domande sulla tua integrazione, contatta il tuo team per l’account Adobe Learning Manager.
