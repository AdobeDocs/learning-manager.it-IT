---
title: API dei distintivi Adobe Learning Manager - Guida per gli sviluppatori
description: Mostra i risultati degli Allievi e collega i distintivi acquisiti alle tue esperienze di apprendimento.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: badge
endpoint_count: 5
http_methods:
  - GET
source-git-commit: fd7dd17f95d1d3f3483c6d25455e1a6f60909474
workflow-type: tm+mt
source-wordcount: '11148'
ht-degree: 1%
---

# API dei distintivi Adobe Learning Manager

**URL della richiesta regionale:** Gli esempi di richiesta in questa guida utilizzano l&#39;area geografica degli Stati Uniti. Conferma l’area geografica dell’account e utilizza gli URL di richiesta internazionali corrispondenti. Gli esempi sono stati testati in un conto di regione USA e non sono stati testati separatamente nelle altre regioni.

**Risposte e limiti applicabili a ogni operazione in questa guida**

- **Formato errore.** Una risposta di errore API contiene lo stato HTTP, un `title` in inglese e un messaggio `source.info` con i dettagli. Un campo `code` viene restituito solo per gli errori &quot;l&#39;oggetto non esiste&quot;. Corrispondenza sullo stato e `title`.
- **Errori imprevisti.** Un errore imprevisto sul lato server restituisce HTTP 400 con il titolo `Generic Error. Check your input.`
- **Token di accesso rifiutato.** Una richiesta con token di accesso non valido, scaduto o con ambito insufficiente viene rifiutata dal servizio di autorizzazione con HTTP 401 e il titolo `Execution Error` prima che raggiunga l&#39;API.
- **Troppe richieste.** Le frequenze di richiesta mostrate nel riferimento API sono etichette informative. La tariffa applicata è configurata da Adobe Learning Manager e può variare a seconda dell’account, dell’applicazione o dell’utente. Le operazioni che non dispongono di una tariffa propria possono condividere un budget di richiesta per ogni utente e metodo HTTP. Una richiesta oltre il limite è stata rifiutata con HTTP 429 e il corpo `{"message":"429 Too many requests"}`, che non segue il formato di errore precedente. La risposta include `Retry-After` (il numero di secondi di attesa), `x-rate-limit` (la frequenza configurata) e `x-burst` (la frammentazione configurata). Attendere `Retry-After`, quindi riprovare più lentamente e con una concorrenza minore.

**Nomi di errore utilizzati in questa guida.** In questa guida viene utilizzato un nome di errore maiuscolo, cercare il corrispondente `title` nella risposta. Alcuni errori non contengono testo in inglese e restituiscono il nome maiuscolo come titolo, ad esempio `FORBIDDEN`.

| Nome utilizzato in questa guida | `title` nella risposta |
| --- | --- |
| `UNAUTHORIZED_ACCESS` | `Unauthorized Access` (HTTP 401) |
| `USER_MISMATCH` | `User mismatch` |
| `OBJECT_DOESNT_EXIST` | `Object doesn't exist` (restituito anche come `code`) |
| `PAGE_LIMIT_OVER_MAX` | `Page limit exceeded` |
| `INCORRECT_FIELD_VALUE` | `Incorrect field value` |
| `FIELD_TYPE_INCORRECT` | `Field Type incorrect` |
| `BAD_REQUEST` | `Bad request. Check url, params and headers` |
| `ERROR_INTERNAL`, `ERROR_OTHER` | `An internal error occurred` |
| `MODEL_PATH_DOESNT_EXIST` | `Model path doesn't exist` |
| `TOO_LONG_MODEL_PATH` | `Model path too long` |

Inserisci i risultati degli Allievi nelle esperienze che crei. Le API dei distintivi Adobe Learning Manager consentono di visualizzare le raccolte di distintivi, mostrare le credenziali acquisite e connettere le informazioni sui risultati con il portale di apprendimento, la piattaforma per i talenti o gli strumenti di reporting.

Utilizza questa guida per comprendere la configurazione dei distintivi, scegliere l’API appropriata per Allievi o Amministratori, leggere le informazioni correlate con `include` e risolvere i problemi comuni. I cinque endpoint di questa guida recuperano le informazioni sul badge; la creazione e la configurazione del badge sono gestite in Adobe Learning Manager.

**Prima di iniziare:** registrare l&#39;applicazione, ottenere un token di accesso con le autorizzazioni necessarie e utilizzare l&#39;host API per l&#39;area dell&#39;account.

