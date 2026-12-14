---
title: API dei profili di iscrizione a Adobe Learning Manager - Guida per gli sviluppatori
description: Crea profili di registrazione esterni, integra Allievi esterni e sposta gli Allievi tra i profili.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: enrollment profile
guide_version: v3
endpoint_count: 7
http_methods:
  - GET
  - POST
  - PATCH
source-git-commit: 3c82d70e8e5056291636b22f0f03fc926236caca
workflow-type: tm+mt
source-wordcount: '12353'
ht-degree: 4%
---

# API dei profili di registrazione Adobe Learning Manager

**URL della richiesta regionale:** Gli esempi di richiesta in questa guida utilizzano l&#39;area geografica degli Stati Uniti. Conferma l’area geografica dell’account e utilizza gli URL di richiesta internazionali corrispondenti. Gli esempi sono stati testati in un conto di regione USA e non sono stati testati separatamente nelle altre regioni.

**Risposte e limiti applicabili a ogni operazione in questa guida**

- **Formato errore.** Una risposta di errore API contiene lo stato HTTP, un `title` in inglese e un messaggio `source.info` con i dettagli. Un campo `code` viene restituito solo per gli errori &quot;l&#39;oggetto non esiste&quot;. Corrispondenza sullo stato e `title`.
- **Errori imprevisti.** Un errore imprevisto sul lato server restituisce HTTP 400 con il titolo `Generic Error. Check your input.`
- **Token di accesso rifiutato.** Una richiesta con token di accesso non valido, scaduto o con ambito insufficiente viene rifiutata dal servizio di autorizzazione con HTTP 401 e il titolo `Execution Error` prima che raggiunga l&#39;API.
- **Troppe richieste.** Le frequenze di richiesta mostrate nel riferimento API sono etichette informative. La tariffa applicata è configurata da Adobe Learning Manager e può variare a seconda dell’account, dell’applicazione o dell’utente. Le operazioni che non dispongono di una tariffa propria possono condividere un budget di richiesta per ogni utente e metodo HTTP. Una richiesta oltre il limite è stata rifiutata con HTTP 429 e il corpo `{"message":"429 Too many requests"}`, che non segue il formato di errore precedente. La risposta include `Retry-After` (il numero di secondi di attesa), `x-rate-limit` (la frequenza configurata) e `x-burst` (la frammentazione configurata). Attendere `Retry-After`, quindi riprovare più lentamente e con una concorrenza minore.

Collega clienti, partner, fornitori e altri Allievi esterni con Adobe Learning Manager. Le API dei profili di iscrizione consentono di creare profili di registrazione esterni, gestire le relative impostazioni, aggiungere Allievi e spostare gli Allievi tra i profili.

Questa guida descrive sette operazioni della famiglia di API **profilo di registrazione**. Tutti e sette richiedono un token OAuth con contesto amministratore. Gestiscono la registrazione esterna, non l’iscrizione a corsi o percorsi di apprendimento.

**Prima di iniziare:** utilizzare un account di test e identità di test approvate per le modifiche. Le impostazioni del profilo possono influire su registrazione, stato dell’Allievo, assegnazioni dei Manager e notifiche. Leggi le impostazioni correnti prima di PATCH e rileggi il risultato dopo ogni modifica.

