---
title: API dei criteri di raccomandazione Adobe Learning Manager - Guida per gli sviluppatori
description: Collega le preferenze di prodotto, ruolo e livello con esperienze di apprendimento personalizzate.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: recommendation criteria
guide_version: v3
endpoint_count: 8
http_methods:
  - GET
  - POST
  - PATCH
  - DELETE
source-git-commit: d532865971673541bf5dc2d36bc0307bd01e1f9b
workflow-type: tm+mt
source-wordcount: '13761'
ht-degree: 1%
---

# API criteri di raccomandazione Adobe Learning Manager

**URL della richiesta regionale:** Gli esempi di richiesta in questa guida utilizzano l&#39;area geografica degli Stati Uniti. Conferma l’area geografica dell’account e utilizza gli URL di richiesta internazionali corrispondenti. Gli esempi sono stati testati in un conto di regione USA e non sono stati testati separatamente nelle altre regioni.

**Risposte e limiti applicabili a ogni operazione in questa guida**

- **Formato errore.** Una risposta di errore API contiene lo stato HTTP, un `title` in inglese e un messaggio `source.info` con i dettagli. Un campo `code` viene restituito solo per gli errori &quot;l&#39;oggetto non esiste&quot;. Corrispondenza sullo stato e `title`.
- **Errori imprevisti.** Un errore imprevisto sul lato server restituisce HTTP 400 con il titolo `Generic Error. Check your input.`
- **Token di accesso rifiutato.** Una richiesta con token di accesso non valido, scaduto o con ambito insufficiente viene rifiutata dal servizio di autorizzazione con HTTP 401 e il titolo `Execution Error` prima che raggiunga l&#39;API.
- **Troppe richieste.** Le frequenze di richiesta mostrate nel riferimento API sono etichette informative. La tariffa applicata è configurata da Adobe Learning Manager e può variare a seconda dell’account, dell’applicazione o dell’utente. Le operazioni che non dispongono di una tariffa propria possono condividere un budget di richiesta per ogni utente e metodo HTTP. Una richiesta oltre il limite è stata rifiutata con HTTP 429 e il corpo `{"message":"429 Too many requests"}`, che non segue il formato di errore precedente. La risposta include `Retry-After` (il numero di secondi di attesa), `x-rate-limit` (la frequenza configurata) e `x-burst` (la frammentazione configurata). Attendere `Retry-After`, quindi riprovare più lentamente e con una concorrenza minore.

Aggiungi le preferenze di prodotto, ruolo e livello alla tua esperienza di Allievo. Utilizza le API dei criteri di consiglio per caricare i criteri disponibili, gestire le preferenze di un Allievo che ha effettuato l’accesso e aggiungere o rimuovere il corso di formazione dall’elenco degli Allievi che consigliano di ignorare.

Questa guida illustra otto operazioni. Tutti e otto richiedono l’accesso degli Allievi. Gli amministratori configurano i criteri di consiglio nell’app per amministratori; queste API non creano né eliminano le definizioni di ruolo o prodotto a livello di account.

**Prima di iniziare:** registrare l&#39;applicazione, ottenere le autorizzazioni necessarie per gli Allievi e utilizzare un account di prova per le preferenze e ignorare le modifiche all&#39;elenco. POST sostituisce le preferenze esistenti di prodotto e ruolo; PATCH aggiorna le scelte fornite; DELETE rimuove le scelte selezionate.

