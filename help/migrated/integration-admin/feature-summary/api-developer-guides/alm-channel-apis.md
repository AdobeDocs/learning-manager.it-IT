---
title: Adobe Learning Manager Channel APIs - Guida per gli sviluppatori
description: Inserimento nelle applicazioni di video esclusivi, abbonamenti ai canali e discussioni con gli allievi.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: channel
guide_version: v3
endpoint_count: 12
http_methods:
  - GET
  - POST
  - DELETE
source-git-commit: 84528e55d88f3f8f69b4aa1bfe46d792fb261a08
workflow-type: tm+mt
source-wordcount: '11693'
ht-degree: 2%
---

# API del canale Adobe Learning Manager

**URL della richiesta regionale:** Gli esempi di richiesta in questa guida utilizzano l&#39;area geografica degli Stati Uniti. Conferma l’area geografica dell’account e utilizza gli URL di richiesta internazionali corrispondenti. Gli esempi sono stati testati in un conto di regione USA e non sono stati testati separatamente nelle altre regioni.

**Risposte e limiti applicabili a ogni operazione in questa guida**

- **Formato errore.** Una risposta di errore API contiene lo stato HTTP, un `title` in inglese e un messaggio `source.info` con i dettagli. Un campo `code` viene restituito solo per gli errori &quot;l&#39;oggetto non esiste&quot;. Corrispondenza sullo stato e `title`.
- **Errori imprevisti.** Un errore imprevisto sul lato server restituisce HTTP 400 con il titolo `Generic Error. Check your input.`
- **Token di accesso rifiutato.** Una richiesta con token di accesso non valido, scaduto o con ambito insufficiente viene rifiutata dal servizio di autorizzazione con HTTP 401 e il titolo `Execution Error` prima che raggiunga l&#39;API.
- **Troppe richieste.** Le frequenze di richiesta mostrate nel riferimento API sono etichette informative. La tariffa applicata è configurata da Adobe Learning Manager e può variare a seconda dell’account, dell’applicazione o dell’utente. Le operazioni che non dispongono di una tariffa propria possono condividere un budget di richiesta per ogni utente e metodo HTTP. Una richiesta oltre il limite è stata rifiutata con HTTP 429 e il corpo `{"message":"429 Too many requests"}`, che non segue il formato di errore precedente. La risposta include `Retry-After` (il numero di secondi di attesa), `x-rate-limit` (la frequenza configurata) e `x-burst` (la frammentazione configurata). Attendere `Retry-After`, quindi riprovare più lentamente e con una concorrenza minore.

Inserisci i contenuti video esclusivi della tua organizzazione in un’esperienza Allievo personalizzata. Utilizza le API dei canali per elencare i canali e le registrazioni disponibili, gestire gli abbonamenti e i Mi piace degli Allievi che hanno effettuato l’accesso, visualizzare le discussioni e registrare le visualizzazioni video.

Questa guida illustra le operazioni API a 12 canali. Sono tutte operazioni degli Allievi. Gli amministratori configurano i canali nell’interfaccia di Adobe Learning Manager; un token di amministrazione non fornisce l’accesso a questi endpoint.

**Prima di iniziare:** Registra l&#39;applicazione con le autorizzazioni dell&#39;Allievo richieste. Prima di utilizzare i dati degli allievi, sostituisci ogni identificatore di esempio con i valori dell’account e verifica abbonamenti, commenti, Mi piace e visualizza la registrazione in un account di prova.

