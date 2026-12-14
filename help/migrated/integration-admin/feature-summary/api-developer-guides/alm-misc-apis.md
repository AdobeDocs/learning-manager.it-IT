---
title: API varie di Adobe Learning Manager - Guida per gli sviluppatori
description: Collega strumenti di ricerca, annunci, filtri dei dati, creazione di rapporti sulle risorse formative e importazione in blocco con le tue applicazioni.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: misc
endpoint_count: 18
http_methods:
  - GET
  - POST
source-git-commit: d532865971673541bf5dc2d36bc0307bd01e1f9b
workflow-type: tm+mt
source-wordcount: '11455'
ht-degree: 3%
---

# API varie di Adobe Learning Manager - Guida per gli sviluppatori

**URL della richiesta regionale:** Gli esempi di richiesta in questa guida utilizzano l&#39;area geografica degli Stati Uniti. Conferma l’area geografica dell’account e utilizza gli URL di richiesta internazionali corrispondenti. Gli esempi sono stati testati in un conto di regione USA e non sono stati testati separatamente nelle altre regioni.

**Risposte e limiti applicabili a ogni operazione in questa guida**

- **Formato errore.** Una risposta di errore API contiene lo stato HTTP, un `title` in inglese e un messaggio `source.info` con i dettagli. Un campo `code` viene restituito solo per gli errori &quot;l&#39;oggetto non esiste&quot;. Corrispondenza sullo stato e `title`.
- **Errori imprevisti.** Un errore imprevisto sul lato server restituisce HTTP 400 con il titolo `Generic Error. Check your input.`
- **Token di accesso rifiutato.** Una richiesta con token di accesso non valido, scaduto o con ambito insufficiente viene rifiutata dal servizio di autorizzazione con HTTP 401 e il titolo `Execution Error` prima che raggiunga l&#39;API.
- **Troppe richieste.** Le frequenze di richiesta mostrate nel riferimento API sono etichette informative. La tariffa applicata è configurata da Adobe Learning Manager e può variare a seconda dell’account, dell’applicazione o dell’utente. Le operazioni che non dispongono di una tariffa propria possono condividere un budget di richiesta per ogni utente e metodo HTTP. Una richiesta oltre il limite è stata rifiutata con HTTP 429 e il corpo `{"message":"429 Too many requests"}`, che non segue il formato di errore precedente. La risposta include `Retry-After` (il numero di secondi di attesa), `x-rate-limit` (la frequenza configurata) e `x-burst` (la frammentazione configurata). Attendere `Retry-After`, quindi riprovare più lentamente e con una concorrenza minore.

Con le API di Adobe Learning Manager Misc puoi utilizzare il discovery dell’apprendimento e utili strumenti per i flussi di lavoro nelle tue applicazioni. Aiuta gli Allievi a trovare il contenuto giusto con ricerche e suggerimenti, mostrare annunci tempestivi, creare menu di filtro, registrare i download delle risorse formative ed eseguire le attività di importazione in blocco supportate.

