---
title: API di Adobe Learning Manager Managed Office - Guida per gli sviluppatori
description: Configurare un campo punto vendita, individuare gli uffici gestiti e gestire le assegnazioni da manager a ufficio.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: managed office
document_version: v3
endpoint_count: 6
http_methods:
  - GET
  - POST
  - DELETE
source-git-commit: d532865971673541bf5dc2d36bc0307bd01e1f9b
workflow-type: tm+mt
source-wordcount: '9040'
ht-degree: 1%
---

# API di Adobe Learning Manager Managed Office

**URL della richiesta regionale:** Gli esempi di richiesta in questa guida utilizzano l&#39;area geografica degli Stati Uniti. Conferma l’area geografica dell’account e utilizza gli URL di richiesta internazionali corrispondenti. Gli esempi sono stati testati in un conto di regione USA e non sono stati testati separatamente nelle altre regioni.

**Risposte e limiti applicabili a ogni operazione in questa guida**

- **Formato errore.** Una risposta di errore API contiene lo stato HTTP, un `title` in inglese e un messaggio `source.info` con i dettagli. Un campo `code` viene restituito solo per gli errori &quot;l&#39;oggetto non esiste&quot;. Corrispondenza sullo stato e `title`.
- **Errori imprevisti.** Un errore imprevisto sul lato server restituisce HTTP 400 con il titolo `Generic Error. Check your input.`
- **Token di accesso rifiutato.** Una richiesta con token di accesso non valido, scaduto o con ambito insufficiente viene rifiutata dal servizio di autorizzazione con HTTP 401 e il titolo `Execution Error` prima che raggiunga l&#39;API.
- **Troppe richieste.** Le frequenze di richiesta mostrate nel riferimento API sono etichette informative. La tariffa applicata è configurata da Adobe Learning Manager e può variare a seconda dell’account, dell’applicazione o dell’utente. Le operazioni che non dispongono di una tariffa propria possono condividere un budget di richiesta per ogni utente e metodo HTTP. Una richiesta oltre il limite è stata rifiutata con HTTP 429 e il corpo `{"message":"429 Too many requests"}`, che non segue il formato di errore precedente. La risposta include `Retry-After` (il numero di secondi di attesa), `x-rate-limit` (la frequenza configurata) e `x-burst` (la frammentazione configurata). Attendere `Retry-After`, quindi riprovare più lentamente e con una concorrenza minore.

Collega la gestione di uffici e punti vendita ai flussi di lavoro Adobe Learning Manager. Utilizzare le API di Managed Office per configurare il campo punto vendita dell&#39;account, elencare gli uffici e i relativi utenti e aggiungere o rimuovere le assegnazioni di gestione dell&#39;ufficio di un utente.

Questa guida descrive sei operazioni, le autorizzazioni di amministratore, i formati di richiesta, le risposte, l&#39;impaginazione e la risoluzione dei problemi. Queste operazioni non sono disponibili nel contesto Allievo. Le letture API degli utenti di supporto vengono identificate separatamente dove consentono di individuare gli ID o di confermare una modifica.

**Prima di iniziare:** Registra l&#39;applicazione con le autorizzazioni OAuth richieste. Utilizzare un account di prova per le modifiche di configurazione e assegnazione. Un&#39;assegnazione di ufficio può modificare il ruolo Manager dell&#39;utente di destinazione; confermare gli uffici e i ruoli risultanti dopo ogni modifica.

