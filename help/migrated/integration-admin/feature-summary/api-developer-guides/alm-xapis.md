---
title: Adobe Learning Manager xAPI - Guida per gli sviluppatori
description: Collega esperienze di apprendimento esterne, completamento del modulo e record di apprendimento con Adobe Learning Manager.
product: Adobe Learning Manager
api_version: xAPI 1.0.3
endpoint_count: 18
http_methods:
  - GET
  - POST
  - PUT
  - DELETE
source-git-commit: 3c6d3dec8801036d695bd80f9d862fbc79213b65
workflow-type: tm+mt
source-wordcount: '19706'
ht-degree: 2%
---

# Adobe Learning Manager xAPI

**URL della richiesta regionale:** Gli esempi di richiesta in questa guida utilizzano l&#39;area geografica degli Stati Uniti. Conferma l’area geografica dell’account e utilizza gli URL di richiesta internazionali corrispondenti. Gli esempi sono stati testati in un conto di regione USA e non sono stati testati separatamente nelle altre regioni.

**Limiti applicabili a ogni operazione in questa guida**

- **Token di accesso rifiutato.** Una richiesta con token di accesso non valido, scaduto o con ambito insufficiente viene rifiutata dal servizio di autorizzazione con HTTP 401 e il titolo `Execution Error` prima che raggiunga l&#39;archivio record.
- **Troppe richieste.** Una richiesta oltre il limite è stata rifiutata con HTTP 429 e il corpo `{"message":"429 Too many requests"}`. La risposta include `Retry-After` (il numero di secondi di attesa), `x-rate-limit` (la frequenza configurata) e `x-burst` (la frammentazione configurata). La tariffa applicata è configurata da Adobe Learning Manager e può variare a seconda dell’account, dell’applicazione o dell’utente. Attendere `Retry-After`, quindi riprovare più lentamente e con una concorrenza minore.

Introduzione di esperienze di apprendimento esterne in Adobe Learning Manager (ALM). Utilizza le istruzioni xAPI per registrare le operazioni effettuate dall’Allievo, acquisire i risultati e connettere le attività esterne idonee all’avanzamento del modulo ALM. Recupera i record di apprendimento per la creazione di report, salva i dati di ripresa di Allievi/attività tramite lo stato e archivia i documenti dell’applicazione tramite le API Profilo agente e Profilo attività.

Questa guida descrive 18 operazioni in questo ordine: **Dichiarazione, Agenti, Attività, Stato, Profilo agente, Profilo attività, Informazioni su**. Illustra separatamente l&#39;accesso di Allievi e Amministratori, i corpi delle richieste pratiche, l&#39;individuazione degli identificatori, la navigazione delle risposte e la risoluzione dei problemi.

**Prima di iniziare:** utilizzare un account di test e le autorizzazioni OAuth xAPI corrette. Sostituisci tutti gli esempi di e-mail, ID, UUID e IRI attività con i valori di test autorizzati. Un esempio ben formato non autorizza un chiamante né crea un’iscrizione Allievo.

## Sommario