[Apri il riferimento API Swagger per l’area dell’account](#test-in-the-swagger-api-reference).

## Sommario

1. [Ambito e mappa delle risorse](#scope-and-resource-map)
2. [Riferimento rapido e matrice dei ruoli](#quick-reference-and-role-matrix)
3. [Dipendenze di impostazione dell’amministratore, dell’autore e dell’integrazione](#admin-author-and-integration-setup-dependencies)
4. [Autenticazione, aree geografiche, privacy e sicurezza in scrittura](#authentication-regions-privacy-and-write-safety)
5. [Convenzioni, famiglie di payload, paginazione e limiti](#conventions-payload-families-pagination-and-limits)
6. [Riferimento a campo risorsa e relazione](#resource-field-and-relationship-reference)
7. [Endpoint 1: GET /channel](#endpoint-1)
8. [Endpoint 2: GET /canali/mi piace](#endpoint-2)
9. [Endpoint 3: GET /canali/visualizzato](#endpoint-3)
10. [Endpoint 4: GET /channel/{id}/comments](#endpoint-4)
11. [Endpoint 5: POST /channel/{id}/comments](#endpoint-5)
12. [Endpoint 6: GET /channel/{id}/postStats](#endpoint-6)
13. [Endpoint 7: GET /channel/{id}/recordings](#endpoint-7)
14. [Endpoint 8: POST /channel/{id}/subscription](#endpoint-8)
15. [Endpoint 9: DELETE /channel/{id}/subscription](#endpoint-9)
16. [Endpoint 10: POST /canali/{id}/upvote](#endpoint-10)
17. [Endpoint 11: DELETE /canali/{id}/upvote](#endpoint-11)
18. [Endpoint 12: POST /channel/{id}/view](#endpoint-12)
19. [Risoluzione degli errori](#troubleshoot-errors)
20. [Note importanti sull’utilizzo](#important-usage-notes)
21. [Creare flussi di lavoro comuni](#build-common-workflows)
22. [Risoluzione dei problemi e preparazione per l’avvio](#resolve-issues-and-prepare-for-launch)
23. [Domande frequenti](#faq)
24. [Risorse aggiuntive](#additional-resources)

Per le chiamate pulite, le chiavi JSON esatte e le successive letture di risorse correlate, vedere [Lettura delle informazioni correlate senza inclusione](#read-related-information-without-include).

## Ambito e mappa delle risorse

I canali introducono in Adobe Learning Manager contenuti di apprendimento informale basati su video da pagine Web aziendali e pagine di Confluence Cloud. Queste API forniscono all’Allievo connesso l’esperienza di navigazione e coinvolgimento. Non creano, modificano, sincronizzano, nascondono o eliminano le definizioni dei canali.

| Risorsa o flusso di lavoro | Operazioni | Ricezione o modifica dell&#39;applicazione |
| --- | --- | --- |
| Canali disponibili | GET /channel | Metadati dei canali, stato dell&#39;abbonamento, conteggio delle attività e risorse di registrazione fornite automaticamente |
| Registrazioni dei canali | GET /canali/{id}/registrazioni | Una pagina di metadati video e URL di riproduzione |
| Mi piace agli Allievi | GET /canali/mi piace; POST/DELETE /canali/{id}/upvote | Inserisci gli ID che piacciono al chiamante; aggiungi o rimuovi quelli del chiamante |
| Visualizzazioni Allievo | GET /channel/viewed; POST /channel/{id}/view | Registra timestamp di visualizzazione per il chiamante; invia un evento di visualizzazione |
| Videodiscussioni | GET/POST /channel/{id}/comments | Leggere una prima pagina di commenti o aggiungere un commento |
| Statistiche video | GET /channel/{id}/postStats | Conteggio Mi piace, Visualizza e Commenti, più stato Mi piace specifico del chiamante |
| Abbonamenti ai canali | POST/DELETE /channel/{id}/subscription | Sottoscrivi o annulla l’iscrizione del chiamante |

### Terminologia importante

- **Canale:** raccolta di video configurata dall&#39;amministratore. Il tipo di risorsa pubblica è `channel`.
- **Registrazione:** metadati di un video, rappresentati come `channelRecording`. L’ID della risorsa di registrazione, l’ID della registrazione di origine e l’ID del post social sono identificatori diversi.
- **Bacheca e post:** gli identificatori di discussione associati a un video del canale. Utilizza la bacheca e i post restituiti per tale registrazione quando richiedi commenti, statistiche, Mi piace o visualizzazioni.
- **Commento:** una voce di discussione rappresentata come `channelComment`. Un ID commento non è un ID post.
- **Abbonamento:** la scelta del chiamante di seguire un canale. Non si tratta di un&#39;iscrizione o di una modifica alla configurazione del canale.
- **Contesto Allievo:** il contesto effettivo del token di accesso. Se nell’interfaccia vengono mantenuti i ruoli Amministratore o Autore, il token di amministratore non viene trasformato in un token Allievo.

## Riferimento rapido e matrice dei ruoli

Tutti i percorsi seguenti sono relativi all&#39;host regionale dell&#39;account seguito da `/primeapi/v2`. I nomi e i percorsi fanno distinzione tra maiuscole e minuscole. Gli ambiti OAuth sono concessioni di applicazioni, non ruoli account.

| # | Funzionamento | Ambito Allievo | Disponibilità amministratore | Operazione completata | Corpo della richiesta |
| --- | --- | --- | --- | --- | --- |
| 1 | GET /channel | Allievo:read | Non supportato | 200 | Nessun corpo |
| 2 | GET /canali/mi piace | Allievo:read | Non supportato | 200 | Nessun corpo |
| 3 | GET /canali/visualizzato | Allievo:read | Non supportato | 200 | Nessun corpo |
| 4 | GET /canali/{id}/commenti | Allievo:read | Non supportato | 200 | Nessun corpo |
| 5 | POST /channel/{id}/comments | Allievo:write | Non supportato | 201 | JSON piatto con testo di primo livello |
| 6 | GET /channel/{id}/postStats | Allievo:read | Non supportato | 200 | Nessun corpo |
| 7 | GET /canali/{id}/registrazioni | Allievo:read | Non supportato | 200 | Nessun corpo |
| 8 | POST /channel/{id}/subscription | Allievo:write | Non supportato | 200 | Nessun corpo |
| 9 | DELETE /channel/{id}/subscription | Allievo:write | Non supportato | 200 | Nessun corpo |
| 10 | POST /canali/{id}/upvote | Allievo:write | Non supportato | 200 | Nessun corpo |
| 11 | DELETE /canali/{id}/upvote | Allievo:write | Non supportato | 200 | Nessun corpo |
| 12 | POST /channel/{id}/view | Allievo:write | Non supportato | 200 | Nessun corpo |

Il riferimento API mostra una frequenza di **15 richieste al minuto** per ogni operazione dell’Allievo. Questo valore è un’etichetta informativa, non il limite applicato (consulta la nota sui limiti delle richieste nella parte superiore di questa guida). Non esiste una frequenza amministratore applicabile per queste operazioni di amministrazione non supportate.

### Regole di accesso da tenere presenti

- Utilizzare `learner:read` per le sei operazioni di GET e `learner:write` per le sei operazioni che modificano il progetto. Un flusso di lavoro di scrittura e conferma richiede inoltre l&#39;accesso in lettura per la richiesta di conferma.
- Le iscrizioni, i Mi piace e gli elenchi di post visualizzati si riferiscono al chiamante corrente. Nessun parametro di destinazione `userId` consente a queste operazioni di agire per un altro Allievo.
- Un token di amministrazione non è un superset di un token di Allievo. Utilizza l’interfaccia Amministratore per la gestione dei canali e un token di contesto dell’Allievo per queste API.
- Un ID percorso canale non sostituisce i corrispondenti `boardId` e `postId` per un video. Ottenete tutti e tre dallo stesso flusso di lavoro di canale/registrazione.
- In questa famiglia non esiste alcuna operazione PATCH. Solo la creazione di commenti accetta un corpo JSON.

## Dipendenze di impostazione dell’amministratore, dell’autore e dell’integrazione

### Attivare e preparare i canali

La configurazione del canale è di proprietà dell&#39;**amministratore**.

1. Nell&#39;interfaccia Amministratore, seleziona **Impostazioni canali** e abilita la funzione Canale.
2. Nella scheda **Canali**, seleziona **Aggiungi canale**. Immetti il nome e la descrizione del canale, scegli **Pagina Web** o **Pagina di conversazione** e immetti l&#39;URL di origine.
3. Per il contenuto Confluence Cloud, completare l&#39;impostazione dell&#39;autenticazione di origine descritta in [Crea canali](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/create-channels). I dettagli dell’autenticazione dell’origine non devono includere esempi di API e registri condivisi.
4. Imposta **Visibile agli Allievi** per il canale desiderato. Configura **Sincronizzazione automatica** separatamente; la visibilità degli Allievi e la sincronizzazione automatica sono impostazioni diverse.
5. Utilizza **Prova ora** per verificare che l&#39;origine configurata generi video, quindi crea o salva il canale.
6. Se necessario, configurare il colore del tema del canale, la frequenza di ricerca per indicizzazione e la profondità di ricerca per indicizzazione in **Mostra impostazioni avanzate**. L&#39;interfaccia utente supporta una profondità massima di ricerca per indicizzazione pari a 2. Si tratta di un&#39;impostazione di ricerca per indicizzazione dell&#39;origine e non di una profondità di inclusione API.
7. Apri l’esperienza dell’Allievo con un Allievo di prova appropriato e verifica che il canale e i relativi video siano disponibili.

I formati video di origine supportati sono MP4 e WebM. La navigazione Canali Allievo dipende da un canale visibile contenente almeno un video. L’elenco dei canali API può ancora contenere un canale attivo senza un elenco di registrazione compilato.

### Mappa di dipendenza da configurazione a API

| Proprietario/impostazione | Impatto API | Elementi da controllare |
| --- | --- | --- |
| Amministratore: funzione Canale | Disponibilità dell’esperienza Canali | Impostazioni canali; verifica che la funzione sia abilitata |
| Amministratore: visibile agli Allievi | Se un canale è esposto agli Allievi | Apri il canale e controllarne la visibilità; controlla che sia l’Allievo desiderato |
| Amministratore: origine e test | Registrazione di metadati e URL di riproduzione | Conferma la sorgente per ottenere i video desiderati e salva le modifiche |
| Amministratore: sincronizzazione automatica e frequenza di ricerca per indicizzazione | Come le modifiche alla sorgente raggiungono il canale | Controllare le impostazioni di sincronizzazione separatamente dalla visibilità |
| Amministratore: contenuto di origine | Quali video rimangono disponibili? | Inspect l&#39;origine quando un video scompare o non ha un URL di riproduzione |
| Amministratore di integrazione: registrazione dell’applicazione | Concessioni di lettura/scrittura per l’Allievo | Applicazioni; registra o analizza l’applicazione e i relativi ambiti selezionati |
| Allievo: abbonamenti, Mi piace e discussione | Coinvolgimento specifico del chiamante | Apri Canali Tutti, Abbonati o Piaciuti e la discussione del video |
| Autore: contenuti di apprendimento formali | Flussi di lavoro di creazione separati | La gestione dei canali è un’attività dell’Amministratore; le autorizzazioni dell’Autore non autorizzano queste API |

### Interfaccia utente e limiti API

L’interfaccia Amministratore supporta la creazione, la modifica, il nascondere, la disattivazione, l’eliminazione e la configurazione dei canali. Queste 12 API supportano l’accesso e il coinvolgimento degli Allievi, non le attività di gestione.

L’interfaccia dell’Allievo fornisce le schede **Tutti**, **Abbonati** e **Mi piace**, **Visualizza tutto**, **Guarda video** e la sezione **Inizia discussione** di un video. Usalo per confermare un abbonamento, aggiungere un Mi piace o commentare con lo stesso Allievo utilizzato per la richiesta API.

Un evento di visualizzazione Canale registra un coinvolgimento video informale. Non interpretarlo come un livello, un risultato di completamento o un aggiornamento di partecipazione formale all’apprendimento.

## Autenticazione, aree geografiche, privacy e sicurezza in scrittura

Registra l’applicazione e ottieni un token di accesso OAuth con le concessioni di Allievo richieste. Utilizza l’host assegnato al tuo account per le richieste di autorizzazione e API.

### Prova nel riferimento API Swagger

| Area Conto | Informazioni di riferimento sulle API Swagger | Host API |
| --- | --- | --- |
| USA | [Apri il riferimento API Swagger USA](https://learningmanager.adobe.com/docs/primeapi/v2/) | https://learningmanager.adobe.com |
| UE | [Apri il riferimento API Swagger UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | https://learningmanagereu.adobe.com |
| APAC | [Aprire il riferimento API Swagger APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | https://learningmanagerapac.adobe.com |
| Francia | [Aprire il riferimento API di France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | https://learningmanagerfr.adobe.com |

1. Apri il riferimento per l’area dell’account. In **Seleziona ruolo**, scegli **Allievo** per le operazioni del canale. La selezione di **Amministratore** non consente di concedere l&#39;accesso a queste operazioni né di modificare i privilegi di un token esistente.
2. Seleziona **Autorizza** e accedi all&#39;account di test corrispondente con le autorizzazioni richieste.
3. Espandere **canale** e selezionare l&#39;operazione. Immettere il percorso e i valori della query. Per la creazione di commenti, incolla il corpo JSON separato dopo aver sostituito gli identificatori e il testo di esempio.
4. Seleziona **Prova!**. Invia una richiesta reale. Utilizza un account di prova per commenti, abbonamenti, Mi piace e verifica della visualizzazione.
5. Inspect **Richiedi URL**, il valore **Curl** generato e lo stato e il corpo della risposta. Confermare l&#39;host regionale, i nomi di paging normali e gli identificatori separati della bacheca/post.
6. Redigi token, informazioni personali e URL video con restrizioni prima di condividere i dettagli di richiesta URL, URL breve o risposta. Il valore Curl generato è utile per l&#39;ispezione; questa guida non fornisce esempi della riga di comando.

### Intestazioni

Utilizza le seguenti intestazioni per le richieste API:

```http
Authorization: Bearer <access-token
Accept: application/vnd.api+json;charset=UTF-8
```

Per **POST /channel/{id}/comments**, utilizzare anche:

```http
Content-Type: application/json
```

Gli esempi HTTP mostrano gli URL di richiesta completi. Le richieste di sottoscrizione, upvote e visualizzazione hanno **nessun corpo**. Non aggiungere una busta JSON:API.

### Privacy e privilegi minimi

- Mantieni l’accesso individuale di ogni Allievo. Non utilizzare un token di Allievo condiviso per esporre i contenuti del canale privato agli utenti anonimi.
- Restituisci solo i contenuti e le informazioni sul coinvolgimento appropriati per l’Allievo che ha effettuato l’accesso. Gli ID di post e gli URL video non sono autorizzazioni o collegamenti di condivisione pubblica.
- Il testo dei commenti, i nomi di visualizzazione, gli ID utente, i Mi piace e le marche temporali di visualizzazione possono essere personali o sensibili per l’organizzazione. Riduzione al minimo dei registri e dei dati memorizzati nella cache.
- Non condividere mai token di accesso, segreti dell’applicazione, dettagli di autenticazione dell’origine o diagnostica di risposta contenenti informazioni personali.
- Le autorizzazioni di autore e l’accesso all’interfaccia utente dell’Amministratore non sostituiscono le autorizzazioni degli Allievi richieste da questa famiglia API.

### Trattamento sicuro delle modifiche

Registra il canale, la bacheca, il post, l’Allievo e l’azione previsti prima di una modifica. Dopo un timeout o un errore, controllare il risultato prima di inviare nuovamente la stessa modifica, in particolare per la creazione di commenti.

Convalida i selettori di campi di risposta facoltativi prima di una scrittura. È possibile che si verifichi un errore di formattazione della risposta dopo l&#39;applicazione di una modifica. Una risposta 200 o 201 con `data: null` non è un errore di analisi JSON e il rilevamento della vista richiede un controllo dei risultati separato.

## Convenzioni, famiglie di payload, paginazione e limiti

### Ottenere e utilizzare gli identificatori corretti

Tutti gli identificatori di esempio di questa guida sono fittizi. Sostituiscile con gli identificatori restituiti per il tuo account. Mantieni gli ID delle risorse come restituiti; non derivare un ID di registrazione dividendo un ID di registrazione.

| Identificatore | Dove reperirlo | Dove usarlo |
| --- | --- | --- |
| ID canale | GET /channel: data[].id | Sostituisci {id} nei percorsi dei canali |
| ID bacheca | GET /canali: data[].attributes.boardId; oppure GET /canali/{id}/registrazioni: data[].attributes.boardId | Parametro di query boardId per commenti, statistiche, upvote e visualizzazioni |
| ID post | GET /channel/{id}/recordings: data[].attributes.postId | Parametro di query postId per commenti, statistiche, voti positivi e visualizzazioni; confronta con ID post collegati o visualizzati |
| Chiave di origine | GET /channel/{id}/recordings: data[].attributes.sourceKey | sourceKey in GET /channel/{id}/postStats quando è necessario risolvere l&#39;ID del post |
| ID risorsa registrazione | GET /channel/{id}/recordings: data[].id; or GET /channel: included[].id where type=channelRecording | Corrispondenza tra risorse e memorizzazione nella cache delle applicazioni; non è un input di percorso canale o postId |
| ID registrazione sorgente | Attributi di registrazione.recordingId | Identifica i metadati del video sorgente, non un postId o un ID canale |
| ID commento | GET /channel/{id}/comments: data[].id | Identifica un commento restituito; questa famiglia non ha alcun commento operazione di aggiornamento/eliminazione |
| ID utente chiamante | GET /user: data.id | Identificare il chiamante corrente nell&#39;applicazione; nessun input dell&#39;utente target sulle operazioni del Canale |
| ID utente autore commenti | GET /channel/{id}/comments: data[].attributes.userId | Ricerca di profilo autorizzato GET /users/{id}, quando necessario e consentito |

Se `postId` è vuoto ma `boardId` e `sourceKey` sono disponibili, chiamare [postStats](#endpoint-6) e utilizzarne `meta.postId` solo quando viene restituito. Non inviare commenti o reazioni con un ID post creato.

Gli esempi utilizzano sempre il canale `410`, la bacheca `720` e il post `93001`. Questi numeri non sono record nel tuo account.

### Inviluppi di risorse e metadati

Gli elenchi di risorse utilizzano `data` come matrice. Le risorse hanno `id`, `type` e `attributes`. Gli oggetti Channel, recording e comment non forniscono un oggetto `relationships`.

Diverse operazioni restituiscono invece `data: null` con informazioni utili in `meta`:

| Funzionamento | Leggi queste chiavi esatte |
| --- | --- |
| GET /channel | dati[], inclusi[], meta.total, meta.count, meta.limit, meta.offset |
| GET /canali/{id}/registrazioni | data[], meta.total, meta.limit, meta.offset |
| GET /canali/{id}/commenti | dati[] |
| GET /canali/mi piace | meta.likePostIds[], meta.total |
| GET /canali/visualizzato | meta.viewedPosts[].postId, meta.viewedPosts[].viewedAtMs, meta.total |
| GET /channel/{id}/postStats | meta.likeCount, meta.viewCount, meta.commentCount, meta.isLiked, meta.postId facoltativo |
| POST/DELETE /channel/{id}/subscription | meta.channel_id |
| POST /channel/{id}/comments; POST/DELETE /channel/{id}/upvote; POST /channel/{id}/view | links.self e data:null; nessuna risorsa creata specificata |

Gli attributi delle risorse con valore Null vengono omessi. Gestisci i campi assenti separatamente da un valore zero, false o a stringa vuota. Le risorse di registrazione automatica vengono visualizzate in `included` quando vengono fornite, non in `data` nell&#39;elenco dei canali.

### Gli organismi di richiesta non sono uniformi

| Funzionamento | Formato richiesta | Regola importante |
| --- | --- | --- |
| POST /channel/{id}/comments | Oggetto JSON piatto con testo di primo livello | Content-Type: application/json; utilizza una stringa non vuota; nessun wrapper dati/tipo/attributi |
| POST/DELETE /channel/{id}/subscription | Solo tracciato, senza corpo | Modifica la sottoscrizione del chiamante. |
| POST/DELETE /canali/{id}/upvote | Valori di query Path e boardId/postId, nessun corpo | Entrambi i parametri di query sono obbligatori |
| POST /channel/{id}/view | Valori di query Path e boardId/postId, nessun corpo | Invia entrambi i valori alla richiesta di verifica |

Per i commenti, lo spazio vuoto circostante viene tagliato. Viene utilizzato solo il valore `text` di primo livello; gli altri campi del corpo non selezionano un utente, un canale o un post diverso. Inserisci una stringa JSON anche se altri valori JSON possono essere convertiti in testo. Un valore JSON null esplicito non è un commento appropriato.

### Paginazione e limiti

| Funzionamento | Limite predefinito | Offset predefinito | Limite applicato | Informazioni sulla paginazione |
| --- | --- | --- | --- | --- |
| GET /channel | 100 | 0 | 1-500 | meta.total/count/limit/offset |
| GET /canali/mi piace | 200 | 0 | 1-500 | meta.total; offset gestito dal chiamante |
| GET /canali/visualizzato | 200 | 0 | 1-500 | meta.total; offset gestito dal chiamante |
| GET /canali/{id}/registrazioni | 20 | 0 | 1-500 | meta.total/limit/offset |
| GET /canali/{id}/commenti | Risolto il primo 20 | Fisso 0 | Non selezionabile dal chiamante | Nessun parametro di paging o collegamento successivo |

Le quattro operazioni di paging applicano i valori predefiniti quando `limit` o `offset` viene omesso. I limiti inferiori a 1 diventano 1; quelli superiori a 500 diventano 500; gli offset negativi diventano 0. Inviate limiti positivi pratici e scostamenti non negativi invece di fare affidamento sulla correzione.

Usa **solo** `limit` e `offset`, non `page[limit]`, `page[offset]` o `page[cursor]`. I nomi della pagina [...] non controllano queste pagine. Se si specifica la pagina [limite] superiore a 10, si può verificare un errore di superamento del limite di pagine anche se il limite di pagine corretto supporta fino a 500. Rimuovere il parametro errato invece di ridurre il limite di canali a 10.

Nessuna operazione di canale genera `links.next`. Dopo aver elaborato una pagina, aumentate lo scostamento normale in base al limite applicato. Usa `meta.limit` quando è presente. In caso contrario, usa il limite richiesto dopo la correzione da 1 a 500. Interrompi quando la pagina richiesta è vuota. Non utilizzare una sola registrazione di fallback `meta.total` come prova del recupero di tutti i video.

I valori devono essere numeri interi che si adattano all&#39;input intero della richiesta. Offset molto grandi possono causare errori aritmetici di offset. Le posizioni di paginazione non sono checkpoint di sincronizzazione durevoli; i cursori di altre famiglie API non possono essere utilizzati qui.

### Ordinamento, filtri e campi sparsi

Su queste operazioni non sono supportati `sort`, `ids`, filtri per i nomi di canale, filtri per i soli abbonati o filtri per le date. L’aggiunta di tali comportamenti di selezione non fornisce tali comportamenti di selezione.

Utilizzare `isSubscribed` dall&#39;elenco dei canali per creare una visualizzazione Sottoscritta. Interseca gli ID dei post collegati con i valori di registrazione `postId` disponibili per creare una visualizzazione con Mi piace. Non presumere che l’elenco dei Mi piace contenga solo registrazioni dei canali o che ogni post elencato sia ancora disponibile.

Le registrazioni fornite automaticamente con l’elenco dei canali vengono assemblate in gruppi di attività ordinati in base alla marca temporale pubblicata, in ordine decrescente. Non si tratta di un ordine globale su ogni canale. L&#39;endpoint di registrazione dedicato mantiene l&#39;ordine restituito; gli altri elenchi non stabiliscono un ordine selezionabile dal client.

Le risposte di lettura possono utilizzare selettori di campi sparsi come `fields[channel]`, `fields[channelRecording]` e `fields[channelComment]`. Selezionare i nomi dalle tabelle dei campi nella Sezione 6. La risorsa `id` e `type` rimangono all&#39;esterno degli attributi e la selezione del campo non filtra `meta`.

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0&fields[channel]=name,state,boardId,isSubscribed&fields[channelRecording]=title,url,channelId,boardId,postId,sourceKey
```

Mantenere gli attributi di identificatore necessari per l&#39;operazione successiva. Verificare i selettori dei campi in una richiesta di lettura prima di utilizzarli in una richiesta di scrittura.

### Leggi le informazioni correlate senza includere

L&#39;espansione `include` richiesta **non è supportata** da alcuna operazione di canale. Ciò si applica a entrambi i ruoli: le operazioni degli Allievi non espandono i percorsi richiesti e le operazioni stesse non sono disponibili nel contesto di amministrazione. In questa famiglia non sono presenti percorsi di inclusione nidificati o polimorfi.

Le registrazioni automatiche di `included` su GET /channel non indicano che un parametro `include=recordings` è supportato. Mantenere prima la chiamata pulita, quindi recuperare ulteriori informazioni con l&#39;endpoint appropriato.

**Passaggio 1: leggere i canali senza includere.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0
```

Questo esempio abbreviato mostra l&#39;associazione tra un canale e una registrazione fornita automaticamente:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0"
  },
  "data": [
    {
      "id": "410",
      "type": "channel",
      "attributes": {
        "name": "Product briefings",
        "boardId": 720,
        "state": "ACTIVE",
        "isSubscribed": false
      }
    }
  ],
  "included": [
    {
      "id": "rec-410-a1111111-2222-4333-8444-555555555555",
      "type": "channelRecording",
      "attributes": {
        "title": "Quarterly product briefing",
        "url": "https://video.example.com/briefings/product-001.mp4",
        "channelId": 410,
        "boardId": 720,
        "postId": "93001",
        "sourceKey": "d02b6598-349a-4d2f-a0c1-1953d8e4a0e1"
      }
    }
  ],
  "meta": {
    "total": 1,
    "count": 1,
    "limit": 20,
    "offset": 0
  }
}
```

**Passaggio 2: corrispondenza tra risorse e campi di associazione.**

Trovare il canale in `data[]` in base a `(type,id)`: `(channel,410)`. Trovare gli oggetti di registrazione in `included[]` in base al proprio `(type,id)`. Confrontare il valore numerico `attributes.channelId` della registrazione con l&#39;ID canale espresso come stesso testo di identificatore. Non trovare corrispondenze in base alla posizione della matrice, solo per `boardId` o per `id` senza `type`.

`boardId`, `postId`, `sourceKey` e `channelId` sono attributi, non sono concatenamenti di relazioni. Un oggetto `relationships` assente non stabilisce che il canale, la bacheca o il post corrispondente non esiste.

**Passaggio 3: recupero di una pagina di registrazione dedicata.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/recordings?limit=20&offset=0
```

Leggi le registrazioni di `data[].attributes.boardId`, `postId` e `sourceKey`. Per ulteriori video, fai avanzare `offset`. Le registrazioni automatiche dell&#39;elenco di canali non costituiscono un&#39;esportazione completa di registrazioni.

**Passaggio 4: recuperare le statistiche e la discussione per il post.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&postId=93001
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001
```

Statistiche in `meta`. Commenti in `data[]`, ciascuno con `type=channelComment`. Se l&#39;ID del post richiede la risoluzione, invia invece la chiave sorgente della registrazione:

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&sourceKey=d02b6598-349a-4d2f-a0c1-1953d8e4a0e1
```

Utilizzare `meta.postId` solo se viene restituito. Zero conteggi senza un ID post non sono la prova che un post reale non ha attività.

**Passaggio 5: recupera un profilo utente solo quando necessario e consentito.**

I commenti forniscono già `attributes.userName`, `initials` e `userId`. Se è necessaria una ricerca di profilo autorizzato, utilizzare l&#39;ID utente restituito con GET /users/{id}; utilizzare GET /user per il chiamante. L&#39;aggiunta di `include=user` a una chiamata del canale non esegue tale ricerca.

Tutte le attività di registrazione mantengono il tipo di risorsa `channelRecording`. `activityType` non è un tipo di risorsa polimorfico o un sostituto di `type` nella corrispondenza delle risorse.

## Riferimento a campo risorsa e relazione

### Attributi canale

La radice `id` è una stringa e `type` è `channel`. I seguenti nomi appartengono a `attributes`.

| Campo | Valore JSON | Significato e manipolazione |
| --- | --- | --- |
| nome | Stringa | Nome visualizzato canale |
| descrizione | Stringa | Descrizione del canale; può essere vuota |
| isSubscscription | Booleano | Indica se il chiamante corrente esegue la sottoscrizione |
| attivato | Booleano | Stato di configurazione del canale associato alla sincronizzazione automatica; non un test di visibilità di per sé |
| state | Stringa | I canali elencati hanno lo stato ATTIVO |
| boardId | Intero | ID bacheca per la discussione video; usa come boardId, non come ID canale |
| recordingCount | Intero | Conteggio associato al set di registrazione recuperato; non utilizzare come totale attivo-video completo garantito |
| newCount | Intero | Conteggio attività nuova registrazione; può essere zero |
| deletedCount | Intero | Conteggio attività di registrazione eliminata fornito; può essere zero |
| summaryLabel | Stringa se presente | Non fornito da queste risposte; non richiesto per la visualizzazione |
| colore | Stringa | Colore tema canale, ad esempio un colore esadecimale |

### Attributi di registrazione

La radice `id` è un ID di risorsa di registrazione opaco, ad esempio `rec-410-a1111111-2222-4333-8444-555555555555`. `type` è `channelRecording`.

| Campo | Valore JSON | Significato e manipolazione |
| --- | --- | --- |
| titolo | Stringa | Titolo del video; è possibile fornire un titolo alternativo |
| altoparlanti | Stringa | Testo di visualizzazione dell&#39;altoparlante; può essere vuoto |
| tag | Stringa | Testo categoria video; può essere vuoto |
| durationSeconds | Intero | Durata in secondi in dotazione |
| url | Stringa | URL di riproduzione; vuoto per una registrazione eliminata |
| stato | Stringa | Stato registrazione; lo stato mancante è impostato come predefinito su ATTIVO; ELIMINATO identifica l&#39;eliminazione |
| isDeleted | Booleano | Indica se la registrazione è contrassegnata come eliminata |
| isNew | Booleano | Indicatore di attività; le pagine di registrazione dedicate utilizzano false |
| activityType | Stringa | Categoria di attività ACTIVE, NEW o DELETED; le pagine di registrazione dedicate utilizzano ACTIVE |
| publishedDateMs | Intero | Epoch millisecondi; può tornare a createdDateMs |
| createdDateMs | Intero | Tempo (millisecondi) in dotazione |
| channelId | Intero | ID canale padre; associato all&#39;ID stringa della risorsa canale |
| channelName | Stringa | Nome visualizzato del canale padre |
| boardId | Intero | ID area discussioni |
| sourceKey | Stringa | Chiave di ricerca di origine; utilizza con postStats se un ID post richiede la risoluzione |
| postId | Stringa | ID del post per commenti, statistiche, Mi piace e visualizzazioni; può essere vuoto |
| recordingId | Stringa | Identificatore di registrazione sorgente; non intercambiabile con root id o postId |

Utilizza la gestione numerica a 64 bit per millisecondi e ID di canali/schede numerici. Non vincolarle a una rappresentazione timestamp a 32 bit. È possibile omettere zero o una marca temporale non valida; non trattare l&#39;omissione come l&#39;epoca Unix.

Il set di registrazione automatica può contenere elenchi di attività sovrapposti. Le risorse che condividono lo stesso `(type,id)` mantengono la prima occorrenza fornita, pertanto `isNew` e `activityType` non sono marcatori di stato non letto o di feed modifiche durevoli. Inspect `isDeleted` e `url` prima della riproduzione.

### Attributi dei commenti

`type` è `channelComment` e la radice `id` è l&#39;ID del commento.

| Campo | Valore JSON | Significato e manipolazione |
| --- | --- | --- |
| testo | Stringa | Testo del commento; può essere vuoto |
| userID | Stringa | ID utente del commentatore quando fornito |
| userName | Stringa | Nome visualizzato; è possibile fornire un fallback generico |
| iniziali | Stringa | Visualizza le iniziali; è possibile fornire un fallback |
| dateCreated | Stringa | Data creazione commento quando fornito |

### Relazioni e metadati

Questi tre modelli di risorse non hanno campi di relazione. Non compilare `relationships.board`, `relationships.post` o `relationships.user` percorsi dai nomi di attributo.

`meta.viewedPosts` contiene oggetti ordinari con `postId` e `viewedAtMs`; non sono risorse JSON:API con le proprie `type`/`id`. `meta.likedPostIds` è un elenco di stringhe post-ID. Mantiene tale distinzione quando li associa agli attributi di registrazione.

## Endpoint 1

**GET/canali**

### Scopo

Leggi i metadati del canale e lo stato dell’abbonamento dell’Allievo che ha effettuato l’accesso. La risposta può inoltre contenere risorse di registrazione e conteggi delle attività forniti automaticamente.

| Ruolo | Disponibilità | ambito OAuth | Velocità supportata | Includi supporto |
| --- | --- | --- | --- | --- |
| Allievo | Supportato | Allievo:read | 15 richieste/minuto | Nessuna espansione richiesta; le risorse di registrazione vengono fornite automaticamente |
| Amministrazione | Non supportato | Non applicabile | Non applicabile | Operazione non disponibile |

### Parametri

| Parametro | Posizione | Necessario | Predefinito | Valori e gestione |
| --- | --- | --- | --- | --- |
| limite | Richiesta | No | 100 | Numero intero; corretto a 1-500 |
| offset | Richiesta | No | 0 | Numero intero; i valori negativi diventano 0 |
| campi[canale] | Richiesta | No | Tutti gli attributi forniti | Nomi dei campi dei canali separati da virgole della sezione 6 |
| fields[channelRecording] | Richiesta | No | Tutti gli attributi forniti | Nomi dei campi di registrazione separati da virgole della sezione 6 |

### Richiesta e risposta

Inizia con una chiamata pulita. La seconda richiesta seleziona esplicitamente la prima pagina.

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels
GET https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0
```

Risposta di Illustrative 200 per la richiesta di paging esplicita:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0"
  },
  "data": [
    {
      "id": "410",
      "type": "channel",
      "attributes": {
        "name": "Product briefings",
        "description": "Recorded product briefings and knowledge-sharing sessions.",
        "isSubscribed": false,
        "enabled": true,
        "state": "ACTIVE",
        "boardId": 720,
        "recordingCount": 1,
        "newCount": 0,
        "deletedCount": 0,
        "color": "#1F7A69"
      }
    }
  ],
  "included": [
    {
      "id": "rec-410-a1111111-2222-4333-8444-555555555555",
      "type": "channelRecording",
      "attributes": {
        "title": "Quarterly product briefing",
        "speaker": "Jordan Lee",
        "tag": "Product",
        "durationSeconds": 900,
        "url": "https://video.example.com/briefings/product-001.mp4",
        "status": "ACTIVE",
        "isDeleted": false,
        "isNew": false,
        "activityType": "ACTIVE",
        "publishedDateMs": 1767225600000,
        "createdDateMs": 1767139200000,
        "channelId": 410,
        "channelName": "Product briefings",
        "boardId": 720,
        "sourceKey": "d02b6598-349a-4d2f-a0c1-1953d8e4a0e1",
        "postId": "93001",
        "recordingId": "a1111111-2222-4333-8444-555555555555"
      }
    }
  ],
  "meta": {
    "total": 1,
    "count": 1,
    "limit": 20,
    "offset": 0
  }
}
```

Lettura degli ID dei canali da `data[].id`. Leggi `boardId` dal canale o dai relativi attributi di registrazione. La registrazione di `postId` valori, non degli ID di registrazione radice, sono input per le operazioni di coinvolgimento video.

### Paginazione, ordinamento e informazioni correlate

Avanzare la `offset` normale di `meta.limit`. Nessun collegamento o cursore successivo disponibile. Ad esempio, dopo offset 0 con limite 20, richiedete offset 20. `meta.count` descrive la pagina ID canale selezionata e `meta.total` descrive l&#39;elenco degli ID canale attivi.

Nessun parametro di ordinamento o filtro supportato. Utilizzare `isSubscribed` per creare una visualizzazione Sottoscritta dai canali restituiti. L’espansione di inclusione richiesta non è supportata per gli Allievi; il contesto di amministrazione non può chiamare l’operazione. Per informazioni sulla corrispondenza automatica delle risorse incluse, vedere [la procedura dettagliata per le chiamate pulite](#read-related-information-without-include).

### Errori e avvertenze

| Condizione | HTTP / messaggio | Recupero |
| --- | --- | --- |
| Contesto token errato | 401; Accesso non autorizzato | [Autenticazione e ruolo](#authentication-and-role) |
| Input numerico o di paging non valido | 400 | [Paging e input numerico](#paging-and-numeric-input) |
| Selezione del campo non valida | 400; chiave/valore di campo errato | [Selezione campi](#field-selection) |
| Impossibile recuperare le informazioni sul canale | 503; Servizio non disponibile | [Servizio non disponibile](#service-unavailable) |

Una pagina del canale vuota contiene `data: []`. È possibile restituire un canale attivo con `enabled: false`. Il campo non è un test di visibilità autonomo.

Il set di registrazione automatica è richiesto come pagina iniziale di 100 registrazioni ordinarie per canale, più elenchi di attività forniti. Le informazioni di registrazione/attività possono essere incomplete durante la richiesta del canale. Utilizza l&#39;endpoint di registrazione dedicato per le pagine video successive e non interpreta `recordingCount` come un totale di video attivo completo garantito.

## Endpoint 2

**GET /canali/mi piace**

### Scopo

Recupera gli ID post votati dall’Allievo che ha effettuato l’accesso. Utilizza questi ID con i metadati di registrazione disponibili per creare una vista Mi piace.

| Ruolo | Disponibilità | ambito OAuth | Velocità supportata | Includi supporto |
| --- | --- | --- | --- | --- |
| Allievo | Supportato | Allievo:read | 15 richieste/minuto | Non supportato |
| Amministrazione | Non supportato | Non applicabile | Non applicabile | Operazione non disponibile |

### Parametri

| Parametro | Posizione | Necessario | Predefinito | Valori e gestione |
| --- | --- | --- | --- | --- |
| limite | Richiesta | No | 200 | Numero intero; corretto a 1-500 |
| offset | Richiesta | No | 0 | Numero intero; i valori negativi diventano 0 |

### Richiesta e risposta

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/liked?limit=20&offset=0
```

Risposta di Illustrative 200:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/liked?limit=20&offset=0"
  },
  "meta": {
    "likedPostIds": ["93001"],
    "total": 1
  }
}
```

Lettura `meta.likedPostIds`, non `data[].id`. Confrontare tali stringhe con `attributes.postId` nelle risorse di registrazione ottenute da GET /channel/{id}/recordings o fornite automaticamente con GET /channel.

### Paginazione, ordinamento e informazioni correlate

Incrementare lo scostamento normale in base al limite di richieste applicato. In questa risposta non è presente alcun collegamento `meta.limit` o successivo. `meta.total` descrive l&#39;elenco completo degli ID dei post con Mi piace prima che questa pagina venga selezionata.

Non è supportato alcun ordinamento, filtro ID o espansione di inclusione. La risposta non contiene titoli video, URL o una relazione di post JSON:API. Recupera le registrazioni disponibili separatamente e confronta i relativi ID di post.

### Errori e avvertenze

| Condizione | HTTP / messaggio | Recupero |
| --- | --- | --- |
| Contesto token errato | 401; Accesso non autorizzato | [Autenticazione e ruolo](#authentication-and-role) |
| Input numerico o di paging non valido | 400 | [Paging e input numerico](#paging-and-numeric-input) |
| Selezione del campo non valida | 400; chiave/valore di campo errato | [Selezione campi](#field-selection) |
| Impossibile completare la richiesta | 400; Errore Generico. Controlla i dati immessi. | [Errori di richiesta generici](#generic-request-errors) |

L’elenco degli ID dei post con Mi piace non è limitato ai post di registrazione del canale. Non si tratta di un controllo di eliminazione o visibilità e un ID elencato non autorizza l&#39;accesso al suo post. Mostra solo le registrazioni corrispondenti disponibili nel flusso di lavoro del canale dell’Allievo. Un elenco vuoto è rappresentato da `meta.likedPostIds: []` e `meta.total: 0`, mentre `data` rimane null.

## Endpoint 3

**GET /canali/visualizzati**

### Scopo

Recupera le marche temporali della visualizzazione registrazione-post associate all’Allievo che ha effettuato l’accesso. Associa ogni ID post ai metadati di registrazione disponibili per presentare il coinvolgimento video precedente.

| Ruolo | Disponibilità | ambito OAuth | Velocità supportata | Includi supporto |
| --- | --- | --- | --- | --- |
| Allievo | Supportato | Allievo:read | 15 richieste/minuto | Non supportato |
| Amministrazione | Non supportato | Non applicabile | Non applicabile | Operazione non disponibile |

### Parametri

| Parametro | Posizione | Necessario | Predefinito | Valori e gestione |
| --- | --- | --- | --- | --- |
| limite | Richiesta | No | 200 | Numero intero; corretto a 1-500 |
| offset | Richiesta | No | 0 | Numero intero; i valori negativi diventano 0 |

### Richiesta e risposta

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/viewed?limit=20&offset=0
```

Risposta di Illustrative 200:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/viewed?limit=20&offset=0"
  },
  "meta": {
    "viewedPosts": [
      {
        "postId": "93001",
        "viewedAtMs": 1767867300000
      }
    ],
    "total": 1
  }
}
```

`meta.viewedPosts` contiene oggetti ordinari, non risorse JSON:API. Leggere ogni `postId` e `viewedAtMs`. Il timestamp è di alcuni millisecondi. Ottenere i metadati del video corrispondente da GET /channel/{id}/recordings e confrontare `attributes.postId`.

### Paginazione, ordinamento e informazioni correlate

Incrementare lo scostamento normale in base al limite di richieste applicato. Non esiste un collegamento successivo, cursore o ordinamento selezionato dal chiamante. L’espansione di inclusione non è supportata nel contesto dell’Allievo; il contesto di amministrazione non può chiamare l’operazione. L’elenco di visualizzazione non espande il post, il canale o il profilo dell’Allievo.

### Errori e avvertenze

| Condizione | HTTP / messaggio | Recupero |
| --- | --- | --- |
| Contesto token errato | 401; Accesso non autorizzato | [Autenticazione e ruolo](#authentication-and-role) |
| Input numerico o di paging non valido | 400 | [Paging e input numerico](#paging-and-numeric-input) |
| Selezione del campo non valida | 400; chiave/valore di campo errato | [Selezione campi](#field-selection) |
| Impossibile recuperare le informazioni sulla visualizzazione | 400; Errore Generico. Controlla i dati immessi. | [Errori di richiesta generici](#generic-request-errors) |

Un timestamp visualizzato dopo l’invio non indica la durata del controllo, la percentuale di completamento o il livello. Separarlo dai report formali sullo stato di avanzamento. Dopo POST /channel/{id}/view, leggere questo elenco per confermare le informazioni di visualizzazione del post di destinazione; non fare affidamento solo sullo stato del POST.

## Endpoint 4

**GET /canali/{id}/commenti**

### Scopo

Recuperare i primi 20 commenti per un post di registrazione, con le informazioni di visualizzazione del commento quando disponibili.

| Ruolo | Disponibilità | ambito OAuth | Velocità supportata | Includi supporto |
| --- | --- | --- | --- | --- |
| Allievo | Supportato | Allievo:read | 15 richieste/minuto | Non supportato |
| Amministrazione | Non supportato | Non applicabile | Non applicabile | Operazione non disponibile |

### Parametri

| Parametro | Posizione | Necessario | Predefinito | Valori e gestione |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Nessuno | ID canale dai dati GET /channel[].id. Non viene utilizzato per selezionare il video: `boardId` e `postId` eseguono questa operazione e l&#39;API non verifica che appartengano a questo canale |
| boardId | Richiesta | No; invia per il post di destinazione | Stringa vuota | Attributi di registrazione corrispondenti.boardId |
| postId | Richiesta | No; invia per il post di destinazione | Stringa vuota | Attributi di registrazione corrispondenti.postId; dati non registrati.id |
| fields[channelComment] | Richiesta | No | Tutti gli attributi forniti | Nomi dei campi dei commenti della sezione 6 |

Ottieni la coppia scheda/post da GET /channel/{id}/recordings per il canale selezionato. Sebbene i parametri della query abbiano valori predefiniti vuoti, tali valori predefiniti non identificano la discussione video che si desidera visualizzare.

### Richiesta e risposta

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001
```

Risposta di Illustrative 200:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001"
  },
  "data": [
    {
      "id": "61001",
      "type": "channelComment",
      "attributes": {
        "text": "The rollout checklist was useful. Thank you.",
        "userId": "48213",
        "userName": "Jordan Lee",
        "initials": "JL",
        "dateCreated": "2026-01-08T10:15:00.000Z"
      }
    }
  ]
}
```

Leggere `data[].attributes.text` per la visualizzazione e `data[].id` per identificare il commento. Se sono necessarie altre informazioni di profilo, è possibile utilizzare il commento `userId` con una ricerca autorizzata di GET /utenti/{id}. Se sono sufficienti, è preferibile utilizzare i campi di visualizzazione forniti.

### Paginazione, ordinamento e informazioni correlate

Questa operazione recupera una prima pagina fissa di 20 commenti a offset 0. Non supporta limiti esposti, scostamento, ordinamento, collegamento successivo o cursore. L’aggiunta di un semplice limite/scostamento non consente di recuperare le pagine di commento successive.

Non sono presenti relazioni di commento o percorsi di inclusione supportati. Un ID utente all&#39;interno degli attributi non è `relationships.user.data` e l&#39;aggiunta di include=user non recupera un profilo utente.

### Errori e avvertenze

| Condizione | HTTP / messaggio | Recupero |
| --- | --- | --- |
| Contesto token errato | 401; Accesso non autorizzato | [Autenticazione e ruolo](#authentication-and-role) |
| Selezione del campo non valida | 400; chiave/valore di campo errato | [Selezione campi](#field-selection) |
| Impossibile completare la richiesta | 400; Errore Generico. Controlla i dati immessi. | [Errori di richiesta generici](#generic-request-errors) |

I nomi visualizzati e le iniziali possono utilizzare fallback generici. Quando non è possibile interpretare le informazioni sui commenti, può verificarsi anche una matrice di commenti vuota. Verifica la discussione dello stesso video nell’interfaccia Allievo prima di concludere che non contiene commenti.

L’ID percorso canale non sostituisce la coppia bacheca/post del video. Mantieni tutti gli identificatori associati alla stessa registrazione restituita e non considerare un ID percorso come autorizzazione per accedere a un post arbitrario.

## Punto finale 5

**POST /canali/{id}/commenti**

### Scopo

Aggiungi un commento a un post di registrazione come Allievo connesso. Questa è l&#39;unica operazione del corpo JSON della famiglia.

| Ruolo | Disponibilità | ambito OAuth | Velocità supportata | Includi supporto |
| --- | --- | --- | --- | --- |
| Allievo | Supportato | Allievo:write | 15 richieste/minuto | Non supportato |
| Amministrazione | Non supportato | Non applicabile | Non applicabile | Operazione non disponibile |

Le richieste di conferma della lettura richiedono anche l&#39;Allievo :read. Una creazione riuscita restituisce **201 Created**, senza alcuna risorsa commento appena creata nella risposta.

### Prima dell’invio

1. **L&#39;Amministratore di integrazione:** conferma che l&#39;applicazione dispone di un Allievo:write, più un Allievo:read per le chiamate di individuazione e conferma.
2. **L’Amministratore:** garantisce che il canale desiderato sia visibile, che l’origine superi **il test ora** e che il video sia disponibile per l’Allievo di prova.
3. **Allievo:** aprite il video desiderato e la relativa sezione **Avvia discussione** per confermare il contesto di discussione appropriato.
4. Recupera l&#39;ID canale da GET /channel e la relativa coppia scheda/post corrispondente da GET /channel/{id}/recordings.
5. Sostituire il canale di esempio 410, la scheda 720, il 93001 post e il testo di esempio. Gli identificatori di esempio non identificano i record dell’account.

### Parametri e corpo

| Parametro o campo | Posizione | Necessario | Predefinito | Valori e gestione |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Nessuno | ID canale da GET /channel. Non viene utilizzato per selezionare il post: `boardId` e `postId` eseguono questa operazione e l&#39;API non verifica che appartengano a questo canale |
| boardId | Richiesta | No; invia per il post di destinazione | Stringa vuota | Attributi di registrazione corrispondenti.boardId |
| postId | Richiesta | No; invia per il post di destinazione | Stringa vuota | Attributi di registrazione corrispondenti.postId |
| testo | Corpo JSON, livello superiore | Sì, per un commento valido | Nessuno | Stringa di commento non vuota; spazio vuoto circostante tagliato |

Non inserire testo sotto `data.attributes`. Gli altri campi del corpo vengono ignorati e non selezionano un Allievo o un post diverso. Invia una stringa JSON, non null, un numero, un valore booleano, una matrice o un oggetto: i valori possono essere convertiti in testo anziché rifiutati per il tipo JSON.

### Metodo e percorso

```http
POST https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001
Content-Type: application/json
Accept: application/vnd.api+json;charset=UTF-8
```

### Corpo JSON pronto per l’operazione Incolla

```json
{
  "text": "The rollout checklist was useful. Thank you."
}
```

Questo oggetto JSON flat è il corpo di richiesta pubblico completo. Non richiede un wrapper di tipo, ID o relazioni.

### Risposta e conferma

Risposta illustrativa **201 creata**:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001"
  }
}
```

1. Richiedi GET /channel/410/comments con lo stesso boardId e postId, utilizzando lo stesso Allievo.
2. Cercare il nuovo testo e le relative informazioni sui commenti. Gli ID dei commenti provengono da `data[].id` in quella lettura, non dalla risposta POST.
3. Se il commento non si trova nelle prime 20 voci, esamina la sezione **Inizia discussione** del video nell’interfaccia dell’Allievo. Non pubblicare un duplicato solo perché la prima pagina API corretta non lo mostrava.
4. Dopo un timeout o un errore di risposta, controllare la discussione prima di riprovare.

### Paginazione, ordinamento, errori e avvertenze

La creazione non include impaginazione, ordinamento o espansione. Operazione non disponibile nel contesto di amministrazione.

| Condizione | HTTP / messaggio | Recupero |
| --- | --- | --- |
| Testo mancante o solo con spazi vuoti | 400; richiesta non valida. Controllare URL, parametri e intestazioni; source.info: il testo del commento è obbligatorio | [Testo commento](#comment-text) |
| Corpo JSON malformato | 400; Formato non valido fornito per attributi/corpo. Controllare il payload di input | [Corpo JSON](#json-body) |
| Tipo di contenuto non corretto | 400; Tipi Di Supporto Non Supportati | [Tipi di file multimediali](#media-types) |
| Contesto token errato | 401; Accesso non autorizzato | [Autenticazione e ruolo](#authentication-and-role) |
| Selezione del campo di risposta non valida | 400; chiave/valore di campo errato | [Selezione campi](#field-selection) |
| Impossibile completare la richiesta di commento | 400; Errore Generico. Controlla i dati immessi. | [Errori di richiesta generici](#generic-request-errors) |

Un corpo mancante o un corpo privo di testo di primo livello non può creare un commento valido. Gli errori facoltativi dei campi di risposta possono verificarsi dopo l’invio di un commento, quindi eseguite sempre una verifica dei risultati prima di un altro tentativo.

## Punto finale 6

**GET /canali/{id}/postStats**

### Scopo

Recupera i conteggi di Mi piace, Visualizza e Commenti di un post di registrazione e verifica se è piaciuto all’Allievo corrente. Puoi anche utilizzare una chiave di origine per ottenere un ID post mancante.

| Ruolo | Disponibilità | ambito OAuth | Velocità supportata | Includi supporto |
| --- | --- | --- | --- | --- |
| Allievo | Supportato | Allievo:read | 15 richieste/minuto | Non supportato |
| Amministrazione | Non supportato | Non applicabile | Non applicabile | Operazione non disponibile |

### Parametri

| Parametro | Posizione | Necessario | Predefinito | Valori e gestione |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Nessuno | ID canale da GET /channel. Non viene utilizzato per selezionare il post: `boardId` e `postId` (o `sourceKey`) eseguono questa operazione e l&#39;API non verifica che appartengano a questo canale |
| boardId | Richiesta | No; invia per una ricerca utile | Stringa vuota | Attributi di registrazione corrispondenti.boardId |
| postId | Richiesta | No | Stringa vuota | La corrispondenza degli attributi di registrazione.postId; ha la precedenza su sourceKey |
| sourceKey | Richiesta | No | Stringa vuota | Attributi di registrazione corrispondenti.sourceKey; utilizzato con boardId quando postId è assente o vuoto |

Invia l’ID della bacheca con l’ID del post o la chiave sorgente della registrazione selezionata. Se postId viene fornito, sourceKey non lo sostituisce.

### Richieste e risposte

Usa l&#39;ID del post quando è disponibile:

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&postId=93001
```

Usa la chiave di origine quando è necessario risolvere un ID post:

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&sourceKey=d02b6598-349a-4d2f-a0c1-1953d8e4a0e1
```

Risposta di Illustrative 200:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&postId=93001"
  },
  "meta": {
    "likeCount": 3,
    "viewCount": 12,
    "commentCount": 1,
    "isLiked": false,
    "postId": "93001"
  }
}
```

Lettura delle statistiche da `meta`, non dagli attributi della risorsa. La risposta di ricerca della chiave di origine può contenere `meta.postId`. Utilizzare l&#39;ID restituito con la bacheca per commenti e reazioni.

### Informazioni di ricerca mancanti

Quando non è disponibile alcun ID post o la ricerca della chiave di origine non ne risolve uno, la risposta può essere 200 con conteggi zero ed èLiked=false, senza `meta.postId`. Questo risultato abbreviato indica che il caso:

```json
{
  "data": null,
  "meta": {
    "likeCount": 0,
    "viewCount": 0,
    "commentCount": 0,
    "isLiked": false
  }
}
```

Non dedurre da questo risultato che un post reale e accessibile non abbia alcuna attività. Recupera nuovamente gli identificatori della registrazione e conferma il video desiderato nell’interfaccia dell’Allievo prima di inviare una scrittura.

### Paginazione, ordinamento, informazioni correlate ed errori

Le statistiche sono un singolo risultato di metadati, senza impaginazione, ordinamento o espansione di inclusione. Non esiste alcuna risorsa post correlata in incluso e nessun percorso relazione polimorfico.

| Condizione | HTTP / messaggio | Recupero |
| --- | --- | --- |
| Contesto token errato | 401; Accesso non autorizzato | [Autenticazione e ruolo](#authentication-and-role) |
| Selezione del campo non valida | 400; chiave/valore di campo errato | [Selezione campi](#field-selection) |
| Impossibile recuperare le statistiche | 503; Servizio non disponibile | [Servizio non disponibile](#service-unavailable) |

Un ID percorso canale non esegue la ricerca post da solo. Mantieni la coppia bacheca/post corrispondente e utilizza `meta.isLiked` con lo stesso Allievo quando confermi un voto favorevole o la sua rimozione.

## Punto finale 7

GET /canali/{id}/registrazioni

### Scopo

Recupera una pagina di metadati di registrazione per il canale selezionato. Utilizzate questo endpoint per le pagine video successive anziché considerare le registrazioni automatiche dell’elenco dei canali come un’esportazione completa.

| Ruolo | Disponibilità | ambito OAuth | Velocità supportata | Includi supporto |
| --- | --- | --- | --- | --- |
| Allievo | Supportato | Allievo:read | 15 richieste/minuto | Non supportato |
| Amministrazione | Non supportato | Non applicabile | Non applicabile | Operazione non disponibile |

### Parametri

| Parametro | Posizione | Necessario | Predefinito | Valori e gestione |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Nessuno | ID canale dai dati GET /channel[].id |
| limite | Richiesta | No | 20 | Numero intero; corretto a 1-500 |
| offset | Richiesta | No | 0 | Numero intero; i valori negativi diventano 0 |
| fields[channelRecording] | Richiesta | No | Tutti gli attributi forniti | Registrazione dei nomi dei campi dalla Sezione 6; mantenimento degli ID necessari per il progetto |

### Richiesta e risposta

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/recordings?limit=20&offset=0
```

Risposta di Illustrative 200:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/recordings?limit=20&offset=0"
  },
  "data": [
    {
      "id": "rec-410-a1111111-2222-4333-8444-555555555555",
      "type": "channelRecording",
      "attributes": {
        "title": "Quarterly product briefing",
        "speaker": "Jordan Lee",
        "tag": "Product",
        "durationSeconds": 900,
        "url": "https://video.example.com/briefings/product-001.mp4",
        "status": "ACTIVE",
        "isDeleted": false,
        "isNew": false,
        "activityType": "ACTIVE",
        "publishedDateMs": 1767225600000,
        "createdDateMs": 1767139200000,
        "channelId": 410,
        "channelName": "Product briefings",
        "boardId": 720,
        "sourceKey": "d02b6598-349a-4d2f-a0c1-1953d8e4a0e1",
        "postId": "93001",
        "recordingId": "a1111111-2222-4333-8444-555555555555"
      }
    }
  ],
  "meta": {
    "total": 1,
    "limit": 20,
    "offset": 0
  }
}
```

Usa `attributes.postId` e `boardId` per la discussione e le reazioni del video. Utilizzare `sourceKey` con postStats se l&#39;ID post è vuoto. Non utilizzate l’ID di registrazione principale come ID di post o di canale.

### Paginazione, ordinamento e informazioni correlate

Incrementa lo scostamento normale di `meta.limit`. Nessun collegamento o cursore successivo. I `meta.total` segnalati possono rientrare nelle dimensioni della pagina di registrazione corrente, pertanto non utilizzare tale fallback come conteggio video completo.

Non è richiesto alcun ordinamento o inclusione di espansione. L&#39;endpoint mantiene l&#39;ordine di registrazione restituito e fornisce risorse di registrazione in `data[]`, non schede espanse, post o relazioni utente. Utilizzare gli endpoint separati per statistiche/commenti con gli identificatori della registrazione.

### Errori e avvertenze

| Condizione | HTTP / messaggio | Recupero |
| --- | --- | --- |
| Contesto token errato | 401; Accesso non autorizzato | [Autenticazione e ruolo](#authentication-and-role) |
| Input numerico o di paging non valido | 400 | [Paging e input numerico](#paging-and-numeric-input) |
| Selezione del campo non valida | 400; chiave/valore di campo errato | [Selezione campi](#field-selection) |
| Impossibile recuperare le informazioni sul canale o sulla registrazione | 503; Servizio non disponibile | [Servizio non disponibile](#service-unavailable) |

Una pagina vuota restituisce `data: []`. Un 503 non è la prova che un canale non esiste; riottenere l&#39;ID del canale e controllarne la configurazione prima di trarre quella conclusione.

Le pagine di registrazione dedicate utilizzano `isNew=false` e `activityType=ACTIVE`. Inspect `status`, `isDeleted` e l&#39;URL di riproduzione separatamente. Le registrazioni eliminate hanno un URL vuoto; non offrono la riproduzione per tali registrazioni. Le marche temporali di millisecondi richiedono una gestione numerica compatibile con 64 bit.

## Punto finale 8

**POST /canali/{id}/abbonamento**

### Scopo

Iscrivi l’Allievo che ha effettuato l’accesso a un canale. Ciò non modifica la definizione del canale o l’iscrizione di un altro Allievo.

| Ruolo | Disponibilità | ambito OAuth | Velocità supportata | Includi supporto |
| --- | --- | --- | --- | --- |
| Allievo | Supportato | Allievo:write | 15 richieste/minuto | Non supportato |
| Amministrazione | Non supportato | Non applicabile | Non applicabile | Operazione non disponibile |

### Prima dell’invio

1. **L&#39;Amministratore di integrazione:** conferma l&#39;Allievo:write; anche le richieste di individuazione e rilettura richiedono l&#39;Allievo:read.
2. **Amministratore:** prepara un canale visibile e ne conferma la disponibilità di origine/video nell&#39;interfaccia Canali.
3. **Allievo:** seleziona il canale desiderato da GET /channel. Sostituire il campione 410 con il relativo `data[].id` e utilizzare lo stesso Allievo per la scrittura e la conferma.

### Parametri e richiesta

| Parametro | Posizione | Necessario | Predefinito | Valori e gestione |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Nessuno | ID canale dai dati GET /channel[].id |

**Nessun corpo.** Nessun parametro di query obbligatorio.

```http
POST https://learningmanager.adobe.com/primeapi/v2/channels/410/subscription
```

Risposta di Illustrative 200:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/subscription"
  },
  "meta": {
    "channel_id": "410"
  }
}
```

La chiave restituita è `meta.channel_id`, con un carattere di sottolineatura. Identifica il canale di destinazione, non una risorsa di sottoscrizione o un nuovo ID utente.

### Conferma il risultato

1. Leggere nuovamente GET /channel con lo stesso Allievo, eseguendo il paging necessario per individuare la destinazione `data[].id`.
2. Conferma `attributes.isSubscribed=true` su tale canale.
3. Nell’interfaccia Allievo, controlla **Canali sottoscritti** per il canale.
4. Dopo un timeout o un errore, eseguire questa operazione di lettura prima di un&#39;altra richiesta di abbonamento.

### Paginazione, ordinamento, informazioni correlate ed errori

La scrittura non ha impaginazione, ordinamento o espansione di inclusione. La risposta fornisce `data:null` e metadati, non un oggetto sottoscrizione correlato. L&#39;accesso come amministratore non è supportato.

| Condizione | HTTP / messaggio | Recupero |
| --- | --- | --- |
| Contesto token errato o accesso negato | 401; Accesso non autorizzato | [Autenticazione e ruolo](#authentication-and-role) |
| Selezione del campo di risposta non valida | 400; chiave/valore di campo errato | [Selezione campi](#field-selection) |
| Richiesta rifiutata | 400; utilizza il titolo e le informazioni restituiti | [Errori di richiesta generici](#generic-request-errors) |
| Errore di elaborazione della richiesta | 500; si è verificato un errore interno | [Errori di richiesta generici](#generic-request-errors) |
| Servizio non disponibile | 503; Servizio non disponibile | [Servizio non disponibile](#service-unavailable) |

Non aggiungere un ID utente di destinazione o un corpo JSON per sottoscrivere un’altra persona. Una conferma dei metadati non è il campo dello stato di sottoscrizione corrente; confermate lo stato tramite il canale letto.

## Punto finale 9

**DELETE /canali/{id}/abbonamento**

### Scopo

Rimuovi l’abbonamento dell’Allievo che ha effettuato l’accesso a un canale. Si tratta di un&#39;azione di annullamento dell&#39;iscrizione, non dell&#39;eliminazione del canale.

| Ruolo | Disponibilità | ambito OAuth | Velocità supportata | Includi supporto |
| --- | --- | --- | --- | --- |
| Allievo | Supportato | Allievo:write | 15 richieste/minuto | Non supportato |
| Amministrazione | Non supportato | Non applicabile | Non applicabile | Operazione non disponibile |

### Prima dell’invio

1. **L’Amministratore di integrazione:** conferma l’Allievo:write e l’Allievo:read per il flusso di lavoro di rilettura.
2. **Allievo:** individua il canale desiderato in GET /channel e analizza `isSubscribed`. Sostituire il campione 410 con l&#39;ID canale restituito.
3. Utilizza lo stesso Allievo per annullare l’iscrizione e confermare. I controlli di gestione dei canali dell’amministratore sono separati da questa azione di abbonamento personale.

### Parametri e richiesta

| Parametro | Posizione | Necessario | Predefinito | Valori e gestione |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Nessuno | ID canale dai dati GET /channel[].id |

**Nessun corpo.** Nessun parametro di query obbligatorio.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/channels/410/subscription
```

**200** illustrativo, non 204, risposta:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/subscription"
  },
  "meta": {
    "channel_id": "410"
  }
}
```

### Conferma il risultato

1. Rileggere nuovamente GET /channel e individuare lo stesso canale, se necessario eseguendo il paging.
2. Conferma `attributes.isSubscribed=false`.
3. Nell’interfaccia Allievo, verifica che il canale non sia più visualizzato in **Abbonato**; l’esplorazione dei canali disponibili è separata dall’abbonamento.
4. Se la richiesta è scaduta o ha restituito un errore, controlla lo stato prima di inviarla di nuovo.

### Paginazione, ordinamento, informazioni correlate ed errori

Nessuna impaginazione, ordinamento o espansione di inclusione. Operazione non disponibile nel contesto di amministrazione. Il risultato sono i metadati e non una risorsa canale eliminata.

| Condizione | HTTP / messaggio | Recupero |
| --- | --- | --- |
| Contesto token errato o accesso negato | 401; Accesso non autorizzato | [Autenticazione e ruolo](#authentication-and-role) |
| Selezione del campo di risposta non valida | 400; chiave/valore di campo errato | [Selezione campi](#field-selection) |
| Richiesta rifiutata | 400; utilizza il titolo e le informazioni restituiti | [Errori di richiesta generici](#generic-request-errors) |
| Errore di elaborazione della richiesta | 500; si è verificato un errore interno | [Errori di richiesta generici](#generic-request-errors) |
| Servizio non disponibile | 503; Servizio non disponibile | [Servizio non disponibile](#service-unavailable) |

Non interpretare unsubscribe come una modifica alla configurazione del canale o presupporre che la risposta contenga un attributo `isSubscribed` aggiornato.

## Endpoint 10

**POST /canali/{id}/upvote**

### Scopo

Aggiungi l’Mi piace dell’Allievo che ha effettuato l’accesso al post di registrazione selezionato.

| Ruolo | Disponibilità | ambito OAuth | Velocità supportata | Includi supporto |
| --- | --- | --- | --- | --- |
| Allievo | Supportato | Allievo:write | 15 richieste/minuto | Non supportato |
| Amministrazione | Non supportato | Non applicabile | Non applicabile | Operazione non disponibile |

### Prima dell’invio

1. **Amministratore di integrazione:** confermare l&#39;Allievo:write; le chiamate di individuazione e conferma richiedono l&#39;Allievo:read.
2. **L&#39;amministratore:** conferma che il canale desiderato è visibile e che la relativa sorgente video è disponibile.
3. **Allievo:** seleziona un video che può essere aperto nell’esperienza Canali. Ottieni l&#39;ID del canale da GET /channel e la sua coppia bacheca/post da GET /channel/{id}/recordings.
4. Sostituire il canale 410, la scheda 720 e 93001 con i valori corrispondenti dell’account di prova. Non utilizzare l&#39;ID della risorsa di registrazione in postId.

### Parametri e richiesta

| Parametro | Posizione | Necessario | Predefinito | Valori e gestione |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Nessuno | ID canale da GET /channel. Non viene utilizzato per selezionare il post: `boardId` e `postId` eseguono questa operazione e l&#39;API non verifica che appartengano a questo canale |
| boardId | Richiesta | Sì | Nessuno | Attributi di registrazione corrispondenti.boardId |
| postId | Richiesta | Sì | Nessuno | Attributi di registrazione corrispondenti.postId; risolvi tramite postStats se necessario |

**Nessun corpo.** Invia entrambi i parametri di query con identificatori reali.

```http
POST https://learningmanager.adobe.com/primeapi/v2/channels/410/upvote?boardId=720&postId=93001
```

Risposta di Illustrative 200:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/upvote?boardId=720&postId=93001"
  }
}
```

### Conferma il risultato

1. Richiedi GET /channel/410/postStats con boardId=720 e postId=93001, utilizzando gli identificatori sostitutivi e lo stesso Allievo.
2. Conferma `meta.isLiked=true`. La risposta POST non contiene tale stato.
3. Facoltativamente, leggere GET /channel/mi piace, se necessario eseguire il paging e trovare l&#39;ID del post in `meta.likedPostIds`.
4. Nell’interfaccia Allievo, controlla il controllo **Like** del video o la voce corrispondente in **Like**.
5. Dopo un timeout o un errore, confermare lo stato corrente prima di riprovare.

### Paginazione, ordinamento, informazioni correlate ed errori

La scrittura non ha impaginazione, ordinamento o espansione di inclusione. Né un post né una registrazione vengono espansi nella risposta. Contesto amministratore non supportato.

| Condizione | HTTP / messaggio | Recupero |
| --- | --- | --- |
| Parametro di query obbligatorio mancante | 400; parametro mancante; nomi source.info boardId o postId | [Parametri query mancanti](#missing-query-parameters) |
| Contesto token errato | 401; Accesso non autorizzato | [Autenticazione e ruolo](#authentication-and-role) |
| Selezione del campo di risposta non valida | 400; chiave/valore di campo errato | [Selezione campi](#field-selection) |
| Impossibile completare la richiesta di votazione | 400; Errore Generico. Controlla i dati immessi. | [Errori di richiesta generici](#generic-request-errors) |

Il palo di destinazione viene selezionato dalla coppia bacheca/palo, non solo dal percorso del canale. Un ID post elencato non è una concessione di accesso. Non utilizzare una sola modifica del numero di like globale per confermare lo stato del chiamante; utilizza `isLiked` con lo stesso allievo.

## Punto finale 11

**DELETE /canali/{id}/upvote**

### Scopo

Rimuovi l’espressione like dell’Allievo che ha effettuato l’accesso da un post di registrazione. Questo non elimina il post, la registrazione o il canale.

| Ruolo | Disponibilità | ambito OAuth | Velocità supportata | Includi supporto |
| --- | --- | --- | --- | --- |
| Allievo | Supportato | Allievo:write | 15 richieste/minuto | Non supportato |
| Amministrazione | Non supportato | Non applicabile | Non applicabile | Operazione non disponibile |

### Prima dell’invio

1. **L’Amministratore di integrazione:** conferma l’Allievo:write e l’Allievo:read per il flusso di lavoro di individuazione e conferma.
2. **Allievo:** identifica il canale e la registrazione selezionati. Ottieni l’ID del canale, l’ID della scheda e l’ID del post-registrazione corrispondenti dalle letture del canale/della registrazione; analizza i postState se è necessario lo stato like corrente.
3. Sostituire il canale di esempio 410, la scheda 720 e il 93001. Utilizza lo stesso Allievo per la rimozione e la rilettura.

### Parametri e richiesta

| Parametro | Posizione | Necessario | Predefinito | Valori e gestione |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Nessuno | ID canale da GET /channel. Non viene utilizzato per selezionare il post: `boardId` e `postId` eseguono questa operazione e l&#39;API non verifica che appartengano a questo canale |
| boardId | Richiesta | Sì | Nessuno | Attributi di registrazione corrispondenti.boardId |
| postId | Richiesta | Sì | Nessuno | Attributi di registrazione corrispondenti.postId |

**Nessun corpo.** Entrambi i parametri di query sono obbligatori.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/channels/410/upvote?boardId=720&postId=93001
```

**200** illustrativo, non 204, risposta:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/upvote?boardId=720&postId=93001"
  }
}
```

### Conferma il risultato

1. Leggi postStats per la stessa coppia bacheca/post e Allievo; conferma `meta.isLiked=false`.
2. Se si utilizza l&#39;elenco dei post con Mi piace, page GET /channel/mi piace e confermare che il post di destinazione non è più in `meta.likedPostIds`.
3. Verifica il controllo **Like** del video nell’interfaccia dell’Allievo. Non dedurre il successo solo dalle modifiche al conteggio globale dei like.
4. Dopo un errore o un timeout, controlla lo stato prima di riprovare.

### Paginazione, ordinamento, informazioni correlate ed errori

Nessuna impaginazione, ordinamento o espansione di inclusione. La risposta non fornisce alcuna risorsa eliminata o aggiornata come. L&#39;accesso come amministratore non è supportato.

| Condizione | HTTP / messaggio | Recupero |
| --- | --- | --- |
| Parametro di query obbligatorio mancante | 400; parametro mancante; nomi source.info boardId o postId | [Parametri query mancanti](#missing-query-parameters) |
| Contesto token errato | 401; Accesso non autorizzato | [Autenticazione e ruolo](#authentication-and-role) |
| Selezione del campo di risposta non valida | 400; chiave/valore di campo errato | [Selezione campi](#field-selection) |
| Impossibile completare la rimozione del voto attivo | 400; Errore Generico. Controlla i dati immessi. | [Errori di richiesta generici](#generic-request-errors) |

Un ID percorso canale non sostituisce la coppia scheda/post corrispondente. Conserva questi identificatori dalla registrazione selezionata e non inviare un corpo JSON per scegliere un altro Allievo di destinazione.

## Punto finale 12

**POST /channel/{id}/view**

### Scopo

Invia una visualizzazione di registrazione-post per l’Allievo che ha effettuato l’accesso. L’evento utilizza l’ora corrente dell’Allievo e del server e non accetta un timestamp o un livello di visualizzazione selezionato dal client.

| Ruolo | Disponibilità | ambito OAuth | Velocità supportata | Includi supporto |
| --- | --- | --- | --- | --- |
| Allievo | Supportato | Allievo:write | 15 richieste/minuto | Non supportato |
| Amministrazione | Non supportato | Non applicabile | Non applicabile | Operazione non disponibile |

### Prima dell’invio

1. **L’Amministratore di integrazione:** conferma l’Allievo:write e l’Allievo:read per identificatore individuazione e rilettura.
2. **L&#39;amministratore:** conferma la visibilità del canale, l&#39;origine e il video previsto tramite l&#39;interfaccia Canali e **Prova ora**.
3. **Allievo:** ottiene l&#39;ID del canale da GET /channel e gli elementi boardId e postId della registrazione selezionati da GET /channel/{id}/recordings. Sostituire i campioni 410, 720 e 93001.
4. Invia una visualizzazione per un’interazione di visualizzazione video effettiva nel flusso di lavoro di Allievo approvato, anziché per ogni richiesta di elenco di canali. Se è necessario un confronto prima/dopo, leggi prima la voce di post visualizzato esistente dell’Allievo.

### Parametri e richiesta

| Parametro | Posizione | Necessario | Predefinito | Valori e gestione |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | Nessuno | ID canale da GET /channel. Non viene utilizzato per selezionare il post: `boardId` e `postId` eseguono questa operazione e l&#39;API non verifica che appartengano a questo canale |
| boardId | Richiesta | No; necessario per richiedere il tracciamento | Stringa vuota | Attributi di registrazione corrispondenti.boardId |
| postId | Richiesta | No; necessario per richiedere il tracciamento | Stringa vuota | Attributi di registrazione corrispondenti.postId |

**Nessun corpo. Invia sia boardId che postId.** Una richiesta senza entrambi i valori può restituire 200 senza registrare una visualizzazione.

```http
POST https://learningmanager.adobe.com/primeapi/v2/channels/410/view?boardId=720&postId=93001
```

Risposta di Illustrative 200:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/view?boardId=720&postId=93001"
  }
}
```

### Conferma il risultato

1. Leggi GET /canali/visualizzato con lo stesso Allievo e visualizza i risultati, se necessario.
2. Individua `meta.viewedPosts[].postId` per il post di destinazione e analizza `viewedAtMs`. Se hai registrato una voce precedente, confronta il timestamp restituito.
3. Se la voce è assente o invariata, verifica sia gli identificatori della query che il video desiderato nell’interfaccia dell’Allievo. Non considerare la risposta 200 del POST come conferma della memorizzazione di una visualizzazione.

Voce di read-back illustrativa all&#39;interno di una risposta di view-post:

```json
{
  "data": null,
  "meta": {
    "viewedPosts": [
      {
        "postId": "93001",
        "viewedAtMs": 1795348800000
      }
    ],
    "total": 1
  }
}
```

### Paginazione, ordinamento, informazioni correlate ed errori

La scrittura non ha impaginazione, ordinamento o espansione di inclusione. La risposta non contiene una risorsa view-event, un timestamp o un indicatore di persistenza. Il contesto di amministrazione non può chiamare l&#39;operazione.

| Condizione | HTTP / messaggio | Recupero |
| --- | --- | --- |
| Contesto token errato | 401; Accesso non autorizzato | [Autenticazione e ruolo](#authentication-and-role) |
| Selezione del campo di risposta non valida | 400; chiave/valore di campo errato | [Selezione campi](#field-selection) |
| Risposta 200 ma nessuna voce di visualizzazione confermata | Verifica dei risultati richiesta, non una garanzia di successo | [Visualizza risultato di tracciamento](#view-tracking-result) |

Gli errori di rilevamento possono essere soppressi mentre la richiesta restituisce ancora 200. I valori boardId/postId mancanti non sono un segnale di errore affidabile perché possono ignorare il tracciamento. Non inviare i campi userId, nowMs, watch duration, completed status o grading come corpo della richiesta; questa operazione non li accetta.

Un oggetto `viewedAtMs` archiviato è un timestamp di visualizzazione, non prova di riproduzione completa o completamento formale.

## Risoluzione degli errori

Leggere **stato HTTP**, `title` e tutti i `source.info` insieme. I corpi di errore possono utilizzare i dettagli di primo livello `status`, `title`, `source` e altri dettagli facoltativi. Non è necessario che ogni risposta contenga `code` o si supponga che ogni errore sia inferiore a `meta.error`.

Un token non valido, scaduto o privo dell&#39;ambito richiesto viene rifiutato prima, con HTTP 401 e il titolo `Execution Error`, prima dell&#39;esecuzione di qualsiasi controllo di corpo, parametro o paging. Una volta accettato il token, i corpi non corretti, i parametri di query obbligatori mancanti e gli errori di paging vengono segnalati come errori di richiesta. Il testo del commento viene controllato prima dell’invio del commento, mentre la selezione del campo di risposta può non riuscire dopo una scrittura. Controllare l&#39;esito di una scrittura prima di riprovare quando il completamento è incerto.

### Autenticazione e ruolo

**HTTP 401; titolo: Accesso non autorizzato.**

1. **Sviluppatore:** controllare l&#39;host regionale e l&#39;intestazione di autorizzazione. Utilizza un token di accesso per l’account previsto e l’Allievo che ha effettuato l’accesso, non un token del contesto di amministrazione.
2. **L’Amministratore di integrazione:** apre **Applicazioni**, analizza gli ambiti selezionati dell’applicazione e conferma l’Allievo:read o l’Allievo:write per l’operazione prevista. Un flusso di lavoro di scrittura e conferma richiede entrambe le concessioni corrispondenti.
3. **Sviluppatore:**: ottieni o autorizza il token del contesto dell’Allievo corretto tramite il normale flusso di lavoro OAuth, quindi riprova la richiesta appropriata. La modifica del selettore di ruolo nel riferimento API non modifica i privilegi di un token.
4. **Amministratore, quando è necessario controllare anche l’accesso ai contenuti:** esamina le **impostazioni dei canali**, l’impostazione **Visibile agli allievi** del canale e il video di destinazione con l’Allievo previsto.

I controlli del contenuto dell’Amministratore non ripristinano un token con contesto errato, scaduto o non valido. Un Autore non può sostituire le concessioni OAuth o rendere supportato l’accesso come amministratore per questi endpoint.

### Testo commento

**HTTP 400; titolo: richiesta non valida. Controllare URL, parametri e intestazioni; source.info: il testo del commento è obbligatorio.**

Corpo dell’errore abbreviato:

```json
{
  "title": "Bad request. Check url, params and headers",
  "source": {
    "info": "Comment text is required"
  }
}
```

1. **Sviluppatore:** utilizza Content-Type: application/json e un oggetto JSON con testo di primo livello.
2. **Sviluppatore:** fornire una stringa JSON non vuota. Rimuovere il wrapper dati/tipo/attributi se nasconde il valore di testo.
3. **Sviluppatore:** verifica che il testo non sia solo uno spazio vuoto. Non utilizzare null o un altro tipo JSON come sostituto del testo del commento.
4. **Sviluppatore:** invia nuovamente la richiesta corretta rispetto alla coppia bacheca/post dell&#39;account di test prevista, quindi confermala nel commento letto o nella discussione dell&#39;Allievo.

L’impostazione dell’interfaccia utente di Amministratore, Autore o Amministratore di integrazione non corregge il testo della richiesta vuoto o mancante. La sezione **Avvia discussione** dell’Allievo può confermare il video di destinazione, ma non corregge il corpo dell’API.

### Corpo JSON

**HTTP 400; titolo: formato non valido fornito per gli attributi/corpo. Controllare il payload di input.**

1. **Sviluppatore:** confermare che il corpo è JSON valido, con nomi di proprietà e valori stringa tra virgolette, senza virgole finali e senza commenti nel linguaggio di programmazione.
2. **Sviluppatore:** utilizza l&#39;oggetto flat pronto per incollare in [creazione di commenti](#endpoint-5), non una matrice JSON o una busta JSON:API.
3. **Sviluppatore:** impostato Content-Type: application/json. Mantieni gli identificatori di percorso/query all’esterno del corpo del testo.
4. **Sviluppatore:** correggere il payload e riprovare. Se si è verificato il timeout di un altro tentativo precedente, esaminare innanzitutto la discussione per evitare un commento duplicato.

Nessuna modifica dell’interfaccia utente di Amministratore o Autore corregge il JSON non valido. Gli ambiti dell&#39;applicazione non correggono la sintassi del corpo. Questa correzione è di proprietà dello sviluppatore.

### Tipi di supporti

**HTTP 400; titolo: tipi di supporto non supportati.**

1. **Sviluppatore:** richiedi il tipo di risposta documentato con Accept: application/vnd.api+json;charset=UTF-8.
2. **Sviluppatore:** per POST /channel/{id}/comments, invia Content-Type: application/json.
3. **Sviluppatore:** mantenere le cinque operazioni di coinvolgimento senza corpo prive di un corpo della richiesta JSON inventato.
4. **Sviluppatore:** ripete la richiesta formattata correttamente in un account di test; eseguite la verifica di rilettura della scrittura, se necessario.

Nessuna impostazione dell’account Amministratore, Autore o Amministratore di integrazione modifica il tipo di supporto richiesto. Correggere le intestazioni delle richieste anziché modificare le autorizzazioni del contenuto.

### Immissione di paging e di dati numerici

**HTTP 400; un errore di formato numerico può utilizzare Errore generico. Controlla i dati immessi. È possibile che venga superato un limite di pagina [limite] non corretto.**

1. **Sviluppatore:** utilizza il limite e l&#39;offset normali per le quattro operazioni di paging. Rimuovi pagina[limite], pagina[offset] e pagina[cursore]. Non selezionano queste pagine.
2. **Sviluppatore:** invia numeri interi, utilizzando il limite 1-500 e un pratico offset non negativo. Il testo non intero o non compreso nell&#39;intervallo non è un valore di richiesta valido.
3. **Sviluppatore:** ispezionare meta.limit e meta.offset, se forniti, oppure tenere traccia del limite di richieste applicato per gli elenchi con Mi piace/Visualizzati. Uno scostamento negativo normale diventa 0; non richiede una pagina prima della prima pagina.
4. **Sviluppatore:** scostamenti anticipati in passaggi di piccole pagine e interruzioni quando viene restituita una pagina vuota. Evitare scostamenti estremi che possono scostare l&#39;aritmetica.

Non esiste alcun controllo dell’interfaccia utente Amministratore o Autore per correggere i nomi dei parametri di richiesta o aumentare il limite di paging del canale. In particolare, un limite di pagine superato da pagina[limite]=20 non significa che il limite di pagine corretto sia limitato a 10.

### Selezione dei campi

**HTTP 400; titolo: chiave di campo non corretta o valore di campo non corretto.**

1. **Sviluppatore:** utilizza il modello di selettore corretto, ad esempio fields[channel], fields[channelRecording] o fields[channelComment].
2. **Sviluppatore:** seleziona i nomi esatti dei campi nella Sezione 6. Non trasformare gli ID attributo in percorsi di relazione e non si prevede che i campi filtrino gli elenchi di metadati.
3. **Sviluppatore:** testare il selettore su un GET prima di associarlo a una scrittura. Mantieni boardId, postId e sourceKey quando sono necessari per l’azione successiva.
4. **Sviluppatore:** se una scrittura ha restituito un errore di selezione del campo, controllare la sottoscrizione, come, il commento o la visualizzazione risultante prima di riprovare. È possibile che la modifica sia già avvenuta.

Nessuna impostazione Amministratore o Autore crea un campo di risposta non documentato. Lo Sviluppatore possiede il selettore e la navigazione delle risposte; concessioni OAuth aggiuntive non correggono un campo errato.

### Servizio non disponibile

**HTTP 503; titolo: Servizio non disponibile.**

1. **Sviluppatore:** confermare l&#39;host regionale e l&#39;endpoint previsto. Sospendi prima di ripetere una lettura; non interpretare 503 come prova che un oggetto non esiste.
2. **Sviluppatore:** recupera nuovamente l&#39;ID canale tramite GET /channel e i relativi identificatori di registrazione tramite GET /channel/{id}/recordings quando tali letture sono disponibili.
3. **Amministratore:** esamina le **impostazioni dei canali**, la visibilità del canale di destinazione, l&#39;URL di origine e le impostazioni di sincronizzazione. Utilizza **Prova ora** e verifica che il video di origine previsto sia ancora disponibile.
4. **Allievo e amministratore:** verificate lo stesso video nell&#39;interfaccia Canali Allievo. Ripristinare la configurazione di origine prevista quando necessario; non ampliare l&#39;accesso solo per eliminare un errore.
5. **Sviluppatore:** se l&#39;errore persiste, contatta il supporto con i dettagli della richiesta redatta, lo stato/titolo della risposta e un identificatore di richiesta disponibile. In caso di errore di scrittura, verificarne il risultato prima di un altro tentativo.

Un Amministratore di integrazione può confermare la configurazione dell’applicazione/del token quando necessario, ma i controlli di origine/video non ripristinano un token non valido. Gli autori non gestiscono le origini dei canali o ignorano le autorizzazioni dell’applicazione.

### Errori di richiesta generici

**Una richiesta può restituire HTTP 400 con errore generico. Controlla i dati immessi. o Si è verificato un errore interno. Le richieste di sottoscrizione possono restituire anche HTTP 500 con un errore interno. Utilizzare lo stato HTTP effettivo restituito.**

1. **Sviluppatore:** controllare il metodo, il percorso regionale, i nomi dei parametri supportati e il formato della richiesta. Utilizza un corpo di testo semplice solo per i commenti e nessun corpo per le altre scritture dell&#39;accordo.
2. **Sviluppatore:** ottieni nuovi identificatori di canali e registrazioni. Confermare che boardId e postId appartengano alla registrazione selezionata per questo flusso di lavoro; non sostituire un ID di risorsa di registrazione generato.
3. **Allievo:** apri il canale/video desiderato e analizza l’abbonamento pertinente, il controllo Like o il risultato di Avvia discussione prima di ritentare una scrittura.
4. **Amministratore, quando il contenuto di destinazione non è disponibile:** ispezionare **Canali**, visibilità, impostazioni di origine e **Test now**. Il ruolo di un Autore non ripristina la disponibilità del canale né autorizza l’operazione API.
5. **Amministratore dell’integrazione, quando il contesto del token o le concessioni devono essere controllati:** ispezionare **Applicazioni** e l’effettiva autorizzazione dell’Allievo. Non presumere un errore generico significa che sono necessarie più autorizzazioni.
6. **Sviluppatore:** se la richiesta e la destinazione supportate sono corrette ma l&#39;errore persiste, condividere i dettagli redatti con il supporto. Evitare le scritture ripetute mentre il risultato è incerto.

Un titolo generico non identifica una causa specifica. Un errore del campo di risposta dopo una scrittura è un altro motivo per controllare prima il risultato.

### Parametri di query mancanti

**HTTP 400; titolo: parametro mancante; source.info identifica boardId o postId.**

Esempio abbreviato di un boardId mancante:

```json
{
  "title": "Missing Parameter",
  "source": {
    "info": "boardId"
  }
}
```

1. **Sviluppatore:** ha letto il nome del parametro riportato, quindi invia sia boardId che postId per POST/DELETE /channel/{id}/upvote.
2. **Sviluppatore:** ottieni boardId dal canale o dagli attributi di registrazione selezionati e postId da GET /channel/{id}/recordings. Se postId è vuoto, utilizza boardId/sourceKey corrispondente con postStats e meta.postId solo quando viene restituito.
3. **Sviluppatore:** inserire gli identificatori nella query, non in un corpo JSON, e mantenere l&#39;ID del percorso del canale da GET /channel.
4. **Sviluppatore:** verifica la richiesta corretta e conferma isLiked tramite postStats con lo stesso Allievo.

Nessuna impostazione dell’interfaccia utente di Amministratore, Autore o Amministratore di integrazione fornisce un parametro di query mancante. Se il video non è disponibile, l&#39;amministratore può controllare l&#39;origine del canale con **Test now**, ma questo è diverso dalla correzione della richiesta.

### Letture vuote o incomplete

**Una risposta 200 può ancora richiedere un controllo contenuto o di navigazione della risposta.**

1. **Sviluppatore:** ha letto la busta corretta: data[] per le risorse, inclusa[] per le risorse di registrazione automatica e meta per gli ID e le statistiche di tipo Mi piace/Visualizzato. Non interpretare i dati :null come un errore di oggetto mancante.
2. **Sviluppatore:** utilizza una chiamata pulita o valori di paging semplice supportati. Confermare l&#39;ID canale selezionato e gli identificatori della scheda di registrazione/post corrispondenti.
3. **Amministratore:** controlla la funzionalità Canale, **Visibile agli Allievi**, il contenuto sorgente e **Verifica ora**. Un canale attivo può esistere nell’API senza un set di registrazione compilato.
4. **Allievo:** analizza lo stesso video e la relativa discussione. Un risultato corretto per i primi 20 commenti non è un’esportazione completa di discussioni.
5. **Sviluppatore:** non distingue le informazioni restituite da nessuna attività. Le statistiche senza meta.postId possono essere non risolte, i totali di registrazione possono descrivere solo una pagina corrente e le informazioni sulle attività automatiche possono essere incomplete.

Non offrire scritture di coinvolgimento con identificatori fabbricati o trattare il collegamento assente come prova che gli oggetti correlati non esistono.

### Visualizza risultato di tracciamento

**POST /channel/{id}/view può restituire 200 senza una visualizzazione archiviata.**

1. **Sviluppatore:** invia sia boardId che postId non vuoti dalla registrazione selezionata. Un ID canale da solo, un valore di query mancante o un corpo inventato non richiede la verifica prevista.
2. **Sviluppatore:** ha letto GET /channel/visualizzato con lo stesso Allievo. Sfoglia i risultati e individua il postId di destinazione e la relativa viewAtMs.
3. **Allievo e amministratore:** confermano che il video desiderato può essere aperto nei canali. L&#39;amministratore controlla la visibilità/configurazione dell&#39;origine e **Verifica ora** se il contenuto non è disponibile.
4. **Sviluppatore:** se la voce rimane assente o invariata, verificare con i dettagli della richiesta redatta prima di riprovare. La risposta POST non dispone di un indicatore di persistenza ed è possibile eliminare gli errori di tracciamento.
5. **Sviluppatore:** non fornisce un elemento nowMs, userId, risultato di completamento o livello selezionato dal cliente come corpo. Il rilevamento della vista utilizza l’ora corrente dell’Allievo e del server.

Una marca temporale di visualizzazione confermata non è una prova di riproduzione completa o di un risultato formale di completamento.

## Note importanti sull’utilizzo

- **Solo Allievo:** tutte e 12 le operazioni richiedono il contesto Allievo. Gli amministratori gestiscono i canali tramite l’interfaccia, non tramite questi endpoint.
- **Una scrittura JSON-body:** la creazione di commenti utilizza un oggetto di testo semplice e restituisce 201. Le altre cinque scritture di engagement non hanno corpo e restituiscono 200, incluse entrambe le operazioni DELETE.
- **Famiglia di ID corretta:** gli ID di canale, gli ID di risorsa di registrazione, gli ID di registrazione di origine, gli ID di post, gli ID di bacheca, gli ID di commento e gli ID utente non sono intercambiabili. Utilizzare la mappa di individuazione nella Sezione 5.
- **Nessuna richiesta di inclusione:** le registrazioni incluse automatiche non stabiliscono un percorso di inclusione. Per questi modelli non esistono espansioni nidificate o polimorfiche di relazione.
- **Paging normale:** utilizzare limit/offset. Non viene generato alcun link.next o cursore e nessuna posizione della pagina è un checkpoint di sincronizzazione durevole.
- **Set di registrazione automatico incompleto:** utilizzare pagine di registrazione dedicate quando sono necessari più video. I contatori e i contrassegni attività non sono un&#39;esportazione completa o un feed a stato non letto.
- **Pagina dei commenti corretta:** solo i primi 20 commenti vengono recuperati tramite questo endpoint. Controlla la discussione dell’Allievo per un commento pubblicato al di fuori della prima pagina.
- **Like e visualizzazioni specifiche del chiamante:** queste operazioni non accettano un ID utente di destinazione. L’elenco dei post con collegamenti è più ampio delle registrazioni dei canali e non è un test di accesso.
- **Nessuno stato corrente nelle conferme di scrittura:** rileggere la risorsa o i metadati pertinenti. Le risposte di abbonamento identificano meta.channel_id; le risposte upvote/comment/view richiedono una conferma separata.
- **Tentativi di ricerca dei risultati:** gli errori di selezione della risposta possono seguire una scrittura applicata e gli errori di visualizzazione possono essere nascosti da una risposta 200. Verificare lo stato prima di un altro tentativo.
- **Gestione del tempo a 64 bit:** tratta i millisecondi dell&#39;epoca come millisecondi, non come secondi o numeri interi a 32 bit. Gestisci attributi timestamp omessi senza sostituirli con zero.

## Creare flussi di lavoro comuni

### Creare tutte le visualizzazioni, sottoscritte e collegate

1. Leggere GET /channel con il paging semplice e conservare i dati di ciascun canale[].id, name, boardId e isSubscscription.
2. Associare automaticamente gli oggetti channelRecording forniti tramite attributes.channelId, mantenendo l&#39;identità di tipo/ID di ogni risorsa. Recupera pagine di registrazione dedicate quando sono necessari video aggiuntivi.
3. Compilazione **Sottoscritta** da canali con isSubscscription=true. Nessun filtro supportato per la sola sottoscrizione nella richiesta di elenco.
4. Leggete GET /channel/mi piace, aggiungete pagine all’elenco dei metadati e confrontate likePostIds con i valori recording attributes.postId disponibili.
5. Compilazione di **Mi piace** solo dalle registrazioni di canale disponibili corrispondenti. Il solo elenco degli ID collegati non fornisce metadati video né prova dell’accesso corrente.
6. Se è necessario un coinvolgimento precedente, leggere GET /channel/viewed e associare viewPosts[].postId a tali attributi di registrazione.

Per queste viste specifiche del chiamante non è richiesto alcun percorso di inclusione o parametro utente-destinazione.

### Creare un video dettagliato e una visualizzazione di discussione

1. Selezionare un ID di canale da GET /channel e un video da GET /channel/{id}/recordings.
2. Conserva l’ID della scheda della registrazione, il postId, il sourceKey, l’URL di riproduzione e lo stato di eliminazione. Se postId è vuoto, risolverlo tramite postStats utilizzando lo stesso boardId/sourceKey; non abilitare una scrittura con un post ID ipotizzato.
3. Leggi postStats per la coppia bacheca/post e visualizza i conteggi forniti e lo stato isLiked da meta.
4. Leggi i commenti per quella coppia. Visualizza il testo, il nome utente, le iniziali e la data di creazione specificati; tiene conto dei fallback del nome generico e del limite dei primi 20.
5. Utilizza l’URL di riproduzione restituito solo per una registrazione disponibile non eliminata con un URL non vuoto, rispettando i controlli di accesso dell’origine.
6. Per il coinvolgimento della visualizzazione effettiva, invia la richiesta di visualizzazione senza corpo e conferma separatamente la visualizzazioneAtMs del post.
7. Invia un commento JSON semplice quando l’Allievo sceglie di pubblicare, quindi confermalo nel commento leggi o avvia discussione.

Esempio di letture con identificatori fittizi:

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/recordings?limit=20&offset=0
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&postId=93001
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001
```

### Conferma ogni modifica del progetto

| Cambia | Richiesta di rilettura | Cosa confermare | Verifica dell’interfaccia utente dell’Allievo |
| --- | --- | --- | --- |
| Iscriviti | GET /channel; individua l’id di destinazione | attributes.isSubscscription=true | Canali sottoscritti |
| Annulla l’iscrizione | GET /channel; individua l’id di destinazione | attributes.isSubscscription=false | Canale rimosso dalla sottoscrizione |
| Mi piace | GET /channel/{id}/postStats con boardId/postId corrispondente | meta.isLiked=true; controllo likePostIds facoltativo | Controllo Video Like o scheda Mi piace |
| Rimuovi come | GET /channel/{id}/postStats con boardId/postId corrispondente | meta.isLiked=false; controllo likePostIds facoltativo | Controllo Video Like |
| Aggiungi commento | GET /channel/{id}/comments con boardId/postId corrispondente | Nuovo testo e commento; solo le prime 20 voci | Discussione di avvio video |
| Vista traccia | GET /canali/visualizzato | PostId e viewatMs corrispondenti | Conferma che il video desiderato può essere aperto; per la persistenza delle API è comunque necessaria la rilettura. |

Tutte le richieste di conferma richiedono l&#39;Allievo :read e lo stesso Allievo utilizzato per la scrittura. Pagina l&#39;elenco quando la destinazione non si trova sulla prima pagina. L’accesso all’interfaccia utente per Amministratori o Autori non sostituisce il contesto dell’Allievo.

### Aggiornare i metadati di registrazione

1. Leggi l&#39;elenco dei canali corrente e ottieni gli ID dei canali.
2. Per ogni canale selezionato, recuperate le pagine di registrazione dedicate successive utilizzando il limite/scostamento normale.
3. Mantieni gli ID delle risorse di registrazione come restituiti e abbina le risorse per tipo/ID all&#39;interno dei risultati. Non generare ID dividendo altri identificatori.
4. Conto per la modifica di pagine, campi omessi, registrazioni eliminate e risorse di attività automatiche sovrapposte. Non considerare recordingCount, isNew, activityType o un offset come un checkpoint di avanzamento delle modifiche.
5. Aggiorna l’abbonamento specifico dell’Allievo, per aggiungere Mi piace e visualizzare i metadati separatamente dalle informazioni di visualizzazione dei video condivisi. Non trapelare lo stato di coinvolgimento di un altro Allievo tramite la memorizzazione nella cache.

## Risoluzione dei problemi e preparazione per l’avvio

### Elenco di controllo per la configurazione e la richiesta

| Proprietario | Verifica | Pronto quando |
| --- | --- | --- |
| Amministratore di integrazione | Registrazione della domanda e concessioni | Sono selezionate le autorizzazioni di lettura/scrittura necessarie per l’Allievo; i token di amministratore non vengono utilizzati per le operazioni del Canale. |
| Sviluppatore | Richieste internazionali | Le autorizzazioni e le richieste utilizzano l’host assegnato dell’account |
| L’Amministratore | Configurazione canale | Funzionalità abilitate, set di visibilità previsto, test dei passaggi sorgente e video disponibili |
| Allievo e amministratore | Esperienza di apprendimento | L’Allievo che intende effettuare il test può trovare il canale e aprire il video |
| Sviluppatore | Individuazione Identificatore | Canale, scheda madre, post, registrazione e ID utente provengono dalle posizioni di risposta documentate |
| Sviluppatore | Navigazione delle risorse | dati, attributi, inclusi e metadati vengono gestiti separatamente; viene utilizzata la corrispondenza tipo/id |
| Sviluppatore | Paginazione | Vengono utilizzati un normale limite/offset; i limiti restituiti vengono rispettati; non viene utilizzato alcun collegamento o cursore successivo. |
| Sviluppatore | Richiesta di commento | Gestione corretta di testo non vuoto JSON, application/json e 201 |
| Sviluppatore | Scritture senza corpo | Le sottoscrizioni, i voti superiori e il tracciamento della vista utilizzano i percorsi/le query documentati senza i corpi JSON |
| Sviluppatore | Conferma scrittura | I risultati di abbonamento/mi piace/commento/vista vengono controllati con lo stesso Allievo prima dei tentativi |
| Sviluppatore | Gestione degli errori | Le informazioni sullo stato HTTP, sul titolo e facoltative vengono lette senza una busta di errore fissa |
| Sviluppatore | Gestione numerica | I millisecondi di epoca e gli ID numerici di canali/schede non vengono forzati nei campi timestamp a 32 bit |
| Sviluppatore | Privacy | Token, dettagli di autenticazione dell’origine, informazioni personali e URL con restrizioni vengono rimossi dai registri condivisi |

### Risolvere i sintomi comuni

| Sintomo | Verifica prima richiesta | Proprietario/controllo interfaccia utente applicabile |
| --- | --- | --- |
| Canale mancante dalla navigazione dell’Allievo | Lettura dei canali disponibili; conferma del contesto di Allievo regionale | Amministratore: funzione Canale, visibile agli allievi e almeno un video disponibile |
| Canale restituito ma nessun video visualizzato | Inspect è incluso separatamente e richiedi la pagina delle registrazioni dedicata | Amministratore: URL di origine, Test immediato, impostazioni di sincronizzazione |
| L’ID Mi piace non corrisponde a un video | Confronta postId, non registra data.id; utilizza i metadati di registrazione disponibili | Allievo: scheda Mi piace; Amministratore: disponibilità video prevista |
| Il commento non è nel risultato API | Conferma la coppia bacheca/post e ricorda il primo limite di 20 | Allievo: inizia la discussione; non pubblicare un duplicato |
| Le statistiche sono pari a zero senza ID post | Recupero degli identificatori di registrazione e utilizzo della risoluzione del codice sorgente, se necessario | Allievo: video previsto; Amministratore: disponibilità sorgente/video |
| La risposta della sottoscrizione non mostra lo stato | Leggi isSubscscription dall&#39;elenco dei canali | Allievo: scheda Iscritto |
| View POST restituisce 200 ma non viene confermata alcuna visualizzazione | Invia sia boardId che postId; leggi gli elementi visualizzati per lo stesso Allievo | Allievo/Amministratore: accesso video; verifica la persistenza separatamente |
| Nomi di query, intestazioni o JSON non validi | Correggere il formato della richiesta | Nessuna correzione dell&#39;interfaccia utente amministratore o autore; lo sviluppatore è proprietario della richiesta |

## Domande frequenti

**Un amministratore può chiamare le API dei canali con amministratore:read o amministratore:write?**
N. Tutte le 12 operazioni sono solo per allievi. Gli amministratori utilizzano l&#39;interfaccia Canali per gestire le definizioni e la configurazione dei canali. Il ruolo Amministratore di un utente nell’interfaccia utente non modifica un token di contesto dell’Allievo e un token Amministratore non è un superset di token dell’Allievo.

**Un autore può creare o configurare un canale tramite questi endpoint?**
N. La creazione, le origini, la visibilità e la sincronizzazione dei canali sono attività dell’interfaccia di amministrazione. Queste API non forniscono tali scritture e le autorizzazioni di autore non le autorizzano.

**Dove posso ottenere gli ID di canali, bacheche e post?**
Utilizzare i dati GET /channel[].id per il canale e gli attributi canale/registrazione selezionati.boardId per la scheda. Utilizza GET /channel/{id}/recordings attributes.postId per il post. Se postId è vuoto ma viene fornito un valore sourceKey, utilizzare postStats con tale valore boardId/sourceKey e leggere meta.postId quando viene restituito. La mappa completa si trova nella Sezione 5.

**È necessario includere=registrazioni per recuperare i video?**
N. GET /channel fornisce automaticamente le risorse di registrazione in incluse quando disponibili. L&#39;espansione di inclusione richiesta non è supportata. Utilizza l’endpoint di registrazione dedicato per le pagine successive; per queste operazioni non sono disponibili percorsi di bacheca, post, utente, nidificati o polimorfi.

**Perché una risposta corretta contiene dati:null?**
Alcune operazioni restituiscono informazioni in meta anziché in una risorsa: ID collegati, voci visualizzate, statistiche e conferme di abbonamento. Le operazioni di scrittura di commenti, upvote e visualizzazioni possono restituire dati:null con links.self e nessuna risorsa creata. Leggere il percorso di risposta corretto e utilizzare il GET di conferma appropriato.

**È possibile utilizzare dati/tipo/attributi JSON:API per un commento?**
N. Invia un oggetto JSON piatto con testo di primo livello, utilizzando Content-Type: application/json. Se si crea un commento, viene restituito 201. Gli altri cinque testi di fidanzamento non hanno corpo.

**È possibile richiedere la pagina dei commenti 2 o modificare il limite dei commenti?**
Non con questa operazione del canale. Recupera un numero fisso di primi 20 commenti a offset 0 e non espone alcun parametro di paging o ordinamento. Utilizza la sezione Avvia discussione del video dell’Allievo per confermare un commento che si trova all’esterno del primo risultato; non dedurre che non sia stato pubblicato.

**Perché la pagina[limit]=20 non riesce quando il limite dei canali supporta 500?**
Questi endpoint utilizzano il limite normale, non la pagina [limit]. Il nome della pagina [...] non controlla la pagina e può generare un errore di superamento del limite di pagine separato. Rimuovilo e invia limit=20 o un altro valore normale supportato.

**È possibile richiedere solo i canali sottoscritti o solo le registrazioni con Mi piace con un filtro?**
Nessun filtro supportato per queste visualizzazioni. La build Sottoscritta dal canale è impostata su Valori sottoscritti e su Piace confrontando i valori meta.likePostIds con i valori recording attributes.postId disponibili. L’elenco degli ID collegati è più ampio delle registrazioni del canale e non è un controllo delle autorizzazioni.

**Abilitato=falso significa che il canale è invisibile?**
Non da solo. I canali attivi possono essere restituiti con enabled=false. La sincronizzazione automatica e la visibilità dell’Allievo sono impostazioni separate; l’Amministratore verifica che gli Allievi siano visibili e la configurazione di origine prevista.

**Il conteggio zero dimostra che un post non ha attività?**
N. postStats può restituire zero valori predefiniti senza meta.postId quando nessun post è stato risolto. Recuperate nuovamente gli identificatori e confermate il video desiderato, anziché considerare quel risultato come prova di nessuna attività.

**Una risposta di 200 visualizzazioni dimostra la riproduzione completa o il completamento?**
N. Il tracciamento può essere saltato o non riuscito senza modificare la risposta 200. Conferma il timestamp di destinazione visualizzato-post tramite GET /channel/viewed. Una marca temporale di visualizzazione non stabilisce la durata del controllo, un livello o il completamento formale.

**È possibile utilizzare newCount, isNew o un offset di pagina come checkpoint di sincronizzazione?**
N. Le informazioni di registrazione/attività automatiche possono essere incomplete, le risorse sovrapposte mantengono la loro prima occorrenza e le pagine possono cambiare. Anziché considerare questi valori o cursori di altre famiglie di API come checkpoint durevoli, puoi utilizzare le letture e gli aggiornamenti intenzionali correnti.

**Perché summaryLabel è assente?**
Queste risposte non forniscono un valore summaryLabel. Costruire la visualizzazione in base al nome fornito, ai metadati di registrazione e ai conteggi senza richiedere tale campo. Gestisce gli altri attributi omessi separatamente dai valori zero, falso o stringa vuota espliciti.

## Risorse aggiuntive

- [Manuale per sviluppatori Adobe Learning Manager](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual)
- [Creazione di canali come amministratore](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/create-channels)
- [Scopri e interagisci con i canali come Allievo](https://experienceleague.adobe.com/en/docs/learning-manager/using/learner/discover-and-engage-with-channels)
- [Informazioni di riferimento sulle API di Swagger (USA)](https://learningmanager.adobe.com/docs/primeapi/v2/)
- [Riferimento API Swagger UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/)
- [Informazioni di riferimento sulle API di APAC Swagger](https://learningmanagerapac.adobe.com/docs/primeapi/v2/)
- [Informazioni di riferimento sulle API di France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/)

Utilizza il riferimento API per l’area geografica dell’account, seleziona il ruolo appropriato e mantieni le autorizzazioni e le richieste sull’host regionale assegnato.
