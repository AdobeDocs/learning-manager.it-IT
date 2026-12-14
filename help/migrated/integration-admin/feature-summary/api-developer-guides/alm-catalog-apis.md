---
title: API di Adobe Learning Manager Catalog - Guida per gli sviluppatori
description: Aiuta gli Allievi a scoprire le nozioni di apprendimento pertinenti e collega le tue applicazioni con cataloghi e contenuti ALM.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: catalog
endpoint_count: 7
http_methods:
  - GET
  - POST
source-git-commit: 1d7ceca0f955199c48a1511f3cf96b0f8c34d916
workflow-type: tm+mt
source-wordcount: '17049'
ht-degree: 1%
---

# API di Adobe Learning Manager Catalog

**URL della richiesta regionale:** Gli esempi di richiesta in questa guida utilizzano l&#39;area geografica degli Stati Uniti. Conferma l’area geografica dell’account e utilizza gli URL di richiesta internazionali corrispondenti. Gli esempi sono stati testati in un conto di regione USA e non sono stati testati separatamente nelle altre regioni.

**Risposte e limiti applicabili a ogni operazione in questa guida**

* **Formato errore.** Una risposta di errore API contiene lo stato HTTP, un `title` in inglese e un messaggio `source.info` con i dettagli. Un campo `code` viene restituito solo per gli errori &quot;l&#39;oggetto non esiste&quot;. Corrispondenza sullo stato e `title`.
* **Errori imprevisti.** Un errore imprevisto sul lato server restituisce HTTP 400 con il titolo `Generic Error. Check your input.`
* **Token di accesso rifiutato.** Una richiesta con token di accesso non valido, scaduto o con ambito insufficiente viene rifiutata dal servizio di autorizzazione con HTTP 401 e il titolo `Execution Error` prima che raggiunga l&#39;API.
* **Troppe richieste.** Le frequenze di richiesta mostrate nel riferimento API sono etichette informative. La tariffa applicata è configurata da Adobe Learning Manager e può variare a seconda dell’account, dell’applicazione o dell’utente. Le operazioni che non dispongono di una tariffa propria possono condividere un budget di richiesta per ogni utente e metodo HTTP. Una richiesta oltre il limite è stata rifiutata con HTTP 429 e il corpo `{"message":"429 Too many requests"}`, che non segue il formato di errore precedente. La risposta include `Retry-After` (il numero di secondi di attesa), `x-rate-limit` (la frequenza configurata) e `x-burst` (la frammentazione configurata). Attendere `Retry-After`, quindi riprovare più lentamente e con una concorrenza minore.

**Nomi di errore utilizzati in questa guida.** In questa guida viene utilizzato un nome di errore maiuscolo, cercare il corrispondente `title` nella risposta. Alcuni errori non contengono testo in inglese e restituiscono il nome maiuscolo come titolo, ad esempio `FORBIDDEN`.

| Nome utilizzato in questa guida | `title` nella risposta |
| --- | --- |
| `UNAUTHORIZED_ACCESS` | `Unauthorized Access` (HTTP 401) |
| `OBJECT_DOESNT_EXIST` | `Object doesn't exist` (restituito anche come `code`) |
| `PAGE_LIMIT_OVER_MAX` | `Page limit exceeded` |
| `INCORRECT_FIELD_VALUE` | `Incorrect field value` |
| `FIELD_TYPE_INCORRECT` | `Field Type incorrect` |
| `BAD_REQUEST` | `Bad request. Check url, params and headers` |
| `ERROR_INTERNAL`, `ERROR_OTHER` | `An internal error occurred` |
| `MODEL_PATH_DOESNT_EXIST` | `Model path doesn't exist` |
| `TOO_LONG_MODEL_PATH` | `Model path too long` |

Aiuta gli Allievi a trovare il giusto apprendimento nelle applicazioni che utilizzano quotidianamente. Le API di Adobe Learning Manager Catalog consentono di visualizzare i cataloghi, esplorare i corsi e i programmi di apprendimento disponibili e collegare i contenuti di apprendimento al portale o alle applicazioni aziendali.

Utilizzare questa guida per preparare cataloghi e contenuti, scegliere l&#39;accesso di Allievi o Amministratori, recuperare le informazioni correlate con `include` e risolvere i problemi relativi alle richieste. Include sette operazioni relative a cataloghi e oggetti di apprendimento, inclusa la query di sola lettura per gli oggetti di apprendimento.

**Prima di iniziare:** Verificare che il contenuto sia pubblicato, che il catalogo sia abilitato e condiviso con il pubblico previsto e che l&#39;applicazione disponga delle autorizzazioni richieste dall&#39;endpoint.