1. [Mappa delle finalità e delle risorse](#purpose-and-resource-map)
2. [Riferimento rapido e matrice dei ruoli](#quick-reference-and-role-matrix)
3. [Configurazione di un modulo xAPI e corso di prova](#set-up-an-xapi-module-and-test-course)
4. [Autenticazione, aree geografiche e intestazioni di richiesta](#authentication-regions-and-request-headers)
5. [Identificatori, payload, paginazione e limiti](#identifiers-payloads-pagination-and-limits)
6. [Payload di completamento e riferimento al campo JSON](#completion-payload-and-json-field-reference)
7. [Estratto conto](#statement)
8. [Agenti](#agents)
9. [Activity](#activity)
10. [Stato](#state)
11. [Profilo agente](#agent-profile)
12. [Profilo di attività](#activity-profile)
13. [Informazioni](#about)
14. [Navigazione delle risposte e supporto incluso](#response-navigation-and-include-support)
15. [Errori e risoluzione dei problemi](#errors-and-troubleshooting)
16. [Flussi di lavoro comuni e controlli di avvio](#common-workflows-and-launch-checks)
17. [Domande frequenti](#faq)
18. [Risorse aggiuntive](#additional-resources)

## Mappa delle finalità e delle risorse

### Che cosa fa xAPI

L’API Experience, comunemente chiamata **xAPI**, descrive le esperienze di apprendimento come un **attore, verbo e oggetto**: un Allievo ha completato un modulo, ha risposto a una domanda o ha seguito una procedura. Un risultato facoltativo registra il completamento, il superamento o il fallimento, i punteggi, la durata e le risposte. Il contesto e le estensioni aggiungono dettagli utili all’applicazione di apprendimento e agli strumenti di reporting.

Un **Learning Record Store (LRS)** accetta e recupera queste istruzioni. ALM dispone di un LRS integrato che riceve istruzioni da provider di attività xAPI esterni. Il lettore ALM non registra istruzioni xAPI da contenuti ospitati all&#39;interno di ALM; utilizza un provider di attività xAPI esterno per inviare istruzioni all&#39;LRS. Supporta xAPI 1.0.3. Non presumere che il supporto per xAPI 1.0.3 stabilisca anche il supporto per xAPI 2.0, un particolare profilo xAPI o un flusso di lavoro di avvio cmi5.

Per informazioni sullo standard più ampio, vedere [xAPI.com](https://xapi.com/) e la relativa [panoramica per sviluppatori](https://xapi.com/developer-overview/). Per le richieste ALM, utilizza le autorizzazioni, gli identificatori e le regole di completamento specifiche di ALM in questa guida.

### Dove può essere utile

- Collegare una piattaforma di addestramento, una valutazione o un simulatore esterni a un modulo xAPI ALM.
- Acquisizione di risultati più dettagliati rispetto al solo contrassegno di completamento, inclusi i dati di risposta e il tempo impiegato.
- Correlazione di un’esperienza tra più istruzioni utilizzando un UUID di registrazione.
- Recupera i record di apprendimento per un flusso di lavoro di reporting o di data warehouse approvato.
- Archivia le preferenze dell’applicazione per un agente o i metadati condivisi per un’attività senza considerare tali documenti come configurazione del corso ALM.

La registrazione di un’esperienza in LRS e l’aggiornamento di un modulo ALM sono risultati correlati ma diversi. Un’istruzione può essere archiviata senza modificare l’avanzamento del corso se l’Allievo, l’IRI del modulo, il corso o l’istanza del corso non possono essere risolti. Il completamento del corso dipende comunque dai requisiti configurati del corso.

### Glossario risorse

| Risorsa | Significato | Identità |
| --- | --- | --- |
| Estratto conto | Registrazione di un&#39;esperienza. Un&#39;istruzione esistente non viene modificata tramite PATCH. | UUID istruzione. |
| Agente | Persona rappresentata in un&#39;istruzione Alm per gli Allievi. | Usa l&#39;indirizzo e-mail registrato in `mbox`, preceduto da `mailto:`. |
| Persona | Risposta combinata di GET /agent. | I valori di identità vengono visualizzati in matrici come `mbox`. |
| Verbo | Cosa si è verificato, ad esempio se è stato completato o ha risposto. | Un vocabolario IRI in `verb.id`. |
| Activity | Esperienza o attività di apprendimento. | Un IRI in `object.id` o `activityId`. |
| Definizione dell&#39;attività | Dettagli di un&#39;attività leggibili e strutturati dall&#39;uomo. | Parte dell’Attività, non un nuovo corso ALM. |
| Documento di stato | Dati di ripresa/segnalibro/risposta dell&#39;applicazione per un agente e un&#39;attività, con registrazione facoltativa. | UUID di stato distinto. Lo schema del corpo appartiene all&#39;applicazione. |
| Profilo agente | Documento dell&#39;applicazione associato a un agente. | Un nuovo UUID del profilo e un valore di query dell’agente. |
| Profilo di attività | Documento dell&#39;applicazione utilizzato per un&#39;attività. | Un nuovo UUID profilo e un IRI attività. |
| Registrazione | Identificatore di correlazione per un&#39;esperienza o un tentativo particolare. | Un UUID; non un ID di iscrizione composto ALM. |
| Oggetto di apprendimento ALM, istanza, iscrizione, risorsa modulo | Il corso ALM e l’assegnazione dell’Allievo utilizzati per collegare un risultato di apprendimento. | ID v2 separati; non sostituirli con un IRI attività. |

## Riferimento rapido e matrice dei ruoli

I percorsi seguenti sono relativi alla base LRS mostrata nel riferimento API xAPI per il tuo account. Per il riferimento USA, la base è `https://captivateprimelrs.adobe.com/api/xapi`. Vedere [aree geografiche e intestazioni](#authentication-regions-and-request-headers).

Gli ambiti OAuth sono concessioni di applicazioni, non ruoli account. Se si tiene premuto Admin nell&#39;interfaccia utente, `admin:xapi` non viene aggiunto a un token e la selezione di un ruolo nel riferimento API non modifica un token esistente. Non considerare l’accesso come un superset universale dell’accesso degli Allievi.

| Imposta | Funzionamento | Autorizzazione e limiti dell’Allievo | Autorizzazioni amministratore e limiti |
| --- | --- | --- | --- |
| Estratto conto | `POST https://captivateprimelrs.adobe.com/api/xapi/statements` | `learner:xapi`; l&#39;attore deve essere il chiamante. | `admin:xapi`; l&#39;attore deve essere un utente registrato nell&#39;account. |
| Estratto conto | `PUT https://captivateprimelrs.adobe.com/api/xapi/statements` | `learner:xapi`; l&#39;attore deve essere il chiamante. | `admin:xapi`; l&#39;attore deve essere un utente registrato nell&#39;account. |
| Estratto conto | `GET https://captivateprimelrs.adobe.com/api/xapi/statements` | `learner:xapi`; raccolta correlata al chiamante; anche le singole letture convalidano l’identità dell’allievo. Le letture di istruzioni annullate sono limitate. | `admin:xapi`; record account, con filtri supportati. |
| Agenti | `GET https://captivateprimelrs.adobe.com/api/xapi/agents` | `learner:xapi`; ricerca agente account registrato. Non si tratta di una directory pubblica senza restrizioni. | `admin:xapi`; ricerca agente account registrato. |
| Activity | `GET https://captivateprimelrs.adobe.com/api/xapi/activities` | `learner:xapi`; attività archiviata nell&#39;account dall&#39;IRI. | `admin:xapi`; attività archiviata nell&#39;account dall&#39;IRI. |
| Stato | `GET https://captivateprimelrs.adobe.com/api/xapi/activities/state` | `learner:xapi`; l&#39;agente fornito deve essere il chiamante; selezionare l&#39;UUID tramite il mapping dell&#39;applicazione corretto. | `admin:xapi`; agente dell&#39;account idoneo; sono applicabili le avvertenze relative all&#39;associazione UUID singolo. |
| Stato | `PUT https://captivateprimelrs.adobe.com/api/xapi/activities/state` | `learner:xapi`; l&#39;agente fornito deve essere il chiamante; nuovo UUID stato. | `admin:xapi`; agente account idoneo; nuovo UUID stato. |
| Stato | `POST https://captivateprimelrs.adobe.com/api/xapi/activities/state` | `learner:xapi`; l&#39;agente fornito deve essere il chiamante; creare/aggiornare il documento selezionato. | `admin:xapi`; agente account idoneo; crea/aggiorna il documento selezionato. |
| Stato | `DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/state` | `learner:xapi`; l&#39;agente fornito deve essere il chiamante; approvazione esplicita di documenti/raccolte. | `admin:xapi`; agente account idoneo; approvazione esplicita di documenti/raccolte. |
| Profilo agente | `GET https://captivateprimelrs.adobe.com/api/xapi/agents/profile` | `learner:xapi`; l&#39;agente fornito deve essere il chiamante. | `admin:xapi`; l&#39;agente fornito deve essere registrato nell&#39;account. |
| Profilo agente | `PUT https://captivateprimelrs.adobe.com/api/xapi/agents/profile` | `learner:xapi`; l&#39;agente fornito deve essere il chiamante. | `admin:xapi`; l&#39;agente fornito deve essere registrato nell&#39;account. |
| Profilo agente | `POST https://captivateprimelrs.adobe.com/api/xapi/agents/profile` | `learner:xapi`; l&#39;agente fornito deve essere il chiamante. | `admin:xapi`; l&#39;agente fornito deve essere registrato nell&#39;account. |
| Profilo agente | `DELETE https://captivateprimelrs.adobe.com/api/xapi/agents/profile` | `learner:xapi`; l&#39;agente fornito deve essere il chiamante. | `admin:xapi`; l&#39;agente fornito deve essere registrato nell&#39;account. |
| Profilo di attività | `GET https://captivateprimelrs.adobe.com/api/xapi/activities/profile` | `learner:xapi`; documento di attività con ambito account. | `admin:xapi`; documento di attività con ambito account. |
| Profilo di attività | `PUT https://captivateprimelrs.adobe.com/api/xapi/activities/profile` | `learner:xapi`; documento di attività con ambito account. | `admin:xapi`; documento di attività con ambito account. |
| Profilo di attività | `POST https://captivateprimelrs.adobe.com/api/xapi/activities/profile` | `learner:xapi`; documento di attività con ambito account. | `admin:xapi`; documento di attività con ambito account. |
| Profilo di attività | `DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/profile` | `learner:xapi`; documento di attività con ambito account. | `admin:xapi`; documento di attività con ambito account. |
| Informazioni | `GET https://captivateprimelrs.adobe.com/api/xapi/about` | Individuazione delle versioni; nessun dato specifico dell’Allievo. | Individuazione delle versioni; nessun dato specifico dell&#39;amministratore. |

**Tariffe per tutte le 18 operazioni:** In questa posizione non è stato stabilito un valore fisso per ogni richiesta di operazione al minuto. Utilizza i volumi di richiesta limitati, rispetta `429` e `Retry-After` quando restituiti e chiedi al supporto ALM i limiti applicabili al tuo account. Non utilizzare l&#39;assenza di una tariffa indicata come permesso per chiamate illimitate. La stessa regola si applica a ogni sezione di endpoint.

**Includi per entrambi i ruoli:** Queste operazioni xAPI non forniscono la funzionalità `include` della risorsa correlata v2. [Navigazione delle risposte](#response-navigation-and-include-support) spiega le forme JSON raw corrette e la procedura dettagliata separata per l&#39;individuazione v2.

## Configurazione di un modulo xAPI e corso di prova

I passaggi del modulo/corso riportati di seguito supportano i flussi di lavoro dei risultati dell’apprendimento collegati. Per l&#39;archiviazione indipendente dei dati del curriculum, utilizzare [Prepara un flusso di lavoro di stato](#prepare-a-state-workflow); una pubblicazione o un&#39;iscrizione al corso non è un prerequisito solo per l&#39;archiviazione dei documenti.

### Amministratore di integrazione: registrazione e autorizzazione dell’applicazione

1. Accedi come Amministratore dell’integrazione e apri **Applicazioni > Registra**.
2. Registra l&#39;applicazione e i relativi domini di reindirizzamento consentiti.
3. Abilita le autorizzazioni **Accesso in lettura e scrittura xAPI del ruolo Allievo** e/o **Accesso in lettura e scrittura xAPI del ruolo Amministratore**. Concedere solo ciò di cui l&#39;applicazione ha bisogno.
4. Salva l’applicazione. Mantenere il segreto del client nell’ambiente di integrazione affidabile.
5. Completa l&#39;autorizzazione per la concessione `learner:xapi` o `admin:xapi` richiesta per l&#39;area dell&#39;account. Genera e verifica separatamente ogni token di ruolo effettivo.
6. Se l’integrazione rileva anche utenti, risorse del corso o iscrizioni tramite v2, concedi l’autorizzazione `learner:read` o `admin:read` corrispondente. Una concessione xAPI non concede automaticamente letture v2 e una concessione di lettura v2 non concede automaticamente l’accesso xAPI.

La sola modifica dell&#39;autorizzazione di un&#39;applicazione non è un&#39;alternativa per ottenere la sovvenzione approvata prevista. Non si deve presumere che l’aggiornamento di un token aggiunga un ambito mancante.

### Autore: creazione del modulo attività

1. Apri il flusso di lavoro di creazione del corso e aggiungi un **modulo attività**.
2. In **Tipo**, scegli **Modulo basato su xAPI**.
3. Immetti l&#39;IRI attività che la piattaforma esterna invierà come `object.id` o consenti ad ALM di generare un IRI.
4. Torna alla pagina Modulo attività e copia esattamente l’IRI salvato. Mantenere sincronizzata la configurazione della piattaforma esterna e del modulo ALM.
5. Publish il modulo e il corso tramite il normale flusso di lavoro di creazione.

Un IRI identifica un&#39;attività logica e deve essere univoco per la configurazione del modulo pertinente. Non riutilizzare un IRI per moduli non correlati. I flussi di lavoro per account condiviso e certificazione ricorrente possono produrre un IRI diverso; individuare la destinazione corrente invece di trasferire un valore precedente.

### Amministratore: prepara l’Allievo e l’istanza del corso

1. In **Utenti > Interni** o **Utenti > Esterni**, verifica che l’Allievo sia registrato e idoneo nell’account di destinazione.
2. Aprire il corso e confermarne lo stato di pubblicazione e l&#39;istanza desiderata.
3. Registra l’Allievo di prova in quell’istanza tramite il normale flusso di lavoro di iscrizione.
4. Conferma che il modulo xAPI è il modulo di destinazione e controlla gli altri moduli obbligatori, i prerequisiti, le scadenze e i requisiti di completamento.
5. Se sono coinvolte più iscrizioni o istanze del corso, identifica esplicitamente l’iscrizione prevista prima di inviarla per il completamento. Un UUID di registrazione personalizzato da solo non seleziona un’istanza di corso ALM. Consulta [6.11 Allievi con più di un’iscrizione a un corso](#learners-with-more-than-one-enrollment-in-a-course).

### Collega il provider di attività esterno

Fornisci al provider di attività l’endpoint LRS corretto, il meccanismo di autorizzazione approvato, l’identità dell’Allievo registrato e l’IRI attività del modulo. Un IRI attività è un identificatore; non è necessario che sia lo stesso URL che apre il corso di formazione. Non inserire token di connessione nell&#39;IRI attività, nel corpo del documento, nelle estensioni o nelle schermate condivise.

Per un semplice test del modulo mappato, utilizzare il [payload di completamento](#complete-an-alm-xapi-module) dopo aver sostituito la cassetta postale e l&#39;IRI attività. Leggere nuovamente l&#39;istruzione restituita e quindi confermare il risultato del modulo in ALM. Un successo HTTP conferma l’elaborazione della richiesta, non che ogni requisito del corso sia stato soddisfatto.

### Scarica il report xAPI

**Amministratore:** Aprire **Report > Report Excel > Report attività xAPI**. Genera e scarica il report utilizzando i controlli dei report disponibili, quindi controlla l’Allievo, l’attività e il periodo di reporting pertinenti. Il report è separato dalla trascrizione dell’Allievo e dalla risposta dell’istruzione non elaborata GET.

**I flussi di lavoro del connettore FTP e Box per Amministratore integrazione:** possono generare o pianificare un **report di attività xAPI** per un&#39;integrazione downstream approvata. Configurare la destinazione e la pianificazione tramite il connettore, non tramite un endpoint non documentato in questa famiglia.

Le opzioni `result.response`, i metadati descrittivi e le estensioni personalizzate rimangono utili nelle istruzioni recuperate anche quando non vengono renderizzate come colonne di trascrizione dedicate. Non promettere che ogni chiave personalizzata diventi un&#39;interfaccia utente ALM separata o una colonna report separata.

Per la configurazione del prodotto e il flusso di lavoro dei report, consulta [xAPI in Learning Manager](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/xapi).

## Autenticazione, aree geografiche e intestazioni di richiesta

### Apri il riferimento per l’area del tuo account

| Area Conto | Riferimento API Swagger xAPI | Riferimento API Swagger v2 per il supporto dell&#39;individuazione |
| --- | --- | --- |
| USA | [Riferimento xAPI USA](https://learningmanager.adobe.com/docs/primeapi/xapi/) | [Riferimento USA v2](https://learningmanager.adobe.com/docs/primeapi/v2/) |
| UE | [Riferimento xAPI UE](https://learningmanagereu.adobe.com/docs/primeapi/xapi/) | [Riferimento EU v2](https://learningmanagereu.adobe.com/docs/primeapi/v2/) |
| APAC | [Riferimento xAPI APAC](https://learningmanagerapac.adobe.com/docs/primeapi/xapi/) | [Riferimento APAC v2](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) |
| Francia | [Riferimento xAPI Francia](https://learningmanagerfr.adobe.com/docs/primeapi/xapi/) | [Francia v2 reference](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) |

Utilizza l’host ALM regionale assegnato dall’account per l’accesso e l’autorizzazione OAuth. Per le operazioni xAPI, utilizzare l&#39;host della richiesta **LRS mostrato dal riferimento xAPI regionale**. L&#39;host di autorizzazione ALM e l&#39;host di richiesta LRS possono essere diversi. Non aggiungere questi percorsi xAPI a `/primeapi/v2` e non dedurre un nome host LRS UE o APAC modificando il nome host USA.

### Prova nel riferimento API Swagger

1. Apri il riferimento xAPI per l’area dell’account. Se necessario, utilizza il selettore API per scegliere **xAPI**.
2. In **Seleziona ruolo**, scegli **Allievo** o **Amministratore** per l’operazione che stai testando.
3. Seleziona **Autorizza** e autorizza l&#39;account corrispondente e l&#39;ambito xAPI. Il selettore modifica il contesto del ruolo visualizzato, ma non aggiorna il token.
4. Espandete il set e l’operazione desiderati. Immettere l&#39;intestazione esatta, i valori di query e il corpo della richiesta richiesti dall&#39;endpoint.
5. Seleziona **Prova!**. Controllare l&#39;**URL della richiesta**, **URL** generato, lo stato della risposta, le intestazioni della risposta e il corpo della risposta. Il ricciolo generato è utile per ispezionare gli elementi inviati; questa guida non richiede una richiesta della riga di comando.
6. Rimuovi token, informazioni personali e URL protetti prima di condividere tali dettagli.

**Prova! invia una richiesta reale.** Utilizza un account di test per scritture di istruzioni, aggiornamenti del profilo ed eliminazioni. Se nel modulo di test non è disponibile un campo di query facoltativo, utilizza uno strumento API HTTP con i parametri qui documentati; non creare un corpo della richiesta JSON per un GET di sola query.

### Intestazioni standard

Per operazioni xAPI protette:

```http
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Accept: application/json
```

Per JSON-body scrive, invia anche:

```http
Content-Type: application/json
```

Utilizza il tipo di supporto `application/json` esatto per gli esempi di profilo JSON e stato. L’aggiunta di un suffisso charset modifica il trattamento di unione dei documenti e può causare un errore di tipo supporto incompatibile. Per un documento di profilo o stato recuperato, utilizzare il relativo `Content-Type` restituito per scegliere il parser. Per le istruzioni richieste con `attachments=true`, gestire una risposta `multipart/mixed` anziché presupporre che l&#39;intera risposta sia JSON.

Per le richieste di profilo con `If-Match` o `If-None-Match`, utilizza un backend attendibile o un client API HTTP se il browser blocca la verifica preliminare tra origini. Il criterio di origine incrociata LRS può rifiutare queste intestazioni condizionali prima che l&#39;endpoint riceva la richiesta. Non rimuovere una condizione di concorrenza necessaria per ovviare a tale restrizione del browser.

L&#39;operazione Informazioni può essere chiamata senza un token di ruolo o un&#39;intestazione di versione della richiesta. Riporta solo la funzionalità di versione; il suo successo non verifica le concessioni richieste per gli endpoint protetti.

Invia `X-Experience-API-Version` su ogni richiesta protetta. La richiesta viene instradata in base alla presenza o meno dell&#39;intestazione e il suo valore viene controllato in seguito. Una richiesta autenticata che omette l&#39;intestazione viene gestita come una richiesta precedente: per le richieste di istruzioni, attività e agenti restituisce HTTP 400 senza corpo, quindi un&#39;intestazione mancante è facile da confondere per un problema di token o di parametro.

### Privacy e modifiche sicure

- Utilizza l’autorizzazione per singolo Allievo per i flussi di lavoro Allievo che hanno effettuato l’accesso e che sono registrati. Non pubblicare un token Allievo condiviso come feed di dati anonimo.
- Mantieni l&#39;autorizzazione amministrativa su un backend affidabile e applica i controlli delle autorizzazioni nella tua applicazione.
- Le istruzioni, le risposte, i documenti del profilo, i nomi, le e-mail e gli allegati possono contenere informazioni personali o riservate. Raccogli solo i dettagli approvati.
- Utilizzare un UUID di istruzione nuovo per un evento realmente nuovo e riutilizzare l&#39;UUID originale quando si verifica o si riprova tale evento.
- Non ritentare un evento di apprendimento con un nuovo UUID dopo un timeout: un secondo evento può aggiungere durata o aggiornare nuovamente un livello.
- Utilizza un UUID nuovo e distinto per ogni documento indipendente relativo a Stato, Profilo agente e Profilo attività. Separare gli UUID di stato tra le attività e le registrazioni e applicare la mappatura dei documenti nell&#39;applicazione. Non utilizzare valori di attività/agente forniti dal chiamante come unico meccanismo di isolamento per un UUID riutilizzato.
- Escludi token e configurazione riservata dell’applicazione da estensioni e documenti personalizzati.

## Identificatori, payload, paginazione e limiti

### Da dove proviene ogni identificatore

| Input o filtro | Dove reperirlo | Regola di utilizzo e sostituzione |
| --- | --- | --- |
| `statementId` o istruzione `id` | Matrice UUID restituita da POST /statements; `statements[].id` da GET /statements; o da un nuovo UUID generato dall&#39;applicazione per PUT. | Mantieni l’UUID restituito. Per PUT, un corpo facoltativo `id` deve corrispondere all&#39;UUID della query. |
| `voidedStatementId` | UUID dell&#39;istruzione originale ottenuto prima dello svuotamento o `object.id` di StatementRef di svuotamento. | Si tratta dell&#39;ID originale annullato, non dell&#39;ID della nuova istruzione di annullamento. Le letture dell’Allievo che utilizzano questo filtro sono limitate. |
| `agent`, `actor.mbox` | v2 GET /user per se stesso o un amministratore autorizzato GET /users/{id}; utilizza `data.attributes.email`. GET /agent fornisce informazioni combinate sulle persone. | Aggiungere all&#39;e-mail registrata il prefisso `mailto:` e inviare l&#39;agente come JSON con stringhe per una query `agent`. GET /agent non crea un Allievo ALM né alloca un nuovo ID utente. |
| `activity`, `activityId`, Attività `object.id` | L&#39;IRI del modulo attività autore salvato; la risorsa v2 correlata corretta `attributes.location`; o l&#39;ID attività in una risposta esistente di istruzione/GET/attività. | Copia esattamente l&#39;IRI corrente. `activity` è il nome del filtro Istruzione; `activityId` è utilizzato dagli endpoint del profilo attività e attività. |
| `verb`, `verb.id` | Il vocabolario xAPI scelto, ad esempio l&#39;IRI completato dall&#39;ADL o un `statements[].verb.id` esistente. | In questi sette insiemi non è presente alcun endpoint di tipo elenco verbi. Mantenere il vocabolario IRI e il suo significato. |
| Agente/Attività `profileId` | Un nuovo UUID generato dall&#39;applicazione durante la creazione di un documento; quindi GET l&#39;endpoint del profilo pertinente senza `profileId` per elencare gli UUID archiviati. | Nessun endpoint di emissione UUID del profilo. Mantieni UUID separati per documenti separati e riutilizza solo l’UUID del documento in fase di aggiornamento. |
| `stateId` | Genera un nuovo UUID applicazione per un documento di stato; GET /activities/state senza elenchi stateId corrispondenti agli UUID memorizzati. | Nessun endpoint di emissione con ID di stato. Mantieni un UUID distinto e la mappatura corretta di account/agente/attività/registrazione per ogni documento indipendente. |
| `registration`, `context.registration` | UUID di registrazione assegnato dal provider di attività o `context.registration` da un&#39;istruzione recuperata in precedenza. | In questa famiglia non è presente alcun endpoint di creazione della registrazione. Mantieni un UUID per l’esperienza che intendi correlare. Non sostituire un ID di iscrizione ALM. |
| ID corso ALM | v2 GET /learningObjects o una lettura autorizzata dei dettagli del corso. | Solo per il supporto dell&#39;installazione, ad esempio `course:70001`. Non è l’IRI attività xAPI. |
| ID istanza corso ALM | Relazione `instances` o istanza inclusa nella lettura dei dettagli del corso. | Selezionate l’istanza desiderata. Il suo ID pubblico non è un UUID di registrazione. |
| ID iscrizione ALM | Allievo: v2 GET /enrollments. Amministratore: v2 GET /users/{id}/enrollments. | Utilizzare l&#39;endpoint di registrazione specifico per il ruolo appropriato. Non dividere un ID di registrazione composito per produrre l’identità xAPI. |
| ID modulo/risorsa | L&#39;istanza del corso `loResources` e ogni relazione del modulo `resources` nella versione 2. | Usalo per individuare il modulo corretto e il relativo IRI; non utilizzare quell’ID composito come ID oggetto xAPI. |
| ID attività contesto e chiavi di estensione personalizzate | Il vocabolario approvato del provider di attività, il contesto esistente in un&#39;istruzione recuperata o uno spazio dei nomi controllato dall&#39;organizzazione. | Nessun endpoint in questi set emette IRI vocabolari personalizzati. Una chiave di estensione è un IRI, non un ID oggetto ALM. |
| Allegato `fileUrl`, `length`, `sha2` | L&#39;archivio delle prove approvato, la lunghezza esatta dei byte del file e l&#39;hash di tali byte. | Nessun endpoint produce metadati di allegati validi. Sostituire tutti i valori insieme quando il file viene modificato. |

[La procedura dettagliata per l&#39;individuazione v2](#discover-the-module-iri-through-v2) mostra l&#39;esplorazione esatta di `data`, `attributes`, `relationships` e `included`. Le letture di supporto necessitano di un ambito v2 specifico.

### Eseguire query su valori e famiglie di corpi

xAPI utilizza il formato JSON di istruzione e documento non elaborato, non una busta v2 `data.type.attributes`. Gli esempi di GET e DELETE sono **solo query: nessun corpo**. POST /statements accetta un oggetto Statement o una matrice. PUT /statements accetta un oggetto Statement. Profile PUT/POST e State PUT/POST accettano il documento dell&#39;applicazione stesso, non un wrapper `content` obbligatorio. Utilizza un oggetto JSON radice per gli esempi esatti di documenti JSON; sono consentite matrici nidificate. In questo ambito di sette insiemi non è presente alcuna operazione PATCH.

Ad esempio, il valore logico di una query `agent` è:

```json
{
  "mbox": "mailto:xyzuser@example.com",
  "objectType": "Agent"
}
```

Codifica mediante URL il valore JSON completo una volta quando lo inserisci in una stringa di query. Mantieni booleani come `true`/`false` e i valori numerici come numeri in JSON; non inserirli tra virgolette. Utilizzare matrici in cui il payload definisce matrici, tra cui `attachments` e `contextActivities.parent`, `grouping`, `category` e `other`.

### Impaginazione e ordinamento delle istruzioni

| Parametro o comportamento | Regola |
| --- | --- |
| `limit` | Il valore predefinito effettivo è 5. I valori mancanti, zero o negativi utilizzano l’impostazione predefinita; inviano un valore delimitato positivo per il paging prevedibile. In questo caso non è stato stabilito un massimo positivo universale. |
| `offset` | Il valore predefinito è 0. I valori non positivi iniziano da 0. Preferisci seguire l&#39;URL `more` restituito per ricompilare la query successiva. |
| `ascending` | L&#39;impostazione predefinita è `false`: in ordine decrescente di tempo archiviato. `true` richieste in ordine crescente in fase di archiviazione. |
| `since` | Seleziona le istruzioni memorizzate rigorosamente dopo il timestamp fornito. |
| `until` | Seleziona le istruzioni memorizzate in corrispondenza o prima del timestamp fornito. |
| `more` | URL di continuazione che include parametri basati sull&#39;offset. Può essere assente quando non viene fornita alcuna continuazione. Una pagina intera può comunque essere seguita da una pagina vuota. |
| Tempi di memorizzazione uguali | Non presumere un ordine secondario stabile per i record con lo stesso tempo memorizzato. |
| Cursore, ordinamento, inclusione | Non aggiungere `page[cursor]`, `page[limit]`, `page[offset]`, `sort` o `include` a un GET di istruzioni xAPI. Non sono la sintassi di questo parametro di endpoint. |

Un URL `more` non è un checkpoint di sincronizzazione durevole. Prima di inoltrare l’autorizzazione, convalida i parametri relativi a host HTTPS, percorso pubblico e query in base agli endpoint approvati per l’area dell’account. Una continuazione può utilizzare un nome host Adobe LRS diverso dal riferimento API. Se il nome host non è stato approvato per l&#39;integrazione, mantenere l&#39;endpoint LRS HTTPS noto e applicare la query di paging convalidata allo stesso percorso `https://captivateprimelrs.adobe.com/api/xapi/statements`. Non inviare un token a un&#39;origine non verificata. Mantieni tutti i filtri restituiti e l’offset aggiornato.

Per l’estrazione incrementale, utilizza una finestra di stored-time limitata approvata, conserva gli UUID delle istruzioni per la deduplicazione, segui ogni continuazione convalidata e considera i record in ritardo e a tempo uguale. Non utilizzare l’evento di apprendimento `timestamp` come se fosse il filtro LRS per l’ora di archiviazione.

Gli elenchi Profilo e ID stato non contengono parametri esposti per dimensioni pagina, scostamento, cursore o ordinamento. L&#39;ora di aggiornamento del documento dei filtri facoltativi `since` è filtrata. La selezione dell&#39;elenco di stati utilizza anche la registrazione dell&#39;agente, dell&#39;attività e facoltativa; omettendo la registrazione è possibile includere documenti corrispondenti tra le registrazioni. Le letture dei dettagli degli agenti e delle attività non sono raccolte impaginate.

### Dimensioni del payload e sicurezza del batch

Non è stato stabilito alcun valore massimo per il conteggio batch delle istruzioni universali, il conteggio byte delle istruzioni o il conteggio byte dei profili. Mantenere i batch piccoli e focalizzati sui payload, quindi seguire le linee guida dell&#39;account e gli errori restituiti. Le scritture del profilo di attività possono rifiutare un corpo di dimensioni eccessive con `403`. Non si presuppone la stessa soglia numerica per ogni account o per i profili di agente.

Non inviare un batch misto di nuove istruzioni e ID di istruzioni precedentemente memorizzati presupponendo che ogni elemento venga elaborato. Un ID comparabile esistente può restituire `204` senza la normale matrice new-ID. Verifica gli ID previsti dopo un nuovo tentativo o una risposta insolita. Una matrice di POST vuota può restituire `200` con `[]`, il che non è una prova che si sia verificato un evento di completamento.

### Unione profili e regole di concorrenza

| Funzionamento | Comportamento |
| --- | --- |
| Profile PUT, nuovo UUID | Specificare `If-None-Match: *` per l&#39;utilizzo solo per la creazione. Errore di un nuovo PUT non condizionale. |
| Profile PUT, UUID esistente | Leggere il documento e riutilizzare l&#39;ETag tra virgolette esatte in `If-Match`. Un aggiornamento non condizionale è in conflitto; un tag non aggiornato non soddisfa la precondizione. |
| Profile PUT o POST, esatto `application/json` | Combinazione di tasti JSON di primo livello ridotta. I nuovi valori sovrascrivono le stesse chiavi; le chiavi di primo livello non sono presenti. Gli oggetti e gli array nidificati vengono sostituiti nella chiave di livello superiore, senza unirli ricorsivamente. |
| Profile PUT o POST, altro tipo di contenuto | Sostituzione del contenuto non elaborato anziché la regola di unione JSON. La modifica tra contenuto JSON e contenuto non JSON può non riuscire. |
| Profile POST | Non applica `If-Match` o `If-None-Match` specificati. Preferisci PUT per gli aggiornamenti protetti. |
| Profile DELETE | Non applica queste intestazioni condizionali. Confermare il documento desiderato prima dell&#39;eliminazione. |
| GET di profili, UUID mancante | Una risposta corretta può essere priva di corpo del documento. Non considerare un `200` vuoto come un documento JSON compilato. |

La semantica di aggiornamento dello stato è distinta dalla semantica del profilo: PUT crea un nuovo UUID di stato e crea conflitti se già esistente; POST lo crea/aggiorna. Non applicare le condizioni di aggiornamento ETag del profilo allo stato. Per l&#39;ambito di unione ed eliminazione JSON, vedere [Stato](#state).

## Payload di completamento e riferimento al campo JSON

### Completare un modulo xAPI ALM

**Metodo e percorso:** `POST https://captivateprimelrs.adobe.com/api/xapi/statements` nella base LRS account. **Corpo:** un&#39;istruzione JSON non elaborata. **Autorizzazione:** `learner:xapi` per l’Allievo autenticato o `admin:xapi` per un flusso di lavoro Allievo con account autorizzato.

**Prerequisiti:** un Allievo registrato, un’iscrizione idonea nell’istanza del corso prevista e un modulo di attività xAPI pubblicato il cui IRI salvato è esattamente uguale a `object.id`. Sostituisci `xyzuser@example.com` con l’e-mail dell’Allievo registrato e sostituisci l’IRI attività di esempio con l’IRI del modulo salvato. Questi valori di esempio non sono garantiti per esistere nel tuo account.

**JSON pronto per l&#39;operazione Incolla:**

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity"
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true
  }
}
```

Il rendiconto registra un&#39;attività completata e riuscita con i valori del punteggio forniti. `result.completion` e `result.success` esprimono fatti diversi: fatto e passato. Un punteggio da solo non è un’istruzione di completamento.

**Confermare il risultato:**
1. Controllare la risposta del POST e mantenere l&#39;UUID dell&#39;istruzione restituita. Una normale risposta new-statement è una matrice JSON UUID.
2. Leggere l&#39;UUID con GET /statements?statementId={returned-uuid}; verificare l&#39;attore, l&#39;IRI dell&#39;attività, il risultato, il timestamp e l&#39;ora di archiviazione.
3. Conferma il risultato del modulo di destinazione e l’istanza del corso nel flusso di lavoro Allievo/corso. Altri moduli obbligatori possono mantenere il corso incompleto.
4. Chiedere all’Amministratore di generare il report di attività xAPI per il periodo appropriato e di ispezionare l’esperienza registrata.

### Ogni chiave nel campione di completamento

| Percorso JSON | Tipo | Valore e scopo del campione |
| --- | --- | --- |
| `verb` | oggetto | Contiene l&#39;azione. |
| `verb.id` | Stringa IRI | ADL completato identifica l&#39;azione di completamento; non sostituirla con testo di visualizzazione. |
| `actor` | oggetto | Identifica la persona la cui esperienza è registrata. |
| `actor.mbox` | stringa | `mailto:xyzuser@example.com`; indirizzo e-mail ALM registrato, con prefisso mailto. |
| `actor.objectType` | stringa | `Agent`; la rappresentazione della persona utilizzata per il completamento del modulo. |
| `object` | oggetto | Attività di apprendimento completata. |
| `object.id` | Stringa IRI | L’IRI attività del modulo xAPI salvato non è un ID corso, un ID risorsa o un ID iscrizione. |
| `object.objectType` | stringa | `Activity`; lo distingue da un oggetto Agent, StatementRef o SubStatement. |
| `result` | oggetto | Risultato misurato associato a questa attività. |
| `result.score` | oggetto | Sono stati specificati i valori di punteggio. Non viene contrassegnato il completamento. |
| `result.score.max` | numero | 100 è il limite superiore della scala del punteggio non elaborato. |
| `result.score.min` | numero | 30 è il limite inferiore della scala del punteggio non elaborato. Non si tratta di una soglia minima. |
| `result.score.raw` | numero | 70 è il punteggio raw ottenuto. Se vengono specificati dei limiti, questi devono rientrare nel campo di applicazione. |
| `result.score.scaled` | numero | 0,77 è un punteggio normalizzato fornito separatamente. L’intervallo consentito è compreso tra -1 e 1; per il punteggio percentuale ordinario rappresenta il 77%. ALM non deriva dai tre valori di punteggio non elaborato di questa richiesta. |
| `result.success` | booleano | `true` indica che l’Allievo ha superato o raggiunto la condizione di successo prevista. |
| `result.completion` | booleano | `true` indica che l&#39;attività è stata completata. |

**Coerenza del punteggio:** In questo esempio viene mantenuto un punteggio non elaborato pari a 70 e un punteggio ridimensionato pari a 0,77. Inviali insieme solo se rappresentano correttamente la policy di punteggio della tua piattaforma esterna. Se l’intento è semplicemente del 70%, scegli il valore di ridimensionamento corrispondente di 0,70. L&#39;API non reinterpreta `min: 30` come punteggio minimo o non calcola un punteggio ridimensionato.

### Aggiungere informazioni descrittive, contesto e risultati personalizzati

Nell&#39;esempio seguente vengono mantenuti gli stessi valori di completamento e punteggio e vengono aggiunte le proprietà facoltative. Si tratta di un esempio separato dello stesso progetto di payload, non di un secondo evento da pubblicare immediatamente dopo il primo. Sostituisci l’UUID e le marche temporali con i valori dell’evento reale e utilizza solo i campi opzionali pertinenti per l’integrazione. Lasciare `stored` gestito dal server e normalmente `authority` fuori dalla richiesta.

**Metodo e percorso:** `POST https://captivateprimelrs.adobe.com/api/xapi/statements`. **Autorizzazioni e prerequisiti del modulo:** uguali a quelli della sezione 6.1. Gli IRI personalizzati dell&#39;estensione `example.com` illustrano uno schema dell&#39;applicazione e li sostituiscono con il vocabolario approvato. Gli IRI attività di contesto descrivono l’esperienza e non creano né iscrivono un corso ALM.

**JSON espanso pronto per l&#39;operazione Incolla:**

```json
{
  "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16",
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed",
    "display": {
      "en-US": "completed"
    }
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent",
    "name": "Jordan Learner"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity",
    "definition": {
      "name": {
        "en-US": "Safe equipment operation"
      },
      "description": {
        "en-US": "Complete the external equipment safety module."
      },
      "type": "http://adlnet.gov/expapi/activities/lesson",
      "moreInfo": "https://example.com/module-guides/safe-operation",
      "extensions": {
        "https://example.com/xapi/extensions/module-category": "safety",
        "https://example.com/xapi/extensions/content-version": "2.0"
      }
    }
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true,
    "duration": "PT12M30S",
    "extensions": {
      "https://example.com/xapi/extensions/attempt-number": 1,
      "https://example.com/xapi/extensions/competency-breakdown": {
        "procedure": 0.8,
        "judgement": 0.7
      },
      "https://example.com/xapi/extensions/feedback": "All required safety steps completed."
    }
  },
  "context": {
    "registration": "6a170993-6b78-4c77-9399-1f1a62a478ca",
    "platform": "External learning platform",
    "language": "en-US",
    "revision": "2.0",
    "contextActivities": {
      "parent": [
        {
          "id": "https://example.com/xapi/courses/equipment-safety",
          "objectType": "Activity"
        }
      ],
      "grouping": [
        {
          "id": "https://example.com/xapi/programs/onboarding",
          "objectType": "Activity"
        }
      ],
      "category": [
        {
          "id": "https://example.com/xapi/profiles/safety-training",
          "objectType": "Activity"
        }
      ],
      "other": [
        {
          "id": "https://example.com/xapi/campaigns/new-starter-training",
          "objectType": "Activity"
        }
      ]
    },
    "extensions": {
      "https://example.com/xapi/extensions/delivery-mode": "external-platform",
      "https://example.com/xapi/extensions/tags": [
        "onboarding",
        "safety"
      ]
    }
  },
  "timestamp": "2026-01-15T10:30:00.000Z",
  "version": "1.0.3"
}
```

**Conferma:** conserva l&#39;UUID e legge l&#39;istruzione esatta da tale ID. Verificate separatamente i metadati aggiunti e il risultato del modulo desiderato. Le estensioni personalizzate non aggiungono automaticamente colonne dell&#39;interfaccia utente ALM né creano nuove regole di scarpata.

### Proprietà facoltative di primo livello

| Proprietà | Tipo | Scopo e utilizzo di ALM |
| --- | --- | --- |
| `id` | Stringa UUID | Identità dell&#39;istruzione assegnata dal client per il rilevamento e i tentativi. POST può allocarlo quando viene omesso. PUT utilizza un UUID di query obbligatorio. |
| `timestamp` | Stringa data-ora ISO | Quando si è verificata l’esperienza. Utilizzare un valore UTC con millisecondi, ad esempio `2026-01-15T10:30:00.000Z`. Se omesso, viene fornita l&#39;ora corrente. Utilizzare l&#39;ora dell&#39;evento, non una data di iscrizione prodotta. |
| `stored` | Stringa data-ora ISO nelle risposte | Quando LRS ha memorizzato il record. Per una scrittura pubblica, ALM fornisce questo valore; non cercare di retrodatarlo. |
| `version` | stringa | Versione istruzione xAPI; utilizza `1.0.3`. Se omesso, ALM fornisce la versione xAPI. |
| `authority` | Agente o gruppo | Attribuzione inoltro. In genere, omettilo e consenti ad ALM di compilare le informazioni sull&#39;autore dell&#39;invio/applicazione autenticato. Non è un modo per impersonare un Allievo né concedere l’autorizzazione. |
| `attachments` | matrice di metadati allegati | Elementi di prova collegati a una dichiarazione. Consultare la tabella dei campi degli allegati; un riferimento file non è un badge o certificato emesso da ALM. |
| `result` | oggetto | Facoltativo per i record di apprendimento generale. Includere il risultato appropriato per un flusso di lavoro dei risultati del modulo ALM. Le proprietà di completamento, esito positivo e punteggio omesse non diventano false o zero solo perché esiste il DTO dell&#39;istruzione. |
| `context` | oggetto | Informazioni facoltative che collegano l&#39;evento all&#39;esperienza più ampia. |
| Proprietà arbitrarie di primo livello | percorso dell&#39;estensione non supportato | Non aggiungere una proprietà di primo livello personalizzata `attributes`, `extensions`, `voided` o non correlata. Inserire i dati personalizzati nei percorsi di estensione definiti. |

### Proprietà agente, verbo e attività

| Proprietà | Tipo | Finalità e limiti |
| --- | --- | --- |
| `actor.name` | stringa | Nome leggibile (facoltativo). Non identifica né rinomina un utente ALM. |
| `actor.mbox` | stringa | Identità della cassetta postale registrata per l&#39;istruzione Alm per gli Allievi. Utilizza un&#39;identità supportata, non identificatori concorrenti. |
| `actor.objectType` | stringa | Utilizza `Agent` negli esempi di completamento. Un gruppo non sostituisce un completamento Allievo mappato. |
| `verb.id` | Stringa IRI | Identità del vocabolario stabile dell&#39;azione. |
| `verb.display` | mappa della lingua | Testo di azione localizzato facoltativo, ad esempio `{"en-US":"completed"}`. |
| `object.id` | Stringa IRI | Identità stabile dell&#39;attività. Copia l&#39;IRI del modulo ALM salvato durante l&#39;aggiornamento di tale modulo. |
| `object.objectType` | stringa | `Activity` come esempio di completamento. Se viene omesso per un oggetto a forma di attività, viene utilizzato il modulo attività. |
| `object.definition` | oggetto | Dati descrittivi/di interazione facoltativi relativi a tale attività logica. |
| `object.definition.name` | mappa della lingua | Titolo attività localizzata. Non rinomina il corso ALM. |
| `object.definition.description` | mappa della lingua | Descrizione attività localizzata. |
| `object.definition.type` | Stringa IRI | Tipo di attività del vocabolario, ad esempio lezione, valutazione o cmi.interface; non un parametro del tipo di corso ALM. |
| `object.definition.moreInfo` | Stringa URL | Posizione delle informazioni leggibile dall&#39;uomo, separata dall&#39;identificatore Attività. |
| `object.definition.extensions` | Oggetto JSON con chiave IRI | Metadati definizione attività personalizzata. |
| `object.definition.interactionType` | stringa | Categoria di interazione per i record di domanda/interazione. Utilizza i valori di interazione supportati corrispondenti descritti di seguito. |
| `object.definition.correctResponsesPattern` | matrice di stringhe | Modelli di risposta per un&#39;interazione. Includere un tipo di interazione quando si forniscono modelli di risposta corretti. |
| `object.definition.choices` | matrice di componenti | Opzioni di scelta per un&#39;interazione di scelta o di sequenziamento. |
| `object.definition.scale` | matrice di componenti | Opzioni di ridimensionamento per un&#39;interazione di collegamento. |
| `object.definition.source` | matrice di componenti | Componenti di origine per le interazioni di corrispondenza. |
| `object.definition.target` | matrice di componenti | Componenti di destinazione per le interazioni di corrispondenza. |
| `object.definition.steps` | matrice di componenti | Passaggi per le interazioni delle prestazioni. |
| Componente `id` | stringa | Identificatore di scelta/scala/passaggio locale definito dal provider di attività. Non è un UUID di istruzione o un ID utente ALM. |
| Componente `description` | mappa della lingua | Descrizione localizzata del componente di interazione. |
| Chiave mappa lingua, ad esempio `en-US` | tag lingua | Identificatore di lingua. Ogni valore è una stringa; una mappa della lingua non è un valore di testo. |

Per le istruzioni degli Allievi ALM e le operazioni relative al profilo agente, utilizzare l&#39;identità `mbox` registrata. Per l&#39;attore è supportato solo `mbox`: un&#39;identità `account`, `openid` o `mbox_sha1sum` copiata da un esempio xAPI generale viene rifiutata con HTTP 400 e un corpo vuoto. La cassetta postale deve appartenere a un utente attivo nello stesso account e un token Allievo deve utilizzare la cassetta postale dell’Allievo. Un&#39;autorità popolata dal server o un modello di persona può avere una forma di identità diversa.

I valori di interazione utilizzati per le definizioni di interazione xAPI includono `true-false`, `choice`, `fill-in`, `long-fill-in`, `matching`, `performance`, `sequencing`, `likert`, `numeric` e `other`. La codifica della risposta e gli array di componenti devono essere coerenti con l&#39;interazione selezionata. Un record a livello di domanda, da solo, non completa il modulo ALM il cui IRI identifica l’intero corso di formazione.

### Proprietà dei risultati ed effetti di apprendimento

| Proprietà | Tipo | Scopo e comportamento |
| --- | --- | --- |
| `result.completion` | booleano | Stato di completamento per l&#39;attività/modulo mappato. Non dedurlo da un punteggio. |
| `result.success` | booleano | Stato di operazione completata/superata, separato dal completamento. |
| `result.score.scaled` | numero | Punteggio normalizzato; deve essere compreso tra -1 e 1. Specificare una frazione non negativa per un risultato percentuale ordinario. |
| `result.score.raw` | numero | Punteggio raggiunto nella scala del provider. |
| `result.score.min` | numero | Limite inferiore della scala raw, non una soglia di superamento. |
| `result.score.max` | numero | Limite superiore della scala raw. Mantenere il valore massimo a un valore pari o superiore a min e il valore raw all’interno dei limiti forniti. |
| `result.response` | stringa | Risposta dell’Allievo o risposta specifica all’attività. Questo arricchisce il record; non è un endpoint di configurazione automatica delle domande sui quiz ALM. |
| `result.duration` | Stringa di durata ISO | Tempo trascorso, ad esempio `PT12M30S` per 12 minuti e 30 secondi. Per un risultato del modulo mappato, la durata può essere aggiunta al tempo di apprendimento accumulato. |
| `result.extensions` | Oggetto JSON con chiave IRI | Dati di risultato personalizzati. Un&#39;estensione di scarpata riconosciuta ALM può avere un effetto diverso dall&#39;estensione descrittiva. |

Utilizza ore/minuti/secondi trascorsi per il tempo di apprendimento del modulo anziché mesi o anni di calendario. Non utilizzate un punteggio per codificare l’avanzamento, non inviate una durata come numero non qualificato e non riproducete un evento con un nuovo UUID solo per verificarne il completamento.

ALM risolve l’Allievo, il corso, il modulo e l’istanza del corso prima di applicare il risultato del modulo. Un risultato corrispondente può contrassegnare l’apprendimento iniziato, aggiornare i valori di completamento/successo/punteggio forniti, aggiungere la durata e attivare i controlli di completamento. Ci possono essere ancora altri requisiti del corso. Non promettere che un risultato memorizzato equivale a un corso completato.

**Elementi che determinano l&#39;avanzamento del modulo.** L&#39;istruzione `verb` non è utilizzata per aggiornare l&#39;avanzamento del modulo. Qualsiasi istruzione il cui `object.id` corrisponde all’IRI attività di un modulo e che include un `result` può aggiornare tale modulo per l’Allievo e l’istanza del corso risolti:

- `result.completion: true` contrassegna il modulo come completato e registra l&#39;istruzione `timestamp` come data di completamento. Un&#39;istruzione successiva con `result.completion: false` sostituisce lo stato di completamento archiviato, pertanto non inviare `completion: false` per un modulo che l&#39;Allievo ha già completato, a meno che non si intenda apportare tale modifica.
- `result.success` e i valori `result.score` sostituiscono i valori archiviati dalle istruzioni precedenti. `result.duration` aggiunto al tempo accumulato.
- La prima istruzione con `result` per un modulo non avviato registra l&#39;istruzione `timestamp` come data di inizio.

**Modalità di scelta dell&#39;istanza del corso.** Quando lo invii, ALM utilizza l&#39;estensione `courseInstanceId` in `object.definition.extensions` (un IRI che termina in `/object/extensions/courseInstanceId`; chiedi al supporto ALM l&#39;IRI esatto per il tuo ambiente). In caso contrario, ALM utilizza l’unica iscrizione dell’Allievo al corso. Se l’Allievo non ha alcuna iscrizione o ne ha più di una, ALM non può scegliere un’istanza. La richiesta riesce comunque con una risposta normale e l&#39;istruzione viene archiviata, ma il risultato del modulo è **non** aggiornato. Quando un Allievo ha più di un’iscrizione a un corso, inclusa un’iscrizione aggiuntiva creata tramite più iscrizioni, invia sempre l’estensione `courseInstanceId`. Consulta [6.11 Allievi con più di un’iscrizione a un corso](#learners-with-more-than-one-enrollment-in-a-course).

### Proprietà contesto

| Proprietà | Tipo | Finalità e limiti |
| --- | --- | --- |
| `context.registration` | Stringa UUID | Correlano le dichiarazioni correlate per un&#39;esperienza o un tentativo. Non è un ID di iscrizione ALM o un cambio di istanza automatico. |
| `context.instructor` | Agente o gruppo | Il contesto dell’istruttore. La convalida dell’attore si applica anche a questa identità: un amministratore può utilizzare un agente con lo stesso account idoneo; un Allievo non deve utilizzare questo campo per inviare un’identità di agente altrimenti non autorizzata. |
| `context.team` | Gruppo | Il contesto del team; i membri restano soggetti a controlli di identità e autorizzazioni supportati. Non introdurre le identità di gruppo nell’esempio di completamento previsto dell’Allievo senza testare il flusso di lavoro previsto. |
| `context.contextActivities` | oggetto | Associazioni di attività che utilizzano i quattro array seguenti. |
| `context.contextActivities.parent` | matrice di attività | Un&#39;attività che contiene direttamente, ad esempio il corso esterno che contiene questa lezione. |
| `context.contextActivities.grouping` | matrice di attività | Associazioni più ampie, ad esempio un programma o un gruppo di apprendimento organizzativo. |
| `context.contextActivities.category` | matrice di attività | Un vocabolario di categoria/profilo che descrive la convenzione di dichiarazione e non un documento del profilo utente ALM. |
| `context.contextActivities.other` | matrice di attività | Associazioni di attività aggiuntive non rappresentate dalle categorie precedenti. |
| Attività contesto `id` e `objectType` | Stringa e stringa IRI | Gli stessi campi Identità attività utilizzati in `object`; in questi esempi vengono utilizzati `objectType: Activity`. |
| `context.revision` | stringa | Revisione del contenuto con esperienza. Non modifica la versione di un modulo ALM. |
| `context.platform` | stringa | La piattaforma su cui si è verificata l&#39;esperienza. |
| `context.language` | stringa tag lingua | Lingua dell&#39;esperienza, ad esempio `en-US`. Non modifica le preferenze dell’interfaccia utente dell’Allievo. |
| `context.statement` | Oggetto StatementRef | Riferimento a un&#39;altra istruzione correlata. Utilizzare l&#39;UUID e `objectType: StatementRef` effettivi. |
| `context.extensions` | Oggetto JSON con chiave IRI | Circostanze personalizzate di questa esperienza. |

Se `revision` o `platform` è incluso, l&#39;oggetto istruzione deve essere un&#39;attività. Non aggiungerli a un oggetto Agent, Group, StatementRef o SubStatement che prevede lo stesso comportamento.

### Estensioni: scegli la posizione giusta e i tasti stabili

| Posizione | Utilizzalo per | Esempi nel payload espanso |
| --- | --- | --- |
| `object.definition.extensions` | Proprietà del contenuto/attività logico. | `.../module-category` = `safety`; `.../content-version` = `2.0`. |
| `context.extensions` | Circostanze di questa esperienza specifica. | `.../delivery-mode` = `external-platform`; `.../tags` = matrice di stringhe di onboarding/sicurezza. |
| `result.extensions` | Risultati misurati o feedback. | `.../attempt-number` = 1; `.../competency-breakdown` = l&#39;oggetto numerico; `.../feedback` = la stringa di feedback. |

Ogni chiave di estensione deve essere un IRI completo. Preferisci un vocabolario esistente o uno spazio dei nomi di proprietà o autorizzato dall&#39;organizzazione. Mantiene lo stesso significato e la stessa forma del valore JSON per ogni chiave nelle istruzioni. I valori possono essere stringhe, numeri, booleane, matrici o oggetti; ALM non richiede che ogni valore di estensione sia una stringa.

Le chiavi `procedure` e `judgement` all&#39;interno del valore di suddivisione delle competenze sono nomi di metriche definiti dall&#39;applicazione, ciascuno con un valore numerico. Non sono ID di abilità ALM e non assegnano un’abilità ALM. Il valore `tags` è una matrice di stringhe, non una stringa separata da virgole. Nessuna di queste chiavi personalizzate di esempio fornisce un token, modifica un ruolo, crea un’iscrizione o ignora i criteri del corso.

ALM è in grado di riconoscere le estensioni dei risultati designate per l&#39;avanzamento del modulo e i commenti. Gli IRI esatti devono essere gli identificatori ALM configurati e approvati per l&#39;ambiente. Non indovinare tali IRI da un nome host o trattare una chiave personalizzata arbitraria che termina con `progress` o `comment` come istruzione di classificazione ALM. Le chiavi `example.com` sopra riportate sono dati personalizzati descrittivi.

Confermare un&#39;estensione aggiunta leggendo l&#39;istruzione memorizzata esatta e verificandone il posizionamento, la chiave IRI, il tipo di valore e il valore. Non presumere che una chiave personalizzata sia un filtro per GET di istruzioni supportato o una colonna di report dedicata.

### Oggetti e attribuzione di istruzioni polimorfiche

| `object.objectType` | Campi chiave | Significato e attenzione ALM |
| --- | --- | --- |
| `Activity` | `id`, facoltativo `definition` | Modulo di completamento del modulo mappato. |
| `Agent` | `mbox`, facoltativo `name` | Un&#39;esperienza su una persona. I controlli di identità dell&#39;agente supportati sono ancora validi; non è il modulo Attività utilizzato per il completamento del modulo. |
| `Group` | Identità e membri del gruppo | Un modello xAPI generale. Non sostituirlo per il completamento di un singolo Allievo ALM o presupporre il supporto illimitato del flusso di lavoro di gruppo. |
| `StatementRef` | UUID `id` | Riferimento a un&#39;istruzione memorizzata, inclusa la destinazione di un&#39;istruzione voiding. |
| `SubStatement` | `actor`, `verb`, `object`, risultato/contesto/timestamp facoltativo | Istruzione incorporata. Non può contenere un&#39;altra istruzione SubStatement come oggetto e non dispone di un UUID LRS autonomo. |

Una risposta `authority` può essere un agente o un gruppo che rappresenta l&#39;applicazione e il mittente autenticato. Per un gruppo, `member` è una matrice. Un membro può includere un&#39;applicazione `account` con `homePage` e `name`. Si tratta di valori di attribuzione, non di credenziali o di ID account ALM appena emessi. Leggere il tipo di oggetto prima di presupporre che ogni autorità sia un agente di sola posta elettronica.

### Proprietà degli allegati

| Proprietà | Tipo | Finalità e requisiti |
| --- | --- | --- |
| `attachments` | matrice | Uno o più oggetti metadati, non i byte del file binario. |
| `attachments[].usageType` | Stringa IRI | Perché l&#39;allegato accompagna l&#39;istruzione. Obbligatorio. |
| `attachments[].display` | mappa della lingua | Nome allegato leggibile dall&#39;uomo. Obbligatorio. |
| `attachments[].description` | mappa della lingua | Descrizione più completa facoltativa. |
| `attachments[].contentType` | Stringa MIME | Tipo di file multimediale reale. Obbligatorio. |
| `attachments[].length` | numero intero | Lunghezza di byte effettiva diversa da zero. Richiesto per questi esempi/flussi di lavoro. |
| `attachments[].sha2` | stringa hash | Hash dei byte effettivi degli allegati. Obbligatorio; non inventare mai un hash fittizio per un caricamento reale. |
| `attachments[].fileUrl` | Stringa URL | Percorso approvato per il recupero del file quando non viene fornito come contenuto in più parti. |
| Multipart `X-Experience-API-Hash` | valore intestazione | Fa corrispondere una parte di allegato fornita all&#39;hash dei metadati. |

Gli esempi di completamento omettono intenzionalmente gli allegati in modo che non dipendano da un file non disponibile, da un hash falso o da un URL di prova di esempio. Se si aggiunge un allegato, fornire i metadati richiesti e il contenuto del file nella richiesta multipunto supportata o il riferimento al file appropriato. La gestione degli allegati di più parti ALM non è un&#39;interfaccia batch binaria generale di più istruzioni. Utilizzare una singola istruzione per un caricamento di più parti e verificare i byte caricati e l&#39;hash durante il recupero.

Conserva i metadati degli allegati originali, l’hash, la lunghezza in byte e l’URL del file nel giornale di registrazione dell’integrazione. Le risposte delle istruzioni ALM possono omettere la matrice di metadati `attachments`, anche dalla parte JSON di una risposta multipunto `attachments=true`. Il contenuto caricato può comunque essere restituito in parti multiple separate con intestazioni di contenuto e un hash corrispondente. Un riferimento `fileUrl` da solo non significa che ALM scarichi o rifletta tale file; non è prevista una parte aggiuntiva del contenuto del file solo perché il riferimento è stato accettato.

Per ulteriori informazioni sulla progettazione dei campi, vedere [Istruzioni 101](https://xapi.com/statements-101/), [Risultato](https://xapi.com/blog/deep-dive-result/), [Contesto](https://xapi.com/blog/deep-dive-context/), [Estensioni](https://xapi.com/blog/deep-dive-extensions/) e [Allegati](https://xapi.com/blog/deep-dive-attachments/).

### Allievi con più di un’iscrizione a un corso

Un Allievo può effettuare più di un’iscrizione allo stesso corso: un’iscrizione primaria e, quando il corso consente più iscrizioni, iscrizioni aggiuntive in altre istanze. La sezione Iscrizione multipla della guida per sviluppatori di oggetti di apprendimento descrive come vengono create tali iscrizioni. ALM applica un risultato del modulo a un’istanza del corso, quindi un’istruzione per tale Allievo deve identificare l’istanza desiderata.

**Modalità di selezione dell&#39;istanza da parte di ALM.** Per un&#39;istruzione di un provider di attività esterno, ALM risolve l&#39;istanza nel seguente ordine:

1. **Estensione `courseInstanceId`.** Se `object.definition.extensions` contiene l&#39;estensione `courseInstanceId`, ALM utilizza il relativo valore come istanza. Il valore è l&#39;ID di istanza numerico, ad esempio `81401`, non l&#39;ID pubblico `course:70001_81401`.
2. **Iscrizioni dell’Allievo al corso.** Senza l’estensione, ALM esamina tutte le iscrizioni dell’Allievo al corso: l’iscrizione primaria e ogni iscrizione aggiuntiva, in qualsiasi stato, incluse le iscrizioni completate. L’istanza viene utilizzata solo in presenza di una sola iscrizione.
3. **IRI modulo specifico dell&#39;istanza.** Se l’IRI dell’attività del modulo appartiene a un’istanza specifica del corso anziché al modulo nel suo insieme, ALM può accettare l’istanza dall’IRI quando i primi due passaggi non forniscono alcuna istanza. Chiedi all’Autore o all’Amministratore se l’IRI del modulo è specifico dell’istanza; non fare affidamento su questo passaggio.
4. **Nessuna istanza.** Se nessuno dei passaggi fornisce un&#39;istanza, ALM non aggiorna il risultato del modulo. La richiesta restituisce ancora una risposta corretta e l&#39;istruzione viene archiviata.

`context.registration` non partecipa a questa scelta.

| Iscrizioni dell’Allievo al corso | Estensione `courseInstanceId` | Risultato del modulo |
| --- | --- | --- |
| Una sola iscrizione | Non inviato | Applicato all&#39;istanza dell&#39;iscrizione |
| Un&#39;iscrizione primaria e una o più iscrizioni aggiuntive | Non inviato | Non applicato, a meno che il modulo IRI non sia specifico dell’istanza |
| Qualsiasi numero | Inviato | Applicato all’istanza nell’estensione. Inviare un’istanza alla quale l’Allievo è iscritto |
| Nessuno | Non inviato | Non applicato. L’Allievo deve essere iscritto |

**Elementi da inviare.**

- Invia l’estensione `courseInstanceId` a ogni istruzione di completamento o avanzamento di un corso che consente l’iscrizione multipla, anche quando l’Allievo ha una sola iscrizione oggi. L’aggiunta di un’iscrizione aggiuntiva modifica in seguito il modo in cui vengono risolte le istruzioni senza l’estensione: interrompe l’aggiornamento del modulo.
- Utilizza l’ID numerico dell’istanza alla quale l’Allievo è iscritto. Leggilo da `data.relationships.loInstance.data.id` dell&#39;iscrizione prevista (ad esempio `course:70001_81401`) e mantieni il numero dopo il carattere di sottolineatura. L’elenco degli Allievi restituisce iscrizioni aggiuntive solo con `includeMultiInstanceEnrollments=true`. Puoi anche leggere gli ID istanza dai dettagli del corso con `include=instances`, come mostrato in [Scopri l&#39;IRI del modulo fino alla versione 2](#discover-the-module-iri-through-v2).
- Chiedi al supporto di ALM l&#39;esatta estensione IRI per il tuo ambiente. Termina in `/object/extensions/courseInstanceId`.

**Esempio.** L&#39;estensione si trova nella definizione di attività di `object`. Sostituisci la base dell&#39;estensione con l&#39;IRI esatto del supporto ALM e sostituisci la cassetta postale, l&#39;IRI dell&#39;attività e l&#39;ID dell&#39;istanza con i valori del tuo account.

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity",
    "definition": {
      "extensions": {
        "https://REPLACE-WITH-BASE-FROM-ALM-SUPPORT/object/extensions/courseInstanceId": 81401
      }
    }
  },
  "result": {
    "success": true,
    "completion": true
  }
}
```

**Confermare il risultato.**

1. Lettura dell&#39;UUID dell&#39;istruzione restituita con `GET /statements?statementId={returned-uuid}`.
2. Leggere l&#39;iscrizione per l&#39;istanza desiderata in base al proprio ID di iscrizione, con `include=loResourceGrades.loResource`, e confermare il risultato del modulo. Verifica che le altre iscrizioni dell’Allievo al corso non siano state modificate.
3. Se il modulo non è stato modificato e la risposta è stata positiva, osserva prima il numero di iscrizioni e il valore dell’estensione. Un risultato del modulo ignorato non viene segnalato come errore.

## Estratto conto

Utilizza le istruzioni per registrare, recuperare e invalidare le esperienze di apprendimento. Un evento completed-module appartiene a questo set. Record di archivio di POST e PUT; né è una modifica in stile PATCH di un&#39;istruzione esistente.

### Endpoint 1: POST /statements

**Scopo:** memorizzare un&#39;istruzione di apprendimento o una piccola matrice di istruzioni. Il corpo del completamento a un oggetto è utile quando una piattaforma esterna completa un modulo xAPI ALM.

| Elemento | Regola |
| --- | --- |
| Allievo | `learner:xapi`; ogni agente Allievo pertinente deve superare la convalida dell’identità del chiamante. |
| Amministrazione | `admin:xapi`; agenti account registrati idonei. |
| Corpo della richiesta | Istruzione o matrice JSON non elaborata. Obbligatoria. |
| Paginazione | Nessuna per la scrittura; la risposta è in genere una matrice di UUID di istruzione. |
| Ordinamento | Non applicabile alla scrittura. |
| Includi | Non supportato per entrambi i ruoli; solo risposta xAPI raw/documento. |
| Gestione delle tariffe | Nessuna frequenza numerica fissa stabilita in questa posizione. Utilizzare volumi delimitati e seguire le [indicazioni sulla limitazione](#server-errors-and-throttling). |

| Parametro/intestazione | Necessario | Scopo |
| --- | --- | --- |
| `X-Experience-API-Version` | Sì | Invia `1.0.3`. |
| `Content-Type` | Sì per questo esempio | Invia `application/json`. |
| `Authorization` | Sì | Concessione xAPI corrispondente. |
| Corpo JSON | Sì | L&#39;istruzione stessa o una matrice; nessuna busta `data` o `attributes`. |
| Istruzione `id` | No per POST | UUID aggiornato per un nuovo evento; conserva lo stesso UUID per i tentativi di verifica. |

**Prerequisiti e sostituzioni:** seguire la [configurazione del modulo](#set-up-an-xapi-module-and-test-course). Sostituisci la cassetta postale con l’Allievo registrato autorizzato e l’IRI attività con l’IRI del modulo xAPI salvato. Le chiamate al contesto dell’Allievo non possono attribuire l’evento a un altro Allievo. Un IRI corrispondente non crea un&#39;iscrizione.

**Richiesta HTTP:**

```http
POST https://captivateprimelrs.adobe.com/api/xapi/statements
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Accept: application/json
```

**JSON pronto per l&#39;operazione Incolla:**

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity"
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true
  }
}
```

Tutte le chiavi sono spiegate nella [tabella dei campi di completamento](#every-key-in-the-completion-sample). Per il nome facoltativo, le definizioni localizzate, la durata, il contesto e i valori di estensione personalizzati, utilizzare il [payload espanso](#add-descriptive-information-context-and-custom-results) spiegato separatamente. Non pubblicare entrambi gli esempi come due record dello stesso evento.

**Risposta new-event tipica:** `200 OK`, con una matrice UUID:

```json
[
  "2b5581fa-413c-4f11-8ad8-fa604c408d16"
]
```

UUID è la nuova identità dell&#39;istruzione. Non è un ID utente, attività o iscrizione. Per una richiesta di matrice, mantenere gli ID restituiti e confermare i record desiderati anziché basarsi solo sulla lunghezza della matrice dopo un nuovo tentativo insolito.

**Corpo batch piccolo:** la matrice seguente mostra la forma JSON per un evento. Aggiungi solo eventi realmente distinti con i loro UUID.

```json
[
  {
    "verb": {
      "id": "http://adlnet.gov/expapi/verbs/completed"
    },
    "actor": {
      "mbox": "mailto:xyzuser@example.com",
      "objectType": "Agent"
    },
    "object": {
      "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
      "objectType": "Activity"
    },
    "result": {
      "score": {
        "max": 100,
        "min": 30,
        "raw": 70,
        "scaled": 0.77
      },
      "success": true,
      "completion": true
    },
    "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16"
  }
]
```

**Conferma il risultato:**
1. Conservare ogni UUID restituito.
2. Leggere ogni record desiderato utilizzando solo GET /statements con `statementId` e tutte le opzioni supportate per il formato di risposta.
3. Confermare l&#39;identità dell&#39;attore, l&#39;IRI dell&#39;attività e il risultato; consentire la visibilità dei record dopo l&#39;elaborazione.
4. Controlla separatamente il modulo mappato e l’istanza del corso pertinente.

**Errori e avvertenze:**
- `401` o altro errore di autorizzazione: errori di autenticazione e concessione: vedere [autorizzazioni](#authentication-and-permissions). Un solo token v2 valido non stabilisce l’accesso xAPI.
- `400`: formato JSON non valido/non supportato, identità non valida, ID in conflitto all&#39;interno di un batch, punteggi/orari non validi o allegati non validi. Segui [controlli JSON](#headers-query-values-and-json) e [controlli identità](#identity-course-and-activity-checks).
- `409`: un UUID esistente è in conflitto con il record inviato. Segui [i controlli ID istruzione](#statement-ids-duplicates-and-voiding).
- `500`: errore di elaborazione. Seguire le [istruzioni sull&#39;errore del server](#server-errors-and-throttling) e verificare gli ID originali prima di riprovare.
- Una matrice vuota può restituire `200` con `[]`. Un UUID confrontabile archiviato in precedenza può restituire `204` anziché una nuova matrice UUID. Nessuna delle due risposte dimostra che ogni nuovo evento in un batch di tentativi misti è stato archiviato.
- **UUID esistente in un batch.** Se un ID di istruzione nella matrice è già archiviato con contenuto simile, l&#39;intera richiesta restituisce `204` senza corpo e nessuna delle altre istruzioni nella matrice viene archiviata, incluse quelle nuove. Un ID archiviato con contenuto diverso restituisce `409`. Un ID ripetuto all&#39;interno della stessa matrice o un&#39;istruzione non valida restituisce `400` per l&#39;intera richiesta e non viene archiviato nulla. Viene eseguito prima il controllo di un ID già archiviato, in modo che un batch che ne contiene uno possa restituire `204` prima della convalida delle altre istruzioni. Invia istruzioni non inviate in precedenza in una richiesta separata.
- **Lo spazio di archiviazione è asincrono.** Una dichiarazione viene memorizzata poco dopo l&#39;accettazione della richiesta, pertanto la verifica duplicata per un nuovo tentativo immediato potrebbe non essere eseguita. Se si riprova immediatamente con lo stesso ID di istruzione, è possibile applicare il punteggio e la durata del risultato una seconda volta e un GET dopo che un POST è riuscito non riesce temporaneamente a trovare l&#39;istruzione. Attendere prima di leggere nuovamente l&#39;istruzione e non inviarla nuovamente solo perché non è ancora visibile.
- Gli effetti di durata e classificazione rendono non sicuro un nuovo tentativo UUID per lo stesso evento di apprendimento. In questa guida non è presente una garanzia di transazione automatica o massima per il conteggio dei batch.

### Endpoint 2: PUT /statements

**Scopo:** memorizzare una singola istruzione sotto l&#39;UUID assegnato dall&#39;applicazione. Utilizzarlo per un nuovo evento con un&#39;identità nota, non per modificare un record archiviato.

| Elemento | Regola |
| --- | --- |
| Allievo | `learner:xapi`; l’attore Allievo deve corrispondere al chiamante. |
| Amministrazione | `admin:xapi`; l&#39;attore deve essere idoneo nell&#39;account. |
| Corpo della richiesta | Un&#39;istruzione JSON non elaborata; obbligatoria. |
| Paginazione | Nessuno. |
| Ordinamento | Nessuno. |
| Includi | Non supportato per entrambi i ruoli; solo risposta xAPI raw/documento. |
| Gestione delle tariffe | Nessuna frequenza numerica fissa stabilita in questa posizione. Utilizzare volumi delimitati e seguire le [indicazioni sulla limitazione](#server-errors-and-throttling). |

| Parametro/intestazione | Necessario | Scopo |
| --- | --- | --- |
| `statementId` | Sì | Query UUID per un record. Genera un nuovo UUID per un nuovo evento o utilizza l&#39;UUID dell&#39;evento originale per un nuovo tentativo controllato. |
| `X-Experience-API-Version` | Sì | `1.0.3`. |
| `Authorization` | Sì | Concessione xAPI corrispondente. |
| `Content-Type` | Sì per JSON | `application/json`. |
| Corpo JSON | Sì | Una dichiarazione. Se il corpo `id` è presente, deve essere uguale a `statementId`. |

**Prerequisiti e sostituzioni:** utilizza lo stesso Allievo registrato, lo stesso IRI del modulo salvato, le stesse condizioni di iscrizione e ruolo di POST. Sostituire l&#39;UUID della query con l&#39;UUID dell&#39;evento. Il seguente corpo omette deliberatamente `id`, quindi non vi è alcuna mancata corrispondenza di percorso/corpo.

**Richiesta HTTP:**

```http
PUT https://captivateprimelrs.adobe.com/api/xapi/statements?statementId=2b5581fa-413c-4f11-8ad8-fa604c408d16
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Authorization: Bearer <access-token>
```

**JSON pronto per l&#39;operazione Incolla:**

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity"
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true
  }
}
```

**Risposta:** `204 No Content` all&#39;esito positivo; non analizzarla come oggetto JSON. Un evento paragonabile ripetuto può inoltre produrre `204` senza modificare l&#39;istruzione memorizzata.

**Confermare:** GET /statements?statementId={the-same-uuid}, quindi controllare separatamente il record e il modulo mappato. Per un evento archiviato, mantenere l&#39;identità e il contenuto originali anziché tentare di sovrascriverlo.

**Errori e avvertenze:** UUID non valido/mancante, versione/intestazione non valida, corpo non valido, errore identità o mancata corrispondenza corpo/ID query possono restituire `400`. Un UUID in conflitto riutilizzato può restituire `409`. Gli errori di elaborazione possono restituire `500`. Segui [controlli query/JSON](#headers-query-values-and-json), [controlli identità](#identity-course-and-activity-checks) e [controlli ID istruzione/tentativi](#statement-ids-duplicates-and-voiding). Errori di autenticazione e concessione: vedere [autorizzazioni](#authentication-and-permissions). Un solo token v2 valido non stabilisce l’accesso xAPI.

### Endpoint 3: GET /statements

**Scopo:** recuperare un&#39;istruzione normale o annullata da UUID o una raccolta filtrata per un flusso di lavoro di record di apprendimento approvato.

| Elemento | Regola |
| --- | --- |
| Allievo | `learner:xapi`; il filtro della raccolta è vincolato all&#39;agente autenticato. Le singole letture convalidano anche l’identità dell’Allievo. `voidedStatementId` non è disponibile come lettura senza restrizioni da parte dell’Allievo. |
| Amministrazione | `admin:xapi`; record dell&#39;account, incluse le letture annullate idonee. |
| Corpo della richiesta | Solo query: nessun corpo. |
| Paginazione | `limit`, `offset` e ha restituito la continuazione `more`. Limite di default effettivo 5. |
| Ordinamento | L&#39;ora memorizzata è decrescente per impostazione predefinita; `ascending=true` richiede un ordine crescente. |
| Includi | Non supportato per entrambi i ruoli; solo risposta xAPI raw/documento. |
| Gestione delle tariffe | Nessuna frequenza numerica fissa stabilita in questa posizione. Utilizzare volumi delimitati e seguire le [indicazioni sulla limitazione](#server-errors-and-throttling). |

| Query/intestazione | Necessario | Predefinito/tipo | Scopo e restrizioni |
| --- | --- | --- | --- |
| `X-Experience-API-Version` | Sì | `1.0.3` | Intestazione versione obbligatoria. |
| `Authorization` | Sì | Token di connessione | Concessione xAPI corrispondente. |
| `statementId` | No | Stringa UUID | Recuperare un record non annullato. Non combinare con filtri di raccolta. |
| `voidedStatementId` | No | Stringa UUID | Recuperare un record originale annullato. Si escludono a vicenda con `statementId`; le letture dell’Allievo sono limitate. |
| `agent` | No | Agente JSON rafforzato | L’Amministratore seleziona un agente account registrato; l’identità dell’Allievo è vincolata al chiamante. |
| `verb` | No | Stringa IRI | Filtra per `verb.id` dal vocabolario o da un record precedente. |
| `activity` | No | Stringa IRI | Filtra per ID attività. Non è denominato `activityId` in questo endpoint. |
| `registration` | No | Stringa UUID | Filtra in base al `context.registration` registrato. |
| `related_agents` | No | `false`, booleano | Espandere Agente corrispondente alle posizioni Agente correlate, ad esempio autorità e contesto. Non concede autorizzazioni aggiuntive. |
| `related_activities` | No | `false`, booleano | Opzionale Opzione Activity Matching. Non dipendere da esso per scoprire corrispondenze di attività solo contestuali; utilizzare le istruzioni riportate di seguito. |
| `since` | No | Data-ora ISO | Conservato rigorosamente dopo questo tempo. |
| `until` | No | Data-ora ISO | Memorizzato in questo momento o prima. |
| `limit` | No | Validità 5, numero intero | Dimensioni pagina con limiti positivi; per i valori non positivi viene utilizzata l’impostazione predefinita. |
| `offset` | No | 0, numero intero | Numero di righe ignorate; preferisci la continuazione restituita. |
| `ascending` | No | `false`, booleano | Ordina per ora memorizzata. |
| `format` | No | `exact`, stringa | Valori consentiti: `exact`, `ids`, `canonical`. Mantieni `exact` per la verifica completa del record originale. |
| `attachments` | No | `false`, booleano | `true` richiede una risposta a più parti con la gestione del contenuto degli allegati. |
| `Accept-Language` | No | Preferenze lingua | Rilevante per il rendering canonico o localizzato; non è un’autorizzazione o un’impostazione dell’interfaccia utente dell’Allievo. |

**Impossibile utilizzare contemporaneamente `statementId` e `voidedStatementId` restrizioni per record singolo:**. Non combinare entrambi gli ID con `agent`, `verb`, `activity`, `registration`, i flag correlati, `since`, `until`, `offset`, `limit` o `ascending`. `format` e `attachments` sono scelte di risposta, ma utilizza `format=exact` e nessun allegato per la verifica dell&#39;identità più semplice.

**Individuazione attività contesto:** Una risposta corretta con `related_activities=true` non garantisce la restituzione di ogni attività padre, raggruppamento, categoria o altro elemento `contextActivities` corrispondente. Mantieni l’ID attività principale come filtro di attività affidabile per gli esempi in questa guida. Per un requisito di reporting solo contestuale, recuperare il set di registrazione/storage autorizzato appropriato ed esaminare gli array `context.contextActivities` restituiti. Non interpretare una query vuota di solo contesto come prova che non è stata registrata alcuna istruzione di questo tipo.

**Chiamata raccolta pulita:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/statements
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
Accept: application/json
```

**Risposta raccolta tipica:**

```json
{
  "statements": [
    {
      "verb": {
        "id": "http://adlnet.gov/expapi/verbs/completed"
      },
      "actor": {
        "mbox": "mailto:xyzuser@example.com",
        "objectType": "Agent"
      },
      "object": {
        "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
        "objectType": "Activity"
      },
      "result": {
        "score": {
          "max": 100,
          "min": 30,
          "raw": 70,
          "scaled": 0.77
        },
        "success": true,
        "completion": true
      },
      "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16",
      "timestamp": "2026-01-15T10:30:00.000Z",
      "stored": "2026-01-15T10:30:02.000Z",
      "authority": {
        "mbox": "mailto:xyzuser@example.com",
        "objectType": "Agent"
      },
      "version": "1.0.3"
    }
  ],
  "more": "https://captivateprimelrs.adobe.com/api/xapi/statements?offset=1&limit=1"
}
```

Questa è una pagina illustrativa di una riga con una continuazione. L&#39;URL `more` effettivo contiene i parametri della richiesta. Utilizzare l&#39;URL restituito anziché l&#39;URL di esempio. `more` può essere assente. Una query valida senza record corrispondenti può restituire `{"statements":[]}`.

**Aggiungere un filtro, quindi una finestra di tempo limitata:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/statements?activity=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&limit=5

GET https://captivateprimelrs.adobe.com/api/xapi/statements?activity=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&since=2026-01-15T00%3A00%3A00.000Z&until=2026-01-15T23%3A59%3A59.000Z&limit=5&ascending=true
```

Sostituire l&#39;IRI attività e la finestra temporale con il target di reporting reale. Un filtro Allievo della raccolta può corrispondere all’agente autenticato nella posizione dell’attore o di un altro agente diretto supportato; ciò non significa che ogni istruzione dell’account sia visibile. Una singola lettura dell’ID può applicare una convalida dell’identità dell’Allievo più rigorosa rispetto a un’associazione di raccolta.

**Chiamata a record singolo:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/statements?statementId=2b5581fa-413c-4f11-8ad8-fa604c408d16
```

**Risposta a record singolo:** l&#39;istruzione stessa, non un wrapper `statements` a elemento singolo:

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity"
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true
  },
  "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16",
  "timestamp": "2026-01-15T10:30:00.000Z",
  "stored": "2026-01-15T10:30:02.000Z",
  "authority": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "version": "1.0.3"
}
```

`id` è l&#39;UUID del record, `timestamp` è l&#39;ora dell&#39;evento, `stored` è l&#39;ora di archiviazione LRS, `authority` è l&#39;attribuzione dell&#39;invio e `version` è la versione xAPI. I campi Attore/Verbo/Oggetto/Risultato sono spiegati nella sezione 6. I valori delle autorizzazioni possono variare tra gli invii dell’Allievo e dell’Amministratore.

**Formati risposta:** `exact` è la rappresentazione di record predefinita. `ids` riduce gli oggetti di identificazione e può omettere i dettagli di visualizzazione/nome/definizione. `canonical` utilizza le definizioni archiviate e le preferenze della lingua disponibili. Non richiedere le stesse chiavi descrittive o gli stessi dettagli degli allegati da ogni formato e non trasformare questi formati in richieste v2 `include`.

Utilizza `exact` per la verifica dei record di routine. Se una lettura non esatta non riesce o si interrompe, riprova lo stesso UUID con `format=exact` anziché modificare o ripubblicare l’evento di apprendimento. Una lettura esatta riuscita non garantisce la riuscita di un&#39;altra rappresentazione dello stesso record. Se l&#39;errore è specifico di una rappresentazione, mantieni i dettagli dello stato/della richiesta redatta e contatta il supporto ALM.

**Errori e avvertenze:**
- Versione non valida, parametro sconosciuto, formato non valido dell&#39;agente/UUID/time o filtri single-ID non compatibili possono restituire `400`. Segui [i controlli delle richieste](#headers-query-values-and-json).
- Un UUID di istruzione normale non esistente può restituire `404`. La lettura di un originale annullato tramite `statementId` può restituire anche `404`; una richiesta di record annullato non corretta restituisce `400` e un token Allievo che legge con `voidedStatementId` restituisce sempre `400`. Segui [i controlli ID/annullamento](#statement-ids-duplicates-and-voiding).
- La mancata corrispondenza chiamante/agente può restituire `400`, anche se il token stesso è valido. Segui [i controlli di identità](#identity-course-and-activity-checks).
- Gli errori di elaborazione possono restituire `500`. Errori di autenticazione e concessione: vedere [autorizzazioni](#authentication-and-permissions). Un solo token v2 valido non stabilisce l’accesso xAPI.
- Non aggiungere `include`, `ids`, `sort` o `page[...]` parametri. Segui `more` solo all&#39;interno del contesto di richiesta LRS/account attendibile e non considerarlo come un checkpoint di sincronizzazione durevole.

## Agenti

### Endpoint 4: GET /agent

**Scopo:** ottenere informazioni combinate sulla persona per un agente account registrato. In questo modo non viene creato un utente ALM, non viene emesso un UUID utente né vengono enumerati tutti gli allievi.

| Elemento | Regola |
| --- | --- |
| Allievo | `learner:xapi`; ricerca agente account registrato. Informazioni personali Protect nell’applicazione circostante. |
| Amministrazione | `admin:xapi`; ricerca agente account registrato. |
| Corpo della richiesta | Solo query: nessun corpo. |
| Paginazione | Nessuno; le informazioni sulla persona sono un oggetto contenente matrici di identità. |
| Ordinamento | Nessuno. |
| Includi | Non supportato per entrambi i ruoli; solo risposta xAPI raw/documento. |
| Gestione delle tariffe | Nessuna frequenza numerica fissa stabilita in questa posizione. Utilizzare volumi delimitati e seguire le [indicazioni sulla limitazione](#server-errors-and-throttling). |

| Parametro/intestazione | Necessario | Scopo |
| --- | --- | --- |
| `agent` | Sì | Agente JSON rafforzato. Utilizza `mbox` registrato con `mailto:`; ottieni l&#39;e-mail tramite un utente autorizzato che legge. |
| `X-Experience-API-Version` | Sì | `1.0.3`. |
| `Authorization` | Sì | Concessione xAPI corrispondente. |

**Valore query logica:**

```json
{
  "mbox": "mailto:xyzuser@example.com",
  "objectType": "Agent"
}
```

**Richiesta HTTP codificata:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/agents?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
```

**Risposta illustrativa:** `200 OK`:

```json
{
  "objectType": "Person",
  "name": [
    "Jordan Learner"
  ],
  "mbox": [
    "mailto:xyzuser@example.com"
  ]
}
```

`objectType` è **persona**, non agente. `name` e `mbox` sono matrici di valori combinati. Il nome può essere ricavato dal profilo dell’account registrato anziché dal testo facoltativo nella query. Un modello Persona può inoltre rappresentare matrici di identità standard come `account`, `openid` o `mbox_sha1sum`. Non si supponga che tali matrici possano sostituire la cassetta postale ALM registrata in una scrittura di completamento.

**Conferma:** controllare la cassetta postale e il nome registrati restituiti utilizzando la gestione dei dati approvati. Mantieni l&#39;individuazione dell&#39;ID utente ALM nel flusso di lavoro dell&#39;utente v2 separato.

**Errori e avvertenze:** dati versione/query/agente non validi o una cassetta postale Allievo registrata sconosciuta può restituire `400`. Una risposta non riuscita può essere `{}`. Nessun `404` presunto per un agente non registrato. Seguire [controlli query](#headers-query-values-and-json) e [controlli utente registrato](#identity-course-and-activity-checks). Errori di autenticazione e concessione: vedere [autorizzazioni](#authentication-and-permissions). Un solo token v2 valido non stabilisce l’accesso xAPI.

## Activity

### Endpoint 5: GET /activities

**Scopo:** ha letto la definizione archiviata di un&#39;attività account tramite il relativo IRI. Utilizzalo per ispezionare un’Attività già rappresentata in LRS; non è l’API di creazione del corso/modulo ALM.

| Elemento | Regola |
| --- | --- |
| Allievo | `learner:xapi`; ricerca attività account. |
| Amministrazione | `admin:xapi`; ricerca attività account. |
| Corpo della richiesta | Solo query: nessun corpo. |
| Paginazione | Nessuna; una sola attività. |
| Ordinamento | Nessuno. |
| Includi | Non supportato per entrambi i ruoli; solo risposta xAPI raw/documento. |
| Gestione delle tariffe | Nessuna frequenza numerica fissa stabilita in questa posizione. Utilizzare volumi delimitati e seguire le [indicazioni sulla limitazione](#server-errors-and-throttling). |

| Parametro/intestazione | Necessario | Scopo |
| --- | --- | --- |
| `activityId` | Sì | IRI attività esatto dalla configurazione del modulo salvato o da un&#39;istruzione Attività recuperata in precedenza. |
| `X-Experience-API-Version` | Sì | `1.0.3`. |
| `Authorization` | Sì | Concessione xAPI corrispondente. |

**Richiesta HTTP:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
```

**Risposta illustrativa:** `200 OK`:

```json
{
  "objectType": "Activity",
  "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
  "definition": {
    "name": {
      "en-US": "Safe equipment operation"
    },
    "description": {
      "en-US": "External equipment safety module."
    },
    "type": "http://adlnet.gov/expapi/activities/lesson"
  }
}
```

`id` è l&#39;IRI attività. `definition` contiene dati descrittivi archiviati; i relativi `name` e `description` sono mappe di lingua e `type` è un IRI del vocabolario di tipo Attività. Non tutte le attività dispongono di tutte le chiavi di definizione facoltative. Questa risposta non restituisce l&#39;iscrizione v2 o le relazioni tra i moduli.

**Conferma:** confrontare l&#39;IRI esatto restituito con la configurazione del modulo Autore e l&#39;attività nell&#39;istruzione memorizzata. Un modulo pubblicato può esistere prima che la relativa definizione di attività sia disponibile tramite la lettura dei dettagli LRS.

**Errori e avvertenze:** versione/query/IRI non valida può restituire `400`; un&#39;attività non archiviata per l&#39;account restituisce `404`. Un ID corso come `course:70001` non sostituisce l’IRI del modulo previsto. Segui [Controlli identità attività](#identity-course-and-activity-checks). Errori di autenticazione e concessione: vedere [autorizzazioni](#authentication-and-permissions). Un solo token v2 valido non stabilisce l’accesso xAPI.

## Stato

I documenti di stato contengono i dati dell&#39;applicazione per un **agente e un&#39;attività**, con un UUID di registrazione opzionale per un&#39;esperienza o un tentativo. Utilizza questo set per segnalibri, risposte salvate, pagine visitate o informazioni necessarie all’applicazione esterna per riprendere un’esperienza. L’applicazione sceglie lo schema del documento e legge i valori salvati al momento della ripresa.

Lo stato è separato da un risultato di rendiconto, un profilo agente e un profilo di attività. L’archiviazione di `resumePosition`, `answers` o di altre chiavi personalizzate non contrassegna un modulo ALM come completato, non aggiunge tempo di apprendimento, non modifica il profilo di un Allievo né crea un resoconto di apprendimento. Utilizza le API dei rendiconti per i risultati dell’apprendimento e gli eventi di reporting.

### Preparare un flusso di lavoro di stato

1. **Amministratore di integrazione:** registrare/autorizzare l&#39;applicazione per la concessione `learner:xapi` o `admin:xapi` prevista nell&#39;area dell&#39;account. Una sovvenzione solo v2 non è sufficiente.
2. **Amministratore:** verifica che la cassetta postale dell’Allievo selezionata sia registrata e idonea nell’account. Per un token Allievo, l’agente fornito deve corrispondere all’Allievo che ha effettuato l’accesso.
3. **Il provider di attività o l&#39;autore:** fornisce l&#39;IRI assoluto di attività utilizzato da questo flusso di lavoro dell&#39;applicazione. Lo stato richiede uno schema come `https:` o `urn:`. Impossibile utilizzare direttamente un identificatore di modulo senza schema. Non anteporre uno schema solo per superare la convalida, in quanto in questo modo viene modificata l&#39;identità dell&#39;attività.
4. Decidere se il documento appartiene a un&#39;attività tra tentativi diversi o a una registrazione. Ometti `registration` per il primo; utilizza l&#39;UUID di registrazione assegnato dal provider per il secondo. Un UUID di registrazione xAPI non è un ID di registrazione composito ALM.
5. Genera un UUID di stato aggiornato per ogni documento indipendente. Mantieni la mappatura tra account, agente, attività, registrazione facoltativa, scopo del documento logico e UUID nell&#39;applicazione. ALM non emette l&#39;UUID di stato o non accetta al suo posto un nome arbitrario come `bookmark`.
6. Creazione con PUT, verifica con GET e utilizza POST per gli aggiornamenti. Elabora il documento JSON o raw restituito nell’applicazione per ripristinare la posizione o le risposte salvate.

Nessun corso pubblicato o iscrizione è richiesta solo per archiviare un documento statale indipendente. Per State associato a un modulo ALM, allinea l&#39;applicazione esterna all&#39;IRI salvato in assoluto di quel modulo. Un altro IRI valido utilizzato per il test del documento non viene collegato automaticamente a un corso.

### Identificatori, schemi e limiti di identità

| Valore | Dove reperirlo | Utilizzo |
| --- | --- | --- |
| `activityId` | Configurazione del provider di attività, l’IRI del modulo Autore salvato se assoluto o un record Attività/Istruzione esistente. | IRI assoluto esatto dell’attività; non un ID composito di corso/risorsa o un URL di avvio normalizzato automaticamente. |
| `agent` | Cassetta postale registrata da un utente v2 autorizzato o flusso di identità dell&#39;applicazione approvato. | JSON agente rafforzato con `mbox: mailto:...`; codificarlo con URL una volta. |
| `stateId` | Generare un UUID nuovo nell’applicazione durante la creazione; GET l’elenco Stato specifico del contesto per recuperare gli UUID memorizzati. | Richiesto per PUT/POST e per le operazioni di lettura/eliminazione di singoli documenti. Nessun endpoint di rilascio con ID di stato esistente. |
| `registration` | UUID assegnato dal provider di attività o un `context.registration` registrato in precedenza da un&#39;istruzione. | Ambito di correlazione facoltativo; non emesso da uno stato di scrittura e non intercambiabile con un ID di iscrizione ALM. |
| ETag | Intestazione di risposta da un GET di stati popolato. | Tag di contenuto opaco; mantienilo esattamente come restituito. Non rende State PUT o POST un aggiornamento protetto. |
| Ultima modifica | Intestazione di risposta da un documento o elenco compilato, se disponibile. | Metadati dell&#39;ora di aggiornamento del documento, non l&#39;ora memorizzata della dichiarazione o la marca temporale della sessione personalizzata. |

**Importante:** gli UUID dei documenti di stato devono essere distinti per i documenti indipendenti, anche tra le attività e le registrazioni. Una ricerca per singolo stato risolve l&#39;account e l&#39;UUID dopo aver convalidato il contesto di richiesta fornito e l&#39;agente; non si tratta di una verifica di associazione per i valori di Attività/Registrazione forniti. Utilizza un elenco filtrato dal contesto e la tua mappatura per selezionare l&#39;UUID corretto. Non inoltrare UUID arbitrari con un token di amministratore e non riutilizzare un UUID per Allievi o tentativi diversi.

Un elenco senza `registration` può contenere documenti corrispondenti tra le registrazioni, inclusi i documenti creati senza registrazione. Quando si seleziona un tentativo, fornire l’UUID di registrazione esatto. `since` filtra gli elenchi in base all&#39;ora di aggiornamento del documento; non condiziona la lettura di un UUID di documento singolo.

### Endpoint 6: GET /activities/state

**Scopo:** leggere un documento di stato o individuare gli UUID archiviati per l&#39;agente/attività fornito e la registrazione facoltativa.

| Elemento | Regola |
| --- | --- |
| Allievo | `learner:xapi`; l&#39;agente registrato fornito deve essere l&#39;Allievo autenticato. |
| Amministrazione | `admin:xapi`; l&#39;agente fornito deve essere un utente registrato idoneo nell&#39;account. |
| Corpo della richiesta | Solo query: nessun corpo. |
| Paginazione e ordinamento | Nessun parametro di pagina, scostamento, cursore o ordinamento; non si basa sull&#39;ordine degli elenchi. |
| Includi | Nessuna funzione di inclusione delle risorse correlate per entrambi i ruoli. |
| Tariffe e dimensioni del payload | In questo caso non viene stabilito alcun limite per la frequenza numerica universale o la dimensione del documento di stato. Mantenere i documenti dell&#39;applicazione compatti e richiedere volumi limitati. |

| Parametro/intestazione | Necessario | Scopo |
| --- | --- | --- |
| `activityId` | Sì | IRI attività assoluta. |
| `agent` | Sì | Agente JSON registrato rafforzato. |
| `stateId` | No | UUID. Presente: leggi un documento. Omesso: elenca gli UUID di stato. |
| `registration` | No | Filtro UUID per l’elenco; utilizza il contesto del documento effettivo durante la lettura di un UUID. |
| `since` | No | Filtro data-ora ISO per elenchi: documento aggiornato rigorosamente dopo questa ora. Utilizzare un valore UTC con millisecondi, ad esempio `2026-01-15T00:00:00.000Z`. |
| `X-Experience-API-Version` | Sì | `1.0.3`. |
| `Authorization` | Sì | Corrispondenza concessione xAPI per Allievo/Amministratore. |
| `Accept` | Consigliato | Scegliere il parser del documento utilizzando il Content-Type restituito. |

**Richiesta elenco di contesto pulito: nessun corpo.** Sostituire l&#39;IRI attività e la cassetta postale registrata. Conserva le intestazioni standard di autorizzazione/versione in tutti gli esempi abbreviati.

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Accept: application/json
```

**Risposta elenco illustrativa:** `200 OK`, con stringhe UUID:

```json
[
  "08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8",
  "34f0e26e-8398-4f15-a055-83ea4fcbdb2c"
]
```

Queste stringhe sono ID di stato, non ID di agente o di registrazione. L&#39;ordine non è una garanzia. Un contesto senza documenti può restituire `[]`. Non utilizzare un parser v2 `data`, `relationships` o `included`.

**Limitare l&#39;elenco a una registrazione e a una finestra temporale: nessun corpo.**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&registration=7bcbdcce-8c75-41f2-9773-f240fd4da75b&since=2026-01-15T00%3A00%3A00.000Z
```

**Lettura dell&#39;UUID selezionato: nessun corpo.** Utilizza un ID dall’elenco appropriato o dal tuo record di creazione.

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&stateId=08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8
```

**Risposta documento JSON compilata illustrativa:**

```json
{
  "schemaVersion": 1,
  "resumePosition": {
    "page": 2,
    "offsetSeconds": 30
  },
  "visitedPages": [
    1,
    2
  ],
  "answers": [
    {
      "questionId": "safety-check-1",
      "response": "stop"
    }
  ],
  "preferences": {
    "captions": true,
    "textSize": "large"
  },
  "sessionNotes": "Resume data for the external learning application."
}
```

Una lettura compilata restituisce il corpo del documento, il tipo di contenuto archiviato e i metadati ETag/Last-Modified, se disponibili. Un UUID valido mancante può restituire `200` con un corpo vuoto; non considerarlo come un file JSON compilato o richiedere un file 404.

**Conferma:** confronta i valori dell&#39;applicazione restituiti con il documento desiderato e il mapping delle identità salvato. Per un flusso di lavoro di ripresa, l’applicazione utilizza tali valori per ripristinare le proprie pagine, posizioni e risposte. La lettura di un documento di stato non riprende automaticamente un lettore ALM.

**Errori e avvertenze:** attività o agente non valido/mancante, UUID/registrazione/data/versione non valido o un parametro di GET sconosciuto può restituire `400`, spesso senza corpo. Non aggiungere parametri `page[...]`, `sort`, `include` o Statement `format`. Gli errori di token/concessione sono separati. Segui le [linee guida per la risoluzione dei problemi relativi allo stato](#state-errors-and-troubleshooting) e [per l&#39;autenticazione](#authentication-and-permissions).

### Endpoint 7: PUT /activities/state

**Scopo:** creare un documento di stato con un nuovo UUID assegnato dall&#39;applicazione. Questo non è il modello Profile guarded-update: PUT rifiuta un UUID di stato esistente anche se viene fornita un’intestazione If-Match.

| Elemento | Regola |
| --- | --- |
| Allievo | `learner:xapi`; l&#39;agente registrato fornito deve essere l&#39;Allievo autenticato. |
| Amministrazione | `admin:xapi`; l&#39;agente fornito deve essere un utente registrato idoneo nell&#39;account. |
| Corpo della richiesta | Corpo del documento non elaborato; obbligatorio. Utilizzare un oggetto con `application/json` esatto per l&#39;esempio JSON. |
| Paginazione e ordinamento | Nessun parametro di pagina, scostamento, cursore o ordinamento; non si basa sull&#39;ordine degli elenchi. |
| Includi | Nessuna funzione di inclusione delle risorse correlate per entrambi i ruoli. |
| Tariffe e dimensioni del payload | In questo caso non viene stabilito alcun limite per la frequenza numerica universale o la dimensione del documento di stato. Mantenere i documenti dell&#39;applicazione compatti e richiedere volumi limitati. |

| Parametro/intestazione | Necessario | Scopo |
| --- | --- | --- |
| `activityId` | Sì | IRI attività assoluta. |
| `agent` | Sì | Agente JSON registrato rafforzato. |
| `stateId` | Sì | UUID nuovo per questo documento indipendente. |
| `registration` | No | UUID esperienza/tentativo opzionale. Mantieni la mappatura coerente con il documento. |
| `X-Experience-API-Version` | Sì | `1.0.3`. |
| `Content-Type` | Sì per JSON | Esatto `application/json`; oggetto JSON radice, con oggetti/array nidificati in base alle esigenze. |
| `Authorization` | Sì | Concessione xAPI corrispondente. |
| `If-Match` / `If-None-Match` | Non è una condizione di creazione/aggiornamento dello stato | Non copiare il flusso di lavoro ETag del profilo. Un nuovo UUID di stato non necessita di tali intestazioni; un UUID esistente è ancora in conflitto. |
| Corpo del documento | Sì | Dati dell&#39;applicazione stessi, non un wrapper obbligatorio `content`, `data` o di istruzione. |

**Prerequisiti e sostituzioni:** una concessione xAPI approvata, un agente registrato, un IRI di attività assoluto e un UUID di stato nuovo. Sostituisci il file e-mail/IRI/UUID di esempio con i valori approvati. L&#39;UUID di registrazione facoltativo appartiene alla query, non solo come campo corpo personalizzato. Non si garantisce l&#39;esistenza di questi valori fittizi.

**Metodo e percorso:** `PUT https://captivateprimelrs.adobe.com/api/xapi/activities/state` nella base LRS account.

```http
PUT https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&stateId=08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Accept: application/json
```

**JSON pronto per l&#39;operazione Incolla:**

```json
{
  "schemaVersion": 1,
  "resumePosition": {
    "page": 2,
    "offsetSeconds": 30
  },
  "visitedPages": [
    1,
    2
  ],
  "answers": [
    {
      "questionId": "safety-check-1",
      "response": "stop"
    }
  ],
  "preferences": {
    "captions": true,
    "textSize": "large"
  },
  "sessionNotes": "Resume data for the external learning application."
}
```

**Risposta:** `204 No Content`. Mantieni l’UUID inviato; il server non restituisce un ID appena allocato. GET il documento esatto e verificane il contenuto. Per un documento specifico della registrazione, aggiungere l&#39;UUID `registration` effettivo alla query e mantenere un UUID di stato separato.

**Gestione dei conflitti:** un UUID esistente può restituire `409` con testo come `document with id: <state-uuid>, already exists`. Se l’operazione prevista è un aggiornamento del documento noto, utilizza POST. Se si tratta effettivamente di un nuovo documento indipendente, utilizzate un UUID e una mappatura nuovi. Dopo un timeout, eseguite il GET dell’UUID originale prima di creare un altro documento.

**Errori:** UUID, IRI, agente, registrazione, versione o corpo/tipo di contenuto mancante/non valido possono restituire `400`. La convalida dell’agente sconosciuto/non idoneo e dell’identità dell’Allievo errata non riesce. Vedere [Risoluzione dei problemi dello stato](#state-errors-and-troubleshooting).

### Endpoint 8: POST /activities/state

**Scopo:** creare o aggiornare il documento con UUID fornito dall&#39;applicazione. Gli aggiornamenti MIME JSON esatti eseguono un&#39;unione di primo livello poco profonda.

| Elemento | Regola |
| --- | --- |
| Allievo | `learner:xapi`; l&#39;agente registrato fornito deve essere l&#39;Allievo autenticato. |
| Amministrazione | `admin:xapi`; l&#39;agente fornito deve essere un utente registrato idoneo nell&#39;account. |
| Corpo della richiesta | Corpo del documento non elaborato; obbligatorio. L’MIME JSON esatto unisce le chiavi oggetto; i documenti in formato raw vengono sostituiti. |
| Paginazione e ordinamento | Nessun parametro di pagina, scostamento, cursore o ordinamento; non si basa sull&#39;ordine degli elenchi. |
| Includi | Nessuna funzione di inclusione delle risorse correlate per entrambi i ruoli. |
| Tariffe e dimensioni del payload | In questo caso non viene stabilito alcun limite per la frequenza numerica universale o la dimensione del documento di stato. Mantenere i documenti dell&#39;applicazione compatti e richiedere volumi limitati. |

| Parametro/intestazione | Necessario | Scopo |
| --- | --- | --- |
| `activityId` | Sì | IRI attività assoluta. |
| `agent` | Sì | Agente JSON registrato rafforzato. |
| `stateId` | Sì | UUID del documento da creare/aggiornare. |
| `registration` | No | Utilizzare l&#39;ambito effettivo del documento indipendente. |
| `X-Experience-API-Version` | Sì | `1.0.3`. |
| `Content-Type` | Sì per unione JSON | Esatto `application/json`. |
| `Authorization` | Sì | Concessione xAPI corrispondente. |
| Intestazioni condizionali | Non applicato per State POST | Non presumere che If-Match non aggiornato impedisca l’aggiornamento. |
| Corpo JSON | Sì | Chiavi dell&#39;applicazione da scrivere; nessuna matrice di patch JSON o busta richiesta. |

**Prerequisiti e sostituzioni:** per questo esempio di aggiornamento, creare o leggere il documento di stato come descritto in precedenza e verificarne il mapping di identità. Sostituire l&#39;UUID della query, la cassetta postale e l&#39;IRI attività. New-document POST richiede ancora un nuovo UUID assegnato dal client; nella risposta non viene emesso alcun ID.

**Metodo e percorso:** `POST https://captivateprimelrs.adobe.com/api/xapi/activities/state`.

```http
POST https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&stateId=08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Content-Type: application/json
```

**JSON pronto per l&#39;operazione Incolla:**

```json
{
  "resumePosition": {
    "page": 3
  },
  "visitedPages": [
    1,
    2,
    3
  ],
  "sessionNotes": "Updated resume position."
}
```

**Risposta:** `204 No Content`. Con MIME JSON esatto, le chiavi di primo livello omesse restano, mentre un oggetto nidificato o una matrice forniti sostituiscono l&#39;intero valore di primo livello. In questo esempio, il vecchio `resumePosition.offsetSeconds` è stato rimosso perché `resumePosition` è stato sostituito con un oggetto di sola pagina. Fornisci il valore nidificato completo quando devi conservare entrambi i campi.

**Previsto documento unito in GET:**

```json
{
  "schemaVersion": 1,
  "resumePosition": {
    "page": 3
  },
  "visitedPages": [
    1,
    2,
    3
  ],
  "answers": [
    {
      "questionId": "safety-check-1",
      "response": "stop"
    }
  ],
  "preferences": {
    "captions": true,
    "textSize": "large"
  },
  "sessionNotes": "Updated resume position."
}
```

**Conferma:** GET lo stesso documento e verifica le chiavi previste, i valori di primo livello mantenuti e la sostituzione dei valori nidificati. ETag può cambiare dopo la scrittura, ma State POST non applica una precondizione ETag. Coordinate gli aggiornamenti di più scrittori nell&#39;applicazione anziché basarsi su un campo versione JSON personalizzato o ignorare l&#39;intestazione condizionale come blocco atomico.

**Alternativa di testo non elaborato:** utilizzare un UUID e `Content-Type: text/plain` distinti per un documento non elaborato. Il testo precedente viene sostituito con il POST che utilizza lo stesso tipo di file multimediale memorizzato, ma non viene accodato né unito in formato JSON. Mantenere coerente il tipo di contenuto. Non cambiare un documento esistente tra JSON e non JSON o aggiungere un suffisso charset presupponendo che sia l&#39;esatto metodo MIME di unione JSON.

**Errori:** identità/UUID/registration/version non valido, formato JSON non valido, matrice JSON radice con MIME JSON esatto o tipi di contenuto incompatibili possono restituire `400`. Segui [Risoluzione dei problemi dello stato](#state-errors-and-troubleshooting).

### Endpoint 9: DELETE /activities/state

**Scopo:** rimuovere un documento di stato selezionato o una raccolta di documenti approvata in modo esplicito per l&#39;agente/attività fornito e la registrazione facoltativa. L’eliminazione influisce sui dati salvati dell’applicazione, non sull’avanzamento del corso ALM o sulle dichiarazioni di apprendimento.

| Elemento | Regola |
| --- | --- |
| Allievo | `learner:xapi`; l&#39;agente registrato fornito deve essere l&#39;Allievo autenticato. |
| Amministrazione | `admin:xapi`; l&#39;agente fornito deve essere un utente registrato idoneo nell&#39;account. |
| Corpo della richiesta | Solo query: nessun corpo. |
| Paginazione e ordinamento | Nessun parametro di pagina, scostamento, cursore o ordinamento; non si basa sull&#39;ordine degli elenchi. |
| Includi | Nessuna funzione di inclusione delle risorse correlate per entrambi i ruoli. |
| Tariffe e dimensioni del payload | In questo caso non viene stabilito alcun limite per la frequenza numerica universale o la dimensione del documento di stato. Mantenere i documenti dell&#39;applicazione compatti e richiedere volumi limitati. |

| Parametro/intestazione | Necessario | Scopo |
| --- | --- | --- |
| `activityId` | Sì | IRI attività assoluta. |
| `agent` | Sì | JSON agente registrato. |
| `stateId` | Facoltativo, ma richiesto per l’eliminazione di un solo documento | Presente: elimina l’UUID selezionato. Omesso o vuoto: utilizzare l&#39;ambito di raccolta-eliminazione. |
| `registration` | No | Se specificato, l&#39;insieme Filters viene eliminato in tale registrazione. In caso contrario, è possibile rimuovere i documenti di stato corrispondenti tra le registrazioni. |
| `X-Experience-API-Version` | Sì | `1.0.3`. |
| `Authorization` | Sì | Concessione xAPI corrispondente. |
| Intestazioni condizionali | Non un meccanismo di sicurezza della cancellazione | Utilizzare l&#39;approvazione esplicita dell&#39;applicazione e il contesto/UUID corretto; non presumere che le condizioni ETag siano applicate. |

**Eliminare un documento: nessun corpo.** Leggilo/elenca prima, conferma la mappatura e ottieni un&#39;approvazione esplicita prima di rimuovere le risposte salvate o riprendere i dati.

```http
DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&stateId=08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
```

**Risposta:** `204 No Content`. Un UUID valido mancante può produrre la stessa risposta no-op. Conferma la rimozione elencando il contesto corretto e gestendo un singolo GET vuoto, che può comunque restituire 200.

**Eliminazione della raccolta: nessun corpo.** Da utilizzare solo dopo l&#39;approvazione esplicita dell&#39;intera raccolta selezionata. Elencare prima l&#39;ambito Agente/Attività/registrazione identico.

```http
DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&registration=7bcbdcce-8c75-41f2-9773-f240fd4da75b
```

**Sicurezza eliminazione:** l&#39;eliminazione o lo svuotamento di `stateId` modifica una richiesta di un singolo documento in una richiesta di raccolta. L&#39;eliminazione di `registration` estende la raccolta tra le registrazioni per l&#39;agente/attività. Non rimuovere nessuno dei due valori per ovviare a un errore di input. Conservazione dei contenuti di ripristino e applicazione delle regole di conservazione dei dati prima dell&#39;eliminazione approvata. Questa API non fornisce un&#39;operazione di annullamento dell&#39;eliminazione.

**Errori:** il contesto obbligatorio identità/IRI/versione mancante o non valido, UUID/registrazione non valido o agente non autorizzato può restituire `400` o un errore di autorizzazione. Vedere [Risoluzione dei problemi dello stato](#state-errors-and-troubleshooting).

### Errori di stato e risoluzione dei problemi

| Condizione | Risposta all&#39;handle | Assegni proprietari e ordinati |
| --- | --- | --- |
| Token mancante/scaduto o concessione xAPI mancante | Errore di autorizzazione, in genere 401. | Lo sviluppatore dell’integrazione controlla host/token/ruolo; l’Amministratore dell’integrazione controlla l’autorizzazione xAPI delle applicazioni e l’autorizzazione approvata; riprova con un piccolo GET prima delle scritture. |
| Agente mancante/non valido o cassetta postale non idonea | 400, forse vuoti. | L’Amministratore verifica l’idoneità di Utenti > Interni/Esterni; lo sviluppatore controlla l’identità di mailto e la regola per se stesso dell’Allievo. |
| ActivityId non valido o senza schema | 400. | Il provider di attività/Autore fornisce l’IRI assoluto esatto; lo sviluppatore controlla lo schema e la codifica. Non creare un&#39;identità diversa eseguendo l&#39;anteprima di uno schema. |
| StateId mancante/non valido su PUT/POST; registrazione non valida | 400. | Lo sviluppatore utilizza l’applicazione UUID mapping e la registrazione facoltativa reale. Nessuna impostazione dell’interfaccia utente amministratore/autore corregge la sintassi UUID. |
| UUID dello stato esistente utilizzato con PUT | 409; è possibile restituire il testo di un documento esistente. | Lo sviluppatore verifica prima il documento noto; usa POST per il suo aggiornamento o un nuovo UUID solo per un documento effettivamente nuovo. If-Match non modifica PUT in un aggiornamento. |
| Formato JSON non valido, matrice JSON radice o MIME non compatibile | 400, spesso vuoti. | Lo sviluppatore convalida un oggetto JSON e il tipo esatto di file multimediale JSON oppure conserva un documento in formato raw distinto e il relativo tipo di file multimediale. Nessuna impostazione dell&#39;interfaccia utente corregge la formattazione della richiesta. |
| Parametro di GET sconosciuto o non valido dal | 400. | Lo sviluppatore rimuove i parametri include/page/sort/Statement-format e controlla un filtro document-update-time valido. |
| UUID stato valido mancante | Può essere un 200 vuoto; l&#39;elenco può essere []. | Lo sviluppatore gestisce i contenuti assenti, verifica la mappatura specifica del contesto ed evita di analizzare un corpo vuoto come JSON. |
| Timeout o errore del servizio | Nessuno stato HTTP acquisito dal client o uno stato del servizio restituito. | Lo sviluppatore controlla l’UUID originale e lo stato del documento prima di ritentare una scrittura; coordina i problemi persistenti del servizio con l’Amministratore dell’integrazione e il Supporto ALM. |

Applica la procedura ordinata seguente:
1. **Sviluppatore dell&#39;integrazione:** identificare il metodo esatto, l&#39;host, l&#39;intestazione della versione, i valori di query, il tipo di contenuto, lo stato della risposta e qualsiasi messaggio sicuro. Non presumere che un corpo vuoto abbia una matrice di errori v2.
2. **Amministratore dell&#39;integrazione:** solo per gli errori di autorizzazione, confermare la concessione dell&#39;applicazione e il ruolo effettivo. Un Autore non può ripristinare l’autorizzazione OAuth tramite un’impostazione del modulo.
3. **Amministratore:** per errori dell’agente, verifica che l’Allievo registrato selezionato sia idoneo. Una chiamata dell’Allievo deve utilizzare la propria identità di agente.
4. **Provider attività/Autore:** per errori IRI, fornire l&#39;identificatore assoluto previsto. Per l’archiviazione indipendente per stati, non è necessario creare o iscrivere un corso solo per correggere una richiesta di documento.
5. **Sviluppatore dell&#39;integrazione:** convalida UUID di stato/registrazione, oggetto JSON non elaborato, regole di unione/MIME e selettori list-versus-single. Utilizzare POST per un documento esistente relativo allo stato. La formattazione, i presupposti non aggiornati o un UUID riutilizzato non dispongono di una correzione delle autorizzazioni dell&#39;interfaccia utente.
6. Leggere l&#39;elenco o il documento di stato appropriato per confermare il risultato. Non utilizzare un UUID diverso o ampliare un ambito DELETE semplicemente perché la risposta è imprevista.

### Ogni chiave nell&#39;esempio di stato

Il documento JSON è lo schema dell&#39;applicazione, non un modello di stato ALM fisso. Queste chiavi di esempio illustrano i dati utili del curriculum, che devono essere interpretati dall&#39;applicazione.

| Chiave/percorso JSON | Tipo | Scopo |
| --- | --- | --- |
| `schemaVersion` | numero | Versione dello schema del documento dell&#39;applicazione; non la versione API ALM o xAPI. |
| `resumePosition` | oggetto | Posizione dell&#39;applicazione salvata. Un POST con questa chiave di primo livello sostituisce l’intero oggetto. |
| `resumePosition.page` | numero | Valore di pagina/indice definito dall&#39;applicazione. Accetta la convenzione di indicizzazione nel tuo lettore. |
| `resumePosition.offsetSeconds` | numero | Posizione opzionale all&#39;interno del supporto o di una pagina, in secondi; tempo di apprendimento non ALM accumulato. |
| `visitedPages` | matrice di numeri | Pagine dell&#39;applicazione già visitate. POST sostituisce l&#39;array quando viene fornito. |
| `answers` | matrice di oggetti | Risposte salvate definite dall&#39;applicazione, non un payload di creazione di quiz o scarpate ALM. |
| `answers[].questionId` | stringa | Identificatore di domanda dell&#39;applicazione, non UUID di una risorsa rendiconto o ALM. |
| `answers[].response` | stringa | Risposta dell&#39;applicazione salvata. |
| `preferences` | oggetto | Preferenze dell&#39;applicazione esterna, non impostazioni dell&#39;account/utente ALM. |
| `preferences.captions` | booleano | Preferenza per i sottotitoli dell’applicazione. |
| `preferences.textSize` | stringa | Preferenza della dimensione del testo dell’applicazione; l’esempio usa un formato grande. |
| `sessionNotes` | stringa | Nota dell&#39;applicazione associata a questo documento di stato. |

Mantieni i valori delle query di identità e registrazione nel mapping dell&#39;applicazione; l&#39;inserimento di campi personalizzati con nomi simili nel corpo non fornisce i parametri di query richiesti. Evita di memorizzare token, segreti, dettagli personali non necessari o risposte libere sensibili senza uno scopo approvato.

### Riprendere, aggiornare e conservare il documento

1. Risolvi l&#39;agente connesso, l&#39;IRI dell&#39;attività esatto, la registrazione facoltativa e l&#39;UUID dello stato archiviato tramite il flusso di mapping/identità approvato.
2. GET il documento o elenca il contesto corretto per recuperare il relativo UUID. Gestire un risultato vuoto come stato non salvato, non come errore del corso.
3. Ripristinare la posizione o le risposte tramite la logica dell&#39;applicazione. Non presumere che le modifiche di stato apportate all’interfaccia utente dell’Allievo ALM siano effettive.
4. Per un documento esistente, aggiungete al POST i valori di primo livello che intendete modificare; includete gli oggetti/array nidificati completi quando necessario.
5. GET di nuovo per verificare i valori dell&#39;applicazione salvati. Mantieni l’UUID e il mapping dell’ambito per la sessione successiva.
6. Conservare il documento in base ai criteri dell&#39;applicazione. Utilizzare DELETE solo dopo l&#39;approvazione esplicita del documento o della raccolta. Non considerare l&#39;eliminazione dello stato come un modo per reimpostare un modulo ALM.

Per i concetti generali di xAPI, consulta [API per profili di stato e attività](https://xapi.com/blog/deep-dive-state-activity/). Utilizza le regole di UUID, identità, aggiornamento e risposta di ALM precedenti per le richieste effettive.

## Profilo agente

Un profilo agente è un documento dell’applicazione, come le preferenze di visualizzazione per un’app di apprendimento esterna. Il relativo JSON personalizzato non modifica un profilo utente ALM, i ruoli, l&#39;e-mail o le impostazioni dell&#39;account. Utilizza UUID distinti aggiornati e mantieni la mappatura da agente a documento nell’applicazione.

### Endpoint 10: GET /agent/profile

**Scopo:** recuperare un UUID del profilo del documento o dell&#39;elenco per l&#39;agente fornito.

| Elemento | Regola |
| --- | --- |
| Allievo | `learner:xapi`; l&#39;agente fornito deve corrispondere al chiamante. |
| Amministrazione | `admin:xapi`; l&#39;agente fornito deve essere idoneo nell&#39;account. |
| Corpo della richiesta | Solo query: nessun corpo. |
| Paginazione | Nessun parametro pagina/offset/cursore. Ometti `profileId` per l&#39;elenco UUID. |
| Ordinamento | Nessun parametro di ordinamento. Non fare riferimento all&#39;ordinamento degli elenchi. |
| Includi | Non supportato per entrambi i ruoli; solo risposta xAPI raw/documento. |
| Gestione delle tariffe | Nessuna frequenza numerica fissa stabilita in questa posizione. Utilizzare volumi delimitati e seguire le [indicazioni sulla limitazione](#server-errors-and-throttling). |

| Parametro/intestazione | Necessario | Scopo |
| --- | --- | --- |
| `agent` | Sì | Agente JSON registrato rafforzato. |
| `profileId` | No | UUID. Presente: un documento. Assente: elenca gli UUID del profilo archiviati. |
| `since` | No | Filtro data-ora ISO per elenchi di documenti: aggiornato rigorosamente dopo questa ora. Non è un filtro stored-time di istruzioni. |
| `X-Experience-API-Version` | Sì | `1.0.3`. |
| `Authorization` | Sì | Concessione xAPI corrispondente. |

**Richiesta elenco pulizia:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D
```

**Risposta elenco illustrativo:**

```json
[
  "77153109-e065-48ab-aafb-98a88eecdc51"
]
```

I valori della matrice sono UUID di profilo memorizzati e non ID utente o agente. Un elenco senza record può restituire `[]`.

**Recuperare l&#39;UUID restituito:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D&profileId=77153109-e065-48ab-aafb-98a88eecdc51
```

**Risposta documento illustrativo:** `200 OK`, con il corpo del documento archiviato:

```json
{
  "schemaVersion": 1,
  "preferredLanguage": "en-US",
  "preferences": {
    "textSize": "large",
    "captions": true
  }
}
```

Un documento popolato può restituire `ETag`, `Last-Modified` e il relativo `Content-Type` archiviato. Conserva l’ETag citato per un PUT sorvegliato successivo; non calcolare un tag da una copia stampata correttamente di JSON. Le chiavi del documento sono definite dall&#39;applicazione: `schemaVersion` identifica lo schema; `preferredLanguage` è una preferenza dell&#39;applicazione; `preferences.textSize` e `preferences.captions` configurano l&#39;applicazione esterna, non ALM.

**Errori e avvertenze:** i parametri di query non validi Identity, UUID, Date, Version o Unknown possono restituire `400`. Un UUID di documento valido ma mancante può produrre `200` senza corpo o intestazioni di documento utili. Non tentare l&#39;analisi JSON di un corpo vuoto. Segui [i controlli di identità](#identity-course-and-activity-checks) e [i controlli del contenuto del profilo](#profile-preconditions-content-and-size). Errori di autenticazione e concessione: vedere [autorizzazioni](#authentication-and-permissions). Un solo token v2 valido non stabilisce l’accesso xAPI.

### Endpoint 11: PUT /agent/profile

**Scopo:** creare o aggiornare un documento Profilo con una condizione che consente di evitare sovrascritture accidentali. Gli aggiornamenti di `application/json` esatti utilizzano l&#39;unione di primo livello poco profonda.

| Elemento | Regola |
| --- | --- |
| Allievo | `learner:xapi`; l&#39;agente fornito deve essere il chiamante. |
| Amministrazione | `admin:xapi`; l&#39;agente fornito deve essere idoneo nell&#39;account. |
| Corpo della richiesta | JSON documento raw; obbligatorio. |
| Paginazione | Nessuno. |
| Ordinamento | Nessuno. |
| Includi | Non supportato per entrambi i ruoli; solo risposta xAPI raw/documento. |
| Gestione delle tariffe | Nessuna frequenza numerica fissa stabilita in questa posizione. Utilizzare volumi delimitati e seguire le [indicazioni sulla limitazione](#server-errors-and-throttling). |

| Parametro/intestazione | Necessario | Scopo |
| --- | --- | --- |
| `agent` | Sì | Agente JSON registrato rafforzato. |
| `profileId` | Sì | UUID documento nuovo per la creazione; UUID documento esistente per un aggiornamento. |
| `X-Experience-API-Version` | Sì | `1.0.3`. |
| `Content-Type` | Sì per questo corpo | Esatto `application/json`. |
| `If-None-Match` | Usare per la creazione | `*` richiede un trattamento di sola creazione. |
| `If-Match` | Usa per aggiornamento | ETag tra virgolette esatte dal GET di documenti. Utilizzare la condizione appropriata, non i valori ipotizzati. |
| `Authorization` | Sì | Concessione xAPI corrispondente. |
| Documento JSON | Sì | Documento stesso. Nessuna busta `content` richiesta. |

**Prerequisiti e sostituzioni:** convalidare l&#39;agente e il ruolo registrati. Sostituisci l’UUID del profilo con un nuovo UUID univoco per un nuovo documento; non riutilizzare un UUID associato a un altro profilo agente o attività. Queste impostazioni hanno effetto solo sul documento dell’applicazione esterna.

**Richiesta HTTP di sola creazione:**

```http
PUT https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D&profileId=77153109-e065-48ab-aafb-98a88eecdc51
X-Experience-API-Version: 1.0.3
Content-Type: application/json
If-None-Match: *
Authorization: Bearer <access-token>
```

**JSON pronto per l&#39;operazione Incolla:**

```json
{
  "schemaVersion": 1,
  "preferredLanguage": "en-US",
  "preferences": {
    "textSize": "large",
    "captions": true
  }
}
```

**Risposta:** `204 No Content`.

**Aggiornamento controllato:** ha letto il documento, mantiene esattamente l&#39;ETag corrente e invia il documento previsto con `If-Match: <quoted-etag-from-get>` anziché la condizione di sola creazione. Gli oggetti nidificati con la stessa chiave vengono sostituiti, quindi includi tutte le preferenze nidificate che intendi mantenere se aggiorni `preferences`.

**Conferma:** GET lo stesso UUID del profilo agente, controlla le chiavi desiderate e le eventuali chiavi di primo livello conservate e conserva il nuovo ETag.

**Errori e avvertenze:** il PUT new-document senza condizione può restituire `400` con `expected etag not found`; un PUT incondizionato existing-document può restituire `409` con `document conflict`; un tag non aggiornato/non corrispondente o una destinazione esistente create-only può restituire `412` con `precondition match failed`. Altri errori di identità/UUID/intestazione/contenuto possono restituire `400`. Segui [Precondizioni e contenuti del profilo](#profile-preconditions-content-and-size). Errori di autenticazione e concessione: vedere [autorizzazioni](#authentication-and-permissions). Un solo token v2 valido non stabilisce l’accesso xAPI.

### Endpoint 12: POST /agent/profile

**Scopo:** creare/aggiornare il documento del profilo dell&#39;applicazione senza una condizione di protezione di PUT. Da utilizzare solo se l&#39;applicazione ha scelto deliberatamente questo comportamento di concorrenza.

| Elemento | Regola |
| --- | --- |
| Allievo | `learner:xapi`; l&#39;agente fornito deve essere il chiamante. |
| Amministrazione | `admin:xapi`; l&#39;agente fornito deve essere idoneo nell&#39;account. |
| Corpo della richiesta | JSON documento raw; obbligatorio. MIME JSON esatto: unisce in modo superficiale le chiavi di primo livello. |
| Paginazione | Nessuno. |
| Ordinamento | Nessuno. |
| Includi | Non supportato per entrambi i ruoli; solo risposta xAPI raw/documento. |
| Gestione delle tariffe | Nessuna frequenza numerica fissa stabilita in questa posizione. Utilizzare volumi delimitati e seguire le [indicazioni sulla limitazione](#server-errors-and-throttling). |

| Parametro/intestazione | Necessario | Scopo |
| --- | --- | --- |
| `agent` | Sì | Agente JSON registrato rafforzato. |
| `profileId` | Sì | UUID del documento. |
| `X-Experience-API-Version` | Sì | `1.0.3`. |
| `Content-Type` | Sì per unione JSON | Esatto `application/json`. |
| `Authorization` | Sì | Concessione xAPI corrispondente. |
| Corpo JSON | Sì | Chiavi documento da scrivere. |
| Intestazioni condizionali | Non è un meccanismo di sicurezza | POST non applica `If-Match` o `If-None-Match` forniti. Usa PUT per un aggiornamento protetto. |

**Prerequisiti e sostituzioni:** scegliere l&#39;UUID dell&#39;agente registrato e del documento previsto. Per l’esempio di aggiornamento, crea/leggi prima il documento dalla sezione 11.2. Sostituisci il valore della preferenza personalizzata con uno supportato dalla tua applicazione.

**Richiesta HTTP:**

```http
POST https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D&profileId=77153109-e065-48ab-aafb-98a88eecdc51
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Authorization: Bearer <access-token>
```

**JSON pronto per l&#39;operazione Incolla:**

```json
{
  "preferredLanguage": "fr-FR"
}
```

**Risposta:** `204 No Content`. `preferredLanguage` è una preferenza personalizzata per app esterne, non è l’impostazione della lingua Alm per gli Allievi. Con questo MIME JSON esatto, il livello principale esistente `schemaVersion` e `preferences` rimane quando viene fornito solo `preferredLanguage`.

**Conferma:** GET il documento e verifica la nuova preferenza più le chiavi che intendi mantenere. Se non esiste alcun documento, il corpo inviato può essere il nuovo documento; non presumere uno schema di preferenze predefinito creato dal server.

**Errori e avvertenze:** l&#39;agente non valido, l&#39;UUID, la versione, il JSON o il contenuto JSON/non JSON incompatibile possono restituire `400`. Non aspettarti da POST una protezione ETag obsoleta. Segui [I controlli di concorrenza/contenuto del profilo](#profile-preconditions-content-and-size). Errori di autenticazione e concessione: vedere [autorizzazioni](#authentication-and-permissions). Un solo token v2 valido non stabilisce l’accesso xAPI.

### Endpoint 13: DELETE /agent/profile

**Scopo:** rimuovere il documento del profilo dell&#39;applicazione selezionato. Non elimina un utente ALM né cancella l’avanzamento dell’apprendimento.

| Elemento | Regola |
| --- | --- |
| Allievo | `learner:xapi`; l&#39;agente fornito deve essere il chiamante. |
| Amministrazione | `admin:xapi`; l&#39;agente fornito deve essere idoneo nell&#39;account. |
| Corpo della richiesta | Solo query: nessun corpo. |
| Paginazione | Nessuno. |
| Ordinamento | Nessuno. |
| Includi | Non supportato per entrambi i ruoli; solo risposta xAPI raw/documento. |
| Gestione delle tariffe | Nessuna frequenza numerica fissa stabilita in questa posizione. Utilizzare volumi delimitati e seguire le [indicazioni sulla limitazione](#server-errors-and-throttling). |

| Parametro/intestazione | Necessario | Scopo |
| --- | --- | --- |
| `agent` | Sì | Agente JSON registrato rafforzato. |
| `profileId` | Sì | UUID del documento da rimuovere; ottieni dall&#39;elenco dei profili/leggi o dalla mappatura dell&#39;applicazione. |
| `X-Experience-API-Version` | Sì | `1.0.3`. |
| `Authorization` | Sì | Concessione xAPI corrispondente. |
| Intestazioni condizionali | Non applicato | Confermare l&#39;UUID desiderato prima dell&#39;eliminazione. |

**Richiesta HTTP:**

```http
DELETE https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D&profileId=77153109-e065-48ab-aafb-98a88eecdc51
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
```

**Risposta:** `204 No Content`. Un UUID valido già mancante può produrre lo stesso esito negativo.

**Confermare:** elencare i profili dell&#39;agente e verificare che l&#39;UUID previsto non sia più presente. Un documento singolo successivo può essere un `200` vuoto, pertanto non è necessario un `404` per confermare l&#39;eliminazione.

**Errori e avvertenze:** ha omesso `profileId`, UUID/agente/versione non valido o l&#39;identità dell&#39;agente non autorizzato può restituire `400`. Non omettere l&#39;UUID per tentare di eliminare tutto e non fare affidamento sulle intestazioni DELETE ETag per la protezione della concorrenza. Segui [Controlli profilo](#profile-preconditions-content-and-size). Errori di autenticazione e concessione: vedere [autorizzazioni](#authentication-and-permissions). Un solo token v2 valido non stabilisce l’accesso xAPI.

## Profilo di attività

I profili di attività memorizzano i metadati dell’applicazione condivisa per un’attività, ad esempio gli obiettivi dell’app esterna e la durata stimata. Non modificano il modulo Autore, i requisiti di completamento del corso ALM o i livelli dell’Allievo. L’accesso al documento con ambito account è diverso da un profilo agente specifico dell’Allievo.

Le richieste di profilo di attività richiedono un IRI di attività assoluto con uno schema, ad esempio `https:` o `urn:`. Un identificatore di modulo salvato senza uno schema può essere accettato in una dichiarazione di completamento del modulo, ma non è valido per una richiesta di profilo di attività. Non anteporre uno schema solo per superare la convalida: in questo modo viene creata un&#39;identità Attività diversa. Utilizza un IRI di attività assoluto progettato in modo appropriato per il flusso di lavoro del documento e mantenilo distinto dall’identificatore del modulo originale.

### Endpoint 14: GET /activities/profile

**Scopo:** recuperare un documento del profilo di attività o elencare gli UUID del documento archiviato.

| Elemento | Regola |
| --- | --- |
| Allievo | `learner:xapi`; richiesta documento attività con ambito account. |
| Amministrazione | `admin:xapi`; richiesta documento attività con ambito account. |
| Corpo della richiesta | Solo query: nessun corpo. |
| Paginazione | Nessun parametro di pagina, offset o cursore. Ometti `profileId` per l&#39;elenco UUID. |
| Ordinamento | Nessun parametro di ordinamento. L&#39;ordinamento degli elenchi non è una garanzia. |
| Includi | Non supportato per entrambi i ruoli; solo risposta xAPI raw/documento. |
| Gestione delle tariffe | Nessuna frequenza numerica fissa stabilita in questa posizione. Utilizzare volumi delimitati e seguire le [indicazioni sulla limitazione](#server-errors-and-throttling). |

| Parametro/intestazione | Necessario | Scopo |
| --- | --- | --- |
| `activityId` | Sì | IRI attività esatto dalla configurazione del modulo/applicazione o dal record Attività esistente. |
| `profileId` | No | UUID per un singolo documento; omettere per un elenco. |
| `since` | No | L’ora di aggiornamento del documento è rigorosamente successiva alla marca temporale ISO, per il recupero dell’elenco. |
| `X-Experience-API-Version` | Sì | `1.0.3`. |
| `Authorization` | Sì | Concessione xAPI corrispondente. |

**Richiesta elenco pulizia:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111
```

**Risposta elenco illustrativo:**

```json
[
  "314accc8-88d6-4f7b-8985-819170fc0a5b"
]
```

**Recuperare un documento elencato:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&profileId=314accc8-88d6-4f7b-8985-819170fc0a5b
```

**Risposta documento illustrativo:**

```json
{
  "schemaVersion": 1,
  "estimatedMinutes": 20,
  "difficulty": "introductory",
  "objectives": [
    "Identify safe operating steps",
    "Complete the safety assessment"
  ]
}
```

`schemaVersion`, `estimatedMinutes`, `difficulty` e `objectives` sono lo schema dell&#39;applicazione. `objectives` è una matrice di valori di testo. Non si tratta di identificatori di abilità ALM o di un modo per sovrascrivere la durata del corso di Autore. Una risposta compilata può includere il tipo MIME memorizzato, ETag e Last-Modified; mantenere l&#39;ETag tra virgolette esatte per PUT.

**Errori e avvertenze:** le chiavi di query non valide IRI/UUID/date/version o sconosciute possono restituire `400`; un UUID di documento valido mancante può restituire `200` vuoto e un elenco vuoto può restituire `[]`. Mantieni UUID indipendenti per documenti di attività/agenti indipendenti e richiedi l&#39;accesso ai documenti nell&#39;app circostante. Segui [I controlli del contenuto del profilo](#profile-preconditions-content-and-size). Errori di autenticazione e concessione: vedere [autorizzazioni](#authentication-and-permissions). Un solo token v2 valido non stabilisce l’accesso xAPI.

### Endpoint 15: PUT /activities/profile

**Scopo:** creare o aggiornare un documento di attività condiviso con una richiesta protetta. MIME JSON esatto: unisce in modo superficiale le chiavi di primo livello.

| Elemento | Regola |
| --- | --- |
| Allievo | `learner:xapi`; richiesta documento attività con ambito account. |
| Amministrazione | `admin:xapi`; richiesta documento attività con ambito account. |
| Corpo della richiesta | JSON documento raw; obbligatorio. |
| Paginazione | Nessuno. |
| Ordinamento | Nessuno. |
| Includi | Non supportato per entrambi i ruoli; solo risposta xAPI raw/documento. |
| Gestione delle tariffe | Nessuna frequenza numerica fissa stabilita in questa posizione. Utilizzare volumi delimitati e seguire le [indicazioni sulla limitazione](#server-errors-and-throttling). |

| Parametro/intestazione | Necessario | Scopo |
| --- | --- | --- |
| `activityId` | Sì | IRI attività esatta. |
| `profileId` | Sì | UUID nuovo per la creazione; UUID di questo documento per l&#39;aggiornamento. |
| `X-Experience-API-Version` | Sì | `1.0.3`. |
| `Content-Type` | Sì per unione JSON | Esatto `application/json`. |
| `If-None-Match` | Usare per la creazione | `*` per il trattamento di sola creazione. |
| `If-Match` | Usa per aggiornamento | ETag quotato esatto da GET. |
| `Authorization` | Sì | Concessione xAPI corrispondente. |
| Corpo JSON | Sì | Il documento dell&#39;applicazione stesso. |

**Prerequisiti e sostituzioni:** identificare l&#39;attività, utilizzare un nuovo UUID di profilo indipendente per un nuovo documento e approvare lo schema di metadati personalizzato nell&#39;applicazione esterna. Queste scritture non sono un flusso di lavoro di configurazione dell’Autore.

**Richiesta HTTP di sola creazione:**

```http
PUT https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&profileId=314accc8-88d6-4f7b-8985-819170fc0a5b
X-Experience-API-Version: 1.0.3
Content-Type: application/json
If-None-Match: *
Authorization: Bearer <access-token>
```

**JSON pronto per l&#39;operazione Incolla:**

```json
{
  "schemaVersion": 1,
  "estimatedMinutes": 20,
  "difficulty": "introductory",
  "objectives": [
    "Identify safe operating steps",
    "Complete the safety assessment"
  ]
}
```

**Risposta:** `204 No Content`. Per un aggiornamento, GET il documento corrente e sostituisci la condizione di sola creazione con il tag `If-Match` esatto tra virgolette.

**Conferma:** GET il documento, controlla i metadati e conserva le chiavi di primo livello e conserva il tag ET aggiornato.

**Errori e avvertenze:** i nuovi PUT senza condizione possono restituire `400` con `expected etag not found`; i PUT non condizionali esistenti possono restituire `409` con `document conflict`; un tag non aggiornato o una destinazione di sola creazione esistente possono restituire `412` con `precondition match failed`. Un documento Attività di dimensioni eccessive può restituire `403`. Le dimensioni applicabili dipendono dall&#39;account e non devono essere dedotte da un altro endpoint. Altri errori IRI/UUID/header/JSON possono restituire `400`. Segui [Condizioni del profilo e controlli delle dimensioni](#profile-preconditions-content-and-size). Errori di autenticazione e concessione: vedere [autorizzazioni](#authentication-and-permissions). Un solo token v2 valido non stabilisce l’accesso xAPI.

### Endpoint 16: POST /activities/profile

**Scopo:** scrivere i metadati dell&#39;applicazione senza la condizione protetta fornita da PUT.

| Elemento | Regola |
| --- | --- |
| Allievo | `learner:xapi`; richiesta documento attività con ambito account. |
| Amministrazione | `admin:xapi`; richiesta documento attività con ambito account. |
| Corpo della richiesta | Documento JSON non elaborato; obbligatorio. MIME JSON esatto: unisce in modo superficiale le chiavi di primo livello. |
| Paginazione | Nessuno. |
| Ordinamento | Nessuno. |
| Includi | Non supportato per entrambi i ruoli; solo risposta xAPI raw/documento. |
| Gestione delle tariffe | Nessuna frequenza numerica fissa stabilita in questa posizione. Utilizzare volumi delimitati e seguire le [indicazioni sulla limitazione](#server-errors-and-throttling). |

| Parametro/intestazione | Necessario | Scopo |
| --- | --- | --- |
| `activityId` | Sì | IRI attività esatta. |
| `profileId` | Sì | UUID del documento dell&#39;applicazione. |
| `X-Experience-API-Version` | Sì | `1.0.3`. |
| `Content-Type` | Sì per unione JSON | Esatto `application/json`. |
| `Authorization` | Sì | Concessione xAPI corrispondente. |
| Corpo JSON | Sì | Valori del documento personalizzati. |
| Intestazioni condizionali | Non applicato | Usa PUT se l’aggiornamento necessita della protezione ETag. |

**Prerequisiti e sostituzioni:** identificare innanzitutto l&#39;attività e l&#39;UUID del documento. In questo esempio, create/leggete il documento dalla sezione 12.2; sostituite il valore personalizzato stimato in minuti con il valore che l’applicazione intende visualizzare.

**Richiesta HTTP:**

```http
POST https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&profileId=314accc8-88d6-4f7b-8985-819170fc0a5b
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Authorization: Bearer <access-token>
```

**JSON pronto per l&#39;operazione Incolla:**

```json
{
  "estimatedMinutes": 25
}
```

**Risposta:** `204 No Content`. Con MIME JSON esatto, rimangono altre chiavi di metadati di primo livello. Questa stima personalizzata non aggiorna il tempo di trascrizione ALM o la durata del corso dell’Autore.

**Conferma:** GET lo stesso documento e controlla la stima e le chiavi conservate.

**Errori e avvertenze:** i tipi di contenuto non validi IRI/UUID/version/JSON o incompatibili possono restituire `400`; i dati dei profili di attività di dimensioni eccessive possono restituire `403`. POST non applica una condizione ETag fornita. Segui [Contenuto del profilo/controlli di concorrenza/dimensioni](#profile-preconditions-content-and-size). Errori di autenticazione e concessione: vedere [autorizzazioni](#authentication-and-permissions). Un solo token v2 valido non stabilisce l’accesso xAPI.

### Endpoint 17: DELETE /activities/profile

**Scopo:** rimuovere il documento di metadati dell&#39;applicazione selezionato senza eliminare un&#39;attività, un modulo, un corso o un&#39;istruzione di apprendimento.

| Elemento | Regola |
| --- | --- |
| Allievo | `learner:xapi`; richiesta documento attività con ambito account. |
| Amministrazione | `admin:xapi`; richiesta documento attività con ambito account. |
| Corpo della richiesta | Solo query: nessun corpo. |
| Paginazione | Nessuno. |
| Ordinamento | Nessuno. |
| Includi | Non supportato per entrambi i ruoli; solo risposta xAPI raw/documento. |
| Gestione delle tariffe | Nessuna frequenza numerica fissa stabilita in questa posizione. Utilizzare volumi delimitati e seguire le [indicazioni sulla limitazione](#server-errors-and-throttling). |

| Parametro/intestazione | Necessario | Scopo |
| --- | --- | --- |
| `activityId` | Sì | IRI attività esatta. |
| `profileId` | Sì | UUID dall’elenco documenti/letto o dalla mappatura dell’applicazione. |
| `X-Experience-API-Version` | Sì | `1.0.3`. |
| `Authorization` | Sì | Concessione xAPI corrispondente. |
| Intestazioni condizionali | Non applicato | Prima dell’eliminazione, verificate il documento desiderato. |

**Richiesta HTTP:**

```http
DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&profileId=314accc8-88d6-4f7b-8985-819170fc0a5b
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
```

**Risposta:** `204 No Content`, incluso un no-op per un UUID valido già mancante.

**Conferma:** elencare i profili di attività e confermare che l&#39;UUID selezionato è assente. Una singola lettura può restituire un `200` vuoto dopo l&#39;eliminazione.

**Errori e avvertenze:** UUID mancante/non valido, IRI/versione non valido o elaborazione della richiesta possono restituire `400`. Non omettere `profileId` per tentare un&#39;azione di eliminazione completa. Intestazione condizionale non applicata. Segui [Controlli profilo](#profile-preconditions-content-and-size). Errori di autenticazione e concessione: vedere [autorizzazioni](#authentication-and-permissions). Un solo token v2 valido non stabilisce l’accesso xAPI.

## Informazioni

### Endpoint 18: GET /informazioni

**Scopo:** individuare la versione xAPI supportata dall&#39;LRS. Non si tratta di un test di lettura dei dettagli dell&#39;attività o di un&#39;autorizzazione token.

| Elemento | Regola |
| --- | --- |
| Allievo | Nessun dato specifico dell’Allievo o concessione Allievo richiesta per questa risposta alla versione pubblica. |
| Amministrazione | Nessun dato specifico dell&#39;amministratore o concessione di amministrazione richiesta per questa risposta alla versione pubblica. |
| Corpo della richiesta | Solo query: nessun corpo. |
| Paginazione | Nessuno. |
| Ordinamento | Nessuno. |
| Includi | Non supportato per entrambi i ruoli; solo risposta xAPI raw/documento. |
| Gestione delle tariffe | Nessuna frequenza numerica fissa stabilita in questa posizione. Utilizzare volumi delimitati e seguire le [indicazioni sulla limitazione](#server-errors-and-throttling). |

| Parametro/intestazione | Necessario | Scopo |
| --- | --- | --- |
| Parametri di query | Nessuno | Non sono necessari identificatori o filtri. |
| `X-Experience-API-Version` | No per informazioni su | L&#39;individuazione della versione non richiede di individuare prima la versione. |
| `Authorization` | No per questa risposta alla versione | Una risposta di tipo About riuscita non autorizza richieste xAPI protette. |
| `Accept` | Consigliato | `application/json`. |

**Richiesta HTTP:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/about
Accept: application/json
```

**Risposta:** `200 OK`:

```json
{
  "version": [
    "1.0.3"
  ]
}
```

`version` è una matrice di stringhe di versione xAPI supportate, non una singola stringa, UUID istruzione o versione principale API ALM. Per analizzare la risposta non è necessaria una risposta a forma di istruzione, un grafico `included` o un&#39;intestazione di versione restituita.

**Conferma:** utilizzare la versione supportata riportata per l&#39;intestazione della versione della richiesta protetta, quindi verificare la concessione xAPI effettiva tramite una lettura protetta.

**Errori e avvertenze:** errori endpoint/rete/server sono separati dall’autorizzazione dell’Allievo. Verificare l&#39;URL LRS dell&#39;account e la disponibilità del servizio utilizzando le [istruzioni per l&#39;errore del server](#server-errors-and-throttling). I filtri aggiuntivi non aggiungono risorse correlate o non espandono Informazioni su nelle informazioni sull’account o sull’attività.

## Navigazione delle risposte e supporto incluso

### Includi supporto per ogni operazione e ruolo

Le istruzioni xAPI contengono strutture proprie di tipo attore, verbo, oggetto, risultato e contesto. I profili restituiscono un documento o un elenco UUID. Non si tratta di grafici di relazione v2 e l&#39;aggiunta di `include` non consente di recuperare un corso ALM, un utente o un&#39;iscrizione con la risposta xAPI.

| Funzionamento | Gli Allievi includono | Gli amministratori includono | Famiglia di risposte corretta |
| --- | --- | --- | --- |
| POST /statements | Non supportato | Non supportato | Normalmente matrice UUID; la gestione dei record esistenti non può restituire alcun corpo. |
| PUT /statements | Non supportato | Non supportato | 204 senza corpo. |
| GET /statements | Non supportato | Non supportato | Un&#39;istruzione o una raccolta `statements` con `more` facoltativo. |
| GET /agent | Non supportato | Non supportato | Oggetto persona; matrici nome e identità. |
| GET /activities | Non supportato | Non supportato | Oggetto Activity. |
| GET /agent/profile | Non supportato | Non supportato | Documento raw o elenco UUID. |
| PUT /agent/profile | Non supportato | Non supportato | 204 senza corpo o errore. |
| POST /agent/profile | Non supportato | Non supportato | 204 senza corpo o errore. |
| DELETE /agent/profile | Non supportato | Non supportato | 204 senza corpo o errore. |
| GET /activities/profile | Non supportato | Non supportato | Documento raw o elenco UUID. |
| PUT /activities/profile | Non supportato | Non supportato | 204 senza corpo o errore. |
| POST /activities/profile | Non supportato | Non supportato | 204 senza corpo o errore. |
| DELETE /activities/profile | Non supportato | Non supportato | 204 senza corpo o errore. |
| GET /activities/state | Non supportato | Non supportato | Documento di stato non elaborato o elenco UUID corrispondente. |
| PUT /activities/state | Non supportato | Non supportato | 204 senza corpo; un UUID di stato esistente può creare conflitti. |
| POST /activities/state | Non supportato | Non supportato | 204 senza corpo dopo la scrittura di un documento. |
| DELETE /activities/state | Non supportato | Non supportato | 204 senza corpo; l&#39;ambito è diverso quando stateId viene omesso. |
| GET /informazioni | Non supportato | Non supportato | Matrice `version`. |

Per gli endpoint xAPI con una whitelist di query definita, un parametro `include` sconosciuto può restituire `400`. L&#39;assenza di una feature di inclusione non implica che la risorsa ALM corrispondente non esista. Recuperare la risorsa tramite un endpoint v2 autorizzato separatamente.

### Scopri il modulo IRI fino alla versione 2

Questo flusso di lavoro di supporto utilizza **v2**, non la base xAPI. **Allievo:** `learner:read`, per un corso accessibile. **Amministratore:** `admin:read`, per il corso account. Mantieni la stessa area del conto e verifica entrambi i contesti separatamente.

Gli ID seguenti sono illustrativi. Utilizzare gli ID restituiti per l&#39;account; non creare un&#39;iscrizione reale o una risorsa modulo concatenando questi segmenti di esempio. Il codice JSON mostrato è abbreviato con le chiavi di navigazione; i campi di risposta non correlati sono omessi.

**Passaggio 1: leggere il corso senza includere.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:70001
Accept: application/vnd.api+json
Authorization: Bearer <v2-access-token>
```

**Risposta abbreviata:**

```json
{
  "data": {
    "id": "course:70001",
    "type": "learningObject",
    "attributes": {
      "loType": "course"
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:70001_71001",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  }
}
```

Lettura di `data.id` e `data.type`. `data.attributes.loType` descrive l&#39;oggetto di apprendimento ALM. `data.relationships.instances.data` è una matrice di oggetti di concatenamento: ciascuno ha un `id` e un `type`. Si tratta di linkage, non dei dati completi dell&#39;istanza.

**Passaggio 2: includi le istanze.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:70001?include=instances
```

**Risposta abbreviata:**

```json
{
  "data": {
    "id": "course:70001",
    "type": "learningObject",
    "attributes": {
      "loType": "course"
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:70001_71001",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:70001_71001",
      "type": "learningObjectInstance",
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    }
  ]
}
```

Trovare l&#39;oggetto incluso il cui **tipo e ID corrispondono** al concatenamento per l&#39;istanza prevista. Non scegliere il primo elemento in `included` o trovare una corrispondenza solo per `id`. Leggere l&#39;istanza `relationships.loResources.data` per individuare le relative risorse del modulo.

**Passaggio 3: espandere il percorso del modulo nidificato.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:70001?include=instances.loResources
```

**Risposta abbreviata:**

```json
{
  "data": {
    "id": "course:70001",
    "type": "learningObject",
    "attributes": {
      "loType": "course"
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:70001_71001",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:70001_71001",
      "type": "learningObjectInstance",
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    },
    {
      "id": "course:70001_71001_72001_1",
      "type": "learningObjectResource",
      "attributes": {
        "resourceType": "Activity",
        "resourceSubType": "XAPI"
      },
      "relationships": {
        "resources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1_resource",
              "type": "resource"
            }
          ]
        }
      }
    }
  ]
}
```

Associa il collegamento del modulo utilizzando `(type, id)`. Per un modulo di attività xAPI, analizza gli attributi del modulo restituiti per `resourceType: Activity` e `resourceSubType: XAPI`. Leggere il relativo `relationships.resources.data`, che si collega alla risorsa effettiva. Un attributo è un valore sull&#39;oggetto; una relazione è un collegamento a un&#39;altra risorsa.

**Passaggio 4: espandere alla risorsa e copiare l&#39;IRI attività.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:70001?include=instances.loResources.resources
```

**Risposta abbreviata:**

```json
{
  "data": {
    "id": "course:70001",
    "type": "learningObject",
    "attributes": {
      "loType": "course"
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:70001_71001",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:70001_71001",
      "type": "learningObjectInstance",
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    },
    {
      "id": "course:70001_71001_72001_1",
      "type": "learningObjectResource",
      "attributes": {
        "resourceType": "Activity",
        "resourceSubType": "XAPI"
      },
      "relationships": {
        "resources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1_resource",
              "type": "resource"
            }
          ]
        }
      }
    },
    {
      "id": "course:70001_71001_72001_1_resource",
      "type": "resource",
      "attributes": {
        "contentType": "Activity",
        "location": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111"
      }
    }
  ]
}
```

Segui lo stesso `(type, id)` corrispondente dall’istanza del corso al modulo alla risorsa. Nella risorsa corrispondente, leggi **`attributes.location`** e confrontalo con l’IRI del modulo xAPI dell’autore salvato. Questo è il valore da utilizzare come attività dell&#39;istruzione di completamento `object.id` o come `activity`/`activityId` nella query xAPI pertinente. Una risorsa `id` non è un sostituto di `location`.

Un percorso di inclusione punteggiato è un percorso trasversale nella versione 2; non è un filtro xAPI. I dati correlati possono non essere disponibili o assenti a causa della configurazione della risorsa, dell&#39;account, del ruolo o della visualizzazione richiesta. L&#39;assenza di collegamento non stabilisce che un oggetto non sia mai esistito. Dati inclusi vuoti o mancanti non consentono al chiamante di utilizzare un altro token ruolo o di produrre un IRI.

### Leggere correttamente il codice JSON xAPI nativo

| Risposta | Dove leggere | Regola di identità/navigazione |
| --- | --- | --- |
| Estratto conto POST | Array UUID di primo livello | Ogni valore è un&#39;identità di istruzione. Utilizzarlo come `statementId` in una lettura autorizzata separatamente. |
| GET rendiconto singolo | Livello principale `id`, `actor`, `verb`, `object`, `result`, `context` | Nessun wrapper `data`. Leggere il valore effettivo `object.objectType` prima di interpretare `object.id`. |
| Raccolta rendiconti | `statements[]` e `more` facoltativo | Leggere ogni istruzione raw. Seguire la continuazione restituita. Non è richiesto alcun grafico v2 `links.next` o `included`. |
| Oggetto Activity | `id`, `objectType`, facoltativo `definition` | L’ID è un IRI. La definizione contiene mappe del linguaggio e dati facoltativi di interazione/estensione. |
| Oggetto agente | `objectType`, `mbox`, facoltativo `name` | IFI della cassetta postale per le istruzioni dell’Allievo; non un ID utente ALM numerico. |
| Oggetto StatementRef | `objectType: StatementRef`, `id` | L&#39;ID è un UUID dell&#39;istruzione, non un IRI dell&#39;attività. |
| Oggetto SubStatement | `objectType: SubStatement`, `actor`, `verb`, `object` | Istruzione incorporata; nessun ID record LRS autonomo separato. |
| Persona GET /agenti | `objectType: Person`, matrici come `name` e `mbox` | Informazioni combinate, non un agente con proprietà di identità scalari. |
| Elenco ID profilo | Array UUID di primo livello | Individuate e conservate l’UUID del documento dell’applicazione desiderato. |
| Documento profilo | Body plus archiviato `Content-Type`, ETag e Last-Modified quando popolato | Analizza in base a MIME e allo schema. Un 200 può essere vuoto. |
| Elenco UUID stato | Array UUID di primo livello | Utilizza l&#39;elenco Agente/Attività/Registrazione corretto e la mappatura dell&#39;applicazione; nessun join tipo/ID JSON:API. |
| Documento di stato | Corpo non elaborato più tipo di contenuto, ETag e ultima modifica se popolato | Schema definito dall&#39;applicazione. Un valore vuoto pari a 200 può indicare l&#39;assenza di un documento. I valori di identità della query non sono campi busta del corpo. |
| Informazioni | `version[]` | Solo stringhe di versione supportate. |

Per un oggetto istruzione Activity-shape senza un tipo di oggetto esplicito, utilizzare l&#39;interpretazione Activity. Per gli oggetti Agent e Group, l&#39;identità può utilizzare i campi e i membri della cassetta postale invece di un ID attività. Non tentare un join universale `(type, id)` tra questi modelli xAPI nativi: la regola `(type, id)` si applica al grafico delle relazioni v2 di supporto.

Le proprietà facoltative possono essere assenti. Non equiparare `result.success` assente con errore, `result.completion` assente con un comando per reimpostare l&#39;avanzamento o `definition` assente con un ID attività non valido. Leggere la risposta effettiva e conservare le chiavi di estensione dell&#39;applicazione sconosciute durante l&#39;archiviazione di un record completo.

## Errori e risoluzione dei problemi

Utilizzare lo stato HTTP, il tipo di contenuto della risposta, il messaggio disponibile e l&#39;operazione/ruolo chiamato. Alcuni errori sono privi di corpo e alcuni messaggi sono in testo normale. Non è necessario che ogni errore corrisponda a una matrice v2 `errors` o che abbia un codice di errore xAPI denominato universale. Redigi i valori di autorizzazione, le informazioni personali, gli URL protetti e i dettagli di diagnostica prima di condividere un errore.

Ogni condizione seguente punta a una procedura ordinata con il proprietario dell&#39;integrazione/interfaccia utente responsabile.

| Condizione | HTTP/status o messaggio disponibile | Procedura ordinata |
| --- | --- | --- |
| Autorizzazione mancante, scaduta o non approvata | &#x200B;401. Un errore di concessione può indicare `Approved scopes doesn't have permission to access this resource`. | Autenticazione e autorizzazioni [15.1](#authentication-and-permissions). |
| Versione xAPI errata o intestazione obbligatoria mancante | 400, forse corpo vuoto. | [15.2 Formato della richiesta](#headers-query-values-and-json). |
| Chiave di query sconosciuta, parametro v2 page/include/sort o filtri single-ID incompatibili | 400, forse corpo vuoto. | [15.2 Formato della richiesta](#headers-query-values-and-json). |
| Formato JSON non valido, tipo di valore errato, chiave di estensione non valida, tag di lingua, punteggio o durata | 400, forse corpo vuoto. | [15.2 Formato della richiesta](#headers-query-values-and-json). |
| Mancata corrispondenza agente o attore Allievo sconosciuto/non idoneo | 400; GET /agent può restituire `{}` in caso di errore. | [15.3 Identità/configurazione](#identity-course-and-activity-checks). |
| Attività non memorizzata per l&#39;account | 404. | [15.3 Identità/configurazione](#identity-course-and-activity-checks). |
| UUID istruzione mancante, non valido o non trovato | L&#39;input non valido può restituire 400. Un record normale non esistente può restituire 404. | [15.4 ID e duplicati](#statement-ids-duplicates-and-voiding). |
| L’ID del corpo del PUT è diverso dall’ID dell’istruzione della query oppure si verificano ID duplicati all’interno di un batch | 400. | [15.4 ID e duplicati](#statement-ids-duplicates-and-voiding). |
| UUID esistente in conflitto con l&#39;istruzione inviata | 409, in genere senza una risposta Statement compilata. | [15.4 ID e duplicati](#statement-ids-duplicates-and-voiding). |
| Metodo errato di lettura di un Allievo annullato originale o con restrizioni annullato | La lettura annullata con ID normale può restituire 404; le letture annullate con restrizioni o non valide possono restituire 400. | [15.4 Annullamento](#statement-ids-duplicates-and-voiding). |
| Il nuovo Profile PUT non ha condizioni | 400; `expected etag not found` può essere restituito. | [Precondizioni del profilo 15.5](#profile-preconditions-content-and-size). |
| Nessun profilo esistente PUT | 409; `document conflict` può essere restituito. | [Precondizioni del profilo 15.5](#profile-preconditions-content-and-size). |
| Il profilo If-Match non è aggiornato o esiste già una destinazione di sola creazione | 412; `precondition match failed` può essere restituito. | [Precondizioni del profilo 15.5](#profile-preconditions-content-and-size). |
| Il profilo UUID/JSON/tipo di contenuto non è valido o il profilo UUID di DELETE è stato omesso | 400. | [Contenuto del profilo 15.5](#profile-preconditions-content-and-size). |
| Profilo di attività di dimensioni eccessive | 403; un messaggio di rifiuto della dimensione può indicare contenuti superiori a 1 MB. Confermare il limite effettivo applicabile al conto anziché trattare tale formulazione come soglia universale. | [Dimensione profilo 15,5](#profile-preconditions-content-and-size). |
| Errore di elaborazione del server | 500 o un altro errore del servizio. | [15.6 Errori del server](#server-errors-and-throttling). |
| Limitazione richiesta, se restituito | 429; seguire Retry-After quando viene fornito. | [15.6 Limitazione della velocità](#server-errors-and-throttling). |
| Dichiarazione archiviata ma modulo/corso non completato | Può essere un successo HTTP, non una busta di errore. | [15.3 Identità/configurazione](#identity-course-and-activity-checks). |
| State PUT riutilizza un UUID esistente | 409; è possibile restituire il testo di un documento esistente. | [Risoluzione dei problemi relativi allo stato](#state-errors-and-troubleshooting); utilizza POST per un aggiornamento di documenti noti. |
| La query relativa a identità di stato, UUID, corpo, MIME o elenco non è valida | 400, spesso vuoti. | [Risoluzione dei problemi relativi allo stato](#state-errors-and-troubleshooting); nessuna impostazione dell&#39;interfaccia utente corregge gli errori di formato. |
| State DELETE omette o svuota stateId | È possibile che si verifichi un&#39;eliminazione della raccolta, non un nuovo tentativo di documento singolo. | Conferma l&#39;ambito e l&#39;approvazione previsti in [State DELETE](#endpoint-9-delete-activitiesstate) prima dell&#39;invio. |
| Risultato vuoto riuscito | La query dell&#39;istruzione può avere `statements: []`; gli elenchi profilo/stato possono essere `[]`; un singolo documento mancante può essere un 200 vuoto; il DELETE di un UUID mancante può essere 204. | Prima di applicare una procedura di errore, controllare le forme delle risposte previste. |

Un errore di autorizzazione abbreviato, con diagnostica sensibile omessa, può essere simile al seguente:

```json
{
  "status": "UNAUTHORIZED",
  "title": "Execution Error",
  "source": {
    "info": "Approved scopes doesn't have permission to access this resource"
  }
}
```

`status` descrive il risultato dell&#39;autorizzazione, `title` descrive la risposta e `source.info` spiega l&#39;errore di concessione. Non copiare o condividere un token o un URL di diagnostica dalla risposta completa.

### Autenticazione e autorizzazioni

**Proprietario:** sviluppatore integrazione per la gestione di richieste/token; Amministratore integrazione per le autorizzazioni dell&#39;applicazione. Un Autore non può riparare una concessione OAuth modificando un modulo.

1. Conferma che la richiesta utilizza l’URL LRS regionale corretto e un token di connessione corrente, senza spazi vuoti o credenziali di account alternativo accidentali.
2. Conferma che il ruolo di token effettivo è l’Allievo o l’Amministratore previsto. Un selettore di ruolo o un ruolo dell’interfaccia utente di amministrazione non è la prova di un ambito xAPI concesso.
3. **Interfaccia utente amministratore integrazione:** apri **Applicazioni**, seleziona l’integrazione e controlla l’autorizzazione xAPI di lettura/scrittura specifica del ruolo. Non sostituire una concessione solo v2.
4. Completare il flusso di autorizzazione approvato per `learner:xapi` o `admin:xapi`; ottenere e verificare le credenziali appropriate. Non presumere che un aggiornamento aggiunga una concessione mancante.
5. Riprovare una piccola GET protetta prima di inviare un completamento o scrivere un documento. Se l’operazione non riesce, condividi solo un messaggio/stato redatto e l’operazione/ruolo con il proprietario del supporto.

### Intestazioni, valori di query e JSON

**Proprietario:** sviluppatore integrazione. Non esiste un’impostazione dell’interfaccia utente per Amministratori o Autori che corregga il formato JSON errato, una query codificata in modo errato, un’intestazione di versione errata o un tipo di valore non valido.

1. Associa il metodo HTTP, il percorso xAPI, l&#39;intestazione della versione richiesta e la famiglia di corpo alla tabella dell&#39;endpoint. Mantenere le intestazioni standard negli esempi di GET abbreviati.
2. Rimuovere le chiavi di query sconosciute, incluse le versioni 2 `page[...]`, `sort`, `ids` e `include`. Per un singolo ID istruzione, rimuovere i filtri di raccolta e non fornire ID normali e annullati.
3. Verifica che il codice JSON dell’agente sia codificato con URL una volta. Confrontare UUID, data-ora, limiti di pagina positivi e valori booleani con la tabella dei parametri.
4. Convalida la sintassi JSON e i tipi di valore: `object` anziché un inviluppo creato; completamento/successo booleano; punteggi numerici; matrici per matrici; valori di mapping del linguaggio come stringhe. Omettere valori facoltativi sconosciuti invece di inserire valori Null nei campi Istruzione ordinaria.
5. Controlla i limiti del punteggio e l&#39;intervallo ridimensionato; utilizza una durata ISO trascorsa, ad esempio `PT12M30S`; utilizza IRI completi per le chiavi di estensione e il tipo di valore JSON previsto.
6. Riprovare solo la richiesta corretta. Se una scrittura potrebbe essere già stata accettata, verificane l&#39;UUID originale prima di inviarla di nuovo.

### Controlli identità, corso e attività

**Proprietari:** Amministratore per Allievi registrati e iscrizione; Autore per IRI modulo e pubblicazione; Sviluppatore integrazione per identità richieste corrispondenti.

1. **Interfaccia utente amministratore > Utenti > Interni/Esterni:** confermare che la cassetta postale appartiene all&#39;Allievo idoneo registrato previsto in questo account. Non utilizzare un&#39;e-mail di prova non correlata o un utente di un altro account.
2. Confronta la cassetta postale con il titolare effettivo del token per una chiamata dell’Allievo. Controlla anche le identità dell&#39;agente nelle posizioni facoltative di istruttore/team/oggetto; l&#39;aggiunta di contesto non ignora la convalida dell&#39;identità.
3. **Interfaccia utente autore > corso > Modulo attività:** confermare l&#39;IRI del modulo xAPI, il tipo di modulo xAPI e la pubblicazione salvati. Copia l’IRI esattamente anziché utilizzare un ID di risorsa composito o l’URL di avvio esterno senza verificarlo.
4. **Flusso di lavoro di iscrizione/corso amministratore:** verificare l’iscrizione prevista dell’Allievo e l’istanza del corso, soprattutto quando sono coinvolte più istanze o corsi ricorrenti. UUID registrazione non è un selettore di istanza automatico. Quando l’Allievo ha un’iscrizione primaria e un’iscrizione aggiuntiva, invia l’estensione `courseInstanceId`. Consulta [6.11 Allievi con più di un’iscrizione in un corso](#learners-with-more-than-one-enrollment-in-a-course).
5. Leggi la dichiarazione memorizzata, confronta il suo attore/IRI/risultato, quindi controlla il modulo e gli altri requisiti di completamento del corso. Un record LRS valido può rimanere un record informativo se il mapping ALM non viene risolto.
6. Per l&#39;Attività GET 404, confermare che un&#39;Attività rilevante è stata effettivamente registrata in questo account. La sola pubblicazione del modulo non è una prova dell&#39;esistenza del dettaglio Attività LRS.
7. Per segnalare differenze, chiedere all’Amministratore di confrontare il report di attività xAPI e la trascrizione dell’Allievo per il periodo corretto. Prima di modificare le impostazioni Autore, verificate i valori forniti per i valori Ridimensionato/Raw/Max.

### ID rendiconto, duplicati e annullamento

**Proprietario:** sviluppatore integrazione; amministratore/proprietario supporto solo per il flusso di lavoro di correzione dell&#39;avanzamento ALM approvato separatamente. Nessuna impostazione dell&#39;interfaccia utente che corregge un UUID istruzione non valido o riutilizzato.

1. Recuperare l&#39;UUID previsto dalla risposta originale di POST, da un rendiconto recuperato in precedenza o dal giornale di registrazione eventi originale. Non creare il report da un ID corso, utente o iscrizione.
2. Per PUT, confrontare un corpo facoltativo `id` con la query `statementId`. Per un batch, rimuovi gli ID duplicati all&#39;interno di quella richiesta.
3. Se esiste già un UUID di evento, recuperate l’originale autorizzato e confrontate l’evento desiderato. Non utilizzare PUT per modificare l&#39;evento archiviato e non riprovare lo stesso evento con un nuovo UUID al solo scopo di evitare un conflitto.
4. Dopo un timeout ambiguo, un batch misto o una risposta di 204 POST, verifica ogni UUID originale previsto prima di decidere cosa deve essere inviato di nuovo.
5. Per un originale annullato, distinguete il suo UUID dal nuovo UUID dichiarazione di annullamento. Non richiederlo con il filtro `statementId` normale. Il recupero annullato dall’amministratore utilizza `voidedStatementId`. Le letture dell’Allievo che utilizza tale filtro sono limitate.
6. **Interfaccia utente amministratore/autore:** l&#39;impostazione di nessun modulo annulla un&#39;istruzione o modifica l&#39;UUID. Se l&#39;avanzamento di ALM richiede una correzione, coordina il flusso di lavoro amministrativo supportato separatamente; l&#39;annullamento di un record non annulla gli effetti di apprendimento già elaborati.

### Prerequisiti del profilo, contenuto e dimensioni

**Proprietario:** sviluppatore dell&#39;integrazione per identità del documento, schema, contenuto e concorrenza; Amministratore dell&#39;integrazione per concessioni di accesso; supporto ALM per il limite di dimensione del servizio applicabile. Questi documenti non sono impostazioni del corso di creazione.

1. Ottieni l&#39;UUID dall&#39;elenco dei profili previsti o dalla mappatura dell&#39;applicazione. La distingua da ogni altro documento indipendente Agente/Attività. Confermare il contesto e l&#39;autorizzazione dell&#39;agente/attività prima di aggiornare o eliminare.
2. Per la creazione, invia un nuovo UUID con `If-None-Match: *`. Per un PUT di documenti esistenti, GET il documento corrente e copia il suo ETag tra virgolette esatte in `If-Match`.
3. Il 409/412, rileggete il documento e riconciliate le modifiche previste. Non scartare la precondizione semplicemente per forzare una sovrascrittura. POST e DELETE non applicano la condizione annunciata, quindi utilizzare un PUT protetto, se appropriato.
4. Usa `Content-Type: application/json` esatto per un&#39;unione di oggetti JSON. Non passare involontariamente da JSON ad altri tipi di contenuto. Consente di includere tutto il contenuto dell&#39;oggetto o della matrice nidificati desiderato quando si sostituisce quella chiave di primo livello.
5. Per un profilo di attività di grandi dimensioni, rimuovere contenuti superflui o dividere la progettazione dell&#39;applicazione in documenti adeguatamente indipendenti con UUID distinti. Chiedere al supporto ALM di confermare il limite dell&#39;account; un campo dell&#39;interfaccia utente Amministratore/Autore non sostituisce un rifiuto delle dimensioni del payload del servizio.
6. Per un GET vuoto che ha esito positivo, gestisce un documento mancante anziché analizzare un corpo JSON inesistente. Per DELETE, mantieni l&#39;UUID richiesto e conferma la rimozione tramite l&#39;elenco.
7. **Interfaccia utente amministratore integrazione:** controllare le autorizzazioni delle applicazioni solo se l&#39;errore è un problema di autorizzazione/concessione. Non considerare una modifica del token come rimedio per un JSON non valido o un ETag non aggiornato.

### Errori del server e limitazione

**Proprietario:** sviluppatore dell&#39;integrazione per la disciplina dei tentativi; Amministratore dell&#39;integrazione per il coordinamento del supporto; supporto ALM per domande relative a errori persistenti del servizio o limiti dell&#39;account. Non esiste alcuna correzione dell’interfaccia utente per gli autori per un errore del server.

1. Registra lo stato HTTP, l’operazione, l’ora e qualsiasi identificatore di correlazione sicuro; redigi token, record personali e URL di diagnostica protetti.
2. Se una risposta sulla frequenza include Riprova dopo, rispettarla. In caso contrario, utilizzate un backoff delimitato e riducete il volume delle richieste parallele anziché ripeterlo immediatamente.
3. Riprovare a leggere quando appropriato. In caso di scrittura, prima leggi/controlla l’UUID originale o lo stato del documento per evitare di creare un altro evento di apprendimento o di applicare una durata due volte.
4. Mantieni lo stesso UUID di evento e il payload previsto per un nuovo tentativo giustificato. Non riprovare 400, 409 o 412 come se si trattasse di errori temporanei del server.
5. Se gli errori persistono, chiedere all&#39;Amministratore dell&#39;integrazione di coordinarsi con il supporto ALM. Specificare l&#39;operazione/ruolo/stato e i fatti di configurazione pertinenti, non le credenziali.

## Flussi di lavoro comuni e controlli di avvio

### Completa un modulo, quindi recupera e segnala il record

1. L’Amministratore dell’integrazione approva la concessione xAPI specifica del ruolo, l’Autore pubblica il modulo xAPI e l’Amministratore iscrive l’Allievo che effettua il test.
2. Scopri l’IRI esatto del modulo corrente e la cassetta postale dell’Allievo registrata utilizzando il flusso di lavoro di configurazione/lettura autorizzato.
3. Crea un POST per l’esempio di completamento una volta, con i tuoi valori reali. Mantieni l’UUID dell’evento restituito.
4. GET l&#39;istruzione esatta e conferma il risultato di input più i metadati di archiviazione generati.
5. Conferma i risultati del modulo e i requisiti del corso rimanenti, quindi genera il report di attività xAPI per l’Amministratore.
6. Archivia il documento in base all’informativa sulla privacy e sulla conservazione dei dati.

### Registrare un&#39;interazione più ricca a livello di domanda

Utilizzare un IRI attività separato per una domanda distinta. L&#39;identificatore della domanda e gli ID delle opzioni locali seguenti sono definiti dal provider di attività; nessun endpoint ALM li emette automaticamente. Non sostituire l’intero IRI del modulo con un IRI di domanda e presumere che il completamento del modulo sarà ancora mappato.

**Metodo e percorso:** `POST https://captivateprimelrs.adobe.com/api/xapi/statements`. **Autorizzazione:** Allievo `learner:xapi` con la cassetta postale del chiamante o Amministratore `admin:xapi` con un agente account idoneo. **Prerequisiti:** autorizzazione xAPI approvata, agente registrato e schema di domande/risposte concordato. Sostituisci l’UUID dell’evento, la cassetta postale, l’IRI della domanda, le opzioni e il timestamp.

**JSON pronto per l&#39;operazione Incolla:**

```json
{
  "id": "6f7cf43d-2907-4f77-a6e8-bc7b4fab2e44",
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/answered",
    "display": {
      "en-US": "answered"
    }
  },
  "object": {
    "id": "https://example.com/xapi/activities/safety-check-question-1",
    "objectType": "Activity",
    "definition": {
      "name": {
        "en-US": "Safety check"
      },
      "type": "http://adlnet.gov/expapi/activities/cmi.interaction",
      "interactionType": "choice",
      "correctResponsesPattern": [
        "stop"
      ],
      "choices": [
        {
          "id": "stop",
          "description": {
            "en-US": "Stop and complete the safety check"
          }
        },
        {
          "id": "continue",
          "description": {
            "en-US": "Continue without checking"
          }
        }
      ]
    }
  },
  "result": {
    "response": "stop",
    "success": true,
    "duration": "PT8S"
  },
  "timestamp": "2026-01-15T10:20:00.000Z"
}
```

`answered` identifica l&#39;azione; `definition.type` identifica un&#39;attività di interazione; `interactionType: choice` seleziona il formato di scelta; `correctResponsesPattern` elenca le stringhe di risposta locale corrette; `choices` definisce l&#39;opzione `id` e la mappa della lingua `description`; `result.response: stop` è l&#39;ID locale selezionato. `success: true` descrive il risultato della risposta e `duration: PT8S` è di otto secondi. Nessuno di questi ID opzione è un UUID istruzione o un ID utente ALM.

**Conferma:** mantieni il nuovo UUID e GET il record esatto. Controllare la risposta e la definizione di interazione scelta. Si tratta di un record di apprendimento dettagliato, non di una richiesta di creazione di un corso o della garanzia che ALM crei le corrispondenti colonne di domande a quiz/report.

### Aggiungere metadati personalizzati senza inventare un’istruzione di correzione

1. Riutilizza il progetto di completamento espanso per un evento reale; scegli solo le proprietà pertinenti.
2. Metadati contenuto in `object.definition.extensions`, circostanze in `context.extensions` e metriche dei risultati in `result.extensions`.
3. Usa chiavi IRI approvate e forme documentate e stabili di valori JSON. Preferisci i campi risultato/contesto standard quando esprimono già il significato.
4. Confermare le chiavi e i valori memorizzati esatti con GET istruzioni. Utilizza la logica di reporting a valle per le metriche personalizzate anziché presupporre che ALM esponga ogni chiave come colonna di filtro, punteggio, abilità o trascrizione.

### Gestisci profili applicazione

1. Scegli l&#39;agente o la famiglia di profili di attività appropriata. Non utilizzare come endpoint di impostazioni utente/corso ALM non documentato.
2. Genera un UUID profilo indipendente per un documento; mantieni la mappatura nell’applicazione.
3. Creazione con PUT e `If-None-Match: *`; GET e mantenimento del tag ET corrente.
4. Per un aggiornamento, utilizza PUT con l&#39;esatto `If-Match` corrente e le chiavi JSON previste. Eseguire la quadratura di oggetti/array nidificati prima di sostituire la relativa chiave di primo livello.
5. GET per confermare il nuovo contenuto e ETag. Utilizzare POST solo se l&#39;applicazione accetta intenzionalmente l&#39;unione non protetta.
6. Elimina solo l’UUID previsto, quindi controlla l’elenco dei profili pertinente.

### Annullare un record di apprendimento errato senza presupporre un ripristino dell’avanzamento

Un record annullato invalida un record di apprendimento precedente; non è un ripristino del modulo ALM. Utilizzalo solo in un flusso di lavoro di correzione approvato. Un&#39;istruzione non può annullare se stessa o annullare un&#39;istruzione che è a sua volta un&#39;istruzione di annullamento. I controlli sulla proprietà degli Allievi sono ancora applicabili.

**Metodo e percorso:** `POST https://captivateprimelrs.adobe.com/api/xapi/statements`. **Autorizzazione:** `learner:xapi` per una correzione autorizzata del record chiamante o `admin:xapi` per una correzione account autorizzata. **Prerequisiti:** recuperare l&#39;originale tramite un GET di rendiconto autorizzato, confermarne l&#39;UUID e la proprietà reali e concordare il processo di correzione dell&#39;avanzamento ALM separato, se necessario. Sostituire entrambi gli UUID: il primo livello `id` è fresco; `object.id` è l&#39;UUID del record originale.

**JSON pronto per l&#39;operazione Incolla:**

```json
{
  "id": "07d5420b-22cb-4d55-9d42-a8b6d5ff3f42",
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/voided",
    "display": {
      "en-US": "voided"
    }
  },
  "object": {
    "objectType": "StatementRef",
    "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16"
  }
}
```

Azione: ADL `voided`. L&#39;oggetto è un `StatementRef`: il relativo `id` è l&#39;UUID di destinazione esistente, non l&#39;IRI del modulo. Il nuovo UUID di primo livello identifica il record di correzione.

**Conferma:** conserva il nuovo UUID e legge il record di annullamento. Per un controllo di amministratore autorizzato dell’originale, utilizza:

```http
GET https://captivateprimelrs.adobe.com/api/xapi/statements?voidedStatementId=2b5581fa-413c-4f11-8ad8-fa604c408d16
```

Non utilizzare quella lettura annullata in stile amministratore come chiamata senza restrizioni dell’Allievo. Non presumere che lo svuotamento annulli i punteggi ALM, il tempo di apprendimento, il completamento, i distintivi o altri effetti elaborati. Coordina eventuali correzioni di avanzamento richieste con l’Amministratore utilizzando il flusso di lavoro supportato separatamente.

### Avvia elenco di controllo

- Verifica l’area esatta dell’account, l’URL LRS, la versione xAPI e le autorizzazioni effettive di Allievo/Amministratore.
- Verifica ogni ruolo separatamente; non dedurre la visibilità dell’Allievo da una risposta dell’Amministratore.
- Verifica l’IRI del modulo salvato, la cassetta postale dell’Allievo, l’iscrizione e l’istanza del corso prevista.
- Per i corsi che consentono più iscrizioni, invia l’estensione numerica `courseInstanceId` e conferma il risultato nell’iscrizione dell’istanza desiderata.
- Mantieni gli UUID degli eventi per i tentativi e la riconciliazione; tieni distinti gli UUID dei profili per i documenti indipendenti.
- Usa semantica di punteggio reale: completamento in confronto a successo, limiti non definiti in base a soglia di superamento, punteggio ridimensionato fornito in base a ipotesi derivate.
- Convalida JSON, codifica delle query, mappe del linguaggio, stringhe di durata e forme chiave/valore dell&#39;estensione.
- Conferma il risultato sia nel record Estratto conto esatto che nel flusso di lavoro del modulo/corso ALM pertinente.
- Verificare la gestione di corpi vuoti, 204, elenchi vuoti, conflitti, ETag obsoleti e qualsiasi continuazione restituita.
- Mantenere i batch e i volumi delle richieste limitati; confermare le informazioni sulle dimensioni e la velocità del servizio applicabili.
- Riduzione al minimo dei dati riservati in record, profili, allegati, registri e richieste di supporto.

### Salvare e riprendere un documento sullo stato dell&#39;applicazione

1. Utilizza l&#39;agente approvato, l&#39;IRI dell&#39;attività assoluto, la registrazione facoltativa e il mapping UUID dello stato distinto.
2. Crea lo stato JSON iniziale con PUT; GET lo stesso contesto/UUID e verifica il corpo.
3. Prima di riprendere un’esperienza esterna, fai clic sul documento salvato e consenti all’applicazione di interpretare resumePosition e le risposte GET.
4. Utilizzare POST per le modifiche, inclusi gli oggetti/array nidificati completi quando devono essere mantenuti. per confermare i valori GET.
5. Conservare i dati in base ai criteri dell&#39;applicazione. Utilizzare un DELETE di un documento o di raccolta solo dopo l&#39;approvazione esplicita per l&#39;ambito.

Lo spazio di archiviazione dello stato è indipendente dal completamento dell’apprendimento. Mantieni il flusso di lavoro dei rendiconti per i livelli/completamento e il flusso di lavoro dello stato per i dati salvati dell’applicazione. Consulta le [istruzioni complete sullo stato](#state).

## Domande frequenti

**La pubblicazione di un verbo completato completa un corso ALM?**
N. Utilizza l’IRI del modulo mappato previsto, l’Allievo registrato, l’iscrizione/l’istanza del corso e il risultato appropriato. I risultati del modulo e i requisiti di completamento del corso sono diversi. Una dichiarazione informativa archiviata non stabilisce il completamento del corso.

**Perché un&#39;istruzione di completamento è riuscita ma il modulo non è stato aggiornato per un Allievo con due iscrizioni?**
ALM non è riuscito a scegliere un’istanza del corso. Quando un Allievo ha un’iscrizione primaria e un’iscrizione aggiuntiva al corso, ALM non ne sceglie una per te: memorizza l’istruzione e lascia invariati i risultati del modulo. Inviare l&#39;estensione numerica `courseInstanceId` in `object.definition.extensions`. Consulta [Allievi con più di un’iscrizione a un corso](#learners-with-more-than-one-enrollment-in-a-course).

**È possibile aggiungere `attributes` o un oggetto `extensions` di primo livello?**
Non utilizzare una busta v2 `attributes` o inventare una posizione di estensione personalizzata di primo livello. Utilizzare le proprietà dell&#39;istruzione nativa e `object.definition.extensions`, `result.extensions` o `context.extensions`.

**`min: 30` imposta 30 come valore minimo?**
N. È il limite inferiore del punteggio raw. Indicare il risultato effettivo di esito positivo/negativo tramite `result.success` e mantenere il punteggio coerente con i criteri della piattaforma esterna.

**Viene calcolato automaticamente 0,77 da raw 70?**
N. È il punteggio normalizzato fornito. Per una percentuale ordinaria rappresenta il 77%. Conservarlo solo quando corrisponde ai criteri di punteggio del provider; utilizzare 0,70 se il risultato desiderato è semplicemente il 70%.

**È possibile escludere la durata, il contesto o la definizione dell&#39;attività?**
Sì, quando tali proprietà facoltative non sono pertinenti. Mantieni validi l’attore, il verbo o l’oggetto principale e il risultato appropriato per il flusso di lavoro del modulo. Non sostituire i Null o i valori falsi per le proprietà sconosciute. L’aggiunta di durata può influire sul tempo di apprendimento accumulato nel modulo.

**I campi di avanzamento o abilità personalizzati modificano l&#39;avanzamento ALM o assegnano un&#39;abilità?**
Non solo perché una chiave è denominata progresso o abilità. Le estensioni personalizzate sono dati descrittivi a meno che non si applichi un&#39;istruzione ALM configurata e supportata in modo esplicito. Non indovinare un IRI di estensione riservata o utilizzarlo per ignorare l&#39;iscrizione o le autorizzazioni.

**Un IRI attività è uguale all&#39;URL di avvio o all&#39;ID del corso ALM?**
Non necessariamente. Copia l’IRI del modulo salvato, confrontalo con la posizione della risorsa v2 corretta e mantienilo esattamente. Un URL di avvio, un ID corso e un ID risorsa composto hanno scopi diversi.

**Dove si ottengono gli ID di agente, verbo, istruzione, profilo e registrazione?**
Utilizzare [la tabella di identificatore](#where-each-identifier-comes-from). L&#39;identità dell&#39;agente proviene dalla cassetta postale registrata, l&#39;identità del verbo dal vocabolario concordato, gli ID istruzione dalla creazione/recupero e gli UUID profilo/registrazione dal flusso di lavoro applicazione/record corrispondente. Non tutti gli identificatori hanno un endpoint di emissione ALM.

**È possibile utilizzare l’accesso come Amministratore per leggere o modificare ogni risorsa Allievo?**
Non pensarlo. Ogni operazione ha il proprio limite e le concessioni OAuth sono separate dai ruoli dell&#39;account. I profili di agente, i profili di attività e le istruzioni hanno regole di identità diverse. Utilizzare la tabella dei ruoli per operazione e verificare il flusso di lavoro esatto.

**Perché il funzionamento del GET di istruzioni non riesce?**
Informazioni sulla funzionalità di versione dei report. Non verifica la concessione xAPI richiesta dalle richieste protette. Prima di provare le scritture, controlla le autorizzazioni dell’applicazione e il token del ruolo approvato.

**Profile PUT e POST funzionano come le API di sostituzione e unione generiche?**
Utilizza il comportamento ALM documentato: l&#39;esatto `application/json` esegue un&#39;unione di primo livello poco profonda per entrambi. PUT supporta la condizione richiesta per la creazione o l&#39;aggiornamento protetto; POST non applica la condizione ETag fornita. Altri tipi MIME utilizzano il comportamento di sostituzione non elaborato.

**Perché il mio UUID del profilo manca ma il GET ha restituito 200?**
Un singolo profilo mancante può restituire un corpo vuoto. Utilizzare la forma di risposta elenco/documento e non analizzare in modo cieco il contenuto vuoto. Il DELETE di un UUID valido mancante può essere un no-op 204.

**È possibile aggiungere include a xAPI o mantenerne altri come cursore di sincronizzazione?**
In questa sezione non viene fornita alcuna funzione di inclusione delle risorse correlate v2. `more` è una continuazione basata su offset, non un checkpoint di sincronizzazione durevole. Utilizzare il flusso di lavoro di individuazione v2 separato per le risorse ALM correlate.

**L&#39;annullamento annulla il completamento di un modulo o il download di un certificato?**
N. L’annullamento riguarda il record di apprendimento. Un allegato o StatementRef non è un badge ALM emesso automaticamente, un&#39;asserzione eseguita i baking o un download di certificati. Utilizzare il flusso di lavoro ALM approvato appropriato per tali risultati.

**Dove può l&#39;amministratore scaricare il report?**
Apri **Report > Report Excel > Report di attività xAPI**. Gli Amministratori di integrazione possono anche utilizzare il flusso di lavoro di report FTP/Box xAPI supportato per la pianificazione a valle.

**Lo stato è necessario per completare un modulo xAPI ALM?**
N. State memorizza i dati dell&#39;applicazione, ad esempio segnalibri e risposte. Il flusso di lavoro di completamento utilizza il modulo mappato Risultato della dichiarazione e requisiti del corso.

**Come si aggiorna un documento di stato quando PUT restituisce 409?**
Usa POST per il documento con lo stato noto dopo averne verificato l’UUID e il mapping delle identità. PUT crea un nuovo documento e non diventa un aggiornamento quando viene fornita un&#39;intestazione ETag. Non scegliete un nuovo UUID solo per evitare conflitti, se intendete aggiornare lo stato salvato esistente.

**È possibile utilizzare un segnalibro come ID di stato o riutilizzare un UUID per ogni tentativo?**
Le richieste dello stato ALM richiedono un UUID. Genera un UUID distinto per ogni documento indipendente e mantieni la mappatura Attività/Agente/Registrazione. La registrazione è un filtro a elenco; non garantisce che una singola lettura UUID verifichi tale associazione.

**Un DELETE di stato senza stateId non implica che non si verificherà nulla?**
N. Omettendo o svuotando stateId viene selezionata l&#39;eliminazione della raccolta per l&#39;agente/attività, facoltativamente limitata dalla registrazione. Confermare prima l&#39;elenco corrispondente e l&#39;approvazione dell&#39;eliminazione esplicita. Omettendo la registrazione, la raccolta viene estesa a tutte le registrazioni.

## Risorse aggiuntive

- [Configurazione e rapporti xAPI ALM](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/xapi).
- [Concetti di stato e profilo di attività](https://xapi.com/blog/deep-dive-state-activity/), con le regole di aggiornamento/UUID dello stato specifiche di ALM illustrate in questa guida.
- [Manuale per sviluppatori ALM](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual), per la registrazione delle applicazioni e la famiglia di API v2 separata.
- [xAPI.com](https://xapi.com/) e [Panoramica sviluppatori](https://xapi.com/developer-overview/).
- [Istruzioni 101](https://xapi.com/statements-101/).
- [Definizioni attività](https://xapi.com/deep-dive-activity/).
- [Oggetti istruzione](https://xapi.com/blog/deep-dive-object/).
- [Campi risultato](https://xapi.com/blog/deep-dive-result/).
- [Campi contesto](https://xapi.com/blog/deep-dive-context/).
- [Progettazione estensioni](https://xapi.com/blog/deep-dive-extensions/).
- [Metadati allegati](https://xapi.com/blog/deep-dive-attachments/).
- [Specifica xAPI ADL](https://github.com/adlnet/xAPI-Spec), per la specifica di dati e comunicazioni xAPI 1.0.3 applicabile.
- Riferimenti alle API xAPI regionali: [US](https://learningmanager.adobe.com/docs/primeapi/xapi/), [EU](https://learningmanagereu.adobe.com/docs/primeapi/xapi/), [APAC](https://learningmanagerapac.adobe.com/docs/primeapi/xapi/), [France](https://learningmanagerfr.adobe.com/docs/primeapi/xapi/).