[Apri il riferimento API Swagger per l’area dell’account](#test-in-the-swagger-api-reference).

## Sommario

1. [Ambito e mappa delle risorse](#scope-and-resource-map)
2. [Riferimento rapido e matrice dei ruoli](#quick-reference-and-role-matrix)
3. [Dipendenze della configurazione dell’amministratore e dell’integrazione](#admin-and-integration-setup-dependencies)
4. [Autenticazione, aree geografiche, privacy e sicurezza in scrittura](#authentication-regions-privacy-and-write-safety)
5. [Richieste, impaginazione, ordinamento e limiti](#requests-pagination-sorting-and-limits)
6. [Campi risorsa e riferimento identificatore](#resource-fields-and-identifier-reference)
7. [Endpoint 1: GET /externalProfiles](#endpoint-1)
8. [Endpoint 2: POST /externalProfiles](#endpoint-2)
9. [Endpoint 3: GET /externalProfiles/{id}](#endpoint-3)
10. [Endpoint 4: PATCH /externalProfiles/{id}](#endpoint-4)
11. [Endpoint 5: GET /externalProfiles/{id}/users](#endpoint-5)
12. [Endpoint 6: POST /externalProfiles/{id}/users](#endpoint-6)
13. [Endpoint 7: POST /externalProfiles/{id}/users/{userId}](#endpoint-7)
14. [Risorse correlate e include procedure dettagliate](#related-resources-and-include-walkthrough)
15. [Risoluzione degli errori](#troubleshoot-errors)
16. [Note importanti sull’utilizzo](#important-usage-notes)
17. [Creare flussi di lavoro comuni](#build-common-workflows)
18. [Preparazione per l&#39;avvio](#prepare-for-launch)
19. [Domande frequenti](#faq)
20. [Risorse aggiuntive](#additional-resources)

## Ambito e mappa delle risorse

Un profilo di registrazione esterno riunisce un collegamento di registrazione, un gestore di profili, le impostazioni di assegnazione dei posti, scadenza e registrazione per un pubblico esterno. Un profilo può essere utile a più Allievi. La creazione di un profilo non comporta di per sé la creazione di un Allievo o l’assegnazione di contenuti di apprendimento.

| Risorsa o concetto | Significato | Distinzione importante |
| --- | --- | --- |
| Profilo di registrazione esterno | Risorsa `externalProfile` restituita dalla famiglia | Non è l&#39;attributo del titolo del processo `profile` in un `user` |
| Allievo esterno | Un ALM `user` associato a un profilo di registrazione esterno | Non è un visitatore anonimo e non una risorsa per l’iscrizione al corso |
| Gestione profili | L’Allievo identificato dall’e-mail del gestore del profilo quando esiste l’utente corrispondente | Non inviare un override del manager durante la creazione di un utente del profilo |
| URL di registrazione | `url` generato per un profilo | Materiale di registrazione riservato; non un token di accesso OAuth |
| Chiave di accesso | `accessKey` generato utilizzato con l&#39;URL di registrazione | Non è l&#39;ID del profilo; non può essere ruotato tramite profile PATCH |
| Posti limitati | Allocazione profilo impostata da `seatLimit` | Non un limite di posti per le istanze del corso |
| Conteggio iscrizioni | Numero di utenti attivi associati al profilo | Non un conteggio delle iscrizioni ai corsi o di ogni stato utente |
| Abilitato | Controlla la disponibilità del profilo e partecipa all’attivazione/sospensione dell’Allievo | Diverso dalla sospensione della nuova registrazione |
| In pausa | Interrompe la nuova registrazione tramite il profilo | Non esegue l&#39;azione di attivazione/sospensione a livello di profilo di `enabled` |
| Scadenza | Data di scadenza del profilo | L’elaborazione del profilo scaduto può disattivare il profilo e sospenderne gli utenti |

### Limiti di questa famiglia

Queste sette operazioni non forniscono l&#39;eliminazione del profilo, un GET con un singolo membro sotto il percorso del profilo, spostamenti in blocco degli utenti, gestione delle password, un&#39;API di accesso, completamento della verifica e-mail o gestione dell&#39;iscrizione ai corsi. Per tali attività, utilizza l’interfaccia utente per amministratori supportata o la famiglia di API documentata separatamente. Non dedurre gli endpoint pubblici dalle azioni dell&#39;interfaccia utente.

## Riferimento rapido e matrice dei ruoli

I percorsi in questa guida sono relativi all&#39;host regionale seguito da `/primeapi/v2`. I nomi e i valori fanno distinzione tra maiuscole e minuscole. Gli ambiti OAuth sono concessioni di applicazioni e non semplicemente i ruoli che una persona può selezionare nell’interfaccia ALM.

| # | Funzionamento | Contesto Allievo | Concessione OAuth amministratore | Risposta corretta |
| --- | --- | --- | --- | --- |
| 1 | `GET /externalProfiles` | Non supportato | `admin:read` | `200`; `data` matrice di `externalProfile` |
| 2 | `POST /externalProfiles` | Non supportato | `admin:write` | `200`; uno `externalProfile` |
| 3 | `GET /externalProfiles/{id}` | Non supportato | `admin:read` | `200`; uno `externalProfile` |
| 4 | `PATCH /externalProfiles/{id}` | Non supportato | `admin:write` | `200`; uno `externalProfile` |
| 5 | `GET /externalProfiles/{id}/users` | Non supportato | `admin:read` | `200`; `data` matrice di `user` |
| 6 | `POST /externalProfiles/{id}/users` | Non supportato | `admin:write` | `200`; uno `user` |
| 7 | `POST /externalProfiles/{id}/users/{userId}` | Non supportato | `admin:write` | `201`; nessun corpo della risposta |

Il riferimento API dell’Allievo può mostrare il modello `externalProfile` senza esporre queste operazioni. Una definizione di modello non è l&#39;autorizzazione per chiamare un endpoint. L’accesso all’interfaccia utente di Autore, Manager o Amministratore di integrazione da solo non sostituisce il token del contesto amministratore e la concessione OAuth richiesti. L’accesso come Amministratore non è un superset universale delle API degli Allievi; segui le regole di autorizzazione di ogni famiglia API.

Per queste sette operazioni non è elencata alcuna frequenza numerica di richieste di amministrazione specifiche per endpoint. Non applicare una tariffa dalla famiglia di API utente o dagli endpoint dell’Allievo. Mantieni la concorrenza tra richieste e segui le istruzioni per la gestione delle risposte nella sezione [Richieste, impaginazione, ordinamento e limiti](#requests-pagination-sorting-and-limits).

## Dipendenze della configurazione dell’amministratore e dell’integrazione

### Preparare l’integrazione

1. L&#39;Amministratore di integrazione registra l&#39;applicazione in **Applicazioni** e seleziona le autorizzazioni di lettura/scrittura necessarie per l&#39;amministratore. Ottenere un token del contesto amministratore per l&#39;account desiderato.
2. L’Amministratore conferma l’area dell’account, i destinatari esterni e l’indirizzo e-mail del manager del profilo previsto. Utilizza gli indirizzi e-mail di prova approvati prima di inviare notifiche agli Allievi.
3. In **Amministratore > Utenti > Esterno**, esamina i profili esistenti, il loro stato, la scadenza, le impostazioni di registrazione e i **Posti usati**. Riutilizzare un profilo appropriato esistente invece di creare nomi duplicati.
4. Confermare se l&#39;account richiede un identificatore univoco utente. Stabilire quale sistema di identità fornisce tale valore e quali campi attivi esterni-Allievo sono abilitati.
5. Decidi separatamente se il profilo deve essere abilitato, se la registrazione deve essere sospesa, se è richiesta la verifica tramite e-mail e quali domini e-mail possono essere registrati.
6. Registra l’URL dell’immagine corrente e l’impostazione di inattività prima di qualsiasi PATCH del profilo. Se si omettono queste impostazioni, è possibile cancellarle.

### Creazione o ispezione di un profilo nell’interfaccia utente dell’amministratore

L&#39;amministratore può aprire **Utenti > Esterni > Aggiungi** per creare un profilo di registrazione esterno. Le impostazioni del profilo includono **Nome profilo**, **E-mail Manager**, **Limite partecipanti** e **Scadenza**. L&#39;opzione immagine e le **impostazioni avanzate** forniscono l&#39;immagine del profilo, i requisiti di accesso, i domini consentiti e le impostazioni di verifica e-mail.

La pagina Utenti esterni fornisce anche il controllo dello stato, l&#39;URL di registrazione e **Azioni > Pausa/Riprendi**. Seleziona **Posti utilizzati** per ispezionare gli Allievi. Per spostare un Allievo selezionato nell’interfaccia utente, utilizza **Azioni > Modifica profilo**.

### Mappa di dipendenza da configurazione a API

| Proprietario e impostazione | Impatto API | Guida all’integrazione |
| --- | --- | --- |
| Amministratore di integrazione: autorizzazioni e token dell’applicazione | Controlla l’accesso autorizzato alle API | Seleziona la concessione OAuth richiesta; se si cambia un selettore del ruolo di riferimento, non viene modificato alcun token. |
| Amministratore: stato abilitato per il profilo | La creazione dell’utente rifiuta i profili disabilitati; se si cambia lo stato, è possibile attivare o sospendere gli utenti del profilo | Verifica impatto Allievo prima di modificare `enabled` |
| Amministratore: Pausa/Riprendi | La creazione dell&#39;utente rifiuta i profili sospesi | Utilizzare `paused` per gestire nuove registrazioni, non come sostituzione di una decisione di stato abilitato |
| Amministratore: assegnazione dei posti | Influisce sui nuovi utenti e passa al profilo | Inspect **Posti usati** e comprende le diverse regole di conteggio nella sezione 5 |
| Amministratore: scadenza profilo | Influisce sulla registrazione e sull&#39;elaborazione del ciclo di vita dei profili scaduti | L’estensione della sola data non riattiva gli utenti sospesi |
| Amministratore: e-mail e iscrizione del manager | Influisce sulle relazioni gerarchiche; le modifiche del manager richiedono un membro profilo esistente idoneo | Controllare l&#39;elenco dei membri prima di modificare `managerEmail` |
| Amministratore: domini consentiti | Limita i domini e-mail dei nuovi utenti | Utilizza valori di dominio approvati esatti, ad esempio `@example.com` |
| Amministratore: verifica tramite e-mail | Influisce sui token di verifica e sulle notifiche degli Allievi | La creazione di un utente non dimostra che l’Allievo ha verificato l’indirizzo e-mail |
| Amministratore: impostazione inattività | Controlla l’eliminazione automatica degli Allievi esterni inattivi; vedi l’avvertenza nella Sezione 6 | Mantiene il valore `loginRequired` corrente durante l&#39;aggiornamento di un&#39;altra impostazione. Non impostare un valore a meno che l’eliminazione degli Allievi inattivi non sia approvata |
| Amministratore: immagine del profilo | Un valore PATCH immagine omesso può rimuovere l&#39;immagine esistente | Mantieni `imageUrl` corrente quando l&#39;immagine deve rimanere |
| Amministratore: UUID account e configurazione del campo attivo | Influisce sugli identificatori univoci richiesti e sui campi utente esterno accettati | Non presumere che le impostazioni di identità di un account si applichino a un altro |
| Amministratore: impostazioni gamification | La partecipazione al profilo dipende anche dalla configurazione dell’account | `gamificationEnabled` su questa risorsa è un&#39;impostazione di profilo, non un modo per ignorare la configurazione dell&#39;account |

Un Autore non possiede impostazioni di profilo esterno e non può correggere un errore di concessione OAuth, token o formato JSON tramite i controlli di creazione. L’amministrazione del profilo e la creazione di contenuti sono attività separate.

## Autenticazione, aree geografiche, privacy e sicurezza in scrittura

Utilizza l&#39;host assegnato al tuo account ALM per le richieste di autorizzazione e API. Non selezionare un&#39;altra area per risolvere un problema di autorizzazione o visibilità dei dati.

### Prova nel riferimento API Swagger

| Area Conto | Informazioni di riferimento sulle API Swagger | Host API |
| --- | --- | --- |
| USA | [Apri il riferimento API Swagger USA](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Apri il riferimento API Swagger UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Aprire il riferimento API Swagger APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Francia | [Aprire il riferimento API di France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. Apri il riferimento per l’area dell’account. In **Seleziona ruolo**, scegli **Amministratore** per le sette operazioni in questa guida. Se si seleziona **Allievo**, le operazioni non saranno disponibili per un token Allievo.
2. Seleziona **Autorizza** e utilizza l&#39;account corrispondente e le autorizzazioni dell&#39;applicazione approvate. Tieni privati i token e i segreti dell&#39;applicazione.
3. Espandere **profilo di registrazione**, aprire l&#39;operazione e immettere i valori di percorso e query. Per un’operazione JSON-body, utilizza l’esempio del corpo della richiesta separato nella relativa sezione dell’endpoint dopo aver sostituito i valori fittizi.
4. Seleziona **Prova!** per inviare la richiesta. Inspect **Richiedi URL**, il valore **Curl** generato, lo stato HTTP e il corpo della risposta. Il valore Curl viene visualizzato dal riferimento. Questa guida non richiede la copia o l&#39;esecuzione del valore.
5. Confermare l&#39;host regionale e l&#39;account previsto. Redigi token di accesso, informazioni personali, chiavi di accesso alla registrazione e URL di registrazione prima di condividere la richiesta o la risposta.

**Prova! invia una richiesta reale.** Utilizza un account di prova per la creazione, le modifiche al profilo, la creazione di utenti e gli spostamenti. Gli esempi seguenti utilizzano ID fittizi, e-mail ed identificatori univoci. Sostituiscile con valori approvati dal tuo account; i valori di esempio non stabiliscono che una richiesta abbia esito positivo. Gli esempi di risposta sono illustrazioni abbreviate, non esportazioni di account o una garanzia che ogni attributo facoltativo venga visualizzato.

### Intestazioni

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Per le tre scritture JSON-body, usa anche:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

Il POST di spostamento utente non ha **alcun corpo**. Non sostituire il parametro di query `targetEPId` richiesto con un attributo JSON.

### Privacy e privilegi minimi

- Mantieni i token di amministratore su un back-end affidabile. Non esporre un endpoint di inoltro che consente a un browser di inviare profili arbitrari o ID utente con credenziali di amministratore.
- Le e-mail del Profile Manager, gli elenchi di membri, i campi attivi, i metadati e le relazioni di reporting possono contenere informazioni personali o organizzative. Recupera e conserva solo ciò che serve all&#39;applicazione.
- Considera `accessKey` e il `url` generato come materiale di registrazione. Condividi un URL di registrazione valido solo con il pubblico a cui è destinato; non inserirlo in registri o analisi pubblici.
- Un URL di registrazione non è un&#39;autorizzazione per chiamare le API amministrative. Non allegare token di connessione durante la condivisione di un collegamento di registrazione.
- Utilizza il profilo e gli ID utente restituiti per l’account desiderato. Non tentare di spostare gli utenti tra account con questo flusso di lavoro.

### Trattamento sicuro delle scritture

Leggere la destinazione prima di aggiornarla o spostarla. Mantieni le modifiche previste e le impostazioni originali nel record dell’operazione dell’integrazione. Queste richieste non forniscono una chiave documentata di prevenzione della duplicazione.

Una modifica di Gestione profili può essere completata prima che venga rifiutato un altro campo PATCH fornito. La creazione di utenti esterni include anche aggiornamenti di follow-up. Dopo un errore, un timeout o una risposta interrotta, leggi il profilo o lo stato dell&#39;utente prima di decidere se riprovare. Non presumere che una risposta non riuscita indichi che non è stata apportata alcuna modifica.

Per una risposta di spostamento `201` senza corpo, non tentare di analizzare una stringa vuota come JSON. Confermare il risultato con letture separate.

## Richieste, impaginazione, ordinamento e limiti

### Formati di richiesta

| Funzionamento | Formato richiesta | Regola importante |
| --- | --- | --- |
| `POST /externalProfiles` | `data.type` e `data.attributes` | Tipo `externalProfile`; quattro attributi obbligatori |
| `PATCH /externalProfiles/{id}` | `data.id`, `data.type` e `data.attributes` | L’ID corpo deve identificare lo stesso profilo del percorso; conserva le impostazioni che non devono essere cancellate |
| `POST /externalProfiles/{id}/users` | `data.type` e `data.attributes` | Tipo `user`; nome e indirizzo e-mail richiesti; nessun `data.id` o override del manager |
| `POST /externalProfiles/{id}/users/{userId}` | Parametri percorso e query | Richiesto `targetEPId`; **nessun corpo** |
| Tutte le operazioni GET | Percorso e parametri di query supportati | Nessun corpo della richiesta |

Utilizzare l&#39;oggetto `data` esterno esattamente come illustrato negli esempi di scrittura. L&#39;inventario di un campo risposta non è un elenco di campi scrivibili. Non copiare una risposta di GET completa, un URL di registrazione generato, una chiave di accesso, un conteggio o relazioni in una richiesta di creazione.

### Paginazione e ordinamento

In questa famiglia vengono impaginati solo l’elenco dei profili e l’elenco degli utenti dei profili.

| Parametro o comportamento | Elenco profili | Elenco profili-utenti |
| --- | --- | --- |
| `page[offset]` | Numero intero non negativo. Valore predefinito: `0` | Numero intero non negativo. Valore predefinito: `0` |
| `page[limit]` | Predefinito `10`; fino a `100` senza `include` | Predefinito `10`; fino a `100` senza `include` |
| `page[cursor]` | Non supportato | Non supportato |
| Filtro batch `ids` | Non supportato | Non supportato |
| `sort` controllato dalla richiesta | Non supportato; i profili sono elencati per nome crescente | Non supportato; non dipende da un ordine di membri stabile |
| `include` | Nessuna espansione di risorse correlate | Nessuna espansione di risorse correlate |

Inizia con `page[limit]=10`. Utilizza dimensioni pagina positive per la scansione. Un valore `include` non vuoto riduce la convalida del limite di pagina a `10` ma non consente l&#39;espansione su questi endpoint. Lasciare `include` disattivato.

Per una pagina senza inclusione più grande:

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles?page[offset]=0&page[limit]=100
```

Per la pagina offset successiva, mantieni l’account, il ruolo, i filtri e le dimensioni della pagina. Preferisci `links.next` restituito se presente. Se l&#39;applicazione avanza gli offset, avanzare in base alle dimensioni di pagina richieste, evitare la ripetizione delle pagine e riconciliare i risultati in base al tipo di risorsa e all&#39;ID.

Gli elenchi non sono un feed modifiche durevole o un&#39;istantanea stabile. Le registrazioni, gli spostamenti, le modifiche di stato o le esclusioni simultanee possono modificare una scansione. Non memorizzare un offset come checkpoint di sincronizzazione durevole. Anche i cursori di altri endpoint ALM non sono checkpoint di sincronizzazione durevoli e non sono input per questi elenchi.

### Stati dell&#39;utente e numero di posti

| Valore o azione | Utenti conteggiati o restituiti |
| --- | --- |
| Profilo `enrollmentCount` | Utenti del profilo attivi |
| Elenco membri senza `filter.userStates` | `ACTIVE`, `DELETED` e `SUSPENDED` |
| Elenco membri con `filter.userStates=ACTIVE` | Solo utenti attivi |
| Verifica della capacità del profilo dei nuovi utenti | Conteggio attivo rispetto al limite di posti |
| Spostarsi in un profilo di destinazione | Gli utenti attivi e sospesi di destinazione utilizzano la capacità controllata dallo spostamento |

La lunghezza predefinita dell&#39;elenco membri non è pertanto intercambiabile con `enrollmentCount` o con la capacità di spostamento disponibile. Gli utenti rimossi vengono esclusi dai risultati dei membri e le esclusioni possono accorciare la pagina. Un elenco vuoto non è la prova che il profilo fornito esiste.

### Gestione dei limiti e della risposta

| Input o comportamento | Regola |
| --- | --- |
| Nome profilo | Al massimo `25` caratteri; utilizza un valore di ritaglio significativo |
| `seatLimit` | Numero JSON integrale da `1` a `99998` |
| Scadenza profilo fornita | Data futura rigorosamente precedente a `2032-12-31T18:29:59.999Z` |
| ID di profilo e di destinazione dello spostamento | Stringhe numeriche ottenute dalle letture o dalla creazione del profilo |
| Spostamento membro | Un utente del percorso per richiesta, non una matrice o un batch |
| Dimensioni pagina senza `include` | Fino a `100`; impostazione predefinita: `10` |
| Include nidificate in questa famiglia | Non supportato; non è applicabile alcuna indennità di profondità di inclusione |
| Frequenza di amministrazione specifica dell’endpoint | Nessuna frequenza numerica indicata |

Invia le date nel modulo dimostrata con timestamp in stile UTC, ad esempio `2028-12-31T18:29:59.000Z`. Scegliere un valore futuro all&#39;interno del limite consentito anziché riutilizzare una data di esempio precedente. Invia numeri e booleani come numeri JSON e booleani, stringhe non citate.

Non trattare l’assenza di un tasso numerico di endpoint come uso illimitato. Per una risposta HTTP `429`, rispettare `Retry-After` quando specificato e ridurre la concorrenza. Eseguire la quadratura dei risultati di scrittura prima di riprovare; utilizzare i tentativi limitati solo se l&#39;operazione e l&#39;errore lo rendono appropriato. Correggere gli errori di input prima di inviarli nuovamente.

## Campi risorsa e riferimento identificatore

### attributi externalProfile

Una risposta di profilo inserisce il relativo identificatore e tipo di risorsa in `data.id` e `data.type`. I campi seguenti sono inferiori a `data.attributes`. I valori facoltativi possono essere assenti; le risposte di creazione non sostituiscono un GET di follow-up quando si confermano le impostazioni predefinite memorizzate.

| Attributo | Tipo JSON | Indicazioni per il significato e la scrittura |
| --- | --- | --- |
| `name` | Stringa | Richiesto alla creazione; massimo 25 caratteri; può essere aggiornato |
| `managerEmail` | Stringa | Obbligatorio al momento della creazione; per modificarlo in seguito è necessario un membro attivo esistente idoneo del profilo abilitato |
| `seatLimit` | Intero | Obbligatorio durante la creazione. È possibile aggiornare i valori consentiti da `1` a `99998`. |
| `expiry` | Timestamp stringa | Obbligatorio al momento della creazione; un nuovo valore fornito deve essere con data futura e inferiore al limite superiore |
| `enabled` | Booleano | Se omesso, il valore predefinito è `true` per un nuovo profilo. La modifica può influire sullo stato membro |
| `paused` | Booleano | I nuovi profili iniziano senza pause; cambiano con PATCH dopo la creazione, non basandosi su un valore di creazione |
| `allowedDomains` | Matrice di stringhe | Suffissi e-mail approvati, ad esempio `@example.com`. Un indirizzo e-mail viene accettato quando termina con qualsiasi valore elencato; il confronto fa distinzione tra maiuscole e minuscole. Includi sempre il `@` iniziale: un valore come `example.com` accetta anche `user@notexample.com` e `@example.com` non accetta sottodomini come `user@mail.example.com`. Una matrice vuota rimuove la restrizione del dominio. |
| `verifyEmail` | Booleano | Il valore predefinito è `false` per un nuovo profilo; abilita il flusso di lavoro di verifica e-mail se è true |
| `gamificationEnabled` | Booleano | Il valore predefinito è `false` per un nuovo profilo; la partecipazione al profilo funziona con la configurazione dell&#39;account |
| `loginRequired` | Intero | Periodo di eliminazione automatica in giorni. L&#39;intervallo memorizzato è compreso tra 0 e 65535. Si applica solo quando è maggiore di 0 e un valore omesso indica nessun limite. Consulta l’avvertenza riportata di seguito. Se si omette questa opzione da PATCH, l’impostazione corrente viene cancellata. |
| `imageUrl` | URL stringa | Riferimento immagine profilo; omettendolo da PATCH è possibile rimuovere l&#39;immagine corrente |
| `enrollmentCount` | Intero | Conteggio utenti attivi; i valori forniti vengono ignorati durante la creazione del profilo e PATCH |
| `accessKey` | Stringa | È stata generata una chiave di accesso alla registrazione; impossibile modificarla tramite PATCH |
| `url` | URL stringa | URL di registrazione generato; utilizza il valore restituito anziché crearne uno |

>[!WARNING]
>
>`loginRequired` controlla l’eliminazione automatica.** Sebbene un profilo sia abilitato e `loginRequired` sia maggiore di 0, un processo pianificato elimina gli Allievi esterni attivi del profilo che non hanno alcun ruolo aggiuntivo e il cui ultimo accesso registrato è stato eseguito prima di quel numero di giorni. Imposta `loginRequired` solo quando l’Amministratore ha approvato l’eliminazione degli Allievi inattivi. Omettetela se non desiderate eliminare automaticamente e non copiate un valore da un esempio o da un altro profilo.

La risorsa profilo non ha relazioni da espandere. Utilizzare `data.type = externalProfile`; non aggiungere `attributes.type` come impostazione di registrazione o discriminatore di risorse alternativo.

### Regole di conservazione dei PATCH di profilo

| Campo | Se omesso da PATCH | Modifica deliberata |
| --- | --- | --- |
| `name`, `managerEmail`, `expiry` | Mantenimento del valore corrente; anche le stringhe vuote lo conservano | Fornire il nuovo valore e soddisfare le relative regole di convalida |
| `seatLimit` | Valore corrente mantenuto | Specificare un numero intero consentito |
| `accessKey` | Mantenimento del valore corrente; viene mantenuto anche da una stringa vuota | La rotazione non è supportata. È stata rifiutata una chiave diversa non vuota specificata |
| `allowedDomains` | Elenco corrente mantenuto | Fornire l&#39;elenco di sostituzione; `[]` rimuove la restrizione |
| `enabled`, `paused`, `verifyEmail`, `gamificationEnabled` | Valore corrente mantenuto | Fornisci `true` o `false` deliberatamente |
| `imageUrl` | L’immagine corrente può essere rimossa | Se l’immagine deve rimanere, copia l’URL corrente |
| `loginRequired` | L&#39;impostazione di inattività corrente è deselezionata | Copia il valore del giorno corrente se deve rimanere |
| `enrollmentCount` | Impostazione non scrivibile | Non inviarlo |

>[!IMPORTANT]
>
>Leggere prima il profilo. Mantiene l’URL dell’immagine corrente e il periodo di inattività quando aggiorna un campo non correlato. Mantenere gli stessi nomi di campo non fa sì che ogni campo omesso si comporti come un normale aggiornamento parziale.

### Campi di risposta utente

Gli elenchi membri e le risposte di creazione restituiscono `user`, non `externalProfile` e non una risorsa composita profilo-utente. `data` è una matrice per un elenco di membri e un oggetto per la creazione di utenti.

| Attributo o relazione | Tipo JSON | Significato |
| --- | --- | --- |
| `attributes.name`, `attributes.email` | Stringhe | Identità e nome visualizzato dell’Allievo |
| `attributes.userUniqueId` | Stringa | Valore identità univoco definito dall&#39;account; non `data.id` |
| `attributes.userType`, `attributes.state` | Stringhe | Popolamento utente e stato utente corrente; per la creazione di input vengono utilizzati `EXTERNAL` e `ACTIVE` |
| `attributes.profile` | Stringa | Valore profilo utente/qualifica; non ID profilo esterno |
| `attributes.avatarUrl`, `attributes.bio` | Stringhe | Riferimento e biografia di avatar |
| `attributes.uiLocale`, `attributes.contentLocale`, `attributes.timeZoneCode` | Stringhe | Preferenze di visualizzazione utente, lingua del contenuto e fuso orario |
| `attributes.fields`, `attributes.metadata` | Oggetti | Campi attivi e metadati utente configurati |
| `attributes.roles` | Matrice di stringhe | Etichette dei ruoli utente; non concessioni OAuth |
| `attributes.lastLoginDate` | Stringa timestamp | Data di accesso registrata alla restituzione |
| `attributes.pointsEarned`, `attributes.pointsRedeemed` | Interi | Valori dei punti di gamification quando restituiti |
| `attributes.gamificationEnabled` | Booleano | Valore gamification utente quando restituito |
| `attributes.enrollOnClick` | Booleano | Preferenze di iscrizione utente |
| `attributes.preferredResolution` | Stringa | Preferenza risoluzione utente |
| `attributes.binUserId` | Stringa | Identificatore di utente binario quando restituito; non l&#39;ID utente del percorso numerico |
| `relationships.account.data` | Oggetto identificatore risorsa | Collegamento account con `type=account` e il relativo `id` |
| `relationships.manager.data` | Oggetto identificatore risorsa | Se restituito, il collegamento del manager con `type=user` e il relativo `id` |

Si tratta di un inventario dei campi di risposta, non dell&#39;autorizzazione per inviare tutti questi valori durante la creazione dell&#39;utente. Utilizza gli input di creazione documentati nell&#39;endpoint [6](#endpoint-6) e utilizza le API utente documentate separatamente per altre attività di gestione degli utenti.

### Dove ottenere ogni identificatore

| Valore utilizzato in questa guida | Dove reperirlo | Come utilizzare questa funzione |
| --- | --- | --- |
| ID profilo di origine, ad esempio `22001` | `GET /externalProfiles` -> ogni `data[].id` o `POST /externalProfiles` -> `data.id` | Dettagli profilo/percorso PATCH e profilo di origine per le chiamate ai membri |
| ID profilo di destinazione, ad esempio `22002` | Lo stesso elenco di profili o la risposta di creazione del profilo di destinazione. Confermare con `GET /externalProfiles/{id}` | Valore di query `targetEPId` per uno spostamento |
| ID utente membro, ad esempio `74002` | `GET /externalProfiles/{id}/users` -> ogni `data[].id` oppure creazione membri -> `data.id` | Percorso di spostamento `{userId}` e ricerca `GET /users/{id}` |
| ID utente di Profile Manager, ad esempio `74001` | L&#39;elenco utenti del profilo o `relationships.manager.data.id` di una risposta utente autorizzata | Ricerca di utenti separati; identifica l’e-mail del manager corretto, non un’esclusione della creazione |
| ID account, ad esempio `1001` | Risposta utente autorizzato -> `relationships.account.data.id` | Corrispondenza di una risorsa conto inclusa; non è un parametro di input per questi sette endpoint |
| `userUniqueId` esistente | Autorizzato `GET /users/{id}` -> `data.attributes.userUniqueId` | Riconciliazione identità; non sostituire mai il valore numerico `data.id` |
| `userUniqueId` nuovo Allievo | Sistema di identità responsabile del valore univoco approvato del nuovo Allievo | Fornisci quando richiesto dall&#39;account di destinazione; un nuovo utente non ha un ID utente ALM esistente da cercare |
| E-mail del manager per una modifica | Il membro attivo esistente ha restituito `attributes.email`. Se necessario, utilizzare un `GET /users/{id}` autorizzato | Fornisci `managerEmail` solo dopo aver verificato l&#39;appartenenza e lo stato del profilo |

Memorizza gli ID esattamente come restituito, come stringhe. Non derivare un ID utente da un URL di registrazione, costruire un ID da un&#39;e-mail, dividere ID di risorse non correlati o confondere una chiave di accesso con un ID profilo. Queste operazioni non utilizzano gli ID di corso, percorso di apprendimento, certificazione, modulo o iscrizione a un corso.

## Endpoint 1

**GET /externalProfiles**

Elenca i profili di registrazione esterni per l’account dell’amministratore autenticato. Utilizzare questa operazione per individuare gli ID profilo e controllare le impostazioni di registrazione prima di apportare una modifica.

| Accesso o comportamento | Valore |
| --- | --- |
| Contesto Allievo | Non supportato |
| Concessione OAuth amministratore | `admin:read` |
| Frequenza specifica dell’endpoint | Nessuna frequenza di amministrazione numerica elencata |
| Corpo della richiesta | Nessuno |
| Operazione completata | `200`; `data` matrice di `externalProfile` risorse |
| Paginazione | Offset; offset predefinito `0`, limite `10` |
| Ordinamento | Nome profilo crescente; nessun parametro di query `sort` supportato |
| Includi | Nessuna espansione di risorse correlate |

### Parametri

| Parametro | Posizione | Necessario | Input predefinito e accettato |
| --- | --- | --- | --- |
| `page[offset]` | Richiesta | No | `0`; numero intero non negativo |
| `page[limit]` | Richiesta | No | `10`; utilizza un valore positivo fino a `100` senza `include` |

Non è richiesto alcun parametro ID account: il contesto autenticato determina l’account. Nessun input di ordinamento `ids`, `page[cursor]`, name-search o controllato da richiesta supportato in questa operazione.

### Richiesta senza inclusione

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles?page[offset]=0&page[limit]=10
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Risposta abbreviata

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/externalProfiles?page[offset]=0&page[limit]=10"
  },
  "data": [
    {
      "id": "22001",
      "type": "externalProfile",
      "attributes": {
        "name": "Partner Academy",
        "managerEmail": "casey.chen@example.com",
        "seatLimit": 50,
        "enrollmentCount": 0,
        "expiry": "2028-12-31T18:29:59.000Z",
        "enabled": false,
        "paused": false,
        "allowedDomains": ["@example.com"],
        "verifyEmail": true,
        "gamificationEnabled": false
      }
    }
  ]
}
```

Copia `data[].id` per un successivo spostamento di profilo, PATCH, elenco membri o origine/destinazione. Leggi `enrollmentCount` come numero di utenti attivi, non come dimensione di un&#39;esportazione di membri per tutti gli stati. Considera sensibili le chiavi di accesso e gli URL di registrazione restituiti anche se sono omessi da questo esempio.

### Paginazione, errori e avvertenze

Segui `links.next` quando restituito, mantenendo lo stesso contesto della richiesta. Un elenco di profili di account vuoto è un risultato valido. Non utilizzare l&#39;ordine delle pagine o un offset come checkpoint di sincronizzazione.

Gli scostamenti negativi, i formati numerici non validi e i limiti di pagina eccessivi generano errori di input; una pagina al di sopra del limite accettato genera `400` con titolo `Page limit exceeded`. Un ruolo non autorizzato genera `401` con titolo `Unauthorized Access`. Utilizza la sezione [Risoluzione degli errori](#troubleshoot-errors) per i passaggi di risoluzione ordinata.

Se i profili previsti sono assenti, prima di tutto conferma il contesto dell&#39;account e del token, quindi chiedi all&#39;amministratore di ispezionare **Utenti > Esterni**. Se si passa a un token Allievo o si aggiunge `include=users`, l’elenco dei profili non diventerà un’API per Allievi o per elenchi di membri.

## Endpoint 2

**POST /externalProfiles**

Crea un profilo di registrazione esterno e ottieni l’ID del profilo e l’URL di registrazione generato. Questo non crea il suo manager come utente né iscrive nessuno ai contenuti di apprendimento.

| Accesso o comportamento | Valore |
| --- | --- |
| Contesto Allievo | Non supportato |
| Concessione OAuth amministratore | `admin:write` |
| Frequenza specifica dell’endpoint | Nessuna frequenza di amministrazione numerica elencata |
| Corpo della richiesta | Oggetto JSON obbligatorio con `data` esterno |
| Operazione completata | `200`; una risorsa `externalProfile` |
| Paginazione, ordinamento, inclusione | Non applicabile; nessuna espansione di risorse correlate |

### Prerequisiti e valori da sostituire

1. L&#39;Amministratore di integrazione fornisce un token di contesto amministratore approvato con `admin:write`.
2. L’amministratore verifica se **Utenti > Esterni** ha un profilo esistente con il nome desiderato e verifica l’allocazione dei posti richiesta. I nomi dei profili devono essere distinti all’interno dell’account.
3. Scegli l’indirizzo e-mail e le impostazioni del dominio di un manager approvato. L’e-mail del manager non deve identificare un Allievo già creato al momento della creazione del profilo; la creazione di questo profilo non crea quell’Allievo.
4. Sostituisci il nome di esempio, l’e-mail, il dominio, la scadenza, il conteggio dei posti e le impostazioni facoltative con i valori di test desiderati. Il nome deve contenere un massimo di 25 caratteri e la scadenza deve essere futura entro il limite supportato.
5. In questo esempio viene creato in modo esplicito un profilo **disabled** in modo che le relative impostazioni possano essere esaminate prima di abilitarlo. Se `enabled` viene omesso, verrà utilizzato per impostazione predefinita un nuovo profilo `true`.

### Campi richiesta

| Campo | Necessario | Regola di input |
| --- | --- | --- |
| `data.type` | Sì | Valore letterale `externalProfile` |
| `data.attributes.name` | Sì | Stringa non vuota, massimo 25 caratteri |
| `data.attributes.managerEmail` | Sì | Stringa e-mail valida |
| `data.attributes.expiry` | Sì | Timestamp futuro rigorosamente prima di `2032-12-31T18:29:59.999Z` |
| `data.attributes.seatLimit` | Sì | Numero JSON integrale da `1` a `99998` |
| `data.attributes.enabled` | No | Booleano; valore predefinito `true` |
| `data.attributes.allowedDomains` | No | Matrice di stringhe di suffissi di dominio approvate; assente/vuoto indica nessuna restrizione di dominio |
| `data.attributes.verifyEmail` | No | Booleano; valore predefinito `false` |
| `data.attributes.gamificationEnabled` | No | Booleano; valore predefinito `false` |
| `data.attributes.loginRequired` | No | Periodo di eliminazione automatica in giorni; vedere l&#39;avvertenza nella sezione 6. Ometterlo a meno che non si intenda eliminarlo automaticamente |
| `data.attributes.imageUrl` | No | Riferimento a immagine di profilo approvato esistente, se utilizzato; non un caricamento di immagine |

Non inviare `data.id`, `enrollmentCount`, `accessKey` o `url` come impostazioni di creazione. Il profilo inizia senza pausa; se necessario, applicate una pausa tramite PATCH dopo la creazione.

### Metodo e percorso

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalProfiles
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

### Corpo della richiesta JSON

```json
{
  "data": {
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy",
      "managerEmail": "casey.chen@example.com",
      "expiry": "2028-12-31T18:29:59.000Z",
      "seatLimit": 50,
      "enabled": false,
      "allowedDomains": ["@example.com"],
      "verifyEmail": true,
      "gamificationEnabled": false
    }
  }
}
```

### Risposta abbreviata

La chiave e l’URL seguenti sono valori di esempio deliberatamente inutilizzabili. Utilizza i valori effettivi restituiti solo nel flusso di lavoro di registrazione approvato.

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy",
      "managerEmail": "casey.chen@example.com",
      "expiry": "2028-12-31T18:29:59.000Z",
      "seatLimit": 50,
      "enabled": false,
      "accessKey": "example-access-key-not-valid",
      "url": "https://learningmanager.adobe.com/eplogin?groupid=22001&accesskey=example-access-key-not-valid"
    }
  }
}
```

### Conferma il risultato

1. Registrare il `data.id` restituito; non calcolarlo dal nome o dall&#39;URL di registrazione.
2. Chiama `GET /externalProfiles/{id}` con questo ID e un token `admin:read`. Conferma il nome, l’e-mail del manager, la scadenza, i posti, lo stato abilitato, l’elenco dei domini, le impostazioni di verifica e il periodo di inattività.
3. In **Amministratore > Utenti > Esterno**, analizza il nuovo profilo e le relative impostazioni. L&#39;esempio rimane disattivato fino a quando non viene apportata una modifica intenzionale allo stato abilitato.
4. Abilitalo tramite l’interfaccia utente di PATCH o amministratore supportata solo quando è pronto per la registrazione. Controlla l’URL corrente/restituito prima di condividerlo con il pubblico approvato.

### Errori e avvertenze

Gli attributi obbligatori mancanti producono `400` con titolo `Field Missing`. Il dettaglio identifica un campo mancante. I tipi di attributo non validi producono `Field Type incorrect`. La convalida di nome/e-mail/data, i nomi di profilo duplicati e i controlli di allocazione della sede dell’account possono rifiutare la richiesta. L&#39;intervallo di sedili interi è più ristretto rispetto all&#39;accettazione di qualsiasi numero positivo.

La convalida dei quattro valori forniti procede attraverso il nome, l’e-mail del manager, la scadenza e il limite di posti dopo l’analisi dei campi della richiesta. Correggi tutti i valori obbligatori; non far dipendere un’applicazione dall’ordine di più errori di campi mancanti. Consulta la sezione [Risoluzione dei problemi](#troubleshoot-errors).

L’abilitazione di un profilo può attivare le notifiche al gestore dei profili. Se una risposta viene interrotta, leggere l&#39;elenco dei profili e individuare il record desiderato prima di crearne un altro. Non ripetere automaticamente la creazione del profilo dopo un timeout.

## Endpoint 3

**GET /externalProfiles/{id}**

Recupera le impostazioni per un profilo di registrazione esterno. Utilizzare questa chiamata prima di PATCH, prima di condividere un URL di registrazione e prima di selezionare una destinazione di spostamento.

| Accesso o comportamento | Valore |
| --- | --- |
| Contesto Allievo | Non supportato |
| Concessione OAuth amministratore | `admin:read` |
| Frequenza specifica dell’endpoint | Nessuna frequenza di amministrazione numerica elencata |
| Corpo della richiesta | Nessuno |
| Operazione completata | `200`; una risorsa `externalProfile` |
| Paginazione, ordinamento, inclusione | Non applicabile; nessuna espansione di risorse correlate |

### Parametri

| Parametro | Posizione | Necessario | Ingresso e sorgente |
| --- | --- | --- | --- |
| `id` | Tracciato | Sì | ID profilo numerico da `GET /externalProfiles` -> `data[].id` o creazione profilo -> `data.id` |

### Richiesta senza inclusione

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Risposta abbreviata

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy",
      "managerEmail": "casey.chen@example.com",
      "seatLimit": 50,
      "enrollmentCount": 0,
      "expiry": "2028-12-31T18:29:59.000Z",
      "enabled": false,
      "paused": false,
      "allowedDomains": ["@example.com"],
      "verifyEmail": true,
      "gamificationEnabled": false
    }
  }
}
```

### Come utilizzare il risultato

Lettura di `data.attributes`, non di `data.relationships.manager` o di una chiave `model` generica. Il gestore del profilo è rappresentato dall’attributo e-mail; l’elenco dei membri è un endpoint separato.

Mantenere l&#39;URL dell&#39;immagine corrente, se presente, e il valore `loginRequired` corrente prima di PATCH. Inspect `enabled`, `paused` e `expiry` separatamente: un valore abilitato non annulla una pausa o una data di registrazione scaduta.

### Errori e avvertenze

Un ID profilo non numerico genera `400` con titolo `Incorrect field value`. Un ID numerico inesistente (ad esempio su `GET /externalProfiles/{id}`) genera HTTP `404` con il titolo generico `An internal error occurred`. Nessun titolo dedicato non trovato. Un ruolo non autorizzato genera `401` con titolo `Unauthorized Access`. Se non è possibile recuperare un ID fornito, riscoprire il profilo con l&#39;elenco dei profili dell&#39;account e chiedere all&#39;amministratore di controllare **Utenti > Esterni**.

Una risposta vuota da `GET /externalProfiles/{id}/users` non sostituisce questa verifica esistenza/impostazioni. Gli attributi e i collegamenti facoltativi possono essere omessi dalle risposte abbreviate. Non dedurre un ID utente manager da `managerEmail` o un&#39;impostazione immagine da un avatar utente non correlato.

## Endpoint 4

**PATCH /externalProfiles/{id}**

Aggiorna le impostazioni di registrazione di un profilo, inclusi stato abilitato/in pausa, postazioni, scadenza, domini consentiti, verifica, impostazione di inattività, riferimento immagine o gestione profili idoneo.

| Accesso o comportamento | Valore |
| --- | --- |
| Contesto Allievo | Non supportato |
| Concessione OAuth amministratore | `admin:write` |
| Frequenza specifica dell’endpoint | Nessuna frequenza di amministrazione numerica elencata |
| Corpo della richiesta | Oggetto JSON obbligatorio con `data.id`, `data.type` e attributi previsti |
| Operazione completata | `200`; una risorsa `externalProfile` |
| Paginazione, ordinamento, inclusione | Non applicabile; nessuna espansione di risorse correlate |

**Leggi prima di PATCH:** Se si omette `imageUrl`, l&#39;immagine esistente, inclusa la risorsa immagine archiviata, può essere rimossa. Se si omette `loginRequired`, l&#39;impostazione di inattività viene cancellata. Copia i valori correnti nella richiesta quando devono rimanere. Gli altri campi dispongono di regole di conservazione separate nella sezione [Regole di conservazione dei PATCH di profilo](#profile-patch-preservation-rules).

### Parametri e identificatori del corpo

| Parametro o campo | Posizione | Necessario | Ingresso e sorgente |
| --- | --- | --- | --- |
| `id` | Tracciato | Sì | ID profilo numerico dall&#39;elenco dei profili o dalla risposta di creazione |
| `data.id` | Corpo JSON | Sì | Lo stesso ID di profilo del percorso, sotto forma di stringa |
| `data.type` | Corpo JSON | Sì | Valore letterale `externalProfile` |
| `data.attributes` | Corpo JSON | Sì per una modifica delle impostazioni | Impostazioni previste, con valori di immagine/inattività mantenuti quando necessario |

Non esiste una sostituzione di sola query per questo corpo JSON. Utilizzare gli attributi consentiti e le regole specifiche dei campi nella Sezione 6, anziché copiare l&#39;intera risposta del GET.

### Prerequisiti e valori da sostituire

1. Ottenere `admin:write` per la modifica e `admin:read` per i controlli prima/dopo.
2. Lettura di `GET /externalProfiles/22001`, sostituzione di `22001` con l&#39;ID restituito del profilo di test previsto. Mantieni le impostazioni correnti e verifica l’impatto con l’Amministratore.
3. Questo primo corpo è destinato al profilo di test **privo di immagini creato nell&#39;endpoint 2**, che non ha un periodo di inattività. Rinomina e abilita il profilo. Il corpo omette `loginRequired`, pertanto l&#39;eliminazione automatica rimane disattivata per questo profilo.
4. Per qualsiasi altro profilo, sostituisci il nome e le impostazioni deliberatamente. Se dispone di un&#39;immagine, aggiungi `imageUrl` con il suo URL corrente restituito per conservarla. Se è presente un periodo di inattività, aggiungi `loginRequired` con il valore corrente esatto per mantenerlo; se ometti, il periodo viene cancellato.
5. Gli stati dell’Allievo possono cambiare se si abilita o disabilita un profilo popolato esistente. Chiedere all&#39;amministratore di rivedere **Utenti > Esterni > Postazioni utilizzate** prima di modificare `enabled`.

### Metodo e percorso

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

### Corpo della richiesta JSON

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy East",
      "enabled": true
    }
  }
}
```

### Risposta abbreviata

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy East",
      "managerEmail": "casey.chen@example.com",
      "seatLimit": 50,
      "expiry": "2028-12-31T18:29:59.000Z",
      "enabled": true
    }
  }
}
```

Una risposta di aggiornamento può omettere attributi non forniti anche quando l&#39;impostazione memorizzata rimane invariata. Leggi nuovamente il profilo per confermare tutte le impostazioni, tra cui l&#39;immagine, la restrizione del dominio, la verifica, lo stato di pausa e il numero corrente di utenti attivi.

### Modificare il gestore dei profili

Una modifica dell’indirizzo e-mail del manager è supportata quando il profilo è abilitato e il manager proposto è un membro attivo esistente dello stesso profilo. Una nuova e-mail arbitraria non è sufficiente.

1. Utilizzare `GET /externalProfiles/22001/users?filter.userStates=ACTIVE` per identificare il manager proposto. Se necessario, ottenere l&#39;e-mail da un `GET /users/{id}` autorizzato utilizzando un ID utente restituito.
2. Conferma il profilo previsto e l’Allievo idoneo con l’Amministratore in **Utenti > Esterni > Postazioni utilizzate**. Utilizzare una modifica approvata dall&#39;account che non introduce un ciclo di creazione rapporti.
3. Il corpo successivo presuppone nuovamente che il profilo di test non contenga alcuna immagine e nessun periodo di inattività. Sostituisci l&#39;e-mail fittizia con l&#39;e-mail effettiva del membro attivo esistente. Se il profilo ha un periodo di inattività, aggiungi `loginRequired` con il valore corrente esatto; omettendolo, il periodo viene cancellato.

Metodo e percorso: `PATCH https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001`. Concessione OAuth richiesta: `admin:write`; mantieni le intestazioni JSON sopra riportate.

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "managerEmail": "morgan.patel@example.com"
    }
  }
}
```

Successivamente, GET il profilo per confermare `managerEmail`. Leggi gli utenti interessati tramite ricerche API utente autorizzate per confermare le relazioni di reporting e chiedere all&#39;amministratore di ispezionare i dettagli del membro.

**Importante:** una modifica del manager può avere effetto prima che una successiva convalida di chiave di accesso, nome, scadenza o postazione non riesca. Se possibile, separa le modifiche del manager da quelle non correlate. Dopo un aggiornamento del Manager non riuscito o interrotto, rileggi il profilo prima di riprovare.

### Conferma il risultato

1. GET lo stesso ID di profilo con `admin:read` e confronta ogni impostazione prevista con lo stato prima.
2. Verificare che le impostazioni che si desidera mantenere siano ancora presenti, in particolare `imageUrl` e `loginRequired`.
3. Per le modifiche dello stato abilitato, chiedere all’Amministratore di controllare gli stati degli allievi nel profilo. Per una modifica del manager, analizza l’e-mail del manager e i rapporti di reporting interessati.
4. Prima di aprire la registrazione per il pubblico, rivedi l’URL di registrazione corrente e le notifiche, se necessario.

### Errori, ordine di convalida e avvertenze

Il percorso deve essere numerico, l&#39;ID del corpo deve identificare lo stesso profilo e qualsiasi nome, e-mail del manager, scadenza o valore della sede fornito deve soddisfare le relative regole di convalida. Un elemento `accessKey` non vuoto fornito deve essere uguale alla chiave esistente. Un valore vuoto o omesso lo mantiene. Impossibile ruotare la chiave. `enrollmentCount` viene ignorato come impostazione di scrittura.

Dopo aver analizzato e confrontato il profilo, la convalida/modifica del manager avviene prima della convalida della chiave di accesso, del nome, della scadenza e del limite di posti. Per questo motivo un errore di input successivo non deve essere considerato come un rollback della modifica del manager.

I dettagli comuni di `400` includono `Incorrect id supplied in the body`, `accessKey can not be updated` e `Given Email does not belong to a valid user for the given external profile`. Un profilo disabilitato, un&#39;iscrizione al manager non valida o una condizione del ciclo di creazione rapporti può rifiutare una modifica del manager. Utilizza la sezione [Risoluzione degli errori](#troubleshoot-errors) per i passaggi e la proprietà specifici dell&#39;errore.

Utilizzare `paused` per l&#39;impostazione di sospensione/ripresa della registrazione. L’estensione di una scadenza non riattiva di per sé gli Allievi sospesi; esamina separatamente i risultati relativi allo stato e agli iscritti abilitati. La ridenominazione di un profilo popolato influisce anche sulle informazioni del profilo o del gruppo collegato, pertanto è necessario coordinare la modifica con l’Amministratore.

## Punto finale 5

**GET /externalProfiles/{id}/users**

Elenca gli utenti associati a un profilo di registrazione esterno. Utilizza gli ID utente restituiti per le letture dei dettagli utente autorizzate o per passare a un altro profilo. Questo endpoint elenca gli utenti della piattaforma, non le loro iscrizioni ai corsi.

| Accesso o comportamento | Valore |
| --- | --- |
| Contesto Allievo | Non supportato, incluso un Allievo esterno che richiede il proprio profilo |
| Concessione OAuth amministratore | `admin:read` |
| Frequenza specifica dell’endpoint | Nessuna frequenza di amministrazione numerica elencata |
| Corpo della richiesta | Nessuno |
| Operazione completata | `200`; `data` matrice di `user` risorse |
| Paginazione | Offset; offset predefinito `0`, limite `10` |
| Ordinamento | Nessun parametro di query `sort` supportato. Non dipende dall&#39;ordine dei membri stabile |
| Includi | Nessuna espansione di risorse correlate |

### Parametri

| Parametro | Posizione | Necessario | Predefinito e input |
| --- | --- | --- | --- |
| `id` | Tracciato | Sì | ID profilo dall&#39;elenco dei profili o risposta di creazione |
| `page[offset]` | Richiesta | No | `0`; numero intero non negativo |
| `page[limit]` | Richiesta | No | `10`; utilizza un valore positivo fino a `100` senza `include` |
| `filter.userStates` | Richiesta | No | `ACTIVE`, `DELETED`, `SUSPENDED` separati da virgole; i tre elementi vengono selezionati se omessi |

Utilizza i valori di stato maiuscoli esatti. Non presumere che l&#39;impostazione predefinita sia solo utenti attivi. Nessun filtro o input cursore `ids` supportato.

### Richiesta di pulizia senza filtro di inclusione o stato

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users?page[offset]=0&page[limit]=10
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Questa chiamata può restituire utenti attivi, eliminati e sospesi.

### Richiesta di sola attivazione

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users?filter.userStates=ACTIVE&page[offset]=0&page[limit]=10
Authorization: Bearer <admin-read-token>
```

### Utenti attivi e sospesi

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users?filter.userStates=ACTIVE,SUSPENDED&page[offset]=0&page[limit]=10
Authorization: Bearer <admin-read-token>
```

### Risposta abbreviata

Il collegamento del manager in questo esempio presuppone che l&#39;utente del profile manager corrispondente esista già.

```json
{
  "data": [
    {
      "id": "74002",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "email": "jordan.lee@example.com",
        "userType": "External",
        "state": "ACTIVE"
      },
      "relationships": {
        "account": {
          "data": {"id": "1001", "type": "account"}
        },
        "manager": {
          "data": {"id": "74001", "type": "user"}
        }
      }
    }
  ]
}
```

Leggere ogni `data[].id` come ID utente ALM. `relationships.manager.data` è solo il collegamento, non il record completo del manager. Per recuperare le informazioni correlate, utilizzare una ricerca autorizzata dell&#39;API utente come illustrato nella sezione [Risorse correlate e includere la procedura dettagliata](#related-resources-and-include-walkthrough). L&#39;aggiunta di `include=manager` a questo endpoint membro del profilo non comporta l&#39;espansione.

### Paginazione, errori e avvertenze

Mantieni `filter.userStates` e le dimensioni della pagina per tutta la durata della scansione. Segui i collegamenti di continuazione quando presenti e proteggi da pagine ripetute. Le esclusioni rimosse dall’utente possono abbreviare una pagina e le modifiche all’iscrizione simultanea possono alterare i risultati. Risolvere i controlli importanti delle appartenenze con le nuove letture di profili/utenti, anziché considerare una scansione offset come un’istantanea immutabile.

Un ID profilo numerico senza appartenenza corrispondente può restituire:

```json
{
  "data": []
}
```

Questo non dimostra che l&#39;ID profilo è valido. Confermare il profilo separatamente con `GET /externalProfiles/{id}`.

I valori di stato non corretti generano `400` con titolo `Field Type incorrect`. Gli scostamenti negativi, i numeri in formato errato e i limiti di pagina eccessivi sono anch’essi errori di input. Un ID di profilo non numerico produce `Incorrect field value`; un ruolo non autorizzato produce `401` con titolo `Unauthorized Access`. Consulta la sezione [Risoluzione dei problemi](#troubleshoot-errors).

Se un Allievo è inaspettatamente assente, controlla gli stati selezionati, ogni pagina pertinente e il profilo desiderato. L’Amministratore deve ispezionare **Utenti > Esterni > Postazioni utilizzate**. Non considerare `enrollmentCount` attivo del profilo come la dimensione prevista di un elenco di tutti gli stati.

## Punto finale 6

**POST /externalProfiles/{id}/users**

Crea un nuovo Allievo esterno in un profilo di registrazione esterno esistente. Questo non è un endpoint per associare un utente esistente tramite ID o per convertire un utente interno. Un Allievo esterno esistente può essere spostato tramite l’Endpoint 7 se idoneo.

| Accesso o comportamento | Valore |
| --- | --- |
| Contesto Allievo | Non supportato |
| Concessione OAuth amministratore | `admin:write` |
| Frequenza specifica dell’endpoint | Nessuna frequenza di amministrazione numerica elencata |
| Corpo della richiesta | Oggetto JSON obbligatorio con `data` esterno e tipo `user` |
| Operazione completata | `200`; una risorsa `user` con il relativo ID |
| Paginazione, ordinamento, inclusione | Non applicabile; nessuna espansione di risorse correlate |

### Prerequisiti e valori da sostituire

1. Ottenere `admin:write` per la creazione e `admin:read` per le letture di conferma.
2. Ottenere l&#39;ID del profilo da `GET /externalProfiles` o dalla creazione del profilo, quindi GET il profilo. Deve essere abilitato, non in pausa, non scaduto e avere la capacità per un nuovo Allievo attivo.
3. L&#39;amministratore controlla **Utenti > Esterni**, **Postazioni utilizzate**, domini consentiti e impostazioni di verifica. Conferma che l’account è disponibile per la creazione da parte dell’utente.
4. Utilizza un nuovo indirizzo e-mail approvato che non è già registrato nell’account. Verifica i record utente interni, esterni ed eliminati esistenti prima di trattare un conflitto e-mail come un problema di nuova registrazione.
5. Conferma il requisito di identificatore univoco dell’account. Utilizzare il corpo minimo solo quando l&#39;account non richiede `userUniqueId`. In caso contrario, utilizzare la variante di identificatore univoco seguente.
6. Sostituire `22001`, il nome di esempio, l&#39;indirizzo e-mail e qualsiasi identificatore univoco fornito con i valori di test approvati. Il nome è tagliato e non può essere vuoto o contenere solo spazi.

Il profilo determina il flusso di lavoro del manager. La creazione di un profilo con un’e-mail di Manager non crea il record utente di quel Manager. Per una relazione di manager popolata, assicurati prima che l&#39;utente del manager previsto esista in quel profilo.

### Parametri e campi corpo

| Parametro o campo | Posizione | Necessario | Regola di input |
| --- | --- | --- | --- |
| `id` | Tracciato | Sì | ID profilo numerico esistente da operazioni di lettura o creazione del profilo |
| `data.type` | Corpo JSON | Sì | Valore letterale `user` |
| `data.attributes.name` | Corpo JSON | Sì | Nome Allievo non vuoto |
| `data.attributes.email` | Corpo JSON | Sì | Indirizzo e-mail valido, non utilizzato e approvato |
| `data.attributes.userType` | Corpo JSON | No | Se specificato, esatto `EXTERNAL`. Se omesso, il valore predefinito è `EXTERNAL` |
| `data.attributes.state` | Corpo JSON | No | Se specificato, esatto `ACTIVE`. Se omesso, il valore predefinito è `ACTIVE` |
| `data.attributes.userUniqueId` | Corpo JSON | Condizionale | Obbligatorio se richiesto dall’account; utilizza un valore di identità univoco approvato |

Non inviare l&#39;override di `data.id`, `attributes.manager` o di una relazione di gestione. Non copiare i campi ruolo, avanzamento, punti o altri campi di risposta nella richiesta come set scrivibile presunto. Questi esempi utilizzano intenzionalmente gli input di registrazione documentati.

### Metodo e percorso

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

### Corpo JSON minimo

Utilizzare questo modulo quando l&#39;account non richiede un identificatore univoco dell&#39;utente separato.

```json
{
  "data": {
    "type": "user",
    "attributes": {
      "name": "Jordan Lee",
      "email": "jordan.lee@example.com",
      "userType": "EXTERNAL",
      "state": "ACTIVE"
    }
  }
}
```

### Corpo JSON quando è richiesto un identificatore univoco dell’utente

Il metodo e il percorso rimangono `POST https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users`, con `admin:write` e le stesse intestazioni JSON. Sostituire l’identificatore fittizio con il valore univoco di proprietà del sistema di identità dell’Allievo. Questo è un organismo alternativo per la stessa creazione, non una seconda richiesta da inviare dopo il corpo minimo.

```json
{
  "data": {
    "type": "user",
    "attributes": {
      "name": "Jordan Lee",
      "email": "jordan.lee@example.com",
      "userType": "EXTERNAL",
      "state": "ACTIVE",
      "userUniqueId": "11111111-2222-4333-8444-555555555555"
    }
  }
}
```

Se la funzionalità di identificatore univoco dell&#39;account è disattivata, un `userUniqueId` fornito viene ignorato come input di creazione. Non dipendere dall&#39;invio per abilitare la funzione dell&#39;account. Quando la funzione è attiva, è necessario correggere un valore mancante, vuoto o duplicato prima che la creazione abbia esito positivo.

### Risposta abbreviata

L&#39;esempio presuppone che l&#39;utente `74001` del manager esista già nel profilo. Leggere gli ID restituiti effettivi; non riutilizzare questi ID fittizi.

```json
{
  "data": {
    "id": "74002",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee",
      "email": "jordan.lee@example.com",
      "userType": "External",
      "state": "ACTIVE"
    },
    "relationships": {
      "account": {
        "data": {"id": "1001", "type": "account"}
      },
      "manager": {
        "data": {"id": "74001", "type": "user"}
      }
    }
  }
}
```

La richiesta utilizza `EXTERNAL` maiuscolo; un valore di visualizzazione restituito può essere `External`. Utilizzare il valore di richiesta richiesto anziché copiare nuovamente il valore di visualizzazione in un corpo di creazione.

### Conferma il risultato

1. Archivia `data.id` restituito come nuovo ID utente ALM. Non sostituire `userUniqueId`.
2. Leggi l&#39;elenco dei membri del profilo, selezionando `filter.userStates=ACTIVE` durante il controllo della nuova iscrizione attiva e individua l&#39;ID restituito.
3. Utilizzare un `GET /users/{id}` autorizzato per l&#39;ID restituito per controllare il collegamento di identità, stato e manager. Se è stato fornito un identificatore univoco richiesto dall&#39;account, confermare il valore restituito.
4. L’Amministratore controlla **Utenti > Esterni > Postazioni utilizzate**. Esamina il flusso di lavoro di verifica/notifica configurato; la creazione non dimostra la verifica tramite e-mail, l’accesso o un’interazione di registrazione completata da parte dell’Allievo.

### Ordine di convalida ed errori

La richiesta viene verificata per i campi obbligatori, l&#39;input dell&#39;ID utente/manager non consentito, il popolamento/stato consentito, il nome non vuoto e l&#39;indirizzo e-mail valido. I controlli di registrazione coprono quindi l&#39;esistenza del profilo, la disponibilità dell&#39;account, lo stato abilitato, lo stato di pausa, la capacità, la scadenza, la validità/univocità dell&#39;e-mail, l&#39;univocità dell&#39;identificatore univoco, i domini consentiti e l&#39;identificatore univoco richiesto dell&#39;account.

Esempi di informazioni di errore restituite includono `UserID should not be populated while creating the object.`, `UserType should be EXTERNAL only.`, `UserState should be ACTIVE only.`, `UUID is missing` e `User with this email-id is already registered`. La stessa formulazione `email-id provided is invalid` può identificare un dominio non consentito e un problema di formato e-mail. Utilizzare i controlli ordinati nella sezione [Risoluzione degli errori](#troubleshoot-errors).

La creazione include aggiornamenti utente di follow-up. Se si verifica un errore durante tali aggiornamenti, l’Allievo può rimanere creato. Dopo un timeout o un errore, controllare l&#39;elenco dei membri e l&#39;utente corrispondente prima di riprovare. Non creare una seconda identità né modificare l&#39;indirizzo e-mail di una persona esistente solo per eliminare una risposta di posta elettronica duplicata.

## Punto finale 7

**POST /externalProfiles/{id}/users/{userId}**

Sposta un Allievo esterno esistente da un profilo di registrazione esterno di origine a un altro profilo nell’account desiderato. Questa non è una richiesta per creare un utente, trasferire un’identità tra account ALM o spostare i record di iscrizione al corso.

| Accesso o comportamento | Valore |
| --- | --- |
| Contesto Allievo | Non supportato |
| Concessione OAuth amministratore | `admin:write` |
| Frequenza specifica dell’endpoint | Nessuna frequenza di amministrazione numerica elencata |
| Corpo della richiesta | **Nessun corpo** |
| Operazione completata | `201 Created`; nessun corpo della risposta |
| Paginazione, ordinamento, inclusione | Non applicabile; nessuna espansione di risorse correlate |

### Prerequisiti e valori da sostituire

1. Ottenere gli ID del profilo di origine e di destinazione da `GET /externalProfiles`. Confermare ciascuno tramite `GET /externalProfiles/{id}` nell&#39;account previsto.
2. Ottenere l’ID utente dell’Allievo dall’elenco dei membri del profilo di origine e non da un valore ipotizzato per ID, e-mail o titolo/profilo utente.
3. Conferma che l’Allievo appartiene al profilo di origine e non è il suo manager del profilo. Gli ID profilo di origine e di destinazione devono essere diversi.
4. L’Amministratore esamina l’allocazione delle postazioni del profilo di destinazione e gli utenti attivi/sospesi in **Utenti > Esterni > Postazioni utilizzate**. Gli utenti di destinazione sia attivi che sospesi contano per la capacità controllata da uno spostamento.
5. Esamina lo stato abilitato per la destinazione e le modifiche previste a livello di manager/profilo. Lo spostamento in un profilo disabilitato imposta l’Allievo spostato su `SUSPENDED`; una destinazione abilitata imposta l’Allievo su `ACTIVE`.
6. Sostituire l&#39;origine `22001`, l&#39;utente `74002` e la destinazione `22002` con gli ID restituiti. Utilizza un Allievo per richiesta.

### Parametri

| Parametro | Posizione | Necessario | Ingresso e sorgente |
| --- | --- | --- | --- |
| `id` | Tracciato | Sì | ID profilo di origine dall&#39;elenco dei profili o dalla risposta di creazione |
| `userId` | Tracciato | Sì | ID utente ALM numerico dall&#39;elenco dei membri del profilo di origine o dalla risposta di creazione dell&#39;utente |
| `targetEPId` | Richiesta | Sì | ID del profilo di destinazione diverso dall&#39;elenco del profilo o dalla risposta di creazione della destinazione |

### Richiesta: nessun corpo

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users/74002?targetEPId=22002
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Non inviare un corpo JSON, una matrice `userIds` o un attributo `targetEPId` sostitutivo. La destinazione appartiene alla stringa di query.

### Risposta corretta

```http
HTTP/1.1 201 Created
```

Nessuna risorsa di risposta da analizzare. Un client deve gestire questa operazione senza un errore di analisi JSON.

### Conferma il risultato

1. Leggere gli elenchi dei membri di origine e di destinazione utilizzando gli stati utente desiderati e tutte le pagine pertinenti. Confermare che l&#39;ID utente restituito non è più un membro dell&#39;origine ed è presente nella destinazione.
2. Utilizza un `GET /users/74002` autorizzato, sostituendo l’ID fittizio, per ispezionare il collegamento tra stato dell’Allievo e manager.
3. Chiedere all&#39;amministratore di confermare lo spostamento tra **Utenti > Esterni > Postazioni utilizzate** per il profilo di destinazione.
4. Verifica le notifiche e qualsiasi reporting/modifica di profilo/gruppo. L&#39;attributo `profile` dell&#39;utente non è un ID di appartenenza e può mantenere un valore del titolo del processo modificato in modo indipendente. Non utilizzare tale stringa da sola come prova dello spostamento.

### Errori e avvertenze

`targetEPId` mancante produce `400` con titolo `Missing Parameter`. I valori di origine/destinazione uguali generano `400` con titolo `Incorrect field value` e dettaglio `External profile ids can't be same.`. I valori di origine/destinazione non numerici generano un errore di input; gli ID utente in formato non valido possono produrre la risposta generica di errore di input.

Un utente esterno al profilo di origine, un profilo mancante, il gestore del profilo di origine o una capacità di destinazione insufficiente può rifiutare lo spostamento. Vedere la sezione [Risoluzione dei problemi](#troubleshoot-errors) per i controlli e i proprietari corrispondenti.

Lo spostamento non è un aggiornamento innocuo dell’etichetta di directory: lo stato degli Allievi, le relazioni di reporting, i valori predefiniti di profilo/gruppo e le notifiche possono cambiare. Se la risposta viene interrotta, controlla sia le iscrizioni che l&#39;utente prima di inviare nuovamente lo spostamento.

## Risorse correlate e include procedure dettagliate

### Includi supporto per operazione e ruolo

Le sette operazioni relative al profilo di registrazione non consentono di espandere `include`. Un profilo esterno non ha relazioni da espandere. Una risposta membro con collegamento utente non aggiunge il supporto per l&#39;endpoint membro o la relativa operazione di creazione.

| Funzionamento | Contesto Allievo | L’amministratore include il supporto | Metodo supportato per ottenere informazioni correlate |
| --- | --- | --- | --- |
| `GET /externalProfiles` | Non supportato | Nessuna espansione | Lettura degli attributi del profilo; utilizzo dell&#39;endpoint del membro separato per gli utenti |
| `POST /externalProfiles` | Non supportato | Nessuna espansione | Leggi l’ID profilo restituito |
| `GET /externalProfiles/{id}` | Non supportato | Nessuna espansione | Leggi le impostazioni del profilo e utilizza letture API separate per membri/utenti |
| `PATCH /externalProfiles/{id}` | Non supportato | Nessuna espansione | GET separatamente il profilo aggiornato e gli utenti interessati |
| `GET /externalProfiles/{id}/users` | Non supportato | Nessuna espansione | Utilizzare ogni ID utente restituito in una richiesta di dettagli utente autorizzata |
| `POST /externalProfiles/{id}/users` | Non supportato | Nessuna espansione | L&#39;utilizzo ha restituito `data.id` in una richiesta di dettagli utente autorizzata |
| `POST /externalProfiles/{id}/users/{userId}` | Non supportato | Nessuna espansione; operazione senza esito | Lettura separata di entrambe le iscrizioni e dell&#39;utente spostato |

Non aggiungere `include=users`, `include=manager` o un percorso di profilo nidificato a queste operazioni per recuperare una risposta composta. La presenza generica di un modello nel riferimento API non modifica il supporto dell&#39;endpoint.

### Chiavi JSON esatte

| Informazioni | Chiave da ispezionare |
| --- | --- |
| Profilo principale in una risposta di dettaglio/creazione/aggiornamento | `data`, con `data.type = externalProfile` |
| Profili in un elenco | Ogni oggetto in `data[]` |
| Impostazioni profilo | `data.attributes` o `data[index].attributes` |
| E-mail Gestione profili | `data.attributes.managerEmail`; non è una relazione di identificatore utente |
| Utenti in un elenco dei membri del profilo | Ogni oggetto in `data[]`, con `type = user` |
| Allievo appena creato | `data`, con `data.type = user` |
| Identificatore di Learning Manager | `data.relationships.manager.data` o il percorso equivalente in ogni elemento dell&#39;elenco |
| Identificatore account Allievo | `data.relationships.account.data` o il percorso equivalente in ogni elemento dell&#39;elenco |
| Le risorse estese da un’API utente di supporto includono | Livello principale `included[]`, corrispondente a `type` e `id` |

Un oggetto di concatenamento come `{"type":"user","id":"74001"}` non è un record di gestione completo. Un concatenamento mancante non è l&#39;autorizzazione per inventarne uno e un array `included` assente è normale su questi endpoint della famiglia.

### Inizia con la chiamata del membro del profilo

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users?filter.userStates=ACTIVE&page[limit]=10
Authorization: Bearer <admin-read-token>
```

Leggere i `id` di ogni membro. Se presente, un collegamento di gestione è in `data[index].relationships.manager.data`, non in `attributes.manager` e non in un campo generico `model`.

I seguenti esempi di espansione utilizzano l&#39;**API utente separata**, non un endpoint del profilo di registrazione. Utilizzano un contesto `admin:read` autorizzato. Dettagli utente dispone anche di un’operazione di lettura degli Allievi con autorizzazioni separate, ma le sue regole di visibilità non rendono gli endpoint dei membri del profilo accessibili agli Allievi.

### Leggi l&#39;utente senza includere

Utilizzare l&#39;ID utente restituito dall&#39;elenco o dalla creazione dei membri:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/74002
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": {
    "id": "74002",
    "type": "user",
    "attributes": {"name": "Jordan Lee"},
    "relationships": {
      "account": {
        "data": {"id": "1001", "type": "account"}
      },
      "manager": {
        "data": {"id": "74001", "type": "user"}
      }
    }
  }
}
```

Questa risposta pulita fornisce il collegamento, non gli attributi del manager completo. Utilizzare lo stesso contesto utente/account per il passaggio successivo.

### Aggiungi una relazione API utente supportata

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/74002?include=manager
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": {
    "id": "74002",
    "type": "user",
    "attributes": {"name": "Jordan Lee"},
    "relationships": {
      "manager": {
        "data": {"id": "74001", "type": "user"}
      }
    }
  },
  "included": [
    {
      "id": "74001",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "email": "casey.chen@example.com"
      }
    }
  ]
}
```

1. Lettura di `data.relationships.manager.data.type` e `.id`.
2. Trova l&#39;oggetto in `included[]` con **entrambi** `type = user` e `id = 74001`. La posizione della matrice non è la relazione.
3. Leggere `attributes.name` dell&#39;oggetto corrispondente e `attributes.email` consentito. Non cercare gli attributi di gestione all&#39;interno dell&#39;oggetto di concatenamento.
4. Se l&#39;oggetto correlato completo non è disponibile, gestisci il concatenamento come non risolto. Non crearne il nome, l’indirizzo e-mail o l’iscrizione all’account.

### Aggiungere un’altra relazione o un percorso API utente nidificato

Per richiedere anche l&#39;account dell&#39;utente tramite l&#39;endpoint di supporto:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/74002?include=manager,account
Authorization: Bearer <admin-read-token>
```

Risolvere il collegamento dell&#39;account separatamente: `relationships.account.data.type = account` e l&#39;ID restituito, ad esempio `1001`, corrispondono a un oggetto `included[]` di tipo `account` con tale ID. Non corrisponde solo per ID o si prevede che l&#39;oggetto account all&#39;interno dell&#39;oggetto di gestione.

Se il manager restituito ha una relazione di manager autorizzato, il percorso API utente può essere esteso:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/74002?include=manager,manager.manager
Authorization: Bearer <admin-read-token>
```

Il secondo ID manager deriva da `relationships.manager.data` del primo manager e non viene calcolato da `74001`. Tutte le risorse espanse rimangono nella matrice `included[]` di primo livello. Interrompi quando non viene restituito alcun gestore padre. Un percorso di inclusione valido non crea una relazione di reporting o non esegue l&#39;override delle autorizzazioni.

Usa nomi di relazioni nei percorsi: virgola indica un altro percorso richiesto; punto indica la successiva relazione. `data.relationships.manager`, `manager.attributes.name` e `included.manager` sono espressioni di navigazione JSON, non includono percorsi.

### Tipi di risorse fissi e dati mancanti

Queste radici profilo/membro non hanno una relazione polimorfica `model`. `externalProfile` è il tipo di profilo; un membro è `user`; un collegamento di gestione dell&#39;utente è `user`; il collegamento del relativo account è `account`. Non copiare `include=model`, `modelType` o una catena di inclusione di un oggetto di apprendimento da un&#39;altra famiglia API.

Assenza, null, collegamento vuoto, risorsa correlata non risolta e oggetto primario inesistente sono casi diversi. Le autorizzazioni dell’API utente di supporto e la visibilità dei campi sono ancora valide. La richiesta di dati correlati non è un’autorizzazione a esporre pubblicamente i dati personali né una prova della verifica tramite e-mail, dell’accesso dell’Allievo, del completamento del corso o di un risultato raggiunto.

## Risoluzione degli errori

### Leggere contemporaneamente le informazioni sullo stato HTTP e sugli errori

Una risposta di convalida input può utilizzare `status`, `title` e `source.info` di primo livello, ad esempio:

```json
{
  "status": "BAD_REQUEST",
  "title": "Incorrect field value",
  "source": {
    "info": "seatLimit must be greater than 0"
  }
}
```

Lo stato HTTP per questo esempio è `400`. Un valore JSON `status` non è un sostituto per il controllo dello stato HTTP. Non tutti gli errori contengono un dettaglio compilato, `code` o `errorId`; non è necessario un inviluppo `meta.error` fisso o utilizzare nomi di errore interni come codici di risposta universali. Escludi token, dati personali, collegamenti alla registrazione e dettagli di diagnostica dai registri condivisi.

Le tabelle distinguono gli errori di input locali, gli errori di registrazione e altri errori di profilo/spostamento. Un rifiuto di una regola business può utilizzare `500` o `412`, non solo `400`. Non ripetere automaticamente una scrittura perché lo stato è simile a un errore del server.

In caso di errore di scrittura, verificare innanzitutto se la modifica prevista è già stata apportata. Ciò è particolarmente importante per la creazione di utenti, le modifiche del profilo di gestione e gli spostamenti.

### Errori di richiesta e autorizzazione

| HTTP e titolo | Dettaglio o condizione | Si applica a | Risoluzione dei problemi e proprietario ordinati |
| --- | --- | --- | --- |
| `401` / `Unauthorized Access` | Il chiamante non dispone del contesto amministratore richiesto | Tutte e sette le operazioni | &#x200B;1. Sviluppatore: conferma l&#39;area dell&#39;account e il contesto del token. 2. Amministratore di integrazione: analizza **Applicazioni** e la concessione OAuth dell’amministratore richiesta; ottieni il token corretto. 3. Non cercare di risolvere il problema tramite un ruolo Autore o modificando solo **Seleziona ruolo**. |
| `400` / `Missing Parameter` | Parametro di query obbligatorio `targetEPId` assente | Sposta | &#x200B;1. Sviluppatore: inserisci `targetEPId` nella stringa di query utilizzando un ID di destinazione dall&#39;elenco dei profili. 2. Rimuovi un tentativo di sostituzione del corpo JSON. 3. Nessuna modifica dell’interfaccia utente amministratore/autore corregge un parametro di query mancante. |
| `400` / `Data object missing` | L&#39;oggetto esterno `data` è assente | JSON-body scrive | &#x200B;1. Sviluppatore: utilizza il wrapper `data` completo dell&#39;endpoint. 2. Mantieni gli attributi corretti `data.type` e obbligatori. 3. Per questo errore di formato non è necessaria alcuna modifica dell’interfaccia utente amministratore/autore. |
| `400` / `Field Missing` | Il dettaglio identifica un campo obbligatorio mancante, ad esempio `name`, `email`, `expiry`, `seatLimit` o PATCH `id` | JSON-body scrive | &#x200B;1. Sviluppatore: utilizza la tabella campo obbligatorio per questa operazione specifica. 2. Aggiungi ogni campo obbligatorio con il tipo JSON corretto. 3. Nessuna modifica dell’interfaccia utente amministratore/autore sostituisce un campo di richiesta mancante. |
| `400` / `Field Type incorrect` | Tipo JSON non corretto per un attributo | JSON-body scrive | &#x200B;1. Sviluppatore: usa numeri per i campi interi e vero/falso per i booleani. 2. Utilizzare matrici/oggetti solo se specificati dalla tabella dei campi. 3. Nessuna modifica dell’interfaccia utente amministratore/autore corregge un numero tra virgolette o un tipo di campo non valido. |
| `400` / `Field Type incorrect` | Il dettaglio identifica `filter.userStates` e i relativi valori consentiti | Elenco membri | &#x200B;1. Sviluppatore: invia solo lettere maiuscole `ACTIVE`, `DELETED` o `SUSPENDED`, separate da virgole in base alle esigenze. 2. Ometti il filtro per richiedere tutti e tre gli stati. 3. Amministratore: utilizza **Utenti > Esterni > Postazioni utilizzate** solo per confermare lo stato dell’Allievo previsto, non per modificare la sintassi delle query. |
| `400` / `Bad request. Check url, params and headers` | Input di paginazione negativo | I due elenchi | &#x200B;1. Sviluppatore: impostare `page[offset]` su zero o su un numero intero positivo e utilizzare una dimensione di pagina di scansione positiva. 2. Mantenete gli stessi filtri/dimensioni di pagina durante la scansione. 3. Nessuna impostazione dell’interfaccia utente amministratore/autore sostituisce la convalida dell’input di paginazione. |
| `400` / `Page limit exceeded` | Dettaglio: limite applicabile, `100` senza `include` o `10` con `include` non vuoto | I due elenchi | &#x200B;1. Sviluppatore: inizia con `page[limit]=10`. 2. Rimuovere `include`, che non espande questi endpoint. 3. Utilizzare al massimo `100` per una richiesta di elenco senza inclusione; non è richiesta alcuna sostituzione dell&#39;interfaccia utente per Amministratori/Autori. |
| `400` / `Incorrect field value` | Il controllo dell&#39;ID numerico non viene eseguito se l&#39;ID di profilo/origine/destinazione fornito non è valido | Dettagli profilo/PATCH/chiamate membri e spostamento | &#x200B;1. Sviluppatore: sostituire il valore con il profilo restituito esatto `data.id`. 2. Amministratore: conferma il profilo desiderato in **Utenti > Esterni** se un ID è stato selezionato in modo errato. 3. Non derivarlo da un nome, una chiave di accesso o un ID utente. |
| `400` / `Invalid format supplied for attributes/body, please check your input payload` | Impossibile leggere il corpo JSON | JSON-body scrive | &#x200B;1. Sviluppatore: controlla la sintassi JSON, la struttura dell&#39;oggetto e il tipo di contenuto richiesto validi. 2. Utilizzare un esempio di corpo completo invece di concatenare alternative. 3. Nessuna modifica dell’interfaccia utente amministratore/autore corregge il JSON non valido. |
| `400` / `Unsupported Media Types` | Negoziazione tipo di contenuto richiesta/risposta non riuscita | Richieste con intestazioni incompatibili | &#x200B;1. Sviluppatore: utilizza l’intestazione Accetta nella Sezione 4. 2. Per le scritture JSON-body, utilizza anche il Content-Type dimostrato. 3. Non modificare le impostazioni dell’account o dell’Autore per correggere le intestazioni. |
| `400` / `Method Not Supported` | Metodo non supportato per il percorso richiesto | Combinazione metodo/percorso errata | &#x200B;1. Sviluppatore: utilizza una delle sette combinazioni esatte metodo/percorso. 2. Non dedurre un DELETE pubblico o un profilo utente dettagliato GET. 3. Amministratore: utilizza l’attività dell’interfaccia utente supportata quando non appartiene a questa famiglia di API. |
| `400` / `Generic Error. Check your input.` | Conversione del numero non valida, forma del corpo errata o errore di un&#39;altra richiesta generica | Richieste con input non valido | &#x200B;1. Sviluppatore: riduci la richiesta alla forma percorso/query/corpo documentata e sostituisci gli ID con i valori restituiti. 2. Convalidare i tipi di numeri e `data.type`; leggere la destinazione prima di riprovare a scrivere. 3. Non esiste un parametro generale dell’interfaccia utente di amministrazione/autore che corregga l’input in formato non valido. |

Per un token mancante o scaduto, l’Amministratore di integrazione deve utilizzare il flusso di lavoro supportato per l’applicazione o il token. Non presumere che ogni errore di autenticazione abbia lo stesso corpo JSON dell’esempio di verifica del ruolo precedente.

### Convalida del valore del profilo

Queste righe coprono la creazione del profilo e i valori controllati durante la creazione di profile PATCH. In PATCH, le stringhe omesse o vuote per `name`, `managerEmail` e `expiry` mantengono il valore corrente. Le righe con stringa vuota seguenti descrivono la creazione e non un modo per cancellare tali campi PATCH. Viene mantenuta la formulazione esatta del messaggio restituito, inclusa l&#39;ortografia nel messaggio numerico.

| HTTP e titolo | Dettaglio o condizione esatti | Risoluzione dei problemi e proprietario ordinati |
| --- | --- | --- |
| `400` / `Bad request. Check url, params and headers` | `profile name can not be left empty` | &#x200B;1. Sviluppatore: fornisci un nome con taglio significativo. 2. Amministratore: conferma il nome del profilo desiderato in **Utenti > Esterni**. |
| `400` / `Bad request. Check url, params and headers` | `Maximum number of characters allowed in the profile name is 25` | &#x200B;1. Sviluppatore: accorcia il nome fornito al massimo a 25 caratteri. 2. Amministratore: approva il nome e verifica la presenza di un duplicato in **Utenti > Esterni** prima di inviare nuovamente il file. |
| `400` / `Bad request. Check url, params and headers` | `manager email id can not be left empty` | &#x200B;1. Sviluppatore: fornisci l&#39;e-mail non vuota prevista. 2. Amministratore: controlla l’e-mail di gestione profili in **Utenti > Esterni**; per una modifica, seleziona un membro attivo esistente idoneo. |
| `400` / `Bad request. Check url, params and headers` | `Email id provided is not correct` | &#x200B;1. Sviluppatore: correggi la sintassi dell’e-mail e rimuovi gli spazi vuoti indesiderati. 2. Amministratore: conferma l’indirizzo e-mail del manager nelle impostazioni del profilo; un autore non può sostituire la sintassi dell’e-mail. |
| `400` / `Incorrect field value` | `Only ISO-8601 date format is allowed e.g. (2032-12-31T18:29:59.999Z)` | &#x200B;1. Sviluppatore: invia una data reale nel modulo della marca temporale dimostrata, ad esempio `2028-12-31T18:29:59.000Z`. 2. Amministratore: approva la scadenza prevista nelle impostazioni del profilo esterno. |
| `400` / `Bad request. Check url, params and headers` | `Selected Date must be greater than the present date.` | &#x200B;1. Sviluppatore: sostituisci la scadenza fornita con un valore futuro. 2. Amministratore: verifica la finestra di registrazione del profilo in **Utenti > Esterni**. |
| `400` / `Bad request. Check url, params and headers` | `Selected Date can not be greater than 2032-12-31T18:29:59.999Z` | &#x200B;1. Sviluppatore: scegli un valore rigorosamente prima di tale data e ora; anche l’uguaglianza viene rifiutata. 2. Amministratore: approva una scadenza nella finestra supportata nelle impostazioni del profilo. |
| `400` / `Incorrect field value` | `seatLimit must be a valid numeber` | &#x200B;1. Sviluppatore: utilizza un numero JSON integrale nell’intervallo consentito. Anche i valori negativi non superano questo controllo. 2. Amministratore: conferma l’allocazione prevista in **Utenti > Esterni**. |
| `400` / `Incorrect field value` | `seatLimit must be greater than 0` | &#x200B;1. Sviluppatore: sostituire zero con un valore approvato compreso tra `1` e `99998`. 2. Amministratore: verifica le postazioni profilo e **postazioni utilizzate**. |
| `400` / `Incorrect field value` | `seatLimit must be less than 99999` | &#x200B;1. Sviluppatore: utilizza al massimo `99998`. 2. Amministratore: esamina l’allocazione e gli eventuali vincoli di capacità a livello di conto prima di approvare la modifica. |
| `400` / `Bad request. Check url, params and headers` | `id can not be left empty` | &#x200B;1. Sviluppatore: utilizza l’ID esatto del profilo non vuoto restituito da list/create. 2. Amministratore: conferma il record desiderato in **Utenti > Esterni**; non sostituire un nome di profilo. |
| `400` / `Creation failed. Check inputs.` | La creazione del profilo non ha restituito la risorsa creata prevista | &#x200B;1. Sviluppatore: leggi nuovamente l&#39;elenco del profilo dell&#39;account per il nome desiderato prima di riprodurlo. 2. Amministratore: analizza **Utenti > Esterni** e le impostazioni di creazione. 3. Inoltrare un errore ripetuto con informazioni di richiesta/stato non elaborate. |

Un valore JSON numerico non valido può essere rifiutato come `Field Type incorrect` prima dei controlli numerici specifici del sedile. Un valore di creazione richiesto mancante può essere rifiutato come `Field Missing` prima che il valore venga controllato. Non dipendere da un solo messaggio per ogni input non valido.

### Errori di creazione utente esterno

I messaggi di registrazione seguenti si riferiscono a `POST /externalProfiles/{id}/users`. Non applicare la mappatura stato/messaggio in modo indiscriminato a profile PATCH o spostamenti.

| HTTP e titolo | Dettaglio o condizione esatti | Risoluzione dei problemi e proprietario ordinati |
| --- | --- | --- |
| `400` / `Field Unexpected` | `UserID should not be populated while creating the object.` | &#x200B;1. Sviluppatore: rimuovi `data.id`. Questa chiamata crea un nuovo utente. 2. Per un utente esterno esistente, ottenere il relativo ID dall&#39;elenco dei membri di origine e utilizzare il flusso di lavoro di spostamento quando appropriato. 3. Amministratore: conferma l&#39;appartenenza all&#39;origine in **Utenti > Esterni > Postazioni utilizzate**. |
| `400` / `Field Unexpected` | `Manager details should not be populated while creating the object.` | &#x200B;1. Sviluppatore: rimuovi `attributes.manager` e non inviare un override della relazione di gestione. 2. Amministratore: analizza l’e-mail e l’iscrizione del manager del profilo esterno; se necessario, utilizza il flusso di lavoro di modifica del profile manager idoneo. |
| `400` / `Incorrect field value` | `UserType should be EXTERNAL only.` | &#x200B;1. Sviluppatore: utilizza `EXTERNAL` esatto oppure ometti il campo per utilizzarne l&#39;impostazione predefinita. 2. Amministratore: conferma che si tratta di un&#39;attività di registrazione esterna in **Utenti > Esterni**, non di creazione utente interno. |
| `400` / `Incorrect field value` | `UserState should be ACTIVE only.` | &#x200B;1. Sviluppatore: utilizza `ACTIVE` o ometti lo stato. 2. Amministratore: utilizza i controlli del ciclo di vita degli utenti supportati per altri stati; questo campo di creazione non è un bypass di gestione dello stato. |
| `400` / `Incorrect field value` | `User name cannot be set to empty or only spaces.` | &#x200B;1. Sviluppatore: fornisci il nome dell’Allievo non vuoto approvato. 2. Nessuna modifica dell’autorizzazione per l’interfaccia utente amministratore/autore corregge un valore di richiesta vuoto. |
| `400` / `Incorrect field value` | `Email of the user is invalid.` | &#x200B;1. Sviluppatore: correggi la sintassi dell’e-mail e gli spazi vuoti indesiderati. 2. Amministratore: conferma l’identità prevista; un’impostazione Autore non può sostituire la convalida dell’e-mail. |
| `400` / `Incorrect field value` | `User uuid cannot be set to empty or only spaces.` | &#x200B;1. Sviluppatore e proprietario dell&#39;identità: utilizza il valore univoco non vuoto previsto. 2. Amministratore: prima di riprovare, conferma il requisito di identità dell’account e il profilo o l’Allievo previsto. |
| `400` / `Bad request. Check url, params and headers` | `UUID is missing` | &#x200B;1. Sviluppatore: utilizza la variante corpo a identificatore univoco e il valore approvato del sistema di identità. 2. Amministratore: conferma il requisito di identificatore univoco del conto di destinazione e il profilo esterno previsto. 3. Non creare un ID utente ALM numerico o disabilitare i requisiti di identità per riutilizzare un corpo di esempio. |
| `400` / `Bad request. Check url, params and headers` | `User with this email-id is already registered` | &#x200B;1. Sviluppatore: cerca i risultati pertinenti dell&#39;utente autorizzato/membro per l&#39;identità esistente. 2. Amministratore: esamina **Utenti > Esterni**, **Utenti > Interni** e **Utenti > Pulizia utente**, a seconda dei casi. 3. Utilizza il processo approvato di utente esistente, spostamento o ripristino; non rinominare automaticamente l&#39;e-mail di una persona reale. |
| `400` / `Bad request. Check url, params and headers` | `User is already registered` | &#x200B;1. Sviluppatore e proprietario dell&#39;identità: controlla se l&#39;identificatore univoco fornito appartiene già a un utente. 2. Amministratore: analizza l’Allievo e l’account previsti anziché creare una seconda identità. 3. Eseguire la quadratura di una creazione precedentemente interrotta prima di riprovare. |
| `400` / `Bad request. Check url, params and headers` | `email-id provided is invalid` | &#x200B;1. Sviluppatore: controlla il formato della posta elettronica. 2. Amministratore: analizza **Utenti > Esterni > impostazioni profilo > Impostazioni avanzate** e l&#39;elenco dei domini consentiti. 3. Utilizzare un dominio approvato o correggere intenzionalmente la restrizione del profilo; la formulazione può rappresentare una sintassi errata o un dominio non consentito. |
| `400` / `Bad request. Check url, params and headers` | `External profile id is invalid` | &#x200B;1. Sviluppatore: riscopri il profilo con `GET /externalProfiles` e GET l&#39;ID restituito. 2. Amministratore: conferma il profilo in **Utenti > Esterni** nell&#39;account previsto. |
| `400` / `Bad request. Check url, params and headers` | `Given external profile is disabled` | &#x200B;1. Sviluppatore: leggere `enabled` prima di inviare nuovamente. 2. Amministratore: analizza lo stato del profilo in **Utenti > Esterni** e abilita solo quando approvato. 3. Non sostituire `state=ACTIVE` nel corpo dell&#39;utente per sovrascrivere un profilo disabilitato. |
| `400` / `Bad request. Check url, params and headers` | `Given external profile is paused` | &#x200B;1. Sviluppatore: leggi lo stato di pausa del profilo. 2. Amministratore: analizza **Utenti > Esterni > Azioni > Riprendi** e riprendi la registrazione solo se previsto. 3. Mantieni stato abilitato e stato di pausa come controlli separati. |
| `400` / `Bad request. Check url, params and headers` | `External profile is expired` | &#x200B;1. Sviluppatore: GET il profilo e analizza lo stato di scadenza e corrente. 2. Amministratore: approva qualsiasi estensione in **Utenti > Esterni**. 3. Rivedi i risultati disabilitati/sospesi separatamente; l’estensione della sola data non riattiva gli utenti. |
| `400` / `Bad request. Check url, params and headers` | `Seat limit for the given external profile is exceeded` | &#x200B;1. Sviluppatore: confronta il conteggio attivo con il limite di partecipanti del profilo. 2. Amministratore: analizza **Utenti > Esterni > Postazioni utilizzate** e approva la capacità o un altro profilo previsto. 3. Non ritentare ripetutamente la creazione per competere per un posto. |
| `400` / `Bad request. Check url, params and headers` | `Account is locked` | &#x200B;1. Sviluppatore: conferma l&#39;account previsto e interrompi la creazione ripetuta dell&#39;utente. 2. Amministratore: conferma la disponibilità dell’account e coordina con il supporto di Adobe quando l’accesso all’account richiede assistenza. 3. Nessuna impostazione Autore o campo JSON sblocca l’account. |

La verifica tramite e-mail è un flusso di lavoro separato, non un errore da ignorare tramite un nuovo invio della creazione dell’utente. Quando è richiesta la verifica, l’Amministratore deve ispezionare l’impostazione configurata e l’Allievo deve seguire la notifica di verifica approvata.

### Errori di PATCH del profilo e di spostamento

| HTTP e titolo | Dettaglio o condizione | Si applica a | Risoluzione dei problemi e proprietario ordinati |
| --- | --- | --- | --- |
| `400` / `Bad request. Check url, params and headers` | `Incorrect id supplied in the body` | PATCH | &#x200B;1. Sviluppatore: rendi `data.id` uguale all&#39;ID del profilo del percorso, utilizzando il risultato del GET corrente. 2. Amministratore: conferma il profilo desiderato in **Utenti > Esterni** prima di una nuova scrittura. |
| `400` / `Bad request. Check url, params and headers` | `accessKey can not be updated` | PATCH | &#x200B;1. Sviluppatore: rimuovi la chiave di accesso dalla modifica o mantieni la chiave corrente esatta, se è inclusa. 2. Amministratore: analizza l’URL di registrazione esistente; questa operazione non fornisce una rotazione delle chiavi. |
| `400` / `Bad request. Check url, params and headers` | `Given Email does not belong to a valid user for the given external profile` | Modifica del manager | &#x200B;1. Sviluppatore: ottieni iscritti attivi dello stesso profilo e utilizza l&#39;e-mail dell&#39;iscritto previsto. 2. Amministratore: conferma l’iscrizione e lo stato del profilo tramite **Utenti > Esterni > Postazioni utilizzate**. 3. Non utilizzare una nuova e-mail arbitraria come modifica del manager. |
| `400` / `Bad request. Check url, params and headers` | Un dettaglio segnalato può leggere `User with email id morgan.patel@example.com has a cyclic dependency and hence managerEmail can not be updated`; l&#39;e-mail è illustrativa | Modifica del manager | &#x200B;1. Sviluppatore: leggi nuovamente il profilo per stabilire il manager corrente dopo la richiesta non riuscita. 2. Amministratore: analizza il manager proposto e le relazioni di reporting; seleziona un accordo valido senza un ciclo. 3. Mantieni le impostazioni immagine/inattività sulla richiesta corretta. |
| `400` / `An internal error occurred` | Modifica del manager rifiutata durante l&#39;elaborazione del manager correlato | Modifica del manager | &#x200B;1. Sviluppatore: GET nuovamente il profilo prima di riprovare. 2. Amministratore: verifica che sia abilitato e che il manager proposto sia un membro attivo. Controlla le relazioni di reporting nei dettagli dell’Allievo. 3. Intensificare un errore ripetuto con informazioni operative non elaborate. |
| `400` / `Bad request. Check url, params and headers` | `Updation failed` | PATCH | &#x200B;1. Sviluppatore: leggi le impostazioni del profilo correnti e confrontalo con la modifica prevista. 2. Amministratore: analizza lo stesso profilo e i membri interessati in **Utenti > Esterni**. 3. Non presumere che il lavoro relativo al manager sia stato ripristinato. |
| `400` / `Incorrect field value` | `External profile ids can't be same.` | Sposta | &#x200B;1. Sviluppatore: utilizza ID di origine e di destinazione diversi dall&#39;elenco dei profili. 2. Amministratore: conferma il profilo di destinazione desiderato in **Utenti > Esterni**. |
| `400` / `Bad request. Check url, params and headers` | L&#39;utente non appartiene al profilo di origine fornito | Sposta | &#x200B;1. Sviluppatore: analizza gli elenchi dei membri di origine e di destinazione correnti utilizzando l&#39;ID utente restituito. 2. Amministratore: conferma il profilo corrente dell’Allievo tramite **Utenti > Esterni > Postazioni utilizzate**. 3. Se uno spostamento precedente è stato completato, non riprodurlo rispetto alla sorgente precedente. |
| `412` / `An internal error occurred` | L’Allievo selezionato è il gestore del profilo di origine | Sposta | &#x200B;1. Sviluppatore: interrompi lo spostamento e identifica il manager corrente dai dati del profilo/membro. 2. Amministratore: utilizza prima un flusso di lavoro approvato per la riassegnazione del manager se è necessario uno spostamento successivo. 3. Ricontrolla l&#39;appartenenza e la capacità prima di effettuare qualsiasi spostamento separato. |
| `500` / `An internal error occurred` | Nome del profilo duplicato durante la creazione o l’aggiornamento del profilo | Creazione profilo/PATCH | &#x200B;1. Sviluppatore: leggi nuovamente l&#39;elenco dei profili per risolvere eventuali tentativi precedenti. 2. Amministratore: analizza i nomi in **Utenti > Esterni** e seleziona un nome distinto approvato. 3. Non ripetere più volte la stessa scrittura di un nuovo tentativo per errore temporaneo. |
| `500` / `An internal error occurred` | La creazione del profilo supera il controllo di allocazione delle postazioni dell’account | Creazione profilo | &#x200B;1. Sviluppatore: mantieni l&#39;allocazione prevista e interrompi i tentativi automatici. 2. Amministratore: verifica le allocazioni di profilo e la capacità del conto esistenti. 3. Effettua la regolazione solo con l’approvazione o richiedi assistenza per l’account; non indovinare un massimale più elevato per l’account supportato. |
| `500` / `An internal error occurred` | L’aggiornamento dello stato del profilo abilitato è bloccato mentre è in corso un altro aggiornamento del profilo | PATCH | &#x200B;1. Sviluppatore: GET il profilo corrente e quadra lo stato richiesto. 2. Amministratore: analizza il profilo e l&#39;attività in corso in **Utenti > Esterni**. 3. Riprovate solo dopo aver risolto la modifica in corso e confermato lo stato desiderato. |
| `500` / `An internal error occurred` | Capacità del profilo di destinazione insufficiente per lo spostamento | Sposta | &#x200B;1. Sviluppatore: GET la destinazione e conteggio degli utenti attivi più sospesi tramite l&#39;elenco dei membri. 2. Amministratore: verifica la destinazione **Posti utilizzati** e l&#39;allocazione dei posti. 3. Approvare la capacità o un&#39;altra destinazione, quindi ricontrollare l&#39;appartenenza all&#39;origine prima di inviare nuovamente. |
| `500` / `An internal error occurred` | Impossibile trovare il profilo di destinazione durante lo spostamento | Sposta | &#x200B;1. Sviluppatore: riscopri e GET entrambi gli ID di profilo nell&#39;account previsto. 2. Amministratore: conferma la destinazione in **Utenti > Esterni**. 3. Non sostituire l’ID profilo di un altro account e non ritentare ciecamente la vecchia destinazione. |

Un titolo generico non identifica una causa univoca. Le righe precedenti forniscono le condizioni per verificare l&#39;operazione applicabile, non un modo per diagnosticare ogni `500` dal solo titolo. Mantenere lo stato HTTP effettivo e le informazioni sulle richieste approvate quando si contatta il supporto. Un autore non può ignorare l’iscrizione al profilo, le restrizioni del manager, la capacità dell’account o l’accesso OAuth.

### Verifica il risultato dopo un errore

| Operazione non riuscita o interrotta | Recupero ordinato |
| --- | --- |
| Creazione profilo | &#x200B;1. Sviluppatore: leggi l&#39;elenco dei profili per il record previsto. 2. Amministratore: conferma nome/impostazioni in **Utenti > Esterni**. 3. Crea di nuovo solo dopo aver stabilito che il profilo desiderato non è già stato creato. |
| Profile PATCH | &#x200B;1. Sviluppatore: GET il profilo e confronta le impostazioni previste e mantenute. 2. Amministratore: analizza gli effetti per manager e stato dell’allievo. 3. Invia solo la modifica approvata in sospeso, mantenendo i valori di immagine/inattività. |
| Creazione utente | &#x200B;1. Sviluppatore: analizza i membri del profilo e qualsiasi utente esistente corrispondente. 2. Amministratore: controlla i record utente esterni/interni/eliminati secondo quanto pertinente. 3. Continuare il processo utente esistente approvato anziché creare automaticamente un&#39;altra identità. |
| Spostamento utente | &#x200B;1. Sviluppatore: leggi sia le iscrizioni che l&#39;utente. 2. Amministratore: conferma il profilo corrente e lo stato dello studente. 3. Riprovare solo quando l&#39;utente rimane nell&#39;origine e tutte le condizioni di spostamento sono ancora soddisfatte. |

## Note importanti sull’utilizzo

- **Un profilo non è un Allievo.** La creazione di un utente prepara le impostazioni di registrazione e un URL; non crea il proprio manager come utente né assegna contenuti di apprendimento.
- **Attivato e sospeso sono separati.** Un nuovo profilo viene attivato per impostazione predefinita quando `enabled` viene omesso, ma inizia senza pausa. Se necessario, fai una pausa in PATCH dopo la creazione.
- **La scadenza può influire sugli utenti esistenti.** L’elaborazione del profilo scaduto può disabilitare i profili e sospendere i relativi utenti. Non utilizzare scadenze come promessa di impatto solo per la registrazione.
- **L&#39;estensione per la scadenza non è riattivata.** Stato Inspect abilitato e stati utente interessati dopo l’estensione di una data.
- **PATCH non conserva tutti i campi omessi.** Conservare `imageUrl` e `loginRequired` quando devono rimanere.
- **Le modifiche dei manager possono precedere un errore successivo.** Rilettura dopo un errore di PATCH. Un rifiuto di convalida successivo non stabilisce un ripristino dello stato precedente.
- **I conteggi hanno scopi diversi.** `enrollmentCount` è un utente attivo. L&#39;appartenenza predefinita include tre stati, lo spostamento del numero di utenti attivi e sospesi.
- **Un elenco di membri vuoto non è un controllo dell&#39;esistenza.** Confermare il profilo tramite il relativo punto finale dettagliato.
- **Utilizza gli ID restituiti.** La stringa di profilo/qualifica di un utente, l&#39;UUID, la chiave di registrazione e l&#39;ID utente numerico ALM non sono intercambiabili.
- **Non è stata specificata alcuna espansione di inclusione.** Le informazioni utente correlate appartengono a letture API utente autorizzate separatamente.
- **Le autorizzazioni di lettura/scrittura sono autorizzazioni separate.** Chiedere all’Amministratore di integrazione di fornire le autorizzazioni di lettura necessarie per la conferma, non solo la concessione di scrittura utilizzata per inviare una modifica.
- **L’esito positivo non dimostra l’attività dell’Allievo.** La creazione dell’utente non stabilisce l’e-mail verificata, l’accesso riuscito, l’iscrizione a un corso, l’avanzamento dell’apprendimento o il completamento.

## Creare flussi di lavoro comuni

### Prepara un nuovo profilo di registrazione partner

1. L’Amministratore approva i gruppi di destinatari, l’e-mail del manager, l’allocazione dei posti, la finestra di registrazione, i domini consentiti e le impostazioni di verifica.
2. L’integrazione elenca i profili esistenti e verifica il nome desiderato.
3. Crea il profilo utilizzando l&#39;endpoint 2. Usa `enabled=false` esplicito quando il flusso di lavoro approvato richiede una fase di installazione disabilitata.
4. Archivia `data.id` e GET il nuovo profilo. Confermare le impostazioni predefinite effettive; non dipendono da un valore di pausa di sola creazione.
5. Mantieni le impostazioni correnti di immagine/inattività in PATCH approvato che attivano o aggiornano in altro modo il profilo.
6. L&#39;amministratore conferma le impostazioni di **Utenti > Esterni** e condivide solo l&#39;URL di registrazione restituito corrente con il pubblico previsto.

### Creazione del manager del profilo e di altri Allievi esterni

1. Leggi il profilo abilitato, non in pausa, non scaduto e la relativa capacità.
2. Se nell’e-mail del manager non è ancora presente un utente in tale profilo, completa il flusso di lavoro di registrazione/creazione utente approvato per quell’identità. La creazione di un profilo da solo non ha creato il manager.
3. Per ogni nuovo Allievo, ottieni i valori di identità approvati e l’identificatore univoco richiesto dall’account.
4. Invia una richiesta di creazione membri con tipo `user`, nessun ID utente e nessun override del manager.
5. Archivia l&#39;ALM `data.id` restituito, conferma l&#39;appartenenza e lo stato dell&#39;utente e analizza il collegamento di gestione tramite le letture dell&#39;API utente autorizzato.
6. Segui il flusso di lavoro di verifica e notifica configurato. Non inviare nuovamente la creazione per risolvere un&#39;interazione di verifica incompleta.

### Spostare un Allievo in un altro profilo partner

1. Scopri gli ID di origine e di destinazione dall&#39;elenco dei profili dell&#39;account. GET entrambi i profili.
2. Scopri l’ID Allievo dall’elenco dei membri di origine. Conferma che l’Allievo non è il suo manager.
3. Esaminare la destinazione attiva più l&#39;iscrizione sospesa in base alla capacità di destinazione, insieme all&#39;effetto previsto dello stato abilitato.
4. Invia il POST di spostamento solo query con `targetEPId`, senza corpo.
5. Accetta la risposta `201` vuota e verifica sia le appartenenze che i dettagli sullo stato/report corrente dell&#39;utente.
6. Dopo una risposta interrotta, esegui tali letture prima di qualsiasi nuovo tentativo. L&#39;amministratore conferma il profilo finale tramite **postazioni utilizzate**.

### Sospendi la registrazione senza modificare lo stato abilitato per l’intero profilo

1. GET il profilo e conserva l’URL dell’immagine e il periodo di inattività.
2. L’Amministratore approva una pausa o un ripristino nel flusso di lavoro di registrazione esterno.
3. PATCH il valore `paused` previsto e le impostazioni mantenute. Mantieni `enabled` invariato a meno che non sia prevista una modifica di stato separata.
4. GET il profilo per confermare le impostazioni di `paused`, `enabled`, immagine e inattività.

La sospensione della registrazione è diversa dalla disattivazione di un profilo popolato, che può sospendere gli Allievi.

### Rinnovare un profilo in scadenza o scaduto

1. GET il profilo e analizza la scadenza, lo stato abilitato, l&#39;immagine, l&#39;impostazione di inattività e i membri attivi/sospesi.
2. L’Amministratore approva una scadenza futura rigorosamente entro il limite consentito.
3. PATCH la data di approvazione mantenendo le impostazioni che devono rimanere.
4. GET nuovamente il profilo. Verifica separatamente lo stato abilitato e gli stati dell’Allievo; l’estensione della data in sé non riattiva gli utenti sospesi.
5. Apportare deliberatamente modifiche approvate distinte allo stato abilitato, quindi esaminare i risultati e le notifiche dei membri.

### Modificare il gestore dei profili

1. Verificare che il profilo sia abilitato e individuare i membri attivi tramite il relativo elenco di membri.
2. Ottieni l’e-mail del manager proposto dal record utente restituito appropriato.
3. L’Amministratore esamina le relazioni di appartenenza e di reporting.
4. Invia un PATCH manager-e-mail attivo con impostazioni di immagine/inattività mantenute.
5. GET il profilo e gli utenti interessati per confermare la modifica. Eseguire le stesse operazioni di lettura dopo un errore, poiché il lavoro del manager può essere completato prima di un altro errore di convalida.

### Riconcilia appartenenza profilo esterno

1. Avvia una nuova scansione dell’elenco di profili per l’account desiderato. Non riprendete un offset salvato come punto di controllo durevole.
2. Per ogni ID di profilo, esegui la scansione dei membri con una selezione di stato esplicita che corrisponde allo scopo del report.
3. Mantieni ciascun ID profilo separato dall&#39;ID utente di ciascun membro. Confrontare i record in base al tipo di risorsa e all&#39;ID, non in base all&#39;ordine di matrice.
4. Mantieni i conteggi di sola attivazione separati dai calcoli di appartenenza a tutti gli stati e di capacità di spostamento.
5. Ricontrolla i record modificati o eccezionali con le nuove letture e la visualizzazione **Postazioni utilizzate** dell&#39;amministratore. Non interpretare una pagina breve o vuota come prova universale dell&#39;eliminazione.

## Preparazione per l&#39;avvio

Prima di abilitare le scritture di produzione, utilizza questo elenco di controllo con l’Amministratore e l’Amministratore di integrazione.

- [ ] L&#39;area assegnata viene utilizzata per l&#39;autorizzazione, il test di riferimento e le richieste API.
- [ ] Le autorizzazioni di lettura e scrittura OAuth nel contesto dell’amministratore corrispondono alle operazioni previste.
- [ ] I token Allievo non sono utilizzati per questi sette endpoint amministrativi.
- [ ] Ogni profilo/ID utente proviene da una risposta supportata per l&#39;account previsto.
- [ ] e-mail di esempio, identificatori univoci, ID, date e impostazioni sono stati sostituiti con valori approvati.
- [ Per la creazione del profilo ] sono disponibili impostazioni esplicite di abilitazione/verifica/dominio appropriate per il flusso di lavoro.
- [ I nomi dei profili ] rientrano nel limite di 25 caratteri ed evitano nomi duplicati.
- [ ] I limiti di posti sono numeri interi compresi tra `1` e `99998`, con controlli di capacità appropriati.
- [ La scadenza di ] è futura e rigorosamente precedente al limite superiore supportato.
- [ ] PATCH mantiene le impostazioni di immagine e inattività quando devono rimanere.
- [ Le modifiche di ] Manager utilizzano un membro del profilo attivo esistente idoneo e dispongono di relazioni di reporting approvate.
- [ ] La creazione dell&#39;utente utilizza i valori di identità richiesti dall&#39;account, senza l&#39;override dell&#39;ID utente ALM o del manager specificato.
- [ ] Sposta l&#39;appartenenza alla revisione di origine, le restrizioni del manager, la capacità attiva/sospesa di destinazione e gli effetti dello stato dell&#39;Allievo.
- [ I client ] gestiscono sia le risposte alle risorse `200` che la risposta `201` vuota dello spostamento.
- [ La paginazione ] mantiene il contesto e dispone di salvaguardie per la terminazione/la pagina ripetuta.
- [ ] scritture non riuscite sono state riconciliate con letture prima dei tentativi.
- [ ] I token di amministratore, i dati di manager/membro, le chiavi di accesso, gli URL di registrazione e i dettagli di diagnostica sono protetti.
- [ ] Un flusso di lavoro dell&#39;account di test ha eseguito le impostazioni e i passaggi di conferma desiderati prima dell&#39;utilizzo in produzione.

## Domande frequenti

**Un Allievo esterno può chiamare queste API per il proprio profilo?**
N. Tutte e sette le operazioni richiedono la concessione OAuth appropriata nel contesto dell&#39;amministratore. L’elenco dei modelli dell’Allievo non concede l’accesso all’endpoint.

**La creazione di un profilo crea un Allievo o iscrive qualcuno a un corso?**
N. Crea le impostazioni di registrazione e un URL generato. Crea/registra gli Allievi separatamente. L’iscrizione ai contenuti di apprendimento è un flusso di lavoro API diverso.

**È necessario specificare userType per la creazione di utenti esterni?**
Se omesso su questo endpoint, il valore predefinito è `EXTERNAL`. Se specificato, utilizzare `EXTERNAL` esatto. La guida lo mostra esplicitamente per rendere chiara la popolazione prevista. `ACTIVE` è l&#39;unico stato di creazione supportato specificato.

**È possibile creare un utente con un ID utente o un indirizzo e-mail esistente?**
Non specificare un ID utente ALM per questa operazione di creazione. Un’identità univoca o e-mail esistente deve essere riconciliata con il flusso di lavoro approvato per l’utente esistente. Per un utente esterno idoneo in un altro profilo, utilizza l&#39;operazione di spostamento anziché creare un&#39;identità duplicata.

**È possibile modificare managerEmail?**
Sì, per un profilo abilitato e per un membro attivo esistente idoneo dello stesso profilo, subordinatamente a relazioni di reporting valide. Rilettura dopo un errore perché le modifiche relative al manager possono precedere un errore di convalida successivo.

**Perché un piccolo PATCH ha rimosso un&#39;immagine o un requisito di inattività?**
Queste impostazioni non vengono mantenute automaticamente se omesse. Leggere prima il profilo e specificare i valori correnti `imageUrl` e `loginRequired` quando devono rimanere.

**L’estensione della scadenza riattiva gli Allievi?**
Non da solo. Verifica separatamente lo stato abilitato e gli stati dell’Allievo e apporta deliberatamente qualsiasi modifica approvata relativa alla riattivazione.

**Perché enrollmentCount differisce dall&#39;elenco dei membri o dalla capacità di spostamento?**
Il conteggio dei profili è utenti attivi. Per impostazione predefinita, l&#39;elenco dei membri include gli utenti attivi, eliminati e sospesi. Il controllo della capacità di destinazione per uno spostamento conta gli utenti attivi più quelli sospesi.

**È possibile utilizzare include=users o include=manager in un endpoint del profilo?**
Non viene fornita alcuna espansione di risorse correlate in queste sette operazioni. Elenca i membri separatamente, quindi utilizza una richiesta di dettagli utente autorizzata per l’espansione supportata per manager/account.

**È possibile utilizzare userUniqueId come userId nel percorso di spostamento?**
N. Utilizzare la stringa numerica ALM `data.id` restituita per l&#39;utente. Il valore di identità univoco definito dall’account è un campo diverso.

**Una risposta di spostamento 201 vuota è un problema di analisi?**
N. Forma di completamento prevista per l&#39;operazione di spostamento. Non analizzarlo come JSON; conferma il risultato tramite le letture del membro di origine/destinazione e una ricerca utente.

**È possibile ruotare una chiave di accesso alla registrazione tramite PATCH?**
N. Un altro `accessKey` specificato è stato rifiutato. Utilizza l’URL di registrazione generato corrente e il flusso di lavoro di registrazione amministrativa supportato; non trattare una chiave di input come un nuovo valore generato.

**Un elenco di membri vuoto dimostra che il profilo è valido e vuoto?**
N. Un ID profilo numerico senza appartenenza corrispondente può produrre un elenco vuoto. Confermare l&#39;esistenza e le impostazioni tramite l&#39;endpoint dei dettagli del profilo.

## Risorse aggiuntive

- [Manuale per sviluppatori Adobe Learning Manager](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual)
- [Aggiunta e gestione degli utenti, inclusi i profili di registrazione esterni](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/user-management/add-users-user-groups)
- [Risoluzione dei conflitti di registrazione utente esterno](https://experienceleague.adobe.com/en/docs/learning-manager/using/knowledge-base/register-issue-external-user)
- [Scegli il riferimento API Swagger locale e prova un’operazione](#test-in-the-swagger-api-reference)

Utilizza le impostazioni utente esterno dell’Amministratore per le attività di profilo e appartenenza e le impostazioni dell’applicazione dell’Amministratore di integrazione per le concessioni e i token OAuth. Utilizza il riferimento API utente separato per ulteriori operazioni di gestione degli utenti; non presumere che questi endpoint di profilo ereditino i loro parametri o autorizzazioni.