[Apri il riferimento API Swagger per l’area dell’account](#test-in-the-swagger-api-reference).

## Sommario

1. [Riferimento rapido e matrice dei ruoli](#quick-reference-and-role-matrix)
2. [Cosa rappresentano i cataloghi e gli oggetti di apprendimento](#what-catalogs-and-learning-objects-represent)
3. [Dipendenze di configurazione amministratore e autore](#admin-and-author-setup-dependencies)
4. [Autenticazione, aree geografiche e limiti di utilizzo pubblico](#authentication-regions-and-public-use-boundaries)
5. [Richieste, risposte, ID, impaginazione e limiti](#requests-responses-ids-pagination-and-limits)
6. [Campi e relazioni delle risorse](#resource-fields-and-relationships)
7. [Endpoint 1: GET /catalogs](#endpoint-1-get-catalogs)
8. [Endpoint 2: GET /catalogs/{id}](#endpoint-2-get-catalogsid)
9. [Endpoint 3: GET /learningObjects](#endpoint-3-get-learningobjects)
10. [Endpoint 4: GET /learningObjects/{id}](#endpoint-4-get-learningobjectsid)
11. [Endpoint 5: GET /learningObjects/{id}/relatedLOs](#endpoint-5-get-learningobjectsidrelatedlos)
12. [Endpoint 6: GET /learningObjects/isMemberOfVisibleCatalogs](#endpoint-6-get-learningobjectsismemberofvisiblecatalogs)
13. [Endpoint 7: POST /learningObjects/query](#endpoint-7-post-learningobjectsquery)
14. [Risoluzione degli errori](#troubleshoot-errors)
15. [Note importanti sull’utilizzo](#15-important-usage-notes)
16. [Creare flussi di lavoro comuni](#build-common-workflows)
17. [Risoluzione dei problemi e preparazione per l’avvio](#resolve-issues-and-prepare-for-launch)
18. [Domande frequenti](#faq)
19. [Risorse aggiuntive](#additional-resources)

Per le chiavi JSON esatte e i passaggi di espansione di tipo clean-call, vedere [Utilizzare include per recuperare informazioni correlate](#use-include-to-retrieve-related-information).

## Riferimento rapido e matrice dei ruoli

Tutti i percorsi seguenti sono relativi all&#39;host regionale seguito da **/primeapi/v2**. I percorsi e i nomi dei parametri fanno distinzione tra maiuscole e minuscole. Utilizzare **/catalogs**, non /Catalogs, e **/learningObjects/{id}**, inclusa la barra prima dell&#39;ID.

| # | Metodo e percorso | Ambito Allievo | Ambito amministratore | Scopo | Paging |
| --- | --- | --- | --- | --- | --- |
| 1 | GET /catalogs | Allievo:read | amministratore:read | Definizioni catalogo disponibili nel contesto del chiamante | Scostamento |
| 2 | GET /catalogs/{id} | Allievo:read | amministratore:read | Una definizione di catalogo, soggetta a visibilità | Nessuno |
| 3 | GET /learningObjects | Allievo:read | amministratore:read | Individua/esegue query sugli oggetti di apprendimento; i filtri e i dati differiscono in base al ruolo | Cursore |
| 4 | GET /learningObjects/{id} | Allievo:read | amministratore:read | Un LO; include i campi consentiti specifici del ruolo | Nessuno |
| 5 | GET /learningObjects/{id}/relatedLOs | Allievo:read | Non supportato | Recommendations, programmi di apprendimento correlati o alternative sorgente per l’Allievo corrente | Limite superiore N, non scorrimenti del cursore |
| 6 | GET /learningObjects/isMemberOfVisibleCatalogs | Allievo:read | Non supportato | Controllo dell’iscrizione al catalogo batch di soli corsi | Nessuno; fino a 10 ID richiesti |
| 7 | POST /learningObjects/query | Allievo:read | Non supportato | Query per Allievi di sola lettura con filtri in un corpo JSON | Cursore |

### Cosa differisce tra Amministratore e Allievo

| Preoccupazione | Contesto Allievo | Contesto amministratore |
| --- | --- | --- |
| Di chi è la Prospettiva? | L’Allievo autenticato; questi percorsi non accettano un ID utente di destinazione | Inventario dei conti amministrativi, non la Prospettiva arbitraria di un Allievo |
| Visibilità del catalogo | Si applicano le regole per la condivisione del catalogo e la visibilità degli Allievi | L’accesso amministrativo è diverso; non si deve presumere che il risultato riproduca l’elenco dei cataloghi di un Allievo |
| Elenco LO | Contenuto visibile per gli allievi, contesto di iscrizione personale/segnalibro e un set più ampio di filtri | Elenco amministrativo; set di filtri pubblicato più ristretto |
| Relazione di iscrizione personale | Presenta nel modello di Allievo, se applicabile | Non incluso nel modello LO dell’amministratore |
| duration / creditDuration | Pubblicato nel modello Allievo | Non pubblicato nel modello LO dell’amministratore |
| authorDetails/analysisLaunchUrl/isAlternateComplete | Campi modello solo per allievi nel riferimento API Swagger | Non pubblicato nel modello di amministratore |
| adaptiveConfigs | Non pubblicato nel modello dell’Allievo | Campo modello solo per amministratori |
| oggetti di apprendimento correlati, appartenenza a cataloghi visibili, query POST | Supportato | Non supportato; utilizza il flusso di lavoro dell’Allievo autorizzato correttamente, non un’esclusione di amministratore presunta |

>[!IMPORTANT]
>
>I ruoli dell’interfaccia utente di un utente, gli ambiti concessi di un’applicazione OAuth e il ruolo effettivo utilizzato per una richiesta API sono correlati ma distinti. Un amministratore che utilizza un token del contesto dell’Allievo ottiene ancora la semantica dell’Allievo. Non dedurre il contesto API effettivo esclusivamente da chi possiede l’account.

## Cosa rappresentano i cataloghi e gli oggetti di apprendimento

Un **catalogo** è una raccolta amministrativamente gestita di contenuti di apprendimento, condivisa con un pubblico. Non si tratta di un’iscrizione di un Allievo e non si tratta di un corso. Un oggetto di apprendimento può appartenere a più di un catalogo.

Un **learningObject** è la rappresentazione di risorse pubbliche condivise per:

| Public loType | Termine tipico dell’interfaccia utente | Esempio di ID pubblico |
| --- | --- | --- |
| corso | Corso | corso:77341 |
| learningProgram | Programma di apprendimento (percorso di apprendimento) | learningProgram:9102 |
| certificazione | Certificazione | certificazione:2201 |
| risorsa formativa | Risorsa formativa | jobAid:8801 |

L’API utilizza il nome **learningProgram** per i programmi di apprendimento (definito anche percorsi di apprendimento in alcuni testi di prodotto). Non sostituirlo con learningPath in ID o filtri. Questa guida utilizza &quot;Programma di apprendimento&quot; per la stessa cosa.

### Quattro domande che non devono essere fuse

1. **Appartenenza al catalogo:** è un corso in un catalogo visibile a questo Allievo?
2. **Visibilità LO:** il chiamante può recuperare questo oggetto di apprendimento?
3. **Idoneità all’iscrizione:** l’allievo può iscriversi a un’istanza specifica?
4. **Consumo/completamento:** gli Allievi possono avviare i moduli e completarli?

Una risposta positiva alla prima questione non consente di stabilire le altre tre. I criteri di pubblicazione/smobilizzo, i prerequisiti, il tipo di iscrizione, le scadenze, le postazioni, l&#39;approvazione, l&#39;accesso a pagamento e la configurazione dell&#39;istanza possono ancora avere importanza.

### Queste sette operazioni non configurano i cataloghi

Utilizza l’applicazione per Amministratori o Autori, o un’API supportata separatamente, per creare e configurare cataloghi e contenuti di apprendimento. Le sette operazioni seguenti leggono le informazioni sul catalogo o sul contenuto. `POST /learningObjects/query` esegue una query e non crea un oggetto di apprendimento.

## Dipendenze di configurazione amministratore e autore

### Configurazione minima di un catalogo di Allievi autenticati

1. **Creazione dei contenuti di apprendimento.** Nell’applicazione Autore, crea il corso o un altro LO; aggiungi moduli, nomi/descrizioni localizzate, abilità, tag e impostazioni pertinenti.
2. **Publish.** Il salvataggio di una bozza non è una pubblicazione. L’API per Allievi non è un’anteprima di creazione né un’esportazione di contenuti in bozza.
3. **Configurare le istanze utilizzabili.** Verifica lo stato dell’istanza, le date, le scadenze, i limiti dei posti, i dettagli della sessione e i criteri di iscrizione. Un corso pubblicato e un’istanza aperta non sono concetti intercambiabili.
4. **Creare o selezionare un catalogo.** Nell&#39;applicazione di amministrazione, apri **Cataloghi** e seleziona/crea il catalogo appropriato.
5. **Aggiungere il contenuto.** Nell&#39;area **Contenuti** del catalogo, aggiungi i corsi, i programmi di apprendimento, le certificazioni o le risorse formative pertinenti e risparmia.
6. **Abilitare il catalogo.** La creazione e l’aggiunta di contenuto non di per sé lo abilita per gli Allievi.
7. **Condividerlo con il pubblico previsto.** Utilizza **Condividi internamente** e i gruppi di utenti appropriati. Conferma l’effettiva iscrizione al gruppo dell’Allievo di prova, incluse le regole di popolamento per utenti esterni.
8. **Controllare il catalogo predefinito.** Per impostazione predefinita, il catalogo predefinito creato dall’account condivide i contenuti con gli Allievi. Se l&#39;accesso deve essere selettivo, controllare anche la route; limitare solo un catalogo personalizzato non è una prova sufficiente della rimozione di tutti gli accessi alternativi.
9. **Verifica con il contesto autorizzato dell’Allievo previsto.** Il confronto tra una visualizzazione dell’interfaccia utente dell’amministratore e una risposta API dell’Allievo non è un test di autorizzazione valido.

### Mappa di dipendenza da Impostazioni a API

| Proprietario/area della configurazione | Elementi da verificare | Effetto API/conseguenza dell’integrazione |
| --- | --- | --- |
| Amministratore: Cataloghi | Iscrizione al contenuto, stato Abilitato/Disabilitato, condivisione | Modifica il catalogo individuabile o il set di contenuti; l&#39;esistenza del catalogo da sola non è visibilità |
| Amministratore: gruppi di utenti e campi attivi | Iscrizione corrente del pubblico dell’Allievo | Un ID catalogo corretto non consente l’accesso a un Allievo al di fuori del pubblico condiviso. |
| Amministratore: catalogo predefinito | La politica di visibilità e il percorso di accesso alternativo forniti | Spiega perché un corso può rimanere accessibile al di fuori del catalogo personalizzato modificato |
| Amministratore: presentazione del catalogo | isListable, isInternallySearchable, immagini, metadati localizzati | I contrassegni di presentazione/elenco/ricerca non sono sinonimo di decisione di autorizzazione completa |
| Autore: pubblicazione/ciclo di vita | Bozza e pubblicazione; ritiro e ripubblicazione | Determina la disponibilità dell’Allievo e l’aggiornamento/stato dei metadati restituiti |
| Amministratore: impostazione **Ritiro** | Se gli Allievi iscritti mantengono l’accesso ai contenuti ritirati | Non codificare che ogni LO ritirato sia visibile a tutti o invisibile a tutti |
| Autore/Amministratore: tipo di iscrizione | Iscrizione autonoma, approvazione del manager, nomina del manager, iscrizione automatica | La visibilità non autorizza l’iscrizione autonoma diretta |
| Autore/Amministratore: configurazione dell’istanza | Scadenze di iscrizione/completamento, postazioni, orari delle sessioni, stato dell’istanza | Un LO visibile potrebbe non avere un’istanza attualmente registrabile |
| Autore: prerequisiti e ordinamento | Richiesti LO prerequisiti; ordine di oggetti di apprendimento secondari/moduli | Utilizza gli oggetti di apprendimento preliminari e i campi di applicazione; il rendering del contenuto non esenta dai requisiti |
| Autore: metadati localizzati | Traduzioni effettive create | language e sortLanguage non traducono i contenuti mancanti |
| Autore: tag, abilità, crediti | Nomi esatti di tag/abilità e assegnazioni di livello | Utilizza i filtri e le relazioni di abilità corrispondenti; non è possibile dedurre un tag assente dal titolo del corso |
| Amministratore: etichette del catalogo | Indica se le etichette del catalogo vengono visualizzate (**Impostazioni > Generale > Mostra etichette catalogo**) e le etichette definite in **Impostazioni > Etichette catalogo** | I filtri delle etichette possono non riuscire quando l&#39;etichetta non esiste o non è in uso |
| Amministratore/Autore: criteri consigliati | Prodotti/ruoli/livelli di consiglio configurati e contenuti di apprendimento adatti | I filtri e l’ordinamento dei punteggi consigliati richiedono la funzionalità o i dati pertinenti |
| Amministratore: configurazione e-commerce; Autore: prezzo | Connettore/configurazione Commerce e contenuto a pagamento/gratuito | I filtri per il prezzo sono utili solo quando il contenuto commerciale è configurato; non dedurre l’autorizzazione al pagamento dalla visibilità |
| Amministratore/Autore: aule | Gerarchia di posizioni dei conti e assegnazioni di sessione valide | Utilizza valori di filtro città/località validi; gli ID di posizione sono valori gerarchici, non testo arbitrario |
| Autore/Amministratore: programmi di apprendimento | Configurazione avanzata/adattiva e LO dei componenti | I programmi avanzati sono omessi dall’impostazione predefinita ignoreEnhancedLP; i contenuti secondari potrebbero richiedere la gestione del programma di apprendimento principale o della certificazione |
| Amministratore: condivisione di cataloghi esterni | Condivisione accettata, scadenza, limite di iscrizione, configurazione del conto di ricezione | Un catalogo del conto di origine non può essere utilizzato automaticamente da un Allievo del conto di ricezione |
| Autore/Amministratore: distintivi | Badge associato all’istanza LO o al livello di abilità appropriato | instance.badge è configurazione; i badge acquisiti sono una preoccupazione separata di userBadge |

### La condivisione esterna non è un accesso anonimo

La documentazione del prodotto pubblico descrive la condivisione del catalogo tra account ALM: l&#39;amministratore ricevente accetta la condivisione. Un catalogo è condiviso internamente o esternamente, non entrambi, e il catalogo predefinito non può essere condiviso esternamente. La condivisione può avere limiti di iscrizione e una data di scadenza. La proprietà, le restrizioni alla modifica e la propagazione degli aggiornamenti differiscono per i contenuti acquisiti. La scadenza o l’annullamento della condivisione può ritirare gli LO acquisiti e bloccare nuove iscrizioni senza implicare un comportamento identico per gli Allievi esistenti.

Utilizza gli ID restituiti nell’account il cui token effettua la richiesta. Per i cataloghi acquisiti, chiedi all’Amministratore dell’account ricevente di confermare la condivisione, l’accettazione e la disponibilità dei contenuti. Ripeti la lettura pertinente dopo una modifica della configurazione; gli account connessi potrebbero non essere aggiornati esattamente nello stesso momento.

### Funzionalità dell’interfaccia utente integrata dell’Allievo che questi endpoint non

L&#39;interfaccia utente ALM combina cataloghi con configurazione della home page, dati di iscrizione, consigli, disponibilità di istanze/sessioni, e-commerce, branding e altri servizi. Un elenco API non è una copia serializzata della pagina completa dell’interfaccia utente. Per prima cosa, considera le mancate corrispondenze UI/API come un’indagine di configurazione/contesto, non come un bug di record mancante in automatico.

## Autenticazione, aree geografiche e limiti di utilizzo pubblico

Tutte e sette le operazioni richiedono un token di connessione OAuth valido. Utilizza l’ambito supportato meno privilegiato: **Allievo:read** per le esperienze degli Allievi e **Amministratore:read** per le letture amministrative supportate. Il token deve essere rilasciato per l’account, l’autorizzazione dell’applicazione e la distribuzione regionale corretti.

### Prova nel riferimento API Swagger

Apri il riferimento per l’area che ospita il tuo account Adobe Learning Manager. Utilizza lo stesso host regionale per le richieste di autorizzazione e API. Se non sei sicuro di quale area geografica utilizzare, chiedi all&#39;amministratore di confermare l&#39;area di accesso del tuo account.

| Area Conto | Informazioni di riferimento sulle API Swagger | Host API |
| --- | --- | --- |
| USA | [Apri il riferimento API Swagger USA](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Apri il riferimento API Swagger UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Aprire il riferimento API Swagger APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Francia | [Aprire il riferimento API di France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. In **Seleziona ruolo**, scegli **Allievo** o **Amministratore** come specificato per l’endpoint. Seleziona **Autorizza** e accedi all&#39;account corrispondente. La selezione di un ruolo nel riferimento API modifica gli endpoint visualizzati, ma non concede all’applicazione autorizzazioni aggiuntive.
2. Espandere **catalogo** e aprire l&#39;endpoint da testare. Immettere il percorso e i valori di query richiesti. Per gli endpoint che accettano un corpo JSON, incolla il corpo di esempio nel campo del corpo della richiesta dopo aver sostituito i valori di esempio con i dettagli dell&#39;account di test.
3. Seleziona **Prova!** per inviare la richiesta. Puoi provare gli endpoint disponibili per il tuo ruolo e account. Controlla **URL richiesta**, il valore **Curl** generato e lo stato e il corpo della risposta nella stessa pagina. Conferma che l’URL di richiesta utilizza l’host regionale del tuo account.
4. Rimuovi eventuali token di accesso e dati personali dall&#39;URL di richiesta, dal valore Curl o dalla risposta prima di condividerli.

`POST /learningObjects/query` recupera i dati senza modificarli. Incolla il JSON del filtro nel campo corpo e immetti i valori `include`, ordinamento e paging nei campi della query.

### Allievi autenticati, non un feed di catalogo anonimo pubblico

Questo riferimento limita esplicitamente le API degli allievi ai flussi di lavoro che coinvolgono allievi con licenza o registrazione completa con un token utente valido. Non devono essere riutilizzati così come sono per i visitatori anonimi, gli utenti non connessi o l&#39;accesso agli utenti condivisi. Una guida per sviluppatori pubblicamente leggibile **non** rende l&#39;API pubblicamente leggibile senza autenticazione.

Escludi i token di amministrazione e i segreti del client OAuth dal codice del browser, dai bundle delle applicazioni per dispositivi mobili, dagli URL, dalle analisi, dalle schermate e dagli esempi. Un proxy backend non autorizza di per sé la ripubblicazione di contenuti con restrizioni o l’utilizzo del token di un Allievo per visitatori non correlati. Conferma l’appropriata capacità supportata del prodotto non connesso con Adobe per tale caso di utilizzo.

### Intestazioni

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Per la query POST, invia anche:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

Le richieste GET non hanno un corpo della richiesta. Utilizza l’impostazione OAuth appropriata per la tua applicazione; selezionando Amministratore nel selettore del ruolo della documentazione viene modificato il riferimento API visualizzato, non i privilegi di un token esistente.

## Richieste, risposte, ID, impaginazione e limiti

### Identificatori pubblici

- Gli ID catalogo sono stringhe dall&#39;aspetto in genere numerico, ad esempio **123**. Utilizzare gli ID restituiti dall’API anziché sintetizzare gli alias.
- Gli ID LO includono il prefisso di tipo pubblico, ad esempio **course:77341** o **learningProgram:9102**. Un numero di database vuoto non è un ID LO pubblico.
- Il tipo di risorsa rimane **learningObject** nelle risposte JSON. Non è un corso; il tipo specifico è in **attributes.loType**.
- IDENTIFICATORI separati sono l’istanza LO, l’iscrizione, il livello di abilità e gli ID delle risorse. Non derivare un ID istanza da un altro o passare un ID istanza a un endpoint LO.
- Considera ogni ID come una stringa e utilizza un generatore di URL per codificare i valori di percorso/query. Mantiene l&#39;ID esatto restituito dal servizio.

### Struttura di risorse JSON:API-style

Le risposte per catalogo e GET LO inseriscono record in **dati**. I campi aziendali scalari si trovano sotto **attributi** e il collegamento delle risorse correlate si trova sotto **relazioni**. Le risorse incluse vengono in genere inserite in una raccolta di primo livello **inclusa**.

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "state": "Published",
      "localizedMetadata": [
        {
          "locale": "en_US",
          "name": "Cloud Security Fundamentals",
          "description": "Core security practices"
        }
      ]
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:77341_81401",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  }
}
```

Si tratta di una risposta illustrativa deliberatamente abbreviata, non di una garanzia di campo esaustiva. Gli elenchi restituiscono una matrice nei dati. Le letture a record singolo restituiscono una risorsa quando vengono completate correttamente. È necessario gestire attributi/relazioni facoltativi mancanti e valori null.

**Eccezione:** isMemberOfVisibleCatalogs restituisce un oggetto JSON **ID-booleano** diretto, non dati/risorse. Non inserirlo in un decodificatore di elenco JSON:API generico.

Risolvere i record inclusi per **(tipo, id)**, non solo per posizione della matrice o ID. Un attributo include richiede risorse correlate, non colonne scalari aggiuntive; localizedMetadata è un attributo e non una relazione include.

### Paginazione per endpoint

| Endpoint | Richiesta iniziale | Continua | Non presumere |
| --- | --- | --- | --- |
| /catalogs | page\[offset]=0 e page\[limit]=10 | Segui il collegamento successivo fornito, se presente; in caso contrario, sposta l&#39;offset in base alle dimensioni della pagina richiesta fino a una pagina terminale vuota | Supporto del cursore; una pagina è l’intero inventario dei cataloghi |
| GET /learningObjects | Ometti pagina\[cursore] sulla prima richiesta | Usa il cursore o il collegamento successivo restituito con lo stesso ruolo, filtri, include e ordinamento | page\[offset], un cursore numerico, un&#39;istantanea stabile o una posizione salvata per una sincronizzazione successiva |
| POST /learningObjects/query | Primo POST senza cursore | Ripeti POST con lo stesso corpo e le stesse opzioni di query, aggiungendo la pagina restituita\[cursore] | Un collegamento restituito può essere seguito senza problemi come GET; i corpi POST non sono codificati nei collegamenti successivi |
| /relatedLOs | limit=5 per impostazione predefinita | Nessuna continuazione con cursore/scostamento pubblicata | Questo meta.count implica che tutti i risultati possano essere paginati attraverso |
| Operazioni a record singolo e di iscrizione | Nessuna paginazione | Non applicabile | L’aggiunta di parametri di pagina ne espande l’ambito |

Una pagina breve non significa necessariamente che la scansione sia stata completata: la visibilità o il caricamento delle risorse può ridurre i record restituiti. Preferisci il cursore/collegamento successivo effettivo. Protezione da cursori ripetuti, ID duplicati e loop infiniti. I cursori sono specifici del contesto della richiesta; non dividerli, modificarli o riutilizzarli in ruoli o filtri modificati.

Per un inventario completo programmato, avviare una nuova sequenza di richieste a ogni esecuzione e aggiungere o aggiornare per (tipo, id). Queste sette operazioni non stabiliscono un flusso salvato di modifiche o feed di eliminazione. Non salvare un cursore di fine esecuzione e descrivere l&#39;esecuzione successiva come sincronizzazione incrementale garantita.

### Dimensioni delle pagine e limiti delle richieste

| Limite | Impostazioni di integrazione di riferimento/conservative pubblicate | Note sull’utilizzo |
| --- | --- | --- |
| Dimensioni pagina predefinite | 10 | Si applica quando pagina\[limite] viene omesso |
| Dimensioni pagina con un&#39;inclusione non vuota | Usa al massimo 10 | Un valore più grande viene rifiutato con PAGE\_LIMIT\_OVER\_MAX |
| Dimensioni pagina senza inclusione | Il testo di riferimento API descrive un massimo di 10 | Anche le operazioni di elenco e query accettano fino a 100 quando l&#39;opzione includi è assente o vuota. Considera questo come una nota di utilizzo e non come un limite portabile incondizionato |
| Batch ID catalogo/LO | Al massimo 10 | Le letture Explicit-ID utilizzano un percorso di ricerca ID; l&#39;impaginazione dell&#39;elenco non consente di aumentare questo limite |
| Batch ID iscrizione | Obbligatorio; al massimo 10 ID inviati | Le chiavi di output sono deduplicate; il numero massimo di ID inviati separati da virgole non giustifica l’invio di una richiesta più grande in caso di duplicati. |
| Ogni tracciato include un punto | Al massimo 7 segmenti | L&#39;estremo è per un percorso separato da virgole |
| sortLanguage | Al massimo 4 valori | I valori in eccesso vengono rifiutati |
| Espressioni avanzate per tag/etichette | Vedi query POST | Al massimo 10 righe AND e 20 alternative OR per riga |
| Raccomandazioni e programmi di apprendimento correlati | limita valori predefiniti a 5 | L’API limita queste due modalità di risultati a 10 |

Per gli esempi portatili questa guida utilizza **pagina\[limite]=10**. Se un’operazione consente una dimensione di pagina pari a 100, tale dimensione si applica solo quando la richiesta non include. With include il valore massimo è 10 e un valore più grande restituisce PAGE\_LIMIT\_OVER\_MAX (titolo `Page limit exceeded`). Questa regola è incorporata nell’API e non varia in base all’account o all’area geografica. L’aggiunta dell’opzione Includi a una richiesta di pagine più grandi che funzionava in precedenza, pertanto, non è valida. Non dedurre che una pagina da 100 record consenta 100 ID.

### Tariffe richieste annunciate

Le frequenze seguenti sono i valori mostrati nel riferimento API per ogni operazione e ruolo. Si tratta di etichette informative, non dei limiti applicati, che Adobe Learning Manager configura e che possono differire per account, applicazione o utente (vedere la nota sui limiti delle richieste nella parte superiore di questa guida). **rpm** indica richieste al minuto; **rph** indica richieste all&#39;ora. Rispetta i criteri di integrazione e rispetta HTTP 429.

| Funzionamento | Riferimento Allievo | Informazioni di riferimento per l’amministratore |
| --- | --- | --- |
| GET /catalogs | 10 rpm | Nessuna tariffa per operazione pubblicata in questa visualizzazione |
| GET /catalogs/{id} | 15 rpm | Nessuna tariffa per operazione pubblicata in questa visualizzazione |
| GET /learningObjects | 70 rpm | 500 rph |
| GET /learningObjects/{id} | 15 rpm | 500 rph |
| GET /learningObjects/{id}/relatedLOs | 15 rpm | Non supportato |
| GET /learningObjects/isMemberOfVisibleCatalogs | 15 rpm | Non supportato |
| POST /learningObjects/query | 70 rpm | Non supportato |

L&#39;assenza di un numero pubblicato non costituisce un accesso illimitato. Le operazioni che non hanno limiti della propria condivisione un budget di richiesta per ogni utente e metodo HTTP, pertanto le chiamate a endpoint diversi che utilizzano lo stesso metodo vengono conteggiate a fronte dello stesso limite. Rispetta Riprova-Dopo quando fornito e utilizza il backoff limitato con variazione per la limitazione. Evitare una chiamata separata per ogni record quando sono sufficienti i risultati dell’elenco e le inclusioni di destinazione.

### Includi tracciati e campi

Gli endpoint LO accettano relazioni quali **istanze**, **abilità.skillLevel.skill**, **autori** e **prerequisitiLOs**. Una richiesta di dettagli Allievo può anche utilizzare **iscrizione**. Convalida percorsi più approfonditi rispetto al modello di risorse correlato e al ruolo corrente.

Esempi:

```text
include=instances,skills.skillLevel.skill
include=instances.badge
include=prerequisiteLOs,subLOs
include=enrollment
```

Il percorso **loResources** è contrassegnato come deprecato/inaccessibile per le operazioni LO **list e POST query**. Il suo utilizzo, anche come percorso nidificato come instance.loResources, può essere rifiutato. Recupera invece la risorsa di dettaglio/istanza appropriata e verifica il riferimento API di inclusione dell&#39;endpoint. Non promettere che l’elencazione di tutti i moduli di corso è supportata solo perché esiste una relazione del modulo altrove nel grafico.

Le richieste di elenco/dettagli del catalogo pubblicano **nessun parametro include**, anche se l&#39;elenco dei campi del catalogo espone una relazione pagine. Non presumere che un&#39;inclusione venga accettata semplicemente perché viene visualizzata nel modello di risorse.

Usa `fields[learningObject]=loType,localizedMetadata` quando hai bisogno di campi selezionati. Controlla i nomi dei campi nel riferimento API Swagger e gestisci in modo sicuro i valori aggiuntivi o non disponibili. La selezione dei campi non modifica le autorizzazioni di accesso del chiamante.

### Utilizzare Includi per recuperare informazioni correlate

> **Nota:** esempi utilizzano ID di esempio e risposte abbreviate. Sostituisci gli ID con i valori del tuo account. I campi disponibili e le relative informazioni dipendono dalle autorizzazioni del chiamante e dalle impostazioni dell’account.

#### Chiavi JSON da leggere prima di aggiungere un’inclusione

| Domanda | Risposta a risorsa singola | Risposta elenco |
| --- | --- | --- |
| Dove si trova la risorsa principale? | **dati** | Ogni voce in **data\[]**; data\[0] è solo un esempio, non l&#39;intero risultato |
| Che tipo di risorsa è questa? | **data.type** | **dati\[indice].tipo** |
| Dove si trova il suo ID? | **data.id** | **dati\[indice].id** |
| Dove sono i valori dei campi normali? | **data.attributes** | **dati\[indice].attributi** |
| Dov&#39;è il legame di una relazione? | `data.relationships.<relationship>.data` | `data[index].relationships.<relationship>.data` |
| Dove sono incluse tutte le risorse correlate? | Livello principale **incluso\[]** | Lo stesso livello principale **incluso\[]**, condiviso da tutti i record primari |
| Dov&#39;è il nome visualizzato di un LO? | **data.attributes.localizedMetadata\[].name** | **dati\[indice].attributes.localizedMetadata\[].name** |

I dati di una relazione possono essere un oggetto **{type,id}**, una matrice di tali oggetti oppure null/vuoto. Un oggetto di concatenamento tipo/ID non è l&#39;oggetto correlato completo. I relativi attributi completi, se restituiti, vengono trovati in base a **type e id** in inclusi, non utilizzando inclusi\[0]. Un learningObject utilizza relazioni quali abilità, istanze, autori e subLO; localizedMetadata è un attributo, pertanto non può essere espanso con `include`.

#### Inizia con una chiamata pulita, quindi espandi deliberatamente

1. Chiamare l&#39;endpoint supportato **senza includere** e confermare il ruolo/account, il tipo di dati primario, gli attributi necessari e qualsiasi collegamento di relazione effettivamente restituito.
2. Se la relazione desiderata è assente, non concludere immediatamente che non esistono record correlati. Alcune risposte predefinite/parziali omettono il collegamento. Inspect il modello di risorse nel riferimento con **stesso ruolo** e confermare che l&#39;endpoint pubblicato includa.
3. Richiedi un nome di relazione valido, ad esempio include=instance in un learningObject. Mantenere invariati i filtri, l&#39;ordinamento, le dimensioni di pagina e il ruolo esistenti. Utilizzare **?include=...** quando non sono presenti parametri di query. Utilizzare **\&amp;include=...** quando esiste già una stringa di query.
4. Leggere `relationships.<name>.data` della risorsa primaria. Risolvere ogni collegamento rispetto alla matrice flat inclusa dalla coppia **(type,id)**, quindi leggere gli attributi della risorsa corrispondente.
5. Inspect le relazioni della risorsa corrispondente o il relativo elenco di campi. Estende il percorso di inclusione originale con un punto e il **nome della relazione successiva**, non il tipo, l&#39;ID o il nome dell&#39;attributo.
6. Ripetere l&#39;operazione solo per le informazioni effettivamente necessarie. La profondità del percorso di inclusione è limitata a sette segmenti; un percorso valido sotto il profilo sintattico non sovrascrive tuttavia le autorizzazioni, i dati non disponibili, le restrizioni degli endpoint o la configurazione delle funzionalità.

Alcuni esempi elencano esplicitamente i percorsi principali insieme a percorsi più profondi per garantirne la leggibilità. Non fare affidamento su un ordine presunto in incluso. Una risposta composta più profonda rimane **piatta al livello superiore incluso**; ALM non deve nidificare l’oggetto abilità completo all’interno dell’oggetto skillLevel completo.

#### Grammatica del percorso: solo nomi delle relazioni

| Includi valore | Interpretazione |
| --- | --- |
| **istanze,autori** | Due relazioni di pari livello dall’oggetto di apprendimento principale |
| **skill.skillLevel.skill** | Segui le abilità LO, quindi learningObjectSkill.skillLevel e skillLevel.skill |
| **instance.badge** | Segui le istanze LO, quindi la relazione badge di ogni istanza |
| **dati.relazioni.istanze** | Errore: le chiavi del contenitore delle risposte JSON non includono segmenti di percorso |
| **istanze.attributi.stato** | Errato: lo stato è un attributo da leggere dopo la risoluzione dell&#39;oggetto correlato |
| **included.instance** | Errato: incluso è un contenitore di risposta, non una relazione |

Una virgola significa &quot;includi anche questo percorso separato&quot;. Punto significa &quot;continuare lungo questa catena di relazioni&quot;.

#### Aggiungi include senza modificare la richiesta

Quando aggiungi `include`, mantieni i filtri, l&#39;ordinamento e le dimensioni di pagina originali. Quando modificate i percorsi di inclusione, iniziate dalla prima pagina e mantenete gli stessi percorsi anche durante la lettura delle pagine rimanenti.

Per `POST /learningObjects/query`, aggiungi `include` all&#39;URL. Mantieni invariati il metodo POST e il corpo del filtro JSON.

#### Dati mancanti e include non supportate

- Non è inclusa alcuna chiave per una risposta pulita ed è normale. Nessun legame di relazione su una risposta pulita non è una garanzia universale di &quot;nessuna relazione&quot;.
- Se una relazione è esplicitamente null/vuota, è possibile che non vi sia alcun record associato in questo contesto. Se è presente un collegamento valido ma manca l&#39;oggetto completo, gestirlo come non risolto anziché fare finta che i relativi attributi esistano.
- Un modello con relazioni di per sé non dimostra che **questo endpoint/ruolo** supporti include. Controllare innanzitutto la tabella dei parametri dell&#39;endpoint.
- Non costruire endpoint di follow-up mediante la pluralizzazione di ID di tipo o la divisione. Utilizzare solo API di dettaglio documentate separatamente per la famiglia di risorse restituita e il ruolo consentito o un collegamento correlato supportato. Prima di inviare un token di connessione a un URL restituito, applica i criteri di origine e autorizzazione approvati.
- Nomi di relazioni non validi possono produrre MODEL\_PATH\_DOESNT\_EXIST; percorsi troppo profondi possono produrre TOO\_LONG\_MODEL\_PATH. Altre restrizioni degli endpoint possono avere esito negativo come BAD\_REQUEST. Inspect ha inserito dei campi di errore effettivi anziché presupporre che ogni risposta contenga una proprietà di errore semplice.
- Un’inclusione può ridurre una pagina più grande consentita fino al limite normale di 10 record. Inizia con page\[limit]=10 e mantieni la normale impaginazione; l’inclusione di una raccolta correlata non prova che ogni record correlato sia restituito senza i propri limiti.
- Si tratta di procedure dettagliate di lettura, non di una prova di apprendimento completato, di una credenziale acquisita, dell’idoneità corrente o dell’autorizzazione a esporre pubblicamente i dati.

#### Mappa include-support API del catalogo

| Funzionamento | Includi pubblicati per | Chiamata pulita/prima espansione | Utile percorso più profondo o alternativa |
| --- | --- | --- | --- |
| GET /catalogs | Nessuno dei ruoli | GET /catalogs?page\[limit]=10 | Leggere gli attributi del catalogo; eseguire una query su learningObjects con filter.catalogIds per il contenuto |
| GET /catalogs/{id} | Nessuno dei ruoli | GET /catalogs/123 | La relazione pagine nel relativo elenco di campi non crea un parametro include |
| GET /learningObjects | Allievo e amministratore | Aggiungi include=abilità a un elenco consentito | skill.skillLevel.skill; instance.badge; osservare le restrizioni dell’elenco |
| GET /learningObjects/{id} | Allievo e amministratore | Add include=varianti al dettaglio LO | instance.badge; skills.skillLevel.skill |
| GET /learningObjects/{id}/relatedLOs | Solo Allievo | Aggiungi include=abilità all’elenco correlato | skills.skillLevel.skill, soggetto a visibilità |
| GET /learningObjects/isMemberOfVisibleCatalogs | Nessuno dei ruoli | Query ID corso; mappa booleana diretta | Non è un elenco di risorse JSON:API e nessun parametro di inclusione |
| POST /learningObjects/query | Solo Allievo | Aggiungere l’inclusione all’URL, non al corpo del filtro | skills.skillLevel.skill; mantieni il metodo e il corpo del filtro sulla continuazione |

I **cataloghi** e i **localizedMetadata** di un LO sono attributi, non relazioni da includere. Non inviare include=catalogs o include=localizedMetadata per richiedere definizioni/traduzioni del catalogo. Leggere il file attributes.localizedMetadata e utilizzare la lettura del catalogo documentata separatamente quando sono necessarie le definizioni del catalogo. L&#39;endpoint deve supportare include anche se il relativo modello contiene alcune relazioni.

#### Esempio di catalogo A: elenco di oggetti di apprendimento non crittografati

Questo esempio è una pagina di corsi visibili per il ruolo autorizzato. Tutti i valori sono illustrativi; l’output predefinito può essere diverso. Il tipo di risorsa principale è learningObject, mentre attributes.loType indica course.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name
```

```json
{
  "data": [
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "state": "Published",
        "localizedMetadata": [
          {
            "locale": "en_US",
            "name": "Spreadsheet Foundations"
          }
        ]
      }
    }
  ]
}
```

Leggete **data\[index].attributes.localizedMetadata\[]** e selezionate le impostazioni locali desiderate per ottenere un nome visualizzato. Non è necessario includere per leggere un attributo già presente. La risposta abbreviata intenzionalmente non ha alcun collegamento di abilità. Verifica il modello learningObject: la relazione **abilità** è indirizzata a learningObjectSkill, non alle abilità direttamente.

#### Esempio di catalogo B: includere i record dei tag di abilità

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name&include=skills
```

```json
{
  "data": [
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "state": "Published",
        "localizedMetadata": [
          {
            "locale": "en_US",
            "name": "Spreadsheet Foundations"
          }
        ]
      },
      "relationships": {
        "skills": {
          "data": [
            {
              "id": "course:77341_410",
              "type": "learningObjectSkill"
            }
          ]
        }
      }
    }
  ],
  "included": [
    {
      "id": "course:77341_410",
      "type": "learningObjectSkill",
      "attributes": {
        "credits": 10
      }
    }
  ]
}
```

Il percorso **data\[0].relations.skills.data\[0]** identifica un record learningObjectSkill. Corrispondenza type=learningObjectSkill e id=course:77341_410 in inclusa. I relativi **attributi.crediti** descrivono il contributo dell’LO; non è il nome dell’abilità. Per trovare il livello e la definizione dell&#39;abilità, seguire la relazione **skillLevel** della risorsa, quindi la relazione **skill** dell&#39;skillLevel.

#### Esempio di catalogo C: espandere il livello e la definizione della competenza

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name&include=skills,skills.skillLevel,skills.skillLevel.skill
```

```json
{
  "data": [
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "state": "Published",
        "localizedMetadata": [
          {
            "locale": "en_US",
            "name": "Spreadsheet Foundations"
          }
        ]
      },
      "relationships": {
        "skills": {
          "data": [
            {
              "id": "course:77341_410",
              "type": "learningObjectSkill"
            }
          ]
        }
      }
    }
  ],
  "included": [
    {
      "id": "course:77341_410",
      "type": "learningObjectSkill",
      "attributes": {
        "credits": 10
      },
      "relationships": {
        "skillLevel": {
          "data": {
            "id": "410_2",
            "type": "skillLevel"
          }
        }
      }
    },
    {
      "id": "410_2",
      "type": "skillLevel",
      "attributes": {
        "name": "Advanced",
        "level": "2"
      },
      "relationships": {
        "skill": {
          "data": {
            "id": "410",
            "type": "skill"
          }
        }
      }
    },
    {
      "id": "410",
      "type": "skill",
      "attributes": {
        "name": "Spreadsheet Analysis"
      }
    }
  ]
}
```

| Da | Collegamento relazione | Corrispondenza completa oggetto | Valore di lettura |
| --- | --- | --- | --- |
| Ogni LO principale | relations.skills.data\[] | learningObjectSkill, ID corrispondente | attributes.credit |
| Ogni tag di abilità corrispondente | relations.skillLevel.data | skillLevel, ID corrispondente | attributes.name / level |
| Ogni livello corrispondente | relations.skill.data | abilità, id corrispondente | attributes.name |

Nessun oggetto abilità completo nidificato in data\[0].relations.skills.data\[0].skillLevel.skill. Tali elementi di dati sono **identificatori** e gli oggetti completi rimangono invariati inclusi.

Ripeti questi passaggi per ogni oggetto di apprendimento e per ogni tag di abilità collegato. Se un elemento non è presente in `included`, visualizzarne i dettagli come non disponibile. Non considerare un valore mancante come zero crediti o un’abilità mancante.

#### Un’altra sezione: badge configurati sulle istanze LO

| Avvio | Prima espansione | Espansione maggiore | Significato |
| --- | --- | --- | --- |
| Dettaglio LO | include=instance | include=istanze,instance.badge | Configurazione dell’istanza e definizione del badge configurato |
| Dettagli LO Allievo | include=iscrizione | Inspect: il modello di iscrizione per soli allievi prima dell’estensione | Iscrizione personale, non elenco a livello di account |
| Elenco LO/query | include=abilità | include=skill,skill.skillLevel,skills.skillLevel.skill | Abilità-tag per livello di abilità; le restrizioni dell’elenco sono ancora valide |

I distintivi di istanza configurati non sono una prova che l’Allievo li ha ottenuti. Usa il distintivo utente appropriato letto per i premi guadagnati. Il modello LO dell’Amministratore non pubblica la relazione di iscrizione riservata agli Allievi; non copiare il percorso dell’Allievo in un Includi Amministratore solo perché l’URL ha lo stesso aspetto.

**Importante:** non utilizzare `loResources` o `instances.loResources` nell&#39;elenco degli oggetti di apprendimento o nella query POST. Usa una richiesta di dettaglio o istanza supportata quando sono necessarie le informazioni del modulo e controlla le relazioni consentite nel riferimento API Swagger.

#### Espansione di una query POST senza modificare la forma del corpo

La query pulita di sola lettura dispone di filtri in un oggetto JSON semplice e la query espansa aggiunge include nell&#39;URL. Di seguito è riportata la maschera espansa. Per eliminarla, rimuovere solo il parametro di query include e lasciare invariato il metodo o il corpo.

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/query?page[limit]=10&sort=name&include=skills,skills.skillLevel,skills.skillLevel.skill
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Corpo della richiesta di esempio (JSON)**

```json
{
  "filter.loTypes": [
    "course"
  ],
  "filter.catalogIds": [
    "123"
  ]
}
```

Non inserire include in data.attributes o trasformare il corpo del filtro in una struttura di risposta delle risorse JSON:API. Mantenere lo stesso corpo/metodo, ruolo, ordinamento e inclusione quando si segue un cursore di query POST restituito.

## Campi e relazioni delle risorse

Le tabelle dei campi riportate di seguito rappresentano un&#39;istantanea dei due modelli di ruolo pubblicati. **Entrambi** indica che il campo è pubblicato in entrambi i modelli, non che ogni LO abbia un valore non Null. I valori normali sono dipendenti dalla funzionalità, specifici per lo stile di apprendimento, assenti e vuoti.

### Widget

La risorsa include ID di primo livello (stringa), tipo (catalogo), attributi e qualsiasi collegamento di relazione restituito. Il vocabolario dello stato del catalogo è **Abilitato/Disabilitato**, a differenza del vocabolario **Pubblicato/Scaduto** di un LO.

| Attributo | Tipo | Significato |
| --- | --- | --- |
| `contentImageUrl` | stringa | URL immagine contenuto per il catalogo |
| `dateCreated` | stringa | Data di creazione del catalogo. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `dateUpdated` | stringa | Data di modifica del catalogo. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `description` | stringa | Descrizione del catalogo |
| `imageUrl` | stringa | URL miniatura per il catalogo |
| `isDefault` | booleano | È il catalogo predefinito? |
| `isInternallySearchable` | booleano | Il catalogo è ricercabile internamente? |
| `isListable` | booleano | È disponibile per la visualizzazione? |
| `name` | stringa | Nome del catalogo |
| `state` | stringa | Stato corrente del catalogo. I valori possibili sono Abilitato e Disabilitato. |
| `localizedMetadata` | matrice | Matrice di oggetti localizationMetadata: metadati localizzati per il catalogo |

Il modello di catalogo espone anche una relazione di **pagine**. Nessuna delle operazioni di catalogo pubblicate include. Una risorsa del catalogo è costituita dai metadati e non da un elenco incorporato di tutti i corsi in essa contenuti. Per ottenere il contenuto, eseguire la query **/learningObjects?filter.catalogIds=...** e richiedere esplicitamente i tipi di LO desiderati.

Non trattare isListable, isInternallySearchable, isDefault e state come intercambiabili. Nessuno stabilisce da solo l’idoneità all’iscrizione. Preferite localizedMetadata corrispondenti alle impostazioni internazionali di visualizzazione e a un fallback documentato dell’applicazione; il nome e la descrizione del catalogo sono presenti anche come attributi flat nel modello pubblicato.

### Campi oggetto di apprendimento

L’ID di primo livello è l’ID LO con prefisso pubblico e il suo tipo è learningObject. La tabella descrive l’unione degli attributi Allievo e Amministratore nel riferimento API Swagger. Gli oggetti nidificati hanno un proprio elenco di campi; i campi non vengono convertiti nel principale.

| Attributo | Tipo | Ruolo | Descrizione |
| --- | --- | --- | --- |
| `adaptiveConfigs` | matrice | Amministrazione | \[imposto] Matrice di oggetti adaptiveConfig: elenco semplice di regole adattive per-(modulo, utente-gruppo) per il corso. Ogni voce associa un oggetto loResource a un gruppo di utenti con un flag obbligatorio. Solo amministratore. |
| `analysisLaunchUrl` | stringa | Allievo | Risorsa formativa solo e solo quando loSubType è AI\_COACH: l&#39;URL di riavvio LTI per visualizzare un&#39;analisi dell&#39;istruzione AI generata in precedenza o una stringa vuota, se non ne esiste ancora una |
| `authorDetails` | matrice | Allievo | Array di oggetti author: dettagli degli autori dell’oggetto di apprendimento |
| `authorNames` | matrice | Entrambi | Nomi degli Autori dell’oggetto di apprendimento. Include anche autori precedenti |
| `bannerUrl` | stringa | Entrambi | URL del banner per l’oggetto di apprendimento |
| `catalogLabels` | matrice | Entrambi | \[imposto] Matrice di oggetti catalogLabel: etichette del catalogo associate all’oggetto di apprendimento specificato |
| `catalogs` | matrice | Entrambi | \[imposto] Cataloghi a cui appartiene l’oggetto di apprendimento |
| `completionDateSameAsApprovalDate` | booleano | Entrambi | Se la data di completamento è uguale alla data di approvazione |
| `creditDuration` | numero | Allievo | Durata del credito dell’oggetto di apprendimento. Valore numerico non elaborato la cui unità è definita dalla nomenclatura dei conti. |
| `dateCreated` | stringa | Entrambi | Data di creazione dell’oggetto di apprendimento. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `datePublished` | stringa | Entrambi | Data di pubblicazione dell’oggetto di apprendimento. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `dateUpdated` | stringa | Entrambi | Data di modifica dell’oggetto di apprendimento. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `downloadable` | booleano | Entrambi | Indica se l’oggetto di apprendimento è scaricabile. |
| `duration` | numero intero | Allievo | Durata dell’oggetto di apprendimento in secondi. Attualmente questo campo rappresenta la durata totale di tutti i moduli a ritmo personalizzato nel corso. |
| `effectiveModifiedDate` | stringa | Entrambi | Data dell’ultima modifica apportata all’oggetto di apprendimento. |
| `effectivenessData` | stringa | Entrambi | \[imposto] Dati sull’efficacia dell’oggetto di apprendimento |
| `effectivenessIndex` | numero intero | Entrambi | Indice di efficacia di un oggetto di apprendimento |
| `enrollmentType` | stringa | Entrambi | Tipo di iscrizione di un oggetto di apprendimento. Iscrizione autonoma, Assegnato dal Manager, Approvazione del Manager e Iscrizione automatica |
| `extensionOverrides` | matrice | Entrambi | \[enforced] Matrice di oggetti nativeExtension: override dell&#39;estensione nell&#39;LO |
| `externalSkillNames` | matrice | Entrambi | Nomi di abilità esterne associate a un oggetto di apprendimento |
| `gracePeriod` | numero intero | Entrambi | Periodo di tolleranza di una certificazione |
| `gradebookAllModules` | booleano | Entrambi | Indica se il blocco di livello si applica a tutti i moduli del corso |
| `gradebookEnabled` | booleano | Entrambi | Se la funzione Gradebook è abilitata per il corso |
| `gradebookPassingScore` | numero intero | Entrambi | Punteggio superato configurato per il grafico del corso |
| `gradebookVisibleLearner` | booleano | Entrambi | Se la cartella Gradebook è visibile agli Allievi per il corso |
| `hasOptionalLoResources` | booleano | Entrambi | Indica se loResource dell&#39;LO specificato ha moduli opzionali presenti |
| `hasPreview` | booleano | Entrambi | Se l’oggetto di apprendimento contiene il modulo di anteprima |
| `imageUrl` | stringa | Entrambi | URL miniatura dell’oggetto di apprendimento |
| `instanceSwitchEnabled` | booleano | Entrambi | Se il cambio di istanza è abilitato per l’account |
| `isAdaptive` | booleano | Entrambi | Se l&#39;LO è adattivo |
| `isAlternateComplete` | booleano | Allievo | Se l&#39;LO è stato alternato completato da un altro LO |
| `isBookmarked` | booleano | Entrambi | Indica se l’oggetto di apprendimento è contrassegnato da segnalibro. |
| `isEnhancedLP` | booleano | Entrambi | Se il programma di apprendimento è un programma di apprendimento avanzato |
| `isExternal` | booleano | Entrambi | Indica se l’oggetto di apprendimento è interno o esterno |
| `isMqaEnabled` | booleano | Entrambi | Se sono abilitati più tentativi di quiz |
| `isPrerequisiteEnforced` | booleano | Entrambi | Se l’ordine degli oggetti di apprendimento prerequisiti viene applicato in un oggetto di apprendimento |
| `isSubLoOrderEnforced` | booleano | Entrambi | Se l’ordine degli oggetti di apprendimento secondari viene applicato in un oggetto di apprendimento |
| `localizedMetadata` | matrice | Entrambi | Matrice di oggetti localizationMetadata: tutte le stringhe localizzate come nome, descrizione, panoramica |
| `loFormat` | stringa | Entrambi | Tipo di erogazione dell’LO, ad esempio ONLINE/BLENDED/F2F/ACTIVITY/VC |
| `loResourceCompletionCount` | numero intero | Entrambi | Numero minimo di loResources da utilizzare per completare il corso |
| `loSubType` | stringa | Entrambi | Tipo dell’oggetto di apprendimento come ONLINE, F2F, BLENDED, VC o ACTIVITY based |
| `loType` | stringa | Entrambi | Tipo dell’oggetto di apprendimento, ad esempio corso, programma di apprendimento, certificazione, risorsa formativa |
| `moduleResetEnabled` | booleano | Entrambi | Abilita la reimpostazione dell’avanzamento del modulo per questo account |
| `modulesMandatory` | booleano | Entrambi | moduli obbligatori per una certificazione |
| `multienrollmentEnabled` | booleano | Entrambi | Se per l’account è abilitata l’iscrizione multipla |
| `prequisiteConstraints` | matrice | Entrambi | \[imposto] Matrice di oggetti prerequisiteConstraints: se i prerequisiti sono facoltativi o obbligatori. Il nome del campo API è scritto prequisiteConstraints |
| `price` | numero | Entrambi | Prezzo degli oggetti di apprendimento |
| `products` | matrice | Entrambi | \[DEPRECATO] \[imposto] Matrice di oggetti recommendationProduct: prodotti consigliati per l&#39;LO |
| `rating` | oggetto | Entrambi | oggetto valutazione: valutazione di un oggetto di apprendimento |
| `recurred` | booleano | Entrambi | Se una certificazione è ricorrente |
| `recurringMonths` | numero intero | Entrambi | Mesi ricorrenti di una certificazione |
| `recurVersion` | numero intero | Entrambi | Versione ricorrente di una certificazione |
| `retireOn` | stringa | Entrambi | Data di ritiro dell’oggetto di apprendimento. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `roles` | matrice | Entrambi | \[DEPRECATO] \[imposto] Matrice di oggetti recommendationRole: ruoli di suggerimenti per l&#39;oggetto LO |
| `rootCertificationId` | stringa | Entrambi | ID della certificazione radice della catena. Questo attributo è applicabile solo a Certification loType |
| `sections` | matrice | Entrambi | \[imposto] Matrice di oggetti Section: sezioni in un programma di apprendimento |
| `showAggregatedResources` | booleano | Entrambi | Mostra le risorse del corso costitutive aggregate a livello di programma di apprendimento |
| `state` | stringa | Entrambi | Stato corrente dell’oggetto di apprendimento. I valori possibili sono Pubblicato e Scaduto |
| `tags` | matrice | Entrambi | Tag associati a un oggetto di apprendimento |
| `unenrollmentAllowed` | booleano | Entrambi | Se l’Allievo può annullare l’iscrizione |
| `uniqueId` | stringa | Entrambi | ID univoco assegnato a un learningObject dall’Autore/Amministratore |
| `whoShouldTake` | matrice | Entrambi | Descrizione di chi è applicabile l’LO. Attualmente è limitato al solo corso |

### Relazioni tra oggetti di apprendimento

| Relazione | Ruolo | Significato target/pubblicato |
| --- | --- | --- |
| `alternateCompletions` | Allievo | learningObject: oggetti di apprendimento in base ai quali è stato completato l&#39;oggetto di apprendimento alternativo. Restituisce solo l&#39;ultimo LO di questo tipo. |
| `authors` | Entrambi | utente: autori dell’oggetto di apprendimento |
| `enrollment` | Allievo | learningObjectInstanceEnrollment: ID di iscrizione principale di questo oggetto di apprendimento per l’utente. |
| `instances` | Entrambi | \[imposto] learningObjectInstance: istanze associate a un oggetto di apprendimento |
| `prerequisiteLOs` | Entrambi | \[imposto] learningObject: prerequisiti di un oggetto di apprendimento |
| `recommendationProducts` | Entrambi | recommendationProduct: prodotti di raccomandazione per l’LO |
| `recommendationRoles` | Entrambi | recommendationRole: ruoli di raccomandazione per l&#39;oggetto di apprendimento |
| `skills` | Entrambi | learningObjectSkill: abilità associate a un oggetto di apprendimento. Per un programma di apprendimento o una certificazione, fornisce tutte le abilità sub-LO. |
| `subLOs` | Entrambi | \[imposto] learningObject: oggetti di apprendimento secondari contenuti in questo oggetto di apprendimento. |
| `supplementaryLOs` | Entrambi | \[imposto] learningObject: contenuto della risorsa formativa supplementare per un oggetto di apprendimento |
| `supplementaryResources` | Entrambi | Risorsa \[imposto]: contenuto supplementare per un oggetto di apprendimento |

**Note di interpretazione importanti:**

- **nessun attributo di nome flat in learningObject**. Leggete localizedMetadata\[].name. Seleziona la lingua desiderata, quindi un fallback dell’applicazione o dell’account. Non presumere che la posizione zero dell’array corrisponda sempre alla lingua dell’Allievo.
- `catalogLabels` descrive le etichette, mentre `catalogs` descrive le informazioni sull&#39;appartenenza al catalogo. Né è necessario aggiungere `include=catalogs`. Recuperare le definizioni del catalogo tramite l&#39;endpoint del catalogo supportato quando si desidera ottenere i relativi dettagli.
- la durata è in secondi ed è attualmente descritta come durata combinata del modulo a ritmo personalizzato. Non è una durata a muro garantita per l&#39;apprendimento misto/in aula. creditDuration ha un&#39;unità di nomenclatura definita dal conto; non etichettarla come secondi senza controllare tale configurazione.
- l’iscrizione è la relazione di iscrizione principale dell’allievo, non un elenco a livello di organizzazione e non una cronologia completa di iscrizione a più istanze. Per i flussi di lavoro con più iscrizioni, consulta le API separate di istanza/iscrizione.
- isExternal su un LO teme la natura esterna dell’LO; non è la classificazione utente interna/esterna dell’Allievo.
- Il nome del campo pubblicato è l&#39;ortografia API **prequisiteConstraints**. Mantenerlo esattamente come pubblicato e non rinominarlo in prerequisiteConstraints nel proprio codice.
- Il riferimento indica diversi attributi/relazioni **\[imposto]**. Un campo applicato viene escluso dalla risposta a meno che non venga richiesto con il parametro di query `enforcedFields`, ad esempio `enforcedFields[learningObject]=catalogLabels` (un elenco di nomi di campo separati da virgole per un tipo di risorsa). Alcuni campi con tag vengono comunque restituiti senza essere richiesti, quindi considerali come facoltativi. Non dedurre che ogni relazione a cui si fa riferimento abbia sempre un oggetto completo incluso o che ogni matrice sia popolata. Analizza in modo difensivo.
- prodotti e ruoli sono contrassegnati come obsoleti nel riferimento. Preferisci le relazioni recommendationProducts e recommendationRoles per le nuove integrazioni.
- I campi Gradebook descrivono la configurazione del corso. Un campo visibile abilitato per la funzione Gradebook non è un report relativo alla valutazione dell’Allievo; la visualizzazione dell’Allievo dipende anche dalle impostazioni di visibilità del corso e dell’account.
- extensionOverrides e gli URL relativi all&#39;avvio dipendono dalle funzionalità. Non eseguire testo e HTML restituiti arbitrariamente come codice o considerare un URL di avvio archiviato come URL pubblico perpetuo.

### Risorse di supporto utilizzate dagli esempi

| Risorsa | Attributi/relazioni chiave | Perché è importante |
| --- | --- | --- |
| IstanzaOggettoApprendimento | startDate, enrollmentDeadline, completionDeadline, unenrollmentDeadline, seatLimit, state, timeZoneCode, locale, localizedMetadata; badge, learningObject, loResources, subLoInstances | Una definizione di corso non contiene tutti i dettagli di sessione/istanza actionable |
| learningObjectSkill | crediti, learningObjectId, tipo; skillLevel | Collegamento tra un LO e il suo livello di competenza accreditato |
| LivelloAbilità | nome, livello, maxCredits; abilità, distintivo | Consente di risolvere nomi/livelli di abilità e distintivi di abilità configurati |
| abilità | Definizione dell’abilità raggiunta tramite skills.skillLevel.skill | Il filtro delle abilità utilizza valori configurati, non parole chiave del titolo del corso derivate |
| utente | Utente autore raggiunto tramite autori | I nomi degli autori e i record utente non devono essere identici a tutte le rappresentazioni degli autori precedenti/esterni |
| learningObjectInstanceEnrollment | Iscrizione degli Allievi/rappresentazione dell’avanzamento | Risorsa separata dall’LO; pubblicata solo nel contesto delle relazioni LO dell’Allievo qui |
| badge | Definizione di badge configurata raggiunta tramite un’istanza o un livello di abilità | La configurazione non dimostra che l’Allievo corrente l’ha guadagnato |
| catalogLabel | nome, descrizione, obbligatorio, valori, catalogLabelValueIds | Le definizioni o i valori delle etichette sono diversi dall&#39;appartenenza al catalogo |

## Endpoint 1: GET /catalogs

**Scopo:** Elenca le definizioni del catalogo. **Ruoli:** Allievo:read e Amministratore:read. **Restituisce:** matrice di dati delle risorse del catalogo. **include:** non pubblicato. **Corpo della richiesta:** nessuno.

### Parametri

| Parametro | Tipo | Obbligatorio/predefinito | Ruolo | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `page[offset]` | numero intero | Facoltativo; `0` | Entrambi | Indice iniziale dei record da visualizzare nella pagina |
| `page[limit]` | numero intero | Facoltativo; `10` | Entrambi | Numero massimo di record da visualizzare per pagina. Il riferimento API indica un massimo di 10 pagine; è possibile accettare pagine più grandi (fino a 100) se `include` non viene utilizzato |
| `sort` | stringa | Facoltativo; `"name"` | Entrambi | Tipo di ordinamento da applicare ai risultati. Consentito: `name`, `-name`, `dateCreated`, `-dateCreated`, `dateUpdated`, `-dateUpdated` |
| `ids` | matrice | Facoltativo | Entrambi | ID dei cataloghi per i quali vengono richiesti dati. Massimo 10 ID |

La descrizione generica dell&#39;ordinamento indica i punteggi dei suggerimenti, ma l&#39;ordinamento dei cataloghi è limitato ai valori effettivi consentiti dal catalogo sopra riportato. Non inviare -recommendationScore qui.

### Allievo e amministratore

Le richieste degli Allievi vengono intersecate con i cataloghi visibili a quell’Allievo; l’ID non ignora questo controllo. Le richieste amministrative utilizzano il contesto amministrativo e possono differire dai risultati dell’Allievo. Non descrivere questo endpoint come elenco di cataloghi illimitati a livello di account per ogni token. I contrassegni di stato Disabilitato o di presentazione di un catalogo non devono essere confusi con il risultato dell’autorizzazione di un Allievo.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedi all’Amministratore di confermare lo stato del catalogo, il contenuto e la condivisione interna per il gruppo dell’Allievo.
3. Chiedere all’Autore di controllare la pubblicazione solo quando il problema riguarda il contenuto all’interno del catalogo.

### Esempi

```http
GET https://learningmanager.adobe.com/primeapi/v2/catalogs?page[offset]=0&page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/catalogs?ids=123,124&sort=-dateUpdated
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Risposta illustrativa

```json
{
  "data": [
    {
      "id": "123",
      "type": "catalog",
      "attributes": {
        "name": "Engineering Learning",
        "description": "Engineering courses and paths",
        "state": "Enabled",
        "isDefault": false,
        "isListable": true,
        "isInternallySearchable": true,
        "dateCreated": "2026-10-01T10:00:00.000Z",
        "dateUpdated": "2026-11-10T09:00:00.000Z"
      }
    }
  ]
}
```

Questa risposta abbreviata omette i campi facoltativi e i metadati di paginazione. Un Allievo senza cataloghi visibili corrispondenti può ricevere un elenco di allievi riusciti vuoto. I filtri batch possono restituire un numero inferiore di record rispetto a quello richiesto. Confrontare gli ID restituiti con gli ID richiesti anziché presumere una corrispondenza di posizione.

### Richieste e avvertenze errate

Utilizza un ordinamento supportato, valori di pagina non negativi e non più di 10 ID. Un valore `sort` esterno all&#39;elenco consentito restituisce `FIELD_TYPE_INCORRECT`. Inizia con `page[limit]=10`, soprattutto quando aggiungi `include`. Seguire le istruzioni di paging dell&#39;endpoint per recuperare ulteriori risultati.

## Endpoint 2: recupero dei metadati per un catalogo.

**GET /catalogs/{id}**

**Scopo:** recuperare i metadati per un catalogo. **Ruoli:** Allievo:read e Amministratore:read. **Restituisce:** una risorsa del catalogo sotto i dati. **include/pagination/sort/body:** non pubblicato per questa operazione.

| Parametro | Posizione | Tipo | Necessario | Significato |
| --- | --- | --- | --- | --- |
| id | Tracciato | Stringa | Sì | ID catalogo ottenuto dall’API |

I token Allievo e Amministratore possono recuperare i dettagli del catalogo. L’accesso degli Allievi segue le regole di condivisione del catalogo. La conoscenza dell’ID di un catalogo non consente di accedere a tale catalogo.

```http
GET https://learningmanager.adobe.com/primeapi/v2/catalogs/123
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

La richiesta di amministrazione utilizza lo stesso percorso e un token di amministrazione:read. L&#39;operazione riuscita restituisce lo stesso modello di catalogo, ma il contesto di accesso può essere diverso.

**Errore:** non promette un valore 404 uniforme per un catalogo sconosciuto o inaccessibile. Per un Allievo, un catalogo invisibile o sconosciuto restituisce HTTP 400 con un errore generico come `ERROR_INTERNAL` o `ERROR_OTHER`. La condizione non è temporanea, quindi correggi l&#39;ID o la condivisione del catalogo invece di ritentare la stessa richiesta. Una normale richiesta di dettagli amministratore per un catalogo mancante restituisce HTTP 400 `OBJECT_DOESNT_EXIST` con titolo `Object doesn't exist`. Un errore di visibilità dell’Allievo utilizza HTTP 400 `ERROR_INTERNAL` con titolo `An internal error occurred`; si tratta di condizioni diverse. Gestire in modo distinto i guasti non autorizzati (401), l&#39;input in formato non corretto, i dati inaccessibili/mancanti e gli errori generici laddove la risposta fornisce informazioni sufficienti. Preferisci l’individuazione tramite l’elenco /catalogs dell’Allievo piuttosto che tramite ID di analisi.

Per elencare il contenuto appartenente a questo catalogo, utilizza /learningObjects con filter.catalogIds; questa chiamata di dettaglio non incorpora ogni LO.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedere all’Amministratore di confermare il catalogo e i destinatari a cui è destinato.
3. Utilizzare un ID restituito dall&#39;elenco di cataloghi del ruolo; non ampliare la condivisione per correggere un ID ipotizzato.

## Endpoint 3: GET /learningObjects

**Scopo:** elenco/query degli oggetti di apprendimento. **Ruoli:** Allievo:read e Amministratore:read, con filtri e risultati sostanzialmente diversi. **Restituisce:** matrice di dati di risorse learningObject, risorse incluse facoltative e impaginazione/meta, se fornita. **Tipo di LO predefinito:** solo corso. **Corpo:** nessuno.

### Completamento della matrice dei parametri delle query pubblicate

| Parametro | Tipo | Obbligatorio/predefinito | Ruolo | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `include` | stringa | Facoltativo | Entrambi | Ulteriori risorse correlate da restituire con ogni oggetto di apprendimento (vedere [Utilizzare Includi per recuperare le informazioni correlate](#use-include-to-retrieve-related-information)) |
| `page[cursor]` | stringa | Facoltativo | Entrambi | Cursore restituito dalla pagina precedente, utilizzato per continuare la stessa richiesta |
| `page[limit]` | numero intero | Facoltativo; `10` | Entrambi | Numero massimo di record da visualizzare per pagina. Il riferimento API indica un massimo di 10 pagine; è possibile accettare pagine più grandi (fino a 100) se `include` non viene utilizzato |
| `filter.loTypes` | matrice | Facoltativo; `"course"` | Entrambi | Filtro basato sul tipo di oggetto di apprendimento. Consentito: `course`, `learningProgram`, `jobAid`, `certification` |
| `filter.catalogIds` | matrice | Facoltativo | Entrambi | ID catalogo da cui filtrare il risultato |
| `filter.learnerState` | matrice | Facoltativo | Allievo | Filtro basato sullo stato dell’Allievo. Consentito: `enrolled`, `completed`, `started`, `notenrolled` |
| `filter.bookmarks` | booleano | Facoltativo | Entrambi | Indica se filtrare in base ai segnalibri. Nessun altro filtro o campo è applicabile quando si sceglie questo, ad eccezione di `page[limit]`, `page[cursor]` e `include` |
| `sort` | stringa | Facoltativo; `"name"` | Entrambi | Tipo di ordinamento da applicare ai risultati. Allievo: `name`, `date`, `dateCreated`, `dateEnrolled`, `-name`, `-date`, `dueDate`, `-dateCreated`, `-dateEnrolled`, `effectiveness`, `rating`, `-rating`, `-recommendationScore`; Amministratore: `name`, `date`, `-name`, `-date`, `dueDate`, `effectiveness`, `rating`, `-rating` |
| `filter.cityName` | matrice | Facoltativo | Allievo | Nome città esatto per filtrare i risultati |
| `filter.lo.locationId` | matrice | Facoltativo | Allievo | Filtra gli oggetti di apprendimento in base all’ID della posizione (impostazioni locali predefinite dell’account). Accetta uno o più valori di percorso gerarchico: solo paese, paese\|stato o paese\|stato\|città. Gli ID vengono restituiti da /data/filters?type=structLocations. |
| `filter.announcedGroups` | matrice | Facoltativo | Allievo | ID gruppo di annunci per filtrare i risultati |
| `filter.skillName` | matrice | Facoltativo | Allievo | Nome abilità esatto per filtrare i risultati |
| `filter.skill.level` | matrice | Facoltativo | Allievo | Livelli di abilità esatti per filtrare i risultati |
| `filter.tagName` | matrice | Facoltativo | Allievo | Nome esatto del tag per filtrare i risultati |
| `language` | matrice | Facoltativo | Allievo | Lingue da considerare, ad esempio en, fr, ja |
| `ids` | matrice | Facoltativo | Entrambi | ID oggetto di apprendimento per cui vengono richiesti i dati. `page[limit]` e `page[offset]` non vengono rispettati quando questo campo viene fornito. Massimo 10 ID |
| `filter.duration.range` | matrice | Facoltativo | Allievo | Intervalli di durata separati da virgola, ad esempio `filter.duration.range=0-200,300-1200` |
| `filter.priceRange` | matrice | Facoltativo | Allievo | Intervalli di prezzi separati da virgola, ad esempio `filter.priceRange=0-200,300-1200` |
| `filter.price` | stringa | Facoltativo | Allievo | Imposta `filter.price=paid` per ottenere solo oggetti di apprendimento a pagamento oppure `filter.price=free` per ottenere oggetti di apprendimento gratuiti. Consentito: `free`, `paid` |
| `filter.loFormat` | matrice | Facoltativo | Allievo | Uno o più tipi di consegna da applicare come filtro. Consentito: `Activity`, `Blended`, `Classroom`, `Self Paced`, `Virtual Classroom` |
| `filter.jobAidType` | stringa | Facoltativo | Allievo | Filtrare gli oggetti di apprendimento per tipo di risorsa formativa (applicabile solo quando si filtrano le risorse formative). Consentito: `AI_COACH` |
| `filter.ignoreHigherOrderLOEnrollment` | booleano | Facoltativo | Allievo | Imposta `filter.ignoreHigherOrderLOEnrollment=true` per elencare i corsi che fanno parte di un LO di ordine superiore a cui è iscritto l’Allievo. L’impostazione predefinita è false: i corsi che fanno parte di un LO di ordine superiore a cui l’Allievo non è iscritto non sono elencati |
| `filter.ignoreEnhancedLP` | booleano | Facoltativo; `true` | Entrambi | Imposta `filter.ignoreEnhancedLP=false` per elencare i programmi di apprendimento avanzati; il valore predefinito è true |
| `sortLanguage` | matrice | Facoltativo | Entrambi | Ordine in cui i risultati della ricerca devono essere ordinati in base alla lingua. Utilizzato con parametri di ordinamento, ad esempio nome. È possibile passare un massimo di 4 valori |
| `filter.creationDate.range` | matrice | Facoltativo | Entrambi | Filtro dell&#39;intervallo di tempo CreationDate. È possibile passare un solo intervallo di tempo, come matrice [startTime, endTime]; sia l&#39;ora di inizio che quella di fine devono essere in formato ISO 8601 |
| `filter.excludeAdaptiveLps` | booleano | Facoltativo | Entrambi | Escludi programmi di apprendimento adattativi dai risultati della ricerca |
| `filter.alternateCompleteLo.mode` | stringa | Facoltativo | Entrambi | Filtra gli oggetti di apprendimento in base allo stato di completamento alternativo. Consentito: `union` (include gli LO completi alternativi insieme ai risultati normali), `intersection` (restituisce solo gli LO completi alternativi) |
| `filter.alternateCompleteLo.exclude` | stringa | Facoltativo | Entrambi | Escludi gli stati dell’Allievo dai risultati di completamento alternativi. Applicabile solo quando è impostato `filter.alternateCompleteLo.mode`. Consentito: `completed` |

I valori delle query di matrice sono in genere separati da virgole. Utilizza un codificatore URL; non inviare un valore letterale di array JSON in ID. La query POST utilizza invece matrici JSON reali.

### Scegliere un ordinamento

| Ordina | Allievo | Amministrazione |
| --- | --- | --- |
| name / -name | Supportato; il comportamento del nome localizzato può utilizzare sortLanguage | Pubblicato/supportato; non presumere un comportamento di classificazione della lingua dell’Allievo |
| data/data | Alias per ordinamento data pubblicati | Ordina in base alla data dell&#39;ultimo aggiornamento; non sostituire il token di ordinamento letterale dateUpdated, che non è incluso nell&#39;elenco degli oggetti autorizzati. |
| dateCreated / -dateCreated | Pubblicato; rifiutato quando jobAid è incluso in loTypes | Non incluso nei valori consentiti per l&#39;ordinamento degli amministratori |
| dueDate | Richiede un sottoinsieme learnerState esplicito di enrolled/started/completed | Viene visualizzato nel riferimento API ma non è supportato per gli amministratori; la risposta riporta SORT\_FIELD\_NOT\_SUPPORTED nei relativi metadati e pertanto non è un ordine di scadenza per gli amministratori utilizzabile |
| dateEnrolled / -dateEnrolled | Richiede un sottoinsieme learnerState esplicito di enrolled/started/completed | Non incluso nei valori consentiti per l&#39;ordinamento degli amministratori |
| efficacia | Pubblicato | Pubblicato |
| valutazione/valutazione | Pubblicato | Pubblicato |
| -recommendationScore | Solo per gli Allievi; sono richiesti dati/funzionalità consigliati pertinenti | Non pubblicato |

Non aggiungere un segno meno a ogni ordinamento in base alla convenzione: **-dueDate** e **-effective** non sono elencati. Per gli ordinamenti dueDate o data di iscrizione, l’omissione di learnerState non è sufficiente; il set di stati implicito include notenrolled ed è in grado di attivare ERRATO\_FIELD\_VALUE. Utilizzare filter.learnerState=enrolled,started,completed. Un valore di ordinamento non compreso nell&#39;elenco consentito restituisce FIELD\_TYPE\_ERRATO.

### Avvertenze di filtraggio specifiche del ruolo

- La ricerca degli allievi rispetta la visibilità degli allievi. Non espone tutto il contenuto dell’account solo perché è stato fornito filter.catalogIds o ids.
- I filtri orientati agli Allievi sono **ignorati, non rifiutati**, nelle richieste di elenchi di oggetti di apprendimento degli Amministratori. Per un token amministratore, `filter.tagName`, `filter.skillName`, `filter.learnerState`, `filter.cityName`, `filter.priceRange`, `filter.duration.range`, `filter.loFormat` e `language` non restringono il risultato, pertanto un&#39;esportazione che dipende da essi viene ripristinata senza essere filtrata con HTTP 200. Solo i parametri dell&#39;amministratore nella tabella dei ruoli, ad esempio `filter.loTypes`, `filter.catalogIds`, `ids`, `sort` e paging, hanno effetto. Applica gli altri filtri ai record restituiti nell’applicazione. Alcuni valori non validi sono ancora stati rifiutati con HTTP 400 anche se il filtro non ha alcun effetto: un `filter.learnerState`, `filter.loFormat` o `filter.price` non valido (titolo `Field Type incorrect`) e un `filter.duration.range` non valido (messaggio &quot;Intervallo non valido&quot;). Un valore `filter.tagName`, `filter.skillName`, `filter.cityName`, `filter.priceRange` o `language` non valido è stato accettato e ignorato.
- **Importante:** non fare affidamento su `sortLanguage`, `filter.creationDate.range`, `filter.excludeAdaptiveLps` o `filter.alternateCompleteLo.mode` / `filter.alternateCompleteLo.exclude` per restringere i risultati dell&#39;elenco degli oggetti di apprendimento dell&#39;amministratore. Utilizza i filtri amministratore supportati o filtra i risultati autorizzati nell’applicazione. Rimuovere queste opzioni dalle richieste degli amministratori quando non sono necessarie, perché i valori non validi (ad esempio un formato non valido `filter.creationDate.range` o più di quattro valori `sortLanguage`) vengono comunque rifiutati con HTTP 400 anche se l&#39;opzione non ha alcun effetto.
- filter.ignoreEnhancedLP è impostato su true per impostazione predefinita e si applica a entrambi i ruoli. Per richiedere programmi di apprendimento avanzati, invia filter.loTypes=learningProgram e filter.ignoreEnhancedLP=false. Questa operazione non prevale comunque sulle autorizzazioni dell’account o sulla disponibilità delle funzionalità.
- filter.ignoreHigherOrderLOEnrollment è un controllo di ricerca degli Allievi per i corsi costitutivi. Se i corsi incorporati in un oggetto di apprendimento del programma di apprendimento principale o in un oggetto di apprendimento di certificazione risultano mancanti, esamina sia la situazione di iscrizione principale che questa impostazione; non considerarli come un’autorizzazione di accesso.
- filter.bookmarks=true seleziona un percorso di segnalibro personale separato e non è limitato a un ruolo. Non combinarlo con altri filtri. L’API rifiuta le combinazioni con catalogo, learnerState, abilità, tag, lingua, ID, durata, prezzo, tipo di distribuzione, programma di apprendimento principale o iscrizione alla certificazione e filtri di esclusione adattiva (`INCORRECT_FIELD_VALUE`). Altri parametri, ad esempio `filter.loTypes`, `sort` e `filter.ignoreEnhancedLP`, vengono ignorati in modalità invisibile anziché rifiutati. Il cursore su questo percorso è un numero e una pagina può essere breve o vuota, quindi continuare finché non viene restituito alcun cursore. La parola page\_offset della descrizione pubblica è generica; questa operazione pubblica page\[cursor].
- id seleziona un percorso di ricerca diretta. Non è un modo per chiedere un’intersezione di ricerca filtrata; vengono ignorati diversi filtri di ricerca/percorsi di ordinamento. Recupera un massimo di 10 ID noti, quindi controlla gli ID e gli errori restituiti. Non presumere che l&#39;ordine di risposta sia uguale all&#39;ordine di input. Per un Allievo, gli ID sconosciuti o non corretti vengono automaticamente esclusi dal risultato anziché essere segnalati. Per un Amministratore, l’ID non viene verificato in base alla visibilità dell’Allievo e non viene restituito alcun cursore.
- Nessun parametro di query/q di testo libero in questa operazione. Utilizza l’API di ricerca documentata separatamente quando è necessaria una ricerca full-text; i filtri POST /learningObjects/query sono basati sui campi documentati e non sono ricerche in formato testo libero.

### Sintassi dei filtri e dipendenze

| Famiglia di filtri | Interpretazione corretta | Errore comune |
| --- | --- | --- |
| filter.loTypes | corso, programma di apprendimento, certificazione, risorsa formativa; corso predefinito | Presupponendo che tutti e quattro vengano restituiti per impostazione predefinita o utilizzando learningPath |
| filter.learnerState | enrolled, started, completed, notenrolled | Utilizzo di testo dell&#39;interfaccia utente, ad esempio In corso o Non registrato |
| filter.duration.range | Matrice/elenco di intervalli numerici, ad esempio 0-200,300-1200; la durata LO è descritta in secondi. Un limite negativo diventa 0 e i limiti invertiti vengono scambiati; un valore non numerico restituisce BAD\_REQUEST &quot;Intervallo non valido&quot; | Il superamento di marche temporali o il trattamento della durata a muro della sessione in tempo reale sono identici alla durata a ritmo personalizzato |
| filter.priceRange | Ortografia esatta dei parametri; intervalli numerici | Utilizzo del formato errato filter.price.range |
| filter.price | gratuito o a pagamento | Trattamento di un oggetto a pagamento visibile come acquistato o automaticamente registrabile |
| filter.loFormat | Attività, Misto, Aula, Autonomo, Aula virtuale | Presupponendo che i valori loFormat di output siano i valori consentiti di input pubblicati |
| filter.skillName / filter.tagName | Nomi configurati esatti | Passaggio di ID abilità in cui sono richiesti i nomi |
| filter.skill.level | Valori dei livelli configurati | L’assunzione di un numero di livello identifica un livello di abilità globale |
| filter.cityName | Valori città conto validi | Inventare una città; i valori sconosciuti vengono rifiutati |
| filter.lo.locationId | Valori della gerarchia delle impostazioni internazionali dell&#39;account: paese, paese\|stato, paese\|stato\|città | Passaggio di un nome di classe o creazione di un ID di posizione numerico. Individuare i valori tramite /data/filters?type=structLocations |
| filter.announGroups | ID gruppo di annunci disponibili per questo Allievo | Trattarlo come un filtro su qualsiasi gruppo di utenti dell&#39;account arbitrario |
| lingua | Lingue considerate dalla ricerca degli allievi, ad esempio en, fr | Presumendo che traduca i metadati o modifichi l’autorizzazione |
| sortLanguage | Preferenza di ordinamento della lingua, al massimo 4; esempio fr-FR. Un valore non supportato è stato rifiutato | Confonderla con stringhe localizzate della lingua dei metadati come fr\_FR o presupponendo che crei traduzioni |
| filter.creationDate.range | Esattamente due marche temporali ISO 8601 in un intervallo | Più di due valori, timestamp non validi, limiti invertiti o utilizzo come filtro modificato da |
| filter.jobAidType | AI\_COACH; significativo per le query jobAid | Previsione di domande sul corso che si trasformeranno in risorse formative basate su intelligenza artificiale |
| filter.alternateCompleteLo.mode | unione o intersezione di risultati di completamento alternativo con risultati normali | Considera questa operazione come una modifica di completamento |
| filter.alternateCompleteLo.exclude | Viene pubblicata solo la modalità Completato. È necessario impostare anche la modalità | Esclusione fornitura senza modalità |

Utilizzare limiti di intervallo ben formati e non negativi e convalidarli localmente. Alcuni valori non corretti vengono rifiutati, mentre alcuni valori di filtro possono essere normalizzati o non applicati a seconda del ruolo o percorso. HTTP 200 da solo non dimostra che un filtro errato/non supportato ha vincolato i dati come previsto.

### Esempi per gli Allievi

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.catalogIds=123&filter.loTypes=course,learningProgram,certification,jobAid&filter.ignoreEnhancedLP=false&page[limit]=10&include=instances,skills.skillLevel.skill&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&filter.learnerState=enrolled,started,completed&sort=dueDate&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.bookmarks=true&page[limit]=10&include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Per leggere l’iscrizione personale di un Allievo a un corso elencato, utilizza `include=enrollment` nella richiesta di dettagli dell’oggetto di apprendimento (endpoint 4).

### Esempi per gli amministratori

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.catalogIds=123&filter.loTypes=course,learningProgram,certification,jobAid&filter.ignoreEnhancedLP=false&sort=-date&page[limit]=10
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?ids=course:77341,learningProgram:9102&include=instances
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Una richiesta di amministrazione non è un controllo della disponibilità specifico dell’Allievo e non restituisce la relazione di iscrizione solo per l’Allievo. Per tale domanda, utilizza il contesto dell’Allievo pertinente o un’operazione amministrativa di iscrizione/reporting documentata separatamente.

### Risposta e risultati vuoti

Ogni elemento di elenco utilizza la struttura LO nella sezione 5. Le risorse incluse vengono unite in join per tipo e ID. I risultati dell’Allievo possono includere un conteggio; non si supponga che ogni elenco amministrativo includa un conteggio identico o che sia sempre uguale a data.length. Una pagina vuota riuscita può indicare che non esiste contenuto accessibile corrispondente, né un token errato.

### Errori tipici

Valori consentiti errati, ID non validi, troppi ID, impaginazione non valida/negativa, errori di inclusione percorso, percorsi loResources obsoleti/inaccessibili, filtri città/annuncio non validi, segnalibri incompatibili, più di quattro linguaggi di ordinamento, intervalli di date non validi, ordinamento in base alla data di scadenza/iscrizione senza un learnerState appropriato e ordinamento in base alla data di creazione della risorsa formativa non supportato. Consulta la tabella degli errori e gli esempi di richieste errate nella sezione 14.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedi all’Amministratore di selezionare Cataloghi > Contenuto e condivisione.
3. Chiedere all&#39;Autore di confermare la pubblicazione, la disponibilità dell&#39;istanza, i tag/abilità e le voci della lingua richieste.

## Endpoint 4: Ottieni una definizione LO e risorse correlate selezionate

**GET /learningObjects/{id}**

**Scopo:** una definizione LO e risorse correlate selezionate. **Ruoli:** Allievo:read e Amministratore:read. Questa guida descrive queste due autorizzazioni. Gli altri ambiti ruolo visualizzati nella definizione API non sono trattati in questa sezione e non indicano che tali ruoli possano chiamare le altre sei operazioni.

| Parametro | Posizione | Necessario | Significato |
| --- | --- | --- | --- |
| id | Tracciato | Sì | ID LO pubblico, ad esempio corso:77341 |
| includere | Richiesta | No | Percorsi di relazione LO validi per il ruolo effettivo |

Per questa operazione non vengono pubblicati filtri elenco, ordinamento o impaginazione. Una lettura dettagliata non può essere convertita in una lettura amministratore specifica dell’Allievo aggiungendo userId.

### Esempio di Allievo

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances,instances.badge,skills.skillLevel.skill,enrollment,prerequisiteLOs
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Esempio di amministratore

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances,instances.badge,skills.skillLevel.skill,prerequisiteLOs
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

L’accesso degli Allievi viene controllato per verificarne la visibilità. Un oggetto di apprendimento invisibile può essere segnalato come OBJECT\_DOCUMENT\_EXIST anziché indicare se esiste un record nascosto. Le letture per amministratori funzionano ancora all’interno dell’account autorizzato, non tra account, e non ottengono campi solo per gli Allievi semplicemente includendoli.

Utilizzare questa operazione per caricare una pagina di dettaglio selezionata dopo l&#39;elenco, anziché emettere una chiamata di dettaglio per ogni scheda elenco. Per ispezionare i distintivi configurati, segui instance.badge; per ispezionare i **distintivi ottenuti**, utilizza gli endpoint userBadge esterni a questa famiglia.

### Errori tipici

ID numerico non valido, prefisso/maiuscole/minuscole errato, ID LO non valido, percorso di inclusione non valido, inclusione eccessiva, account/area geografica errati, LO sconosciuto o inaccessibile e ruolo/ambito insufficiente. Gli errori di LO mancanti/invisibili in genere utilizzano HTTP 400 con OBJECT\_DOESNT\_EXIST, non un REST-style 404. Vedere paragrafo 14 per l’avvertenza sulla struttura di risposta all’errore.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedi all’Amministratore di confermare l’accesso dell’Allievo al catalogo o al contenuto previsto.
3. Chiedere all’Autore di controllare la pubblicazione, il ciclo di vita e il corso o l’istanza del programma di apprendimento selezionati.

## Endpoint 5: Recupero degli oggetti di apprendimento correlati per l’Allievo autenticato

**GET /learningObjects/{id}/relatedLOs**

**Scopo:** recuperare gli oggetti di apprendimento correlati per l’Allievo autenticato. **Solo ambito:** Allievo:read. **Amministratore:** non supportato nel riferimento API Swagger. **Restituisce:** elenco LO, incluse facoltativamente le risorse e il meta.count.

### Parametri

| Parametro | Tipo | Obbligatorio/predefinito | Ruolo | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `include` | stringa | Facoltativo | Allievo | Ulteriori risorse correlate da restituire con ogni oggetto di apprendimento |
| `limit` | numero intero | Facoltativo; `5` | Allievo | Limite superiore del numero di oggetti di apprendimento correlati che verranno restituiti |
| `id` | stringa | Necessario | Allievo | ID dell’oggetto di apprendimento per il quale vengono richiesti i dati, soggetto alle autorizzazioni dell’Allievo |
| `type` | stringa | Facoltativo; `"recommendations"` | Allievo | Tipo di LO correlati da recuperare. `recommendations` restituisce gli oggetti di apprendimento consigliati, mentre `learningPrograms` restituisce i programmi di apprendimento correlati. Consentito: `recommendations`, `learningPrograms`, `sourceAlternateLOs` |

### Modalità di relazione

| testo | Significato | Dipendenze/avvertenze |
| --- | --- | --- |
| consigli | Oggetti di apprendimento correlati consigliati; impostazione predefinita | I dati dei suggerimenti devono esistere. I candidati sono oggetti di apprendimento visibili per l’Allievo che sono aperti per l’iscrizione; i corsi già contenuti in un programma di apprendimento o in una certificazione di origine e i programmi di apprendimento incorporati in un altro vengono rimossi |
| programmi di apprendimento | Programmi di apprendimento correlati | Dipende dalle relazioni configurate effettive e dalla visibilità dell’Allievo; non è sinonimo di contenuto consigliato |
| sourceAlternateLOs | Gli LO alternativi di origine visibili che possono completare l’LO di destinazione | Sono accettati solo gli obiettivi dei corsi e dei programmi di apprendimento. Deve esistere una configurazione di completamento alternativo. Sono considerate al massimo 50 alternative visibili |

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedi all’Amministratore di confermare la visibilità dell’Allievo e la relativa funzione di raccomandazione.
3. Chiedi all’Autore di controllare gli elementi pubblicati, le assegnazioni di abilità/tag e il programma di apprendimento applicabile o una configurazione di completamento alternativa.

### Esempi

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=recommendations&limit=5&include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=learningPrograms&limit=5
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=sourceAlternateLOs&limit=5
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Conteggi, limiti e risultati vuoti

- **limit**, not page\[limit], controlla il risultato top-N. Il valore predefinito è 5.
- L’API limita i suggerimenti e i risultati dei programmi di apprendimento a 10 anche se è richiesto un limite più elevato. Nessuna sequenza di richieste di offset/cursore pubblicata per questa operazione.
- sourceAlternateLOs considera un massimo di 50 alternative visibili e non è regolato dallo stesso limite di 10 risultati incondizionati. Questa guida non stabilisce un massimo portatile più grande. Utilizza un piccolo limite positivo e conferma la distribuzione di destinazione se è richiesto un elenco alternativo più ampio.
- meta.count viene calcolato prima che il risultato venga tagliato al limite; può superare data.length. Per le alternative sorgente non è la prova di un conteggio completo a livello di account.
- Nessun candidato correlato o nessun candidato visibile può produrre un elenco vuoto con conteggio 0. Non si tratta di un errore di autenticazione di per sé. `limit=0` restituisce un elenco di dati vuoto mentre `meta.count` segnala ancora il numero di candidati.
- Gli elementi restituiti richiedono comunque controlli di istanza/iscrizione personalizzati. Un consiglio non è un&#39;iscrizione, un prerequisito completato o un diritto di acquisto.
- Gli oggetti di apprendimento alternativi di origine non corrispondono a **alternateCompletions**, che descrive l’effettiva relazione di completamento alternativo di un Allievo in un oggetto di apprendimento.

### Richieste non valide

Gli ID LO non validi, i valori di tipo sconosciuti, un ID di origine non valido, i percorsi di inclusione non validi e una destinazione certification/jobAid non supportata con type=sourceAlternateLOs possono non riuscire. L’errore di destinazione alternativa utilizza BAD\_REQUEST e spiega che le alternative sono supportate solo per corsi e programmi di apprendimento. Un ID LO di origine sconosciuto restituisce HTTP 400 &quot;LoId non valido&quot; per type=recommendations. Utilizzare limiti interi positivi; un limite negativo restituisce un HTTP 400 generico se esistono candidati e non è un metodo supportato per richiedere tutti i risultati. Un token di amministrazione non viene accettato semplicemente perché il suo proprietario ha anche un ruolo di Allievo nell’interfaccia utente.

## Endpoint 6: GET /learningObjects/isMemberOfVisibleCatalogs

**Scopo:** per un batch di **ID corso** pubblici, segnalare se ogni corso è un membro di un catalogo visibile all’Allievo autenticato, direttamente in un catalogo abilitato condiviso o tramite il catalogo predefinito dell’account.

**Solo ambito:** Allievo:read. **Amministratore:** non supportato. **Si tratta solo di un&#39;iscrizione, non di un&#39;autorizzazione LO completa o di una verifica dell&#39;iscrizione.**

| Parametro | Posizione | Tipo | Necessario | Regole |
| --- | --- | --- | --- | --- |
| id | Richiesta | ID corso pubblico separati da virgole | Sì | Non vuoto; al massimo 10 ID inviati; ognuno deve avere un corso valido: `<id>` |

Non vengono pubblicati include, sort, pagination, body o userId di destinazione.

### Richiesta

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/isMemberOfVisibleCatalogs?ids=course:77341,course:77342
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Risposta: una mappa diretta

```json
{
  "course:77341": true,
  "course:77342": false
}
```

Questa non è una risorsa di catalogo, una risorsa LO o una matrice di dati. L&#39;ordine delle chiavi non ha alcun significato.

### Interpretazione esatta

- Ogni ID di corso richiesto ben formato univoco viene mantenuto come chiave di risultato; i duplicati vengono compressi in una chiave.
- Un ID di formato valido che non è un membro, non è stato trovato o appartiene a un altro account mappa a **false**. L’API restituisce false quando non viene trovata alcuna appartenenza, anziché eliminare la chiave o restituire null.
- Questa ambiguità intenzionale indica che false è **una prova che il corso non esiste a livello globale**.
- true non dimostra che il corso è pubblicato, attualmente registrabile, con iscrizione autonoma, pagato, ha postazioni, ha una scadenza di iscrizione aperta, soddisfa i prerequisiti o può essere avviato da questo allievo.
- Non si tratta di un’API di visibilità generale in batch per learningProgram, certification o risorsa formativa. Tali prefissi vengono rifiutati anche se altri endpoint LO li supportano.

### Ordine di convalida e richieste non valide comuni

1. L&#39;ID mancante viene rifiutato come errore del parametro obbligatorio. id= rifiutato in modo esplicito come input non valido/vuoto.
2. L’API rimuove i valori duplicati prima di controllare il formato e il tipo di ogni ID. I token in formato non valido o i prefissi estranei al corso vengono rifiutati prima della convalida delle dimensioni in batch.
3. Il limite dell’ID conta gli ID separati da virgole inviati. Mantenere l&#39;**elenco inviato** uguale o inferiore a 10, inclusi i duplicati; non fare affidamento sulla deduplicazione per aggirare il limite.
4. Solo in questo caso l’appartenenza al catalogo viene risolta nell’account del chiamante e nel contesto dell’Allievo.

| Richiesta errata | Perché è sbagliato |
| --- | --- |
| ?ids=\[&quot;course:77341&quot;,&quot;course:77342&quot;] | La sintassi della matrice JSON non è il formato dell’elenco di query; parentesi graffe/virgolette diventano token in formato non valido |
| ?ids=77341 | Prefisso del corso pubblico mancante |
| ?ids=learningProgram:9102 | Famiglia di oggetti di apprendimento valida altrove, ma non supportata da questo endpoint solo del corso |
| ?ids=corso:77341,,corso:77342 | Token vuoto/non valido; non generare virgole doppie |
| Più di 10 valori inviati | Estremità batch, anche in presenza di duplicati |
| Add userId=someoneElse | Nessun parametro utente di destinazione pubblicato. L’Allievo autenticato resta inalterato. |

Utilizza un generatore di URL/query e unisci gli ID convalidati con virgole. Considera un intero 400 della richiesta come un errore di input, non come una mappa in cui tutti i corsi devono essere contrassegnati come falsi. Non sostituire mai una chiamata non riuscita con una falsa mappa generata.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedi all’Amministratore di confermare l’iscrizione al catalogo, lo stato abilitato, la condivisione e la route predefinita del catalogo per l’Allievo.
3. Conferma l’identità del corso; l’iscrizione non garantisce la disponibilità della pubblicazione o dell’iscrizione.

## Endpoint 7: POST /learningObjects/query

**Scopo:** eseguire una query LO di sola lettura degli Allievi con filtri in un corpo JSON. È utile per i filtri complessi e i payload che sono scomodi o troppo lunghi per un URL di GET. Restituisce la stessa famiglia di risorse LO dell’elenco di GET degli allievi, non una risorsa appena creata.

**Solo ambito:** Allievo:read. **Amministratore:** non supportato. Per le query di amministrazione supportate, utilizza GET /learningObjects e il set di parametri admin. Non inviare un token di amministratore a questa operazione e prevedi un’esportazione amministratore.

### Parametri URL e campi corpo

| Dove | Nomi | Regola |
| --- | --- | --- |
| Query URL | include, page\[cursor], page\[limit], sort | Inserire questi controlli nell&#39;URL. I valori nell’URL sostituiscono eventuali valori corrispondenti nel corpo |
| Corpo JSON | Tasti filtro punteggiati piatti, id, lingua, sortLanguage, filtri complessi supportati | Utilizza matrici/booleane/oggetti JSON effettivi, non stringhe separate da virgole a meno che il campo stesso non sia una stringa |
| Intestazioni | Autorizzazione, Accettazione, Content-Type | Utilizzare il tipo di supporto di cui alla Sezione 4 |

**Il corpo è un oggetto JSON flat, non una struttura di risposta dati/tipo/attributi JSON:API.** Una proprietà denominata filter.catalogIds è una chiave letterale; non trasformarla in un oggetto filtro nidificato.

Il corpo è facoltativo nell’API; nessun filtro indica i valori predefiniti, incluso corso come tipo di LO predefinito. Non dipende dal rifiuto di chiavi del corpo sconosciute. Un campo errato o un corpo con wrapping errato può non riuscire ad applicare in modalità invisibile i filtri desiderati in alcune distribuzioni.

Invia la query dell’oggetto di apprendimento come oggetto JSON semplice, come illustrato nell’esempio. Inserisci `include`, `sort`, `page[cursor]` e `page[limit]` nell&#39;URL. Non utilizzare un wrapper `data.attributes` o un campo corpo denominato `pageLimit` per controllare la query.

### Campi filtro principale

I filtri per il GET di Allievi condivisi mantengono i significati e i vincoli descritti nella Sezione 9. I moduli JSON principali sono:

| Corpo del tasto | Tipo JSON | Valori/regole |
| --- | --- | --- |
| filter.loTypes | Matrice di stringhe | corso, programma di apprendimento, certificazione, risorsa formativa; per impostazione predefinita viene utilizzato il corso |
| filter.catalogIds | Matrice di stringhe | ID catalogo nell’account o nel contesto dell’Allievo |
| filter.learnerState | Matrice di stringhe | enrolled, started, completed, notenrolled |
| filter.bookmarks | Booleano | true seleziona il percorso dei segnalibri separati; non combinare con altri filtri |
| filter.cityName | Matrice di stringhe | Nomi città conto validi |
| filter.lo.locationId | Matrice di stringhe | Valori posizione gerarchica da StructuredLocations |
| filter.announGroups | Matrice di stringhe | ID gruppo di annunci disponibili per questo Allievo |
| filter.skillName | Matrice di stringhe | Nomi delle abilità configurati con esattezza |
| filter.skill.level | Matrice di stringhe | Livelli di abilità, ad esempio \[&quot;2&quot;] |
| filter.tagName | Matrice di stringhe | Nomi esatti dei tag configurati |
| lingua | Matrice di stringhe | Valori per la lingua di ricerca, ad esempio \[&quot;en&quot;,&quot;fr&quot;] |
| id | Matrice di stringhe | Al massimo 10 ID LO pubblici; ricerca diretta anziché un’intersezione di ricerca arbitraria |
| filter.duration.range | Matrice di stringhe | Intervalli di durata numerici, ad esempio \[&quot;0-200&quot;,&quot;300-1200&quot;] |
| filter.priceRange | Matrice di stringhe | Fasce di prezzo numeriche, ad esempio \[&quot;0-200&quot;] |
| filter.price | Stringa | gratuito o a pagamento |
| filter.loFormat | Matrice di stringhe | Attività, Misto, Aula, Autonomo, Aula virtuale |
| filter.jobAidType | Stringa | AI\_COACH; significativo per jobAid |
| filter.ignoreHigherOrderLOEnrollment | Booleano | Controlla se i corsi all’interno di un programma di apprendimento principale o di una certificazione vengono visualizzati nella ricerca degli Allievi |
| filter.ignoreEnhancedLP | Booleano | Impostazione predefinita: true; false per includere programmi di apprendimento avanzati |
| filter.excludeAdaptiveLps | Booleano | Esclusione di programmi di apprendimento adattativi nella ricerca degli Allievi supportata |
| filter.excludeIgnoredRecommendations | Booleano | Escludi gli LO di raccomandazione ignorati dall’Allievo |
| filter.creationDate.range | Matrice di esattamente due stringhe di marca temporale | Inizio/fine secondo ISO 8601; si tratta dell&#39;ora di creazione, non di un checkpoint incrementale con data di modifica |
| sortLanguage | Matrice di stringhe | Al massimo quattro valori di ordinamento della lingua |
| filter.alternateCompleteLo.mode | Stringa | unione o intersezione |
| filter.alternateCompleteLo.exclude | Stringa | solo completato; richiede la modalità |

### Filtri e dipendenze complessi

| Corpo del tasto | Forma | Regole/avvertenze |
| --- | --- | --- |
| filter.authors | Matrice di oggetti con authorId e authorType | Utilizzare Interni o Esterni. Invia oggetti autore, non un elenco di stringhe. L’API rifiuta la combinazione di autori interni ed esterni in una richiesta (ERRATO\_FILTER) |
| filter.recommendationProducts | Matrice di oggetti prodotto | L&#39;esempio pubblico utilizza il nome e i livelli; richiede criteri configurati validi |
| filter.recommendationRoles | Matrice di oggetti ruolo | L&#39;esempio pubblico utilizza il nome e i livelli; richiede criteri configurati validi |
| filter.advanced.catalogLabel | Matrice di matrici di identificatori di valori con etichetta di catalogo | OR all&#39;interno di una riga, AND tra righe; le etichette devono esistere ed essere in uso |
| filter.advanced.tagName | Matrice di matrici di stringhe di tag esatte | OPPURE all&#39;interno di una riga E tra righe |
| filter.availability | Matrice di stringhe | seatAvailable e/o waitlistAvailable; al massimo due valori. La disponibilità non è una sede riservata o una transazione di iscrizione |
| filter.session.range | Matrice di stringhe | Ogni valore unisce un’ora di inizio e un’ora di fine con un carattere di sottolineatura (startTime_endTime), entrambi in ISO 8601. La fine deve essere successiva all&#39;inizio, l&#39;inizio non deve essere passato e i due possono essere distanti al massimo 365 giorni; in caso contrario la richiesta restituisce BAD\_REQUEST. Confermare il formato esatto della marca temporale in un account di prova prima di fare affidamento su di esso. |

La convalida avanzata di tag/etichette consente al massimo **10 righe AND** e **20 valori OR in qualsiasi riga**. Utilizzare righe non vuote; la matrice esterna raggruppa le condizioni, non i cataloghi. Ad esempio, \[\[A,B],\[C,D]] indica **(A O B) E (C O D)**.

Non utilizzare `filter.effectiveModifiedDate.fromDate` e `filter.effectiveModifiedDate.toDate` come scelta rapida da tastiera di sincronizzazione Allievo. Vengono accettati ma non applicati alle query degli Allievi, pertanto non recuperano solo i record modificati. Usa una nuova scansione o un flusso di lavoro di sincronizzazione supportato separatamente.

Utilizzare solo i parametri descritti per l&#39;endpoint e il ruolo. Verifica il riferimento all’API Swagger o contatta il supporto Adobe Learning Manager prima di utilizzare un filtro il cui formato non è specificato.

### Trova corsi

Inizia con questa richiesta nella visualizzazione **Allievo** del [riferimento API Swagger regionale](#test-in-the-swagger-api-reference). Autorizza come Allievo registrato. Immetti `page[limit]` e `sort` nei campi della query, quindi incolla solo il codice JSON nel campo del corpo. Per questa prima query non è richiesto alcun ID catalogo, tag o altro valore specifico dell’account.

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/query?page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Corpo della richiesta di esempio (JSON)**

```json
{
  "filter.loTypes": [
    "course"
  ]
}
```

La risposta elenca i corsi disponibili per tale Allievo. Un elenco vuoto indica che non vi sono corsi corrispondenti o disponibili per l’Allievo. Per verificare una query filtrata, aggiungi `"filter.catalogIds": ["123"]` allo stesso oggetto JSON e sostituisci `123` con un ID restituito da `GET /catalogs` per lo stesso Allievo.

### Tag avanzati E/O

Per gli altri esempi, utilizza lo stesso endpoint POST e lo stesso accesso Allievo. Incolla un corpo JSON alla volta. Sostituisci i tag di esempio, gli ID etichetta e gli ID autore con valori dello stesso account.

```json
{
  "filter.loTypes": ["course"],
  "filter.advanced.tagName": [
    ["Security", "Privacy"],
    ["Foundation", "Intermediate"]
  ]
}
```

In questo modo viene richiesto un corso corrispondente (Sicurezza O Privacy) E (Base O Intermedio), in base alla visibilità dell’Allievo. Non crea tag né modifica il corso.

### Etichette avanzate del catalogo

```json
{
  "filter.loTypes": ["course", "learningProgram"],
  "filter.ignoreEnhancedLP": false,
  "filter.advanced.catalogLabel": [
    ["catalogLabel:1934_3990", "catalogLabel:1934_3991"],
    ["catalogLabel:1934_3992"]
  ]
}
```

Gli identificatori di etichette precedenti illustrano il formato nell’esempio pubblico, non gli ID esistenti nel tuo account. Scopri i valori validi e assicurati che le etichette del catalogo siano configurate e in uso. Una query con etichetta può avere esito negativo anche quando l’Allievo può altrimenti recuperare il corso.

### Esempi di creazione e disponibilità

Per filtrare in base all&#39;autore, utilizzare gli ID autore effettivi e i corrispondenti `authorType`. Mantieni tutti gli autori in una richiesta dello stesso tipo.

```json
{
  "filter.loTypes": ["course"],
  "filter.authors": [
    {"authorId": "123", "authorType": "Internal"},
    {"authorId": "124", "authorType": "Internal"}
  ]
}
```

```json
{
  "filter.loTypes": ["course"],
  "filter.loFormat": ["Classroom", "Virtual Classroom"],
  "filter.availability": ["seatAvailable", "waitlistAvailable"]
}
```

Utilizzare l&#39;esempio di disponibilità in modo autonomo. Chiedi all’Amministratore o all’Autore di confermare che l’Allievo può accedere a un corso in aula o in aula virtuale con posti a sedere o lista d’attesa. Una richiesta valida non può restituire corrispondenze.

### Paginazione di una query POST

Mantieni il corpo del filtro originale per ogni pagina e mantieni le stesse impostazioni di ordinamento/inclusione. Estrarre il cursore dal collegamento successivo della risposta e ricreare l&#39;URL POST con tale cursore. Non seguire un link come GET e perdere accidentalmente il corpo.

Quando si memorizzano i risultati, associare i record in base al tipo e all&#39;ID, controllare gli errori di risposta ed evitare di memorizzare due volte lo stesso record. Ricontrollare un set di dati modificato in base alle esigenze; la paginazione non fornisce uno snapshot permanente né garantisce che ogni record venga visualizzato esattamente una volta.

### Errori tipici

Ruolo/ambito errato, formato JSON errato, forma del corpo errata, tipi di valore JSON errati, tipi di LO/stati/valori consentiti di prezzo/consegna non validi, batch di ID eccessivi, errori di percorso di inclusione, percorsi di risorse obsoleti, filtri per città/annuncio non validi, tipi di autore misti, accesso alle etichette non disponibile, espressioni AND/OR di dimensioni eccessive, troppi linguaggi di ordinamento, intervalli di date/sessioni non validi, valori di disponibilità non validi e filtri per segnalibri non compatibili.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedere all&#39;amministratore di controllare l&#39;accesso al catalogo, le etichette, i percorsi e i gruppi di annunci utilizzati dalla query.
3. Chiedere all’Autore di confermare i tag, le abilità, la pubblicazione e le impostazioni della lingua per il contenuto desiderato.

## Risoluzione degli errori

Controllare lo stato HTTP e le informazioni sull&#39;errore restituite con la richiesta. Una risposta di errore contiene lo stato HTTP, un messaggio `title` e un messaggio `source.info` con i dettagli. Un campo `code` viene restituito solo quando il titolo è `Object doesn't exist` e alcune risposte aggiungono dettagli `meta` o `errors`. Associa lo stato e `title` ai passaggi seguenti.

Gli errori di convalida delle richieste utilizzano normalmente HTTP 400 e i controlli del ruolo API utilizzano HTTP 401. Gli errori del servizio possono restituire altri stati, tra cui HTTP 503; non classificare ogni 5xx come risposta solo gateway. Inspect specifica lo stato HTTP effettivo e i campi degli errori disponibili.

>[!IMPORTANT]
>
>Correggere gli errori di convalida identificabili prima di riprovare. Un HTTP 400 generico non identifica di per sé la causa; ispezionare il messaggio e la configurazione di destinazione invece di presumere che ogni errore sia permanente.

### Problema di accesso o token di accesso (HTTP 401; titolo `Unauthorized Access` o `Execution Error`)

1. Verificare che la richiesta includa `Authorization: Bearer <access-token>` e che il token appartenga all&#39;account regionale corretto. Aggiorna un token scaduto tramite il flusso OAuth supportato.
2. Chiedi all&#39;**Amministratore dell&#39;integrazione** di aprire **Applicazioni**, selezionare l&#39;applicazione e verificare le relative autorizzazioni di Allievo o Amministratore. Chiedere all&#39;**amministratore** di confermare che la persona che autorizza l&#39;applicazione abbia il ruolo richiesto e un account attivo.
3. Chiamare `GET /user` con il token per confermare l&#39;utente connesso prima di ripetere la richiesta originale. L’Autore non deve modificare il contenuto del corso per risolvere un problema relativo al token.

### L&#39;applicazione non è autorizzata a utilizzare questa operazione (HTTP 401 o HTTP 403)

1. Controllare la tabella delle autorizzazioni dell&#39;endpoint. Un token Allievo non diventa un token amministratore quando si modifica un ID utente nell’URL. Un token le cui autorizzazioni non corrispondono al ruolo richiesto dall&#39;endpoint viene rifiutato con HTTP 401.
2. Chiedere all&#39;**Amministratore di integrazione** di controllare le autorizzazioni dell&#39;applicazione in **Applicazioni**. Chiedere all&#39;amministratore **di confermare il ruolo utente previsto in** Utenti **e l&#39;accesso approvato per questa integrazione.**
3. Utilizzare un&#39;operazione supportata per il ruolo. Non concedere agli Allievi un accesso più ampio o modificare la condivisione del catalogo semplicemente per aggirare una restrizione degli endpoint.

### Record non disponibile (HTTP 400; titolo `Object doesn't exist`)

1. Controllare l’host e l’account regionali, quindi copiare l’ID da una risposta a un elenco autorizzato. Utilizzare l&#39;ID completo e il tipo di risorsa corretto. Un record mancante o nascosto restituisce HTTP 400 anziché 404.
2. Chiedi all&#39;**Amministratore** di confermare che l&#39;utente o l&#39;elemento esiste nell&#39;account e che l&#39;Allievo disponga dell&#39;accesso previsto. Per il contenuto del catalogo, controlla **Cataloghi > Contenuto**, lo stato del catalogo e **Condividi internamente** con il gruppo di utenti corretto.
3. Chiedere all&#39;**Autore** di confermare che il contenuto è pubblicato e che l&#39;istanza prevista è disponibile. Se il record viene eliminato, ritirato o non condiviso intenzionalmente con l’Allievo, utilizza il record disponibile appropriato anziché ritentare lo stesso ID.

### Informazioni obbligatorie mancanti (titoli `Data object missing`, `Field Missing`, `Missing Param` o `Missing Parameter`)

1. Confrontare la richiesta con l&#39;esempio di endpoint. Fornire i valori di query/percorso richiesti e, per `POST /learningObjects/query`, un corpo JSON semplice.
2. Per informazioni mancanti sul corso o sull&#39;istanza, chiedi all&#39;**Autore** o all&#39;**Amministratore** di confermare il contenuto e l&#39;istanza previsti.
3. Invia la richiesta corretta. La modifica di un&#39;impostazione dell&#39;interfaccia utente non è necessaria quando il problema è semplicemente un parametro o un campo del corpo omesso.

### Valore o tipo di dati non accettato (titoli `Field Type incorrect` o `Incorrect field value` o altro HTTP 400)

1. Controlla il nome del campo, le maiuscole, i valori consentiti e il tipo JSON nella tabella degli endpoint. Invia un numero come numero, un valore booleano come `true` o `false` e gli ID come stringhe.
2. Se il valore proviene dalla configurazione dell&#39;account, chiedere all&#39;**Amministratore** di confermare il nome del campo e le scelte consentite. Se si riferisce a un corso, un modulo, un’abilità o un’istanza, chiedi all’**Autore** di verificare che l’elemento sia configurato come previsto.
3. Recupera gli ID aggiornati tramite l’API di lettura appropriata e riprova una volta corretta la richiesta. Non modificare le impostazioni dell&#39;account non correlate per passare un valore non valido.

### Percorso informazioni correlate non disponibile (titolo `Model path doesn't exist`)

1. Rimuovere `include` e confermare che la chiamata di base ha esito positivo. Verificare che l&#39;endpoint e il ruolo supportino `include`.
2. Utilizza le relazioni di risposta e il modello nel riferimento API Swagger per aggiungere una relazione alla volta. Utilizzare solo nomi di relazione, non `data`, `included`, nomi di attributo o ID.
3. Se il percorso è valido ma un valore correlato è vuoto, chiedere all&#39;**Autore** di verificare l&#39;abilità, il badge, l&#39;istanza o l&#39;associazione di contenuto applicabile. Chiedi all&#39;amministratore **di controllare l&#39;accesso.** Una modifica della configurazione non può rendere valido un nome di relazione non supportato.

### Percorso di inclusione troppo lungo (titolo `Model path too long`)

1. Contare i nomi delle relazioni separate da punti in ogni percorso di inclusione separato da virgole. Mantieni ogni tracciato all&#39;interno di sette segmenti.
2. Dividi una richiesta lunga in una più piccola include e una chiamata di dettaglio supportata separatamente. Mantieni lo stesso account e le stesse autorizzazioni utente.
3. Non è necessaria alcuna modifica dell’interfaccia utente di Amministratore o Autore per la lunghezza del percorso. Confermare l&#39;accesso separatamente se la richiesta più breve non riesce ancora a recuperare l&#39;elemento correlato.

### Sono stati forniti troppi ID (titolo `Bad request. Check url, params and headers`; `source.info`: il numero massimo di ID che è possibile passare alla volta è 10)

1. Contare gli ID inviati, inclusi i duplicati. Mantieni ogni richiesta al massimo a 10 ID e utilizza il formato elenco esatto richiesto dall’endpoint.
2. Rimuovere voci vuote, parentesi quadre o virgolette da elenchi di query separati da virgole. Mantieni le matrici JSON effettive solo dove previste dal corpo della richiesta.
3. Suddividere le ricerche più grandi in batch. Nessuna impostazione Amministratore o Autore aumenta questo limite di richieste.

### La dimensione della pagina richiesta è troppo grande (titolo `Page limit exceeded`)

1. Imposta `page[limit]=10` e riprova. Qualsiasi richiesta con `include` è limitata a 10 record per pagina.
2. Durante la lettura delle pagine successive, mantieni gli stessi ruoli, filtri e valori di continuazione supportati. Controllare il riferimento all&#39;API Swagger prima di utilizzare una pagina più grande senza `include`.
3. Un Amministratore o un Autore non deve modificare alcuna impostazione di contenuto.

### Campo selezionato non riconosciuto (titoli `Incorrect field key` o `Incorrect field value`)

1. Verifica `fields[resourceType]` e i nomi dei campi selezionati nel riferimento API Swagger. Attributo letto da `attributes`. Non è automaticamente una relazione `include`.
2. In caso di contenuto tradotto mancante, chiedi all&#39;**Autore** di controllare la voce della lingua per il corso o il programma di apprendimento.
3. Correggere la selezione o rimuoverla per controllare la risposta standard. Un errore di ortografia o di tipo risorsa deve essere corretto nella richiesta, non modificando le autorizzazioni di un Allievo.

### L&#39;ordinamento selezionato non è supportato (titoli `Incorrect sort field`, `Sort field not supported`, `Incorrect field value` o `Field Type incorrect`)

1. Utilizzare uno dei valori di ordinamento elencati per l&#39;endpoint e il ruolo. Un valore di ordinamento esterno all&#39;elenco consentito restituisce il titolo `Field Type incorrect`. Non presumere che tutti gli ordinamenti supportino un segno meno iniziale o funzionino con ogni tipo di oggetto di apprendimento.
2. `dueDate` o `dateEnrolled` senza un `filter.learnerState` registrato/avviato/completato restituisce il titolo `Incorrect field value` e `dateCreated` insieme a `jobAid` restituisce il titolo `Incorrect sort field`. Per un ordinamento supportato relativo alla data di scadenza dell’Allievo o alla data di iscrizione, utilizza un filtro appropriato registrato/avviato/completato. Chiedi all&#39;**Amministratore** di controllare l&#39;iscrizione dell&#39;Allievo e all&#39;**Autore** di controllare le date dell&#39;istanza pertinenti quando mancano le date previste.
3. Scegliere un ordinamento supportato diverso per una combinazione non supportata. La modifica della scadenza di un corso non abilita un ordinamento non disponibile per tale endpoint o ruolo.

### Impossibile combinare i filtri o rifiutare un valore di filtro (titoli `Incorrect filter`, `Field Unexpected`, `Incorrect field value` o `Bad request. Check url, params and headers`)

1. Inizia con la chiamata di base e aggiungi i filtri uno alla volta. Segui le regole degli endpoint per ID, segnalibri, tipi di autore e stati degli allievi. Il titolo indica l&#39;area: autori interni ed esterni misti restituiscono `Incorrect filter`; `filter.availability` e più di quattro valori `sortLanguage` restituiscono `Incorrect field value`; una città sconosciuta, un gruppo di annunci, un&#39;etichetta, un tag, una durata non valida, un problema di ID, un valore di paging negativo o un intervallo di date non valido restituiscono `Bad request. Check url, params and headers`.
2. Chiedere all&#39;**amministratore** di controllare i valori dell&#39;account utilizzati dal filtro, ad esempio gruppi di utenti, gruppi di destinatari dell&#39;annuncio o etichette. Chiedi all&#39;**Autore** di confermare i tag, le abilità o le assegnazioni di autore pertinenti.
3. Utilizzare richieste separate per selezioni incompatibili. Un&#39;impostazione dell&#39;interfaccia utente non può rendere valida una combinazione di filtri non supportata.

### Il corpo, il metodo o le intestazioni della richiesta non sono corretti (HTTP 400; potrebbero verificarsi anche altri stati HTTP)

HTTP 400 può utilizzare `Method Not Supported`, `Unsupported Media Types`, `Missing Parameter` o `Invalid format supplied for attributes/body, please check your input payload`. Correggi la richiesta in base al titolo e alle informazioni restituite.

1. Controllare il metodo HTTP, l&#39;URL, l&#39;intestazione `Accept` e l&#39;esempio di richiesta dell&#39;endpoint. Per la query POST, utilizza il tipo di contenuto richiesto e il formato JSON valido.
2. Non spostare i parametri della query in un corpo JSON né aggiungere un wrapper `data` al corpo flat della query POST.
3. Non è richiesta alcuna modifica del contenuto Autore o Amministratore. Chiedere all&#39;**Amministratore dell&#39;integrazione** di controllare un proxy o un middleware solo se sta riscrivendo il metodo, le intestazioni o il corpo.

### Le richieste sono limitate (HTTP 429)

1. Sospendi le richieste e segui `Retry-After` (il numero di secondi di attesa) quando viene restituito. Una richiesta limitata restituisce HTTP 429 con il corpo `{"message":"429 Too many requests"}` e le intestazioni `Retry-After`, `x-rate-limit` e `x-burst`. Non utilizza il formato di errore standard. Le tariffe in [Tariffe richieste annunciate](#advertised-request-rates) sono etichette di riferimento e il limite applicato può essere diverso.
2. Chiedi all&#39;**Amministratore dell&#39;integrazione** di controllare i processi paralleli, i polling ripetuti e altre applicazioni che utilizzano lo stesso account. Ridurre le richieste parallele e utilizzare il paging o i batch entro i limiti supportati.
3. Riprova con un ritardo limitato. L’Autore non deve modificare i contenuti di apprendimento.

### Impossibile completare la richiesta (titolo `An internal error occurred` o HTTP 5xx)

1. Registra lo stato della risposta, il messaggio di errore e qualsiasi ID di richiesta. Rimuovi token, segreti, URL firmati e dati personali prima di condividere la diagnostica.
2. Per una risposta HTTP 5xx, riprovare dopo una breve attesa limitata. Per un HTTP 400 con il titolo `An internal error occurred` (ad esempio, una richiesta dell’Allievo per un catalogo invisibile o sconosciuto), correggere l’ID o l’impostazione di condivisione; la ripetizione della richiesta invariata non è utile. Un errore imprevisto può anche restituire HTTP 400 con il titolo `Generic Error. Check your input.`
3. Chiedere all&#39;**amministratore** di controllare il record di destinazione e all&#39;**autore** di controllare il contenuto correlato quando il messaggio identifica un problema di contenuto. Se il problema persiste, contatta il supporto Adobe Learning Manager con la richiesta e la risposta redatta.

### Nei risultati dell’Allievo manca un catalogo o un corso

1. Conferma il chiamante con `GET /user`. Inizia con una query semplice, richiedi `filter.loTypes` e utilizza `filter.ignoreEnhancedLP=false` quando sono necessari programmi di apprendimento avanzati.
2. Chiedi all’**Amministratore** di controllare **Cataloghi > Contenuto**, conferma che il catalogo sia abilitato e controlla **Condividi internamente** per il gruppo effettivo dell’Allievo. Controllate anche il catalogo predefinito e qualsiasi altro catalogo che fornisce l&#39;accesso.
3. Chiedi all&#39;**Autore** di confermare che il corso o il programma di apprendimento è stato pubblicato e che l&#39;istanza desiderata è disponibile. Ripeti la richiesta dell’Allievo dopo aver salvato le impostazioni desiderate; il risultato di un amministratore non è un’anteprima dell’Allievo.

### Impossibile iscrivere un corso visibile a

1. Leggi il corso e l’istanza previsti. Un risultato di appartenenza al catalogo di `true` non conferma la disponibilità dell&#39;iscrizione.
2. Chiedi all&#39;**Amministratore** di verificare l&#39;iscrizione esistente dell&#39;Allievo, la disponibilità dell&#39;istanza, i limiti di partecipanti, le scadenze e qualsiasi flusso di lavoro di accesso a pagamento o approvazione.
3. Chiedi all&#39;**Autore** di controllare il tipo di iscrizione e i prerequisiti richiesti nelle impostazioni del corso. Utilizza il flusso di iscrizione supportato per queste impostazioni; non cercare di ignorarle con una chiamata al catalogo o alla visibilità.

### Rifiutato un filtro di tipo etichetta di catalogo, percorso o annuncio

1. Utilizza i valori disponibili nell’account. Controlla il nome esatto del filtro e rimuovi i filtri non correlati durante il test. Per etichette/tag avanzati, mantieni entro 10 gruppi AND e 20 scelte per gruppo.
2. Chiedere all&#39;**Amministratore** di confermare le etichette del catalogo configurate (**Impostazioni > Etichette del catalogo**) e se le etichette vengono visualizzate (**Impostazioni > Generale > Mostra etichette del catalogo**) oppure le aule e i gruppi di destinatari dell&#39;annuncio relativi alla richiesta.
3. Per i filtri per tag o abilità, chiedi all&#39;**Autore** di controllare i tag e le abilità assegnate al contenuto. Correggi i valori sconosciuti nella richiesta; la modifica di un corso non abilita un filtro non supportato.

### Esempi di risposta

Utilizzare lo stato HTTP ed eventuali dettagli nella risposta per scegliere i passaggi di risoluzione dei problemi appropriati. L’esempio seguente mostra una risposta di errore. Non è necessario analizzare una risposta vuota come JSON.

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {"info": "course:77341"}
}
```

## &#x200B;15. Note importanti sull’utilizzo

1. **Le operazioni di raggruppamento dei tag del catalogo, non un modello di autorizzazioni uniforme.** Quattro supportano Allievi e Amministratori; tre sono solo Allievi. Ricontrolla la matrice dei ruoli quando modifichi i token.
2. **La query LO predefinita restituisce solo corsi.** Un catalogo apparentemente incompleto è spesso un valore filter.loTypes mancante.
3. **Programma di apprendimento è il nome API del percorso di apprendimento.** La nomenclatura dell’interfaccia utente non rinomina gli ID, i valori consentiti dei parametri o loType della risorsa, che rimane learningProgram.
4. **Gli ID noti non concedono l&#39;accesso.** Le query ID Allievo sono filtrate per visibilità e le letture di dettaglio possono segnalare gli oggetti di apprendimento nascosti come inesistenti.
5. **L&#39;appartenenza, la visibilità, l&#39;idoneità e il consumo sono controlli separati.** Non utilizzare mai membership=true come unico motivo per abilitare l’iscrizione o l’avvio.
6. **L&#39;iscrizione è solo per il corso e intenzionalmente ambigua per false.** Gli ID sconosciuti e di altri account non rivelano se un corso esiste.
7. **Una risposta dell’amministratore non è un’anteprima dell’Allievo.** L’iscrizione personale e diversi campi dell’Allievo non sono pubblicati nel modello di amministratore.
8. **La pubblicazione non è disponibile per l&#39;istanza.** Le scadenze di iscrizione, la politica di smobilizzo, le postazioni, l’approvazione, l’accesso a pagamento, i prerequisiti e lo stato dell’istanza del corso sono ancora applicabili.
9. **La visibilità del catalogo può avere più route.** Il catalogo predefinito, un altro catalogo condiviso e l’iscrizione Allievo esistente possono spiegare le differenze dopo la modifica di un catalogo personalizzato.
10. **Il ritiro è configurabile.** La documentazione pubblica dell’interfaccia utente descrive l’impostazione **Ritiro** che controlla se gli Allievi iscritti mantengono l’accesso.
11. **I contrassegni del catalogo non sono intercambiabili.** Le opzioni Enabled, listable, internally searchable e default descrivono elementi diversi. Non creare autorizzazioni da un valore booleano.
12. **Nessuna traduzione implicita.** I metadati devono essere creati per le impostazioni locali; il filtro della lingua e sortLanguage non li traducono.
13. **I nomi degli oggetti di apprendimento sono attributi localizzati.** Una ricerca flat attributes.name è errata per gli LO anche se il catalogo ha un nome flat.
14. **Il testo delle dimensioni di pagina pubblicate e il comportamento effettivo sono diversi.** Utilizza 10 pagine portabili; le pagine più grandi senza inclusione (fino a 100) richiedono la convalida sul tuo account e un fallback. L’aggiunta dell’inclusione può impedire il corretto funzionamento di una pagina con dimensioni precedentemente valide.
15. **Gli ID batch hanno ancora un limite di 10.** Una pagina senza inclusione più grande non è un margine di ricerca batch più grande.
16. **Le ricerche con ID esplicito non equivalgono a ricerche filtrate.** Non fidatevi che tutti gli altri filtri o ordinamenti vengano rispettati su quel percorso.
17. **I cursori sono token di continuazione, non sottoscrizioni.** Non stabiliscono una sincronizzazione incrementale durevole, istantanee stabili o un feed di eliminazione a livello di account.
18. **La paginazione POST deve preservare il corpo del POST.** Un collegamento successivo non sostituisce il payload del filtro originale.
19. **Gli oggetti di apprendimento correlati sono top-N, non un catalogo impaginato.** Il conteggio può superare la matrice restituita; i risultati dipendono dai dati correlati e dalla visibilità.
20. **I valori mancanti o vuoti sono normali.** Verificare la presenza di campi mancanti, nulli o vuoti e record correlati non risolti, inclusi i campi contrassegnati con **\[imposto]**.
21. **Le risorse LO non possono essere incluse in modo indiscriminato negli elenchi.** I percorsi loResources sono obsoleti/inaccessibili in questa posizione. Utilizzare operazioni supportate di destinazione.
22. **Alcuni parametri di amministrazione sono annunciati ma non applicati come filtri.** Consulta la Sezione 9.3 prima di utilizzarle per asserire un report completo; i valori non validi sono ancora rifiutati.
23. **HTTP 200 non è l&#39;intero criterio di successo.** Errori nei metadati/nelle risorse di Inspect, collegamenti successivi e ID richiesti mancanti.
24. **HTTP 400 non è solo una sintassi non valida.** Può rappresentare risorse nascoste/mancanti o un errore generico. Le forme della risposta di errore non sono uniformi.
25. **Le immagini/i collegamenti di avvio possono essere protetti o temporanei.** Alcuni URL multimediali sono firmati. Non mantenerle come risorse pubbliche permanenti o come firme di query rimosse.
26. **Le letture dell&#39;elenco e dei dettagli possono cambiare in momenti diversi.** Gli aggiornamenti del contenuto, le modifiche ai gruppi, l’indicizzazione e la memorizzazione nella cache possono creare mancate corrispondenze temporanee. Leggere di nuovo i dettagli e confrontare i risultati; in questa sezione non viene pubblicato alcun impegno fisso per la freschezza.
27. **L&#39;API di sola lettura non implica il riutilizzo illimitato dei dati.** Rispetta le licenze degli Allievi, la visibilità del pubblico, la privacy e le autorizzazioni ai contenuti durante la memorizzazione nella cache/esportazione.
28. **Un contenuto letto non è un&#39;API di scrittura.** POST Query non crea, registra, pubblica, condividi, aggiudica o completa nulla.

### Comportamento dell’interfaccia utente e comportamento dell’API

| Osservazione dell’interfaccia utente | Interpretazione API | Correggere la risposta di integrazione |
| --- | --- | --- |
| L’Amministratore rileva un corso; l’elenco degli allievi non | Diverso contesto, pubblicazione/condivisione, criterio di istanza/smobilizzo o aggiornamento della ricerca | Verifica con l’Allievo previsto, quindi verifica la configurazione |
| Un corso viene visualizzato in un catalogo | L’iscrizione è stabilita in tale vista, non necessariamente l’autorizzazione all’iscrizione autonoma | Criterio di iscrizione/LO di Inspect |
| Un programma di apprendimento è visibile nell’interfaccia utente ma manca in una query predefinita | Default loTypes=course e ignoreEnhancedLP=true possono nascondere il tipo/variante previsto | Impostazione esplicita del comportamento loTypes e enhanced-program |
| L’interfaccia utente offre un badge configurato per un corso | La definizione del distintivo/configurazione dell’istanza esiste | Leggi instance.badge per la configurazione; userBadges per il record ottenuto |
| L’interfaccia utente viene visualizzata in francese, ma l’API visualizza prima i metadati in inglese | I metadati contengono voci delle impostazioni locali; l&#39;ordine delle matrici non è il selettore delle impostazioni locali | Selezionare la voce localizzataMetadati e il fallback corretti deliberatamente |
| L’interfaccia utente consente all’autore di modificare o visualizzare in anteprima una bozza | Il flusso di lavoro di creazione non è individuazione Allievo | Non utilizzare le API del catalogo Allievi come anteprima bozza/esportazione |
| Il corso ha più istanze/iscrizioni | Una definizione di LO e un’iscrizione Allievo primaria non rappresentano ogni tentativo | Utilizzare le API di istanza/registrazione per l’intero flusso di lavoro |
| Un nuovo catalogo non è visibile agli Allievi | I contenuti esistono ma l’abilitazione/la condivisione/l’iscrizione a un gruppo potrebbe essere incompleta | Verifica tutti i passaggi di configurazione invece di ritentare la stessa richiesta a tempo indeterminato |
| Un catalogo condiviso esternamente è cambiato in modo imprevisto | Gli aggiornamenti del proprietario, le modifiche locali, l’accettazione/scadenza della condivisione o le restrizioni influiscono sul contenuto acquisito | Verifica la configurazione della condivisione di entrambi gli account e leggi gli ID dell’account di ricezione |
| Elenco cataloghi e elenco correlato non concordano | Sfoglia inventario e relazioni top-N visibili | Non aspettatevi una copertura o un ordine identici |

## Creare flussi di lavoro comuni

### Browser cataloghi Allievo

1. Autentica l’Allievo con licenza e chiama GET /catalogs.
2. Eseguite il rendering solo delle voci di catalogo appropriate per l’esperienza; non reinterpretate un flag di presentazione come una decisione di autorizzazione.
3. Nella selezione del catalogo, chiama GET /learningObjects con filter.catalogIds e loTypes esplicito. Decidi se includere o meno i programmi di apprendimento avanzati.
4. Esegui il rendering dei metadati localizzati, della grafica e dei campi di riepilogo disponibili. Risolvi inclusioni di destinazione per tipo/ID.
5. Continuare a utilizzare il cursore restituito fino a quando non rimane alcuna pagina successiva, con il cursore di ripetizione e le protezioni dei record duplicati.
6. Quando si seleziona un elemento, recuperare i dettagli e le informazioni relative all&#39;istanza/iscrizione prima di decidere quali azioni offrire.

**Dipendenze:** catalogo abilitato/condiviso; Allievo nel pubblico previsto; contenuti pubblicati; istanze utilizzabili e funzionalità configurate. **Evitare:** un token di amministratore dietro un&#39;interfaccia utente dall&#39;aspetto Allievo, una richiesta di dettagli per scheda e presentare l&#39;iscrizione come idoneità all&#39;iscrizione.

### Inventario del catalogo amministrativo

1. Utilizza admin:read nel catalogo supportato e negli endpoint di GET LO.
2. Enumera i cataloghi con paginazione offset e gli oggetti di apprendimento con paginazione cursore, richiedendo ogni tipo di oggetto di apprendimento previsto.
3. Normalizza i record in base a (tipo, id); un LO può essere visualizzato in più di un catalogo, quindi non sommare i conteggi per catalogo come conteggi degli LO distinti.
4. Mantiene lo stato del catalogo, lo stato, le voci delle impostazioni internazionali e gli eventuali avvisi restituiti. Non creare campi mancanti riservati agli Allievi, ad esempio la durata.
5. Avviare una nuova sequenza di richieste nelle esecuzioni successive e aggiungere o aggiornare i record in base a (tipo, id); questi endpoint da soli non garantiscono modifiche/eliminazioni dall&#39;esecuzione precedente.

**Dipendenze:** contesto di amministrazione supportato e accesso all&#39;account applicabile. **Evitare:** query POST per gli amministratori, filtri riservati agli allievi e presupponendo che un record di amministratore dimostri che un allievo specifico può visualizzarlo.

### Verifica preliminare dell’iscrizione al corso per un widget Allievo

1. Convalida localmente gli ID candidati come ID corso pubblici.
2. Rimuovi gli ID duplicati localmente, quindi raggruppa un massimo di 10 ID per richiesta.
3. Chiamare isMemberOfVisibleCatalogs e mappare ogni chiave restituita al candidato desiderato.
4. Utilizzare questi risultati per controllare solo l&#39;appartenenza al catalogo. Utilizza i flussi di lavoro dettagliati e di iscrizione supportati per verificare la visibilità, l’iscrizione o la disponibilità all’avvio.
5. In caso di errore di una richiesta, mostrare uno stato non disponibile/errore invece di trattare ogni elemento come falso.

**Dipendenze:** contesto di Allievo autorizzato valido. **Evitare di:** applicare questo endpoint a certificazioni, risorse formative o programmi di apprendimento.

### Rilevamento dell&#39;apprendimento basato sulle competenze

1. Esegui una query sugli LO degli Allievi utilizzando nomi/livelli di abilità configurati con precisione o filtri complessi POST supportati.
2. Includi skill.skillLevel.skill per risolvere il grafico dell’abilità effettiva.
3. Per i programmi di apprendimento e le certificazioni, la relazione tra le abilità LO è documentata per aggregare le abilità sub-LO; evita di camminare ciecamente ogni bambino solo per ricostruire lo stesso set.
4. Al di fuori di questa guida, utilizza le API dedicate per le abilità utente quando hai bisogno di crediti/progressi personali invece di tag per le abilità dei contenuti.

**Dipendenze:** ha creato associazioni di abilità e livelli validi. **Evitare:** confondere un badge di abilità configurato con un badge acquisito.

### Individuazione avanzata del programma di apprendimento

1. Request filter.loTypes=learningProgram.
2. Impostare filter.ignoreEnhancedLP=false quando si intende utilizzare programmi avanzati.
3. Lettura di isEnhancedLP, sezioni, subLO e campi di ordinamento/prerequisiti, se restituiti.
4. Esaminare separatamente la visibilità dei corsi costitutivi; il controllo della ricerca dell’Allievo associato al programma di apprendimento principale o alla certificazione può influire sull’elenco dei corsi componenti.

**Dipendenze:** caratteristiche dell&#39;account, configurazione del programma creato, pubblicazione e condivisione. **Evitare di:** sostituire learningProgram con learningPath nella sintassi API.

### Pannello Contenuto correlato

1. Per l&#39;LO selezionato, chiamare gli oggetti di apprendimento correlati con un tipo esplicito e un limite modesto.
2. Esegui il rendering di uno stato vuoto normalmente quando non ci sono risultati correlati visibili.
3. Separa i consigli, i programmi di apprendimento correlati e gli oggetti di apprendimento alternativi nella logica del prodotto.
4. Per visualizzare le opzioni di completamento alternativo, utilizza i tipi di oggetto supportati. Il recupero delle alternative non completa l’oggetto di apprendimento di destinazione.

**Dipendenze:** dati correlati/consigli/alternativi e visibilità dell’Allievo. **Evitare:** la creazione di un&#39;esportazione di catalogo in blocco da un endpoint di relazione top-N.

### Esplorazione con tag o etichette avanzata

1. Individua i valori configurati validi e conferma che le etichette del catalogo sono configurate e in uso.
2. Genera il corpo del filtro POST come tasti punteggiati letterali con matrici nidificate per le espressioni booleane.
3. Mantenere entro 10 righe AND e 20 alternative OR per riga.
4. Invia ordinamento, inclusione e paginazione nell’URL; mantieni il corpo del filtro per ogni POST di continuazione.
5. Confermare che un elemento escluso/incluso noto si comporta come previsto; una risposta 200 non sostituisce il controllo della semantica dei filtri.

**Dipendenze:** etichette/tag creati e accesso alle funzionalità pertinenti per gli Allievi. **Evitare:** righe vuote, identificatori ipotizzati, tipi di autore misti e oggetti filtro nidificati in modalità invisibile.

### Anteprima del badge di pre-completamento e conferma delle credenziali di post-completamento

1. Nei dettagli LO, leggi instance.badge o il badge del livello di abilità pertinente per visualizzare la ricompensa configurata.
2. Dopo il completamento effettivo dell’Allievo, esegui una query sui suoi userBadge utilizzando le autorizzazioni API dei distintivi documentate separatamente.
3. Iscriviti al badge ottenuto alle relative relazioni di definizione/Allievo/modello; non analizzare gli ID userBadge per gli ID LO.

**Dipendenze:** un badge configurato al livello di istanza/abilità corretto e il risultato sottostante effettivamente ottenuto. **Evitare:** di considerare un allegato del badge come prova di emissione o di trattare un URL JSON dell&#39;asserzione come un download di immagini/PDF eseguito i baking pronto.

## Risoluzione dei problemi e preparazione per l’avvio

### Tabella per la risoluzione dei problemi

| Sintomo | Probabile spiegazione | Elementi da controllare |
| --- | --- | --- |
| Il token di amministrazione non riesce in una query POST | Nessun ambito amministratore per questa operazione | Utilizza il GET di amministrazione supportato o il flusso di lavoro di Allievo appropriato |
| L’Amministratore vede più contenuti/contenuti diversi rispetto all’Allievo | Diversa semantica di ruolo/visibilità | Pubblico degli Allievi, condivisione del catalogo, pubblicazione e token Allievo effettivo |
| Programmi di apprendimento/certificazioni/risorse formative mancanti | Default loTypes=course | Imposta esplicitamente i tipi desiderati |
| Programmi migliorati mancanti | ignoreEnhancedLP defaults true | Impostare false e confermare la funzionalità/visibilità |
| Il catalogo esiste ma l’Allievo non può recuperarlo | Regole di condivisione/abilitazione/gruppo | Elenco Allievo/cataloghi e Configurazione del catalogo amministratore |
| Il corso rimane visibile dopo la modifica di un catalogo personalizzato | Ciclo di registrazione predefinito o di un altro catalogo/esistente | Tutte le vie di accesso e la politica pensionistica applicabili |
| Impossibile iscrivere a un corso visibile | La visibilità non è idoneità | Tipo di iscrizione, approvazione/nomina del manager, prerequisiti, scadenza, postazioni, prezzo/autorizzazione, stato istanza |
| L’iscrizione restituisce false per un ID noto | Non è un membro del catalogo visibile in questo account/contesto o mancante/altro account | Correggi Allievo, account, area geografica, ID corso pubblico; non dedurre l’inesistenza globale |
| L&#39;iscrizione dà 400 | ID vuoti/non validi/non supportati o richiesta di dimensioni eccessive | Solo ID corso separati da virgole, al massimo 10 |
| La risposta dell&#39;appartenenza non ha un campo dati | Risposta direct map prevista | Leggi la risposta come mappa ID-booleana |
| Viene visualizzata una sola pagina | Paginazione non implementata dal client | Offset per cataloghi; cursore per elenchi LO |
| La pagina successiva di POST non viene filtrata | Il cliente ha seguito come GET o ha perso il corpo | Ripeti POST con il corpo originale e il cursore estratto |
| Le pagine più grandi non funzionano dopo l’aggiunta di include | Il limite di inclusione effettivo è 10 | Riduci le dimensioni della pagina e separa gli ID batch |
| Il filtro sembra ignorato | Ruolo/percorso non supportato, tipo, branch di ricerca degli ID, corpo a capo o un parametro di amministrazione annunciato ma non applicato | Confrontare il riferimento esatto all’API del ruolo e verificarlo rispetto al contenuto noto |
| La richiesta di segnalibro non riesce con altri filtri | Percorso API reciprocamente incompatibile | Eseguire una query per segnalibri standalone |
| l&#39;ordinamento dueDate/dateEnrolled non riesce | notenrolled è stato incluso implicitamente o esplicitamente | Impostare il sottoinsieme learnerState su enrolled/started/completed |
| Admin dueDate restituisce un avviso o un ordine anomalo | Pubblicato ma non significativo nel percorso di amministrazione | Utilizza ordini supportati; analizza gli avvisi relativi ai metadati |
| l’ordinamento dateCreated non riesce per jobAid | Combinazione tipo/ordinamento non supportata | Scegliere un altro ordinamento pubblicato |
| Includi non riusciti | Attributo utilizzato come relazione, percorso/caso non valido, profondità eccessiva, loResources non accessibile | Controllare ogni catena di relazioni e ogni endpoint/ruolo |
| L’amministratore non ha durata/iscrizione | Campi modello solo per Allievi | Non presumere campi di risposta identici per ruolo |
| L’anteprima del distintivo viene visualizzata ma non il distintivo ottenuto | Confronto tra configurazione e riconoscimento | Verifica i record di completamento effettivo e userBadge |
| Lingua errata | Traduzione creata mancante, selezione delle impostazioni internazionali errata o confusione nell&#39;ordinamento/filtro | localizedMetadata selezione locale e fallback |
| Query con autore misto non riuscita | Gli autori interni/esterni non possono essere combinati nella query per allievi | Dividi richieste per authorType |
| Etichette avanzate non riuscite | Etichetta inesistente, etichette non in uso o espressione di dimensioni eccessive | Impostazioni account, valori configurati, limiti di 10 x 20 |
| Elenco transitorio/disaccordo dettagliato dopo le modifiche | Tempi di ricerca/aggiornamento cache diversi | Rileggere e confrontare; non presumere una completa coerenza immediata |
| Corpo dell&#39;errore non JSON | Risposta gateway/autenticazione/infrastruttura | Mantieni stato e diagnostica redatta; non interrompere l&#39;analisi JSON senza contesto |
| Il contenuto condiviso esterno è ritirato/non disponibile | Condivisione non accettata, scaduta, non condivisa, limitata o modificata localmente | Configurazione del catalogo del conto di origine e del conto di ricezione |
| Richieste limitate in modo imprevisto | Quota oraria e minuti o limiti condivisi | Unità annunciata esatta, modalità di condivisione dei limiti, concomitanza/backoff |

### Prima di andare in diretta

Utilizza questo elenco di controllo in un account di prova prima di avviare l’integrazione. Includi utenti e contenuti che rappresentano i flussi di lavoro che prevedi di supportare.

- [ ] Correggere l’host regionale, l’autorizzazione dell’applicazione OAuth, il contesto effettivo dell’Allievo/amministratore e l’utilizzo con licenza dell’Allievo.
- [ ] Un Allievo in un gruppo di destinatari condiviso vede il catalogo previsto; un secondo Allievo al di fuori di tale gruppo di destinatari non ottiene l’accesso tramite un ID ipotizzato.
- [ ] Le route del catalogo predefinito e del catalogo alternativo vengono prese in considerazione durante il test delle restrizioni.
- [ ] Tutti i tipi di LO previsti vengono interrogati; i programmi di apprendimento avanzati si comportano come previsto.
- [ ] Almeno due pagine di catalogo e due pagine LO vengono attraversate senza eliminare o ripetere i record all&#39;infinito.
- [ La continuazione di ] POST mantiene il corpo, il ruolo, l&#39;ordinamento e l&#39;inclusione.
- [ ] La dimensione pagina 10 funziona con le inclusioni previste; qualsiasi modalità opzionale più grande senza inclusione viene verificata e ha un fallback.
- [ ] Un batch a 11 ID non riesce correttamente; gli ID vengono raggruppati in batch localmente a 10.
- [ L&#39;iscrizione a ] mantiene ogni chiave di corso valida univoca e distingue i risultati falsi dall&#39;errore della richiesta.
- [ ] Gli oggetti di apprendimento mancanti o nascosti, gli ID in formato non valido, le chiamate a ruoli errati, le inclusioni non valide e i token scaduti generano stati rivolti all&#39;utente appropriati.
- [ ] Forme filtro/refusi non validi non possono estendere in modalità invisibile un&#39;esportazione sensibile. Sono stati testati esempi di inclusione/esclusione noti.
- [ ] I campi solo amministratore e solo Allievo sono facoltativi nei modelli di risposta condivisi e non sono elaborati.
- [ Il rendering dei nomi localizzati, delle traduzioni mancanti, delle relazioni null/assenti e degli elenchi vuoti di ] è corretto.
- [ I controlli di iscrizione/avvio di ] utilizzano il flusso di lavoro di idoneità supportato pertinente, non solo l&#39;iscrizione al catalogo.
- [ I criteri di limitazione e di errore temporaneo di ] sono limitati; le credenziali e gli URL firmati vengono rediti.
- [ ] I criteri di esportazione/cache scelti rispettano le modifiche alla visibilità, la privacy e le licenze per i contenuti.

## Domande frequenti

**Un amministratore può chiamare tutti e sette gli endpoint?**
N. I riferimenti API del ruolo pubblico supportano le letture amministratore per l’elenco/dettaglio dei cataloghi e l’elenco/dettaglio degli oggetti di apprendimento. Gli oggetti di apprendimento correlati, l’iscrizione a un corso visibile nel catalogo e la query POST sono di sola lettura.

**La scelta dell&#39;amministratore nel riferimento API autorizza il token esistente?**
N. Modifica il riferimento API visualizzato. Il ruolo token/autorizzazione/effettivo controlla ancora la richiesta effettiva.

**Perché viene utilizzato POST per una lettura?**
Per trasportare filtri complessi in un corpo. Questa operazione non crea un LO, iscrive un Allievo o mantiene la query.

**I filtri POST devono essere disposti in data.attributes?**
N. Utilizza un oggetto JSON piatto con tasti letterali punteggiati, come illustrato nella Sezione 13. Inserire le opzioni include, sort e paginazione nell&#39;URL.

**È possibile eseguire una query sul catalogo per conto di qualsiasi Allievo aggiungendo userId?**
Non con questi tracciati. La semantica dell’Allievo fa riferimento all’Allievo autenticato. Una chiamata di inventario per Amministratori non equivale alla visualizzazione dell’Allievo.

**Come si ottengono tutti i corsi in un catalogo?**
Utilizza /learningObjects con filter.catalogIds, filter.loTypes=course e la sequenza di richieste del cursore. /catalogs/{id} è un metadati di catalogo, non un elenco di contenuti completo incorporato.

**Perché mancano i programmi di apprendimento?**
Richiedi esplicitamente learningProgram e seleziona filter.ignoreEnhancedLP, che ha valore predefinito true. Quindi verifica la pubblicazione, la condivisione e la visibilità dell’Allievo.

**Le dimensioni massime della pagina sono 10 o 100?**
Utilizza 10 come dimensione di pagina standard, in particolare con `include`. Alcune richieste di elenchi/query possono consentire un massimo di 100 senza `include`. Controlla l’endpoint nel riferimento API Swagger e verifica la richiesta più grande prima di utilizzarla. I batch di ID rimangono limitati a 10.

**È possibile salvare il cursore finale per recuperare solo i nuovi oggetti di domani?**
Avvia una nuova analisi per ogni esecuzione pianificata o utilizza un flusso di lavoro di modifica/sincronizzazione supportato. Un filtro con data di creazione non fornisce un record completo delle modifiche o eliminazioni successive.

**Se membership=true significa che è necessario visualizzare un pulsante di iscrizione?**
Non da solo. Indica solo che il corso appartiene a un catalogo visibile all’Allievo. Verifica la disponibilità dell’istanza e il flusso di lavoro di iscrizione/idoneità supportato.

**Perché membership=false non restituisce un errore oggetto mancante?**
L’endpoint mappa intenzionalmente gli ID corso non membri, mancanti e di altri account su false, mantenendo le chiavi richieste senza rivelare se un corso esiste altrove.

**È possibile utilizzare l’operazione di iscrizione a un programma di apprendimento?**
N. Accetta solo ID corso pubblici.

**Perché i campi Amministratore e Allievo sono diversi?**
I modelli pubblicati sono specifici dei ruoli. Ad esempio, la relazione e la durata dell’iscrizione agli oggetti di apprendimento sono di sola lettura; adaptiveConfigs è di sola lettura nel riferimento API Swagger.

**Perché un LO mancante noto restituisce 400?**
L’API segnala comunemente oggetti mancanti o invisibili con HTTP 400. Inspect fornisce i dettagli della risposta e qualsiasi codice; non basarsi solo su 404.

**Ogni errore è solo un errore e contiene dettagli?**
N. Le forme di riferimento e di errore effettivo sono diverse. Gestisce lo stato effettivo e il codice/titolo/origine di primo livello o la metadiagnostica disponibili e tollera gli errori gateway/non JSON.

**Posso mostrare i cataloghi ai visitatori anonimi del sito utilizzando un token Allievo?**
Il riferimento pubblico indica esplicitamente che le API degli Allievi non devono essere utilizzate così come sono per l’accesso degli utenti non connessi o condivisi. Utilizza un prodotto/flusso di lavoro supportato in modo appropriato e conferma i requisiti di licenza/sicurezza con Adobe.

**Lingua o sortLanguage traducono i nomi dei corsi?**
N. Il flusso di lavoro Autore deve fornire le traduzioni. L’interfaccia utente seleziona una voce localizedMetadata e applica un fallback intenzionale.

**È possibile scaricare tutto il contenuto da un&#39;immagine restituita o da un URL di avvio?**
Un URL restituito non è un’autorizzazione aperta per ridistribuire il contenuto e alcuni URL dei file multimediali/di avvio potrebbero essere firmati o temporanei. Segui le API per contenuti/lettori e le regole di licenza pertinenti.

**Il recupero di sourceAlternateLOs completa l&#39;LO di destinazione?**
N. Individua le alternative configurate; il completamento è un flusso di lavoro separato per il raggiungimento degli Allievi.

**La condivisione del catalogo e la creazione di corsi sono configurabili tramite queste sette operazioni?**
N. Leggono i dati di individuazione/query. Per eventuali modifiche, utilizza l’interfaccia utente di amministrazione/autore pertinente o le API supportate documentate separatamente.

## Risorse aggiuntive

Continua a creare la tua integrazione con queste risorse Adobe Learning Manager:

- [Manuale per sviluppatori: autenticazione, modelli API, parametri ed esempi](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual).
- [Riferimento API Swagger per area geografica](#test-in-the-swagger-api-reference). Selezionare il ruolo corrispondente all&#39;applicazione.
- [Aggiungere e gestire utenti](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/user-management/add-users-user-groups).
- [Configurazione dei cataloghi e condivisione](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/catalogs).
- [Creare corsi e configurare istanze](https://experienceleague.adobe.com/en/docs/learning-manager/using/authors/courses).
- [Imposta gamification](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/gamification).

Per un errore persistente, contatta il supporto Adobe Learning Manager con l’endpoint, gli ID account/record interessati, lo stato della risposta e i dettagli dell’errore redatto. Non includere mai token di accesso o segreti client.