[Aprire il riferimento API per l&#39;area dell&#39;account](#test-in-the-swagger-api-reference).

## Sommario

1. [Ambito e mappa delle risorse](#scope-and-resource-map)
2. [Riferimento rapido e matrice dei ruoli](#quick-reference-and-role-matrix)
3. [Dipendenze di impostazione dell’amministratore, dell’autore e dell’integrazione](#admin-author-and-integration-setup-dependencies)
4. [Autenticazione, aree geografiche, privacy e sicurezza in scrittura](#authentication-regions-privacy-and-write-safety)
5. [Convenzioni, payload, paginazione e informazioni correlate](#conventions-payloads-pagination-and-related-information)
6. [Riferimento a campo risorsa e relazione](#resource-field-and-relationship-reference)
7. [Endpoint 1: GET /recommendationProducts](#endpoint-1)
8. [Endpoint 2: GET /recommendationRoles](#endpoint-2)
9. [Endpoint 3: GET /users/{userId}/recommendationPreferences](#endpoint-3)
10. [Endpoint 4: POST /users/{userId}/recommendationPreferences](#endpoint-4)
11. [Endpoint 5: PATCH /users/{userId}/recommendationPreferences](#endpoint-5)
12. [Endpoint 6: DELETE /users/{userId}/recommendationPreferences](#endpoint-6)
13. [Endpoint 7: POST /recommendationPreferences/learningObjects/{loId}/ignore](#endpoint-7)
14. [Endpoint 8: DELETE /recommendationPreferences/learningObjects/{loId}/ignore](#endpoint-8)
15. [Risoluzione degli errori](#troubleshoot-errors)
16. [Note importanti sull’utilizzo](#important-usage-notes)
17. [Creare flussi di lavoro comuni](#build-common-workflows)
18. [Preparazione per l&#39;avvio](#prepare-for-launch)
19. [Domande frequenti](#faq)
20. [Risorse aggiuntive](#additional-resources)

Per chiamate pulite e chiavi di risposta esatte, vedere [Includere supporto e informazioni correlate](#include-support-and-related-information).

## Ambito e mappa delle risorse

| Area | Operazioni | Operazioni possibili |
| --- | --- | --- |
| Criteri del prodotto | GET /recommendationProducts | Leggi i criteri attivi per prodotti o argomenti disponibili nell’account |
| Criteri ruolo | GET /recommendationRoles | Leggi criteri attivi del ruolo di business; non si tratta di ruoli di autorizzazione account |
| Preferenze Allievo | GET, POST, PATCH, DELETE /users/{userId}/recommendationPreferences | Leggi, sostituisci, aggiorna o rimuovi le selezioni di prodotto e ruolo dell’Allievo che ha effettuato l’accesso |
| Elenco ignora suggerimento | POST, DELETE /recommendationPreferences/learningObjects/{loId}/ignore | Aggiungi o rimuovi un corso, un percorso di apprendimento o una certificazione per l’Allievo che ha effettuato l’accesso |

### Terminologia importante

- **Criterio prodotto:** un prodotto o un argomento configurato da un amministratore. È possibile rinominare l&#39;etichetta dell&#39;interfaccia utente; l&#39;API continua a utilizzare `products` e `recommendationProduct`.
- **Criterio ruolo:** un ruolo di business o un&#39;altra categoria di interessi configurata. Non concede le autorizzazioni di Allievo, Amministratore, Autore o Amministratore di integrazione.
- **Livello:** Uno di `BEGINNER`, `INTERMEDIATE` o `ADVANCED`. La configurazione dell&#39;account associa i livelli ai prodotti o ai ruoli.
- **Preferenze Allievo:** i criteri selezionati per l&#39;Allievo che ha effettuato l&#39;accesso e i livelli associati. Questa risorsa non contiene l’elenco degli Allievi da ignorare.
- **Oggetto di apprendimento:** Un corso, un percorso di apprendimento o una certificazione utilizzati dalle operazioni di ignoramento. I percorsi di apprendimento mantengono il nome API `learningProgram`. Le risorse formative non sono supportate da queste operazioni di ignoramento.
- **Ignora elenco:** Esclusione di un consiglio specifico per l&#39;Allievo. Non si tratta di un’eliminazione del corso di formazione, di un’azione di annullamento dell’iscrizione o di una restrizione del contenuto a livello di account.

### Trova gli ID necessari

Tutti gli ID riportati negli esempi sono fittizi. Sostituiscili con gli ID restituiti per il tuo account. Mantieni gli identificatori come stringhe e conserva i prefissi completi.

| Identificatore | Esempio | Dove reperirlo | Dove viene utilizzato |
| --- | --- | --- | --- |
| ID utente dell’Allievo che ha effettuato l’accesso | 89701 | GET /user: data.id, utilizzo Allievo:read | Parametro del percorso userId in tutte e quattro le operazioni sulle preferenze |
| ID risorsa preferenza Allievo | userRecommendationsPreferences:89701 | GET /users/89701/recommendationPreferences: data.id | data.id in POST e PATCH |
| ID criterio prodotto | recommendationProduct:2101 | GET /recommendationProducts: data[].id | ID di ricerca prodotto, attributi del corpo.products[].id e ID DELETE delle preferenze |
| ID criterio ruolo | recommendationRole:3101 | GET /recommendationRoles: data[].id | ID di ricerca ruolo, attributi corpo.ruoli[].id e ID DELETE delle preferenze |
| ID oggetto di apprendimento del corso | corso:4101 | GET /learningObjects?filter.loTypes=course: data[].id | loId sulle due operazioni ignora |
| ID oggetto di apprendimento del percorso di apprendimento | learningProgram:4201 | GET /learningObjects?filter.loTypes=learningProgram&amp;filter.ignoreEnhancedLP=false: data[].id | loId sulle due operazioni ignora |
| ID oggetto di apprendimento certificazione | certificazione:4301 | GET /learningObjects?filter.loTypes=certification: data[].id | loId sulle due operazioni ignora |
| ID relazione pagina facoltativo | Utilizzare l&#39;identificatore restituito | GET /recommendationProducts o GET /recommendationRoles: data[].relations.pages.data[].id, se presente | Concatenamento di pagine correlate in una risposta di ricerca; non una preferenza o un input da ignorare |

GET /user e gli endpoint di individuazione dell&#39;oggetto di apprendimento dispongono anche di versioni admin:read. Tuttavia, una chiamata di individuazione del contesto di amministrazione non autorizza un&#39;operazione di Criteri di raccomandazione. Per un flusso di lavoro Allievo, ottieni l’ID utente e l’ID preferenza del chiamante con il token di quell’Allievo.

Utilizzare GET /learningObjects/{id} per analizzare un oggetto di apprendimento selezionato dall&#39;elenco di individuazione. Per impostazione predefinita, l’elenco contiene i corsi, quindi seleziona esplicitamente i tipi di oggetti di apprendimento richiesti:

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course,learningProgram,certification&filter.ignoreEnhancedLP=false
```

Non creare endpoint di follow-up pluralizzando un tipo di risorsa o accorciare un identificatore al relativo suffisso numerico. Ottenere l&#39;ID della risorsa preferenza dalla relativa risposta del GET, anche prima della scrittura della prima preferenza.

## Riferimento rapido e matrice dei ruoli

Tutti i percorsi sono relativi all&#39;host regionale dell&#39;account seguito da `/primeapi/v2`. I percorsi, i nomi delle query, i tipi di risorsa e i valori consentiti fanno distinzione tra maiuscole e minuscole.

| # | Funzionamento | Concessione OAuth dell’Allievo | Contesto amministratore | Risposta corretta | Corpo della richiesta |
| --- | --- | --- | --- | --- | --- |
| 1 | GET /recommendationProducts | Allievo:read | Non supportato | 200, array di risorse | Nessun corpo |
| 2 | GET /recommendationRoles | Allievo:read | Non supportato | 200, array di risorse | Nessun corpo |
| 3 | GET /users/{userId}/recommendationPreferences | allievo :read; solo se stesso | Non supportato | 200, una risorsa preferenza | Nessun corpo |
| 4 | POST /users/{userId}/recommendationPreferences | allievo :write; solo se stesso | Non supportato | 202 Accettato, nessun corpo | JSON |
| 5 | PATCH /users/{userId}/recommendationPreferences | allievo :write; solo se stesso | Non supportato | 202 Accettato, nessun corpo | JSON |
| 6 | DELETE /users/{userId}/recommendationPreferences | allievo :write; solo se stesso | Non supportato | 204 Nessun contenuto | Nessun corpo; è necessaria una query sugli ID |
| 7 | POST /recommendationPreferences/learningObjects/{loId}/ignore | Allievo :write; elenco di ignoramento del chiamante | Non supportato | 202 Accettato, nessun corpo | Nessun corpo |
| 8 | DELETE /recommendationPreferences/learningObjects/{loId}/ignore | Allievo :write; elenco di ignoramento del chiamante | Non supportato | 202 Accettato, nessun corpo | Nessun corpo |

**L’Amministratore non è un superset dell’accesso degli Allievi.** Una persona con più ruoli account deve comunque utilizzare il token del contesto dell’Allievo appropriato per queste operazioni. La modifica del selettore di ruolo nel riferimento API non modifica le autorizzazioni di un token.

Ogni operazione pubblica una frequenza supportata di **15 richieste al minuto**. Le operazioni di scrittura richiedono l&#39;Allievo:write; l&#39;individuazione degli ID e la lettura delle preferenze richiedono inoltre l&#39;Allievo:read. Non considerare un&#39;etichetta di autorizzazione come una concessione inclusa automaticamente in un&#39;altra autorizzazione.

## Dipendenze di impostazione dell’amministratore, dell’autore e dell’integrazione

### Configurare l’esperienza consigliata

Segui [Recommendations in Adobe Learning Manager](https://experienceleague.adobe.com/it/docs/learning-manager/using/introduction/recommendations-adobe-learning-manager) per il flusso di lavoro di configurazione dell&#39;account.

1. **Amministratore:** aprite Recommendations nell&#39;app di amministrazione. Utilizza il flusso di lavoro Aggiorna e procedi, se applicabile, quindi configura i criteri di prodotto, ruolo e livello richiesti dall’account.
2. **Amministratore:** aggiungere i valori dei criteri desiderati e verificarne lo stato attivo. La configurazione documentata del prodotto inizia con almeno due prodotti. Ciò è diverso dal requisito di almeno una scelta per ogni POST abilitata richiesto dall’Allievo; per i valori dei ruoli, segui il flusso di lavoro di impostazione dei criteri ruolo dell’account.
3. **Successo dell&#39;amministratore e del cliente:** Prepara i dati relativi agli utenti consigliati e ai corsi di formazione utilizzando il flusso di lavoro CSV documentato e coordina i caricamenti necessari.
4. **Autore:** mappa prodotti, ruoli e il livello applicabile nelle impostazioni del corso di formazione. Verificare la pubblicazione del corso di formazione e i mapping dei suggerimenti previsti.
5. **Amministratore:** prima di scegliere Go live, verifica la configurazione e i dati preparati.
6. **Amministratore dell’integrazione:** Registra l’applicazione con le autorizzazioni necessarie per l’Allievo. Conferma che l’Allievo designato autorizza l’applicazione.
7. **Sviluppatore:** prima di inviare le modifiche, iniziare con chiamate di prodotto, ruolo e GET delle preferenze personali.

>[!IMPORTANT]
>
>L’operazione di DELETE delle preferenze non ripristina l’impostazione consigliata per l’account. Utilizzare un processo di impostazione dell&#39;account approvato e un account di prova per le modifiche di integrazione.

La funzione di raccomandazione di prodotto, ruolo e livello non è disponibile negli ambienti autorizzati FedRAMP.

### Mappa di dipendenza da configurazione a API

| Controllo proprietario e interfaccia utente | Effetto API | Elementi da controllare |
| --- | --- | --- |
| Amministratore: configurazione di Recommendations e pubblicazione | Disponibilità di operazioni di raccomandazione sorvegliate | La configurazione da sola non equivale a rendere attiva la funzione |
| Amministratore: famiglie di prodotti e ruoli abilitate | Quali elenchi e famiglie di payload applicare | POST richiede una selezione non vuota per ogni famiglia abilitata; non inviare una famiglia disabilitata |
| Amministratore: associazione a livello | Se i livelli appartengono a prodotti o ruoli | Invia i livelli solo per la famiglia associata, con un massimo di un valore consentito per scelta |
| Amministratore: valori di prodotto e ruolo attivi | Quali criteri vengono visualizzati nelle letture API e possono essere selezionati | Un valore può esistere nell’interfaccia utente senza essere attivo; i nuovi valori aggiunti dopo l’avvio dal vivo sono inattivi |
| Amministratore: accesso al catalogo e configurazione dei criteri visibili agli Allievi | Risultati di ricerca predefiniti per prodotto e ruolo | Verifica i cataloghi disponibili dell’Allievo e la visibilità dei criteri previsti |
| Autore: Impostazioni di formazione e mappature dei consigli | Quali prodotti, ruoli e livelli descrivono il corso di formazione? | Conferma la mappatura desiderata anziché modificare le preferenze dell’Allievo per compensare le impostazioni di formazione errate |
| Amministratore dell’integrazione: applicazioni e autorizzazioni OAuth | Autorizzazione di lettura e scrittura | Seleziona le autorizzazioni dell’Allievo; una concessione di amministratore non autorizza questi endpoint |
| Allievo: configurazione di Recommendations | Prodotti, ruoli e livelli selezionati dall’Allievo | Le selezioni personali sono separate dalle definizioni dei criteri a livello di account |
| Allievo: sconsigliare questa opzione | Esclusione della formazione specifica dell’Allievo | Salvare un corso di formazione e ignorare un consiglio sono azioni diverse |

### Interfaccia utente e limiti API

Gli amministratori gestiscono i valori dei criteri e della configurazione dei suggerimenti globali. Gli Autori gestiscono le mappature dei corsi di formazione. Gli Allievi scelgono le proprie preferenze ed esclusioni dai consigli.

Queste otto API non creano criteri globali, non rinominano criteri, non modificano l’associazione a livello di account, non pubblicano corsi di formazione, non concedono ruoli di account e non espongono l’interfaccia di modifica delle preferenze in blocco di un amministratore. L’individuazione degli oggetti di apprendimento amministrativi di sola lettura rimane una funzionalità API separata.

## Autenticazione, aree geografiche, privacy e sicurezza in scrittura

### Prova nel riferimento API Swagger

Apri il riferimento per l’area che ospita il tuo account. Utilizza lo stesso host regionale per le richieste di autorizzazione e API OAuth.

| Area geografica | Informazioni di riferimento sulle API Swagger | Host API |
| --- | --- | --- |
| USA | [Aprire il riferimento API USA](https://learningmanager.adobe.com/docs/primeapi/v2/) | https://learningmanager.adobe.com |
| UE | [Aprire il riferimento API UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | https://learningmanagereu.adobe.com |
| APAC | [Aprire il riferimento API APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | https://learningmanagerapac.adobe.com |
| Francia | [Aprire il riferimento API France](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | https://learningmanagerfr.adobe.com |

1. In **Seleziona ruolo**, scegli **Allievo**. Il gruppo di criteri per i suggerimenti non è disponibile in Amministratore.
2. Seleziona **Autorizza** e autorizza l’applicazione per l’Allievo e l’account previsti. Gli ambiti OAuth sono concessioni di applicazioni e non semplicemente i ruoli visibili nel profilo di un utente.
3. Espandere **criteri di raccomandazione** e selezionare un&#39;operazione. Immettere il percorso e i valori di query richiesti. Per le preferenze di POST o PATCH, sostituisci gli ID campione e incolla il corpo del JSON nel campo del corpo.
4. Seleziona **Prova!**. Questo invia una richiesta reale. Utilizzare un account di prova per le modifiche delle preferenze e dell&#39;elenco di ignora.
5. Inspect **Richiedi URL**, il valore **Curl** generato, lo stato HTTP e la risposta. Controllare l&#39;host regionale e il percorso completo prima di diagnosticare un problema di payload.
6. Rimuovi token, dati personali e URL riservati restituiti da Richiedi URL, Curl e dettagli della risposta prima di condividerli. Un corpo vuoto è normale per le operazioni di scrittura riuscite elencate in questa guida.

Il valore di ricciolo generato è utile per verificare l’elemento inviato dal riferimento. In questa guida vengono utilizzati esempi HTTP e JSON anziché esempi della riga di comando.

### Intestazioni

Utilizza un token di accesso Allievo valido con l’autorizzazione richiesta. I seguenti valori di intestazione sono segnaposto:

```http
Authorization: Bearer <learner-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Per le richieste POST e PATCH delle preferenze, utilizzare anche:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

Le operazioni Ignora POST e DELETE non hanno **alcun corpo della richiesta**. Non trasformare i percorsi o gli input di query in un payload JSON.

### Privacy e privilegi minimi

- Utilizza un token individuale per un Allievo che ha effettuato l’accesso in modo completo. Non utilizzare un token di Allievo condiviso per utenti anonimi.
- Mantieni i controlli delle autorizzazioni nell’applicazione. L’ID utente fornito dal chiamante non consente di modificare le preferenze di un altro Allievo.
- Recupera solo le informazioni necessarie per il flusso di lavoro. Le scelte delle preferenze possono rivelare gli interessi o il contesto aziendale di una persona.
- Non esporre token al portatore, segreti dell&#39;applicazione, profili utente completi o diagnostica di risposta sensibile in registri o esempi di supporto.
- Considera gli URL restituiti per l&#39;immagine e le risorse correlate in base ai criteri di origine approvati dell&#39;applicazione. Non allegare le credenziali dell’Allievo agli URL restituiti arbitrariamente.

### Sicurezza scrittura

Prima di inviare una modifica, registra l’Allievo previsto, gli ID selezionati e l’operazione. Leggi le preferenze correnti prima di un POST sostitutivo. Mantieni nel corpo sostitutivo le scelte che l’Allievo intende mantenere.

Dopo la scrittura di una preferenza, utilizza GET /users/{userId}/recommendationPreferences con l’Allievo:read per confrontare gli ID e i livelli restituiti con il risultato desiderato. Una risposta 202 non è un corpo della risorsa aggiornato. Prima di ripetere una scrittura dopo un risultato di rete incerto, ispezionare lo stato corrente pertinente ed evitare di ripetere un&#39;azione alla cieca.

Distingue la rimozione di una preferenza personale, la rimozione dall&#39;elenco di esclusione personale e le modifiche ai criteri globali dell&#39;account. Sono flussi di lavoro diversi con proprietari diversi.

## Convenzioni, payload, paginazione e informazioni correlate

### Buste e identificatori di risorse

Le ricerche di prodotto e ruolo restituiscono una matrice in `data`. Una preferenza letta restituisce un oggetto in `data`. Leggere `type` e `id` prima di interpretare gli attributi.

| Risorsa | Tipo di risorsa | Identificatore di esempio | Valori ordinari |
| --- | --- | --- | --- |
| Criterio prodotto | recommendationProduct | recommendationProduct:2101 | data[index].attributes.name, description, imageUrl |
| Criterio ruolo | recommendationRole | recommendationRole:3101 | data[index].attributes.name, description, imageUrl |
| Preferenze Allievo | userRecommendationsPreferences | userRecommendationsPreferences:89701 | data.attributes.products e data.attributes.roles |

Un ID di risorsa preferenza non corrisponde all&#39;ID utente nel relativo percorso. Copia l’ID utente da GET /user e l’ID preferenza da GET Self Preferences. Utilizzare gli ID dei criteri restituiti dall&#39;elenco di prodotti o ruoli appropriato.

Gli esempi utilizzano ID fittizi e risposte abbreviate. Sostituisci i valori con gli identificatori e la configurazione restituiti dal tuo account prima di inviare una richiesta.

### Sostituire, aggiornare e rimuovere le preferenze

| Azione | Funzionamento | Come mantenere altre scelte |
| --- | --- | --- |
| Sostituisci le selezioni di prodotto e ruolo dell’Allievo | Preferenze POST | Includi ogni scelta che l’Allievo intende mantenere per ogni famiglia abilitata |
| Aggiungere o aggiornare selezioni particolari | Preferenze PATCH | Specificare le opzioni da aggiungere o aggiornare; gli array di famiglie omessi o vuoti lasciano invariate le altre selezioni |
| Rimuovi criteri selezionati | preferenze DELETE con id | Specifica gli ID prodotto o ruolo da rimuovere; le selezioni rimanenti rimangono attive |
| Esclusione di un corso di formazione per questo Allievo (&quot;Sconsigliato&quot;) | Ignora POST | Modifica solo l&#39;esclusione del chiamante per l&#39;oggetto di apprendimento; applicato da `POST /learningObjects/query` con `filter.excludeIgnoredRecommendations=true` |
| Rimuovere tale esclusione | Ignora DELETE | Utilizza lo stesso ID completo dell’oggetto di apprendimento |

POST e PATCH accettano un corpo JSON. Le due opzioni ignorano le operazioni e preferenza DELETE non le ignorano.

Se un criterio fornito supporta i livelli, includerli deliberatamente. Omettendo o svuotando la matrice `levels` in PATCH non viene mantenuto un livello precedente: il livello archiviato viene cancellato e la preferenza letta utilizza `ADVANCED` quando i livelli sono abilitati per quella famiglia.

### Paginazione e ordinamento

Queste otto operazioni non supportano `page[limit]`, `page[offset]`, `page[cursor]` o `sort`. Le ricerche di prodotto e ruolo restituiscono la raccolta applicabile. Utilizzare `ids` per batch focalizzati di criteri noti e non come cursore di pagina.

Non aggiungere parametri di paginazione da un&#39;altra famiglia API. Un parametro di pagina non supportato può comunque attivare la convalida della richiesta senza limitare questa raccolta. Per questa famiglia non è disponibile un cursore di estensione pagina predefinito, scostamento supportato o un cursore di continuazione da implementare.

Per l’individuazione degli ID tramite un’API diversa, seguire le istruzioni di impaginazione di tale endpoint. Un cursore da un’altra API è un valore di continuazione per la sua sequenza di lettura, non un checkpoint di sincronizzazione durevole.

### Limiti e tassi batch

- La ricerca di prodotti, la ricerca di ruoli e il DELETE delle preferenze accettano al massimo **10 ID di query separati da virgole** per chiamata. Gli ID ripetuti vengono comunque conteggiati ai fini del limite di query.
- La ricerca di prodotti accetta solo ID di prodotto; la ricerca di ruoli accetta solo ID di ruolo. Il DELETE delle preferenze può combinare gli ID di prodotto e ruolo nella stessa query.
- Il limite di 10 ID non è una richiesta per i primi dieci criteri di account e non è un’impostazione per pagine più grandi. Non applicare i limiti di una famiglia API non correlata a queste chiamate.
- Ogni operazione pubblica **15 richieste al minuto**. Includi individuazione ID, letture delle preferenze e conferma di scrittura intenzionale nel budget della richiesta.

### Selezione dei campi

Le tre operazioni di GET supportano la selezione dei campi fino a `fields[resourceType]`. Questo parametro non è elencato nelle relative tabelle dei parametri delle operazioni nel riferimento API. I nomi dei campi sono i nomi API del modello, non le etichette dell&#39;interfaccia utente rinominate.

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?fields[recommendationProduct]=name,description,imageUrl
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?fields[recommendationRole]=name,description,imageUrl
GET https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences?fields[userRecommendationPreferences]=products,roles
```

Utilizza i nomi dei campi modello elencati, non i percorsi dei contenitori JSON come data.attributes.name. La selezione dei campi non comporta l’aggiunta di un campo mancante, l’espansione di una risorsa correlata o la concessione di autorizzazioni aggiuntive. Inizia senza quando diagnostichi i valori assenti. Se si selezionano campi in un modello di criteri incorporato, mantenere il relativo `id` per la corrispondenza successiva.

### Includi supporto e informazioni correlate

**Nessuna di queste otto operazioni supporta l&#39;espansione.** Un modello che elenca una relazione non rende disponibile `include` sul relativo endpoint. I prodotti e i ruoli delle preferenze sono attributi incorporati, non un grafico delle relazioni incluso.

| # | Funzionamento | Gli Allievi includono | Operazione dell&#39;amministratore e inclusione | Metodo supportato per leggere le informazioni correlate |
| --- | --- | --- | --- | --- |
| 1 | GET /recommendationProducts | Non supportato | Non supportato | Leggere gli attributi di ricerca e qualsiasi collegamento di pagina restituito; nessuna espansione di pagina durante questa operazione |
| 2 | GET /recommendationRoles | Non supportato | Non supportato | Leggere gli attributi di ricerca e qualsiasi collegamento di pagina restituito; nessuna espansione di pagina durante questa operazione |
| 3 | GET /users/{userId}/recommendationPreferences | Non supportato | Non supportato | Leggi i prodotti/ruoli incorporati, quindi usa i loro ID negli endpoint di ricerca separati |
| 4 | POST /users/{userId}/recommendationPreferences | Non supportato | Non supportato | Rileggere con le preferenze di GET, quindi eseguire ricerche mirate di prodotto/ruolo |
| 5 | PATCH /users/{userId}/recommendationPreferences | Non supportato | Non supportato | Rileggere con le preferenze di GET, quindi eseguire ricerche mirate di prodotto/ruolo |
| 6 | DELETE /users/{userId}/recommendationPreferences | Non supportato | Non supportato | Leggi le scelte rimanenti con le preferenze di GET |
| 7 | POST /recommendationPreferences/learningObjects/{loId}/ignore | Non supportato | Non supportato | Inspect del corso di formazione con il GET di oggetti di apprendimento separato e revisione dell’esperienza di raccomandazione dell’Allievo |
| 8 | DELETE /recommendationPreferences/learningObjects/{loId}/ignore | Non supportato | Non supportato | Utilizza l’ID dell’oggetto di apprendimento acquisito in precedenza; non viene restituita alcuna risorsa dell’elenco di ignoranza |

Non inviare `include=products`, `include=roles` o `include=pages` in attesa di espansione. In questa famiglia non sono presenti percorsi di inclusione nidificati supportati. L&#39;aggiunta di una query non supportata non consente di autorizzare le informazioni correlate.

#### Passaggio A: inizia con una preferenza pulita letta

In questo esempio si presuppone che i prodotti e i ruoli siano abilitati e che i livelli siano associati ai ruoli.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences"
  },
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "name": "Data Platform"
        },
        {
          "id": "recommendationProduct:2102",
          "name": "Workflow Tools"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101",
          "name": "Data Analyst",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

Leggi le chiavi esatte:

| Informazioni | Percorso JSON | Significato |
| --- | --- | --- |
| Identità preferenza | data.type e data.id | userRecommendationsPreferences e l’identificatore completo restituito |
| Prodotti selezionati | data.attributes.products | Oggetti di scelta del prodotto incorporati |
| Identificatore di prodotto | data.attributes.products[index].id | Un ID per una successiva ricerca di prodotto |
| Nome visualizzato del prodotto | data.attributes.products[index].name | Nome associato alla scelta |
| Ruoli selezionati | data.attributes.roles | Oggetti di scelta ruolo incorporati |
| Identificatore di ruolo | data.attributes.roles[index].id | ID per una successiva ricerca di ruolo |
| Livello ruolo selezionato | data.attributes.roles[index].levels[0] | Il livello di preferenza effettivo quando i livelli di ruolo sono abilitati |

In questo esempio non è presente alcuna matrice di primo livello `included` e non sono presenti `data.relationships.products` o `data.relationships.roles` da attraversare. Non spostare gli oggetti incorporati nel concatenamento delle relazioni in un corpo della richiesta.

#### Passaggio B: leggere i prodotti selezionati in una chiamata separata

Copia gli ID prodotto da `data.attributes.products` ed esegui una query sull&#39;endpoint del prodotto, utilizzando al massimo dieci ID:

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?ids=recommendationProduct:2101,recommendationProduct:2102
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?ids=recommendationProduct:2101,recommendationProduct:2102"
  },
  "data": [
    {
      "id": "recommendationProduct:2101",
      "type": "recommendationProduct",
      "attributes": {
        "name": "Data Platform",
        "description": "Data preparation and analytics",
        "imageUrl": "https://example.com/images/data-platform.png"
      }
    },
    {
      "id": "recommendationProduct:2102",
      "type": "recommendationProduct",
      "attributes": {
        "name": "Workflow Tools",
        "description": "Process design and automation"
      }
    }
  ]
}
```

Per ogni prodotto selezionato, abbina il suo ID esatto a un oggetto di ricerca il cui `type` è `recommendationProduct`. Ad esempio, la scelta con ID `recommendationProduct:2102` corrisponde alla risorsa prodotto con lo stesso ID e tipo. Leggere `attributes.description` o `attributes.imageUrl` dell&#39;oggetto corrispondente se presente.

La coppia è **(tipo, id)**. Una scelta di prodotto incorporata non richiede una proprietà di tipo propria: il campo `products` identifica il tipo di ricerca previsto. Non considerare `data[0]` come una scelta qualsiasi o utilizzare il suffisso numerico come identità.

#### Passaggio C: leggi i ruoli selezionati separatamente

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?ids=recommendationRole:3101
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?ids=recommendationRole:3101"
  },
  "data": [
    {
      "id": "recommendationRole:3101",
      "type": "recommendationRole",
      "attributes": {
        "name": "Data Analyst",
        "description": "Business analysis and reporting"
      }
    }
  ]
}
```

Utilizzare il tipo previsto `recommendationRole` e l&#39;ID scelta esatto per trovare la risorsa ruolo. La descrizione appartiene a `data[index].attributes.description`. Il livello selezionato dell’Allievo appartiene alla preferenza incorporata; non sostituirlo con un livello assunto dalla ricerca del ruolo.

#### Chiavi nidificate, concatenamento pagine e valori assenti

- `data.attributes.roles[index].levels[0]` è un percorso di risposta JSON da leggere, non un valore di inclusione.
- Se la ricerca di un prodotto o di un ruolo contiene `data[index].relationships.pages.data`, leggere `type` e `id` restituiti come collegamento di pagine. Quegli identificatori provengono da quella risposta di ricerca. Non sono contenuti a pagina intera e questa famiglia non li espande con l&#39;inclusione.
- Nessun collegamento di pagina in una risposta non è la prova che non esiste alcuna pagina. Nessun URL immagine non è un&#39;istruzione per inventarne uno.
- Se un criterio selezionato non viene visualizzato nella ricerca dei criteri attivi, mantenerlo non risolto ed esaminare i criteri attivi con l&#39;amministratore. Non creare attributi o unirli a un ID diverso.
- Un Allievo senza scelte restituite può comunque avere una risorsa preferenza con attributi vuoti. `products` o `roles` mancante non significa che la risorsa preferenza stessa sia mancante.

#### Tipi di oggetti di apprendimento

Le risposte alle preferenze e ai criteri hanno tipi di risorse primarie fisse. Per l’individuazione degli oggetti di apprendimento, il tipo primario è `learningObject`, mentre `attributes.loType` distingue un corso, un percorso di apprendimento o una certificazione:

```json
{
  "data": [
    {
      "id": "course:4101",
      "type": "learningObject",
      "attributes": {
        "loType": "course"
      }
    },
    {
      "id": "learningProgram:4201",
      "type": "learningObject",
      "attributes": {
        "loType": "learningProgram"
      }
    },
    {
      "id": "certification:4301",
      "type": "learningObject",
      "attributes": {
        "loType": "certification"
      }
    }
  ]
}
```

Per una chiamata di tipo Ignora, copiare l&#39;elemento `id` completo restituito, ad esempio `learningProgram:4201`. Non sostituire `learningObject` come prefisso ID. Le operazioni Ignora accettano i tre tipi di formazione mostrati qui, non le risorse formative.

## Riferimento a campo risorsa e relazione

### Campi di ricerca prodotto e ruolo

| Chiave o campo JSON | Tipo | Descrizione e utilizzo |
| --- | --- | --- |
| data[].id | Stringa | ID criterio completo; ottenerlo dal prodotto o dal GET di ruoli corrispondente |
| data[].type | Stringa | recommendationProduct o recommendationRole; utilizzarlo insieme all’ID |
| data[].attributes.name | Stringa | Nome visualizzato del criterio |
| data[].attributes.description | String, se presente | Descrizione criterio |
| data[].attributes.imageUrl | String, se presente | URL immagine restituito; un URL example.com in questa guida è illustrativo |
| livelli | Campo matrice visualizzato nel riferimento API | Le risposte di ricerca prodotto/ruolo non forniscono il livello selezionato dell’Allievo; leggi la risorsa delle preferenze per tali informazioni |
| data[].relations.pages.data | Array di Identificatore, se presente | Concatenamento di pagine con tipo e ID restituiti. Non sono supportate le espansioni in queste operazioni |
| links.self | Stringa | URL della richiesta di risorsa corrente |

Non creare un selettore di livello presumendo che `levels` venga restituito da una ricerca di prodotto o ruolo. Utilizzare i nomi di livello consentiti e l’associazione di livello dell’account. Queste operazioni di ricerca non configurano l&#39;associazione.

### Campi di lettura delle preferenze

| Chiave JSON | Tipo | Descrizione e utilizzo |
| --- | --- | --- |
| data.id | Stringa | Completa l’ID userRecommendationsPreferences; copialo nei corpi di POST/PATCH delle preferenze |
| data.type | Stringa | userRecommendationsPreferences |
| data.attributes.products | Matrice di oggetti incorporati, se presente | Selezioni di prodotti attivi per l’Allievo |
| data.attributes.products[].id | Stringa | ID prodotto da GET /recommendationProducts |
| data.attributes.products[].name | String, se presente | Nome visualizzato del prodotto selezionato |
| data.attributes.products[].levels | Matrice di stringhe, se applicabile | Un livello di preferenza efficace se i livelli di prodotto sono abilitati |
| data.attributes.roles | Matrice di oggetti incorporati, se presente | Selezioni ruolo attivo per l’Allievo |
| data.attributes.roles[].id | Stringa | ID ruolo da GET /recommendationRoles |
| data.attributes.roles[].name | String, se presente | Nome visualizzato del ruolo selezionato |
| data.attributes.roles[].levels | Matrice di stringhe, se applicabile | Un livello di preferenza efficace se i livelli di ruolo sono abilitati |

Solo la famiglia associata utilizza i livelli. Se la famiglia dispone di una selezione senza un livello memorizzato, la preferenza letta utilizza `ADVANCED`. Una selezione non è la prova che l’Allievo può accedere a tutti i corsi di formazione associati a tale criterio.

### Campi richiesta preferenze

| Chiave JSON | Tipo | Requisito POST | utilizzo PATCH |
| --- | --- | --- | --- |
| dati | Object | Necessario | Necessario |
| data.id | Stringa | Obbligatorio; utilizza la preferenza autonoma GET data.id | Obbligatorio; utilizza lo stesso ID preferenza dell’Allievo |
| data.type | Stringa | Obbligatorio; userRecommendationsPreferences | Obbligatorio; userRecommendationsPreferences |
| data.attributes | Object | Fornire le famiglie di criteri abilitate | Specificare le opzioni da aggiungere o aggiornare |
| data.attributes.products | Matrice di oggetti | Non vuoto quando i criteri del prodotto sono abilitati | Omesso/vuoto lascia invariate le scelte del prodotto |
| data.attributes.products[].id | Stringa | Richiesto per ogni scelta di prodotto; copia dalla ricerca di prodotto | Richiesto per ogni scelta di prodotto |
| data.attributes.products[].levels | Stringa matrice | Facoltativo solo quando i livelli appartengono a prodotti; al massimo un valore | La scelta fornita senza un livello elimina il livello di storage |
| data.attributes.roles | Matrice di oggetti | Non vuoto quando i criteri del ruolo sono abilitati | Omesso/vuoto lascia invariate le scelte di ruolo |
| data.attributes.roles[].id | Stringa | Obbligatorio per ogni scelta di ruolo; copia da ricerca ruolo | Obbligatorio per ogni scelta di ruolo fornita |
| data.attributes.roles[].levels | Stringa matrice | Facoltativo solo quando i livelli appartengono a ruoli; al massimo un valore | La scelta fornita senza un livello elimina il livello di storage |

Non inviare nomi di criteri globali, descrizioni, immagini o relazioni di pagina per modificarne le definizioni tramite una scrittura di preferenza. Utilizza solo i campi di selezione mostrati qui. Queste operazioni di scrittura non aggiornano i punteggi delle abilità o dei consigli.

## Endpoint 1

**GET /recommendationProducts**

Carica i criteri di prodotto o argomento per la selezione delle preferenze di un Allievo. Utilizza le ricerche con ID attivo per leggere i metadati per i criteri già selezionati dall’Allievo.

**Allievo:** Allievo:read. **Amministratore:** Non Supportato. **Tariffa supportata:** 15 richieste al minuto. **Corpo della richiesta:** Nessun corpo.

### Prerequisiti e parametri

Per un elenco pulito, l’esperienza consigliata deve essere attiva e i criteri del prodotto devono essere abilitati. L’Amministratore è il proprietario della configurazione dei consigli e dei valori attivi; i risultati predefiniti dell’Allievo dipendono anche dalla visibilità configurata, dall’accesso al catalogo e dalle mappature dei corsi di formazione.

| Parametro | Posizione e tipo | Necessario | Valori predefiniti o consentiti | Utilizzo |
| --- | --- | --- | --- | --- |
| id | Query; ID stringa separati da virgole | No | Omesso; massimo 10 | Utilizza gli ID prodotto consigliati completi dai dati di questo endpoint[].id; gli ID ruolo non sono accettati in questa posizione |
| filter.showAllRecommendationCriteria | Query; booleano | No | false; true o false | Senza ID, true legge tutti i criteri di prodotto attivi per l’account invece di applicare il filtro del catalogo Allievi |
| fields[recommendationProduct] | Query; nomi di campi separati da virgole | No | Omesso; ID, nome, descrizione, imageUrl, pagine, livelli | Selezione del campo facoltativa; non è elencata nella tabella dei parametri di riferimento API di questa operazione |

Quando è presente l&#39;argomento id, vengono scelti direttamente i criteri richiesti. Il parametro show-all viene ignorato. Una ricerca ID esplicita rimane limitata ai criteri di prodotto attivi nell’account, ma non esegue il passaggio di individuazione dell’ID visibile predefinito. Inizia con la chiamata pulita per verificare la disponibilità del prodotto anziché utilizzare gli ID come controllo della configurazione delle funzionalità.

### Richiesta e risposta pulite

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts
```

**200 OK**, risposta abbreviata:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/recommendationProducts"
  },
  "data": [
    {
      "id": "recommendationProduct:2101",
      "type": "recommendationProduct",
      "attributes": {
        "name": "Data Platform",
        "description": "Data preparation and analytics",
        "imageUrl": "https://example.com/images/data-platform.png"
      }
    },
    {
      "id": "recommendationProduct:2102",
      "type": "recommendationProduct",
      "attributes": {
        "name": "Workflow Tools",
        "description": "Process design and automation"
      }
    }
  ]
}
```

Leggere `data[index].id` di ogni oggetto e confermare `data[index].type = recommendationProduct`. Utilizza l&#39;ID completo in una selezione di prodotti o in una ricerca successiva. I valori descrittivi sono inferiori a `attributes`.

### Ricerca mirata e ricerca interamente attiva

Copia ID dall’elenco dei prodotti:

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?ids=recommendationProduct:2101,recommendationProduct:2102
```

Per recuperare i criteri di prodotto dell’account attivo senza filtrare il catalogo degli allievi, ometti gli ID e utilizza il parametro di query public:

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?filter.showAllRecommendationCriteria=true
```

La descrizione di riferimento API cita un filtro recommendationCriteria. Questa operazione non richiede un parametro aggiuntivo di questo tipo. Utilizzare showAllRecommendationCriteria direttamente come illustrato in precedenza. Non include valori inattivi o ritirati e non consente l’accesso ai corsi di formazione.

### Paginazione, ordinamento, include e avvertenze

- Non è supportata alcuna impaginazione, ordinamento o espansione di inclusione. Il limite di 10 ID è un limite di batch di query e non la dimensione massima della raccolta non filtrata.
- Gli ID non validi vengono rifiutati. Gli ID ben formati mancanti, inattivi o provenienti da un altro account vengono omessi dal risultato. Una ricerca può restituire `data: []` con 200.
- Non presumere che il campo del modello dei livelli annunciati sia compilato da questa ricerca. Leggi i livelli selezionati dalle preferenze dell’Allievo e utilizza l’associazione a livello dell’account.
- Le definizioni globali dei prodotti sono gestite nell’app di amministrazione. Nella preferenza vengono scritti solo i prodotti selezionati, che non vengono rinominati né modificati.
- Leggete il concatenamento di pagine facoltativo solo se presente. Una relazione pagine non aggiunge un parametro include.

### Errori e risoluzione dei problemi

| risultato HTTP | Condizione | Risoluzione dei problemi |
| --- | --- | --- |
| 401 | Credenziali non valide o contesto di amministrazione | [Credenziali e ruolo effettivo](#credentials-and-effective-role) |
| 400 | Criteri di prodotto non disponibili in un elenco di controllo non crittografato | [Famiglia di criteri di ricerca disabilitata](#disabled-lookup-criterion-family) |
| 400 | ID prodotto non validi | [ID dei criteri di ricerca non validi](#malformed-lookup-criterion-ids) |
| 400 | Più di 10 ID query | [Limite ID query](#query-id-limit) |
| 400 | Selettore di campo non valido | [Chiave del selettore di campo non corretta](#incorrect-field-selector-key) e [valore](#incorrect-field-selector-value) |
| 200 con dati vuoti | Nessun criterio attivo corrispondente in questo risultato | [Ricerca criterio vuoto](#empty-criterion-lookup) |

Per gli errori di intestazione, vedere [Tipi di supporti non supportati](#unsupported-media-types).

## Endpoint 2

**GET /recommendationRoles**

Carica i criteri del ruolo di business per la selezione delle preferenze dell’Allievo. Un ruolo di suggerimento può essere rinominato nell&#39;interfaccia utente e non è un ruolo di autorizzazione account ALM.

**Allievo:** Allievo:read. **Amministratore:** Non Supportato. **Tariffa supportata:** 15 richieste al minuto. **Corpo della richiesta:** Nessun corpo.

### Prerequisiti e parametri

Per un elenco pulito, l’esperienza consigliata deve essere attiva e i criteri ruolo devono essere abilitati. L’Amministratore controlla la famiglia abilitata, i valori attivi e la visibilità dell’Allievo. Gli Autori gestiscono le mappature di formazione pertinenti.

| Parametro | Posizione e tipo | Necessario | Valori predefiniti o consentiti | Utilizzo |
| --- | --- | --- | --- | --- |
| id | Query; ID stringa separati da virgole | No | Omesso; massimo 10 | Utilizza gli ID recommendationRole completi dai dati di questo endpoint[].id; gli ID prodotto non sono accettati qui |
| filter.showAllRecommendationCriteria | Query; booleano | No | false; true o false | Senza ID, true legge tutti i criteri del ruolo attivo per l’account invece di applicare il filtro del catalogo Allievi |
| fields[recommendationRole] | Query; nomi di campi separati da virgole | No | Omesso; ID, nome, descrizione, imageUrl, pagine, livelli | Selezione del campo facoltativa; non è elencata nella tabella dei parametri di riferimento API di questa operazione |

Quando è presente il parametro ids, il parametro show-all viene ignorato. Le ricerche esplicite limitano ancora i risultati ai criteri del ruolo attivo nell’account, ma ignorano il passaggio di individuazione dell’ID visibile predefinito e il relativo controllo di abilitazione al ruolo. Utilizza una chiamata di elenco pulita durante il controllo della configurazione.

### Richiesta e risposta pulite

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles
```

**200 OK**, risposta abbreviata:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/recommendationRoles"
  },
  "data": [
    {
      "id": "recommendationRole:3101",
      "type": "recommendationRole",
      "attributes": {
        "name": "Data Analyst",
        "description": "Business analysis and reporting"
      }
    },
    {
      "id": "recommendationRole:3102",
      "type": "recommendationRole",
      "attributes": {
        "name": "Integration Specialist",
        "description": "Connecting business applications"
      }
    }
  ]
}
```

Lettura di `data[index].id` e `data[index].type = recommendationRole`. Utilizzare questi ID in `attributes.roles` per le scritture delle preferenze, non come assegnazioni di ruoli di account utente.

### Ricerca mirata e ricerca interamente attiva

Copiare gli ID ruolo dall&#39;elenco dei ruoli:

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?ids=recommendationRole:3101,recommendationRole:3102
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?filter.showAllRecommendationCriteria=true
```

Utilizzatele come alternative separate. La seconda chiamata omette gli ID e recupera i criteri del ruolo di account attivo senza filtrare il catalogo degli Allievi. Anche se la descrizione di riferimento dell’API ne cita uno, non è necessario alcun filtro recommendationCriteria aggiuntivo.

### Paginazione, ordinamento, include e avvertenze

- Non è supportata alcuna impaginazione, ordinamento o espansione di inclusione. Una raccolta non filtrata non è una pagina con dieci record.
- Convalida degli ID ruolo non valida. Gli ID mancanti, inattivi o tra account correttamente formati vengono omessi, dando potenzialmente luogo a una matrice vuota di 200 elementi.
- Le ricerche non forniscono il livello di ruolo selezionato dell’Allievo. Le letture delle preferenze portano il livello selezionato quando i livelli sono associati ai ruoli.
- Se i livelli appartengono a prodotti, non associare livelli a scelte di ruolo in POST o PATCH.
- Un ruolo selezionato non consente l’accesso ai corsi di formazione né alle autorizzazioni necessarie per fungere da amministratore, autore o altro utente.

### Errori e risoluzione dei problemi

| risultato HTTP | Condizione | Risoluzione dei problemi |
| --- | --- | --- |
| 401 | Credenziali non valide o contesto di amministrazione | [Credenziali e ruolo effettivo](#credentials-and-effective-role) |
| 400 | Criteri di ruolo non disponibili in un elenco non modificabile | [Famiglia di criteri di ricerca disabilitata](#disabled-lookup-criterion-family) |
| 400 | ID ruolo non validi | [ID dei criteri di ricerca non validi](#malformed-lookup-criterion-ids) |
| 400 | Più di 10 ID query | [Limite ID query](#query-id-limit) |
| 400 | Selettore di campo non valido | [Chiave del selettore di campo non corretta](#incorrect-field-selector-key) e [valore](#incorrect-field-selector-value) |
| 200 con dati vuoti | Nessun criterio attivo corrispondente in questo risultato | [Ricerca criterio vuoto](#empty-criterion-lookup) |

Per gli errori di intestazione, vedere [Tipi di supporti non supportati](#unsupported-media-types).

## Endpoint 3

**GET /users/{userId}/recommendationPreferences**

Leggi le preferenze correnti per ruolo e prodotto dell’Allievo che ha effettuato l’accesso. Utilizzare questa chiamata prima di un POST sostitutivo e per confermare le modifiche delle preferenze supportate.

**Allievo:** Allievo:read; solo se stesso. **Amministratore:** Non Supportato. **Tariffa supportata:** 15 richieste al minuto. **Corpo della richiesta:** Nessun corpo.

### Prerequisiti e parametri

L’esperienza consigliata deve essere disponibile. Ottieni l’ID utente del chiamante con lo stesso token di Allievo:

```http
GET https://learningmanager.adobe.com/primeapi/v2/user
```

Risposta identità ridotta:

```json
{
  "data": {
    "id": "89701",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    }
  }
}
```

| Parametro | Posizione e tipo | Necessario | Origine o valori consentiti | Utilizzo |
| --- | --- | --- | --- | --- |
| userID | Percorso; stringa | Sì | GET /user: data.id | Deve identificare l’Allievo del token |
| fields[userRecommendationsPreferences] | Query; nomi di campi separati da virgole | No | id, prodotti, ruoli | Selezione del campo opzionale; ometti per la risposta pulita |

Nessuna autorizzazione di lettura arbitraria per l&#39;utente su questo endpoint. Un token di amministrazione non può leggere le preferenze di un’altra persona tramite questo percorso.

### Richiesta e risposta pulite

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
```

**200 OK**, risposta abbreviata per un account con livelli associati a ruoli:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences"
  },
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "name": "Data Platform"
        },
        {
          "id": "recommendationProduct:2102",
          "name": "Workflow Tools"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101",
          "name": "Data Analyst",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

Copia `data.id` per lo stesso POST o corpo PATCH dell’Allievo. Il percorso utilizza `89701`, mentre il corpo utilizza l&#39;identificatore `userRecommendationPreferences:89701` restituito.

Se non viene restituita alcuna scelta, la risorsa preferenza può comunque essere presente:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences"
  },
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {}
  }
}
```

Utilizzare questo GET per ottenere l’ID della risorsa preferenza prima della prima scrittura dell’Allievo. Non considerare gli attributi vuoti come un utente o una risorsa preferenza mancante.

### Paginazione, ordinamento, include e avvertenze

- Lettura a risorsa singola, senza parametri di impaginazione o ordinamento.
- L&#39;espansione di inclusione non è supportata. Prodotti e ruoli incorporati in `data.attributes.products` e `data.attributes.roles`.
- Per le descrizioni o le immagini, utilizzare i relativi ID completi in chiamate separate a prodotti o GET di ruoli, come spiegato nella [procedura dettagliata relativa alle informazioni](#include-support-and-related-information).
- Solo i criteri attivi vengono restituiti come scelte di prodotto e ruolo. Non equiparare una scelta assente a una definizione globale mancante.
- Una selezione archiviata senza un livello viene letta come `ADVANCED` quando per tale famiglia sono abilitati i livelli. I livelli vengono omessi per una famiglia senza associazione di livelli.
- Questa risposta non elenca i corsi di formazione ignorati e non è un feed dei risultati dei suggerimenti.

### Errori e risoluzione dei problemi

| risultato HTTP | Condizione | Risoluzione dei problemi |
| --- | --- | --- |
| 401 | Credenziali non valide o contesto di amministrazione | [Credenziali e ruolo effettivo](#credentials-and-effective-role) |
| 400 | userId è diverso dall’Allievo del token | [ID utente e preferenza autonomi](#self-only-user-and-preference-ids) |
| 400 | L’esperienza consigliata non è disponibile | [Funzionalità consiglio non attiva](#recommendation-feature-not-live) |
| 400 | Selezione del campo non valida | [Chiave del selettore di campo non corretta](#incorrect-field-selector-key) e [valore](#incorrect-field-selector-value) |
| 400 | Intestazione di accettazione errata | [Tipi di supporti non supportati](#unsupported-media-types) |

Una risorsa di preferenza autonoma esistente con attributi vuoti viene letta correttamente, non è un errore da correggere nell’interfaccia utente per Amministratori o Autori.

## Endpoint 4

**POST /users/{userId}/recommendationPreferences**

Crea o ricrea le preferenze di prodotto e ruolo dell’Allievo. **Operazione sostitutiva:** le selezioni precedenti di prodotto e ruolo vengono rimosse e sostituite dal set specificato.

**Allievo:** Allievo:write; solo se stesso. **Amministratore:** Non Supportato. **Tariffa supportata:** 15 richieste al minuto. **Corpo della richiesta:** JSON richiesto. Utilizza l’Allievo :read anche per l’individuazione e la lettura dell’ID.

### Prerequisiti e ID da sostituire

1. **Sviluppatore:** Utilizza GET /user con il token dell’Allievo per ottenere l’ID utente. Leggere GET /users/{userId}/recommendationPreferences e copiarne il file data.id per il corpo.
2. **Amministratore:** verificare che l&#39;esperienza consigliata sia attiva e identificare ogni famiglia di criteri abilitata.
3. **Amministratore:** Per l&#39;esempio principale riportato di seguito, è necessario abilitare sia i prodotti che i ruoli, con livelli associati ai ruoli.
4. **Sviluppatore:** Ottieni ID prodotto attivi da GET /recommendationProducts e ID ruolo attivo da GET /recommendationRoles. Sostituisci tutti gli ID di esempio con i valori di account.
5. **Allievo e sviluppatore:** esamina le selezioni esistenti e la sostituzione proposta. Includi tutte le scelte di prodotto e ruolo che l’Allievo intende mantenere; per ogni famiglia abilitata è necessaria almeno una scelta.

| Valore di esempio | Sostituisci con |
| --- | --- |
| Percorso userId 89701 | GET /user: data.id per l’Allievo che ha effettuato l’accesso |
| Corpo utenteConsiglioPreferenze:89701 | Preferenze di GET self: data.id per lo stesso Allievo |
| recommendationProduct:2101 | Un ID prodotto restituito da GET /recommendationProducts |
| recommendationRole:3101 | ID ruolo restituito da GET /recommendationRoles |
| INTERMEDIO | Il livello di ruolo consentito previsto per l’Allievo, per un account in cui sono abilitati i livelli di ruolo |

Le scritture delle preferenze controllano gli ID ruolo e prodotto forniti in base ai criteri dell&#39;account attivo. Non creano nuove definizioni da nomi o ID e non consentono l’accesso ai relativi corsi di formazione.

### Parametri

| Parametro | Posizione e tipo | Necessario | Utilizzo |
| --- | --- | --- | --- |
| userID | Percorso; stringa | Sì | ID utente dell’Allievo da GET /user |
| corpo | Corpo; oggetto JSON | Sì | wrapper dati con l&#39;id preferenza restituito, type=userRecommendationsPreferences e gli attributi di scelta prodotto/ruolo |

Utilizza il [riferimento dettagliato al campo della richiesta](#preference-request-fields). Il modello di riepilogo dei riferimenti API non elenca ogni attributo preferenza; mantieni il wrapper dei dati completo e le matrici di attributi mostrate di seguito.

### Metodo, percorso e corpo pronto per incollare

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
Content-Type: application/vnd.api+json;charset=UTF-8
```

Sostituisci gli ID di esempio e conferma i prerequisiti prima di incollare questo JSON nel campo del corpo della richiesta:

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

In questo esempio le selezioni vengono sostituite con un prodotto e un ruolo a livello INTERMEDIO. Non è un&#39;istruzione per accodare queste scelte al set esistente.

### Risposta corretta e conferma

```http
HTTP/1.1 202 Accepted
```

**nessun corpo della risposta**. Il riferimento API elenca 200 per questa operazione. La risposta corretta è 202 Accettato. Non analizzare una risorsa preferenza aggiornata da questa risposta.

1. Chiama GET /users/89701/recommendationPreferences utilizzando lo studente :read.
2. Confrontare gli ID ruolo e prodotto restituiti con la sostituzione prevista. Le scelte omesse dalla sostituzione non vengono mantenute.
3. Controllare il livello restituito nella famiglia associata. Utilizza ricerche separate per prodotto o ruolo per descrizioni e immagini.

Esempio di forma di selezione dopo la sostituzione, abbreviata:

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "name": "Data Platform"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101",
          "name": "Data Analyst",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

### Organismi per altre configurazioni account

Utilizza solo la variante che corrisponde alle famiglie abilitate dell’account e all’associazione a livello. Ogni oggetto JSON seguente è un **corpo sostitutivo**, non un aggiornamento incrementale. Il metodo, le autorizzazioni autonome, il percorso, i passaggi di sostituzione dell&#39;ID e la procedura di lettura precedente sono validi per ogni variante.

#### Prodotti solo con livelli di prodotto

**Prerequisiti:** criteri del prodotto abilitati, criteri del ruolo disabilitati e livelli associati ai prodotti. Ottieni l’ID prodotto da GET /recommendationProducts.

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "levels": [
            "BEGINNER"
          ]
        }
      ]
    }
  }
}
```

#### Solo ruoli con livelli di ruolo

**Prerequisiti:** criteri ruolo abilitati, criteri prodotto disabilitati e livelli associati ai ruoli. Ottenere l&#39;ID ruolo da GET /recommendationRoles.

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "roles": [
        {
          "id": "recommendationRole:3101",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

#### Prodotti e ruoli senza livelli

**Prerequisiti:** Entrambe le famiglie abilitate; nessuna delle due famiglie utilizza i livelli. Ottenere entrambi gli ID dai rispettivi endpoint di ricerca.

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101"
        }
      ]
    }
  }
}
```

#### Prodotti e ruoli con livelli di prodotto

**Prerequisiti:** Entrambe le famiglie abilitate; livelli associati ai prodotti, non ruoli. Ottenere entrambi gli ID dai rispettivi endpoint di ricerca.

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "levels": [
            "ADVANCED"
          ]
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101"
        }
      ]
    }
  }
}
```

Per una singola famiglia abilitata senza livelli, omettere il membro dei livelli dall&#39;oggetto di scelta della famiglia. Non inviare una famiglia disabilitata per soddisfare un esempio scritto per una configurazione diversa.

### Paginazione, ordinamento, include e avvertenze

- In questa scrittura non è supportato alcun parametro di paginazione, ordinamento o inclusione. La lettura e la ricerca di metadati sono richieste separate.
- Ogni famiglia abilitata deve avere almeno una scelta in POST. Una matrice vuota non consente di ignorare una famiglia abilitata.
- Utilizzare una singola voce per ID criterio. Al massimo un livello è accettato e solo per la famiglia associata.
- I nomi, le descrizioni, gli URL delle immagini e il collegamento delle pagine non devono essere inclusi nel corpo di scrittura. Non sono aggiornamenti di definizioni globali.
- La sostituzione delle preferenze non cancella l’elenco dei suggerimenti degli allievi per ignorare o modificare le impostazioni dei suggerimenti dell’account.

### Errori e risoluzione dei problemi

| risultato HTTP | Condizione | Risoluzione dei problemi |
| --- | --- | --- |
| 401 | Credenziali errate o ruolo effettivo | [Credenziali e ruolo effettivo](#credentials-and-effective-role) |
| 400 | L&#39;ID del percorso o del corpo della preferenza non è quello del chiamante | [ID utente e preferenza autonomi](#self-only-user-and-preference-ids) |
| 400 | L’esperienza consigliata non è disponibile | [Funzionalità consiglio non attiva](#recommendation-feature-not-live) |
| 400 | Famiglia abilitata mancante in POST | [Selezioni POST obbligatorie](#required-post-selections) |
| 400 | Una famiglia fornita è disabilitata | [Famiglia di criteri payload disabilitata](#disabled-payload-criterion-family) |
| 400 | Livelli mappati alla famiglia sbagliata | [Livelli nella famiglia sbagliata](#levels-on-the-wrong-family) |
| 400 | ID selezionati non validi | [ID ruolo o prodotto selezionato non valido](#invalid-selected-product-or-role-ids) |
| 400 | Valori di livello multipli o non validi | [Più livelli](#multiple-levels-for-one-choice) e [valore di livello non valido](#invalid-level-value) |
| 400 | Voci in conflitto per un ID | [Scelte duplicate in conflitto](#conflicting-duplicate-choices) |
| 400 | Il wrapper del corpo, i tipi o JSON non sono validi | [Oggetto dati mancante](#missing-data-object), [tipo di attributo](#incorrect-attribute-type) e [corpo JSON](#invalid-json-body) |

Per gli errori di tipo di contenuto e tipo di risorsa, vedere [Tipi di supporto non supportati](#unsupported-media-types) e [Tipo di risorsa preferenza non riconosciuto](#unrecognized-preference-resource-type).

## Punto finale 5

**PATCH /users/{userId}/recommendationPreferences**

Aggiungi o aggiorna le scelte di prodotto o ruolo selezionate senza sostituire le altre selezioni dell’Allievo. Le voci esistenti con gli ID forniti vengono aggiornate; è possibile aggiungere nuovi criteri attivi.

**Allievo:** Allievo:write; solo se stesso. **Amministratore:** Non Supportato. **Tariffa supportata:** 15 richieste al minuto. **Corpo della richiesta:** JSON richiesto. Utilizza l&#39;Allievo :read per individuazione e conferma.

### Prerequisiti e parametri

1. **Sviluppatore:** ottenere l&#39;ID utente del chiamante da GET /user e l&#39;ID delle preferenze del corpo dalle preferenze di GET Self.
2. **Amministratore:** verifica che l’esperienza consigliata sia attiva e che la famiglia in fase di modifica sia abilitata.
3. **Amministratore:** L&#39;esempio principale richiede livelli associati a ruoli.
4. **Sviluppatore:** Copia recommendationRole:3101 da GET /recommendationRoles, sostituendolo con l&#39;ID ruolo account attivo previsto. Utilizza l’ID di preferenza autonoma restituito nel corpo.
5. **Allievo e sviluppatore:** rivedere la modifica prevista. Includi un livello esplicito quando si mantiene o si modifica un livello selezionato in precedenza.

| Parametro | Posizione e tipo | Necessario | Utilizzo |
| --- | --- | --- | --- |
| userID | Percorso; stringa | Sì | Identità chiamante da GET /user |
| corpo | Corpo; oggetto JSON | Sì | wrapper dati con l&#39;ID preferenza del chiamante, type=userRecommendationsPreferences e le scelte fornite |

PATCH non richiede l&#39;inserimento di tutte le famiglie abilitate. Un array di ruoli o prodotti omesso o vuoto lascia invariate le scelte esistenti della famiglia.

### Metodo, percorso e corpo pronto per incollare

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Configurazione richiesta:** ruoli abilitati; livelli associati ai ruoli. Sostituire userId, l&#39;ID preferenza e l&#39;ID ruolo utilizzando gli endpoint di individuazione sopra riportati.

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "roles": [
        {
          "id": "recommendationRole:3101",
          "levels": [
            "ADVANCED"
          ]
        }
      ]
    }
  }
}
```

In questo modo la scelta del ruolo fornita viene modificata in AVANZATE. Altri ruoli e prodotti non vengono rimossi per omissione.

### Risposta corretta e conferma

```http
HTTP/1.1 202 Accepted
```

**nessun corpo della risposta**. Il riferimento API ne elenca 200; la risposta corretta è 202 Accettato.

1. Leggi GET /users/89701/recommendationPreferences con l’Allievo:read.
2. Trovare il ruolo aggiornato in base all&#39;ID completo in data.attributes.roles.
3. Confermare che il livello sia AVANZATE e confrontare le altre selezioni con le preferenze di pre-modifica.

Parte del ruolo ridotta della risposta di rilettura; le altre selezioni non vengono visualizzate:

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "roles": [
        {
          "id": "recommendationRole:3101",
          "name": "Data Analyst",
          "levels": [
            "ADVANCED"
          ]
        }
      ]
    }
  }
}
```

### Esempio di aggiornamento del prodotto

**Configurazione richiesta:** prodotti abilitati e livelli associati ai prodotti. Si tratta di una configurazione alternativa all&#39;esempio principale a livello di ruolo. Ottieni recommendationProduct:2102 da GET /recommendationProducts; mantiene lo stesso chiamante e la stessa identità di preferenza autonoma.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
Content-Type: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2102",
          "levels": [
            "BEGINNER"
          ]
        }
      ]
    }
  }
}
```

Conferma il livello del prodotto selezionato tramite le preferenze di GET. Le altre scelte di prodotto e ruolo vengono mantenute a meno che non vengano esplicitamente rimosse tramite DELETE.

### Impostazione predefinita del livello di un ruolo fornito

**Configurazione richiesta:** ruoli abilitati e livelli associati ai ruoli. Utilizza questo corpo solo quando l’Allievo intende mantenere il livello predefinito anziché quello precedente. Ottenere l&#39;ID ruolo da GET /recommendationRoles e l&#39;ID preferenza da GET Self Preferences.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
Content-Type: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "roles": [
        {
          "id": "recommendationRole:3101"
        }
      ]
    }
  }
}
```

Per questa scelta, omettendo i livelli viene cancellato il livello memorizzato; un GET di preferenze utilizza ADVANCED mentre i livelli di ruolo sono abilitati. Questa operazione non rimuove la scelta del ruolo. Per mantenere un livello precedente, invia esplicitamente il valore consentito.

### Paginazione, ordinamento, include e avvertenze

- Su PATCH non è supportata alcuna impaginazione, ordinamento o espansione di inclusione.
- Le family array vuote non eliminano le scelte. Utilizzare DELETE con gli ID dei criteri selezionati per la rimozione.
- Il livello di una scelta fornita non è un aggiornamento parziale del sottocampo: omettendo i livelli non viene mantenuto un livello memorizzato.
- Per ogni criterio fornito è accettato al massimo un livello consentito. I livelli devono corrispondere all’associazione familiare dell’account.
- Utilizza ID di criterio univoci nel corpo e invia solo i campi di selezione, non i metadati globali.

### Errori e risoluzione dei problemi

| risultato HTTP | Condizione | Risoluzione dei problemi |
| --- | --- | --- |
| 401 | Credenziali errate o ruolo effettivo | [Credenziali e ruolo effettivo](#credentials-and-effective-role) |
| 400 | L&#39;ID preferenza percorso o corpo non è quello del chiamante | [ID utente e preferenza autonomi](#self-only-user-and-preference-ids) |
| 400 | L’esperienza consigliata non è disponibile | [Funzionalità consiglio non attiva](#recommendation-feature-not-live) |
| 400 | Una famiglia fornita è disabilitata | [Famiglia di criteri payload disabilitata](#disabled-payload-criterion-family) |
| 400 | Livelli mappati alla famiglia sbagliata | [Livelli nella famiglia sbagliata](#levels-on-the-wrong-family) |
| 400 | ID selezionati non validi | [ID ruolo o prodotto selezionato non valido](#invalid-selected-product-or-role-ids) |
| 400 | Livelli multipli o non validi | [Più livelli](#multiple-levels-for-one-choice) e [valore di livello non valido](#invalid-level-value) |
| 400 | Scelte duplicate in conflitto | [Scelte duplicate in conflitto](#conflicting-duplicate-choices) |
| 400 | Il wrapper del corpo, il tipo di attributo o JSON non è valido | [Dati mancanti](#missing-data-object), [tipo di attributo](#incorrect-attribute-type) e [corpo JSON](#invalid-json-body) |

La regola missing-enabled-family POST non si applica a PATCH. Per gli errori di tipo intestazione o risorsa, vedere [Tipi di supporto non supportati](#unsupported-media-types) e [Tipo di risorsa preferenza non riconosciuto](#unrecognized-preference-resource-type).

## Punto finale 6

**DELETE /users/{userId}/recommendationPreferences**

Rimuovi le preferenze selezionate per il prodotto o il ruolo dall’Allievo che ha effettuato l’accesso. Questa operazione rimuove le selezioni personali, non le definizioni dei criteri globali del conto.

**Allievo:** Allievo:write; solo se stesso. **Amministratore:** Non Supportato. **Tariffa supportata:** 15 richieste al minuto. **Corpo della richiesta:** Nessun corpo. La query ID è obbligatoria.

### Prerequisiti e parametri

1. Ottieni l’ID utente dell’Allievo da GET /user con lo stesso token di Allievo.
2. Leggi GET /users/{userId}/recommendationPreferences per identificare gli ID prodotto e ruolo selezionati da rimuovere. Gli ID prodotto provengono anche da GET /recommendationProducts; gli ID ruolo provengono da GET /recommendationRoles.
3. Conferma che la rimozione è l’azione prevista dall’Allievo. L’esperienza consigliata deve essere disponibile.
4. Prepara al massimo dieci ID di criteri completi per richiesta. Utilizza l’Allievo :read per ispezionare il risultato in seguito.

| Parametro | Posizione e tipo | Necessario | Utilizzo |
| --- | --- | --- | --- |
| userID | Percorso; stringa | Sì | ID utente del chiamante da GET /user |
| id | Query; ID stringa separati da virgole | Sì | ID prodotto o ruolo dalle scelte delle preferenze o dalla ricerca dei criteri di corrispondenza; massimo 10; è possibile combinare entrambi i tipi |

Utilizzare le stringhe complete, inclusi i prefissi recommendationProduct o recommendationRole. L&#39;immissione di nomi, suffissi numerici o ID risorsa preferenza non sostituisce gli ID criterio.

### Richiesta e risposta

Sostituire l&#39;ID utente di esempio e gli ID dei criteri prima di utilizzare questa richiesta bodyless:

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences?ids=recommendationProduct:2101,recommendationRole:3101
```

```http
HTTP/1.1 204 No Content
```

**nessun corpo della richiesta e nessun corpo della risposta**. Il riferimento API elenca 200 per questa operazione. Se si rimuove l’operazione, viene restituito 204 Nessun contenuto.

### Conferma il risultato

1. Leggi GET /users/89701/recommendationPreferences utilizzando l’Allievo:read.
2. Verificare che gli ID dei criteri desiderati non siano più inclusi nelle selezioni restituite.
3. Conferma che le altre scelte che l’Allievo intende mantenere sono ancora presenti.

Se non viene restituita alcuna opzione attiva, la risposta può essere abbreviata:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences"
  },
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {}
  }
}
```

La risorsa preferenza può rimanere presente con attributi vuoti. Non si prevede che DELETE rimuova l&#39;utente o la risorsa globale prodotto o ruolo.

### Paginazione, ordinamento, include e avvertenze

- Non è supportata alcuna impaginazione, ordinamento o espansione di inclusione.
- La query ID richiesta è un elenco di rimozione selezionato, non una pagina o un filtro per una raccolta restituita.
- Se si elimina una preferenza di criterio, viene rimossa anche la selezione del livello. In questo caso non è presente alcun parametro DELETE specifico per il livello.
- La rimozione di una scelta già rimossa può comunque avere esito positivo con 204. Questo stato non prova che un criterio globale sia stato eliminato.
- Non utilizzare un valore di ID vuoto per cancellare l&#39;intera risorsa preferenza. Ottenere gli ID dei criteri previsti e inviare batch espliciti.
- Questa chiamata non cancella i corsi di formazione ignorati né modifica la configurazione globale dei suggerimenti.

### Errori e risoluzione dei problemi

| risultato HTTP | Condizione | Risoluzione dei problemi |
| --- | --- | --- |
| 401 | Credenziali errate o ruolo effettivo | [Credenziali e ruolo effettivo](#credentials-and-effective-role) |
| 400 | userId non è l’Allievo del chiamante | [ID utente e preferenza autonomi](#self-only-user-and-preference-ids) |
| 400 | L’esperienza consigliata non è disponibile | [Funzionalità consiglio non attiva](#recommendation-feature-not-live) |
| 400 | query id omessa | [ID DELETE mancanti](#missing-delete-ids) |
| 400 | id non contiene valori utilizzabili | [ID DELETE vuoti](#blank-delete-ids) |
| 400 | Formato ID prodotto o ruolo non valido | [ID criteri DELETE non validi](#malformed-delete-criterion-ids) |
| 400 | Più di 10 ID query | [Limite ID query](#query-id-limit) |

## Punto finale 7

**POST/recommendationPreferences/learningObjects/{loId}/ignore**

Aggiungi un oggetto di apprendimento all’elenco degli oggetti da ignorare consigliati per l’Allievo che ha effettuato l’accesso. Utilizza questo per il flusso di lavoro personale di un Allievo Non consigliare questo flusso di lavoro, non per rimuovere il corso di formazione dall’account.

**Allievo:** Allievo:write; elenco di esclusione del chiamante. **Amministratore:** Non Supportato. **Tariffa supportata:** 15 richieste al minuto. **Corpo della richiesta:** Nessun corpo.

### Prerequisiti e parametri

1. Utilizza il token dell’Allievo previsto e un account in cui è disponibile l’esperienza consigliata.
2. Scegli un corso di formazione di prova esistente di cui l’Allievo intende modificare l’esclusione.
3. Ottieni l’ID completo da GET /learningObjects con il valore filter.loTypes appropriato. Utilizza GET /learningObjects/{id} per ispezionare il corso di formazione scelto. Nella sezione [Trova gli ID necessari](#find-the-ids-you-need) è elencata la chiamata di individuazione per ogni tipo accettato.
4. I tipi accettati sono corso, programma di apprendimento e certificazione. Non inviare una risorsa formativa né rinominare il prefisso API di un percorso di apprendimento.

| Parametro | Posizione e tipo | Necessario | Origine e modulo accettato |
| --- | --- | --- | --- |
| loId | Percorso; stringa | Sì | ID completo da individuazione/dettaglio oggetto di apprendimento: corso:4101, programma di apprendimento:4201 o certificazione:4301 |

L&#39;operazione non ha un parametro userId. Il token di accesso determina di chi viene modificato l’elenco di esclusione.

### Richiesta e risposta senza corpo

Sostituisci corso:4101 con l’ID restituito completo del corso selezionato:

```http
POST https://learningmanager.adobe.com/primeapi/v2/recommendationPreferences/learningObjects/course:4101/ignore
```

```http
HTTP/1.1 202 Accepted
```

Non inviare un corpo JSON. Il riferimento API elenca 200 per questa operazione. La risposta corretta è **202 Accettata senza corpo**.

La richiesta verifica solo che l’ID sia corretto, che il tipo sia un corso, un percorso di apprendimento o una certificazione (non una risorsa formativa) e che i criteri di consiglio siano abilitati per l’account; in caso contrario restituisce HTTP 400. **non** controlla che il corso di formazione esista. Un ID ben formato ma sconosciuto restituisce anche 202, quindi HTTP 202 conferma che la richiesta è stata accettata e non che il corso di formazione è stato trovato.

Per un percorso di apprendimento o una certificazione, utilizza il proprio identificatore completo nello stesso percorso, ad esempio learningProgram:4201 o certification:4301. Ottieni tali ID dalle corrispondenti chiamate di individuazione degli oggetti di apprendimento, non modificando il prefisso di un ID corso.

### Conferma l’accettazione e verifica l’esperienza dell’Allievo

1. Verifica la risposta 202 e conserva l’ID completo dell’oggetto di apprendimento nel record dell’applicazione relativo all’azione.
2. Per verificare l’esclusione, esegui una query sugli oggetti di apprendimento dello stesso Allievo con `POST /learningObjects/query` e `filter.excludeIgnoredRecommendations=true` (consulta la guida alle API del catalogo). L&#39;elenco Ignora viene applicato solo da tale query e solo quando il filtro è `true`. L&#39;impostazione predefinita è `false`. Si applica ai tipi di oggetti di apprendimento in `filter.loTypes` (impostazione predefinita `course`) e viene ignorato quando viene fornito `ids`. `GET /learningObjects` non applica l&#39;elenco ignora, quindi non utilizzarlo per confermare la modifica. In questa guida non viene documentato alcun effetto dell&#39;elenco Ignora in `GET /recommendations`.
3. Se l’Allievo sceglie di rimuovere l’esclusione in un secondo momento, usa DELETE sullo stesso percorso e ID per ignorare.

In questa GET di otto operazioni non è presente alcuna operazione di elenco di esclusione. Le preferenze di GET contengono scelte di prodotti e ruoli, non oggetti di apprendimento ignorati.

### Paginazione, ordinamento, include e avvertenze

- Un oggetto di apprendimento viene indirizzato per chiamata. Non esistono query, impaginazione, ordinamento o espansione di inclusione degli ID batch.
- L&#39;operazione modifica solo l&#39;esclusione personale del chiamante. Non elimina né ritira un corso, non rimuove un’iscrizione né modifica l’accesso al catalogo.
- L’aggiunta di una voce Ignora esistente non crea una seconda esclusione per lo stesso Allievo e oggetto di apprendimento.
- Utilizza un ID oggetto di apprendimento restituito per l’account desiderato e il flusso di lavoro dell’Allievo. Leggi il corso di formazione prima di modificarne l’esclusione.
- La configurazione dei criteri globali e i mapping dei corsi di formazione rimangono di proprietà dell’Amministratore e dell’Autore.

### Errori e risoluzione dei problemi

| risultato HTTP | Condizione | Risoluzione dei problemi |
| --- | --- | --- |
| 401 | Credenziali errate o ruolo effettivo | [Credenziali e ruolo effettivo](#credentials-and-effective-role) |
| 400 | ID oggetto di apprendimento non valido | [Formato ID oggetto di apprendimento non valido](#invalid-learning-object-id-format) |
| 400 | Tipo non supportato, inclusa risorsa formativa | [Tipo di oggetto di apprendimento non supportato](#unsupported-learning-object-type) |
| 400 | L’esperienza consigliata non è disponibile | [Funzionalità consiglio non attiva](#recommendation-feature-not-live) |

Nessuna impostazione Amministratore o Autore rende la risorsa formativa un tipo accettato per queste operazioni di ignoramento.

## Punto finale 8

**DELETE/recommendationPreferences/learningObjects/{loId}/ignore**

Rimuovi un oggetto di apprendimento dall’elenco di esclusione consigliato dell’Allievo che ha effettuato l’accesso. In questo modo viene rimossa l’esclusione personale; non si tratta di una pubblicazione di formazione, di un’iscrizione o di un’operazione di raccomandazione forzata.

**Allievo:** Allievo:write; elenco di esclusione del chiamante. **Amministratore:** Non Supportato. **Tariffa supportata:** 15 richieste al minuto. **Corpo della richiesta:** Nessun corpo.

### Prerequisiti e parametri

1. Utilizza il token dell’Allievo previsto in un account in cui è disponibile l’esperienza consigliata.
2. Riutilizza l’ID completo dell’oggetto di apprendimento acquisito per l’azione Ignora precedente. La sua origine è GET /learningObjects o GET /learningObjects/{id}; la sezione [Find the ID you need](#find-the-ids-you-need) (Trova gli ID necessari) fornisce chiamate di individuazione specifiche per tipo.
3. Conferma che l’Allievo intende rimuovere l’esclusione. I tipi accettati rimangono corso, programma di apprendimento e certificazione.

| Parametro | Posizione e tipo | Necessario | Utilizzo |
| --- | --- | --- | --- |
| loId | Percorso; stringa | Sì | Corso completo, percorso di apprendimento o ID di certificazione ottenuto dall’individuazione/dettaglio degli oggetti di apprendimento e conservato per l’azione Ignora |

Nessun parametro utente arbitrario e nessun corpo della richiesta.

### Richiesta e risposta senza corpo

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/recommendationPreferences/learningObjects/course:4101/ignore
```

```http
HTTP/1.1 202 Accepted
```

Il riferimento API elenca 200. La risposta corretta è **202 Accettata senza corpo**. Non confondete questa risposta con la risposta 204 restituita da DELETE preferenze.

### Conferma l’accettazione e verifica l’esperienza dell’Allievo

1. Verifica la risposta 202 per la richiesta utilizzando l’ID dell’oggetto di apprendimento completo previsto.
2. Aggiorna il record dell’applicazione dell’azione di esclusione dell’Allievo.
3. Per verificare il risultato, esegui una query sugli oggetti di apprendimento dello stesso Allievo con `POST /learningObjects/query` e `filter.excludeIgnoredRecommendations=true`. Sono ancora applicabili altri filtri per le query e la visibilità dell’Allievo; la rimozione di un’esclusione non forzerà la formazione nei risultati.

Nessuna risorsa dell&#39;elenco di ignoranza restituita da analizzare. GET /users/{userId}/recommendationPreferences non espone questo stato di esclusione.

### Paginazione, ordinamento, include e avvertenze

- Non è supportato alcun parametro di impaginazione, ordinamento, inclusione di espansione o ID batch.
- La rimozione di una voce di ignora già rimossa può comunque restituire 202 Accettato. Anche la rimozione di un ID inesistente restituisce 202.
- La richiesta non modifica le scelte di prodotto o ruolo, i criteri globali, la pubblicazione del corso di formazione o le iscrizioni dell’Allievo.
- Utilizza lo stesso identificatore completo che ha identificato il corso di formazione ignorato. Non sostituire un titolo o un suffisso numerico.

### Errori e risoluzione dei problemi

| risultato HTTP | Condizione | Risoluzione dei problemi |
| --- | --- | --- |
| 401 | Credenziali errate o ruolo effettivo | [Credenziali e ruolo effettivo](#credentials-and-effective-role) |
| 400 | ID oggetto di apprendimento non valido | [Formato ID oggetto di apprendimento non valido](#invalid-learning-object-id-format) |
| 400 | Tipo non supportato, inclusa risorsa formativa | [Tipo di oggetto di apprendimento non supportato](#unsupported-learning-object-type) |
| 400 | L’esperienza consigliata non è disponibile | [Funzionalità consiglio non attiva](#recommendation-feature-not-live) |

## Risoluzione degli errori

Utilizzare prima lo stato HTTP, quindi leggere `title` e `source.info` restituiti se presenti. Il modello di errore generico nel riferimento API mostra `meta.error` e `meta.detail`. Le risposte di convalida per queste operazioni utilizzano campi come `status`, `title` e `source`. Per leggere la diagnostica non è necessaria una risorsa `data` o un wrapper universale.

Quello che segue è un **frammento di risposta**, non una busta di errore completa:

```json
{
  "title": "Bad request. Check url, params and headers",
  "source": {
    "info": "User different from requested user Id"
  }
}
```

Applicare i passaggi ordinati per la condizione corrispondente. Correggere i problemi relativi al formato della richiesta nell&#39;applicazione. Utilizza interfaccia utente Amministratore, Autore o Amministratore di integrazione verifica solo le impostazioni di proprietà di tale ruolo. L’Autore non può ignorare le autorizzazioni per i token, l’accesso di sola lettura o un tipo di identificatore non supportato.

I messaggi con `[...]` indicano un elenco di valori variabile nella diagnostica. Mantiene il testo restituito effettivo durante la risoluzione dei problemi; l&#39;ortografia insolita in un messaggio tra virgolette non è un nome di campo payload.

### Credenziali e ruolo effettivo

**HTTP:** 401. **Titolo errore:** `Unauthorized Access` per una mancata corrispondenza del ruolo.

**Applicabile a:** tutte e otto le operazioni.

1. Sviluppatore: verifica che l’autorizzazione contenga un token di accesso valido per gli allievi e che la richiesta utilizzi l’host regionale assegnato all’account.
2. Amministratore dell’integrazione: in Applicazioni, controlla le autorizzazioni di lettura o scrittura dell’Allievo dell’applicazione per questa operazione. Una concessione di amministratore non sostituisce l’accesso degli Allievi.
3. Amministratore dello sviluppatore e dell’integrazione: autorizza l’Allievo con le autorizzazioni necessarie. Quando si seleziona l’Allievo nel riferimento API, viene modificata la vista della documentazione, non il token.

**Proprietario dell&#39;interfaccia utente e verifica:** Amministratore dell&#39;integrazione > Applicazioni possiede le autorizzazioni dell&#39;applicazione. Le impostazioni dell’account dell’Amministratore o dell’Autore non ripristinano un token non valido o non sostituiscono le regole per la sola autenticazione.

### ID utente e preferenza autonomi

**HTTP:** 400. **Titolo errore:** `Bad request. Check url, params and headers`.

**Testo o valore di diagnostica:**

- `User different from requested user Id`

**Si applica a:** tutte e quattro le operazioni relative alle preferenze; anche POST/PATCH controlla l&#39;ID delle preferenze del corpo.

1. Sviluppatore: chiama GET /user con lo stesso token Allievo e utilizza data.id corrispondente come userId nel percorso.
2. Sviluppatore: chiama GET self preferences e copia il suo data.id in un POST/PATCH body. Non utilizzare l&#39;ID di un altro utente o l&#39;ID utente normale come ID risorsa preferenza.
3. Amministratore dell’integrazione: conferma l’Allievo che ha autorizzato l’applicazione. Correggi il contesto del chiamante invece di inoltrare una destinazione arbitraria con un token di amministrazione.

**Proprietario dell&#39;interfaccia utente e verifica:** Amministratore dell&#39;integrazione > Applicazioni è la verifica dell&#39;autorizzazione applicabile. L’Amministratore/Autore non può autorizzare la modifica di un altro Allievo tramite questi endpoint.

### Funzione consiglio non attiva

**HTTP:** 400. **Titolo errore:** `Bad request. Check url, params and headers`.

**Testo o valore di diagnostica:**

- `Recommendation Criteria not enabled for the account`
- `Recommendation Criteria not enabled for the account!`

**Si applica a:** le preferenze GET/DELETE utilizzano il primo messaggio; le preferenze POST/PATCH e le operazioni Ignora utilizzano il secondo.

1. Amministratore: in Recommendations, distingue la configurazione completata da Vai in diretta. Verifica la configurazione dell’account e i dati prima di prendere una decisione di attivazione permanente.
2. Successo di amministratore e cliente: completa il flusso di lavoro documentato di preparazione dei dati dei consigli e configurazione dell’account, se necessario. Non chiedere a un Autore di modificare lo stato di attivazione dell’account.
3. Sviluppatore: ripeti l’istruzione appropriata dopo che l’account è pronto, quindi prepara la scrittura utilizzando gli ID correnti e le GET configurate.

**Proprietario dell&#39;interfaccia utente e verifica:** Amministratore > Proprietà di Recommendations Go Live. L’opzione Vai in diretta è permanente; non è previsto alcun rollback dell’API tramite DELETE delle preferenze.

### Famiglia di criteri di ricerca disabilitata

**HTTP:** 400. **Titolo errore:** `Bad request. Check url, params and headers`.

**Testo o valore di diagnostica:**

- `Product criteria is not enabled for account!`
- `Role criteria is not enabled for account!`

**Applicabile a:** Ricerca di prodotto o ruolo senza ID espliciti.

1. Amministratore: controlla in Recommendations se la funzione è attiva e il prodotto o la famiglia di ruoli attivati corrispondenti all’endpoint che genera l’errore.
2. Sviluppatore: utilizza la ricerca di una famiglia abilitata. Non aggiungere ID o un filtro non documentato solo per completare correttamente la verifica della configurazione.
3. Amministratore: se la famiglia è destinata all’esperienza dell’Allievo, verifica i valori attivi e la configurazione prima di ripetere la chiamata pulita.

**Proprietario interfaccia utente e verifica:** Amministratore > Recommendations controlla le famiglie abilitate e i criteri attivi. Le mappature dei corsi di formazione per autori non abilitano una famiglia di account disabilitata.

### ID dei criteri di ricerca non validi

**HTTP:** 400. **Titolo errore:** `Incorrect field value`.

**Testo o valore di diagnostica:**

- `Invalid product ids: [...]`
- `Invalid role ids: [...]`

**Applicabile a:** GET /recommendationProducts e GET /recommendationRoles con ID.

1. Sviluppatore: lettura degli ID dai dati [].id dell&#39;endpoint di ricerca corrispondente. Conservare ogni identificatore di recommendationProduct o recommendationRole completo come stringa.
2. Sviluppatore: non combinare gli ID ruolo in una ricerca di prodotto o gli ID prodotto in una ricerca di ruolo. Rimuovere nomi, suffissi numerici e valori in formato non valido.
3. Amministratore: se un valore previsto non può essere individuato nuovamente, controlla il suo stato attivo in Recommendations. Questa operazione è diversa dalla correzione del formato ID.

**Proprietario dell&#39;interfaccia utente e verifica:** Lo sviluppatore ha corretto gli input non validi. Amministratore > Recommendations rileva solo se il criterio desiderato è attivo; nessuna impostazione dell’interfaccia utente modifica il formato di identificatore accettato.

### Limite ID query

**HTTP:** 400. **Titolo errore:** `Bad request. Check url, params and headers`.

**Testo o valore di diagnostica:**

- `Max number of ids that can be passed at a time is 10`

**Applicabile a:** query di ricerca prodotto, ricerca ruolo e ID DELETE delle preferenze.

1. Sviluppatore: dividi gli ID in batch contenenti al massimo dieci valori separati da virgole.
2. Sviluppatore: rimuovi i valori vuoti o duplicati prima dell’invio; i valori ripetuti vengono comunque conteggiati ai fini del limite di query inviate.
3. Sviluppatore: elabora il batch successivo come richiesta separata e rispetta la tariffa delle richieste pubblicate. Non aggiungere un parametro di pagina per aumentare il limite degli ID.

**Proprietario dell&#39;interfaccia utente e verifica:** Nessuna impostazione dell&#39;interfaccia utente amministratore/autore aumenta questo limite di query. Correzione richiesta di proprietà dello sviluppatore.

### Selezioni POST obbligatorie

**HTTP:** 400. **Titolo errore:** `Bad request. Check url, params and headers`.

**Testo o valore di diagnostica:**

- `Product criterias missing in payload, but is enabled in account!`
- `Role criterias missing in payload, but is enabled in account!`

**Applicabile solo a:** POST preferenze. Il testo sopra riportato è il testo diagnostico.

1. Amministratore: verifica quali famiglie di criteri sono abilitate in Recommendations.
2. Sviluppatore e Allievo: includi almeno una scelta attiva prevista per ogni famiglia abilitata nel POST sostitutivo. Ottieni ID prodotto da GET /recommendationProducts e ID ruolo da GET /recommendationRoles.
3. Sviluppatore: utilizza PATCH quando l’azione prevista è quella di aggiornare le scelte selezionate senza sostituire il set completo. Non considerare facoltativo un array della famiglia abilitata vuoto in POST.

**Proprietario dell&#39;interfaccia utente e verifica:** Amministratore > Recommendations stabilisce le famiglie abilitate. Lo sviluppatore corregge il corpo della sostituzione; il minimo di configurazione del prodotto globale dell’account non è un requisito indispensabile per due scelte di Allievi.

### Famiglia di criteri di payload disabilitata

**HTTP:** 400. **Titolo errore:** `Bad request. Check url, params and headers`.

**Testo o valore di diagnostica:**

- `Product criteria not enabled for account`
- `Role criteria not enabled for account`

**Si applica a:** POST delle preferenze o PATCH quando viene fornita la famiglia disabilitata.

1. Amministratore: identifica la configurazione di prodotto/ruolo abilitata in Recommendations.
2. Sviluppatore: rimuovi la famiglia disabilitata dal corpo e utilizza l&#39;esempio specifico della configurazione corrispondente. Mantieni le selezioni richieste di POST per le famiglie abilitate.
3. Amministratore: se è prevista una configurazione diversa, verifica prima la configurazione dell&#39;account supportata. Non chiedere all’Autore di abilitare una famiglia tramite una mappatura della formazione.

**Proprietario dell&#39;interfaccia utente e verifica:** L&#39;amministratore > Recommendations possiede la configurazione familiare. Lo sviluppatore non deve inviare una famiglia disabilitata solo perché appare in un esempio per un&#39;altra configurazione.

### Livelli nella famiglia sbagliata

**HTTP:** 400. **Titolo errore:** `Bad request. Check url, params and headers`.

**Testo o valore di diagnostica:**

- `Levels must not be mapped to products!`
- `Levels must not be mapped to roles!`

**Si applica a:** POST delle preferenze/PATCH quando i livelli vengono forniti in una famiglia che non dispone di un&#39;associazione di livelli.

1. Amministratore: verifica se i livelli sono associati a prodotti, ruoli o nessuno dei due in Recommendations.
2. Sviluppatore: rimuovi i livelli dalla famiglia non associata. Se i livelli sono abilitati, inviare al massimo uno dei comandi BEGINNER, INTERMEDIATE o ADVANCED per ogni scelta fornita.
3. Autore: esamina i mapping dei suggerimenti del corso di formazione per la configurazione desiderata dopo che l’Amministratore ha confermato l’associazione. Questa operazione non autorizza un&#39;associazione payload diversa.

**Proprietario dell&#39;interfaccia utente e verifica:** L&#39;amministratore > Recommendations possiede l&#39;associazione di livello; le impostazioni di formazione dell&#39;autore possiedono i mapping di formazione. Non inviare livelli su entrambe le famiglie.

### ID di prodotto o ruolo selezionati non validi

**HTTP:** 400. **Titolo errore:** `Bad request. Check url, params and headers`.

**Testo o valore di diagnostica:**

- `Invalid product id(s) supplied : [...]`
- `Invalid role id(s) supplied : [...]`

**Si applica a:** Preferenze POST/PATCH quando le selezioni fornite non rientrano tra i criteri attivi dell&#39;account.

1. Sviluppatore: riscopri gli ID tramite il prodotto o il ruolo corrispondente al contesto dell’account dell’Allievo. Quando si utilizza l&#39;opzione all-active, omettere id e utilizzare filter.showAllRecommendationCriteria=true.
2. Amministratore: in Recommendations, verifica che ogni criterio previsto sia attivo, non presente semplicemente come valore inattivo o ritirato. I nuovi valori aggiunti dopo l’avvio dal vivo diventano inattivi.
3. Sviluppatore: sostituisci ID account obsoleti o errati, evita che l’ID delle preferenze personali venga modificato dal suo GET e invia solo le selezioni attive previste. Non creare un ID da un nome di criterio.

**Proprietario dell&#39;interfaccia utente e verifica:** L&#39;amministratore > Recommendations possiede valori globali attivi. Le mappature di formazione per autori non rendono selezionabile da questa scrittura un criterio globale inattivo.

### Livelli multipli per una scelta

**HTTP:** 400. **Titolo errore:** `Bad request. Check url, params and headers`.

**Testo o valore di diagnostica:**

- `More than one levels supplied : [...]`

**Si applica a:** POST/PATCH delle preferenze quando una scelta fornita ha più di un livello.

1. Sviluppatore e Allievo: scegli un livello previsto per il criterio e invia una matrice di livelli a un elemento.
2. Amministratore: verifica che i livelli siano associati alla famiglia in fase di modifica. Questa impostazione non aumenta il numero di livelli per scelta.
3. Sviluppatore: rileggi la preferenza dopo la scrittura corretta per controllare l&#39;ID e il livello del criterio selezionato.

**Proprietario dell&#39;interfaccia utente e verifica:** Amministratore > Recommendations è la verifica dell&#39;associazione dei livelli. Nessuna impostazione dell’interfaccia utente Amministratore/Autore rende valida una matrice di preferenze a più livelli qui.

### Valore di livello non valido

**HTTP:** 400. **Titolo errore:** `Bad request. Check url, params and headers`.

**Testo o valore di diagnostica:**

- `Invalid level supplied : [...]`

**Si applica a:** POST/PATCH delle preferenze quando un valore di livello fornito non è valido.

1. Sviluppatore: utilizza esattamente il valore con distinzione tra maiuscole e minuscole BEGINNER, INTERMEDIATE o ADVANCED in una matrice dei livelli, non un&#39;etichetta di visualizzazione tradotta o un&#39;etichetta personalizzata.
2. Amministratore: verifica che la famiglia disponga di un’associazione di livelli; rimuovi i livelli se non sono configurati per quella famiglia.
3. Sviluppatore: Invia il corpo corretto e conferma il livello effettivo tramite le preferenze di GET.

**Proprietario interfaccia utente e verifica:** L&#39;amministratore > Recommendations possiede l&#39;associazione. Né l’Amministratore né l’Autore possono aggiungere un nuovo valore letterale arbitrario a livello di API tramite un’etichetta dell’interfaccia utente rinominata.

### Scelte duplicate in conflitto

**HTTP:** 400. **Titolo errore:** `Bad request. Check url, params and headers`.

**Testo o valore di diagnostica:**

- `Conflicting product preferences supplied [...]`
- `Conflicting role preferences supplied [...]`

**Applicabile a:** POST/PATCH delle preferenze con voci in conflitto per lo stesso criterio.

1. Sviluppatore: confronta ogni ID criterio fornito e mantieni un oggetto di scelta per ID.
2. Sviluppatore e Allievo: risolvi livelli diversi per lo stesso ID prima di inviare. Rimuovi i metadati descrittivi dalla scrittura; invia solo l’ID di selezione e il livello applicabile.
3. Sviluppatore: ricostruire il corpo della sostituzione o dell&#39;aggiornamento desiderato, quindi utilizzare un GET di preferenze per confermare il risultato.

**Proprietario dell&#39;interfaccia utente e verifica:** Non è necessaria alcuna modifica dell&#39;interfaccia utente amministratore/autore per le voci di richiesta duplicate. Lo sviluppatore e l’Allievo risolvono la selezione desiderata.

### Oggetto dati mancante

**HTTP:** 400. **Titolo errore:** `Data object missing`.

**Si applica a:** POST/PATCH delle preferenze quando manca il wrapper dei dati richiesto.

1. Sviluppatore: utilizza l’esempio completo di JSON autonomo con un oggetto dati di primo livello, non solo prodotti/ruoli o solo attributi.
2. Sviluppatore: inserisci id, tipo e attributi nei dati. Ottieni l’ID delle preferenze da Preferenze GET e utilizza type=userRecommendationsPreferences.
3. Sviluppatore: conferma che la richiesta sia inviata come JSON con il Content-Type documentato, quindi riprova il corpo corretto.

**Proprietario dell&#39;interfaccia utente e verifica:** Nessuna impostazione dell&#39;interfaccia utente amministratore/autore corregge un wrapper JSON mancante. Correzione del payload di proprietà dello sviluppatore.

### Tipo di attributo non corretto

**HTTP:** 400. **Titolo errore:** `Field Type incorrect`.

**Si applica a:** POST delle preferenze/PATCH quando un attributo analizzato ha un tipo non corretto.

1. Sviluppatore: mantieni gli ID utente e criterio come stringhe. Invia prodotti/ruoli come matrici di oggetti e livelli di scelta come una matrice di stringhe, non come una stringa di livello scalare.
2. Sviluppatore: confronta il corpo con la sezione [Campi di richiesta delle preferenze](#preference-request-fields) e rimuovi i metadati di sola risposta. Altre forme del corpo non corrette possono generare un errore di input generico, pertanto non eseguire la diagnosi solo in base a un nome di campo.
3. Sviluppatore: riprova il corpo JSON corretto e analizza lo stato HTTP restituito e le informazioni di diagnostica.

**Proprietario interfaccia utente e verifica:** Nessuna impostazione dell&#39;interfaccia utente amministratore/autore modifica i tipi di campo JSON. Lo sviluppatore corregge il formato della richiesta.

### Corpo JSON non valido

**HTTP:** 400. **Titolo errore:** `Invalid format supplied for attributes/body, please check your input payload`.

**Si applica a:** file JSON illeggibile o in formato non valido per la preferenza POST/PATCH.

1. Sviluppatore: utilizzare un corpo completo pronto per la pasta. Controllare i nomi e le stringhe delle proprietà racchiusi tra virgolette doppie, le parentesi graffe/quadre e l&#39;assenza di virgole finali.
2. Sviluppatore: controlla il tipo di contenuto e che il corpo sia JSON, non un documento JSON tra virgolette o un campo modulo.
3. Sviluppatore: sostituisci gli ID di esempio con gli ID di stringa restituiti dall’account e invia la richiesta corretta.

**Proprietario dell&#39;interfaccia utente e verifica:** Nessuna modifica dell&#39;interfaccia utente amministratore/autore corregge la sintassi JSON. Il coinvolgimento dell’Amministratore dell’integrazione è necessario solo per un problema separato di credenziali o autorizzazioni.

### ID DELETE mancanti

**HTTP:** 400. **Titolo errore:** `Missing Parameter`.

**Testo o valore di diagnostica:**

- `ids`

**Si applica a:** DELETE preferenze quando la query id richiesta è assente.

1. Sviluppatore: leggi le preferenze correnti e identifica gli ID prodotto/ruolo selezionati da rimuovere.
2. Sviluppatore: aggiungi una query di ID non vuoti con un massimo di dieci ID di criterio completi separati da virgole.
3. Sviluppatore: non inviare alcun corpo JSON e conferma le scelte rimanenti con le preferenze di GET.

**Proprietario dell&#39;interfaccia utente e verifica:** Nessuna impostazione dell&#39;interfaccia utente amministratore/autore sostituisce un parametro di richiesta mancante. La query viene fornita dallo sviluppatore.

### ID DELETE vuoti

**HTTP:** 400. **Titolo errore:** `Bad request. Check url, params and headers`.

**Testo o valore di diagnostica:**

- `No valid criteria Ids supplied!`

**Si applica a:** DELETE delle preferenze quando la query non contiene ID di criteri non vuoti.

1. Sviluppatore: non inviare un valore di ID vuoto come scelta rapida da tastiera per cancellare le preferenze.
2. Sviluppatore e Allievo: seleziona le scelte esistenti previste dalle preferenze di GET; se non ci sono scelte da rimuovere, non è necessaria alcuna richiesta di rimozione.
3. Sviluppatore: invia ID espliciti non vuoti in batch di massimo dieci e rileggi le preferenze.

**Proprietario dell&#39;interfaccia utente e verifica:** Non è necessaria alcuna modifica dell&#39;interfaccia utente amministratore/autore per i valori di query vuoti. Lo sviluppatore prepara una richiesta di rimozione selezionata effettiva.

### ID criteri DELETE non validi

**HTTP:** 400. **Titolo errore:** `Bad request. Check url, params and headers`.

**Testo o valore di diagnostica:**

- `Invalid criteria Ids supplied : [...]`

**Si applica a:** DELETE delle preferenze quando un ID non è un identificatore di criterio di prodotto o ruolo.

1. Sviluppatore: copia i valori completi di recommendationProduct o recommendationRole IDs dalle preferenze dell’utente o dalla ricerca corrispondente.
2. Sviluppatore: non inserire nella query un ID utente, un ID risorsa preferenza, un ID oggetto di apprendimento o un nome criterio.
3. Sviluppatore: invia gli ID separati da virgole corretti senza un corpo della richiesta e analizza le scelte rimanenti in seguito.

**Proprietario dell&#39;interfaccia utente e verifica:** Nessuna impostazione dell&#39;interfaccia utente amministratore/autore modifica la grammatica dell&#39;ID criterio. Usate Admin > Recommendations solo se non è possibile riscoprire un valore globale previsto.

### Formato ID oggetto di apprendimento non valido

**HTTP:** 400. **Titolo errore:** `Bad request. Check url, params and headers`.

**Testo o valore di diagnostica:**

- `Either LO id is blank or not as per public api specification`

**Applicabile a:** entrambe ignorano le operazioni.

1. Sviluppatore: ottieni l’ID completo dell’oggetto di apprendimento da GET /learningObjects utilizzando il filtro dei tipi appropriato, quindi ispezionalo con GET /learningObjects/{id}.
2. Sviluppatore: utilizza l’ID del corso, del programma di apprendimento o della certificazione restituito in loId. Non utilizzate un titolo, un numero nudo o un prefisso modificato.
3. Amministratore e autore: se durante l’individuazione non è possibile trovare il corso di formazione desiderato, esaminane la pubblicazione relativa all’accesso al catalogo e alla formazione. Questi controlli non risolvono una stringa non valida; lo sviluppatore fornisce ancora l’ID restituito corretto.

**Proprietario interfaccia utente e verifica:** Lo sviluppatore corregge la formattazione degli ID. L’Amministratore possiede l’accesso al catalogo; l’Autore possiede i corsi di formazione e la pubblicazione previsti, senza modifiche alle autorizzazioni.

### Tipo di oggetto di apprendimento non supportato

**HTTP:** 400. **Titolo errore:** `Bad request. Check url, params and headers`.

**Testo o valore di diagnostica:**

- `Lo type supplied is not valid`

**Applicabile a:** entrambe ignorano le operazioni, incluse le richieste che utilizzano JobAid.

1. Sviluppatore: scegli un corso, un percorso di apprendimento o una certificazione per il flusso di lavoro supportato e ignora.
2. Sviluppatore: scopri l’ID appropriato tramite GET /learningObjects con il suo valore esplicito filter.loTypes e conserva il prefisso restituito.
3. Amministratore e autore: escludi le risorse formative da questo flusso di lavoro per ignorarle. Non rinominare i relativi ID o modificare le autorizzazioni dell’account per tentare di fare in modo che questo endpoint li accetti.

**Proprietario dell&#39;interfaccia utente e verifica:** Nessuna impostazione dell&#39;interfaccia utente di amministrazione/autore che abilita JobAid per queste due operazioni.

### Tasto del selettore di campo errato

**HTTP:** 400. **Titolo errore:** `Incorrect field key`.

**Applicabile a:** Le tre operazioni di GET quando un selettore di campi utilizza una chiave di risorsa non valida.

1. Sviluppatore: utilizza fields[recommendationProduct], fields[recommendationRole] o fields[userRecommendationPreferences] per la lettura appropriata.
2. Sviluppatore: mantieni l&#39;ortografia esatta del tipo di risorsa anziché una categoria dell&#39;interfaccia utente rinominata o un nome di endpoint pluralizzato.
3. Sviluppatore: rimuovi il selettore e crea un GET pulito se la selezione del campo non è necessaria.

**Proprietario dell&#39;interfaccia utente e verifica:** Nessuna modifica dell&#39;interfaccia utente amministratore/autore corregge una chiave di risorsa API. Correzione query di proprietà dello sviluppatore.

### Valore del selettore di campo errato

**HTTP:** 400. **Titolo errore:** `Incorrect field value`.

**Si applica a:** le tre operazioni di GET quando un nome di campo richiesto non è valido.

1. Sviluppatore: utilizzare i nomi dei campi elencati per il modello nella tabella dei parametri dell&#39;endpoint. Non utilizzare un percorso data.attributes completo come nome di campo.
2. Sviluppatore: mantenere l’ID del criterio incorporato quando si esegue la successiva corrispondenza tipo-ID.
3. Sviluppatore: ometti la selezione del campo per una risposta pulita durante la diagnosi dei valori assenti.

**Il proprietario dell&#39;interfaccia utente e il controllo:** La ridenominazione dei criteri dell&#39;interfaccia utente non comporta l&#39;aggiunta di un nuovo campo API. Nessuna impostazione Amministratore/Autore corregge un nome di campo non valido.

### Tipi di supporti non supportati

**HTTP:** 400. **Titolo errore:** `Unsupported Media Types`.

**Si applica a:** richieste le cui intestazioni multimediali non sono accettate per l&#39;operazione.

1. Sviluppatore: utilizzare Accept: application/vnd.api+json;charset=UTF-8 per la risposta.
2. Sviluppatore: per le preferenze POST/PATCH, invia il corpo JSON con Content-Type: application/vnd.api+json;charset=UTF-8. Non aggiungere un corpo JSON al DELETE delle preferenze o delle chiamate di ignoramento solo del percorso.
3. Sviluppatore: URL della richiesta Inspect, metodo, intestazioni e il corpo effettivo nel riferimento API, con i segreti rimossi.

**Proprietario dell&#39;interfaccia utente e verifica:** Nessuna impostazione dell&#39;interfaccia utente amministratore/autore corregge le intestazioni dei file multimediali. Lo sviluppatore corregge la richiesta HTTP; l’Amministratore dell’integrazione controlla le autorizzazioni solo per un errore di autorizzazione separato.

### Convalida della pagina su paginazione non supportata

**HTTP:** 400. **Titoli errore:** `Page limit exceeded` per un limite fornito eccessivo; `Bad request. Check url, params and headers` per valori pagina negativi.

**Testo o valore di diagnostica:**

- `10` per un limite di pagine fornito eccessivo.

**Si applica a:** Un parametro di pagina non supportato può ancora non essere convalidato. Queste operazioni non implementano la paginazione.

1. Sviluppatore: rimuovi pagina[limite], pagina[scostamento], pagina[cursore] e ordina queste otto operazioni, anziché ridurre le dimensioni della pagina e presupponendo che la risposta sia di paging.
2. Sviluppatore: utilizza al massimo dieci ID per ricerche di criteri mirate o rimozioni di preferenze. Per un elenco di individuazione di API diverso, seguire le proprie regole di paginazione.
3. Sviluppatore: fai una richiesta pulita e analizza il risultato utilizzando l&#39;elenco corretto o una singola busta di risorse.

**Proprietario dell&#39;interfaccia utente e verifica:** Nessuna impostazione dell&#39;interfaccia utente amministratore/autore consente la paginazione in questa famiglia o rende validi i valori di pagina negativi.

### Tipo di risorsa preferenza non riconosciuto

**HTTP:** 400. **Titolo errore:** `Model path doesn't exist`.

**Si applica a:** un dato.type non riconosciuto in un corpo della preferenza. Un tipo di risorsa registrato diverso può invece generare un errore di input generico.

1. Sviluppatore: utilizza data.type=userRecommendationsPreferences esattamente con l’ortografia.
2. Sviluppatore: copia l’ID preferenza dello stesso Allievo dalle preferenze di GET e conserva i prodotti/ruoli all’interno di data.attributes.
3. Sviluppatore: sostituisci un organismo preparato per un’altra famiglia API con l’esempio di preferenza autonoma, quindi riprova con l’autorizzazione corretta dell’Allievo.

**Proprietario dell&#39;interfaccia utente e verifica:** Nessuna impostazione dell&#39;interfaccia utente amministratore/autore aggiunge un nuovo tipo di risorsa preferenza. Lo sviluppatore corregge il corpo.

### Errore di input generico

**HTTP:** 400. **Titolo errore:** `Generic Error. Check your input.`.

**Si applica a:** altre forme di input o conversioni non valide che non forniscono una diagnostica più specifica.

1. Sviluppatore: per verificare l’esempio di questa operazione, controlla il metodo, l’host regionale, gli ID percorso, i nomi delle query e la struttura dati/ID/tipo JSON richiesta.
2. Sviluppatore: rimuovi i parametri non supportati e i campi del corpo di sola risposta. Ricostruisci il corpo con gli ID stringa e gli array documentati.
3. Sviluppatore: crea il GET appropriato e pulito per controllare il chiamante e i criteri. Se è necessaria assistenza, condividere il metodo/percorso, lo stato e la diagnostica redatta, anziché le credenziali o una risposta utente completa.

**Proprietario dell&#39;interfaccia utente e verifica:** Lo sviluppatore corregge la forma della richiesta. Amministratore > Recommendations è rilevante per la configurazione dell’account; Amministratore dell’integrazione > Applicazioni è rilevante per un problema di autorizzazione separato. Né è un sostituto dell&#39;input valido.

### Ricerca criterio vuota

**HTTP:** 200. **Risultato:** Raccolta completata vuota. Non è previsto alcun titolo di errore.

**La forma risposta:** `data` è una matrice vuota.

**Si applica a:** Ricerca di prodotto o ruolo senza criteri restituiti.

1. Sviluppatore: rimuovi gli ID e la selezione dei campi per provare un elenco pulito. Conferma lo stesso contesto di Allievo/account anziché interpretare una ricerca di ID vuota come inventario globale.
2. Amministratore: esamina la funzionalità live, la famiglia abilitata e i valori attivi in Recommendations. Per applicare i filtri predefiniti agli Allievi, controlla anche l’accesso al catalogo dell’Allievo.
3. Autore: controlla le mappature di prodotto o ruolo del corso di formazione previsto in cui sono previsti i criteri collegati al catalogo.
4. Sviluppatore: utilizza filter.showAllRecommendationCriteria=true senza ID quando il flusso di lavoro richiede criteri di account attivi anziché il set filtrato dall’Allievo predefinito. Mantieni una corrispondenza mancante non risolta invece di inventare i metadati.

**Proprietario dell&#39;interfaccia utente e verifica:** l&#39;amministratore è proprietario della configurazione dei suggerimenti, dei valori attivi e dei cataloghi; l&#39;autore è proprietario dei mapping di formazione. Una matrice vuota di 200 caratteri non è un problema di formato token e non dimostra l&#39;assenza di criteri globali.

## Note importanti sull’utilizzo

| Argomento | Cosa ricordare |
| --- | --- |
| Dati personali e dati globali | Le scritture delle preferenze modificano le selezioni dell’Allievo. L’amministratore gestisce i valori globali di prodotto/ruolo e la configurazione dell’account |
| Ruoli e concessioni OAuth | Un ruolo consiglio è una categoria di interesse, non un ruolo account o un’autorizzazione OAuth. |
| Sicurezza POST | POST sostituisce il prodotto e il set di ruoli; include tutte le scelte che devono rimanere |
| Sicurezza PATCH | Le matrici familiari vuote o omesse non rimuovono le scelte. Un livello omesso nella scelta fornita non cancella il livello memorizzato |
| Livelli effettivi | La preferenza letta utilizza ADVANCED per una selezione senza un livello memorizzato quando per tale famiglia sono attivati i livelli |
| Eliminazione | Per il DELETE delle preferenze sono necessari ID di criterio espliciti. Per Ignorare DELETE è necessario un ID oggetto di apprendimento. Né elimina i corsi di formazione globali né i criteri dell’account |
| Valori attivi | Nuovi criteri aggiunti dopo l’avvio dal vivo inattivi; l’esistenza nella sola interfaccia utente amministratore non è sufficiente |
| Letture vuote | Gli ID di ricerca mancanti, inattivi o esterni all’ambito possono essere omessi. Non utilizzare un risultato vuoto come prova dell&#39;eliminazione globale |
| Informazioni correlate | Prodotti/ruoli sono attributi di preferenza incorporati. Leggi descrizioni e immagini tramite ricerche separate, non includere |
| Continuazione | Queste otto operazioni non hanno alcuna interfaccia di paginazione o cursore. I cursori utilizzati da un’altra API non sono checkpoint di sincronizzazione durevoli |
| Corpi di successo | Preferenze POST/PATCH ed entrambe le azioni Ignora restituiscono un valore vuoto pari a 202; preferenza DELETE restituisce un valore vuoto pari a 204 |

Prima di ripetere una modifica dopo un risultato di rete incerto, controlla lo stato pertinente e l’Allievo previsto. Mantenere una chiara distinzione tra la sostituzione delle scelte, la rimozione delle scelte e la rimozione di un&#39;esclusione dalla formazione.

## Creare flussi di lavoro comuni

### Impostare una schermata delle preferenze Allievo

1. **Amministratore e autore:** completare l&#39;impostazione del consiglio dal vivo, i valori dei criteri attivi e i mapping dei corsi di formazione previsti.
2. **Amministratore dell’integrazione:** Registra un’applicazione con le autorizzazioni di lettura e scrittura dell’Allievo necessarie per questo flusso di lavoro.
3. **Sviluppatore:** Chiama GET /user e conserva i dati.id dell’Allievo che ha effettuato l’accesso per userId.
4. **Sviluppatore:** Chiama le preferenze di GET e conserva il data.id per il corpo del POST, anche se gli attributi correnti sono vuoti.
5. **Sviluppatore:** Carica gli elenchi di prodotti e ruoli per le famiglie abilitate. Utilizza gli elenchi predefiniti visibili agli Allievi o l’opzione documentata &quot;tutto attivo&quot; appropriata alla schermata delle preferenze.
6. **Allievo:** scegli prodotti, ruoli e un livello consentito per la famiglia associata.
7. **Sviluppatore:** Invia il corpo di sostituzione applicabile dall&#39;endpoint 4 e confronta le scelte restituite tramite le preferenze di GET Self.

Le chiavi API e i tipi di risorse non vengono modificati se l&#39;interfaccia utente utilizza etichette quali Argomenti o Aree geografiche. Consente di ottenere gli ID dei criteri dalle risposte dell&#39;elenco, senza derivarli dai nomi visualizzati.

### Modificare una preferenza senza perdere altre scelte

1. Leggere la risorsa preferenza autonoma corrente e identificare la scelta da modificare in base all&#39;ID completo.
2. Ottenere l&#39;ID del criterio dall&#39;elenco di ruoli o prodotti corrispondente se è necessario individuarlo nuovamente.
3. Utilizzare l&#39;esempio di PATCH pertinente. Ometti scelte non correlate invece di inviare un POST sostitutivo.
4. Includere esplicitamente il livello effettivo previsto in una scelta abilitata per i livelli fornita.
5. Rileggere la risorsa preferenza e confrontare sia la scelta modificata che le scelte che devono rimanere.

Una matrice family vuota in PATCH non è un comando di rimozione. Utilizza invece il flusso di lavoro di rimozione selezionato.

### Rimuovi scelte selezionate in batch

1. Leggi le preferenze di GET e identifica gli ID prodotto/ruolo che l’Allievo desidera rimuovere.
2. Utilizza il DELETE delle preferenze con un massimo di dieci ID completi separati da virgole, combinando gli ID prodotto e ruolo solo dove previsto.
3. Verificare che la risorsa 204 vuota sia stata completata correttamente e leggere nuovamente la risorsa preferenza.
4. Per ulteriori rimozioni, create il successivo batch esplicito dai rimanenti ID previsti.
5. Interrompi al termine delle rimozioni previste. Non inviare una query ID vuota o implementare un loop di cursore per questa famiglia.

Questo flusso di lavoro rimuove le scelte personali. Le definizioni dei criteri dell&#39;amministratore rimangono separate.

### Ignora un consiglio e rimuovi l’esclusione in un secondo momento

1. Scegli il corso di formazione esistente previsto per il flusso di lavoro dell’Allievo e ottieni il relativo ID dalla chiamata di individuazione dell’oggetto di apprendimento pertinente nella sezione [Trova gli ID necessari](#find-the-ids-you-need).
2. Inspect ha scelto il corso di formazione con GET /learningObjects/{id} e mantiene l’ID restituito esatto e il contesto del tipo.
3. Aggiungi l’esclusione con POST /recommendationPreferences/learningObjects/{loId}/ignore utilizzando il token dell’Allievo e nessun corpo della richiesta.
4. Controlla la risposta 202 vuota. Per confermare l’esclusione, esegui `POST /learningObjects/query` per lo stesso Allievo con `filter.excludeIgnoredRecommendations=true`.
5. Se l’Allievo rimuove l’esclusione, utilizza DELETE sullo stesso percorso e ID completo, sempre senza corpo.

Il record azione dell’applicazione e l’interfaccia utente dell’Allievo sono separati dal GET di preferenze. Tale GET non espone un elenco di addestramento ignorato. La rimozione di un’esclusione non è un comando per pubblicare, iscriversi o forzare il corso di formazione.

### Leggere i metadati delle preferenze più completi

1. Inizia con le preferenze di GET senza selezionare o includere i campi.
2. Leggi gli ID ruolo e prodotto incorporati in data.attributes.
3. Raggruppa gli ID prodotto e gli ID ruolo separatamente in batch di un massimo di dieci.
4. Utilizzare GET /recommendationProducts?ids=... e GET /recommendationRoles?ids=... con gli ID copiati effettivi.
5. Associa ogni scelta in base al tipo di risorsa previsto e al relativo ID completo. Leggere gli attributi dell&#39;oggetto di ricerca corrispondente per la descrizione o l&#39;URL dell&#39;immagine.
6. Mantieni una corrispondenza mancante non risolta e controlla i criteri attivi con l&#39;amministratore anziché allegare i metadati di un&#39;altra risorsa in base alla posizione dell&#39;array.

Consulta [Includere il supporto e le informazioni correlate](#include-support-and-related-information) per la richiesta completa e gli esempi JSON. Si tratta di chiamate di lettura separate, non di espansione include nidificata.

### Mantenere il livello desiderato durante una modifica

1. Leggi la scelta della preferenza corrente e il suo livello effettivo per la famiglia associata dell&#39;account.
2. Conferma il livello previsto dell’Allievo prima di modificare tale scelta.
3. Inviare il livello in modo esplicito con la scelta fornita quando si intende conservare il documento.
4. Utilizza la variante PATCH solo con ID solo quando l’Allievo intende raggiungere il livello predefinito.
5. Ricontrollate la selezione e confrontatene il livello. Non confondere la cancellazione di un livello con l&#39;eliminazione della scelta del criterio.

## Preparazione per l&#39;avvio

- **Amministratore:** Conferma l&#39;esperienza live dei consigli e l&#39;ambiente dell&#39;account supportato. Treat Go live è una decisione definitiva sull&#39;account.
- **Amministratore:** conferma famiglie abilitate, valori attivi e l&#39;associazione a livello di prodotto/ruolo. Verifica i valori inattivi aggiunti di recente prima di esporli nel flusso di selezione degli allievi.
- **Autore:** Controllare i mapping dei corsi di formazione e la pubblicazione previsti; **L&#39;amministratore** controlla l&#39;accesso al catalogo pertinente.
- **Amministratore dell’integrazione:** Controlla le autorizzazioni di lettura e scrittura dell’Allievo e l’autorizzazione per l’Allievo/account previsto.
- **Sviluppatore:** tenere distinti gli ID utente, gli ID preferenze, gli ID prodotto, gli ID ruolo e gli ID degli oggetti di apprendimento. Ottienili dagli endpoint di individuazione elencati nella sezione [Trova gli ID necessari](#find-the-ids-you-need).
- **Sviluppatore:** Rendi intenzionale un POST sostitutivo; utilizza PATCH per le modifiche selezionate e DELETE per le rimozioni selezionate.
- **Sviluppatore:** Mantiene il livello effettivo desiderato in modo esplicito durante l&#39;aggiornamento di una scelta abilitata per i livelli.
- **Sviluppatore:** gestisce le risposte di successo 202 e 204 vuote senza attendersi risorse JSON. Utilizzare la lettura separata delle preferenze, se applicabile.
- **Sviluppatore:** utilizza al massimo dieci ID di query e rientra nella tariffa pubblicata. Non aggiungere impaginazione, ordinamento o parametri non supportati.
- **Sviluppatore:** corrispondenza dei metadati correlati per tipo e ID, non per indice di matrice, nome o suffisso numerico. Gestisci campi opzionali assenti senza creare valori.
- **Amministratore dello sviluppatore e dell&#39;integrazione:** tenere i token e i dati personali fuori dai registri, dall&#39;output del ricciolo condiviso, dalle schermate e dagli esempi di supporto. Utilizzare l&#39;host regionale assegnato dell&#39;account.
- **Allievo e sviluppatore:** prima di utilizzare i dati dell’Allievo, esegui le operazioni di sostituzione, aggiornamento, rimozione e ignoramento previste nei flussi di lavoro con i dati di prova.

## Domande frequenti

**Un token di amministrazione può leggere o modificare le preferenze consigliate di un Allievo?**
N. Tutte e otto le operazioni di questa famiglia sono solo per allievi. Le operazioni di lettura e scrittura delle preferenze sono di sola lettura; le operazioni di ignora utilizzano lo stesso Allievo del token. L’accesso come amministratore ad altre famiglie di API non autorizza queste chiamate.

**Un ruolo consiglio è uguale a un ruolo account ALM?**
N. Un ruolo Consiglio è una categoria di interesse configurata, ad esempio Analista dati. Non assegna le autorizzazioni di Allievo, Amministratore, Autore o Amministratore dell’integrazione e non è una concessione OAuth.

**Dove posso ottenere l&#39;ID preferenza per il primo POST?**
Ottenere l&#39;ID utente del chiamante da GET /user, quindi chiamare GET /users/{userId}/recommendationPreferences. Copiare data.id da tale risposta. La risorsa preferenza può essere restituita anche quando non sono presenti scelte.

**È necessario utilizzare POST o PATCH?**
Usa POST per una sostituzione deliberata e completa delle scelte di prodotto e ruolo. Usa PATCH per aggiungere o aggiornare le scelte fornite, mantenendo le scelte non menzionate. Utilizzare DELETE con ID di criterio per rimuovere le scelte selezionate.

**Perché un array di ruoli o prodotti vuoto non rimuove le scelte in PATCH?**
Una matrice di family table omessa o vuota lascia invariate le selezioni esistenti della famiglia. La rimozione viene eseguita con DELETE delle preferenze e ID dei criteri espliciti. Una famiglia abilitata vuota in POST non supera il controllo di selezione richiesto.

**Perché un livello è stato modificato in AVANZATE?**
Una scelta fornita senza un livello in PATCH cancella il livello memorizzato. Quando per quella famiglia sono abilitati i livelli, la preferenza letta utilizza AVANZATE per una selezione senza un livello memorizzato. Invia il livello desiderato in modo esplicito per mantenerlo.

**Un criterio selezionato può avere più livelli?**
N. È ammesso al massimo un livello per ogni criterio fornito. I valori consentiti sono BEGINNER, INTERMEDIATE e ADVANCED, con le maiuscole e le minuscole indicate di seguito.

**I prodotti e i ruoli possono avere entrambi livelli nello stesso payload?**
N. L’account associa i livelli a prodotti o ruoli. Invia i livelli solo per la famiglia associata; utilizza la configurazione dell&#39;amministratore per scegliere la variante del corpo corretta.

**Perché manca un criterio in una ricerca?**
L’elenco restituito dipende dai valori attivi e, per l’individuazione predefinita, dai filtri degli allievi e dal contesto del catalogo. Una ricerca di ID focalizzata omette gli ID mancanti, inattivi o tra account. L’Amministratore controlla Recommendations e i valori attivi; l’Autore controlla le mappature dei corsi di formazione pertinenti.

**Perché una ricerca ID esplicita differisce da un elenco non crittografato?**
Gli ID espliciti selezionano direttamente i criteri dell&#39;account attivo richiesti anziché utilizzare l&#39;individuazione dell&#39;ID visibile predefinita. Il parametro show-all viene ignorato con gli ID. Utilizza un elenco pulito per verificare la famiglia abilitata e i risultati predefiniti visibili agli allievi.

**Un Allievo può selezionare criteri non compresi nell’elenco filtrato predefinito?**
Le scritture delle preferenze utilizzano criteri attivi per l&#39;account. L’opzione mostra tutto documentata senza ID può recuperare i criteri dell’account attivo anziché il set filtrato dal catalogo predefinito. La selezione di un criterio non consente l’accesso a tutti i corsi di formazione correlati.

**Nell&#39;interfaccia utente dell&#39;amministratore esiste un valore. Perché non è disponibile per la selezione?**
Verifica il suo stato attivo, non solo la sua esistenza. Nuovi valori dei criteri aggiunti dopo l&#39;avvio inattivo. L&#39;amministratore gestisce la disponibilità di tali dati; un POST delle preferenze non crea né attiva valori globali.

**Perché l&#39;inclusione non è supportata quando il modello mostra le relazioni?**
Include è una capacità endpoint, non una conseguenza automatica di un modello con relazioni. Nessuna di queste otto operazioni si espande includendo i percorsi. I prodotti e i ruoli sono attributi incorporati nelle preferenze; le pagine facoltative sono collegate nelle risposte di ricerca. Utilizzare letture di criteri separate per metadati aggiuntivi.

**È possibile impaginare un elenco di prodotti o ruoli?**
In queste operazioni non è supportato alcun parametro di paginazione o ordinamento. Il limite di dieci ID si applica ai batch di query attivati e non a una pagina della raccolta non filtrata. Non importare il comportamento della pagina da un’altra famiglia API.

**Le preferenze di GET mostrano i risultati dei corsi di formazione o dei suggerimenti ignorati?**
N. Restituisce le selezioni di prodotti e ruoli con i livelli applicabili. Le operazioni Ignora non restituiscono una risorsa dell&#39;elenco di ignora. Quando valuta il flusso di lavoro, verifica separatamente l’esperienza di raccomandazione dell’Allievo.

**È possibile ignorare una risorsa formativa con questi endpoint?**
N. Accettano gli ID del corso, del programma di apprendimento e della certificazione. Le risorse formative vengono rifiutate e nessuna impostazione Amministratore/Autore rende la risorsa formativa un tipo accettato.

**È possibile rinominare i prodotti in argomenti nell&#39;interfaccia utente?**
Sì, le etichette dei criteri dell’account possono essere rinominate nell’interfaccia utente amministratore. Mantenere invariati i prodotti/ruoli delle chiavi API, i tipi di risorse recommendationProduct/recommendationRole e le stringhe ID restituite.

**È possibile annullare le preferenze di DELETE?**
N. Andare in diretta è permanente. Il DELETE delle preferenze rimuove le scelte degli Allievi selezionati; non ripristina la configurazione consigliata per l’account.

**Perché l&#39;elenco di riferimento API 200 mentre una scrittura restituisce 202 o 204?**
Gestire lo stato corretto elencato per l&#39;operazione in questa guida: POST preferenze/PATCH ed entrambe le azioni ignora restituiscono vuoto 202 Accettato; DELETE preferenze restituisce vuoto 204 Nessun contenuto. Leggi le preferenze tramite GET anziché attendersi una risorsa JSON nella risposta di scrittura.

## Risorse aggiuntive

| Risorsa | Elementi coperti |
| --- | --- |
| [Manuale per sviluppatori Adobe Learning Manager](https://experienceleague.adobe.com/it/docs/learning-manager/using/integration/developer-manual) | Registrazione dell’applicazione, autorizzazioni OAuth, convenzioni API e flussi di lavoro generali per sviluppatori |
| [Recommendations in Adobe Learning Manager](https://experienceleague.adobe.com/it/docs/learning-manager/using/introduction/recommendations-adobe-learning-manager) | Impostazione dell’amministratore, preparazione dei dati, trasmissione in diretta, mappature degli autori e flussi di lavoro dei consigli degli allievi |
| [Panoramica dei consigli basati sull&#39;intelligenza artificiale](https://experienceleague.adobe.com/it/docs/learning-manager/using/admin/ai-based-recommendations) | Informazioni di base sull’esperienza consigliata per l’intelligenza artificiale; utilizza la configurazione dell’account appropriata per i flussi di lavoro basati su criteri in questa guida |
| [Riferimento API Swagger USA](https://learningmanager.adobe.com/docs/primeapi/v2/) | Scegli Allievo per queste otto operazioni; utilizza l’host statunitense solo per un account assegnato a quell’area geografica. |
| [Riferimento API Swagger UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | Selettore del ruolo regionale e riferimento all’endpoint per un account UE |
| [Riferimento API Swagger APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | Selettore del ruolo regionale e riferimento all&#39;endpoint per un account APAC |
| [Informazioni di riferimento sulle API di France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | Selettore del ruolo regionale e riferimento all’endpoint per un account in Francia |

Per le autorizzazioni e le richieste, utilizza sempre l’host regionale assegnato dell’account. Verifica i prerequisiti per le famiglie abilitate prima di utilizzare un corpo JSON di un&#39;altra configurazione di account.
