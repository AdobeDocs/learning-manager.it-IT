---
title: API di Adobe Learning Manager Social Learning - Guida per gli sviluppatori
description: Genera esperienze di apprendimento sociale con profili, bacheche, post, commenti e risposte.
product: Adobe Learning Manager
api_version: primeapi/v2
guide_version: v4
endpoint_count: 46
api_tags:
  - social profile
  - board
  - post
  - comment
  - reply
http_methods:
  - GET
  - POST
  - PATCH
  - DELETE
source-git-commit: ec9f7b8592f2b85937b45ed504c2c1465c9f8977
workflow-type: tm+mt
source-wordcount: '28038'
ht-degree: 4%
---

# API di Apprendimento sociale Adobe Learning Manager

**URL della richiesta regionale:** Gli esempi di richiesta in questa guida utilizzano l&#39;area geografica degli Stati Uniti. Conferma l’area geografica dell’account e utilizza gli URL di richiesta internazionali corrispondenti. Gli esempi sono stati testati in un conto di regione USA e non sono stati testati separatamente nelle altre regioni.

**Risposte e limiti applicabili a ogni operazione in questa guida**

- **Formato errore.** Una risposta di errore API contiene lo stato HTTP, un `title` in inglese e un messaggio `source.info` con i dettagli. Un campo `code` viene restituito solo per gli errori &quot;l&#39;oggetto non esiste&quot;. Corrispondenza sullo stato e `title`.
- **Errori imprevisti.** Un errore imprevisto sul lato server restituisce HTTP 400 con il titolo `Generic Error. Check your input.`
- **Token di accesso rifiutato.** Una richiesta con token di accesso non valido, scaduto o con ambito insufficiente viene rifiutata dal servizio di autorizzazione con HTTP 401 e il titolo `Execution Error` prima che raggiunga l&#39;API.
- **Troppe richieste.** Le frequenze di richiesta mostrate nel riferimento API sono etichette informative. La tariffa applicata è configurata da Adobe Learning Manager e può variare a seconda dell’account, dell’applicazione o dell’utente. Le operazioni che non dispongono di una tariffa propria possono condividere un budget di richiesta per ogni utente e metodo HTTP. Una richiesta oltre il limite è stata rifiutata con HTTP 429 e il corpo `{"message":"429 Too many requests"}`, che non segue il formato di errore precedente. La risposta include `Retry-After` (il numero di secondi di attesa), `x-rate-limit` (la frequenza configurata) e `x-burst` (la frammentazione configurata). Attendere `Retry-After`, quindi riprovare più lentamente e con una concorrenza minore.

Collega Allievi e discussioni con le API di Apprendimento sociale di Adobe Learning Manager. Usa profili social, bacheche, post, commenti e risposte per creare un&#39;esperienza autorizzata con accesso.

La presente guida illustra 46 operazioni. Gli ID e i valori delle richieste sono illustrativi: sostituirli con record da un account di prova prima di inviare una scrittura. Il codice JSON di risposta è abbreviato per mostrare le chiavi pertinenti e non garantisce che ogni attributo venga restituito per ogni chiamante.

## Sommario