[Aprire il riferimento API per l&#39;area dell&#39;account](#authentication-and-regions).

## Sommario

1. [Ambito di applicazione e risorse](#scope-and-resources)
2. [Riferimento rapido e autorizzazioni](#quick-reference-and-permissions)
3. [Configurazione dell’amministratore e dell’integrazione](#administrator-and-integration-setup)
4. [Autenticazione e aree geografiche](#authentication-and-regions)
5. [Convenzioni di richiesta e impaginazione](#request-and-pagination-conventions)
6. [Identificatori e campi delle risorse](#resource-fields-and-identifiers)
7. [Includi e informazioni correlate](#include-and-related-information)
8. [Endpoint 1: GET /managedOffices](#endpoint-1)
9. [Endpoint 2: POST /managedOffices/configuration](#endpoint-2)
10. [Endpoint 3: GET /managedOffices/{id}/users](#endpoint-3)
11. [Endpoint 4: GET /users/{id}/managedOffices](#endpoint-4)
12. [Endpoint 5: POST /users/{id}/managedOffices](#endpoint-5)
13. [Endpoint 6: DELETE /users/{id}/managedOffices](#endpoint-6)
14. [Risoluzione degli errori](#troubleshoot-errors)
15. [Creare flussi di lavoro comuni](#build-common-workflows)
16. [Domande frequenti](#frequently-asked-questions)
17. [Risorse aggiuntive](#additional-resources)

## Ambito di applicazione e risorse

Il tag `managed office` raggruppa le operazioni per uffici o archivi gestiti dagli utenti dell&#39;account. Non si tratta di un’API di registrazione, contenuto o gestione utenti generale.

| Durata | Significato | Distinzione importante |
| --- | --- | --- |
| Ufficio gestito | Un ufficio o un punto vendita associato al campo del punto vendita configurato dell’account | Il tipo di risorsa pubblica è `managedOffice`. Conserva l’ID restituito completo. |
| Campo Store | Il campo attivo selezionato per la gestione di uffici/punti vendita | Il nome del campo è una stringa, non un ID ufficio. La configurazione del campo non crea ogni ufficio con nome. |
| Utente di Office | Utente associato a un ufficio | L’elenco di questi utenti non assegna un manager né sposta gli utenti tra gli uffici. |
| Office Manager | Utente interno assegnato alla gestione di un ufficio | L&#39;assegnazione è diversa dalla relazione di direct manager nel profilo di un utente. |
| Direct manager | L&#39;utente identificato da `relationships.manager.data` in una risposta API utente | In questa relazione non sono elencati tutti i manager di ufficio. |
| Concessione OAuth | Autorizzazione di un&#39;applicazione come `admin:read` o `admin:write` | Le autorizzazioni non sono ruoli di account. Quando si seleziona un ruolo nel riferimento, non vengono concesse autorizzazioni a un token. |

### Limiti operazione pubblica

Questa famiglia supporta l&#39;individuazione degli uffici, l&#39;individuazione degli utenti, la configurazione dei campi dello store e le modifiche delle assegnazioni dei singoli manager. Non pubblica una ridenominazione di ufficio, la creazione o l&#39;eliminazione di singoli uffici, un GET dettagliato di un singolo ufficio, un&#39;operazione di PATCH o un&#39;operazione di assegnazione in blocco.

Il DELETE assegnazione rimuove la relazione tra un utente e un ufficio. Non elimina l&#39;utente, non elimina l&#39;ufficio, non rimuove i membri dell&#39;ufficio e non cancella la configurazione del campo punto vendita.

## Riferimento rapido e autorizzazioni

Tutti i percorsi sono relativi all&#39;host regionale seguito da `/primeapi/v2`. I nomi dei percorsi e delle query fanno distinzione tra maiuscole e minuscole. Scegli il ruolo effettivo del token e le autorizzazioni OAuth per l’operazione specifica; l’accesso come amministratore non è un superset generale dell’accesso come Allievo nella famiglia di API ALM.

| # | Metodo e percorso | Scopo | Contesto Allievo | Contesto amministratore | Risposta corretta |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /managedOffices` | Elenca gli uffici gestiti dell’account | Non supportato | `admin:read` | 200; `data` array di uffici gestiti |
| 2 | `POST /managedOffices/configuration` | Configura il campo punto vendita dell’account | Non supportato | `admin:write` | 204; nessun corpo di risposta |
| 3 | `GET /managedOffices/{id}/users` | Elenca gli utenti associati a un ufficio | Non supportato | `admin:read` | 200; `data` array di utenti |
| 4 | `GET /users/{id}/managedOffices` | Elencare le assegnazioni di gestione di un ufficio di un utente | Non supportato | `admin:read` | 200; `data` array di uffici gestiti |
| 5 | `POST /users/{id}/managedOffices` | Assegnare un ufficio esistente a un utente | Non supportato | `admin:write` | 201; nessun corpo di risposta |
| 6 | `DELETE /users/{id}/managedOffices` | Rimuovi un&#39;assegnazione di gestione di ufficio | Non supportato | `admin:write` | 204; nessun corpo di risposta |

Un token Allievo non può utilizzare questi percorsi sostituendo l’ID dello stesso Allievo. Il fatto di detenere il ruolo di Manager non fornisce di per sé la concessione API amministrativa richiesta.

**Tariffe:** Il riferimento API non elenca una frequenza numerica di amministrazione specifica per l&#39;operazione per nessuna di queste sei operazioni. Non interpretare questo come accesso illimitato. Controllare le intestazioni di risposta relative alla frequenza, rispettare `Retry-After` quando fornito e utilizzare i tentativi limitati per la limitazione appropriata o errori temporanei. Consulta [Errori temporanei e con limitazioni della frequenza](#rate-limiting-and-transient-failures).

## Configurazione dell’amministratore e dell’integrazione

### Assegna proprietà chiara

| Proprietario | Configurazione o verifica | Impatto API |
| --- | --- | --- |
| Amministratore di integrazione | Registra l’applicazione OAuth in **Applicazioni** e concedi le autorizzazioni amministrative di lettura/scrittura necessarie | L’applicazione può chiamare solo le operazioni autorizzate per il token e l’account. |
| L’Amministratore | Verifica **Utenti > Campi attivi**, il nome del campo punto vendita e la relativa impostazione a valore singolo o multivalore | La configurazione deve utilizzare un campo e una modalità di valore compatibili. |
| L’Amministratore | Verificare i valori dei campi punto vendita e gli utenti associati a tali valori | Gli uffici devono esistere prima di poter recuperare i loro ID e assegnare i manager. |
| L’Amministratore | Controlla la destinazione in **Utenti > Interni**, inclusi account, stato e ruoli | L’assegnazione richiede un utente interno non eliminato nello stesso account. |
| Amministratore e proprietario dell’integrazione | Stabilire a quale interfaccia utente, importazione CSV o connettore appartengono i valori di archivio e i dati utente | Un&#39;importazione successiva può influire sui dati letti dall&#39;applicazione. Coordina le modifiche con il proprietario. |
| Autore | Nessuna configurazione di Office gestito o sostituzione delle autorizzazioni | Le autorizzazioni per la creazione di contenuti non autorizzano queste operazioni. |

Per i passaggi documentati dell&#39;interfaccia utente, vedere [Campi attivi](https://experienceleague.adobe.com/it/docs/learning-manager/using/admin/user-management/active-fields) e [Aggiungere utenti in Adobe Learning Manager](https://experienceleague.adobe.com/it/docs/learning-manager/using/admin/user-management/add-users-user-groups).

### Pianifica il campo del punto vendita prima di abilitare la gestione

1. Chiedere all’amministratore di confermare il nome del campo attivo previsto e se un utente deve contenere uno o più valori punto vendita.
2. In **Utenti > Campi attivi**, analizza il campo esistente e le relative impostazioni **Raggruppabili** e **Multivalore**. Utilizza **Visualizza valori** per controllare o gestire i valori approvati tramite il flusso di lavoro dell&#39;interfaccia utente supportato.
3. Verifica se l’account utilizza già un diverso campo punto vendita. L&#39;operazione di configurazione abilita un campo selezionato, ma non sostituisce un campo configurato esistente con un nome diverso.
4. Se il campo esiste già, utilizza la stessa modalità a valore singolo o multivalore. Non utilizzare questa operazione come conversione di tipo campo.
5. Coordina i valori e l’appartenenza dell’ufficio con l’amministratore e il connettore o l’importazione proprietario. Dopo aver stabilito i valori, individuare gli uffici effettivi con `GET /managedOffices`.

La configurazione utilizza un campo attivo interno dell&#39;utente. Ciò non rende gli utenti esterni idonei per l&#39;assegnazione di office-manager. Utilizza un utente di test interno attivo per il test iniziale, mantenendo distinta la regola di idoneità dell’API: la destinazione deve essere interna e non deve essere eliminata.

### Informazioni sulle modifiche ai ruoli

L’assegnazione di un ufficio consente all’utente di destinazione di assumere il ruolo di Manager, se non lo dispone già, e ALM accoda una notifica per il nuovo Manager che viene inviata dopo il commit della modifica. La rimozione di un&#39;assegnazione rimuove tale ruolo solo quando l&#39;utente non gestisce altri uffici e non dispone di gruppi di reporting attivi. Controlla i ruoli separatamente tramite `GET /users/{id}` dopo la lettura dell&#39;assegnazione dell&#39;ufficio.

Nessuna delle due azioni modifica `relationships.manager` in un profilo Allievo. La gestione dell&#39;ufficio e la segnalazione diretta sono relazioni diverse.

## Autenticazione e aree geografiche

Utilizza l’host regionale assegnato del tuo account per le richieste di autorizzazione e API. In caso di dubbi, chiedi all’Amministratore di confermare l’area geografica. I collegamenti internazionali seguenti sono punti di ingresso al riferimento API, non un motivo per inviare il token di un account a un&#39;altra area.

| Area Conto | Informazioni di riferimento sulle API Swagger | Host API |
| --- | --- | --- |
| USA | [Aprire il riferimento API USA](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Aprire il riferimento API UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Aprire il riferimento API APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Francia | [Aprire il riferimento API France](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

Le definizioni del ruolo USA sono disponibili anche come [Admin Swagger JSON](https://learningmanager.adobe.com/docs/primeapi/v2/swagger.json?role=ROLE_ADMIN) e [Learner Swagger JSON](https://learningmanager.adobe.com/docs/primeapi/v2/swagger.json?role=ROLE_LEARNER).

### Prova nel riferimento API Swagger

1. Apri il riferimento per l’area dell’account. In **Seleziona ruolo**, selezionare **Amministratore** per un&#39;operazione di Office gestito. La selezione di **Allievo** non abilita queste operazioni.
2. Selezionare **Autorizza** e utilizzare l&#39;autorizzazione per l&#39;account di test previsto. Il selettore di ruolo modifica il riferimento visualizzato, non i privilegi di un token esistente.
3. Espandere **l&#39;ufficio gestito** e scegliere l&#39;operazione. Sostituire gli ID di percorso, gli ID di ufficio e i nomi dei campi campione con i valori dell&#39;account di test.
4. Per la configurazione, compilare i parametri della query e inviare **nessun corpo**. Per POST o DELETE assegnazione, immetti il corpo JSON piatto separato mostrato nella sezione endpoint.
5. Seleziona **Prova!**. Inspect **Richiedi l&#39;URL** per confermare l&#39;host regionale, il percorso e i valori delle query codificate. Il valore **Curl** generato è una rappresentazione della richiesta; ispezionarla per verificare la presenza di parametri imprevisti senza condividere il materiale di autenticazione.
6. Inspect indica lo stato e il corpo della risposta. Una risposta di scrittura 201 o 204 in questa famiglia non ha un corpo di risorse. Seguire i passaggi di lettura dell&#39;endpoint per confermare il risultato desiderato.

**Importante:** provatelo! invia una richiesta reale. Utilizzare un account di test per la configurazione, l&#39;assegnazione e la rimozione. Redigi token, dati personali e campi delle risposte sensibili prima di condividere richieste o risposte.

### Intestazioni richieste

Per letture:

```http
Accept: application/vnd.api+json;charset=UTF-8
Authorization: Bearer <access-token>
```

Per l&#39;assegnazione POST e DELETE, invia anche:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

Mantieni i token su un back-end affidabile e concedi solo le autorizzazioni necessarie per il flusso di lavoro. I risultati dei membri di Office possono contenere dati personali, inclusi indirizzi e-mail, campi del profilo e relazioni di gestione. Limita la conservazione, la condivisione delle risposte e la registrazione agli utenti approvati.

## Convenzioni di richiesta e impaginazione

### Corpi di richiesta e forme di risposta

| Funzionamento | Corpo della richiesta | Forma risposta |
| --- | --- | --- |
| Le tre operazioni GET | Nessun corpo | JSON con una matrice `data` |
| `POST /managedOffices/configuration` | Nessun corpo; solo parametri di query | 204 senza corpo |
| `POST /users/{id}/managedOffices` | JSON flat con `id` e `type` al livello superiore | 201 senza corpo |
| `DELETE /users/{id}/managedOffices` | La stessa forma JSON piatta | 204 senza corpo |

Non applicare un wrapper `data` ai due corpi assegnazione. Non incollare nella richiesta di assegnazione un intero oggetto risposta dell&#39;ufficio gestito, incluso `attributes`. L&#39;organismo seleziona un ufficio esistente; non è un aggiornamento dell&#39;ufficio.

**Note di riferimento API:** Il riferimento elenca 200 per le tre operazioni di scrittura e descrive le risposte delle risorse per l&#39;assegnazione e la rimozione. Utilizzare i codici di stato e la gestione del corpo vuoto illustrati in questa guida. Il riferimento contrassegna anche `isMultiValued` come obbligatorio; un valore omesso viene applicato come `true`. Specificarlo esplicitamente per rendere chiaro l&#39;intento di configurazione.

### Dimensioni pagina e batch ID

| Impostazione | Usa in questa famiglia |
| --- | --- |
| `page[offset]` | Il valore predefinito è 0. Utilizzare offset interi non negativi. |
| `page[limit]` | Il valore predefinito è 10. Utilizzare un valore positivo compreso tra 1 e 100 per una richiesta di elenco pulito senza `include`. |
| Dimensioni pagina pari a zero | Accettato, ma evitato perché non fa avanzare una scansione. |
| `ids` | Pubblicato solo sulle due liste di uffici. Passare un massimo di 10 ID ufficio completi separati da virgole. Gli ID ripetuti vengono conteggiati ai fini del limite. |
| `include` | Non pubblicato su queste operazioni. Un valore non vuoto non dichiarato riduce a 10 il limite di convalida delle dimensioni della pagina, ma non determina l’espansione supportata. |
| `page[cursor]` | Parametro di paginazione non pubblicato per questa famiglia. |

Le descrizioni delle pagine di riferimento indicano un massimo di 10. Sono accettate pagine pulite fino a 100. Inizia con 10 a meno che il flusso di lavoro non necessiti di una pagina più grande. Una pagina più grande non aumenta il limite di batch di 10 ID.

Usa `ids` per una piccola ricerca, non per un&#39;esportazione impaginata. Lasciare `page[offset]` e `page[limit]` non impostati quando si utilizza `ids`. Quando si combinano questi parametri, non è necessario che il comportamento di paging sia identico.

### Continuazione e ordinazione

Utilizza i passaggi di paging specifici dell&#39;endpoint riportati di seguito. Gli elenchi di Office possono restituire un `links.next` basato su offset in una pagina non filtrata completa. Le ricerche con ID esplicito non forniscono i normali collegamenti di continuazione.

Per l&#39;operazione con il membro dell&#39;ufficio, avanzare `page[offset]` in modo esplicito: la prima risposta può omettere `links.next` anche quando la pagina è piena. Un collegamento successivo mancante in tale risposta non è un segnale di completamento.

Non presumere che gli ID vengano ordinati come numeri. Mantieni `sort=id` per scansioni ripetibili negli elenchi di uffici e non utilizzare pagine di ufficio discendenti per utente come analisi discendente globale affidabile. Le letture membro di Office non pubblicano un parametro di ordinamento. Rimuovere i duplicati dalla coppia `(type, id)` e tenere conto delle modifiche di appartenenza durante un&#39;analisi.

Un valore di continuazione restituito da un&#39;API di supporto non è un checkpoint di sincronizzazione durevole. Avvia una nuova scansione per una sincronizzazione successiva, mantieni coerenti le impostazioni dell&#39;account e delle richieste durante ogni scansione e proteggi da collegamenti ripetuti o scostamenti non avanzati. Queste operazioni di elenco non sono un feed di eliminazione o uno snapshot stabile.

### Conferma le modifiche prima di riprovare

Assignment POST e DELETE vengono elaborati in modo asincrono. Prima dell&#39;invio della risposta vengono eseguiti solo i controlli di convalida. Un errore nell&#39;elaborazione successiva non viene restituito al chiamante, pertanto una 201 o 204 non dimostra che la modifica è stata applicata. Leggi `GET /users/{id}/managedOffices` dopo la richiesta, quindi leggi `GET /users/{id}` se il ruolo Manager è importante per il tuo flusso di lavoro.

In un&#39;esecuzione in blocco, confermare ogni scrittura con `GET /users/{id}/managedOffices` e leggere `GET /users/{id}` solo quando è necessario controllare il ruolo Manager. Un numero inferiore di chiamate riduce le possibilità di una risposta HTTP 429.

Dopo un timeout o una risposta imprevista, controllare la relazione corrente prima di ripetere una scrittura. La ripetizione di POST dopo l&#39;assegnazione esistente può restituire `User already manages the office`. La ripetizione di DELETE dopo la rimozione può restituire `User does not manage the office`. Né è un motivo per riprovare a tempo indeterminato.

## Identificatori e campi delle risorse

Gli esempi utilizzano ID fittizi, nomi e indirizzi e-mail. Sostituiscile con i valori restituiti per il tuo account. Gli esempi di risposta abbreviati mostrano la struttura, non ogni campo o un risultato dal vivo garantito.

### Ufficio gestito

| Chiave JSON | Tipo | Significato |
| --- | --- | --- |
| `data[index].id` | Stringa | ID ufficio completo, ad esempio `managedOffice:41001` |
| `data[index].type` | Stringa | `managedOffice` |
| `data[index].attributes.name` | Stringa | Nome dell’ufficio/punto vendita |

Una risorsa di un ufficio gestito non ha relazioni pubblicate. Il nome non è un input per le operazioni di assegnazione.

### Campi utente restituiti dall&#39;operazione membro

L&#39;operazione membro restituisce `user` risorse. Campi di sola lettura effettivamente presenti e gestione campi omessi o nulli. Un campo utente leggibile non è scrivibile automaticamente tramite un&#39;operazione di Managed Office.

| Chiave JSON in `data[index]` | Tipo | Significato |
| --- | --- | --- |
| `id` | Stringa | ID utente ALM |
| `type` | Stringa | `user` |
| `attributes.name` | Stringa | Nome visualizzato |
| `attributes.email` | Stringa | Indirizzo e-mail; dati personali |
| `attributes.userUniqueId` | Stringa | Identificatore definito dal cliente; non ID utente del percorso |
| `attributes.binUserId` | Stringa | Identificatore utente in formato binario; non è un sostituto dell&#39;ID percorso |
| `attributes.userType` | Stringa | Classificazione utente interna o esterna |
| `attributes.state` | Stringa | Stato corrente dell&#39;utente; non dedurlo dall&#39;appartenenza a un ufficio |
| `attributes.profile` | Stringa | Profilo di lavoro o designazione; non un ID profilo esterno |
| `attributes.roles` | Matrice di stringhe | Ruoli account utente |
| `attributes.fields` | Object | Nomi e valori dei campi attivi; i valori possono essere stringhe o matrici |
| `attributes.metadata` | Object | Metadati utente aggiuntivi |
| `attributes.bio` | Stringa | Biografia utente |
| `attributes.avatarUrl` | Stringa | Posizione avatar |
| `attributes.uiLocale` | Stringa | Impostazioni internazionali interfaccia preferite |
| `attributes.contentLocale` | Stringa | Impostazioni locali del contenuto preferite |
| `attributes.timeZoneCode` | Stringa | Codice del fuso orario registrato |
| `attributes.lastLoginDate` | Stringa | Data ultimo accesso alla restituzione |
| `attributes.enrollOnClick` | Booleano | Preferenza di avvio/iscrizione utente |
| `attributes.preferredResolution` | Stringa | Preferenza risoluzione utente |
| `attributes.gamificationEnabled` | Booleano | Impostazione gamification utente |
| `attributes.pointsEarned` | Intero | Punti guadagnati quando vengono restituiti |
| `attributes.pointsRedeemed` | Intero | Punti riscattati alla restituzione |
| `relationships.account.data` | Identificatore di risorsa | Collegamento account con `type=account` e ID |
| `relationships.manager.data` | Identificatore di risorsa | Collegamento Direct Manager con `type=user` e ID |

`attributes.fields` è un normale dato di campo, non una relazione da espandere. I collegamenti Account e Direct Manager non elencano le assegnazioni di gestione di ufficio.

### Dove ottenere ogni ID

| ID o valore | Scopri da | Dove usarlo |
| --- | --- | --- |
| Managed-office ID | `GET /managedOffices` o `GET /users/{id}/managedOffices`, alle `data[index].id` | Percorso utente di Office, filtro dell&#39;elenco di Office `ids`, corpo dell&#39;assegnazione/rimozione |
| ID utente del gestore di destinazione | `GET /users`, alle ore `data[index].id`; conferma con `GET /users/{id}` | Percorsi utente-gestito-di-ufficio, GET e DELETE |
| ID utente del membro di Office | `GET /managedOffices/{id}/users`, alle `data[index].id` | Un `GET /users/{id}` di supporto autorizzato |
| ID utente del Direct Manager | `relationships.manager.data.id` in una risposta utente autorizzata | Lettura dei dettagli utente di supporto, soggetta ad autorizzazioni |
| ID utente del chiamante corrente | `GET /user`, alle `data.id` | Identificazione del chiamante; non è automaticamente la destinazione dell&#39;assegnazione prevista |
| ID account | `GET /account`, alle ore `data.id` o utente `relationships.account.data.id` | Conferma dell&#39;account; queste sei operazioni non tengono conto di un parametro ID account |
| Nome campo-punto-vendita | Configurazione **Utenti > Campi attivi** dell&#39;amministratore | `storeAttributeName` parametro di query, non un parametro ID |

`GET /users`, `GET /users/{id}`, `GET /user` e `GET /account` di supporto utilizzano `admin:read` nei flussi di lavoro amministrativi qui. Le letture degli Allievi documentate separatamente utilizzano `learner:read` e mantengono le proprie regole di visibilità.

Il corso, il percorso di apprendimento, la certificazione, il modulo, l’iscrizione e gli ID del profilo esterno non sono input di questa famiglia di Managed Office. Non sostituirli con un ID ufficio o utente.

## Includi e informazioni correlate

### Supporto per operazione e ruolo

Nessuna operazione di Office gestito pubblica `include`. Non aggiungete un&#39;inclusione solo in base a un modello visualizzato nel riferimento. L&#39;assenza di un parametro pubblicato non significa che ogni valore non dichiarato produca lo stesso rifiuto.

| Funzionamento | Gli Allievi includono il supporto | L’amministratore include il supporto | Passaggio successivo supportato |
| --- | --- | --- | --- |
| `GET /managedOffices` | Operazione non disponibile | Non pubblicato | Leggere gli attributi di ufficio restituiti; utilizzare l&#39;endpoint utente di ufficio per i membri. |
| `POST /managedOffices/configuration` | Operazione non disponibile | Non pubblicato; risposta vuota | Verifica il campo nell’interfaccia utente amministratore, quindi leggi l’elenco degli uffici. |
| `GET /managedOffices/{id}/users` | Operazione non disponibile | Non pubblicato | Leggi i dettagli di un utente selezionato tramite l’API utente di supporto. |
| `GET /users/{id}/managedOffices` | Operazione non disponibile | Non pubblicato | Leggere gli attributi di Office o recuperare gli utenti di un ufficio separatamente. |
| `POST /users/{id}/managedOffices` | Operazione non disponibile | Non pubblicato; risposta vuota | Rileggere gli uffici gestiti e i ruoli utente dell&#39;utente. |
| `DELETE /users/{id}/managedOffices` | Operazione non disponibile | Non pubblicato; risposta vuota | Rileggere gli uffici gestiti e i ruoli utente dell&#39;utente. |

Per queste sei operazioni non è supportata alcuna impostazione di inclusione profondità o relazione di ufficio polimorfica. Non creare una relazione `include=users`, `include=managedOffices` o `model` generica.

### Inizia con una chiamata in famiglia pulita

```http
GET https://learningmanager.adobe.com/primeapi/v2/managedOffices?page[offset]=0&page[limit]=10
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/managedOffices?page[offset]=0&page[limit]=10"
  },
  "data": [
    {
      "id": "managedOffice:41001",
      "type": "managedOffice",
      "attributes": {
        "name": "Office East"
      }
    }
  ]
}
```

Lettura di `data[index].id`, `data[index].type` e `data[index].attributes.name`. Questa risorsa non ha alcuna relazione di manager, utente o oggetto di apprendimento. Per ottenere gli utenti, inviare un `GET /managedOffices/managedOffice:41001/users` separato utilizzando l&#39;ID ufficio effettivo individuato.

### Arricchire un utente tramite un endpoint di supporto

`GET /users/{id}` è un&#39;operazione API utente di supporto, non una delle sei operazioni di Managed Office. Pubblica `include` per le letture sia dell’Allievo che dell’Amministratore. Nella procedura dettagliata seguente viene utilizzato l&#39;accesso `admin:read` autorizzato. L’accesso degli Allievi resta soggetto alle regole di visibilità dell’API utente e non autorizza una chiamata da un ufficio gestito.

Individuare innanzitutto un ID utente tramite `GET /users` o la risposta del membro dell&#39;ufficio. Leggi i dettagli di quell&#39;utente senza includere:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213
```

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    },
    "relationships": {
      "manager": {
        "data": {
          "type": "user",
          "id": "48001"
        }
      },
      "account": {
        "data": {
          "type": "account",
          "id": "1010"
        }
      }
    }
  }
}
```

Il collegamento identifica le risorse correlate, ma non il loro contenuto completo. Inizia con una relazione pubblicata:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager
```

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    },
    "relationships": {
      "manager": {
        "data": {
          "type": "user",
          "id": "48001"
        }
      }
    }
  },
  "included": [
    {
      "id": "48001",
      "type": "user",
      "attributes": {
        "name": "Casey Chen"
      }
    }
  ]
}
```

Associa `data.relationships.manager.data` alla voce in `included` con `type=user` e `id=48001`. Leggere `attributes.name` dell&#39;oggetto corrispondente; non utilizzare la prima voce inclusa per posizione.

Per richiedere una relazione di pari livello, aggiungere `account`. Per continuare la relazione di gestione, aggiungi `manager.manager`:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager,account
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager,account,manager.manager
```

Una risposta abbreviata alla richiesta nidificata può essere simile alla seguente quando sono disponibili le relazioni:

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    },
    "relationships": {
      "manager": {
        "data": {
          "type": "user",
          "id": "48001"
        }
      },
      "account": {
        "data": {
          "type": "account",
          "id": "1010"
        }
      }
    }
  },
  "included": [
    {
      "id": "1010",
      "type": "account"
    },
    {
      "id": "48001",
      "type": "user",
      "attributes": {
        "name": "Casey Chen"
      },
      "relationships": {
        "manager": {
          "data": {
            "type": "user",
            "id": "47001"
          }
        }
      }
    },
    {
      "id": "47001",
      "type": "user",
      "attributes": {
        "name": "Morgan Rivera"
      }
    }
  ]
}
```

I due oggetti di gestione completa si trovano nella matrice `included` di primo livello. La voce dell’account è qui abbreviata alla sua identità. L&#39;ID del secondo manager deriva da `relationships.manager.data.id` del primo manager corrispondente, non da un ID Office gestito.

### Leggi chiavi esatte e tipi di relazione

| Domanda | Chiave o regola JSON |
| --- | --- |
| Dove si trova un record dell&#39;elenco principale? | `data[index]` |
| Dove si trova il record principale con i dettagli utente? | `data` |
| Dove sono i valori ordinari? | `attributes` nella risorsa selezionata |
| Dov&#39;è il legame di relazione? | `relationships.<name>.data` |
| Dove sono le risorse estese? | Livello principale `included[index]` |
| Come si risolve un collegamento? | Corrisponde sia a `type` che a `id`, mai ID da solo o posizione della matrice. |
| Cosa significa un punto in include? | Segui la relazione successiva, ad esempio `manager.manager`. |
| Che cosa significa una virgola? | Richiedi un altro percorso, ad esempio `manager,account`. |
| Queste relazioni sono polimorfiche? | N. L&#39;utente `manager` punta a `user` e `account` punta a `account`. Non introdurre una forma `model` generica. |

Utilizzare i nomi delle relazioni, non le chiavi o gli attributi del contenitore delle risposte. `data.relationships.manager`, `included.manager` e `manager.attributes.name` non sono percorsi di inclusione.

Una relazione omessa non è un&#39;affermazione universale che non esiste alcun record correlato. Un concatenamento presente senza un oggetto incluso corrispondente non viene risolto. Non creare i relativi attributi. Rispettare dati nulli, omessi o con restrizioni. L’espansione dell’API utente supportata non concede l’autorizzazione per rivelare la catena di manager di una persona o trasformare questa famiglia in un’API dell’Allievo.

## Endpoint 1

**GET /managedOffices**

### Scopo e accesso

`GET /managedOffices` elenca gli uffici gestiti per il campo archivio configurato dell&#39;account. Utilizzarlo per individuare gli ID dell&#39;ufficio prima di leggere gli utenti dell&#39;ufficio o assegnare i manager.

| Elemento | Requisito o comportamento |
| --- | --- |
| Disponibilità Allievo | Non supportato |
| Disponibilità amministratore | Supportato con `admin:read` |
| Velocità | Nessuna frequenza di amministrazione numerica specifica per l&#39;operazione elencata; onora limite osservato e `Retry-After`. |
| Corpo della richiesta | Nessun corpo |
| Operazione completata | 200 con una matrice `data` di risorse `managedOffice` |
| Includi | Non pubblicato; nessuna relazione di ufficio gestito |

### Parametri

| Parametro | Posizione | Necessario | Predefinito | Valori consentiti e utilizzo |
| --- | --- | --- | --- | --- |
| `page[offset]` | Richiesta | No | 0 | Numero intero non negativo per una pagina non filtrata |
| `page[limit]` | Richiesta | No | 10 | Utilizzare da 1 a 100 senza `include`; evitare zero. |
| `sort` | Richiesta | No | `id` | `id` o `-id`; non si presuppone l&#39;ordinamento numerico degli ID. |
| `ids` | Richiesta | No | Non impostato | Al massimo 10 ID di ufficio separati da virgole da una risposta precedente all&#39;elenco di uffici |

`include` e `page[cursor]` non sono parametri pubblicati. Utilizzare richieste separate per informazioni utente correlate.

### Richiesta e risposta pulite

```http
GET https://learningmanager.adobe.com/primeapi/v2/managedOffices?page[offset]=0&page[limit]=10&sort=id
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/managedOffices?page[offset]=0&page[limit]=10&sort=id"
  },
  "data": [
    {
      "id": "managedOffice:41001",
      "type": "managedOffice",
      "attributes": {
        "name": "Office East"
      }
    },
    {
      "id": "managedOffice:41002",
      "type": "managedOffice",
      "attributes": {
        "name": "Office West"
      }
    }
  ]
}
```

Archivia `data[index].id` esattamente come restituito. Non derivare un ID da `attributes.name`.

Una piccola ricerca che utilizza ID già individuati:

```http
GET https://learningmanager.adobe.com/primeapi/v2/managedOffices?ids=managedOffice:41001,managedOffice:41002
```

Lascia non impostati i parametri di paginazione per questa ricerca. Gli ID ben formati che non corrispondono agli uffici disponibili possono essere omessi dal risultato; un elenco 200 vuoto non è un controllo di esistenza in stile 404.

### Paginazione, ordinamento e avvertenze

Iniziate con lo scostamento 0. Per un elenco non filtrato, seguire un `links.next` basato su offset quando viene restituito; in caso contrario avanzare in base alle dimensioni della pagina richiesta quando la risposta richiede un&#39;altra pagina. Utilizzare un dispositivo di protezione dalla terminazione e verificare la presenza di record ripetuti se l&#39;elenco cambia durante la scansione.

Mantieni `sort=id` per tutta la durata della scansione. L&#39;ordinamento viene eseguito in base all&#39;ID e non in base al nome dell&#39;ufficio, al consiglio o alla sequenza aziendale. Non dipendere da un ordinamento numerico identico tra le letture di Office. Le ricerche con ID esplicito non sono una sequenza di continuazione.

Un elenco vuoto può indicare che nessun ufficio corrisponde al filtro o che non è disponibile alcuna configurazione di archivio. Chiedere all&#39;amministratore di controllare **Utenti > Campi attivi**, i valori dell&#39;archivio approvati e il flusso di lavoro del campo archivio configurato. Non dedurre che tutti i dati dell&#39;ufficio siano stati eliminati.

### Errori

| Errore | Stato HTTP | Risoluzione dei problemi |
| --- | --- | --- |
| Filtro Office-ID non valido | 400 | [ID ufficio non validi](#invalid-office-ids) |
| Più di 10 ID forniti | 400 | [Troppi ID](#too-many-ids) |
| Valori di pagina non validi o di dimensioni eccessive | 400 | [Valori pagina](#page-values) |
| Valore di ordinamento non supportato | 400 | [Ordinamento e selezione dei campi](#sort-and-field-selection) |
| Contesto di autorizzazione errato | 401 | [Autorizzazione](#authorization) |

## Endpoint 2

**POST /managedOffices/configuration**

### Scopo e accesso

`POST /managedOffices/configuration` configura il campo attivo dell&#39;account per la gestione di uffici/archivi. Si tratta di un&#39;operazione di impostazione dell&#39;account, non della creazione di un ufficio o dell&#39;assegnazione di un manager.

| Elemento | Requisito o comportamento |
| --- | --- |
| Disponibilità Allievo | Non supportato |
| Disponibilità amministratore | Supportato con `admin:write` |
| Velocità | Nessuna frequenza di amministrazione numerica specifica per l&#39;operazione elencata; onora limite osservato e `Retry-After`. |
| Corpo della richiesta | **Nessun corpo**; solo parametri di query |
| Operazione completata | 204 senza corpo della risposta |
| Paginazione e ordinamento | Non applicabile |
| Includi | Non pubblicata; nessuna risposta alle risorse da espandere |

### Parametri

| Parametro | Posizione | Necessario | Predefinito | Valori consentiti e utilizzo |
| --- | --- | --- | --- | --- |
| `storeAttributeName` | Richiesta | Sì | Nessuno | Nome del campo attivo non vuoto concordato con l’Amministratore |
| `isMultiValued` | Richiesta | No; fornitura esplicita | `true` | `true` per più valori di archivio o `false` per un singolo valore |

I punti di riferimento `isMultiValued` sono obbligatori ed elencano 200 operazioni riuscite. Utilizzare il valore di query esplicito e la gestione 204 dei corpi vuoti mostrati qui.

### Autorizzazioni, prerequisiti e valori da sostituire

- Utilizzare un token admin-context con `admin:write`.
- Chiedere all&#39;amministratore di controllare **Utenti > Campi attivi**, il nome del campo desiderato e la relativa modalità valore.
- Sostituire `Store` nell&#39;esempio con il nome del campo desiderato. Si tratta di un nome di campo fittizio, non di un ID ufficio.
- Se il campo esiste, corrisponde alla relativa modalità a valore singolo o multivalore. Se un campo punto vendita è già configurato, non tentare di sostituirlo con un nome di campo diverso.
- Prima di crearne uno, verifica la capacità dell’account per campi multivalore aggiuntivi. Mantieni coordinati i valori dei campi autorevoli e importa la proprietà.

### Metodo e percorso

```http
POST https://learningmanager.adobe.com/primeapi/v2/managedOffices/configuration?storeAttributeName=Store&isMultiValued=true
```

**Corpo della richiesta: nessun corpo.** Non inviare un oggetto JSON vuoto e non spostare questi valori in `attributes`. Codificare il valore della query se il nome del campo contiene spazi o altri caratteri riservati.

Per un campo a valore singolo concordato:

```http
POST https://learningmanager.adobe.com/primeapi/v2/managedOffices/configuration?storeAttributeName=Store&isMultiValued=false
```

### Risposta

```http
HTTP/1.1 204 No Content
```

Nessun ID ufficio, risorsa campo o oggetto `data` restituito da analizzare. Se si riutilizza lo stesso campo configurato e la modalità valore compatibile, non viene creata una seconda configurazione di archivio.

### Conferma il risultato

1. Chiedere all&#39;amministratore di controllare il campo in **Utenti > Campi attivi**, inclusi il nome, **Raggruppabile** e l&#39;impostazione **Multivalore**.
2. Conferma i valori del punto vendita approvato e gli utenti associati tramite l’interfaccia utente proprietaria o il flusso di lavoro di importazione.
3. Invia `GET /managedOffices` e conserva gli ID ufficio effettivi restituiti.
4. Se l&#39;elenco degli uffici è vuoto, verificare se i valori del punto vendita e l&#39;appartenenza all&#39;ufficio sono stati stabiliti. La sola configurazione del campo non è una prova dell&#39;esistenza di uffici con nome.

### Errori e avvertenze

| Errore | Stato HTTP | Risoluzione dei problemi |
| --- | --- | --- |
| Parametro query `storeAttributeName` mancante | 400 | [Parametri mancanti](#missing-parameters) |
| Nome campo o modalità valore non compatibile, capacità del campo o altro errore di configurazione | 400 | [Errore di configurazione](#configuration-failure) |
| Formato del valore di query o del formato della richiesta non valido | 400 | [Formato richiesta](#request-format) |
| Contesto di autorizzazione errato | 401 | [Autorizzazione](#authorization) |

Gli errori di configurazione possono essere segnalati come `Error` con `Unable to create store configuration`. Non aspettarti un messaggio di errore pubblico distinto per ogni impostazione incompatibile di campo o account. L’Autore non può risolvere un problema di autorizzazione store-field o OAuth.

## Endpoint 3

**GET /managedOffices/{id}/users**

### Scopo e accesso

`GET /managedOffices/{id}/users` elenca gli utenti associati a un ufficio gestito. Utilizzare l&#39;ID ufficio restituito da un&#39;operazione dell&#39;elenco di uffici, non il nome di ufficio o l&#39;ID utente.

| Elemento | Requisito o comportamento |
| --- | --- |
| Disponibilità Allievo | Non supportato |
| Disponibilità amministratore | Supportato con `admin:read` |
| Velocità | Nessuna frequenza di amministrazione numerica specifica per l&#39;operazione elencata; onora limite osservato e `Retry-After`. |
| Corpo della richiesta | Nessun corpo |
| Operazione completata | 200 con una matrice `data` di risorse `user` |
| Ordinamento | Nessun parametro di ordinamento pubblicato. Non presumere un ordine stabile dei membri. |
| Includi | Non pubblicato; arricchisci i singoli utenti tramite l’API utente di supporto. |

### Parametri

| Parametro | Posizione | Necessario | Predefinito | Valori consentiti e utilizzo |
| --- | --- | --- | --- | --- |
| `id` | Tracciato | Sì | Nessuno | ID dell&#39;ufficio gestito completo da `GET /managedOffices` o `GET /users/{id}/managedOffices` |
| `page[offset]` | Richiesta | No | 0 | Numero intero non negativo |
| `page[limit]` | Richiesta | No | 10 | Utilizzare da 1 a 100 senza `include`; evitare zero. |

Nessun parametro `ids`, filtro stato utente, `sort`, `include` o `page[cursor]` pubblicato per questa operazione. Non copiare tali parametri da `GET /users` o da un elenco di Office.

### Richiesta e risposta abbreviata

```http
GET https://learningmanager.adobe.com/primeapi/v2/managedOffices/managedOffice:41001/users?page[offset]=0&page[limit]=10
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/managedOffices/managedOffice:41001/users?page[limit]=10"
  },
  "data": [
    {
      "id": "48213",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "email": "jordan.lee@example.com",
        "state": "ACTIVE",
        "userType": "Internal",
        "fields": {
          "Store": [
            "Office East"
          ]
        }
      },
      "relationships": {
        "account": {
          "data": {
            "type": "account",
            "id": "1010"
          }
        },
        "manager": {
          "data": {
            "type": "user",
            "id": "48001"
          }
        }
      }
    }
  ]
}
```

L&#39;ID principale è l&#39;ID utente del membro. Il campo `Store` è illustrativo; utilizzare il nome del campo account effettivo. L&#39;esempio utente viene abbreviato e non promette che ogni risposta contenga tutti questi campi.

### Paginazione e letture correlate

1. Iniziare con `page[offset]=0` e una dimensione di pagina positiva fissa, ad esempio 10.
2. Leggi gli utenti restituiti e i relativi stati effettivi. Questa operazione non pubblica un filtro di selezione dello stato.
3. Quando è necessaria un’altra pagina, aumentate l’offset in base alle dimensioni di pagina richieste, ad esempio 0, 10, 20. Non attendere la prima pagina `links.next` che potrebbe essere assente.
4. Confrontare gli ID utente per rimuovere i duplicati e rilevare i risultati non avanzati. Ricontrolla un&#39;analisi se l&#39;iscrizione all&#39;ufficio cambia durante il paging.
5. Se una lettura è parziale o incoerente, esaminare i metadati di risposta e confermare gli utenti pertinenti tramite `GET /users/{id}`. Non considerare un’analisi interrotta come un’esportazione completata.

Per ulteriori informazioni su un utente selezionato, inviare prima `GET /users/{id}` di supporto senza includere. Aggiungere solo le relazioni pubblicate dell&#39;endpoint, come illustrato in [Includi e informazioni correlate](#include-and-related-information).

### Errori e avvertenze

| Errore | Stato HTTP | Risoluzione dei problemi |
| --- | --- | --- |
| ID ufficio non valido | 400 | [ID ufficio non validi](#invalid-office-ids) |
| Office mancante o non disponibile negli uffici configurati dell&#39;account | 400 | [Office non disponibile](#office-not-available) |
| Valori di pagina non validi o di dimensioni eccessive | 400 | [Valori pagina](#page-values) |
| Contesto di autorizzazione errato | 401 | [Autorizzazione](#authorization) |

Un incarico da direttore d&#39;ufficio e l&#39;iscrizione ad un ufficio non sono la stessa cosa. Questo elenco non identifica tutti gli utenti che gestiscono l&#39;ufficio e il recupero di un membro non autorizza l&#39;assegnazione di tale membro come manager. Utilizzare i prerequisiti di assegnazione separatamente.

## Endpoint 4

**GET /users/{id}/managedOffices**

### Scopo e accesso

`GET /users/{id}/managedOffices` elenca le assegnazioni di gestione di ufficio per un utente selezionato in modo esplicito. Non è l’elenco degli uffici a cui l’utente appartiene come membro.

| Elemento | Requisito o comportamento |
| --- | --- |
| Disponibilità Allievo | Non supportato, incluse le richieste per se stessi |
| Disponibilità amministratore | Supportato con `admin:read` |
| Velocità | Nessuna frequenza di amministrazione numerica specifica per l&#39;operazione elencata; onora limite osservato e `Retry-After`. |
| Corpo della richiesta | Nessun corpo |
| Operazione completata | 200 con una matrice `data` di risorse `managedOffice` |
| Includi | Non pubblicato; nessuna relazione di ufficio gestito |

### Parametri

| Parametro | Posizione | Necessario | Predefinito | Valori consentiti e utilizzo |
| --- | --- | --- | --- | --- |
| `id` | Tracciato | Sì | Nessuno | ID utente ALM numerico da `GET /users`; conferma tramite `GET /users/{id}` |
| `page[offset]` | Richiesta | No | 0 | Numero intero non negativo per una pagina non filtrata |
| `page[limit]` | Richiesta | No | 10 | Utilizzare da 1 a 100 senza `include`; evitare zero. |
| `sort` | Richiesta | No | `id` | `id` o `-id`. Utilizzare `id` per un&#39;analisi. |
| `ids` | Richiesta | No | Non impostato | Al massimo 10 ID ufficio da una risposta all&#39;elenco di uffici, non ID utente |

### Richiesta e risposta

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices?page[offset]=0&page[limit]=10&sort=id
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices?page[offset]=0&page[limit]=10&sort=id"
  },
  "data": [
    {
      "id": "managedOffice:41001",
      "type": "managedOffice",
      "attributes": {
        "name": "Office East"
      }
    }
  ]
}
```

Per controllare un piccolo gruppo di uffici noti dopo una modifica:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices?ids=managedOffice:41001
```

Per una conferma completa dei compiti rimanenti, leggere anche l&#39;elenco degli uffici non filtrati. Non combinare `ids` con parametri di pagina.

### Paginazione, ordinamento e controlli di identità

Per un&#39;analisi non filtrata, mantieni `sort=id` e le stesse dimensioni di pagina. Se viene restituito un collegamento successivo basato sullo scostamento, evitare che le pagine ripetute vengano protette. Non utilizzare `sort=-id` con più pagine come sequenza decrescente globale affidabile. L&#39;ordine di pagina restituito non è una garanzia dell&#39;ordine di scansione complessivo.

Questo elenco non è un controllo dell&#39;esistenza o dello stato utente. Un ID numerico senza assegnazioni può restituire 200 e una matrice vuota. Conferma la destinazione in modo indipendente tramite `GET /users/{id}` e chiedi all&#39;amministratore di controllare **Utenti > Interni** prima di una scrittura. Non dedurre che un&#39;assegnazione restituita rende un utente eliminato o altrimenti non idoneo per una nuova assegnazione.

L&#39;elenco degli uffici account è l&#39;origine degli uffici attualmente configurati. Confermare un ufficio prima di assegnarlo o rimuoverlo; l&#39;elenco delle assegnazioni di un utente da solo non può sostituire l&#39;assegno.

### Errori

| Errore | Stato HTTP | Risoluzione dei problemi |
| --- | --- | --- |
| ID utente percorso non numerico | 400 | [ID utente non validi](#invalid-user-ids) |
| Filtro Office-ID non valido | 400 | [ID ufficio non validi](#invalid-office-ids) |
| Più di 10 ID forniti | 400 | [Troppi ID](#too-many-ids) |
| Valore di pagina o ordinamento non valido | 400 | [Valori pagina](#page-values) e [Ordinamento e selezione dei campi](#sort-and-field-selection) |
| Contesto di autorizzazione errato | 401 | [Autorizzazione](#authorization) |

## Punto finale 5

**POST /users/{id}/managedOffices**

### Scopo e accesso

`POST /users/{id}/managedOffices` aggiunge un ufficio esistente alle assegnazioni di gestione dell&#39;ufficio dell&#39;utente specificato. Assegna il ruolo Manager a un utente interno idoneo che non ne dispone già.

| Elemento | Requisito o comportamento |
| --- | --- |
| Disponibilità Allievo | Non supportato |
| Disponibilità amministratore | Supportato con `admin:write` |
| Velocità | Nessuna frequenza di amministrazione numerica specifica per l&#39;operazione elencata; onora limite osservato e `Retry-After`. |
| Corpo della richiesta | Obbligatorio; JSON flat, non incluso in `data` |
| Risposta corretta | 201 senza corpo; confermare l&#39;assegnazione risultante separatamente. |
| Paginazione, ordinamento e inclusione | Non applicabile; nessun controllo di query pubblicato per queste funzioni |

### Parametri e campi corpo

| Nome | Posizione | Necessario | Valore e origine |
| --- | --- | --- | --- |
| `id` nel percorso | Tracciato | Sì | ID ALM numerico dell&#39;utente di destinazione da `GET /users` |
| `id` nel corpo | JSON, livello principale | Sì | ID ufficio esistente da `GET /managedOffices` |
| `type` | JSON, livello principale | Consigliato come illustrato | Usa `managedOffice`, come illustrato nel riferimento API. |

I due ID identificano risorse diverse. Il percorso seleziona un utente, mentre il corpo seleziona un ufficio. Non sono richiesti punteggi, date, campi del profilo utente o attributi di ufficio. Se si specifica un nome, l&#39;ufficio non viene rinominato né creato.

### Autorizzazioni e prerequisiti

1. Utilizzare un token admin-context con `admin:write`. Utilizzare `admin:read` per le letture di conferma del supporto.
2. Individua e conferma l&#39;utente di destinazione tramite `GET /users` e `GET /users/{id}`. Chiedi all’amministratore di verificare che l’utente appartenga allo stesso account, sia interno e non venga eliminato.
3. Scopri l&#39;ufficio tramite `GET /managedOffices`. L’ufficio deve essere attivo e disponibile nel campo Archivio configurato dell’account.
4. Leggere `GET /users/{id}/managedOffices` e verificare che l&#39;utente non gestisca già l&#39;ufficio.
5. Accetta l’effetto Manager-role con l’Amministratore. Lo stato Manager esistente non è un prerequisito. Questa assegnazione può concederlo.

### Metodo e percorso

Sostituisci `48213` con l&#39;ID utente effettivo rilevato in precedenza.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices
Content-Type: application/vnd.api+json;charset=UTF-8
```

### Corpo JSON pronto per l’operazione Incolla

Sostituisci `managedOffice:41001` con un ID ufficio esistente restituito per lo stesso account. Questi ID fittizi non promettono l&#39;esito positivo della richiesta.

```json
{
  "id": "managedOffice:41001",
  "type": "managedOffice"
}
```

### Risposta e conferma

```http
HTTP/1.1 201 Created
```

Non è stato restituito alcun oggetto gestito-office o ID operazione. Non analizzare un corpo JSON da questa risposta o trattarlo da solo come conferma che la relazione è persistita.

1. Leggi `GET /users/48213/managedOffices?ids=managedOffice:41001` utilizzando gli ID effettivi e l&#39;accesso `admin:read`.
2. Confermare che l&#39;ufficio desiderato sia visualizzato in `data`. Se non è apparso, utilizza letture di follow-up limitate; non ripeta immediatamente POST.
3. Leggere `GET /users/48213` e ispezionare `data.attributes.roles` se il ruolo Manager fa parte del risultato previsto. L&#39;amministratore può anche esaminare i ruoli dell&#39;utente in **Utenti > Interni**.
4. Se l&#39;assegnazione non viene ancora visualizzata, confermare l&#39;account, la disponibilità dell&#39;ufficio, l&#39;idoneità dell&#39;oggetto e se un&#39;altra integrazione ha modificato i dati. Inoltro a livello superiore di una mancata corrispondenza persistente con dettagli di richieste e risposte redatte.

### Errori

| Errore | Stato HTTP | Risoluzione dei problemi |
| --- | --- | --- |
| Corpo mancante, illeggibile o con ritorno a capo | 400 | [Corpo assegnazione](#assignment-body) |
| Formato Office-ID non valido | 400 | [ID ufficio non validi](#invalid-office-ids) |
| Office non disponibile per l&#39;account | 400 | [Office non disponibile](#office-not-available) |
| Utente di destinazione non valido o utente mancante | 400 | [Idoneità utente](#user-eligibility) |
| L&#39;utente gestisce già l&#39;ufficio | 400 | [L&#39;assegnazione esiste già](#assignment-already-exists) |
| Contesto di autorizzazione errato | 401 | [Autorizzazione](#authorization) |

Una richiesta può essere restituita prima del termine dell&#39;elaborazione successiva. La conferma di lettura fa parte del flusso di lavoro, anche dopo i timeout. Non si tratta di un&#39;operazione in blocco o di un aggiornamento del profilo di Direct Manager.

## Punto finale 6

**DELETE /users/{id}/managedOffices**

### Scopo e accesso

`DELETE /users/{id}/managedOffices` rimuove un&#39;assegnazione di gestione dell&#39;ufficio dall&#39;utente specificato. L&#39;ufficio stesso e i suoi membri vengono mantenuti.

| Elemento | Requisito o comportamento |
| --- | --- |
| Disponibilità Allievo | Non supportato |
| Disponibilità amministratore | Supportato con `admin:write` |
| Velocità | Nessuna frequenza di amministrazione numerica specifica per l&#39;operazione elencata; onora limite osservato e `Retry-After`. |
| Corpo della richiesta | Obbligatorio; JSON flat, non incluso in `data` |
| Risposta corretta | 204 senza corpo; confermare l&#39;assegnazione risultante separatamente. |
| Paginazione, ordinamento e inclusione | Non applicabile; nessun controllo di query pubblicato per queste funzioni |

### Parametri e campi corpo

| Nome | Posizione | Necessario | Valore e origine |
| --- | --- | --- | --- |
| `id` nel percorso | Tracciato | Sì | ID ALM numerico dell&#39;utente di destinazione da `GET /users` |
| `id` nel corpo | JSON, livello principale | Sì | ID Office da `GET /managedOffices` e elenco delle assegnazioni dell&#39;utente |
| `type` | JSON, livello principale | Consigliato come illustrato | Usa `managedOffice`, come illustrato nel riferimento API. |

DELETE richiede questo corpo. Non sostituirlo con un parametro di query di ufficio non documentato o presupporre che tutte le assegnazioni vengano rimosse quando non viene fornito alcun ID ufficio.

### Autorizzazioni e prerequisiti

1. Utilizzare un token admin-context con accesso `admin:write` e `admin:read` per le letture di conferma.
2. Conferma l&#39;utente tramite `GET /users/{id}` di supporto. L’utente deve essere interno, non eliminato, e nello stesso account.
3. Conferma l&#39;ufficio tramite `GET /managedOffices` e verifica l&#39;assegnazione esistente tramite `GET /users/{id}/managedOffices`.
4. Chiedi all’Amministratore di valutare l’impatto del ruolo. La rimozione dell’ufficio gestito finale può rimuovere il ruolo Manager se non rimangono gruppi di reporting attivi.
5. Confermare che la rimozione è prevista. È diverso dall&#39;eliminazione di un ufficio o dallo spostamento dei suoi utenti.

### Metodo e percorso

Sostituire l&#39;ID utente del percorso fittizio con l&#39;ID utente individuato sopra.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices
Content-Type: application/vnd.api+json;charset=UTF-8
```

### Corpo JSON pronto per l’operazione Incolla

Sostituire l&#39;ID ufficio con l&#39;ufficio effettivo da rimuovere dall&#39;elenco delle assegnazioni dell&#39;utente. L&#39;esempio non promette il successo con i valori fittizi.

```json
{
  "id": "managedOffice:41001",
  "type": "managedOffice"
}
```

### Risposta e conferma

```http
HTTP/1.1 204 No Content
```

Nessun corpo della risorsa JSON. Una risposta a corpo vuoto è normale, ma il cambiamento di relazione previsto necessita ancora di conferma.

1. Leggere `GET /users/48213/managedOffices?ids=managedOffice:41001` con gli ID effettivi e confermare che l&#39;ufficio non è più visualizzato.
2. Leggi l&#39;elenco delle assegnazioni non filtrate per confermare gli uffici rimanenti. Se l’ufficio di destinazione è ancora visibile, utilizza le letture di follow-up limitate prima di decidere se la rimozione non è riuscita.
3. Leggere `GET /users/48213` ed esaminare `data.attributes.roles`. Chiedere all’amministratore di controllare gli uffici gestiti rimanenti e le relazioni di reporting attive se il ruolo Manager rimane.
4. Dopo un timeout, controlla l&#39;assegnazione prima di ripetere DELETE. Se è già assente, esegui la quadratura del flusso di lavoro anziché inviare ripetutamente la rimozione.

### Errori e avvertenze

| Errore | Stato HTTP | Risoluzione dei problemi |
| --- | --- | --- |
| Corpo mancante o illeggibile oppure ID corpo mancante | 400 | [Corpo assegnazione](#assignment-body) |
| ID ufficio non valido o ufficio non disponibile | 400 | [ID ufficio non validi](#invalid-office-ids) e [Office non disponibile](#office-not-available) |
| Utente di destinazione non valido o non idoneo | 400 | [Idoneità utente](#user-eligibility) |
| L&#39;utente non gestisce l&#39;ufficio | 400 | [L&#39;assegnazione non esiste](#assignment-does-not-exist) |
| Contesto di autorizzazione errato | 401 | [Autorizzazione](#authorization) |

La rimozione di un ufficio non comporta necessariamente la rimozione del ruolo Manager. Non modifica il collegamento direct manager nel profilo di un altro utente e non elimina l&#39;appartenenza a un ufficio o il campo del punto vendita.

## Risoluzione degli errori

Leggere lo stato HTTP prima di interpretare il corpo. Una richiesta può avere esito negativo prima che l&#39;operazione raggiunga i controlli aziendali e la correzione di un input può esporre il problema successivo. Non presumere che ogni errore utilizzi la stessa forma JSON o che tutti gli errori di convalida vengano restituiti contemporaneamente.

Una risposta 400 abbreviata può utilizzare questa forma:

```json
{
  "status": "BAD_REQUEST",
  "title": "Bad request. Check url, params and headers",
  "source": {
    "info": "Supplied managedOffice Id is invalid"
  }
}
```

Leggi `title` e `source.info` se presenti. Altre risposte possono omettere `source` o utilizzare un corpo diverso. Lo stato HTTP rimane l&#39;indicazione di stato principale. Non pubblicare token, dati personali o materiale diagnostico provenienti da risposte di errore.

### Riferimento errore

| Stato HTTP | Titolo | Dettaglio o condizione | Procedura |
| --- | --- | --- | --- |
| 401 | `Unauthorized Access` | Contesto amministrativo o autorizzazione non accettata | [Autorizzazione](#authorization) |
| 400 | `Missing Parameter` | `storeAttributeName` | [Parametri mancanti](#missing-parameters) |
| 400 | `Invalid format supplied for attributes/body, please check your input payload` | Corpo assegnazione mancante o illeggibile | [Corpo assegnazione](#assignment-body) |
| 400 | `Bad request. Check url, params and headers` | `office id can not be null` | [Corpo assegnazione](#assignment-body) |
| 400 | `Bad request. Check url, params and headers` | `Supplied managedOffice Id is invalid` | [ID ufficio non validi](#invalid-office-ids) |
| 400 | `Bad request. Check url, params and headers` | `Some of managedOffice Ids supplied are invalid` | [ID ufficio non validi](#invalid-office-ids) |
| 400 | `Bad request. Check url, params and headers` | `Invalid office id supplied` | [Office non disponibile](#office-not-available) |
| 400 | `Invalid User IDs.` | ID utente non numerico nel GET utente-ufficio | [ID utente non validi](#invalid-user-ids) |
| 400 | `Bad request. Check url, params and headers` | `Either user is not valid or User has no required privilege` | [Idoneità utente](#user-eligibility) |
| 400 | `Bad request. Check url, params and headers` | `User already manages the office` | [L&#39;assegnazione esiste già](#assignment-already-exists) |
| 400 | `Bad request. Check url, params and headers` | `User does not manage the office` | [L&#39;assegnazione non esiste](#assignment-does-not-exist) |
| 400 | `Bad request. Check url, params and headers` | `Max number of ids that can be passed at a time is 10` | [Troppi ID](#too-many-ids) |
| 400 | `Page limit exceeded` | Limite di dimensioni pagina applicabile, ad esempio `100` o `10` | [Valori pagina](#page-values) |
| 400 | `Bad request. Check url, params and headers` | Valori pagina negativi | [Valori pagina](#page-values) |
| 400 | `Field Type incorrect` | Valore `sort` non supportato. Il dettaglio identifica i valori consentiti | [Ordinamento e selezione dei campi](#sort-and-field-selection) |
| 400 | `Incorrect field key` o `Incorrect field value` | Input di selezione campi non valido | [Ordinamento e selezione dei campi](#sort-and-field-selection) |
| 400 | `Error` | `Unable to create store configuration` | [Errore di configurazione](#configuration-failure) |
| 400 | `Unsupported Media Types` | Intestazioni multimediali non supportate | [Formato richiesta](#request-format) |
| 400 | `Generic Error. Check your input.` | Conversione di query, conversione dell&#39;ID utente dell&#39;assegnazione o errore di un&#39;altra richiesta non valida | [Formato richiesta](#request-format) |
| 400 | `Method Not Supported` o `Invalid Url` | Metodo o percorso di richiesta non corretto | [Formato richiesta](#request-format) |
| 429 | Il corpo può differire dalla forma dell&#39;errore della risorsa | Limite di velocità raggiunto; analizza `Retry-After` | [Errori temporanei e di limitazione della frequenza](#rate-limiting-and-transient-failures) |

La formulazione e l’uso di maiuscole e minuscole nei messaggi possono variare in una risposta. Utilizzare la condizione, lo stato HTTP e i dettagli disponibili insieme; non codificare un inviluppo di errore universale. Per 200 elenchi vuoti è necessario un controllo dei risultati separato, descritto in [Risultati vuoti o incompleti](#empty-or-incomplete-results).

### Autorizzazione

**Proprietario:** Amministratore di integrazione per concessioni di applicazioni e rilascio di token; sviluppatore di applicazioni per intestazioni di richieste. Un Autore non può concedere l’accesso alle API amministrative.

1. Confermare l&#39;host regionale corretto e la presenza dell&#39;intestazione di autorizzazione. Non incollare un token in registri, URL di richieste condivise o schermate.
2. Chiedere all&#39;amministratore dell&#39;integrazione di ispezionare l&#39;applicazione in **Applicazioni**, le autorizzazioni amministrative di lettura/scrittura e il ruolo effettivo del token. Il selettore di ruolo del riferimento non modifica il token.
3. Conferma che il token appartiene all’account previsto e non è scaduto o è stato revocato. Ottieni un token valido tramite il flusso di lavoro OAuth approvato, se necessario.
4. Riprovare la richiesta autorizzata correttamente. Non sostituire un token Allievo o Manager-context con un token Admin-Context in queste sei operazioni.

Nessun campo attivo o correzione dell’interfaccia utente dell’autore disponibile per un token scaduto o non valido. Una concessione di applicazione è separata dal ruolo Manager dell&#39;utente di destinazione.

### Parametri mancanti

**Proprietario:** sviluppatore di applicazioni. La conferma dell’amministratore è rilevante solo per la scelta del nome del campo punto vendita e non per la correzione di una chiave di query mancante.

1. Per la configurazione, aggiungere `storeAttributeName` alla stringa di query con l&#39;ortografia esatta e un valore non vuoto.
2. Chiedere all&#39;amministratore di confermare tale valore in **Utenti > Campi attivi**. Non sostituirlo con un ID ufficio o un nome di profilo.
3. Specificare `isMultiValued=true` o `isMultiValued=false` in modo esplicito in modo che corrisponda alla modalità campo prevista. Il valore predefinito di Omission è true; non è un caso con parametro mancante separato.
4. Inviare nuovamente il POST solo query senza corpo e confermare il risultato della configurazione.

### Corpo assegnazione

**Proprietario:** sviluppatore di applicazioni. Nessuna impostazione di amministratore o autore corregge un JSON non valido o un ID di primo livello mancante.

1. Per l’assegnazione POST o DELETE, invia l’esempio JSON flat separato dalla sezione endpoint. Entrambi i metodi richiedono un corpo.
2. Inserire l&#39;ID ufficio completo in `id` di primo livello. Un corpo a capo in `data` o un ID inserito solo in `attributes` non fornisce il valore di primo livello.
3. Utilizza `type=managedOffice` come illustrato, una stringa JSON per l’ID e il `Content-Type` documentato. Rimuovere i campi di risposta non correlati dal corpo.
4. Individua l&#39;ID ufficio effettivo tramite `GET /managedOffices`. L’Amministratore può confermare la disponibilità dell’ufficio dopo la correzione della formattazione, ma tale controllo dell’interfaccia utente non è un ripristino JSON.
5. Riprovare solo dopo aver verificato se una richiesta precedente ha già creato o rimosso l&#39;assegnazione.

### ID ufficio non validi

**Proprietario:** sviluppatore di applicazioni per la formattazione; amministratore per la conferma dell&#39;ufficio previsto.

1. Ottenere gli ID da `GET /managedOffices` o `GET /users/{id}/managedOffices`. Mantieni il prefisso `managedOffice:` completo seguito dalle cifre restituite.
2. Non utilizzare un ID numerico, un nome di ufficio, un ID utente o l&#39;ID di un&#39;altra risorsa. Rimuovere gli spazi vuoti in eccesso e mantenere invariata la distinzione tra maiuscole e minuscole.
3. Per `ids`, utilizza gli ID di ufficio separati da virgole, senza voci vuote o in formato non valido e al massimo 10 valori forniti.
4. Se non è possibile riscoprire l&#39;ufficio, richiedere all&#39;amministratore di confermare il campo dell&#39;archivio e il valore previsto in **Utenti > Campi attivi**.
5. Invia nuovamente la richiesta corretta. Per un ID ufficio valido sotto dal punto di vista sintattico è comunque necessario il controllo della disponibilità dell&#39;account.

### Office non disponibile

**Proprietario:** Amministratore per la configurazione e i valori dei campi di archivio; sviluppatore dell&#39;applicazione per la selezione degli ID dello stesso account. Gli autori non possono rendere disponibile un ufficio.

1. Leggere `GET /managedOffices` utilizzando lo stesso account e contesto di autorizzazione della richiesta non riuscita.
2. Confermare la restituzione dell&#39;ufficio di destinazione. Non fare affidamento solo su un ID salvato o sull&#39;elenco cronologico delle assegnazioni di un utente.
3. Chiedere all&#39;amministratore di controllare **Utenti > Campi attivi**, il nome del campo archivio configurato, i valori approvati e se l&#39;ufficio correlato è ancora attivo e disponibile.
4. Coordina con il proprietario dell&#39;importazione o del connettore se i valori dell&#39;archivio o le associazioni utente sono gestiti a monte. Non creare un ufficio simile solo per riutilizzare un vecchio ID.
5. Utilizza un ID ufficio valido appena individuato o escalation della mancata corrispondenza con i dettagli della richiesta redatta. Controllare l&#39;assegnazione prima di ritentare una scrittura.

### ID utente non validi

**Proprietario:** sviluppatore di applicazioni per la selezione dell&#39;ID; amministratore per la conferma dell&#39;utente di destinazione previsto.

1. Individua la destinazione tramite `GET /users` e utilizza la relativa stringa `data[index].id` nel percorso utente-ufficio.
2. Non utilizzare un indirizzo e-mail, `userUniqueId`, UUID binario, ID ufficio o ID fittizio di questa guida.
3. Leggere `GET /users/{id}` per confermare la persona e l&#39;account previsti. Un elenco utente-ufficio che restituisce una matrice vuota non è un controllo dell&#39;identità.
4. Chiedere all&#39;amministratore di ispezionare la destinazione in **Utenti > Interni** prima dell&#39;assegnazione o della rimozione. Se l’ID è valido ma la scrittura viene rifiutata, utilizza la procedura di idoneità riportata di seguito.
5. Invia di nuovo con l&#39;ID ALM numerico corretto. Gli ID del percorso di assegnazione non validi possono essere visualizzati come errore di richiesta generico anziché come `Invalid User IDs.`.

### Idoneità utente

**Proprietario:** Amministratore per tipo di utente, stato e account; Amministratore di integrazione per le concessioni del chiamante.

1. Confermare la destinazione tramite `GET /users/{id}` e verificare che la richiesta utilizzi l&#39;account previsto.
2. Chiedere all&#39;amministratore di ispezionare **utenti > interni**. L&#39;assegnazione e la rimozione richiedono un utente interno che non viene eliminato; non sostituire un utente esterno.
3. Chiedere all&#39;amministratore dell&#39;integrazione di verificare il contesto di amministrazione del chiamante e la concessione di `admin:write` in **Applicazioni**. Il ruolo Manager della destinazione non è l&#39;autorizzazione OAuth del chiamante.
4. Non assegnare ruoli aggiuntivi come correzione speculativa. Lo stato Manager esistente non è richiesto per un&#39;assegnazione idonea.
5. Controllare l&#39;ufficio e l&#39;assegnazione corrente, quindi riprovare solo con una destinazione idonea e l&#39;autorizzazione corretta. Gli autori non hanno alcuna esclusione per questi controlli.

### L&#39;assegnazione esiste già

**Proprietario:** sviluppatore di applicazioni per la riconciliazione; amministratore per la conferma della relazione di gestione dell&#39;ufficio prevista.

1. Leggere `GET /users/{id}/managedOffices` e individuare l&#39;ufficio in base all&#39;ID completo.
2. Se è presente l&#39;assegnazione prevista, considerala come lo stato corrente. Non mantenere la funzione POST ripetuto per ottenere una risposta diversa.
3. Chiedere all&#39;amministratore di confermare la destinazione in **Utenti > Interni** e l&#39;ufficio previsto. Controllare `GET /users/{id}` se il risultato del ruolo è importante.
4. Se era prevista un&#39;assegnazione diversa, correggere l&#39;ID utente o dell&#39;ufficio. Non rimuovere un&#39;assegnazione valida solo per ricrearla.
5. Mantenere il risultato riconciliato con il record operativo dell&#39;applicazione, in particolare dopo timeout o tentativi.

### L&#39;assegnazione non esiste

**Proprietario:** sviluppatore di applicazioni per la riconciliazione; amministratore per la conferma della destinazione di rimozione.

1. Lettura di `GET /users/{id}/managedOffices` con lo stesso contesto utente e account.
2. Se l&#39;ufficio è assente, la rimozione potrebbe già riflettersi. Non continuare a ripetere il DELETE.
3. Riscopri l&#39;ufficio e conferma l&#39;utente di destinazione in modo indipendente. Un ufficio mancante e un incarico mancante sono condizioni diverse.
4. Chiedi all’amministratore di ispezionare **Utenti > Interni** e le rimanenti responsabilità di ufficio/reporting se il ruolo Manager è ancora presente.
5. Eseguire la quadratura dell&#39;assegnazione assente o correggere gli ID di destinazione. Non aggiungere un&#39;assegnazione solo per completare una richiesta di rimozione.

### Troppi ID

**Proprietario:** sviluppatore di applicazioni. Nessuna impostazione amministratore o autore modifica l&#39;utilizzo batch pubblicato della richiesta.

1. Contare ogni valore separato da virgole in `ids`. I valori ripetuti vengono conteggiati ai fini del limite di 10 ID.
2. Dividi la ricerca in batch di un massimo di 10 ID. Mantieni solo gli ID ufficio completi individuati dagli elenchi degli uffici.
3. Per queste ricerche di piccole dimensioni, non impostare i parametri di paginazione. Una pagina da 100 record non aumenta il limite dell’ID.
4. Se gli uffici selezionati non sono chiari, chiedere all&#39;amministratore di confermare i valori desiderati in **Utenti > Campi attivi**; non chiedere loro di aumentare il limite del batch.
5. Riprovare la ricerca più piccola e risolvere le risorse restituite entro `(type, id)`.

### Valori pagina

**Proprietario:** sviluppatore di applicazioni. Gli errori di formato pagina e dimensioni pagina non hanno campi attivi o correzione interfaccia utente autore.

1. Invia offset interi non negativi e dimensioni pagina positive. Inizia con `page[offset]=0` e `page[limit]=10`.
2. Per queste chiamate di elenco non crittografate, utilizzare una dimensione di pagina non superiore a 100. Evitare zero, valori negativi, decimali e stringhe non numeriche.
3. Rimuovere `include` parametri non dichiarati. Un’inclusione non vuota riduce la convalida delle dimensioni di pagina a 10 senza rendere supportata l’espansione.
4. Non combinare `ids` con parametri di pagina. Per le letture dei membri dell&#39;ufficio, avanzare in modo esplicito e non fare affidamento sul collegamento successivo della prima risposta.
5. Invia nuovamente la lettura corretta. Se i risultati sembrano ancora incompleti, chiedere all&#39;amministratore di controllare i dati dell&#39;ufficio o dell&#39;utente; tale controllo non corregge i valori di impaginazione non validi.

### Ordinamento e selezione dei campi

**Proprietario:** sviluppatore di applicazioni. Il coinvolgimento dell’Amministratore si limita alla conferma dei dati o dei nomi dei campi attivi, e non all’attivazione di valori di ordinamento arbitrari.

1. Per i due elenchi di Office, utilizzare solo `id` o `-id`. Mantieni `sort=id` durante un&#39;analisi.
2. Rimuove un parametro di ordinamento da `GET /managedOffices/{id}/users`. Il parametro non è pubblicato.
3. Non richiedere l&#39;ordinamento del punteggio del nome o del suggerimento per queste operazioni. Le pagine utente-ufficio discendenti non sono una scansione decrescente globale affidabile.
4. Rimuovete l&#39;input aggiuntivo di selezione dei campi da una richiesta di famiglia non riuscita e ripetete l&#39;esempio pulito. Se un’integrazione esistente aggiunge una selezione di campi altrove, verifica che l’endpoint e il modello siano supportati, anziché indovinare i nomi dei campi.
5. Chiedere all&#39;amministratore di confermare i valori effettivi in **Utenti > Campi attivi** solo se i dati devono essere chiariti. Gli autori non possono abilitare un ordinamento non supportato o correggere una chiave di campo non valida.

### Errore di configurazione

**Proprietario:** Amministratore per l&#39;impostazione dei campi e la configurazione dell&#39;archivio esistente; Amministratore dell&#39;integrazione per le concessioni del chiamante; sviluppatore dell&#39;applicazione per i valori di query espliciti.

1. Controllare `storeAttributeName` e specificare in modo esplicito il valore `isMultiValued` previsto. Mantenere la query di chiamata solo senza corpo.
2. Chiedere all&#39;amministratore di ispezionare **Utenti > Campi attivi** e confrontare la modalità a valore singolo o multivalore del campo esistente. Non tentare una conversione di modalità tramite questa operazione.
3. Conferma se è già configurato un altro campo punto vendita. Questa richiesta non sostituisce un nome di campo configurato diverso; il riutilizzo di un campo esistente compatibile rappresenta un caso diverso.
4. Verifica la capacità per ulteriori campi multivalore e coordinala con l’importazione o il proprietario del connettore esistente. Non eliminare i campi o la configurazione come azione di recupero speculativa.
5. Chiedere all&#39;amministratore dell&#39;integrazione di confermare il contesto di amministrazione e `admin:write` in **Applicazioni** se l&#39;autorizzazione è in dubbio.
6. Ricontrolla la configurazione corrente prima di un&#39;altra scrittura. Se l&#39;errore generico persiste con le impostazioni compatibili, contattare il supporto Adobe Learning Manager indicando i dettagli della richiesta, dello stato e della risposta redatta.

Un errore di configurazione generico non stabilisce l&#39;impostazione non riuscita. Un Autore non può sostituire la configurazione, convertire un campo o fornire concessioni OAuth mancanti.

### Formato richiesta

**Proprietario:** sviluppatore di applicazioni. Il coinvolgimento dell’Amministratore di integrazione è appropriato per i controlli di autorizzazione, non come correzione dell’interfaccia utente per la sintassi.

1. Confrontare metodo e percorso con la matrice a sei operazioni. Includere il percorso di base `/primeapi/v2` corretto e l&#39;host regionale dell&#39;account previsto.
2. Inviare l&#39;intestazione `Accept` documentata. Per l&#39;assegnazione POST e DELETE, invia il file JSON `Content-Type` documentato e un corpo JSON flat leggibile.
3. Per la configurazione, inviare i parametri di query denominati e nessun corpo. Utilizzare il valore booleano `true` o `false` deliberatamente e utilizzare gli ID utente ALM numerici nei percorsi di assegnazione.
4. Rimuovi i parametri di query non dichiarati e i campi JSON non correlati. Correggere i problemi di formato prima di chiedere a un amministratore di modificare le impostazioni dell’account.
5. Se la richiesta di pulizia ha esito negativo, chiedere all&#39;amministratore dell&#39;integrazione di confermare il ruolo, le concessioni e l&#39;account dell&#39;applicazione. Chiedere all&#39;amministratore di confermare i dati di destinazione solo quando l&#39;errore indica l&#39;idoneità dell&#39;ufficio o dell&#39;utente. Mantieni i dettagli redatti per il supporto.

### Limitazione della velocità e guasti temporanei

**Proprietario:** sviluppatore di applicazioni per il posizionamento delle richieste; Amministratore di integrazione per il coordinamento del traffico delle applicazioni. Nessuna impostazione Autore o Campi attivi che corregge una singola richiesta limitata.

1. Su HTTP 429, esaminare `Retry-After` e sospendere le richieste per l&#39;intervallo indicato quando viene fornito. Le risposte relative ai limiti di velocità possono differire dall&#39;esempio di errore della risorsa.
2. Inspect `x-rate-limit` e `x-burst` se restituiti. Non copiare una quota di esempio da un’altra API né interpretare una dichiarazione numerica assente come utilizzo illimitato.
3. Ridurre la concorrenza e utilizzare i tentativi limitati per errori di lettura appropriati. Coordina il traffico condiviso con l’Amministratore di integrazione e altre applicazioni.
4. Prima di ritentare un&#39;assegnazione o una rimozione dopo un errore temporaneo o un timeout, leggere la relazione. La modifica prevista può essere già presente anche quando la risposta originale non è stata ricevuta.
5. In caso di errori persistenti del servizio, interrompere i tentativi automatici e contattare il supporto con i dettagli relativi a metodo, percorso, stato e risposta redatti. Non inviare token o dati personali come materiale per la risoluzione dei problemi.

### Risultati vuoti o incompleti

**Proprietario:** sviluppatore di applicazioni per la convalida dell&#39;analisi; amministratore per la configurazione dell&#39;ufficio e i dati utente; proprietario dell&#39;importazione o del connettore per modifiche a monte.

1. Ripeti la prima lettura pulita della pagina con lo stesso account, ruolo e dimensioni pagina positive. Rimuovere filtri e parametri non dichiarati durante l&#39;analisi di un elenco vuoto imprevisto.
2. Per un elenco di uffici, chiedere all&#39;amministratore di controllare **Utenti > Campi attivi**, il campo dell&#39;archivio configurato e i valori di ufficio approvati. È possibile configurare un campo prima che siano disponibili uffici designati.
3. Per un elenco utente-ufficio, confermare l&#39;utente separatamente tramite `GET /users/{id}` e **Utenti > Interni**. Un elenco di assegnazioni vuoto non dimostra che l&#39;utente esiste o è idoneo.
4. Per i membri di Office, non utilizzare una prima pagina mancante `links.next` come segnale di completamento. Verificare la progressione dell&#39;offset esplicita, gli stati effettivi dell&#39;utente e tutti i metadati che indicano un carico parziale.
5. Coordina le modifiche dell’iscrizione con il proprietario a monte. Registra duplicati, scansioni interrotte e risorse non risolte invece di trattare in modalità invisibile i risultati parziali come esportazione completa.
6. Dopo una scrittura, utilizzare i controlli di rilettura limitata prima di ripetere l&#39;operazione. Ridimensiona una mancata corrispondenza persistente dopo che l’account, gli ID, la configurazione e la relazione prevista sono stati confermati.

## Creare flussi di lavoro comuni

### Configurazione, individuazione e assegnazione

1. L’Amministratore di integrazione registra l’applicazione e dispone le autorizzazioni amministrative di lettura/scrittura necessarie.
2. L&#39;amministratore seleziona il nome del campo archivio e la modalità valore in **Utenti > Campi attivi** e conferma la proprietà dei relativi valori e associazioni utente.
3. Invia il POST di configurazione di sola query con il nome campo desiderato e la modalità valore esplicito. Gestire la risposta 204 vuota.
4. Stabilisci i valori dei punti vendita approvati e le associazioni degli utenti tramite l’interfaccia utente supportata o il flusso di lavoro di importazione proprietario. Leggi `GET /managedOffices` per scoprire i veri ID di ufficio.
5. Leggi `GET /users` e `GET /users/{id}` per selezionare un utente interno idoneo. Leggere gli uffici gestiti correnti prima di assegnarne un altro.
6. Invia al POST dell&#39;assegnazione l&#39;ID utente del percorso e l&#39;ID dell&#39;ufficio del corpo piatto. Gestire la risposta 201 vuota, quindi confermare l&#39;assegnazione di ufficio e i ruoli utente.

Non creare un ID ufficio combinando un nome di campo e un nome di ufficio. Le risposte di configurazione e assegnazione non forniscono un nuovo ID da estrarre.

### Creare un report per i membri dell&#39;ufficio

1. Individua gli uffici tramite `GET /managedOffices` e conserva l&#39;ID e il nome completi di ogni risorsa.
2. Leggi `GET /managedOffices/{id}/users` per ogni ufficio selezionato utilizzando offset espliciti e dimensioni di pagina positive fisse.
3. Mantieni gli stati utente restituiti effettivi e applica le regole di idoneità del report al di fuori della richiesta; questa operazione non dispone di un filtro dello stato utente pubblicato.
4. Risolvere ulteriori dettagli utente tramite il supporto di `GET /users/{id}` solo quando necessario. Utilizza le relazioni pubblicate e mantieni i dati personali al fine di creare report approvati.
5. Rimuovere i record duplicati in base all&#39;identità della risorsa, tenere conto delle modifiche apportate all&#39;appartenenza e contrassegnare le scansioni interrotte o parziali nel flusso di lavoro di reporting dell&#39;applicazione.

Questo flusso di lavoro non sostituisce un’esportazione completa account-utente né dimostra che ogni utente elencato è idoneo per l’assegnazione come responsabile di ufficio.

### Rimozione o trasferimento di una responsabilità di gestione di un ufficio

1. Leggere gli uffici gestiti dell&#39;utente corrente e confermare l&#39;ufficio da rimuovere.
2. Se un&#39;altra persona deve assumersi la responsabilità, scopri e conferma separatamente l&#39;ID, l&#39;account e l&#39;idoneità dell&#39;utente.
3. Chiedere all’Amministratore di decidere l’ordine di assegnazione previsto e valutare gli effetti del ruolo di Manager. L&#39;aggiunta a un utente e la rimozione da un altro sono richieste separate, non un trasferimento atomico.
4. Esegui ogni assegnazione o rimozione approvata con il corpo JSON flat appropriato. Confermare il risultato dopo ogni richiesta prima di procedere.
5. Leggi gli uffici e i ruoli rimanenti degli utenti. Risolvere eventuali timeout o risultati parziali prima di riprovare.

Questo flusso di lavoro non sposta l’iscrizione a Office e la segnalazione diretta.

## Domande frequenti

**Un Allievo può elencare i propri uffici gestiti?**
Non attraverso queste sei operazioni. Richiedono il contesto di amministratore e la relativa concessione OAuth amministrativa, anche quando l&#39;ID percorso è l&#39;ID del chiamante.

**Un token di amministrazione è intercambiabile con un token di Allievo?**
N. Gli ambiti sono concessioni OAuth, non ruoli account, e l’amministratore non è un superset universale di Allievi nelle API ALM. Utilizzare il ruolo effettivo e le concessioni pubblicate per ogni operazione.

**La configurazione crea ogni ufficio?**
N. Configura il campo punto vendita dell’account. Stabilire i valori approvati e le associazioni utente tramite il flusso di lavoro di installazione o importazione supportato, quindi individuare gli uffici risultanti tramite `GET /managedOffices`.

**Perché un corpo dell&#39;assegnazione è diverso da un corpo dell&#39;API utente?**
Assignment POST e DELETE utilizzano `id` e `type` di primo livello. Non eseguirne il wrapping in `data` o copiare un corpo di creazione/aggiornamento dell&#39;API utente.

**DELETE rimuove tutti gli uffici gestiti?**
N. Il corpo JSON richiesto seleziona un incarico di gestione dell’ufficio. Non elimina né cancella la configurazione dell’account di ufficio.

**La destinazione richiede il ruolo di manager prima dell&#39;assegnazione?**
Nessun ruolo Manager esistente richiesto per una destinazione interna idonea non eliminata. L&#39;assegnazione può concedere il ruolo; controllarlo in seguito. Il chiamante richiede ancora il contesto di amministrazione e `admin:write`.

**Una risposta 201 o 204 è sufficiente per contrassegnare la modifica come completata?**
N. Gestire la risposta vuota normalmente e leggere successivamente gli uffici gestiti dell&#39;utente di destinazione. Controllare i ruoli utente separatamente quando l&#39;effetto del ruolo è importante.

**È possibile utilizzare un cursore salvato come punto di controllo successivo della sincronizzazione?**
Questa famiglia non pubblica la paginazione del cursore. Un cursore restituito da un’API di supporto è una continuazione della sequenza di richieste, non un checkpoint di sincronizzazione durevole o un feed di eliminazione.

**È possibile espandere gli utenti o i manager di Office con Includi?**
Nessun parametro include pubblicato su queste sei operazioni. Utilizzare la lettura separata dell&#39;utente di ufficio per i membri e i dettagli dell&#39;API utente di supporto letti per l&#39;espansione consentita di `manager` e `account`.

**Un elenco 200 vuoto dimostra che l&#39;ufficio o l&#39;utente è valido?**
N. Verifica l&#39;ufficio rispetto a `GET /managedOffices`, conferma l&#39;utente con `GET /users/{id}` e verifica la configurazione dell&#39;interfaccia utente amministratore pertinente. Gli elenchi filtrati e i controlli di identità vuoti servono a scopi diversi.

**Cosa devo fare se il riferimento API mostra uno stato di operazione riuscita diverso?**
Gestisci la configurazione come 204, l&#39;assegnazione come 201 e la rimozione come 204, con corpi vuoti. Non è previsto l&#39;oggetto risposta di Managed Office visualizzato per le scritture nel riferimento. Utilizzare i passaggi di conferma dell&#39;endpoint.

## Risorse aggiuntive

- [Manuale per sviluppatori Adobe Learning Manager](https://experienceleague.adobe.com/it/docs/learning-manager/using/integration/developer-manual)
- [API di Office gestite nella Guida di riferimento per gli Stati Uniti](https://learningmanager.adobe.com/docs/primeapi/v2/#!/managed_office)
- [Informazioni di riferimento sulle API di Swagger (USA)](https://learningmanager.adobe.com/docs/primeapi/v2/)
- [Riferimento API Swagger UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/)
- [Informazioni di riferimento sulle API di APAC Swagger](https://learningmanagerapac.adobe.com/docs/primeapi/v2/)
- [Informazioni di riferimento sulle API di France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/)
- [Configura campi attivi](https://experienceleague.adobe.com/it/docs/learning-manager/using/admin/user-management/active-fields)
- [Aggiunta di utenti e gestione dei ruoli utente](https://experienceleague.adobe.com/it/docs/learning-manager/using/admin/user-management/add-users-user-groups)

Utilizzare il riferimento API per l&#39;area dell&#39;account, testare le modifiche con i dati di test approvati e confermare gli uffici e i ruoli risultanti prima di applicare il flusso di lavoro agli utenti della produzione.
