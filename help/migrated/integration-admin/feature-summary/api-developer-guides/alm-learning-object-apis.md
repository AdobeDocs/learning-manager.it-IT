---
title: API di Adobe Learning Manager Learning Object - Guida per gli sviluppatori
description: Connetti l'individuazione dell'apprendimento, le iscrizioni, il feedback e l'apprendimento adattivo con le tue applicazioni.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: learning object
document_version: v3
document_status: draft
endpoint_count: 31
http_methods:
  - GET
  - POST
  - PATCH
  - DELETE
source-git-commit: d532865971673541bf5dc2d36bc0307bd01e1f9b
workflow-type: tm+mt
source-wordcount: '33955'
ht-degree: 2%
---

# API degli oggetti di apprendimento Adobe Learning Manager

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
| `MODEL_PATH_DOESNT_EXIST` | `Model path doesn't exist` |
| `TOO_LONG_MODEL_PATH` | `Model path too long` |

Apprendimento, iscrizione e azioni degli Allievi nelle applicazioni. Le API degli oggetti di apprendimento Adobe Learning Manager consentono di presentare corsi, percorsi di apprendimento, certificazioni e risorse formative, lavorare con le relative istanze e collegare i flussi di lavoro supportati di Allievi e Amministratori.

Questa guida descrive 31 operazioni nella famiglia di API degli oggetti di apprendimento. Utilizzare le tabelle dei ruoli per scegliere la concessione OAuth richiesta, il riferimento all’identificatore per ottenere gli ID account reali e gli esempi di richiesta per creare ciascun flusso di lavoro.

**Prima di iniziare:** registrare l&#39;applicazione e ottenere le autorizzazioni necessarie. Utilizza un account di prova per le modifiche all’iscrizione, il cambio di istanza, l’invio di file, il feedback, le valutazioni, i segnalibri e l’aggiornamento di completamento. Sostituisci tutti gli ID e gli URL di esempio prima di inviare una richiesta.

[Apri il riferimento API Swagger per l’area dell’account](#test-in-the-swagger-api-reference).

## Sommario

1. [Ambito e mappa delle risorse](#scope-and-resource-map)
2. [Riferimento rapido e matrice dei ruoli](#quick-reference-and-role-matrix)
3. [Configurazione dell’autore e dell’integrazione per gli amministratori](#admin-author-and-integration-setup)
4. [Aree di autenticazione e sicurezza in scrittura](#authentication-regions-and-write-safety)
5. [Richiede la paginazione delle risposte e include](#requests-responses-pagination-and-includes)
6. [Identificatori di campi risorsa e relazioni](#identifiers-resource-fields-and-relationships)
7. [Endpoint 1: GET /learningObjects](#endpoint-1)
8. [Endpoint 2: GET /learningObjects/{id}](#endpoint-2)
9. [Endpoint 3: POST /learningObjects/query](#endpoint-3)
10. [Endpoint 4: GET /learningObjects/isMemberOfVisibleCatalogs](#endpoint-4)
11. [Endpoint 5: GET /learningObjects/{id}/relatedLOs](#endpoint-5)
12. [Endpoint 6: GET /learningObjects/{loId}/applicableCertification](#endpoint-6)
13. [Endpoint 7: GET /learningObjects/{loId}/instance/{loInstanceId}](#endpoint-7)
14. [Endpoint 8: GET /learningObjects/{loId}/instance/{loInstanceId}/conflictSessions](#endpoint-8)
15. [Endpoint 9: GET /learningObjects/{loId}/instance/{loInstanceId}/l1Feedback](#endpoint-9)
16. [Endpoint 10: POST /learningObjects/{loId}/instance/{loInstanceId}/refreshCompletion](#endpoint-10)
17. [Endpoint 11: GET /learningObjects/{loId}/instance/{loInstanceId}/summary](#endpoint-11)
18. [Endpoint 12: GET /preview/learningObjects](#endpoint-12)
19. [Endpoint 13: GET /preview/learningObjects/{id}](#endpoint-13)
20. [Endpoint 14: GET/raccomandazioni](#endpoint-14)
21. [Endpoint 15: POST /learningObjects/{id}/bookmark](#endpoint-15)
22. [Endpoint 16: DELETE /learningObjects/{id}/bookmark](#endpoint-16)
23. [Endpoint 17: PATCH /learningObjects/{id}/loResources/{loResourceId}](#endpoint-17)
24. [Endpoint 18: GET /enrollments](#endpoint-18)
25. [Endpoint 19: POST /enrollments](#endpoint-19)
26. [Endpoint 20: PATCH /enrollments](#endpoint-20)
27. [Endpoint 21: GET /enrollments/{id}](#endpoint-21)
28. [Endpoint 22: PATCH /enrollments/{id}](#endpoint-22)
29. [Endpoint 23: DELETE /enrollments/{id}](#endpoint-23)
30. [Endpoint 24: POST /enrollments/{id}/l1Feedback](#endpoint-24)
31. [Endpoint 25: PATCH /enrollments/{id}/rate](#endpoint-25)
32. [Endpoint 26: GET /enrollments/{id}/waitlistPosition](#endpoint-26)
33. [Endpoint 27: GET /users/{id}/enrollments](#endpoint-27)
34. [Endpoint 28: POST /users/{id}/enrollments](#endpoint-28)
35. [Endpoint 29: GET /users/{id}/enrollments/{enrollmentId}](#endpoint-29)
36. [Endpoint 30: PATCH /users/{id}/enrollments/{enrollmentId}](#endpoint-30)
37. [Endpoint 31: DELETE /users/{id}/enrollments/{enrollmentId}](#endpoint-31)
38. [Iscrizione multipla](#multi-enrollment)
39. [Risoluzione degli errori](#troubleshoot-errors)
40. [Note importanti sull’utilizzo](#important-usage-notes)
41. [Creare flussi di lavoro comuni](#build-common-workflows)
42. [Preparazione per l&#39;avvio](#prepare-for-launch)
43. [Domande frequenti](#faq)
44. [Risorse aggiuntive](#additional-resources)

## Ambito e mappa delle risorse

Utilizza queste API per scoprire l’apprendimento, ispezionare contenuti e istanze, lavorare con le iscrizioni e supportare le azioni dell’Allievo descritte nel riferimento all’endpoint. Questa famiglia non fornisce un’interfaccia generale di creazione o eliminazione degli oggetti di apprendimento.

| Area | Operazioni effettuate | Separa |
| --- | --- | --- |
| Scoperta dell&#39;apprendimento | Elenca ed esegui query sugli oggetti di apprendimento, recupera i dettagli, risolvi il relativo apprendimento e le versioni di certificazione applicabili | L&#39;individuazione non è idoneità all&#39;iscrizione o accesso a pagamento |
| Istanze e sessioni | Leggere un’istanza, i conflitti, il modulo di feedback e il riepilogo | Un&#39;istanza non è un&#39;iscrizione |
| Personalizzazione | Segnalibri per Recommendations e LO | Un segnalibro non è un&#39;iscrizione o un segnalibro relativo a un argomento del lettore |
| Iscrizioni | Iscrizione autonoma dell’Allievo e assegnazione/lettura/aggiornamento/rimozione dell’amministratore supportata | I percorsi di Allievo e Amministratore sono API diverse |
| Invii degli Allievi | Collega invio attività e prova di certificazione esterna | Un URL inviato non è un byte di file caricato o approvazione |
| Feedback e valutazione | Invia feedback L1 configurato e valutazione da 1 a 5 | La valutazione è separata dal punteggio del feedback L1 e dal punteggio del quiz |
| Aggiornamento di completamento adattivo | Aggiornare i corsi adattativi o i programmi di apprendimento completati idonei | Modifica completamento/avanzamento; non è un aggiornamento della cache |

### Terminologia

- **Oggetto di apprendimento (LO):** corso, programma di apprendimento, certificazione o risorsa formativa. I percorsi di apprendimento mantengono il nome API `learningProgram`. Il tipo di risorsa JSON è `learningObject`; il tipo specifico è `attributes.loType`.
- **Istanza:** una pianificazione o configurazione particolare di un LO, rappresentata da `learningObjectInstance`.
- **Iscrizione:** assegnazione di un Allievo a un&#39;istanza, rappresentata da `learningObjectInstanceEnrollment`. Mantieni ogni ID di registrazione restituito, anche dopo il passaggio a un&#39;istanza. Quando un corso consente l’iscrizione multipla, un Allievo può effettuare **un’iscrizione primaria** e **iscrizioni aggiuntive** in altre istanze dello stesso corso; consulta [Iscrizione multipla](#multi-enrollment).
- **La risorsa modulo/LO:** `learningObjectResource` descrive un modulo del corso. La relazione `resources` è collegata al contenuto o alle risorse di recapito rappresentate da `resource`. Gli ID non sono intercambiabili.
- **Livello risorsa:** `learningObjectResourceGrade` descrive l’avanzamento o i risultati dell’Allievo per un contesto di modulo/risorsa. Non è la definizione del modulo.
- **Badge configurato/badge ottenuto:** `badge` è una definizione; `userBadge` è un riconoscimento. Un badge di istanza non prova che l’Allievo lo abbia guadagnato.
- **Ruolo/ambito:** Allievo e Amministratore sono contesti API efficaci. `learner:read`, `learner:write`, `admin:read` e `admin:write` sono autorizzazioni OAuth, non solo i ruoli dell’interfaccia utente dell’utente.

### Scegliere il flusso di lavoro corretto

1. Individua l’LO utilizzando un token per l’account e il ruolo desiderati.
2. Recupera le istanze e la configurazione pertinente prima di selezionare una pianificazione.
3. Per le azioni dell’Allievo, utilizza il contesto autorizzato dell’Allievo. Per le azioni di amministratore supportate, utilizza il percorso di amministratore separato.
4. Dopo una modifica, leggere di nuovo l’iscrizione o l’LO specifico e confermare il risultato desiderato. Una risposta corretta non è una promessa di iscrizione, completamento, approvazione o una nuova assegnazione, a meno che lo stato restituito non la stabilisca.

## Riferimento rapido e matrice dei ruoli

Tutti i percorsi sono relativi all&#39;host regionale dell&#39;account seguito da `/primeapi/v2`. I percorsi, i nomi dei parametri e le chiavi JSON fanno distinzione tra maiuscole e minuscole. Non supportato indica che l’operazione non è disponibile nel riferimento API di quel ruolo. Un token amministratore non sostituisce un token Allievo.

| # | Funzionamento | Concessione Allievo | Concessione amministratore | Scopo |
| --- | --- | --- | --- | --- |
| 1 | [`GET /learningObjects`](#endpoint-1) | `learner:read` | `admin:read` | Elenco degli oggetti di apprendimento |
| 2 | [`GET /learningObjects/{id}`](#endpoint-2) | `learner:read` | `admin:read` | Recuperare un oggetto di apprendimento |
| 3 | [`POST /learningObjects/query`](#endpoint-3) | `learner:read` | Non supportato | Query sugli oggetti di apprendimento |
| 4 | [`GET /learningObjects/isMemberOfVisibleCatalogs`](#endpoint-4) | `learner:read` | Non supportato | Verificare l’appartenenza a visible-catalog |
| 5 | [`GET /learningObjects/{id}/relatedLOs`](#endpoint-5) | `learner:read` | Non supportato | Recupera apprendimento correlato |
| 6 | [`GET /learningObjects/{loId}/applicableCertification`](#endpoint-6) | `learner:read` | Non supportato | Risoluzione di una certificazione applicabile |
| 7 | [`GET /learningObjects/{loId}/instances/{loInstanceId}`](#endpoint-7) | `learner:read` | `admin:read` | Recuperare un&#39;istanza |
| 8 | [`GET /learningObjects/{loId}/instances/{loInstanceId}/conflictingSessions`](#endpoint-8) | `learner:read` | Non supportato | Recupera sessioni in conflitto |
| 9 | [`GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback`](#endpoint-9) | `learner:read` | Non supportato | Recupera il modulo di feedback L1 |
| 10 | [`POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion`](#endpoint-10) | `learner:write` | Non supportato | Aggiorna completamento adattivo |
| 11 | [`GET /learningObjects/{loId}/instances/{loInstanceId}/summary`](#endpoint-11) | `learner:read` | `admin:read` | Recuperare un riepilogo di istanza |
| 12 | [`GET /preview/learningObjects`](#endpoint-12) | `learner:read` | Non supportato | Recuperare i metadati di anteprima in un batch |
| 13 | [`GET /preview/learningObjects/{id}`](#endpoint-13) | `learner:read` | `admin:read` | Recuperare i metadati di anteprima |
| 14 | [`GET /recommendations`](#endpoint-14) | `learner:read` | Non supportato | Recuperare i consigli degli Allievi |
| 15 | [`POST /learningObjects/{id}/bookmark`](#endpoint-15) | `learner:read` | Non supportato | Aggiungere un segnalibro LO |
| 16 | [`DELETE /learningObjects/{id}/bookmark`](#endpoint-16) | `learner:read` | Non supportato | Rimuovere un segnalibro LO |
| 17 | [`PATCH /learningObjects/{id}/loResources/{loResourceId}`](#endpoint-17) | `learner:write` | Non supportato | Collegare un URL di invio attività |
| 18 | [`GET /enrollments`](#endpoint-18) | `learner:read` | Non supportato | Elenca iscrizioni Allievi |
| 19 | [`POST /enrollments`](#endpoint-19) | `learner:write` | Non supportato | Iscrizione dell’allievo corrente |
| 20 | [`PATCH /enrollments`](#endpoint-20) | `learner:write` | Non supportato | Cambiare un’istanza di corso o aggiornare un programma di apprendimento flessibile |
| 21 | [`GET /enrollments/{id}`](#endpoint-21) | `learner:read` | Non supportato | Recuperare l’iscrizione di un Allievo |
| 22 | [`PATCH /enrollments/{id}`](#endpoint-22) | `learner:write` | Non supportato | Invia prova di certificazione esterna |
| 23 | [`DELETE /enrollments/{id}`](#endpoint-23) | `learner:write` | Non supportato | Annullamento dell’iscrizione dell’Allievo corrente |
| 24 | [`POST /enrollments/{id}/l1Feedback`](#endpoint-24) | `learner:write` | Non supportato | Invia feedback L1 |
| 25 | [`PATCH /enrollments/{id}/rate`](#endpoint-25) | `learner:write` | Non supportato | Invia una valutazione a stelle |
| 26 | [`GET /enrollments/{id}/waitlistPosition`](#endpoint-26) | `learner:read` | Non supportato | Recuperare una posizione in lista d’attesa |
| 27 | [`GET /users/{id}/enrollments`](#endpoint-27) | Non supportato | `admin:read` | Elenca le iscrizioni per un Allievo selezionato dall’Amministratore |
| 28 | [`POST /users/{id}/enrollments`](#endpoint-28) | Non supportato | `admin:write` | Iscrivere un Allievo come Amministratore |
| 29 | [`GET /users/{id}/enrollments/{enrollmentId}`](#endpoint-29) | Non supportato | `admin:read` | Recuperare un’iscrizione selezionata dall’amministratore |
| 30 | [`PATCH /users/{id}/enrollments/{enrollmentId}`](#endpoint-30) | Non supportato | `admin:write` | Aggiornamento della data di fine per l’accesso al contenuto del corso |
| 31 | [`DELETE /users/{id}/enrollments/{enrollmentId}`](#endpoint-31) | Non supportato | `admin:write` | Annullamento dell’iscrizione di un Allievo come Amministratore |

### Importanti distinzioni nelle autorizzazioni

- Entrambe le operazioni relative ai segnalibri modificano i dati ma pubblicano `learner:read`. Mantieni intenzionali le azioni dell&#39;utente anche se la concessione contiene la lettura.
- `POST /learningObjects/query` è una query di sola lettura in `learner:read`, non nella creazione degli oggetti di apprendimento.
- Le azioni `/enrollments` dell’Allievo funzionano nel contesto dell’Allievo che ha effettuato l’accesso. Le operazioni dell&#39;amministratore `/users/{id}/enrollments` sono percorsi separati con autorizzazioni e comportamento separati.
- La creazione di un&#39;iscrizione aggiuntiva in un&#39;altra istanza di un corso (`POST /enrollments` o `POST /users/{id}/enrollments`) non è un&#39;opzione di istanza (`PATCH /enrollments`). Vedere [Iscrizione multipla](#multi-enrollment).
- L&#39;aggiornamento del completamento è solo per gli Allievi, richiede `learner:write` e modifica il completamento/avanzamento di un&#39;iscrizione adattiva idonea.
- I modelli degli oggetti di apprendimento amministrativi non espongono la relazione `enrollment` personale dell’Allievo. L’accesso in lettura amministrativo non aggiunge campi o azioni riservati agli Allievi.

I tassi sono elencati per endpoint. **rpm** indica richieste al minuto; **rph** indica richieste all&#39;ora. I valori elencati sono etichette informative dal riferimento API, non i limiti applicati (consulta la nota sui limiti delle richieste nella parte superiore di questa guida). Un numero pubblicato mancante non è un utilizzo illimitato. Risposte di limitazione e `Retry-After` quando specificato.

## Configurazione dell’autore e dell’integrazione per gli amministratori

### Amministratore di integrazione

1. Aprire **Applicazioni** nell&#39;applicazione Amministratore di integrazione e registrare l&#39;integrazione.
2. Selezionare le autorizzazioni di lettura/scrittura meno privilegiate richieste dall&#39;endpoint per gli Allievi o gli Amministratori. Mantieni le credenziali amministrative in un backend attendibile.
3. Confermare l&#39;area account e il contesto utente autorizzato. Se si seleziona Amministratore nel riferimento API, le autorizzazioni di un token esistente non vengono modificate.
4. Escludi le credenziali di prova e le informazioni personali dalle richieste condivise e dalle schermate.

### Dipendenze Autore e Amministratore

| Proprietario | Area dell’interfaccia utente o configurazione | Impatto API |
| --- | --- | --- |
| Autore | Corsi e altri contenuti di apprendimento; Salva, Publish, Ripubblica | L’individuazione dell’Allievo non è un’anteprima del contenuto delle bozze. Accesso condizionato dalla pubblicazione e dal ciclo di vita |
| Amministrazione | Cataloghi: contenuto, stato abilitato, condivisione interna e gruppi di utenti | Un LO o un ID catalogo noto non concede l’accesso all’Allievo |
| Amministrazione | Utenti e appartenenza a gruppi di utenti | Determina l’Allievo e il pubblico di destinazione; utilizza il contesto dell’Allievo previsto |
| Autore/Amministratore | Istanze del corso o del programma di apprendimento | Controllare lo stato dell’istanza, la data di inizio, le scadenze di iscrizione/completamento/annullamento dell’iscrizione, i limiti dei posti e le sessioni |
| Autore/Amministratore | Tipo di iscrizione | I flussi di lavoro di iscrizione, approvazione e nomina autonoma producono risultati diversi |
| Autore | Impostazioni del corso: prerequisiti, ordini e moduli obbligatori | Il rilevamento non rinuncia ai requisiti di completamento o avvio |
| Autore/Amministratore | Impostazioni di cambio di istanza e iscrizione multipla | Il passaggio da un&#39;istanza a un&#39;altra è diverso dall&#39;aggiunta di un&#39;altra iscrizione. L’impostazione del corso (`multienrollmentEnabled` in lettura LO dell’Allievo) e l’impostazione dell’account determinano se è possibile creare un’iscrizione aggiuntiva. Vedi [Iscrizione multipla](#multi-enrollment) |
| Amministrazione | Allievi del corso e lista d’attesa | Verifica assegnazione, stato di approvazione/attesa, istanza e capacità selezionate |
| Autore | Configurazione del modulo attività e della sessione | L’invio di file richiede il modulo/sessione registrato e l’autorizzazione di invio |
| Amministrazione | Certificazioni: emittente esterno e configurazione della data di completamento | La presentazione della prova è per le certificazioni esterne e non è approvazione |
| Amministrazione | Moduli di feedback e Feedback dell’Allievo per corso/istanza oppure Impostazioni > Feedback nell’interfaccia utente di feedback esistente | Utilizzare il modulo di istanza e le domande effettive. Le impostazioni predefinite dell’account non sostituiscono tutte le impostazioni esistenti dell’istanza |
| Amministrazione | Impostazione con valutazione a stelle | La presentazione della valutazione dipende dall’impostazione dell’account; la valutazione è diversa dal feedback L1 |
| Autore/Amministratore | Contenuti adattativi e pubblico degli allievi | Determina i moduli accessibili e l&#39;idoneità per l&#39;aggiornamento adattivo del completamento |
| Autore/Amministratore | Abilità, tag, etichette del catalogo, traduzioni e criteri di raccomandazione | I filtri devono utilizzare valori configurati in modo reale; la richiesta di impostazioni locali non crea traduzioni |

### Prepara un record di test

1. **Autore:** pubblica un corso di prova con un modulo noto e registra la configurazione dell&#39;istanza prevista.
2. **Amministratore:** inserirlo in un catalogo abilitato condiviso con il gruppo dell’Allievo di prova; confermare i criteri di iscrizione e appartenenza degli Allievi.
3. **Sviluppatore:** individua gli ID del corso e dell&#39;istanza utilizzando gli endpoint nella Sezione 6. Non copiare gli ID da un altro account.
4. **Amministratore:** esamina **Corsi > corso selezionato > Allievi** e l’istanza selezionata durante la verifica delle modifiche all’iscrizione.
5. Per ricevere feedback, **L&#39;amministratore** conferma il modulo assegnato all&#39;istanza specifica e il relativo stato abilitato. Per un invio, **Autore** conferma il tipo di modulo e le impostazioni di avvio/invio della sessione.
6. Utilizza contenuto adattivo approvato separato per i test di completamento e aggiornamento. Non testare questa azione su un normale corso completato o su una trascrizione di produzione.

### Limiti dell’interfaccia utente e delle API

Oltre a queste operazioni, l’interfaccia utente può offrire funzioni di authoring, iscrizione in blocco, partecipazione, valutazione, reporting, nomina, amministrazione del feedback e anteprima del contenuto. Non trasformare una funzionalità dell&#39;interfaccia utente in una richiesta API non documentata. Una risorsa di anteprima leggera in questa guida sono i metadati, non i contenuti di anteprima del lettore.

## Aree di autenticazione e sicurezza in scrittura

Utilizza un token di connessione OAuth valido emesso per l’area dell’account e la concessione dell’endpoint. La concessione OAuth di un&#39;applicazione, il ruolo API effettivo del chiamante e i ruoli dell&#39;interfaccia utente della persona sono distinti. Concedi solo l’accesso necessario per il tuo flusso di lavoro.

<a id="test-in-the-swagger-api-reference"></a>

### Prova nel riferimento API Swagger

| Area Conto | Informazioni di riferimento sulle API Swagger | Host API |
| --- | --- | --- |
| USA | [Apri il riferimento API Swagger USA](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Apri il riferimento API Swagger UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Aprire il riferimento API Swagger APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Francia | [Aprire il riferimento API di France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

Utilizza il riferimento e l’host assegnati al tuo account. I collegamenti precedenti selezionano un riferimento regionale; non spostano un account né autorizzano richieste interregionali.

1. In **Seleziona ruolo**, scegli **Allievo** o **Amministratore** per l’operazione. Seleziona **Autorizza** e autorizza l&#39;account o l&#39;utente corrispondente. Il selettore modifica gli endpoint visualizzati, non i privilegi di un token esistente.
2. Espandi **oggetto di apprendimento**, apri il metodo e il percorso e immetti gli ID richiesti e i valori della query. Ottenere gli ID tramite gli endpoint di individuazione nella sezione 6.
3. Per un’operazione con un corpo JSON, incolla solo il suo campione JSON separato nel campo del corpo dopo aver sostituito i valori campione. Per una richiesta solo query o senza corpo, lasciare vuoto il corpo.
4. Seleziona **Prova!**. Questo invia una richiesta reale. Utilizza un account di prova e verifica le modifiche per l’Allievo.
5. Inspect **Richiedi URL**, il valore **Curl** generato, lo stato della risposta e il corpo della risposta. Confermare l&#39;host regionale e il metodo/percorso/query esatti.
6. Redigi token di accesso, URL firmati, dati personali e informazioni sensibili all&#39;account prima di condividere Richiedi URL, Curl, schermate o risposte. Un valore Curl è un output diagnostico, non uno snippet richiesto da questa guida.

### Intestazioni

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

L&#39;esempio precedente è una lettura. Per un POST o un PATCH JSON-body, imposta anche `Content-Type: application/vnd.api+json;charset=UTF-8` come mostrato nell&#39;esempio dell&#39;endpoint. In questi flussi di lavoro, GET, DELETE, bookmark, aggiornamento del completamento e creazione della registrazione come amministratore non necessitano di un corpo JSON.

### Privacy e privilegi minimi

- Utilizza le API degli Allievi per gli Allievi registrati che hanno effettuato l’accesso. Non condividere un token Allievo tra visitatori non correlati o considerare una guida per sviluppatori come un accesso API anonimo.
- Escludi le credenziali di amministratore da bundle di browser, pacchetti per dispositivi mobili, URL, analisi e registri visibili ai client. Richiedi l’autorizzazione prima di inoltrare qualsiasi utente di destinazione arbitrario o ID LO con un token di amministrazione.
- Iscrizione, progressi, livelli, feedback, invii, distintivi e record utente inclusi possono essere informazioni personali. Restituire solo i dati approvati e ridurre al minimo lo storage e la registrazione.
- Considera sensibili i contenuti, il download, l’invio, la prova e gli URL di avvio. Non pubblicarle o riutilizzarle come collegamenti anonimi permanenti.
- `include` modifica l&#39;espansione della risposta. Non concede l&#39;accesso o il consenso per la condivisione dei dati utente correlati.

### Apporta modifiche deliberatamente

1. Prima di una modifica, leggi l’LO, l’istanza e l’iscrizione esistente. Registra la destinazione e l’azione nell’applicazione.
2. Utilizzare solo i campi scrivibili documentati per l&#39;endpoint. Non inviare un&#39;intera risposta del GET come PATCH.
3. Invia la modifica una volta. Dopo un timeout, leggere la destinazione prima di decidere se ripeterla; non ripetere in modo cieco le modifiche di iscrizione, invio, feedback, valutazione o completamento.
4. Gestire i corpi vuoti senza analizzare JSON. Confermare lo stato modificato tramite la lettura di follow-up supportata descritta per l&#39;endpoint.
5. Dopo aver cambiato l’istanza di un corso, conserva l’ID di iscrizione restituito e utilizzalo per le azioni successive. Mantieni l’ID precedente solo come contesto storico.
6. Prenotare l’aggiornamento di completamento adattivo per un flusso di lavoro Allievo intenzionale. Può rimuovere lo stato completato e aggiornare l&#39;avanzamento; non è un GET di reporting sull&#39;avanzamento.

## Richiede la paginazione delle risposte e include

### Richiedi forme

| Flusso di lavoro | Forma richiesta | Regola essenziale |
| --- | --- | --- |
| Query LO di sola lettura | Matrici e chiavi di filtro JSON flat | Nessun wrapper `data.attributes`. I controlli URL includono cursore, dimensioni pagina e ordinamento |
| Corso/certificazione/iscrizione alle risorse formative dell’Allievo | `loId` e `loInstanceId` nella query; **nessun corpo** | Corpo JSON non nullo non applicabile. Per un corso, `allowMultiEnrollment` è facoltativo e per impostazione predefinita è `true` |
| Iscrizione/aggiornamento flessibile al programma di apprendimento | Mappa `enroll` piatta | Gli ID corso vengono mappati sugli ID istanza corso selezionati; utilizza il flusso di lavoro flessibile del programma. |
| Passaggio all’istanza del corso | Mappa `enroll` piatta su `PATCH /enrollments?enrollmentId=...` | Esattamente un’istanza di destinazione diversa per lo stesso corso |
| Prova di certificazione esterna | JSON:API-style `data.id`, `type`, `attributes.url` | Usa `learningObjectInstanceEnrollment`; questo non è un PATCH di avanzamento del corso |
| Invio attività | ID/tipo modulo JSON:API-style e `attributes.submissionUrl` | Usa `learningObjectResource`, non un ID contenuto `resource` |
| Feedback L1 | JSON:API-style `feedback` con attributi `questions` e `score` | Utilizza il modulo dell&#39;istanza corrente e un&#39;iscrizione idonea completata |
| Valutazione a stelle | Numero intero `rating` piatto | Da 1 a 5, non un payload di iscrizione a capo o feedback L1 |
| Creazione iscrizione amministratore | Parametri query; **nessun corpo** | Scegli `allowMultiEnrollment` in modo esplicito; valore predefinito false |
| PATCH di iscrizione amministratore | Iscrizione JSON:API-style con `attributes.lastAccessDate` | Solo data di fine per l’accesso al contenuto del corso |
| Segnalibro, annullamento iscrizione, aggiornamento completamento | **Nessun corpo** | Usa metodo/percorso esatto e lettura di follow-up |

### Forme risposta

La maggior parte delle letture della risorsa utilizza `data`, `attributes` e `relationships`. Un elenco contiene `data[]`; un dettaglio ha una risorsa in `data`. Le risorse estese si trovano in `included[]` di primo livello, non in oggetti completi nidificati all&#39;interno del concatenamento. Gli esempi sono illustrazioni abbreviate, garanzie di campo o di stato non complete.

| Funzionamento | Interpretazione della risposta |
| --- | --- |
| Controllo LO/catalog-membership | Mapping diretto dell&#39;oggetto dell&#39;ID corso pubblico a booleano; nessun wrapper `data` |
| Posizione lista d’attesa | Testo numerico non elaborato; `-1` non è sufficiente per stabilire un risultato valido nella lista d&#39;attesa |
| Valutazione | Oggetto piccolo, facoltativamente con `awardedPoints`; non un&#39;iscrizione |
| Segnalibri | HTTP 201 con un corpo vuoto |
| Invio feedback L1 | HTTP 204 con corpo vuoto |
| Invio delle attività e aggiornamento del completamento | HTTP 200 con corpo vuoto |
| Annullamento iscrizione | Corpo vuoto corretto; non richiede una risorsa JSON |

### Paginazione e ordinamento

| Funzionamento | Paging | Continua correttamente |
| --- | --- | --- |
| GET /learningObjects | Cursore | Ometti prima `page[cursor]`; mantieni ruolo, filtra, ordina e includi quando continui |
| POST /learningObjects/query | Cursore | Ripeti POST con lo stesso corpo del filtro e gli stessi controlli, aggiungendo il cursore restituito; un collegamento successivo da solo non contiene il corpo |
| Elenchi di iscrizione Allievo/Amministratore | Cursore | Utilizza la continuazione restituita con lo stesso utente di destinazione e `filter.loTypes` |
| GET/consigli | Cursore | Mantieni `filter.recType`, tipi di LO e `strip` invariati |
| GETConflictSessions | Scostamento | Inizia da `page[offset]=0`, utilizza `page[limit]=10` e segui un collegamento successivo dove specificato |
| GET oggetti di apprendimento correlati | N superiore `limit` | Predefinito 5; raccomandazioni/risultati relativi ai limiti delle modalità di programma a 10; non si tratta del paging del cursore |
| Operazioni di anteprima, iscrizione e dettaglio | Nessuno | Non aggiungere uno schema di paging da un endpoint diverso |

Avvia una nuova analisi per una nuova esecuzione della sincronizzazione. **Un cursore non è un checkpoint di sincronizzazione durevole, uno snapshot stabile, un feed o un flusso di eliminazione esattamente una volta.** Non modificare/decodificare i cursori né riprenderli dopo aver modificato il contesto della richiesta. Il controllo ha restituito continuazione e diagnostica; deduplicazione in base al tipo di risorsa e all&#39;ID e interruzione dei cicli ripetuti dei cursori.

Per impostazione predefinita, `GET /learningObjects` è `filter.loTypes=course` e `sort=name`. Per l’ordinamento della data di scadenza o della data di iscrizione degli Allievi è necessario un sottoinsieme `filter.learnerState=enrolled,started,completed` esplicito. Il set implicito include anche `notenrolled`. L&#39;ordinamento dell&#39;amministratore `dueDate` non è utilizzabile anche se è incluso nell&#39;elenco dei valori consentiti. Seguire le regole degli endpoint anziché aggiungere un segno meno a ogni token di ordinamento.

### Limiti

| Input | Regola |
| --- | --- |
| Dimensioni pagina iniziale normale | 10 |
| Elenchi di LO/iscrizioni/consigli annotati senza includere | Fino a 100; utilizzare 10 per gli esempi portatili |
| Stessi elenchi con inclusione non vuota | Massimo 10 |
| confltingSessions | Dimensione massima della pagina 10, con o senza inclusione; l&#39;offset non deve essere negativo |
| Batch standard con ID esplicito | Massimo 10 valori inviati; i duplicati non aumentano il limite massimo |
| Anteprima batch | Massimo 100 ID LO inviati |
| Batch di appartenenza a catalogo visibile | Massimo 10 ID corso inviati |
| Ogni tracciato include un punto | Al massimo 7 segmenti |
| sortLanguage nella ricerca LO dell’Allievo | Al massimo 4 valori |
| Espressioni avanzate per tag/etichette | Al massimo 10 righe AND e 20 alternative OR per riga |

Una pagina senza inclusione più grande non solleva il limite di `ids`. L’aggiunta dell’opzione Includi a una richiesta di 100 record può rendere la richiesta non valida; riduci prima la pagina a 10. Utilizza dimensioni di pagina positive. Le letture Explicit-ID selezionano una ricerca diretta anziché un’intersezione arbitraria con ogni filtro di ricerca.

<a id="use-include-to-retrieve-related-information"></a>

### Includi supporto per operazione e ruolo

Utilizzare Includi solo dove viene pubblicato. Una risposta contenente relazioni non include il supporto per una scrittura. Non pubblicato significa che non si basa su tale parametro; non indica che ogni parametro non supportato viene rifiutato allo stesso modo.

| # | Funzionamento | Allievo | Amministrazione | Prima E Profonda Espansione | Collegamento ad Inspect |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /learningObjects` | Supportato | Supportato | `instances` quindi `instances,skills.skillLevel.skill` | `data[].relationships.instances.data[]` |
| 2 | `GET /learningObjects/{id}` | Supportato | Supportato | `instances` quindi `instances.loResources.resources,skills.skillLevel.skill` | `data.relationships.instances.data[]` |
| 3 | `POST /learningObjects/query` | Supportato | Ruolo non supportato | `instances` quindi `instances,skills.skillLevel.skill` | `data[].relationships.skills.data[]` |
| 4 | `GET /learningObjects/isMemberOfVisibleCatalogs` | Non pubblicato | Ruolo non supportato | Nessuna inclusione su questa operazione; utilizzare la relativa lettura di follow-up documentata. | Leggere la risposta primaria o il corpo vuoto corretto come specificato. |
| 5 | `GET /learningObjects/{id}/relatedLOs` | Supportato | Ruolo non supportato | `instances` quindi `instances.badge` | `data[].relationships.instances.data[]` |
| 6 | `GET /learningObjects/{loId}/applicableCertification` | Supportato | Ruolo non supportato | `instances` quindi `subLOs.instances` | `data.relationships.subLOs.data[]` |
| 7 | `GET /learningObjects/{loId}/instances/{loInstanceId}` | Supportato | Supportato | `loResources` quindi `loResources.resources` | `data.relationships.loResources.data[]` |
| 8 | `GET /learningObjects/{loId}/instances/{loInstanceId}/conflictingSessions` | Supportato | Ruolo non supportato | `learningObjectResource` quindi `learningObjectResource.resources` | `data[].relationships.learningObjectResource.data` |
| 9 | `GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback` | Non pubblicato | Ruolo non supportato | Nessuna inclusione su questa operazione; utilizzare la relativa lettura di follow-up documentata. | Leggere la risposta primaria o il corpo vuoto corretto come specificato. |
| 10 | `POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion` | Non pubblicato | Ruolo non supportato | Nessuna inclusione su questa operazione; utilizzare la relativa lettura di follow-up documentata. | Leggere la risposta primaria o il corpo vuoto corretto come specificato. |
| 11 | `GET /learningObjects/{loId}/instances/{loInstanceId}/summary` | Non pubblicato | Non pubblicato | Nessuna inclusione su questa operazione; utilizzare la relativa lettura di follow-up documentata. | Leggere la risposta primaria o il corpo vuoto corretto come specificato. |
| 12 | `GET /preview/learningObjects` | Non pubblicato | Ruolo non supportato | Nessuna inclusione su questa operazione; utilizzare la relativa lettura di follow-up documentata. | Leggere la risposta primaria o il corpo vuoto corretto come specificato. |
| 13 | `GET /preview/learningObjects/{id}` | Non pubblicato | Non pubblicato | Nessuna inclusione su questa operazione; utilizzare la relativa lettura di follow-up documentata. | Leggere la risposta primaria o il corpo vuoto corretto come specificato. |
| 14 | `GET /recommendations` | Supportato | Ruolo non supportato | `learningObject` quindi `learningObject.instances` | `data[].relationships.learningObject.data` |
| 15 | `POST /learningObjects/{id}/bookmark` | Non pubblicato | Ruolo non supportato | Nessuna inclusione su questa operazione; utilizzare la relativa lettura di follow-up documentata. | Leggere la risposta primaria o il corpo vuoto corretto come specificato. |
| 16 | `DELETE /learningObjects/{id}/bookmark` | Non pubblicato | Ruolo non supportato | Nessuna inclusione su questa operazione; utilizzare la relativa lettura di follow-up documentata. | Leggere la risposta primaria o il corpo vuoto corretto come specificato. |
| 17 | `PATCH /learningObjects/{id}/loResources/{loResourceId}` | Non pubblicato | Ruolo non supportato | Nessuna inclusione su questa operazione; utilizzare la relativa lettura di follow-up documentata. | Leggere la risposta primaria o il corpo vuoto corretto come specificato. |
| 18 | `GET /enrollments` | Supportato | Ruolo non supportato | `learningObject` quindi `loInstance,loResourceGrades.loResource` | `data[].relationships.learningObject.data` |
| 19 | `POST /enrollments` | Non pubblicato | Ruolo non supportato | Nessuna inclusione su questa operazione; utilizzare la relativa lettura di follow-up documentata. | Leggere la risposta primaria o il corpo vuoto corretto come specificato. |
| 20 | `PATCH /enrollments` | Non pubblicato | Ruolo non supportato | Nessuna inclusione su questa operazione; utilizzare la relativa lettura di follow-up documentata. | Leggere la risposta primaria o il corpo vuoto corretto come specificato. |
| 21 | `GET /enrollments/{id}` | Supportato | Ruolo non supportato | `loInstance` quindi `loResourceGrades.loResource.resources` | `data.relationships.loResourceGrades.data[]` |
| 22 | `PATCH /enrollments/{id}` | Non pubblicato | Ruolo non supportato | Nessuna inclusione su questa operazione; utilizzare la relativa lettura di follow-up documentata. | Leggere la risposta primaria o il corpo vuoto corretto come specificato. |
| 23 | `DELETE /enrollments/{id}` | Non pubblicato | Ruolo non supportato | Nessuna inclusione su questa operazione; utilizzare la relativa lettura di follow-up documentata. | Leggere la risposta primaria o il corpo vuoto corretto come specificato. |
| 24 | `POST /enrollments/{id}/l1Feedback` | Non pubblicato | Ruolo non supportato | Nessuna inclusione su questa operazione; utilizzare la relativa lettura di follow-up documentata. | Leggere la risposta primaria o il corpo vuoto corretto come specificato. |
| 25 | `PATCH /enrollments/{id}/rate` | Non pubblicato | Ruolo non supportato | Nessuna inclusione su questa operazione; utilizzare la relativa lettura di follow-up documentata. | Leggere la risposta primaria o il corpo vuoto corretto come specificato. |
| 26 | `GET /enrollments/{id}/waitlistPosition` | Non pubblicato | Ruolo non supportato | Nessuna inclusione su questa operazione; utilizzare la relativa lettura di follow-up documentata. | Leggere la risposta primaria o il corpo vuoto corretto come specificato. |
| 27 | `GET /users/{id}/enrollments` | Ruolo non supportato | Supportato | `learningObject` quindi `loInstance.badge` | `data[].relationships.loInstance.data` |
| 28 | `POST /users/{id}/enrollments` | Ruolo non supportato | Non pubblicato | Nessuna inclusione su questa operazione; utilizzare la relativa lettura di follow-up documentata. | Leggere la risposta primaria o il corpo vuoto corretto come specificato. |
| 29 | `GET /users/{id}/enrollments/{enrollmentId}` | Ruolo non supportato | Supportato | `loInstance` quindi `loInstance.badge` | `data.relationships.loInstance.data` |
| 30 | `PATCH /users/{id}/enrollments/{enrollmentId}` | Ruolo non supportato | Non pubblicato | Nessuna inclusione su questa operazione; utilizzare la relativa lettura di follow-up documentata. | Leggere la risposta primaria o il corpo vuoto corretto come specificato. |
| 31 | `DELETE /users/{id}/enrollments/{enrollmentId}` | Ruolo non supportato | Non pubblicato | Nessuna inclusione su questa operazione; utilizzare la relativa lettura di follow-up documentata. | Leggere la risposta primaria o il corpo vuoto corretto come specificato. |

I percorsi dell&#39;elenco LO/modulo di query contenenti `loResources` sono limitati. Utilizza LO **detail** o i dettagli dell&#39;istanza per l&#39;espansione di moduli/contenuti, come illustrato di seguito. Le risposte degli LO/istanze degli amministratori non acquisiscono la relazione `enrollment` dell’Allievo semplicemente richiedendola.

### Leggi il collegamento JSON con precisione

| Domanda | Posizione JSON |
| --- | --- |
| Tipo e ID primari | `data.type` e `data.id`. Utilizzare ogni `data[index]` per un elenco |
| Campi scalari/localizzati | `data.attributes` o `attributes` della risorsa inclusa corrispondente |
| Una relazione | `data.relationships.<name>.data` come oggetto `{type,id}` o null |
| Relazione con molti | `data.relationships.<name>.data[]`; oggetti correlati non completati |
| Oggetto espanso | `included[]` di primo livello corrispondente a **tipo e ID** |
| Contenuto del modulo | Istanza `relationships.loResources.data[]`, quindi modulo `relationships.resources.data[]` |
| Risultato del modulo Allievo | Iscrizione `relationships.loResourceGrades.data[]`, quindi livello `relationships.loResource.data` |
| Risorsa guadagno badge | `userBadge.relationships.model.data` e `attributes.modelType` |

### Inizia con una chiamata dettagliata pulita

Questa richiesta Allievo non include e richiede `learner:read`.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    }
  }
}
```

Lettura di `data.id` e `data.attributes.localizedMetadata[].name`. Nell&#39;esempio abbreviato viene omesso il concatenamento. Tale omissione non è la prova che non esiste alcuna istanza o competenza. Inspect è un modello con lo stesso ruolo e richiede la relazione supportata desiderata.

### Aggiungi una relazione

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        ]
      },
      "skills": {
        "data": [
          {
            "id": "course:77341_4101",
            "type": "learningObjectSkill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:77341_88001",
      "type": "learningObjectInstance",
      "attributes": {
        "isDefault": true,
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Default Instance"
          }
        ]
      },
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:77341_88001_99001_0",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    }
  ]
}
```

Lettura di `data.relationships.instances.data[0]`: coppia `(learningObjectInstance, course:77341_88001)`. Trova la coppia ovunque in `included`. Non fare affidamento su `included[0]` o cercare un&#39;istanza in `data.attributes`. Il collegamento di abilità aggiuntivo in questo esempio abbreviato non è un record di abilità incluso.

### Espandere contenuti e competenze dei moduli

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances.loResources.resources,skills.skillLevel.skill
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        ]
      },
      "skills": {
        "data": [
          {
            "id": "course:77341_4101",
            "type": "learningObjectSkill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:77341_88001",
      "type": "learningObjectInstance",
      "attributes": {
        "isDefault": true,
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Default Instance"
          }
        ]
      },
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:77341_88001_99001_0",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    },
    {
      "id": "course:77341_88001_99001_0",
      "type": "learningObjectResource",
      "attributes": {
        "resourceType": "Activity",
        "loResourceType": "Content",
        "submissionEnabled": true
      },
      "relationships": {
        "resources": {
          "data": [
            {
              "id": "course:77341_88001_99001_0_resource",
              "type": "resource"
            }
          ]
        }
      }
    },
    {
      "id": "course:77341_88001_99001_0_resource",
      "type": "resource",
      "attributes": {
        "name": "Security Review Activity",
        "locale": "en-US"
      }
    },
    {
      "id": "course:77341_4101",
      "type": "learningObjectSkill",
      "relationships": {
        "skillLevel": {
          "data": {
            "id": "4101_2",
            "type": "skillLevel"
          }
        }
      }
    },
    {
      "id": "4101_2",
      "type": "skillLevel",
      "attributes": {
        "name": "Practitioner"
      },
      "relationships": {
        "skill": {
          "data": {
            "id": "4101",
            "type": "skill"
          }
        }
      }
    },
    {
      "id": "4101",
      "type": "skill",
      "attributes": {
        "name": "Cloud Security"
      }
    }
  ]
}
```

1. Corrispondenza del collegamento `instances` dell&#39;LO con il `learningObjectInstance` incluso.
2. Da tale istanza, risolvere `relationships.loResources.data[]` in `learningObjectResource`. ID del modulo da utilizzare per l&#39;invio delle attività.
3. Dal modulo, risolvere `relationships.resources.data[]` in `resource`. Leggere il nome della risorsa, la lingua e i campi di contenuto/recapito applicabili.
4. Risolvere separatamente il collegamento `skills` dell&#39;LO a `learningObjectSkill`, quindi `skillLevel` e infine `skill`. Leggi l&#39;abilità `attributes.name` corrispondente.
5. Mantenere gli array principali e quelli inclusi separati. Anche una risposta approfondita include una raccolta di livello superiore.

La chiamata di dettaglio amministratore può utilizzare questi percorsi di contenuto/abilità con `admin:read`. I campi pubblicati sono diversi dal contesto dell’Allievo; non fornisce la relazione di iscrizione solo per l’Allievo né ogni campo relativo ai tentativi di apprendimento.

### Espandi avanzamento iscrizione

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213?include=loResourceGrades
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213?include=loResourceGrades.loResource.resources
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Inizia con la chiamata pulita, analizza `data.relationships.loResourceGrades.data[]`, quindi risolvi ogni livello entro `(learningObjectResourceGrade,id)`. Leggi i campi `attributes.progressPercent`, `completed`, `hasPassed` e punteggio se presenti. Seguire la relazione `loResource` per identificare il modulo. Non dedurre mai il completamento dal badge configurato di un’istanza, dal nome di un modulo o dall’appartenenza.

### Gestire i modelli di badge polimorfici

Un&#39;iscrizione può collegarsi a `learnerBadge`. Per esaminare la risorsa di guadagno di un riconoscimento, prima richiedere `include=learnerBadge`, quindi `include=learnerBadge.model`.

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "relationships": {
      "learnerBadge": {
        "data": {
          "id": "example-earned-badge-id",
          "type": "userBadge"
        }
      }
    }
  },
  "included": [
    {
      "id": "example-earned-badge-id",
      "type": "userBadge",
      "attributes": {
        "modelType": "learningObject"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        }
      }
    },
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Fundamentals"
          }
        ]
      }
    }
  ]
}
```

Associa prima il collegamento del badge, quindi `relationships.model.data`. Un modello `learningObject` può seguire relazioni LO come `instances` o `skills`. Un modello `skillLevel` segue invece `skill` o `badge`. `modelType` è un hint di attributo, non un segmento di inclusione e non un sostituto del tipo esatto del concatenamento. Non applicare una sezione di livello abilità a ogni distintivo ottenuto.

### Collegamento mancante e percorsi non validi

- Nessuna chiave `included` in una chiamata pulita è normale. Il concatenamento mancante non è di per sé una prova che l&#39;oggetto correlato non esista.
- Se esiste il concatenamento ma l&#39;oggetto correlato non è disponibile, non inventare gli attributi ma mantenerlo irrisolto.
- Usa nomi di relazione, non contenitori JSON: `instances.loResources` è un percorso; `data.relationships.instances` e `included.instances` non lo sono.
- `localizedMetadata`, `catalogs`, `questions` e i campi scalari ordinari sono attributi, non relazioni da aggiungere per l&#39;inclusione.
- Un percorso valido non sostituisce le autorizzazioni dell’account, il ciclo di vita, la visibilità del modulo adattivo o la configurazione mancante. Una raccolta correlata non costituisce una promessa di esportazione completa e illimitata.
- Modificare i percorsi di inclusione in una nuova richiesta di prima pagina, quindi mantenerli invariati per la continuazione. Mantenere il corpo corretto durante il paging di una query POST.
- Utilizza i passaggi pertinenti per `MODEL_PATH_DOESNT_EXIST`, `TOO_LONG_MODEL_PATH`, `BAD_REQUEST` e `PAGE_LIMIT_OVER_MAX` nella sezione 39.

## Identificatori di campi risorsa e relazioni

### Ottenere gli ID prima di chiamare un altro endpoint

Tutti gli identificatori di esempio sono fittizi. Utilizza gli ID restituiti nell’account il cui token effettua la richiesta. Considerali come stringhe, mantienili esattamente e codificate i valori di percorso/query. Non dividere, concatenare o modificare un prefisso per produrre l&#39;ID di un&#39;altra risorsa.

| Identificatore O Input | Endpoint di individuazione | Come Usarlo |
| --- | --- | --- |
| ID LO pubblico | `GET /learningObjects?filter.loTypes=course,learningProgram,certification,jobAid` | Leggi data[].id; seleziona gli attributi previsti.loType. Gli ID padre/figlio possono anche provenire da subLO o da un collegamento prerequisiteLOs. |
| ID certificazione radice | `Learner GET /learningObjects/{certificationId}` | Leggi data.attributes.rootCertificationId e passa l&#39;esatto ID pubblico a applicableCertification. Non dedurre la radice dall&#39;ultimo numero di versione. |
| ID istanza | `GET /learningObjects/{id}?include=instances` | Risolvere data.relations.instance.data[] in base al tipo learningObjectInstance incluso. Controllare la pianificazione e lo stato previsti. |
| ID di iscrizione | `Learner GET /enrollments; Admin GET /users/{id}/enrollments` | Leggi dati[].id. Impostare filter.loTypes deliberatamente; l&#39;impostazione predefinita è corso. Una relazione di iscrizione primaria agli oggetti di apprendimento non è costituita da tutte le iscrizioni multiple. Per le iscrizioni aggiuntive di un Allievo, invia `includeMultiInstanceEnrollments=true` all’elenco degli allievi o mantieni l’ID restituito al momento della creazione dell’iscrizione. |
| ID utente di destinazione | `GET /user for self; authorized Admin GET /users for another learner` | Utilizza gli ID utente restituiti, non le e-mail o i nomi visualizzati. Un percorso selezionato dall&#39;amministratore non modifica il proprietario del token. |
| ID modulo/LO-resource | `LO detail with include=instances.loResources` | Segui il collegamento loResources dell’istanza selezionata; utilizza l’ID learningObjectResource e non l’ID della risorsa. |
| ID risorsa contenuto | `LO detail with include=instances.loResources.resources` | Risolvere la relazione tra le risorse del modulo e la risorsa. Una risorsa localizzata o di recapito è diversa dal relativo modulo. |
| ID livello risorsa | `Learner GET /enrollments/{id}?include=loResourceGrades` | Leggi il collegamento learningObjectResourceGrade. Seguire loResource per identificare il relativo modulo anziché dividere l&#39;ID livello. |
| ID badge configurato | `LO detail with include=instances.badge; or skills.skillLevel.badge` | Risolvi il badge del tipo. Questa è una definizione, non un premio ottenuto. |
| ID badge acquisito | `Enrollment detail with include=learnerBadge; or the supported userBadges endpoints` | Risolvi il tipo userBadge. La sua relazione con il modello può essere mirata a learningObject o skillLevel. |
| ID competenze e livelli di abilità | `GET /skills; GET /skills/{id}?include=levels; or LO detail include=skills.skillLevel.skill` | Utilizza gli ID abilità per le API di abilità. Per filter.skillName utilizzare il nome; per filter.skill.level utilizzare il valore del livello configurato, non un ID composto del livello di abilità. |
| ID catalogo | `GET /catalogs in the matching authorized role` | Utilizzare gli ID di catalogo restituiti in filter.catalogIds; l&#39;elenco di un ID non aggiunge la condivisione del catalogo. |
| Identificatore autore interno/esterno | `Learner LO detail authorDetails and the authors relationship` | Utilizzare authorId con il relativo authorType per un filtro di creazione query. Un identificatore di autore esterno non è automaticamente un ID utente. |
| ID gruppo annuncio | `Learner GET /users/{userId}/userGroups?filter.announcedGroupsOnly=true` | Utilizza un gruppo disponibile per l’Allievo per il filtraggio degli annunci, non un gruppo di amministratori arbitrario. |
| Identificatore di valore con etichetta del catalogo | `Learner GET /data/filters?type=catalogLabel` | Utilizzare gli identificatori restituiti del valore di etichetta nei filtri di etichetta avanzati; l&#39;etichetta non è un ID catalogo. |
| Valore filtro posizione strutturata | `Learner GET /data/filters?type=structuredLocations` | Utilizza il valore restituito per la gerarchia paese, paese\|stato o paese\|stato\|città; non è un nome di classe o un numero di inventario. |
| Valore del filtro Città, Tag e Nome abilità | `Learner GET /data with filter.cityName, filter.tagName or filter.skillName` | Utilizzare stringhe configurate esatte. Questi filtri utilizzano nomi, non ID oggetto. |
| Criteri di raccomandazione | `Learner GET /recommendationProducts and GET /recommendationRoles` | Utilizzare nomi/livelli di criteri configurati per gli oggetti query. |
| ID domanda feedback | `GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback` | Leggere data.attributes.questions[].questionId e le impostazioni di tipo, obbligatorio e intervallo/testo corrispondenti. |
| ID stanza | `LO detail with include=instances.loResources.resources.room` | Leggere il concatenamento della room delle risorse dove viene restituito. Non creare un endpoint della room pluralizzando il tipo di risorsa. |

### Tipi di LO pubblici

| attributes.loType | Termine del prodotto | Esempio di ID LO |
| --- | --- | --- |
| corso | Corso | `course:77341` |
| learningProgram | Programma di apprendimento/Percorso di apprendimento | `learningProgram:9102` |
| certificazione | Certificazione | `certification:2201` |
| risorsa formativa | Risorsa formativa | `jobAid:8801` |

Ogni riga precedente utilizza il tipo di risorsa JSON `learningObject`. Un&#39;istanza, un&#39;iscrizione, una risorsa LO e una risorsa di contenuto mantengono i propri ID e tipi restituiti. Gli esempi seguenti non stabiliscono un formato di generazione dell&#39;ID.

### Leggi i campi nel contesto

- Un attributo di risposta non è un campo di richiesta scrivibile. Utilizzare il campione di corpo separato dell&#39;endpoint e scrivere le regole.
- `duration` e `creditDuration` sono campi distinti; le unità di durata del credito seguono la terminologia configurata dell’account. Non rietichettare ogni durata come tempo trascorso della sessione dal vivo.
- `enrollment` in un LO è il contesto dell’Allievo, non un elenco di amministratori. Utilizza gli endpoint di iscrizione per l’Allievo e l’istanza desiderati.
- `products` e `roles` sono attributi di raccomandazione meno recenti. Utilizzare le relazioni `recommendationProducts` e `recommendationRoles` per le nuove espansioni.
- Una relazione omessa, vuota o nulla richiede una gestione diversa da quella di un concatenamento il cui oggetto incluso non è disponibile. Seguire la procedura dettagliata descritta nella Sezione 5.
- Gli URL di avvio/download/prova possono contenere l&#39;autorizzazione o la scadenza. Non pubblicarle o presumere che rimangano valide in modo permanente.

### Riferimento campo risposta

### `learningObject`

I campi seguenti descrivono i modelli di risposta, non l&#39;autorizzazione a scriverli. Il tipo di risorsa, lo stato di iscrizione, l&#39;impostazione dell&#39;account o la relazione disponibile possono determinare i valori restituiti. La presenza di un modello nel riferimento non rende disponibili tutte le operazioni per tale ruolo.

**Lettura dei tag e dei prefissi nella colonna Significato.** `[enforced]` contrassegna un campo che l&#39;API esclude dalla risposta a meno che non venga richiesto con il parametro di query `enforcedFields`, ad esempio `enforcedFields[learningObject]=catalogLabels` (un elenco separato da virgole di nomi di campi per un tipo di risorsa). Se un campo con tag viene restituito senza essere richiesto, consideralo come facoltativo. `[DEPRECATED]` contrassegna un campo mantenuto per la compatibilità; utilizzare la sostituzione indicata nelle note. Un `name::` iniziale indica la risorsa o il tipo di oggetto di un valore correlato o nidificato; ad esempio, `user::` indica una risorsa `user`.

| Attributo | Tipo JSON | Contesto modello pubblicato | Significato |
| --- | --- | --- | --- |
| `adaptiveConfigs` | Matrice di oggetti | Amministrazione | [imposto] adaptiveConfig:: elenco completo delle regole adattive per-(modulo, utente-gruppo) per il corso. Ogni voce associa un oggetto loResource a un gruppo di utenti con un flag obbligatorio. Solo amministratore. |
| `analysisLaunchUrl` | stringa | Allievo | Solo risorse formative e solo quando loSubType è AI_COACH: l&#39;URL di riavvio LTI per visualizzare un&#39;analisi dell&#39;istruzione AI generata in precedenza o una stringa vuota, se non ne esiste ancora una |
| `authorDetails` | Matrice di oggetti | Allievo | autore: dettagli degli autori dell’oggetto di apprendimento |
| `authorNames` | Matrice di stringa | Allievo/Amministratore | Nomi degli Autori dell’oggetto di apprendimento. Include anche autori precedenti |
| `bannerUrl` | stringa | Allievo/Amministratore | URL del banner per l’oggetto di apprendimento |
| `catalogLabels` | Matrice di oggetti | Allievo/Amministratore | [enforced] catalogLabel:: etichette del catalogo associate all’oggetto di apprendimento specificato |
| `catalogs` | Matrice di stringa | Allievo/Amministratore | Attributo di appartenenza del catalogo. Non si tratta di una relazione denominata cataloghi e non di un percorso di inclusione. |
| `completionDateSameAsApprovalDate` | booleano | Allievo/Amministratore | Data di completamento dell’oggetto di apprendimento |
| `creditDuration` | BigDecimal | Allievo | Durata del credito dell’oggetto di apprendimento. Valore numerico non elaborato la cui unità è definita dalla nomenclatura dei conti. |
| `dateCreated` | stringa | Allievo/Amministratore | Data di creazione dell’oggetto di apprendimento. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `datePublished` | stringa | Allievo/Amministratore | Data di pubblicazione dell’oggetto di apprendimento. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `dateUpdated` | stringa | Allievo/Amministratore | Data di modifica dell’oggetto di apprendimento. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `downloadable` | booleano | Allievo/Amministratore | Indica se l’oggetto di apprendimento è scaricabile. |
| `duration` | numero intero | Allievo | Durata dell’oggetto di apprendimento in secondi. Attualmente questo campo rappresenta la durata totale di tutti i moduli a ritmo personalizzato nel corso. |
| `effectiveModifiedDate` | stringa | Allievo/Amministratore | Data dell’ultima modifica apportata all’oggetto di apprendimento. |
| `effectivenessData` | stringa | Allievo/Amministratore | [imposta] dati di efficacia dell’oggetto di apprendimento |
| `effectivenessIndex` | numero intero | Allievo/Amministratore | Indice di efficacia di un oggetto di apprendimento |
| `enrollmentType` | stringa | Allievo/Amministratore | Tipo di iscrizione di un oggetto di apprendimento. Iscrizione autonoma, Assegnato dal Manager, Approvazione del Manager e Iscrizione automatica |
| `extensionOverrides` | Matrice di oggetti | Allievo/Amministratore | [enforced] nativeExtension:: override dell&#39;estensione nell&#39;oggetto di apprendimento |
| `externalSkillNames` | Matrice di stringa | Allievo/Amministratore | Nomi di abilità esterne associate a un oggetto di apprendimento |
| `gracePeriod` | numero intero | Allievo/Amministratore | Periodo di tolleranza di una certificazione |
| `gradebookAllModules` | booleano | Allievo/Amministratore | Indica se il blocco di livello si applica a tutti i moduli del corso |
| `gradebookEnabled` | booleano | Allievo/Amministratore | Se la funzione Gradebook è abilitata per il corso |
| `gradebookPassingScore` | numero intero | Allievo/Amministratore | Punteggio superato configurato per il grafico del corso |
| `gradebookVisibleLearner` | booleano | Allievo/Amministratore | Se la cartella Gradebook è visibile agli Allievi per il corso |
| `hasOptionalLoResources` | booleano | Allievo/Amministratore | Indica se loResource dell&#39;LO specificato ha moduli opzionali presenti |
| `hasPreview` | booleano | Allievo/Amministratore | Se l’oggetto di apprendimento contiene il modulo di anteprima |
| `imageUrl` | stringa | Allievo/Amministratore | URL miniatura dell’oggetto di apprendimento |
| `instanceSwitchEnabled` | booleano | Allievo (solo corsi) | Se il corso consente all’Allievo di passare a un’altra istanza. Il riferimento API elenca il campo per entrambi i ruoli, ma le risposte dell’amministratore non lo includono. |
| `isAdaptive` | booleano | Allievo/Amministratore | Se l&#39;LO è adattivo |
| `isAlternateComplete` | booleano | Allievo | Se l&#39;LO è stato alternato completato da un altro LO |
| `isBookmarked` | booleano | Allievo/Amministratore | Indica se l’oggetto di apprendimento è contrassegnato da segnalibro. |
| `isEnhancedLP` | booleano | Allievo/Amministratore | Se il piano di apprendimento è un oggetto di apprendimento avanzato |
| `isExternal` | booleano | Allievo/Amministratore | Indica se l’oggetto di apprendimento è interno o esterno |
| `isMqaEnabled` | booleano | Allievo/Amministratore | Se sono abilitati più tentativi di quiz |
| `isPrerequisiteEnforced` | booleano | Allievo/Amministratore | Se l’ordine degli oggetti di apprendimento necessari viene applicato o meno in un oggetto di apprendimento? |
| `isSubLoOrderEnforced` | booleano | Allievo/Amministratore | Se l’ordine degli oggetti di apprendimento secondari viene applicato o meno in un oggetto di apprendimento? |
| `loFormat` | stringa | Allievo/Amministratore | Tipo di erogazione dell’LO, ad esempio ONLINE/BLENDED/F2F/ACTIVITY/VC |
| `loResourceCompletionCount` | numero intero | Allievo/Amministratore | Numero minimo di loResources da utilizzare per completare il corso |
| `loSubType` | stringa | Allievo/Amministratore | Tipo dell’oggetto di apprendimento come ONLINE, F2F, BLENDED, VC o ACTIVITY based |
| `loType` | stringa | Allievo/Amministratore | Tipo dell’oggetto di apprendimento, ad esempio corso, programma di apprendimento, certificazione, risorsa formativa |
| `localizedMetadata` | Matrice di oggetti | Allievo/Amministratore | Oggetti metadati localizzati. Leggere le impostazioni internazionali desiderate e il nome/la descrizione; non presumere che zero sia la lingua desiderata. |
| `moduleResetEnabled` | booleano | Allievo/Amministratore | Abilita la reimpostazione dell’avanzamento del modulo per questo account |
| `modulesMandatory` | booleano | Allievo/Amministratore | moduli obbligatori per una certificazione |
| `multienrollmentEnabled` | booleano | Allievo (solo corsi) | Se il corso consente più di un’istanza di iscrizione per l’Allievo. Il riferimento API elenca il campo per entrambi i ruoli, ma le risposte dell’amministratore non lo includono. |
| `prequisiteConstraints` | Matrice di oggetti | Allievo/Amministratore | Vincoli prerequisiti. L’ortografia prequisiteConstraints è la chiave JSON pubblica. |
| `price` | numero | Allievo/Amministratore | Prezzo degli oggetti di apprendimento |
| `products` | Matrice di oggetti | Allievo/Amministratore | [DEPRECATO] [imposto] consiglioProdotto:: Prodotti consigliati per l&#39;LO |
| `rating` | oggetto | Allievo/Amministratore | valutazione:: valutazione di un oggetto di apprendimento |
| `recurVersion` | numero intero | Allievo/Amministratore | Versione ricorrente di una certificazione |
| `recurred` | booleano | Allievo/Amministratore | Se una certificazione è ricorrente |
| `recurringMonths` | numero intero | Allievo/Amministratore | Mesi ricorrenti di una certificazione |
| `retireOn` | stringa | Allievo/Amministratore | Data di ritiro dell’oggetto di apprendimento. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `roles` | Matrice di oggetti | Allievo/Amministratore | [DEPRECATO] [imposto] suggerimentoRuolo:: ruoli consigliati per l&#39;LO |
| `rootCertificationId` | stringa | Allievo/Amministratore | ID di certificazione radice pubblica per una catena di certificazione; utilizza il risultato dei dettagli dell’Allievo per applicabileCertificazione. |
| `sections` | Matrice di oggetti | Allievo/Amministratore | [sezioni imposte]:: sezioni nel programma di apprendimento |
| `showAggregatedResources` | booleano | Allievo/Amministratore | Mostra le risorse del corso costitutive aggregate a livello di percorso di apprendimento |
| `state` | stringa | Allievo/Amministratore | Stato corrente dell’oggetto di apprendimento. I valori possibili sono Pubblicato e Scaduto |
| `tags` | Matrice di stringa | Allievo/Amministratore | Tag associati a un oggetto di apprendimento |
| `unenrollmentAllowed` | booleano | Allievo/Amministratore | Se l’Allievo può annullare l’iscrizione |
| `uniqueId` | stringa | Allievo/Amministratore | ID univoco assegnato a un learningObject dall’Autore/Amministratore |
| `whoShouldTake` | Matrice di stringa | Allievo/Amministratore | Descrizione di chi è applicabile l’LO. Attualmente è limitato al solo corso |

| Relazione | Contesto modello pubblicato | Obiettivo E Significato |
| --- | --- | --- |
| `alternateCompletions` | Allievo | learningObject:: oggetti di apprendimento in base ai quali è stato completato l&#39;oggetto di apprendimento alternativo. Restituisce solo l&#39;ultimo LO di questo tipo. |
| `authors` | Allievo/Amministratore | utente:: Autori dell’oggetto di apprendimento |
| `enrollment` | Allievo | learningObjectInstanceEnrollment:: ID di iscrizione principale di questo oggetto di apprendimento per l’utente. |
| `instances` | Allievo/Amministratore | [imposto] learningObjectInstance:: istanze associate a un oggetto di apprendimento |
| `prerequisiteLOs` | Allievo/Amministratore | [imposto] learningObject:: prerequisiti di un oggetto di apprendimento |
| `recommendationProducts` | Allievo/Amministratore | recommendationProduct:: Prodotti di raccomandazione per l&#39;LO |
| `recommendationRoles` | Allievo/Amministratore | recommendationRole:: Prodotti di raccomandazione per l’LO |
| `skills` | Allievo/Amministratore | learningObjectSkill: abilità associate a un oggetto di apprendimento. Per il programma di apprendimento e la certificazione, fornirà tutte le abilità subLo. |
| `subLOs` | Allievo/Amministratore | [imposto] learningObject:: oggetti di apprendimento secondari contenuti da questo oggetto di apprendimento. |
| `supplementaryLOs` | Allievo/Amministratore | [imposto] learningObject:: contenuto della risorsa formativa supplementare per di un oggetto di apprendimento |
| `supplementaryResources` | Allievo/Amministratore | Risorsa [imposta]: contenuto supplementare per di un oggetto di apprendimento |

### `learningObjectInstance`

I campi seguenti descrivono i modelli di risposta, non l&#39;autorizzazione a scriverli. Il tipo di risorsa, lo stato di iscrizione, l&#39;impostazione dell&#39;account o la relazione disponibile possono determinare i valori restituiti. La presenza di un modello nel riferimento non rende disponibili tutte le operazioni per tale ruolo.

| Attributo | Tipo JSON | Contesto modello pubblicato | Significato |
| --- | --- | --- | --- |
| `completionDeadline` | stringa | Allievo/Amministratore | Data di scadenza di completamento dell’istanza dell’oggetto di apprendimento. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ. Per le istanze di certificazione, il numero di giorni da completare a partire dalla data di iscrizione. |
| `dateCreated` | stringa | Allievo/Amministratore | Data di creazione dell’istanza dell’oggetto di apprendimento. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `enabledL1FeedbackForEachCourse` | booleano | Allievo/Amministratore | Se il feedback L1è abilitato per ogni corso del programma di apprendimento soggetto alle impostazioni applicate a livello di corso |
| `enrollmentDeadline` | stringa | Allievo/Amministratore | Data di scadenza dell’iscrizione dell’istanza dell’oggetto di apprendimento. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ. |
| `gamificationEnabled` | booleano | Allievo/Amministratore | Se la gamification è abilitata nell’istanza dell’oggetto di apprendimento |
| `isAET` | booleano | Allievo | Istanza AET |
| `isDefault` | booleano | Allievo/Amministratore | Istanza predefinita dell’oggetto di apprendimento |
| `isFlexible` | booleano | Allievo/Amministratore | Indica se l’Allievo può scegliere tra le istanze di sub-lo disponibili |
| `locale` | stringa | Allievo/Amministratore | Impostazioni internazionali associate all&#39;istanza |
| `localizedMetadata` | Matrice di oggetti | Allievo/Amministratore | Oggetti metadati localizzati. Leggere le impostazioni internazionali desiderate e il nome/la descrizione; non presumere che zero sia la lingua desiderata. |
| `seatLimit` | numero intero | Allievo/Amministratore | Postazione massima allocata per l’oggetto di apprendimento specificato. |
| `startDate` | stringa | Allievo/Amministratore | Data di inizio dell’istanza dell’oggetto di apprendimento. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ. |
| `state` | stringa | Allievo/Amministratore | Stato corrente dell’istanza dell’oggetto di apprendimento. I valori possibili sono Attivo e Ritirato. |
| `timeZoneCode` | stringa | Allievo | Codice del fuso orario per l’istanza dell’oggetto di apprendimento |
| `type` | stringa | Allievo/Amministratore | testo |
| `unenrollmentDeadline` | stringa | Allievo/Amministratore | Data di scadenza dell’annullamento dell’iscrizione dell’istanza dell’oggetto di apprendimento. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ. |
| `validity` | stringa | Allievo/Amministratore | Periodo di validità dell’oggetto di apprendimento. Se non presente, la validità è per sempre. Il formato sarà: numero seguito da durata. Per Ex: - 8g (significa 8 giorni) o 12m (significa 12 mesi) o 1y (significa 1 anno) ecc |

| Relazione | Contesto modello pubblicato | Obiettivo E Significato |
| --- | --- | --- |
| `badge` | Allievo/Amministratore | badge:: badge associato all’istanza dell’oggetto di apprendimento |
| `enrollment` | Allievo | [enforced] learningObjectInstanceEnrollment:: ID di iscrizione dell’istanza dell’oggetto di apprendimento per l’utente. Attualmente questo campo è disponibile solo per i corsi. |
| `l1FeedbackInfo` | Allievo/Amministratore | feedbackInfo:: Informazioni feedback L1 |
| `learningObject` | Allievo/Amministratore | learningObject:: oggetto di apprendimento associato all’istanza dell’oggetto di apprendimento |
| `loResources` | Allievo/Amministratore | learningObjectResource:: risorse dell’oggetto di apprendimento associate all’istanza dell’oggetto di apprendimento |
| `subLoInstances` | Allievo/Amministratore | learningObjectInstance: istanze dell’oggetto di apprendimento secondario associate a questa istanza dell’oggetto di apprendimento |

### `learningObjectInstanceEnrollment`

I campi seguenti descrivono i modelli di risposta, non l&#39;autorizzazione a scriverli. Il tipo di risorsa, lo stato di iscrizione, l&#39;impostazione dell&#39;account o la relazione disponibile possono determinare i valori restituiti. La presenza di un modello nel riferimento non rende disponibili tutte le operazioni per tale ruolo.

| Attributo | Tipo JSON | Contesto modello pubblicato | Significato |
| --- | --- | --- | --- |
| `completionDeadline` | stringa | Allievo/Amministratore | Data di scadenza di completamento dell’iscrizione agli oggetti di apprendimento |
| `dateCompleted` | stringa | Allievo/Amministratore | Data di completamento dell’iscrizione agli oggetti di apprendimento. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `dateEnrolled` | stringa | Allievo/Amministratore | Data di iscrizione dell’oggetto di apprendimento. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `dateStarted` | stringa | Allievo/Amministratore | Data di inizio dell’iscrizione agli oggetti di apprendimento. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `enrollmentSource` | stringa | Allievo/Amministratore | Origine dell’iscrizione agli oggetti di apprendimento. I valori possibili sono SELF_ENROLL, ADMIN_ENROLL, MGR_ENROLL, MGR_APPROVAL, AUTO_ENROLL e LMS_MIGRATION |
| `hasPassed` | booleano | Allievo/Amministratore | [imposto] Se l’iscrizione all’oggetto di apprendimento è stata superata |
| `lastAccessDate` | stringa | Allievo/Amministratore | Data di fine per l’accesso ai contenuti. Non l’ultima volta che l’Allievo ha visitato il contenuto; questo campo viene aggiornato da PATCH del corso Amministratore. |
| `previousExpiryDate` | stringa | Allievo/Amministratore | [imposta] data di scadenza precedente della certificazione |
| `previousState` | stringa | Allievo/Amministratore | [imposto] stato precedente della certificazione |
| `progressPercent` | numero intero | Allievo/Amministratore | [imposta] Percentuale avanzamento dell’iscrizione all’oggetto di apprendimento |
| `purchasedPrice` | numero | Allievo/Amministratore | Prezzo acquistato per l’oggetto di apprendimento |
| `rating` | numero | Allievo/Amministratore | [imposta] Valutazione di un oggetto di apprendimento fornita dall’Allievo |
| `score` | Numero | Allievo/Amministratore | [assegnato] punteggio ottenuto nell’iscrizione a questo oggetto di apprendimento |
| `state` | stringa | Allievo/Amministratore | Stato corrente dell’iscrizione agli oggetti di apprendimento. I valori possibili sono STARTED, ENROLLED, WAITING, PENDING_APPROVAL, PENDING_ACCEPTANCE, COMPLETED, EXPIRED, REJECTED, EXPIRING |
| `url` | stringa | Allievo/Amministratore | URL di prova di certificazione esterna. La prova di verifica dell’Allievo utilizza questa chiave pubblica. |

| Relazione | Contesto modello pubblicato | Obiettivo E Significato |
| --- | --- | --- |
| `learner` | Allievo/Amministratore | utente: ID Allievo dell’iscrizione agli oggetti di apprendimento |
| `learnerBadge` | Allievo/Amministratore | userBadge:: badge associato all’iscrizione all’oggetto di apprendimento |
| `learningObject` | Allievo/Amministratore | learningObject:: id oggetto di apprendimento dell’iscrizione all’oggetto di apprendimento |
| `loInstance` | Allievo/Amministratore | learningObjectInstance:: istanza dell’oggetto di apprendimento per l’iscrizione all’oggetto di apprendimento |
| `loResourceGrades` | Allievo/Amministratore | [imposto] learningObjectResourceGrade:: ID livello risorsa oggetto di apprendimento validi per questo oggetto di apprendimento. Sarà disponibile solo per i corsi. |

### `learningObjectResource`

I campi seguenti descrivono i modelli di risposta, non l&#39;autorizzazione a scriverli. Il tipo di risorsa, lo stato di iscrizione, l&#39;impostazione dell&#39;account o la relazione disponibile possono determinare i valori restituiti. La presenza di un modello nel riferimento non rende disponibili tutte le operazioni per tale ruolo.

| Attributo | Tipo JSON | Contesto modello pubblicato | Significato |
| --- | --- | --- | --- |
| `analysisLaunchUrl` | stringa | Allievo | Solo risorse formative e solo quando loSubType è AI_COACH: l&#39;URL di riavvio LTI per visualizzare un&#39;analisi dell&#39;istruzione AI generata in precedenza o una stringa vuota, se non ne esiste ancora una |
| `checklistComment` | stringa | Allievo | Commento del revisore sulla valutazione dell’elenco di controllo |
| `checklistEvaluationStatus` | stringa | Allievo/Amministratore | Stato della valutazione dell&#39;elenco di controllo: IN SOSPESO, PASSATO, NON RIUSCITO |
| `creditDuration` | BigDecimal | Allievo/Amministratore | Durata credito del modulo o della sessione. Valore numerico non elaborato la cui unità è definita dalla nomenclatura dei conti. |
| `externalReporting` | booleano | Allievo/Amministratore | Se è true, il modulo non deve inviare le informazioni di reporting quando viene riprodotto in Prime |
| `hasContentDrivenAttemptTracking` | booleano | Allievo/Amministratore | Indica se per la risorsa è abilitata la registrazione dei tentativi basati sul contenuto |
| `isChecklistMandatory` | booleano | Allievo/Amministratore | Se il tipo di risorsa è ACTIVITY e il Sottotipo di risorsa è CHECKLIST, il tipo di elenco di controllo può essere obbligatorio o non obbligatorio |
| `isExpiredSubmission` | booleano | Allievo | Se l&#39;inoltro è scaduto |
| `launchMode` | stringa | Allievo/Amministratore | Modalità di avvio del modulo: EMBED si avvia all’interno del lettore; POPUP si avvia in una nuova finestra |
| `learnerAttemptInfo` | oggetto | Allievo | learnerAttemptInfo:: informazioni sul tentativo dell’Allievo nell’oggetto loResource specificato |
| `loResourceType` | stringa | Allievo/Amministratore | Tipo di risorsa oggetto di apprendimento. I valori possibili sono Contenuto, Pre-lavoro, Pre-test, Test out |
| `localizedMetadata` | Matrice di oggetti | Allievo/Amministratore | Oggetti metadati localizzati. Leggere le impostazioni internazionali desiderate e il nome/la descrizione; non presumere che zero sia la lingua desiderata. |
| `mandatory` | booleano | Allievo | Indica se LOResource è obbligatorio o meno |
| `multipleAttempt` | oggetto | Allievo/Amministratore | multipleAttempt:: informazioni sui tentativi multipli del modulo |
| `multipleAttemptEnabled` | booleano | Allievo/Amministratore | Indica se sono abilitati più tentativi a livello di modulo. |
| `previewEnabled` | booleano | Allievo/Amministratore | Se si tratta di un modulo di anteprima |
| `resourceSessionState` | stringa | Allievo | Presente solo quando l’Allievo è in LISTA D’ATTESA per la sessione risorse |
| `resourceSubType` | stringa | Allievo/Amministratore | Tipo di attività. I valori possibili sono Nessuno, Invio |
| `resourceType` | stringa | Allievo/Amministratore | Tipo di risorsa. I valori possibili sono ELEARNING, ACTIVITY, F2F, VC |
| `sessionRecordingInfo` | Matrice di oggetti | Allievo/Amministratore | sessionRecordingInfo: dettagli della registrazione della sessione. |
| `showChecklistComment` | booleano | Allievo | Se il commento del revisore è visibile all’Allievo |
| `showReviewerNameToLearner` | booleano | Allievo | Se il nome del revisore è visibile all’Allievo |
| `submissionDate` | stringa | Allievo/Amministratore | Data di presentazione |
| `submissionEnabled` | booleano | Allievo/Amministratore | Se l&#39;invio di file per l&#39;attività è abilitato o meno |
| `submissionState` | stringa | Allievo/Amministratore | Stato della domanda: PENDING_SUBMISSION, PENDING_APPROVAL, APPROVED |
| `submissionUrl` | stringa | Allievo/Amministratore | URL di invio file per l&#39;attività loResource di resourceSubType SUBMISSION |
| `timeSlot` | oggetto | Allievo/Amministratore | timeSlot:: Fessura temporale in conflitto |
| `vcHostingSystem` | stringa | Allievo/Amministratore | Sistema di hosting VC: Adobe Connect, BJ, connettore, ecc. |
| `version` | numero intero | Allievo/Amministratore | Versione della risorsa dell’oggetto di apprendimento |
| `weight` | numero | Allievo/Amministratore | Peso della risorsa LO in percentuale (0-100) |

| Relazione | Contesto modello pubblicato | Obiettivo E Significato |
| --- | --- | --- |
| `checklistReviewedBy` | Allievo | utente:: utente che ha valutato l&#39;elenco di controllo |
| `learningObject` | Allievo/Amministratore | learningObject:: ID dell’oggetto di apprendimento (Corso/Risorsa formativa) della risorsa dell’oggetto di apprendimento |
| `loInstance` | Allievo/Amministratore | learningObjectInstance:: istanza dell’oggetto di apprendimento della risorsa dell’oggetto di apprendimento |
| `resources` | Allievo/Amministratore | risorsa:: risorse basate sulle impostazioni internazionali per questo modulo |

### `resource`

I campi seguenti descrivono i modelli di risposta, non l&#39;autorizzazione a scriverli. Il tipo di risorsa, lo stato di iscrizione, l&#39;impostazione dell&#39;account o la relazione disponibile possono determinare i valori restituiti. La presenza di un modello nel riferimento non rende disponibili tutte le operazioni per tale ruolo.

| Attributo | Tipo JSON | Contesto modello pubblicato | Significato |
| --- | --- | --- | --- |
| `CCCriteria` | stringa | Allievo/Amministratore | URL per il contenuto della risorsa. È necessario utilizzare un lettore incorporabile per riprodurlo. Per F2F, sarà la posizione della classe |
| `authorDesiredDuration` | numero intero | Allievo/Amministratore | Durata dell’oggetto di apprendimento impostata dall’Autore |
| `avatarUrls` | Matrice di stringa | Amministrazione | URL avatar degli istruttori |
| `captionData` | Matrice di stringa | Allievo/Amministratore | Dati dei sottotitoli per le risorse VIDEO, tra cui lingua, URL e metadati |
| `captionSourceUrl` | stringa | Allievo/Amministratore | URL origine sottotitoli |
| `clearStateOnCmiExitNormal` | booleano | Allievo/Amministratore | [imposto] Cancella dati stato su cmi.exit=normale |
| `completionDeadline` | stringa | Allievo/Amministratore | Scadenza per il completamento di risorse di tipo VC, F2F |
| `contentStructureInfoUrl` | stringa | Allievo/Amministratore | URL delle informazioni sulla struttura del contenuto per le risorse CAPI |
| `contentType` | stringa | Allievo/Amministratore | Tipo di contenuto associato alla risorsa. I valori possibili sono AICC, CP, DOC, OFFLINE, PDF, PPT, PR, SCORM12, SCORM2004, TINCAN, VIDEO, Virtual Classroom, Activity, Classroom, Adobe Connect |
| `contentZipSize` | numero intero | Allievo/Amministratore | Dimensioni zip per il contenuto della risorsa, se disponibili |
| `contentZipUrl` | stringa | Allievo/Amministratore | URL ZIP per il contenuto della risorsa, se disponibile |
| `dateCreated` | stringa | Allievo/Amministratore | Data di creazione della risorsa. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `dateStart` | stringa | Allievo/Amministratore | Ora di inizio per le risorse di tipo VC, F2F |
| `desiredDuration` | numero intero | Allievo/Amministratore | Durata desiderata della risorsa |
| `downloadUrl` | stringa | Allievo/Amministratore | URL di download per il contenuto della risorsa, se disponibile |
| `extraData` | stringa | Allievo/Amministratore | Qualsiasi altro dato aggiuntivo per riprodurre la risorsa. |
| `hasQuiz` | booleano | Allievo/Amministratore | La risorsa contiene o meno il contenuto dei quiz? |
| `hasToc` | booleano | Allievo/Amministratore | Indica se la risorsa contiene un sommario. |
| `inferPassOnComplete` | booleano | Allievo/Amministratore | [imposto] Presunto superamento per risorse scorm non quiz in base allo stato di completamento |
| `instructorNames` | Matrice di stringa | Allievo/Amministratore | Nomi degli istruttori per risorse VC e F2F |
| `isDefault` | booleano | Allievo/Amministratore | Indica se la risorsa è quella predefinita |
| `isExternalUrl` | booleano | Allievo/Amministratore | Se allegato è un URL esterno |
| `launchUrl` | stringa | Allievo/Amministratore | URL di avvio associato al modulo dell&#39;LO |
| `locale` | stringa | Allievo/Amministratore | Impostazioni internazionali della risorsa |
| `location` | stringa | Allievo/Amministratore | URL per il contenuto della risorsa. È necessario utilizzare un lettore incorporabile per riprodurlo. Per F2F, sarà la posizione della classe |
| `name` | stringa | Allievo/Amministratore | Nome della risorsa |
| `onlyQuiz` | booleano | Allievo/Amministratore | La risorsa contiene solo contenuti per quiz o meno? |
| `reportingInfo` | stringa | Allievo/Amministratore | Informazioni di reporting per questa risorsa |
| `reportingType` | stringa | Allievo/Amministratore | Tipo di report. I valori possibili sono NONE, AICC, CAPI, SCORM12, SCORM2004, TINCAN |
| `roomLocation` | stringa | Allievo/Amministratore | Informazioni sulla posizione dell’aula virtuale |
| `seatLimit` | numero intero | Allievo/Amministratore | Per F2f, sarà il numero di posti in aula |
| `timeZoneCode` | stringa | Allievo/Amministratore | Codice del fuso orario della sessione per le risorse VC, F2F |
| `type` | stringa | Allievo/Amministratore | testo |

| Relazione | Contesto modello pubblicato | Obiettivo E Significato |
| --- | --- | --- |
| `room` | Allievo/Amministratore | room:: room associata alla risorsa |

### `learningObjectResourceGrade`

I campi seguenti descrivono i modelli di risposta, non l&#39;autorizzazione a scriverli. Il tipo di risorsa, lo stato di iscrizione, l&#39;impostazione dell&#39;account o la relazione disponibile possono determinare i valori restituiti. La presenza di un modello nel riferimento non rende disponibili tutte le operazioni per tale ruolo.

| Attributo | Tipo JSON | Contesto modello pubblicato | Significato |
| --- | --- | --- | --- |
| `completed` | booleano | Allievo/Amministratore | Livello completato per loResource |
| `dateCompleted` | stringa | Allievo/Amministratore | Data di completamento dell’iscrizione alle risorse dell’oggetto di apprendimento. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `dateStarted` | stringa | Allievo/Amministratore | Data di inizio dell’iscrizione alle risorse dell’oggetto di apprendimento. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `dateSuccess` | stringa | Allievo/Amministratore | Data di completamento dell’iscrizione alle risorse dell’oggetto di apprendimento. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `duration` | numero | Allievo/Amministratore | Tempo in secondi impiegato per questa risorsa oggetto di apprendimento |
| `hasPassed` | booleano | Allievo/Amministratore | Se l’iscrizione alle risorse dell’oggetto di apprendimento è stata superata |
| `highestScore` | numero | Allievo/Amministratore | Punteggio massimo raggiunto nell’iscrizione alle risorse dell’oggetto di apprendimento |
| `maxScore` | numero | Allievo/Amministratore | Punteggio massimo che può essere ottenuto in questa iscrizione alle risorse dell’oggetto di apprendimento |
| `progressPercent` | numero intero | Allievo/Amministratore | Percentuale di avanzamento dell’iscrizione alle risorse dell’oggetto di apprendimento |
| `score` | numero | Allievo/Amministratore | Punteggio ottenuto nell’iscrizione alle risorse dell’oggetto di apprendimento |

| Relazione | Contesto modello pubblicato | Obiettivo E Significato |
| --- | --- | --- |
| `loResource` | Allievo/Amministratore | learningObjectResource:: ID della risorsa dell’oggetto di apprendimento per l’iscrizione alla risorsa dell’oggetto di apprendimento |

### `feedbackInfo`

I campi seguenti descrivono i modelli di risposta, non l&#39;autorizzazione a scriverli. Il tipo di risorsa, lo stato di iscrizione, l&#39;impostazione dell&#39;account o la relazione disponibile possono determinare i valori restituiti. La presenza di un modello nel riferimento non rende disponibili tutte le operazioni per tale ruolo.

| Attributo | Tipo JSON | Contesto modello pubblicato | Significato |
| --- | --- | --- | --- |
| `questions` | Matrice di oggetti | Allievo/Amministratore | feedbackDomanda:: domande sul feedback |
| `score` | numero intero | Allievo/Amministratore | Punteggio di feedback |
| `showAutomatically` | booleano | Allievo/Amministratore | Indica se mostrare il feedback automaticamente dopo il completamento |

Nessuna espansione di relazione definita in questo modello di risposta.

### `feedbackQuestion`

I campi seguenti descrivono i modelli di risposta, non l&#39;autorizzazione a scriverli. Il tipo di risorsa, lo stato di iscrizione, l&#39;impostazione dell&#39;account o la relazione disponibile possono determinare i valori restituiti. La presenza di un modello nel riferimento non rende disponibili tutte le operazioni per tale ruolo.

| Attributo | Tipo JSON | Contesto modello pubblicato | Significato |
| --- | --- | --- | --- |
| `answer` | stringa | Allievo/Amministratore | Risposta alla domanda sul feedback |
| `localizedMetadata` | Matrice di oggetti | Allievo/Amministratore | Oggetti metadati localizzati. Leggere le impostazioni internazionali desiderate e il nome/la descrizione; non presumere che zero sia la lingua desiderata. |
| `mandatory` | booleano | Allievo/Amministratore | Questa domanda è obbligatoria |
| `order` | numero intero | Allievo/Amministratore | L&#39;ordine della domanda nell&#39;elenco completo delle domande di feedback |
| `questionId` | stringa | Allievo/Amministratore | ID domanda della domanda di feedback |
| `questionType` | stringa | Allievo/Amministratore | Tipo di domanda della domanda di feedback. I valori possibili sono l1Qualitativo, likeability, scaleTen |
| `rangeEnd` | numero intero | Allievo/Amministratore | Fine dell&#39;intervallo per le domande sul tipo di Server dei criteri di rete (applicabile solo nei nuovi flussi di lavoro per moduli di feedback) |
| `rangeStart` | numero intero | Allievo/Amministratore | Inizio dell&#39;intervallo per la domanda sul tipo di Server dei criteri di rete (applicabile solo nei nuovi flussi di lavoro per moduli di feedback) |
| `textMaxLength` | numero intero | Allievo/Amministratore | Lunghezza massima della risposta consentita per domande qualitative/di tipo testo (applicabile solo nei nuovi flussi di lavoro per moduli di feedback) |

Nessuna espansione di relazione definita in questo modello di risposta.

### `sessionConflict`

I campi seguenti descrivono i modelli di risposta, non l&#39;autorizzazione a scriverli. Il tipo di risorsa, lo stato di iscrizione, l&#39;impostazione dell&#39;account o la relazione disponibile possono determinare i valori restituiti. La presenza di un modello nel riferimento non rende disponibili tutte le operazioni per tale ruolo.

Nella forma pubblicata di questo modello non sono presenti attributi business. Utilizzare le relative relazioni.

| Relazione | Contesto modello pubblicato | Obiettivo E Significato |
| --- | --- | --- |
| `course` | Allievo/Amministratore | learningObject:: corso della sessione in conflitto |
| `courseInstance` | Allievo/Amministratore | learningObjectInstance:: istanza del corso della sessione in conflitto |
| `learningObjectResource` | Allievo/Amministratore | learningObjectResource:: risorsa LO della sessione in conflitto |
| `rootLearningObject` | Allievo/Amministratore | learningObject:: oggetto di apprendimento radice del corso in conflitto |
| `rootLearningObjectInstance` | Allievo/Amministratore | learningObjectInstance:: istanza dell’oggetto di apprendimento della risorsa dell’oggetto di apprendimento |

### `recommendation`

I campi seguenti descrivono i modelli di risposta, non l&#39;autorizzazione a scriverli. Il tipo di risorsa, lo stato di iscrizione, l&#39;impostazione dell&#39;account o la relazione disponibile possono determinare i valori restituiti. La presenza di un modello nel riferimento non rende disponibili tutte le operazioni per tale ruolo.

| Attributo | Tipo JSON | Contesto modello pubblicato | Significato |
| --- | --- | --- | --- |
| `externalSkills` | oggetto | Allievo/Amministratore | Dettagli dell’abilità esterna grazie alla quale l’oggetto di apprendimento è stato consigliato |
| `internalSkills` | oggetto | Allievo/Amministratore | Dettagli dell’abilità interna grazie alla quale l’oggetto di apprendimento è stato consigliato |
| `reason` | Matrice di stringa | Allievo/Amministratore | Motivo del consiglio |
| `reasonModel` | Matrice di oggetti | Allievo/Amministratore | recommendationReasonModel:: motivo del consiglio |

| Relazione | Contesto modello pubblicato | Obiettivo E Significato |
| --- | --- | --- |
| `learningObject` | Allievo/Amministratore | learningObject:: ID oggetto di apprendimento consigliato |

### `learningObjectPreview`

I campi seguenti descrivono i modelli di risposta, non l&#39;autorizzazione a scriverli. Il tipo di risorsa, lo stato di iscrizione, l&#39;impostazione dell&#39;account o la relazione disponibile possono determinare i valori restituiti. La presenza di un modello nel riferimento non rende disponibili tutte le operazioni per tale ruolo.

| Attributo | Tipo JSON | Contesto modello pubblicato | Significato |
| --- | --- | --- | --- |
| `catalogLabels` | Matrice di oggetti | Allievo/Amministratore | [enforced] catalogLabel:: etichette del catalogo associate all’oggetto di apprendimento specificato |
| `imageUrl` | stringa | Allievo/Amministratore | URL miniatura dell’oggetto di apprendimento |
| `localizedMetadata` | Matrice di oggetti | Allievo/Amministratore | Oggetti metadati localizzati. Leggere le impostazioni internazionali desiderate e il nome/la descrizione; non presumere che zero sia la lingua desiderata. |

Nessuna espansione di relazione definita in questo modello di risposta.

### `loInstanceSummary`

I campi seguenti descrivono i modelli di risposta, non l&#39;autorizzazione a scriverli. Il tipo di risorsa, lo stato di iscrizione, l&#39;impostazione dell&#39;account o la relazione disponibile possono determinare i valori restituiti. La presenza di un modello nel riferimento non rende disponibili tutte le operazioni per tale ruolo.

| Attributo | Tipo JSON | Contesto modello pubblicato | Significato |
| --- | --- | --- | --- |
| `asOf` | stringa | Allievo/Amministratore | Timestamp dell&#39;ultima risposta |
| `completionCount` | numero intero | Allievo/Amministratore | Numero di Allievi che hanno già completato l’istanza di learningObject specificata |
| `enrollmentCount` | numero intero | Allievo/Amministratore | Numero di iscrizioni nell’istanza learningObject specificata |
| `seatLimit` | numero intero | Allievo/Amministratore | Numero massimo di postazioni consentite nell’istanza learningObject specificata |
| `waitlistCount` | numero intero | Allievo/Amministratore | Numero di Allievi nella coda di attesa dell’iscrizione |
| `waitlistLimit` | numero intero | Allievo/Amministratore | Numero massimo di liste di attesa configurate in un’istanza dell’oggetto di apprendimento |

Nessuna espansione di relazione definita in questo modello di risposta.

## Endpoint 1

**GET /learningObjects**

**Scopo:** elencare gli oggetti di apprendimento.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | `learner:read` | 70 rpm |
| Amministrazione | `admin:read` | 500 rph |

**Corpo della richiesta:** Nessuno. L&#39;operazione non ha un corpo della richiesta JSON.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `include` | Richiesta | stringa | Facoltativo | Facoltativo | Percorsi delle risorse correlate. Utilizzare i percorsi specifici del ruolo in questo endpoint e nella Sezione 5. |
| `page[cursor]` | Richiesta | stringa | Facoltativo | Facoltativo | Continuazione restituita dalla richiesta precedente. Ometti nella prima richiesta; mantieni ruolo, filtri, ordinamento e include invariato. |
| `page[limit]` | Richiesta | numero intero | Facoltativo; predefinito `10` | Facoltativo; predefinito `10` | Dimensioni pagina: valore predefinito 10; massimo 10 con inclusione non vuota e 100 senza inclusione. Usate 10 negli esempi. |
| `filter.loTypes` | Richiesta | Stringhe separate da virgole | Facoltativo; predefinito `"course"`; consentito: `course`, `learningProgram`, `jobAid`, `certification` | Facoltativo; predefinito `"course"`; consentito: `course`, `learningProgram`, `jobAid`, `certification` | Scegli il filtro in base al tipo di oggetto di apprendimento. |
| `filter.catalogIds` | Richiesta | Stringhe separate da virgole | Facoltativo | Facoltativo | Indicare gli ID catalogo per filtrare il risultato da |
| `filter.learnerState` | Richiesta | Stringhe separate da virgole | Facoltativo; consentito: `enrolled`, `completed`, `started`, `notenrolled` | Non pubblicato | Scegli il filtro in base allo stato dell’Allievo dalle opzioni disponibili. |
| `filter.bookmarks` | Richiesta | booleano | Facoltativo | Facoltativo | Scegliere se filtrare in base ai segnalibri. Se scegliete questo filtro o campo, non sarà applicabile alcun altro filtro o campo eccetto page_limit, page_offset e includes. |
| `sort` | Richiesta | stringa | Facoltativo; predefinito `"name"`; consentito: `name`, `date`, `dateCreated`, `dateEnrolled`, `-name`, `-date`, `dueDate`, `-dateCreated`, `-dateEnrolled`, `effectiveness`, `rating`, `-rating`, `-recommendationScore` | Facoltativo; predefinito `"name"`; consentito: `name`, `date`, `-name`, `-date`, `dueDate`, `effectiveness`, `rating`, `-rating` | Scegliere il tipo di ordinamento da applicare ai risultati. L&#39;ordinamento in base al punteggio consigliato sarà applicabile solo agli oggetti di apprendimento abilitati per PRL |
| `filter.cityName` | Richiesta | Stringhe separate da virgole | Facoltativo | Non pubblicato | Indicare il nome esatto della città per filtrare i risultati. |
| `filter.lo.locationId` | Richiesta | Stringhe separate da virgole | Facoltativo | Non pubblicato | Filtra gli oggetti di apprendimento in base all’ID della posizione (impostazioni locali predefinite dell’account). Accetta uno o più valori di percorso gerarchico: solo paese, paese\|stato o paese\|stato\|città. Gli ID vengono restituiti da /data/filters?type=structLocations. |
| `filter.announcedGroups` | Richiesta | Stringhe separate da virgole | Facoltativo | Non pubblicato | Indicare gli ID del gruppo di annunci per filtrare i risultati. |
| `filter.skillName` | Richiesta | Stringhe separate da virgole | Facoltativo | Non pubblicato | Indica il nome esatto dell’abilità per filtrare i risultati. |
| `filter.skill.level` | Richiesta | Stringhe separate da virgole | Facoltativo | Non pubblicato | Indica i livelli di abilità esatti per filtrare i risultati. |
| `filter.tagName` | Richiesta | Stringhe separate da virgole | Facoltativo | Non pubblicato | Menziona il nome esatto del tag per filtrare i risultati. |
| `language` | Richiesta | Stringhe separate da virgole | Facoltativo | Non pubblicato | Lingue da considerare. Es:- en, fr, ja ecc. |
| `ids` | Richiesta | Stringhe separate da virgole | Facoltativo | Facoltativo | Massimo 10 ID pubblici per questa risorsa. Ricerca diretta; non combinarla con un esempio di ricerca filtrata o dipende dal paging ordinario. |
| `filter.duration.range` | Richiesta | Stringhe separate da virgole | Facoltativo | Non pubblicato | Indica intervalli di durata separati da virgola, ad esempio &quot;filter.duration.range=0-200,300-1200&quot;. |
| `filter.priceRange` | Richiesta | Stringhe separate da virgole | Facoltativo | Non pubblicato | Indica gli intervalli di prezzi separati da virgola, ad esempio &quot;filter.priceRange=0-200,300-1200&quot;. |
| `filter.price` | Richiesta | stringa | Facoltativo; consentito: `free`, `paid` | Non pubblicato | Imposta filter.price=paid per ottenere solo oggetti di apprendimento a pagamento. filter.price=gratis per ottenere oggetti di apprendimento gratuiti |
| `filter.loFormat` | Richiesta | Stringhe separate da virgole | Facoltativo; consentito: `Activity`, `Blended`, `Classroom`, `Self Paced`, `Virtual Classroom` | Non pubblicato | Indica uno o più tipi di consegna da applicare come filtro |
| `filter.jobAidType` | Richiesta | stringa | Facoltativo; consentito: `AI_COACH` | Non pubblicato | Filtrare gli oggetti di apprendimento per tipo di risorsa formativa (applicabile solo quando si filtrano le risorse formative) |
| `filter.ignoreHigherOrderLOEnrollment` | Richiesta | booleano | Facoltativo | Non pubblicato | Imposta filter.ignoreHigherOrderLOEnrollment=true per elencare i corsi che fanno parte dell’LO di ordine superiore e l’Allievo è iscritto. Il valore predefinito è false indica che i corsi che fanno parte dell’LO di ordine superiore e a cui l’Allievo non è iscritto non verranno elencati |
| `filter.ignoreEnhancedLP` | Richiesta | booleano | Facoltativo; predefinito `true` | Facoltativo; predefinito `true` | Per elencare i programmi di apprendimento avanzati, impostare filter.ignoreEnhancedLP=false. Il valore predefinito è true. |
| `sortLanguage` | Richiesta | Stringhe separate da virgole | Facoltativo | Facoltativo | Ordine in cui i risultati della ricerca devono essere ordinati in base alla lingua. Utilizzato con parametri di ordinamento, ad esempio nome. È possibile passare un massimo di 4 valori |
| `filter.creationDate.range` | Richiesta | Stringhe separate da virgole | Facoltativo | Facoltativo | Filtro dell&#39;intervallo di tempo CreationDate. È possibile passare un solo intervallo di tempo, Matrice [startTime, endTime]; sia l&#39;ora di inizio che quella di fine devono essere in formato ISO 8601 |
| `filter.excludeAdaptiveLps` | Richiesta | booleano | Facoltativo | Facoltativo | Escludi LP adattivi dai risultati della ricerca |
| `filter.alternateCompleteLo.mode` | Richiesta | stringa | Facoltativo; consentito: `union`, `intersection` | Facoltativo; consentito: `union`, `intersection` | Filtra gli oggetti di apprendimento in base allo stato di completamento alternativo. Valori consentiti: unione (include gli LO completi alternativi insieme ai risultati normali), intersezione (restituisce solo GLI LO completi alternativi) |
| `filter.alternateCompleteLo.exclude` | Richiesta | stringa | Facoltativo; consentito: `completed` | Facoltativo; consentito: `completed` | Escludi gli stati dell’Allievo dai risultati di completamento alternativi. Applicabile solo quando è impostato filter.alternateCompleteLo.mode. Valori consentiti: completato |

### Inizia con un elenco pulito

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Fundamentals"
          }
        ]
      }
    }
  ]
}
```

Ogni record `data[]` è un record `learningObject`. Leggere `attributes.localizedMetadata[].name` anziché `attributes.name`. Una pagina vuota riuscita può significare l&#39;assenza di contenuto accessibile corrispondente; verifica la continuazione prima di dichiarare completata una scansione.

### Filtri e ordinamento degli Allievi

- Il tipo di LO predefinito è `course`, non tutti e quattro i tipi. Per includere i percorsi di apprendimento, utilizzare `learningProgram`. Per i programmi avanzati è inoltre necessario `filter.ignoreEnhancedLP=false`.
- Ottieni ID catalogo da `GET /catalogs`; abilità/tag/città nomi dall’Allievo `GET /data`; posizione strutturata e valori etichetta dall’Allievo `GET /data/filters`. Il riferimento agli identificatori nella Sezione 6 distingue i nomi, i valori gerarchici e gli ID.
- `filter.bookmarks=true` seleziona i segnalibri personali del chiamante. Mantieni solo il paging e includi i controlli; non combinarlo con altri filtri.
- `ids` è una ricerca diretta di un massimo di 10 ID LO noti, non un&#39;intersezione con ogni filtro di ricerca. Mantieni gli ID restituiti e non presuppone l’ordine di input.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&filter.learnerState=enrolled,started,completed&sort=dueDate&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=learningProgram&filter.ignoreEnhancedLP=false&page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

`dueDate`, `dateEnrolled` e `-dateEnrolled` richiedono un sottoinsieme di stati-Allievo esplicito di `enrolled`, `started` e `completed`. `dateCreated` e `-dateCreated` sono rifiutati quando `jobAid` è richiesto. Utilizzare solo i token di ordinamento nella tabella dei parametri del ruolo; `-dueDate` non è elencato.

### Richieste amministratore

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course,learningProgram,certification,jobAid&filter.ignoreEnhancedLP=false&page[limit]=10&sort=-date
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Utilizzare solo filtri di amministratore efficaci per un elenco di amministratori. Non fare affidamento sulle opzioni `sortLanguage`, `filter.creationDate.range`, `filter.excludeAdaptiveLps` o `filter.alternateCompleteLo` per restringere i risultati dell&#39;amministratore, anche se vengono visualizzati nel riferimento. `dueDate` non fornisce un ordine di scadenza amministratore e può restituire un avviso di metadati con HTTP 200. Preferisci `name`, `-name`, `date`, `-date` o un altro ordine supportato applicabile.

Un elenco Amministratori non corrisponde alla visualizzazione dell’Allievo selezionato. Non aggiunge la relazione di iscrizione solo per gli Allievi. Utilizza il token Allievo corrispondente per l’individuazione degli Allievi o i percorsi di iscrizione degli Amministratori per le assegnazioni di un determinato Allievo.

### Aggiungi un&#39;espansione supportata

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name&include=instances,skills.skillLevel.skill
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Risolvere il concatenamento `instances` e `skills` utilizzando la sezione 5. Utilizzare i dettagli LO, non questo elenco, per espandere i moduli fino a `instances.loResources.resources`.

### Errori e avvertenze

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| Filtri per segnalibri non compatibili | 400; ERRATE_FIELD_VALUE | &#x200B;1. Sviluppatore: rimuovi il catalogo, lo stato dell’Allievo, l’abilità, il tag, la lingua, gli ID, il prezzo, la durata, la consegna e altri filtri dalla chiamata al segnalibro. 2. Sviluppatore: avvia una richiesta di segnalibro pulita con solo controlli di paging/inclusione. 3. Amministratore/Autore: nessuna modifica dell’interfaccia utente corregge combinazioni di parametri incompatibili. |
| Ordinamento per data di scadenza/iscrizione senza gli stati Allievo richiesti | 400; ERRATE_FIELD_VALUE | &#x200B;1. Sviluppatore: aggiungi filter.learnerState=enrolled,started,completed o scegli un altro ordinamento consentito. 2. Sviluppatore: riavvia il paging dopo aver modificato la query. 3. Amministratore/Autore: non è necessaria alcuna modifica dell’interfaccia utente per questa regola di formato. |
| Città sconosciuta o gruppo di annunci non disponibile | 400; BAD_REQUEST | &#x200B;1. Sviluppatore: ottieni i valori della città tramite /data e i gruppi di annunci tramite la richiesta userGroups dell’Allievo. 2. Amministratore: controlla il gruppo dell’Allievo e il pubblico dell’annuncio quando manca un gruppo. 3. Autore: controlla il contenuto previsto solo dopo che il valore del filtro e il pubblico sono corretti. |
| Pagina troppo grande o batch di ID; include non valido | 400; PAGE_LIMIT_OVER_MAX, BAD_REQUEST o model-path diagnostic | &#x200B;1. Sviluppatore: utilizza una pagina di dimensioni 10, al massimo 10 ID e un include supportato. 2. Sviluppatore: sposta l&#39;espansione del modulo nei dettagli LO. 3. Amministratore dell’integrazione: controlla le concessioni solo se la risposta indica separatamente l’errore di autorizzazione. |

Un risultato positivo relativo a iscrizione, consiglio o visibilità non è una prova di iscrizione autonoma, autorizzazione a pagamento, postazioni disponibili, prerequisiti soddisfatti o autorizzazione di avvio. Le impostazioni di pubblicazione, condivisione e istanza sono ancora valide.

### Ordinamento e inclusione della paginazione

- **Paginazione:** cursore; omettere la pagina[cursore] nella prima richiesta. Con gli ID, non dipendono dal paging ordinario degli elenchi. Utilizza le regole separate della Sezione 5 per il percorso del segnalibro.
- **Ordinamento:** Nella tabella dei parametri sono presenti valori e impostazioni predefinite specifici del ruolo. Si applicano le restrizioni di data/iscrizione-stato sopra riportate.
- **Includi:** relazioni LO di supporto per Allievi e Amministratori. Inizia con le istanze, quindi skill.skillLevel.skill. I percorsi dei moduli contenenti loResources appartengono a richieste di dettaglio.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Endpoint 2

**GET /learningObjects/{id}**

**Scopo:** recuperare un oggetto di apprendimento.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | `learner:read` | 15 rpm |
| Amministrazione | `admin:read` | 500 rph |

**Corpo della richiesta:** Nessuno. L&#39;operazione non ha un corpo della richiesta JSON.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `include` | Richiesta | stringa | Facoltativo | Facoltativo | Percorsi delle risorse correlate. Utilizzare i percorsi specifici del ruolo in questo endpoint e nella Sezione 5. |
| `id` | Tracciato | stringa | Necessario | Necessario | Indica l’ID dell’oggetto di apprendimento per il quale vengono richiesti i dati, che è soggetto alle autorizzazioni necessarie |

### Pulisci chiamate di Allievo e Amministratore

Ottenere l&#39;ID LO dal risultato `GET /learningObjects` del ruolo corrispondente.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        ]
      },
      "skills": {
        "data": [
          {
            "id": "course:77341_4101",
            "type": "learningObjectSkill"
          }
        ]
      }
    }
  }
}
```

Questa risposta abbreviata mostra un collegamento, non istanze o abilità completamente espanse. Una richiesta dell’Allievo è soggetta alla visibilità per l’Allievo. Il contesto amministrativo non è la vista personale di un altro Allievo.

### Espandere una pagina di dettaglio

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances.loResources.resources,skills.skillLevel.skill,enrollment
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances.loResources.resources,skills.skillLevel.skill
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Usare l&#39;esatto attraversamento del collegamento nel paragrafo 5. La relazione `enrollment` solo per gli Allievi è un&#39;iscrizione primaria, non la cronologia completa delle iscrizioni a più istanze. La chiamata dell&#39;amministratore lo omette intenzionalmente.

Per nomi e descrizioni, selezionare la voce desiderata in `attributes.localizedMetadata`. Una lingua o un percorso di inclusione valido non crea traduzioni mancanti o non concede autorizzazioni. `instances.badge` e `skills.skillLevel.badge` configurati sono definizioni di badge, non prova di un riconoscimento.

### Errori e avvertenze

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| Identificatore di LO nudo, in formato non corretto o di tipo errato | 400; BAD_REQUEST | &#x200B;1. Sviluppatore: utilizza l’ID pubblico esatto da GET /learningObjects, compreso il prefisso del tipo. 2. Sviluppatore: codifica l&#39;ID come valore di percorso e mantieni maiuscole/minuscole. 3. Amministratore/Autore: nessuna impostazione dell’interfaccia utente corregge un identificatore non valido. |
| LO sconosciuto o invisibile nel contesto dell’Allievo | 400; OBJECT_DOESNT_EXIST | &#x200B;1. Sviluppatore: riscopri l&#39;elemento utilizzando il token Allievo previsto e l&#39;host regionale. 2. Amministratore: verifica il contenuto del catalogo, lo stato abilitato, la condivisione e l’iscrizione al gruppo di allievi. 3. Autore: conferma la pubblicazione/ciclo di vita e le istanze previste. |
| Nome di inclusione errato o profondità eccessiva | 400; MODEL_PATH_DOESNT_EXIST o TOO_LONG_MODEL_PATH | &#x200B;1. Sviluppatore: inizia con include=instance, quindi estende una relazione alla volta. 2. Sviluppatore: rimuovi gli attributi/i nomi dei contenitori e mantieni ciascun percorso punteggiato entro sette segmenti. 3. Amministratore/Autore: controlla la configurazione del contenuto solo quando una relazione valida non contiene dati pertinenti. |

Non aggiungere `userId` per trasformare questa richiesta nella vista di un altro Allievo. Considera sensibile qualsiasi URL di avvio/download restituito e utilizzalo solo nel suo contesto autorizzato.

### Ordinamento e inclusione della paginazione

- **Paginazione:** Nessuna. Lettura di una singola risorsa.
- **Ordinamento:** Nessun parametro di ordinamento pubblicato. Non aggiungerne uno.
- **Includi:** entrambi i ruoli supportano il grafico dell’LO pubblicato; l’iscrizione degli Allievi e altri campi con limiti al ruolo restano specifici del ruolo. La chiamata pulita, le istanze, quindi instance.loResources.resources sono mostrate sopra.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Endpoint 3

**POST /learningObjects/query**

**Scopo:** eseguire query sugli oggetti di apprendimento.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | `learner:read` | 70 rpm |
| Amministrazione | Operazione non supportata | Non applicabile |

**Corpo della richiesta:** JSON filtro flat facoltativo. Campioni separati sopra mostrano la forma supportata; il corpo non è un&#39;iscrizione o una risorsa LO.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `include` | Richiesta | stringa | Facoltativo | Non pubblicato | Percorsi delle risorse correlate. Utilizzare i percorsi specifici del ruolo in questo endpoint e nella Sezione 5. |
| `page[cursor]` | Richiesta | stringa | Facoltativo | Non pubblicato | Continuazione restituita dalla richiesta precedente. Ometti nella prima richiesta; mantieni ruolo, filtri, ordinamento e include invariato. |
| `page[limit]` | Richiesta | numero intero | Facoltativo; predefinito `10` | Non pubblicato | Dimensioni pagina: valore predefinito 10; massimo 10 con inclusione non vuota e 100 senza inclusione. Usate 10 negli esempi. |
| `sort` | Richiesta | stringa | Facoltativo; predefinito `"name"`; consentito: `name`, `date`, `dateCreated`, `dateEnrolled`, `-name`, `-date`, `dueDate`, `-dateCreated`, `-dateEnrolled`, `effectiveness`, `rating`, `-rating`, `-recommendationScore` | Non pubblicato | Scegliere il tipo di ordinamento da applicare ai risultati. L&#39;ordinamento in base al punteggio consigliato sarà applicabile solo agli oggetti di apprendimento abilitati per PRL |
| `body` | Corpo | Oggetto JSON | Facoltativo | Non pubblicato | Corpo JSON descritto separatamente di seguito. Un elenco di campi di risposta non è un elenco di autorizzazioni di scrittura. |

### Corpo dei campi

Questo POST legge i dati, non crea un LO. Il corpo è un **oggetto JSON flat** con tasti punteggiati letterali. Inserisci `include`, `page[cursor]`, `page[limit]` e `sort` nell&#39;URL. Non utilizzare un wrapper JSON:API o un campo del corpo `pageLimit` per controllare la richiesta.

| Trasparenza corpo | Tipo JSON | Significato E Sorgente Di Ingresso |
| --- | --- | --- |
| `filter.loTypes` | Matrice di stringhe | corso, programma di apprendimento, certificazione, risorsa formativa; corso predefinito. |
| `filter.catalogIds` | Matrice di stringhe | ID catalogo da GET /catalogs nel contesto Allievo. |
| `filter.learnerState` | Matrice di stringhe | enrolled, started, completed, notenrolled. |
| `filter.bookmarks` | Booleano | true seleziona i segnalibri personali; non si combina con altri filtri. |
| `filter.cityName` | Matrice di stringhe | Valori città esatti da Allievo GET /data. |
| `filter.lo.locationId` | Matrice di stringhe | Valori di gerarchia da /data/filters?type=structLocations. |
| `filter.announcedGroups` | Matrice di stringhe | ID gruppo di annunci Allievi disponibili. |
| `filter.skillName` | Matrice di stringhe | Nomi delle abilità configurati, non ID delle abilità. |
| `filter.skill.level` | Matrice di stringhe | I valori dei livelli configurati, ad esempio 2, non gli ID dei livelli di abilità composti. |
| `filter.tagName` | Matrice di stringhe | Nomi dei tag configurati esatti. |
| `language` | Matrice di stringhe | Cerca in lingue quali en e fr; non traduce il contenuto. |
| `ids` | Matrice di stringhe | Massimo 10 ID LO pubblici; ricerca diretta anziché un&#39;intersezione di ricerca. |
| `filter.duration.range` | Matrice di stringhe | Intervalli numerici come 0-200 e 300-1200. |
| `filter.priceRange` | Matrice di stringhe | Intervalli di prezzi numerici. Mantieni questa ortografia esatta. |
| `filter.price` | Stringa | gratuito o a pagamento. |
| `filter.loFormat` | Matrice di stringhe | Attività, Misto, Aula, Autonomo, Aula virtuale. |
| `filter.jobAidType` | Stringa | AI_COACH, per le query di supporto. |
| `filter.ignoreHigherOrderLOEnrollment` | Booleano | Controlla l’inclusione dei corsi costitutivi nella ricerca degli Allievi; non una concessione di accesso. |
| `filter.ignoreEnhancedLP` | Booleano | Impostazione predefinita: true; false per includere programmi di apprendimento avanzati. |
| `filter.excludeAdaptiveLps` | Booleano | Escludi i programmi di apprendimento adattivo dalla ricerca degli Allievi. |
| `filter.excludeIgnoredRecommendations` | Booleano | Escludi gli LO consigliati ignorati dall’Allievo. |
| `filter.creationDate.range` | Matrice di due stringhe di marca temporale | Un intervallo di inizio/fine ISO-8601 per la creazione. |
| `sortLanguage` | Matrice di stringhe | Al massimo quattro valori di ordinamento della lingua. |
| `filter.alternateCompleteLo.mode` | Stringa | unione o intersezione. |
| `filter.alternateCompleteLo.exclude` | Stringa | completato; richiede la modalità. |
| `filter.authors` | Matrice di oggetti | authorId e authorType; Internal o External, non combinati in una richiesta. |
| `filter.recommendationProducts` | Matrice di oggetti | Nome e livelli del prodotto configurati. |
| `filter.recommendationRoles` | Matrice di oggetti | Nome ruolo e livelli configurati. |
| `filter.advanced.catalogLabel` | Matrice di matrici | Identificatori di valori etichetta; OR all&#39;interno di ogni riga e AND tra righe. |
| `filter.advanced.tagName` | Matrice di matrici | Stringhe di tag esatte; OR all&#39;interno di ogni riga e AND tra righe. |
| `filter.availability` | Matrice di stringhe | seatAvailable e/o waitlistAvailable; al massimo due valori. |
| `filter.session.range` | Matrice di stringhe | Intervalli di data e ora nel modulo startTime_endTime; fine dopo inizio; inizio non negli ultimi; periodo massimo di 365 giorni. |

Si applicano le limitazioni per l’ordinamento/il filtro dell’elenco degli Allievi in GET. Le espressioni avanzate per tag/etichette consentono un massimo di 10 righe AND esterne e 20 alternative OR per riga. Ad esempio, due righe indicano che entrambe le condizioni devono corrispondere; i valori all&#39;interno di una riga sono alternative. Utilizza stringhe di tag reali o ID di valore dell’etichetta del catalogo dall’account di destinazione.

### Prepara una query di sola lettura

**Autorizzazione:** `learner:read`. **Prerequisiti:** Allievo registrato, accesso al catalogo appropriato e contenuto pubblicato. Il primo corpo riportato di seguito non richiede un ID account di esempio; tutti i dati restituiti dipendono ancora dall’accesso dell’Allievo.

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

**Risposta illustrativa**

```json
{
  "data": [
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Fundamentals"
          }
        ]
      }
    }
  ]
}
```

**Conferma:** lettura dei tipi di LO e degli ID restituiti, verifica la continuazione e apri un record selezionato utilizzando `GET /learningObjects/{id}`. Un risultato vuoto è un risultato valido per nessun contenuto accessibile corrispondente.

### Aggiungi un filtro catalogo e include

Sostituisci `123` con un ID catalogo restituito dall’Allievo `GET /catalogs`. Mantieni lo stesso contesto Allievo.

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/query?page[limit]=10&sort=name&include=instances,skills.skillLevel.skill
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Corpo della richiesta di esempio (JSON)**

```json
{
  "filter.loTypes": [
    "course",
    "learningProgram"
  ],
  "filter.catalogIds": [
    "123"
  ],
  "filter.ignoreEnhancedLP": false
}
```

Risolvi `data[].relationships.instances` e `skills` utilizzando la Sezione 5. Non aggiungere `ids` a un esempio per dimostrare i filtri di ricerca combinati, perché gli ID selezionano un percorso di ricerca diverso. Per i dettagli sul modulo/contenuto, segui un ID LO restituito con `GET /learningObjects/{id}`.

### Note di input

- I controlli URL hanno la precedenza sui controlli corpo; utilizza l’URL in modo coerente anche quando continui una query POST.
- I filtri Autore accettano oggetti, non un elenco di stringhe. Ottieni ID e tipi di autori dai metadati degli autori degli oggetti di apprendimento degli Allievi. Non mescolare tipi di autore interni ed esterni in un unico filtro.
- I valori di città/località/etichetta sono configurati in base ai valori della sezione 6. `filter.cityName=["true"]` non è un esempio di città significativo.
- La disponibilità descrive i risultati disponibili e non riserva una postazione. I filtri di sessione non hanno la precedenza sui criteri di visibilità o di registrazione.
- Questo non è un endpoint di ricerca in formato testo libero. Non creare un oggetto query nidificato o `q`.

### Errori e avvertenze

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| Tipo di campo o wrapper del corpo non corretto | 400 o un filtro non applicato; non dipende dal rifiuto | &#x200B;1. Sviluppatore: invia un oggetto piatto con chiavi punteggiate letterali e matrici/booleane JSON reali. 2. Sviluppatore: inserisci i controlli di paging/inclusione/ordinamento nell&#39;URL e conferma i tipi di LO e il contesto del catalogo restituiti. 3. Amministratore/Autore: nessuna modifica dell’interfaccia utente corregge un corpo dalla forma errata. |
| Tipi di autore misti | 400; ERRATE_FILTER | &#x200B;1. Sviluppatore: invia solo oggetti Autore interno o solo Autore esterno in una query. 2. Sviluppatore: utilizza identificatori e tipi restituiti per i metadati dell’autore dell’LO. 3. Autore/Amministratore: conferma il contenuto creato previsto se non vi sono corrispondenze per un filtro autore valido. |
| Espressione etichetta/tag avanzata non valida | 400; diagnostica di ingresso/filtro | &#x200B;1. Sviluppatore: mantieni al massimo 10 righe AND e 20 valori OR per riga e utilizza stringhe/ID validi. 2. Amministratore: controlla le etichette del catalogo configurato e il loro utilizzo. 3. Autore: conferma i tag/le etichette applicati al contenuto pubblicato. |
| Città, disponibilità o intervallo non valido | 400; BAD_REQUEST o ERRATE_FIELD_VALUE | &#x200B;1. Sviluppatore: ottieni valori configurati per città/località. Utilizza solo i valori di disponibilità consentiti e i limiti di intervallo validi. 2. Amministratore/Autore: conferma la configurazione dell’istanza/sessione e del percorso pertinenti. 3. Sviluppatore: avvia una nuova query dopo aver corretto il filtro. |

### Ordinamento e inclusione della paginazione

- **Paginazione:** Cursore. Omettetelo prima; ripetete POST con lo stesso corpo e altri controlli mentre continuate. Un URL successivo non sostituisce il corpo del POST.
- **Ordinamento:** Valori di ordinamento degli oggetti di apprendimento dell’Allievo dall’endpoint 1; passaggio dell’ordinamento nell’URL. Per gli ordinamenti di scadenza/data di iscrizione, imposta il sottoinsieme di stato-Allievo richiesto nel corpo.
- **Includi solo:** Allievo. Inizia senza includere, aggiungi istanze, quindi skill.skillLevel.skill. Non utilizzare percorsi loResources in questa query.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Endpoint 4

**GET /learningObjects/isMemberOfVisibleCatalogs**

**Scopo:** verificare l&#39;appartenenza a cataloghi visibili.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | `learner:read` | 15 rpm |
| Amministrazione | Operazione non supportata | Non applicabile |

**Corpo della richiesta:** Nessuno. L&#39;operazione non ha un corpo della richiesta JSON.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `ids` | Richiesta | Stringhe separate da virgole | Necessario | Non pubblicato | ID del corso separati da virgole obbligatori non vuoti; massimo 10 valori inviati, inclusi duplicati. |

### Richiesta

Ottieni ID corso da `GET /learningObjects?filter.loTypes=course`. Invia un elenco separato da virgole, non un array JSON nell’URL.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/isMemberOfVisibleCatalogs?ids=course:77341,course:77342
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Risposta

```json
{
  "course:77341": true,
  "course:77342": false
}
```

Ogni ID di corso univoco richiesto e ben formato è una chiave. `true` indica l’appartenenza a un catalogo visibile all’Allievo, inclusa la route del catalogo predefinito dell’account. `false` include corsi non associati, mancanti o non inclusi nell’account. Non è la prova che un corso non esista a livello globale. I duplicati vengono compressi nell’output, ma il limite dell’ID inviato conta ancora i valori inviati.

Non si tratta di un&#39;autorizzazione LO completa o di una verifica di idoneità all&#39;iscrizione. Un risultato positivo non determina pubblicazione, postazioni disponibili, scadenza aperta, prerequisiti, iscrizione autonoma o diritto a pagamento.

### Errori e controlli

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| ID mancanti/vuoti o sintassi di query errata | 400; parametro mancante o BAD_REQUEST | &#x200B;1. Sviluppatore: fornisci ID non vuoti come ID pubblici separati da virgole, senza parentesi, virgolette o virgole doppie. 2. Sviluppatore: utilizza gli ID restituiti dall’elenco dei corsi dell’Allievo. 3. Amministratore/Autore: nessuna correzione per le modifiche dell’interfaccia utente segnala input mancanti o non corretti. |
| Tipo di LO non del corso | 400; BAD_REQUEST | &#x200B;1. Sviluppatore: rimuovi il programma di apprendimento, la certificazione e gli ID delle risorse formative da questa chiamata relativa al solo corso. 2. Sviluppatore: utilizza invece i flussi di lavoro di dettaglio LO supportati. 3. Amministratore: controlla la condivisione del catalogo solo per un’identità del corso valida. |
| Più di 10 ID inviati | 400; BAD_REQUEST | &#x200B;1. Sviluppatore: suddivide le richieste in lotti di almeno 10 valori inviati, inclusi i duplicati. 2. Sviluppatore: conserva ogni richiesta non riuscita come errore; non creare una falsa mappa. 3. Amministratore dell’integrazione: nessuna concessione aggiuntiva aumenta questo limite del batch. |

Per ottenere un risultato falso valido da verificare, **L’Amministratore** controlla Cataloghi > Contenuto, stato abilitato, condivisione e verifica del gruppo dell’Allievo. **L&#39;autore** controlla la pubblicazione e le istanze separatamente; l&#39;appartenenza da sola non risponde a tali domande.

### Ordinamento e inclusione della paginazione

- **Paginazione:** nessuna; estremità batch 10.
- **Ordinamento:** Nessun parametro di ordinamento pubblicato. Non aggiungerne uno.
- **Includi:** non pubblicato per entrambi i ruoli. La risposta è una mappa booleana diretta. Il ruolo di amministratore non è supportato.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Punto finale 5

**GET /learningObjects/{id}/relatedLOs**

**Scopo:** recuperare il corso correlato.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | `learner:read` | 15 rpm |
| Amministrazione | Operazione non supportata | Non applicabile |

**Corpo della richiesta:** Nessuno. L&#39;operazione non ha un corpo della richiesta JSON.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `include` | Richiesta | stringa | Facoltativo | Non pubblicato | Percorsi delle risorse correlate. Utilizzare i percorsi specifici del ruolo in questo endpoint e nella Sezione 5. |
| `limit` | Richiesta | numero intero | Facoltativo; predefinito `5` | Non pubblicato | Questo è il limite massimo del numero di oggetti RelatedLO che verranno restituiti |
| `id` | Tracciato | stringa | Necessario | Non pubblicato | Indica l’ID dell’oggetto di apprendimento per il quale vengono richiesti i dati, che è soggetto alle autorizzazioni necessarie |
| `type` | Richiesta | stringa | Facoltativo; predefinito `"recommendations"`; consentito: `recommendations`, `learningPrograms`, `sourceAlternateLOs` | Non pubblicato | Tipo di oggetti di apprendimento correlati da recuperare. Il suggerimento restituirà gli LO consigliati, mentre i Programmi di apprendimento restituiranno i relativi Programmi di apprendimento |

### Recupera apprendimento correlato

Utilizza un ID LO dall’elenco/dettaglio degli oggetti di apprendimento dell’Allievo. Per `sourceAlternateLOs`, la destinazione deve essere un corso o un programma di apprendimento.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=recommendations&limit=5
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "course:77342",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Secure Cloud Operations"
          }
        ]
      }
    }
  ],
  "meta": {
    "count": 1
  }
}
```

### Modalità di relazione

| testo | Significato | Distinzione importante |
| --- | --- | --- |
| consigli | Apprendimento correlato consigliato; impostazione predefinita | I dati dei suggerimenti e la visibilità degli Allievi determinano i candidati |
| programmi di apprendimento | Programmi di apprendimento correlati | Non è un sinonimo di classificazione |
| sourceAlternateLOs | Alternative visibili che possono completare l’LO di destinazione | Solo gli obiettivi del corso/programma di apprendimento; configurazione, non cronologia dell’Allievo completato |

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

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=recommendations&limit=5&include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Se necessario, aggiungi `instances.badge` per le definizioni dei badge configurate. Seguire gli LO e gli ID istanza restituiti; un elemento correlato non diventa un&#39;iscrizione. `meta.count` può superare il numero restituito dopo l&#39;applicazione del limite e zero candidati visibili possono restituire un elenco vuoto.

### Errori e controlli

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| ID di origine non valido o valore di tipo non supportato | 400; BAD_REQUEST o FIELD_TYPE_ERRATE | &#x200B;1. Sviluppatore: riscopri l’LO di origine e scegli uno dei valori dei caratteri pubblicati. 2. Amministratore: conferma l’accesso al catalogo Allievi/pubblico. 3. Autore: conferma la pubblicazione e la configurazione di apprendimento padre/figlio o alternativo prevista. |
| Destinazione certificazione o risorsa formativa per alternative di origine | 400; BAD_REQUEST | &#x200B;1. Sviluppatore: utilizza un corso o un target del programma di apprendimento per gli LO alternativi di origine. 2. Autore/Amministratore: conferma la configurazione di una relazione di completamento alternativa per tale destinazione. 3. Sviluppatore: non dedurre il completamento alternativo da un elenco di raccomandazioni vuoto o non correlato. |
| Nessun risultato | 200; elenco dati vuoto | &#x200B;1. Sviluppatore: conferma la modalità Allievo e richiesta e distingue un elenco vuoto da un errore. 2. Amministratore: conferma i consigli pertinenti e la condivisione del catalogo. 3. Autore: conferma i contenuti correlati o alternativi pubblicati; non ampliare l&#39;accesso per compilare un elenco facoltativo. |

Utilizza un `limit` positivo. Risultati cap per le modalità programma Recommendations e correlate a 10. Le alternative sorgente considerano al massimo 50 candidati visibili; nessuna delle due modalità fornisce un’esportazione del cursore.

### Ordinamento e inclusione della paginazione

- **Paginazione:** limite superiore N, valore predefinito 5. Non viene pubblicata alcuna continuazione di cursore/scostamento; meta.count non è la prova di una sequenza di pagine.
- **Ordinamento:** Nessun parametro di ordinamento. Utilizzare l&#39;ordine restituito specifico per la modalità.
- **Includi solo:** Allievo. Inizia con instance, quindi instance.badge; utilizza i dettagli LO per esigenze di contenuto più approfondite.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Punto finale 6

**GET /learningObjects/{loId}/applicableCertification**

**Scopo:** risolvere una certificazione applicabile.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | `learner:read` | 70 rpm |
| Amministrazione | Operazione non supportata | Non applicabile |

**Corpo della richiesta:** Nessuno. L&#39;operazione non ha un corpo della richiesta JSON.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `include` | Richiesta | stringa | Facoltativo | Non pubblicato | Percorsi delle risorse correlate. Utilizzare i percorsi specifici del ruolo in questo endpoint e nella Sezione 5. |
| `loId` | Tracciato | stringa | Necessario | Non pubblicato | ID LO pubblico da GET /learningObjects. Consulta i tipi di LO supportati e i prerequisiti di seguito. |

### Scegli l’ID principale

1. Recupera la certificazione utilizzando l’endpoint di dettaglio LO dell’Allievo.
2. Lettura di `data.attributes.rootCertificationId`. Utilizzo che ha restituito l&#39;ID di certificazione pubblico invariato.
3. Chiama l’endpoint di risoluzione con lo stesso contesto di Allievo. Non sostituire un ID istanza/iscrizione o supporre che la versione più recente sia quella principale.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/certification:2201/applicableCertification
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "certification:2202",
    "type": "learningObject",
    "attributes": {
      "loType": "certification",
      "rootCertificationId": "certification:2201",
      "recurVersion": 2,
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Certification"
        }
      ]
    }
  }
}
```

Nell&#39;esempio viene mostrata la radice di input e una versione risolta diversa. L’iscrizione dell’Allievo alla catena non ricorrente viene considerata per prima, in ordine di versione di ricorrenza. In caso contrario, viene selezionata l&#39;ultima versione della certificazione non ricorrente e non eliminata. L’LO selezionato deve ancora superare la visibilità dell’Allievo; non si tratta di una promessa incondizionata di restituire l’ultima versione pubblicata o una versione visibile precedente.

### Espandi la certificazione risolta

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/certification:2201/applicableCertification?include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/certification:2201/applicableCertification?include=subLOs.instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

`data.id` primario della risposta è l&#39;ID di certificazione risolto. Utilizza il collegamento `instances` per una successiva operazione di istanza e `subLOs` per identificare i corsi costitutivi. Non continuare a utilizzare l&#39;ID radice come se identificasse l&#39;istanza della versione restituita.

### Errori e controlli

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| ID non valido, tipo errato o certificazione non radice | 400; BAD_REQUEST o diagnostica di input | &#x200B;1. Sviluppatore: ottieni il rootCertificationId dai dettagli della certificazione degli Allievi e conserva il prefisso di certificazione. 2. Sviluppatore: non superare un corso, istanza o ID di iscrizione. 3. Amministratore: conferma la catena di certificazione prevista se la versione radice o la versione restituita non è quella prevista. |
| Nessuna certificazione applicabile o visibile | 400; OBJECT_DOESNT_EXIST | &#x200B;1. Sviluppatore: controlla l’Allievo che ha effettuato l’accesso e l’account e riscopri la certificazione utilizzando tale Allievo. 2. Amministratore: conferma la condivisione del catalogo e la configurazione della certificazione/versione. 3. Autore/Amministratore: conferma il ciclo di vita e i contenuti disponibili; non utilizzare l’identità di amministratore come esclusione dell’Allievo. |

### Ordinamento e inclusione della paginazione

- **Paginazione:** nessuna; un LO applicabile è stato risolto.
- **Ordinamento:** Nessun parametro di ordinamento pubblicato. Non aggiungerne uno.
- **Includi solo:** Allievo. Inizia con le istanze; subLOs.instance può identificare l&#39;apprendimento dei componenti. Leggere data.id come versione risolta, non come radice di input.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Punto finale 7

**GET /learningObjects/{loId}/instance/{loInstanceId}**

**Scopo:** recuperare un&#39;istanza.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | `learner:read` | 15 rpm |
| Amministrazione | `admin:read` | Nessuna percentuale per operazione pubblicata |

**Corpo della richiesta:** Nessuno. L&#39;operazione non ha un corpo della richiesta JSON.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `include` | Richiesta | stringa | Facoltativo | Facoltativo | Percorsi delle risorse correlate. Utilizzare i percorsi specifici del ruolo in questo endpoint e nella Sezione 5. |
| `loId` | Tracciato | stringa | Necessario | Necessario | ID LO pubblico da GET /learningObjects. Consulta i tipi di LO supportati e i prerequisiti di seguito. |
| `loInstanceId` | Tracciato | stringa | Necessario | Necessario | ID istanza da dettaglio LO con include=instance. Selezionare un&#39;istanza dello stesso LO. |

### Seleziona un’istanza dell’LO

Ottieni `loId` e `loInstanceId` tramite `GET /learningObjects/{id}?include=instances`. Utilizzare l&#39;ID istanza restituito completo anziché un ID di iscrizione o un numero di pianificazione ipotizzato.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341_88001",
    "type": "learningObjectInstance",
    "attributes": {
      "isDefault": true,
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Default Instance"
        }
      ]
    },
    "relationships": {
      "loResources": {
        "data": [
          {
            "id": "course:77341_88001_99001_0",
            "type": "learningObjectResource"
          }
        ]
      }
    }
  }
}
```

Questa risposta di istanza abbreviata si collega ai relativi moduli ma non li espande. Prima di offrire una scelta di iscrizione, Inspect ha creato date/scadenze, configurazione della sede e relazioni disponibili. Una definizione di istanza non è un’iscrizione degli Allievi o una prenotazione di posti disponibili.

### Espandi moduli

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001?include=loResources
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001?include=loResources.resources
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Risolvi `data.relationships.loResources.data[]` in `learningObjectResource`, quindi la relazione `resources` di ogni modulo con `resource`. Per recuperare un badge configurato, utilizzare `include=badge`. Per l’iscrizione dell’Allievo, se disponibile, utilizza la relazione `enrollment` del modello di Allievo; non è una relazione di amministratore. Il modello di istanza descrive il collegamento di iscrizione per i corsi; non presumere che ogni tipo di LO abbia lo stesso collegamento.

### Errori e controlli

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| Coppia LO/istanza non valida o non corrispondente | 400; BAD_REQUEST | &#x200B;1. Sviluppatore: prendi entrambi gli ID dalla stessa risposta di dettaglio LO e codificali invariati. 2. Sviluppatore: non sostituire un ID di iscrizione utente con loInstanceId. 3. Amministratore/Autore: conferma l’istanza selezionata nell’LO previsto quando viene mantenuto un vecchio ID. |
| L’Allievo non può visualizzare l’LO | 400; OBJECT_DOESNT_EXIST | &#x200B;1. Sviluppatore: verifica l’individuazione utilizzando l’Allievo e l’account previsti. 2. Amministratore: conferma il contenuto/la condivisione del catalogo e l’iscrizione ai gruppi. 3. Autore: conferma lo stato pubblicato/ciclo di vita e le istanze previste. |
| Dati di dettaglio vuoti o parziali | Una risposta corretta potrebbe non disporre di una risorsa di istanza utilizzabile | &#x200B;1. Sviluppatore: analizza i dati e la diagnostica e riscopri le istanze correnti. 2. Amministratore/Autore: controlla se l’istanza è stata ritirata, sostituita o rimossa e seleziona l’istanza disponibile prevista. 3. Sviluppatore: non considerare solo HTTP 200 come prova che un&#39;istanza può essere registrata o avviata. |

### Ordinamento e inclusione della paginazione

- **Paginazione:** Nessuna; istanza singola.
- **Ordinamento:** Nessun parametro di ordinamento pubblicato. Non aggiungerne uno.
- **Includi:** entrambi i ruoli supportano le relazioni di istanza applicabili. Vengono visualizzati la chiamata pulita, loResources e loResources.resources. L’iscrizione degli Allievi rimane di sola lettura.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Punto finale 8

**GET /learningObjects/{loId}/instance/{loInstanceId}/conflictSessions**

**Scopo:** recuperare le sessioni in conflitto.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | `learner:read` | 15 rpm |
| Amministrazione | Operazione non supportata | Non applicabile |

**Corpo della richiesta:** Nessuno. L&#39;operazione non ha un corpo della richiesta JSON.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `include` | Richiesta | stringa | Facoltativo | Non pubblicato | Percorsi delle risorse correlate. Utilizzare i percorsi specifici del ruolo in questo endpoint e nella Sezione 5. |
| `page[offset]` | Richiesta | numero intero | Facoltativo; predefinito `0` | Non pubblicato | Posizione iniziale non negativa; valore predefinito: 0. Questa operazione utilizza il paging offset, non un cursore. |
| `page[limit]` | Richiesta | numero intero | Facoltativo; predefinito `10` | Non pubblicato | Dimensioni pagina: utilizzare da 1 a 10, anche quando l’inclusione è assente. |
| `loId` | Tracciato | stringa | Necessario | Non pubblicato | ID LO pubblico da GET /learningObjects. Consulta i tipi di LO supportati e i prerequisiti di seguito. |
| `loInstanceId` | Tracciato | stringa | Necessario | Non pubblicato | ID istanza da dettaglio LO con include=instance. Selezionare un&#39;istanza dello stesso LO. |

### Trovare le sessioni sovrapposte

Utilizza lo e gli ID di istanza selezionati dai dettagli LO. Si tratta di una verifica del contesto dell’Allievo; non riserva un posto né iscrive l’Allievo.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/conflictingSessions?page[offset]=0&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "example-conflict-id",
      "type": "sessionConflict",
      "relationships": {
        "course": {
          "data": {
            "id": "course:77342",
            "type": "learningObject"
          }
        },
        "courseInstance": {
          "data": {
            "id": "course:77342_88003",
            "type": "learningObjectInstance"
          }
        },
        "learningObjectResource": {
          "data": {
            "id": "course:77342_88003_99002_0",
            "type": "learningObjectResource"
          }
        },
        "rootLearningObject": {
          "data": {
            "id": "learningProgram:9102",
            "type": "learningObject"
          }
        },
        "rootLearningObjectInstance": {
          "data": {
            "id": "learningProgram:9102_91021",
            "type": "learningObjectInstance"
          }
        }
      }
    }
  ]
}
```

Leggi le relazioni del conflitto invece di aspettarti il titolo del corso o l’orario della sessione come attributi principali. `course` identifica il corso in conflitto; `rootLearningObject` può identificare il programma di apprendimento o un altro LO radice. Mantenere il collegamento di istanza e modulo specifico durante la visualizzazione del conflitto.

### Espandere i dettagli del conflitto

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/conflictingSessions?page[offset]=0&page[limit]=10&include=learningObjectResource
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/conflictingSessions?page[offset]=0&page[limit]=10&include=learningObjectResource.resources,course,courseInstance
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Risolvere il contenuto/le risorse di recapito del modulo per informazioni sulla sessione applicabile. Un elenco vuoto completato indica che non sono stati restituiti conflitti per il contesto della richiesta; non è una prova di postazioni disponibili, un&#39;autorizzazione a pagamento o l&#39;idoneità all&#39;iscrizione. I dati in conflitto possono cambiare a seconda delle pianificazioni e delle iscrizioni.

### Errori e controlli

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| Coppia LO/istanza errata o destinazione risorsa formativa | 400; BAD_REQUEST | &#x200B;1. Sviluppatore: utilizza un&#39;istanza dello stesso LO e non inviare un obiettivo delle risorse formative. 2. Amministratore/Autore: analizza l’istanza del corso/programma prevista e la mappatura della sessione. 3. Sviluppatore: ripeti la lettura con gli ID restituiti corretti. |
| Offset negativo, limite non valido o inclusione | 400; BAD_REQUEST, PAGE_LIMIT_OVER_MAX o diagnostica del percorso del modello | &#x200B;1. Sviluppatore: offset iniziale a 0, limite di pagina da 1 a 10 e utilizzo delle relazioni pubblicate. 2. Sviluppatore: utilizza lo stesso ruolo/istanza e i normali controlli di paging nelle richieste successive. 3. Amministratore/Autore: nessuna modifica dell’interfaccia utente corregge la paginazione negativa o un nome di relazione non valido. |
| Recupero dei conflitti non riuscito | Diagnostica di input/servizio; non un elenco di conflitti vuoto | &#x200B;1. Sviluppatore: mantiene i dettagli dello stato e della risposta sanzionata; non sostituire l&#39;errore senza conflitti. 2. Amministratore/Autore: controlla le sessioni dell’istanza pertinenti se l’errore è specifico di un’istanza configurata. 3. Sviluppatore: fornisci gli ID sanificati e la risposta al supporto se una lettura valida continua a non riuscire. |

### Ordinamento e inclusione della paginazione

- **Paginazione:** offset, valore predefinito 0; dimensioni pagina predefinite/massimo 10. Segui quando fornito, altrimenti avanzare in base alle dimensioni di pagina richieste e fermarsi in una pagina terminale vuota.
- **Ordinamento:** Nessun ordinamento configurabile pubblicato. Non dipende da un ordinamento personalizzato.
- **Includi solo:** Allievo. Inizia con learningObjectResource, quindi learningObjectResource.resources. course e courseInstance possono fornire il contesto corrispondente.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Punto finale 9

**GET /learningObjects/{loId}/instance/{loInstanceId}/l1Feedback**

**Scopo:** recuperare il modulo di feedback L1.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | `learner:read` | 15 rpm |
| Amministrazione | Operazione non supportata | Non applicabile |

**Corpo della richiesta:** Nessuno. L&#39;operazione non ha un corpo della richiesta JSON.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `loId` | Tracciato | stringa | Necessario | Non pubblicato | ID LO pubblico da GET /learningObjects. Consulta i tipi di LO supportati e i prerequisiti di seguito. |
| `loInstanceId` | Tracciato | stringa | Necessario | Non pubblicato | ID istanza da dettaglio LO con include=instance. Selezionare un&#39;istanza dello stesso LO. |

### Recuperare il modulo prima di inviare le risposte

Utilizza il corso o il programma di apprendimento e gli ID istanza selezionati dai dettagli dell’LO. Per l’istanza deve essere abilitato il feedback. Un modulo disponibile non è di per sé un’autorizzazione all’invio prima di completare il corso di formazione richiesto.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/l1Feedback
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "example-feedback-form-id",
    "type": "feedbackInfo",
    "attributes": {
      "score": 0,
      "showAutomatically": true,
      "questions": [
        {
          "questionId": "1",
          "questionType": "scaleTen",
          "mandatory": true,
          "order": 1,
          "rangeStart": 1,
          "rangeEnd": 10
        }
      ]
    }
  }
}
```

Leggi `data.attributes.questions[]` direttamente. Questi sono oggetti domanda incorporati, non una relazione denominata `questions`. L&#39;opzione Mantieni tutti ha restituito `questionId` e `questionType`. Rispetta `mandatory`, `rangeStart`, `rangeEnd` e `textMaxLength` quando questi campi vengono restituiti. L&#39;esempio è un modulo con una domanda in scala; non riutilizzare tale domanda per un&#39;istanza con un modulo diverso.

`showAutomatically` descrive l&#39;impostazione della presentazione del feedback. L&#39;ID del modulo non sostituisce l&#39;ID di iscrizione Allievo utilizzato da `POST /enrollments/{id}/l1Feedback`. Ottieni l’ID di iscrizione dall’elenco o dal dettaglio di iscrizione degli allievi.

### Configurare il feedback nell’interfaccia utente

1. **Amministratore:** esamina il modulo assegnato a un corso o a un&#39;istanza del programma di apprendimento specifica.
2. Negli account che utilizzano moduli riutilizzabili, controlla i **moduli di feedback** e le impostazioni del **feedback degli allievi** del corso. Le istanze esistenti possono mantenere il modulo assegnato.
3. Nell&#39;interfaccia utente di feedback esistente, seleziona **Impostazioni > Feedback** e l&#39;impostazione di feedback L1 dell&#39;istanza.
4. Per un corso all’interno di un programma di apprendimento, controlla la configurazione del feedback per corso e l’impostazione del feedback per istanza del corso; un interruttore non sostituisce l’altro.
5. **Sviluppatore:** recupera nuovamente il modulo dopo le modifiche alla configurazione prima di creare le risposte.

### Errori e controlli

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| Il feedback è disabilitato o non è disponibile alcun modulo utilizzabile | 400; OBJECT_DOCUMENT_EXIST; il feedback non è abilitato per l’oggetto di apprendimento richiesto | &#x200B;1. Sviluppatore: conferma gli ID esatti di corso/programma e istanza. 2. Amministratore: abilita/controlla il feedback sull’istanza e verifica il modulo assegnato nell’interfaccia utente di feedback applicabile. 3. Sviluppatore: ripeti questo GET prima di inviare; non inventare le domande mancanti. |
| Tipo di LO non supportato o coppia non valida | 400; ERRATE_FIELD_VALUE o BAD_REQUEST | &#x200B;1. Sviluppatore: utilizza un corso o un programma di apprendimento e un’istanza ad esso appartenente. 2. Amministratore: controlla il corso di formazione previsto e la selezione delle istanze. 3. Sviluppatore: non dedurre il supporto per la certificazione API da una funzionalità di feedback offerta altrove nell’interfaccia utente. |
| L’Allievo non può recuperare l’LO | 400; OBJECT_DOESNT_EXIST | &#x200B;1. Sviluppatore: utilizza l’Allievo previsto e l’area geografica o l’account corretto. 2. Amministratore: controlla condivisione catalogo/pubblico. 3. Autore: conferma la pubblicazione e le istanze previste. |

### Ordinamento e inclusione della paginazione

- **Paginazione:** Nessuna; un form.
- **Ordinamento:** Nessun parametro di ordinamento pubblicato. Non aggiungerne uno.
- **Includi:** non pubblicato per entrambi i ruoli. Leggere le domande come attributi e utilizzare il punto finale di invio del feedback separato per le risposte.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Endpoint 10

**POST /learningObjects/{loId}/instance/{loInstanceId}/refreshCompletion**

**Scopo:** aggiornare il completamento adattivo.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | `learner:write` | 10 rpm |
| Amministrazione | Operazione non supportata | Non applicabile |

**Corpo della richiesta:** Nessuno. L&#39;operazione non ha un corpo della richiesta JSON.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `loId` | Tracciato | stringa | Necessario | Non pubblicato | ID LO pubblico da GET /learningObjects. Consulta i tipi di LO supportati e i prerequisiti di seguito. |
| `loInstanceId` | Tracciato | stringa | Necessario | Non pubblicato | ID istanza da dettaglio LO con include=instance. Selezionare un&#39;istanza dello stesso LO. |

### Da utilizzare solo per l’apprendimento adattivo ammissibile

Questa azione ripristina il completamento dell’Allievo che ha effettuato l’accesso in un **corso adattivo o programma di apprendimento adattivo**. Cancella il risultato di completamento e di superamento per l&#39;istanza. Per un corso, restituisce anche le iscrizioni del modulo inattivo dell’Allievo a uno stato attivo o in attesa, invia una notifica di avanzamento e attiva il rollback di qualsiasi completamento alternativo da esso dipendente. Non si tratta di un comando di lettura, di un comando generico di contrassegno di completamento, di un ripristino del modulo o di un aggiornamento della cache.

**Autorizzazione:** `learner:write`. **Corpo:** nessuno. **Tipi di LO supportati:** `course` e `learningProgram` con prerequisito per contenuto adattivo.

### Prerequisiti

1. **Amministratore/Autore:** confermare che la destinazione è apprendimento adattivo configurato per l’Allievo di prova; non modificare la configurazione del corso non correlato al solo scopo di rendere disponibile questa chiamata.
2. **Sviluppatore:**: ottieni gli ID LO/istanza dai dettagli LO dell’Allievo e conferma l’iscrizione corrente dell’Allievo tramite `GET /enrollments` o i relativi dettagli.
3. L’Allievo deve essere iscritto e completato nell’istanza pertinente. Per un corso, i moduli obbligatori applicabili devono esistere per quell’Allievo.
4. L&#39;idoneità per l&#39;aggiornamento del completamento viene verificata prima della modifica. Un record completato non rende automaticamente idonea ogni richiesta di aggiornamento.
5. Utilizza un account di prova e una conferma Allievo intenzionale perché l’azione modifica lo stato di apprendimento.

### Richiesta e risposta

Sostituire entrambi gli ID con il corso adattivo previsto e la relativa istanza. Lascia il corpo vuoto.

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/refreshCompletion
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 200 OK
```

Per un programma di apprendimento, utilizza il proprio LO e gli ID istanza:

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/learningProgram:9102/instances/learningProgram:9102_91021/refreshCompletion
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Conferma il risultato

1. Leggi nuovamente la stessa iscrizione dell’Allievo utilizzando l’ID di iscrizione ottenuto prima della modifica, a meno che la risposta o l’individuazione non identifichi un’iscrizione corrente diversa.
2. Inspect `state`, `dateCompleted`, `progressPercent` e i livelli di modulo applicabili, non solo lo stato HTTP.
3. Leggi nuovamente i dettagli dell’LO/istanza per i contenuti applicabili dell’Allievo. Aggiorna qualsiasi visualizzazione dell’applicazione che mostri un apprendimento completato.
4. Non promettere che i distintivi o tutti i report a valle rimangano invariati. L’azione invia una notifica di avanzamento e ripristina qualsiasi completamento alternativo che dipendeva da questo completamento. Prima dell’uso, esamina il flusso di lavoro previsto per l’Allievo con l’Amministratore.

### Errori e controlli

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| Non iscritto | 400; errorId ERROR_NOT_ENROLLED quando restituito | &#x200B;1. Sviluppatore: recupera l’iscrizione corrente dell’Allievo e verifica gli ID degli oggetti di apprendimento e delle istanze. 2. Amministratore: analizza l’Allievo con il corso/programma di destinazione e l’istanza selezionata. 3. Sviluppatore: utilizza il contesto di iscrizione effettivo; non aggiungere un altro ID utente a questa operazione autonoma. |
| Non completato | 400; errorId ERROR_NOT_COMPLETED quando restituito | &#x200B;1. Sviluppatore: leggi lo stato di iscrizione/dateCompleted prima di chiamare refresh. 2. Amministratore: analizza il record di completamento dell’Allievo e l’istanza selezionata. 3. Sviluppatore: non utilizzare refreshCompletion per contrassegnare l’apprendimento incompleto come completato. |
| Non idoneo per l&#39;aggiornamento del completamento | 400; errorId ERROR_NOT_eligible_FOR_ROLLBACK quando restituito | &#x200B;1. Sviluppatore: interrompi i tentativi automatici e rileggi l’iscrizione o il contenuto dell’Allievo. 2. Amministratore/Autore: analizza la configurazione adattiva e i requisiti di completamento applicabili. 3. Sviluppatore: richiede l&#39;aggiornamento solo tramite il flusso di lavoro idoneo previsto; non sostituisce le regole di apprendimento. |
| Destinazione non adattiva o non valida | 400; un corso o un programma di apprendimento non adattivo restituisce il titolo `An internal error occurred` | &#x200B;1. Sviluppatore: conferma il tipo di ID pubblico e che l&#39;istanza appartiene ad esso. 2. Amministratore/Autore: verifica che il contenuto previsto sia adattivo. 3. Sviluppatore: non sostituire un corso ordinario, certificazione o risorsa formativa. |

Lo stato è 400 per queste categorie di errori pubblici, ma un nome upstream può essere visualizzato in `errorId` anziché in `code`. Una richiesta rifiutata può contenere anche il titolo `An internal error occurred`, pertanto corrisponde allo stato HTTP `title` e `source.info`, non al nome maiuscolo. Utilizzare la risposta completa, come spiegato nel Paragrafo 39.

### Ordinamento e inclusione della paginazione

- **Paginazione:** Nessuna.
- **Ordinamento:** Nessun parametro di ordinamento pubblicato. Non aggiungerne uno.
- **Includi:** non pubblicato. La risposta corretta è vuota; utilizzare in seguito gli GET di iscrizione/dettaglio.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Punto finale 11

**GET /learningObjects/{loId}/instance/{loInstanceId}/summary**

**Scopo:** recuperare un riepilogo dell&#39;istanza.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | `learner:read` | 80 rpm |
| Amministrazione | `admin:read` | Nessuna percentuale per operazione pubblicata |

**Corpo della richiesta:** Nessuno. L&#39;operazione non ha un corpo della richiesta JSON.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `loId` | Tracciato | stringa | Necessario | Necessario | ID LO pubblico da GET /learningObjects. Consulta i tipi di LO supportati e i prerequisiti di seguito. |
| `loInstanceId` | Tracciato | stringa | Necessario | Necessario | ID istanza da dettaglio LO con include=instance. Selezionare un&#39;istanza dello stesso LO. |
| `excludeCompletionCount` | Richiesta | booleano | Facoltativo | Non pubblicato | Se escludere il conteggio di completamento come parte del riepilogo dell&#39;istanza di LOI, l&#39;esclusione del conteggio può migliorare le prestazioni |

### Recuperare i conteggi per un&#39;istanza

Utilizzare un ID istanza restituito da dettaglio LO, non un ID di registrazione.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/summary
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/summary
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "example-summary-id",
    "type": "loInstanceSummary",
    "attributes": {
      "seatLimit": 30,
      "enrollmentCount": 18,
      "waitlistCount": 2,
      "completionCount": 8,
      "waitlistLimit": 10
    }
  }
}
```

Il riepilogo riporta le informazioni a livello di istanza. L’applicabilità sul campo varia in base al tipo di LO e alla configurazione disponibile. Un limite/conteggio di posti non è una prenotazione o una garanzia di successo di un&#39;iscrizione successiva. Conservare l&#39;ID istanza reale dai dettagli LO per altre operazioni dell&#39;istanza; un ID record di riepilogo non è un&#39;iscrizione o un identificatore di istanza da costruire autonomamente.

### Opzione di conteggio dei completamenti dell’Allievo

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/summary?excludeCompletionCount=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

`excludeCompletionCount` è un parametro Allievo. L’omissione del conteggio dei completamenti non equivale a zero completamenti. Non viene pubblicato come controllo query amministratore.

### Errori e controlli

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| Identificatori LO/istanza errati | 400 o risultato di dettaglio inutilizzabile | &#x200B;1. Sviluppatore: riscopri l’istanza nell’LO previsto; conserva entrambi gli ID completi. 2. Amministratore/Autore: analizza l’istanza e il ciclo di vita selezionati se un identificatore precedente non viene più risolto. 3. Sviluppatore: analizza dati e diagnostica invece di sostituire il conteggio zero per un errore. |
| Accesso degli Allievi o contenuto non disponibile | Diagnostica mancante/accesso o riepilogo non utilizzabile | &#x200B;1. Sviluppatore: verifica il contesto dell’Allievo e dell’ospitante regionale. 2. Amministratore: controlla il catalogo/gruppo di destinatari e l’istanza selezionata. 3. Autore: conferma il ciclo di vita dei contenuti, se pertinente; non considerare un riepilogo non disponibile come capacità in tempo reale. |

### Ordinamento e inclusione della paginazione

- **Paginazione:** Nessuna; un solo riepilogo.
- **Ordinamento:** Nessun parametro di ordinamento pubblicato. Non aggiungerne uno.
- **Includi:** non pubblicato. I conteggi sono attributi, non relazioni da espandere. Usa LO/dettagli istanza per le risorse collegate.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Punto finale 12

**GET /preview/learningObjects**

**Scopo:** recuperare i metadati di anteprima in un batch.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | `learner:read` | 15 rpm |
| Amministrazione | Operazione non supportata | Non applicabile |

**Corpo della richiesta:** Nessuno. L&#39;operazione non ha un corpo della richiesta JSON.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `ids` | Richiesta | Stringhe separate da virgole | Necessario | Non pubblicato | ID LO pubblici separati da virgole obbligatori; massimo 100 ID inviati. Nessun paging o inclusione. |

### Recuperare metadati leggeri per gli oggetti di apprendimento noti

Ottieni ID LO pubblici tramite l’Allievo `GET /learningObjects`. Questa operazione non è un’anteprima del lettore di contenuti, un’anteprima di creazione o un’esportazione di bozze illimitata.

```http
GET https://learningmanager.adobe.com/primeapi/v2/preview/learningObjects?ids=course:77341,learningProgram:9102
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "example-course-preview-id",
      "type": "learningObjectPreview",
      "attributes": {
        "imageUrl": "https://example.com/images/cloud-security.png",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Fundamentals"
          }
        ]
      }
    },
    {
      "id": "example-program-preview-id",
      "type": "learningObjectPreview",
      "attributes": {
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Learning Path"
          }
        ]
      }
    }
  ]
}
```

Il modello di anteprima contiene gli attributi lightweight `imageUrl`, `catalogLabels` e `localizedMetadata`. Mantenere l&#39;ID LO di input per le operazioni di dettaglio LO, istanza o iscrizione; non sostituire un ID risorsa di anteprima.

Il batch accetta al massimo **100 ID LO inviati**. La descrizione degli ID generici del riferimento API indica 10. Questa operazione di anteprima ha un proprio limite di 100 ID. L&#39;esempio mantiene il batch piccolo. I record invisibili o non disponibili possono essere omessi da un risultato batch, quindi confrontare i record restituiti con il set richiesto anziché utilizzare la posizione della matrice.

### Errori e controlli

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| ID mancanti, formato non valido o batch eccessivo | 400; diagnostica required-parameter o BAD_REQUEST | &#x200B;1. Sviluppatore: fornisci ID LO pubblici validi, separati da virgole, con un massimo di 100 valori inviati. 2. Sviluppatore: rimuovi parentesi, virgolette, token vuoti ed identificatori JSON da un’altra famiglia di risorse. 3. Amministratore/Autore: nessuna impostazione dell’interfaccia utente corregge un batch in formato non valido o di dimensioni eccessive. |
| Numero di record di anteprima inferiore a quello richiesto | 200; elenco dei dati abbreviato | &#x200B;1. Sviluppatore: mantieni gli LO ID originali e verifica l’accesso tramite individuazione/dettaglio degli Allievi. 2. Amministratore: controlla la condivisione del catalogo e il pubblico degli allievi. 3. Autore: controlla la pubblicazione/il ciclo di vita, se appropriato; non presumere che un’anteprima mancante dimostri l’eliminazione globale. |

### Ordinamento e inclusione della paginazione

- **Paginazione:** nessuna; solo batch di ID, massimo 100. Non aggiungere controlli cursore/scostamento/pagina.
- **Ordinamento:** Nessun parametro di ordinamento pubblicato. Non aggiungerne uno.
- **Includi:** non pubblicato. In questo flusso di lavoro non è presente alcuna espansione di relazione tra i metadati di anteprima.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Punto finale 13

**GET /preview/learningObjects/{id}**

**Scopo:** recuperare i metadati di anteprima.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | `learner:read` | 15 rpm |
| Amministrazione | `admin:read` | Nessuna percentuale per operazione pubblicata |

**Corpo della richiesta:** Nessuno. L&#39;operazione non ha un corpo della richiesta JSON.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `id` | Tracciato | stringa | Necessario | Necessario | Indica l’ID dell’oggetto di apprendimento per il quale vengono richiesti i dati, che è soggetto alle autorizzazioni necessarie |

### Richiesta

Utilizza un ID LO dall’individuazione degli LO autorizzati. Il percorso accetta l’ID LO, non un identificatore di risorsa di anteprima.

```http
GET https://learningmanager.adobe.com/primeapi/v2/preview/learningObjects/course:77341
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/preview/learningObjects/course:77341
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "example-course-preview-id",
    "type": "learningObjectPreview",
    "attributes": {
      "imageUrl": "https://example.com/images/cloud-security.png",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    }
  }
}
```

Leggete i metadati leggeri della presentazione. Per le impostazioni di iscrizione, le istanze, i moduli, le relazioni di abilità o l’avanzamento degli Allievi, utilizza le operazioni LO, istanza e iscrizione corrispondenti. La disponibilità dell’anteprima non è la prova che un Allievo può iscriversi o avviare l’elemento.

### Errori e controlli

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| ID LO non valido | 400; BAD_REQUEST | &#x200B;1. Sviluppatore: utilizza un LO ID pubblico restituito dall&#39;elenco degli LO autorizzati corrispondente. 2. Sviluppatore: non utilizzare un ID istanza, iscrizione o risorsa di anteprima. 3. Amministratore/Autore: nessuna modifica dell’interfaccia utente corregge il formato di input. |
| Destinazione Allievo sconosciuta o invisibile | 400; OBJECT_DOCUMENT_EXIST o dati di risposta non disponibili | &#x200B;1. Sviluppatore: riscopri l’LO con il token Allievo previsto e analizza i dati di risposta. 2. Amministratore: controlla il pubblico/la condivisione del catalogo. 3. Autore: verifica pubblicazione/ciclo di vita; l’endpoint dei metadati non è una soluzione alternativa per l’anteprima della bozza. |

### Ordinamento e inclusione della paginazione

- **Paginazione:** Nessuna; un record di metadati di anteprima.
- **Ordinamento:** Nessun parametro di ordinamento pubblicato. Non aggiungerne uno.
- **Includi:** non pubblicato. Utilizzare i dettagli LO per recuperare le relazioni supportate.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Punto finale 14

**GET/consigli**

**Scopo:** recuperare i suggerimenti degli allievi.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | `learner:read` | 25 rpm |
| Amministrazione | Operazione non supportata | Non applicabile |

**Corpo della richiesta:** Nessuno. L&#39;operazione non ha un corpo della richiesta JSON.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `include` | Richiesta | stringa | Facoltativo | Non pubblicato | Percorsi delle risorse correlate. Utilizzare i percorsi specifici del ruolo in questo endpoint e nella Sezione 5. |
| `page[cursor]` | Richiesta | stringa | Facoltativo | Non pubblicato | Continuazione restituita dalla richiesta precedente. Ometti nella prima richiesta; mantieni ruolo, filtri, ordinamento e include invariato. |
| `page[limit]` | Richiesta | numero intero | Facoltativo; predefinito `10` | Non pubblicato | Dimensioni pagina: valore predefinito 10; massimo 10 con inclusione non vuota e 100 senza inclusione. Usate 10 negli esempi. |
| `filter.recType` | Richiesta | stringa | Facoltativo; predefinito `"standard"`; consentito: `standard`, `announcement`, `skill_interest`, `peer_group`, `multi_skill_interest` | Non pubblicato | Filtro che consente diversi tipi di consigli |
| `filter.loTypes` | Richiesta | Stringhe separate da virgole | Facoltativo; predefinito `"course"`; consentito: `course`, `learningProgram`, `certification`, `jobAid` | Non pubblicato | Scegli il filtro in base al tipo di oggetto di apprendimento. |
| `strip` | Richiesta | numero intero | Facoltativo; predefinito `1` | Non pubblicato | Indica il valore della striscia compreso tra 1 e 5 per ottenere la raccomandazione della striscia corrispondente |

### Recuperare i consigli degli Allievi

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendations?filter.recType=standard&filter.loTypes=course&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "example-recommendation-id",
      "type": "recommendation",
      "attributes": {
        "reason": [
          "Recommended learning for you"
        ]
      },
      "relationships": {
        "learningObject": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        }
      }
    }
  ]
}
```

Leggi `data[].attributes.reason` per il testo del motivo fornito e `relationships.learningObject.data` per l&#39;ID LO consigliato. Un ID consiglio non è un ID LO o un’iscrizione. L’elenco restituito è il contesto dell’Allievo, non un inventario amministrativo.

### Modalità di consiglio

| filter.recType | Utilizzo |
| --- | --- |
| standard | Consigli standard; impostazione predefinita |
| annuncio | Raccomandazioni relative all’annuncio |
| skill_interest | Consigli basati su competenze e interessi |
| peer_group | Consigli basati su gruppi condivisi tra pari |
| multi_skill_interest | Consigli sugli interessi per striscia di abilità; scegli la striscia da 1 a 5 |

Il tipo di LO predefinito è `course`. Utilizzare i tipi consentiti nella tabella dei parametri. Il valore predefinito di `strip` è 1; non modificarlo per la continuazione all&#39;interno di una striscia. Gli interessi rilevanti, gli annunci, i dati dei consigli e la visibilità dell’Allievo determinano i risultati disponibili. Un elenco vuoto riuscito non è un’istruzione per esporre il contenuto di un altro Allievo.

### Espandere l’LO consigliato

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendations?filter.recType=standard&filter.loTypes=course&page[limit]=10&include=learningObject
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendations?filter.recType=standard&filter.loTypes=course&page[limit]=10&include=learningObject.instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Associa ogni collegamento LO di `(learningObject,id)` in incluso, quindi analizza le relative istanze. Il consiglio non stabilisce l&#39;iscrizione autonoma, una postazione disponibile, prerequisiti completati o accesso a pagamento.

### Errori e controlli

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| Tipo di suggerimento/LO sconosciuto o striscia non valida | 400; FIELD_TYPE_ERRCORRECT o BAD_REQUEST | &#x200B;1. Sviluppatore: utilizza solo la modalità pubblicata e i valori LO; per multi_skill_interest scegli la striscia da 1 a 5. 2. Sviluppatore: riavvia la richiesta quando cambi modalità o striscia invece di riutilizzare un cursore precedente. 3. Amministratore: analizza le impostazioni relative a consigli/interessi solo dopo che i valori della richiesta sono corretti. |
| Pagina troppo grande o espansione non valida | 400; PAGE_LIMIT_OVER_MAX o diagnostica del percorso modello | &#x200B;1. Sviluppatore: riduci le dimensioni della pagina a 10 quando utilizzi Includi. 2. Sviluppatore: inizia con learningObject, quindi learningObject.instance. 3. Autore/Amministratore: controlla il contenuto pubblicato configurato se non è disponibile un LO collegato valido. |
| Elenco consigli vuoto | 200; elenco dati vuoto | &#x200B;1. Sviluppatore: conferma l’Allievo che ha effettuato l’accesso, la modalità, i tipi di LO e la continuazione. 2. Amministratore: controlla l’annuncio/interesse/impostazione del consiglio pertinente. 3. Autore: conferma i contenuti pubblicati e i metadati applicabili; un elenco di consigli facoltativo vuoto non rappresenta un motivo per ignorare la visibilità. |

### Ordinamento e inclusione della paginazione

- **Paginazione:** Cursore. Ometti prima il cursore; mantieni inalterati recType, LO types, strip, include e page size. I cursori non sono checkpoint di sincronizzazione.
- **Ordinamento:** Nessun parametro di ordinamento pubblicato. Utilizzare l&#39;ordine consigliato.
- **Includi solo:** Allievo. Inizia con learningObject, quindi learningObject.instance; analizza gli ID radice dei suggerimenti separatamente dagli ID LO.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Punto finale 15

**POST /learningObjects/{id}/bookmark**

**Scopo:** aggiungere un segnalibro LO.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | `learner:read` | 15 rpm |
| Amministrazione | Operazione non supportata | Non applicabile |

**Corpo della richiesta:** Nessuno. L&#39;operazione non ha un corpo della richiesta JSON.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `id` | Tracciato | stringa | Necessario | Non pubblicato | Indica l’ID dell’oggetto di apprendimento per il quale vengono richiesti i dati, che è soggetto alle autorizzazioni necessarie |

### Aggiungi un segnalibro LO personale

**Autorizzazione:** `learner:read`, nonostante si tratti di un POST che modifica i dati. **Corpo:** nessuno. Ottieni l’ID LO dall’individuazione/dettaglio degli LO degli Allievi. Questo segnalibro è per l’LO, non per un segnalibro per argomento all’interno del lettore di contenuti.

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/bookmark
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 201 Created
```

### Conferma il segnalibro

1. Recupera lo stesso LO utilizzando lo stesso token Allievo e analizza `attributes.isBookmarked` quando viene restituito.
2. In alternativa, elenca i segnalibri del chiamante e trova l&#39;ID LO esatto:

   ```http
   GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.bookmarks=true&page[limit]=10
   Authorization: Bearer <learner-token>
   Accept: application/vnd.api+json;charset=UTF-8
   ```

3. Seguire la continuazione se necessario. Non combinare il filtro segnalibro con i filtri catalogo, stato dell’Allievo, abilità, tag, prezzo, lingua, ID o altri filtri di ricerca.
4. Se nella lettura viene omesso un attributo segnalibro, non interpretare l&#39;omissione come false; utilizzare l&#39;elenco dei segnalibri supportato.

### Errori e controlli

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| Identità errata o concessione mancante | 401 o diagnostica di autorizzazione | &#x200B;1. Sviluppatore: utilizza il token Allievo previsto, non un token di amministratore o un token utente condiviso. 2. Amministratore dell’integrazione: controlla la concessione di lettura dell’Allievo in Applicazioni e nell’area dell’account. 3. Amministratore/Autore: le impostazioni del catalogo o del corso non ripristinano un token non valido. |
| Identificatore LO non valido o inutilizzabile | 400; diagnostica di input/servizio | &#x200B;1. Sviluppatore: seleziona un LO ID pubblico restituito dall’individuazione dell’Allievo e conserva il prefisso. 2. Amministratore: controlla condivisione/pubblico se l’Allievo non riesce a individuare l’elemento. 3. Autore: controlla la pubblicazione/il ciclo di vita, se pertinente; non creare un ID. |

L&#39;elenco delle operazioni riuscite generate dal riferimento API mostra 200, ma questa operazione restituisce 201 senza corpo della risorsa. Non richiede JSON o un risultato di iscrizione. Dopo un timeout, leggere lo stato del segnalibro prima di decidere se ripetere l&#39;azione.

### Ordinamento e inclusione della paginazione

- **Paginazione:** nessuna nel POST; l&#39;elenco dei segnalibri separati utilizza la continuazione del cursore.
- **Ordinamento:** Nessun parametro di ordinamento pubblicato. Non aggiungerne uno.
- **Includi:** non pubblicato in scrittura. Successivamente, usa lo detail o l’elenco dei segnalibri supportati.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Punto finale 16

**DELETE /learningObjects/{id}/bookmark**

**Scopo:** rimuovere un segnalibro LO.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | `learner:read` | 15 rpm |
| Amministrazione | Operazione non supportata | Non applicabile |

**Corpo della richiesta:** Nessuno. L&#39;operazione non ha un corpo della richiesta JSON.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `id` | Tracciato | stringa | Necessario | Non pubblicato | Indica l’ID dell’oggetto di apprendimento per il quale vengono richiesti i dati, che è soggetto alle autorizzazioni necessarie |

### Rimuovere un segnalibro LO personale

**Autorizzazione:** `learner:read`. **Corpo:** nessuno. Utilizza un ID LO individuato per lo stesso Allievo, ad esempio dall’elenco dei segnalibri del chiamante.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/bookmark
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 201 Created
```

Lo stato di successo è 201 anche per la rimozione dei segnalibri; non significa che sia stato creato un LO. Nessun corpo della risorsa JSON richiesto. L&#39;elenco 200 generato dal riferimento API non descrive questa risposta 201 vuota.

### Conferma rimozione

1. Leggi l’LO nello stesso contesto dell’Allievo ed esamina `isBookmarked` se presente.
2. Leggi `GET /learningObjects?filter.bookmarks=true&page[limit]=10` e segui la continuazione per confermare che l&#39;ID previsto non è più elencato.
3. Non considerare una richiesta di elenco segnalibri non riuscita come un elenco vuoto che ha avuto esito positivo. Tieni l&#39;errore distinto.
4. La rimozione di un segnalibro non annulla l’iscrizione dell’Allievo, né elimina l’LO né ripristina l’avanzamento.

### Errori e controlli

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| Contesto errato o identificatore non valido | Autorizzazione o diagnostica di 400 input | &#x200B;1. Sviluppatore: conserva il contesto dell’Allievo e l’ID LO esatto, non un identificatore di iscrizione o argomento del giocatore. 2. Amministratore dell’integrazione: controlla l’autorizzazione di lettura dell’Allievo solo per un errore di autorizzazione. 3. Amministratore/Autore: controlla il pubblico/la pubblicazione se non è possibile individuare l’LO; nessuna modifica dell’interfaccia utente corregge l’input non valido. |
| Timeout o risultato di scrittura ambiguo | Nessuna risposta finale affidabile | &#x200B;1. Sviluppatore: leggi lo stato corrente del segnalibro prima di ripetere il DELETE. 2. Sviluppatore: verifica lo stesso Allievo e lo ID esatto nell’elenco dei segnalibri. 3. Amministratore: non annullare né eliminare il contenuto in sostituzione della rimozione dei segnalibri. |

### Ordinamento e inclusione della paginazione

- **Paginazione:** nessuna su DELETE.
- **Ordinamento:** Nessun parametro di ordinamento pubblicato. Non aggiungerne uno.
- **Includi:** non pubblicato. Utilizza le letture LO supportate per gli Allievi per confermare lo stato del segnalibro.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Punto finale 17

**PATCH /learningObjects/{id}/loResources/{loResourceId}**

**Scopo:** collegare un URL di invio attività.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | `learner:write` | 15 rpm |
| Amministrazione | Operazione non supportata | Non applicabile |

**Corpo della richiesta:** Oggetto modulo JSON:API-style obbligatorio con data.id corrispondente, type=learningObjectResource e attributes.submissionUrl.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `id` | Tracciato | stringa | Necessario | Non pubblicato | Indica l’ID learningObject per il quale è richiesto l’invio dei file |
| `loResourceId` | Tracciato | stringa | Necessario | Non pubblicato | ID modulo/LO-resource dal dettaglio LO con include=instance.loResources. Questo non è un ID di risorsa contenuto. |
| `body` | Corpo | Oggetto JSON | Necessario | Non pubblicato | Corpo JSON descritto separatamente di seguito. Un elenco di campi di risposta non è un elenco di autorizzazioni di scrittura. |

### Prepara l&#39;invio dell&#39;attività

**Autorizzazione:** `learner:write`. Questo PATCH collega un URL di invio a un modulo di attività del corso. Non carica byte e non approva l&#39;invio.

1. **Sviluppatore:** ottieni l’ID del corso dall’individuazione LO dell’Allievo e l’ID esatto del modulo dai dettagli LO con `include=instances.loResources`. Seleziona il modulo nell’istanza del corso a cui l’Allievo è iscritto.
2. **Autore:** confermare che il modulo attività/sessione consente l&#39;invio di file. La sessione deve essere iniziata quando è applicabile un&#39;ora di inizio.
3. **Sviluppatore:** completa il flusso di lavoro di caricamento dei file supportato e conserva l&#39;URL risultante. Gli endpoint di caricamento come `/uploadInfo` e `/uploadSignature` sono documentati separatamente nel [riferimento API regionale](#test-in-the-swagger-api-reference).
4. Sostituire `course:77341`, l&#39;ID della risorsa LO completo e l&#39;URL di esempio seguente. L&#39;host di esempio è un segnaposto, non una promessa che verrà accettato un URL esterno arbitrario.

### Richiesta

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/loResources/course:77341_88001_99001_0
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Corpo della richiesta di esempio (JSON)**

```json
{
  "data": {
    "id": "course:77341_88001_99001_0",
    "type": "learningObjectResource",
    "attributes": {
      "submissionUrl": "https://example.com/submissions/security-review.pdf"
    }
  }
}
```

`data.id` deve essere uguale al percorso `loResourceId`. Usa `type=learningObjectResource` e solo `attributes.submissionUrl` per questa azione. Non copiare i contrassegni, il completamento, l&#39;approvazione, le informazioni sui tentativi o l&#39;intera risposta del modulo nel corpo.

### Risposta e conferma

```http
HTTP/1.1 200 OK
```

Il corpo dell’operazione riuscita è vuoto, sebbene il riferimento elenchi un modello di risposta learning-object-resource.

1. Leggi nuovamente i dettagli dell’istanza LO dell’Allievo con l’espansione del modulo selezionata, ad esempio `include=instances.loResources`.
2. Risolvi lo stesso ID del modulo e controlla i campi URL di invio/stato/data restituiti, se presenti.
3. Non equiparare l’invio all’approvazione, allo stato di superamento o al completamento del corso. Verifica separatamente l’avanzamento del modulo/iscrizione dell’Allievo.
4. Dopo un timeout, controllare lo stato di invio prima di ripetere la scrittura.

### Errori e controlli

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| Identità percorso/corpo/modulo non corrispondente | 400; BAD_REQUEST; la mancata corrispondenza di loResourceIds o loResource non appartiene a lo | &#x200B;1. Sviluppatore: utilizza l’ID learningObjectResource dell’istanza selezionata e imposta data.id sul valore del percorso. 2. Sviluppatore: non sostituire una risorsa contenuto o un ID livello. 3. Autore/Amministratore: conferma che il modulo appartenga ancora al corso o all’istanza previsti se il contenuto è stato sostituito. |
| Non iscritto al corso/all’istanza | 400; BAD_REQUEST; Registrazione non trovata | &#x200B;1. Sviluppatore: recupera l’iscrizione corrente dell’Allievo e verifica l’istanza del modulo. 2. Amministratore: analizza i corsi > corso selezionato > Allievi e l’istanza selezionata. 3. Sviluppatore: utilizza il contesto del modulo iscritto; la sola visibilità non è l’iscrizione. |
| Invio non consentito o sessione non avviata | 400; BAD_REQUEST | &#x200B;1. Sviluppatore: analizza le impostazioni restituite per la sincronizzazione di moduli/sessioni e l’invio. 2. Autore: verifica il tipo di modulo di attività e la configurazione di invio. 3. Amministratore/Autore: conferma l’ora di inizio dell’istanza/sessione selezionata; non ignorare la regola di orario. |

### Ordinamento e inclusione della paginazione

- **Paginazione:** Nessuna.
- **Ordinamento:** Nessun parametro di ordinamento pubblicato. Non aggiungerne uno.
- **Includi:** non pubblicato su questo PATCH. Recupera lo stato del modulo tramite i dettagli LO/istanza supportati in seguito.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Punto finale 18

**GET/iscrizioni**

**Scopo:** elencare le iscrizioni degli allievi.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | `learner:read` | 38 rpm |
| Amministrazione | Operazione non supportata | Non applicabile |

**Corpo della richiesta:** Nessuno. L&#39;operazione non ha un corpo della richiesta JSON.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `include` | Richiesta | stringa | Facoltativo | Non pubblicato | Percorsi delle risorse correlate. Utilizzare i percorsi specifici del ruolo in questo endpoint e nella Sezione 5. |
| `page[cursor]` | Richiesta | stringa | Facoltativo | Non pubblicato | Continuazione restituita dalla richiesta precedente. Ometti nella prima richiesta; mantieni ruolo, filtri, ordinamento e include invariato. |
| `page[limit]` | Richiesta | numero intero | Facoltativo; predefinito `10` | Non pubblicato | Dimensioni pagina: valore predefinito 10; massimo 10 con inclusione non vuota e 100 senza inclusione. Usate 10 negli esempi. |
| `filter.loTypes` | Richiesta | Stringhe separate da virgole | Facoltativo; predefinito `"course"`; consentito: `course`, `learningProgram`, `jobAid`, `certification` | Non pubblicato | Scegli il filtro in base al tipo di oggetto di apprendimento. |
| `filter.states` | Richiesta | stringa | Facoltativo; consentito: `active` | Non pubblicato | Seleziona Attivo per ottenere solo le iscrizioni attive |
| `filter.hasDeadline` | Richiesta | booleano | Facoltativo | Non pubblicato | Selezionare solo le iscrizioni con scadenze. Non applicabile per risorse formative |
| `filter.completed` | Richiesta | booleano | Facoltativo | Non pubblicato | Filtra le iscrizioni in base allo stato di completamento. Non applicabile per risorse formative |
| `includeHierarchicalEnrollments` | Richiesta | booleano | Facoltativo; predefinito `false` | Non pubblicato | Include le iscrizioni ai subLO in risposta solo se i subLO vengono registrati per primi. |
| `includeMultiInstanceEnrollments` | Richiesta | booleano | Facoltativo; predefinito `false` | Non pubblicato | Quando `true`, l’elenco restituisce anche le iscrizioni aggiuntive dell’Allievo in altre istanze di un corso (iscrizione a più istanze). Si applica alle iscrizioni ai corsi, quindi `filter.loTypes` deve includere `course`. Non ha alcun effetto quando viene fornito `ids`. |
| `ids` | Richiesta | Stringhe separate da virgole | Facoltativo | Non pubblicato | Massimo 10 ID pubblici per questa risorsa. Ricerca diretta; non combinarla con un esempio di ricerca filtrata o dipende dal paging ordinario. |
| `sort` | Richiesta | stringa | Facoltativo; predefinito `"dateEnrolled"`; consentito: `dateEnrolled`, `-dateEnrolled`, `dueDate` | Non pubblicato | Scegliere il tipo di ordinamento da applicare ai risultati. L&#39;ordinamento in base al punteggio consigliato sarà applicabile solo agli oggetti di apprendimento abilitati per PRL |

### Elenca le iscrizioni dello studente che ha effettuato l’accesso

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "course:77341_88001_48213",
      "type": "learningObjectInstanceEnrollment",
      "attributes": {
        "state": "ENROLLED",
        "dateEnrolled": "2026-10-15T10:00:00.000Z",
        "progressPercent": 0
      },
      "relationships": {
        "learner": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "learningObject": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        },
        "loInstance": {
          "data": {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        }
      }
    }
  ]
}
```

L’endpoint risolve l’Allievo corrente; non accetta un utente di destinazione. Per impostazione predefinita, `filter.loTypes` è impostato su `course`, quindi imposta i tipi di LO desiderati anziché assumere una trascrizione di tipo incrociato completa.

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments?filter.loTypes=course,learningProgram,certification,jobAid&page[limit]=10&sort=-dateEnrolled
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Filtri e ID

- `filter.states=active` seleziona le iscrizioni attive ai corsi; non considerarle come un filtro generico per il nome di stato per ogni tipo di LO.
- `filter.hasDeadline` e `filter.completed` si applicano alle iscrizioni pertinenti, non alla cronologia delle risorse formative.
- Per impostazione predefinita, `includeHierarchicalEnrollments` è false. L’elenco predefinito omette i corsi collegati al programma di apprendimento o alle iscrizioni alla certificazione dell’Allievo. Impostandola su true vengono visualizzate solo le iscrizioni ai corsi esistenti per un altro motivo, ad esempio un&#39;iscrizione indipendente. Sono tuttavia escluse le iscrizioni create solo tramite il programma principale o la certificazione. Non crea iscrizioni o restituisce una sottostruttura LO completa.
- Per impostazione predefinita, `includeMultiInstanceEnrollments` è false. In caso contrario, l’elenco dei corsi restituisce solo l’iscrizione principale per ciascun corso. Invia `includeMultiInstanceEnrollments=true` con `filter.loTypes` che include `course` per ricevere anche le iscrizioni a istanze aggiuntive dell’Allievo. Questo parametro è disponibile solo nell’elenco degli Allievi.
- `ids` accetta un massimo di 10 ID di registrazione e utilizza la ricerca diretta. Utilizza gli ID effettivi restituiti per il chiamante; non autorizza i record di un altro Allievo.

### Aggiungi relazioni

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled&include=learningObject
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled&include=loInstance,loResourceGrades.loResource
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Leggi `data[].id` come ID di registrazione. Risolvi `learningObject` all’LO, `loInstance` all’istanza effettiva e `loResourceGrades` ai risultati dell’Allievo. L’elenco predefinito dei corsi restituisce solo le iscrizioni principali. Per includere le iscrizioni a istanze aggiuntive nell’elenco degli allievi, invia `includeMultiInstanceEnrollments=true` con `filter.loTypes` che include `course`. È inoltre possibile mantenere gli ID di iscrizione restituiti dalle singole azioni di iscrizione e recuperare tali record in base all’ID.

### Errori e controlli

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| Formato ID di registrazione non valido o ID eccessivi | 400; BAD_REQUEST | &#x200B;1. Sviluppatore: utilizza al massimo 10 ID di iscrizione esatti ottenuti da questo elenco di allievi. 2. Sviluppatore: non passare gli LO o gli ID delle istanze agli ID. 3. Amministratore: nessun gruppo di destinatari o modifica del corso corregge una forma di identificatore non valida. |
| Filtro, pagina o inclusione non validi | 400; FIELD_TYPE_ERRCORRECT, BAD_REQUEST, PAGE_LIMIT_OVER_MAX o diagnostica del percorso del modello | &#x200B;1. Sviluppatore: utilizza solo i valori del filtro pubblicati e le dimensioni di pagina 10 quando espandi le relazioni. 2. Sviluppatore: inizia senza includere, quindi aggiungi learningObject o loInstance. 3. Amministratore dell’integrazione: controlla le concessioni solo se la risposta indica separatamente l’errore di autorizzazione. |
| Iscrizione prevista mancante | 200; nessun record restituito corrispondente o un elenco vuoto | &#x200B;1. Sviluppatore: conferma il token dell’Allievo, i tipi di LO richiesti e la continuazione. 2. Amministratore: analizza l’Allievo in base al corso/programma/certificazione e all’istanza effettivi. 3. Autore/Amministratore: esamina il contesto di ritiro/ciclo di vita e di iscrizione gerarchica; non dedurre l’eliminazione globale o il completamento dall’omissione. |

### Ordinamento e inclusione della paginazione

- **Paginazione:** cursore, prima richiesta senza cursore; mantenere i tipi di LO, i filtri, l&#39;ordinamento e l&#39;inclusione. La ricerca dell&#39;ID non utilizza la paginazione normale.
- **Ordinamento:** dateEnrolled per impostazione predefinita; -dateEnrolled e dueDate sono le alternative pubblicate.
- **Includi solo:** Allievo. Inizia con learningObject o loInstance; utilizza loResourceGrades.loResource per i risultati del modulo e learnerBadge.model per un distintivo acquisito applicabile.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Punto finale 19

**POST /enrollments**

**Scopo:** iscrivere l’Allievo corrente.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | `learner:write` | 15 rpm |
| Amministrazione | Operazione non supportata | Non applicabile |

**Corpo della richiesta:** Nessun corpo per il corso/certificazione/jobAid o per l&#39;iscrizione al programma ordinario non flessibile. È supportata una mappa di iscrizione fissa opzionale per un programma di apprendimento flessibile.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `loId` | Richiesta | stringa | Necessario | Non pubblicato | ID LO pubblico da GET /learningObjects. Consulta i tipi di LO supportati e i prerequisiti di seguito. |
| `loInstanceId` | Richiesta | stringa | Necessario | Non pubblicato | ID istanza da dettaglio LO con include=instance. Selezionare un&#39;istanza dello stesso LO. |
| `allowMultiEnrollment` | Richiesta | booleano | Facoltativo; predefinito `true` | Non pubblicato | Solo corsi. Controlla se la richiesta può creare un’iscrizione aggiuntiva quando l’Allievo ha già un’iscrizione primaria in un’altra istanza del corso. L&#39;impostazione predefinita `true` lo consente quando il corso consente l&#39;iscrizione multipla; inviare `false` per rifiutare tale richiesta. Ignorato per programmi di apprendimento, certificazioni e risorse formative. Questo parametro non è elencato nel riferimento API Swagger per il ruolo di Allievo. Vedere [Iscrizione multipla](#multi-enrollment). |
| `body` | Corpo | Oggetto JSON | Facoltativo | Non pubblicato | Corpo JSON descritto separatamente di seguito. Un elenco di campi di risposta non è un elenco di autorizzazioni di scrittura. |

### Certificazione del corso o iscrizione come risorsa formativa: nessun corpo

**Autorizzazione:** `learner:write`. **Destinazione:** Allievo connesso. Prima di effettuare la richiesta, ottieni `loId` e `loInstanceId` dai dettagli LO dell’Allievo e dalle relative istanze.

1. **Autore/Amministratore:** confermare la pubblicazione del contenuto, lo stato dell&#39;istanza, il tipo di iscrizione, le scadenze, la capacità e i prerequisiti applicabili.
2. **Sviluppatore:** confermare l’Allievo previsto e l’iscrizione esistente per evitare di assegnare l’istanza errata o di ripetere un’azione completata.
3. Per l’apprendimento a pagamento, utilizza il flusso di acquisto/iscrizione supportato; la visibilità non è un’autorizzazione di pagamento. Per i contenuti adattivi, è importante anche l’accesso del pubblico in formazione.
4. Sostituisci entrambi gli ID di esempio e lascia il corpo vuoto per un corso, una certificazione o una risorsa formativa.

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments?loId=course:77341&loInstanceId=course:77341_88001
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Risposta illustrativa**

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:00:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

Questo esempio è un risultato registrato. L&#39;approvazione, l&#39;attesa e altri stati idonei devono essere letti dalla risposta effettiva; un esito positivo non significa sempre iscriversi immediatamente o essere stati assegnati di recente. È possibile restituire un’iscrizione a un corso esistente valida. Mantieni l’ID di iscrizione restituito per le operazioni di lettura/completamento.

### Iscriversi a un’altra istanza di un corso

Utilizza la stessa richiesta con un `loInstanceId` diverso quando l’Allievo ha già un’iscrizione primaria in un’altra istanza del corso e il corso consente l’iscrizione multipla. La richiesta crea un&#39;iscrizione aggiuntiva. Non cambia l’istanza dell’Allievo.

**Prerequisiti:** l’Allievo dispone di un’iscrizione primaria attiva in un’altra istanza, il valore `multienrollmentEnabled` del corso è `true` e l’Allievo non ha ancora un’iscrizione nell’istanza richiesta. `allowMultiEnrollment=true` è l’impostazione predefinita per questa operazione dell’Allievo, pertanto il parametro è facoltativo. Invia `allowMultiEnrollment=false` quando l&#39;applicazione non deve mai creare un&#39;iscrizione aggiuntiva.

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments?loId=course:77341&loInstanceId=course:77341_88002&allowMultiEnrollment=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

La risposta è una risorsa di registrazione per l&#39;istanza richiesta, ad esempio `course:77341_88002_48213`. Una richiesta per un’istanza in cui l’Allievo ha già un’iscrizione restituisce tale iscrizione esistente invece di un errore. Per le regole complete, il risultato per ogni situazione e la tabella degli errori, vedere [Iscrizione multipla](#multi-enrollment).

### Programma di apprendimento flessibile: corpo di selezione opzionale

Utilizza questo corpo solo per un programma di apprendimento flessibile. **Amministratore/Autore** conferma che l’istanza del programma è flessibile e che le istanze del corso selezionate appartengono al relativo curriculum. Ottieni gli ID di programma/istanza e gli ID/istanze del corso tramite LO/instance detail, inclusi `subLOs` e i mapping di istanza applicabili.

Sostituisci `learningProgram:9102` e la relativa istanza, più ogni coppia corso/istanza nella mappa.

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments?loId=learningProgram:9102&loInstanceId=learningProgram:9102_91021
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Corpo della richiesta di esempio (JSON)**

```json
{
  "enroll": {
    "course:77341": "course:77341_88001"
  }
}
```

`enroll` è una mappa piatta degli ID corso pubblici con gli ID istanza corso pubblici selezionati. Non eseguire il wrapping in `data` o inviarlo a un corso, una certificazione o un&#39;iscrizione come risorsa formativa ordinaria. I programmi non flessibili non accettano questo corpo di selezione.

### Conferma il risultato

1. Recupera l&#39;iscrizione restituita utilizzando `GET /enrollments/{id}` e analizza il collegamento `state`, `learningObject` e `loInstance`.
2. Per un programma flessibile, leggi il programma selezionato e le iscrizioni ai corsi; analizza le informazioni sui risultati/errori per corso prima di riprovare.
3. **Amministratore:** confermare l’Allievo e l’istanza selezionata nella pagina Allievi del corso di formazione quando è necessario esaminare un’approvazione o una decisione sulla capacità.
4. Per un corso, `allowMultiEnrollment` utilizza per impostazione predefinita `true` in questa operazione dell’Allievo. L&#39;operazione di amministrazione predefinita è `false`. Le impostazioni di iscrizione multipla per corso e account decidono comunque se è possibile creare un’iscrizione aggiuntiva.
5. **Più istanze di un corso.** Quando l’Allievo ha già un’iscrizione primaria in un’istanza di un corso e il corso consente l’iscrizione multipla, un `POST` per un’istanza diversa crea un’iscrizione aggiuntiva in tale istanza. Non cambia l’istanza dell’Allievo; utilizza `PATCH /enrollments` per cambiare istanza (vedi [Endpoint 20](#endpoint-20)). L’iscrizione aggiuntiva non viene visualizzata nell’elenco di iscrizione predefinito. Recuperalo in base al suo ID di iscrizione o invia `includeMultiInstanceEnrollments=true` all’elenco di iscrizione degli Allievi. Se il corso non consente l&#39;iscrizione multipla o invii `allowMultiEnrollment=false`, la richiesta viene rifiutata con un errore di iscrizione. Controlla lo stato della risposta `title`, `errorId` e `source.info`. Una richiesta per un’istanza in cui l’Allievo ha già un’iscrizione restituisce tale iscrizione esistente invece di crearne un’altra. Per le regole complete e la tabella degli errori, vedere [Iscrizione multipla](#multi-enrollment).

### Errori e controlli

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| JSON fornito quando non applicabile | 400; PAYLOAD_NOT_APPLIED | &#x200B;1. Sviluppatore: rimuovi l&#39;organismo per il corso, la certificazione, la risorsa formativa o un programma non flessibile. 2. Sviluppatore: mantieni loId e loInstanceId nella query URL. 3. Amministratore/Autore: confermate la flessibilità solo quando è effettivamente prevista una selezione flessibile del programma. |
| Selezione flessibile non valida | 400; INVALID_PAYLOAD o diagnostica di input | &#x200B;1. Sviluppatore: fornisce coppie corso-istanza non vuote utilizzando gli ID individuati. 2. Amministratore/Autore: conferma che ogni istanza selezionata è associata al corso nel programma flessibile e non viene ritirata. 3. Sviluppatore: correggi le coppie, quindi leggi lo stato di iscrizione esistente prima di un altro POST. |
| Errore di iscrizione dipendente dal programma flessibile | 424; CREATION_FAILED con informazioni di errore per corso | &#x200B;1. Sviluppatore: analizza ogni risultato del corso restituito e leggi il programma o le iscrizioni al corso. 2. Amministratore: esamina l’istanza, l’Allievo, le scadenze o la capacità interessati; l’Autore controlla la mappatura del curriculum/istanza. 3. Sviluppatore: riconciliare i risultati prima di riprovare; non presumere una transazione &quot;tutto o niente&quot;. |
| I criteri o i contenuti di registrazione impediscono l&#39;iscrizione | 400; diagnostica di iscrizione/input | &#x200B;1. Sviluppatore: verifica l’esatto Allievo, LO e istanza e conserva la risposta specifica. 2. Amministratore: controlla il tipo di iscrizione, l’approvazione, i posti, le scadenze e il pubblico. 3. Autore: controlla la pubblicazione, i prerequisiti e la configurazione del modulo adattivo, a seconda dei casi. |
| Non viene creata un’iscrizione aggiuntiva | 400; CREATION_FAILED con `errorId` ERROR_CRS_DOESNT_SUPPORT_ME, ERROR_LEARNER_GIA_ENROLLED o ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE | &#x200B;1. Sviluppatore: leggi `errorId` e `source.info`, quindi elenca le iscrizioni dell’Allievo con `includeMultiInstanceEnrollments=true`. 2. Sviluppatore: invia `allowMultiEnrollment=false` solo quando è necessario rifiutare un&#39;iscrizione aggiuntiva. 3. Amministratore/Autore: controlla le impostazioni di iscrizione multipla per il corso e l’account e lo stato dell’iscrizione primaria. Consulta [Errori di iscrizione multipla](#multi-enrollment-errors). |

### Ordinamento e inclusione della paginazione

- **Paginazione:** nessuna su POST. Conferma un&#39;assegnazione aggiuntiva utilizzando il relativo ID di iscrizione restituito o leggi l&#39;elenco di iscrizione degli Allievi con `includeMultiInstanceEnrollments=true`.
- **Ordinamento:** Nessun parametro di ordinamento pubblicato. Non aggiungerne uno.
- **Includi:** non pubblicato in questa scrittura. Recupera l’iscrizione restituita con le opzioni di inclusione supportate in seguito.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Endpoint 20

**PATCH /enrollments**

**Scopo:** cambiare istanza del corso o aggiornare un programma di apprendimento flessibile.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | `learner:write` | 15 rpm |
| Amministrazione | Operazione non supportata | Non applicabile |

**Corpo della richiesta:** mappa di registrazione flat obbligatoria. La query enrollmentId identifica la registrazione di origine; non è un PATCH di registrazione JSON:API.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `enrollmentId` | Richiesta | stringa | Necessario | Non pubblicato | ID di iscrizione restituito. Per i percorsi di amministratore, deve identificare l’Allievo di destinazione nell’URL. |
| `body` | Corpo | Oggetto JSON | Necessario | Non pubblicato | Corpo JSON descritto separatamente di seguito. Un elenco di campi di risposta non è un elenco di autorizzazioni di scrittura. |

### Passaggio all’istanza del corso

**Autorizzazione:** `learner:write`. Questa operazione utilizza l&#39;ID di registrazione in un **parametro query**, non `/enrollments/{id}`. Quest&#39;ultimo PATCH è la presentazione della prova di certificazione esterna.

1. Ottieni l&#39;ID di iscrizione al corso corrente da `GET /enrollments` o dai relativi dettagli.
2. Ottieni le istanze candidate da `GET /learningObjects/{id}?include=instances` e seleziona un&#39;altra istanza non ritirata dello stesso corso.
3. **Autore/Amministratore:** confermare che la configurazione di cambio di istanza del corso consente il flusso di lavoro dell’Allievo previsto. Il passaggio non consente di ignorare i criteri di iscrizione.
4. Sostituisci l’ID di iscrizione di origine e l’ID istanza del corso di destinazione. La mappa del corso deve contenere esattamente una voce per un cambio di corso.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/enrollments?enrollmentId=course:77341_88001_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Corpo della richiesta di esempio (JSON)**

```json
{
  "enroll": {
    "course:77341": "course:77341_88002"
  }
}
```

**Risposta illustrativa**

```json
{
  "data": {
    "id": "course:77341_88002_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "STARTED",
      "progressPercent": 40
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88002",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

L’ID di iscrizione di destinazione può essere diverso dall’origine. Conserva l’ID restituito. Il passaggio all’istanza del corso mantiene il progresso attraverso il flusso di lavoro supportato; non implementarlo come eliminazione seguita da una nuova iscrizione.

**Allievi con iscrizioni aggiuntive.** Il parametro sposta l’iscrizione **primaria** dell’Allievo nel corso. L&#39;istanza in `enrollmentId` viene utilizzata per rifiutare una destinazione che è la stessa istanza, ma non sceglie quale iscrizione spostare: l&#39;invio dell&#39;ID di un&#39;iscrizione aggiuntiva comporta invece il cambio dell&#39;iscrizione primaria. Utilizzare l&#39;ID della registrazione primaria come origine e mantenere aggiornati tutti gli ID archiviati dall&#39;ID di destinazione restituito. Vedere [Iscrizione multipla](#multi-enrollment).

### Aggiornamento flessibile del programma di apprendimento

La descrizione di riferimento API mette in risalto i programmi flessibili; questa operazione supporta anche il passaggio al corso sopra riportato. Per aggiornare un programma flessibile, utilizzare l&#39;ID di iscrizione del programma e una mappa piatta delle selezioni del corso.

**Prerequisiti:** **Amministratore/Autore** conferma un&#39;istanza flessibile e mapping validi tra istanze del corso. **Lo sviluppatore** ottiene l&#39;iscrizione al programma da `GET /enrollments?filter.loTypes=learningProgram` e ogni corso/istanza dal dettaglio del programma/LO. Prima di modificare le selezioni, esamina gli effetti sul relativo apprendimento.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/enrollments?enrollmentId=learningProgram:9102_91021_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Corpo della richiesta di esempio (JSON)**

```json
{
  "enroll": {
    "course:77341": "course:77341_88001"
  }
}
```

### Conferma il risultato

1. Per un cambio di corso, **l’ID di iscrizione di destinazione** è stato restituito dal GET e ne è stato confermato il collegamento LO/istanza e l’avanzamento.
2. Per un aggiornamento flessibile del programma, leggi il programma e le iscrizioni al corso interessate e analizza qualsiasi risultato di errore per corso.
3. **Amministratore:** ispeziona l’Allievo nell’istanza e nel corso del corso di formazione previsti quando è necessario il supporto. **L&#39;autore** controlla le mappature flessibili del curriculum e delle istanze.
4. Dopo un timeout o un errore parziale, eseguire la quadratura dell&#39;iscrizione corrente prima di ripetere il PATCH.

### Errori e controlli

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| L’iscrizione appartiene a un altro Allievo | 401; UNAUTHORIZED_ACCESS | &#x200B;1. Sviluppatore: ottieni l’iscrizione tramite il token Allievo corrente e confronta l’identità prevista. 2. Amministratore dell’integrazione: conferma il contesto di Allievo autorizzato se è stato emesso un token per un utente diverso. 3. Amministratore/Autore: non modificare la condivisione per ignorare la proprietà dell’iscrizione. |
| Corpo del cambio di corso vuoto, a più voci o non corrispondente | 400; INVALID_PAYLOAD o UNEXPECTED_PARAM | &#x200B;1. Sviluppatore: utilizza un’iscrizione di origine valida ed esattamente una voce per tale corso. 2. Sviluppatore: seleziona un’istanza di destinazione diversa; mantieni l’ID del corso e l’istanza di destinazione mappati correttamente. 3. Amministratore/Autore: conferma che l’istanza di destinazione è attiva/non ritirata e appartiene al corso. |
| Certificazione non supportata/aggiornamento risorsa formativa | 400; UNSUPPORTED_PUT_CERTIFICATE o UNSUPPORTED_PUT_JOBAID | &#x200B;1. Sviluppatore: utilizza questa azione solo per il cambio di corso supportato o per un aggiornamento flessibile del programma. 2. Sviluppatore: utilizza PATCH /enrollments/{id} solo per la prova di certificazione esterna, non per il passaggio. 3. Amministratore: seleziona invece il flusso di lavoro supportato appropriato per la gestione delle iscrizioni. |
| Errore dipendente dal programma flessibile | 424; CREATION_FAILED con risultati del corso | &#x200B;1. Sviluppatore: leggi gli esiti riportati e le iscrizioni al programma/corso interessate. 2. Amministratore/Autore: analizza i prerequisiti di mappatura e iscrizione delle istanze interessate. 3. Sviluppatore: quadra prima di riprovare invece di ripetere l&#39;intera selezione alla cieca. |

### Ordinamento e inclusione della paginazione

- **Paginazione:** Nessuna.
- **Ordinamento:** Nessun parametro di ordinamento pubblicato. Non aggiungerne uno.
- **Includi:** non pubblicato su PATCH. Dopo l’aggiornamento, utilizza i dettagli/l’elenco delle iscrizioni degli Allievi supportati.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Endpoint 21

**GET /enrollments/{id}**

**Scopo:** recuperare un&#39;iscrizione Allievo.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | `learner:read` | 10 rpm |
| Amministrazione | Operazione non supportata | Non applicabile |

**Corpo della richiesta:** Nessuno. L&#39;operazione non ha un corpo della richiesta JSON.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `include` | Richiesta | stringa | Facoltativo | Non pubblicato | Percorsi delle risorse correlate. Utilizzare i percorsi specifici del ruolo in questo endpoint e nella Sezione 5. |
| `id` | Tracciato | stringa | Necessario | Non pubblicato | ID di iscrizione restituito da GET /enrollments per l’Allievo corrente. |

### Recupera un&#39;iscrizione specifica

Utilizza un ID di iscrizione restituito per l’Allievo che ha effettuato l’accesso entro `GET /enrollments`. Un ID corso o un ID istanza non è un ID iscrizione.

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:00:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

L’Allievo deve corrispondere al proprietario dell’iscrizione e la visibilità LO dell’Allievo è ancora valida. Leggi `state`, le date e i campi relativi allo stato di avanzamento/punteggio applicabili dalla risposta effettiva. Non considerare al 100% un LO configurato, un segnalibro o un badge di istanza come completamento di questa iscrizione.

Per leggere un’iscrizione aggiuntiva, invia il proprio ID di iscrizione. L&#39;elenco di registrazione predefinito omette le iscrizioni aggiuntive. Recuperarle con `includeMultiInstanceEnrollments=true` in data `GET /enrollments` oppure mantenere l&#39;ID restituito al momento della creazione dell&#39;iscrizione. Vedere [Iscrizione multipla](#multi-enrollment).

### Espandere i risultati dell&#39;istanza e del modulo

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213?include=loInstance
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213?include=loInstance.badge,loResourceGrades.loResource.resources
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Utilizzare `loInstance` per l&#39;istanza assegnata, non l&#39;istanza predefinita dell&#39;LO. `loResourceGrades` si applica ai risultati del corso; ogni livello collega `loResource` al relativo modulo. Interpreta `completed`, `hasPassed` e assegna un punteggio separatamente e mantieni il contesto modulo/versione restituito dal servizio.

Per un badge guadagnato, inizia con `learnerBadge`, quindi `learnerBadge.model`. Il modello di reddito può essere `learningObject` o `skillLevel`; scegliere percorsi più profondi in base al tipo restituito, come descritto nella sezione 5.

### Errori e controlli

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| L’iscrizione è destinata a un altro Allievo | 400; USER_MISMATCH | &#x200B;1. Sviluppatore: ottieni l’ID utilizzando il token dell’Allievo corrente, non un altro account Allievo o una risposta dell’Amministratore copiata in una chiamata autonoma. 2. Amministratore dell’integrazione: verifica il contesto dell’utente autorizzato se è stato rilasciato un token Allievo errato. 3. Amministratore/Autore: non modificare la condivisione per ignorare la proprietà. |
| LO sconosciuto o invisibile | 400; OBJECT_DOESNT_EXIST | &#x200B;1. Sviluppatore: verifica che l’LO/iscrizione sia stato individuato nella stessa area geografica/account/contesto Allievo. 2. Amministratore: analizza l’assegnazione Allievo e il pubblico del catalogo. 3. Autore: controlla la pubblicazione/il ciclo di vita e il contenuto previsto. |
| ID non valido, inclusione non valida o nessuna iscrizione utilizzabile | 400 dati di diagnostica di input/percorso modello o dati di risorsa vuoti/parziali | &#x200B;1. Sviluppatore: utilizza un ID di iscrizione restituito esatto e inizia senza includere. 2. Sviluppatore: ispezionare i dati di risposta e la diagnostica; non richiedono un universale 404 o sostituire un grado vuoto. 3. Amministratore: conferma l’assegnazione dell’Allievo/istanza selezionata se il record non è più disponibile. |

### Ordinamento e inclusione della paginazione

- **Paginazione:** Nessuna; iscrizione singola.
- **Ordinamento:** Nessun parametro di ordinamento pubblicato. Non aggiungerne uno.
- **Includi solo:** Allievo. Inizia con loInstance o learningObject; quindi loResourceGrades.loResource.resources per i risultati del modulo del corso o la sezione learnerBadge.model applicabile.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Endpoint 22

**PATCH /enrollments/{id}**

**Scopo:** inviare una prova di certificazione esterna.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | `learner:write` | 15 rpm |
| Amministrazione | Operazione non supportata | Non applicabile |

**Corpo della richiesta:** Corpo dell&#39;iscrizione JSON:API-style obbligatorio con data.id corrispondente, type=learningObjectInstanceEnrollment e gli attributi desiderati.url.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `id` | Tracciato | stringa | Necessario | Non pubblicato | ID di iscrizione restituito da GET /enrollments per l’Allievo corrente. |
| `body` | Corpo | Oggetto JSON | Necessario | Non pubblicato | Corpo JSON descritto separatamente di seguito. Un elenco di campi di risposta non è un elenco di autorizzazioni di scrittura. |

### Prepara prova di certificazione esterna

**Autorizzazione:** `learner:write`. Questo PATCH collega la prova all’iscrizione **alla certificazione esterna** dell’Allievo. Non può modificare l’avanzamento di un corso, il punteggio o l’istanza di iscrizione.

1. Ottieni l’ID LO della certificazione esterna dall’individuazione/dettaglio degli LO degli Allievi. Per una catena di certificazione, risolvere prima la versione applicabile quando necessario.
2. Ottieni l&#39;ID di iscrizione effettivo da `GET /enrollments?filter.loTypes=certification`. Utilizzare l&#39;ID restituito, non solo l&#39;ID di certificazione.
3. **Amministratore:** verificare che l&#39;emittente della certificazione sia esterno e controllare lo stato di invio/approvazione dell&#39;Allievo. Una prova inviata in precedenza può essere sostituita tramite questo flusso di lavoro quando viene rifiutata, non solo perché l’Allievo fornisce un altro URL.
4. **Sviluppatore:** completa il flusso di lavoro di caricamento supportato e conserva il relativo URL di riferimento al file. Sostituisci di seguito l’ID e l’URL di registrazione di esempio. L&#39;URL di esempio è un segnaposto, non una promessa che verrà accettato un host esterno arbitrario.

### Richiesta

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/enrollments/certification:2202_33002_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Corpo della richiesta di esempio (JSON)**

```json
{
  "data": {
    "id": "certification:2202_33002_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "url": "https://example.com/certificates/cloud-security-proof.pdf"
    }
  }
}
```

Utilizzare `attributes.url` per la prova di certificazione; `submissionUrl` appartiene all&#39;endpoint attività. `data.id` deve essere uguale all&#39;ID di registrazione del percorso e `type` è `learningObjectInstanceEnrollment`.

### Campi di prova accettati

| Campo | Tipo JSON | Utilizzo |
| --- | --- | --- |
| data.id | Stringa | Lo stesso ID di registrazione della certificazione esterna restituito dal percorso |
| data.type | Stringa | learningObjectInstanceEnrollment |
| data.attributes.url | Stringa | URL di riferimento al file dal flusso di lavoro di caricamento supportato |
| data.attributes.dateCompleted | Stringa timestamp, facoltativa | Segui la politica relativa alla data di completamento consentita della certificazione; utilizza ISO-8601 se viene fornita una data di completamento dell’Allievo |

Le estensioni di file supportate per questo flusso di lavoro di prova sono `pdf`, `doc`, `docx`, `png`, `jpeg`, `jpg`, `gif`, `mp4` e `mov`. Mantieni l’estensione minuscola supportata e il riferimento previsto per il flusso di lavoro di caricamento. Non aggiungere testo di tracciamento né modificare le informazioni di firma. L&#39;URL non corrisponde ai byte del file.

### Risposta e conferma

```json
{
  "data": {
    "id": "certification:2202_33002_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "url": "https://example.com/certificates/cloud-security-proof.pdf"
    }
  }
}
```

La risposta abbreviata mostra il campo dell’URL di prova, non l’approvazione di prova. Un URL restituito può essere protetto o differire nella presentazione dal riferimento inviato.

1. GET di nuovo la stessa iscrizione e analizza l’URL di prova e lo stato restituito.
2. **Amministratore:** esamina il record Allievo/invio della certificazione e il flusso di lavoro di approvazione applicabile.
3. Non segnalare la certificazione come approvata o completata solo perché PATCH ha restituito 200 o ha fatto eco a un URL.
4. Se si omette o si lascia `url` vuoto, la prova non verrà modificata. Invia sempre il riferimento non vuoto desiderato e verificalo attraverso una nuova lettura.

### Errori e controlli

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| Mancata corrispondenza percorso/corpo o Allievo | 400; BAD_REQUEST O USER_MISMATCH | &#x200B;1. Sviluppatore: utilizza l’iscrizione corrente dell’Allievo e rendi data.id uguale all’ID percorso. 2. Sviluppatore: non utilizzare una certificazione radice, LO o ID istanza come iscrizione. 3. Amministratore dell’integrazione: controlla il contesto dell’utente del token se l’Allievo previsto è diverso. |
| Certificazione non esterna o iscrizione assente | 400; BAD_REQUEST | &#x200B;1. Sviluppatore: utilizza un’iscrizione a una certificazione esistente dall’elenco degli allievi. 2. Amministratore: conferma l’emittente esterno e l’assegnazione dello studente nelle certificazioni. 3. Sviluppatore: non inviare un corso, un programma o un obiettivo di risorsa formativa a questo endpoint di prova. |
| Prova già inviata | 400; BAD_REQUEST; Prova di certificazione già inviata | &#x200B;1. Sviluppatore: GET l&#39;iscrizione e analizza la prova/stato esistente prima di ripetere la scrittura. 2. Amministratore: analizza il risultato effettivo della revisione; utilizza il flusso di lavoro consentito per la presentazione rifiutata, se applicabile. 3. Sviluppatore: non sovrascrivere o duplicare una prova in sospeso/approvata con tentativi alla cieca. |
| Riferimento a file non supportato o data di completamento non valida | 400; BAD_REQUEST o ERRATE_FIELD_VALUE | &#x200B;1. Sviluppatore: utilizza un riferimento al file caricato supportato e una data ISO-8601 valida quando fornita. 2. Amministratore: conferma la policy relativa alla data di completamento della certificazione se è prevista una data fornita dall’Allievo. 3. Sviluppatore: nessuna modifica Autore/interfaccia utente corregge l’input URL/data non valido; correggilo prima di riprovare. |

### Ordinamento e inclusione della paginazione

- **Paginazione:** Nessuna.
- **Ordinamento:** Nessun parametro di ordinamento pubblicato. Non aggiungerne uno.
- **Includi:** non pubblicato su PATCH. Usa i dettagli dell’iscrizione degli Allievi e le relazioni supportate dopo la modifica.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Endpoint 23

**DELETE /enrollments/{id}**

**Scopo:** annullare l’iscrizione dell’Allievo corrente.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | `learner:write` | 10 rpm |
| Amministrazione | Operazione non supportata | Non applicabile |

**Corpo della richiesta:** Nessuno. L&#39;operazione non ha un corpo della richiesta JSON.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `id` | Tracciato | stringa | Necessario | Non pubblicato | ID di iscrizione restituito da GET /enrollments per l’Allievo corrente. |

### Annulla l’iscrizione dell’Allievo che ha effettuato l’accesso

**Autorizzazione:** `learner:write`. **Corpo:** nessuno. Ottenere l’ID di iscrizione esatto dall’elenco/dettaglio di iscrizione dell’Allievo corrente e confermare l’istanza desiderata prima della rimozione.

1. **Sviluppatore:** ha letto l&#39;iscrizione corrente e il relativo collegamento LO/istanza.
2. **Amministratore/Autore:** controlla le impostazioni di annullamento dell’iscrizione degli allievi del corso di formazione e le eventuali scadenze di annullamento dell’iscrizione delle istanze. Un corso visibile non è automaticamente rimovibile.
3. Esamina lo stato corrente. Le iscrizioni completate, scadute, rifiutate e in scadenza ai corsi di formazione non sono candidati ordinari per l’annullamento dell’iscrizione degli Allievi in questo flusso di lavoro.
4. Chiedi all’Allievo di confermare la rimozione prevista, quindi invia il DELETE una volta.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 200 OK
```

Un corpo vuoto di successo è normale. Non richiedere 204 o tentare di analizzare JSON quando il corpo è vuoto. Questa azione non elimina l’oggetto di apprendimento o l’account dell’utente.

**Più di un&#39;iscrizione al corso.** L’istanza nell’ID di iscrizione seleziona gli elementi rimossi. La rimozione di un&#39;iscrizione aggiuntiva lascia in sede l&#39;iscrizione principale e le altre iscrizioni aggiuntive. La rimozione dell’iscrizione primaria mentre sono presenti iscrizioni aggiuntive ne promuove una al livello principale. Elenca nuovamente le iscrizioni dell’Allievo con `includeMultiInstanceEnrollments=true` e sostituisci gli ID archiviati. Vedere [Iscrizione multipla](#multi-enrollment).

### Conferma il risultato

1. Leggi l’elenco di iscrizione degli Allievi per il tipo di LO pertinente e analizza il record/stato di destinazione e la diagnostica.
2. Se la lettura del dettaglio non restituisce più un record utilizzabile, non è necessario uno stato di record mancante universale; se necessario, utilizza l’elenco e la visualizzazione Allievo a istanza selezionata dell’Amministratore.
3. Non presumere che il corso, il programma, la certificazione e la cronologia risorse formative abbiano la stessa semantica di rimozione. In particolare, la rimozione della risorsa formativa dell’Allievo non è il flusso di lavoro di eliminazione della risorsa formativa dell’Amministratore.
4. Dopo un timeout, confermare lo stato corrente prima di ripetere DELETE.

### Errori e controlli

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| Proprietario errato o ID di registrazione non valido | 400; USER_MISMATCH o diagnostica di input | &#x200B;1. Sviluppatore: utilizza un ID di iscrizione completo restituito per l’Allievo che ha effettuato l’accesso. 2. Amministratore dell’integrazione: verifica il contesto del token se è stato autorizzato l’Allievo errato. 3. Amministratore/Autore: non modificare la condivisione del pubblico per ignorarne la proprietà. |
| Annullamento dell’iscrizione degli Allievi non consentito o impedito dallo stato | 400; BAD_REQUEST; L&#39;annullamento dell&#39;iscrizione all&#39;LO specificato non è consentito | &#x200B;1. Sviluppatore: leggi lo stato di iscrizione effettivo prima di tentare la rimozione. 2. Amministratore/Autore: analizza le impostazioni di annullamento dell’iscrizione al corso di formazione e i criteri pertinenti. 3. Amministratore: utilizza un flusso di lavoro amministrativo autorizzato appropriato quando la rimozione degli allievi non è consentita; non ignorare la regola API degli allievi. |
| Scadenza per l’annullamento dell’iscrizione superata | 400; BAD_REQUEST; Scadenza superata per l’annullamento dell’iscrizione | &#x200B;1. Sviluppatore: conferma l&#39;istanza selezionata e il contesto di iscrizione corrente. 2. Amministratore/Autore: analizza la scadenza di annullamento dell’iscrizione all’istanza e i criteri di formazione approvati. 3. Sviluppatore: non modificare le date e non ritentare automaticamente la stessa richiesta negata. |
| LO, istanza o iscrizione non disponibile | 400; OBJECT_DOCUMENT_EXIST, BAD_REQUEST O DELETION_FAILED | &#x200B;1. Sviluppatore: riscopri il record dell’Allievo corrente e analizza la risposta specifica. 2. Amministratore: conferma l’assegnazione dell’Allievo e l’istanza selezionata. 3. Autore/Amministratore: verifica il ciclo di vita o la sostituzione del corso di formazione/istanza. |

### Ordinamento e inclusione della paginazione

- **Paginazione:** nessuna su DELETE.
- **Ordinamento:** Nessun parametro di ordinamento pubblicato. Non aggiungerne uno.
- **Includi:** non pubblicato. Utilizza le letture LO/iscrizione Allievi supportate per la conferma; non è richiesto un grafico incluso se l’operazione riesce.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Endpoint 24

**POST /enrollments/{id}/l1Feedback**

**Scopo:** inviare feedback L1.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | `learner:write` | 15 rpm |
| Amministrazione | Operazione non supportata | Non applicabile |

**Corpo della richiesta:** Oggetto di feedback JSON:API-style obbligatorio con domande e punteggio del modulo corrente. Non inviare una valutazione semplice o un oggetto di avanzamento dell&#39;iscrizione.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `id` | Tracciato | stringa | Necessario | Non pubblicato | ID di iscrizione restituito da GET /enrollments per l’Allievo corrente. |
| `body` | Corpo | Oggetto JSON | Necessario | Non pubblicato | Corpo JSON descritto separatamente di seguito. Un elenco di campi di risposta non è un elenco di autorizzazioni di scrittura. |

### Prepara le risposte dell&#39;istanza corrente

**Autorizzazione:** `learner:write`. **Tipi di LO supportati:** corso e programma di apprendimento. **Destinazione:** l’iscrizione idonea dell’Allievo corrente completata.

1. Ottieni l&#39;ID di registrazione e il collegamento LO/istanza da `GET /enrollments` o i dettagli di registrazione.
2. Recupera `GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback` per l&#39;istanza specifica.
3. **Amministratore:** confermare che il feedback è abilitato e che il modulo desiderato sia assegnato. Per un corso all’interno di un programma di apprendimento, controlla le impostazioni applicabili del programma e del feedback sull’istanza del corso.
4. L’Allievo deve soddisfare i controlli di completamento/superamento per l’iscrizione. Non inviare un modulo solo perché un Allievo può visualizzare il corso.
5. Sostituire l&#39;ID di iscrizione di esempio, l&#39;ID domanda/tipo, la risposta e il punteggio con i valori supportati del modulo corrente. L&#39;esempio di una domanda riportato di seguito si applica solo a un modulo di scala corrispondente; non è un questionario universale o una formula di punteggio.

### Richiesta

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213/l1Feedback
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Corpo della richiesta di esempio (JSON)**

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "feedback",
    "attributes": {
      "questions": [
        {
          "answer": "8",
          "questionId": "1",
          "mandatory": true,
          "questionType": "scaleTen"
        }
      ],
      "score": 80
    }
  }
}
```

Mantenere `data.id` allineato con l&#39;iscrizione al percorso. Utilizza `type=feedback` e i `attributes.questions` e `attributes.score` richiesti. Le risposte sono stringhe in questa forma. Utilizza le impostazioni di tipo, obbligatorio e intervallo/testo restituite da ogni domanda; non creare ID domanda o presupporre che ogni modulo utilizzi una domanda in dieci punti.

`score` contiene informazioni sul feedback, non un punteggio del quiz, una valutazione a stelle o un&#39;istruzione per contrassegnare il corso come completato. Non posizionare qui un corpo con una valutazione a stelle.

### Risposta e conferma

```http
HTTP/1.1 204 No Content
```

L&#39;operazione restituisce 204 senza corpo, nonostante l&#39;elenco generato 200 nel riferimento. Non richiede una risorsa di feedback o una risposta JSON di iscrizione.

1. Considera 204 come una risposta di invio accettata, non l’autorizzazione a inviare ripetutamente le stesse risposte.
2. **Amministratore:** utilizza la visualizzazione o il report del feedback L1 del corso di formazione e seleziona l’istanza desiderata per confermare la risposta archiviata, se necessario.
3. Il GET di moduli recupera le informazioni del modulo, non una ricevuta di invio separata né una promessa di restituire le risposte salvate dell’Allievo.
4. Dopo un timeout ambiguo, conferma il risultato archiviato tramite il flusso di lavoro di Allievo/Amministratore approvato prima di ripetere l’POST.

### Errori e controlli

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| L’iscrizione appartiene a un altro Allievo | 401; UNAUTHORIZED_ACCESS | &#x200B;1. Sviluppatore: utilizza l’iscrizione individuata nel token Allievo corrente. 2. Amministratore dell’integrazione: conferma il contesto dell’utente del token se l’Allievo previsto è diverso. 3. Amministratore/Autore: nessuna impostazione di catalogo sostituisce la proprietà di un invio di feedback. |
| Non registrato, non completato o feedback non applicabile | 400; BAD_REQUEST | &#x200B;1. Sviluppatore: leggi stato di iscrizione, completamento/passaggio e collegamento istanza. 2. Amministratore: analizza l’Allievo con il corso/programma e l’istanza selezionata. 3. Amministratore: controlla le regole del programma/feedback del corso se il corso appartiene a un programma di apprendimento. |
| Feedback disabilitato o modulo non disponibile | 400; BAD_REQUEST o OBJECT_DOESNT_EXIST | &#x200B;1. Sviluppatore: GET nuovamente il modulo corrente per la stessa istanza. 2. Amministratore: attiva/controlla il modulo di feedback dell’istanza assegnato nell’interfaccia utente di feedback applicabile. 3. Sviluppatore: ricostruisci il corpo della risposta da quella forma; non fabbricare domande. |
| Risposte non valide o feedback già fornito | 400; diagnostica di input/feedback | &#x200B;1. Sviluppatore: mantieni la risposta esatta e confronta gli ID o i tipi di domande, le risposte richieste e il punteggio fornito con il modulo corrente. 2. Amministratore: analizza la risposta o il modulo archiviato per l’istanza prima di un nuovo tentativo. 3. Sviluppatore: non modificare un flag obbligatorio nel corpo per eludere il questionario configurato. |

### Ordinamento e inclusione della paginazione

- **Paginazione:** Nessuna.
- **Ordinamento:** Nessun parametro di ordinamento pubblicato. Non aggiungerne uno.
- **Includi:** non pubblicato all&#39;invio. Il modulo corrente viene recuperato separatamente; il corpo POST corretto è vuoto.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Endpoint 25

**PATCH /enrollments/{id}/rate**

**Scopo:** inviare una valutazione a stelle.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | `learner:write` | 10 rpm |
| Amministrazione | Operazione non supportata | Non applicabile |

**Corpo della richiesta:** Oggetto JSON flat obbligatorio con classificazione dei numeri interi da 1 a 5.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `id` | Tracciato | stringa | Necessario | Non pubblicato | ID di iscrizione restituito da GET /enrollments per l’Allievo corrente. |
| `body` | Corpo | Oggetto JSON | Necessario | Non pubblicato | Corpo JSON descritto separatamente di seguito. Un elenco di campi di risposta non è un elenco di autorizzazioni di scrittura. |

### Valuta Un corso o un programma di apprendimento

**Autorizzazione:** `learner:write`. L’Allievo deve essere titolare di un’iscrizione valida a un corso o programma di apprendimento. Il completamento non è richiesto solo per inviare una valutazione a stelle. **L’Amministratore** conferma che l’impostazione di valutazione pertinente è abilitata per l’esperienza dell’Allievo.

Ottieni l’ID di iscrizione dall’elenco/dettaglio di iscrizione degli allievi. Sostituirlo di seguito e scegliere un numero intero compreso tra 1 e 5.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213/rate
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Corpo della richiesta di esempio (JSON)**

```json
{
  "rating": 4
}
```

Utilizza un oggetto flat: nessun wrapper `data`, `attributes` o `type`. Un valore frazionario, una stringa o un valore esterno a 1-5 non è una valutazione supportata. La certificazione e la valutazione delle risorse formative non sono supportate da questa operazione.

### Risposta e conferma

```json
{}
```

Un oggetto vuoto può essere un risultato positivo. Se viene restituito `awardedPoints`, vengono descritti i punti di questa azione. Non si supponga che ogni valutazione attribuisca punti o restituisca una risorsa di iscrizione.

1. Recupera l’iscrizione dell’Allievo e analizza `attributes.rating` quando viene restituito in base all’impostazione di valutazione.
2. Leggere separatamente la valutazione aggregata degli LO restituiti se l’applicazione visualizza medie/conteggi; una valutazione dell’Allievo e una media degli LO sono valori diversi.
3. L’Allievo può inviare una valutazione aggiornata tramite il flusso di lavoro supportato; non pubblicare più modifiche come strategia per tentativi di timeout senza leggere il risultato corrente.
4. **Amministratore:** esamina l’impostazione della valutazione dell’account se l’interfaccia utente dell’Allievo non mostra le valutazioni. Non modificare le impostazioni del feedback L1 per correggere una richiesta di valutazione a stelle.

### Errori e controlli

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| Tipo di LO, proprietario o registrazione non valida | 400; ERRATE_FIELD_VALUE o USER_MISMATCH | &#x200B;1. Sviluppatore: utilizza l’ID di iscrizione al corso o al programma corrente dell’Allievo, non un ID LO o un altro record dell’Allievo. 2. Amministratore: analizza l’assegnazione prevista per Allievo/istanza se l’iscrizione non è presente. 3. Amministratore dell’integrazione: controlla il contesto dell’utente del token quando l’Allievo autorizzato è errato. |
| Classificazione mancante, non intera o fuori gamma | 400; ERRATE_FIELD_VALUE o diagnostica di input | &#x200B;1. Sviluppatore: invia un oggetto JSON flat contenente una valutazione intera da 1 a 5. 2. Sviluppatore: non inviare null, un numero tra virgolette, una frazione o un corpo del punteggio L1. 3. Amministratore/Autore: nessuna modifica dell’interfaccia utente corregge la forma JSON o l’intervallo numerico. |
| Valutazione non visualizzata dopo una richiesta riuscita | Problema di presentazione o campo di risposta, non errore di richiesta automatica | &#x200B;1. Sviluppatore: leggi l&#39;iscrizione e distingue la valutazione individuale dai valori aggregati degli oggetti di apprendimento. 2. Amministratore: controlla l’impostazione di valutazione a stelle dell’account. 3. Sviluppatore: non rivendicare punti assegnati o visualizzare un aggregato creato. |

### Ordinamento e inclusione della paginazione

- **Paginazione:** Nessuna.
- **Ordinamento:** Nessun parametro di ordinamento pubblicato. Non aggiungerne uno.
- **Includi:** non pubblicato. Utilizzare gli oggetti di apprendimento per l’iscrizione e gli oggetti di apprendimento per esaminare i dati di valutazione individuali e aggregati.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Punto finale 26

**GET /enrollments/{id}/waitlistPosition**

**Scopo:** recuperare una posizione in lista d&#39;attesa.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | `learner:read` | 15 rpm |
| Amministrazione | Operazione non supportata | Non applicabile |

**Corpo della richiesta:** Nessuno. L&#39;operazione non ha un corpo della richiesta JSON.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `id` | Tracciato | stringa | Necessario | Non pubblicato | ID di iscrizione restituito da GET /enrollments per l’Allievo corrente. |

### Richiedi la posizione dell’iscrizione al corso

Ottieni l’ID di iscrizione al corso dell’Allievo corrente da `GET /enrollments` o dai dettagli. Inspect indica il proprio stato quando viene visualizzata la lista d’attesa di un corso; non sostituire il corso o l’ID istanza.

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213/waitlistPosition
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 200 OK

2
```

Il corpo è un testo numerico non elaborato, non `data`, un&#39;iscrizione o un oggetto JSON:API. Il valore di esempio è illustrativo; non derivare lo spostamento della coda o un tempo di iscrizione garantito da una posizione.

### Trattare -1 come una ricerca non conclusiva

Gli errori di convalida, proprietà e ricerca all&#39;interno di questo flusso di lavoro possono restituire `-1` con HTTP 200. Non etichettare ogni `-1` come non in lista d&#39;attesa, zero utenti in attesa o un&#39;iscrizione valida confermata. Mantenerla come posizione non disponibile/non conclusiva fino a quando non viene confermato il contesto di iscrizione corretto.

1. **Sviluppatore:** recupera nuovamente l’iscrizione degli allievi, conferma il chiamante e confronta il collegamento LO/istanza.
2. **Amministratore:** esamina **Corsi > corso selezionato > Lista d’attesa** e l’istanza/Allievo selezionato quando è necessario eseguire un’indagine su un risultato della lista d’attesa.
3. **Amministratore:** controlla lo stato di iscrizione/attesa corrente e la configurazione della sede dell&#39;istanza/della lista d&#39;attesa.
4. **Sviluppatore:** mantiene una posizione inconcludente distinta da una posizione di coda numerica confermata. Non sostituire mai il record con zero o con un record di successo inventato.

### Errori e controlli

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| Raw -1 o un corpo vuoto/non numerico imprevisto | 200 potrebbe non essere ancora conclusivo; la ricerca/convalida potrebbe non riuscire | &#x200B;1. Sviluppatore: utilizza l’ID corrente esatto di iscrizione degli allievi e analizza il corpo come risultato numerico documentato. 2. Amministratore: analizza l’Allievo e l’istanza del corso selezionata in Lista di attesa/Allievi. 3. Sviluppatore: mostra una posizione non disponibile quando non può essere confermata; non dedurre nessuna lista d&#39;attesa. |
| Errore di autenticazione | 401 o diagnostica di autorizzazione | &#x200B;1. Sviluppatore: conferma il token e l’host regionale. 2. Amministratore dell’integrazione: controlla la concessione di lettura per l’Allievo e l’utente autorizzato. 3. Amministratore/Autore: nessuna impostazione di formazione corregge un token non valido o scaduto. |

### Ordinamento e inclusione della paginazione

- **Paginazione:** Nessuna; ricerca di una posizione.
- **Ordinamento:** Nessun parametro di ordinamento pubblicato. Non aggiungerne uno.
- **Includi:** non pubblicato. Utilizza i dettagli dell’iscrizione degli Allievi separatamente per lo stato di iscrizione e le relazioni.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Punto finale 27

**GET /users/{id}/enrollments**

**Scopo:** elencare le iscrizioni per un Allievo selezionato dall’Amministratore.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | Operazione non supportata | Non applicabile |
| Amministrazione | `admin:read` | 500 rph |

**Corpo della richiesta:** Nessuno. L&#39;operazione non ha un corpo della richiesta JSON.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `include` | Richiesta | stringa | Non pubblicato | Facoltativo | Percorsi delle risorse correlate. Utilizzare i percorsi specifici del ruolo in questo endpoint e nella Sezione 5. |
| `id` | Tracciato | stringa | Non pubblicato | Necessario | Impostare come destinazione l’ID utente dell’Allievo in base al risultato di un GET/utente autorizzato; non un ID di iscrizione. |
| `page[cursor]` | Richiesta | stringa | Non pubblicato | Facoltativo | Continuazione restituita dalla richiesta precedente. Ometti nella prima richiesta; mantieni ruolo, filtri, ordinamento e include invariato. |
| `page[limit]` | Richiesta | numero intero | Non pubblicato | Facoltativo; predefinito `10` | Dimensioni pagina: valore predefinito 10; massimo 10 con inclusione non vuota e 100 senza inclusione. Usate 10 negli esempi. |
| `filter.loTypes` | Richiesta | Stringhe separate da virgole | Non pubblicato | Facoltativo; predefinito `"course"`; consentito: `course`, `learningProgram`, `jobAid`, `certification` | Scegli il filtro in base al tipo di oggetto di apprendimento. |
| `filter.states` | Richiesta | stringa | Non pubblicato | Facoltativo; consentito: `active` | Seleziona Attivo per ottenere solo le iscrizioni attive |
| `sort` | Richiesta | stringa | Non pubblicato | Facoltativo; predefinito `"dateEnrolled"`; consentito: `dateEnrolled`, `-dateEnrolled` | Scegliere il tipo di ordinamento da applicare ai risultati. L&#39;ordinamento in base al punteggio consigliato sarà applicabile solo agli oggetti di apprendimento abilitati per PRL |

### Seleziona l’Allievo di destinazione

Utilizzare `admin:read` e un ID utente restituito da una richiesta `GET /users` autorizzata. L’ID utente di destinazione non è un corso, un indirizzo e-mail o un ID di iscrizione. I token di Allievo non ottengono l’accesso a questo percorso sostituendo il proprio ID utente.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "course:77341_88001_48213",
      "type": "learningObjectInstanceEnrollment",
      "attributes": {
        "state": "ENROLLED",
        "dateEnrolled": "2026-10-15T10:00:00.000Z",
        "progressPercent": 0
      },
      "relationships": {
        "learner": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "learningObject": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        },
        "loInstance": {
          "data": {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        }
      }
    }
  ]
}
```

Il tipo di LO predefinito è `course`. Per richiedere altri tipi supportati, imposta il filtro deliberatamente:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course,learningProgram,certification,jobAid&page[limit]=10&sort=-dateEnrolled
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

L’elenco degli amministratori pubblica meno filtri per le query rispetto all’elenco degli allievi. Non copiare in essa i controlli di scadenza/completamento/gerarchia dell’Allievo. `filter.states=active` riguarda le iscrizioni attive ai corsi; non trattarlo come filtro di stato generico in formato libero per tutti i tipi di LO.

Per i corsi con più iscrizioni, l’elenco degli amministratori ordinari restituisce le iscrizioni principali. Non è un’esportazione completa con più iscrizioni. Conserva gli ID di iscrizione dalle azioni di assegnazione e utilizza l’endpoint di dettaglio iscrizione amministratore per ispezionare un’iscrizione aggiuntiva specifica.

### Espandi il corso di apprendimento correlato

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled&include=learningObject
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled&include=learningObject,loInstance.badge
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Risolvere il collegamento `learningObject` e `loInstance` della registrazione di destinazione per tipo e ID. Un badge di istanza configurato non dimostra che l’Allievo di destinazione l’ha guadagnato; esamina un record `learnerBadge` effettivo quando è necessario un riconoscimento.

### Errori e controlli

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| Errore di autenticazione o ruolo | 401 o diagnostica di autorizzazione | &#x200B;1. Sviluppatore: utilizza un token Admin-Context per questo percorso. 2. Amministratore dell’integrazione: controlla la concessione di lettura e l’area dell’account per l’amministratore in Applicazioni. 3. Amministratore: conferma che l’integrazione è autorizzata per l’account di destinazione; l’Autore non può modificare le concessioni OAuth. |
| Filtro, dimensione pagina, cursore o inclusione non validi | 400; input, PAGE_LIMIT_OVER_MAX o model-path diagnostic | &#x200B;1. Sviluppatore: utilizza solo il set di parametri amministratore e le dimensioni di pagina 10 per include. 2. Sviluppatore: inizia una nuova prima pagina dopo aver modificato l’Allievo, i filtri o l’inclusione di destinazione. 3. Amministratore/Autore: nessuna impostazione di formazione corregge un nome di query o di relazione non valido. |
| Nessuna iscrizione prevista nel risultato | 200; nessuna iscrizione corrispondente restituita | &#x200B;1. Sviluppatore: verifica l&#39;utente di destinazione, l&#39;account, i tipi di LO e la continuazione restituita. 2. Amministratore: analizza l’Allievo di destinazione e il corso/istanza selezionato in Allievi. 3. Autore/Amministratore: controlla il ciclo di vita e il contesto effettivo delle assegnazioni; non concludere che l’Allievo non ha una cronologia di apprendimento da una prima pagina del solo corso. |

### Ordinamento e inclusione della paginazione

- **Paginazione:** Cursore. Ometti prima la pagina[cursore] e mantieni gli stessi Allievi di destinazione, lo stesso tipo di LO, gli stessi filtri, lo stesso ordinamento e lo stesso inclusione quando continui.
- **Ordinamento:** dateEnrolled per impostazione predefinita o -dateEnrolled. Scadenza Allievo non è un ordinamento pubblicato qui.
- **Includi:** solo amministratore. Inizia con learningObject, quindi loInstance.badge. Utilizza il collegamento di iscrizione esatto anziché un’istanza LO predefinita.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Punto finale 28

**POST /users/{id}/enrollments**

**Scopo:** iscrivere un Allievo come amministratore.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | Operazione non supportata | Non applicabile |
| Amministrazione | `admin:write` | Nessuna percentuale per operazione pubblicata |

**Corpo della richiesta:** **Nessun corpo.** Fornisci l’utente di destinazione nel percorso e loId, loInstanceId e la scelta deliberata di iscrizione multipla del corso nei parametri della query.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `id` | Tracciato | stringa | Non pubblicato | Necessario | Impostare come destinazione l’ID utente dell’Allievo in base al risultato di un GET/utente autorizzato; non un ID di iscrizione. |
| `loId` | Richiesta | stringa | Non pubblicato | Necessario | ID LO pubblico da GET /learningObjects. Consulta i tipi di LO supportati e i prerequisiti di seguito. |
| `loInstanceId` | Richiesta | stringa | Non pubblicato | Necessario | ID istanza da dettaglio LO con include=instance. Selezionare un&#39;istanza dello stesso LO. |
| `allowMultiEnrollment` | Richiesta | booleano | Non pubblicato | Facoltativo; predefinito `false` | Scelta di iscrizione multipla del corso; valore predefinito false se omesso. Includilo esplicitamente. Non prevale sulla policy del corso o dell’account. |

### Prepara assegnazione amministratore

**Autorizzazione:** `admin:write`. **Corpo:** nessuno. Si tratta di una query di sola lettura, anche nei casi in cui un programma di apprendimento è flessibile. Non inviare qui la mappa di selezione `enroll` dell’Allievo.

1. Ottenere l&#39;ID utente di destinazione dall&#39;individuazione utente dell&#39;amministratore autorizzato.
2. Ottieni l&#39;ID LO e i relativi ID di istanza utilizzando le richieste LO/Corpo dell&#39;amministratore. Seleziona l’istanza e il corso di formazione desiderati, non un ID di iscrizione o un valore predefinito ipotizzato.
3. **Amministratore:** controlla l’Allievo di destinazione, i criteri di assegnazione, l’istanza prevista, le scadenze e la capacità. **L&#39;autore** conferma il contenuto pubblicato e i prerequisiti/la configurazione del modulo pertinenti.
4. Verifica la presenza di un&#39;iscrizione esistente prima di una nuova assegnazione.
5. Scegli `allowMultiEnrollment` in modo esplicito per un corso. Il valore predefinito è false quando viene omesso, anche se il riferimento indica che il campo è obbligatorio. Non prevale sulla policy dell’account o del corso e non è una regola generale per ogni tipo di LO. Per aggiungere un&#39;iscrizione in una seconda istanza per un Allievo che dispone già di un&#39;iscrizione primaria in un&#39;altra istanza, inviare `allowMultiEnrollment=true`; con l&#39;impostazione predefinita `false` tale richiesta viene rifiutata. Vedere [Iscrizione multipla](#multi-enrollment).

### Richiesta: nessun corpo

Sostituire tutti e tre gli ID. Tieni il corpo vuoto.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?loId=course:77341&loInstanceId=course:77341_88001&allowMultiEnrollment=false
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Risposta illustrativa

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:00:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

È possibile restituire un’iscrizione a un corso esistente valida. Solo HTTP 200 non dimostra la creazione di una nuova assegnazione, l’avvenuta iscrizione multipla o la reimpostazione dell’avanzamento dell’Allievo. Mantiene l’ID di iscrizione restituito effettivo.

### Conferma il risultato

1. Lettura di `GET /users/{id}/enrollments/{enrollmentId}` tramite l&#39;utente di destinazione e ID di registrazione restituito.
2. Inspect `state`, `learningObject` e `loInstance`. L’elenco degli amministratori ordinari restituisce le iscrizioni al corso principale; confronta le assegnazioni aggiuntive utilizzando gli ID di iscrizione conservati e l’endpoint dettagliato.
3. **Amministratore:** verifica l’Allievo e l’istanza selezionata nella pagina Allievi del corso di formazione.
4. Dopo un timeout, leggere prima di ripetere il POST. Separare il giornale di registrazione azioni dal presupposto che 200 significa appena creato.

### Errori e controlli

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| Valori utente di destinazione, LO o istanza errati | 400; diagnostica di input/iscrizione | &#x200B;1. Sviluppatore: recupera tutti gli ID nell&#39;account amministratore e utilizza un&#39;istanza dello stesso LO. 2. Amministratore: analizza l’Allievo previsto e il corso di formazione/assegnazione dell’istanza. 3. Autore: conferma il contenuto/ciclo di vita quando il corso di formazione selezionato non è disponibile. |
| Criterio di registrazione, stato dell&#39;istanza o assegnazione dei blocchi di capacità | 400; diagnostica di arruolamento specifica | &#x200B;1. Sviluppatore: conserva e leggi la risposta completa sanificata. 2. Amministratore: analizza l’istanza, l’Allievo, le impostazioni di sede/scadenza e la policy di assegnazione. 3. Autore/Amministratore: conferma i contenuti pubblicati e i prerequisiti applicabili prima di una richiesta corretta. |
| Non viene creata un’iscrizione aggiuntiva | 400; CREATION_FAILED con `errorId` ERROR_LEARNER_GIA_ENROLLED, ERROR_CRS_DOCUMENT_SUPPORT_ME o ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE | &#x200B;1. Sviluppatore: leggi `errorId` e `source.info`, quindi elenca le iscrizioni dell&#39;utente di destinazione. 2. Sviluppatore: invia `allowMultiEnrollment=true` solo quando è prevista un&#39;iscrizione aggiuntiva. L&#39;impostazione predefinita è `false`. 3. Amministratore/Autore: controlla le impostazioni di iscrizione multipla per il corso e l’account e lo stato dell’iscrizione primaria. Consulta [Errori di iscrizione multipla](#multi-enrollment-errors). |
| Esito ambiguo o assegnazione ripetuta | È possibile che l&#39;iscrizione restituita esista già | &#x200B;1. Sviluppatore: GET/elenca le iscrizioni degli utenti di destinazione prima di un altro POST. 2. Amministratore: conferma l’istanza desiderata e se per il corso sono configurate più iscrizioni. 3. Sviluppatore: non dedurre una nuova assegnazione o un ripristino dell&#39;avanzamento solo da uno stato di successo. |

### Ordinamento e inclusione della paginazione

- **Paginazione:** nessuna su POST. Confermare un&#39;assegnazione aggiuntiva utilizzando il relativo ID di iscrizione restituito; l&#39;elenco degli amministratori ordinari non è un inventario di più iscrizioni completo.
- **Ordinamento:** Nessun parametro di ordinamento pubblicato. Non aggiungerne uno.
- **Includi:** non pubblicato al momento della creazione. Leggere l’iscrizione restituita tramite l’endpoint dei dettagli dell’amministratore in seguito.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Punto finale 29

**GET /users/{id}/enrollments/{enrollmentId}**

**Scopo:** recuperare un&#39;iscrizione selezionata dall&#39;amministratore.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | Operazione non supportata | Non applicabile |
| Amministrazione | `admin:read` | 500 rph |

**Corpo della richiesta:** Nessuno. L&#39;operazione non ha un corpo della richiesta JSON.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `include` | Richiesta | stringa | Non pubblicato | Facoltativo | Percorsi delle risorse correlate. Utilizzare i percorsi specifici del ruolo in questo endpoint e nella Sezione 5. |
| `id` | Tracciato | stringa | Non pubblicato | Necessario | Impostare come destinazione l’ID utente dell’Allievo in base al risultato di un GET/utente autorizzato; non un ID di iscrizione. |
| `enrollmentId` | Tracciato | stringa | Non pubblicato | Necessario | ID di iscrizione restituito. Per i percorsi di amministratore, deve identificare l’Allievo di destinazione nell’URL. |

### Recupera l’iscrizione dell’Allievo di destinazione

Utilizzare l&#39;ID utente dell&#39;individuazione utente dell&#39;amministratore autorizzato e un ID di registrazione restituito dall&#39;elenco di registrazione dell&#39;utente. Mantenere coerenti l&#39;utente e il proprietario della registrazione. Un ID risorsa non è l&#39;autorizzazione per la lettura tra account.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:00:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

La risposta è `learningObjectInstanceEnrollment`, non un LO o una definizione di istanza. Leggere il collegamento, lo stato, le date e i campi applicabili dell&#39;assegnazione effettiva `learningObject` e `loInstance`. Non sostituire l’iscrizione del proprietario del token di amministratore o l’istanza predefinita dell’LO.

### Espandere l&#39;istanza assegnata

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213?include=loInstance
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213?include=learningObject,loInstance.badge
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Risolvi `data.relationships.loInstance.data` nel record `learningObjectInstance` incluso. Segui `badge` per la configurazione, non una credenziale acquisita. I campi correlati pubblicati del modello descrivono le forme delle risorse disponibili; la disponibilità dei dati segue ancora le specifiche autorizzazioni di iscrizione e account.

### Errori e controlli

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| DIAGNOSTICA USER_MISMATCH | 400; USER_MISMATCH quando restituito | &#x200B;1. Sviluppatore: utilizza l’ID utente il cui elenco di iscrizioni ha restituito l’ID di iscrizione. 2. Amministratore: analizza l’Allievo e il corso di formazione/istanza selezionato anziché il proprietario del token. 3. Sviluppatore: mantieni coerenti il percorso e il proprietario; non utilizzare una mancata corrispondenza come meccanismo di scoperta. |
| Identificatori errati, dati assenti o inutilizzabili | 400 input diagnostic o nessun dato risorsa utilizzabile | &#x200B;1. Sviluppatore: inizia dall’elenco di iscrizione degli utenti di destinazione e conserva l’ID restituito. 2. Amministratore: conferma l&#39;assegnazione corrente e l&#39;istanza/ciclo di vita. 3. Sviluppatore: ispeziona stato, dati e diagnostica invece di richiedere un 404 universale o fabbricare un&#39;iscrizione vuota. |
| Profondità di inclusione non valida o eccessiva | 400; diagnostica del percorso del modello | &#x200B;1. Sviluppatore: inizia con loInstance, quindi estendi fino a loInstance.badge in base alle esigenze. 2. Sviluppatore: utilizza i nomi delle relazioni e al massimo sette segmenti per percorso. 3. Amministratore/Autore: controlla la configurazione di badge/istanza pertinente solo dopo che il percorso è valido. |

### Ordinamento e inclusione della paginazione

- **Paginazione:** Nessuna; iscrizione singola.
- **Ordinamento:** Nessun parametro di ordinamento pubblicato. Non aggiungerne uno.
- **Includi:** solo amministratore. Vengono visualizzati Clean Read, loInstance e loInstance.badge. Utilizza le relazioni di iscrizione di destinazione, non un’iscrizione primaria Allievo generica.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Endpoint 30

**PATCH /users/{id}/enrollments/{enrollmentId}**

**Scopo:** aggiornare la data di fine per l’accesso al contenuto del corso.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | Operazione non supportata | Non applicabile |
| Amministrazione | `admin:write` | Nessuna percentuale per operazione pubblicata |

**Corpo della richiesta:** Oggetto obbligatorio di iscrizione al corso JSON:API-style con data.id e attributes.lastAccessDate corrispondenti.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `id` | Tracciato | stringa | Non pubblicato | Necessario | Impostare come destinazione l’ID utente dell’Allievo in base al risultato di un GET/utente autorizzato; non un ID di iscrizione. |
| `enrollmentId` | Tracciato | stringa | Non pubblicato | Necessario | ID di iscrizione restituito. Per i percorsi di amministratore, deve identificare l’Allievo di destinazione nell’URL. |
| `body` | Corpo | Oggetto JSON | Non pubblicato | Necessario | Corpo JSON descritto separatamente di seguito. Un elenco di campi di risposta non è un elenco di autorizzazioni di scrittura. |

### Aggiornare solo la data di fine per l’accesso al contenuto del corso

**Autorizzazione:** `admin:write`. **Tipo di LO supportato:** corso. Il campo pubblico `lastAccessDate` è la **data di fine per l’accesso ai contenuti**, non l’ora dell’ultima attività dell’Allievo. Questa azione non è un PATCH generale di avanzamento, punteggio, stato, scadenza o cambio di istanza.

1. Ottieni l’ID utente di destinazione dall’individuazione dell’utente amministratore e l’ID di iscrizione al corso dall’elenco/dettaglio di iscrizione dell’utente.
2. Leggi l’iscrizione corrente e verificane il corso e l’istanza.
3. **Amministratore:** conferma il periodo di accesso al contenuto approvato per l’Allievo/istanza del corso. **L&#39;autore** non modifica le concessioni dell&#39;applicazione o utilizza questa API per ignorare i criteri.
4. Sostituisci gli ID utente/registrazione e il timestamp di esempio. Mantieni `data.id` esattamente uguale all&#39;ID di registrazione del percorso.
5. Utilizza una marca temporale ISO-8601 valida entro `2038-01-19T03:14:07.000Z`. Convalida la data localmente prima dell’invio.

### Richiesta

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Corpo della richiesta di esempio (JSON)**

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "lastAccessDate": "2027-01-31T23:59:59.000Z"
    }
  }
}
```

Non aggiungere `progressPercent`, `score`, `hasPassed`, `state`, `completionDeadline` o altri campi in attesa di un aggiornamento dell&#39;avanzamento. Gli altri campi analizzati non diventano scrivibili solo perché vengono visualizzati in un GET o in un campione di modello ampio.

### Risposta e conferma

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "lastAccessDate": "2027-01-31T23:59:59.000Z"
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

1. GET la stessa iscrizione selezionata dall’amministratore dopo PATCH.
2. Confrontare il `attributes.lastAccessDate` restituito con la data di fine dell&#39;accesso prevista.
3. Conferma che il collegamento utente/corso/istanza di destinazione è ancora l’assegnazione prevista. Non interpretare la scrittura come completamento, scarpata o cambio di istanza.
4. **Amministratore:** esamina i criteri di assegnazione/accesso ai contenuti dell’Allievo se il comportamento di accesso che ne deriva richiede un’analisi.

### Errori e controlli

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| Corpo/ID/data mancante o non valida | 400; diagnostica di campo/input; lastAccessDate non può essere lasciato vuoto quando applicabile | &#x200B;1. Sviluppatore: invia data.id, il tipo di iscrizione corretto e un valore ISO-8601 lastAccessDate non vuoto. 2. Sviluppatore: rendi uguali corpo e ID percorso e mantieni l&#39;utente di destinazione. 3. Amministratore/Autore: nessuna modifica dell’interfaccia utente corregge il formato JSON errato o una data mancante. |
| La data di accesso è successiva al limite supportato | 400; BAD_REQUEST; Selezionare lastAccessDate. | &#x200B;1. Sviluppatore: utilizza una marca temporale valida entro il 2038-01-19T03:14:07.000Z. 2. Amministratore: accetta il periodo di accesso consentito previsto, anziché sostituire un valore arbitrario in un lontano futuro. 3. Sviluppatore: rileggi il campo dopo una richiesta corretta. |
| Iscrizione non al corso | 400; BAD_REQUEST; gli aggiornamenti relativi a learningProgram, certificazioni e iscrizioni alle risorse formative non sono consentiti in questa posizione | &#x200B;1. Sviluppatore: conferma il tipo di LO dall&#39;iscrizione di destinazione. 2. Amministratore: utilizza il flusso di lavoro del prodotto supportato appropriato per quel tipo di corso di formazione. 3. Sviluppatore: non modificare il prefisso o riutilizzare un esempio di corso per un altro tipo di LO. |
| L&#39;utente di destinazione non corrisponde al proprietario della registrazione | 400; USER_MISMATCH | &#x200B;1. Sviluppatore: recupera l&#39;iscrizione tramite l&#39;elenco o il dettaglio degli utenti previsti. 2. Amministratore: conferma l’assegnazione dello studente. 3. Sviluppatore: prima di riprovare, mantieni allineati l&#39;utente URL, l&#39;ID di iscrizione e l&#39;ID del corpo. |

### Ordinamento e inclusione della paginazione

- **Paginazione:** Nessuna.
- **Ordinamento:** Nessun parametro di ordinamento pubblicato. Non aggiungerne uno.
- **Includi:** non pubblicato su PATCH. Utilizza il GET di iscrizione amministratore per verificare la data di fine dell’accesso.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Endpoint 31

**DELETE /users/{id}/enrollments/{enrollmentId}**

**Scopo:** annullare l’iscrizione di un Allievo come Amministratore.

### Disponibilità e tariffa

| Contesto | Disponibilità e concessione OAuth | Frequenza di pubblicazione |
| --- | --- | --- |
| Allievo | Operazione non supportata | Non applicabile |
| Amministrazione | `admin:write` | Nessuna percentuale per operazione pubblicata |

**Corpo della richiesta:** Nessuno. L&#39;operazione non ha un corpo della richiesta JSON.

### Parametri

| Parametro | Posizione | Tipo | Allievo | Amministrazione | Significato |
| --- | --- | --- | --- | --- | --- |
| `id` | Tracciato | stringa | Non pubblicato | Necessario | Impostare come destinazione l’ID utente dell’Allievo in base al risultato di un GET/utente autorizzato; non un ID di iscrizione. |
| `enrollmentId` | Tracciato | stringa | Non pubblicato | Necessario | ID di iscrizione restituito. Per i percorsi di amministratore, deve identificare l’Allievo di destinazione nell’URL. |

### Rimuovere un’iscrizione selezionata dall’amministratore

**Autorizzazione:** `admin:write`. **Corpo:** nessuno. Ottenere gli ID utente e di iscrizione dall&#39;individuazione dell&#39;amministratore autorizzato; confermare la relazione prima della rimozione.

1. Leggi l’iscrizione di destinazione e il relativo corso/programma/certificazione, l’istanza selezionata e lo stato corrente.
2. **Amministratore:** conferma la richiesta di rimozione approvata e l’Allievo previsto nella pagina Allievi del corso di formazione.
3. Invia questo DELETE solo per un’iscrizione al corso di formazione supportata. L&#39;annullamento dell&#39;iscrizione della risorsa formativa dell&#39;amministratore è stata rifiutata da questa operazione.
4. Conserva un record dell’utente o dell’iscrizione previsti e leggi il risultato prima di decidere se ripetere una richiesta di timeout.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 200 OK
```

Non è necessario alcun corpo JSON su richiesta o risposta corretta. Non assumere 204 solo perché è utilizzato da un altro DELETE ALM. Questa azione non elimina l’account Allievo o la definizione del corso di formazione.

### Conferma il risultato

1. Leggi/elenca le iscrizioni dell&#39;utente per il tipo di LO pertinente e analizza lo stato/i dati e la diagnostica restituiti.
2. **Amministratore:** esamina la pagina Allievi del corso di formazione selezionato e l’istanza desiderata.
3. Trattare i dettagli mancanti, i dati cronologici e una lettura non riuscita in modo diverso; non è necessario uno stato universale di record mancanti per ogni tipo di corso di formazione.
4. Un’azione di rimozione delle risorse formative dell’Allievo non è una prova che un token di amministratore possa rimuovere una risorsa formativa qui.

### Errori e controlli

| Condizione | HTTP e diagnostica | Risoluzione dei problemi ordinati |
| --- | --- | --- |
| Utente/registrazione di destinazione non corrispondente | 400; USER_MISMATCH | &#x200B;1. Sviluppatore: ottieni l&#39;iscrizione tramite l&#39;elenco degli utenti di destinazione e mantieni coerente il percorso utente. 2. Amministratore: analizza l’assegnazione prevista per l’Allievo, non il proprietario del token di integrazione. 3. Sviluppatore: correggi gli identificatori prima di un altro DELETE. |
| Obiettivo risorsa formativa | 400; BAD_REQUEST; annullamento dell&#39;iscrizione della risorsa formativa dell&#39;amministratore rifiutato | &#x200B;1. Sviluppatore: non inviare un&#39;iscrizione jobAid a questa operazione di amministratore. 2. Amministratore: utilizza il flusso di lavoro del prodotto supportato pertinente; non eliminare il contenuto per simulare l’annullamento dell’iscrizione. 3. Sviluppatore: non copiare la semantica di risorsa formativa dell&#39;Allievo in amministrazione. |
| L&#39;iscrizione o i criteri impediscono la rimozione | 400; diagnostica specifica di annullamento dell’iscrizione/input | &#x200B;1. Sviluppatore: conserva la risposta completamente sanificata e leggi l&#39;assegnazione di destinazione corrente. 2. Amministratore: analizza l’Allievo, l’istanza di formazione e la politica di rimozione approvata. 3. Autore/Amministratore: conferma il ciclo di vita quando il corso di formazione/istanza è stato sostituito o ritirato; non riprovare in modo cieco. |

### Ordinamento e inclusione della paginazione

- **Paginazione:** nessuna su DELETE.
- **Ordinamento:** Nessun parametro di ordinamento pubblicato. Non aggiungerne uno.
- **Includi:** non pubblicato. Utilizza le letture di iscrizione degli amministratori supportate per la conferma; non è richiesto alcun grafico di risposta incluso.

### Controlli delle richieste comuni

Per gli errori di autenticazione o autorizzazione, utilizza [Accesso e token](#error-access). Per ID, parametri o JSON non validi, utilizza [Formato richiesta](#error-format). Per un errore di inclusione o di paging, utilizzare [Includi e paging](#error-include). Queste sezioni di risoluzione dei problemi identificano lo sviluppatore e i controlli applicabili di Amministratore dell’integrazione, Amministratore o Autore. Non ritentare una richiesta non valida non modificata.

## Iscrizione multipla

Un corso può consentire a un Allievo di mantenere contemporaneamente le iscrizioni in più istanze. Questa sezione descrive il comportamento di tali iscrizioni nelle operazioni di questa guida. Si applica solo ai corsi. I programmi di apprendimento, le certificazioni e le risorse formative non creano iscrizioni aggiuntive.

### Termini e impostazioni

| Durata | Significato |
| --- | --- |
| Iscrizione primaria | La prima iscrizione dell’Allievo a un corso. Un Allievo ha al massimo un’iscrizione primaria per corso. Gli elenchi di iscrizione predefiniti per Allievi e Amministratori lo restituiscono e la relazione `enrollment` solo per Allievi in un oggetto di apprendimento vi fa riferimento. |
| Iscrizione aggiuntiva | Un’iscrizione a un’istanza diversa dello stesso corso, creata mentre esiste l’iscrizione principale. Ha un proprio ID di iscrizione. |
| `multienrollmentEnabled` | Booleano su un corso in letture dell’oggetto di apprendimento dell’Allievo (solo corsi). Indica se il corso consente più di un’iscrizione per un Allievo. La risorsa account ha un campo con lo stesso nome per l’impostazione a livello di account. |
| `allowMultiEnrollment` | Parametro di query su `POST /enrollments` (Allievo) e `POST /users/{id}/enrollments` (Amministratore). Chiede al servizio di creare un’iscrizione aggiuntiva quando l’Allievo ha già un’iscrizione primaria in un’altra istanza. |
| `includeMultiInstanceEnrollments` | Parametro di query nell’elenco `GET /enrollments` dell’Allievo. Aggiunge le iscrizioni aggiuntive dell’Allievo alla risposta. |

Ogni iscrizione ha il proprio ID. Per un Allievo e un corso, l’iscrizione primaria può essere `course:77341_88001_48213` e un’iscrizione aggiuntiva `course:77341_88002_48213`. Considera gli ID di iscrizione come opachi: archivia l’ID restituito dall’API insieme alla relativa istanza e non crearne uno da un corso, un’istanza e un utente.

Le iscrizioni multiple hanno un’impostazione a livello di account e un’impostazione per corso **Iscrizione multipla** configurata da un Autore o un Amministratore. La creazione di un’iscrizione aggiuntiva controlla l’impostazione del corso. La lettura e l’annullamento dell’iscrizione di iscrizioni aggiuntive dipendono anche dall’impostazione dell’account, quindi mantieni entrambe le impostazioni abilitate mentre gli Allievi mantengono iscrizioni aggiuntive.

### Crea un’iscrizione aggiuntiva

Un’iscrizione aggiuntiva viene creata solo quando tutte queste condizioni sono vere:

1. L’Allievo ha già un’iscrizione primaria ed è in un’istanza diversa da quella richiesta.
2. L&#39;iscrizione primaria è attiva. Se è in attesa di approvazione o un posto, o non è comunque attivo, la richiesta non riesce con `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE`.
3. Il corso consente l&#39;iscrizione multipla (`multienrollmentEnabled` è `true`).
4. La richiesta lo richiede. L&#39;operazione dell&#39;Allievo lo fa per impostazione predefinita, perché `allowMultiEnrollment` è impostato per impostazione predefinita su `true`. L&#39;operazione dell&#39;amministratore non viene eseguita, perché il valore predefinito di `allowMultiEnrollment` è `false`.
5. L’Allievo non ha ancora effettuato l’iscrizione all’istanza richiesta.
6. La nuova iscrizione sarebbe stata attiva immediatamente. Invece di creare un’iscrizione aggiuntiva, viene rifiutata una richiesta che porterebbe l’Allievo in lista d’attesa o in stato di approvazione. Le regole dell&#39;istanza, ad esempio le scadenze, la finestra di iscrizione e la capacità, possono anche rifiutare la richiesta.

`allowMultiEnrollment` si applica solo ai corsi e viene ignorato per altri tipi di LO. Il parametro Allievo non è elencato nel riferimento API Swagger per il ruolo Allievo, ma `POST /enrollments` lo accetta. Invia `allowMultiEnrollment=false` sull’operazione Allievo quando l’applicazione non deve mai creare un’iscrizione aggiuntiva: la richiesta viene quindi rifiutata per un Allievo che ha già un’iscrizione primaria in un’altra istanza.

### Risultato per situazione

Questa tabella descrive una richiesta di iscrizione a un corso per un&#39;istanza (`loInstanceId`). Le operazioni dell’Allievo e dell’Amministratore seguono le stesse regole e differiscono solo per il valore predefinito `allowMultiEnrollment`.

| Iscrizioni dell’Allievo al corso | `allowMultiEnrollment` | Risultato |
| --- | --- | --- |
| Nessuno | Qualsiasi | L’iscrizione viene creata come principale, in base alle solite regole di istanza. |
| Un&#39;iscrizione (primaria o aggiuntiva, in qualsiasi stato) nell&#39;istanza richiesta | Qualsiasi | Risposta corretta con l&#39;iscrizione esistente. Non viene creato, cambiato o reimpostato nulla. Lettura di `state` e `loInstance`. |
| Iscrizione primaria attiva in un’altra istanza e il corso consente l’iscrizione multipla | `true` | Nell’istanza richiesta viene creata un’iscrizione aggiuntiva, se questa dovesse essere attiva immediatamente. |
| Iscrizione primaria in un’altra istanza e il corso consente l’iscrizione multipla | `false` | HTTP 400, `Creation failed. Check inputs.`, `errorId` `ERROR_LEARNER_ALREADY_ENROLLED`. |
| Iscrizione primaria in un’altra istanza e il corso non consente l’iscrizione multipla | Qualsiasi | HTTP 400, `Creation failed. Check inputs.`, `errorId` `ERROR_CRS_DOESNT_SUPPORT_ME`. |
| Iscrizione primaria in un’altra istanza non attiva e il corso consente l’iscrizione multipla | `true` | HTTP 400, `Creation failed. Check inputs.`, `errorId` `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE`. |

**Esempio di Allievo.** L’Allievo detiene già l’iscrizione primaria `course:77341_88001_48213`. Sostituisci entrambi gli ID con i valori del tuo account.

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments?loId=course:77341&loInstanceId=course:77341_88002&allowMultiEnrollment=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341_88002_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:30:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88002",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

La risposta ha la stessa forma di qualsiasi iscrizione. Un nuovo ID per un&#39;istanza diversa conferma la creazione di un&#39;iscrizione aggiuntiva. Un ID già in possesso indica che la richiesta ha restituito l&#39;iscrizione esistente per l&#39;istanza.

**Esempio di amministratore.** La risposta ha la stessa forma. L&#39;operazione di amministrazione richiede `allowMultiEnrollment=true` per creare la registrazione aggiuntiva.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?loId=course:77341&loInstanceId=course:77341_88002&allowMultiEnrollment=true
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Errori di iscrizione multipla

Questi errori di creazione utilizzano HTTP 400 e il titolo `Creation failed. Check inputs.`. Corrispondenza su `errorId` e `source.info`, perché il titolo è lo stesso per ogni errore di creazione.

| Condizione | `errorId` | `source.info` | Causa e cosa fare |
| --- | --- | --- | --- |
| Il corso non consente l’iscrizione multipla | `ERROR_CRS_DOESNT_SUPPORT_ME` | `Course doesn't support Multi enrollments` | L’Allievo ha un’iscrizione primaria in un’altra istanza e il corso consente una sola iscrizione. Questo controllo viene eseguito prima della lettura di `allowMultiEnrollment`, pertanto `true` non è utile. Utilizza `PATCH /enrollments` per cambiare istanza oppure chiedi all’Autore o all’Amministratore se il corso deve consentire l’iscrizione multipla. |
| La richiesta ha rinunciato a un’iscrizione aggiuntiva | `ERROR_LEARNER_ALREADY_ENROLLED` | `Learner is already enrolled into this instance` | Il corso consente l’iscrizione multipla, ma `allowMultiEnrollment` era `false`. L&#39;operazione di amministrazione utilizza `false` quando il parametro viene omesso. Inviare `allowMultiEnrollment=true` se è prevista un&#39;iscrizione aggiuntiva. Utilizzare `errorId` per riconoscere questo caso: il testo del messaggio indica &quot;questa istanza&quot;, anche se la registrazione esistente si trova in un&#39;altra istanza. |
| L&#39;iscrizione primaria non è attiva | `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE` | `Learner is already enrolled into another instance` | Il corso consente l’iscrizione multipla e la richiesta viene richiesta, ma l’iscrizione primaria è in attesa di approvazione o non è attiva. Un amministratore controlla lo stato dell’iscrizione primaria. |
| L’iscrizione aggiuntiva non sarebbe attiva immediatamente o un’altra regola di iscrizione non è riuscita | Non restituito | `Given (Course, Learning Path OR Certification) is not available for enrollment.` | Ad esempio, l&#39;istanza richiesta deve essere approvata o inserita in una lista d&#39;attesa. Un amministratore o un autore controlla il tipo di iscrizione, la capacità e le scadenze dell’istanza. |

Altre regole di iscrizione, ad esempio una finestra di iscrizione chiusa o una scadenza superata, utilizzano lo stesso titolo con i propri `errorId` e `source.info`.

```json
{
  "title": "Creation failed. Check inputs.",
  "errorId": "ERROR_CRS_DOESNT_SUPPORT_ME",
  "source": {
    "info": "Course doesn't support Multi enrollments"
  }
}
```

### Leggi iscrizioni aggiuntive

| Funzionamento | Iscrizione primaria | Iscrizione aggiuntiva |
| --- | --- | --- |
| Allievo `GET /enrollments` | Restituito | Restituito solo quando `includeMultiInstanceEnrollments=true` e `filter.loTypes` includono `course`. Il parametro non ha effetto quando viene specificato `ids`. |
| Allievo `GET /enrollments/{id}` | Restituito dal relativo ID | Restituito dal proprio ID |
| Relazione `enrollment` su un oggetto di apprendimento (Allievo) | Punti a esso | Non incluso |
| Amministratore `GET /users/{id}/enrollments` | Restituito | Non restituito |
| Amministratore `GET /users/{id}/enrollments/{enrollmentId}` | Restituito dal relativo ID | Restituito dal proprio ID |

### Passaggio, annullamento dell’iscrizione e altre operazioni

**Cambia istanza (`PATCH /enrollments`).** Un parametro sposta l’iscrizione **primaria** dell’Allievo. L’API utilizza l’istanza in `enrollmentId` solo per rifiutare una richiesta la cui destinazione è la stessa istanza, quindi chiede a Learning Manager di cambiare l’iscrizione principale dell’Allievo in tale corso. L&#39;istanza in `enrollmentId` non sceglie quale iscrizione spostare, pertanto l&#39;invio dell&#39;ID di un&#39;iscrizione aggiuntiva cambia l&#39;iscrizione primaria, non quella aggiuntiva. Utilizzare l&#39;ID dell&#39;iscrizione primaria come origine. Il riferimento API non dispone di alcuna operazione che sposta una registrazione aggiuntiva in un&#39;altra istanza.

**Annulla iscrizione (`DELETE /enrollments/{id}` e `DELETE /users/{id}/enrollments/{enrollmentId}`).** L’istanza nell’ID di iscrizione seleziona l’iscrizione da rimuovere.

- La rimozione di un&#39;iscrizione aggiuntiva rimuove solo tale iscrizione. L’iscrizione primaria e qualsiasi altra iscrizione aggiuntiva rimangono.
- La rimozione dell’iscrizione primaria mentre l’Allievo dispone di iscrizioni aggiuntive non lascia il corso senza un’iscrizione primaria: viene sostituita da un’iscrizione aggiuntiva. Dopo aver rimosso un’iscrizione primaria, elenca le iscrizioni dell’Allievo con `includeMultiInstanceEnrollments=true` e sostituisci l’ID principale e gli ID aggiuntivi archiviati.
- Le normali regole di annullamento dell’iscrizione si applicano all’iscrizione rimossa, ad esempio l’impostazione di annullamento dell’iscrizione dell’Allievo relativa al corso di formazione e la scadenza di annullamento dell’iscrizione dell’istanza.

**xAPI.** Quando un Allievo ha più di un’iscrizione a un corso, invia l’estensione `courseInstanceId` con ogni istruzione xAPI in modo che Learning Manager possa applicare i risultati del modulo all’istanza desiderata. La guida per sviluppatori xAPI descrive come viene scelta l’istanza.

### Approccio consigliato

1. Leggi il corso con `GET /learningObjects/{id}?include=instances`. Conferma che `multienrollmentEnabled` è `true` e scegli un&#39;istanza in cui l&#39;Allievo non ha alcuna iscrizione.
2. Elenca le iscrizioni dell’Allievo con `filter.loTypes=course&includeMultiInstanceEnrollments=true`. Verificare che l&#39;iscrizione primaria sia attiva e che non siano restituiti `loInstance` come istanza scelta.
3. Invia la richiesta di iscrizione. Non utilizzare un valore predefinito: impostare `allowMultiEnrollment` in modo esplicito su entrambe le operazioni.
4. Memorizza l’ID di iscrizione restituito con la relativa istanza. Confrontalo con gli ID già presenti prima di considerarlo nuovo.
5. Leggere ogni registrazione in base al proprio ID e confermare `state` e `loInstance`.
6. Dopo un cambiamento o un’annullamento dell’iscrizione principale, elenca nuovamente le iscrizioni e aggiorna ogni ID archiviato.

## Risoluzione degli errori

Utilizzare lo stato HTTP insieme ai campi di risposta effettivi. Non presumere una busta di errore o considerare ogni HTTP 200 come una risorsa completa. I nomi di diagnostica in questa guida identificano le categorie di errore e non promettono che ogni nome venga visualizzato in una proprietà `code`.

### Leggi la risposta

Gli errori possono contenere `title` e `source.info` di primo livello con `code`, `errorId` o `errors` facoltativi. Alcune risposte alle risorse contengono invece avvisi/errori relativi ai metadati. Le risposte gateway o trasporto possono essere vuote o non JSON. Mantenere lo stato e una risposta corretta per la diagnosi, senza presupporre che i campi mancanti non rappresentino alcun errore.

**Esempio ridotto di oggetto mancante; stato HTTP 400:**

```json
{
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {
    "info": "course:77341"
  }
}
```

**Esempio di limite di pagina ridotto; stato HTTP 400:**

```json
{
  "title": "Page limit exceeded",
  "source": {
    "info": "10"
  }
}
```

Questi esempi omettono intenzionalmente la diagnostica specifica della richiesta. Non condividere mai token di accesso, URL firmati, record personali o dettagli di diagnostica interna da un errore.

<a id="error-access"></a>

### Accesso e token

**Applicabile a:** HTTP 401, `UNAUTHORIZED_ACCESS` e errori di autorizzazione. Per un 403 restituito, seguire la stessa indagine sulle autorizzazioni.

1. **Sviluppatore:** confermare l&#39;host regionale e un&#39;intestazione `Authorization: Bearer <access-token>` correttamente. Utilizza un token valido per l’applicazione, l’account o l’utente a cui si riferisce. Non incollare mai il token in un messaggio di supporto.
2. **Sviluppatore:** confronta il metodo/percorso esatto con la tabella Allievo/Amministratore. Un token di amministrazione non viene accettato da ogni endpoint dell’Allievo e il selettore del ruolo non modifica le autorizzazioni del token.
3. **Amministratore dell’integrazione:** aprire **Applicazioni**, ispezionare le autorizzazioni di lettura/scrittura dell’Allievo/Amministratore dell’applicazione registrata e il contesto dell’account autorizzato e utilizzare il flusso di autorizzazione supportato per ottenere l’accesso richiesto.
4. **Amministratore:** confermare l&#39;account o l&#39;utente di destinazione previsto quando il token è valido ma l&#39;applicazione viene utilizzata nel contesto errato.
5. **Autore:** nessuna modifica del contenuto può riparare un token scaduto, un&#39;intestazione di supporto mancante, una concessione non corretta o un&#39;identità del token errata. Prima di tutto, correggi l’autorizzazione; verifica dell’accesso al contenuto solo dopo che l’autenticazione ha avuto esito positivo.

<a id="error-format"></a>

### Formato richiesta

**Applicabile a:** errori di input HTTP 400; `BAD_REQUEST`, `MISSING_PARAM`, `UNEXPECTED_PARAM`, `PARAM_NOT_AS_EXPECTED`, `INCORRECT_FIELD_KEY`, `INCORRECT_FIELD_VALUE`, `FIELD_TYPE_INCORRECT`, `DATA_OBJECT_MISSING`, diagnostica campo mancante/imprevista o titolo corpo non valido.

1. **Sviluppatore:** confrontare metodo/percorso, valori obbligatori e forma del corpo con il campione finale. I valori delle matrici di query e GET sono separati da virgole; le matrici JSON sono matrici effettive. Mantenere piatte le chiavi del corpo della query punteggiate letterali.
2. **Sviluppatore:** ottieni ID dalla Sezione 6, conservane il tipo, il prefisso o le maiuscole/minuscole e codifica ogni valore di percorso/query. Non scambiare un LO, un&#39;istanza, un&#39;iscrizione, un modulo, una risorsa contenuto o un ID livello.
3. **Sviluppatore:** per i corpi JSON:API-style, mantieni `data.type` corretto e rendi l&#39;ID del corpo uguale all&#39;ID del percorso. Per le mappe flat rating o `enroll`, non aggiungere un wrapper JSON:API.
4. **Sviluppatore:** utilizza i valori consentiti elencati e i tipi JSON appropriati. Evitare valori nulli o omessi se l’azione richiede un valore esplicito, ad esempio un URL di invio o una valutazione.
5. **Amministratore/Autore:** nessuna impostazione dell&#39;interfaccia utente corregge il formato JSON non valido, la sintassi di query non supportata o un intervallo numerico errato. Chiedi loro di controllare i valori configurati solo quando la richiesta utilizza un valore correttamente formato che deve esistere nell’account, ad esempio un catalogo, una città, un tag o un autore.
6. Correggere l&#39;input prima di riprovare. Non inviare ripetutamente la stessa richiesta 400.

<a id="error-include"></a>

### Includi e paging

**Applicabile a:** `MODEL_PATH_DOESNT_EXIST` (percorso modello non esistente), `TOO_LONG_MODEL_PATH` (percorso modello troppo lungo), `PAGE_LIMIT_OVER_MAX` (limite pagina superato), percorso inaccessibile `BAD_REQUEST`, diagnostica di ordinamento/paging non valida.

1. **Sviluppatore:** confermare l&#39;operazione e il ruolo publish include. Iniziare con una chiamata pulita, quindi una relazione di primo livello dal relativo modello.
2. **Sviluppatore:** utilizza solo i nomi delle relazioni. Rimuovere `data`, `included`, `attributes` e i nomi di attributi dai percorsi di inclusione; mantenere ogni percorso punteggiato entro sette segmenti.
3. **Sviluppatore:** utilizza la dimensione pagina 10 per gli elenchi espansi e il paging in conflitto. Un elenco di 100 record senza inclusione non consente l&#39;utilizzo di 100 con inclusione o 100 ID espliciti.
4. **Sviluppatore:** richiedi percorsi modulo/contenuto da LO o dettagli istanza anziché elenco/query LO. Mantenere invariato il corpo della richiesta, i filtri, l&#39;ordinamento e l&#39;inclusione mentre si continua con una sequenza di cursori.
5. **Sviluppatore:** utilizza solo i token di ordinamento pubblicati del ruolo. Per l’ordinamento in scadenza/data di iscrizione per gli Allievi, specifica il sottoinsieme richiesto per lo stato degli Allievi. Non utilizzare l&#39;amministratore `dueDate` come ordine reale.
6. **Amministratore/Autore:** controlla la configurazione di istanza/modulo/badge/abilità solo quando un percorso valido non contiene dati correlati. Le modifiche dell’interfaccia utente non correggono un tracciato errato o troppo profondo o una dimensione di pagina eccessiva.

### Visibilità della risorsa mancante o utente non corrispondente

**Si applica a:** `OBJECT_DOESNT_EXIST`, `USER_MISMATCH`, una risorsa mancante/inutilizzabile o un elenco riuscito che omette un record previsto.

1. **Sviluppatore:** individua nuovamente l&#39;elemento nello stesso account, area geografica o ruolo. Per le operazioni autonome, utilizza gli ID restituiti per l’Allievo che ha effettuato l’accesso. Per i percorsi di amministratore, ottenere l&#39;iscrizione dall&#39;elenco dell&#39;utente di destinazione selezionato e mantenere coerente il proprietario del percorso.
2. **Sviluppatore:** ispeziona continuazione e filtri. Una prima pagina del solo corso non è una cronologia completa dell’Allievo e la ricerca con ID diretto non è una ricerca tra account senza restrizioni.
3. **Amministratore:** controlla l’account o il gruppo dell’Allievo, il catalogo abilitato, il contenuto o la condivisione del catalogo e l’assegnazione dell’istanza selezionata.
4. **Autore/Amministratore:** controllare la pubblicazione/il ciclo di vita, le istanze ritirate/sostituite e la relazione padre/figlio prevista.
5. Non dedurre l’eliminazione globale dall’invisibilità o omissione dell’Allievo. Gli oggetti mancanti/invisibili spesso utilizzano HTTP 400; alcuni flussi di lavoro restituiscono dati vuoti o parziali. Mantieni un risultato non risolto distinto da una relazione vuota confermata.

### Creazione o aggiornamento dell’iscrizione

**Applicabile a:** `PAYLOAD_NOT_APPLICABLE`, `INVALID_PAYLOAD`, `CREATION_FAILED`, diagnostica di aggiornamento non supportata, errori di dipendenza per corso o un errore specifico dei criteri di registrazione.

1. **Sviluppatore:** scegli il percorso e la famiglia del corpo corretti: iscrizione solo query dell’Allievo, mappa `enroll` programma flessibile, cambio corso, invio prova o PATCH data di accesso amministratore.
2. **Sviluppatore:** ispezionare l&#39;iscrizione corrente e gli eventuali corsi restituiti per corso `errors` prima di un&#39;altra scrittura. Un’iscrizione a un corso esistente restituita non è la prova di una nuova assegnazione.
3. **Amministratore:** esamina il tipo di iscrizione, lo stato di approvazione/attesa, il pubblico degli Allievi, le postazioni, le scadenze e l’istanza selezionata.
4. **Autore/Amministratore:** verifica la pubblicazione, i prerequisiti, i curriculum/le mappature flessibili del programma, le impostazioni per il cambio di istanza del corso e la configurazione adattiva, a seconda dei casi.
5. Per un errore del programma flessibile HTTP 424 segnalato, risolvere ogni corso interessato e l&#39;iscrizione al programma. Non assumere un comportamento &quot;tutto o niente&quot; o ripetere ciecamente ogni assegnazione.
6. **Sviluppatore:** dopo la correzione, leggi l&#39;ID di iscrizione, lo stato e il collegamento LO/istanza risultanti. Non utilizzare un&#39;intera risposta come payload scrivibile.

### Iscrizione multipla

**Si applica a:** `CREATION_FAILED` con `errorId` `ERROR_CRS_DOESNT_SUPPORT_ME`, `ERROR_LEARNER_ALREADY_ENROLLED` o `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE`; una richiesta di iscrizione che restituisce un&#39;iscrizione non prevista; un&#39;iscrizione aggiuntiva mancante dall&#39;elenco predefinito.

1. **Sviluppatore:** ha letto prima `errorId` e `source.info`. Il titolo è lo stesso per ogni errore di creazione. I casi sono elencati in [Errori di iscrizione multipla](#multi-enrollment-errors).
2. **Sviluppatore:** elenca le iscrizioni dell’Allievo al corso con `includeMultiInstanceEnrollments=true` e confronta `loInstance` restituito con l’istanza richiesta. Un ID restituito e già in possesso indica che l’Allievo era già iscritto all’istanza e non è stata creata alcuna nuova iscrizione.
3. **Amministratore/Autore:** controllare l’impostazione **Iscrizione multipla** del corso, l’impostazione dell’account e lo stato dell’iscrizione primaria dell’Allievo. Un&#39;iscrizione primaria in attesa di approvazione blocca un&#39;iscrizione aggiuntiva.
4. **Sviluppatore:** non riprovare con un valore `allowMultiEnrollment` diverso a meno che non sia prevista un&#39;iscrizione aggiuntiva. Utilizzare `PATCH /enrollments` solo per spostare l&#39;iscrizione primaria.
5. Se manca un&#39;iscrizione aggiuntiva da `GET /enrollments`, aggiungi `includeMultiInstanceEnrollments=true` (con `filter.loTypes` incluso `course`) o leggerla con il proprio ID di iscrizione. L&#39;elenco degli amministratori non restituisce ulteriori iscrizioni.

### Annullamento iscrizione

**Applicabile a:** `DELETION_FAILED`, errori di criteri di annullamento iscrizione/scadenza, proprietario errato o restrizione dello strumento di correzione dell&#39;amministratore.

1. **Sviluppatore:** confermare l’Allievo/iscrizione di destinazione e leggerne lo stato effettivo e l’istanza selezionata prima di DELETE.
2. **Amministratore/Autore:** verifica l’autorizzazione di annullamento dell’iscrizione dell’Allievo e la scadenza dell’istanza. Gli stati di formazione completati/scaduti/rifiutati/in scadenza dell’Allievo non sono candidati ordinari per l’annullamento dell’iscrizione.
3. **Amministratore:** utilizza solo un flusso di lavoro di rimozione amministratore supportato approvato quando la rimozione dell&#39;Allievo viene negata. Questa famiglia rifiuta l’annullamento dell’iscrizione come risorsa formativa dell’amministratore.
4. **Sviluppatore:** dopo un timeout, leggere/elencare la destinazione prima di ripetere DELETE. I corpi vuoti riusciti sono normali; non trasformare un corpo vuoto in un errore failed-JSON.

### Feedback e valutazione

1. **Sviluppatore:** distingue il feedback L1 dalla valutazione a stelle. Il feedback utilizza le domande e il punteggio del modulo corrente; la valutazione utilizza un numero intero `rating` da 1 a 5.
2. **Sviluppatore:** confermare che l’Allievo è il proprietario dell’iscrizione. L’invio L1 richiede lo stato Completato/Passato applicabile; la valutazione non è limitata all’apprendimento completato solo da questa API.
3. **Amministratore:** per errori L1, esamina il modulo assegnato all’istanza esatta, lo stato abilitato e le impostazioni applicabili del programma/corso in **Moduli di feedback/Feedback Allievo** o nell’interfaccia utente esistente di **Impostazioni > Feedback**.
4. **Amministratore:** per la valutazione della presentazione, esamina l’impostazione di valutazione a stelle, non la configurazione del feedback L1.
5. **Sviluppatore:** recupera il modulo corrente e utilizza tipi/ID domande reali. Non modificare un contrassegno obbligatorio per eludere il modulo configurato. Se il feedback può essere già memorizzato, conferma il record prima di ripeterlo.
6. Correggere localmente il formato JSON/tipi non valido. Nessuna modifica dell’interfaccia utente per Autori corregge una valutazione frazionaria, un wrapper del corpo errato o un token di connessione non valido.

### Prova di attività o certificazione

1. **Sviluppatore:** confermare l&#39;azione: l&#39;attività utilizza il modulo `submissionUrl`; la certificazione esterna utilizza la registrazione `url`. Entrambi collegano un riferimento a un file invece di caricare byte.
2. **Sviluppatore:** ottiene l&#39;ID modulo/iscrizione tramite la catena di individuazione supportata e utilizza l&#39;URL del flusso di lavoro di caricamento supportato. Corrispondenza degli ID di corpo e percorso.
3. **Autore:** per un&#39;attività, controllare la configurazione di modulo/sessione abilitata per l&#39;invio e l&#39;ora di inizio. **L’Amministratore** controlla l’iscrizione dell’Allievo all’istanza selezionata.
4. **Amministratore:** per la prova, controlla l’emittente della certificazione esterna, l’iscrizione dell’Allievo, lo stato di prova/revisione corrente e i criteri relativi alla data di completamento. Non sostituire una prova inviata semplicemente inviando un altro URL.
5. **Sviluppatore:** utilizza un&#39;estensione di prova supportata e una data valida quando viene fornita. Un URL di prova mancante può lasciare invariati i dati e un URL con eco non è una prova di approvazione. Leggere di nuovo il record.

### Aggiornamento di completamento adattivo

1. **Sviluppatore:** verifica il tipo di corso o programma di apprendimento, la coppia LO/istanza restituita e l’iscrizione corrente dell’Allievo. Utilizzare questa mutazione solo intenzionalmente.
2. **Amministratore/Autore:** confermare i contenuti adattivi e la configurazione di apprendimento obbligatorio applicabile; i contenuti ordinari non sono sostitutivi.
3. Per `ERROR_NOT_ENROLLED`, confermare l&#39;assegnazione effettiva. Per `ERROR_NOT_COMPLETED`, analizza lo stato corrente completato. Per `ERROR_NOT_ELIGIBLE_FOR_ROLLBACK`, interrompi i tentativi e analizza i requisiti di completamento applicabili con l&#39;amministratore/autore.
4. **Sviluppatore:** ha letto il titolo e le informazioni della risposta pubblica `errorId`, anziché attendersi il nome upstream in `code`. Queste categorie di errori pubblici utilizzano HTTP 400.
5. Dopo l’esito positivo, rileggi l’iscrizione o l’avanzamento e aggiorna la visualizzazione dell’Allievo. Non trattare 200 vuoti come un nuovo premio completato o una lettura innocua.

### Risultati in lista d&#39;attesa o capacità

1. **Sviluppatore:** distingue una posizione numerica in lista d&#39;attesa da un conteggio o una prenotazione di riepilogo. `-1` può essere una ricerca non conclusiva/non riuscita, anche con HTTP 200.
2. **Sviluppatore:** conferma l’iscrizione corrente dell’Allievo e l’istanza selezionata.
3. **Amministratore:** esamina le visualizzazioni **In lista d’attesa** e **Per gli Allievi**, lo stato di attesa degli Allievi e le impostazioni relative a posizione/lista d’attesa degli allievi.
4. Mantieni i dati di posizione/capacità non disponibili distinti da zero o nessun conflitto. Da rileggere prima di una decisione di iscrizione; la lettura non riserva un posto.

### Limitazione e guasti temporanei

1. **Sviluppatore:** ha letto lo stato HTTP e `Retry-After` quando specificato. Ritmo in base alle unità pubblicate dell&#39;endpoint; 500 rph all&#39;ora, non al minuto.
2. Riduci la concorrenza, i tentativi di lettura associati e utilizza ritardi crescenti con variazione. Non Trasforma una lettura non riuscita in un elenco vuoto.
3. Prima di ritentare una modifica dopo un timeout o un errore temporaneo, controllare se la modifica è già stata apportata.
4. **Amministratore dell&#39;integrazione:** confermare i requisiti di accesso operativi e dell&#39;applicazione. **L&#39;amministratore** conferma il contesto dell&#39;account se il problema è specifico dell&#39;account; una modifica del contenuto dell&#39;autore non è un rimedio per la limitazione.
5. Contattare il supporto di Adobe con il metodo/percorso, lo stato, gli ID rilevanti e le informazioni sull&#39;errore utilizzati quando una richiesta correttamente continua a generare errori. Non includere token, URL firmati o record di risposte personali.

## Note importanti sull’utilizzo

### Scelte di integrazione consigliate

- **Inizia con dimensioni pagina 10.** Genera solo un elenco di esclusione supportato quando necessario; mantieni distinti i limiti dei batch di ID e l&#39;eccezione separata dell&#39;anteprima.
- **Individua una volta, espandi deliberatamente.** Usa i dati degli elenchi per le viste elenco e un dettaglio LO selezionato per moduli, contenuti e relazioni di abilità. Evitare una richiesta di dettagli per scheda elenco quando un elenco/inclusione appropriato fornisce i dati necessari.
- **Mantenere un Registro di sistema di identificatore tipizzato.** Conto/area di archiviazione, tipo di risorsa e ID restituito insieme. L&#39;istanza di una registrazione non deve essere sostituita da un&#39;istanza predefinita LO e un ID di risorsa contenuto non è un ID modulo.
- **Separazione dei flussi di lavoro Allievo e Amministratore.** Non inoltrare ID utente arbitrari con un token di amministrazione né considerare l’amministratore come un test di visibilità degli allievi.
- **Utilizzare un numero minimo di corpi di scrittura.** Copiare l&#39;esempio di richiesta dell&#39;endpoint, non il modello di risorse completo. I campi scrivibili differiscono per azione anche quando il modello di risposta è lo stesso.
- **Mantieni ID di registrazione aggiornati.** Un cambio di corso può restituire un nuovo ID di iscrizione di destinazione. Utilizzalo per le successive richieste di valutazione, feedback e dettagli.
- **Separare le iscrizioni principali da quelle aggiuntive.** Memorizza ogni ID di registrazione con la relativa istanza. Uno switch sposta l’iscrizione primaria e l’annullamento dell’iscrizione primaria può promuovere un’iscrizione aggiuntiva. Elenca nuovamente le iscrizioni dopo una delle azioni. Vedere [Iscrizione multipla](#multi-enrollment).
- **Modifiche di lettura.** Le risposte 200/201/204 vuote sono moduli di conferma validi; verificare lo stato tramite il follow-up supportato anziché analizzare un corpo inesistente o assumere una nuova assegnazione.
- **Distinguere gli errori dai risultati vuoti.** Un valore di appartenenza falso, un elenco di consigli vuoto, un record di anteprima omesso, un&#39;inclusione non risolta e una richiesta non riuscita hanno significati diversi.
- **Rispettare la configurazione reale.** Visibilità, idoneità all’iscrizione, prerequisiti, postazioni, accesso a pagamento, orario delle sessioni, autorizzazione all’invio e completamento sono decisioni separate.
- **Considera l&#39;aggiornamento del completamento adattivo come una mutazione.** Può cambiare il completamento/avanzamento. Non eseguirlo mai in una pianificazione di polling solo per aggiornare uno schermo.
- **Utilizza nuove scansioni per la sincronizzazione.** I cursori restituiti non sono checkpoint durevoli. Deduplicazione per tipo/ID, conservazione del contesto della richiesta in una scansione e avvio di una nuova sequenza per l&#39;esecuzione successiva.
- **Riduci a icona i dati personali e gli URL.** I record di Allievi/badge/invio correlati possono essere sensibili e gli URL di avvio/download possono includere l’autorizzazione. Mantieni i token e l’accesso amministrativo sul lato affidabile dell’applicazione.

### Interpretare attentamente i campi comuni

| Campo o relazione | Interpretazione corretta |
| --- | --- |
| localizedMetadata[].name | Nome LO localizzato; non un attributo nome radice o corrispondenza garantita nella prima lingua |
| enrollment | Iscrizione primaria dell’Allievo in un LO; non tutte le iscrizioni multiple o un elenco di amministratori |
| istanze | ID istanza correlati disponibili; non conferma dell’iscrizione Allievo corrente |
| isBookmarked | Stato del segnalibro LO personale quando restituito; non iscrizione o segnalibro per argomenti del lettore |
| lastAccessDate | Data di fine per l’accesso al contenuto del corso nel PATCH di amministrazione; non ultima attività |
| hasPassed e completed/dateCompleted | Campi di completamento/passaggio distinti; esaminare la risorsa effettiva e i criteri configurati |
| feedback | Classificazione individuale o struttura di valutazione LO a seconda del modello; non punteggio L1 |
| url | Riferimento della prova di certificazione esterna su un’iscrizione; non un campo di lancio generale del corso |
| submissionUrl | Riferimento per l&#39;invio del modulo attività; non approvazione o byte caricati |
| distintivo rispetto a learnerBadge | Definizione configurata rispetto a un record UserBadge acquisito |
| cataloghi | attributo LO; non una relazione denominata catalogs da includere |
| prequisiteConstraints | Ortografia pubblica esatta; non rinominare in modalità invisibile la chiave API |

### Separa la conferma dalla modifica

Memorizza l’azione e la destinazione desiderate prima di inviarla. Successivamente, utilizzare un elenco/GET autorizzato per leggere lo stato effettivo della risorsa. Ciò è particolarmente importante quando la scrittura restituisce un&#39;iscrizione esistente, un corpo vuoto, un valore di invio ripetuto o i risultati per corso. Non eseguire un nuovo tentativo di scrittura cieco nel meccanismo di conferma.

## Creare flussi di lavoro comuni

### Individuazione dell’Allievo e pagina dei dettagli

1. Ottieni ID catalogo visibili agli Allievi tramite `GET /catalogs` se l’esperienza ha un ambito catalogo.
2. Utilizza `GET /learningObjects` o la query di sola lettura POST con tipi di LO, filtri, dimensioni di pagina e ordinamento intenzionali.
3. Leggi i campi di visualizzazione da `data[].attributes.localizedMetadata`. Mantieni ogni LO ID pubblico e il relativo `loType`.
4. Aprire un LO selezionato utilizzando `GET /learningObjects/{id}` senza includere, quindi aggiungere `instances`, `skills.skillLevel.skill` e altre relazioni necessarie.
5. Per i moduli/contenuti, utilizzare il dettaglio LO `instances.loResources.resources` o il dettaglio istanza `loResources.resources`. Risolvi ogni collegamento per tipo e ID.
6. Visualizzazione di iscrizione/capacità/accesso a pagamento come decisioni separate, non conseguenze del discovery.

### Programma di apprendimento e istanze dei componenti

1. Individuare il programma con `filter.loTypes=learningProgram`; includere programmi avanzati deliberatamente quando necessario.
2. Leggere le relazioni di istanza e `subLOs` del programma. Utilizza gli ID corso effettivamente restituiti e i mapping di `subLoInstances` applicabili anziché l’istanza predefinita prevista di ciascun corso.
3. Prima di offrire una scelta di sessione, leggi il corso o l’istanza selezionati.
4. Per una selezione flessibile del programma, utilizza il flusso di iscrizione/aggiornamento degli Allievi con una mappa `enroll` piatta e gli ID delle istanze del corso effettivamente selezionati.
5. Dopo la scrittura, ispeziona il programma e le iscrizioni al corso interessate e qualsiasi risultato per corso. Conferma curriculum/mappature con Amministratore/Autore quando una selezione non riesce.

### Iscrizione autonoma e avanzamento

1. Scopri l’LO e le istanze per l’Allievo corrente; leggi le iscrizioni esistenti con il tipo di LO corretto.
2. Verifica il tipo di iscrizione configurato, la durata/capacità dell’istanza, i prerequisiti e l’accesso a pagamento/adattivo applicabile.
3. Iscrizione Allievo POST con `loId` e `loInstanceId`; nessun corpo per il corso ordinario/la certificazione/l’iscrizione come risorsa formativa.
4. Archivia l’ID di iscrizione restituito e verificane lo stato. L’attesa o l’approvazione non è un’iscrizione attiva immediata.
5. Recupera l&#39;iscrizione con `include=loInstance,loResourceGrades.loResource` quando sono necessari i risultati del modulo.
6. Corrispondenza dell&#39;avanzamento al contesto di modulo/risorsa restituito; non derivarlo da un badge o da un segnalibro configurato.

### Cambiare un’istanza di corso

1. Leggi l’iscrizione corrente al corso per Allievi e le istanze del corso disponibili.
2. Conferma la configurazione del cambio di istanza con Autore/Amministratore e scegli un’altra istanza non ritirata dello stesso corso.
3. PATCH `/enrollments?enrollmentId=...` che utilizza esattamente un mapping di corso a istanza di destinazione.
4. Salva l’ID di registrazione della destinazione restituito e rileggilo per confermare il collegamento e l’avanzamento dell’istanza.
5. Non simulare il passaggio eliminando e ricreando l’iscrizione.

### Iscrizione di un Allievo in una seconda istanza di un corso

1. Leggi il corso con `GET /learningObjects/{id}?include=instances`. Conferma che `multienrollmentEnabled` è `true` e scegli un&#39;istanza in cui l&#39;Allievo non ha alcuna iscrizione.
2. Elenca le iscrizioni dell’Allievo con `filter.loTypes=course&includeMultiInstanceEnrollments=true`. Verificare che l&#39;iscrizione primaria sia attiva e che non siano restituiti `loInstance` come istanza scelta.
3. Invia esplicitamente la richiesta di iscrizione con `allowMultiEnrollment` impostato: Allievo `POST /enrollments` o Amministratore `POST /users/{id}/enrollments` con `allowMultiEnrollment=true`.
4. Memorizza l’ID di iscrizione restituito con la relativa istanza. Un ID restituito e già in possesso indica che l’Allievo era già iscritto all’istanza.
5. Leggere l&#39;iscrizione primaria e l&#39;iscrizione aggiuntiva in base ai propri ID e confermare ogni `loInstance`.
6. Utilizzare `PATCH /enrollments` solo per spostare l&#39;iscrizione primaria. Dopo un cambiamento o un’annullamento dell’iscrizione principale, elenca nuovamente le iscrizioni e aggiorna gli ID archiviati.

### Invio di un&#39;attività o di una prova esterna

1. Decidere se l&#39;azione è destinata a un modulo o a una registrazione di certificazione esterna.
2. Ottieni gli ID modulo dai dettagli LO/istanza o gli ID di iscrizione a certificazioni esterne dall’individuazione delle iscrizioni degli allievi.
3. Completa il flusso di lavoro di caricamento supportato e utilizza il riferimento al file restituito.
4. PATCH l&#39;attività con `submissionUrl` o la registrazione di prova con `url`, mantenendo il tipo di risorsa e l&#39;ID corpo/percorso corrispondenti corretti.
5. Leggete di nuovo la destinazione. L&#39;invio non è un&#39;approvazione, uno stato di superamento o il completamento della certificazione.
6. L’Autore controlla la configurazione di attività/sessione; l’Amministratore controlla l’assegnazione dell’Allievo o la certificazione/verifica dei criteri di revisione. Nessuna modifica dell’interfaccia utente corregge un errore JSON non valido o un errore di token.

### Raccogli feedback e valutazione A

1. Leggi l’iscrizione corrente dell’Allievo e identifica l’istanza corretta del corso/programma.
2. Recupera il modulo L1 di quell’istanza dopo aver confermato lo stato di completamento/passaggio applicabile e la disponibilità del feedback.
3. Genera le risposte dai tipi/ID delle domande restituiti e dalle impostazioni supportate. Invia il JSON di feedback all’endpoint del feedback di iscrizione.
4. Gestisci 204 vuoto senza richiedere una risorsa. Utilizza la visualizzazione o il report dei feedback degli amministratori per confermare le risposte memorizzate quando necessario.
5. Considera la valutazione a stelle separatamente: un’iscrizione a un corso o a un programma valido può inviare una valutazione intera piatta da 1 a 5. Leggete separatamente le informazioni relative alle valutazioni individuali e agli aggregati degli oggetti di apprendimento.

### Gestione delle iscrizioni degli amministratori

1. Individua l’utente di destinazione autorizzato, l’LO e l’istanza prevista tramite letture dell’amministratore.
2. Elenca le iscrizioni dell&#39;utente con tipi di LO e continuazione intenzionali prima di assegnarne un altro.
3. POST l’assegnazione di sola query con una scelta esplicita di iscrizione multipla al corso e nessun corpo JSON.
4. Leggere l&#39;iscrizione restituita con lo stesso utente di destinazione e confermare lo stato e l&#39;istanza.
5. Una volta approvato, il corso può essere approvato solo con `lastAccessDate` per la data di fine dell’accesso; non includere campi di stato o di avanzamento arbitrari.
6. Per la rimozione approvata, assegna i DELETE al corso/programma/certificazione supportato e analizza il risultato mediante la vista letture/Amministratore Allievi. Non inviare una destinazione risorsa formativa amministratore.

### Aggiorna completamento adattivo idoneo

1. Utilizza le letture LO/istanza e iscrizione degli Allievi per identificare il contenuto adattivo previsto e l’iscrizione completata.
2. Conferma la configurazione applicabile con Amministratore/Autore. L’ammissibilità viene verificata dall’azione; il solo completamento non garantisce il successo.
3. Chiedi all’Allievo di confermare l’azione di modifica dell’avanzamento, quindi POST `refreshCompletion` senza corpo.
4. Gestire 200 iscrizioni/progressi vuote e rileggere, incluso l’apprendimento correlato interessato, in base alle esigenze.
5. Non eseguire questa operazione come aggiornamento in lettura, comando di completamento generico o ciclo di tentativi automatico dopo una negazione di idoneità.

### Inventario autorizzato periodico

1. Avvia una nuova sequenza di LO-list per ogni esecuzione con il ruolo desiderato e i tipi di LO espliciti.
2. I filtri, l’ordinamento, le dimensioni della pagina e l’inclusione rimangono invariati all’interno della sequenza. Per una query POST, mantenere il corpo in ogni pagina.
3. Segui la continuazione, rifiuta i loop di cursori ripetuti e quadra i record per account/tipo/ID.
4. Mantieni distinte le pagine con errori, le pagine con errori vuote e le risorse omesse/invisibili. Non convertire gli errori in modalità invisibile in eliminazioni.
5. Non memorizzare un cursore di fine come checkpoint di esecuzione successiva durevole o attestare che i filtri per la data di creazione forniscono un feed di modifica/eliminazione completo.

## Preparazione per l&#39;avvio

Utilizza questi controlli con il tuo account di test e la configurazione prima di connettere i dati di apprendimento della produzione. Verificare separatamente i contesti di Allievo e Amministratore.

| Verifica | Proprietario | Preparazione o conferma prevista |
| --- | --- | --- |
| Area geografica e privilegio minimo | Amministratore/Sviluppatore dell’integrazione | Applicazione registrata, concessione OAuth corretta e host regionale assegnato; nessun segreto nei registri visibili dal client |
| Pubblico e contenuto | Amministratore/Autore | Contenuto pubblicato, catalogo abilitato/condiviso, gruppo di Allievi corretto e istanza prevista |
| Gestione degli Identificatori | Sviluppatore | Gli ID provengono dalla tabella di individuazione; gli ID corpo/percorso corrispondono; gli ID istanza/registrazione di origine e di destinazione rimangono distinti |
| Filtri predefiniti | Sviluppatore | Testare esplicitamente l’impostazione predefinita del solo corso e i tipi di LO/l’opzione avanzata del programma previsti |
| Paginazione | Sviluppatore | Completa più pagine con contesto di richiesta invariato; mantieni corpi POST; interrompi cursori ripetuti; avvia ogni scansione successiva |
| Limiti e include | Sviluppatore | Pagina iniziale10; test di un&#39;inclusione di primo livello/estesa valida; gestione di batch/percorsi di dimensioni eccessive senza fallback automatico |
| Differenze tra Allievo e Amministratore | Sviluppatore/Amministratore dell’integrazione | I percorsi dei ruoli non supportati non vengono utilizzati; la risposta dell’amministratore non implica l’accesso degli allievi o l’iscrizione personale |
| Esiti dell’iscrizione | Amministratore/Sviluppatore | I risultati esistenti, registrati, in attesa/approvazione e selezionati dell&#39;istanza vengono gestiti tramite lo stato restituito effettivo |
| Passaggio istanza | Autore/Amministratore/Sviluppatore | Configurazione del corso supportata, destinazione valida diversa, ID di iscrizione di destinazione restituito mantenuto, avanzamento controllato |
| Iscrizioni multiple | Autore/Amministratore/Sviluppatore | Impostazioni per più iscrizioni al corso e all’account, ID archiviati separati per le iscrizioni principale e aggiuntiva e creazione testata, cambio e annullamento dell’iscrizione per un Allievo che detiene due iscrizioni |
| Invio attività | Autore/Amministratore/Sviluppatore | Correggere modulo/sessione, iscrizione propria, autorizzazione all’invio, riferimento a file caricati supportato e lettura di follow-up |
| Prova esterna | Amministratore/Sviluppatore | Emittente esterno, iscrizione corretta degli allievi, criteri di data/stato di revisione consentiti, URL di prova riletto senza presupporre l’approvazione |
| Feedback e valutazione | Amministratore/Sviluppatore | Modulo istanza corrente, completamento/passaggio per feedback, forma risposta corretta e richiesta di valutazione a stelle piatta separata |
| Svuota completata | Sviluppatore | Bookmark201, feedback204, activity/refresh200 e annullamento dell’iscrizione dei corpi vuoti non attivano gli errori del parser JSON |
| Aggiornamento di completamento adattivo | Amministratore/Autore/Sviluppatore | Contenuto adattivo e flusso di lavoro di idoneità previsto; conferma deliberata; rilettura dell’avanzamento modificato |
| Diagnostica e tentativi | Sviluppatore | Stato HTTP più campi di errore effettivi, avvisi sui metadati, limitazione dei ritardi e assenza di tentativi di scrittura alla cieca |
| Privacy | Amministratore dell’integrazione/Amministratore/Sviluppatore | Raccolta/condivisione di dati approvata e token igienizzati, URL firmati, record di utenti, invii e feedback |

### Prima di una modifica della produzione

1. Identifica l’Allievo, il corso di formazione, l’istanza e l’azione esatta, compresa qualsiasi data di accesso al contenuto o istanza target selezionata.
2. Confermare l&#39;approvazione aziendale e il record corrente tramite il GET o l&#39;elenco del ruolo appropriato.
3. Invia una sola volta i campi del corpo o della query supportati dell&#39;endpoint.
4. Leggi l’esito e registra lo stato o l’ID effettivo risultante.
5. Interrompere e analizzare una richiesta non valida, una negazione di idoneità o un risultato dipendente parziale; non ampliare le autorizzazioni o modificare la configurazione del contenuto semplicemente per fare in modo che una richiesta non riuscita abbia esito positivo.

## Domande frequenti

**Un token di amministrazione può chiamare ogni operazione dell’Allievo?**
N. L&#39;accesso come amministratore non è un superset. Utilizza la tabella di disponibilità per il metodo/percorso esatto e la concessione OAuth corretta. Il selettore del ruolo di riferimento API non modifica un token.

**Questa famiglia crea o modifica le definizioni del corso?**
Non fornisce un’interfaccia CRUD generale per l’authoring di LO. `POST /learningObjects/query` è una lettura e le scritture di iscrizione/invio/feedback hanno scopi specifici. Utilizzo di flussi di lavoro di authoring/prodotto supportati per la configurazione dei contenuti.

**Perché i percorsi di apprendimento non sono presenti nel mio primo elenco?**
Per impostazione predefinita, l&#39;elenco LO e la query sono `course`. Richiedi `learningProgram` in modo esplicito e imposta `filter.ignoreEnhancedLP=false` quando sono necessari programmi avanzati. Le regole relative al pubblico e alla pubblicazione sono ancora in vigore.

**Dov&#39;è il nome dell&#39;LO?**
Leggi `attributes.localizedMetadata[].name` per le impostazioni locali desiderate. Non è un campo LO `attributes.name` semplice e l’ordinamento delle impostazioni internazionali non garantisce che la prima voce corrisponda alla lingua dell’Allievo.

**Come è possibile ottenere un modulo di istanza del corso o un ID di iscrizione?**
Utilizzare la tabella di identificatore riportata nella sezione 6. Il dettaglio LO con `include=instances` fornisce istanze; aggiungi `instances.loResources` per i moduli. L’iscrizione degli Allievi o degli Amministratori elenca gli ID di iscrizione fornitura. Non dividere o costruire gli ID.

**Perché l&#39;inclusione non restituisce un oggetto completo?**
Verificare che l&#39;operazione o il ruolo supporti l&#39;inclusione, che il percorso utilizzi le relazioni e che ogni concatenamento corrisponda sia al tipo che all&#39;ID. Il concatenamento mancante o i dati inclusi non risolti non dimostrano automaticamente l&#39;assenza di oggetti. La visibilità e la configurazione dell&#39;account sono ancora valide.

**È possibile utilizzare l&#39;elenco degli oggetti di apprendimento per espandere ogni modulo?**
Utilizza richieste di dettaglio/istanza per `loResources` percorsi. Iniziare dall&#39;LO scelto ed espandere `instances.loResources.resources` anziché basarsi sui percorsi dei moduli con restrizioni in list/query.

**L&#39;iscrizione è garantita da un&#39;iscrizione effettiva o da un risultato consigliato?**
N. L’iscrizione al catalogo, la visibilità, l’idoneità, la capacità, i prerequisiti, l’accesso a pagamento e l’iscrizione effettiva sono elementi separati. Una lettura non riserva un posto né completa l’apprendimento.

**Quale PATCH commuta le istanze?**
Utilizza `PATCH /enrollments?enrollmentId=...` con una mappa `enroll` piatta per il flusso di lavoro del corso o del programma flessibile supportato. `PATCH /enrollments/{id}` è una prova di certificazione esterna. Il PATCH di iscrizione dell’Amministratore modifica solo la data di fine per l’accesso al contenuto del corso.

**Come si iscrive un Allievo a una seconda istanza dello stesso corso?**
Invia la stessa richiesta di registrazione con l&#39;ID dell&#39;altra istanza. Il corso e l’account devono consentire l’iscrizione multipla e l’iscrizione principale dell’Allievo deve essere attiva. L&#39;operazione dell&#39;Allievo crea l&#39;iscrizione aggiuntiva per impostazione predefinita; l&#39;operazione dell&#39;Amministratore richiede `allowMultiEnrollment=true`. Vedere [Iscrizione multipla](#multi-enrollment).

**Perché la richiesta di registrazione ha restituito un&#39;iscrizione ma non sono state visualizzate nuove informazioni?**
Se l’Allievo ha già un’iscrizione nell’istanza richiesta (primaria o aggiuntiva, in qualsiasi stato), l’API restituisce tale iscrizione anziché un errore. Confrontare l&#39;ID restituito e `state` con le iscrizioni già presenti.

**Quale iscrizione viene spostata quando l’Allievo ne ha più di una?**
L’iscrizione primaria. L&#39;istanza in `enrollmentId` non sceglie la registrazione da spostare e nessuna operazione in questa guida sposta una registrazione aggiuntiva. Vedere [Iscrizione multipla](#multi-enrollment).

**Cosa significa lastAccessDate in administrator PATCH?**
Si tratta della data di fine dell’accesso al contenuto, non dell’ultima attività dell’Allievo. Utilizza l’associazione del timestamp supportata e rileggi il campo. Non aggiorna lo stato di avanzamento, livello o completamento.

**Il feedback e la valutazione sono gli stessi?**
N. Nel feedback L1 vengono utilizzati il punteggio/domande del modulo corrente e i controlli di completamento/superamento applicabili, con 204 valori vuoti. La valutazione utilizza un numero intero semplice compreso tra 1 e 5 per un corso/programma valido e può restituire un oggetto vuoto o punti assegnati.

**Il collegamento di un URL di file approva un invio o una certificazione?**
N. I riferimenti file supportati sono collegati agli endpoint di verifica/attività. Revisione/approvazione e completamento sono separati. Leggi la destinazione e utilizza il flusso di lavoro di amministratore/autore applicabile; un URL con eco o uno stato di 200 non prova l’approvazione.

**Perché non è presente alcun JSON dopo una modifica riuscita?**
Diverse operazioni restituiscono intenzionalmente corpi di successo vuoti. I segnalibri utilizzano 201, i feedback utilizzano 204 e gli invii/aggiornamenti delle attività utilizzano 200. Segui la conferma dell&#39;endpoint letta invece di richiedere una risorsa JSON.

**Che cosa significa la posizione in lista d&#39;attesa -1?**
Consideralo come non conclusivo/non disponibile fino a quando l’iscrizione dell’Allievo e la lista d’attesa non vengono confermate. Anche gli errori di convalida e ricerca possono produrre -1 con HTTP 200. Non è un risultato universale affidabile non in lista d&#39;attesa.

**Posso aggiornare un corso completato per ricalcolare l’avanzamento?**
N. L’aggiornamento di completamento è una mutazione dell’Allievo per corsi/programmi di apprendimento adattativi idonei. Controlla l&#39;iscrizione, il completamento e l&#39;idoneità e può eseguire il rollback dello stato completato. Non è una lettura innocua memorizzata nella cache.

**Un cursore può essere il punto di controllo della sincronizzazione incrementale?**
N. Utilizzalo solo per continuare la stessa sequenza di richieste. Avviare una nuova scansione per un&#39;esecuzione successiva; non trattarla come un&#39;istantanea stabile, un checkpoint durevole o un feed di eliminazione.

**È possibile riutilizzare gli ID e gli URL di esempio?**
N. Sono finzioni. Scopri gli ID account reali tramite gli endpoint elencati, completa il flusso di lavoro di caricamento supportato, se pertinente, e verifica le modifiche con i tuoi record approvati.

## Risorse aggiuntive

### Riferimenti API

- [Informazioni di riferimento sulle API di Swagger (USA)](https://learningmanager.adobe.com/docs/primeapi/v2/)
- [Riferimento API Swagger UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/)
- [Informazioni di riferimento sulle API di APAC Swagger](https://learningmanagerapac.adobe.com/docs/primeapi/v2/)
- [Informazioni di riferimento sulle API di France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/)
- [Manuale per sviluppatori di applicazioni](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual)

Utilizza l’host regionale assegnato dell’account per le richieste di autorizzazione e API. Selezionare il ruolo richiesto nel riferimento e consultare l&#39;operazione esatta, il modello e i valori consentiti prima di aggiungere un nuovo flusso di lavoro.

### Configurazione del prodotto ed esperienza dell’Allievo

- [Creazione, modifica e pubblicazione di corsi](https://experienceleague.adobe.com/en/docs/learning-manager/using/authors/courses)
- [Creazione di istanze del corso, iscrizione di allievi e configurazione del feedback](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/courses)
- [Creazione e gestione delle certificazioni](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/certifications)
- [Gestione di cataloghi e condivisione](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/catalogs)
- [Corsi per gli Allievi, cambio di istanza e valutazioni](https://experienceleague.adobe.com/en/docs/learning-manager/using/learner/courses)
- [Configurare moduli di feedback L1 riutilizzabili](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/l1-feedback-form)

Queste pagine di prodotto descrivono la configurazione dell&#39;interfaccia utente e le esperienze supportate. Non aggiungono metodi, concessioni, campi scrivibili o parametri di richiesta a un’operazione API. Utilizza le regole di richiesta per endpoint e ruoli specifiche di questa guida per la connessione di tali esperienze all&#39;applicazione.