1. [Ambito e mappa delle risorse](#scope)
2. [Matrice operazione e ruolo](#matrix)
3. [Configurazione dell’account e dell’integrazione](#setup)
4. [Autenticazione e riferimento API regionale](#authentication)
5. [ID, payload, paginazione e limiti](#conventions)
6. [Riferimento campo risorsa](#fields)
7. [Includi procedure dettagliate](#includes)
- [Profilo social](#social-profile)
- [Bacheca](#board)
- [Post](#post)
- [Commento](#comment)
- [Risposta](#reply)
- [Risoluzione degli errori](#errors)
- [Flussi di lavoro e domande frequenti](#workflows)

<a id="scope"></a>

## Ambito e mappa delle risorse

Utilizza queste API per connettere i profili degli Allievi e le discussioni in un’esperienza di Apprendimento sociale connessa. La guida segue questo ordine: **Profilo social, bacheca, post, commento, risposta**. Un post appartiene a una bacheca, un commento appartiene a un post e una risposta appartiene a un commento. La lettura di un profilo social è utile per presentare un Allievo, ma non è una prima chiamata obbligatoria per ogni scrittura.

| Gruppo API | Operazioni | Risorsa primaria | Attività tipica |
| --- | --- | --- | --- |
| profilo social | 6 | socialProfile | Leggere le statistiche sulle attività e seguire le persone. |
| scheda madre | 14 | bacheca, utente, searchResult | Scopri le bacheche, gestisci i dettagli delle bacheche supportate e trova le persone nel contesto di una bacheca. |
| post | 10 | post | Contenuti di discussione, domande e sondaggi di Publish. |
| commento | 8 | commento | Parla di un post e, se consentito, contrassegna la risposta a una domanda. |
| risposta | 8 | risposta | Continua un thread di commenti. |

Tutte le 46 operazioni sono API del contesto dell’Allievo. Le funzionalità dell&#39;interfaccia utente amministrativa non le rendono API del contesto di amministrazione. I tipi di risorsa e i nomi dei parametri fanno distinzione tra maiuscole e minuscole.

<a id="matrix"></a>

## Matrice operazione e ruolo

Tutte le righe seguenti non sono disponibili nel contesto di amministrazione. Le tariffe sono richieste al minuto. Le sovvenzioni OAuth elencate insieme sono dichiarate insieme per l’operazione.

| # | Funzionamento | Concessioni OAuth dell’Allievo | Contesto amministratore | Velocità |
| --- | --- | --- | --- | --- |
| 1 | [GET /socialProfiles](#endpoint-1) | `learner:read` | Non disponibile | 15 |
| 2 | [GET /socialProfiles/{id}](#endpoint-2) | `learner:read` | Non disponibile | 15 |
| 3 | [GET /socialProfiles/{id}/follow](#endpoint-3) | `learner:read` | Non disponibile | 15 |
| 4 | [GET /socialProfiles/{id}/followers](#endpoint-4) | `learner:read` | Non disponibile | 15 |
| 5 | [POST /socialProfiles/{id}/followers](#endpoint-5) | `learner:write` | Non disponibile | 15 |
| 6 | [DELETE /socialProfiles/{id}/followers](#endpoint-6) | `learner:write` | Non disponibile | 15 |
| 7 | [GET/bacheche](#endpoint-7) | `learner:read` | Non disponibile | 10 |
| 8 | [GET /boards/{id}](#endpoint-8) | `learner:read` | Non disponibile | 15 |
| 9 | [POST /boards](#endpoint-9) | `learner:read`, `learner:write` | Non disponibile | 15 |
| 10 | [PATCH /boards/{id}](#endpoint-10) | `learner:read`, `learner:write` | Non disponibile | 15 |
| 11 | [DELETE /boards/{id}](#endpoint-11) | `learner:write` | Non disponibile | 15 |
| 12 | [POST /boards/{id}/favorite](#endpoint-12) | `learner:write` | Non disponibile | 15 |
| 13 | [DELETE /boards/{id}/favorite](#endpoint-13) | `learner:write` | Non disponibile | 15 |
| 14 | [GET/bacheche/{id}/moderatori](#endpoint-14) | `learner:read` | Non disponibile | 15 |
| 15 | [POST /boards/{id}/moderators](#endpoint-15) | `learner:write` | Non disponibile | 15 |
| 16 | [GET /boards/{id}/users](#endpoint-16) | `learner:read` | Non disponibile | 15 |
| 17 | [POST /boards/{id}/users](#endpoint-17) | `learner:write` | Non disponibile | 15 |
| 18 | [POST /boards/{id}/reportAbuse](#endpoint-18) | `learner:write` | Non disponibile | 15 |
| 19 | [POST /boards/{id}/views](#endpoint-19) | `learner:write` | Non disponibile | 15 |
| 20 | [GET /social/board/{boardId}/user/search](#endpoint-20) | `learner:read` | Non disponibile | 15 |
| 21 | [GET /bacheche/{id}/post](#endpoint-21) | `learner:read` | Non disponibile | 15 |
| 22 | [POST /boards/{id}/post](#endpoint-22) | `learner:read`, `learner:write` | Non disponibile | 15 |
| 23 | [GET/post](#endpoint-23) | `learner:read` | Non disponibile | 15 |
| 24 | [GET /post/{id}](#endpoint-24) | `learner:read` | Non disponibile | 15 |
| 25 | [PATCH /post/{id}](#endpoint-25) | `learner:read`, `learner:write` | Non disponibile | 15 |
| 26 | [DELETE /post/{id}](#endpoint-26) | `learner:read`, `learner:write` | Non disponibile | 15 |
| 27 | [POST /post/{id}/pollvote](#endpoint-27) | `learner:write` | Non disponibile | 15 |
| 28 | [POST /post/{id}/reportAbuse](#endpoint-28) | `learner:read`, `learner:write` | Non disponibile | 15 |
| 29 | [POST /post/{id}/vote](#endpoint-29) | `learner:read`, `learner:write` | Non disponibile | 15 |
| 30 | [DELETE /post/{id}/vote](#endpoint-30) | `learner:read`, `learner:write` | Non disponibile | 15 |
| 31 | [GET /post/{id}/comments](#endpoint-31) | `learner:read` | Non disponibile | 15 |
| 32 | [POST /post/{id}/comments](#endpoint-32) | `learner:read`, `learner:write` | Non disponibile | 15 |
| 33 | [GET /comments/{id}](#endpoint-33) | `learner:read` | Non disponibile | 15 |
| 34 | [PATCH /comments/{id}](#endpoint-34) | `learner:read`, `learner:write` | Non disponibile | 15 |
| 35 | [DELETE /comments/{id}](#endpoint-35) | `learner:read`, `learner:write` | Non disponibile | 15 |
| 36 | [POST /comments/{id}/reportAbuse](#endpoint-36) | `learner:read`, `learner:write` | Non disponibile | 15 |
| 37 | [POST /comments/{id}/vote](#endpoint-37) | `learner:read`, `learner:write` | Non disponibile | 15 |
| 38 | [DELETE /comments/{id}/vote](#endpoint-38) | `learner:read`, `learner:write` | Non disponibile | 15 |
| 39 | [GET /comments/{id}/replies](#endpoint-39) | `learner:read` | Non disponibile | 15 |
| 40 | [POST /comments/{id}/replies](#endpoint-40) | `learner:read`, `learner:write` | Non disponibile | 15 |
| 41 | [GET /replies/{id}](#endpoint-41) | `learner:read` | Non disponibile | 15 |
| 42 | [PATCH /replies/{id}](#endpoint-42) | `learner:read`, `learner:write` | Non disponibile | 15 |
| 43 | [DELETE /replies/{id}](#endpoint-43) | `learner:read`, `learner:write` | Non disponibile | 15 |
| 44 | [POST /replies/{id}/reportAbuse](#endpoint-44) | `learner:read`, `learner:write` | Non disponibile | 15 |
| 45 | [POST /replies/{id}/vote](#endpoint-45) | `learner:read`, `learner:write` | Non disponibile | 15 |
| 46 | [DELETE /replies/{id}/vote](#endpoint-46) | `learner:read`, `learner:write` | Non disponibile | 15 |

### Autorizzazioni a livello di oggetto

Le concessioni OAuth riportate nella tabella precedente determinano se l’applicazione può chiamare un’operazione. Apprendimento sociale quindi confronta l’Allievo che ha effettuato l’accesso con la bacheca, pubblica, commenta o risponde che sono i nomi della richiesta. Un Allievo il cui token dispone della concessione corretta può comunque essere rifiutato.

Una bacheca è visibile a un Allievo quando è attivo e l’Allievo è nel suo pubblico o l’Allievo è un membro della bacheca privata. Le impostazioni per utenti speciali non consentono l’iscrizione a una bacheca privata.

| Object | Azione e funzionamento | Chi è autorizzato | Note |
| --- | --- | --- | --- |
| Bacheca | Creazione: [POST /boards](#endpoint-9) | Allievo con autorizzazione alla creazione di bacheche | L’account imposta questo valore in **Autorizzazioni per la creazione della bacheca**: tutti gli Allievi o un gruppo di Allievi approvato. Il creatore è il chiamante. |
| Bacheca | Lettura: [GET/bacheche](#endpoint-7), [GET/bacheche/{id}](#endpoint-8) | Un Allievo che può visualizzare la bacheca | Gli elenchi restituiscono solo le bacheche visibili all’Allievo. |
| Bacheca | Modifica o elimina: [PATCH /boards/{id}](#endpoint-10), [DELETE /boards/{id}](#endpoint-11) | Un moderatore della bacheca | Un membro ordinario o visualizzatore viene rifiutato. |
| Bacheca | Aggiungi moderatori: [POST /boards/{id}/moderatori](#endpoint-15) | Un moderatore della bacheca | |
| Bacheca | Aggiungi utenti: [POST /boards/{id}/users](#endpoint-17) | Un moderatore del consiglio, su una bacheca PRIVATA | Le schede pubbliche e con restrizioni restituiscono HTTP 400. |
| Bacheca | Preferiti, visualizza e segnala: [POST /boards/{id}/favorite](#endpoint-12), [DELETE /boards/{id}/favorite](#endpoint-13), [POST /boards/{id}/views](#endpoint-19), [POST /boards/{id}/reportAbuse](#endpoint-18) | Un Allievo che può visualizzare la bacheca | |
| Post | Leggi: [GET /boards/{id}/post](#endpoint-21), [GET /post](#endpoint-23), [GET /post/{id}](#endpoint-24) | Un Allievo che può visualizzare la bacheca | Una singola lettura può restituire un post attivo, bozza o ritirato a uno di questi Allievi. Un post eliminato restituisce HTTP 400. |
| Post | Creazione: [POST /boards/{id}/post](#endpoint-22) | Un Allievo autorizzato a pubblicare sulla bacheca | L&#39;attributo `postingAllowed` della risorsa della bacheca fornisce un&#39;indicazione del contesto chiamante. Il proprietario è sempre il chiamante. |
| Post | Modifica contenuto: [PATCH /post/{id}](#endpoint-25) | Solo il proprietario del post | Un moderatore o un amministratore della bacheca è rifiutato. |
| Post | Modifica il segnaposto: [PATCH /post/{id}](#endpoint-25) con un valore `isPinned` diverso | Il proprietario del post che è anche moderatore della bacheca o amministratore | Solo il segnaposto cambia in quella richiesta. |
| Post | Elimina: [DELETE /post/{id}](#endpoint-26) | Il proprietario del post o un moderatore della bacheca | |
| Post | Votazione, relazione e votazione: [POST /posts/{id}/vote](#endpoint-29), [DELETE /posts/{id}/vote](#endpoint-30), [POST /posts/{id}/reportAbuse](#endpoint-28), [POST /posts/{id}/pollvote](#endpoint-27) | Un Allievo che può visualizzare la bacheca | Una votazione o una relazione richiedono un posto attivo in un comitato attivo. Per un voto di sondaggio è necessario un `optionId` che appartenga al sondaggio. |
| Commento | Leggi: [GET /posts/{id}/comments](#endpoint-31), [GET /comments/{id}](#endpoint-33) | Un Allievo che può visualizzare la bacheca | |
| Commento | Creazione: [POST /post/{id}/comments](#endpoint-32) | Un Allievo che può visualizzare la bacheca | Il post deve essere attivo. |
| Commento | Modifica testo: [PATCH /comments/{id}](#endpoint-34) | Solo il proprietario del commento | Un moderatore, un amministratore e il proprietario del post vengono rifiutati per una modifica del testo. |
| Commento | Contrassegna o deseleziona una risposta corretta: [PATCH /comments/{id}](#endpoint-34) con `isCorrectAnswer` | Solo il proprietario del post DOMANDA | Un commentatore che non è il proprietario del post viene rifiutato. Un post di un altro tipo restituisce HTTP 400 `Post is not of type QUESTION`. |
| Commento | Elimina: [DELETE /comments/{id}](#endpoint-35) | Il proprietario del commento o un moderatore della bacheca | |
| Commento | Votazione e relazione: [POST /comments/{id}/vote](#endpoint-37), [DELETE /comments/{id}/vote](#endpoint-38), [POST /comments/{id}/reportAbuse](#endpoint-36) | Un Allievo che può visualizzare la bacheca | Il commento, il post e la bacheca devono essere attivi. |
| Risposta | Lettura: [GET /comments/{id}/replies](#endpoint-39), [GET /replies/{id}](#endpoint-41) | Un Allievo che può visualizzare la bacheca | |
| Risposta | Creazione: [POST /comments/{id}/replies](#endpoint-40) | Un Allievo che può visualizzare la bacheca | Il commento deve essere attivo. |
| Risposta | Modifica: [PATCH /replies/{id}](#endpoint-42) | Solo il proprietario della risposta | Il proprietario del post, il proprietario del commento, un moderatore e un amministratore vengono rifiutati. |
| Risposta | Elimina: [DELETE /replies/{id}](#endpoint-43) | Il proprietario della risposta o un moderatore del forum | |
| Risposta | Votazione e relazione: [POST /replies/{id}/vote](#endpoint-45), [DELETE /replies/{id}/vote](#endpoint-46), [POST /replies/{id}/reportAbuse](#endpoint-44) | Un Allievo che può visualizzare la bacheca | La risposta, il suo post e la bacheca devono essere attivi. |

Un controllo di proprietà, moderatore o visibilità non riuscito restituisce HTTP 401 con il titolo `Unauthorized Access` e nessun `source.info`. Un oggetto mancante o inattivo restituisce HTTP 400 con un titolo e `source.info`. Vedere [Risoluzione degli errori](#errors). Le modifiche sono di solo proprietario, quindi una modifica del contenuto che non riesce con 401 non viene corretta da un token moderatore o amministratore.

<a id="setup"></a>

## Configurazione dell’account e dell’integrazione

### Amministratore di integrazione

1. Nell’app Amministratore di integrazione, registra un’applicazione con le concessioni OAuth dell’Allievo richieste dalle sue operazioni.
2. Ottenere un token di accesso individuale al contesto dell’Allievo per l’utente che ha effettuato l’accesso. Utilizzare `learner:read` per le letture e le autorizzazioni di scrittura elencate in ogni operazione.
3. Mantieni i segreti dell&#39;applicazione e le credenziali amministrative in un backend attendibile. Un&#39;operazione `learner:write` potrebbe richiedere anche `learner:read` se l&#39;applicazione esegue un GET di conferma.
4. Conferma l’area dell’account e il pubblico approvato prima di presentare i dati del profilo, della bacheca o dell’utente.

### L’Amministratore

1. Apri **Apprendimento sociale > Impostazioni** e abilita Apprendimento sociale per la popolazione interessata. Per la prima impostazione, il controllo Abilita è disponibile anche nella pagina Attività.
2. Configura l’ambito Allievo interno utilizzando la caratteristica utente o il campo attivo applicabile. Configura l’ambito Allievo esterno utilizzando il profilo esterno previsto.
3. Verifica le **autorizzazioni per la creazione della bacheca** prima che un Allievo crei una bacheca. Scegli tutti gli Allievi o un gruppo di Allievi approvato in base alla policy dell’account.
4. Scegli la modalità di cura dei contenuti applicabile e configura le competenze e gli SME per il flusso di lavoro di cura supportato.
5. Configura i gruppi di utenti speciali solo se è prevista la partecipazione a più ambiti. Le impostazioni per gli utenti speciali non sono autorizzazioni OAuth e non consentono l’iscrizione a una bacheca privata.
6. Conferma le abilità utilizzate dalle bacheche sono attive e appartengono all’account.

La Guida per l’Amministratore descrive un periodo di propagazione fino a 60 minuti per le modifiche rilevanti relative a ambito, creazione della scheda madre e impostazioni per utenti speciali. Non utilizzare tali indicazioni dell’interfaccia utente come risposta o tempo di elaborazione garantito per una singola richiesta API.

Le chiamate API di Apprendimento sociale verificano che l’Apprendimento sociale sia abilitato per l’account e il chiamante prima che convalidino i parametri della richiesta. Se non è abilitata, la chiamata viene rifiutata con HTTP 401 e il titolo `Unauthorized Access`, senza `source.info`. L’API mantiene un risultato abilitato per un massimo di 30 minuti per utente, pertanto le chiamate possono continuare a funzionare per un massimo di 30 minuti dopo che l’Apprendimento sociale è stato disattivato.

### Partecipanti e autori del consiglio di amministrazione

Utilizza l’interfaccia utente di Apprendimento sociale per controllare la bacheca selezionata e il relativo pubblico corrente prima di modificarla. La condivisione utente-gruppo di una scheda privata è un flusso di lavoro dell’interfaccia utente amministrativa separato; i corpi di appartenenza in questa guida identificano i singoli utenti. Il ruolo Autore di per sé non concede il token di Allievo, l’autorizzazione alla gestione della bacheca o l’autorizzazione a modificare il post di un’altra persona.

Per le risposte alle domande, distinguere il **proprietario del post** dal **proprietario del commento**. Il proprietario del post controlla il marcatore di risposta corretto; il proprietario del commento controlla il contenuto dei commenti. Un moderatore o un amministratore della bacheca non può sostituire i controlli di proprietà sulle operazioni di content PATCH.

<a id="authentication"></a>

## Autenticazione, aree geografiche e sicurezza in scrittura

Queste operazioni richiedono un Allievo che ha effettuato l’accesso e un token OAuth per il contesto dell’Allievo. **Gli ambiti sono concessioni OAuth, non ruoli account.** Una concessione di `admin:read` o `admin:write` non è un superset dell’accesso dell’Allievo. Quando si seleziona un ruolo nel riferimento API, vengono modificate le operazioni visualizzate e non le autorizzazioni di un token esistente.

<a id="api-reference"></a>

### Test nel riferimento API

| Area Conto | Informazioni di riferimento sulle API Swagger | Host API |
| --- | --- | --- |
| USA | [Apri riferimento USA](https://learningmanager.adobe.com/docs/primeapi/v2/) | https://learningmanager.adobe.com |
| UE | [Riferimento UE aperto](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | https://learningmanagereu.adobe.com |
| APAC | [Apri riferimento APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | https://learningmanagerapac.adobe.com |
| Francia | [Apri riferimento Francia](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | https://learningmanagerfr.adobe.com |

1. Aprire il riferimento per l&#39;area assegnata al conto. Usa lo stesso host per le autorizzazioni e le richieste.
2. In **Seleziona ruolo**, scegli **Allievo**. La scelta di **Amministratore** non fornisce le operazioni di Apprendimento sociale qui trattate.
3. Seleziona **Autorizza** e autorizza l’applicazione per l’Allievo e l’account corretti.
4. Espandi il gruppo API e l’operazione. Sostituire gli ID di percorso campione e i valori di query con gli ID dell&#39;account di test. Per una scrittura JSON-body, incolla il suo esempio JSON separato nel campo body.
5. Seleziona **Prova!**. Verifica **l&#39;URL della richiesta**, il valore **Curl** generato e lo stato e il corpo della risposta.
6. Redigi token di accesso, dati personali, URL dei file multimediali firmati e segreti dell’applicazione prima di condividere qualsiasi output.

**Prova! invia una richiesta reale.** Utilizza un account di prova per la creazione della bacheca, le modifiche all’iscrizione, i post, i commenti, le risposte, i voti e l’eliminazione. Non testare le modifiche distruttive rispetto al contenuto di produzione dell’Allievo.

### Intestazioni richieste

```http
Authorization: Bearer <learner-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Per una richiesta con un corpo JSON, invia anche:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

Tutti i percorsi di richiesta seguenti iniziano con /primeapi/v2. Aggiungi il prefisso all’host API assegnato dell’account. Le azioni POST e DELETE non corpo non devono essere riscritte come richieste JSON-body non documentate.

### Privacy e ripristino

Utilizza un contesto di Allievo autorizzato per ogni utente che ha effettuato l’accesso. Queste API non sono feed di dati anonimi o condivisi dall’utente. Riduci al minimo i dati di profilo e menzione visualizzati nell&#39;applicazione e non trasformare le classificazioni social a livello di account in una directory utente senza restrizioni.

Conservare l&#39;operazione e la destinazione desiderate prima di una scrittura. Dopo un timeout o un errore, controllare l&#39;oggetto o l&#39;elenco corrente prima di riprovare. In particolare, una richiesta di creazione di una bacheca non riuscita può lasciare una bacheca senza l’associazione di abilità prevista. Non presumere un ripristino dello stato precedente, una prevenzione dei duplicati o un risultato identico a una volta.

<a id="conventions"></a>

## ID, payload, paginazione e limiti

<a id="ids"></a>

### Ottieni gli ID corretti

| ID o valore | Ottieni da | Utilizzalo per |
| --- | --- | --- |
| ID utente corrente | `GET /user`: `data.id` | Chiamate con profilo social autonomo e identificazione del chiamante. |
| Altro ID utente | `GET /users` o `GET /users/{id}`: utente restituito `data.id` | Segui le destinazioni, l&#39;iscrizione alle bacheche, i moderatori e i filtri utente supportati. Il rilevamento degli allievi resta soggetto alla propria visibilità. |
| ID profilo social | `GET /socialProfiles`: `data[].id`; è uguale all&#39;ID utente | `GET /socialProfiles/{id}` e percorsi di follow-list. Un utente dell’account non dispone necessariamente di un record di statistiche social. |
| ID bacheca | `GET /boards`: `data[].id` o `POST /boards`: `data.id` | Dettagli della bacheca, iscrizione, post, preferiti, reporting, visualizzazioni e ricerca utente della bacheca. |
| ID post | `GET /boards/{id}/posts` o `GET /posts`: `data[].id`; risposta di creazione `data.id` | Pubblica dettagli, commenti, votazioni, post voti e reportistica. |
| ID commento | `GET /posts/{id}/comments`: `data[].id`; risposta di creazione `data.id` | Commenta dettagli, risposte, commenti voti e creazione di report sui commenti. |
| ID risposta | `GET /comments/{id}/replies`: `data[].id`; risposta di creazione `data.id` | Rispondi ai dettagli, rispondi ai voti e rispondi ai report. Non sostituire un ID commento. |
| ID definizione abilità | `GET /skills` o `GET /skills/{id}`: abilità `data.id` restituita | Associazioni di abilità della bacheca e filter.board.skills. Utilizza ID di abilità numerici attivi, non ID di livello di abilità o ID di esempio composti. |
| OptionId sondaggio | `GET /posts/{id}`: opzioni nella stringa JSON in `data.attributes.otherData` | `POST /posts/{id}/pollvote`. Utilizzare un&#39;opzione effettivamente restituita per il sondaggio. |

`GET /user`, /users e /skills sono API di individuazione ID non incluse in questi cinque gruppi. La concessione di lettura è `learner:read` nel contesto dell’Allievo o `admin:read` nel contesto dell’Amministratore. Una chiamata di individuazione dell’amministratore non autorizza una scrittura di Apprendimento sociale. Utilizzare lo stesso account e la stessa area per l&#39;individuazione e l&#39;operazione successiva.

Mantieni gli ID come stringhe esattamente come restituito. Gli ID utente, bacheca, post, commento e risposta identificano risorse diverse anche quando i valori sono simili. Non dividere un ID, pluralizzare un tipo per inventare un endpoint o sostituire un UUID con un ID numerico. Gli esempi utilizzano nomi e ID fittizi; è necessario sostituirli e nessun ID di esempio garantisce il successo.

### Famiglie payload

Le scritture di risorse ordinarie utilizzano un oggetto dati con tipo, attributi e qualsiasi relazione supportata. L’iscrizione alle bacheche e le aggiunte dei moderatori utilizzano invece una matrice di dati di identificatori utente. I campi leggibili di una risorsa non sono automaticamente scrivibili.

Usare corpi minimi. I conteggi, le marche temporali, lo stato calcolato del voto e molti altri campi di risposta non sono modifiche. I tipi corretti sono importanti anche quando un campo viene ignorato. Un ID corpo viene omesso durante la creazione e deve corrispondere al percorso in PATCH. L’URI determina la bacheca principale, il post o il commento per una creazione secondaria.

### Paginazione

Gli elenchi di paging offset iniziano dalla pagina [offset]=0 e normalmente utilizzano la pagina [limit]=10. Il massimo normale è 10 sia con che senza inclusione. Usa dimensioni di pagina positive; una pagina di dimensioni pari a zero può generare una continuazione che non avanza.

Solo la ricerca utente-bacheca utilizza la pagina [cursore] in questa guida. Utilizza la continuazione links.next restituita per lo stesso account, Allievo, filtri, inclusioni e ordinamento. Un cursore non è un checkpoint di sincronizzazione duraturo, un&#39;istantanea stabile o un feed di esatta una volta. Avvia una nuova scansione per un&#39;esecuzione di sincronizzazione successiva e proteggi da ripetute continuazioni.

La modifica degli elenchi può generare duplicati, omissioni o dati correlati parzialmente disponibili. Tenere traccia delle risorse in base al tipo e all&#39;ID, non in base alla posizione dell&#39;array. Una pagina breve o una relazione mancante non è un segnale di eliminazione universale.

### ID query batch e tassi

La query ID è pubblicata in `GET /boards`, `GET /boards/{id}/posts`, `GET /posts/{id}/comments` e `GET /comments/{id}/replies`. Invia un elenco separato da virgole con un massimo di 10 ID. La modalità ID può ignorare la normale gestione delle dimensioni della pagina, ma non ignora i vincoli relativi all’account o al percorso principale. Il limite di query a 10 ID non definisce un limite di membri JSON per il corpo.

`GET /boards` pubblica 10 richieste al minuto. Ogni altra operazione qui pubblica 15 richieste al minuto. Ritocca le chiamate ed evita le esplosioni. Utilizzare la frequenza elencata per l&#39;operazione anziché copiare un limite da un&#39;altra famiglia API.

### Esempi di richieste e risposte di paginazione

#### Esempio di offset

Utilizza pagine di dimensioni deliberatamente ridotte pari a 2. Questi record fittizi mostrano come funziona una continuazione offset quando viene restituita una pagina intera.

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards?page[offset]=0&page[limit]=2&sort=name&filter.state=ACTIVE
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/boards?page[offset]=0&page[limit]=2&sort=name&filter.state=ACTIVE",
    "next": "https://learningmanager.adobe.com/primeapi/v2/boards?page[offset]=2&page[limit]=2&sort=name&filter.state=ACTIVE"
  },
  "data": [
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "state": "ACTIVE"
      }
    },
    {
      "id": "72102",
      "type": "board",
      "attributes": {
        "name": "Partner API Practice",
        "state": "ACTIVE"
      }
    }
  ]
}
```

Segui links.next senza modificare l’ordinamento, il filtro, le dimensioni della pagina, l’account o il contesto dell’Allievo. L&#39;URL visualizzato si riferisce a un account statunitense. Utilizzare l&#39;host assegnato all&#39;account effettivo. Proteggere da una continuazione ripetuta e non riutilizzare un elenco di scostamento come checkpoint incrementale durevole.

#### Esempio di cursore

Per la ricerca utente/bacheca, inizia senza cursore. Se la risposta fornisce links.next, seguire l&#39;URL restituito o riutilizzare il relativo valore di pagina[cursor] per lo stesso contesto di query.

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10",
    "next": "https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10&page[cursor]=example-returned-cursor"
  },
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "modelType": "user"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ]
}
```

example-returns-cursor è un componente sostitutivo fittizio per una continuazione opaca restituita dal servizio, non un cursore valido da incollare in una richiesta dal vivo. Non derivare un cursore da un ID utente né decodificarlo per creare un checkpoint di sincronizzazione. Avvia una nuova sequenza di ricerca quando cambia il contesto dell’interrogazione, dell’inclusione o dell’Allievo.

<a id="fields"></a>

## Riferimento a campo risorsa e relazione

Gli elenchi utilizzano i dati come matrice; i dettagli utilizzano un oggetto dati. Ogni risorsa di primo livello ha un tipo e un ID. Leggere i valori ordinari dagli attributi. Il concatenamento delle relazioni contiene solo il tipo e l&#39;ID collegati. Utilizzare un&#39;inclusione o un dettaglio autorizzato letto per l&#39;oggetto correlato completo. La presenza dell&#39;attributo può variare in base al contesto del chiamante e alla disponibilità dei dati.

### Profilo social

| Chiave JSON esatta | Tipo | Usa/Scrivi limite |
| --- | --- | --- |
| `data.id` | Stringa | ID utente. Utilizza `GET /user`, `GET /users` o `GET /socialProfiles` per l&#39;ID appropriato. |
| `data.type` | Stringa | socialProfile. |
| `data.attributes.postCount` | Intero | Conteggio post restituito. Impossibile scrivere in queste operazioni. |
| `data.attributes.commentCount` | Intero | Numero di commenti restituiti. Non scrivibile. |
| `data.attributes.followerCount` | Intero | Numero di follower restituiti; follow/unfollow sono azioni separate. |
| `data.attributes.socialPoints` | Intero | Punti social restituiti; filter.window non converte questo valore in un totale di sola finestra. |
| `data.attributes.windowedStats.postCount` | Intero | Conteggio dei post incorporati per la finestra allTime/7/14/30 selezionata dell&#39;elenco. |
| `data.attributes.user` | Object | Attributi utente incorporati, non `relationships.user`. ID omesso nell&#39;oggetto incorporato. Utilizzare `data.id`. |

### Bacheca

| Chiave JSON esatta | Tipo | Usa/Scrivi limite |
| --- | --- | --- |
| `data.attributes.name` | Stringa | Nome non vuoto obbligatorio durante la creazione e la creazione di PATCH. |
| `data.attributes.description` | Stringa | Descrizione semplice; campo di scrittura supportato. |
| `data.attributes.richTextdescription` | Stringa | Esatta ortografia pubblicata. Il testo RTF non vuoto ha la precedenza per la scrittura di una descrizione. |
| `data.attributes.visibility` | Stringa | PUBLIC, PRIVATE o RESTRICTED; obbligatorio per create e PATCH. |
| `data.attributes.state` | Stringa | Stato del ciclo di vita di lettura. Utilizzare ACTIVE negli esempi e DELETE per l&#39;eliminazione; non applicare le PATCH DELETED/RETIRED. |
| `data.attributes.url` | Stringa | URL della bacheca restituito; non utilizzarlo come endpoint ID o OAuth. |
| `data.attributes.activityLevel` | Stringa | Classificazione attività restituita, non un punteggio attività scrivibile. |
| `data.attributes.dateCreated / dateUpdated` | Stringa | Informazioni sulla data restituite; timestamp non scrivibili. |
| `data.attributes.postCount / viewsCount / userCount` | Intero | Contatori restituiti; non modifiche dirette. La visualizzazione della registrazione è un&#39;azione separata. |
| `data.attributes.isFavorite` | Booleano | Indicatore preferito del chiamante; utilizza POST/DELETE preferito anziché PATCH. |
| `data.attributes.postingAllowed` | Booleano | È stata restituita un&#39;indicazione del contesto del chiamante, non un&#39;autorizzazione OAuth concessa o proprietario del contenuto. |
| `data.relationships.createdBy.data` | Identificatore | type=id utente e creatore. La creazione utilizza il chiamante; non si tratta di un controllo create-as-user. |
| `data.relationships.skills.data[]` | matrice Identificatore | type=abilità con ID di definizione abilità da `GET /skills`. Collegamento di associazione di abilità non vuoto supportato. |

### Post

| Chiave JSON esatta | Tipo | Usa/Scrivi limite |
| --- | --- | --- |
| `data.attributes.text / richText` | Stringa | Contenuto. Il formato RTF non vuoto ha la precedenza; il formato PATCH con testo omesso può essere cancellato. |
| `data.attributes.postingType` | Stringa | PREDEFINITO, DOMANDA o SONDAGGIO per le scritture post fornite. |
| `data.attributes.state` | Stringa | Stato del ciclo di vita di lettura; lo stato post-scrittura fornito accetta ACTIVE. Usa DELETE per l’eliminazione. |
| `data.attributes.otherData` | Stringa | Per POLL, una stringa JSON contenente la matrice delle opzioni. Non è una matrice di attributi JSON diretta. |
| `data.attributes.thumbnailUrl` | Stringa | Valore di miniatura tipizzato facoltativo quando utilizzato. |
| `data.attributes.isPinned` | Stringa | Forma stringa come &quot;true&quot; o &quot;false&quot;, non booleana JSON. |
| `data.attributes.isAnswered` | Booleano | Indicatore di risposta restituito. false può essere cancellato da owner PATCH; true non seleziona un commento di risposta. |
| `data.attributes.isCurated` | Booleano | Sono state restituite informazioni sulla cura, se presenti, e non una modifica diretta. |
| `data.attributes.dateCreated / dateUpdated` | Stringa | Date restituite. DateUpdated può includere l&#39;attività. Timestamp non scrivibili. |
| `data.attributes.upVote / downVote / commentCount / viewsCount` | Intero | Contatori restituiti; utilizzare le azioni supportate separate. |
| `data.attributes.myVoteStatus` | Stringa | Sono state restituite informazioni sul voto del chiamante, non un valore di query di voto o un comando di voto scrivibile. |
| `data.attributes.pollStats` | Stringa | Statistiche di polling restituite, se presenti. Non scrivibili. |
| `data.attributes.myPoll.optionId` | Intero | Selezione del chiamante incorporata, se presente; utilizza pollvote per inviare un ID opzione effettivo. |
| `data.attributes.myPoll.dateCreated` | Stringa | Timestamp di selezione restituito. In questo caso non viene visualizzato alcun ID di selezione di polling autonomo. |
| `data.attributes.resource` | Object | Attributi di risorsa incorporati. Il collegamento non è `relationships.resource`. |
| `data.relationships.createdBy.data` | Identificatore | Proprietario del post: type=user e id. Content PATCH utilizza il contesto Allievo del proprietario. |
| `data.relationships.parent.data` | Identificatore | type=bacheca e l’ID della bacheca principale. |
| `data.relationships.userMentions.data[]` | matrice Identificatore | Il collegamento dell&#39;utente è stato restituito per le menzioni. Non inoltrato come menzione garantita creazione/modifica da parte di questi organismi. |

### Commento

| Chiave JSON esatta | Tipo | Usa/Scrivi limite |
| --- | --- | --- |
| `data.attributes.text / richText` | Stringa | Contenuto del commento. Il formato RTF non vuoto ha la precedenza. La modifica del contenuto richiede il proprietario del commento. |
| `data.attributes.otherData` | Stringa | Dati aggiuntivi facoltativi quando utilizzati. |
| `data.attributes.commentMarker` | Stringa | Indicatore posizione contenuto quando utilizzato; non ID post/commento. |
| `data.attributes.isPinned` | Stringa | Valore di segnaposto stringa, non booleano JSON. |
| `data.attributes.isCorrectAnswer` | Booleano | La modifica richiede il proprietario del post della domanda principale. |
| `data.attributes.state` | Stringa | Stato del ciclo di vita restituito; non inoltrato come transizione di scrittura del contenuto. |
| `data.attributes.dateCreated / dateUpdated` | Stringa | Timestamp restituiti; non scrivibile. |
| `data.attributes.upVote / downVote / replyCount` | Intero | Contatori restituiti; non modifiche dirette. |
| `data.attributes.myVoteStatus` | Stringa | Sono state restituite informazioni sul voto del chiamante; non un attributo di voto scrivibile. |
| `data.attributes.resource` | Object | Attributi di risorsa incorporati se presenti. |
| `data.relationships.createdBy.data` | Identificatore | type=user e l’ID del proprietario del commento. |
| `data.relationships.parent.data` | Identificatore | type=post e l’ID del post principale. |
| `data.relationships.userMentions.data[]` | matrice Identificatore | È stata restituita la menzione utente linkage; non concede di per sé l&#39;autorizzazione di scrittura/tag. |

### Risposta

| Chiave JSON esatta | Tipo | Usa/Scrivi limite |
| --- | --- | --- |
| `data.attributes.text / richText` | Stringa | Rispondere al contenuto. Il formato RTF non vuoto ha la precedenza. Content PATCH richiede il proprietario della risposta. |
| `data.attributes.otherData` | Stringa | Dati aggiuntivi facoltativi quando utilizzati. |
| `data.attributes.isPinned` | Stringa | Valore di segnaposto stringa, non booleano JSON. |
| `data.attributes.state` | Stringa | Stato del ciclo di vita restituito; non inoltrato come transizione di scrittura del contenuto. |
| `data.attributes.dateCreated / dateUpdated` | Stringa | Timestamp restituiti; non scrivibile. |
| `data.attributes.upVote / downVote` | Intero | Contatori restituiti. Utilizzare azioni di voto anziché scrivere contatori. |
| `data.attributes.myVoteStatus` | Stringa | Sono state restituite informazioni sul voto del chiamante, non un comando di input. |
| `data.attributes.resource` | Object | Attributi di risorsa incorporati se presenti. |
| `data.relationships.createdBy.data` | Identificatore | type=user e l’ID del proprietario della risposta. |
| `data.relationships.parent.data` | Identificatore | type=comment e l’ID del commento principale. |
| `data.relationships.userMentions.data[]` | matrice Identificatore | È stato restituito un linkage di menzione utente; non è garantita un&#39;azione di scrittura/tag. |

### Dati di sondaggio e risorse social incorporate

| Chiave JSON esatta | Tipo | Usa/Scrivi limite |
| --- | --- | --- |
| `attributes.resource.contentType` | Stringa | Tipo di contenuto della risorsa restituito. Utilizza il flusso di lavoro di caricamento/contenuto supportato dall’account previsto per la scrittura di una risorsa. |
| `attributes.resource.data` | Stringa | URL o dati delle risorse. Una risorsa per la creazione di commenti/risposte specificata richiede dati non vuoti. |
| `attributes.resource.sourceUrl` | Stringa | URL di origine restituito, se presente; non inoltrato come normale modifica di creazione di risorse in questi corpi di contenuto. |
| `attributes.resource.state` | Stringa | Lo stato restituito può descrivere l&#39;elaborazione, l&#39;esito positivo o negativo. Non si tratta di una garanzia per i tempi di elaborazione. |
| `attributes.resource.duration` | Intero | Durata restituita in secondi; non inoltrata come modifica della durata del corpo del contenuto. |
| `attributes.resource.id` | Non presente | Queste risposte incorporate non forniscono un ID risorsa. Non creare un filtro ID risorsa da questo oggetto. |
| `attributes.myPoll` | Object | OptionId e dateCreated incorporati. Non è richiesto alcun wrapper ID/tipo o collegamento `relationships.myPoll`. |

### Espansioni a livello di utente, abilità e abilità

Un utente incluso è una risorsa di primo livello type=user con il proprio ID, i propri attributi e le relazioni consentite. `attributes.user` di un profilo social è un oggetto attributi incorporato, non lo stesso wrapper di primo livello. I campi peer e self possono differire. Utilizza i campi nome/avatar richiesti dall’applicazione e non rivelare i dettagli dell’utente privato solo perché sono presenti in un elenco di campi condivisi.

| Risorsa correlata | Tasti dei campi da leggere | Chiavi di relazione |
| --- | --- | --- |
| utente | `attributes.name`, avatarUrl, bio, contentLocale, e-mail, enrollOnClick, campi, gamificationEnabled, lastLoginDate, metadati, pointsEarned, pointsReeded, preferredResolution, profilo, ruoli, stato, timeZoneCode, uiLocale, userType, userUniqueId; campo UUID binUserId dove restituito | `relationships.account.data` e `relationships.manager.data`, se consentito. Non tutti i campi condivisi tra pari o i collegamenti del manager sono disponibili. |
| abilità | `attributes.name`, descrizione, stato | `relationships.levels.data[]` con type=skillLevel e ID propri. |
| LivelloAbilità | `attributes.name`, level (stringa), maxCredits (numero), digitare dove presente | `relationships.skill.data`; `relationships.badge.data` facoltativo se restituito. |

Ottenere un ID manager da `relationships.manager.data` o `GET /user?include=manager` di un utente restituito, se consentito, quindi utilizzare un `GET /users/{id}` autorizzato separatamente. Ottenere un ID account da `GET /user?include=account` o `relationships.account.data` restituito. Non sostituisce l&#39;host regionale o un campo del corpo in queste operazioni. Ottieni ID del livello di abilità da `GET /skills/{skillId}?include=levels` o il collegamento dei livelli restituiti dall&#39;abilità. Se per la visualizzazione viene utilizzato un collegamento di badge facoltativo, ottenere l&#39;ID badge dal livello di abilità `relationships.badge.data` restituito (ad esempio, tramite `GET /skills/{skillId}?include=levels`), quindi utilizzare un `GET /badges/{id}` autorizzato separatamente. Non sostituire un ID badge con un ID definizione abilità bacheca.

### Risultato della ricerca bacheca-utente

| Chiave esatta | Significato |
| --- | --- |
| `data[].type` / id | Identità di risorsa principale searchResult. |
| `data[].attributes.name`, modelType, modelSubType, state, description | Restituzione delle informazioni di ricerca/visualizzazione in caso di compilazione. Questa ricerca utente-bacheca non è un catalogo o una ricerca corso. |
| `data[].attributes.snippets[].snippet`/snippetType | Testo del frammento incorporato e indicazione del campo corrispondente. Il testo del frammento può includere un markup di evidenziazione. |
| `data[].attributes.email` | Non compilato come attributo di risultato di ricerca dell’Allievo di primo livello in questa operazione. Uno snippet non è un’esportazione e-mail senza restrizioni. |
| `data[].relationships.model.data` | Tipo/ID correlato effettivo. La relazione condivisa è polimorfica; l&#39;espansione supportata di questa operazione è destinata agli utenti. |
| incluso[] | Risorse complete correlate, se richieste e disponibili; partecipa per tipo e ID, non per posizione dei risultati della ricerca. |

### Corpo del report e informazioni sull&#39;errore

I corpi dei report per post, commenti e risposte utilizzano `data.type`=reportAbuse e `data.attributes.reason` come stringa. Se la segnalazione viene completata, non viene restituita alcuna risorsa report. La segnalazione da parte del consiglio è un&#39;azione priva di effetti. Per gli errori delle richieste gestite, leggere le informazioni sullo stato flat/titolo/origine descritte in [Risoluzione dei problemi](#errors) e ispezionare il codice/ID errore solo se presente.

Gli attributi sconosciuti possono essere ignorati, mentre i tipi errati sui campi riconosciuti possono comunque avere esito negativo. Utilizzare i corpi degli endpoint minimi e confermare i valori desiderati dopo ogni scrittura; non incollare un&#39;intera risposta in PATCH.

<a id="includes"></a>

## Utilizzare Includi per recuperare informazioni correlate

### Leggere il concatenamento e gli attributi incorporati in modo diverso

Utilizzare Includi solo nei casi in cui l&#39;operazione lo pubblica e lo utilizza. Una richiesta pulita è una richiesta senza query di inclusione. Una risposta pulita può comunque contenere un collegamento di relazione, oggetti incorporati o menzionare automaticamente gli utenti. Gli esempi abbreviati di seguito illustrano le chiavi di navigazione e non garantiscono la restituzione di ogni oggetto collegato o attributo peer.

| Percorso risposta | Come utilizzarlo |
| --- | --- |
| dati o dati[] | Risorsa/e primaria/e; mantenere sia il tipo che l&#39;ID. |
| `data.attributes` | Attributi e oggetti incorporati leggibili. |
| `data.relationships.<name>.data` | Collegamento tipo/ID correlato. Un identificatore di concatenamento non è l&#39;oggetto correlato completo. |
| incluso[] | Risorse correlate complete, se disponibili; corrispondenza per coppia (tipo, id). |
| `attributes.user` / windowingStats su un socialProfile | Attributi incorporati, non `relationships.user` o un wrapper utente incluso. Utilizza il profilo `data.id` per l&#39;ID utente. |
| `attributes.resource` / myPoll sul contenuto | Valori incorporati, non il collegamento ID a una risorsa inclusa separata. |
| `meta.errors[]` se presente | Una risposta HTTP corretta può contenere informazioni sul caricamento parziale. Il collegamento correlato può anche essere omesso quando non può essere risolto. |

In ogni passaggio, associare **il tipo e l&#39;ID collegati** a un oggetto in incluso. Non corrisponde alla sola posizione dell&#39;ID o della matrice. Non derivare un URI di follow-up tramite la pluralizzazione di un tipo di risorsa. Utilizzare gli endpoint dettagliati o di individuazione ID supportati descritti in questa guida.

La virgola normalmente richiede percorsi di relazione di pari livello, ad esempio createBy,skill su una bacheca letti. Punto segue una catena, ad esempio skill.levels. **La ricerca utente-bacheca è un&#39;eccezione:** utilizzare un percorso separato da punti per richiesta; non combinare le espansioni del modello con virgole.

| Esempio di inclusione | Significato |
| --- | --- |
| createdBy,abilità | Creatore della bacheca e competenze associate. |
| skill.levels | Abilità della bacheca, quindi livelli di abilità collegati. |
| parent.parent | Per un commento: il suo post, poi la bacheca del post. Per una risposta: il suo commento, poi il post del commento. |
| parent.parent.parent | Per una risposta: commento, post, bacheca. |
| model.manager | Per la ricerca bacheca-utente: l’utente collegato, quindi il manager di quell’utente, se consentito. |
| `data.relationships.parent` | Errato: le chiavi del contenitore risposte non includono segmenti di percorso. |
| `attributes.resource` | Sintassi di inclusione errata: la risorsa è un attributo incorporato da leggere, non un&#39;espressione del percorso di risposta da inviare. |

Quando aggiungete un’inclusione, mantenete i filtri originali, l’ordine e le dimensioni della pagina. Iniziare dalla prima pagina quando il contesto di inclusione cambia e mantenere lo stesso contesto durante le continuazioni. Il numero massimo di pagine normali rimane 10. Per la ricerca utente/bacheca, ogni percorso di inclusione include un massimo di sette segmenti separati da punti.

### Includi supporto per operazione e ruolo

| # | Funzionamento | Inclusione Allievo | Inclusione amministratore | Espansione/Alternativa | Legenda di Inspect |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /socialProfiles` | Non pubblicato/utilizzato | Non disponibile | Lettura di user e windowingStats direttamente dagli attributi dove restituito. | `data[].attributes.user` / windowssistats |
| 2 | `GET /socialProfiles/{id}` | Non pubblicato/utilizzato | Non disponibile | Lettura di user e windowingStats direttamente dagli attributi dove restituito. | `data.attributes.user` / windowssistats |
| 3 | `GET /socialProfiles/{id}/followed` | Non pubblicato/utilizzato | Non disponibile | Lettura di user e windowingStats direttamente dagli attributi dove restituito. | `data[].attributes.user` / windowssistats |
| 4 | `GET /socialProfiles/{id}/followers` | Non pubblicato/utilizzato | Non disponibile | Lettura di user e windowingStats direttamente dagli attributi dove restituito. | `data[].attributes.user` / windowssistats |
| 5 | `POST /socialProfiles/{id}/followers` | Non pubblicato/utilizzato | Non disponibile | Lettura di user e windowingStats direttamente dagli attributi dove restituito. | Nessun corpo della risorsa restituito. |
| 6 | `DELETE /socialProfiles/{id}/followers` | Non pubblicato/utilizzato | Non disponibile | Lettura di user e windowingStats direttamente dagli attributi dove restituito. | Nessun corpo della risorsa restituito. |
| 7 | `GET /boards` | Pubblicato | Non disponibile | createBy; abilità; quindi skill.levels | `data[].relationships.createdBy.data` / `relationships.skills.data[]` |
| 8 | `GET /boards/{id}` | Pubblicato | Non disponibile | createBy; abilità; quindi skill.levels | `data.relationships.createdBy.data` / `relationships.skills.data[]` |
| 9 | `POST /boards` | Non pubblicato/utilizzato | Non disponibile | Nessuna inclusione in questa scrittura; utilizzare il relativo GET di conferma, se applicabile. | Il concatenamento di risorse restituito non aggiunge una query di inclusione a questa scrittura. |
| 10 | `PATCH /boards/{id}` | Non pubblicato/utilizzato | Non disponibile | Nessuna inclusione in questa scrittura; utilizzare il relativo GET di conferma, se applicabile. | Il concatenamento di risorse restituito non aggiunge una query di inclusione a questa scrittura. |
| 11 | `DELETE /boards/{id}` | Non pubblicato/utilizzato | Non disponibile | Utilizzare l&#39;operazione di pulizia. Non viene fornita alcuna espansione di risorse correlate. | Nessuna risposta di inclusione promessa. |
| 12 | `POST /boards/{id}/favorite` | Non pubblicato/utilizzato | Non disponibile | Utilizzare l&#39;operazione di pulizia. Non viene fornita alcuna espansione di risorse correlate. | Nessuna risposta di inclusione promessa. |
| 13 | `DELETE /boards/{id}/favorite` | Non pubblicato/utilizzato | Non disponibile | Utilizzare l&#39;operazione di pulizia. Non viene fornita alcuna espansione di risorse correlate. | Nessuna risposta di inclusione promessa. |
| 14 | `GET /boards/{id}/moderators` | Pubblicato | Non disponibile | account; è consentito manager o manager.manager | `data[].relationships.account.data` / manager.data |
| 15 | `POST /boards/{id}/moderators` | Non pubblicato/utilizzato | Non disponibile | Nessuna inclusione in questa scrittura; utilizzare il relativo GET di conferma, se applicabile. | Nessun corpo della risorsa restituito. |
| 16 | `GET /boards/{id}/users` | Pubblicato | Non disponibile | account; è consentito manager o manager.manager | `data[].relationships.account.data` / manager.data |
| 17 | `POST /boards/{id}/users` | Non pubblicato/utilizzato | Non disponibile | Nessuna inclusione in questa scrittura; utilizzare il relativo GET di conferma, se applicabile. | Nessun corpo della risorsa restituito. |
| 18 | `POST /boards/{id}/reportAbuse` | Non pubblicato/utilizzato | Non disponibile | Utilizzare l&#39;operazione di pulizia. Non viene fornita alcuna espansione di risorse correlate. | Nessuna risposta di inclusione promessa. |
| 19 | `POST /boards/{id}/views` | Pubblicato ma ignorato | Non disponibile | Utilizza `GET /boards/{id}` separatamente per i dati della bacheca correlati. | Nessun corpo restituito. |
| 20 | `GET /social/board/{boardId}/user/search` | Pubblicato | Non disponibile | Un percorso per chiamata: model, quindi model.manager dove consentito | `data[].relationships.model.data` |
| 21 | `GET /boards/{id}/posts` | Pubblicato | Non disponibile | parent; createdBy; quindi parent.skills o parent.createdBy | `data[].relationships.parent.data` / createdBy.data |
| 22 | `POST /boards/{id}/posts` | Non pubblicato/utilizzato | Non disponibile | Nessuna inclusione in questa scrittura; utilizzare il relativo GET di conferma, se applicabile. | Il concatenamento di risorse restituito non aggiunge una query di inclusione a questa scrittura. |
| 23 | `GET /posts` | Pubblicato | Non disponibile | parent; createdBy; quindi parent.skills o parent.createdBy | `data[].relationships.parent.data` / createdBy.data |
| 24 | `GET /posts/{id}` | Pubblicato | Non disponibile | parent; createdBy; quindi parent.skills o parent.createdBy | `data.relationships.parent.data` / createdBy.data |
| 25 | `PATCH /posts/{id}` | Non pubblicato/utilizzato | Non disponibile | Nessuna inclusione in questa scrittura; utilizzare il relativo GET di conferma, se applicabile. | Il concatenamento di risorse restituito non aggiunge una query di inclusione a questa scrittura. |
| 26 | `DELETE /posts/{id}` | Non pubblicato/utilizzato | Non disponibile | Utilizzare l&#39;operazione di pulizia. Non viene fornita alcuna espansione di risorse correlate. | Nessuna risposta di inclusione promessa. |
| 27 | `POST /posts/{id}/pollvote` | Non pubblicato/utilizzato | Non disponibile | Utilizzare l&#39;operazione di pulizia. Non viene fornita alcuna espansione di risorse correlate. | Nessuna risposta di inclusione promessa. |
| 28 | `POST /posts/{id}/reportAbuse` | Non pubblicato/utilizzato | Non disponibile | Nessuna inclusione in questa scrittura; utilizzare il relativo GET di conferma, se applicabile. | Nessun corpo della risorsa restituito. |
| 29 | `POST /posts/{id}/vote` | Non pubblicato/utilizzato | Non disponibile | Utilizzare l&#39;operazione di pulizia. Non viene fornita alcuna espansione di risorse correlate. | Nessuna risposta di inclusione promessa. |
| 30 | `DELETE /posts/{id}/vote` | Non pubblicato/utilizzato | Non disponibile | Utilizzare l&#39;operazione di pulizia. Non viene fornita alcuna espansione di risorse correlate. | Nessuna risposta di inclusione promessa. |
| 31 | `GET /posts/{id}/comments` | Pubblicato | Non disponibile | parent; createdBy; quindi parent.parent | `data[].relationships.parent.data` / createdBy.data |
| 32 | `POST /posts/{id}/comments` | Non pubblicato/utilizzato | Non disponibile | Nessuna inclusione in questa scrittura; utilizzare il relativo GET di conferma, se applicabile. | Il concatenamento di risorse restituito non aggiunge una query di inclusione a questa scrittura. |
| 33 | `GET /comments/{id}` | Pubblicato | Non disponibile | parent; createdBy; quindi parent.parent | `data.relationships.parent.data` / createdBy.data |
| 34 | `PATCH /comments/{id}` | Non pubblicato/utilizzato | Non disponibile | Nessuna inclusione in questa scrittura; utilizzare il relativo GET di conferma, se applicabile. | Il concatenamento di risorse restituito non aggiunge una query di inclusione a questa scrittura. |
| 35 | `DELETE /comments/{id}` | Non pubblicato/utilizzato | Non disponibile | Utilizzare l&#39;operazione di pulizia. Non viene fornita alcuna espansione di risorse correlate. | Nessuna risposta di inclusione promessa. |
| 36 | `POST /comments/{id}/reportAbuse` | Non pubblicato/utilizzato | Non disponibile | Nessuna inclusione in questa scrittura; utilizzare il relativo GET di conferma, se applicabile. | Nessun corpo della risorsa restituito. |
| 37 | `POST /comments/{id}/vote` | Non pubblicato/utilizzato | Non disponibile | Utilizzare l&#39;operazione di pulizia. Non viene fornita alcuna espansione di risorse correlate. | Nessuna risposta di inclusione promessa. |
| 38 | `DELETE /comments/{id}/vote` | Non pubblicato/utilizzato | Non disponibile | Utilizzare l&#39;operazione di pulizia. Non viene fornita alcuna espansione di risorse correlate. | Nessuna risposta di inclusione promessa. |
| 39 | `GET /comments/{id}/replies` | Pubblicato | Non disponibile | parent; createdBy; quindi parent.parent.parent | `data[].relationships.parent.data` / createdBy.data |
| 40 | `POST /comments/{id}/replies` | Non pubblicato/utilizzato | Non disponibile | Nessuna inclusione in questa scrittura; utilizzare il relativo GET di conferma, se applicabile. | Il concatenamento di risorse restituito non aggiunge una query di inclusione a questa scrittura. |
| 41 | `GET /replies/{id}` | Pubblicato | Non disponibile | parent; createdBy; quindi parent.parent.parent | `data.relationships.parent.data` / createdBy.data |
| 42 | `PATCH /replies/{id}` | Non pubblicato/utilizzato | Non disponibile | Nessuna inclusione in questa scrittura; utilizzare il relativo GET di conferma, se applicabile. | Il concatenamento di risorse restituito non aggiunge una query di inclusione a questa scrittura. |
| 43 | `DELETE /replies/{id}` | Non pubblicato/utilizzato | Non disponibile | Utilizzare l&#39;operazione di pulizia. Non viene fornita alcuna espansione di risorse correlate. | Nessuna risposta di inclusione promessa. |
| 44 | `POST /replies/{id}/reportAbuse` | Non pubblicato/utilizzato | Non disponibile | Nessuna inclusione in questa scrittura; utilizzare il relativo GET di conferma, se applicabile. | Nessun corpo della risorsa restituito. |
| 45 | `POST /replies/{id}/vote` | Non pubblicato/utilizzato | Non disponibile | Utilizzare l&#39;operazione di pulizia. Non viene fornita alcuna espansione di risorse correlate. | Nessuna risposta di inclusione promessa. |
| 46 | `DELETE /replies/{id}/vote` | Non pubblicato/utilizzato | Non disponibile | Utilizzare l&#39;operazione di pulizia. Non viene fornita alcuna espansione di risorse correlate. | Nessuna risposta di inclusione promessa. |

### Bacheca: livelli di creatore, abilità e abilità

Utilizza `learner:read` e un ID bacheca restituito da `GET /boards`. Gli stessi campi vengono visualizzati sotto i dati [] per l&#39;elenco delle bacheche. Sostituire ogni ID di esempio con i valori dell&#39;account di test.

#### Inizia con una chiamata pulita alla bacheca

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101
```

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "visibility": "PUBLIC"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

Leggi `data.attributes.name` e il collegamento disponibile. `data.relationships.createdBy.data` è un identificatore utente; `data.relationships.skills.data[]` contiene identificatori di abilità. L&#39;esempio è solo di concatenamento e non garantisce che le risposte pulite non contengano mai oggetti inclusi.

#### Aggiungere l’autore

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101?include=createdBy
```

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "visibility": "PUBLIC"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "48213",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "avatarUrl": "https://example.com/avatars/48213.png"
      }
    }
  ]
}
```

Seguire createdBy.data con type=user/id=48213, trovare la coppia in inclusa e leggere `attributes.name` dell&#39;utente corrispondente. Non leggere un utente completo in `relationships.createdBy.data.attributes`.

#### Aggiungi le abilità accanto al creatore

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101?include=createdBy,skills
```

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "visibility": "PUBLIC"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "48213",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "avatarUrl": "https://example.com/avatars/48213.png"
      }
    },
    {
      "id": "5107",
      "type": "skill",
      "attributes": {
        "name": "API Integration",
        "state": "Active"
      },
      "relationships": {
        "levels": {
          "data": [
            {
              "id": "5107_1",
              "type": "skillLevel"
            }
          ]
        }
      }
    }
  ]
}
```

Segui ogni identificatore di skill.data[] con type=skill. Leggi lo stato/`attributes.name` dell’abilità corrispondente e il collegamento dei suoi livelli. Gli ID di definizione delle abilità provengono da `GET /skills`; gli ID di livello abilità derivano dal collegamento dei livelli restituito o da `GET /skills/{skillId}?include=levels`.

#### Continua da abilità a livelli

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101?include=createdBy,skills.levels
```

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "visibility": "PUBLIC"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "48213",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "avatarUrl": "https://example.com/avatars/48213.png"
      }
    },
    {
      "id": "5107",
      "type": "skill",
      "attributes": {
        "name": "API Integration",
        "state": "Active"
      },
      "relationships": {
        "levels": {
          "data": [
            {
              "id": "5107_1",
              "type": "skillLevel"
            }
          ]
        }
      }
    },
    {
      "id": "5107_1",
      "type": "skillLevel",
      "attributes": {
        "name": "Foundation",
        "level": "1",
        "maxCredits": 10
      },
      "relationships": {
        "skill": {
          "data": {
            "id": "5107",
            "type": "skill"
          }
        }
      }
    }
  ]
}
```

Per prima cosa trova corrispondenza nella bacheca -> abilità per tipo/id, quindi segui l’`relationships.levels.data[]` abilità per tipo=skillLevel/id=5107_1. Livello di lettura.`attributes.level` come stringa e maxCredits come numero. L’ID livello di esempio è un valore restituito a titolo illustrativo; non costruirlo dall’ID abilità.

### Post: abilità della bacheca principale e della bacheca

Utilizza un ID post di `GET /boards/{id}/posts` o `GET /posts`. Mantenere l&#39;ordinamento e il filtro di stato espliciti dell&#39;elenco quando si espande una risposta elenco.

#### Leggi un post senza includere

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101
```

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "postingType": "QUESTION"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  }
}
```

Leggi `data.type`=post e `data.relationships.parent.data`. L&#39;elemento padre ha type=board, non type=post. Questo collegamento fornisce l’ID della bacheca per le letture successive.

#### Risolvere la bacheca principale

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101?include=parent
```

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "postingType": "QUESTION"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  },
  "included": [
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "visibility": "PUBLIC"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    }
  ]
}
```

Corrispondenza parent.data type=board/id=72101 inclusa. Leggi `attributes.name` della bacheca e il collegamento creatore/abilità.

#### Estendi alle abilità della bacheca

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101?include=parent,parent.skills
```

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "postingType": "QUESTION"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  },
  "included": [
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "visibility": "PUBLIC"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    },
    {
      "id": "5107",
      "type": "skill",
      "attributes": {
        "name": "API Integration",
        "state": "Active"
      },
      "relationships": {
        "levels": {
          "data": [
            {
              "id": "5107_1",
              "type": "skillLevel"
            }
          ]
        }
      }
    }
  ]
}
```

Il secondo percorso continua da `relationships.skills.data[]` della bacheca, non dagli attributi del post. Match type=skill/id=5107 e lettura del nome. parent.skills.levels può continuare attraverso la stessa relazione di livello di abilità restituita, se disponibile.

### Commento: post, poi bacheca

#### Inizia con un commento pulito

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and permitted access."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  }
}
```

Il collegamento principale del commento è type=post/id=93101. Il collegamento createdBy identifica il proprietario del commento, non il proprietario del post della domanda.

#### Risoluzione del post

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101?include=parent
```

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and permitted access."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  },
  "included": [
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "postingType": "QUESTION"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    }
  ]
}
```

Trova tipo=post/id=93101 incluso. Leggi postingType e il collegamento creatore e principale del post. Queste chiavi sono utili per il flusso di lavoro di risposta alle domande autorizzato separatamente.

#### Continua alla bacheca

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101?include=parent,parent.parent
```

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and permitted access."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  },
  "included": [
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "postingType": "QUESTION"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    },
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "visibility": "PUBLIC"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    }
  ]
}
```

Segui il post incluso `relationships.parent.data` per digitare=board/id=72101. Fate corrispondere la coppia in incluso e leggetene il nome. Non trattare parent.parent come un secondo attributo parent sul commento principale.

### Risposta: commento, post e bacheca

#### Inizia con una risposta pulita

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101
```

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned IDs for the same account."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  }
}
```

Il collegamento padre della risposta è type=comment/id=112101. Non è un post o un identificatore di bacheca.

#### Risolvere il commento

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101?include=parent
```

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned IDs for the same account."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  },
  "included": [
    {
      "id": "112101",
      "type": "comment",
      "attributes": {
        "text": "Check the board audience and permitted access."
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "93101",
            "type": "post"
          }
        }
      }
    }
  ]
}
```

Fate corrispondere il commento principale nel campo Incluso. Leggete il suo testo e il suo post linkage. Non riutilizzare l’ID di risposta principale come ID commento.

#### Aggiungere il post principale

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101?include=parent,parent.parent
```

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned IDs for the same account."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  },
  "included": [
    {
      "id": "112101",
      "type": "comment",
      "attributes": {
        "text": "Check the board audience and permitted access."
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "93101",
            "type": "post"
          }
        }
      }
    },
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "postingType": "QUESTION"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    }
  ]
}
```

Segui il file parent.data del commento incluso fino a type=post/id=93101. Leggi il testo del post, postingType e board linkage.

#### Continua alla bacheca

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101?include=parent,parent.parent,parent.parent.parent
```

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned IDs for the same account."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  },
  "included": [
    {
      "id": "112101",
      "type": "comment",
      "attributes": {
        "text": "Check the board audience and permitted access."
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "93101",
            "type": "post"
          }
        }
      }
    },
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "postingType": "QUESTION"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    },
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "visibility": "PUBLIC"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    }
  ]
}
```

Risposta incrociata -> commento -> post -> bacheca, tipo e ID corrispondenti a ogni passaggio. Le risorse corrispondenti possono essere visualizzate in qualsiasi ordine in incluse. Il percorso è costituito da tre segmenti di relazione, non da tre nomi di contenitore JSON.

### Elenchi utenti e moderatori della bacheca

Entrambe le letture dell&#39;elenco restituiscono risorse utente, ma rappresentano ruoli di appartenenza diversi. Utilizza le relazioni consentite dell’utente per un include; non richiedere include=board. Lo stesso modello di espansione si applica ai /moderator.

#### Leggere un elenco utenti pulito

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72102/users?page[offset]=0&page[limit]=10
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      }
    }
  ]
}
```

Leggere ogni utente `data[].id` e gli attributi di visualizzazione richiesti. Un elenco vuoto non convalida di per sé l’esistenza della bacheca o non dimostra l’assenza di altri ruoli di partecipante.

#### Aggiunta di una relazione account consentita

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72102/users?page[offset]=0&page[limit]=10&include=account
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      },
      "relationships": {
        "account": {
          "data": {
            "id": "9011",
            "type": "account"
          }
        }
      }
    }
  ],
  "included": [
    {
      "id": "9011",
      "type": "account",
      "attributes": {
        "name": "Example Learning Account"
      }
    }
  ]
}
```

Quando la relazione conto è disponibile, tipo di corrispondenza=account/id=9011 in incluso. Ottenere gli ID account dal collegamento restituito all&#39;account utente o da `GET /user?include=account`, non da un oggetto utente incorporato con profilo social. Un’espansione consentita del manager segue lo stesso modello di user-linkage; una catena privata di peer manager potrebbe essere assente.

### Ricerca tra bacheca e utente e modello polimorfico

La risorsa searchResult condivisa ha una relazione di modello polimorfica. Leggere l&#39;effettivo `relationships.model.data.type`/id prima di scegliere come spostarsi nell&#39;oggetto incluso. Questa operazione utente della bacheca espande gli utenti; cambiare l’inclusione non è un modo per cercare un corso, un catalogo o un’altra famiglia di modelli.

#### Inizia con una ricerca pulita utente-bacheca

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "modelType": "user"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ]
}
```

Il tipo principale è searchResult, mentre il concatenamento del modello ha type=user. Eseguire la corrispondenza utilizzando il concatenamento del modello, non assumendo che ogni ID primario appartenga a un tipo arbitrario di utente/risorsa.

#### Richiedi l&#39;utente collegato

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10&include=model
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "modelType": "user"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ],
  "included": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      }
    }
  ]
}
```

Match model.data type=user/id=48214 e lettura di `attributes.name` dell&#39;utente incluso. Un attributo e-mail dei risultati della ricerca di primo livello per gli Allievi non viene popolato da questa operazione.

#### Estendi con un percorso di gestione, se consentito

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10&include=model.manager
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "modelType": "user"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ],
  "included": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      },
      "relationships": {
        "manager": {
          "data": {
            "id": "48216",
            "type": "user"
          }
        }
      }
    },
    {
      "id": "48216",
      "type": "user",
      "attributes": {
        "name": "Taylor Morgan",
        "avatarUrl": "https://example.com/avatars/48216.png"
      }
    }
  ]
}
```

Se viene restituito il collegamento consentito, corrispondere prima all&#39;utente modello, quindi l&#39;utente `relationships.manager.data` di tale utente a type=user/id=48216. L’ID manager deriva dal collegamento restituito o da una lettura utente autorizzata separatamente. Si tratta di un esempio di forma condizionale; quando il concatenamento è assente, non viene creato alcun gestore. Utilizzare un percorso, model.manager, anziché include=model,model.manager.

### Leggere il contenuto incorporato senza inventare una relazione

```json
{
  "data": {
    "id": "93102",
    "type": "post",
    "attributes": {
      "postingType": "POLL",
      "text": "Which check should be completed first?",
      "otherData": "[{\"id\":1,\"text\":\"Check board visibility\",\"resourceId\":null},{\"id\":2,\"text\":\"Check caller access\",\"resourceId\":null}]",
      "myPoll": {
        "optionId": 2,
        "dateCreated": "2026-10-21T11:00:00.000Z"
      },
      "resource": {
        "contentType": "FILE",
        "data": "https://example.com/social/test-file.pdf",
        "sourceUrl": "https://example.com/social/test-file.pdf",
        "state": "SUCCESS",
        "duration": 0
      }
    }
  }
}
```

In questa forma abbreviata, myPoll e resource sono attributi incorporati. Leggere myPoll.optionId come selezione restituita e leggere resource.data come valore/URL della risorsa. Nessuno dei due oggetti fornisce un ID da utilizzare come filtro risorse separato in questi cinque gruppi. Gli ID opzione provengono dalle opzioni rappresentate dalla stringa otherData del post; utilizza uno di questi ID opzione effettivi in pollvote. Gli URL di esempio sono valori fittizi e non risorse caricate pronte all’uso.

### Gestisci dati mancanti e parzialmente correlati

1. Consente di distinguere una chiave di relazione mancante, un collegamento null/vuoto esplicito, un identificatore senza l&#39;oggetto completo e un oggetto incluso disponibile. Non inventare attributi mancanti.
2. Se è presente il collegamento, eseguire la corrispondenza per tipo e ID; se non è disponibile alcuna corrispondenza, mantenere la relazione non risolta anziché dichiarare che l&#39;oggetto collegato non esiste.
3. Quando viene restituito Inspect `meta.errors`, ricorda che anche il collegamento non risolto può essere omesso. Una risposta 200 non prova che ogni espansione richiesta sia stata completata.
4. Utilizzare l&#39;endpoint dei dettagli autorizzati corretto per risolvere separatamente i dati necessari. Mantieni lo stesso account o area geografica e non inviare un token al portatore a un&#39;origine restituita non approvata.
5. Amministratore o partecipante alla bacheca: controlla l’oggetto e il pubblico sottostanti nell’interfaccia utente per verificare la presenza di problemi di accesso/dati originali. L’integrazione corregge un percorso non valido; un Autore non può ignorare la visibilità dei peer o l’ambito del token.

<a id="social-profile"></a>

## API dei profili social

Leggi le statistiche sociali e segui le persone. Un ID profilo social è uguale all’ID utente, ma il risultato profilo social dipende dalle statistiche social disponibili.

<a id="endpoint-1"></a>

### Endpoint 1

**GET /socialProfiles**

Leggi i profili social ordinati per punti social o conteggio post, con una finestra temporale post-conteggio opzionale.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Utilizza un token Allievo per l’account desiderato. Considera questa classificazione come una visualizzazione delle attività social a livello di account, non come una replica della classifica con ambito dell’interfaccia utente o come una directory senza restrizioni.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| page[offset] | Richiesta | No | Intero; valore predefinito 0 | Numero di record da ignorare. Utilizzare un valore non negativo. |
| page[limit] | Richiesta | No | Intero; predefinito 10 | Normale massimo 10, con o senza inclusione. Usa dimensioni pagina positive. |
| ordinamento | Richiesta | No | String; default -socialPoints | Valori consentiti: socialPoints, -socialPoints, postCount, -postCount. |
| filter.window | Richiesta | No | String; default allTime | Valori consentiti: allTime, 7, 14, 30. Si applica al conteggio dei post in vetrina, non ai socialPoints a vita. |

**Richiesta**

```http
GET https://learningmanager.adobe.com/primeapi/v2/socialProfiles?page[offset]=0&page[limit]=10&sort=-socialPoints&filter.window=7
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

200 OK Risposta abbreviata; gli attributi visibili dipendono dal record restituito.

```json
{
  "data": [
    {
      "id": "48213",
      "type": "socialProfile",
      "attributes": {
        "commentCount": 7,
        "followerCount": 3,
        "postCount": 9,
        "socialPoints": 120,
        "user": {
          "name": "Jordan Lee",
          "avatarUrl": "https://example.com/avatars/48213.png"
        },
        "windowedStats": {
          "postCount": 3
        }
      }
    }
  ]
}
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Offset; offset predefinito 0 e limite 10; massimo normale 10. |
| Ordinamento | Utilizzare i quattro valori di ordinamento consentiti. Un segno meno iniziale seleziona l’ordine decrescente corrispondente. |
| Gli Allievi includono | Non pubblicato o utilizzato. I dettagli utente e le statistiche in finestre sono attributi incorporati, non un&#39;espansione di inclusione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Limite di pagine superato | Il numero massimo di pagine normale è 10. | [Passaggi ordinati](#error-page) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Correggere i valori di pagina negativi e i valori di query non validi. | [Passaggi ordinati](#error-format) |
| 400 | Tipo di campo non corretto | Utilizzare un valore sort e filter.window supportato. | [Passaggi ordinati](#error-query-values) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

Lettura di `data[].id` e `data[].attributes`. Il nome utente si trova in `attributes.user.name`. Leggi `attributes.windowedStats.postCount` per la finestra richiesta e `attributes.socialPoints` per i punti social restituiti.

**Note sull&#39;utilizzo**

- Non leggere `attributes.user.id`: l&#39;oggetto utente incorporato omette il relativo ID. Il profilo `data.id` è l&#39;ID utente.
- La finestra modifica le statistiche post-conteggio, non il totale dei punti sociali della durata. Se l’ordinamento o la finestra cambia, iniziate una nuova sequenza di pagine.

<a id="endpoint-2"></a>

### Endpoint 2

**GET /socialProfiles/{id}**

Leggi le statistiche social e i dettagli dell&#39;utente incorporato per un utente.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Ottieni l&#39;ID utente da `GET /user`, `GET /users` o dall&#39;elenco dei profili. Il record utente di un account da solo non garantisce un record di statistiche social.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID utente da `GET /user`, `GET /users` o `GET /socialProfiles`. |

**Richiesta**

```http
GET https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48213
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

200 OK con una risorsa socialProfile. Forma di successo abbreviata:

```json
{
  "data": {
    "id": "48213",
    "type": "socialProfile",
    "attributes": {
      "commentCount": 7,
      "followerCount": 3,
      "postCount": 9,
      "socialPoints": 120,
      "user": {
        "name": "Jordan Lee",
        "avatarUrl": "https://example.com/avatars/48213.png"
      },
      "windowedStats": {
        "postCount": 9
      }
    }
  }
}
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato. I dettagli utente e le statistiche in finestre sono attributi incorporati, non un&#39;espansione di inclusione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Oggetto inesistente | Il risultato richiesto per il profilo social non è disponibile. | [Passaggi ordinati](#error-object) |
| 400 | Errore generico. Controlla i dati immessi. | Correggere un ID utente numerico non valido. | [Passaggi ordinati](#error-format) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

Leggi `data.id` come ID utente. Leggi statistiche in `data.attributes` e dettagli utente in `data.attributes.user`. Nessun collegamento `data.relationships.user` necessario per leggere l&#39;utente incorporato.

**Note sull&#39;utilizzo**

- Nessun parametro filter.window pubblicato in questa posizione. Utilizzare l&#39;endpoint di elenco per una finestra di post-conteggio selezionata.
- Questa non è un’API per modificare il nome, l’e-mail o la biografia di un utente dell’account.

<a id="endpoint-3"></a>

### Endpoint 3

**GET /socialProfiles/{id}/follow**

Elenca le persone seguite dall’Allievo autenticato.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Chiama `GET /user` con lo stesso token Allievo e utilizza `data.id` nel percorso. Questa operazione è di tipo self-only.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID utente corrente richiesto da `GET /user` con lo stesso token. |
| page[offset] | Richiesta | No | Intero; valore predefinito 0 | Numero di record da ignorare. Utilizzare un valore non negativo. |
| page[limit] | Richiesta | No | Intero; predefinito 10 | Normale massimo 10, con o senza inclusione. Usa dimensioni pagina positive. |
| ordinamento | Richiesta | No | String; dateCreated predefinita | Valori consentiti: dateCreated, -dateCreated. Ordina la data di creazione della relazione seguente. |

**Richiesta**

```http
GET https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48213/followed?page[offset]=0&page[limit]=10&sort=dateCreated
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

200 OK con un elenco socialProfile. Un array di dati vuoto può indicare che l’Allievo non segue persone corrispondenti.

```json
{
  "data": [
    {
      "id": "48214",
      "type": "socialProfile",
      "attributes": {
        "commentCount": 7,
        "followerCount": 5,
        "postCount": 18,
        "socialPoints": 150,
        "user": {
          "name": "Casey Chen",
          "avatarUrl": "https://example.com/avatars/48214.png"
        },
        "windowedStats": {
          "postCount": 18
        }
      }
    }
  ]
}
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Offset; default 0/10; normale massimo 10. |
| Ordinamento | dateCreated o -dateCreated; dateCreated predefinita. |
| Gli Allievi includono | Non pubblicato o utilizzato. I dettagli utente e le statistiche in finestre sono attributi incorporati, non un&#39;espansione di inclusione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Limite di pagine superato | Il numero massimo di pagine normale è 10. | [Passaggi ordinati](#error-page) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Correggere i valori di pagina negativi e i valori di query non validi. | [Passaggi ordinati](#error-format) |
| 400 | Mancata corrispondenza utente | L&#39;utente nella variabile di percorso non corrisponde all&#39;utente corrente | [Passaggi ordinati](#error-self) |
| 400 | Tipo di campo non corretto | Utilizza un valore di ordinamento supportato. | [Passaggi ordinati](#error-query-values) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

Ogni `data[].id` è un utente seguito dal chiamante. Utilizza quell’ID per il suo profilo social o per leggere un utente autorizzato separatamente.

**Note sull&#39;utilizzo**

- La descrizione del riferimento API può indicare la direzione opposta. Questo percorso restituisce le persone seguite dal chiamante.
- Non sostituire l’ID di un’altra persona, anche se è visibile nell’interfaccia utente.

<a id="endpoint-4"></a>

### Endpoint 4

**GET /socialProfiles/{id}/followers**

Elenca le persone che seguono l&#39;utente identificato nel percorso.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Utilizza l&#39;ID utente di destinazione restituito da `GET /users`, `GET /user` o `GET /socialProfiles` nello stesso account.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID utente da `GET /user`, `GET /users` o `GET /socialProfiles`. |
| page[offset] | Richiesta | No | Intero; valore predefinito 0 | Numero di record da ignorare. Utilizzare un valore non negativo. |
| page[limit] | Richiesta | No | Intero; predefinito 10 | Normale massimo 10, con o senza inclusione. Usa dimensioni pagina positive. |
| ordinamento | Richiesta | No | String; dateCreated predefinita | Valori consentiti: dateCreated, -dateCreated. Ordina la data di creazione della relazione seguente. |

**Richiesta**

```http
GET https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48214/followers?page[offset]=0&page[limit]=10&sort=dateCreated
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

200 OK con un elenco socialProfile. Forma abbreviata:

```json
{
  "data": [
    {
      "id": "48213",
      "type": "socialProfile",
      "attributes": {
        "commentCount": 7,
        "followerCount": 3,
        "postCount": 9,
        "socialPoints": 120,
        "user": {
          "name": "Jordan Lee",
          "avatarUrl": "https://example.com/avatars/48213.png"
        },
        "windowedStats": {
          "postCount": 3
        }
      }
    }
  ]
}
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Offset; default 0/10; normale massimo 10. |
| Ordinamento | dateCreated o -dateCreated; dateCreated predefinita. |
| Gli Allievi includono | Non pubblicato o utilizzato. I dettagli utente e le statistiche in finestre sono attributi incorporati, non un&#39;espansione di inclusione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Limite di pagine superato | Il numero massimo di pagine normale è 10. | [Passaggi ordinati](#error-page) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Correggere i valori di pagina negativi e i valori di query non validi. | [Passaggi ordinati](#error-format) |
| 400 | Tipo di campo non corretto | Utilizza un valore di ordinamento supportato. | [Passaggi ordinati](#error-query-values) |
| 400 | Errore generico. Controlla i dati immessi. | Correggere un ID utente numerico non valido. | [Passaggi ordinati](#error-format) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

Ogni `data[].id` identifica un follower dell&#39;utente del percorso. Un elenco vuoto non stabilisce che l&#39;utente dell&#39;account non esiste.

**Note sull&#39;utilizzo**

- La descrizione del riferimento API può indicare la direzione opposta. Questo percorso restituisce i follower della destinazione, non l&#39;elenco seguente della destinazione.

<a id="endpoint-5"></a>

### Punto finale 5

**POST /socialProfiles/{id}/followers**

Segui un utente attivo nell’account corrente come Allievo autenticato.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Scegliere un utente di test diverso. Ottieni l&#39;ID di destinazione da `GET /users` o `GET /users/{id}` e controlla l&#39;account previsto e l&#39;utente attivo. Un GET di conferma richiede anche `learner:read`.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID utente di destinazione da seguire, da `GET /users` o `GET /users/{id}`. |

**Richiesta**

```http
POST https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48214/followers
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

201 Creato senza corpo della risposta. Non è previsto un profilo restituito o un ID record successivo.

```http
HTTP/1.1 201 Created
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato. I dettagli utente e le statistiche in finestre sono attributi incorporati, non un&#39;espansione di inclusione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Oggetto inesistente | La destinazione non è un utente attivo disponibile in questo account. | [Passaggi ordinati](#error-object) |
| 400 | Errore generico. Controlla i dati immessi. | Correggere un ID utente di destinazione non valido. | [Passaggi ordinati](#error-format) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

Con `learner:read`, chiama `GET /socialProfiles/48213/followed` utilizzando l&#39;ID chiamante di `GET /user`. Trovare la destinazione seguita dal relativo profilo `data.id`, seguendo le pagine offset in base alle esigenze.

**Note sull&#39;utilizzo**

- La risposta corretta è 201, non la dichiarazione generica 200 del riferimento API.
- Non aggiungere un corpo della richiesta non documentato o presupporre che ripetere un follow sia un tentativo ideale. Leggere prima l&#39;elenco seguente dopo un risultato incerto.

<a id="endpoint-6"></a>

### Punto finale 6

**DELETE /socialProfiles/{id}/followers**

Non seguire più l’utente di destinazione come Allievo autenticato.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Utilizzare l’ID utente di destinazione, non l’ID chiamante o un ID di record successivo costruito. Leggere prima l&#39;elenco seguente del chiamante quando si esegue la riconciliazione di una richiesta precedente incerta.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID utente di destinazione da non seguire, da `GET /users` o dall&#39;elenco `GET /socialProfiles/{id}/followed` del chiamante. |

**Richiesta**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48214/followers
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

204 Nessun contenuto. Nessun corpo della risposta JSON.

```http
HTTP/1.1 204 No Content
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato. I dettagli utente e le statistiche in finestre sono attributi incorporati, non un&#39;espansione di inclusione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Oggetto inesistente | L&#39;utente di destinazione non è disponibile nell&#39;account corrente. | [Passaggi ordinati](#error-object) |
| 400 | Errore generico. Controlla i dati immessi. | Correggere l&#39;ID utente di destinazione o la richiesta non valida. | [Passaggi ordinati](#error-format) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

Con `learner:read`, chiamare `GET /socialProfiles/{id}/followed` del chiamante e verificare che la destinazione non si trovi più nella sequenza seguente restituita.

**Note sull&#39;utilizzo**

- La risposta corretta è 204, non la generica 200 mostrata nel riferimento API.
- Non utilizzare `DELETE /socialProfiles/{id}`; questa non è un&#39;operazione in questa famiglia.

<a id="board"></a>

## API delle bacheche

Scopri le bacheche e utilizza i dettagli delle bacheche supportate, i preferiti, l&#39;iscrizione degli utenti, i moderatori, le visualizzazioni e la ricerca utente-bacheca. Gli elenchi utenti e moderatori rappresentano ruoli di appartenenza diversi, non un elenco completo di partecipanti.

<a id="endpoint-7"></a>

### Punto finale 7

**GET/bacheche**

Elenca le bacheche visibili nel contesto dell&#39;account corrente e del chiamante, utilizzando i filtri e l&#39;ordinamento supportati.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 10 richieste al minuto |

**Prima Di Chiamare**

Utilizza il contesto Allievo previsto. Prima di applicare tali filtri, ottieni gli ID creatore da `GET /user` o `GET /users` e gli ID definizione abilità da `GET /skills`.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| includere | Richiesta | No | Stringa | Percorsi correlati, ad esempio createBy e skill. |
| page[offset] | Richiesta | No | Intero; valore predefinito 0 | Numero di record da ignorare. Utilizzare un valore non negativo. |
| page[limit] | Richiesta | No | Intero; predefinito 10 | Normale massimo 10, con o senza inclusione. Usa dimensioni pagina positive. |
| ordinamento | Richiesta | No | Stringa; nome predefinito | Consentito: name, -name, dateCreated, dateUpdated, pertinenza, -pertinenza, -dateCreated, -dateUpdated, activityDate, -activityDate. |
| filter.boardType | Richiesta | No | Stringa | Consentito: MyBoards, FavoriteBoards. Ometti l’elenco delle bacheche visibili normali. |
| id | Richiesta | No | ID separati da virgole; massimo 10 | ID bacheca restituiti da `GET /boards`. I vincoli di account e visibilità sono ancora applicabili. |
| filter.createdBy | Richiesta | No | Stringa ID utente | ID creatore da `GET /user` o `GET /users`. |
| filter.state | Richiesta | No | Stringa | Consentito: ATTIVO, ELIMINATO. Imposta ACTIVE deliberatamente per la visualizzazione della bacheca attiva. |
| filter.board.skills | Richiesta | No | ID abilità separate da virgole | ID di definizione abilità attivi da `GET /skills`. Convalidali prima di applicare i filtri. |

**Richiesta**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards?page[offset]=0&page[limit]=10&sort=name&filter.state=ACTIVE
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

200 OK con elenco bacheche. Forma abbreviata:

```json
{
  "data": [
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "description": "Share practical API integration questions.",
        "richTextdescription": "Share practical API integration questions.",
        "visibility": "PUBLIC",
        "state": "ACTIVE",
        "postingAllowed": true,
        "isFavorite": false,
        "postCount": 4,
        "viewsCount": 12,
        "userCount": 3
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    }
  ]
}
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Offset; default 0/10; capsula normale 10. I batch di ID pubblicati contengono al massimo 10 ID e possono ignorare il paging ordinario. |
| Ordinamento | Utilizza i valori di ordinamento elencati; nome predefinito. Selezionare activityDate o -activityDate per l&#39;ordine delle attività. |
| Gli Allievi includono | Pubblicato. Inizia con createdBy o skills; combina percorsi di pari livello su queste letture ed estende skill.levels in cui vengono restituiti i relativi livelli di abilità. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Limite di pagine superato | Il numero massimo di pagine normale è 10. | [Passaggi ordinati](#error-page) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Correggere i valori di pagina negativi e i valori di query non validi. | [Passaggi ordinati](#error-format) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Più di 10 voci query ID. | [Passaggi ordinati](#error-ids) |
| 400 | Tipo di campo non corretto | Valore di filtro o ordinamento non supportato. | [Passaggi ordinati](#error-query-values) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Percorso di inclusione non valido. | [Passaggi ordinati](#error-include) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

Leggi `data[].id` per le operazioni successive della bacheca. Verificare la visibilità, lo stato, postingAllowed e le relazioni restituite prima di presentare le azioni.

**Note sull&#39;utilizzo**

- MyBoards include bacheche create o alle quali l’Allievo ha partecipato e l’iscrizione privata pertinente; FavoriteBoards è la vista delle scelte rapide da tastiera/preferite. Né è un&#39;esportazione di account senza restrizioni.
- Le bacheche personali e le bacheche preferite selezionano le bacheche attive. Se si combina una delle due categorie con filter.state=DELETED si ottiene un risultato vuoto.
- Se tutti gli ID del filtro competenze della bacheca sono inesistenti, il filtro può diventare inefficace e restituire bacheche non filtrate. Verifica gli ID abilità prima di utilizzarli come filtro per gruppi di destinatari o contenuti.

<a id="endpoint-8"></a>

### Punto finale 8

**GET /boards/{id}**

Leggi la bacheca selezionata e il relativo creatore e collegamento di abilità.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Utilizza un ID restituito dalla bacheca, non un ID post o un ID scelta rapida da tastiera preferito. Utilizza il contesto Allievo previsto per visualizzare questa bacheca.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID bacheca da `GET /boards` o risposta di creazione bacheca `data.id`. |
| includere | Richiesta | No | Stringa | Inizia con createdBy o skills, quindi utilizza una relazione nidificata supportata. |

**Richiesta**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

200 OK con una risorsa della bacheca. Forma abbreviata:

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "description": "Share practical API integration questions.",
      "richTextdescription": "Share practical API integration questions.",
      "visibility": "PUBLIC",
      "state": "ACTIVE",
      "postingAllowed": true,
      "isFavorite": false,
      "postCount": 4,
      "viewsCount": 12,
      "userCount": 3
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Pubblicato. Inizia con createdBy o skills; combina percorsi di pari livello su queste letture ed estende skill.levels in cui vengono restituiti i relativi livelli di abilità. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 401 | Accesso non autorizzato | La bacheca non è disponibile per questo chiamante o la ricerca di bacheche visibili non corrisponde. | [Passaggi ordinati](#error-board-missing) |
| 400 | Oggetto inesistente | Impossibile restituire un risultato della bacheca richiesto o un oggetto correlato. | [Passaggi ordinati](#error-object) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Percorso di inclusione non valido. | [Passaggi ordinati](#error-include) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

Leggi `data.id` come ID della bacheca. Usa `relationships.createdBy.data` per il concatenamento creatore e `relationships.skills.data[]` per il concatenamento definizione abilità. Gli oggetti correlati completi, se richiesti e disponibili, sono inclusi.

**Note sull&#39;utilizzo**

- Non trattare postingAllowed come una concessione OAuth o come un&#39;autorizzazione per modificare il contenuto di qualcun altro.
- L’accesso alla bacheca privata non viene creato dai preferiti della bacheca.

<a id="endpoint-9"></a>

### Punto finale 9

**POST /boards**

Crea una bacheca con un nome, visibilità del pubblico e associazione di abilità.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read`, `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Amministratore: abilita Apprendimento sociale, conferma l’autorizzazione alla creazione di una bacheca per il chiamante e conferma le abilità attive. Sviluppatore: sostituisci l’ID abilità 5107 con un ID definizione abilità numerico attivo di `GET /skills`. Utilizzare un account di prova e non fornire un ID di creazione.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| corpo | Corpo | Sì | Oggetto dati JSON | type=board; nome richiesto, visibilità e collegamento di abilità non vuote. |

**Richiesta**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards
```

**Corpo della richiesta**

Sostituire i valori di esempio con i valori dei conti di test. Incolla questo JSON come corpo della richiesta separato:

```json
{
  "data": {
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "description": "Share practical API integration questions.",
      "visibility": "PUBLIC",
      "state": "ACTIVE"
    },
    "relationships": {
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

| Corpo del campo | Requisito |
| --- | --- |
| `data.type` | bacheca. |
| `data.id` | Ometti la creazione. |
| `data.attributes.name` | Obbligatorio; non vuoto dopo il rifilo. |
| `data.attributes.visibility` | Obbligatorio: PUBLIC, PRIVATE o RESTRICTED. |
| `data.relationships.skills.data[]` | Collegamento di abilità non vuoto richiesto; ID da `GET /skills`, con tipo=abilità. |
| `data.attributes.description` / richTextdescription | Descrizione facoltativa. Il valore richTextdescription non vuoto ha la precedenza; mantiene il carattere minuscolo d nel nome pubblicato. |
| `data.attributes.state` | L&#39;esempio invia deliberatamente ACTIVE. Non inviare i messaggi ELIMINATI o RITIRATI. |
| campi createBy/owner | Il chiamante viene utilizzato per la creazione. Non utilizzare questi campi per creare una bacheca come un altro utente. |

**Risposta**

200 OK con la scheda creata. Forma di successo abbreviata:

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "description": "Share practical API integration questions.",
      "richTextdescription": "Share practical API integration questions.",
      "visibility": "PUBLIC",
      "state": "ACTIVE",
      "postingAllowed": true,
      "isFavorite": false,
      "postCount": 4,
      "viewsCount": 12,
      "userCount": 3
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato per questa operazione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Campo mancante / valore campo non corretto / richiesta non valida. Verifica URL, parametri e intestazioni | Correggere nome, visibilità, ID corpo e campi digitati. | [Passaggi ordinati](#error-board-body) |
| 400 | Tipo di campo non corretto | Utilizzare i tipi di campo e di relazione pubblicati. | [Passaggi ordinati](#error-body) |
| 400 | Richiesta non valida. Verifica url, parametri e intestazioni / Oggetto non esistente | ID di creazione o ID di abilità mancanti, non validi o non disponibili. | [Passaggi ordinati](#error-board-create) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |
| 400 | È stato fornito un formato non valido per attributi/corpo. Controlla il payload di input. | JSON non valido o corpo della richiesta illeggibile. | [Passaggi ordinati](#error-json-format) |

**Conferma il risultato**

La lettura ha restituito `data.id`, quindi `GET /boards/{id}`. Controllare nome, visibilità, stato e `relationships.skills`. Se il POST non è riuscito o si è verificato un timeout, controlla le bacheche create dal chiamante prima di riprovare.

**Note sull&#39;utilizzo**

- Sono necessari nome, visibilità e un’associazione di abilità valida; la formulazione del solo nome del riferimento è incompleta.
- Una richiesta non soddisfatta può lasciare una bacheca senza l’associazione di abilità prevista. Verifica i risultati esistenti e utilizza un PATCH consentito se appropriato invece di ripetere ciecamente il POST.
- Non utilizzare gli ID di esempio composti del livello di abilità in questo collegamento di definizione di abilità.

<a id="endpoint-10"></a>

### Endpoint 10

**PATCH /boards/{id}**

Aggiorna i dettagli supportati e, se fornito, sostituisci l’elenco delle associazioni di abilità della bacheca.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read`, `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Leggere prima la bacheca corrente. Utilizza il relativo `data.id` sia nel percorso che nel corpo. Conserva un nome non vuoto e la visibilità prevista. Recupera ogni ID abilità sostitutivo da `GET /skills`.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID bacheca da `GET /boards` o risposta di creazione bacheca `data.id`. |
| corpo | Corpo | Sì | Oggetto dati JSON | type=board; corrispondente a `data.id`; per questo PATCH sono necessari nome e visibilità. |

**Richiesta**

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/boards/72101
```

**Corpo della richiesta**

Sostituire i valori di esempio con i valori dei conti di test. Incolla questo JSON come corpo della richiesta separato:

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice Updated",
      "visibility": "PUBLIC",
      "description": "Discuss API integration examples and questions."
    },
    "relationships": {
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          },
          {
            "id": "5108",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

| Corpo del campo | Requisito |
| --- | --- |
| `data.id` | Obbligatorio e deve corrispondere all’ID della bacheca nel percorso. |
| `data.type` | bacheca. |
| `data.attributes.name` | Nome non vuoto obbligatorio. Questo PATCH non è una modifica senza nome. |
| `data.attributes.visibility` | Elemento PUBLIC, PRIVATE o RESTRICTED obbligatorio. |
| `data.relationships.skills.data[]` | Elenco sostitutivo non vuoto facoltativo di ID di definizione di abilità validi. Ometti la relazione per lasciare invariate le associazioni di abilità. |
| descrizione/richTextdescription | Facoltativo; richTextdescription non vuoto ha la precedenza. |
| state | Non scrivere né ELIMINATO né RITIRATO. Usa DELETE per l’eliminazione. |

**Risposta**

200 OK con la scheda risultante. Forma abbreviata:

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice Updated",
      "description": "Discuss API integration examples and questions.",
      "richTextdescription": "Discuss API integration examples and questions.",
      "visibility": "PUBLIC",
      "state": "ACTIVE",
      "postingAllowed": true,
      "isFavorite": false,
      "postCount": 4,
      "viewsCount": 12,
      "userCount": 3
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          },
          {
            "id": "5108",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato per questa operazione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Campo mancante / valore campo non corretto / richiesta non valida. Verifica URL, parametri e intestazioni | Correggere nome, visibilità, ID corpo e campi digitati. | [Passaggi ordinati](#error-board-body) |
| 400 | Tipo di campo non corretto | Utilizzare i tipi di campo e di relazione pubblicati. | [Passaggi ordinati](#error-body) |
| 400 | Oggetto inesistente | Un ID abilità numerico è assente, inattivo o non disponibile. | [Passaggi ordinati](#error-object) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | La bacheca non è attiva per questa modifica. | [Passaggi ordinati](#error-board-missing) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |
| 400 | È stato fornito un formato non valido per attributi/corpo. Controlla il payload di input. | JSON non valido o corpo della richiesta illeggibile. | [Passaggi ordinati](#error-json-format) |

**Conferma il risultato**

`GET /boards/72101` e confronta gli attributi previsti e il collegamento delle abilità per tipo e id. Leggete tutte le modifiche richieste; una risposta 200 da sola non dimostra che tutti i campi forniti sono stati modificati.

**Note sull&#39;utilizzo**

- L’aggiunta di un collegamento di abilità valido sostituisce il set di associazioni anziché limitarsi ad aggiungere una sola abilità. Una matrice di dati di abilità vuota viene rifiutata. L&#39;omissione mantiene il set corrente.
- Gli ID delle abilità non numerici possono ignorare gli aggiornamenti delle associazioni in modalità invisibile. Convalida tutti gli ID abilità e verifica le associazioni restituite.
- I contatori, le date, isFavorite e postingAllowed leggibili non sono modifiche apportate tramite questo PATCH.

<a id="endpoint-11"></a>

### Punto finale 11

**DELETE /boards/{id}**

Elimina la bacheca selezionata tramite l’operazione di eliminazione supportata.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Leggere e confermare la scheda di destinazione e l&#39;azione distruttiva prevista in un account di prova. Conserva l’ID e il nome della bacheca restituiti prima dell’eliminazione.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID bacheca da `GET /boards` o risposta di creazione bacheca `data.id`. |

**Richiesta**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/boards/72101
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

204 Nessun contenuto, senza corpo JSON della bacheca.

```http
HTTP/1.1 204 No Content
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato per questa operazione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Oggetto inesistente | L’ID della bacheca non è presente nell’account corrente. | [Passaggi ordinati](#error-object) |
| 400 | Impossibile eliminare. Controllare gli input. | Impossibile trovare la bacheca: `<boardId>`, inclusa una bacheca già eliminata. | [Passaggi ordinati](#error-delete) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

Utilizza un dettaglio della bacheca autorizzato separatamente o una lettura dell’elenco delle bacheche per riconciliarne lo stato. Se viene restituita una bacheca eliminata dove visibile, controlla `attributes.state`. Non utilizzare un 400 o 401 non correlato come prova della corretta eliminazione.

**Note sull&#39;utilizzo**

- Non aspettarti il modello di risposta della scheda mostrato nella risposta generica 200 del riferimento API.
- La rimozione di un preferito è un’azione diversa e non elimina una bacheca.

<a id="endpoint-12"></a>

### Punto finale 12

**POST /boards/{id}/favorite**

Aggiungi la bacheca selezionata alle scelte rapide preferite del chiamante.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Ottieni un ID bacheca attiva da `GET /boards` e utilizzalo nel percorso. Per una conferma è necessario `learner:read` GET.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID bacheca da `GET /boards` o risposta di creazione bacheca `data.id`. |

**Richiesta**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/favorite
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

201 Creato senza corpo della risposta.

```http
HTTP/1.1 201 Created
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato per questa operazione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Impossibile trovare la bacheca: `<boardId>`. Scegliere una bacheca attiva. | [Passaggi ordinati](#error-board-missing) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

Leggi `GET /boards?filter.boardType=FavoriteBoards` o `GET /boards/{id}` con `learner:read` e controlla la visualizzazione preferita o `attributes.isFavorite`.

**Note sull&#39;utilizzo**

- In questo modo viene creato un account preferito/scelta rapida da tastiera, non un accesso da bacheca privata o un ente post-abbonamento.
- Questa azione non restituisce alcun ID scelta rapida da tastiera e non ne richiede alcuno per il percorso di rimozione.

<a id="endpoint-13"></a>

### Punto finale 13

**DELETE /boards/{id}/favorite**

Rimuovi la bacheca selezionata dalle scelte rapide preferite del chiamante.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Utilizza l&#39;ID della BACHECA restituito da `GET /boards` o la relativa visualizzazione Bacheche preferite. Non costruire o passare un ID di scelta rapida da tastiera.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID bacheca da `GET /boards` o `GET /boards?filter.boardType=FavoriteBoards`; non ID scelta rapida da tastiera. |

**Richiesta**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/boards/72101/favorite
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

201 Creato senza corpo della risposta. Questa operazione utilizza effettivamente 201 per la rimozione corretta.

```http
HTTP/1.1 201 Created
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato per questa operazione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Impossibile trovare la bacheca: `<boardId>`. L&#39;azione controlla una bacheca attiva. | [Passaggi ordinati](#error-board-missing) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

Leggi la visualizzazione o i dettagli della bacheca preferita con `learner:read` e controlla lo stato preferito risultante.

**Note sull&#39;utilizzo**

- La descrizione del parametro nel riferimento API menziona un ID scelta rapida da tastiera; questo percorso utilizza l’ID della bacheca.
- Non normalizzare questo successo a 204 o prevedere una risorsa restituita.

<a id="endpoint-14"></a>

### Punto finale 14

**GET/bacheche/{id}/moderatori**

Elenca gli utenti registrati come moderatori per la bacheca selezionata.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Utilizza un ID bacheca di `GET /boards`. Controlla la bacheca separatamente quando un risultato del moderatore vuoto richiede interpretazione.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID bacheca da `GET /boards` o risposta di creazione bacheca `data.id`. |
| includere | Richiesta | No | Stringa | Relazioni utente come account o manager autorizzato. |
| page[offset] | Richiesta | No | Intero; valore predefinito 0 | Numero di record da ignorare. Utilizzare un valore non negativo. |
| page[limit] | Richiesta | No | Intero; predefinito 10 | Normale massimo 10, con o senza inclusione. Usa dimensioni pagina positive. |

**Richiesta**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101/moderators?page[offset]=0&page[limit]=10
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

200 OK con un elenco di utenti, non con le risorse della bacheca. Forma abbreviata:

```json
{
  "data": [
    {
      "id": "48215",
      "type": "user",
      "attributes": {
        "name": "Morgan Rivera",
        "avatarUrl": "https://example.com/avatars/48215.png"
      }
    }
  ]
}
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Offset; default 0/10; capsula normale 10. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Pubblicato in questo elenco di utenti. Usa account o manager e relazioni utente nidificate consentite. Non è include=board. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Limite di pagine superato | Il numero massimo di pagine normale è 10. | [Passaggi ordinati](#error-page) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Correggere i valori di pagina negativi e i valori di query non validi. | [Passaggi ordinati](#error-format) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

Leggere ogni utente `data.id`. Questo elenco è l’elenco dei moderatori; utilizza l’elenco separato degli utenti per l’iscrizione UTENTE e il collegamento createdBy per l’autore.

**Note sull&#39;utilizzo**

- È possibile che per un ID bacheca senza righe corrispondenti, inclusa una bacheca inesistente, venga visualizzato un elenco di 200 elementi vuoto. Non convalida l’esistenza della bacheca.
- Nessun parametro di ordinamento pubblicato in questa operazione dell&#39;elenco.
- Un valore `include` non valido non restituisce un errore in questa operazione. La chiamata restituisce 200 con una matrice `data` vuota, la stessa risposta di un elenco senza utenti corrispondenti. Se una richiesta che utilizza `include` restituisce un elenco vuoto, ripeterlo senza `include` prima di concludere che l&#39;elenco è vuoto.

<a id="endpoint-15"></a>

### Punto finale 15

**POST /boards/{id}/moderators**

Invia singoli identificatori di utenti per un&#39;aggiunta moderatore alla bacheca selezionata.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Utilizzare una bacheca che il chiamante può gestire. Ottieni l&#39;ID della bacheca da `GET /boards` e gli ID moderatore proposti da `GET /users`. Conferma le persone e la bacheca previste in Apprendimento sociale prima della scrittura di un account di prova.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID bacheca da `GET /boards` o risposta di creazione bacheca `data.id`. |
| corpo | Corpo | Sì | Array di dati JSON | In ogni identificatore vengono utilizzati type=user e una stringa user ID. |

**Richiesta**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/moderators
```

**Corpo della richiesta**

Sostituire i valori di esempio con i valori dei conti di test. Incolla questo JSON come corpo della richiesta separato:

```json
{
  "data": [
    {
      "type": "user",
      "id": "48215"
    }
  ]
}
```

| Corpo del campo | Requisito |
| --- | --- |
| dati | Matrice di singoli identificatori utente, non di un oggetto della bacheca. |
| `data[].type` | utente. |
| `data[].id` | ID utente stringa obbligatorio da `GET /users` o `GET /users/{id}`. |

**Risposta**

204 Nessun contenuto senza corpo della risposta.

```http
HTTP/1.1 204 No Content
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato per questa operazione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Oggetto dati mancante / Tipo di campo non corretto / Tipo o ID mancante. Controlla i dati immessi. | Corpo dell&#39;array di identificatori errato. | [Passaggi ordinati](#error-members) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |
| 400 | È stato fornito un formato non valido per attributi/corpo. Controlla il payload di input. | JSON non valido o corpo della richiesta illeggibile. | [Passaggi ordinati](#error-json-format) |

**Conferma il risultato**

Con `learner:read`, `GET /boards/72101/moderators` e trova gli ID utente inviati nell&#39;elenco dei moderatori, seguendo le pagine offset in base alle esigenze.

**Note sull&#39;utilizzo**

- Il riferimento API visualizza uno schema del corpo a forma di scheda e una risposta generica 200. Questa operazione utilizza una matrice di identificatore utente e restituisce 204.
- Un array di dati vuoto è un no-op e non dimostra che la scheda è stata convalidata. Utilizza l&#39;elenco dei moderatori effettivi per la conferma.

<a id="endpoint-16"></a>

### Punto finale 16

**GET /boards/{id}/users**

Elenca gli utenti registrati nel ruolo di iscrizione UTENTE della bacheca.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Utilizza l’ID della bacheca di `GET /boards`. Per un flusso di lavoro con bacheca privata, leggi e conferma separatamente la bacheca desiderata.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID bacheca da `GET /boards` o risposta di creazione bacheca `data.id`. |
| includere | Richiesta | No | Stringa | Relazioni utente come account o manager autorizzato. |
| page[offset] | Richiesta | No | Intero; valore predefinito 0 | Numero di record da ignorare. Utilizzare un valore non negativo. |
| page[limit] | Richiesta | No | Intero; predefinito 10 | Normale massimo 10, con o senza inclusione. Usa dimensioni pagina positive. |

**Richiesta**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72102/users?page[offset]=0&page[limit]=10
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

200 OK con un elenco utenti. Forma abbreviata:

```json
{
  "data": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      }
    }
  ]
}
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Offset; default 0/10; capsula normale 10. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Pubblicato in questo elenco di utenti. Usa account o manager e relazioni utente nidificate consentite. Non è include=board. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Limite di pagine superato | Il numero massimo di pagine normale è 10. | [Passaggi ordinati](#error-page) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Correggere i valori di pagina negativi e i valori di query non validi. | [Passaggi ordinati](#error-format) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

Leggi `data[].id` come ID utente. Controllare `GET /boards/{id}/moderators` separatamente quando si conferma qualcuno che potrebbe già essere un moderatore. I due elenchi non sono elenchi di partecipanti intercambiabili. L’assenza dal solo elenco UTENTE non stabilisce che la persona non ha alcun ruolo nella bacheca. Utilizza le pagine pertinenti di entrambi gli elenchi e conferma separatamente la bacheca.

**Note sull&#39;utilizzo**

- Questa operazione non pubblica l&#39;ordinamento.
- Un valore `include` non valido non restituisce un errore in questa operazione. La chiamata restituisce 200 con una matrice `data` vuota, la stessa risposta di un elenco senza utenti corrispondenti. Se una richiesta che utilizza `include` restituisce un elenco vuoto, ripeterlo senza `include` prima di concludere che l&#39;elenco è vuoto.
- Un risultato 200 vuoto non dimostra che la bacheca esiste, è accessibile o non ha altri ruoli di partecipante.

<a id="endpoint-17"></a>

### Punto finale 17

**POST /boards/{id}/users**

Invia singoli utenti per l’iscrizione a una bacheca privata.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Leggi una bacheca PRIVATA che il chiamante può gestire. Sostituire 72102 con il relativo ID e 48214 con un ID utente dell&#39;account previsto da `GET /users`. Utilizzare un account di prova e confermare i destinatari di destinazione. Prima di aggiungere un utente, controlla gli elenchi USER e MODERATOR esistenti per quella bacheca e registra qualsiasi ruolo esistente; la richiesta non è un&#39;operazione di conversione del ruolo garantita.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID bacheca da `GET /boards` o risposta di creazione bacheca `data.id`. |
| corpo | Corpo | Sì | Array di dati JSON | Identificatori di singoli utenti, ciascuno con type=user e un ID stringa. |

**Richiesta**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72102/users
```

**Corpo della richiesta**

Sostituire i valori di esempio con i valori dei conti di test. Incolla questo JSON come corpo della richiesta separato:

```json
{
  "data": [
    {
      "type": "user",
      "id": "48214"
    }
  ]
}
```

| Corpo del campo | Requisito |
| --- | --- |
| dati | Matrice di identificatori utente. |
| `data[].type` | utente, non userGroup o board. |
| `data[].id` | ID utente richiesto da `GET /users` o `GET /users/{id}`. |

**Risposta**

204 Nessun contenuto senza corpo della risposta.

```http
HTTP/1.1 204 No Content
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato per questa operazione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Oggetto dati mancante / Tipo di campo non corretto / Tipo o ID mancante. Controlla i dati immessi. | Corpo identificatore errato. | [Passaggi ordinati](#error-members) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | La visibilità pubblica o limitata della bacheca impedisce questo percorso di aggiunta utente. | [Passaggi ordinati](#error-member-visibility) |
| 400 | Oggetto inesistente | Impossibile trovare la bacheca selezionata per questa operazione. | [Passaggi ordinati](#error-board-missing) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |
| 400 | È stato fornito un formato non valido per attributi/corpo. Controlla il payload di input. | JSON non valido o corpo della richiesta illeggibile. | [Passaggi ordinati](#error-json-format) |

**Conferma il risultato**

1. Con `learner:read`, leggi `GET /boards/72102/users` e confronta gli ID utente inviati con `data[].id` nelle pagine pertinenti. Questo elenco contiene righe di appartenenza UTENTE.
2. Se manca un ID o la persona potrebbe già essere un moderatore, leggere anche `GET /boards/72102/moderators` e corrispondere allo stesso ID utente. Un moderatore esistente può essere visualizzato solo in questo elenco anche dopo che la richiesta user-path ha restituito HTTP 204.
3. Registrare se la persona viene confermata come membro USER o come moderatore. HTTP 204 non è la prova che è stata creata una nuova riga USER o che un moderatore esistente è stato convertito in un membro normale.
4. Conferma la bacheca privata selezionata e le persone designate con il proprietario o il moderatore della bacheca autorizzato nell’interfaccia utente. Non abbassare di livello un moderatore o modificare la visibilità della bacheca solo per fare in modo che un ID appaia nell&#39;elenco UTENTI.

**Note sull&#39;utilizzo**

- Il corpo è una matrice di identificatori utente, nonostante lo schema di riferimento a forma di bacheca.
- Questo non è il flusso di lavoro dell’interfaccia utente per la condivisione di gruppi di utenti della scheda privata e non accetta identificatori di userGroup.
- Un array di dati vuoto è un 204 no-op prima della convalida della scheda; non utilizzarlo come test di accesso o di esistenza.

<a id="endpoint-18"></a>

### Punto finale 18

**POST /boards/{id}/reportAbuse**

Segnala la bacheca selezionata per il flusso di lavoro di moderazione supportato.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Utilizza un ID bacheca attivo di `GET /boards` e verifica che si tratti della bacheca che l’Allievo intende segnalare. Non inviare post, commenti o ID risposta.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID bacheca da `GET /boards` o risposta di creazione bacheca `data.id`. |

**Richiesta**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/reportAbuse
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

201 Creato senza corpo della risposta.

```http
HTTP/1.1 201 Created
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato per questa operazione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Impossibile trovare la bacheca: `<boardId>`. La bacheca deve essere attiva per questa azione. | [Passaggi ordinati](#error-board-missing) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

Controllare il risultato 201 per l’azione prevista della scheda. Questa operazione non restituisce un ID report o fornisce un endpoint di lettura dello stato del report in questi cinque gruppi.

**Note sull&#39;utilizzo**

- Nessun corpo del motivo JSON pubblicato per la segnalazione della bacheca. I report di post/commento/risposta dei contenuti utilizzano diverse operazioni JSON.
- Non aggiungere un corpo del report non documentato o promettere il completamento della moderazione solo da questa risposta.

<a id="endpoint-19"></a>

### Punto finale 19

**POST /boards/{id}/views**

Registra un&#39;azione di visualizzazione per la bacheca selezionata.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Utilizza l’ID della bacheca restituito e il contesto dell’Allievo consentito per visualizzarlo. Un dettaglio letto per la conferma richiede `learner:read`.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID bacheca da `GET /boards` o risposta di creazione bacheca `data.id`. |
| includere | Richiesta | No | Stringa | Pubblicato ma ignorato da questa operazione di risposta senza corpo. Omettetela. |

**Richiesta**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/views
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

200 OK senza corpo della risposta.

```http
HTTP/1.1 200 OK
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Il riferimento pubblicato include, ma questa operazione lo ignora e non restituisce alcun corpo di risorsa correlato. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 401 | Accesso non autorizzato | La bacheca non è visibile al chiamante per questa azione. | [Passaggi ordinati](#error-board-missing) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

Lettura di `GET /boards/72101` con `learner:read` e ispezione di `attributes.viewsCount` dove restituito. Anche altre attività possono modificare i contatori; il contatore non è un identificatore di transazione di scrittura.

**Note sull&#39;utilizzo**

- Un 200 senza corpo è un successo, non un fallimento di analisi JSON.
- Non utilizzare chiamate ripetute come strategia di ripetizione di tentativi di scrittura incerta o presupporre che una bacheca restituita verrà espansa con l&#39;inclusione.

<a id="endpoint-20"></a>

### Endpoint 20

**GET /social/board/{boardId}/user/search**

Cerca i risultati utente nel contesto di una bacheca, inclusa la corrispondenza del frammento nome/e-mail.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Utilizza un ID bacheca di `GET /boards` e un termine di ricerca per gli utenti dell&#39;account previsto. Per un&#39;espansione supportata, richiedere un percorso di modello alla volta.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| boardId | Tracciato | Sì | Stringa | ID bacheca da `GET /boards` o risposta di creazione bacheca. |
| query | Richiesta | Sì | Stringa | Termine di ricerca. Questa tabella di parametri non specifica alcuna lunghezza di caratteri minima. |
| includere | Richiesta | No | Stringa | Un percorso, ad esempio model o model.manager; non più di sette segmenti separati da punti. |
| page[limit] | Richiesta | No | Intero; predefinito 10 | Normale massimo 10, con o senza inclusione. |
| pagina[cursore] | Richiesta | No | Stringa | Utilizzare la continuazione restituita in links.next, senza modifiche all&#39;interno della stessa sequenza di richieste. |
| filter.snippetTypes | Richiesta | No | Stringa; nome predefinito,e-mail | Campi utilizzati per gli snippet di ricerca. Utilizza l’impostazione predefinita pubblicata, a meno che il flusso di lavoro dell’account non necessiti di un’altra richiesta supportata. |

**Richiesta**

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

200 OK con le risorse searchResult. Forma abbreviata:

```json
{
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "snippets": [
          {
            "snippet": "<span>Casey</span> Chen",
            "snippetType": "name"
          }
        ]
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ]
}
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Cursore; limite predefinito/limite 10. Seguire links.next e non creare un cursore da un ID utente. |
| Ordinamento | Nessun parametro di ordinamento pubblicato in questa operazione. |
| Gli Allievi includono | Pubblicato. Utilizzare un percorso, ad esempio model, e quindi una richiesta separata per model.manager, se consentito. Le espansioni combinate con virgole non vengono gestite come query generale a percorsi multipli. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Limite di pagine superato | Il limite di pagine non deve essere superiore a 10. | [Passaggi ordinati](#error-page) |
| 400 | Percorso modello inesistente/Percorso modello troppo lungo | Un tracciato di inclusione non corretto o più di sette segmenti di tracciato. | [Passaggi ordinati](#error-include) |
| 400 | Parametro mancante | Manca la query richiesta. | [Passaggi ordinati](#error-format) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

Lettura di `data[].relationships.model.data.type` e ID. Per questa ricerca utente-bacheca, risolvi il collegamento utente anziché trattare searchResult ID come un formato ID utente universale. Con include=model, match type=user e l’id collegato in included.

**Note sull&#39;utilizzo**

- Il modello di searchResult condiviso ha una relazione di modello polimorfico; l&#39;espansione di questa operazione è destinata agli utenti, non a un corso arbitrario o a un catalogo proveniente da un&#39;altra famiglia di ricerca.
- Gli snippet possono contenere markup di evidenziazione. Eseguite il rendering solo del contenuto di visualizzazione sicuro desiderato.
- Questa lettura non crea una menzione utente né garantisce una notifica.

<a id="post"></a>

## API di pubblicazione

Crea e leggi i contenuti della bacheca, aggiorna i post attivi di proprietà, invia le selezioni dei sondaggi e utilizza le azioni di voto e reporting separate. Un ID post non è il suo ID bacheca e i suoi contatori leggibili non sono campi di avanzamento scrivibili.

<a id="endpoint-21"></a>

### Endpoint 21

**GET /bacheche/{id}/post**

Elenca i post nella bacheca selezionata, con stato e data di ordinamento espliciti, se necessario.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Ottieni l&#39;ID della bacheca da `GET /boards` o `GET /boards/{id}`. Utilizza il contesto Allievo consentito per leggere quella bacheca.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID bacheca padre da `GET /boards`; non ID post. |
| includere | Richiesta | No | Stringa | Percorsi di post correlati, ad esempio parent e createdBy. |
| page[offset] | Richiesta | No | Intero; valore predefinito 0 | Numero di record da ignorare. Utilizzare un valore non negativo. |
| page[limit] | Richiesta | No | Intero; predefinito 10 | Normale massimo 10, con o senza inclusione. Usa dimensioni pagina positive. |
| ordinamento | Richiesta | No | Stringa | Consentito: dateCreated, dateUpdated, -dateCreated, -dateUpdated. Invia un valore esplicito; consulta la nota dell’ordine predefinito. |
| id | Richiesta | No | ID di post separati da virgole; massimo 10 | Pubblica gli ID dall&#39;elenco dei post di questa bacheca o una risposta di dettaglio dei post; il vincolo padre rimane. |
| filter.state | Richiesta | No | Stringa | Valori di filtro consentiti: ACTIVE, DELETED. Impostare ACTIVE in modo esplicito per la visualizzazione dei post attivi. |

**Richiesta**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101/posts?page[offset]=0&page[limit]=10&sort=-dateCreated&filter.state=ACTIVE
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

200 OK con le risorse di post. Forma abbreviata:

```json
{
  "data": [
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "richText": "Which checks help before posting to a private board?",
        "postingType": "QUESTION",
        "state": "ACTIVE",
        "dateCreated": "2026-10-20T10:00:00.000Z",
        "dateUpdated": "2026-10-21T10:00:00.000Z",
        "commentCount": 2,
        "upVote": 3,
        "downVote": 0,
        "viewsCount": 9,
        "isAnswered": false,
        "isPinned": "false"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    }
  ]
}
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Offset; default 0/10, capsula normale 10. Massimo 10 voci query id. |
| Ordinamento | Invia esplicitamente uno dei quattro ordinamenti di date supportati. dateUpdated si riferisce alle informazioni sull&#39;ultima attività/aggiornamento. |
| Gli Allievi includono | Pubblicato. Iniziare con parent o createdBy; estendere parent.createdBy o parent.skills per il contesto della bacheca. userMentions viene restituito come collegamento utente e può avere utenti inclusi associati. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Limite di pagine superato | Il numero massimo di pagine normale è 10. | [Passaggi ordinati](#error-page) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Correggere i valori di pagina negativi e i valori di query non validi. | [Passaggi ordinati](#error-format) |
| 401 | Accesso non autorizzato | La scheda padre non è disponibile per il chiamante. | [Passaggi ordinati](#error-post-access) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Più di 10 voci ID query. | [Passaggi ordinati](#error-ids) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Percorso di inclusione non valido. | [Passaggi ordinati](#error-include) |
| 400 | Tipo di campo non corretto | Valore di query di ordinamento o stato non supportato. | [Passaggi ordinati](#error-query-values) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

Leggi `data[].id` come ID post. Utilizza `relationships.parent.data` di ciascun post per mantenere il contesto della bacheca; non ricostruire l’ID della bacheca dall’ID del post.

**Note sull&#39;utilizzo**

- Quando l&#39;ordinamento viene omesso, la selezione della pagina utilizza l&#39;ordinamento dell&#39;attività dell&#39;ultimo aggiornamento, mentre la pagina restituita è disposta in base alla data di creazione. Utilizzare un ordinamento esplicito come -dateCreated per evitare di fare affidamento su tale impostazione predefinita mista.
- Utilizzare filter.state=ACTIVE per il feed attivo previsto. L&#39;assenza di filtri per lo stato non è una promessa di una raccolta di solo elementi attivi.
- Un post di un&#39;altra bacheca non diventa leggibile qui solo perché appare in un batch di ID.

<a id="endpoint-22"></a>

### Endpoint 22

**POST /boards/{id}/post**

Crea un post in una bacheca come contenuto ordinario, domanda o sondaggio.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read`, `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Leggere una bacheca che il chiamante può utilizzare e sostituire con 72101 il proprio ID restituito. Verifica l’abilitazione all’apprendimento sociale, la visibilità delle bacheche, l’autorizzazione alla pubblicazione e il flusso di lavoro di cura previsto nell’account di prova.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID bacheca padre da `GET /boards` o `GET /boards/{id}`. |
| corpo | Corpo | Sì | Oggetto dati JSON | type=post; testo previsto o richText e postingType/state supportato. |

**Richiesta**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/posts
```

**Corpo della richiesta**

Sostituire i valori di esempio con i valori dei conti di test. Incolla questo JSON come corpo della richiesta separato:

```json
{
  "data": {
    "type": "post",
    "attributes": {
      "postingType": "QUESTION",
      "state": "ACTIVE",
      "text": "Which checks help before posting to a private board?"
    }
  }
}
```

| Corpo del campo | Requisito |
| --- | --- |
| `data.type` | postare. |
| `data.id` | Ometti la creazione. |
| `data.attributes.text` / richText | Inviare il contenuto desiderato. Il testo RTF non vuoto ha la precedenza sul testo. |
| `data.attributes.postingType` | PREDEFINITO, DOMANDA o SONDAGGIO. L&#39;esempio sceglie deliberatamente DOMANDA. |
| `data.attributes.state` | Utilizzare ACTIVE se fornito. DRAFT (BOZZA), RETIRED (RITIRATO) ed DELETED (ELIMINATO) non sono valori accettati per la scrittura in questo contesto. |
| `data.attributes.otherData` | Richiesto per POLL; una stringa JSON contenente opzioni, non una matrice di attributi. |
| parent / createdBy | L’URI seleziona la bacheca e il chiamante fornisce il contesto di creazione. Non utilizzare questi campi per pubblicare un post come altro Allievo o su un altro elemento principale. |
| userMentions, counters, dates, myPoll, pollStats, myVoteStatus, isCurated | Non utilizzate campi leggibili come modifiche. Il collegamento userMentions non viene inoltrato da questa scrittura. |

**Risposta**

200 OK con il post risultante. Forma abbreviata:

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "richText": "Which checks help before posting to a private board?",
      "postingType": "QUESTION",
      "state": "ACTIVE",
      "dateCreated": "2026-10-20T10:00:00.000Z",
      "dateUpdated": "2026-10-21T10:00:00.000Z",
      "commentCount": 2,
      "upVote": 3,
      "downVote": 0,
      "viewsCount": 9,
      "isAnswered": false,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  }
}
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato per questa operazione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 401 | Accesso non autorizzato | Il chiamante non può utilizzare la bacheca selezionata. | [Passaggi ordinati](#error-post-access) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | È stato fornito un ID di creazione. | [Passaggi ordinati](#error-content-id) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Stato o postingType fornito non valido. | [Passaggi ordinati](#error-post-state) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | SONDAGGIO senza altriDati. | [Passaggi ordinati](#error-poll-body) |
| 400 | Tipo di campo non corretto | Campo corpo o tipo di relazione non corretto. | [Passaggi ordinati](#error-body) |
| 403 | BAD_WORD_FOUND | Parola inaccettabile specificata nella richiesta. | [Passaggi ordinati](#error-profanity) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |
| 400 | È stato fornito un formato non valido per attributi/corpo. Controlla il payload di input. | JSON non valido o corpo della richiesta illeggibile. | [Passaggi ordinati](#error-json-format) |

**Conferma il risultato**

La lettura ha restituito `data.id`, quindi `GET /posts/{id}`. Vengono restituiti testo, postingType, state, parent linkage e qualsiasi risorsa collegata. Una richiesta di ACTIVE non sostituisce le impostazioni account e contenuto della bacheca.

**Note sull&#39;utilizzo**

- La creazione restituisce 200 con un post, non un 201 vuoto.
- Per il testo normale, utilizzare postingType=DEFAULT con la stessa forma di richiesta. Per una domanda, utilizzare DOMANDA. Per un sondaggio, utilizza l’esempio separato riportato di seguito.
- Non promettere che l&#39;impostazione del concatenamento userMentions crei tag o notifiche; tale concatenamento non viene inviato come parte di questo corpo di scrittura.

#### Crea un sondaggio con la stessa operazione

Utilizza le stesse concessioni `learner:read` e `learner:write` e un ID bacheca restituito. Questo organismo alternativo sostituisce il precedente organismo di domanda. Gli ID opzione mostrati sono identificatori nelle nuove opzioni di sondaggio; dopo la creazione, leggi il post restituito e usa i suoi ID opzione effettivi per sondaggio.

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/posts
```

```json
{
  "data": {
    "type": "post",
    "attributes": {
      "postingType": "POLL",
      "state": "ACTIVE",
      "text": "Which check should be completed first?",
      "otherData": "[{\"id\":1,\"text\":\"Check board visibility\",\"resourceId\":null},{\"id\":2,\"text\":\"Check caller access\",\"resourceId\":null},{\"id\":3,\"text\":\"Check the returned parent ID\",\"resourceId\":null}]"
    }
  }
}
```

L&#39;esempio lascia il valore resourceId null e non collega una risorsa a un&#39;opzione. Non fornire myPoll per creare un voto. Leggere `GET /posts/{returnedPostId}` e confermare postingType e otherData restituiti prima di votare.

<a id="endpoint-23"></a>

### Endpoint 23

**GET/post**

Leggi un feed dei post utilizzando la categoria della bacheca, lo stato della bacheca e i filtri di post selezionati.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Utilizza il contesto dell’account o dell’Allievo previsto. Per un feed tra le bacheche visibili, scegli esplicitamente filter.board.category=allBoards. Ottieni un ID creatore escluso da `GET /users` o `GET /user`.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| includere | Richiesta | No | Stringa | Percorsi di post correlati, ad esempio parent e createdBy. |
| page[offset] | Richiesta | No | Intero; valore predefinito 0 | Numero di record da ignorare. Utilizzare un valore non negativo. |
| page[limit] | Richiesta | No | Intero; predefinito 10 | Normale massimo 10, con o senza inclusione. Usa dimensioni pagina positive. |
| ordinamento | Richiesta | No | String; default -dateCreated | Consentito: dateCreated, dateUpdated, -dateCreated, -dateUpdated, pertinenza, -pertinenza. |
| filter.state | Richiesta | No | Stringa | Valori di filtro consentiti: ACTIVE, DELETED. Impostare ACTIVE in modo esplicito per la visualizzazione dei post attivi. |
| filter.board.state | Richiesta | No | String; impostazione predefinita ACTIVE | Consentito: ATTIVO, ELIMINATO. |
| filter.board.category | Richiesta | No | Stringa | Consentito: tutte le bacheche, myBoards. Omission seleziona il ramo MyBoards. |
| excludePostBy | Richiesta | No | Stringa ID utente | ID creatore da `GET /users` o `GET /user` i cui post devono essere esclusi. |

**Richiesta**

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts?page[offset]=0&page[limit]=10&sort=-dateCreated&filter.board.state=ACTIVE&filter.board.category=allBoards&filter.state=ACTIVE
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

200 OK con un elenco di post. Forma abbreviata:

```json
{
  "data": [
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "richText": "Which checks help before posting to a private board?",
        "postingType": "QUESTION",
        "state": "ACTIVE",
        "dateCreated": "2026-10-20T10:00:00.000Z",
        "dateUpdated": "2026-10-21T10:00:00.000Z",
        "commentCount": 2,
        "upVote": 3,
        "downVote": 0,
        "viewsCount": 9,
        "isAnswered": false,
        "isPinned": "false"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    }
  ]
}
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Offset; default 0/10; capsula normale 10. Query ID non pubblicata in questa operazione feed. |
| Ordinamento | Ordini di data supportati più pertinenza e pertinenza; data di creazione predefinita decrescente. |
| Gli Allievi includono | Pubblicato. Iniziare con parent o createdBy; estendere parent.createdBy o parent.skills per il contesto della bacheca. userMentions viene restituito come collegamento utente e può avere utenti inclusi associati. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Limite di pagine superato | Il numero massimo di pagine normale è 10. | [Passaggi ordinati](#error-page) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Correggere i valori di pagina negativi e i valori di query non validi. | [Passaggi ordinati](#error-format) |
| 400 | Tipo di campo non corretto | Valore di filtro o ordinamento non supportato. | [Passaggi ordinati](#error-query-values) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Percorso di inclusione non valido. | [Passaggi ordinati](#error-include) |
| 400 | Errore generico. Controlla i dati immessi. | ID creatore escluso non valido. | [Passaggi ordinati](#error-format) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

Leggere `data[].id` e ogni collegamento della scheda padre. Utilizza gli ID post restituiti per dettagli, commenti, voti e rapporti nello stesso contesto dell’account.

**Note sull&#39;utilizzo**

- L&#39;omissione di filter.board.category non richiede il feed allBoards. Utilizzare la categoria in modo esplicito.
- allBoards rispetta ancora il contesto del chiamante o dell&#39;account del feed; non è un&#39;esportazione anonima.
- dateUpdated può riflettere l&#39;attività del post, non solo una modifica del testo.

<a id="endpoint-24"></a>

### Endpoint 24

**GET /post/{id}**

Leggi un post selezionato, i suoi attributi di contenuto e le relative informazioni sull&#39;autore o sul principale.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Ottieni l&#39;ID del post da `GET /boards/{id}/posts`, `GET /posts` o la relativa risposta di creazione. Mantenere il collegamento della scheda padre effettiva per le azioni successive.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID post da `GET /boards/{id}/posts`, `GET /posts` o risposta post-creazione `data.id`. |
| includere | Richiesta | No | Stringa | Iniziate con parent o createdBy, quindi aggiungete i percorsi nidificati supportati. |

**Richiesta**

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

200 OK con una risorsa di post. Forma abbreviata:

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "richText": "Which checks help before posting to a private board?",
      "postingType": "QUESTION",
      "state": "ACTIVE",
      "dateCreated": "2026-10-20T10:00:00.000Z",
      "dateUpdated": "2026-10-21T10:00:00.000Z",
      "commentCount": 2,
      "upVote": 3,
      "downVote": 0,
      "viewsCount": 9,
      "isAnswered": false,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  }
}
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Pubblicato. Iniziare con parent o createdBy; estendere parent.createdBy o parent.skills per il contesto della bacheca. userMentions viene restituito come collegamento utente e può avere utenti inclusi associati. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Post non trovato per la risorsa specificata. | [Passaggi ordinati](#error-post-access) |
| 400 | Oggetto inesistente | La bacheca principale del post non è disponibile. | [Passaggi ordinati](#error-post-access) |
| 401 | Accesso non autorizzato | La scheda non è accessibile al chiamante. | [Passaggi ordinati](#error-post-access) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Percorso di inclusione non valido. | [Passaggi ordinati](#error-include) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

Lettura di `attributes.text`/richText, postingType, state e del concatenamento padre. Per un sondaggio, leggi la stringa JSON in `attributes.otherData` per ottenere gli ID opzione effettivi prima di utilizzare pollvote.

**Note sull&#39;utilizzo**

- Se accessibile, questo percorso di dettaglio può leggere i post attivi, bozza o ritirati. Non è il percorso dell&#39;elenco dei post eliminati.
- La risorsa e myPoll sono incorporati negli attributi. Non sono collegati a `relationships.resource` o `relationships.myPoll`.
- Gli utenti citati possono essere visualizzati in inclusi senza una query di inclusione esplicita. Corrispondenza per tipo e ID.

<a id="endpoint-25"></a>

### Endpoint 25

**PATCH /post/{id}**

Aggiorna un post attivo di proprietà dell’Allievo autenticato.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read`, `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

GET il post corrente e conferma che il chiamante è il proprietario del contenuto. Usa il relativo `data.id` sia nel percorso che nel corpo. Invia il valore full text desiderato anche quando si modifica un altro attributo supportato.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID post da `GET /boards/{id}/posts`, `GET /posts` o risposta post-creazione `data.id`. |
| corpo | Corpo | Sì | Oggetto dati JSON | type=post con un id corrispondente e il contenuto desiderato. |

**Richiesta**

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/posts/93101
```

**Corpo della richiesta**

Sostituire i valori di esempio con i valori dei conti di test. Incolla questo JSON come corpo della richiesta separato:

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "state": "ACTIVE",
      "text": "Which checks should be completed before posting to a private board?"
    }
  }
}
```

| Corpo del campo | Requisito |
| --- | --- |
| `data.id` | Obbligatorio, corrisponde all&#39;ID del post nel percorso. |
| `data.type` | postare. |
| `data.attributes.text` / richText | Invia sempre il contenuto desiderato. Il testo omesso diventa una stringa vuota. Il testo RTF non vuoto ha la precedenza. |
| postingType / state | Se specificato, utilizzare DEFAULT, DOMANDA o POLL e ACTIVE. POLL richiede otherData. |
| isPinned | Stringa come &quot;true&quot; o &quot;false&quot;, non booleana JSON. La modifica del segnaposto richiede autorizzazioni speciali; consulta le regole di segnaposto nelle note sull’utilizzo riportate di seguito. |
| isAnswered | false consente di cancellare un marcatore di risposta. Se si imposta true, un commento non viene selezionato come risposta. Utilizzare PATCH commento isCorrectAnswer. |
| myPoll | Ignorato. Utilizzare l&#39;operazione Polvote separata. |
| userMentions, dates, counters, pollStats, myVoteStatus, isCurated | Non modifiche ordinarie tramite questo PATCH. |

**Risposta**

200 OK con il post risultante. Forma abbreviata:

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks should be completed before posting to a private board?",
      "richText": "Which checks should be completed before posting to a private board?",
      "postingType": "QUESTION",
      "state": "ACTIVE",
      "dateCreated": "2026-10-20T10:00:00.000Z",
      "dateUpdated": "2026-10-21T10:00:00.000Z",
      "commentCount": 2,
      "upVote": 3,
      "downVote": 0,
      "viewsCount": 9,
      "isAnswered": false,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  }
}
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato per questa operazione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 401 | Accesso non autorizzato | Il chiamante non è il proprietario del contenuto o non può accedere alla bacheca. | [Passaggi ordinati](#error-auth) |
| 400 | Valore campo mancante/non corretto | ID corpo o ID non corrispondente nel payload della richiesta. | [Passaggi ordinati](#error-content-id) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Post inattivo/non disponibile o state/postingType fornito non valido. | [Passaggi ordinati](#error-post-state) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | SONDAGGIO senza altriDati. | [Passaggi ordinati](#error-poll-body) |
| 400 | Tipo di campo non corretto | Tipo di campo errato, incluso un valore booleano isPinned. | [Passaggi ordinati](#error-body) |
| 403 | BAD_WORD_FOUND | Parola inaccettabile specificata nella richiesta. | [Passaggi ordinati](#error-profanity) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |
| 400 | È stato fornito un formato non valido per attributi/corpo. Controlla il payload di input. | JSON non valido o corpo della richiesta illeggibile. | [Passaggi ordinati](#error-json-format) |

**Conferma il risultato**

`GET /posts/93101` e confrontare il testo, l&#39;oggetto postingType, lo stato, l&#39;indicatore di segnaposto, l&#39;indicatore di risposta e qualsiasi modifica di risorsa richiesta. Controllare i valori restituiti anziché presupporre che ogni campo accettato sia stato modificato.

**Note sull&#39;utilizzo**

- L’omissione del testo non è un aggiornamento di tipo testo riservato. Leggi e invia il contenuto desiderato prima di questo PATCH.
- Un moderatore della bacheca o un amministratore non sostituisce il requisito relativo al post-proprietario per questa modifica del contenuto.
- **Regole di Segnaposto.** Questa operazione richiede che il chiamante sia il proprietario del post. Per modificare il segnaposto (inviare un valore `isPinned` che differisce dal valore archiviato), il chiamante deve essere anche un moderatore della bacheca o un amministratore. Quando il segnaposto cambia, la richiesta cambia solo il segnaposto: gli altri attributi nella stessa richiesta, incluso `text`, non vengono applicati e i valori memorizzati vengono mantenuti. Modifica il segnaposto in una richiesta separata da qualsiasi modifica del contenuto. L&#39;invio del valore di segnaposto invariato o l&#39;omissione di `isPinned` viene considerato come una normale modifica del contenuto. Aggiungere un post libera gli altri post bloccati della bacheca.
- Una modifica del contenuto a un post del sondaggio che ha già voti viene rifiutata con un errore. Leggi la risposta `title` e `source.info`.
- Non modificare la selezione di un&#39;opzione tramite myPoll; il sondaggio POST utilizza l&#39;ID dell&#39;opzione di sondaggio effettivo.

<a id="endpoint-26"></a>

### Punto finale 26

**DELETE /post/{id}**

Elimina un post tramite l’azione di eliminazione supportata.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read`, `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Leggi il post di destinazione e mantieni ID, nome/contenuto e ID bacheca di `relationships.parent.data`. Confermare l&#39;azione distruttiva consentita in un conto di prova.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID post da `GET /boards/{id}/posts`, `GET /posts` o risposta post-creazione `data.id`. |

**Richiesta**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/posts/93101
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

204 Nessun contenuto senza corpo JSON del post.

```http
HTTP/1.1 204 No Content
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato per questa operazione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Oggetto inesistente | L&#39;ID del post è assente in questo account. | [Passaggi ordinati](#error-object) |
| 400 | Impossibile eliminare. Controllare gli input. | post non trovato: `<postId>`, inclusa una destinazione già eliminata. | [Passaggi ordinati](#error-delete) |
| 401 | Accesso non autorizzato | La scheda principale o l&#39;azione selezionata non è disponibile per il chiamante. | [Passaggi ordinati](#error-post-access) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

Eseguire la riconciliazione tramite l&#39;elenco dei post della bacheca padre mantenuta, ad esempio `GET /boards/72101/posts?ids=93101&filter.state=DELETED` dove consentito. Inspect ha restituito lo stato se è visibile un record eliminato. Una sola lettura dei dettagli non riuscita non è una prova dell&#39;eliminazione.

**Note sull&#39;utilizzo**

- La risposta di successo effettiva è 204, non il modello generico di 200 post del riferimento.
- Eliminare un post non equivale a rimuovere il voto del chiamante o a segnalare il post.

<a id="endpoint-27"></a>

### Punto finale 27

**POST /post/{id}/pollvote**

Invia l&#39;opzione selezionata del chiamante per un post di sondaggio.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Con `learner:read`, GET il post di destinazione, controlla postingType=POLL e leggi le relative opzioni da `attributes.otherData`. Sostituisci gli ID post e opzione con i valori effettivamente restituiti per quel sondaggio.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID post da `GET /boards/{id}/posts`, `GET /posts` o risposta post-creazione `data.id`. |
| optionId | Richiesta | Sì | Stringa | ID di un&#39;opzione restituito nella matrice delle opzioni `attributes.otherData` di questo poll. |

**Richiesta**

```http
POST https://learningmanager.adobe.com/primeapi/v2/posts/93102/pollvote?optionId=2
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

200 OK senza corpo della risposta.

```http
HTTP/1.1 200 OK
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato per questa operazione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Oggetto inesistente | l’opzione selezionata non viene trovata; ricontrolla il post, il tipo di sondaggio e l’opzione. | [Passaggi ordinati](#error-poll-option) |
| 400 | Parametro mancante | OptionId richiesto mancante. | [Passaggi ordinati](#error-format) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Il chiamante ha già votato per questo sondaggio. Nessun `source.info` restituito. | [Passaggi ordinati](#error-format) |
| 401 | Accesso non autorizzato | La scheda padre non è disponibile per il chiamante. | [Passaggi ordinati](#error-post-access) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

Con `learner:read`, `GET /posts/93102` ed ispeziona `attributes.myPoll.optionId` quando restituito. La selezione delle opzioni di sondaggio e i voti su/giù sono azioni diverse.

**Note sull&#39;utilizzo**

- Nessun corpo. Non inviare il mio Poll JSON o utilizzare un ID post come optionId.
- Utilizzare un&#39;opzione del sondaggio restituito e non un&#39;opzione di esempio di un post diverso.
- Controllare `attributes.myPoll.optionId` prima di eseguire l&#39;invio. Chi ha chiamato per votare riceve un 400 con il titolo generico e nessun dettaglio, non un messaggio &quot;già votato&quot;.
- La risposta non restituisce un ID di risorsa di selezione del sondaggio.

<a id="endpoint-28"></a>

### Punto finale 28

**POST /post/{id}/reportAbuse**

Segnala il post selezionato con un motivo esplicativo.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read`, `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

GET il post e conferma che l’allievo intende segnalare quel contenuto specifico. Utilizza l’ID del post restituito e un motivo chiaro dell’account di test.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID post da `GET /boards/{id}/posts`, `GET /posts` o risposta post-creazione `data.id`. |
| corpo | Corpo | Sì | Oggetto dati JSON | type=reportAbuse; specifica il motivo negli attributi. |

**Richiesta**

```http
POST https://learningmanager.adobe.com/primeapi/v2/posts/93101/reportAbuse
```

**Corpo della richiesta**

Sostituire i valori di esempio con i valori dei conti di test. Incolla questo JSON come corpo della richiesta separato:

```json
{
  "data": {
    "type": "reportAbuse",
    "attributes": {
      "reason": "The content is not relevant to this discussion."
    }
  }
}
```

| Corpo del campo | Requisito |
| --- | --- |
| `data.type` | reportAbuse. |
| `data.attributes.reason` | Una stringa esplicativa per la relazione prevista. |
| `data.id` | Non creare un identificatore di report. L&#39;azione seleziona la destinazione dal percorso. |

**Risposta**

201 Creato senza corpo della risposta. Non viene restituito alcun ID di report o risorsa report di ReportAbuse.

```http
HTTP/1.1 201 Created
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato per questa operazione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Richiesta non valida. Verifica url, parametri e intestazioni / Oggetto non esistente | Il post o la bacheca principale non è disponibile. | [Passaggi ordinati](#error-post-access) |
| 401 | Accesso non autorizzato | La scheda padre non è disponibile per il chiamante. | [Passaggi ordinati](#error-post-access) |
| 400 | Oggetto dati mancante / Tipo di campo non corretto / Errore generico. Controlla i dati immessi. | Corpo del report non valido. | [Passaggi ordinati](#error-body) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |
| 400 | È stato fornito un formato non valido per attributi/corpo. Controlla il payload di input. | JSON non valido o corpo della richiesta illeggibile. | [Passaggi ordinati](#error-json-format) |

**Conferma il risultato**

Controllare la risposta 201 per la destinazione selezionata. I cinque gruppi API non forniscono un report sullo stato per questa azione; per il follow-up, utilizza il flusso di lavoro di moderazione di Apprendimento sociale appropriato.

**Note sull&#39;utilizzo**

- A differenza della segnalazione della bacheca, questo report di contenuto accetta un corpo JSON separato.
- La risposta di esito positivo è 201 senza il corpo della risorsa del report visualizzato nella dichiarazione generica 200 del riferimento.

<a id="endpoint-29"></a>

### Punto finale 29

**POST /post/{id}/vote**

Invia un voto su o giù per il post attivo selezionato come Allievo autenticato.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read`, `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

GET il post e utilizza l’ID restituito. Invia la direzione in modo esplicito, anziché basarsi su un’etichetta dell’interfaccia utente o su un indicatore di stato restituito.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID post da `GET /boards/{id}/posts`, `GET /posts` o risposta post-creazione `data.id`. |
| azione | Richiesta | No; invia esplicitamente | String; UP predefinito | Consentito: SU, GIÙ. I riferimenti richiesti, ma l&#39;omissione viene applicata. |

**Richiesta**

```http
POST https://learningmanager.adobe.com/primeapi/v2/posts/93101/vote?action=UP
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

200 OK senza corpo della risposta, non risorsa di post.

```http
HTTP/1.1 200 OK
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato per questa operazione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Tipo di campo non corretto | Valore azione non supportato. | [Passaggi ordinati](#error-query-values) |
| 400 | Richiesta non valida. Verifica url, parametri e intestazioni / Oggetto non esistente | Il post attivo o la bacheca principale non è disponibile. | [Passaggi ordinati](#error-post-access) |
| 401 | Accesso non autorizzato | La scheda padre non è disponibile per questo chiamante. | [Passaggi ordinati](#error-post-access) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

`GET /posts/93101` e il servizio di ispezione ha restituito informazioni sul voto e contatori. Anche l’attività di altri Allievi può influire sui contatori, pertanto non è un ID transazione richiesta.

**Note sull&#39;utilizzo**

- Nessun corpo. La scrittura degli attributi Vote, DownVote o myVoteStatus non è un&#39;azione.
- Un voto a favore o contro è diverso da una selezione di opzioni di sondaggio.
- Utilizzare action=UP o action=DOWN in modo esplicito.

<a id="endpoint-30"></a>

### Endpoint 30

**DELETE /post/{id}/vote**

Rimuovi l&#39;azione di voto selezionata del chiamante SU o GIÙ sul post.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read`, `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Utilizza l’ID del post di destinazione e la direzione che il chiamante intende rimuovere. Verificare innanzitutto lo stato corrente quando si esegue la quadratura di una richiesta precedente incerta.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID post da `GET /boards/{id}/posts`, `GET /posts` o risposta post-creazione `data.id`. |
| azione | Richiesta | No; invia esplicitamente | String; UP predefinito | Consentito: SU, GIÙ. Utilizzare la direzione di rimozione prevista. |

**Richiesta**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/posts/93101/vote?action=UP
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

200 OK senza corpo della risposta.

```http
HTTP/1.1 200 OK
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato per questa operazione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Impossibile eliminare. Controllare gli input. | il posto non è ancora stato votato quando il controllo di rimozione non ha rilevato alcuna votazione registrata. | [Passaggi ordinati](#error-no-vote) |
| 400 | Tipo di campo non corretto | Valore azione non supportato. | [Passaggi ordinati](#error-query-values) |
| 400 | Richiesta non valida. Verifica url, parametri e intestazioni / Oggetto non esistente | Post attivo non disponibile o bacheca principale. | [Passaggi ordinati](#error-post-access) |
| 401 | Accesso non autorizzato | La bacheca o la rimozione non è disponibile per questo chiamante. | [Passaggi ordinati](#error-post-access) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

`GET /posts/93101` con lo stesso contesto dell’Allievo e riconciliano le informazioni di voto restituite. Non presumere che il chiamante possa rimuovere un voto solo perché un altro allievo ha votato.

**Note sull&#39;utilizzo**

- In questo modo viene rimossa un&#39;azione di voto e non la posizione.
- Nessun corpo restituito. Non analizzare la risposta del post pubblicizzato del riferimento per questa azione.
- L’azione omessa si applica a UP; invia esplicitamente la direzione prevista.

<a id="comment"></a>

## API per commenti

Leggi e crea commenti in un post, aggiorna i contenuti di proprietà e utilizza il contesto del proprietario del post della domanda per un marcatore di risposta corretta. Un ID commento proviene dall&#39;elenco dei commenti del post, non dall&#39;elenco delle risposte.

<a id="endpoint-31"></a>

### Endpoint 31

**GET /post/{id}/comments**

Elenca i commenti nel post selezionato con i filtri di stato e data supportati.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Ottieni l&#39;ID del post da `GET /posts` o `GET /boards/{id}/posts`. Utilizza il contesto dell’Allievo previsto e mantieni il collegamento alla bacheca del post.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID post padre da `GET /posts` o `GET /boards/{id}/posts`. |
| includere | Richiesta | No | Stringa | Percorsi di commento correlati, ad esempio parent e createdBy. |
| page[offset] | Richiesta | No | Intero; valore predefinito 0 | Numero di record da ignorare. Utilizzare un valore non negativo. |
| page[limit] | Richiesta | No | Intero; predefinito 10 | Normale massimo 10, con o senza inclusione. Usa dimensioni pagina positive. |
| ordinamento | Richiesta | No | String; default -dateUpdated | Consentito: dateCreated, dateUpdated, -dateCreated, -dateUpdated. |
| id | Richiesta | No | ID commento separati da virgole; massimo 10 | ID di commento restituiti per questo post; i vincoli di conto e padre rimangono. |
| filter.state | Richiesta | No | Stringa | Consentito: ATTIVO, ELIMINATO. Invia ACTIVE in modo esplicito per una visualizzazione con commenti attivi. |

**Richiesta**

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101/comments?page[offset]=0&page[limit]=10&sort=-dateUpdated&filter.state=ACTIVE
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

200 OK con le risorse dei commenti. Forma abbreviata:

```json
{
  "data": [
    {
      "id": "112101",
      "type": "comment",
      "attributes": {
        "text": "Check the board audience and the learner's permitted access.",
        "richText": "Check the board audience and the learner's permitted access.",
        "state": "ACTIVE",
        "dateCreated": "2026-10-21T10:15:00.000Z",
        "dateUpdated": "2026-10-21T10:15:00.000Z",
        "replyCount": 1,
        "upVote": 2,
        "downVote": 0,
        "isPinned": "false",
        "isCorrectAnswer": false
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "93101",
            "type": "post"
          }
        }
      }
    }
  ]
}
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Offset; default 0/10; capsula normale 10. Massimo 10 voci query id. |
| Ordinamento | Quattro ordinamenti di data supportati; predefinito -dateUpdated. |
| Gli Allievi includono | Pubblicato. Iniziare con parent o createdBy. Estendere parent.parent per la bacheca del post o parent.createdBy per il relativo creatore, se restituito. userMentions è un collegamento utente, non un’istruzione di modifica. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Limite di pagine superato | Il numero massimo di pagine normale è 10. | [Passaggi ordinati](#error-page) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Correggere i valori di pagina negativi e i valori di query non validi. | [Passaggi ordinati](#error-format) |
| 400 | Richiesta non valida. Verifica url, parametri e intestazioni / Oggetto non esistente | Il post o la bacheca principale non è disponibile. | [Passaggi ordinati](#error-comment-access) |
| 401 | Accesso non autorizzato | Il PostId specificato non è accessibile all’utente. | [Passaggi ordinati](#error-comment-access) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Più di 10 voci ID query. | [Passaggi ordinati](#error-ids) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Percorso di inclusione non valido. | [Passaggi ordinati](#error-include) |
| 400 | Tipo di campo non corretto | Stato o valore di ordinamento non supportato. | [Passaggi ordinati](#error-query-values) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

Leggi `data[].id` come ID commento. Leggi il collegamento principale per il post e il collegamento createdBy per il proprietario del commento. Seguire le pagine offset in base alle esigenze.

**Note sull&#39;utilizzo**

- Questo elenco restituisce le risorse dei commenti, non le risposte. Usa `GET /comments/{id}/replies` per le risposte.
- Gli utenti citati possono essere aggiunti a inclusi anche quando l’inclusione è assente.
- I dati dei commenti mancanti o vuoti non sono un segnale illimitato per l’eliminazione del contenuto principale memorizzato nella cache.

<a id="endpoint-32"></a>

### Endpoint 32

**POST /post/{id}/comments**

Crea un commento sotto il post attivo selezionato.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read`, `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Utilizza un ID del post attivo restituito in una bacheca accessibile. Il token Allievo identifica l’autore del commento; sostituisci l’ID del post di esempio con la destinazione effettiva.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID post padre da `GET /posts` o `GET /boards/{id}/posts`. |
| corpo | Corpo | Sì | Oggetto dati JSON | type=commento con il testo o il richText desiderato. |

**Richiesta**

```http
POST https://learningmanager.adobe.com/primeapi/v2/posts/93101/comments
```

**Corpo della richiesta**

Sostituire i valori di esempio con i valori dei conti di test. Incolla questo JSON come corpo della richiesta separato:

```json
{
  "data": {
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and the learner's permitted access."
    }
  }
}
```

| Corpo del campo | Requisito |
| --- | --- |
| `data.type` | commento. |
| `data.id` | Ometti la creazione. |
| text/richText | Inviare il contenuto desiderato. Il formato RichText non vuoto ha la precedenza. |
| otherData/isPinned/commentMarker | Campi facoltativi. isPinned è una stringa; commentMarker è un indicatore di posizione della stringa specifico del contesto, non un ID principale. |
| risorsa | Oggetto `attributes.resource` flat facoltativo. Se specificato al momento della creazione, resource.data non deve essere vuoto. |
| state, date, conteggi, createdBy, userMentions | Questi valori leggibili non vengono inoltrati come normali modifiche alla creazione di contenuti. Utilizzare l&#39;URI per l&#39;elemento padre. |

**Risposta**

200 OK con il commento risultante. Forma abbreviata:

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and the learner's permitted access.",
      "richText": "Check the board audience and the learner's permitted access.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:15:00.000Z",
      "dateUpdated": "2026-10-21T10:15:00.000Z",
      "replyCount": 1,
      "upVote": 2,
      "downVote": 0,
      "isPinned": "false",
      "isCorrectAnswer": false
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  }
}
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato per questa operazione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Richiesta non valida. Verifica url, parametri e intestazioni / Oggetto non esistente | Il post attivo o il contesto padre non è disponibile. | [Passaggi ordinati](#error-comment-access) |
| 401 | Accesso non autorizzato | La bacheca principale non è disponibile per l’Allievo. | [Passaggi ordinati](#error-comment-access) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | È stato fornito un ID di creazione. | [Passaggi ordinati](#error-content-id) |
| 400 | Tipo di campo non corretto / Oggetto dati mancante / Errore generico. Controlla i dati immessi. | Forma del corpo o campi digitati errati. | [Passaggi ordinati](#error-body) |
| 400 | Campo mancante | il campo dati è vuoto nella risorsa, quando viene fornita una risorsa. | [Passaggi ordinati](#error-resource-data) |
| 403 | BAD_WORD_FOUND | Parola inaccettabile specificata nella richiesta. | [Passaggi ordinati](#error-profanity) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |
| 400 | È stato fornito un formato non valido per attributi/corpo. Controlla il payload di input. | JSON non valido o corpo della richiesta illeggibile. | [Passaggi ordinati](#error-json-format) |

**Conferma il risultato**

La lettura ha restituito `data.id`, quindi `GET /comments/{id}`. Verifica il testo, il post-linkage principale, il linkage creatore e la risorsa prevista, se presente.

**Note sull&#39;utilizzo**

- Non aggiungere un ID creazione o tentare di selezionare un altro autore con createdBy.
- Il campo di stato leggibile non è un controllo di transizione di stato pubblicato per questo corpo del commento.
- Questa operazione non trasforma il collegamento userMentions in un tag o in un&#39;azione di notifica garantita.

<a id="endpoint-33"></a>

### Endpoint 33

**GET /comments/{id}**

Leggi un commento e i relativi post supportati o le informazioni dell&#39;autore.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Utilizza un ID commento da `GET /posts/{id}/comments` o una risposta per la creazione di commenti. Utilizza il token Allievo del chiamante previsto.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID commento da `GET /posts/{id}/comments` o risposta di creazione `data.id`. |
| includere | Richiesta | No | Stringa | Iniziate con parent o createdBy ed estendete le relazioni supportate. |

**Richiesta**

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

200 OK con una risorsa commento. Forma abbreviata:

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and the learner's permitted access.",
      "richText": "Check the board audience and the learner's permitted access.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:15:00.000Z",
      "dateUpdated": "2026-10-21T10:15:00.000Z",
      "replyCount": 1,
      "upVote": 2,
      "downVote": 0,
      "isPinned": "false",
      "isCorrectAnswer": false
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  }
}
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Pubblicato. Iniziare con parent o createdBy. Estendere parent.parent per la bacheca del post o parent.createdBy per il relativo creatore, se restituito. userMentions è un collegamento utente, non un’istruzione di modifica. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 401 | Accesso non autorizzato | L’ID commento specificato non è accessibile all’utente. | [Passaggi ordinati](#error-comment-access) |
| 400 | Oggetto inesistente | Un risultato commento o un risultato correlato richiesto non è disponibile. | [Passaggi ordinati](#error-object) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Percorso di inclusione non valido. | [Passaggi ordinati](#error-include) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

Leggere `data.id`, `attributes.text`/richText, isCorrectAnswer e il post-linkage padre. Lettura dei campi delle risorse incorporate in `attributes.resource`, non in `relationships.resource`.

**Note sull&#39;utilizzo**

- Il proprietario di un commento è l’utente collegato creato da. Il proprietario del post della domanda è un controllo di proprietà diverso per il contrassegno di risposta.
- Gli utenti citati possono essere restituiti in inclusi anche in una chiamata di dettaglio pulita.

<a id="endpoint-34"></a>

### Endpoint 34

**PATCH /comments/{id}**

Modifica il contenuto del commento come proprietario o modifica un marcatore di risposta corretta come proprietario del post della domanda.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read`, `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Per l’esempio di contenuto principale, utilizza il token Allievo del proprietario del commento. Leggi il commento e utilizzane `data.id` sia nel percorso che nel corpo. Per contrassegnare le risposte, utilizzare l&#39;esempio del proprietario della domanda riportato di seguito.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID commento da `GET /posts/{id}/comments` o risposta di creazione `data.id`. |
| corpo | Corpo | Sì | Oggetto dati JSON | type=comment; id corrispondente; campi di contenuto supportati o modifica di un marcatore di risposta. |

**Richiesta**

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

**Corpo della richiesta**

Sostituire i valori di esempio con i valori dei conti di test. Incolla questo JSON come corpo della richiesta separato:

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience, caller access, and the actual parent ID."
    }
  }
}
```

| Corpo del campo | Requisito |
| --- | --- |
| `data.id` / `data.type` | ID commento corrispondente e type=comment. |
| text/richText | Le modifiche al contenuto richiedono il proprietario del commento. Il formato RTF non vuoto ha la precedenza. |
| isCorrectAnswer | Booleano. La modifica richiede che il proprietario di un post DOMANDA principale sia il proprietario. |
| isPinned/otherData/commentMarker | Campi di contenuto tipizzati facoltativi in cui viene utilizzato; isPinned è una stringa. |
| risorsa | Utilizzare solo la risorsa sostitutiva prevista. Leggi prima il contenuto corrente; una sostituzione vuota non deve essere inviata accidentalmente. |
| state, count, dates, createdBy, userMentions | Non inoltrato come modifica ordinaria. Un proprietario del post che non è il proprietario del commento non acquisisce l’autorizzazione di modifica del contenuto tramite il contrassegno di risposta. |

**Risposta**

200 OK con il commento risultante. Forma di modifica del contenuto abbreviata:

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience, caller access, and the actual parent ID.",
      "richText": "Check the board audience, caller access, and the actual parent ID.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:15:00.000Z",
      "dateUpdated": "2026-10-21T10:15:00.000Z",
      "replyCount": 1,
      "upVote": 2,
      "downVote": 0,
      "isPinned": "false",
      "isCorrectAnswer": false
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  }
}
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato per questa operazione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Valore campo mancante/non corretto | ID corpo o ID non corrispondente nel payload della richiesta. | [Passaggi ordinati](#error-content-id) |
| 401 | Accesso non autorizzato | Al chiamante manca il contenuto o la proprietà del marcatore di risposta. | [Passaggi ordinati](#error-answer) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Il post non è di tipo DOMANDA per una richiesta di marcatore di risposta. | [Passaggi ordinati](#error-answer) |
| 400 | Richiesta non valida. Verifica url, parametri e intestazioni / Oggetto non esistente | Il commento attivo o il contesto padre non è disponibile. | [Passaggi ordinati](#error-comment-access) |
| 400 | Tipo di campo non corretto | Campo del corpo digitato errato. | [Passaggi ordinati](#error-body) |
| 403 | BAD_WORD_FOUND | Parola inaccettabile specificata nella richiesta. | [Passaggi ordinati](#error-profanity) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |
| 400 | È stato fornito un formato non valido per attributi/corpo. Controlla il payload di input. | JSON non valido o corpo della richiesta illeggibile. | [Passaggi ordinati](#error-json-format) |

**Conferma il risultato**

`GET /comments/112101` e confrontare il contenuto richiesto o isCorrectAnswer. Per le modifiche alle risposte, GET anche il post principale e analizza èRisposta. Confermare l&#39;attributo che appartiene effettivamente all&#39;operazione consentita del chiamante.

**Note sull&#39;utilizzo**

- Un proprietario di un post di domanda che non sia il proprietario del commento può modificare il marcatore di risposta, ma gli altri attributi del commento non sono modifiche del contenuto in tale contesto.
- La modifica dello stato in DELETED tramite questo corpo non comporta l&#39;eliminazione. Utilizzare `DELETE /comments/{id}`.
- La sostituzione di una risorsa può influire sull&#39;allegato precedente. Invia valori deliberati e rileggi il risultato.

#### Contrassegnare una risposta alla domanda

Questo corpo separato utilizza il token Allievo **del proprietario del post-domanda con `learner:read` e `learner:write`.** Il post deve avere postingType=QUESTION e 112101 deve essere un commento restituito da `GET /posts/93101/comments`. Il proprietario del commento può essere un altro Allievo.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "isCorrectAnswer": true
    }
  }
}
```

Utilizzare false invece di true per deselezionare la risposta. Se il proprietario del post non è il proprietario del commento, gli altri campi di commento non diventano modifiche al contenuto. Confermare il commento restituito isCorrectAnswer e il post isAnswered tramite i loro GET supportati.

<a id="endpoint-35"></a>

### Endpoint 35

**DELETE /comments/{id}**

Elimina il commento selezionato tramite l’azione di eliminazione supportata.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read`, `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Prima di eliminare un account di test consentito, leggi il commento e conserva l’ID del commento restituito, l’ID del post principale e il contenuto previsto.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID commento da `GET /posts/{id}/comments` o risposta di creazione `data.id`. |

**Richiesta**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

204 Nessun contenuto senza alcun commento nel corpo JSON.

```http
HTTP/1.1 204 No Content
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato per questa operazione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Oggetto inesistente | L&#39;ID commento non è disponibile in questo contesto account/tipo. | [Passaggi ordinati](#error-object) |
| 400 | Impossibile eliminare. Controllare gli input. | commento non trovato: `<commentId>`, inclusa una destinazione già eliminata. | [Passaggi ordinati](#error-delete) |
| 400 | Richiesta non valida. Verifica url, parametri e intestazioni / Oggetto non esistente | Il commento attivo, il post o il contesto della bacheca non è disponibile. | [Passaggi ordinati](#error-comment-access) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

Utilizzare un dettaglio di commento autorizzato separatamente o una lettura dell&#39;elenco di commenti principale per risolvere lo stato. Utilizzare ad esempio `GET /posts/93101/comments?ids=112101&filter.state=DELETED` dove consentito e il servizio di ispezione ha restituito `attributes.state`.

**Note sull&#39;utilizzo**

- La risposta di successo effettiva è 204, non la risposta generica di 200 commenti del riferimento.
- Non dedurre l&#39;eliminazione da un solo errore di ruolo/accesso. L&#39;eliminazione e la rimozione dei voti sono azioni separate.

<a id="endpoint-36"></a>

### Endpoint 36

**POST /comments/{id}/reportAbuse**

Riporta il commento selezionato con un motivo esplicativo.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read`, `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Utilizza un ID di commento restituito dall&#39;elenco dei commenti del post selezionato. Confermare il commento desiderato e il contesto padre attivo prima di generare il report.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID commento da `GET /posts/{id}/comments` o risposta di creazione `data.id`. |
| corpo | Corpo | Sì | Oggetto dati JSON | type=reportAbuse con una stringa di motivazione esplicativa. |

**Richiesta**

```http
POST https://learningmanager.adobe.com/primeapi/v2/comments/112101/reportAbuse
```

**Corpo della richiesta**

Sostituire i valori di esempio con i valori dei conti di test. Incolla questo JSON come corpo della richiesta separato:

```json
{
  "data": {
    "type": "reportAbuse",
    "attributes": {
      "reason": "The comment is not relevant to the question."
    }
  }
}
```

| Corpo del campo | Requisito |
| --- | --- |
| `data.type` | reportAbuse. |
| `data.attributes.reason` | Motivo del report desiderato sotto forma di stringa. |
| `data.id` | Non creare un ID report. L&#39;URI identifica la destinazione. |

**Risposta**

201 Creato senza corpo della risposta. Non viene restituito alcun ID di risorsa del report.

```http
HTTP/1.1 201 Created
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato per questa operazione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Richiesta non valida. Verifica url, parametri e intestazioni / Oggetto non esistente | Il commento o il contesto padre attivo non è disponibile. | [Passaggi ordinati](#error-comment-access) |
| 400 | Oggetto dati mancante / Tipo di campo non corretto / Errore generico. Controlla i dati immessi. | Corpo del report non valido. | [Passaggi ordinati](#error-body) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |
| 400 | È stato fornito un formato non valido per attributi/corpo. Controlla il payload di input. | JSON non valido o corpo della richiesta illeggibile. | [Passaggi ordinati](#error-json-format) |

**Conferma il risultato**

Controllare la risposta 201 per l&#39;obiettivo previsto. Utilizza il flusso di lavoro di moderazione di Apprendimento sociale appropriato per il follow-up; questo gruppo non fornisce un GET di stato del report.

**Note sull&#39;utilizzo**

- La risposta corretta è 201 senza una risorsa report JSON, non il modello 200 generico mostrato nel riferimento API.
- Usa l’ID del commento, non l’ID del post principale o un ID di risposta.

<a id="endpoint-37"></a>

### Punto finale 37

**POST /comments/{id}/vote**

Invia il voto di Allievo attivo o inattivo su un commento attivo.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read`, `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Leggi il commento di destinazione e conferma il contesto post/bacheca attivo previsto. Utilizza l’ID del commento e invia esplicitamente la direzione del voto.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID commento da `GET /posts/{id}/comments` o risposta di creazione `data.id`. |
| azione | Richiesta | No; invia esplicitamente | String; UP predefinito | Valori consentiti: SU, GIÙ. L&#39;omissione si applica UP. |

**Richiesta**

```http
POST https://learningmanager.adobe.com/primeapi/v2/comments/112101/vote?action=UP
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

200 OK senza corpo della risposta, non risorsa commento restituita.

```http
HTTP/1.1 200 OK
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato per questa operazione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Tipo di campo non corretto | Valore azione non supportato. | [Passaggi ordinati](#error-query-values) |
| 400 | Richiesta non valida. Verifica url, parametri e intestazioni / Oggetto non esistente | Commento attivo o contesto padre non disponibile. | [Passaggi ordinati](#error-comment-access) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

`GET /comments/112101` con lo stesso contesto dell’Allievo e riconciliazione delle informazioni di voto e dei contatori restituiti. Non utilizzare i contatori come ID richiesta.

**Note sull&#39;utilizzo**

- Nessun corpo. i campi di risposta upVote, downVote e myVoteStatus non sono comandi di voto di input.
- Inviare l&#39;azione desiderata in modo esplicito; non dipende dalla combinazione richiesta/predefinita del riferimento.

<a id="endpoint-38"></a>

### Endpoint 38

**DELETE /comments/{id}/vote**

Rimuovere l&#39;azione di voto del chiamante verso l&#39;alto o verso il basso dal commento.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read`, `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Leggi il commento di destinazione e quadra la direzione che l’Allievo intende rimuovere. Non dedurre l’azione del chiamante dal voto di un altro allievo.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID commento da `GET /posts/{id}/comments` o risposta di creazione `data.id`. |
| azione | Richiesta | No; invia esplicitamente | String; UP predefinito | Valori consentiti: SU, GIÙ. Corrispondenza con la direzione di asportazione prevista. |

**Richiesta**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/comments/112101/vote?action=UP
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

200 OK senza corpo della risposta.

```http
HTTP/1.1 200 OK
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato per questa operazione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Impossibile eliminare. Controllare gli input. | il commento non è ancora stato votato quando il controllo di rimozione non ha rilevato alcun voto registrato. | [Passaggi ordinati](#error-no-vote) |
| 400 | Tipo di campo non corretto | Valore azione non supportato. | [Passaggi ordinati](#error-query-values) |
| 400 | Richiesta non valida. Verifica url, parametri e intestazioni / Oggetto non esistente | Commento attivo o contesto padre non disponibile. | [Passaggi ordinati](#error-comment-access) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

`GET /comments/112101` con lo stesso contesto dell’Allievo e riconciliazione delle informazioni di voto restituite. Mantieni il commento stesso; questa azione non lo elimina.

**Note sull&#39;utilizzo**

- L’azione omessa si applica a UP; invia esplicitamente la direzione prevista.
- Non aspettarti un corpo JSON dei commenti nonostante il modello di risposta di riferimento pubblicizzato.

<a id="reply"></a>

## API di risposta

Continuare un thread di commenti utilizzando gli ID di risposta restituiti dall&#39;elenco di risposte del commento. Le modifiche al contenuto delle risposte richiedono il proprietario della risposta; un commento o il proprietario del post non è automaticamente il proprietario della risposta.

<a id="endpoint-39"></a>

### Punto finale 39

**GET /comments/{id}/replies**

Elenca le risposte nel commento selezionato con i filtri di stato e data supportati.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Ottieni l’ID del commento da `GET /posts/{id}/comments` e utilizza il contesto dell’Allievo previsto per leggere il thread.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID commento padre da `GET /posts/{id}/comments`; non ID risposta. |
| includere | Richiesta | No | Stringa | Percorsi correlati come parent e createdBy. |
| page[offset] | Richiesta | No | Intero; valore predefinito 0 | Numero di record da ignorare. Utilizzare un valore non negativo. |
| page[limit] | Richiesta | No | Intero; predefinito 10 | Normale massimo 10, con o senza inclusione. Usa dimensioni pagina positive. |
| ordinamento | Richiesta | No | String; default -dateUpdated | Consentito: dateCreated, dateUpdated, -dateCreated, -dateUpdated. |
| id | Richiesta | No | ID risposta separati da virgole; massimo 10 | ID risposte restituiti per questo commento; i vincoli account e padre rimangono invariati. |
| filter.state | Richiesta | No | Stringa | Consentito: ATTIVO, ELIMINATO. Utilizzare ACTIVE per la visualizzazione di risposta attiva desiderata. |

**Richiesta**

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101/replies?page[offset]=0&page[limit]=10&sort=-dateUpdated&filter.state=ACTIVE
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

200 OK con le risorse di risposta. Forma abbreviata:

```json
{
  "data": [
    {
      "id": "121101",
      "type": "reply",
      "attributes": {
        "text": "Use the returned board ID and the intended learner context.",
        "richText": "Use the returned board ID and the intended learner context.",
        "state": "ACTIVE",
        "dateCreated": "2026-10-21T10:30:00.000Z",
        "dateUpdated": "2026-10-21T10:30:00.000Z",
        "upVote": 1,
        "downVote": 0,
        "isPinned": "false"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48215",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "112101",
            "type": "comment"
          }
        }
      }
    }
  ]
}
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Offset; default 0/10; capsula normale 10. Massimo 10 voci query id. |
| Ordinamento | Quattro ordinamenti di data supportati; predefinito -dateUpdated. |
| Gli Allievi includono | Pubblicato. Iniziare con parent o createdBy. Estendere parent.parent per il post, quindi parent.parent.parent per la bacheca. Risolvi ogni relazione restituita in base al tipo e all&#39;ID. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Limite di pagine superato | Il numero massimo di pagine normale è 10. | [Passaggi ordinati](#error-page) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Correggere i valori di pagina negativi e i valori di query non validi. | [Passaggi ordinati](#error-format) |
| 401 | Accesso non autorizzato | Il contesto del commento o della bacheca non è accessibile al chiamante. | [Passaggi ordinati](#error-reply-access) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Più di 10 voci ID query. | [Passaggi ordinati](#error-ids) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Percorso di inclusione non valido. | [Passaggi ordinati](#error-include) |
| 400 | Tipo di campo non corretto | Stato o valore di ordinamento non supportato. | [Passaggi ordinati](#error-query-values) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

Leggi `data[].id` come ID risposta. Leggi il `relationships.parent.data` di ogni risposta per il commento principale, quindi usa il collegamento principale di quel commento per il post.

**Note sull&#39;utilizzo**

- Questo elenco restituisce le risposte, non i commenti di primo livello del post selezionato.
- Gli utenti citati possono essere visualizzati in inclusi senza una query di inclusione esplicita.
- Una pagina vuota non è un segnale universale di eliminazione principale.

<a id="endpoint-40"></a>

### Endpoint 40

**POST /comments/{id}/replies**

Crea una risposta al commento attivo selezionato.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read`, `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Utilizza un ID commento dall&#39;elenco dei commenti del post selezionato. Controlla il commento attivo e il contesto post/bacheca disponibile. Il token Allievo identifica l’autore della risposta.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID commento padre da `GET /posts/{id}/comments`. |
| corpo | Corpo | Sì | Oggetto dati JSON | type=rispondi con il testo o il richText desiderato. |

**Richiesta**

```http
POST https://learningmanager.adobe.com/primeapi/v2/comments/112101/replies
```

**Corpo della richiesta**

Sostituire i valori di esempio con i valori dei conti di test. Incolla questo JSON come corpo della richiesta separato:

```json
{
  "data": {
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID and the intended learner context."
    }
  }
}
```

| Corpo del campo | Requisito |
| --- | --- |
| `data.type` | rispondi. |
| `data.id` | Ometti la creazione. |
| text/richText | Inviare il contenuto della risposta desiderata. Il formato RichText non vuoto ha la precedenza. |
| otherData/isPinned | Campi facoltativi. isPinned è una stringa, non un valore booleano JSON. |
| risorsa | Oggetto `attributes.resource` flat facoltativo; resource.data deve essere non vuoto se fornito al momento della creazione. |
| state, count, dates, createdBy, userMentions | I valori leggibili non vengono inoltrati come normali modifiche per la creazione di risposte. L’URI seleziona il commento principale. |

**Risposta**

200 OK con la risposta risultante. Forma abbreviata:

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID and the intended learner context.",
      "richText": "Use the returned board ID and the intended learner context.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:30:00.000Z",
      "dateUpdated": "2026-10-21T10:30:00.000Z",
      "upVote": 1,
      "downVote": 0,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  }
}
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato per questa operazione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Richiesta non valida. Verifica url, parametri e intestazioni / Oggetto non esistente | Il commento attivo o il contesto padre non è disponibile. | [Passaggi ordinati](#error-reply-access) |
| 401 | Accesso non autorizzato | La scheda padre non è disponibile per il chiamante. | [Passaggi ordinati](#error-reply-access) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | È stato fornito un ID di creazione. | [Passaggi ordinati](#error-content-id) |
| 400 | Tipo di campo non corretto / Oggetto dati mancante / Errore generico. Controlla i dati immessi. | Forma del corpo o campi digitati errati. | [Passaggi ordinati](#error-body) |
| 400 | Campo mancante | il campo dati è vuoto nella risorsa, quando viene fornita una risorsa. | [Passaggi ordinati](#error-resource-data) |
| 403 | BAD_WORD_FOUND | Parola inaccettabile specificata nella richiesta. | [Passaggi ordinati](#error-profanity) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |
| 400 | È stato fornito un formato non valido per attributi/corpo. Controlla il payload di input. | JSON non valido o corpo della richiesta illeggibile. | [Passaggi ordinati](#error-json-format) |

**Conferma il risultato**

La lettura ha restituito `data.id`, quindi `GET /replies/{id}`. Verificate il testo, l’autore, il collegamento del commento principale e qualsiasi risorsa prevista.

**Note sull&#39;utilizzo**

- Non fornire un ID di risposta al momento della creazione o utilizzare createdBy per scegliere un altro autore.
- Utilizzare la forma public type=reply request. Lo stato leggibile, i contatori e le menzioni utente non sono controlli di creazione.

<a id="endpoint-41"></a>

### Endpoint 41

**GET /replies/{id}**

Leggi una risposta e il relativo commento correlato supportato o il contesto del creatore.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Utilizzare un ID risposta da `GET /comments/{id}/replies` o la relativa risposta di creazione, non un ID commento di primo livello.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID risposta da `GET /comments/{id}/replies` o risposta di creazione risposta `data.id`. |
| includere | Richiesta | No | Stringa | Iniziare con parent o createdBy, quindi estendere le relazioni supportate. |

**Richiesta**

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

200 OK con una risorsa di risposta. Forma abbreviata:

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID and the intended learner context.",
      "richText": "Use the returned board ID and the intended learner context.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:30:00.000Z",
      "dateUpdated": "2026-10-21T10:30:00.000Z",
      "upVote": 1,
      "downVote": 0,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  }
}
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Pubblicato. Iniziare con parent o createdBy. Estendere parent.parent per il post, quindi parent.parent.parent per la bacheca. Risolvi ogni relazione restituita in base al tipo e all&#39;ID. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 401 | Accesso non autorizzato | L’ID commento specificato non è accessibile all’utente può essere restituito per questo contesto di risposta. | [Passaggi ordinati](#error-reply-access) |
| 400 | Oggetto inesistente | Un risultato di risposta o un risultato correlato non è disponibile. | [Passaggi ordinati](#error-object) |
| 400 | Richiesta non valida. Verifica URL, parametri e intestazioni | Percorso di inclusione non valido. | [Passaggi ordinati](#error-include) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

Leggi `data.id` come ID risposta e `relationships.parent.data` come commento padre. Leggere `attributes.resource` direttamente se presente; si tratta di un oggetto incorporato, non di un identificatore di relazione.

**Note sull&#39;utilizzo**

- Il proprietario della risposta è l’utente collegato createdBy, non necessariamente il proprietario del post o del commento.
- Gli utenti citati possono apparire in inclusi in una lettura pulita.

<a id="endpoint-42"></a>

### Endpoint 42

**PATCH /replies/{id}**

Modifica il contenuto della risposta come proprietario della risposta autenticata.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read`, `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

GET la risposta corrente e utilizza il token Allievo del proprietario della risposta. Copiare `data.id` nel percorso e nel corpo e inviare le modifiche al contenuto desiderato.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID risposta da `GET /comments/{id}/replies` o risposta di creazione risposta `data.id`. |
| corpo | Corpo | Sì | Oggetto dati JSON | type=reply con id corrispondente e campi contenuto supportati. |

**Richiesta**

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/replies/121101
```

**Corpo della richiesta**

Sostituire i valori di esempio con i valori dei conti di test. Incolla questo JSON come corpo della richiesta separato:

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID, parent comment ID, and intended learner context."
    }
  }
}
```

| Corpo del campo | Requisito |
| --- | --- |
| `data.id` / `data.type` | ID risposta corrispondente e public type=reply. |
| text/richText | Le modifiche al contenuto richiedono il proprietario della risposta. Il formato RTF non vuoto ha la precedenza. |
| otherData/isPinned | Campi di contenuto tipizzati facoltativi; isPinned è una stringa. |
| risorsa | Solo una sostituzione intenzionale delle risorse. Leggi l’allegato o il contenuto corrente prima di modificarlo. |
| state, count, dates, createdBy, userMentions | Non inoltrato come modifica ordinaria. Non utilizzare questo corpo per una transizione del ciclo di vita o un&#39;azione di menzione garantita. |

**Risposta**

200 OK con la risposta risultante. Forma abbreviata:

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID, parent comment ID, and intended learner context.",
      "richText": "Use the returned board ID, parent comment ID, and intended learner context.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:30:00.000Z",
      "dateUpdated": "2026-10-21T10:30:00.000Z",
      "upVote": 1,
      "downVote": 0,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  }
}
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato per questa operazione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Valore campo mancante/non corretto | ID corpo o ID non corrispondente nel payload della richiesta. | [Passaggi ordinati](#error-content-id) |
| 401 | Accesso non autorizzato | Il chiamante non è il proprietario della risposta. | [Passaggi ordinati](#error-reply-access) |
| 400 | Richiesta non valida. Verifica url, parametri e intestazioni / Oggetto non esistente | La risposta attiva o il contesto padre non è disponibile. | [Passaggi ordinati](#error-reply-access) |
| 400 | Tipo di campo non corretto | Campo digitato errato. | [Passaggi ordinati](#error-body) |
| 403 | BAD_WORD_FOUND | Parola inaccettabile specificata nella richiesta. | [Passaggi ordinati](#error-profanity) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |
| 400 | È stato fornito un formato non valido per attributi/corpo. Controlla il payload di input. | JSON non valido o corpo della richiesta illeggibile. | [Passaggi ordinati](#error-json-format) |

**Conferma il risultato**

`GET /replies/121101` con il contesto dell’Allievo previsto e confronta il contenuto effettivo, il segnaposto e i campi delle risorse richiesti. Leggere i valori in senso inverso anziché presupporre che ogni campo accettato sia stato modificato.

**Note sull&#39;utilizzo**

- Un proprietario del post, un proprietario del commento, un moderatore della bacheca o un amministratore non sostituisce il proprietario della risposta in questo PATCH di contenuti.
- Utilizza `DELETE /replies/{id}` per l&#39;eliminazione; lo stato nel corpo del contenuto non viene inoltrato come modifica del ciclo di vita.
- La sostituzione di una risorsa vuota può influire sull&#39;allegato precedente. Invia valori deliberati e verifica il risultato.

<a id="endpoint-43"></a>

### Endpoint 43

**DELETE /replies/{id}**

Elimina la risposta selezionata tramite l&#39;azione di eliminazione supportata.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read`, `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Prima dell’eliminazione di un account di test consentito, leggi e conferma la risposta e conserva l’ID del commento principale effettivo dal collegamento.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID risposta da `GET /comments/{id}/replies` o risposta di creazione risposta `data.id`. |

**Richiesta**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/replies/121101
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

204 Nessun contenuto senza corpo JSON di risposta.

```http
HTTP/1.1 204 No Content
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato per questa operazione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Oggetto inesistente | L&#39;ID risposta non è disponibile in questo contesto account/tipo. | [Passaggi ordinati](#error-object) |
| 400 | Impossibile eliminare. Controllare gli input. | risposta non trovata: `<replyId>`, inclusa una destinazione già eliminata. | [Passaggi ordinati](#error-delete) |
| 400 | Richiesta non valida. Verifica url, parametri e intestazioni / Oggetto non esistente | La risposta attiva o il contesto padre non è disponibile. | [Passaggi ordinati](#error-reply-access) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

Utilizzare un dettaglio di risposta autorizzato separatamente o una lettura dell&#39;elenco di risposte padre per risolvere lo stato. Utilizzare ad esempio `GET /comments/112101/replies?ids=121101&filter.state=DELETED` dove consentito e il servizio di ispezione ha restituito `attributes.state`.

**Note sull&#39;utilizzo**

- La risposta effettiva è 204, non il modello generico di risposta 200 del riferimento.
- Non sostituire l’ID del commento principale né dedurre l’eliminazione dal solo errore di accesso.

<a id="endpoint-44"></a>

### Endpoint 44

**POST /replies/{id}/reportAbuse**

Riporta la risposta selezionata con un motivo esplicativo.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read`, `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Utilizzare un ID di risposta restituito dall&#39;elenco di risposte del commento selezionato. Confermare il contesto padre attivo e di destinazione prima di segnalarlo.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID risposta da `GET /comments/{id}/replies` o risposta di creazione risposta `data.id`. |
| corpo | Corpo | Sì | Oggetto dati JSON | type=reportAbuse con una stringa di motivazione esplicativa. |

**Richiesta**

```http
POST https://learningmanager.adobe.com/primeapi/v2/replies/121101/reportAbuse
```

**Corpo della richiesta**

Sostituire i valori di esempio con i valori dei conti di test. Incolla questo JSON come corpo della richiesta separato:

```json
{
  "data": {
    "type": "reportAbuse",
    "attributes": {
      "reason": "The reply is not relevant to this discussion."
    }
  }
}
```

| Corpo del campo | Requisito |
| --- | --- |
| `data.type` | reportAbuse. |
| `data.attributes.reason` | Il motivo desiderato è una stringa. |
| `data.id` | Non creare un identificatore di report; il percorso seleziona la risposta di destinazione. |

**Risposta**

201 Creato senza corpo della risposta. Non viene restituito alcun ID di risorsa del report.

```http
HTTP/1.1 201 Created
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato per questa operazione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Richiesta non valida. Verifica url, parametri e intestazioni / Oggetto non esistente | La risposta o il contesto padre attivo non è disponibile. | [Passaggi ordinati](#error-reply-access) |
| 400 | Oggetto dati mancante / Tipo di campo non corretto / Errore generico. Controlla i dati immessi. | Corpo del report non valido. | [Passaggi ordinati](#error-body) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |
| 400 | È stato fornito un formato non valido per attributi/corpo. Controlla il payload di input. | JSON non valido o corpo della richiesta illeggibile. | [Passaggi ordinati](#error-json-format) |

**Conferma il risultato**

Controllare il risultato 201 per l&#39;obiettivo previsto. Utilizza il flusso di lavoro di moderazione di Apprendimento sociale per il follow-up; questi gruppi non espongono un GET di stato del report per questa azione.

**Note sull&#39;utilizzo**

- Questa operazione JSON-body segnala una risposta, non il commento principale.
- Non è previsto il corpo della risorsa del report annunciato dalla risposta generica 200 del riferimento.

<a id="endpoint-45"></a>

### Endpoint 45

**POST /replies/{id}/vote**

Invia l’azione di voto su o giù dell’Allievo per la risposta attiva selezionata.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read`, `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Ottieni l’ID risposta dall’elenco delle risposte del commento principale e controlla il contesto attivo previsto. Invia la direzione esplicitamente.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID risposta da `GET /comments/{id}/replies` o risposta di creazione risposta `data.id`. |
| azione | Richiesta | No; invia esplicitamente | String; UP predefinito | Valori consentiti: SU, GIÙ. L&#39;omissione si applica UP. |

**Richiesta**

```http
POST https://learningmanager.adobe.com/primeapi/v2/replies/121101/vote?action=UP
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

200 OK senza corpo della risposta, non risorsa di risposta.

```http
HTTP/1.1 200 OK
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato per questa operazione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Tipo di campo non corretto | Valore azione non supportato. | [Passaggi ordinati](#error-query-values) |
| 400 | Richiesta non valida. Verifica url, parametri e intestazioni / Oggetto non esistente | Risposta attiva o contesto padre non disponibile. | [Passaggi ordinati](#error-reply-access) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

`GET /replies/121101` con lo stesso contesto dell’Allievo e riconciliazione delle informazioni di voto e dei contatori restituiti. I contatori restituiti non sono un ID transazione richiesta.

**Note sull&#39;utilizzo**

- Nessun corpo. Non inviare gli attributi upVote, downVote o myVoteStatus come voto.
- Inviare l&#39;azione in modo esplicito anziché basarsi sulla combinazione richiesta/predefinita del riferimento.

<a id="endpoint-46"></a>

### Endpoint 46

**DELETE /replies/{id}/vote**

Rimuovere dalla risposta l&#39;azione di voto prevista per il chiamante.

**Accesso e frequenza**

| Elemento | Requisito |
| --- | --- |
| Contesto Allievo | Disponibile con `learner:read`, `learner:write` |
| Contesto amministratore | Non disponibile. Le concessioni OAuth dell’amministratore non autorizzano questa operazione. |
| Tariffa pubblicata | 15 richieste al minuto |

**Prima Di Chiamare**

Utilizza l’ID risposta e l’orientamento che l’Allievo intende rimuovere. Controllare lo stato corrente durante la riconciliazione di una precedente richiesta incerta.

**Parametri**

| Nome | Posizione | Necessario | Testo / Predefinito | Origine ID e utilizzo |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Stringa | ID risposta da `GET /comments/{id}/replies` o risposta di creazione risposta `data.id`. |
| azione | Richiesta | No; invia esplicitamente | String; UP predefinito | Valori consentiti: SU, GIÙ. Usate la direzione di asportazione prevista. |

**Richiesta**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/replies/121101/vote?action=UP
```

**Corpo della richiesta**

**Nessun corpo.** Utilizzare il percorso e i parametri di query visualizzati.

**Risposta**

200 OK senza corpo della risposta.

```http
HTTP/1.1 200 OK
```

**Paginazione, ordinamento e inclusione**

| Funzionalità | Supporto |
| --- | --- |
| Paginazione | Non applicabile. |
| Ordinamento | Non applicabile. |
| Gli Allievi includono | Non pubblicato o utilizzato per questa operazione. |
| Gli amministratori includono | Non disponibile; l&#39;operazione non è disponibile nel contesto di amministrazione. |

**Errori e passaggi successivi**

| HTTP | Titolo risposta | Condizione/Dettaglio | Risoluzione dei problemi |
| --- | --- | --- | --- |
| 401 | Accesso non autorizzato | Verifica l’autorizzazione dell’Allievo e l’accesso consentito. | [Passaggi ordinati](#error-auth) |
| 400 | Impossibile eliminare. Controllare gli input. | la risposta non è ancora stata votata quando il controllo di rimozione non ha rilevato alcuna votazione registrata. | [Passaggi ordinati](#error-no-vote) |
| 400 | Tipo di campo non corretto | Valore azione non supportato. | [Passaggi ordinati](#error-query-values) |
| 400 | Richiesta non valida. Verifica url, parametri e intestazioni / Oggetto non esistente | Risposta attiva o contesto padre non disponibile. | [Passaggi ordinati](#error-reply-access) |
| 400 | Tipi di supporto non supportati | Correggi Accetta e, per le scritture JSON, Content-Type. | [Passaggi ordinati](#error-media) |

**Conferma il risultato**

`GET /replies/121101` con lo stesso contesto dell’Allievo e riconciliazione delle informazioni di voto restituite. La risposta rimane invariata. Questa non è l&#39;operazione di eliminazione.

**Note sull&#39;utilizzo**

- L&#39;azione omessa si applica UP. Utilizzare la direzione effettivamente prevista per la rimozione.
- Non aspettarti un commento o una risorsa JSON di risposta nonostante il modello annunciato del riferimento.

<a id="errors"></a>

## Risoluzione degli errori

Leggere lo stato HTTP, il titolo e `source.info` se presenti. Gli errori delle richieste gestite possono utilizzare un oggetto flat error anziché la forma compatta meta error mostrata nel riferimento API. Usa codice o errorId solo quando restituito; non tutti gli errori li forniscono. Le risposte riuscite possono anche contenere `meta.errors` o omettere dati correlati che non è stato possibile risolvere. Seguire la procedura numerata collegata dalla tabella degli errori dell&#39;operazione.

<a id="error-auth"></a>

### 401: Accesso non autorizzato

**Informazioni restituite:** il contesto dell’Allievo o l’accesso consentito non è sufficiente oppure Apprendimento sociale non è abilitato per l’account o il chiamante. Tutti questi elementi restituiscono il titolo `Unauthorized Access` senza `source.info`, quindi utilizzare i passaggi seguenti per distinguerli.

1. Amministratore di integrazione: controlla le concessioni OAuth dell’Allievo dell’applicazione e l’area geografica o l’account utilizzato per l’autorizzazione. Ottenere un token del contesto dell’Allievo anziché un token del contesto dell’amministratore.
2. Sviluppatore: conferma che l’intestazione dell’autorizzazione è presente e utilizza il token Allievo previsto. Non registrare il token.
3. Amministratore o partecipante alla bacheca: in caso di errore di accesso agli oggetti, controlla l’abilitazione all’apprendimento sociale, il pubblico della bacheca, l’iscrizione alla bacheca privata e il proprietario effettivo dei contenuti nell’interfaccia utente.
4. Se l’errore è un problema relativo al formato di token o al token scaduto, correggi l’autorizzazione nell’integrazione. Un Autore o un moderatore di bacheche non può riparare un token o ignorare la proprietà del contenuto.

<a id="error-page"></a>

### 400: limite di pagine superato

**Informazioni restituite:** `source.info` può contenere 10.

1. Sviluppatore: imposta la pagina [limit] su un valore positivo non superiore a 10 e avvia nuovamente la sequenza di pagine prevista.
2. Mantieni gli stessi filtri, ordina e include seguendo la sequenza. Non spostare un elenco di offset sul paging del cursore.
3. Nessuna impostazione dell’interfaccia utente amministratore o autore modifica un valore di pagina non valido. Questa correzione è di proprietà dell’integrazione.

<a id="error-format"></a>

### 400: richiesta non valida. Verifica URL, parametri e intestazioni

**Informazioni restituite:** la richiesta può avere un valore di pagina, un valore di query, un formato ID o una combinazione non valida.

1. Sviluppatore: controllare il metodo esatto, il percorso /primeapi/v2, l&#39;ortografia dei parametri e i valori consentiti nella tabella delle operazioni. Utilizzare gli ID stringa restituiti dall&#39;endpoint di individuazione appropriato.
2. Rimuovere i parametri di query non supportati e correggere i valori di pagina negativi. Mantenete invariati il percorso principale e i filtri richiesti.
3. In caso di problemi nel record di destinazione, chiedi all’Amministratore o al partecipante alla bacheca di controllare la bacheca/il contenuto in Apprendimento sociale. Per un problema di formattazione non esiste una correzione dell’interfaccia utente per Amministratori o Autori; l’integrazione deve correggere la richiesta.

<a id="error-self"></a>

### 400: Mancata corrispondenza utente

**Informazioni restituite:** l&#39;utente nella variabile di percorso non corrisponde all&#39;utente corrente

1. Sviluppatore: chiama `GET /user` utilizzando lo stesso token Allievo e copia `data.id`.
2. Utilizza l&#39;ID in `GET /socialProfiles/{id}/followed`. Non utilizzare l’ID di un’altra persona o un ID ottenuto da un account o token diverso.
3. Amministratore di integrazione: correggi il contesto di autorizzazione se l’applicazione agisce come Allievo errato. Un ruolo dell’interfaccia utente Amministratore o Autore non esegue l’override della regola di sola lettura.

<a id="error-object"></a>

### 400: oggetto inesistente

**Informazioni restituite:** il codice può essere OBJECT_DOESNT_EXIST; `source.info` identifica l&#39;oggetto o il valore non disponibile.

1. Sviluppatore: recupera nuovamente l’ID dall’endpoint di individuazione per quel tipo di risorsa, nello stesso account e nella stessa area geografica.
2. Amministratore o partecipante alla bacheca: verifica che la bacheca, il contenuto, l’abilità o l’utente previsti siano presenti e accessibili nell’interfaccia utente applicabile. Per le abilità, l’Amministratore controlla la definizione di abilità attiva.
3. Per un profilo social, distingue l&#39;utente dell&#39;account da un utente con statistiche social. Verifica il profilo di Apprendimento sociale dell’Allievo invece di presumere che ogni record `GET /users` garantisca una risposta al profilo sociale.
4. Non creare o eliminare un utente per correggere un ID errato e non considerare ogni 400 o 401 come prova che un oggetto è stato eliminato.

<a id="error-body"></a>

### 400: Oggetto dati mancante / campo mancante / tipo di campo non corretto

**Informazioni restituite:** Il titolo della risposta identifica un wrapper dati, un campo o un tipo non corretto. Alcuni corpi non corretti generano un errore generico. Controlla i dati immessi.

1. Sviluppatore: inizia con l&#39;esempio JSON separato dell&#39;operazione. Le scritture delle risorse utilizzano un oggetto dati; le scritture di appartenenza utilizzano una matrice di dati di identificatori utente.
2. Utilizza stringhe JSON per gli ID e il tipo specificato. Mantieni gli attributi richiesti e imposta un ID corpo PATCH in modo che corrisponda al percorso. Utilizza booleani JSON solo per campi booleani; isPinned è una stringa.
3. Non incollare un oggetto risposta contenente contatori e date come corpo di scrittura. Correggere la sintassi JSON e il tipo di contenuto.
4. Nessuna azione dell’interfaccia utente di amministrazione o autore corregge il formato JSON errato o una mancata corrispondenza del tipo; la correzione è di proprietà dell’integrazione.

<a id="error-query-values"></a>

### 400: tipo di campo non corretto

**Informazioni restituite:** `source.info` può assegnare un nome a un parametro di query e ai relativi valori consentiti.

1. Sviluppatore: utilizza uno dei valori consentiti esatti nella tabella dei parametri, incluso case.
2. Per i voti, inviare esplicitamente Action=UP o Action=DOWN. Per le statistiche social, utilizza allTime, 7, 14 o 30 per filter.window.
3. Nessuna impostazione dell’interfaccia utente per Amministratori o Autori modifica un errore di formato della query; correggilo nell’integrazione.

<a id="error-ids"></a>

### 400: richiesta non valida. Verifica URL, parametri e intestazioni

**Informazioni restituite:** Il numero massimo di ID che è possibile passare alla volta è 10

1. Sviluppatore: suddivide la query degli ID in elenchi di un massimo di 10 ID separati da virgole. Utilizza l&#39;elenco delle risorse supportate nell&#39;elemento padre corretto.
2. Mantieni gli ID come stringhe restituite e mantieni l’account, l’area geografica, i filtri e le autorizzazioni. Non presumere che una pagina senza inclusione più grande aumenti il limite dell’ID.
3. Nessuna azione dell’interfaccia utente di Amministratore o Autore modifica una query di dimensioni eccessive. L’integrazione deve ridurre il batch.

<a id="error-board-body"></a>

### 400: campi della richiesta della bacheca

**Informazioni restituite:** i titoli includono una richiesta non valida. Verifica URL, parametri e intestazioni, valore di campo errato e Campo mancante. Esempi di `source.info`: tipo di visibilità non riconosciuto. Il nome non può essere lasciato vuoto. ID bacheca non corrispondente.

1. Sviluppatore: include un nome non vuoto e una visibilità riconosciuta (PUBLIC, PRIVATE o RESTRICTED). In PATCH, includi `data.id` corrispondente al percorso.
2. Per la creazione, ometti `data.id` e fornisci un elenco di collegamenti di abilità non vuoto utilizzando ID di abilità numerici attivi da `GET /skills`.
3. Amministratore: controlla le abilità selezionate e le autorizzazioni per la creazione della bacheca in Impostazioni di Apprendimento sociale. Un ente valido non concede l&#39;autorizzazione di gestione del consiglio di amministrazione.
4. Non inviare state=DELETED o state=RETIRED come modifica della bacheca. Utilizzare l’operazione di DELETE documentata per l’eliminazione; un Autore non può ignorare un errore di proprietà o di accesso.

<a id="error-board-create"></a>

### 400: Creazione di consigli di amministrazione e associazione di competenze

**Informazioni restituite:** alcuni esempi includono la competenza che deve essere associata alla bacheca, gli ID di abilità non validi e una risposta di tipo Oggetto-abilità non disponibile.

1. Sviluppatore: legge `GET /boards` con filter.createdBy impostato sull&#39;ID chiamante da `GET /user` e sort=-dateCreated. Prima di riprovare, verifica se la bacheca corrisponde alla creazione prevista.
2. Amministratore o partecipante alla bacheca: controlla le bacheche recenti in Apprendimento sociale e conferma se una bacheca è stata creata senza l’associazione di abilità prevista.
3. Sviluppatore e amministratore: recupera gli ID di definizione delle abilità attivi da `GET /skills` e correggi il collegamento delle abilità. Non utilizzare ID di livello di abilità composti.
4. Se la bacheca prevista esiste, utilizzarne l’ID restituito in un PATCH autorizzato con nome, visibilità e l’elenco di abilità valido previsto. Non inviare ciecamente un altro POST.

<a id="error-board-missing"></a>

### 400/401: scheda non disponibile

**Informazioni restituite:** Impossibile trovare una bacheca per un&#39;azione attiva:<id>; un controllo dettagliato/di accesso può restituire Accesso non autorizzato.

1. Sviluppatore: recupera nuovamente l&#39;ID della bacheca da `GET /boards` nello stesso account e contesto Allievo. Non utilizzare un ID scelta rapida da tastiera o un ID postale.
2. Amministratore o partecipante alla bacheca: controlla lo stato e il pubblico correnti della bacheca in Apprendimento sociale. Per una bacheca privata, controlla l’iscrizione effettiva del chiamante.
3. Utilizzare l&#39;operazione appropriata per lo stato e l&#39;autorizzazione. Una voce di elenco mancante o un errore di autorizzazione da soli non è una prova dell&#39;eliminazione.
4. Un ruolo Autore o un token admin-context non ignora queste operazioni relative al contesto dell’Allievo.

<a id="error-members"></a>

### 400: corpo identificatore utente della scheda

**Informazioni restituite:** Gli esempi includono oggetto dati mancante, elenco dati previsto e tipo o ID mancante. Controlla i dati immessi.

1. Sviluppatore: specifica una matrice di dati le cui voci contengono ciascuna type=user e un ID stringa. Non incollare una risorsa della bacheca o identificatori di userGroup.
2. Ottenere gli ID utente da `GET /users` o `GET /users/{id}` nell&#39;account previsto e correggere i tipi di identificatore mancanti o errati.
3. Amministratore o partecipante alla bacheca: controlla la bacheca selezionata e le persone in Apprendimento sociale. Per le aggiunte degli utenti, scegli la bacheca PRIVATA prevista, non una bacheca pubblica o limitata.
4. L’integrazione possiede la formattazione JSON. Le modifiche dell’interfaccia utente per Amministratori/Autori non possono ripristinare un array di dati con formato non valido.

<a id="error-member-visibility"></a>

### 400: impossibile aggiungere utenti a questo tipo di bacheca

**Informazioni restituite:** utenti non possono essere aggiunti perché la visibilità della bacheca è pubblica oppure gli utenti non possono essere aggiunti perché la visibilità della bacheca è limitata

1. Sviluppatore: leggi `GET /boards/{id}` e controlla `data.attributes.visibility`. `POST /boards/{id}/users` è per l&#39;iscrizione utente alla bacheca privata.
2. Amministratore o partecipante alla bacheca: conferma che una bacheca privata è il limite del pubblico previsto. Non modificare la visibilità solo per evitare errori senza approvazione.
3. Utilizzare `POST /boards/{id}/moderators` per un&#39;aggiunta di moderatori consentita o per il flusso di lavoro dell&#39;interfaccia utente amministrativa per i gruppi di utenti della bacheca privata. Non creare un corpo di appartenenza al gruppo per questa API.

<a id="error-delete"></a>

### 400: eliminazione non riuscita. Controllare gli input.

**Informazioni restituite:** una destinazione già eliminata o uno stato di rimozione non valido può produrre un dettaglio non trovato specifico per l&#39;oggetto.

1. Sviluppatore: leggi l’oggetto o il suo elenco principale supportato prima di un altro tentativo di eliminazione/rimozione. Utilizzare l&#39;ID restituito per il tipo di risorsa specifico.
2. Amministratore o partecipante al contenuto: controlla la destinazione in Apprendimento sociale e conferma lo stato corrente e la proprietà.
3. Se l&#39;azione desiderata è già stata completata, eseguire la riconciliazione dello stato dell&#39;applicazione anziché eliminarla ripetutamente. Se l’autorizzazione non è riuscita, utilizza il proprietario del contenuto autorizzato o il flusso di lavoro della bacheca; un Autore non può sovrascriverlo.

<a id="error-include"></a>

### 400: percorso di inclusione non valido

**Informazioni restituite:** Titolo di lettura nativo: richiesta non valida. Controllare URL, parametri e intestazioni; `source.info`: percorso modello non valido:: `<path>`. Titoli di ricerca bacheca-utente: il percorso modello non esiste o il percorso modello è troppo lungo. Gli elenchi delle bacheche `moderators` e `users` costituiscono un&#39;eccezione: un `include` non valido in queste due operazioni restituisce 200 con una matrice `data` vuota anziché questo errore.

1. Sviluppatore: torna alla richiesta pulita dell&#39;operazione, quindi aggiungi una relazione elencata come createdBy, skills, parent o model. Non inserire dati, relazioni, elementi inclusi, attributi o un ID in un percorso di inclusione.
2. Per la ricerca utente/bacheca, utilizza un percorso separato da punti per richiesta e non più di sette segmenti. Non combinare le espansioni con virgole.
3. Mantieni la pagina [limit] a un valore pari o inferiore a 10 e mantieni gli stessi filtri, ordinamento e contesto dell&#39;account durante la lettura delle pagine.
4. Amministratore o partecipante al contenuto: se una relazione valida viene risolta senza un oggetto completo, controlla l&#39;accesso e l&#39;oggetto sottostante nell&#39;interfaccia utente. Le autorizzazioni non rendono valido un percorso non valido e non esiste una correzione dell&#39;interfaccia utente di amministratore o autore per un inclusione errata.

<a id="error-post-access"></a>

### 400/401: post o scheda madre non disponibile

**Informazioni restituite:** Esempi includono Post non trovato per la risorsa specificata, Bacheca non trovata per la risorsa specificata e Accesso non autorizzato.

1. Sviluppatore: ottieni l&#39;ID del post da `GET /boards/{id}/posts` o `GET /posts` nello stesso contesto Allievo/account. Conserva l&#39;ID della bacheca da `relationships.parent.data` invece di dividere l&#39;ID del post.
2. Amministratore o partecipante ai contenuti: controlla i post e la bacheca principale in Apprendimento sociale. Verifica il loro stato corrente e il pubblico della bacheca del chiamante o l&#39;iscrizione privata.
3. Usa un post attivo per i flussi di lavoro di voto, creazione di report, creazione di commenti e content PATCH. Una singola lettura post-dettaglio può restituire contenuto attivo, bozza o ritirato se accessibile, ma non è l&#39;operazione di inserimento post eliminato.
4. Se il problema è l’accesso o la proprietà del contenuto, utilizza il flusso di lavoro del partecipante autorizzato. Un autore o un token nel contesto di amministrazione non può sostituire la proprietà del contenuto nel contesto dell’Allievo.

<a id="error-content-id"></a>

### 400: ID scrittura contenuto

**Informazioni restituite:** Titolo creazione: richiesta non valida. Controllare URL, parametri e intestazioni, con ID non devono essere compilati durante la creazione della risorsa. Titoli PATCH: valore di campo mancante o non corretto, con ID non trovato nel payload della richiesta o ID non corrispondente nel payload della richiesta.

1. Sviluppatore: ometti `data.id` durante la creazione di un post, commento o risposta. Utilizzare l&#39;ID padre nell&#39;URI.
2. Per PATCH, copiare `data.id` restituito dalla destinazione sia nel percorso che nel corpo, mantenendo type=post, comment o reply come appropriato.
3. Non sostituire un ID padre, un altro tipo di risorsa o un ID di un account diverso. Un elemento principale del corpo non sostituisce l&#39;elemento principale del tracciato.
4. Nessuna azione dell’interfaccia utente amministratore o autore corregge una mancata corrispondenza di percorso/ID corpo. Correggi la richiesta di integrazione.

<a id="error-post-state"></a>

### 400: stato o tipo di registrazione

**Informazioni restituite:** Titolo: richiesta non valida. Controllare URL, parametri e intestazioni. Esempi di `source.info`: gli stati consentiti sono::ACTIVE o il dettaglio allowed-postTypes.

1. Sviluppatore: utilizza ACTIVE quando fornisci lo stato per un post-scrittura. Utilizzare postingType DEFAULT, QUESTION o POLL.
2. Non utilizzare PATCH state=DELETED come richiesta di eliminazione. Utilizzare `DELETE /posts/{id}`.
3. Per un sondaggio, includi la stringa JSON otherData richiesta con le opzioni. Per il testo normale o una domanda, utilizza esplicitamente il valore previsto postingType.
4. Amministratore o partecipante al contenuto: controlla le impostazioni della bacheca e della cura per i problemi di pubblicazione. L’integrazione deve comunque correggere valori di stato/tipo non validi. Un ruolo Autore non può ignorare un errore di convalida del corpo.

<a id="error-poll-body"></a>

### 400: corpo delle opzioni di sondaggio

**Informazioni restituite:** otherData è obbligatorio quando il tipo di post è POLL

1. Sviluppatore: specifica otherData come stringa JSON contenente la matrice delle opzioni di polling, non come matrice JSON non racchiusa tra virgolette negli attributi.
2. Utilizzare l&#39;esempio di creazione del sondaggio e mantenere gli identificatori di opzioni numeriche all&#39;interno della rappresentazione delle opzioni. Dopo aver creato il post, rileggetelo e utilizzate le opzioni restituite per la votazione.
3. Il proprietario del contenuto controlla la domanda e le opzioni desiderate nell’interfaccia utente di Apprendimento sociale. Nessuna modifica dell’interfaccia utente amministratore o autore corregge un payload JSON digitato in modo errato.

<a id="error-poll-option"></a>

### 400: oggetto inesistente

**Informazioni restituite:** opzione selezionata non trovata

1. Sviluppatore: `GET /posts/{id}` e verifica postingType=POLL e le opzioni codificate in `attributes.otherData`.
2. Utilizzare l&#39;ID di un&#39;opzione restituita per il polling esatto nella query optionId. Non utilizzare un ID post, un ID voto o un’opzione di un altro sondaggio.
3. Proprietario del contenuto o partecipante alla bacheca: verifica che il sondaggio desiderato sia presente e accessibile in Apprendimento sociale. Lo stesso errore può verificarsi quando la destinazione non è un sondaggio utilizzabile, quindi ricontrolla il post invece di presumere che solo l&#39;opzione sia sbagliata.
4. Non cercare di votare tramite un PATCH myPoll corpo. Utilizzare l&#39;operazione No-body pollvote.

<a id="error-no-vote"></a>

### 400: eliminazione non riuscita. Controllare gli input.

**Informazioni restituite:** Esempi: il post non è ancora stato votato, il commento non è ancora stato votato, la risposta non è ancora stata votata.

1. Sviluppatore: leggi la destinazione prevista con lo stesso token Allievo e riconcilia l’azione di voto registrata da quell’Allievo.
2. Invia azione=SU o azione=GIÙ esplicitamente per il voto che intendi rimuovere. Non copiare in modo cieco un indicatore di stato del voto restituito nella query di comando.
3. Allievo o partecipante al contenuto: controlla la destinazione selezionata e l’orientamento del voto nell’interfaccia utente di Apprendimento sociale. Il voto di un altro utente non stabilisce che l’Allievo può rimuovere un voto.
4. Se non è necessaria alcuna rimozione, aggiorna lo stato dell’applicazione invece di ritentare DELETE. I privilegi dell’interfaccia utente di amministratore/autore non sostituiscono l’azione di voto del chiamante.

<a id="error-profanity"></a>

### 403: BAD_WORD_FOUND

**Informazioni restituite:** parola non accettabile specificata nella richiesta

1. Proprietario del contenuto: controlla il testo inviato o il testo RTF e sostituisci la formulazione non accettabile. Mantenere il contesto di discussione desiderato.
2. Sviluppatore: invia il corpo del contenuto corretto con l&#39;ID e il tipo di destinazione corretti. Non ritentare il corpo non modificato o tentare di evitare il controllo con un ruolo diverso.
3. Amministratore o partecipante al contenuto: controlla il criterio di contenuto di Apprendimento sociale applicabile nel flusso di lavoro dell’interfaccia utente. Un Autore non può ignorare questo rifiuto o modificare il contenuto di un’altra persona tramite un PATCH Allievo.

<a id="error-comment-access"></a>

### 400/401: commento o contesto padre non disponibile

**Informazioni restituite:** Esempi: l&#39;ID commento specificato non è accessibile all&#39;utente, l&#39;ID post specificato non è accessibile all&#39;utente, l&#39;ID commento non valido e i dettagli dell&#39;oggetto padre non trovato.

1. Sviluppatore: recupera un ID commento da `GET /posts/{id}/comments` e conserva l&#39;ID post dal collegamento principale. Non utilizzare un ID di risposta come ID commento.
2. Amministratore o partecipante ai contenuti: controlla i post, i commenti e la bacheca principale in Apprendimento sociale. Verifica lo stato corrente e l’accesso alla bacheca dell’Allievo previsto.
3. Usa un commento attivo in un contesto post/bacheca attivo per azioni di commento e creazione di risposte. Per Content PATCH, utilizza il token Allievo del proprietario del commento; per una modifica dell’indicatore di risposta, utilizza il token Allievo del proprietario del post della domanda.
4. Un errore oggetto mancante/inaccessibile non viene corretto passando a un token admin-context. Gli Autori non possono sostituire la proprietà dei contenuti di un altro Allievo.

<a id="error-answer"></a>

### 400 / 401: Indicatore di risposta alla domanda

**Informazioni restituite:** Titolo: richiesta non valida. Controllare URL, parametri e intestazioni, con Post non è del tipo DOMANDA (400); Accesso non autorizzato (401) per proprietà insufficiente.

1. Sviluppatore: GET il post principale e conferma `attributes.postingType`=DOMANDA. Ottieni l’ID del commento dall’elenco dei commenti di quel post.
2. Proprietario post: utilizza il token dell’Allievo per il proprietario effettivo del post della domanda, identificato da `relationships.createdBy.data` nel post letto. Non sostituire il proprietario con un moderatore o un amministratore della bacheca.
3. Invia un PATCH di commenti con `data.id`, type=comment corrispondente e il valore booleano isCorrectAnswer. Se il chiamante non è il proprietario del commento, inviare solo la modifica prevista dell&#39;indicatore di risposta anziché le modifiche del contenuto.
4. Confermare che il commento restituito sia CorrectAnswer e che il post restituito sia Answered. Un ruolo dell&#39;interfaccia utente Autore non può ignorare questi controlli di proprietà/tipo.

<a id="error-resource-data"></a>

### 400: campo mancante

**Informazioni restituite:** campo dati vuoto nella risorsa

1. Sviluppatore: quando la creazione di un commento/risposta include `attributes.resource`, fornire una stringa resource.data non vuota e i campi delle risorse tipizzate previsti. Non inviare un oggetto vuoto come allegato.
2. Utilizza un valore di risorsa valido per l’account di prova e il flusso di lavoro di caricamento/contenuto supportato. Conserva gli URL fittizi fuori da una scrittura dinamica.
3. Proprietario del contenuto o partecipante alla bacheca: verifica che l’allegato o il contenuto previsto sia disponibile nell’interfaccia utente di Apprendimento sociale.
4. L’integrazione deve correggere il valore dei dati mancanti. Una modifica dell’interfaccia utente di amministratore o autore non corregge il corpo JSON.

<a id="error-json-format"></a>

### 400: formato non valido fornito per gli attributi/corpo, controlla il payload di input

**Informazioni restituite:** formato JSON non valido, corpo illeggibile o formattazione dei campi non corretta.

1. Sviluppatore: inizia dall’esempio JSON separato dell’operazione e dai tipi di campo virgolette di spunta, virgole, parentesi graffe.
2. Invia il tipo di supporto JSON documentato. Mantieni gli ID come stringhe, i booleani come booleani solo dove specificato e viene bloccato come stringa.
3. Verificare che un PATCH `data.id` corrisponda al percorso e che il tipo di risorsa sia corretto.
4. Nessuna operazione dell’interfaccia utente amministratore o autore corregge il formato JSON non valido; questa correzione è di proprietà dell’integrazione.

<a id="error-reply-access"></a>

### 400/401: risposta o contesto padre non disponibile

**Informazioni restituite:** Esempi includono CommentId specificato non accessibile all&#39;utente, commentId non valido e dettagli dell&#39;oggetto padre non trovato in un contesto di risposta.

1. Sviluppatore: ottieni l&#39;ID risposta da `GET /comments/{id}/replies`. Ottiene l’ID del commento principale dal collegamento principale della risposta o dall’elenco dei commenti del post selezionato. Non utilizzare un ID commento come ID risposta.
2. Amministratore o partecipante ai contenuti: controlla la risposta, il commento dell’utente principale, il post e la bacheca in Apprendimento sociale. Conferma l’accesso dell’Allievo previsto e il contesto principale corrente.
3. Per il PATCH del contenuto della risposta, utilizza il token Allievo del proprietario della risposta. Per la creazione, utilizzate un commento principale attivo in un contesto di post/bacheca disponibile.
4. Un messaggio di errore può citare CommentId per un percorso di risposta; ricontrollare il tipo esatto di risorsa e gli ID padre. Gli autori e i token del contesto di amministrazione non sostituiscono la verifica del proprietario della risposta.

<a id="error-media"></a>

### 400: tipi di supporto non supportati

**Informazioni restituite:** Il tipo di supporto di richiesta/risposta supportato non corrisponde alle intestazioni della richiesta.

1. Sviluppatore: send Accept: application/vnd.api+json;charset=UTF-8 per queste operazioni.
2. Per una scrittura JSON-body, invia anche Content-Type: application/vnd.api+json;charset=UTF-8 e JSON valido. Non aggiungere un corpo non documentato a un’azione non-corpo.
3. Confermare il metodo e l&#39;endpoint regionale /primeapi/v2. Inspect la risposta effettiva, invece di assumere che ogni problema di tipo multimediale abbia lo stato 406.
4. Nessuna impostazione dell’interfaccia utente per Amministratori o Autori corregge un errore di intestazione di richiesta. Questa correzione è di proprietà dell’integrazione.

<a id="workflows"></a>

## Flussi di lavoro e domande frequenti

### Creare un thread social connesso

1. Ottenere il token del contesto dell’Allievo desiderato e chiamare `GET /user` per confermare l’ID chiamante.
2. Leggi il profilo social dell’Allievo o l’elenco seguente quando l’applicazione richiede tali visualizzazioni. Queste letture non sono un prerequisito obbligatorio per ogni azione della bacheca.
3. Individua le bacheche attive con `GET /boards` utilizzando uno stato e un ordinamento espliciti. Prima di presentare le azioni di scrittura, controlla la visibilità e la registrazione della bacheca selezionata.
4. Leggi `GET /boards/{id}/posts` con sort=-dateCreated esplicito e filter.state=ACTIVE. Utilizza gli ID dei post restituiti.
5. Leggi `GET /posts/{id}/comments`, quindi `GET /comments/{id}/replies` utilizzando gli ID dei commenti restituiti. Utilizzate il concatenamento principale per mantenere l&#39;intero filetto.
6. Crea contenuti con il corpo POST minimo per il livello scelto. Leggere l&#39;oggetto risultante con l&#39;ID restituito.
7. Continua a modificare i contenuti, a contrassegnare le risposte alle domande, a votare, a selezionare i sondaggi, ai preferiti e a creare report come operazioni distinte con le proprie sovvenzioni e i proprietari.

### Creazione e ripristino di una bacheca

1. Amministratore: conferma l’apprendimento sociale, le autorizzazioni per la creazione di bacheche, le impostazioni per il pubblico e le abilità attive.
2. Sviluppatore: ottieni l&#39;ID chiamante da `GET /user` e gli ID definizione abilità da `GET /skills`. Usa nome, visibilità e un collegamento di abilità valido non vuoto in `POST /boards`; ometti `data.id`.
3. Al termine, conserva l’ID della bacheca restituito e rileggilo per verificare gli attributi e le abilità.
4. Dopo un errore o un timeout, controlla le bacheche recenti create dal chiamante prima di ripetere POST. Una bacheca può esistere senza l’associazione di abilità prevista.
5. Se la bacheca prevista esiste, utilizza un PATCH consentito con ID, nome, visibilità e elenco di abilità corrispondenti. Leggetelo di nuovo e confermate il set di associazioni.
6. Non modificare il pubblico o eliminare una bacheca parzialmente creata senza il flusso di lavoro approvato di proprietario/amministratore della bacheca.

### Gestire un gruppo di destinatari privato

1. Seleziona una bacheca PRIVATA e conferma che all’Allievo è consentito gestire l’iscrizione prevista.
2. Ottieni singoli ID utente da `GET /users` o `GET /users/{id}`; non passare identificatori userGroup.
3. Inviare l&#39;array di dati a `POST /boards/{id}/users` e si prevede un 204 senza corpo.
4. Con `learner:read`, confermare l&#39;iscrizione UTENTE tramite `GET /boards/{id}/users`. Controlla l&#39;elenco dei moderatori separatamente.
5. Utilizza il flusso di lavoro dell’interfaccia utente amministrativa per la condivisione di gruppi di utenti con scheda privata. Una matrice di dati di appartenenza vuota non è un test di esistenza o di autorizzazione.

### Contrassegnare e deselezionare una risposta alla domanda

1. Leggi un post di domande e conserva l&#39;ID utente del post-proprietario dal collegamento createdBy.
2. Leggi i commenti di quel post e seleziona l&#39;ID del commento restituito.
3. Utilizzare il contesto `learner:read` e `learner:write` del proprietario del post della domanda per un PATCH di commenti con isCorrectAnswer=true o false.
4. Se il proprietario del post non è il proprietario del commento, mantieni la richiesta alla modifica del marcatore di risposta; gli altri campi di contenuto non vengono modificati in tale contesto.
5. Leggi il commento isCorrectAnswer e il post isAnswered. Non sostituire lo stato di amministratore o moderatore della bacheca per il post-proprietario.

### Invia una selezione sondaggio

1. Creare il post POLL con una matrice di opzioni otherData a valori di stringa oppure leggere un poll accessibile esistente.
2. `GET /posts/{id}` e utilizzare un&#39;opzione effettivamente restituita per il sondaggio.
3. Invia `POST /posts/{id}/pollvote?optionId=<actual-option-id>` senza corpo e `learner:write`.
4. Con `learner:read`, rileggi myPoll.optionId dove restituito. I voti su/giù sono separati dalle selezioni dei sondaggi; PATCH myPoll non è l&#39;operazione di selezione.

### Risoluzione dei problemi relativi a una vista vuota o parziale

1. Amministratore di integrazione: conferma l’autorizzazione dell’Allievo, le concessioni, l’area dell’account e l’ID chiamante effettivo.
2. Sviluppatore: controlla il tipo esatto di risorsa e l&#39;endpoint di individuazione ID; non combinare gli ID di bacheca, post, commento e risposta.
3. Amministratore o partecipante alla bacheca: controlla l’abilitazione all’apprendimento sociale, l’ambito/il pubblico, lo stato della bacheca e l’iscrizione privata nell’interfaccia utente.
4. Sviluppatore: utilizza uno stato, un ordinamento e una categoria di feed espliciti. Le bacheche personali/bacheche preferite sono visualizzazioni attive; omettendo /post bacheca.categoria viene selezionato il ramo delle bacheche personali.
5. Inspect linkage e incluso separatamente. Una relazione mancante o un&#39;espansione parziale non è la prova che un oggetto è stato eliminato.
6. Utilizzare la procedura di errore ordinata collegata. Correggere i formati di richiesta nell’integrazione; non cercare di correggere gli errori token o JSON tramite un ruolo dell’interfaccia utente per autori.

### Domande frequenti

**Un token di amministratore può chiamare queste operazioni di Apprendimento sociale?**
N. Tutti e 46 sono operazioni relative al contesto dell’Allievo. Le borse di studio per Amministratori non sono un superset di borse di studio per Allievi. I poteri dell’interfaccia utente amministrativa e il contesto OAuth dell’applicazione sono controlli diversi.

**I follower e i follower sono intercambiabili?**
N. /follow elenca le persone seguite dall&#39;utente autenticato ed è di sola lettura. /followers elenca le persone che seguono il percorso utente. Utilizzare queste istruzioni anche quando una breve descrizione di riferimento è diversa.

**È possibile utilizzare una dimensione di pagina pari a 100 senza includere?**
N. Il numero massimo di pagine normale per queste operazioni è 10, con o senza inclusione. Non trasferire i limiti di pagina da un’altra famiglia API.

**Ogni POST prende un corpo?**
N. Segui, preferito dalla bacheca, resoconto della bacheca, visualizzazioni della bacheca, selezione dei sondaggi e voti su/giù sono azioni non-body POST. Le operazioni di creazione delle risorse, creazione di contenuti, appartenenza e PATCH hanno i corpi separati mostrati nelle rispettive sezioni.

**Ogni scrittura riuscita restituisce JSON?**
N. Le aggiunte di eliminazioni e iscrizioni/moderatori possono restituire 204 senza un corpo. I voti tornano senza corpo a 200. Report di contenuto e successivo ritorno 201 senza corpo. Anche la rimozione preferita utilizza 201. Controllare lo stato specifico dell&#39;operazione.

**È possibile assegnare PATCH a una bacheca senza il nome e la visibilità?**
N. Invia un nome non vuoto, la visibilità riconosciuta e un ID corpo corrispondente al percorso. L’omissione di una relazione di abilità mantiene le associazioni di abilità correnti; un elenco valido fornito sostituisce il set.

**Perché un PATCH post ha rimosso il testo?**
Il testo inserito omesso può diventare una stringa vuota. Leggi il post corrente e invia il testo o il richText desiderato prima di modificare un altro attributo supportato.

**È possibile eliminare un commento o rispondere impostando lo stato in PATCH?**
N. Le relative mappature di scrittura dei contenuti non vengono applicate come modifica del ciclo di vita. Utilizzare l&#39;operazione DELETE documentata con l&#39;ID risorsa e il contesto consentiti corretti.

**Perché un utente menzionato in è incluso in una risposta pulita?**
Gli utenti delle menzioni possono essere aggiunti automaticamente. Considera incluse come risorse correlate e abbina per tipo e ID; non presumere che una richiesta pulita sia sempre priva di dati inclusi. Il collegamento Request userMentions da solo non stabilisce una scrittura di menzione/notifica garantita.

**La bacheca è convalidata da un elenco di utenti o moderatori vuoto?**
N. Queste letture dell&#39;elenco possono restituire 200 vuote quando non vengono trovate righe di appartenenza corrispondenti, inclusa una bacheca inesistente. Leggi e controlla la bacheca separatamente.

**Un risultato del profilo social sostituisce`GET /users?`**
No. Un utente potrebbe non disporre di un record di statistiche social e il percorso di classificazione social è diverso dalla classifica con ambito dell’interfaccia utente. Utilizzare le API utente per l&#39;individuazione degli utenti e il profilo social per la visualizzazione delle statistiche social appropriata.

**È possibile memorizzare un cursore come checkpoint di sincronizzazione permanente?**
N. Utilizzalo solo come continuazione per lo stesso contesto di richiesta. Non è un punto di controllo durevole o un feed esatto una volta.

**Perché un errore non contiene il nome simbolico previsto?**
Gli errori gestiti possono fornire un titolo leggibile dall&#39;utente e `source.info`; il codice e l&#39;ID errore non vengono restituiti in modo uniforme. Utilizzare lo stato HTTP e i campi disponibili. Gli errori oggetto non trovato possono essere 400 e gli errori di accesso possono essere 401; non presupporre che ogni caso oggetto mancante sia 404.

**Chi corregge un problema di token, corpo non valido o proprietà?**
L’Amministratore di integrazione gestisce le concessioni di applicazioni e le autorizzazioni e lo sviluppatore corregge le intestazioni, i JSON e gli ID. Il proprietario effettivo del contenuto esegue una modifica solo del proprietario. Un ruolo Autore non corregge un token né sostituisce la proprietà.

<a id="resources"></a>

## Risorse aggiuntive

- [Manuale per sviluppatori](https://experienceleague.adobe.com/it/docs/learning-manager/using/integration/developer-manual)
- [Impostazioni e moderazione di Apprendimento sociale per Amministratori](https://experienceleague.adobe.com/it/docs/learning-manager/using/admin/social-learning-configurations-as-an-admin)
- [Esperienza Allievo in Apprendimento sociale](https://experienceleague.adobe.com/it/docs/learning-manager/using/learner/social-learning-web-user)
- [Scegli il riferimento API dell’area account](#api-reference)