Questa guida spiega le 18 diverse operazioni API, tra cui l’accesso per Allievi e Amministratori, gli esempi di richieste, il paging, le include, i requisiti di configurazione e la risoluzione dei problemi. Utilizzare la matrice dei ruoli nella sezione [Riferimento rapido e matrice dei ruoli](#quick-reference-and-role-matrix) per scegliere l&#39;accesso necessario per ogni attività.

**Prima di iniziare:** registrare l&#39;applicazione e ottenere un token di accesso con gli ambiti elencati per ogni operazione. Aggiornamenti del completamento dei test, report di download delle risorse formative e importazione in blocco vengono eseguiti in un account di prova prima di utilizzarli con i dati attivi dell’Allievo o dell’account.

[Apri il riferimento API Swagger per l’area dell’account](#test-in-the-swagger-api-reference).

## Sommario

1. [Ambito e mappa delle risorse](#scope-and-resource-map)
2. [Riferimento rapido e matrice dei ruoli](#quick-reference-and-role-matrix)
3. [Dipendenze di impostazione dell’amministratore, dell’autore e dell’integrazione](#admin-author-and-integration-setup-dependencies)
4. [Autenticazione, aree geografiche e sicurezza in scrittura](#authentication-regions-and-write-safety)
5. [Convenzioni, impaginazione, ordinamento e limiti](#conventions-pagination-sorting-and-limits)
6. [Riferimento a campo risorsa e relazione](#resource-field-and-relationship-reference)
7. [Endpoint 1: GET /account](#endpoint-1)
8. [Endpoint 2: GET /go](#endpoint-2)
9. [Endpoint 3: POST /jobAid/{jobAidId}/jobAidDownloaded](#endpoint-3)
10. [Endpoint 4: POST /learningObjects/{loId}/instance/{loInstanceId}/refreshCompletion](#endpoint-4)
11. [Endpoint 5: GET /announcements](#endpoint-5)
12. [Endpoint 6: GET /announcements/{id}](#endpoint-6)
13. [Endpoint 7: GET /data](#endpoint-7)
14. [Endpoint 8: GET /data/filters](#endpoint-8)
15. [Endpoint 9: GET /search](#endpoint-9)
16. [Endpoint 10: POST /search/query](#endpoint-10)
17. [Endpoint 11: GET /ricerca/suggerimenti](#endpoint-11)
18. [Endpoint 12: GET /social/search](#endpoint-12)
19. [Endpoint 13: GET /uploadInfo](#endpoint-13)
20. [Endpoint 14: GET /uploadSignature](#endpoint-14)
21. [Endpoint 15: GET /elthor/check](#endpoint-15)
22. [Endpoint 16: GET /bulkimport/cansync](#endpoint-16)
23. [Endpoint 17: GET /bulkimport/runStatus](#endpoint-17)
24. [Endpoint 18: POST /bulkimport/startrun](#endpoint-18)
25. [Risoluzione degli errori](#troubleshoot-errors)
26. [Note importanti sull’utilizzo](#important-usage-notes)
27. [Creare flussi di lavoro comuni](#build-common-workflows)
28. [Risoluzione dei problemi e preparazione per l’avvio](#resolve-issues-and-prepare-for-launch)
29. [Domande frequenti](#faq)
30. [Risorse aggiuntive](#additional-resources)

Per i dettagli sulla struttura di paging, inclusione e risposta, vedere [Convenzioni, impaginazione, ordinamento e limiti](#conventions-pagination-sorting-and-limits).

## Ambito e mappa delle risorse

Il tag **misc** raggruppa le operazioni che non appartengono a una famiglia di risorse. Coprono il contesto dell’account, un assistente collegamento che non richiede l’accesso, la ricerca degli Allievi, gli annunci, gli elenchi di filtri, le segnalazioni delle risorse formative, gli assistenti per il caricamento dei contenuti, il controllo di un’app desktop e le attività di importazione in blocco degli Amministratori. Le operazioni non condividono un limite di autorizzazione, quindi controllare la matrice dei ruoli per ogni attività.

| Area | Operazioni | Preoccupazione principale |
| --- | --- | --- |
| Account e collegamenti | `GET /account`; `GET /go` | Contesto dell’account per il token; un collegamento alle pagine ALM che non richiede l’accesso |
| Attività di apprendimento | `POST /jobAid/{jobAidId}/jobAidDownloaded`; `POST refreshCompletion` | Registra il download di una risorsa formativa o aggiorna lo stato di completamento di un Allievo |
| Annunci | `GET /announcements`; `GET /announcements/{id}` | Annunci assegnati all’Allievo |
| Filtra elenchi | `GET /data`; `GET /data/filters` | Valori per la creazione di selettori e menu dei filtri |
| Cerca | `GET /search`; `POST /search/query`; `GET /search/suggestions`; `GET /social/search` | Scoperta dell’Allievo nei contenuti di apprendimento, nelle bacheche social e nei post |
| Helper caricamento contenuti | `GET /uploadInfo`; `GET /uploadSignature` | Informazioni sull’aggiornamento del contenuto e firma per uno strumento di caricamento |
| App desktop | `GET /elthor/check` | Verifica del supporto delle versioni per l’app desktop |
| Importazione in blocco | `GET /bulkimport/cansync`; `GET /bulkimport/runStatus`; `POST /bulkimport/startrun` | L&#39;amministratore verifica, avvia ed esegue lo stato |

### Terminologia importante

- **ID pubblico**: identificatore con prefisso quale course:77341 o jobAid:12345. Utilizzare il valore esatto restituito da ALM e non aggiungere o rimuovere prefissi.
- **Oggetto di apprendimento (LO)**: corso, programma di apprendimento (programma di apprendimento, denominato anche percorso di apprendimento), certificazione o risorsa formativa.
- **Istanza**: recapito specifico di un oggetto di apprendimento. Ottieni gli ID delle istanze dalla documentazione delle API dei contenuti.
- **Annuncio**: messaggio masthead assegnato da un amministratore agli allievi.
- **Filtro**: valore che limita una ricerca o un elenco di dati. Gli Allievi visualizzano solo i valori consentiti dalle impostazioni account.
- **Risultato della ricerca**: un oggetto di apprendimento, un’abilità, un badge, un catalogo, una bacheca, un post o un utente corrispondente a una ricerca. Le relative relazioni fanno riferimento alla risorsa correlata.
- **Progetto di migrazione ed esecuzione**: il progetto di importazione in blocco configurato per il tuo account e un&#39;esecuzione di importazione all&#39;interno di tale progetto.

## Riferimento rapido e matrice dei ruoli

Tutti i percorsi sono relativi all&#39;host regionale seguito da **/primeapi/v2**. I percorsi e i nomi dei parametri fanno distinzione tra maiuscole e minuscole. &quot;Non supportato&quot; significa che l’operazione non è elencata nel riferimento API per quel ruolo. Le tariffe sono i valori delle richieste al minuto mostrati nel riferimento API.

| # | Funzionamento | Contesto Allievo | Contesto amministratore | Restrizione principale |
| --- | --- | --- | --- | --- |
| 1 | `GET /account` | Allievo :read (15 al minuto) | amministratore:read | Restituisce l’account collegato al token |
| 2 | `GET /go` | Nessun accesso elencato (15 al minuto) | Nessun accesso elencato | Apre una pagina ALM. La risposta è un reindirizzamento. |
| 3 | `POST /jobAid/{jobAidId}/jobAidDownloaded` | Allievo :read (15 al minuto) | amministratore:read | Registra un download sebbene l&#39;ambito sia un ambito di lettura |
| 4 | `POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion` | Allievo :write (10 al minuto) | Non supportato | Iscrizione dell’Allievo a un corso o a un’istanza del programma di apprendimento |
| 5 | `GET /announcements` | Allievo :read (15 al minuto) | Non supportato | Annunci assegnati all’Allievo |
| 6 | `GET /announcements/{id}` | Allievo :read (15 al minuto) | Non supportato | Stessa regola di assegnazione dell&#39;elenco |
| 7 | `GET /data` | allievo :read (12 al minuto) | Non supportato | Un parametro di filtro per richiesta |
| 8 | `GET /data/filters` | Allievo :read (15 al minuto) | Non supportato | tipo richiesto; i risultati dipendono dalle impostazioni dell’account |
| 9 | `GET /search` | Allievo :read (10 al minuto) | Non supportato | Parametri query; paging cursore |
| 10 | `POST /search/query` | allievo :read (20 al minuto) | Non supportato | Filtri nel corpo JSON; paging e ordinamento nell’URL |
| 11 | `GET /search/suggestions` | allievo :read (20 al minuto) | Non supportato | learnerHistory o accountHistory |
| 12 | `GET /social/search` | Allievo :read (15 al minuto) | Non supportato | Un tipo social per richiesta |
| 13 | `GET /uploadInfo` | Allievo :read (15 al minuto) | Non supportato | Informazioni sull&#39;aggiornamento del contenuto |
| 14 | `GET /uploadSignature` | Allievo :read (15 al minuto) | Non supportato | Richiede to_sign e datetime |
| 15 | `GET /elthor/check` | Non supportato | amministratore:read | La versione deve contenere quattro numeri separati da punti |
| 16 | `GET /bulkimport/cansync` | Non supportato | amministratore:write | Verifica prima di copiare i file per la sincronizzazione |
| 17 | `GET /bulkimport/runStatus` | Non supportato | amministratore:write | Sono richiesti tre ID interi |
| 18 | `POST /bulkimport/startrun` | Non supportato | amministratore:write | Solo parametri di query; nessun corpo della richiesta |

### Regole di autorizzazione non ovvie

- Le operazioni di controllo e stato dell&#39;importazione in blocco (`GET /bulkimport/cansync` e `GET /bulkimport/runStatus`) richiedono l&#39;amministratore :write, non l&#39;amministratore :read. Assegnale solo alle applicazioni che già eseguono le importazioni.
- Il report di download della risorsa formativa è un POST che utilizza ambiti di lettura (Allievo:read o Amministratore:read). Chiamalo solo quando avviene un download.
- L&#39;aggiornamento del completamento richiede l&#39;Allievo :write. Un token con solo Allievo :read non può chiamarlo.
- Le query di ricerca utilizzano POST ma solo dati di lettura, pertanto `POST /search/query` richiede l&#39;Allievo:read, non un ambito di scrittura.
- La ricerca, gli annunci, i dati e la ricerca social sono elencati solo per il contesto dell’Allievo. Un token di amministratore non li trasforma in elenchi di amministratori.
- `GET /account` restituisce solo l&#39;account a cui appartiene il token. Non accetta un ID account.

## Dipendenze di impostazione dell’amministratore, dell’autore e dell’integrazione

### Elenco di controllo dell&#39;installazione

1. Registra l’integrazione solo con gli ambiti elencati per ogni operazione. Mantieni i token di amministrazione su un back-end affidabile.
2. Conferma l&#39;account regionale chiamato dalla tua app (USA, UE o APAC) e utilizza tale host regionale per ogni richiesta.
3. Chiedi a un amministratore di confermare le impostazioni dell&#39;account nella sezione [Mappa di dipendenza da configurazione a API](#configuration-to-api-dependency-map) che influiscono sulle funzionalità visualizzate dall&#39;app.
4. Chiedi a un Autore di pubblicare i contenuti di apprendimento che gli Allievi dovrebbero trovare. I contenuti non pubblicati o nascosti non vengono visualizzati nei risultati dell’Allievo.
5. Verifica i token di Allievo e amministratore separatamente, con un account di prova Allievo e un account di prova Amministratore.

### Mappa di dipendenza da configurazione a API

| Proprietario e impostazione | Impatto API | Regola di integrazione |
| --- | --- | --- |
| Amministratore: assegnazione dell’annuncio e date previste | Gli Allievi visualizzano solo gli annunci assegnati che sono attivi | Un elenco di annunci vuoto è un risultato valido |
| Amministratore: visibilità delle etichette del catalogo per gli Allievi | risultati catalogLabel in `GET /data/filters` | Se gli Allievi non visualizzano le etichette del catalogo, l’elenco dei filtri è vuoto |
| Amministratore: impostazione posizioni strutturate | strutturatiLocations risultati in `GET /data/filters` e filtri di posizione nella ricerca | Senza questa impostazione, la richiesta restituisce un errore 400 |
| Amministratore: funzioni dei consigli | risultati recommendationCriteria in `GET /data` | Per i criteri di prodotto, ruolo e livello è necessaria l’attivazione della funzione di corrispondenza |
| Amministratore: apprendimento sociale e iscrizione alle bacheche | Risultati da `GET /social/search` | Gli Allievi visualizzano solo le bacheche e i post a cui possono accedere |
| Amministratore: visibilità Allievi e gruppi di utenti | Risultati di ricerca, suggerimenti e annunci | I risultati seguono le regole di visibilità, quindi la ricerca non è uno strumento di esportazione |
| Autore: pubblicazione del contenuto e impostazioni dell&#39;istanza | Risultati della ricerca, download delle risorse formative e aggiornamento del completamento | Il contenuto deve essere pubblicato e l’istanza deve essere attiva per l’Allievo |
| Amministratore: criteri di iscrizione e completamento | Risultati aggiornamento completamento | L’Allievo deve essere iscritto e l’elemento deve soddisfare le regole di completamento |
| Amministratore: progetti di migrazione | Operazioni di importazione in blocco | Il progetto deve esistere ed essere pronto. Fornisci migrationProjectId quando il tuo account ha più di un progetto |
| Proprietario versione app desktop | `GET /elthor/check` | Utilizza la stringa della versione della build installata dall’Allievo |

### Contenuto, iscrizione e prerequisiti di importazione

- Prima di un aggiornamento di completamento, verifica che l’Allievo sia iscritto all’istanza, che l’istanza sia corrente e che l’Autore abbia pubblicato il corso o il programma di apprendimento.
- Prima di segnalare il download di una risorsa formativa, conferma che la risorsa formativa sia stata pubblicata e resa disponibile all’Allievo.
- Prima di avviare un’esecuzione di importazione in blocco, conferma il progetto di migrazione e gli eventuali cataloghi di destinazione con l’Amministratore. Eseguire prima l&#39;operazione di controllo.

### Interfaccia utente e limiti API

L’interfaccia utente amministratore e quella autore gestiscono annunci, impostazioni account, pubblicazione di contenuti, criteri di registrazione e progetti di migrazione. Le varie API leggono i dati o attivano i flussi di lavoro supportati in questa guida. Non creano annunci, non modificano le impostazioni dell’account, non pubblicano contenuti né creano progetti di migrazione.

## Autenticazione, aree geografiche e sicurezza in scrittura

La maggior parte delle operazioni utilizza token di connessione OAuth con Allievo:read, Allievo:write, Amministratore:read o Amministratore:write, come mostrato per ogni endpoint. `GET /go` non richiede un token. Il selettore di ruolo nel riferimento API modifica le operazioni visualizzate. Non modifica le autorizzazioni del tuo token.

### Prova nel riferimento API Swagger

| Area Conto | Informazioni di riferimento sulle API Swagger | Host API |
| --- | --- | --- |
| USA | [Riferimento API Swagger USA](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Riferimento API Swagger UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Riferimento API Swagger APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Francia | [Informazioni di riferimento sulle API di France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

Utilizza il riferimento per l’area che ospita il tuo account e lo stesso host per le richieste di autorizzazione e API. Se non sei sicuro di quale area geografica utilizzi il tuo account, chiedi al tuo amministratore.

1. In **Seleziona ruolo**, scegli **Allievo** o **Amministratore** per l’operazione che desideri testare. Seleziona **Autorizza** e accedi con l&#39;account di test corrispondente.
2. Espandere il gruppo **varie** e aprire l&#39;operazione. Immettere il percorso e i valori di query richiesti. Per `POST /search/query`, incollare il corpo del campione dall&#39;[endpoint 10](#endpoint-10) dopo aver sostituito i valori campione.
3. Seleziona **Prova!** per inviare la richiesta. Nella stessa pagina, controlla l&#39;**URL della richiesta**, il valore **Curl** e lo stato e il corpo della risposta. Conferma che l’URL della richiesta utilizza l’host regionale del tuo account.
4. Rimuovi i token di accesso e i dati personali dall&#39;URL della richiesta, dal valore Curl e dalla risposta prima di condividerli.

**Importante:** utilizzare un account di test per le esecuzioni dell&#39;importazione in blocco, gli aggiornamenti di completamento e i report delle risorse formative. **Prova!** invia una richiesta reale.

### Intestazioni

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Per `POST /search/query`, invia anche:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

POST non significa sempre un corpo di richiesta. `POST /jobAid/{jobAidId}/jobAidDownloaded`, `POST refreshCompletion` e `POST /bulkimport/startrun` utilizzano solo il percorso o i valori di query.

### Privacy e privilegi minimi

- Chiama le operazioni degli Allievi con il token di ogni Allievo. Non condividere un token di Allievo tra più Allievi.
- Richiedi l&#39;autorizzazione nel backend prima di inoltrare una richiesta. Non accettare un ID utente dal browser e invialo con un token di amministrazione.
- Il testo e i risultati della ricerca possono includere informazioni personali o sensibili. Limita la registrazione del testo della query e del contenuto dei risultati.
- Lo stato dell’importazione in blocco può includere collegamenti a file di errore. Tratta questi collegamenti come sensibili e non pubblicarli nei canali condivisi.
- Non pubblicare token di accesso, segreti client o corpi di risposta dell&#39;amministratore completo.

### Trattamento sicuro delle modifiche

- Gli aggiornamenti di completamento, i report di download delle risorse formative e l&#39;importazione in blocco avviano i record di modifica o l&#39;elaborazione. Registra l’ora della richiesta, gli ID inviati e il risultato nell’applicazione.
- Il riferimento API non descrive una chiave di prevenzione dei duplicati per queste operazioni. Dopo un timeout, controllare il risultato in ALM prima di inviare nuovamente la richiesta.
- L’avvio di un’importazione in blocco inizia un’esecuzione. Controllare `GET /bulkimport/cansync` e `GET /bulkimport/runStatus` prima di avviare un&#39;altra esecuzione.
- Una risposta HTTP 400 indica che la richiesta deve essere corretta. Correggi la richiesta prima di inviarla di nuovo.

## Convenzioni, impaginazione, ordinamento e limiti

### Identificatori e struttura di risposta

- Utilizza gli ID esattamente come restituito. Gli ID pubblici contengono un prefisso, ad esempio course:, learningProgram:, certification: o jobAid:.
- Codifica i valori di percorso e query. Le parentesi in nomi quali pagina[limite] possono essere inviate come %5B e %5D.
- Gli esempi utilizzano l&#39;host statunitense learningmanager.adobe.com. Sostituiscilo con l&#39;host regionale del tuo account in ogni richiesta.
- La maggior parte delle risposte utilizza il formato JSON:API, con un oggetto dati o una matrice dati. Ogni risorsa ha un ID e un tipo. Gli attributi e le relazioni vengono visualizzati nel punto in cui sono inclusi nella risorsa. Alcune operazioni restituiscono altri formati, come indicato in ogni sezione.
- Le risorse correlate vengono visualizzate in una matrice inclusa solo quando vengono richieste con il parametro include.

```json
{
  "data": {
    "id": "course:77341",
    "type": "searchResult",
    "attributes": {
      "modelType": "learningObject",
      "modelSubType": "course",
      "name": "Example course name"
    },
    "relationships": {
      "model": {
        "data": {"id": "course:77341", "type": "learningObject"}
      }
    }
  }
}
```

I valori riportati sopra sono esempi. Gli ID e i nomi nell&#39;account di prova saranno diversi.

- Gli attributi descrivono la risorsa stessa, ad esempio un nome o una data. Le relazioni sono collegate a un&#39;altra risorsa per tipo e ID.
- Una relazione mancante non dimostra che l&#39;oggetto correlato non esiste. Può indicare che la relazione non è visibile al tuo ruolo o che non è stata richiesta.

### Paginazione

| Funzionamento | Stile paging | Parametri | Come ottenere la pagina successiva |
| --- | --- | --- | --- |
| `GET /announcements` | Scostamento | page[offset] (valore predefinito 0); page[limit] (valore predefinito 10) | Aggiungere la pagina [limit] alla pagina[offset]. Ad esempio, offset 0, quindi 10 e infine 20 |
| `GET /search`, `POST /search/query`, `GET /social/search` | Cursore | page[cursor]; page[limit] (impostazione predefinita: 10) | Invia il valore [cursor] della pagina dal collegamento successivo nella risposta |
| `GET /search/suggestions` | Solo limite | limit (valore predefinito 10) | Non di paging; modifica il limite |
| Altre operazioni | Non di paging | Nessuno | Non applicabile |

I cursori consentono di spostarsi in un set di risultati. Non memorizzare un cursore come checkpoint a lungo termine per la sincronizzazione. I risultati possono variare da una chiamata all&#39;altra e i cursori non sono garantiti come duraturi.

L&#39;oggetto links di ogni risposta contiene se stesso e, se esiste un&#39;altra pagina, successivo. Una pagina intera può restituire un collegamento successivo anche se non ci sono risultati. Interrompi quando la risposta non ha un collegamento successivo o l&#39;elenco dei dati è vuoto.

### Limiti di pagina

- Le dimensioni di pagina predefinite sono 10.
- Il riferimento API indica un massimo di 10 per annunci, ricerca e ricerca social.
- Il riferimento API indica un massimo di 10 per i suggerimenti accountHistory e 200 per i suggerimenti learnerHistory.
- Mantieni la pagina [limit] a un massimo di 10 nell&#39;applicazione per queste operazioni.

### Include

- Supportati: `GET /search`, `POST /search/query` e `GET /social/search`.
- Non supportato: tutte le altre operazioni varie che non hanno parametri di inclusione nel riferimento API.
- Avvia ogni chiamata senza includere. Quindi aggiungi un&#39;inclusione alla volta e verifica ogni aggiunta.
- Separare più valori di inclusione con virgole.

### Ordinamento

- Annunci: `liveDate` (crescente) o `-liveDate` (decrescente, impostazione predefinita). Il riferimento API elenca solo questi due valori.
- Search (GET e POST): pertinenza (impostazione predefinita), nome, -name, -date, rating, -rating, efficacia, dateCreated e -dateCreated.
- Ricerca sociale: solo pertinenza.

### Limiti di velocità

- Ogni sezione dell&#39;operazione mostra il valore delle richieste al minuto dal riferimento API. Questi valori sono etichette informative, non i limiti applicati, che possono differire per account, applicazione o utente (vedere la nota sui limiti delle richieste nella parte superiore di questa guida).
- Se si supera il limite imposto, il servizio restituisce HTTP 429 con il corpo `{"message":"429 Too many requests"}` e le intestazioni `Retry-After`, `x-rate-limit` e `x-burst`. Attendi `Retry-After`, quindi riprova più lentamente.

## Riferimento a campo risorsa e relazione

### Risultato della ricerca (digitare searchResult)

| Nome | Tipo | Note |
| --- | --- | --- |
| id | Identificatore di risorsa | ID pubblico della risorsa corrispondente. Usa il valore restituito |
| attributes.modelType | Attributo | Tipo della risorsa corrispondente. Per corsi, programmi di apprendimento, certificazioni e risorse formative, il valore è learningObject. Altri risultati utilizzano il proprio tipo, ad esempio catalogo, abilità, badge, bacheca, post o utente |
| attributes.modelSubType | Attributo | Per un oggetto di apprendimento, il tipo specifico: corso, programma di apprendimento, certificazione o risorsa formativa. Per altri tipi di risultati ha lo stesso valore di modelType |
| attributes.name | Attributo | Nome visualizzato |
| attributes.description | Attributo | Testo della descrizione, se fornito |
| attributes.state | Attributo | Valore di stato fornito da ALM per la risorsa |
| attributes.skillType | Attributo | Tipo di abilità del risultato della ricerca |
| attributes.completionDeadline | Attributo | Eventuale scadenza per il completamento dell’iscrizione dell’Allievo |
| attributes.progressPercent | Attributo | Percentuale di avanzamento per l’iscrizione dell’Allievo, se presente |
| attributes.imageUrl | Attributo | URL miniatura per il modello di ricerca, se presente |
| attributes.actionUrl | Attributo | Collegamento azione per il modello di ricerca, se disponibile |
| attributes.effectiveIndex | Attributo | Indice di efficacia di un oggetto di apprendimento, se disponibile |
| attributes.retireOn | Attributo | Data in cui l’oggetto di apprendimento è stato ritirato, se impostata, in formato ISO 8601 |
| attributes.snippets | Attributo incorporato | Ricerca di frammenti di testo corrispondenti quando l&#39;evidenziazione è attiva |
| attributes.email | Attributo | Indirizzo e-mail dell’utente. Il riferimento API non indica i contesti che lo restituiscono |
| relations.model | Relazione | Risorsa collegata. Il suo tipo segue modelType, ad esempio learningObject per un corso. Questa è l&#39;unica relazione di un risultato di ricerca e ogni percorso di inclusione deve iniziare con il modello |

Quando il servizio restituisce i conteggi, il meta oggetto di livello superiore include formalCount e informalCount.

### Dati (tipo di dati)

- **id**: identificatore per questa risposta dati. Il riferimento API non descrive come viene creato, quindi utilizzalo come restituito.
- **attributes.names**: elenco di valori di testo per questo set di dati. Il riferimento API non descrive l’ordine, quindi non fare affidamento sull’ordine delle abilità o degli elenchi di tag.

### Filtro dati (tipo dataFilter)

- **id**: identificatore di risposta del filtro.
- **attributes.filters**: elenco di oggetti filtro. Ogni filtro ha un ID e un nome. I filtri per etichette del catalogo restituiscono un singolo valore di testo in valore. I filtri di posizione strutturati restituiscono un elenco di oggetti posizione nel valore.
- Il filtro dei percorsi strutturati utilizza l’ID locationId. Nella ricerca, invialo come filter.lo.locationId con un percorso nel formato paese, paese|stato o paese|stato|città. Nell’URL, codificate la | carattere come %7C.

### Altri tipi di risposta

- **Per gli annunci** viene utilizzato il nome del tipo adminAnnouncing nel riferimento API. Il riferimento non elenca i nomi degli attributi di annuncio in questa visualizzazione, pertanto esegue il mapping dei campi da una risposta nell&#39;account di test.
- **L&#39;account** utilizza il tipo di account. L’ID dati è l’ID del tuo account. Il riferimento non elenca i nomi degli attributi dell&#39;account in questa visualizzazione.
- **Cerca suggerimenti** utilizza il tipo searchSuggestion. Il riferimento non elenca i nomi degli attributi in questa visualizzazione.
- **Le risposte per il caricamento delle informazioni** possono essere un oggetto vuoto o dettagli per il caricamento. Il riferimento non definisce i campi, quindi non codificarli.
- **Le risposte per il caricamento della firma** includono un campo Firma di primo livello che contiene il valore della firma.

### Risorse incluse

- Le risorse incluse vengono visualizzate solo quando vengono richieste con include. Ogni elemento incluso ha un tipo e un ID.
- Associa un elemento incluso a una relazione in base al tipo e all&#39;ID. Non corrisponde per posizione nell&#39;array.

## Endpoint 1

**GET /account**

**Scopo.** Restituisce l’account collegato al token di accesso, inclusa la risorsa account e il relativo ID. Usalo per confermare a quale account e a quale area geografica appartiene il token prima di chiamare altre operazioni.

**Accesso.** Contesto Allievo: Allievo:read. Contesto amministratore: admin:read.

**Velocità.** Contesto Allievo: 15 richieste al minuto. Contesto amministratore: nessuno elencato.

**Includi.** Non supportato.

**Parametri.** Nessun parametro di query.

**Esempio di richiesta.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/account HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Sostituire l&#39;host con l&#39;host regionale dell&#39;account.

**Risposta.**

```json
{
  "data": {
    "id": "<your-account-id>",
    "type": "account",
    "attributes": {}
  }
}
```

Il riferimento API non elenca i nomi degli attributi dell&#39;account in questa visualizzazione. Leggi i campi della risposta al test.

**Risoluzione dei problemi relativi a questa operazione.**

1. **401 Non autorizzato** (Proprietario: Sviluppatore, quindi Amministratore dell’integrazione): verificare che il token sia corrente e che sia stato rilasciato per lo stesso host regionale della richiesta. Conferma che l&#39;applicazione dispone di un Allievo:read per le chiamate degli Allievi o di un Amministratore:read per le chiamate degli Amministratori. Chiedi all’Amministratore dell’integrazione di controllare le autorizzazioni concesse all’applicazione. L’Autore non può sostituire tali autorizzazioni.
2. **400 Richiesta non valida** (proprietario: sviluppatore): rimuovi eventuali parametri di query non elencati dal riferimento API per questa operazione.
3. **Account errato restituito** (proprietario: sviluppatore): confermare l&#39;area geografica e l&#39;account del token e utilizzare l&#39;host regionale corrispondente all&#39;account.

## Endpoint 2

**GET/Vai**

**Scopo.** Apre una pagina ALM da un collegamento. Puoi utilizzarlo in e-mail, notifiche o pulsanti nell’app per inviare gli Allievi a un corso, un programma di apprendimento, una certificazione, una risorsa formativa o una pagina Allievo. La risposta è un reindirizzamento alla pagina richiesta, non JSON.

**Accesso.** Questa operazione viene aperta in un browser da un Allievo che ha effettuato l’accesso. Utilizza la sessione del browser ALM dell’Allievo, non un token di accesso OAuth, e non utilizza gli ambiti API. Il riferimento API non elenca alcun accesso per il contesto di Allievo o Amministratore.

**Velocità.** Il riferimento API mostra 15 richieste al minuto. Consideralo come un&#39;etichetta informativa.

**Includi.** Non applicabile.

**Parametri.**

| Nome | Necessario | Tipo | Predefinito | Descrizione |
| --- | --- | --- | --- | --- |
| objectType | No | stringa | corso | Tipo di oggetto, ad esempio corso, certificazione, risorsa formativa o programma di apprendimento |
| objectId | No | stringa | Nessuno | ID dell&#39;oggetto denominato da objectType. Utilizzare i risultati ALM ID per l&#39;oggetto |
| deepLink | No | booleano | Nessuno | Valido solo per le certificazioni. Se è true, apre la versione della certificazione applicabile all’Allievo. Il riferimento API non descrive completamente altri valori |
| resumeContent | No | booleano | falso | Riprende l’oggetto di apprendimento. Richiede objectType e objectId |
| showEnrollmentPage | No | booleano | Nessuno | Mostra la pagina di iscrizione dell&#39;oggetto. Richiede objectType. objectId è facoltativo |
| showLearnerCatalog | No | booleano | Nessuno | Mostra il catalogo Allievi. objectType è facoltativo |
| showLearnerBadges | No | booleano | Nessuno | Mostra la pagina dei distintivi dell’Allievo |
| showLearnerGamification | No | booleano | Nessuno | Mostra la pagina di gamification dell’Allievo. |
| showLearnerSkills | No | booleano | Nessuno | Mostra la pagina delle abilità dell’Allievo |
| showLearnerNotifications | No | booleano | Nessuno | Mostra la pagina delle notifiche dell’Allievo |
| showLearnerPage | No | booleano | Nessuno | Mostra la pagina dell’Allievo |

**Esempi di richiesta.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/go?objectType=course&objectId=<course-id>&resumeContent=true HTTP/1.1
Host: learningmanager.adobe.com
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/go?showLearnerGamification=true HTTP/1.1
Host: learningmanager.adobe.com
```

**Risposta.** L&#39;operazione risponde con un reindirizzamento HTTP 302 alla pagina richiesta. Non restituisce JSON. Una richiesta con parametri che non possono essere combinati restituisce HTTP 400. Apri la richiesta in un browser che dispone di una sessione Allievo con accesso per testarla, utilizzando un account Allievo di prova.

**Risoluzione dei problemi relativi a questa operazione.**

1. **La pagina richiede l&#39;accesso** (proprietario: Allievo): l&#39;Allievo accede all&#39;account ALM per quell&#39;area. Se il collegamento si apre su un host regionale diverso, utilizza l’host per l’account dell’Allievo (Proprietario: Sviluppatore).
2. **Viene aperto l&#39;oggetto errato** (proprietario: sviluppatore): controllare objectType e objectId e utilizzare i valori restituiti da ID ALM per l&#39;oggetto.
3. **Una certificazione apre una versione imprevista** (proprietario: autore): confermare le versioni della certificazione nell&#39;account di test, quindi verificare deepLink con un Allievo di test.
4. **400 Richiesta non valida** (proprietario: sviluppatore): rimuovere i parametri in conflitto, ad esempio resumeContent senza objectId.
5. **401 viene visualizzato** anche se non è elencato alcun accesso (proprietario: sviluppatore): rimuovere l&#39;intestazione di autorizzazione imprevista, quindi riprovare. Se l&#39;errore persiste, contatta il team di supporto ALM.

## Endpoint 3

**POST /jobAid/{jobAidId}/jobAidDownloaded**

**Scopo.** Registra un report di download per una risorsa formativa. Chiamalo quando un Allievo o un Amministratore scarica la risorsa formativa, in modo che il download venga visualizzato nel report della risorsa formativa.

**Accesso.** Contesto Allievo: Allievo:read. Contesto amministratore: admin:read. Questa operazione registra l&#39;attività ma utilizza un ambito di lettura nel riferimento API.

**Velocità.** Contesto Allievo: 15 richieste al minuto. Contesto amministratore: nessuno elencato.

**Includi.** Non applicabile.

**Parametri.**

| Nome | In | Necessario | Tipo | Descrizione |
| --- | --- | --- | --- | --- |
| jobAidId | Tracciato | Sì | stringa | ID pubblico della risorsa formativa, incluso il prefisso jobAid, ad esempio jobAid:12345 |

**Corpo della richiesta.** Nessuno. Questa operazione utilizza solo il percorso.

**Esempio di richiesta.**

```http
POST https://learningmanager.adobe.com/primeapi/v2/jobAid/jobAid:<job-aid-id>/jobAidDownloaded HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Risposta.** Il riferimento API descrive una risposta corretta con un oggetto vuoto. Considera HTTP 200 come un successo.

**Confermare il risultato.** Chiedi al tuo amministratore di controllare il report della risorsa formativa nel tuo account di prova. Il nuovo download dovrebbe apparire dopo la chiamata.

**Risoluzione dei problemi relativi a questa operazione.**

1. **400 Richiesta non valida o ID rifiutato** (proprietario: sviluppatore): inviare l&#39;ID pubblico con il prefisso jobAid. Un valore senza prefisso potrebbe non riuscire.
2. **L’Allievo non può accedere alla risorsa formativa** (proprietario: Autore, quindi Amministratore): conferma che la risorsa formativa sia pubblicata e assegnata al pubblico dell’Allievo.
3. **Il report non mostra il download** (proprietario: amministratore): confermare che la chiamata ha restituito esito positivo e che il download del test è avvenuto dopo la chiamata.
4. **401 Non autorizzato** (Proprietario: Sviluppatore, quindi Amministratore dell&#39;integrazione): seguire i passaggi relativi al token e alle autorizzazioni in [Endpoint 1](#endpoint-1).

## Endpoint 4

**POST /learningObjects/{loId}/instance/{loInstanceId}/refreshCompletion**

**Scopo.** Ripristina il completamento dell’Allievo che ha effettuato l’accesso per un corso adattivo o un’istanza del programma di apprendimento adattivo. Cancella il risultato di completamento e passaggio per l’istanza, che è una modifica al record dell’Allievo, non un aggiornamento di sola lettura. Per un corso, restituisce anche le iscrizioni del modulo inattivo dell’Allievo a uno stato attivo o in attesa, invia una notifica di avanzamento e attiva il rollback di qualsiasi completamento alternativo da esso dipendente. Utilizzarlo solo quando l&#39;applicazione intende reimpostare il completamento.

**Accesso.** Contesto Allievo: Allievo:write. Contesto amministratore: non supportato.

**Velocità.** 10 richieste al minuto.

**Includi.** Non applicabile.

**Parametri.**

| Nome | In | Necessario | Tipo | Descrizione |
| --- | --- | --- | --- | --- |
| loId | Tracciato | Sì | stringa | ID pubblico del corso o del programma di apprendimento, ad esempio corso:77341 o programma di apprendimento:9102 |
| loInstanceId | Tracciato | Sì | stringa | ID pubblico di un’istanza di quel corso o programma di apprendimento. Scaricalo dalla documentazione delle API dei contenuti |

**Regole.** loId e loInstanceId devono essere dello stesso tipo. Sono supportati solo corsi adattivi e programmi di apprendimento adattivo. Un corso o un programma di apprendimento non adattivo viene rifiutato con HTTP 400 e il titolo `An internal error occurred`.

**Corpo della richiesta.** Nessuno. Questa operazione utilizza solo il percorso.

**Esempio di richiesta.**

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:<course-id>/instances/<instance-id>/refreshCompletion HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <learner-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Risposta.** Il riferimento API descrive una risposta 200 OK con un corpo vuoto in caso di esito positivo.

**Errori elencati nel riferimento API.** Tutti i valori restituiti sono 400: ERROR_NOT_ENROLLED, ERROR_NOT_COMPLETED, ERROR_NOT_eligible_FOR_ROLLBACK, ERROR_NOT_FOUND e ERROR_BAD_REQUEST. Questi nomi provengono dal riferimento API. Nella risposta, è possibile che venga visualizzata una richiesta rifiutata con il titolo `An internal error occurred`, quindi la corrispondenza tra lo stato HTTP e `title` e `source.info` ricevuti non è nel nome maiuscolo.

**Confermare il risultato.** Dopo la chiamata, controlla lo stato di completamento dell’Allievo per il corso o il programma di apprendimento nel tuo account di prova.

**Risoluzione dei problemi relativi a questa operazione.**

1. **ERROR_NOT_ENROLLED** (Proprietario: Amministratore): conferma l’iscrizione dell’Allievo in questa istanza. L’operazione non registra l’Allievo.
2. **ERROR_NOT_COMPLETED** (Proprietario: Autore): conferma i requisiti di completamento per il corso o il programma di apprendimento e che l’Allievo li abbia soddisfatti prima di richiamare di nuovo.
3. **ERRORE_NON_IDONEO_PER_ROLLBACK** (Proprietario: Amministratore o Autore): il criterio dell&#39;istanza non consente questo aggiornamento. Non provi a forzarla. Chiedi al proprietario di confermare la policy.
4. **ERROR_NOT_FOUND** (Proprietario: Sviluppatore, quindi Autore): controlla entrambi gli ID, verifica che l’istanza appartenga al corso o al programma di apprendimento e conferma che l’istanza sia attiva.
5. **ERROR_BAD_REQUEST** (Proprietario: Sviluppatore): confermare che loId e loInstanceId sono dello stesso tipo e che l&#39;oggetto è un corso adattivo o un programma di apprendimento adattivo.
6. **401 non autorizzato con token Allievo** (proprietario: Amministratore dell’integrazione): conferma che l’applicazione ha un Allievo:write. Un token con solo Allievo :read non può chiamare questa operazione.
7. **429 Troppe Richieste** (Proprietario: Sviluppatore): attendi prima di riprovare. Il limite è di 10 richieste al minuto.

## Punto finale 5

**GET/annunci**

**Scopo.** Elenca gli annunci masthead assegnati all’Allievo, in modo che l’app possa visualizzare i messaggi correnti.

**Accesso.** Contesto Allievo: Allievo:read. Contesto amministratore: non supportato.

**Velocità.** 15 richieste al minuto.

**Includi.** Non supportato.

**Parametri.**

| Nome | Necessario | Tipo | Predefinito | Valori consentiti | Descrizione |
| --- | --- | --- | --- | --- | --- |
| page[offset] | No | numero intero | 0 | Numero intero, 0 o maggiore | Posizione del primo record da restituire |
| page[limit] | No | numero intero | 10 | Fino a 10 | Numero di record per pagina |
| ordinamento | No | stringa | -liveDate | liveDate, -liveDate | Ordina per data di pubblicazione. liveDate è crescente e -liveDate è decrescente |

**Esempio di richiesta.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/announcements?page[offset]=0&page[limit]=10&sort=-liveDate HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Risposta.** L&#39;array di dati contiene risorse di annuncio. Il riferimento API non elenca i nomi degli attributi dell&#39;annuncio in questa visualizzazione, pertanto è necessario mappare i campi della risposta di test.

**Paging.** Per spostarsi tra i risultati, aggiungere il limite di pagina all&#39;offset. Ad esempio, richiedete offset 0 con limite 10, quindi offset 10 con limite 10.

**Risoluzione dei problemi relativi a questa operazione.**

1. **L’elenco è vuoto** (Proprietario: Amministratore): conferma che l’annuncio è assegnato a un gruppo a cui appartiene l’Allievo e che la data di scadenza è passata.
2. **400 Richiesta non valida per la pagina[limit]** (proprietario: sviluppatore): utilizza un massimo di 10.
3. **400 Richiesta non valida per l&#39;ordinamento** (proprietario: sviluppatore): utilizza solo liveDate o -liveDate, ovvero i valori elencati negli elenchi di riferimento API.
4. **Gli annunci vengono ripetuti nelle pagine** (proprietario: sviluppatore): ogni volta, conferma che l&#39;offset aumenta del limite di pagina.

## Punto finale 6

**GET /announcements/{id}**

**Scopo.** Restituisce un annuncio assegnato all’Allievo. Utilizzalo per una vista di dettaglio dopo che l’Allievo ha selezionato un elemento dall’elenco.

**Accesso.** Contesto Allievo: Allievo:read. Contesto amministratore: non supportato.

**Velocità.** 15 richieste al minuto.

**Includi.** Non supportato.

**Parametri.**

| Nome | In | Necessario | Tipo | Descrizione |
| --- | --- | --- | --- | --- |
| id | Tracciato | Sì | stringa | ID dell’annuncio, tratto dalla risposta all’elenco. L’annuncio deve essere assegnato all’Allievo |

**Esempio di richiesta.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/announcements/<announcement-id> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Risposta.** L&#39;oggetto dati contiene una risorsa annuncio. Il riferimento API non elenca i nomi degli attributi di annuncio in questa visualizzazione.

**Risoluzione dei problemi relativi a questa operazione.**

1. **400 Richiesta non valida con codice OBJECT_DOESNT_EXIST** (proprietario: sviluppatore, quindi amministratore): confermare che l’ID proviene dall’elenco per lo stesso Allievo e la stessa area geografica. Chiedi all’Amministratore di confermare che l’annuncio esiste e che è assegnato al gruppo dell’Allievo.
2. **400 Richiesta non valida senza codice** (proprietario: sviluppatore): controllare il percorso. Non aggiungere parametri di query non elencati nel riferimento API.
3. **401 Non autorizzato** (Proprietario: Sviluppatore, quindi Amministratore dell&#39;integrazione): seguire i passaggi relativi al token e alle autorizzazioni in [Endpoint 1](#endpoint-1).

## Punto finale 7

**GET/dati**

**Scopo.** Restituisce un elenco di valori per un filtro o un selettore, ad esempio nomi di abilità, nomi di tag, nomi di città o criteri di raccomandazione. Ogni richiesta restituisce un elenco.

**Accesso.** Contesto Allievo: Allievo:read. Contesto amministratore: non supportato.

**Velocità.** 12 richieste al minuto.

**Includi.** Non supportato.

**Parametri.**

| Nome | Necessario | Tipo | Predefinito | Valori consentiti | Descrizione |
| --- | --- | --- | --- | --- | --- |
| filter.skillName | No | booleano | Nessuno | true o false | Restituisce i nomi delle abilità. Il riferimento API limita questo elenco a 100 nomi di abilità |
| filter.enrolled.skillName | No | booleano | Nessuno | true o false | Restituisce i nomi delle abilità a cui è iscritto l’Allievo. Il riferimento API limita questo elenco a 100 nomi di abilità |
| filter.tagName | No | booleano | Nessuno | true o false | Restituisce i nomi dei tag |
| filter.cityName | No | booleano | Nessuno | true o false | Restituisce i nomi delle città |
| filter.recommendationCriteria | No | stringa | Nessuno | prodotto, ruolo, livello | Restituisce i nomi dei criteri di consiglio per il tipo scelto |
| filter.showAllRecommendationCriteria | No | booleano | falso | true o false | Mostra tutti i criteri dei suggerimenti, indipendentemente dalla visibilità dell’Allievo. Utilizzalo solo con filter.recommendationCriteria |

**Regole.**

- Invia esattamente un selettore per richiesta. Per un selettore booleano, impostarlo su `true` e omettere gli altri parametri del selettore invece di impostarli su `false`. `filter.showAllRecommendationCriteria` è un&#39;opzione per `filter.recommendationCriteria`, non un secondo selettore.
- Un filtro booleano selezionato combinato con un altro selettore può restituire HTTP 400 &quot;Filtro errato&quot;, incluso un secondo selettore booleano impostato su `false`. Non presumere che ogni coppia di parametri sia rifiutata: `filter.tagName=false&filter.cityName=false` può restituire HTTP 200 con un elenco `names` vuoto.
- Per un singolo selettore booleano, utilizzare `true` per ottenere il relativo elenco; `false` può restituire un elenco vuoto. Una richiesta senza stringa di query può restituire HTTP 400 con &quot;Errore generico. Controlla il tuo input.&quot;. Una query non vuota non correlata può invece restituire HTTP 200 con un elenco vuoto, pertanto né una risposta vuota né HTTP 200 indicano che è stato utilizzato un selettore supportato.
- filter.showAllRecommendationCriteria non ha alcun effetto quando si inviano altri filtri.

**Esempio di richiesta.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/data?filter.tagName=true HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Risposta.**

```json
{
  "data": {
    "id": "<identifier-for-this-query>",
    "type": "data",
    "attributes": {
      "names": ["Example tag one", "Example tag two"]
    }
  }
}
```

**Risoluzione dei problemi relativi a questa operazione.**

1. **400 Richiesta non valida con &quot;Filtro non corretto&quot;** (proprietario: sviluppatore): rimuovere tutti gli altri parametri del selettore, inclusi i selettori booleani impostati su `false`. Invia un selettore supportato, ad esempio `filter.tagName=true`, e controlla l&#39;URL della richiesta esatto prima di riprovare.
2. **400 con &quot;Errore generico. Controlla il tuo input.&quot; in una richiesta senza query** (proprietario: sviluppatore): verificare che l&#39;URL della richiesta non contenga alcuna stringa di query. Aggiungi un selettore supportato e invialo da solo. Non generalizzare l&#39;errore a tutte le query non vuote non riconosciute, che possono restituire una risposta HTTP 200 vuota. Nessuna modifica alla configurazione di Amministratore o Autore è una correzione per un selettore mancante.
3. **400 Richiesta non valida per recommendationCriteria** (proprietario: amministratore): verificare che le funzionalità dei suggerimenti siano abilitate per l&#39;account e che il tipo di criteri richiesto sia attivato.
4. **400 Richiesta non valida per il livello** (proprietario: amministratore): verificare che i criteri di livello siano abilitati per l&#39;account.
5. **Nomi vuoti** (proprietario: sviluppatore, quindi amministratore): verificare che sia presente un selettore supportato e che il valore booleano sia `true`, se applicabile. Quindi chiedi all’Amministratore di confermare che l’account disponga di dati per quel selettore, come abilità o tag pubblicati.
6. **Mancano i nomi delle abilità previste** (proprietario: autore): conferma che le abilità sono associate ai contenuti di apprendimento pubblicati visibili dall’Allievo.

## Punto finale 8

**GET/dati/filtri**

**Scopo.** Restituisce i valori di filtro per le etichette di catalogo o le posizioni strutturate. Utilizzare i valori per creare menu di filtro per la ricerca.

**Accesso.** Contesto Allievo: Allievo:read. Contesto amministratore: non supportato.

**Velocità.** 15 richieste al minuto.

**Includi.** Non supportato.

**Parametri.**

| Nome | Necessario | Tipo | Valori consentiti | Descrizione |
| --- | --- | --- | --- | --- |
| testo | Sì | stringa | catalogLabel, strutturatiLocations | Tipo di filtro da restituire |
| locale | No | stringa | Un codice locale supportato dal tuo account | Lingua per i nomi delle posizioni strutturate. Se viene omessa, verrà utilizzata la lingua predefinita. Non modifica i risultati delle etichette del catalogo |

**Regole.**

- catalogLabel restituisce le etichette che gli allievi possono visualizzare. Se l’account non consente agli Allievi di visualizzare le etichette del catalogo, l’elenco dei filtri è vuoto.
- structLocations richiede l&#39;impostazione delle posizioni strutturate per l&#39;account. Senza di esso, la richiesta restituisce un errore 400.

**Esempio di richiesta.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/data/filters?type=structuredLocations&locale=<locale-code> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Risposta.**

```json
{
  "data": {
    "id": "<identifier-for-this-response>",
    "type": "dataFilter",
    "attributes": {
      "filters": [
        {
          "id": "locationId",
          "name": "Locations",
          "value": [
            {
              "id": "<location-id>",
              "countryId": "<country-id>",
              "countryStateId": "<country-state-id>",
              "countryStateCityId": "<country-state-city-id>",
              "country": "<country-name>",
              "state": "<state-name>",
              "city": "<city-name>"
            }
          ]
        }
      ]
    }
  }
}
```

I filtri per etichette del catalogo restituiscono un singolo valore di testo in valore. I filtri di posizione strutturati restituiscono un elenco di oggetti posizione nel valore. Per i percorsi strutturati, l’ID filtro è locationId. Utilizzalo nella ricerca come filter.lo.locationId. I campi countryId, countryStateId e countryStateCityId rimangono invariati in tutte le impostazioni locali. Nei campi Paese, Stato e Città vengono utilizzate le impostazioni internazionali richieste o quelle predefinite se si omettono tali impostazioni.

**Risoluzione dei problemi relativi a questa operazione.**

1. **400 Richiesta non valida per il tipo** (proprietario: sviluppatore): utilizzare catalogLabel o structLocations esattamente come scritto.
2. **400 Richiesta non valida per StructuredLocations** (proprietario: amministratore): chiedere a un amministratore di confermare che i percorsi strutturati siano abilitati per l&#39;account. Le operazioni in questa guida non modificano le impostazioni dell&#39;account.
3. **Filtri vuoti per catalogLabel** (proprietario: amministratore): verifica che le etichette del catalogo esistano e siano visibili agli Allievi nelle impostazioni dell’account.
4. **I nomi dei percorsi non sono nella lingua prevista** (proprietario: sviluppatore, quindi amministratore): verificare un codice locale diverso. Verificare che i nomi delle posizioni siano disponibili in quella lingua per l&#39;account.

## Punto finale 9

**GET/ricerca**

**Scopo.** Esegue la ricerca di contenuti di apprendimento, abilità, distintivi, cataloghi e tag per l’Allievo che ha effettuato l’accesso, utilizzando i parametri di query. Utilizzalo per pagine di ricerca semplici. Per i set di filtri di grandi dimensioni, utilizzare [Endpoint 10](#endpoint-10).

**Accesso.** Contesto Allievo: Allievo:read. Contesto amministratore: non supportato.

**Velocità.** Il riferimento API mostra 10 richieste al minuto. Consideralo come un&#39;etichetta informativa.

**Includi.** Supportata. L&#39;unica relazione di un risultato di ricerca è `model`, pertanto ogni percorso di inclusione deve iniziare con `model`. Separa più tracciati con virgole.

**Parametri.** Per i parametri di matrice, separare più valori con virgole.

| Nome | Necessario | Tipo | Predefinito | Valori consentiti o formato | Descrizione |
| --- | --- | --- | --- | --- | --- |
| includere | No | stringa | Nessuno | `model` o un percorso che inizia con `model` | Aggiunge la risorsa corrispondente alla matrice inclusa. Un valore che non inizia con `model`, ad esempio `course`, restituisce HTTP 400 con il titolo `Model path doesn't exist` |
| pagina[cursore] | No | stringa | Nessuno | Cursore da un collegamento successivo precedente | Ottiene la pagina di risultati successiva |
| page[limit] | No | numero intero | 10 | Fino a 10 | Record per pagina |
| query | No | stringa | Nessuno | Qualsiasi testo di ricerca | Cerca testo |
| filter.loTypes | No | matrice | corso | corso, programma di apprendimento, risorsa formativa, certificazione, badge, abilità, catalogo, tag | Tipi di risultati da restituire |
| filter.catalogIds | No | matrice | Nessuno | ID catalogo | Limita i risultati ai cataloghi elencati |
| filter.learnerState | No | matrice | Nessuno | registrati, completati, avviati, registrati | Stati dell’Allievo da restituire |
| filter.snippetTypes | No | matrice | Nessuno | Uno o più dei seguenti elementi: catalogName, catalogDescription, courseName, courseDescription, courseOverview, courseTag, badgeName, skillName, skillDescription, moduleName, moduleDescription, moduleTag, lpName, lpDescription, lpOverview, jobAidName, jobAidDescription, certificationName, certificationDescription, certificationOverview, note, section, embedLpTag, embedLpDesc, embedLpName, embedLpOverview, certificationTag, lpTag, lpTag recProductName, recRoleName, loMetadata | Campi da cercare |
| ordinamento | No | stringa | rilevanza | pertinenza, nome, -name, -date, valutazione, -rating, efficacia, dateCreated, -dateCreated | Ordinamento |
| filter.skillName | No | matrice | Nessuno | Nomi esatti delle abilità | Limita i risultati alle abilità elencate |
| filter.skill.level | No | matrice | Nessuno | Nomi esatti dei livelli di abilità | Limita i risultati ai livelli di abilità elencati |
| filter.tagName | No | matrice | Nessuno | Nomi esatti dei tag | Limita i risultati ai tag elencati |
| lingua | No | matrice | Nessuno | Codici di lingua, come en, fr o ja | Lingue da includere |
| filter.skill.type | No | stringa | Nessuno | Tipo di competenza | Limita i risultati delle abilità a un tipo di abilità |
| filter.skill.external.all | No | booleano | Nessuno | true o false | Se è true, include tutte le abilità esterne |
| filter.duration.range | No | matrice | Nessuno | Intervalli come 0-200,300-1200 | Intervalli di durata da includere |
| filter.loFormat | No | matrice | Nessuno | Attività, Misto, Aula, Autonomo, Aula virtuale | Formati di consegna da includere |
| filter.ignoreHigherOrderLOEnrollment | No | booleano | falso | true o false | Se è true, elenca i corsi che appartengono a un oggetto di apprendimento di ordine superiore quando l’Allievo vi è iscritto. |
| filter.ignoreEnhancedLP | No | booleano | vero | true o false | Se è false, include programmi di apprendimento avanzati. |
| filter.priceRange | No | matrice | Nessuno | Intervalli come 0-200,300-1200 | Intervalli di prezzi da includere |
| filter.cityName | No | matrice | Nessuno | Nomi città esatti | Limita i risultati alle città elencate |
| filter.lo.locationId | No | matrice | Nessuno | Un percorso di ubicazione con uno, due o tre livelli: paese, paese e stato oppure paese, stato e città | Filtra gli oggetti di apprendimento in base alla posizione. Ottieni gli ID da GET /data/filters con tipo structLocations. Separa i livelli con il carattere barra verticale. Nell&#39;URL, codifica la barra verticale come %7C |
| filter.announGroups | No | matrice | Nessuno | ID gruppo di annunci | Limita i risultati ai gruppi elencati |
| filter.price | No | stringa | Nessuno | gratuito o a pagamento | Oggetti di apprendimento gratuiti o a pagamento |
| matchType | No | stringa | frasi | phrase_and_match, phrase, match, bool | Corrispondenza delle parole della query. Quando mode è advanceSearch, viene accettato solo phrase_and_match |
| modalità | No | stringa | classicSearch | advanceSearch, classicSearch | Modalità di ricerca. advanceSearch richiede matchType=phrase_and_match. Con l’impostazione predefinita matchType (frase), la richiesta restituisce HTTP 400 e il messaggio &quot;La ricerca avanzata non supporta il tipo di corrispondenza a livello di frase&quot;. Un altro valore restituisce HTTP 400 con il titolo `Field Type incorrect` |
| autoCompleteMode | No | booleano | vero | true o false | Passaggio alla modalità Completamento automatico. In modalità AdvanceSearch il servizio lo imposta sempre su true |
| persististSearchHistory | No | booleano | vero | true o false | Salva la query in modo che possa inserire suggerimenti di ricerca |
| con stelo | No | booleano | falso | true o false | Usa la radice delle parole quando si trova una corrispondenza |
| highlightResults | No | booleano | vero | true o false | Evidenzia il testo corrispondente negli snippet |
| sortLanguage | No | matrice | Nessuno | Fino a 4 codici di lingua | Ordine della lingua da utilizzare con gli ordinamenti dei nomi |
| filter.creationDate.range | No | matrice | Nessuno | Un intervallo con inizio e fine in formato ISO 8601 | Intervallo data creazione |
| filter.excludeAdaptiveLps | No | booleano | Nessuno | true o false | Se è true, esclude i programmi di apprendimento adattivo |
| filter.alternateCompleteLo.mode | No | stringa | Nessuno | unione, intersezione | l&#39;unione include elementi di completamento alternativo con risultati normali. l&#39;intersezione restituisce solo gli elementi di completamento alternativo |
| filter.alternateCompleteLo.exclude | No | stringa | Nessuno | completed | Stato dell’Allievo da escludere dai risultati di completamento alternativo |

**Esempio di richiesta.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/search?query=data%20privacy&filter.loTypes=course,learningProgram&filter.learnerState=notenrolled&sort=name&page[limit]=10 HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Risposta.**

```json
{
  "data": [
    {
      "id": "course:77341",
      "type": "searchResult",
      "attributes": {
        "modelType": "learningObject",
        "modelSubType": "course",
        "name": "Example course name",
        "description": "Example description",
        "state": "<state>",
        "snippets": []
      },
      "relationships": {
        "model": {
          "data": {"id": "course:77341", "type": "learningObject"}
        }
      }
    }
  ],
  "meta": {
    "formalCount": 1,
    "informalCount": 0
  },
  "links": {
    "self": "<current-request-link>",
    "next": "<next-link-with-page-cursor>"
  }
}
```

Il meta object include formalCount e informalCount quando il servizio li restituisce. L&#39;oggetto links contiene se stesso e, quando può esistere un&#39;altra pagina, successivo. Utilizza il valore del cursore di pagina[cursore] nel collegamento successivo per caricare la pagina successiva. Una pagina completa può restituire un collegamento successivo anche quando non sono presenti risultati, quindi interrompere quando una pagina restituisce un elenco di dati vuoto o non ha un collegamento successivo.

**Risoluzione dei problemi relativi a questa operazione.**

1. **Pochi o nessun risultato** (proprietario: autore): conferma che il contenuto è pubblicato e visibile agli Allievi. (Proprietario: Amministratore): conferma il catalogo e le impostazioni di visibilità dell’Allievo. (Proprietario: Sviluppatore): rimuovi un filtro alla volta per trovare il filtro che riduce eccessivamente i risultati.
2. **400 Richiesta non valida per un valore** (Proprietario: Sviluppatore): utilizzare i valori consentiti esattamente come sono scritti, incluse le maiuscole e le minuscole, ad esempio notenrolled.
3. **La pagina successiva si ripete o si interrompe in anticipo** (Proprietario: Sviluppatore): utilizza il collegamento successivo più recente. Non riutilizzare un cursore precedente con una query diversa.
4. **Include non aggiunge nulla** (proprietario: sviluppatore, quindi amministratore): inizia senza includere, quindi aggiungi un inclusione alla volta. Chiedi all’Amministratore di confermare che la risorsa correlata sia visibile all’Allievo.
5. **400 con il percorso del modello del titolo non esiste** (proprietario: sviluppatore): il percorso di inclusione deve iniziare con `model`. Utilizzare `include=model`, non un nome di tipo come `course`.
6. **400 quando la modalità è advanceSearch** (proprietario: sviluppatore): inviare `matchType=phrase_and_match` con `mode=advanceSearch`. Il tipo di corrispondenza predefinito viene rifiutato in questa modalità.
7. **429 Troppe richieste** (proprietario: sviluppatore): attendere il valore `Retry-After` prima di riprovare. La frequenza mostrata nel riferimento API è di 10 richieste al minuto e il limite applicato può essere diverso.

## Endpoint 10

**POST /search/query**

**Scopo.** Esegue la stessa ricerca dell&#39;[endpoint 9](#endpoint-9), con il testo e i filtri di ricerca in un corpo JSON. Usalo quando disponi di molti valori di filtro o desideri inviare elenchi di filtri strutturati.

**Accesso.** Contesto Allievo: Allievo:read. Contesto amministratore: non supportato.

**Velocità.** 20 richieste al minuto.

**Includi.** Supportata. Impostare Includi nell&#39;URL.

**Percorso di ciascuna impostazione.** Impostate le opzioni include, page[cursor], page[limit] e ordina solo nell&#39;URL. Il servizio sostituisce eventuali valori per queste quattro impostazioni nel corpo con i valori URL (o i valori predefiniti), pertanto i valori del corpo per queste quattro impostazioni non hanno alcun effetto. Imposta il testo e i filtri di ricerca nel corpo.

**Parametri URL.**

| Nome | Necessario | Tipo | Predefinito | Descrizione |
| --- | --- | --- | --- | --- |
| includere | No | stringa | Nessuno | Modelli correlati separati da virgole |
| pagina[cursore] | No | stringa | Nessuno | Cursore da un collegamento successivo precedente |
| page[limit] | No | numero intero | 10 | Record per pagina. Fino a 10 |
| ordinamento | No | stringa | rilevanza | Stessi valori consentiti per l&#39;operazione di ricerca GET |

**Corpo della richiesta (pronto per essere incollato).** Il corpo è facoltativo. È un oggetto JSON piatto. Sostituisci i valori di esempio prima di inviare la richiesta.

```json
{
  "query": "data privacy",
  "filter.loTypes": ["course", "learningProgram"],
  "filter.learnerState": ["notenrolled"],
  "filter.loFormat": ["Self Paced", "Virtual Classroom"],
  "language": ["en"],
  "matchType": "phrase_and_match",
  "highlightResults": true
}
```

**Campi corpo.** Il corpo contiene il testo e i filtri di ricerca. Inserisci ciascun campo al livello superiore dell’oggetto JSON, come nell’esempio. Non eseguire il wrapping dei campi in un oggetto dati o attributi, anche se il modello searchQuery nel riferimento API mostra tale struttura. I nomi dei campi corrispondono ai nomi dei parametri nell&#39;endpoint [9](#endpoint-9), ad eccezione delle quattro impostazioni solo URL precedenti. Il riferimento API elenca i filtri di consiglio, disponibilità e sessione nel modello di corpo senza descrizioni, pertanto questa guida non li documenta. Verificare ogni campo utilizzato nell&#39;account di prova prima di utilizzarlo nella produzione.

- Testo di ricerca: query
- Tipi e cataloghi: filter.loTypes, filter.catalogIds
- Stati dell’Allievo: filter.learnerState
- Campi da cercare: filter.snippetTypes
- Abilità e tag: filter.skillName, filter.skill.level, filter.skill.type, filter.skill.external.all, filter.tagName
- Lingue: lingua, sortLanguage
- Durata e prezzo: filter.duration.range, filter.priceRange, filter.price
- Consegna e iscrizione: filter.loFormat, filter.ignoreHigherOrderLOEnrollment, filter.ignoreEnhancedLP, filter.excludeAdaptiveLps
- Posizione e gruppi: filter.cityName, filter.lo.locationId, filter.announGroups
- Data di creazione: filter.creationDate.range
- Completamento alternativo: filter.alternateCompleteLo.mode, filter.alternateCompleteLo.exclude
- Corrispondenza e visualizzazione: matchType, stemmed, highlightResults, persistSearchHistory

**Esempio di richiesta (URL).**

```http
POST https://learningmanager.adobe.com/primeapi/v2/search/query?page[limit]=10&sort=name HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Quindi invia il corpo pronto per incollare mostrato sopra.

**Risposta.** La risposta corrisponde all&#39;[endpoint 9](#endpoint-9): una matrice di dati di risultati di ricerca, con conteggi dei metadati e un collegamento successivo quando sono presenti più risultati.

**Confermare il risultato.** Verificare che i risultati corrispondano alla query e ai filtri inviati. Nell’account di prova, confronta un risultato con la stessa ricerca nell’esperienza dell’Allievo.

**Risoluzione dei problemi relativi a questa operazione.**

1. **400 Richiesta non valida per un valore del corpo** (proprietario: sviluppatore): controllare i valori consentiti per filter.loTypes, filter.learnerState, filter.loFormat e matchType. Correggi il valore prima di inviare nuovamente la richiesta.
2. **L&#39;ordinamento o le dimensioni della pagina nel corpo non sono validi** (proprietario: sviluppatore): sposta la pagina[limit], la pagina[cursor], includi e ordina l&#39;URL.
3. **I risultati non riflettono i filtri** (Proprietario: Sviluppatore): verificare che il corpo sia JSON valido, che i nomi dei campi corrispondano all&#39;elenco precedente e che le matrici utilizzino la sintassi di matrice JSON.
4. **Risultati vuoti** (proprietario: Autore, quindi Amministratore): seguire gli stessi controlli dell&#39;[Endpoint 9](#endpoint-9).
5. **429 Troppe Richieste** (Proprietario: Sviluppatore): attendi prima di riprovare. Il limite è di 20 richieste al minuto.

## Punto finale 11

**GET/ricerca/suggerimenti**

**Scopo.** Restituisce i suggerimenti di ricerca per una casella di ricerca. Utilizza la proprietà learnerHistory per suggerimenti basati sulle ricerche dell’Allievo e la proprietà accountHistory per ricerche popolari nell’account.

**Accesso.** Contesto Allievo: Allievo:read. Contesto amministratore: non supportato.

**Velocità.** 20 richieste al minuto.

**Includi.** Non supportato.

**Parametri.**

| Nome | Necessario | Tipo | Predefinito | Valori consentiti | Descrizione |
| --- | --- | --- | --- | --- | --- |
| limite | No | numero intero | 10 | Fino a 10 per accountHistory. Il riferimento API elenca fino a 200 per learnerHistory | Numero di suggerimenti da restituire |
| sugionType | No | stringa | learnerHistory | learnerHistory, accountHistory | Fonte dei suggerimenti |
| query | No | stringa | Nessuno | Qualsiasi testo di ricerca | Testo corrispondente. Il riferimento API indica che funziona solo con accountHistory |
| lingua | No | matrice | Nessuno | Codici di lingua, ad esempio en, fr o ja. Separare più valori con virgole | Lingue da considerare |

**Esempio di richiesta.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/search/suggestions?suggestionType=accountHistory&query=data%20privacy&limit=10&language=en HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Risposta.** L&#39;array di dati contiene risorse searchSuggestion. Il riferimento API non elenca i nomi degli attributi, quindi confermare i campi nella risposta al test.

**Risoluzione dei problemi relativi a questa operazione.**

1. **learnerHistory non restituisce suggerimenti** (proprietario: sviluppatore): verificare che le chiamate di ricerca salvino la query. Utilizzare persistSearchHistory=true, che è l&#39;impostazione predefinita, in [Endpoint 9](#endpoint-9) o [Endpoint 10](#endpoint-10). Quindi esegui il test con un Allievo che ha eseguito delle ricerche.
2. **accountHistory non restituisce suggerimenti** (proprietario: amministratore): accountHistory utilizza ricerche popolari nell&#39;account. Conferma che l’account ha un’attività di ricerca, quindi prova a eseguire una query più breve.
3. **400 Richiesta non valida per il limite** (proprietario: sviluppatore): utilizza al massimo 10 per accountHistory. Usa fino a 200 per learnerHistory.
4. **Il testo della query non ha effetto** (proprietario: sviluppatore): invia sugionType=accountHistory con la query. Il riferimento API indica che la query funziona solo con accountHistory.
5. **401 Non autorizzato** (Proprietario: Sviluppatore, quindi Amministratore dell&#39;integrazione): seguire i passaggi relativi al token e alle autorizzazioni in [Endpoint 1](#endpoint-1).
6. **429 Troppe Richieste** (Proprietario: Sviluppatore): attendi prima di riprovare. Il limite è di 20 richieste al minuto. Annulla la digitazione in modo che ogni tasto non invii una richiesta.

## Punto finale 12

**GET /social/search**

**Scopo.** Esegue la ricerca nelle bacheche di apprendimento social e nei post per l’Allievo connesso. Utilizzalo per una pagina di ricerca della community.

**Accesso.** Contesto Allievo: Allievo:read. Contesto amministratore: non supportato.

**Velocità.** 15 richieste al minuto.

**Includi.** Supportata. Separare più valori con virgole.

**Parametri.**

| Nome | Necessario | Tipo | Predefinito | Valori consentiti | Descrizione |
| --- | --- | --- | --- | --- | --- |
| includere | No | stringa | Nessuno | Nomi di modelli separati da virgole | Aggiunge risorse correlate all&#39;array incluso |
| pagina[cursore] | No | stringa | Nessuno | Cursore da un collegamento successivo precedente | Ottiene la pagina di risultati successiva |
| page[limit] | No | numero intero | 10 | Fino a 10 | Record per pagina |
| query | No | stringa | Nessuno | Qualsiasi testo di ricerca | Cerca testo |
| filter.socialTypes | No | matrice | scheda madre | bacheca, post | Tipo di risultato sociale. Invia un valore per richiesta |
| filter.snippetTypes | No | matrice | Nessuno | Il riferimento API non elenca i valori consentiti per questa operazione | Campi da cercare |
| ordinamento | No | stringa | rilevanza | rilevanza | È disponibile solo l&#39;ordinamento della pertinenza |
| lingua | No | matrice | Nessuno | Codici di lingua, come en | Lingue da considerare |
| restrictedScopeWrite | No | booleano | falso | true o false | Applica la ricerca alle bacheche in cui l’Allievo ha l’autorizzazione Scrittura, come descritto nel riferimento API |
| boardId | No | stringa | Nessuno | ID bacheca | Limita la ricerca a una bacheca. Funziona solo quando filter.socialTypes è post |

**Esempio di richiesta.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/search?query=onboarding&filter.socialTypes=post&boardId=<board-id>&page[limit]=10 HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Risposta.** I risultati utilizzano il tipo searchResult, come nell&#39;[endpoint 9](#endpoint-9). Il riferimento API non indica gli attributi inclusi nei risultati social, pertanto controlla i campi nella risposta al test.

```json
{
  "data": [
    {
      "id": "<board-or-post-id>",
      "type": "searchResult",
      "attributes": {
        "modelType": "board",
        "name": "<board-name>"
      },
      "relationships": {
        "model": {
          "data": {"id": "<board-or-post-id>", "type": "board"}
        }
      }
    }
  ]
}
```

I valori riportati sopra sono esempi.

**Risoluzione dei problemi relativi a questa operazione.**

1. **I post non vengono visualizzati** (proprietario: sviluppatore): confermare che filter.socialTypes è post. Invia un valore filter.socialTypes per richiesta.
2. **boardId viene ignorato** (Proprietario: Sviluppatore): boardId funziona solo quando filter.socialTypes è post. Rimuovilo per le ricerche da bacheca.
3. **Manca una bacheca o un post** (Proprietario: Amministratore): verifica che l’Allievo abbia accesso alla bacheca nelle impostazioni dell’Amministratore. Il riferimento API non descrive le regole di accesso per le bacheche.
4. **Risultati imprevisti con restrictedScopeWrite** (proprietario: amministratore): verificare per quali bacheche l’allievo dispone dell’autorizzazione in scrittura. Quindi eseguire il test con e senza il parametro.
5. **Risultati vuoti per una query valida** (proprietario: sviluppatore, quindi amministratore): rimuovere i filtri della lingua e dei frammenti, quindi aggiungerli di nuovo uno alla volta. Conferma che il contenuto della bacheca o del post è pubblicato e visibile all’Allievo.
6. **401 Non autorizzato** (Proprietario: Sviluppatore, quindi Amministratore dell&#39;integrazione): seguire i passaggi relativi al token e alle autorizzazioni in [Endpoint 1](#endpoint-1).
7. **429 Troppe Richieste** (Proprietario: Sviluppatore): attendi prima di riprovare. Il limite è di 15 richieste al minuto.

## Punto finale 13

**GET /uploadInfo**

**Scopo.** Restituisce informazioni sull&#39;aggiornamento del contenuto. Il riferimento API non definisce i campi di risposta, quindi confermarli nell&#39;account di test prima di crearli.

**Accesso.** Contesto Allievo: Allievo:read. Contesto amministratore: non supportato.

**Velocità.** 15 richieste al minuto.

**Includi.** Non supportato.

**Parametri.** Nessun parametro di query.

**Esempio di richiesta.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/uploadInfo HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Risposta.** La risposta è un oggetto vuoto o un set di dettagli di caricamento. Il riferimento API non definisce i campi dei dettagli di caricamento, quindi non codificarli.

**Risoluzione dei problemi relativi a questa operazione.**

1. **È stato restituito un oggetto vuoto** (proprietario: sviluppatore): un oggetto vuoto è una risposta valida nel riferimento API. Non trattarlo come un errore di per sé. Confermare il comportamento previsto nell&#39;account di prova prima di fare affidamento su di esso.
2. **401 Non autorizzato** (Proprietario: Sviluppatore, quindi Amministratore dell&#39;integrazione): seguire i passaggi relativi al token e alle autorizzazioni in [Endpoint 1](#endpoint-1).
3. **429 Troppe Richieste** (Proprietario: Sviluppatore): attendi prima di riprovare. Il limite è di 15 richieste al minuto.

## Punto finale 14

**GET /uploadSignature**

**Scopo.** Restituisce una firma per il valore to_sign inviato. Usalo quando il flusso di caricamento del contenuto richiede un valore firmato.

**Accesso.** Contesto Allievo: Allievo:read. Contesto amministratore: non supportato.

**Velocità.** 15 richieste al minuto.

**Includi.** Non supportato.

**Parametri.**

| Nome | Necessario | Tipo | Valori consentiti | Descrizione |
| --- | --- | --- | --- | --- |
| to_sign | Sì | stringa | Qualsiasi stringa | Valore to_sign da firmare. Il riferimento API non ne descrive il formato |
| datetime | Sì | stringa | Qualsiasi stringa | Valore di data e ora per la richiesta. Il riferimento API non ne descrive il formato |

**Esempio di richiesta.** URL-codifica entrambi i valori.

```http
GET https://learningmanager.adobe.com/primeapi/v2/uploadSignature?to_sign=<url-encoded-to-sign-value>&datetime=<url-encoded-datetime-value> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Risposta.** Il campo Firma si trova al livello superiore della risposta. La risposta non è racchiusa in un oggetto dati.

```json
{
  "Signature": "<signature-value>"
}
```

**Risoluzione dei problemi relativi a questa operazione.**

1. **400 Richiesta non valida** (proprietario: sviluppatore): sono richiesti sia to_sign che datetime. Controllare i nomi dei parametri e codificare con URL entrambi i valori.
2. **Firma mancante nella risposta** (proprietario: sviluppatore): confermare che la risposta è l&#39;oggetto Signature precedente e che si sta chiamando il percorso uploadSignature anziché uploadInfo.
3. **Il caricamento è stato rifiutato dopo l&#39;utilizzo della firma** (proprietario: sviluppatore): il riferimento API non descrive per quanto tempo una firma rimane valida o il modo in cui viene verificata dalla destinazione di caricamento. Richiedi una nuova firma per ogni tentativo di caricamento anziché riutilizzare una precedente.
4. **401 Non autorizzato** (Proprietario: Sviluppatore, quindi Amministratore dell&#39;integrazione): seguire i passaggi relativi al token e alle autorizzazioni in [Endpoint 1](#endpoint-1).
5. **429 Troppe Richieste** (Proprietario: Sviluppatore): attendi prima di riprovare. Il limite è di 15 richieste al minuto.

## Punto finale 15

**GET /elthor/check**

**Scopo.** Verifica se è supportata una versione dell&#39;app desktop (Elthor). La risposta restituisce un valore ok true o false.

**Accesso.** Contesto Allievo: non supportato. Contesto amministratore: admin:read.

**Velocità.** Il riferimento API non elenca un limite di velocità per questa operazione.

**Includi.** Non supportato.

**Parametri.**

| Nome | Necessario | Tipo | Valori consentiti | Descrizione |
| --- | --- | --- | --- | --- |
| versione | Sì | stringa | Quattro numeri interi separati da punti, ad esempio 1.0.1.325 | Versione dell&#39;app desktop da controllare |

**Esempio di richiesta.** L&#39;operazione non ha un corpo di richiesta.

```http
GET https://learningmanager.adobe.com/primeapi/v2/elthor/check?version=1.0.1.325 HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <admin-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Risposta.** La risposta è un oggetto piatto. Non è racchiuso in un oggetto dati.

```json
{
  "ok": true
}
```

**Significato del risultato.** Il riferimento API non definisce la regola dietro il valore ok. Non utilizzare questo risultato come unico controllo della versione. Conferma il comportamento previsto con il contatto ALM prima di fare affidamento su di esso.

**Risoluzione dei problemi relativi a questa operazione.**

1. **400 Richiesta non valida** (proprietario: sviluppatore): la versione deve avere esattamente quattro numeri interi separati da punti, ad esempio 1.0.1.325. Rimuovi lettere, spazi e prefissi come v.
2. **ok è false per una versione che prevedi di superare** (Proprietario: Sviluppatore): verifica che la stringa della versione corrisponda alla versione segnalata dall&#39;app desktop. Quindi confermare il comportamento previsto con il contatto ALM, come descritto in precedenza.
3. **401 Non autorizzato** (Proprietario: Sviluppatore, quindi Amministratore dell&#39;integrazione): questa operazione richiede un token admin-context con amministratore:read. Segui i passaggi relativi a token e autorizzazioni nell&#39;endpoint [1](#endpoint-1). L&#39;Autore non può concedere questo ambito.

## Punto finale 16

**GET /bulkimport/cansync**

**Scopo.** Verifica se l&#39;esecuzione dell&#39;importazione in blocco può ora accettare file di contenuto o metadati. Chiamare questa operazione prima di copiare i file nella cartella FTP. Il riferimento API indica di copiare questi file solo dopo il risultato positivo.

**Accesso.** Contesto Allievo: non supportato. Contesto amministratore: admin:write. Questa operazione utilizza una richiesta GET, ma richiede l&#39;ambito admin:write.

**Velocità.** Il riferimento API non elenca un limite di velocità per questa operazione.

**Includi.** Non supportato.

**Parametri.**

| Nome | Necessario | Tipo | Valori consentiti | Descrizione |
| --- | --- | --- | --- | --- |
| migrationProjectId | No | numero intero | ID del progetto di migrazione | Obbligatorio quando nell’account sono abilitati più progetti di migrazione API o quando si desidera impostare come destinazione un progetto specifico |

**Esempio di richiesta.** L&#39;operazione non ha un corpo di richiesta.

```http
GET https://learningmanager.adobe.com/primeapi/v2/bulkimport/cansync?migrationProjectId=<migration-project-id> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <admin-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Risposta.** Il risultato contiene un codice di risultato ed entrambi i risultati utilizzano il formato di errore descritto in [Risoluzione degli errori](#troubleshoot-errors).

- **Operazione riuscita:** HTTP 200 con codice BULKIMPORT_CAN_SYNC_NOW. Copia i file solo dopo aver ottenuto questo risultato.
- **Non pronto:** un errore con il codice BULKIMPORT_ERROR_CANNOT_SYNC e un messaggio dettagliato che ne spiega il motivo.

Leggere il codice, non solo lo stato HTTP. Il riferimento API elenca la risposta corretta come oggetto vuoto, quindi utilizzare il codice per distinguere i risultati.

**Risoluzione dei problemi relativi a questa operazione.**

1. **BULKIMPORT_ERROR_CANNOT_SYNC restituito** (proprietario: sviluppatore): leggere il messaggio di dettaglio per il motivo. Quindi chiedi a un amministratore di confermare che la configurazione dell&#39;importazione in blocco per l&#39;account sia corretta (Proprietario: Amministratore). Riprova dopo che l&#39;amministratore ha confermato.
2. **Sono abilitati più progetti di migrazione API** (proprietario: sviluppatore): aggiungi migrationProjectId alla richiesta.
3. **I file sono stati copiati prima del risultato positivo** (proprietario: sviluppatore): rimuovere i file copiati dalla cartella FTP, richiamare nuovamente questa operazione e copiare i file solo dopo BULKIMPORT_CAN_SYNC_NOW.
4. **401 Non autorizzato** (Proprietario: Sviluppatore, quindi Amministratore dell&#39;integrazione): il token richiede l&#39;ambito amministratore:write. Un token Allievo non funziona per questa operazione. Segui i passaggi relativi a token e autorizzazioni nell&#39;endpoint [1](#endpoint-1).

## Punto finale 17

**GET/bulkimport/runStatus**

**Scopo.** Restituisce lo stato di un&#39;esecuzione dell&#39;importazione in blocco. Quando un processo include un file di errore, la risposta include un collegamento temporaneo per il download.

**Accesso.** Contesto Allievo: non supportato. Contesto amministratore: admin:write.

**Velocità.** Il riferimento API non elenca un limite di velocità per questa operazione.

**Includi.** Non supportato.

**Parametri.**

| Nome | Necessario | Tipo | Valori consentiti | Descrizione |
| --- | --- | --- | --- | --- |
| migrationProjectId | Sì | numero intero | ID del progetto di migrazione | Progetto di migrazione API proprietario dell’esecuzione |
| sprintId | Sì | numero intero | ID sprint per il progetto di migrazione | Lo sprint che contiene l&#39;esecuzione |
| sprintRunId | Sì | numero intero | ID esecuzione sprint per lo sprint | Esecuzione da controllare |

**Esempio di richiesta.** L&#39;operazione non ha un corpo di richiesta.

```http
GET https://learningmanager.adobe.com/primeapi/v2/bulkimport/runStatus?migrationProjectId=<migration-project-id>&sprintId=<sprint-id>&sprintRunId=<sprint-run-id> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <admin-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Risposta.** Una risposta corretta include il titolo MIGRATION_STATUS_RETRIEVED_SUCCESSFULLY e un oggetto migrationStatusResponse. Il riferimento API non definisce i campi all&#39;interno di migrationStatusResponse.

```json
{
  "status": "<status-value>",
  "title": "MIGRATION_STATUS_RETRIEVED_SUCCESSFULLY",
  "migrationStatusResponse": {
    "jobList": [
      {
        "errorCsvLink": "<temporary-download-link>",
        "errorLogLink": "<temporary-download-link>"
      }
    ]
  }
}
```

**Download dei collegamenti.** I valori errorCsvLink e errorLogLink sono collegamenti temporanei. Scadono 7 giorni dopo la generazione della risposta. Se un campo del collegamento manca o è vuoto per un processo, la risposta non dispone di alcun collegamento di download per tale processo.

**Risoluzione dei problemi relativi a questa operazione.**

1. **400 Richiesta non valida** (proprietario: sviluppatore): tutti e tre gli ID sono obbligatori. Utilizza gli ID di esecuzione del progetto di migrazione, dello sprint e dello sprint che appartengono alla stessa esecuzione.
2. **Collegamento di download scaduto o accesso negato** (proprietario: sviluppatore): richiamare l&#39;operazione per ottenere un nuovo collegamento. Scarica il file immediatamente, perché i collegamenti scadono dopo 7 giorni.
3. **Nessun collegamento di download per un processo** (proprietario: sviluppatore): controllare la voce jobList per il processo previsto. Un campo del collegamento mancante o vuoto indica che la risposta non ha alcun collegamento per il processo.
4. **401 Non autorizzato** (Proprietario: Sviluppatore, quindi Amministratore dell&#39;integrazione): il token richiede l&#39;ambito amministratore:write. Segui i passaggi relativi a token e autorizzazioni nell&#39;endpoint [1](#endpoint-1).

## Punto finale 18

**POST /bulkimport/startrun**

**Scopo.** Avvia un&#39;operazione di importazione in blocco. Un ordine tipico consiste nel controllare i file con [endpoint 16](#endpoint-16), copiare i file nella cartella FTP, avviare l&#39;esecuzione qui e quindi verificare lo stato di avanzamento con [endpoint 17](#endpoint-17).

**Accesso.** Contesto Allievo: non supportato. Contesto amministratore: admin:write.

**Velocità.** Il riferimento API non elenca un limite di velocità per questa operazione.

**Includi.** Non supportato.

**Parametri.** Tutti i parametri sono parametri di query. L&#39;operazione non ha un corpo di richiesta.

| Nome | Necessario | Tipo | Predefinito | Valori consentiti | Descrizione |
| --- | --- | --- | --- | --- | --- |
| lockaccount | No | booleano | falso | true o false | Impostare su true per bloccare l&#39;account all&#39;avvio dell&#39;esecuzione. Il valore predefinito false non blocca l’account |
| catalogid | No | numero intero | -1 | ID catalogo | Catalogo di destinazione per l&#39;esecuzione. Il valore predefinito -1 è elencato nel riferimento API |
| migrationProjectId | No | numero intero | Nessuno | ID del progetto di migrazione | Obbligatorio quando nell’account è abilitato più di un progetto di migrazione API o quando si desidera avviare un progetto specifico |

**Esempio di richiesta.** L&#39;operazione non ha un corpo di richiesta.

```http
POST https://learningmanager.adobe.com/primeapi/v2/bulkimport/startrun?lockaccount=false&migrationProjectId=<migration-project-id> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <admin-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Risposta.** Una risposta corretta include il titolo BULKIMPORT_RUN_INITIATED_SUCCESSFULLY e un oggetto di origine. L&#39;oggetto migrationInfo contiene i dettagli dell&#39;esecuzione. Il riferimento API non ne definisce i campi.

```json
{
  "status": "<status-value>",
  "title": "BULKIMPORT_RUN_INITIATED_SUCCESSFULLY",
  "source": {
    "info": "Success",
    "migrationInfo": {}
  }
}
```

**Utilizza un account di prova.** L’avvio di un’esecuzione modifica il contenuto. L’impostazione di lockaccount su true blocca anche l’account all’avvio dell’esecuzione. Verificare prima entrambe le impostazioni in un account di prova.

**Risoluzione dei problemi relativi a questa operazione.**

1. **L&#39;esecuzione non viene avviata** (proprietario: sviluppatore): leggere il messaggio di dettaglio nell&#39;errore. Quindi chiamare [Endpoint 16](#endpoint-16) per confermare che i file possono essere sincronizzati e riprovare.
2. **Sono abilitati più progetti di migrazione API** (proprietario: sviluppatore): aggiungi migrationProjectId alla richiesta.
3. **L&#39;account è bloccato dopo l&#39;avvio dell&#39;esecuzione** (Proprietario: Amministratore): lockaccount=true blocca l&#39;account all&#39;avvio dell&#39;esecuzione. Utilizzare false a meno che non sia necessario il blocco. Chiedi a un amministratore di confermare lo stato di blocco dell&#39;account nell&#39;interfaccia utente amministratore prima di modificarlo.
4. **Impossibile visualizzare l&#39;avanzamento dell&#39;esecuzione** (Proprietario: Sviluppatore): chiamare [Endpoint 17](#endpoint-17) con gli ID di esecuzione sprint e sprint per l&#39;esecuzione. Il riferimento API non indica dove trovare questi ID, quindi confermarli con l&#39;amministratore (proprietario: amministratore).
5. **401 Non autorizzato** (Proprietario: Sviluppatore, quindi Amministratore dell&#39;integrazione): il token richiede l&#39;ambito amministratore:write. Segui i passaggi relativi a token e autorizzazioni nell&#39;endpoint [1](#endpoint-1).

## Risoluzione degli errori

Ogni risposta di errore include un codice di stato HTTP. Il corpo può anche includere un nome di errore, un titolo o un messaggio di dettaglio. Il formato del corpo può variare a seconda dell&#39;operazione, quindi leggere l&#39;intero corpo prima di modificare la richiesta.

Alcune risposte di esito positivo restituiscono anche un codice di risultato, ad esempio i risultati dell&#39;importazione in blocco in [Endpoint 16](#endpoint-16), [Endpoint 17](#endpoint-17) e [Endpoint 18](#endpoint-18). Leggere il codice insieme allo stato.

### Codici di stato HTTP

| Stato | Cosa significa | Da dove iniziare | Proprietario |
| --- | --- | --- | --- |
| 200 OK | La richiesta è riuscita. Alcune operazioni restituiscono anche un titolo o un codice di risultato nel corpo. | Leggere il corpo del titolo o del codice. | Sviluppatore |
| 400 Bad Request | Parametro, valore di percorso o valore del corpo mancante, non valido o non consentito. Alcune operazioni restituiscono anche un errore denominato. | Segui i passaggi per 400 errori nella sezione [Passaggi per qualsiasi richiesta non valida 400](#steps-for-any-400-bad-request). | Sviluppatore, quindi Autore o Amministratore quando l’errore assegna un nome a una condizione di dati |
| 401 Non autorizzato | Token mancante, scaduto o non corrispondente al ruolo o all&#39;ambito necessario per l&#39;operazione. | Segui i passaggi per 401 errori nella sezione [Passaggi per qualsiasi 401 non autorizzato](#steps-for-any-401-unauthorized). | Sviluppatore, quindi Amministratore dell’integrazione o Amministratore |
| 429 Troppe Richieste | Le richieste per l&#39;operazione superano il limite nel riferimento API. | Attendi, quindi riprova più lentamente. | Sviluppatore |
| 500 e superiori | ALM non ha completato la richiesta. | Riprova più tardi. Se l&#39;errore persiste, contattare il supporto ALM con l&#39;ora e l&#39;endpoint. | Sviluppatore, quindi supporto ALM |

### Errori denominati

Cercare il nome nel corpo della risposta. I proprietari di ogni nome sono elencati nelle operazioni di risoluzione dei problemi.

| Nome | Stato | Dove viene visualizzato |
| --- | --- | --- |
| ERRATE_FILTER | 400 | [Endpoint 7](#endpoint-7) |
| OBJECT_DOMAIN_EXIST | 400 | [Endpoint 6](#endpoint-6) |
| ERROR_NOT_ENROLLED | 400 | [Endpoint 4](#endpoint-4) |
| ERROR_NOT_COMPLETED | 400 | [Endpoint 4](#endpoint-4) |
| ERROR_NOT_eligible_FOR_ROLLBACK | 400 | [Endpoint 4](#endpoint-4) |
| ERROR_NOT_FOUND | 400 | [Endpoint 4](#endpoint-4) |
| ERROR_BAD_REQUEST | 400 | [Endpoint 4](#endpoint-4) |
| BULKIMPORT_ERROR_CANNOT_SYNC | Risposta di errore | [Endpoint 16](#endpoint-16) |

I risultati di successo utilizzano anche i codici dei risultati. Considera questi codici come operazioni riuscite e non come errori.

| Codice | Dove viene visualizzato | Significato |
| --- | --- | --- |
| BULKIMPORT_CAN_SYNC_NOW | [Endpoint 16](#endpoint-16) | Il controllo è stato superato e la sincronizzazione può iniziare ora. Restituito con HTTP 200. |
| MIGRATION_STATUS_RETRIEVED_SUCCESSFULLY | [Endpoint 17](#endpoint-17) | È stato restituito lo stato di esecuzione. |
| BULKIMPORT_RUN_INITIATED_SUCCESSFULLY | [Endpoint 18](#endpoint-18) | L&#39;esecuzione è iniziata. |

### Passaggi per qualsiasi richiesta 400 non valida

1. Leggere il nome dell&#39;errore o il messaggio di dettaglio nel corpo della risposta. (Proprietario: Sviluppatore)
2. Confrontare la richiesta con la tabella Parametri per l&#39;operazione. Controlla l’ortografia di ciascun nome, i valori richiesti, i valori consentiti e il tipo di ciascun valore. (Proprietario: Sviluppatore)
3. Controlla i valori e gli ID del percorso. Verifica che ogni ID sia del tipo corretto, che l’oggetto esista e appartenga all’account a cui hai effettuato l’accesso. Confermare di aver chiamato l&#39;host regionale dell&#39;account. (Proprietario: Sviluppatore)
4. Rimuovere i parametri facoltativi e richiamare nuovamente l&#39;operazione. Quindi aggiungeteli di nuovo uno alla volta per trovare quello che causa l&#39;errore. (Proprietario: Sviluppatore)
5. Se l’errore assegna un nome a una condizione di dati, ad esempio l’iscrizione, il completamento o un’impostazione, controlla tale condizione nell’interfaccia utente per Amministratori o Autori. Utilizzare il proprietario elencato nei passaggi dell&#39;operazione. Un errore di formato o di tipo non ha una correzione dell&#39;interfaccia utente, quindi correggi la richiesta. (Proprietario: Amministratore o Autore)
6. Se la richiesta è valida e l&#39;errore continua, contatta il supporto ALM. Includere l&#39;ora, l&#39;endpoint, i nomi dei parametri e il nome di errore o il messaggio di dettaglio. Non includere token e dati personali. (Proprietario: Sviluppatore)

### Passaggi per qualsiasi 401 non autorizzato

1. Conferma che la richiesta include un&#39;intestazione di autorizzazione con un token di connessione e che il token non è scaduto. Non incollare mai token in biglietti, documenti o registri. (Proprietario: Sviluppatore)
2. Confermare l&#39;host regionale. Utilizza l’host regionale dell’account per Autorizza e per ogni richiesta. (Proprietario: Sviluppatore)
3. Confermare il contesto del ruolo. Utilizzare un token Allievo per le operazioni degli Allievi e un token Amministratore per le operazioni degli Amministratori, come illustrato nella riga Accesso di ogni sezione. (Proprietario: Sviluppatore)
4. Conferma gli ambiti. Il token deve includere l&#39;ambito necessario per l&#39;operazione: Allievo:read, Allievo:write, Amministratore:read o Amministratore:write. Gli ambiti sono concessioni OAuth, non ruoli account, quindi l’Autore non può aggiungerli. Chiedi a un Amministratore dell’integrazione di confermare la concessione. Consulta [Dipendenze dell&#39;amministratore, dell&#39;autore e dell&#39;impostazione dell&#39;integrazione](#admin-author-and-integration-setup-dependencies). (Proprietario: Amministratore dell’integrazione)
5. Conferma il ruolo dell&#39;utente. Le operazioni di amministrazione richiedono un utente con il ruolo di amministratore. Un Autore non può sostituire le autorizzazioni. Chiedi a un amministratore di confermare il ruolo nell’interfaccia utente amministratore. (Proprietario: Amministratore)
6. Autorizza nuovamente con il ruolo e gli ambiti corretti, tramite Seleziona ruolo e Autorizza nel riferimento API Swagger o tramite il flusso OAuth. Quindi richiama l&#39;operazione. (Proprietario: Sviluppatore)
7. Se l&#39;errore continua, contattare il supporto ALM con l&#39;ora, l&#39;endpoint e il corpo della risposta. Escludi token. (proprietario: Sviluppatore, quindi supporto ALM)

## Note importanti sull’utilizzo

- **Verifica prima di modificare i dati.** Utilizzare un account di test per le operazioni che modificano dati o attività record, ad esempio `refreshCompletion`, `jobAidDownloaded`, `startrun` e qualsiasi modifica dell&#39;amministratore.
- **Leggi codice risultato.** Le operazioni di importazione in blocco possono restituire un esito positivo o un errore nel corpo. Leggere il codice insieme allo stato HTTP. Consulta [Risoluzione degli errori](#troubleshoot-errors).
- **Controllare l&#39;ambito per le operazioni di GET.** Alcune operazioni di GET richiedono ambiti di scrittura. `GET /bulkimport/cansync` e `GET /bulkimport/runStatus` utilizzano l&#39;amministratore :write. Controllare la riga di Access in ogni sezione.
- **Invia più valori come elenco separato da virgole.** Ad esempio: corso,programma di apprendimento. Il riferimento API non mostra un formato con parametri ripetuti, quindi verificare ogni filtro di matrice nell&#39;account di test.
- **Utilizzare il cursore dall&#39;oggetto links.** I cursori consentono di spostarsi in un set di risultati. Non memorizzarle come checkpoint per la sincronizzazione. Vedere [Convenzioni, impaginazione, ordinamento e limiti](#conventions-pagination-sorting-and-limits).
- **Prevista scadenza dei collegamenti di download.** I collegamenti di download restituiti entro `GET /bulkimport/runStatus` scadono 7 giorni dopo la generazione della risposta.
- **Mantenere privati i token.** Invia token solo nell’intestazione Autorizzazione. Non includere URL, registri, schermate e ticket di supporto.
- **Rispettare i valori di velocità.** Ogni sezione operazione elenca il valore delle richieste al minuto. Il riferimento API non descrive in dettaglio il funzionamento dell&#39;imposizione, quindi aggiungi ritardi e tentativi all&#39;app.
- **Sono previste forme di risposta diverse.** La maggior parte delle risposte utilizza il formato JSON:API. Il controllo app desktop, la firma di caricamento e le operazioni di importazione in blocco restituiscono oggetti più semplici e `GET /go` restituisce un reindirizzamento. In ogni sezione vengono visualizzati i campi.
- **Utilizzare ISO 8601 per le date.** I filtri e i campi data utilizzano il formato ISO 8601 mostrato in ogni sezione.
- **Dati Allievo di Protect.** Alcuni risultati includono dati personali, ad esempio indirizzi e-mail. Archivia solo ciò di cui hai bisogno la tua app.

## Creare flussi di lavoro comuni

I flussi di lavoro seguenti mostrano come si integrano le operazioni. Prima di eseguire il test di ognuno in un account di test.

### Pagina di ricerca Allievo

1. Chiama `GET /search` con la query, i filtri, il limite di pagine e l&#39;ordinamento richiesto dalla pagina. Usa `POST /search/query` se preferisci inviare la stessa ricerca di un corpo JSON.
2. Mentre l’Allievo digita, chiama `GET /search/suggestions` con il testo digitato. Utilizzate il parametro limit per controllare il numero di suggerimenti.
3. Visualizza la prima pagina. Per la pagina successiva, invia il valore del cursore&rbrack; della pagina &lbrack; dall&#39;oggetto links. Interrompi quando non viene restituito alcun collegamento successivo o l&#39;elenco dei dati è vuoto.
4. Quando l’Allievo modifica la query o un filtro, ricomincia senza cursore.
5. Per ripristinare l’ultima ricerca dell’Allievo, memorizza i valori della query e del filtro nell’app. Non utilizzare un cursore come punto di ripristino.

### Banner dell’annuncio

1. Chiama `GET /announcements` con pagina[limite] uguale o inferiore a 10 e ordina impostato su `-liveDate` per visualizzare prima gli annunci più recenti.
2. Mostra l&#39;elenco nel banner o nel pannello. Per caricarne altre, aumenta ogni volta la pagina [offset] del limite di pagine.
3. Quando l’Allievo seleziona un elemento, chiama `GET /announcements/{id}` con l’ID dalla risposta dell’elenco.

### Aggiornamento completamento

1. Iscrivi prima l’Allievo al corso o al programma di apprendimento. L’operazione non registra l’Allievo.
2. Chiama `POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion` con un token Allievo con ambito Allievo :write.
3. Il corpo della risposta di esito positivo è vuoto. Se la risposta indica un errore, seguire i passaggi descritti nell&#39;endpoint [4](#endpoint-4).
4. Verifica lo stato di completamento dell’Allievo nell’account di prova.

### Download risorse formative

1. Quando l’Allievo scarica una risorsa formativa, chiama `POST /jobAid/{jobAidId}/jobAidDownloaded` una volta per tale download. Non chiamare questo messaggio per i clic che non avviano un download.
2. Utilizza l’ID della risorsa formativa quando viene restituito da ALM, incluso il prefisso risorsa formativa.
3. Verificare la chiamata in un account di prova prima di rilasciare la modifica.

### Sequenza di importazione in blocco (amministratore)

1. Chiama `GET /bulkimport/cansync` con un utente con ruolo di amministratore e un token con ambito di amministrazione :write. Continuare solo quando il codice risultato è BULKIMPORT_CAN_SYNC_NOW.
2. Prepara e copia i file di migrazione come descritto nel processo di importazione, prima di avviare l’esecuzione.
3. Chiama `POST /bulkimport/startrun`. Il codice risultato BULKIMPORT_RUN_INITIATED_SUCCESSFULLY indica che l&#39;esecuzione è stata avviata.
4. Chiamare `GET /bulkimport/runStatus` per verificare l&#39;avanzamento. Leggere lo stato in ogni risposta e ricontrollare dopo un ritardo.
5. Se la risposta include collegamenti a file di errore, scaricali entro 7 giorni.

### Verifica della versione dell&#39;app desktop

1. Chiama `GET /elthor/check` con la versione riportata dall&#39;app, nel formato descritto dall&#39;[endpoint 15](#endpoint-15).
2. Leggete il risultato ok. Il riferimento API non descrive la regola di decisione, quindi conferma la regola con il supporto di ALM prima di utilizzare il risultato per bloccare gli Allievi o visualizzare le richieste.

## Risoluzione dei problemi e preparazione per l’avvio

Usa questo elenco di controllo prima di andare in diretta. Ogni elemento è collegato alla sezione che lo descrive.

- [ ] Verificare che l&#39;app utilizzi l&#39;host regionale dell&#39;account per l&#39;autorizzazione e ogni richiesta. Vedere [Autenticazione, aree geografiche e protezione dalla scrittura](#authentication-regions-and-write-safety).
- [ ] Autorizzare ogni ruolo con gli ambiti necessari per le operazioni. Consulta [Dipendenze dell&#39;amministratore, dell&#39;autore e dell&#39;impostazione dell&#39;integrazione](#admin-author-and-integration-setup-dependencies).
- [ ] Verificare ogni operazione utilizzata in un account di test, inclusi i casi 400 e 401 in [Risoluzione degli errori](#troubleshoot-errors).
- [ ] Verificare i filtri di ricerca, le opzioni di ordinamento e il paging con un account Allievo di prova. Confermare che il ciclo del cursore si arresta quando non viene restituito alcun collegamento successivo.
- [ ] Verificare l&#39;elenco di annunci e le chiamate di dettaglio. Verifica che il limite di pagine non sia superiore a 10.
- [ ] Registrare un Allievo di prova, chiamare `refreshCompletion` e confermare lo stato di completamento.
- [ ] Eseguire prima i controlli di importazione in blocco, `GET /bulkimport/cansync` e `GET /bulkimport/runStatus`, in un account di test. Usa lockaccount=true in produzione solo con l&#39;approvazione di un amministratore.
- [ ] Archivia i token in modo sicuro e tienili fuori da registri, URL e ticket.
- [ ] Gestisce HTTP 429 con un ritardo e un nuovo tentativo. Mantieni ogni chiamata entro il valore Richieste al minuto nella relativa sezione.
- [ ] Conferma che i collegamenti Swagger utilizzati puntano all&#39;area utilizzata dal tuo account.

## Domande frequenti

**Perché non viene applicato il limite di pagine nel corpo della richiesta?**
I valori URL sostituiscono i valori [limit], page[cursor] della pagina, includono e ordinano i valori nel corpo. Se l’URL non le include, verranno applicate le impostazioni predefinite: 10 per il limite di pagina e la pertinenza per l’ordinamento. Invia i valori nell’URL.

**Aggiorna completamento per l’iscrizione di un Allievo?**
N. Iscrivi prima l’Allievo. L’operazione restituisce ERROR_NOT_ENROLLED quando l’Allievo non è iscritto.

**Perché il controllo cansync restituisce HTTP 200 per l&#39;esito positivo?**
Se l&#39;operazione ha esito positivo, viene utilizzato HTTP 200 con il codice BULKIMPORT_CAN_SYNC_NOW. Leggi il codice per distinguere l&#39;esito positivo dall&#39;insuccesso.

**Perché il riferimento API mostra un oggetto vuoto per l&#39;importazione in blocco riuscita?**
Il riferimento elenca la risposta corretta come oggetto vuoto. Il codice dei risultati nel corpo mostra ancora il risultato.

**Perché i collegamenti di download runStatus smettono di funzionare?**
I collegamenti per il download scadono 7 giorni dopo la generazione della risposta. Chiama nuovamente `GET /bulkimport/runStatus` per ottenere nuovi collegamenti.

**Un autore può chiamare le operazioni di amministrazione?**
N. Per le operazioni di amministrazione è necessario un utente con il ruolo di amministratore e un token con ambiti di amministratore. Un Autore non può sostituire le autorizzazioni.

**Perché la ricerca restituisce un collegamento successivo in una pagina senza ulteriori risultati?**
Una pagina completa può includere un collegamento successivo anche quando non vi sono risultati. Interrompi quando la risposta non ha un collegamento successivo o l&#39;elenco dei dati è vuoto.

**Perché il collegamento /go richiede all’Allievo di accedere?**
L’Allievo accede all’account ALM per l’area in cui si apre il collegamento. Se il collegamento si apre su un host regionale diverso, utilizza l’host per l’account dell’Allievo.

**Perché il controllo dell&#39;app desktop non corrisponde alle mie aspettative?**
Il riferimento API non descrive la regola di decisione. Conferma la regola con il supporto ALM prima di fare affidamento su di essa.

## Risorse aggiuntive

- Riferimento API Swagger, USA: [learningmanager.adobe.com](https://learningmanager.adobe.com/docs/primeapi/v2/)
- Riferimento API Swagger, UE: [learningmanagereu.adobe.com](https://learningmanagereu.adobe.com/docs/primeapi/v2/)
- Riferimento API Swagger, APAC: [learningmanagerapac.adobe.com](https://learningmanagerapac.adobe.com/docs/primeapi/v2/)
- Riferimento API Swagger, Francia: [learningmanagerfr.adobe.com](https://learningmanagerfr.adobe.com/docs/primeapi/v2/)
- [Manuale per sviluppatori Learning Manager](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual)
- Guide correlate: Guida per gli sviluppatori di API per distintivi ALM, Guida per gli sviluppatori di API per cataloghi ALM e Guida per gli sviluppatori di API per utenti ALM.