[Apri il riferimento API Swagger per l’area dell’account](#test-in-the-swagger-api-reference).

## Sommario

1. [Che cos’è la funzione dei distintivi e chi la imposta](#what-is-the-badges-feature-and-who-sets-it-up)
2. [Dove gli Allievi visualizzano i distintivi nell’interfaccia utente](#where-do-the-learners-see-badges-on-the-ui)
3. [Famiglia API badge: panoramica](#the-badge-api-family-overview)
4. [Convenzioni comuni utilizzate da ogni endpoint](#common-conventions-used-by-every-endpoint)
5. [Riferimento: tabelle dei campi oggetto](#reference-object-field-tables)
6. [Endpoint 1: GET /badges](#endpoint-1-get-badges)
7. [Endpoint 2: GET /badges/{id}](#get-badges)
8. [Endpoint 3: GET /users/{userId}/userBadges](#get-user-badges)
9. [Endpoint 4: GET /users/{userId}/userBadges/{id}](#get-users-userbadges)
10. [Endpoint 5: GET /users/{userId}/learningObjects/{loId}/userBadges](#get-users-learning-objects)
11. [Perché non ci sono POST/PATCH per i distintivi](#why-there-is-no-postpatch-for-badges)
12. [Ambito amministratore e ambito Allievo: differenze effettive](#admin-scope-vs-learner-scope-whats-actually-different)
13. [Note importanti sull’utilizzo](#important-usage-notes)
14. [Confrontare i risultati dell’interfaccia utente e dell’API](#compare-the-ui-and-api-results)
15. [Creare esperienze badge](#build-badge-experiences)
16. [Collegare i distintivi ai dati di apprendimento](#connect-badges-with-learning-data)
17. [Risoluzione di problemi comuni](#resolve-common-issues)
18. [Domande frequenti](#faq)

Per le chiavi JSON esatte e i passaggi di espansione di tipo clean-call, vedere [Utilizzare include per recuperare informazioni correlate](#use-include-to-retrieve-related-information).

## Riferimento rapido

| # | Metodo | Tracciato | Risorsa | Scopo | Token Allievo | Token amministratore | `include` | `ids` | Paging |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | GET | `https://learningmanager.adobe.com/primeapi/v2/badges` | `badge` | Elencare il catalogo dei distintivi | ✅ | ✅ | ❌ | ✅ (massimo 10) | offset |
| 2 | GET | `https://learningmanager.adobe.com/primeapi/v2/badges/{id}` | `badge` | Ottieni una definizione di distintivo | ✅ | ✅ | ❌ | — | — |
| 3 | GET | `https://learningmanager.adobe.com/primeapi/v2/users/{userId}/userBadges` | `userBadge` | Elenca record badge per un utente (ottenuti quando è presente `dateAchieved`) | Solo ✅ | ✅ qualsiasi utente | ✅ | ✅ (massimo 10) | Allievo: scostamento; Amministratore: cursore |
| 4 | GET | `https://learningmanager.adobe.com/primeapi/v2/users/{userId}/userBadges/{id}` | `userBadge` | Ottieni un record badge (ottenuto quando è presente `dateAchieved`) | Solo ✅ | ✅ qualsiasi utente | ✅ | — | — |
| 5 | GET | `https://learningmanager.adobe.com/primeapi/v2/users/{userId}/learningObjects/{loId}/userBadges` | `userBadge` | Record di distintivi per un utente e un oggetto di apprendimento (ottenuti quando è presente `dateAchieved`) | ❌ | ✅ qualsiasi utente | ✅ | ❌ | Amministratore: cursore |

**Limiti di chiave:** dimensioni pagina predefinite **10** (alcuni elenchi accettano fino a 100 quando `include` non è utilizzato; qualsiasi richiesta con `include` è limitata a 10) · `ids` massimo **10** · ogni percorso `include` massimo **7** segmenti separati da punti · la convalida e alcuni errori di record mancanti restituiscono **HTTP 400**; gli errori del ruolo API restituiscono **HTTP 401** e possono verificarsi altri stati; controllare lo stato i campi di errore disponibili insieme.

## Che cos’è la funzione dei distintivi e chi la imposta?

Un **distintivo** in Adobe Learning Manager (ALM) è una piccola credenziale digitale condivisibile, un&#39;icona più un nome, assegnata a un Allievo come riconoscimento di un risultato. I distintivi sono uno dei **successi** di ALM, insieme ai certificati.

Le definizioni dei distintivi sono configurate da un **Amministratore**, mai dagli Allievi e mai tramite questa API pubblica.

### Flusso di lavoro amministratore

1. **Creare il badge.**
Nell’interfaccia utente amministratore, apri **Distintivi** dal riquadro a sinistra e crea un distintivo assegnandogli un nome e caricando un’immagine. A questo punto il badge esiste come oggetto autonomo nel catalogo dei badge dell&#39;account e non è ancora associato a nulla. Consulta l’Aiuto di Adobe Learning Manager per i formati e le dimensioni dell’immagine supportati.

2. **Associa il badge a un obiettivo che un Allievo può raggiungere.** Un badge diventa significativo solo quando è collegato a uno dei seguenti elementi:

   | Allega destinazione | Dove è configurato |
   | --- | --- |
   | **Corso** | L&#39;impostazione **Badge** nell&#39;istanza del corso (ad esempio, l&#39;istanza predefinita) |
   | **Programma di apprendimento** | Impostazione del badge quando si modifica l’istanza del programma di apprendimento |
   | **Certificazione** | Le impostazioni relative ai risultati della certificazione, insieme alle impostazioni relative ai certificati |
   | **Livello di competenza** | Per livello all’interno di una competenza (vedi di seguito) |

   **Livelli di abilità:** la funzione Abilità di ALM consente a un amministratore di definire più livelli di esperienza all&#39;interno di un&#39;abilità (ad esempio, Livello 1, Livello 2 e Livello 3 o nomi di livello personalizzati). È possibile associare un distintivo diverso a ciascun livello, in modo che gli Allievi possano avanzare visibilmente attraverso una &quot;scala di distintivi&quot; mentre avanzano in un’abilità.

3. **Rimozione (o reintegrazione) di un badge.**
Lo stato del ciclo di vita di un badge è **Attivo**, **Ritirato** o **Eliminato**. Ritiro di un badge:
   - **non** lo elimina;
   - non sia destinato ad essere associato a nuovi corsi, programmi, certificazioni o livelli di competenza;
   - la restituisce comunque agli allievi tramite l’API (le chiamate API degli allievi restituiscono distintivi attivi e ritirati).

   Conferma nel tuo account in che modo il pensionamento influisce sui distintivi che gli Allievi già detengono prima di fare affidamento su di esso in un flusso di lavoro.

### Come vengono assegnati i distintivi

I distintivi vengono assegnati **automaticamente**. Quando un Allievo soddisfa il risultato sottostante (completa il corso, il programma o la certificazione oppure raggiunge il livello di abilità), ALM crea un record **badge utente** per tale Allievo. Le notifiche per gli Allievi dipendono dalle impostazioni di notifica dell’account. Questa guida non descrive un’azione API per l’emissione manuale di un badge.

### Badge esterni

Il modello di badge contiene due campi, `externalBadgeId` e `externalBadgeProvider`, che collegano un badge ALM a un modello di badge in un servizio esterno di rilascio dei badge. Vengono impostati quando il badge è collegato a quel servizio. Nell&#39;implementazione corrente questo collegamento viene effettuato tramite il connettore Creded. La condivisione da parte degli Allievi dei distintivi ottenuti a uno zaino Badgr è una funzionalità separata e non imposta questi campi.

- **Condivisione di Badgr (una funzionalità separata, non riportata in questi campi).** Badgr è una piattaforma Open Badges di terze parti, che fa parte di Instructure. Un amministratore abilita l&#39;integrazione in **Impostazioni > Generale > Integrazione Badgr**. Gli Allievi quindi utilizzano **Configura Badgr** per collegare il profilo ALM a un account Badgr personale. L’integrazione Badgr non è disponibile negli account FedRAMP.
- I distintivi ALM guadagnati possono essere condivisi con quello &quot;zaino&quot; Badgr esterno in modo che possano essere visualizzati e verificati al di fuori di ALM.
- Si tratta di un livello opzionale sopra la funzione principale. **non** modifica il modo in cui un badge viene ottenuto all&#39;interno di ALM, solo dove può essere visualizzato.
- Questa guida non include un&#39;API per la connessione Badgr stessa; è configurata e utilizzata nelle interfacce utente ALM e Badgr.
- `externalBadgeId` e `externalBadgeProvider` possono essere vuoti nelle risposte API, anche quando la condivisione Badgr è abilitata, perché la condivisione Badgr non li imposta. Considerali come facoltativi.

### La gamification è indipendente

I punti di gamification e le classifiche sono una funzione correlata ma indipendente. Il flag `gamificationEnabled` di un utente controlla se vengono visualizzati punti/classifiche. **nessun effetto** sui distintivi: i distintivi vengono ancora visualizzati per gli utenti con gamification (punti) disattivata.

## Dove vengono visualizzati i distintivi nell’interfaccia utente?

### Visualizzazioni badge Allievo

Gli Allievi visualizzano i propri distintivi nell’area **I miei risultati** del portale per allievi. Il layout esatto (i distintivi visualizzati e il modo in cui sono raggruppati) può variare a seconda dell’account e della versione di Adobe Learning Manager; pertanto, è preferibile confrontarlo con il proprio portale, piuttosto che basarsi su un layout fisso.

- I distintivi che l’Allievo non ha ancora ottenuto appaiono attenuati, in modo che gli allievi possano vedere cosa è disponibile per lavorare.
- Gli Allievi possono scaricare i distintivi ottenuti: singolarmente, tutti in una volta come file zip (**Scarica tutti i distintivi**) o come PDF dei record dei distintivi (**Scarica tutti i distintivi**).
- I download delle immagini dei distintivi contengono metadati che seguono lo standard Open Badges. Nella Guida di Adobe Learning Manager viene indicato che l’opzione Open Badges non è supportata come funzione; pertanto, considera l’immagine scaricata come un’immagine condivisibile con metadati anziché come credenziale Open Badges verificata.

### Altre superfici

- **Banner profilo/home:** icone di badge più piccole possono essere visualizzate accanto agli indicatori del totale dei punti e del livello di abilità dell’Allievo. Continuano a essere visibili anche quando la parte punti/classifica della gamification è disattivata.
- **Notifiche:** gli Allievi possono ricevere una notifica quando viene emesso o aggiornato un badge, a seconda delle impostazioni di notifica dell’account.

## Famiglia API badge: panoramica

Cinque endpoint **di sola lettura** in due tipi di risorse:

| # | Metodo e percorso | Risorsa | Scopo | Chi può chiamarlo |
| --- | --- | --- | --- | --- |
| 1 | `GET /badges` | `badge` | Elenca tutti i distintivi definiti nel catalogo dei distintivi dell’account | Amministratore e Allievo |
| 2 | `GET /badges/{id}` | `badge` | Ottieni tutti i dettagli di una definizione di distintivo specifica | Amministratore e Allievo |
| 3 | `GET /users/{userId}/userBadges` | `userBadge` | Elenca tutti i distintivi ottenuti da un utente specifico | Amministratore (qualsiasi utente) e Allievo (solo se stesso) |
| 4 | `GET /users/{userId}/userBadges/{id}` | `userBadge` | Ottieni i dettagli di un record specifico di distintivo ottenuto | Amministratore (qualsiasi utente) e Allievo (solo se stesso) |
| 5 | `GET /users/{userId}/learningObjects/{loId}/userBadges` | `userBadge` | Elenca i distintivi guadagnati da un utente specifico per un corso, programma di apprendimento o certificazione specifici | Solo amministratore |

### `badge` rispetto a `userBadge`

| | `badge` | `userBadge` |
| --- | --- | --- |
| **Rappresenta** | La *definizione*: nome, grafica, stato del ciclo di vita, indipendente da qualsiasi persona | *fatto* che un Allievo specifico abbia ottenuto un badge in una data specifica tramite un livello di corso/programma/certificazione/abilità specifico |
| **Forma** | Oggetto flat (`id`, `name`, immagine, `state`, campi fornitore esterno) | Oggetto con relazioni |
| **Relazioni** | Nessuno | `badge` (definizione), `learner` (utente), `model` (corso/programma/certificazione o livello di abilità raggiunto) |

### Prova nel riferimento API Swagger

Apri il riferimento per l’area che ospita il tuo account Adobe Learning Manager. Utilizza lo stesso host regionale per le richieste di autorizzazione e API. Se non sei sicuro di quale area geografica utilizzare, chiedi all&#39;amministratore di confermare l&#39;area di accesso del tuo account.

| Area Conto | Informazioni di riferimento sulle API Swagger | Host API |
| --- | --- | --- |
| USA | [Apri il riferimento API Swagger USA](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Apri il riferimento API Swagger UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Aprire il riferimento API Swagger APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Francia | [Aprire il riferimento API di France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. In **Seleziona ruolo**, scegli **Allievo** o **Amministratore** come specificato per l’endpoint. Seleziona **Autorizza** e accedi all&#39;account corrispondente. La selezione di un ruolo nel riferimento API modifica gli endpoint visualizzati, ma non concede all’applicazione autorizzazioni aggiuntive.
2. Espandere **badge** e aprire l&#39;endpoint da testare. Immettere il percorso e i valori di query richiesti.
3. Seleziona **Prova!** per inviare la richiesta. Puoi provare gli endpoint disponibili per il tuo ruolo e account. Controlla **URL richiesta**, il valore **Curl** generato e lo stato e il corpo della risposta nella stessa pagina. Conferma che l’URL di richiesta utilizza l’host regionale del tuo account.
4. Rimuovi eventuali token di accesso e dati personali dall&#39;URL di richiesta, dal valore Curl o dalla risposta prima di condividerli.

Tutti e cinque gli endpoint dei distintivi in questa guida sono `GET` richieste. Immettere solo il percorso e i valori della query, non inviare il corpo della richiesta.

## Convenzioni comuni utilizzate da ogni endpoint

### Tipo di supporto

Tutte le richieste e le risposte utilizzano il tipo di contenuto JSON:API-style:

```text
application/vnd.api+json;charset=UTF-8
```

- Le risposte &quot;Ottieni un elenco&quot; restituiscono più record, mentre le risposte &quot;ottieni uno&quot; restituiscono un singolo record.
- Con `include`, la risposta riporta anche i record correlati che hai richiesto.

### Autenticazione e ambiti

- Ogni chiamata richiede un **token di supporto OAuth** valido.
- Le autorizzazioni dell’applicazione e l’utente che ha effettuato l’accesso al token determinano le operazioni disponibili. Utilizza le autorizzazioni di Allievo o Amministratore richieste dall’endpoint.
- Gli endpoint da 1 a 4 richiedono `learner:read` nel contesto Allievo o `admin:read` nel contesto Amministratore. **L&#39;endpoint 5 richiede `admin:read` e non è disponibile per gli Allievi.**

### Limiti di velocità

I valori seguenti sono le frequenze mostrate nel riferimento API. Si tratta di etichette informative e non di limiti applicati. Vedere la nota sui limiti delle richieste nella parte superiore di questa guida.

| Funzionamento | Frequenza degli Allievi mostrata nel riferimento API | Frequenza di amministrazione mostrata nel riferimento API |
| --- | --- | --- |
| `GET /badges` | 15 richieste al minuto | Non pubblicato nel riferimento API |
| `GET /badges/{id}` | 20 richieste al minuto | Non pubblicato nel riferimento API |
| `GET /users/{userId}/userBadges` | 21 richieste al minuto | Non pubblicato nel riferimento API |
| `GET /users/{userId}/userBadges/{id}` | 15 richieste al minuto | Non pubblicato nel riferimento API |
| `GET /users/{userId}/learningObjects/{loId}/userBadges` | Non disponibile | Non pubblicato nel riferimento API |

Ritocca le richieste al di sotto di questi valori e gestisci HTTP 429 come descritto nella parte superiore di questa guida.

### Paginazione

| Parametro | Predefinito | Note |
| --- | --- | --- |
| `page[offset]` | `0` | Elenchi di cataloghi di distintivi ed elenchi di distintivi degli utenti in formazione. Gli elenchi userBadge amministratore lo ignorano e utilizzano `page[cursor]` |
| `page[limit]` | `10` | Usate 10 per il comportamento portatile. Alcuni elenchi accettano fino a 100 se `include` non è utilizzato; con `include` il massimo è 10. Verifica le pagine più grandi del tuo account prima di fare affidamento su di esse |
| `page[cursor]` | — | Endpoint elenco userBadge amministratore (3 e 5). L’endpoint Allievo 3 utilizza lo scostamento. Continuare con il cursore restituito e lo stesso utente, filtri e ordinamento. Un cursore che non è un numero viene considerato come inizio dell&#39;elenco |

Utilizzare un `page[cursor]` restituito solo per continuare la sequenza di richieste corrente con lo stesso contesto di richiesta. Non si tratta di un’istantanea stabile garantita, di una posizione salvata per una sincronizzazione successiva o di un feed di modifica. I record possono cambiare durante la pagina, quindi deduplicare e ricontrollare i risultati. Vedere [Modifica 9](#important-usage-notes). L’ultima pagina può essere vuota anche dopo una pagina intera.

### Ordinamento

| Risorsa | Campo di ordinamento | Valori consentiti | Predefinito |
| --- | --- | --- | --- |
| `badge` elenchi | `name` | `name`, `-name` | `name` (crescente) |
| `userBadge` elenchi | `dateAchieved` | `dateAchieved`, `-dateAchieved` | `dateAchieved` (crescente — **meno recente**) |

> La maggior parte degli &quot;obiettivi recenti&quot; richiede `sort=-dateAchieved`.

### Filtraggio in base all&#39;ID (`ids`)

- Supportato in `GET /badges` e `GET /users/{userId}/userBadges`.
- Recupera un batch noto di record in una chiamata.
- **Massimo 10 ID** per chiamata, conteggiati come valori separati da virgola (un ID ripetuto conta di nuovo). Limite batch separato: una pagina più grande senza inclusione non autorizza più ID in un batch.
- Se si specifica `ids`, i parametri di paging non vengono applicati.
- In data `GET /users/{userId}/userBadges`, utilizza gli ID riconoscimento restituiti per l&#39;utente nell&#39;URL. Le richieste degli Allievi e le normali richieste batch degli Amministratori rifiutano gli ID che appartengono a un altro utente con `INCORRECT_FIELD_VALUE`. L&#39;accesso degli Amministratori non consente di combinare i riconoscimenti di utenti di destinazione diversi.

### `include`: drilling nelle relazioni

- Supportati **solo** negli endpoint `userBadge` (la risorsa `badge` flat non ha nulla da includere).
- È possibile passare più percorsi separati da virgole: `include=badge,learner,model`
- **Ogni singolo tracciato punteggiato** (ad esempio, `model.skill.levels`) può contenere fino a **7 segmenti separati da punti**. Il limite si applica per percorso e non al valore combinato `include`.
- Scegliete i tracciati dal grafico delle relazioni effettive. Le catene utili possono superare tre segmenti, ad esempio `model.skill.levels.badge` o `model.skills.skillLevel.skill`; il limite di sette segmenti non garantisce il supporto di tutte le catene possibili. Vedere [Utilizzare Includi per recuperare le informazioni correlate](#use-include-to-retrieve-related-information).
- Qualsiasi percorso che non corrisponde a una relazione reale è **rifiutato in modo definitivo** — controlla ortografia e maiuscole/minuscole.

### Utilizzare Includi per recuperare informazioni correlate

>[!NOTE]
>
>Gli esempi utilizzano ID di esempio e risposte abbreviate. Sostituisci gli ID con i valori del tuo account. I campi disponibili e le relative informazioni dipendono dalle autorizzazioni del chiamante e dalle impostazioni dell’account.

#### Chiavi JSON da leggere prima di aggiungere un’inclusione

| Domanda | Risposta a risorsa singola | Risposta elenco |
| --- | --- | --- |
| Dove si trova la risorsa principale? | **dati** | Ogni voce in **data\[]**; data\[0] è solo un esempio, non l&#39;intero risultato |
| Che tipo di risorsa è questa? | **data.type** | **dati\[indice].tipo** |
| Dove si trova il suo ID? | **data.id** | **dati\[indice].id** |
| Dove sono i valori dei campi normali? | **data.attributes** | **dati\[indice].attributi** |
| Dov&#39;è il legame di una relazione? | `data.relationships.<relationship>.data` | `data[index].relationships.<relationship>.data` |
| Dove sono incluse tutte le risorse correlate? | Livello principale **incluso\[]** | Lo stesso livello principale **incluso\[]**, condiviso da tutti i record primari |
| Dov&#39;è il suggerimento per il modello di guadagno di un premio badge? | **data.attributes.modelType** | **dati\[indice].attributes.modelType** |
| Dov&#39;è l&#39;identificatore esatto del modello di reddito? | **data.relations.model.data** quando restituito | **data\[index].relations.model.data** quando restituito |

**il modello non è una chiave JSON universale.** Negli endpoint dei distintivi è una relazione solo su `userBadge`.

I dati di una relazione possono essere un oggetto **{type,id}**, una matrice di tali oggetti oppure null/vuoto. Un oggetto di concatenamento tipo/ID non è l&#39;oggetto correlato completo. I relativi attributi completi, se restituiti, vengono trovati in base a **type e id** in inclusi, non utilizzando inclusi\[0].

#### Inizia con una chiamata pulita, quindi espandi deliberatamente

1. Chiamare l&#39;endpoint supportato **senza includere** e confermare il ruolo/account, il tipo di dati primario, gli attributi necessari e qualsiasi collegamento di relazione effettivamente restituito.
2. Se la relazione desiderata è assente, non concludere immediatamente che non esistono record correlati. Alcune risposte predefinite/parziali omettono il collegamento. Inspect il modello di risorse nel riferimento con **stesso ruolo** e confermare che l&#39;endpoint pubblicato includa.
3. Richiedi un nome di relazione valido, ad esempio include=model su un userBadge. Mantenere invariati i filtri, l&#39;ordinamento, le dimensioni di pagina e il ruolo esistenti. Utilizzare **?include=...** quando non sono presenti parametri di query. Utilizzare **\&amp;include=...** quando esiste già una stringa di query.
4. Leggere `relationships.<name>.data` della risorsa primaria. Risolvere ogni collegamento rispetto alla matrice flat inclusa dalla coppia **(type,id)**, quindi leggere gli attributi della risorsa corrispondente.
5. Inspect le relazioni della risorsa corrispondente o il relativo elenco di campi. Estende il percorso di inclusione originale con un punto e il **nome della relazione successiva**, non il tipo, l&#39;ID o il nome dell&#39;attributo.
6. Ripetere l&#39;operazione solo per le informazioni effettivamente necessarie. La profondità del percorso di inclusione è limitata a sette segmenti; un percorso valido sotto il profilo sintattico non sovrascrive tuttavia le autorizzazioni, i dati non disponibili, le restrizioni degli endpoint o la configurazione delle funzionalità.

Alcuni esempi elencano esplicitamente i percorsi principali insieme a percorsi più profondi per garantirne la leggibilità. Non fare affidamento su un ordine presunto in incluso. Una risposta composta più profonda rimane **piatta al livello superiore incluso**; ALM non deve nidificare l’oggetto abilità completo all’interno dell’oggetto skillLevel completo.

#### Grammatica del percorso: solo nomi delle relazioni

| Includi valore | Interpretazione |
| --- | --- |
| **badge,modello** | Due relazioni di pari livello dal badge utente primario |
| **model.skill** | Segui il modello, quindi la relazione di abilità del livello di abilità incluso |
| **data.relations.model** | Errore: le chiavi del contenitore delle risposte JSON non includono segmenti di percorso |
| **model.attributes.name** | Errato: il nome è un attributo da leggere dopo la risoluzione dell&#39;oggetto correlato |
| **included.model** | Errato: incluso è un contenitore di risposta, non una relazione |
| **model.skillLevel** | Non è possibile selezionare il tipo di modello. Utilizzare il tipo di risorsa restituito effettivo e il relativo elenco di relazioni. |

Una virgola significa &quot;includi anche questo percorso separato&quot;. Punto significa &quot;continuare lungo questa catena di relazioni&quot;. Una stringa **modelType** è un suggerimento sulla forma della risorsa modello e non è una relazione o un segmento di inclusione.

#### Aggiungi include senza modificare la richiesta

Quando aggiungi `include`, mantieni i filtri, l&#39;ordinamento e le dimensioni di pagina originali. Quando modificate i percorsi di inclusione, iniziate dalla prima pagina e mantenete gli stessi percorsi anche durante la lettura delle pagine rimanenti.

#### Dati mancanti e include non supportate

- Non è inclusa alcuna chiave per una risposta pulita ed è normale. Nessun legame di relazione su una risposta pulita non è una garanzia universale di &quot;nessuna relazione&quot;.
- Se una relazione è esplicitamente null/vuota, è possibile che non vi sia alcun record associato in questo contesto. Se è presente un collegamento valido ma manca l&#39;oggetto completo, gestirlo come non risolto anziché fare finta che i relativi attributi esistano.
- Un errore durante il caricamento di una risorsa inclusa non sempre genera una risposta di errore. `included` può essere parziale. Confrontare ogni collegamento in `data` con `included` prima di basarsi sul risultato.
- Un modello con relazioni di per sé non dimostra che **questo endpoint/ruolo** supporti include. Controllare innanzitutto la tabella dei parametri dell&#39;endpoint.
- Non costruire endpoint di follow-up mediante la pluralizzazione di ID di tipo o la divisione. Utilizzare solo API di dettaglio documentate separatamente per la famiglia di risorse restituita e il ruolo consentito o un collegamento correlato supportato. Prima di inviare un token di connessione a un URL restituito, applica i criteri di origine e autorizzazione approvati.
- Nomi di relazioni non validi possono produrre MODEL\_PATH\_DOESNT\_EXIST; percorsi troppo profondi possono produrre TOO\_LONG\_MODEL\_PATH. Altre restrizioni degli endpoint possono avere esito negativo come BAD\_REQUEST. Inspect ha inserito dei campi di errore effettivi anziché presupporre che ogni risposta contenga una proprietà di errore semplice.
- L’opzione Includi riduce una pagina più grande consentita al limite normale di 10 record. Inizia con page\[limit]=10 e mantieni la normale impaginazione; l’inclusione di una raccolta correlata non prova che ogni record correlato sia restituito senza i propri limiti.
- Si tratta di procedure dettagliate di lettura, non di una prova di apprendimento completato, di una credenziale acquisita, dell’idoneità corrente o dell’autorizzazione a esporre pubblicamente i dati.

#### Mappa supporto-inclusione endpoint badge

| Funzionamento | Includi pubblicati per | Prima espansione/percorso più profondo | Leggi dal risultato |
| --- | --- | --- | --- |
| GET/distintivi | Nessuno dei ruoli | Nessuno: le definizioni dei badge non hanno relazioni | data\[].attributes.name/imageUrl/state |
| GET /badges/{id} | Nessuno dei ruoli | Nessuno | data.attributes.name/imageUrl/state |
| GET /users/{userId}/userBadges | Se stesso Allievo; Amministratore | badge,model; quindi un percorso appropriato per il tipo di modello riportato di seguito | Ogni dato\[].relations.model.data; risolvi in incluso |
| GET /users/{userId}/userBadges/{id} | Se stesso Allievo; Amministratore | badge,model; quindi un percorso appropriato per il tipo di modello riportato di seguito | data.relations.model.data; risolvi in incluso |
| GET /users/{userId}/learningObjects/{loId}/userBadges | Solo amministratore | badge,modello; percorsi dei modelli di oggetti di apprendimento | Collegamento al modello di ogni riconoscimento; non solo il distintivo configurato |

Impossibile espandere una chiamata clean /badges o /badges/{id} per mostrare chi ha ottenuto un badge: in queste operazioni non è presente alcuna relazione inversa o parametro include. Utilizzare un&#39;operazione userBadge consentita per ciascun utente per i dati di riconoscimento. Non costruire include=users o include=userBadges in una chiamata di definizione badge.

#### Esempio di distintivo A: richiamo dettagliato pulito, senza inclusione

Utilizza l’ID utente e l’ID riconoscimento restituiti per l’account autorizzato. L’esempio seguente mostra un distintivo ottenuto raggiungendo un livello di abilità. Alcune risposte omettono i dettagli delle relazioni fino a quando non vengono richieste.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1065991_COMPETENCY_279445_1
```

```json
{
  "data": {
    "id": "48213_1065991_COMPETENCY_279445_1",
    "type": "userBadge",
    "attributes": {
      "dateAchieved": "2026-06-02T10:15:00.000Z",
      "modelType": "skillLevel"
    }
  }
}
```

Leggi **data.type = userBadge** e **data.attributes.modelType = skillLevel**. Indica la famiglia di modelli di reddito prevista, ma la risposta precedente non contiene **alcun identificatore di modello**. Non estrarne uno dall&#39;ID riconoscimento. L’elenco dei campi userBadge indica che il modello è una relazione, quindi il prossimo passaggio supportato è include=model.

#### Esempio di distintivo B: richiedi il modello

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1065991_COMPETENCY_279445_1?include=model
```

```json
{
  "data": {
    "id": "48213_1065991_COMPETENCY_279445_1",
    "type": "userBadge",
    "attributes": {
      "dateAchieved": "2026-06-02T10:15:00.000Z",
      "modelType": "skillLevel"
    },
    "relationships": {
      "model": {
        "data": {
          "id": "279445_1",
          "type": "skillLevel"
        }
      }
    }
  },
  "included": [
    {
      "id": "279445_1",
      "type": "skillLevel",
      "attributes": {
        "name": "Beginner",
        "level": "1"
      }
    }
  ]
}
```

1. Leggi **data.relations.model.data**: {type: skillLevel, id: 279445_1}.
2. Trova la voce in **included\[]** il cui tipo è skillLevel e id è 279445_1.
3. Leggete la voce **attributes.name** (Principiante) e **attributes.level** (&quot;1&quot;).
4. Un modello skillLevel ha una relazione **skill**. Se tale collegamento è assente in questa risposta abbreviata, confermarlo nel riferimento skillLevel; non concludere che l’abilità non ha un genitore solo dal collegamento omesso.

**non** leggete data.attributes.model.name, included.model o data.relations.model.attributes.name. Il concatenamento e la risorsa correlata completa sono strutture JSON separate.

#### Esempio di distintivo C: analizza l’abilità principale e i relativi livelli

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1065991_COMPETENCY_279445_1?include=badge,model,model.skill,model.skill.levels
```

```json
{
  "data": {
    "id": "48213_1065991_COMPETENCY_279445_1",
    "type": "userBadge",
    "attributes": {
      "dateAchieved": "2026-06-02T10:15:00.000Z",
      "modelType": "skillLevel"
    },
    "relationships": {
      "badge": {
        "data": {
          "id": "1065991",
          "type": "badge"
        }
      },
      "model": {
        "data": {
          "id": "279445_1",
          "type": "skillLevel"
        }
      }
    }
  },
  "included": [
    {
      "id": "1065991",
      "type": "badge",
      "attributes": {
        "name": "Cloud Security Fundamentals"
      }
    },
    {
      "id": "279445_1",
      "type": "skillLevel",
      "attributes": {
        "name": "Beginner",
        "level": "1"
      },
      "relationships": {
        "skill": {
          "data": {
            "id": "279445",
            "type": "skill"
          }
        }
      }
    },
    {
      "id": "279445",
      "type": "skill",
      "attributes": {
        "name": "Cloud Security"
      },
      "relationships": {
        "levels": {
          "data": [
            {
              "id": "279445_1",
              "type": "skillLevel"
            },
            {
              "id": "279445_2",
              "type": "skillLevel"
            }
          ]
        }
      }
    },
    {
      "id": "279445_2",
      "type": "skillLevel",
      "attributes": {
        "name": "Advanced",
        "level": "2"
      }
    }
  ]
}
```

Gli oggetti completi sono tutti di pari livello in **inclusi[]**. Attraversali come segue:

| Passaggio | Chiave di concatenamento da leggere | Corrispondenza dati/inclusa | Valore che sarà quindi possibile leggere |
| --- | --- | --- | --- |
| Assegnazione a distintivo configurato | data.relations.badge.data | badge, 1065991 | attributes.name |
| Riconoscimento al livello raggiunto | data.relations.model.data | skillLevel, 279445_1 | attributes.name / level |
| Livello raggiunto per competenza principale | skillLevel.relations.skill.data corrispondente | abilità, 279445 | attributes.name |
| Abilità principale ai suoi livelli | skill.relations.levels.data[] corrispondente | ogni skillLevel per tipo/ID | tutti gli attributi di livello.nome / livello |

Lo stesso skillLevel 279445_1 è il modello principale e uno dei livelli di abilità. Viene visualizzato una volta per volta in incluso in questo esempio; non si supponga mai di includere un oggetto per ogni occorrenza di relazione o un ordine di matrice specifico.

Un altro percorso di relazione supportato è **model.skill.levels.badge** (quattro segmenti) per richiedere distintivi configurati sui livelli dell’abilità. Alcuni livelli non dispongono di un badge configurato; questo non crea un badge né prova che sia stato ottenuto. Per ottenere una risposta chiara e composta, mantieni i percorsi principali.

#### Esempio di distintivo D: quando il modello è invece un oggetto di apprendimento

Se **attributes.modelType = learningObject** e il tipo restituito del collegamento del modello è learningObject, risolvere prima l&#39;oggetto e ispezionare **attributes.loType**. Corsi, programmi di apprendimento e certificazioni condividono il tipo di risorsa learningObject. Non hanno una relazione di abilità unica con skillLevel.

| Modello previsto | Percorsi successivi validi | Non la stessa cosa |
| --- | --- | --- |
| LivelloAbilità | model.skill; model.skill.levels; model.skill.levels.badge | modelType non è un segmento di relazione |
| learningObject | model.skills; model.skills.skillLevel; model.skills.skillLevel.skill | model.skill non è la raccolta di tag di abilità dell’LO |

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1067320_COURSE_3750881_4186917?include=badge,model
```

Utilizzare la prima richiesta per identificare il record collegato del riconoscimento. Per un distintivo ottenuto tramite un corso, un programma di apprendimento o una certificazione, utilizza l’ID restituito del riconoscimento prima di richiedere le relazioni tra gli oggetti di apprendimento di seguito.

```text
include=badge,model,model.skills,model.skills.skillLevel,model.skills.skillLevel.skill
```

Per un oggetto di apprendimento incluso, il nome visualizzato si trova in **attributes.localizedMetadata\[].name**, non in un flat attributes.name. Per una lista di riconoscimenti misti, la diramazione su ogni modello effettivo di concatenamento/tipo; non presumere che un percorso più profondo sia significativo per ogni riconoscimento. La validità del grafico di un percorso più profondo non garantisce la compilazione di un valore per ogni record, funzione o ruolo.

### Relazioni/attributi &quot;applicati&quot;

- Un campo contrassegnato con **\[imposto]** potrebbe avere ancora un valore vuoto o puntare a informazioni non disponibili per il chiamante. Controllare la relazione restituita e il record `included` corrispondente prima di leggere gli attributi correlati.
- **Né `badge` né `userBadge` dispongono di campi imposti.**
- Se `model` di `userBadge` viene risolto in un oggetto di apprendimento completo (corso/programma/certificazione), vengono applicati diversi campi dell&#39;oggetto *che*. Vedere la [tabella Oggetto di apprendimento](#learning-object-key-fields).

### Risposte di errore

Controllare lo stato della risposta e le informazioni sull&#39;errore restituite con la richiesta. I dettagli dell&#39;errore potrebbero essere visualizzati in `code`, `title`, `source.info` o `meta`. Non tutte le risposte contengono gli stessi campi. Associa il messaggio ai passaggi seguenti.

Gli errori di convalida delle richieste utilizzano normalmente HTTP 400 e i controlli del ruolo API utilizzano HTTP 401. Gli errori del servizio possono restituire altri stati, tra cui HTTP 503; non classificare ogni 5xx come risposta solo gateway. Inspect specifica lo stato HTTP effettivo e i campi degli errori disponibili.

>[!IMPORTANT]
>
>Correggere gli errori di convalida identificabili prima di riprovare. Un HTTP 400 generico non identifica di per sé la causa; ispezionare il messaggio e la configurazione di destinazione invece di presumere che ogni errore sia permanente.

#### Riferimento al codice di errore

Utilizza i nomi di errore riportati di seguito quando sono presenti nella risposta. I passaggi sono validi anche quando lo stesso problema viene descritto come messaggio.

#### Problema di accesso o token di accesso (`UNAUTHORIZED_ACCESS`, HTTP 401)

1. Verificare che la richiesta includa `Authorization: Bearer <access-token>` e che il token appartenga all&#39;account regionale corretto. Aggiorna un token scaduto tramite il flusso OAuth supportato.
2. Con HTTP 401 viene rifiutato anche un token le cui autorizzazioni concesse non corrispondono al ruolo richiesto dall&#39;endpoint. Chiedi all&#39;**Amministratore dell&#39;integrazione** di aprire **Applicazioni**, selezionare l&#39;applicazione e verificare le relative autorizzazioni di Allievo o Amministratore. Chiedere all&#39;**amministratore** di confermare che la persona che autorizza l&#39;applicazione abbia il ruolo richiesto e un account attivo.
3. Chiamare `GET /user` con il token per confermare l&#39;utente connesso prima di ripetere la richiesta originale. L’Autore non deve modificare il contenuto del corso per risolvere un problema relativo al token.

#### Record non disponibile (`OBJECT_DOESNT_EXIST`, HTTP 400)

1. Controllare l’host e l’account regionali, quindi copiare l’ID da una risposta a un elenco autorizzato. Utilizzare l&#39;ID completo e il tipo di risorsa corretto. Un record mancante o nascosto restituisce HTTP 400 anziché 404.
2. Chiedi all&#39;**Amministratore** di confermare che l&#39;utente o il badge sia presente nell&#39;account e che l&#39;Allievo disponga dell&#39;accesso previsto.
3. Chiedi all&#39;**Autore** di confermare che il contenuto associato al badge sia pubblicato e che l&#39;istanza prevista sia disponibile. Se il record viene eliminato o ritirato intenzionalmente, utilizzare il record disponibile appropriato anziché ripetere il tentativo con lo stesso ID.

#### L&#39;utente e il record non corrispondono (`USER_MISMATCH`, `INCORRECT_FIELD_VALUE` o un messaggio di proprietà)

1. Utilizzare `GET /user` per identificare il chiamante corrente. Per l’accesso autonomo solo per gli Allievi, utilizza tale ID utente. Per una richiesta di amministratore, conferma che il record del badge appartenga all’utente nell’URL.
2. Chiedi all’**Amministratore** di confermare l’Allievo previsto in **Utenti** e i suoi risultati. Copia gli ID record dall’API di lettura specifica dell’utente appropriata invece di crearli.
3. Correggere la coppia utente/record e riprovare. Una modifica del ruolo Autore o Interfaccia utente non può rimuovere la restrizione per la sola autenticazione dei token degli Allievi.

#### Valore o tipo di dati non accettato (`FIELD_TYPE_INCORRECT`, `INCORRECT_FIELD_VALUE` o HTTP 400)

1. Controllare il nome del parametro, le maiuscole, i valori consentiti e il formato nella tabella degli endpoint. Invia un numero come numero e gli ID come stringhe.
2. Se il valore proviene dalla configurazione dell&#39;account, chiedere all&#39;**amministratore** di confermare le scelte consentite. Se si riferisce a un corso, un modulo, un’abilità o un’istanza, chiedi all’**Autore** di verificare che l’elemento sia configurato come previsto.
3. Recupera gli ID aggiornati tramite l’API di lettura appropriata e riprova una volta corretta la richiesta. Non modificare le impostazioni dell&#39;account non correlate per passare un valore non valido.

#### Percorso informazioni correlate non disponibile (`MODEL_PATH_DOESNT_EXIST`)

1. Rimuovere `include` e confermare che la chiamata di base ha esito positivo. Verificare che l&#39;endpoint e il ruolo supportino `include`.
2. Utilizza le relazioni di risposta e il modello nel riferimento API Swagger per aggiungere una relazione alla volta. Utilizzare solo nomi di relazione, non `data`, `included`, nomi di attributo o ID.
3. Se il percorso è valido ma un valore correlato è vuoto, chiedere all&#39;**Autore** di verificare l&#39;abilità, il badge, l&#39;istanza o l&#39;associazione di contenuto applicabile. Chiedi all&#39;amministratore **di controllare l&#39;accesso.** Una modifica della configurazione non può rendere valido un nome di relazione non supportato.

#### Percorso di inclusione troppo lungo (`TOO_LONG_MODEL_PATH`)

1. Contare i nomi delle relazioni separate da punti in ogni percorso di inclusione separato da virgole. Mantieni ogni tracciato all&#39;interno di sette segmenti.
2. Dividi una richiesta lunga in una più piccola include e una chiamata di dettaglio supportata separatamente. Mantieni lo stesso account e le stesse autorizzazioni utente.
3. Non è necessaria alcuna modifica dell’interfaccia utente di Amministratore o Autore per la lunghezza del percorso. Confermare l&#39;accesso separatamente se la richiesta più breve non riesce ancora a recuperare l&#39;elemento correlato.

#### Sono stati forniti troppi ID (`BAD_REQUEST`; messaggio: il numero massimo di ID che è possibile passare alla volta è 10)

1. Contare gli ID inviati, inclusi i duplicati. Mantieni ogni richiesta al massimo a 10 ID e utilizza il formato separato da virgole esatto richiesto dall’endpoint.
2. Rimuovere voci vuote, parentesi quadre o virgolette da elenchi di query separati da virgole.
3. Suddividere le ricerche più grandi in batch. Nessuna impostazione Amministratore o Autore aumenta questo limite di richieste.

#### Le dimensioni di pagina richieste sono troppo grandi (`PAGE_LIMIT_OVER_MAX`)

1. Imposta `page[limit]=10` e riprova. Qualsiasi richiesta con `include` è limitata a 10 record per pagina.
2. Durante la lettura delle pagine successive, mantieni gli stessi ruoli, filtri e valori di continuazione supportati. Controllare il riferimento all&#39;API Swagger prima di utilizzare una pagina più grande senza `include`.
3. Un Amministratore o un Autore non deve modificare alcuna impostazione di contenuto. In caso di limitazioni o limitazioni persistenti, chiedere all&#39;**Amministratore dell&#39;integrazione** di controllare il traffico dell&#39;applicazione e contattare il supporto Adobe Learning Manager quando necessario.

#### Il metodo o le intestazioni non vengono accettati (HTTP 400; è possibile che si verifichino anche altri stati HTTP)

HTTP 400 può utilizzare i titoli esatti `Method Not Supported` o `Unsupported Media Types`. Uno stato diverso non identifica di per sé quale servizio lo ha restituito.

1. Verifica che ogni richiesta di distintivo utilizzi `GET` e che l&#39;intestazione `Accept` consenta `application/vnd.api+json`. Non inviare un corpo della richiesta.
2. Verificare l&#39;URL rispetto alla tabella endpoint, inclusi gli ID utente e record.
3. Non è richiesta alcuna modifica del contenuto Autore o Amministratore. Chiedere all&#39;**Amministratore dell&#39;integrazione** di controllare un proxy o un middleware solo se riscrive il metodo o le intestazioni.

#### Le richieste sono limitate (HTTP 429)

1. Sospendi le richieste e segui `Retry-After` quando viene restituito. Consulta [Limiti di frequenza](#rate-limits) per i limiti degli Allievi applicabili a ciascun endpoint.
2. Chiedi all&#39;**Amministratore dell&#39;integrazione** di controllare i processi paralleli, i polling ripetuti e altre applicazioni che utilizzano lo stesso account. Ridurre le richieste parallele e utilizzare il paging o i batch entro i limiti supportati.
3. Riprova con un ritardo limitato. L’Autore non deve modificare i contenuti di apprendimento.

#### Impossibile completare la richiesta (`ERROR_OTHER`, `ERROR_INTERNAL` o HTTP 5xx)

1. Registra lo stato della risposta, il messaggio di errore e qualsiasi ID di richiesta. Rimuovi token, segreti, URL firmati e dati personali prima di condividere la diagnostica.
2. Per una risposta HTTP 5xx, riprovare dopo una breve attesa limitata. Per un HTTP 400 con un titolo di errore generico, esaminare la destinazione e le informazioni disponibili. Correggere gli errori di richiesta identificati; verificare un errore inspiegabile prima di ripeterlo.
3. Chiedere all&#39;**amministratore** di controllare il record di destinazione e all&#39;**autore** di controllare il contenuto correlato quando il messaggio identifica un problema di contenuto. Se il problema persiste, contatta il supporto Adobe Learning Manager con la richiesta e la risposta redatta.

#### L’apprendimento è stato completato, ma manca un badge acquisito

1. Conferma gli ID dell’Allievo e dell’oggetto di apprendimento e verifica `userBadges` dell’Allievo invece dell’elenco di badge dell’account. Nell’endpoint per oggetto di apprendimento (endpoint 5), l’ID dell’oggetto di apprendimento deve includere il relativo prefisso di tipo e un Allievo senza alcun riconoscimento per tale oggetto di apprendimento riceve un errore HTTP 400, non un elenco vuoto. Negli altri endpoint, un elenco di risultati riusciti vuoto indica che non è stato restituito alcun riconoscimento corrispondente.
2. Chiedi all’**Amministratore** di aprire **Distintivi** e conferma il distintivo, quindi controlla l’Allievo e il corso o l’istanza del programma di apprendimento previsti. Conferma che il badge è stato configurato per l’istanza corretta e quando è stato allegato.
3. Chiedi all&#39;**Autore** di controllare i requisiti di completamento del corso o il livello di abilità associato al risultato. Conferma il completamento effettivo dell’Allievo. L’assegnazione di un distintivo all’Allievo che ha completato il corso dipende dal comportamento del tuo account; per confermare, rivolgiti a un Allievo di prova. Non creare un riconoscimento modificando la richiesta di lettura.

#### Un URL di asserzione restituisce JSON invece di un&#39;immagine badge o di un PDF

1. Utilizzare `assertionUrl` per informazioni sul riconoscimento. Utilizza il badge incluso `imageUrl` solo per la grafica configurata; non è necessariamente un badge scaricabile specifico dell’Allievo.
2. Chiedi all’**Amministratore** di controllare il badge guadagnato dell’Allievo nell’esperienza dell’Allievo e di utilizzare il flusso di lavoro di download o esportazione dei badge supportato. Se viene utilizzato un provider esterno, verificare che le opzioni di connessione e condivisione siano disponibili.
3. Non modificare l&#39;estensione dell&#39;URL. Non è richiesta alcuna modifica del contenuto dell’Autore per correggere il presupposto di un download JSON versus file.

### Esempi di risposta

Utilizzare lo stato HTTP ed eventuali dettagli nella risposta per scegliere i passaggi di risoluzione dei problemi appropriati. L’esempio seguente mostra una risposta di errore. Non è necessario analizzare una risposta vuota come JSON.

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {"info": "6210"}
}
```

## Riferimento: tabelle dei campi oggetto

Glossario condiviso per ogni campo e relazione tra i cinque punti finali. Le sezioni degli endpoint fanno riferimento qui.

### Badge: campi

| Campo | Valore di esempio | Significato |
| --- | --- | --- |
| `id` | `6210` | Identificatore univoco della definizione del badge |
| `type` | `badge` | Sempre `badge` |
| `name` | `Cloud Security Fundamentals` | Nome visualizzato agli amministratori e agli allievi |
| `imageUrl` | `https://cdn.example.adobelearningmanager.com/badges/6210.png` | URL ospitato della grafica del badge |
| `state` | `Active` | Stato ciclo di vita: `Active` (ancora associabile/ottenibile), `Retired` (non più associabile di recente) o `Deleted`. Le chiamate degli Allievi restituiscono solo `Active` e `Retired` distintivi; le chiamate degli Amministratori possono restituire ogni stato |
| `externalBadgeId` | *(vuoto se non collegato)* | ID del modello di badge nel servizio di badge esterno connesso; presente solo se il badge è collegato a tale servizio |
| `externalBadgeProvider` | *(vuoto se non collegato)* | Nome del servizio di badge esterno a cui è collegato il badge (ad esempio, Credendo); vuoto se non collegato esternamente. La condivisione di Badgr non imposta questo campo |

Relazioni: **nessuna**. Campi imposti: **nessuno**.

### UserBadge: campi

| Campo | Valore di esempio | Significato |
| --- | --- | --- |
| `id` | `48213_1067320_COURSE_3750881_4186917` | Identificatore univoco di questo record di badge guadagnato. **Una stringa composta, non un numero sequenziale**. Vedere la nota seguente |
| `type` | `userBadge` | Sempre `userBadge` |
| `assertionUrl` | `https://cdn.example.adobelearningmanager.com/assertions/48213_1067320_COURSE_3750881_4186917.json` | URL del codice JSON dell’asserzione Open Badges che descrive il riconoscimento; non un’immagine badge eseguita i baking o un URL di download PDF. L’accesso e la verifica indipendente dipendono dall’emittente/fornitore |
| `dateAchieved` | `2026-06-02T10:15:00.000Z` | Quando l’Allievo ha ottenuto il badge (ISO 8601, UTC). Un record senza questo valore rappresenta un badge che l’Allievo non ha ancora ottenuto |
| `expiryDate` | *(omesso se non viene restituito alcun valore)* | Data di scadenza del riconoscimento quando fornita; non dedurre una policy di scadenza da un valore assente |
| `modelType` | `learningObject` | Come è stato ottenuto il badge: `learningObject` (corso, programma di apprendimento o certificazione) o `skillLevel` (raggiungimento di un livello in un&#39;abilità) |

Campi imposti: **nessuno**.

#### Informazioni sul formato ID `userBadge`

L’ID è costituito da diversi segmenti uniti da un carattere di sottolineatura. Due esempi:

| ID esempio | Acquisiti tramite |
| --- | --- |
| `48213_1067320_COURSE_3750881_4186917` | Un corso |
| `48213_1065991_COMPETENCY_279445_1` | Un livello di abilità |

- Il **primo segmento** è l’ID utente dell’Allievo.
- Partway through è un **marcatore di tipo** — `COURSE`, `LP` (programma di apprendimento), `CERTIFICATION` o `COMPETENCY` (livello di abilità) — più granulare di `modelType`.
- I segmenti rimanenti sono numeri di riferimento il cui conteggio e significato differiscono in base al tipo.

**Considera l&#39;intero ID come una stringa.**

- Utilizzare l&#39;ID completo esattamente come viene restituito. Le sue singole parti non sono supportate come metodo per creare ID per altre richieste.
- I numeri di riferimento incorporati non corrispondono agli ID pubblici utilizzati altrove (ad esempio, nella relazione `model`).
- Il formato potrebbe cambiare senza preavviso.

Utilizzalo solo per identificare e richiedere nuovamente lo stesso record (ad esempio, in `GET /users/{userId}/userBadges/{id}`). Non dividerlo per estrarre un ID corso, un ID abilità o un ID badge per altre chiamate API.

### UserBadge: relazioni

| Relazione | Risolve in | Significato |
| --- | --- | --- |
| `badge` | `badge` | A quale definizione di badge (nome/grafica) si riferisce questo premio |
| `learner` | `user` | Quale Allievo ha ottenuto? |
| `model` | `learningObject` **o** `skillLevel` | Il corso/programma/certificazione, o livello di abilità, attraverso cui è stato ottenuto il badge. Controlla il campo `modelType` di pari livello per sapere quale forma aspettarsi |

### Allievo (utente): campi chiave restituiti con `include=learner`

| Campo | Valore di esempio | Significato |
| --- | --- | --- |
| `id` | `48213` | Identificatore univoco dell&#39;utente |
| `type` | `user` | Sempre `user` |
| `name` | `Jordan Lee` | Nome visualizzato |
| `email` | `jordan.lee@example.com` | Indirizzo e-mail |
| `avatarUrl` | `https://.../avatar.png` | URL immagine profilo |
| `roles` | `["Learner"]` | Ruoli ricoperti: Amministratore, Autore, Manager, Allievo, Amministratore di integrazione (può essere più di un) |
| `state` | `ACTIVE` | È stato restituito il valore del ciclo di vita dell&#39;utente. Conservare le maiuscole e le minuscole invece di copiare le etichette di stato per la definizione del badge |
| `userType` | `Internal` | `Internal` o `External` |
| `userUniqueId` | `E1234567` | ID univoco dell&#39;organizzazione per questa persona (ad esempio, ID dipendente) |
| `pointsEarned` / `pointsRedeemed` | `1200` / `300` | Totali di gamification restituiti; una sola impostazione di visualizzazione disabilitata non determina l’assenza dei campi. |
| `gamificationEnabled` | `true` | Indica se i punti/classifica sono attivi per questo utente |
| `profile` | `Sales` | Profilo/segmento organizzativo |
| `bio` | *(testo libero)* | Biografia autografa, se impostata |
| `uiLocale` / `contentLocale` | `en_US` | Lingua preferita per l&#39;interfaccia ALM / per i contenuti |
| `timeZoneCode` | *(codice restituito)* | Codice del fuso orario ALM registrato da una risposta utente autorizzata; non dedurne il valore da un nome visualizzato |
| `lastLoginDate` | `2026-07-18T09:00:00.000Z` | Ora ultimo accesso |
| `preferredResolution` | `1080px` | Risoluzione di riproduzione video preferita |
| `fields` / `metadata` | *(oggetto)* | Campi/attributi utente personalizzati definiti dall’account |
| `manager` | *(relazione)* → `user` | Responsabile di questa persona, se assegnato |
| `account` | *(relazione)* → `account` | Account ALM a cui appartiene questo utente |

Campi imposti: **nessuno**.

### Abilità: campi

Rilevante quando `model` di un badge viene risolto tramite un livello di abilità.

| Campo | Valore di esempio | Significato |
| --- | --- | --- |
| `id` | `410` | Identificatore univoco dell’abilità |
| `type` | `skill` | Sempre `skill` |
| `name` | `Spreadsheet Analysis` | Nome visualizzato |
| `description` | *(testo libero)* | Descrizione creata dall&#39;amministratore |
| `state` | `Active` | `Active` o `Retired` |
| `levels` | *(relazione)* → elenco di `skillLevel` | Ogni livello di esperienza definito in base a questa competenza |

### Livello di competenza: campi

| Campo | Valore di esempio | Significato |
| --- | --- | --- |
| `id` | `410_2` | Identificatore di risorse di livello e competenza; utilizza il valore restituito dall’API delle abilità |
| `type` | `skillLevel` | Sempre `skillLevel` |
| `name` | `Advanced` | Nome visualizzato |
| `level` | `"2"` | Identificatore a livello con valori di stringa all’interno della sua competenza |
| `maxCredits` | `30.0` | Numero massimo di crediti concessi per il raggiungimento di questo livello |
| `skill` | *(relazione)* → `skill` | Abilità principale |
| `badge` | *(relazione)* → `badge` | Il badge (se presente) allegato a questo livello |

### Abilità oggetto di apprendimento: campi

Il collegamento tra un corso/programma/certificazione e un tag di abilità su di esso.

| Campo | Valore di esempio | Significato |
| --- | --- | --- |
| `id` | `course:77341_410` | Identificatore di abilità oggetto di apprendimento restituito dalla relazione di abilità oggetto di apprendimento |
| `type` | `learningObjectSkill` | Sempre `learningObjectSkill` |
| `credits` | `10.0` | Crediti che questo oggetto di apprendimento contribuisce all’abilità |
| `learningObjectId` | *(stringa fornita)* | Identificatore di learning object associato; utilizzare i valori restituiti anziché inventare un formato |
| `skillLevel` | *(relazione)* → `skillLevel` | Livello di abilità considerato dal completamento di questo oggetto di apprendimento |

### Oggetto di apprendimento: campi chiave

Corso/programma di apprendimento/certificazione, pertinente quando `model` di un badge viene risolto in uno. L’elenco completo dei campi appartiene alla documentazione separata dell’API dell’oggetto di apprendimento di ALM; i campi più rilevanti sono:

| Campo / relazione | Valore di esempio | Significato | Applicato? |
| --- | --- | --- | --- |
| `id` | `course:77341` | Identificatore di oggetto di apprendimento pubblico con prefisso di tipo | — |
| `type` | `learningObject` | Sempre `learningObject` (tipo specifico in `loType`) | — |
| `loType` | `course` | `course`, `learningProgram`, `certification` o `jobAid` | — |
| `imageUrl` | *(URL)* | Immagine in miniatura | — |
| `state` | `Published` | `Published` o `Expired` | — |
| `dateCreated` / `datePublished` | *(data)* | Quando creato/pubblicato | — |
| `duration` | `3600` | Durata totale in secondi (attualmente la durata combinata dei moduli a ritmo personalizzato) | — |
| `authorNames` | `["Jane Author"]` | Nomi degli autori | — |
| `uniqueId` | *(testo)* | Codice di riferimento dell&#39;organizzazione per questo elemento | — |
| `localizedMetadata` | *(matrice, una voce per lingua)* | Nome di visualizzazione, descrizione e panoramica effettivamente attivi. **Nessun campo `name` flat**: leggere la voce corrispondente alla lingua desiderata (o all&#39;impostazione predefinita dell&#39;account) | — |
| `catalogs` | `["Onboarding"]` | Cataloghi a cui appartiene questo elemento | **Sì** |
| `catalogLabels` | *(matrice)* | Etichette/tag del catalogo personalizzati | **Sì** |
| `sections` | *(matrice, solo programmi di apprendimento)* | Sezioni ordinate che costituiscono un programma di apprendimento | **Sì** |
| `authors` | *(relazione)* → elenco di `user` | Gli autori | No |
| `skills` | *(relazione)* → elenco di `learningObjectSkill` | Abilità con tag per questo elemento. Per un programma di apprendimento o una certificazione, questo **aggrega già** le abilità di ogni elemento secondario, senza bisogno di camminare ogni subLO | No |
| `instances` | *(relazione)* → elenco di `learningObjectInstance` | Istanze dell&#39;elemento (ad esempio, pianificazioni diverse dello stesso corso) | **Sì** |
| `subLOs` | *(relazione)* → elenco di `learningObject` | Elementi secondari (ad esempio, corsi all’interno di un programma di apprendimento) | **Sì** |

>[!NOTE]
>
>loType` can be `jobAid` elsewhere in the ALM API, but this guide covers badges earned through `course`, `learningProgram`, or `certification` only. The per-learning-object badge endpoint (Endpoint 5) rejects `jobAid&grave; ID.

## Endpoint 1: GET /badges

| | |
| --- | --- |
| **Scopo** | Elencare tutti i distintivi nel catalogo dei distintivi dell’account (nome, grafica, stato del ciclo di vita, non chi li ha ottenuti) |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/badges` |
| **Chi può chiamarlo** | Token di Allievo e Amministratore |
| **Restituzioni** | Elenco dei record [Badge](#badge-fields) |
| **`include`** | ❌ non supportato (il badge non ha relazioni) |

### Parametri di query

| Parametro | Tipo | Necessario | Predefinito | Note |
| --- | --- | --- | --- | --- |
| `page[offset]` | numero intero | No | `0` | Indice iniziale della pagina |
| `page[limit]` | numero intero | No | `10` | Valore predefinito 10. In questo elenco possono essere accettate pagine più grandi (fino a 100); questa guida ne utilizza 10 per il comportamento portatile |
| `sort` | stringa | No | `name` | `name`, `-name` |
| `ids` | matrice | No | — | ID badge separati da virgole; **max 10**. I parametri di paging non vengono applicati quando viene fornito `ids` |

### Richiesta di esempio

```http
GET https://learningmanager.adobe.com/primeapi/v2/badges?page[limit]=10&sort=-name
Authorization: Bearer <token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Risposta

Elenco dei record dei distintivi con i campi: `id`, `type`, `name`, `imageUrl`, `state`, `externalBadgeId`, `externalBadgeProvider`.

### Amministratore e Allievo

- Gli attributi restituiti sono **identici** per entrambi i ruoli.
- Le chiamate **Learner-context** restituiscono solo i badge con `state` uguale a `Active` o `Retired`.
- **Le chiamate Admin-context** sono **non filtrate per stato** e possono anche restituire `Deleted` distintivi. Gestisci ogni valore `state` nella tua integrazione (vedi [Caveat 4](#important-usage-notes)).

### Risoluzione di un errore di richiesta

1. Controlla i dettagli dell&#39;errore e segui i passaggi corrispondenti in [Risposte di errore](#error-responses). Conferma token, area geografica, utente e ID record.
2. Chiedi all’Amministratore di aprire i distintivi e conferma le definizioni dei distintivi e il loro stato corrente.
3. Non è richiesta alcuna modifica da parte dell’Autore per errori di paging, ordinamento o formato ID dei cataloghi.

### Possibili errori

`UNAUTHORIZED_ACCESS` (token mancante/non valido); `BAD_REQUEST` (messaggio: il numero massimo di ID che è possibile passare alla volta è 10) (più di 10 valori in `ids`). Consulta [Riferimento al codice di errore](#error-code-reference).

## Endpoint 2: ottieni un badge in base all&#39;ID {#get-badges}

**`GET /badges/{id}`**

| | |
| --- | --- |
| **Scopo** | Dettagli completi di un singolo badge: nome, URL immagine, stato corrente |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/badges/{id}` |
| **Chi può chiamarlo** | Token di Allievo e Amministratore |
| **Restituzioni** | Un singolo record [Badge](#badge-fields) |
| **`include`** | ❌ non supportato |

### Parametri tracciato

| Parametro | Tipo | Necessario | Note |
| --- | --- | --- | --- |
| `id` | stringa | Sì | ID del badge |

### Richiesta di esempio

```http
GET https://learningmanager.adobe.com/primeapi/v2/badges/6210
Authorization: Bearer <token>
```

### Filtro stato

La ricerca di record singolo segue la stessa regola di stato dell&#39;endpoint di elenco (vedere [Errore 4](#important-usage-notes)):

- **Token Allievo:** una definizione eliminata non è disponibile. A differenza dell&#39;endpoint di elenco, questa ricerca con ID singolo restituisce HTTP 400 `OBJECT_DOESNT_EXIST` con titolo `Object doesn't exist` quando la definizione richiesta manca o è filtrata.
- **Token amministratore:** il badge viene restituito in qualsiasi `state`.

### Risoluzione di un errore di richiesta

1. Controlla i dettagli dell&#39;errore e segui i passaggi corrispondenti in [Risposte di errore](#error-responses). Conferma token, area geografica, utente e ID record.
2. Chiedi all’Amministratore di aprire Distintivi e conferma che l’ID del badge appartiene a questo account.
3. Utilizza un ID badge dall’elenco degli account; un ID premio userBadge è un identificatore diverso.

### Possibili errori

| Scenario | Codice di errore | Stato HTTP |
| --- | --- | --- |
| ID nel percorso inesistente | `OBJECT_DOESNT_EXIST` | **400** (non 404) |
| Token mancante/non valido | `UNAUTHORIZED_ACCESS` | 401 |

## Endpoint 3: Elenca i record dei badge per un utente {#get-user-badges}

| | |
| --- | --- |
| **Scopo** | Elenca i record dei badge per un utente nell’intero account (corsi, programmi di apprendimento, certificazioni e livelli di abilità combinati in un unico elenco). I distintivi guadagnati hanno un valore `dateAchieved`. L&#39;elenco può inoltre contenere i distintivi che l&#39;utente non ha ancora ottenuto. Vedere [Record ottenuti e non ancora ottenuti](#earned-and-not-yet-earned-records) |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/users/{userId}/userBadges` |
| **Chi può chiamarlo** | Amministratore (qualsiasi `userId`); Allievo (**proprietario solo di `userId`** — imposto rigorosamente) |
| **Restituzioni** | Elenco dei record [UserBadge](#userbadge-fields) |
| **`include`** | ✅ `badge`, `learner`, `model` (e percorsi più profondi) |

### Parametri tracciato

| Parametro | Tipo | Necessario | Note |
| --- | --- | --- | --- |
| `userId` | stringa | Sì | L&#39;utente di cui si desidera registrare il badge |

### Record acquisiti e non ancora acquisiti

Considera un record `userBadge` come **guadagnato solo quando `dateAchieved` ha un valore**. Gli endpoint `userBadges` restituiscono anche record per i distintivi non ottenuti dall&#39;utente. Questi vengono restituiti come record ordinari senza un valore `dateAchieved`:

- un’iscrizione ancora in corso, in un’istanza di corso o programma di apprendimento a cui è allegato un badge;
- un livello di abilità a cui è allegato un badge.

Filtra `dateAchieved` nell&#39;applicazione quando sono necessari solo i distintivi acquisiti. La stessa regola si applica a `GET /users/{userId}/userBadges/{id}` e all&#39;elenco degli oggetti di apprendimento nell&#39;endpoint 5.

### Parametri di query

| Parametro | Tipo | Necessario | Predefinito | Note |
| --- | --- | --- | --- | --- |
| `include` | stringa | No | — | Consulta il drill-down delle relazioni riportato di seguito |
| `page[offset]` | numero intero | No | `0` | Solo ruolo Allievo: avvio dell’indice. Il ruolo di amministratore lo ignora. |
| `page[limit]` | numero intero | No | `10` | Utilizzare 10 con `include` (il massimo quando si utilizza `include`). È possibile accettare pagine più grandi senza `include` |
| `page[cursor]` | stringa | No | — | Solo ruolo di amministratore: cursore di continuazione, non una posizione salvata per una sincronizzazione successiva |
| `sort` | stringa | No | `dateAchieved` | `dateAchieved`, `-dateAchieved` |
| `ids` | matrice | No | — | ID userBadge specifici; **max 10**. I parametri di paging non vengono applicati quando viene fornito `ids` |

### Perforazione profonda tre livelli

`model` è **collegato**, pertanto il percorso di inclusione utile dipende da `modelType`.

**A. Acquisiti tramite un livello di abilità (`modelType = "skillLevel"`)**

```text
include=badge,learner,model,model.skill,model.skill.levels
```

Risolve: il distintivo → Allievo → il livello di abilità raggiunto → l’abilità principale di quel livello → ogni livello sotto quell’abilità (abilita &quot;sei al livello 2 di 4, ecco cosa viene dopo&quot;).

**B. Acquisiti tramite un corso/programma di apprendimento/certificazione (`modelType = "learningObject"`)**

```text
include=badge,learner,model,model.skills,model.skills.skillLevel
```

Risolve: il distintivo → l’Allievo → l’oggetto di apprendimento completato → le abilità a cui è stato assegnato un tag → il livello di abilità accreditato da ogni tag di abilità.

### Richiesta di esempio

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges?include=badge,learner,model&sort=-dateAchieved&page[limit]=10
Authorization: Bearer <token>
```

### Risposta

Un elenco di record UserBadge. Con `include=badge,learner,model`, la risposta contiene anche i record completi Badge, Allievo (utente) e Modello (ciascuno a `learningObject` o `skillLevel`, per `modelType`), utilizzando la sezione [Riferimento: tabelle dei campi oggetto](#reference-object-field-tables).

### Amministratore e Allievo

- Forma attributo identica.
- **Token Allievo:** nel percorso è presente solo il relativo ID utente. Qualsiasi altro errore di → ID, anche con un token valido.
- **Il token di amministrazione:** richiede un utente esistente nell&#39;account. Un elenco di riconoscimenti vuoto non stabilisce l&#39;esistenza dell&#39;utente. Confermare l&#39;utente tramite `GET /users/{id}` prima di interpretare il risultato.
- I batch dell&#39;Allievo e dell&#39;Amministratore normale richiedono che ogni ID riconoscimento fornito appartenga all&#39;utente nell&#39;URL. Un batch non corrispondente restituisce `INCORRECT_FIELD_VALUE`.

### Risoluzione di un errore di richiesta

1. Controlla i dettagli dell&#39;errore e segui i passaggi corrispondenti in [Risposte di errore](#error-responses). Conferma token, area geografica, utente e ID record.
2. Chiedi all’Amministratore di confermare l’Allievo e il distintivo.
3. Chiedi all’Autore di verificare l’istanza del corso o il raggiungimento del livello di abilità desiderato e il completamento effettivo quando manca un riconoscimento.

### Possibili errori

`USER_MISMATCH` · `BAD_REQUEST` (messaggio: il numero massimo di ID che possono essere passati alla volta è 10) · `MODEL_PATH_DOESNT_EXIST` / `TOO_LONG_MODEL_PATH` (`include` non validi) · `UNAUTHORIZED_ACCESS`. Consulta [Riferimento al codice di errore](#error-code-reference).

## Endpoint 4: ottieni un record di badge per un utente {#get-users-userbadges}

| | |
| --- | --- |
| **Scopo** | Un record specifico del distintivo ottenuto in modo dettagliato |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/users/{userId}/userBadges/{id}` |
| **Chi può chiamarlo** | Amministratore (qualsiasi utente); Allievo (solo se stesso, come Endpoint 3) |
| **Restituzioni** | Un singolo record [UserBadge](#userbadge-fields) |
| **`include`** | ✅ `badge`, `learner`, `model`, più percorsi più profondi di `model` (ad esempio, `model.skill`) |
| **Paginazione / ordinamento** | Nessuno (record singolo) |

### Parametri tracciato

| Parametro | Tipo | Necessario | Note |
| --- | --- | --- | --- |
| `userId` | stringa | Sì | L&#39;utente a cui appartiene questo record del badge |
| `id` | stringa | Sì | ID del record userBadge |

### Parametri di query

| Parametro | Tipo | Necessario | Note |
| --- | --- | --- | --- |
| `include` | stringa | No | Stesse tre relazioni dell&#39;endpoint 3, più percorsi più profondi di `model` |

### Richiesta di esempio

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1065991_COMPETENCY_279445_1?include=badge,model,model.skill,model.skill.levels
Authorization: Bearer <token>
```

### Risposta

Un singolo record UserBadge più (con l’inclusione sopra) il relativo distintivo, il livello di abilità tramite il quale è stato ottenuto, l’abilità principale di quel livello e ogni livello sotto quella competenza.

### Risoluzione di un errore di richiesta

1. Controlla i dettagli dell&#39;errore e segui i passaggi corrispondenti in [Risposte di errore](#error-responses). Conferma token, area geografica, utente e ID record.
2. Chiedi all’Amministratore di confermare che il premio appartiene all’Allievo di destinazione.
3. Chiedi all’Autore informazioni sul completamento dell’apprendimento solo se il premio previsto non è stato ottenuto.

### Possibili errori

| Scenario | Codice di errore | Stato HTTP |
| --- | --- | --- |
| La combinazione `userId`/`id` non esiste | `OBJECT_DOESNT_EXIST` | 400 |
| `id` esiste ma non appartiene a `userId` nel percorso | `INCORRECT_FIELD_VALUE` o `USER_MISMATCH` | 400 |
| Token Allievo utilizzato con `userId` di un altro utente | `USER_MISMATCH` | 400 |
| Token mancante/non valido | `UNAUTHORIZED_ACCESS` | 401 |

## Endpoint 5: Ottenere i record dei badge per un oggetto di apprendimento {#get-users-learning-objects}

| | |
| --- | --- |
| **Scopo** | Per un utente e un oggetto di apprendimento (corso, programma di apprendimento o certificazione), i record dei badge per tale oggetto di apprendimento. Si ottiene un record quando è presente `dateAchieved` |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/users/{userId}/learningObjects/{loId}/userBadges` |
| **Chi può chiamarlo** | **Solo amministratore**: nessun ambito Allievo; un token Allievo viene rifiutato indipendentemente da `userId` (incluso il proprio) |
| **Utilizzo previsto** | Report da amministratore/manager (&quot;Questa persona ha ottenuto il badge per questo corso?&quot;), non self-service per gli Allievi |
| **Restituzioni** | Elenco di record [UserBadge](#userbadge-fields) quando sono disponibili risultati corrispondenti. Nessun record corrispondente è un errore |
| **`include`** | ✅ Stesse relazioni degli endpoint 3 e 4 |
| **`ids`** | ❌ non supportato: si tratta di un elenco con ambito utente + oggetto di apprendimento, non di un endpoint lookup-by-id |

### Parametri tracciato

| Parametro | Tipo | Necessario | Note |
| --- | --- | --- | --- |
| `userId` | stringa | Sì | L&#39;utente di cui desideri i badge |
| `loId` | stringa | Sì | ID dell’oggetto di apprendimento **con prefisso di tipo**: `course:77341`, `learningProgram:<id>` o `certification:<id>`. Un ID senza prefisso o un ID `jobAid:` viene rifiutato con HTTP 400 |

### Parametri di query

| Parametro | Tipo | Necessario | Predefinito | Note |
| --- | --- | --- | --- | --- |
| `include` | stringa | No | — | Stesse relazioni degli endpoint 3 e 4 |
| `page[limit]` | numero intero | No | `10` | Utilizzare 10 con `include` (il massimo quando si utilizza `include`). È possibile accettare pagine più grandi senza `include` |
| `page[cursor]` | stringa | No | — | Cursore di continuazione dalla risposta precedente |
| `sort` | stringa | No | `dateAchieved` | `dateAchieved`, `-dateAchieved` |

### Richiesta di esempio

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/learningObjects/course:77341/userBadges?include=badge
Authorization: Bearer <admin-token>
```

### Risposta

Record UserBadge corrispondenti all’utente e all’oggetto di apprendimento specificati. Non presumere un risultato positivo a zero record o un limite universale di un riconoscimento.

**Nessun record corrispondente → HTTP 400, non un elenco vuoto.** Quando l’utente esiste e l’ID dell’oggetto di apprendimento è valido ma non esiste un record corrispondente, l’API restituisce HTTP 400 con il messaggio &quot;Nessun badge utente esiste per la combinazione di utente e oggetto di apprendimento specificata&quot;. Questo si verifica quando l’utente non è iscritto all’oggetto di apprendimento, quando all’istanza a cui è iscritto l’utente non è associato alcun badge o quando l’utente ha completato l’oggetto di apprendimento senza ottenere il badge. Un ID oggetto di apprendimento digitato in modo errato ha lo stesso aspetto, quindi verifica prima il formato dell’ID.

**Un&#39;iscrizione non completata restituisce HTTP 200.** Quando l’utente è iscritto a un’istanza che dispone di un badge ma non l’ha ancora completato, l’API restituisce un record senza un valore `dateAchieved`. Considera un record come acquisito solo quando è presente `dateAchieved`.

### Risoluzione di un errore di richiesta

1. Controlla i dettagli dell&#39;errore e segui i passaggi corrispondenti in [Risposte di errore](#error-responses). Confermare il token, l&#39;area geografica, l&#39;utente e l&#39;ID record e confermare che `loId` contiene il prefisso di tipo (ad esempio `course:77341`).
2. Chiedi all’Amministratore di integrazione di confermare l’accesso in lettura dell’Amministratore e all’Amministratore di confermare l’Allievo e l’oggetto di apprendimento.
3. Chiedi all’Autore di controllare il badge allegato all’istanza prevista e i requisiti di completamento quando non viene restituito alcun riconoscimento.

### Possibili errori

| Scenario | Risultato |
| --- | --- |
| Token dell’Allievo o token di amministrazione non valido/scaduto | La richiesta è stata rifiutata. Vedere [Token di accesso o problema di accesso](#access-token-or-sign-in-problem-unauthorized_access-http-401) |
| `loId` senza prefisso di tipo o ID `jobAid:` | HTTP 400 &quot;Nessun badge utente esistente per la combinazione di utente e oggetto di apprendimento specificata&quot; |
| Oggetto di apprendimento valido, ma l’utente non ha alcuna iscrizione corrispondente con un badge (non iscritto, nessun badge sull’istanza o completato senza un premio) | HTTP 400 con lo stesso messaggio |
| Oggetto di apprendimento valido, utente iscritto a un’istanza con un badge ma non completato | HTTP 200 con un record privo di `dateAchieved` |
| `userId` sconosciuto | HTTP 400 &quot;ID utente non valido&quot; |
| `userId` non corrisponde all&#39;utente proprietario del record di riconoscimento | `INCORRECT_FIELD_VALUE` o `USER_MISMATCH`, HTTP 400 |

## Perché non ci sono POST/PATCH per i distintivi

I cinque endpoint sono **di sola lettura (GET)**. Non esiste un metodo pubblicamente documentato, tramite questa API, per:

- creare un distintivo;
- aggiornare il nome, la grafica o lo stato di un badge;
- assegnare un distintivo al livello di corso/programma/certificazione/competenza;
- rilascia manualmente un distintivo a un allievo.

Gestisci le definizioni dei distintivi in **Distintivi** (riquadro a sinistra dell’interfaccia utente amministratore) e allega il distintivo nelle impostazioni appropriate per corso, programma di apprendimento, certificazione o livello di abilità. Utilizza le cinque API di lettura per recuperare le definizioni dei distintivi e i premi ottenuti.

Di conseguenza, nel documento non sono presenti payload di richiesta, JSON di payload di esempio e campi payload obbligatori. Se l’integrazione richiede un badge, da allegare e da premiare, configuralo prima nell’interfaccia di amministrazione ALM. Il lavoro dell’API è rigorosamente quello di **rileggere** il catalogo dei distintivi e i distintivi ottenuti da ciascun Allievo per i sistemi esterni (integrazioni LMS, sistemi HR, portali personalizzati, creazione di rapporti e così via).

## Ambito amministratore e ambito Allievo: differenze effettive

La famiglia API dei distintivi **non** rimodella gli attributi in base al ruolo. I token di Allievo e Amministratore visualizzano gli stessi campi in `badge` e `userBadge`. Le differenze sono **i cui dati** possono essere richiesti e **quali stati del badge** vengono restituiti.

| Aspetto | Token Allievo | Token amministratore |
| --- | --- | --- |
| `GET /badges`, `GET /badges/{id}` | Solo `Active` e `Retired` distintivi | Ogni distintivo, incluso `Deleted` |
| `GET /users/{userId}/userBadges(/{id})` | Solo dove `userId` = ID del chiamante | Qualsiasi `userId` nell&#39;account |
| `GET /users/{userId}/learningObjects/{loId}/userBadges` | Non accessibile | Accesso completo, qualsiasi utente |
| Stati del ciclo di vita dei badge visibili in `/badges` | Vincolato a `Active` / `Retired` | Non filtrato per stato |

**In pratica:**

- **Funzionalità rivolte agli Allievi** (pagina personale &quot;I miei distintivi&quot;, flusso &quot;condividi le mie credenziali&quot;): endpoint 1-4 con un token Allievo, `userId` = se stesso.
- **Funzionalità rivolte all’amministratore/al manager** (controlli dei badge a livello di organizzazione, completamento del corso + creazione di report sui badge, esportazione in blocco per una migrazione LMS): tutti e cinque gli endpoint con token di amministratore.

## Note importanti sull’utilizzo

1. **&quot;Non trovato&quot; restituisce HTTP 400, non 404.**
I record badge/user/userBadge mancanti in genere restituiscono `400 Bad Request`, con `code: "OBJECT_DOESNT_EXIST"` se fornito dall’API. Inspect indica lo stato effettivo e la diagnostica dei metadati disponibile `code`, `title`, `source.info` o piuttosto che assumere un campo `error` piatto. `400` può anche indicare un input non valido o una mancata corrispondenza di accesso utente/Allievo. `401` indica un errore di autenticazione o autorizzazione, incluso un token privo delle autorizzazioni necessarie. È possibile che si verifichino anche altri stati, incluse le risposte di errore del servizio. Non derivare l&#39;origine dal solo stato. Consulta [Risposte di errore](#error-responses).

2. **Il ritiro di un badge non lo nasconde dall&#39;API.**
Un badge ritirato viene ancora visualizzato in `GET /badges` (token amministratore e Allievo) con `state: "Retired"`. Per visualizzare solo i distintivi attualmente assegnati, filtra `state == "Active"`.

3. **Il distintivo già ottenuto di un Allievo non è interessato da un pensionamento successivo.**
Se il badge X viene ritirato dopo che un Allievo lo ha ottenuto, il record `userBadge` continua a risolversi normalmente: stesso URL di asserzione, stessa immagine. Il ritiro è solo prospettico; non rimuove i premi guadagnati dall’API.

4. **Gli stati dei distintivi e chi li vede.**
Un badge è `Active`, `Retired` o `Deleted`. Per i token **Allievo**, `GET /badges`, il filtro `ids` e `GET /badges/{id}` restituiscono tutti solo `Active` e `Retired` distintivi. Un badge `Deleted` viene omesso dai risultati di elenco/batch riusciti, mentre la ricerca con ID singolo restituisce HTTP 400 quando la relativa definizione richiesta non è disponibile. I token **Amministratore** non sono filtrati, pertanto gestisci `Deleted` nelle integrazioni Amministratore e non considera &quot;non `Retired`&quot; come &quot;sicuro da considerare come attivo&quot;.

5. **`modelType`ha solo due valori: `learningObject` o `skillLevel`.**
Non comprimere mai `course`, `certification` o `learningProgram` direttamente in `learningObject`. Per sapere quali, `include=model` e leggere `loType` dell&#39;oggetto risolto.

6. **I token degli Allievi sono bloccati su `userId`.**
Qualsiasi altro ID utente, anche valido, viene rifiutato, in genere con `USER_MISMATCH`. Si tratta di un controllo rigoroso per richiesta che impedisce a un Allievo di leggere la cronologia dei distintivi di un altro.

7. **`/badges`e `/badges/{id}` non hanno parametri `include`.**
Solo i tre endpoint `userBadge` supportano `include`. Per ottenere il nome o l&#39;immagine di un badge insieme a un `userBadge`, utilizzare `include=badge` nella chiamata `userBadge`.

8. **Ogni percorso `include` è limitato a 7 segmenti separati da punti.**
Il limite si applica per un percorso separato da virgole (ad esempio, `model.skill.levels` = 3 segmenti), non all&#39;intero valore `include`. La procedura dettagliata include utili catene a quattro segmenti. Convalidare ogni segmento in base alle restrizioni effettive del modello e dell&#39;endpoint; non dedurre percorsi validi dalla sola profondità massima. Un problema durante il caricamento di una risorsa inclusa può lasciare `included` incompleto senza un errore, quindi confronta i collegamenti con `included`.

9. **Inizia con `page[limit]=10`.**
Alcune richieste di elenchi con distintivi utente possono accettare pagine più grandi quando `include` viene omesso. L&#39;aggiunta di `include` limita la pagina a 10. Prima di aumentare le dimensioni della pagina, controlla l’endpoint nella pagina di riferimento Swagger API. Mantieni i batch di ID a 10. Utilizza il paging offset per gli elenchi di distintivi degli allievi e i cursori restituiti per gli elenchi di distintivi degli amministratori. Gli elenchi degli amministratori ignorano `page[offset]` e considerano un cursore che non è un numero come inizio dell’elenco. Una pagina intera può essere seguita da una pagina finale vuota. Per la sincronizzazione pianificata, avvia una nuova analisi e aggiorna i record in base all&#39;ID `userBadge`. Un cursore salvato non è un punto di partenza garantito per una sincronizzazione successiva.

10. **`ids`rimane un limite batch separato di 10.**
Il superamento di 25 ID in una chiamata non riesce; batch in gruppi di 10.

11. **`expiryDate`e `assertionUrl` sono facoltativi.**
Considera `expiryDate` come facoltativo e non dedurre un criterio di scadenza da un valore assente. Verificare che `assertionUrl` sia presente prima di utilizzarlo.

12. **I limiti di frequenza degli Allievi sono pubblicati per operazione.**
Il riferimento API elenca 15, 20, 21 e 15 richieste al minuto per le quattro operazioni accessibili agli Allievi (vedere [Limiti di tariffa](#rate-limits)); non pubblica un limite per il ruolo di amministratore. Per i processi di sincronizzazione che si ripetono a ciclo continuo su molti utenti, aggiungi il ritmo deliberato e considera le risposte di limitazione come un segnale per rallentare, senza riprovare immediatamente. Conferma i limiti per il tuo account con supporto ALM: le soglie potrebbero cambiare.

13. **I nomi dei distintivi non sono localizzati.**
Viene restituito un singolo `name`: nessun array per impostazioni locali, a differenza di corsi/programmi/certificazioni (che espongono `localizedMetadata`). Nelle organizzazioni multilingue, il nome del badge viene restituito in una lingua (in genere l’account predefinito), non in base alle impostazioni internazionali dell’Allievo.

14. **Ogni area ALM è un sistema completamente separato.**
Gli host Commercial/US, EU e APAC non condividono dati: un token, un ID utente o un ID badge da un&#39;area geografica non significa nulla su un&#39;altra. Chiama sempre l’host regionale su cui risiede il tuo account.

15. **L&#39;endpoint 5 segnala &quot;nessun record corrispondente&quot; come errore.**
A differenza degli endpoint 3 e 4, un utente senza record di badge corrispondente per l’oggetto di apprendimento richiesto ottiene HTTP 400, non un elenco vuoto. Un utente con un&#39;iscrizione non completata su un&#39;istanza che dispone di un badge ottiene HTTP 200 e un record senza `dateAchieved` (vedere [Endpoint 5](#get-users-learning-objects)).

## Confrontare i risultati dell’interfaccia utente e dell’API

| Comportamento dell’interfaccia utente | Comportamento API | Implicazione |
| --- | --- | --- |
| Impostazione del **distintivo** in un corso o in un’istanza del programma di apprendimento | Nessun valore booleano equivalente. Un badge configurato viene visualizzato solo come presenza (o assenza) della relazione `badge` nell’istanza dell’oggetto di apprendimento | Per verificare se questa istanza dispone di un badge, verificare se la relazione viene risolta e non se è presente un flag |
| Le visualizzazioni per gli Allievi mostrano **badge non ottenuti** (download disattivato) | `userBadges` può restituire record per i distintivi che l’Allievo **non ha ancora ottenuto** (un’iscrizione in corso su un’istanza che dispone di un distintivo o un livello di abilità che dispone di un distintivo). Questi record non hanno valore `dateAchieved` | Considera un record con `dateAchieved` come ottenuto. Per creare una griglia bloccata, determinare quali distintivi esistono e sono associati al contenuto a cui l’Allievo è iscritto o idoneo, quindi confrontarli con il lato client di `userBadges` |
| Gli Allievi possono **scaricare in blocco** i distintivi ottenuti | Questi cinque endpoint non documentano un&#39;operazione di download in blocco di immagini eseguite i baking o PDF. `assertionUrl` identifica il JSON dell’asserzione; il `imageUrl` del badge incluso è un disegno di definizione, non necessariamente un’immagine eseguita i baking specifica dell’Allievo | Enumera `userBadges` per raccogliere i metadati/le asserzioni di riconoscimento. Utilizza il flusso di lavoro di download dell’interfaccia utente supportato o una funzionalità di esportazione documentata separatamente per immagini/PDF eseguiti i baking; il recupero dell’asserzione JSON non riproduce tali download |
| Immagine del distintivo caricata nell’interfaccia utente di amministrazione | Viene restituito un solo `imageUrl` risolto | Non è possibile dedurre il tipo di file caricato in origine |
| Il badge del livello di abilità è configurato **per livello** da un amministratore | `skillLevel` non dice esplicitamente &quot;nessun badge&quot;. La relazione `badge` semplicemente non si risolverà | Non presumere che ogni livello di abilità abbia un badge solo perché Abilità è abilitato |

## Creare esperienze badge

1. **Sincronizzazione notturna HRIS/LMS del portafoglio di badge completo di un Allievo**
   - Endpoint: `GET /users/{userId}/userBadges?include=badge&sort=-dateAchieved`
   - Avvia una nuova sequenza di richieste per ogni esecuzione programmata. L’Endpoint 3 dell’Allievo utilizza il paging offset pubblicato; l’Endpoint 3 dell’Amministratore utilizza i cursori restituiti solo all’interno dell’esecuzione, mantenendo lo stesso utente, gli stessi filtri e lo stesso ordinamento.
   - Aggiungere o aggiornare i record e rimuovere i duplicati in base all&#39;ID `userBadge`, quindi verificare che il risultato contenga i record necessari per l&#39;integrazione. Il cursore di un&#39;esecuzione precedente non è un checkpoint incrementale garantito o un feed di modifica; non promettere di recuperare solo premi nuovi o aggiornati.
   - Scrivi il nome del badge + l’immagine + la data di raggiungimento nel sistema HR/talento esterno senza una seconda ricerca per i dettagli del badge.

2. **Pagina &quot;obiettivo&quot; a livello di organizzazione per un portale Intranet**
   - Endpoint: `GET /badges?sort=name&page[limit]=10`, ciclo continuo su tutte le pagine.
   - Crea un catalogo statico e sfogliabile di tutti i distintivi offerti, utile per una pagina di onboarding &quot;ecco cosa puoi guadagnare&quot;, aggiornata in base a una pianificazione.

3. **Controllo integrità catalogo badge**
   - Endpoint: `GET /badges` (amministratore), elenco completo estratto periodicamente.
   - Contrassegna i distintivi nello stato `Retired` o `Deleted` in modo che L&amp;D abbia un elenco in esecuzione per verificare la reintegrazione o la pulizia, confrontato con i casi in cui gli allievi attivi sono ancora iscritti al corso o programma collegato.

4. **Completamento del corso e report Gestione badge**
   - Endpoint: `GET /users/{userId}/learningObjects/{loId}/userBadges` (amministratore), per report diretto per un determinato ID corso con prefisso di tipo (ad esempio `course:77341`).
   - Crea una tabella di tipo &quot;Completato il corso&quot; e &quot;Completato e ottenuto il distintivo&quot;. Considera la risposta HTTP 400 &quot;nessun badge&quot; come &quot;nessun record badge corrispondente&quot; e un record senza `dateAchieved` come &quot;in corso, non guadagnato&quot;. L’assegnazione di un distintivo aggiunto dopo il completamento di alcuni allievi dipende dal comportamento del tuo account, pertanto verifica l’iscrizione a un Allievo di prova.

5. **Pagina &quot;verifica credenziali&quot; basata sul consenso**
   - Ricerca sul lato server autorizzata: `GET /users/{userId}/userBadges/{id}?include=badge,learner`. `include=learner` recupera l’utente correlato quando è necessario un nome di Allievo autorizzato; `include=badge` da solo non lo fornisce.
   - Ogni chiamata ALM richiede ancora un token OAuth valido: un token Allievo è limitato a `userId` dell’Allievo; qualsiasi ricerca amministrativa consentita utilizza un token con ambito appropriato memorizzato solo in un backend attendibile. Tieni i token di connessione e i segreti del client al di fuori delle pagine pubbliche, del codice del browser, degli URL e dei registri.
   - Autentica la persona che ha avviato la condivisione e verifica la sua autorità per condividere quel riconoscimento specifico. Associa ogni condivisione a un Allievo/premio autorizzato utilizzando un riferimento di condivisione non intuibile; non esporre un proxy illimitato che accetta coppie arbitrarie di `userId`/ID badge con un token di amministratore.
   - Ottenere il consenso esplicito dell’Allievo per le informazioni esatte divulgate. Restituire solo un payload di visualizzazione approvato, ad esempio nome autorizzato, grafica del badge e data dei risultati; non inoltrare mai l’oggetto Allievo incluso completo né inviare e-mail di pubblicazione, campi personalizzati, identificatori interni o un URL di asserzione potenzialmente identificativo per impostazione predefinita. Supporta la scadenza/revoca della condivisione ed evita di conservare i dati pubblici/memorizzati nella cache dopo il ritiro della condivisione.
   - Considera una pagina di verifica pubblica un flusso di lavoro dell&#39;applicazione autorizzato separatamente e non un endpoint ALM anonimo. Le API degli Allievi non devono essere riutilizzate come feed utente anonimo/condiviso; verifica che l’utilizzo previsto per la verifica esterna soddisfi i requisiti di utilizzo e privacy supportati da ALM. Convalida l&#39;emittente e la validità delle credenziali correnti tramite il processo di verifica supportato dall&#39;emittente/fornitore; la visualizzazione della grafica o di un URL di asserzione da sola non è una verifica indipendente.

## Collegare i distintivi ai dati di apprendimento

1. **Pagina completa di padronanza delle abilità**
   - Combina `GET /users/{userId}/userBadges?include=model,model.skill,model.skill.levels` (badge al livello di abilità corrente, la sua abilità, ogni livello di tale abilità) con `GET /users/{userId}/userSkills` (avanzamento/crediti correnti).
   - Abilita una pagina: &quot;il tuo livello attuale, il badge che tieni per esso e come sarà il livello successivo&quot;.

2. **Anteprima del badge del corso prima dell&#39;iscrizione, quindi conferma dopo**
   - **Prima dell&#39;iscrizione:** utilizzare la relazione `badge` dell&#39;istanza del corso (tramite gli endpoint dei dettagli del corso/programma, al di fuori dell&#39;ambito di questa guida) per mostrare &quot;Completa l&#39;operazione per ottenere: [nome/immagine badge]&quot;.
   - **Dopo il completamento:** utilizzare `GET /users/{userId}/learningObjects/{loId}/userBadges` (amministratore, dashboard di gestione; `loId` con il relativo prefisso di tipo) o `GET /users/{userId}/userBadges` (pagina dell&#39;Allievo) per confermare il riconoscimento.
   - Questo modello in due fasi (relazione learning-object pre-completamento, `userBadges` post-completamento) è il flusso standard &quot;guadagnerai questo&quot; → &quot;hai guadagnato questo&quot;.

3. **Classifica dei migliori Allievi a livello di organizzazione**
   - In qualità di amministratore, esegui il ciclo di `GET /users/{userId}/userBadges` in un gruppo di utenti e raccogli tutti gli ID distintivi.
   - Risolvi nomi/immagini tramite `GET /badges?ids=<up to 10 ids>` in batch invece di una ricerca per badge, riducendo il problema delle N chiamate a poche chiamate.

4. **Esportazione combinata di credenziali certificato e distintivo**
   - Per gli oggetti di apprendimento di tipo certificazione, abbina il badge ottenuto (`userBadges`, `modelType = learningObject`, `model` risoluzione alla certificazione) con i dati di completamento/iscrizione della certificazione (al di fuori dell&#39;ambito di questa guida).
   - Crea un PDF o una pagina Web che mostra sia il certificato di completamento che il distintivo, utile per i pacchetti di conformità/audit.

5. **Consegna verifica esterna**
   - Tirare `GET /users/{userId}/userBadges?include=badge`.
   - Per qualsiasi badge incluso con un `externalBadgeProvider` non Null, offrire all&#39;Allievo un collegamento alla credenziale ospitata esternamente, utilizzando il formato URL documentato dal provider, insieme al `assertionUrl` di `userBadge`. Non creare un URL del provider da `externalBadgeId` a meno che il provider non documenti il modello.
   - Questo percorso si applica ai distintivi collegati a un servizio di distintivi esterno. Un badge condiviso da un Allievo con uno zaino Badgr è privo di valore `externalBadgeProvider`, pertanto non se ne prevede uno.
   - Fornisce agli Allievi un percorso per le credenziali ospitate esternamente e verificabili in modo indipendente (ad esempio, per LinkedIn).

## Risoluzione di problemi comuni

| Sintomo | Probabile causa/azione |
| --- | --- |
| Recupero di **400** dove previsto **404** | Comune per questa famiglia API ([Caveat 1](#important-usage-notes)). Inspect indica lo stato effettivo più `code`, `title`, `source.info` disponibili o la diagnostica dei metadati. Non si supponga che ogni risposta contenga campi `error`/`detail` piatti |
| Il token dell’Allievo è stato rifiutato per un `userId`. Sei sicuro che sia corretto | È probabile che tu stia passando un ID utente diverso: i token Allievo sono limitati al proprio ID su ogni endpoint `userBadges` |
| Il token dell’Allievo non riesce su `/users/{userId}/learningObjects/{loId}/userBadges` anche con il proprio ID | Previsto: questo endpoint non ha ambito Allievo; utilizza un token di amministrazione. |
| L’endpoint 5 restituisce 400 &quot;Nessun badge utente esistente...&quot; | Verificare che `loId` abbia il prefisso di tipo (`course:`, `learningProgram:`, `certification:`). Se il formato è corretto, l’utente non ha record corrispondenti: non è iscritto a tale oggetto di apprendimento, l’istanza registrata non ha un badge o l’ha completato senza ottenere il badge |
| Richiesta `ids` non riuscita | Stai superando più di 10 ID |
| Errore di `include` con un percorso | Controllo ortografico/maiuscolo/minuscolo delle relazioni; verifica che nessun singolo tracciato punteggiato superi i 7 segmenti |
| Un badge ritirato viene ancora visualizzato ovunque | Previsto: il ritiro non comporta la rimozione da `/badges` o dagli Allievi che lo hanno ottenuto; filtro su `state` lato client |
| Manca un badge eliminato per un token Allievo | Previsto: le chiamate degli Allievi restituiscono solo `Active` e `Retired` distintivi |
| In `userBadges` viene visualizzato un badge non ottenuto dall&#39;Allievo | Previsto per un’iscrizione in corso su un’istanza che dispone di un badge e per un livello di abilità che dispone di un badge. Il record non ha un valore `dateAchieved`. Filtra su `dateAchieved` per elencare solo i distintivi ottenuti |
| Il corso/programma/certificazione completato non produce un `userBadge` | Nell’interfaccia utente amministratore, verifica che all’istanza specifica sia associato un badge e se lo era prima o dopo il completamento dell’Allievo. L’assegnazione ai completatori precedenti dipende dal comportamento del tuo account; chiedi conferma con un Allievo di prova |
| Throughput lento/limitazione delle ricerche dei badge in un ciclo | Il riferimento API mostra 15-21 richieste al minuto per le operazioni degli Allievi e il limite applicato può differire (consulta la nota sui limiti delle richieste nella parte superiore di questa guida). Rispetta `Retry-After` su HTTP 429, aggiungi backoff e ritmo e conferma i limiti per il tuo account con il supporto ALM |
| Nome del distintivo nella lingua errata (impostazioni internazionali multiple) | Previsto: il nome del badge è una singola stringa non localizzata |
| La richiesta restituisce &quot;non trovato&quot; o è vuota in modo imprevisto | Conferma l’host (sezione 3) e il token corrispondono all’area geografica dell’account |

## Domande frequenti

**Q: Posso creare o aggiornare un badge tramite l’API?**
N. La creazione, la modifica, il ritiro e il collegamento a un corso/programma/certificazione/livello di abilità sono solo per l’interfaccia utente amministratore. L’API è di sola lettura; non esiste un formato payload.

**Q: un Allievo può visualizzare i distintivi di un altro Allievo tramite questa API?**
Non con token con ambito Allievo: è limitato al proprio ID utente su ogni endpoint per utente. I badge di un altro utente richiedono un token con ambito di amministratore.

**Q: perché `GET /badges/{id}` non supporta `include`?**
La risorsa badge non ha relazioni: è un oggetto di definizione flat. Solo `userBadge` ha relazioni (`badge`, `learner`, `model`).

**Q: `userBadges` restituisce solo i distintivi guadagnati da un Allievo?**
N. Può inoltre restituire i record dei distintivi che l’Allievo non ha ancora ottenuto: un’iscrizione in corso su un’istanza che dispone di un distintivo o un livello di abilità che dispone di un distintivo. Tali record non hanno un valore `dateAchieved`. Considera un record come acquisito solo quando è presente `dateAchieved`.

**Q: come faccio a sapere se un `userBadge` è stato ottenuto tramite un corso rispetto a un livello di abilità?**
Verifica `modelType`: `"learningObject"` include corsi, programmi di apprendimento e certificazioni (utilizzare `include=model` e leggere `loType` per indicare quali); `"skillLevel"` indica che è stato ottenuto raggiungendo un livello di esperienza in un&#39;abilità.

**D: La rimozione di un badge viene rimossa dalle persone che lo hanno già guadagnato?**
N. La rimozione ha effetto solo sulla possibilità di essere appena collegato. I titolari esistenti la mantengono invariata.

**D: cosa significa &quot;badge esterno&quot; e ho bisogno di qualcosa di speciale per leggerlo tramite API?**
Si riferisce a un badge collegato a un servizio esterno di rilascio dei badge (il connettore Crely nell&#39;implementazione corrente). Nessuna chiamata speciale necessaria: se un badge è collegato esternamente, `externalBadgeId` / `externalBadgeProvider` sono popolati sullo stesso oggetto badge. La condivisione di un badge guadagnato in uno zaino Badgr è una funzione separata e non li popola.

**D: qual è il numero massimo di distintivi/distintivi utente che è possibile recuperare in una chiamata?**
Utilizzare una dimensione di pagina di 10 e un massimo di 10 valori in un batch `ids`. Alcune richieste di elenco accettano fino a 100 record senza `include`; qualsiasi richiesta con `include` è limitata a 10. Verificate eventuali ottimizzazioni di pagine più grandi sull’endpoint di destinazione anziché presupporre che siano valide per tutta la famiglia.

**Q: Ho preso un 401 — cosa significa qui, rispetto a un 400?**
401 indica un errore di autenticazione o autorizzazione (token mancanti, non validi o con ambito insufficiente). I record mancanti e gli input non validi utilizzano 400; anche le mancate corrispondenze utente/Allievo utilizzano 400 e gli errori del gateway possono utilizzare altri stati. Inspect indica lo stato e i campi effettivamente restituiti anziché assumere una struttura di risposta `{error, detail}` piatta o un codice per ogni errore. Vedere [Risposte di errore](#error-responses).

**D: è possibile ottenere un elenco &quot;bloccato&quot; di distintivi che un Allievo non ha ancora ottenuto, direttamente dall’API?**
Non direttamente. `userBadges` restituisce solo i distintivi acquisiti. Identifica i distintivi esistenti e quelli associati ai contenuti utilizzati dall’Allievo, quindi confronta i distintivi con l’elenco `userBadges` effettivo.

**Q: È possibile provare questi endpoint senza scrivere prima il codice?**
Sì: ogni endpoint è incluso nel tag `badge` nelle pagine di riferimento API interattive di ALM (sezione 3), uno per area geografica. Autenticati e attiva le richieste dal tuo browser.

**D: Il mio account si trova nell&#39;istanza UE o APAC: cambia qualcosa?**
N. Gli endpoint, i parametri, i campi e il comportamento sono identici nelle diverse aree geografiche. Vengono modificati solo l&#39;host e la pagina di riferimento regionale. Le aree sono copie completamente indipendenti dello stesso sistema, quindi i token e gli ID di un&#39;area non funzionano su un&#39;altra.
