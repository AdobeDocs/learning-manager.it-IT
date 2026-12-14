---
title: API delle abilità Adobe Learning Manager - Guida per gli sviluppatori
description: Leggi le definizioni e i livelli di abilità, tieni traccia dell’avanzamento delle abilità degli Allievi e gestisci gli interessi degli Allievi nelle tue applicazioni.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: skill
endpoint_count: 8
http_methods:
  - GET
  - POST
  - DELETE
source-git-commit: ec9f7b8592f2b85937b45ed504c2c1465c9f8977
workflow-type: tm+mt
source-wordcount: '10727'
ht-degree: 1%
---

# API delle abilità Adobe Learning Manager - Guida per gli sviluppatori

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

Importa le abilità di Adobe Learning Manager nelle tue applicazioni. Con le API delle abilità puoi mostrare le abilità definite dalla tua organizzazione, i progressi di ogni Allievo verso i livelli di abilità e consentire agli Allievi di registrare le abilità che desiderano sviluppare in modo che la tua esperienza possa suggerire un apprendimento pertinente.

Questa guida illustra le otto operazioni del gruppo **abilità** del riferimento API, per l’accesso sia di Allievo che di Amministratore. Per ogni operazione sono disponibili le autorizzazioni, i parametri, gli esempi di richieste e risposte, le informazioni correlate che è possibile richiedere con `include`, i requisiti di installazione e i passaggi per la risoluzione dei problemi.

**Prima di iniziare:** registrare l&#39;applicazione e ottenere un token di accesso con le autorizzazioni necessarie. Richieste di test che aggiungono o rimuovono gli interessi relativi alle abilità in un account di test prima di utilizzarle con i dati dell’Allievo.

[Apri il riferimento API Swagger per l’area dell’account](#test-in-the-swagger-api-reference).

## Sommario

1. [Ambito e mappa delle risorse](#scope-and-resource-map)
2. [Riferimento rapido e matrice dei ruoli](#quick-reference-and-role-matrix)
3. [Dipendenze di impostazione dell’amministratore, dell’autore e dell’integrazione](#admin-author-and-integration-setup-dependencies)
4. [Autenticazione, aree geografiche, privacy e sicurezza in scrittura](#authentication-regions-privacy-and-write-safety)
5. [Convenzioni, identificatori, impaginazione e limiti](#conventions-identifiers-pagination-and-limits)
6. [Riferimento a campo risorsa e relazione](#resource-field-and-relationship-reference)
7. [Endpoint 1: GET/abilità](#endpoint-1)
8. [Endpoint 2: GET /skills/{id}](#endpoint-2)
9. [Endpoint 3: GET /skillInterest/search](#endpoint-3)
10. [Endpoint 4: GET /users/{userId}/skillInterests](#endpoint-4)
11. [Endpoint 5: POST /users/{userId}/skillInterest/{id}](#endpoint-5)
12. [Endpoint 6: DELETE /users/{userId}/skillInterest/{id}](#endpoint-6)
13. [Endpoint 7: GET /users/{userId}/userSkills](#endpoint-7)
14. [Endpoint 8: GET /users/{userId}/userSkills/{id}](#endpoint-8)
15. [Risoluzione degli errori](#troubleshoot-errors)
16. [Note importanti sull’utilizzo](#important-usage-notes)
17. [Creare flussi di lavoro comuni](#build-common-workflows)
18. [Risoluzione dei problemi e preparazione per l’avvio](#resolve-issues-and-prepare-for-launch)
19. [Domande frequenti](#faq)
20. [Risorse aggiuntive](#additional-resources)

Per le chiavi JSON esatte e l&#39;espansione dettagliata delle informazioni correlate, vedere [Utilizzare include per recuperare le informazioni correlate](#use-include-to-retrieve-related-information).

## Ambito e mappa delle risorse

Il gruppo **abilità** nel riferimento API unisce tre tipi di informazioni. Separarli nell&#39;applicazione, perché ognuno risponde a una domanda diversa.

| Area | Operazioni | Risposte alle domande |
| --- | --- | --- |
| Definizioni competenze | `GET /skills`, `GET /skills/{id}` | Quali abilità e livelli ha definito l&#39;organizzazione e cosa richiede ogni livello? |
| Interessi sulle competenze | `GET /skillInterest/search`, `GET /users/{userId}/skillInterests`, `POST` e `DELETE /users/{userId}/skillInterest/{id}` | Quali abilità intende sviluppare un Allievo? |
| Abilità utente | `GET /users/{userId}/userSkills`, `GET /users/{userId}/userSkills/{id}` | Fino a che punto un Allievo ha compiuto un avanzamento verso un livello di abilità e tale livello è stato raggiunto? |

### Terminologia importante

- **Abilità (`skill`)**: definizione di abilità creata da un amministratore, ad esempio &quot;Visualizzazione dati&quot;. Ha un nome, una descrizione facoltativa, uno stato e uno o più livelli. Una definizione di abilità non è un record dell’avanzamento di un Allievo.
- **Livello di abilità (`skillLevel`)**: un livello di abilità, con un nome, un numero di livello, i crediti richiesti per raggiungerla (`maxCredits`) e un badge facoltativo. Nell’app di amministrazione, un’abilità può avere fino a tre livelli.
- **Abilità utente (`userSkill`)**: record di un Allievo per un livello di abilità. Mostra i crediti guadagnati dall’Allievo (`pointsEarned`), quando è stato creato il record e quando è stato raggiunto il livello. Gli Allievi sono associati alle abilità tramite l’apprendimento a cui sono iscritti o quando un Amministratore assegna un’abilità.
- **Interesse per le abilità (`userSkillInterest`)**: un’abilità che un Allievo ha detto di voler sviluppare. Un interesse non assegna crediti, non iscrive l’Allievo a nulla e non dimostra che è stata acquisita un’abilità.
- **Abilità definita dall&#39;amministratore (`ADMIN_DEFINED`)**: un&#39;abilità definita nel tuo account Adobe Learning Manager, incluse le abilità importate da un provider di contenuti nell&#39;elenco delle abilità dell&#39;account.
- **Abilità allineata al settore (`INDUSTRY_ALIGNED`)**: un’abilità dall’elenco di abilità del settore che Adobe Learning Manager utilizza per interessi e consigli sulle abilità. Non fa parte delle definizioni di abilità dell&#39;account, pertanto non viene mai visualizzato in `GET /skills`. Per poter utilizzare le abilità allineate al settore, è necessario abilitarle per l’account.
- **Crediti**: i crediti di abilità che un Allievo ottiene completando l’apprendimento mappato a un livello di abilità. I crediti delle abilità non sono punti di gamification.

## Riferimento rapido e matrice dei ruoli

Tutti i percorsi sono relativi all&#39;host regionale seguito da **/primeapi/v2**. I percorsi e i nomi dei parametri fanno distinzione tra maiuscole e minuscole. &quot;Non pubblicato&quot; significa che il riferimento API non elenca una frequenza per quel ruolo. Ciò non significa che l&#39;operazione sia illimitata.

| # | Funzionamento | Contesto Allievo | Contesto amministratore | Frequenza Allievi | Restrizione principale |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /skills` | Allievo:read | amministratore:read | 50 rpm | Restituisce le definizioni, non le abilità di un Allievo |
| 2 | `GET /skills/{id}` | Allievo:read | amministratore:read | 20 rpm | L’abilità deve esistere nell’account e avere almeno un livello |
| 3 | `GET /skillInterest/search` | Allievo:read | amministratore:read | 15 rpm | Tipo di interesse richiesto; solo abilità attive; spostamento cursore |
| 4 | `GET /users/{userId}/skillInterests` | Allievo:read | amministratore:read | 15 rpm | Tipo di interesse richiesto; gli Allievi possono leggere solo il proprio |
| 5 | `POST /users/{userId}/skillInterest/{id}` | Allievo:write | amministratore:write | 15 rpm | Solo parametro di query, nessun corpo; gli allievi possono aggiungere solo il proprio |
| 6 | `DELETE /users/{userId}/skillInterest/{id}` | Allievo:write | amministratore:write | 15 rpm | Solo parametro di query, nessun corpo; confermare il risultato con una lettura |
| 7 | `GET /users/{userId}/userSkills` | Allievo:read | amministratore:read | 20 rpm | Gli Allievi possono leggere solo i propri ID; questi devono appartenere all’utente del percorso |
| 8 | `GET /users/{userId}/userSkills/{id}` | Allievo:read | amministratore:read | 15 rpm | L’ID abilità utente deve appartenere al percorso utente. |

Il riferimento API pubblica solo le tariffe degli Allievi. Per queste operazioni non viene pubblicata alcuna tariffa amministratore. Possono ancora essere applicati i limiti di account, applicazione e gateway.

### Regole di autorizzazione non ovvie

- **Entrambi i ruoli sono elencati per ogni operazione, ma il ruolo di amministratore non è un superset del ruolo di Allievo.** Ogni ruolo viene controllato separatamente. Un token Allievo non può chiamare un’operazione utilizzando le autorizzazioni di amministratore e un token di amministratore non sblocca il comportamento di solo Allievo.
- **Le chiamate degli Allievi sono autonome** per gli interessi sulle abilità e le abilità degli utenti. `userId` nel percorso deve essere l’ID utente dell’Allievo che ha effettuato l’accesso. Utilizza `GET /user` per trovarlo.
- **Le chiamate dell&#39;amministratore possono essere indirizzate a qualsiasi utente nell&#39;account**, ma gli ID record passati devono ancora appartenere all&#39;utente nel percorso.
- **`filter.excludeSkillInterest`su `GET /skills` utilizza sempre gli interessi del chiamante.** Con un token di amministratore si fa riferimento agli interessi dell’amministratore, non a quelli di un Allievo a cui stai lavorando.
- **Gli ambiti sono autorizzazioni OAuth concesse all&#39;applicazione, non ruoli account.** Una persona che ricopre il ruolo di amministratore nell’app di amministrazione necessita ancora di un token di accesso con ambiti di amministrazione per le chiamate di amministratore.

## Dipendenze di impostazione dell’amministratore, dell’autore e dell’integrazione

### Configurazione delle abilità

1. **Amministratore:** Nell&#39;app di amministrazione, seleziona **Abilità** nel riquadro a sinistra. Crea ogni abilità con **Aggiungi > Aggiungi abilità**, fornisci un nome e una descrizione, aggiungi fino a tre livelli, imposta i crediti per ogni livello e, facoltativamente, scegli un distintivo per ogni livello. Queste API non restituiscono un’abilità senza livelli.
2. **Amministratore:** per gestire il ciclo di vita delle abilità, utilizza le schede **Attivo** e **Ritirato** nella pagina Abilità. Un’abilità ritirata non può essere associata a nuovi corsi o risorse formative, né assegnata agli Allievi, finché non viene ripubblicata. Le associazioni esistenti non sono interessate. È possibile eliminare solo un’abilità ritirata a cui non sono associati allievi, corsi o risorse formative.
3. **Autore:** assegnazione di livelli di abilità e crediti a corsi e altri oggetti di apprendimento. In un corso, utilizza **Impostazioni > Abilità corso**. Gli Allievi ottengono crediti per abilità quando completano un apprendimento associato a un livello di abilità.
4. **Amministratore:** Facoltativamente, assegna un’abilità direttamente agli Allievi o ai gruppi di utenti dalla pagina Abilità.
5. **Amministratore:** se le abilità vengono importate da un provider di contenuti (**Impostazioni > Generali > Importazione abilità**), le abilità importate vengono aggiunte alle abilità definite dall&#39;amministratore dell&#39;account. Non sono competenze allineate al settore.
6. **Amministratore:** verificare che le abilità allineate al settore siano abilitate per l&#39;account prima che l&#39;applicazione offra il tipo di interesse `INDUSTRY_ALIGNED`. In caso di dubbi, contattare il rappresentante del supporto tecnico Adobe Learning Manager.
7. **Amministratore di integrazione:** registrare l&#39;applicazione solo con gli ambiti necessari: Allievo:read e Allievo:write per un&#39;esperienza rivolta agli Allievi oppure Amministratore:read e Amministratore:write per un backend amministrativo attendibile.

### Mappa di dipendenza da configurazione a API

| Proprietario/impostazione | Impatto API | Regola di integrazione |
| --- | --- | --- |
| Amministratore: abilità e livelli | Quali abilità, livelli, riconoscimenti e distintivi vengono visualizzati in `/skills` | Leggi le definizioni dall’API invece di codificarle con caratteri rigidi; le abilità senza livelli non vengono restituite |
| Amministratore: stato Attivo/Ritirato | Le abilità ritirate vengono restituite da `GET /skills` a meno che tu non invii `filter.activeSkillsOnly=true` | Filtra per visualizzare le abilità attive quando offri opzioni agli Allievi |
| Amministratore: badge di livello | `skillLevel.relationships.badge` e l’Allievo ha guadagnato `userBadge` | Un badge configurato non è un premio ottenuto |
| Autore: abilità e crediti del corso | Crediti guadagnati dagli Allievi verso `userSkill.pointsEarned` | Chiedere all’Autore di controllare i crediti quando un Allievo non raggiunge un livello |
| Amministratore: assegnazione di abilità agli Allievi | Quali record di `userSkill` ha un Allievo | Un’abilità utente può esistere prima che vengano guadagnati eventuali crediti |
| Amministratore: abilitazione delle competenze allineate al settore | Indica se `INDUSTRY_ALIGNED` richieste hanno esito positivo | Quando è disabilitata, ogni richiesta `INDUSTRY_ALIGNED` restituisce un errore, incluse le letture |
| Amministratore: importazione di abilità da un provider di contenuti | Le abilità importate si comportano come abilità definite dall’amministratore | Usa `ADMIN_DEFINED` per queste abilità |
| Amministratore di integrazione: ambiti applicazione | Operazioni del ruolo che possono essere chiamate dal token | Richiedi solo gli ambiti necessari per l’applicazione |

### Interfaccia utente e limiti API

Queste API leggono le definizioni di abilità e i record di abilità degli allievi e gestiscono gli interessi relativi alle abilità. Non creano, modificano, ritirano o eliminano abilità, modificano livelli o crediti, assegnano abilità agli Allievi o riconoscimenti. Per tali attività, utilizza l’app Amministratore e l’app Autore.

## Autenticazione, aree geografiche, privacy e sicurezza in scrittura

Ogni operazione in questa guida utilizza un token di connessione OAuth. Le operazioni di lettura richiedono l&#39;Allievo:read o l&#39;Amministratore:read e le operazioni di aggiunta e rimozione di interesse richiedono l&#39;Allievo:write o l&#39;Amministratore:write, come mostrato per ogni endpoint. Il ruolo scelto nel riferimento API modifica le operazioni e le descrizioni visualizzate; non modifica le autorizzazioni di un token esistente.

### Prova nel riferimento API Swagger

Apri il riferimento per l’area che ospita il tuo account Adobe Learning Manager. Utilizza lo stesso host regionale per le autorizzazioni e per le richieste API. Se non sei sicuro di quale area geografica utilizzare, chiedi all&#39;amministratore di confermare l&#39;area di accesso del tuo account.

| Area Conto | Informazioni di riferimento sulle API Swagger | Host API |
| --- | --- | --- |
| USA | [Apri il riferimento API Swagger USA](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Apri il riferimento API Swagger UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Aprire il riferimento API Swagger APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Francia | [Aprire il riferimento API di France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

Le operazioni, i parametri e i modelli delle abilità sono gli stessi in tutte e tre le aree.

1. In **Seleziona ruolo**, scegli **Allievo** o **Amministratore**, come specificato per l’endpoint. Seleziona **Autorizza** e accedi all&#39;account corrispondente. La selezione di un ruolo nel riferimento API modifica gli endpoint visualizzati, ma non concede all’applicazione autorizzazioni aggiuntive.
2. Espandi **abilità** e apri l’endpoint da testare. Immettere il percorso e i valori di query richiesti. Nessuna delle operazioni di abilità accetta un corpo della richiesta JSON.
3. Seleziona **Prova!** per inviare la richiesta. Controlla l&#39;**URL della richiesta**, il valore **Curl** generato e lo stato e il corpo della risposta nella stessa pagina. Conferma che l’URL di richiesta utilizza l’host regionale del tuo account.
4. Rimuovi i token di accesso e i dati personali dall&#39;URL della richiesta, dal valore Curl o dalla risposta prima di condividerli.

**Importante:** utilizzare un account di prova e un Allievo di prova per le operazioni POST e DELETE. **Prova!** invia una richiesta reale e modifica gli interessi dell’allievo in termini di abilità.

### Intestazioni

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Nessuna operazione in questo gruppo invia un corpo della richiesta, pertanto non è necessaria un&#39;intestazione `Content-Type`.

### Privacy e privilegi minimi

- Utilizza i token di Allievo per gli Allievi che hanno effettuato l’accesso e mantieni l’accesso individuale di ciascun Allievo. Non utilizzare un token di Allievo condiviso per servire i dati di altri utenti.
- Mantieni i token di amministratore su un back-end affidabile. Non esporre un endpoint che accetta qualsiasi ID utente e lo inoltra con un token amministratore.
- Le competenze, i progressi e gli interessi di un Allievo sono informazioni personali. Mostrali solo agli Allievi e agli utenti autorizzati dall’organizzazione e riduci al minimo i registri.
- Le risposte di errore possono includere l&#39;URL della richiesta in `source.debugInfo`. Rimuovi ID utente e token prima di condividere la diagnostica.

### Trattamento sicuro delle modifiche

L’aggiunta o la rimozione di un’abilità di interesse modifica il profilo dell’Allievo e può modificare i consigli.

- Nessuna delle due richieste dispone di una chiave di prevenzione duplicati. Se si aggiunge due volte lo stesso interesse, viene restituito un errore (&quot;Questa abilità di interesse è già stata aggiunta per l’utente&quot;); anche se si rimuove un interesse non presente, viene restituito un errore.
- Dopo un timeout o un risultato non chiaro, leggere gli interessi dell&#39;Allievo con `GET /users/{userId}/skillInterests` prima di inviare nuovamente la modifica.
- Un DELETE riuscito restituisce HTTP 200 con un corpo vuoto, ma tale risposta non dimostra di per sé che l&#39;interesse è stato rimosso. Confermare sempre il risultato con una lettura.
- Una risposta HTTP 400 descrive un problema con la richiesta o i dati. Correggerlo prima di inviare nuovamente la richiesta.

## Convenzioni, identificatori, impaginazione e limiti

### Identificatori e dotazioni di risorse

Utilizza gli ID stringa esattamente nel modo in cui vengono restituiti dall’API. Le risorse per le abilità utilizzano i seguenti moduli ID:

| Risorsa | Modulo ID | Esempio |
| --- | --- | --- |
| `skill` (definito dall&#39;amministratore) | Stringa numerica | `"41002"` |
| `skill` (allineato al settore, all&#39;interno di una relazione) | `external:` seguito da un numero | `"external:903417"` |
| `skillLevel` | ID competenza e livello, uniti da un trattino basso | `"41002_1"` |
| `userSkill` | ID utente, ID abilità e livello, a cui si aggiungono i caratteri di sottolineatura | `"10234567_41002_1"` |
| `userSkillInterest` | ID dell’abilità, senza prefisso | `"41002"` o `"903417"` |
| `skillInterestSearchResult` | ID dell’abilità restituito dalla ricerca | `"41002"` |
| `learningObject` (in una relazione utente-abilità) | Digita prefisso e numero | `"course:5503321"`, `"learningProgram:88012"` |

Copia gli ID dalle risposte anziché crearli. In particolare, il percorso `{id}` per l’aggiunta o la rimozione di un interesse è il numero di abilità nudo. Non aggiungere il prefisso `external:`; l&#39;API lo aggiunge per le abilità allineate al settore.

Una risposta tipica a risorsa singola è simile alla seguente:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/skills/41002"
  },
  "data": {
    "id": "41002",
    "type": "skill",
    "attributes": {
      "name": "Data Visualization",
      "description": "Present data clearly with charts and dashboards.",
      "state": "Active"
    },
    "relationships": {
      "levels": {
        "data": [
          {"id": "41002_1", "type": "skillLevel"},
          {"id": "41002_2", "type": "skillLevel"}
        ]
      }
    }
  }
}
```

Le risposte elenco restituiscono `data` come matrice. Gli attributi senza valore vengono esclusi dalla risposta anziché restituiti come `null`, pertanto ogni attributo viene considerato come facoltativo.

### Organismi di richiesta

Nessuna delle otto operazioni accetta un corpo della richiesta JSON.

| Funzionamento | Formato richiesta | Regola importante |
| --- | --- | --- |
| `POST /users/{userId}/skillInterest/{id}` | Valori di percorso e un parametro di query; **nessun corpo** | `filter.skillInterestTypes` è obbligatorio |
| `DELETE /users/{userId}/skillInterest/{id}` | Valori di percorso e un parametro di query; **nessun corpo** | `filter.skillInterestTypes` è obbligatorio |
| Tutte le operazioni GET | Valori percorso e parametri query; **nessun corpo** | Non spostare i parametri della query in un corpo |

### Paginazione

| Elenco | Continuazione | Ordinamento predefinito | Note |
| --- | --- | --- | --- |
| `GET /skills` | `page[offset]` e `page[limit]` | `name` | `ids` restituisce le abilità richieste senza paging |
| `GET /skillInterest/search` | `page[cursor]` e `page[limit]` | Impostato dal servizio di ricerca (nessun parametro `sort`) | Passa indietro il cursore da `links.next` |
| `GET /users/{userId}/skillInterests` | `page[offset]` e `page[limit]` | `dateCreated` | Tipo di interesse richiesto |
| `GET /users/{userId}/userSkills` | `page[offset]` e `page[limit]` | `dateAchieved` | `ids` restituisce i record richiesti senza paging |

Lo schema di paginazione è lo stesso per i token Allievo e Amministratore in ogni elenco di questo gruppo.

- **Gli elenchi di offset** seguono `links.next` quando è presente. Ogni volta che una pagina è piena viene restituito un collegamento `next`, pertanto quando il totale è un multiplo esatto delle dimensioni della pagina, l&#39;ultimo collegamento `next` restituisce una pagina vuota. Considera una matrice `data` vuota come fine. Quando viene inviato `ids`, non viene restituito alcun collegamento `next`.
- **Elenco di cursori (ricerca):** seguire `links.next` o restituire il valore `page[cursor]` inalterato. Il cursore è opaco; non compilarlo né modificarlo.
- Mantenete gli stessi filtri, ordinate, includete i percorsi e le dimensioni della pagina mentre leggete le pagine rimanenti e, se modificate uno di essi, ricominciate dalla prima pagina.
- **Un cursore o un offset non è una posizione di sincronizzazione salvata.** Avviare una nuova sequenza per ogni esecuzione programmata, rimuovere i duplicati in base al tipo di risorsa e all&#39;ID e non presupporre che un elenco di modifiche restituisca ogni record esattamente una volta. Arrestare se lo stesso cursore o collegamento `next` viene restituito due volte.

### Limiti di pagina, limiti di batch e unità di misura

- Il riferimento API indica un valore predefinito massimo di 10 per `page[limit]`. Utilizza `page[limit]=10` come dimensione pagina standard.
- Gli elenchi di offset in questo gruppo accettano anche un massimo di 100 record per pagina quando `include` non viene utilizzato. Qualsiasi richiesta con `include` è limitata a 10. Un valore maggiore restituisce `PAGE_LIMIT_OVER_MAX` (&quot;Limite di pagine superato&quot;). Per l’operazione di ricerca, mantieni fino a 10, perché le pagine più grandi non sono state confermate.
- `page[offset]` e `page[limit]` non devono essere negativi. Per questi elenchi non viene pubblicato alcun tetto di scostamento fisso, ma le scansioni restano limitate.
- `ids` accetta al massimo 10 valori separati da virgole in `GET /skills` e `GET /users/{userId}/userSkills`. Un valore ripetuto conta di nuovo. I batch più grandi restituiscono &quot;Il numero massimo di ID che è possibile passare alla volta è 10&quot;. Le pagine di dimensioni maggiori non aumentano questo limite.
- Ogni percorso `include` può avere al massimo sette segmenti separati da punti.
- `restrictPageLimitIncludes` su `GET /users/{userId}/userSkills` non ha alcun effetto. Lasciatelo disattivato.
- I valori consentiti fanno distinzione tra maiuscole e minuscole. `ADMIN_DEFINED` funziona; `admin_defined` è rifiutato.

Ogni sezione endpoint elenca la frequenza degli Allievi. **rpm** indica richieste al minuto. L’assenza di una frequenza amministratore pubblicata non significa un uso illimitato. Rispetta `Retry-After` quando viene restituito, riduci la concomitanza e utilizza il backoff limitato per la limitazione.

### Includi informazioni correlate

Utilizzare i nomi delle relazioni in `include`. Un’abilità ha `levels`; un livello di abilità ha `skill` e `badge`; un’abilità utente ha `skill`, `skillLevel`, `learningObject`, `learnerBadge` e `user`; un’abilità di interesse ha `skill`, `user` e `userSkills`.

```text
/skills/41002?include=levels
/skills?page[limit]=10&include=levels,levels.badge
/users/10234567/userSkills?page[limit]=10&include=skill,skillLevel
/users/10234567/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[limit]=10&include=skill,userSkills
```

Ogni riga mostra solo la modifica dell’URL. Ogni richiesta richiede ancora l’intestazione dell’autorizzazione e il contesto dell’Allievo o dell’Amministratore corretto.

### Utilizzare Includi per recuperare informazioni correlate

**Nota:** esempi utilizzano ID di esempio e risposte abbreviate. Sostituisci gli ID con i valori del tuo account. I campi e le informazioni correlate ricevuti dipendono dalle autorizzazioni del chiamante e dalle impostazioni dell’account.

#### Chiavi JSON da leggere prima di aggiungere un’inclusione

| Domanda | Risposta a risorsa singola | Risposta elenco |
| --- | --- | --- |
| Dove si trova la risorsa principale? | **dati** | Ogni voce in **data[]**; data[0] è solo un esempio, non l&#39;intero risultato |
| Che tipo di risorsa è questa? | **data.type** | **dati[indice].tipo** |
| Dove si trova il suo ID? | **data.id** | **dati[indice].id** |
| Dove sono i valori dei campi normali? | **data.attributes** | **dati[indice].attributi** |
| Dov&#39;è il legame di una relazione? | `data.relationships.<relationship>.data` | `data[index].relationships.<relationship>.data` |
| Dove si trovano le risorse correlate? | Livello principale **incluso[]** | Lo stesso livello principale **incluso[]**, condiviso da tutti i record primari |
| Dov&#39;è la pagina successiva? | Non applicabile | **links.next**, se presente |

Una relazione `data` può essere un oggetto `{type, id}`, una matrice di tali oggetti o mancante. Un oggetto di concatenamento non è la risorsa correlata completa. Per leggere i campi della risorsa correlata, trovare la voce in `included` il cui **tipo e ID corrispondono** al concatenamento, quindi leggerne `attributes`. Non fare affidamento sulla posizione delle voci in `included`.

#### Inizia con una chiamata pulita, quindi espandi deliberatamente

1. Chiamare l&#39;endpoint **senza includere** e confermare il ruolo, il `data.type` primario, gli attributi necessari e il collegamento di relazione restituito.
2. Controllare la tabella dei parametri dell&#39;endpoint per confermare che accetta `include` per il ruolo.
3. Aggiungi il nome della relazione **one**, ad esempio `include=levels` in un&#39;abilità. Mantieni i filtri esistenti, l’ordinamento e le dimensioni della pagina. Utilizzare `?include=` se l&#39;URL non contiene una stringa di query e `&include=` se ne ha già una.
4. Lettura di `relationships.<name>.data` nella risorsa primaria, corrispondenza di ogni collegamento a `included` da parte di **(tipo, id)** e lettura di `attributes` della risorsa corrispondente.
5. Per continuare, esaminare le relazioni della risorsa corrispondente ed estendere il percorso con un punto e il **nome della relazione successiva**, ad esempio `levels.badge`. Utilizzare solo nomi di relazione, mai tipi, ID o nomi di attributi.
6. Ripetere l&#39;operazione solo per le informazioni necessarie. Ogni tracciato può avere al massimo sette segmenti.

La risposta rimane **piatta**: un percorso più profondo aggiunge più voci allo stesso array `included` di primo livello. Un livello di abilità non è nidificato all’interno della sua abilità.

#### Grammatica del percorso: solo nomi delle relazioni

| Includi valore | Significato |
| --- | --- |
| **livelli** | Da un’abilità, restituisce i relativi livelli di abilità |
| **livelli,livelli.distintivo** | Restituire i livelli e il badge configurato per ogni livello |
| **abilità,skillLevel** | Due relazioni di pari livello da un’abilità utente |
| **skillLevel.badge** | Da un’abilità utente, segui il livello, quindi il badge configurato del livello |
| **learnerBadge.badge** | Da un’abilità utente, segui il badge guadagnato dell’Allievo, quindi la relativa definizione |
| **userSkills.skillLevel** | Da un’abilità di interesse, segui le abilità utente dell’Allievo, quindi ogni livello |
| **dati.relazioni.livelli** | Sbagliato: le chiavi di risposta non includono segmenti |
| **livelli.attributi.maxCrediti** | Errore: `maxCredits` è un attributo da leggere dopo la risoluzione del livello |
| **skillLevels** | Sbagliato: la relazione su un’abilità è denominata `levels` |

Una virgola significa &quot;includi anche questo percorso separato&quot;. Un punto significa &quot;continuare questa relazione&quot;.

#### Includi il supporto per tutte le 8 operazioni relative alle abilità

| # | Funzionamento | Includi accettati per | Prima e più profonda espansione | Collegamento JSON da ispezionare |
| --- | --- | --- | --- | --- |
| 1 | GET/abilità | Allievo e amministratore | `levels`; quindi `levels.badge` | data[].relations.levels.data[] |
| 2 | GET /skills/{id} | Allievo e amministratore | `levels`; quindi `levels.badge` | data.relations.levels.data[] |
| 3 | GET /skillInterest/search | Non accettato per entrambi i ruoli | Nessuna inclusione; ogni risultato ha solo `id`, `type` e `name` | data[].attributes.name |
| 4 | GET /users/{userId}/skillInterests | Allievo (self) e amministratore | `skill`, `userSkills`; quindi `userSkills.skillLevel`, `skill.levels` | data[].relations.skill.data e userSkills.data[] |
| 5 | POST /users/{userId}/skillInterest/{id} | Non accettato | Nessuna inclusione; la risposta corretta è vuota | Leggere il risultato con l&#39;operazione 4 |
| 6 | DELETE /users/{userId}/skillInterest/{id} | Non accettato | Nessuna inclusione; la risposta corretta è vuota | Leggere il risultato con l&#39;operazione 4 |
| 7 | GET /users/{userId}/userSkills | Allievo (self) e amministratore | `skill`, `skillLevel`, `learningObject`, `learnerBadge`; quindi `skillLevel.badge`, `learnerBadge.badge` | data[].relations.skillLevel.data |
| 8 | GET /users/{userId}/userSkills/{id} | Allievo (self) e amministratore | Come l&#39;operazione 7 | data.relations.skillLevel.data |

Nell&#39;operazione di ricerca un valore `include` viene ignorato anziché rifiutato. Non contarci.

#### Esempio di abilità A: un’abilità di lettura pulita

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills/41002
Authorization: Bearer <learner-or-admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

La risposta è l&#39;abilità mostrata in [Identificatori e inviluppi di risorse](#identifiers-and-resource-envelopes). Leggi **data.type = skill** e **data.attributes.name**. I livelli sono elencati solo come concatenamento in **data.relations.levels.data[]**, pertanto non è ancora possibile leggere i relativi crediti.

#### Esempio di abilità B: risolvere i livelli

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills/41002?include=levels
Authorization: Bearer <learner-or-admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "41002",
    "type": "skill",
    "attributes": {
      "name": "Data Visualization",
      "state": "Active"
    },
    "relationships": {
      "levels": {
        "data": [
          {"id": "41002_1", "type": "skillLevel"},
          {"id": "41002_2", "type": "skillLevel"}
        ]
      }
    }
  },
  "included": [
    {
      "id": "41002_1",
      "type": "skillLevel",
      "attributes": {
        "level": "1",
        "name": "Beginner",
        "maxCredits": 10
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}},
        "badge": {"data": {"id": "7701", "type": "badge"}}
      }
    },
    {
      "id": "41002_2",
      "type": "skillLevel",
      "attributes": {
        "level": "2",
        "name": "Proficient",
        "maxCredits": 25
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}}
      }
    }
  ]
}
```

Per ogni voce in **data.relations.levels.data[]**, trova la voce `included` con **type = skillLevel** e lo stesso **id**, quindi leggi `attributes.name` e `attributes.maxCredits`. Il livello 2 non ha alcuna relazione `badge` perché non è configurato alcun badge.

#### Esempio di abilità C: aggiungi i distintivi configurati

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills/41002?include=levels,levels.badge
Authorization: Bearer <learner-or-admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

La risposta aggiunge una voce con **type = badge** e **id = 7701** a `included`, con attributi come `name`, `imageUrl` e `state`. Segui la catena **livelli di → delle abilità → badge**, che corrispondono (tipo, id) a ogni passaggio. Questo badge è il badge configurato del livello. Non significa che gli Allievi li abbiano conseguiti; il distintivo guadagnato di un Allievo è la relazione `learnerBadge` per un’abilità utente.

#### Esempio di abilità utente: per risolvere il livello e l’apprendimento

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills?page[offset]=0&page[limit]=10&include=skillLevel,skillLevel.skill,learningObject
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

1. Per ogni voce **data[]** (tipo `userSkill`), leggere `attributes.pointsEarned` e `attributes.dateAchieved`.
2. Segui **relations.skillLevel.data** in `skillLevel` in `included` e leggi `maxCredits` per confrontare l&#39;avanzamento.
3. Da questo livello, segui **relations.skill.data** in `skill` e leggi `name`.
4. **relations.learningObject.data** è una matrice di `learningObject` collegamenti. Questo tipo è condiviso da diversi tipi di apprendimento, pertanto il prefisso ID (`course:` o `learningProgram:`) e `attributes.loType` della risorsa inclusa indicano il tipo di ciascuno.

#### Esempio di abilità-interesse: due forme della stessa relazione abilità

La relazione `skill` su un interesse punta a una risorsa `skill` in entrambi i tipi di interesse, ma la risorsa ha un aspetto diverso:

| Tipo di interesse | `relationships.skill.data.id` | Elementi restituiti da `include=skill` |
| --- | --- | --- |
| `ADMIN_DEFINED` | `"41002"` | Abilità account, con `name`, `description`, `state` e `levels` |
| `INDUSTRY_ALIGNED` | `"external:903417"` | Abilità solo con `name`; non ha livelli e non è un’abilità account |

Associa il concatenamento per (tipo, id) e controlla quali attributi sono presenti invece di assumere la forma definita dall&#39;amministratore. `userSkills` viene restituito solo per gli interessi definiti dall&#39;amministratore.

#### Dati mancanti e include non supportate

- Una risposta pulita senza una chiave `included` è normale.
- Un nome di relazione sconosciuto restituisce `MODEL_PATH_DOESNT_EXIST` (&quot;Percorso modello non esistente&quot;). Un percorso con più di sette segmenti restituisce `TOO_LONG_MODEL_PATH` (&quot;Percorso modello troppo lungo&quot;).
- Qualsiasi richiesta con `include` è limitata a 10 record per pagina.
- Se non è possibile caricare una risorsa correlata, la risposta può comunque avere esito positivo. È possibile omettere tale collegamento oppure mantenere il collegamento senza una voce `included` e aggiungere una voce `meta.errors` (`FEW_RESOURCE_LOAD_FAILED`, &quot;Impossibile caricare alcune risorse&quot;). Confrontare ogni collegamento con `included` prima di fare affidamento su di esso.
- Un percorso di inclusione valido non concede autorizzazioni aggiuntive. Ad esempio, `include=user` segue ancora il ruolo del chiamante e le regole sulla privacy.

## Riferimento a campo risorsa e relazione

I modelli di risorse sono gli stessi per i token di Allievo e Amministratore. Un campo elencato nel modello può ancora essere assente da una particolare risposta, quindi considera ogni attributo come facoltativo. Nessuno di questi campi può essere modificato tramite le API delle abilità.

### Abilità (`skill`)

| Attributo | Tipo | Disponibile per | Descrizione |
| --- | --- | --- | --- |
| `name` | stringa | Entrambi | Nome dell’abilità |
| `description` | stringa | Entrambi | Descrizione dell’abilità; assente quando l’abilità non ha una descrizione |
| `state` | stringa | Entrambi | Stato corrente dell’abilità, incluse Attivo, Ritirato o Eliminato per le definizioni mantenute. Verifica lo stato restituito prima di offrire un’abilità per la selezione |

| Relazione | Destinazione/descrizione |
| --- | --- |
| `levels` | skillLevel[]: i livelli definiti per l’abilità |

### Livello di abilità (`skillLevel`)

| Attributo | Tipo | Disponibile per | Descrizione |
| --- | --- | --- | --- |
| `level` | stringa | Entrambi | Numero del livello sotto forma di stringa, ad esempio `"1"` |
| `name` | stringa | Entrambi | Nome del livello di abilità |
| `maxCredits` | numero | Entrambi | Crediti necessari per raggiungere il livello. Può essere un valore decimale |
| `type` | stringa | Entrambi | Elencato nel riferimento API, ma attualmente non restituito |

| Relazione | Destinazione/descrizione |
| --- | --- |
| `skill` | abilità: l’abilità a cui appartiene questo livello |
| `badge` | badge: il badge configurato per questo livello, se presente |

### Abilità utente (`userSkill`)

| Attributo | Tipo | Disponibile per | Descrizione |
| --- | --- | --- | --- |
| `pointsEarned` | numero | Entrambi | Crediti di abilità guadagnati dall’utente per questo livello. Non punti di gamification |
| `dateCreated` | stringa | Entrambi | Al momento della creazione del record di abilità utente, in formato ISO 8601. Il riferimento API la descrive come una &quot;data di creazione dell’abilità di interesse&quot;, ma appartiene all’abilità dell’utente. |
| `dateAchieved` | stringa | Entrambi | Quando l&#39;utente ha raggiunto il livello, in formato ISO 8601. Assente quando il livello non è stato raggiunto |

| Relazione | Destinazione/descrizione |
| --- | --- |
| `skill` | abilità: l’abilità |
| `skillLevel` | skillLevel: il livello tracciato da questo record |
| `user` | utente: l&#39;utente a cui appartiene il record |
| `learningObject` | learningObject[]: corsi e programmi di apprendimento mappati a questo livello di abilità a cui è iscritto l’utente |
| `learnerBadge` | userBadge: il badge ottenuto dall’utente per questo livello, se presente |

### Interesse abilità (`userSkillInterest`)

| Attributo | Tipo | Disponibile per | Descrizione |
| --- | --- | --- | --- |
| `dateCreated` | stringa | Entrambi | Quando è stato aggiunto l&#39;interesse, in formato ISO 8601 |
| `externalSkillName` | stringa | Entrambi | Nome dell’abilità allineata al settore. Restituito solo per gli interessi di `INDUSTRY_ALIGNED` e non sempre per i token di amministratore. Utilizzare `include=skill` come fallback |
| `source` | stringa | Entrambi | Come è stato aggiunto l’interesse. Visualizzarlo come restituito; i valori consentiti non vengono pubblicati |

| Relazione | Destinazione/descrizione |
| --- | --- |
| `skill` | abilità: l’abilità di interesse (`external:` prefisso per le abilità allineate al settore) |
| `user` | utente: l’allievo che ha interesse |
| `userSkills` | userSkill[]: abilità utente dell’Allievo per questa abilità. Solo interessi definiti dall&#39;amministratore; può essere vuoto |

### Risultato della ricerca per competenza di interesse (`skillInterestSearchResult`)

| Attributo | Tipo | Disponibile per | Descrizione |
| --- | --- | --- | --- |
| `name` | stringa | Entrambi | Nome dell’abilità corrispondente |

Questa risorsa non ha relazioni. Usa `id` come valore del percorso `{id}` quando aggiungi l&#39;interesse.

### Note sull’interpretazione

- **Una definizione di abilità non è un record Allievo.** `GET /skills` elenca le abilità nell&#39;account per ogni chiamante, inclusi gli allievi. Non mostra quali abilità possiede un Allievo. Usa `userSkills` per questo.
- **Avanzamento rispetto al risultato raggiunto.** Confrontare `userSkill.pointsEarned` con `maxCredits` del livello per visualizzare l&#39;avanzamento. `dateAchieved` indica che il livello è stato raggiunto.
- **Un interesse non è un risultato.** Un interesse definito dall&#39;amministratore può avere una relazione `userSkills` vuota e un interesse allineato al settore non ne ha mai una.
- **Un badge configurato non è un badge acquisito.** `skillLevel.badge` è la definizione del badge del livello. `userSkill.learnerBadge` è il premio guadagnato dall’Allievo.
- **Le definizioni ritirate ed eliminate possono rimanere visibili.** `GET /skills` non esclude questi stati per impostazione predefinita. Utilizzare `filter.activeSkillsOnly=true` per la selezione. Una definizione leggibile non è necessariamente idonea per un nuovo interesse.

## Endpoint 1

**GET/abilità**

Elenca le definizioni di abilità nell’account, con i relativi livelli su richiesta. Usalo per creare cataloghi di abilità, filtri e selettori di interessi.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Allievo:read | 50 rpm |
| Amministrazione | amministratore:read | Non pubblicato |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `include` | query / stringa | Facoltativo | Entrambi | Risorse correlate da restituire, ad esempio `levels` e `levels.badge` |
| `page[offset]` | query / numero intero | Facoltativo; `0` | Entrambi | Indice iniziale dei record da restituire |
| `page[limit]` | query / numero intero | Facoltativo; `10` | Entrambi | Record per pagina. Il riferimento API indica un massimo di 10; un massimo di 100 è accettato senza `include` |
| `sort` | query / stringa | Facoltativo; `name` | Entrambi | Consentito: `name`, `-name` |
| `ids` | query / matrice | Facoltativo | Entrambi | Fino a 10 ID abilità. Il paging non viene applicato quando viene inviato `ids` |
| `filter.excludeSkillInterest` | query / booleano | Facoltativo | Entrambi | `true` esclude le abilità contrassegnate come interessi dal **chiamante** |
| `filter.activeSkillsOnly` | query / booleano | Facoltativo; `false` | Entrambi | `true` restituisce solo abilità attive, escluse quelle ritirate ed eliminate |

### Comportamento e dipendenze

- Entrambi i ruoli ricevono le stesse definizioni di abilità di account. Il token di un Allievo non si limita alle sue competenze.
- **Le abilità ritirate ed eliminate possono essere incluse per impostazione predefinita.** Invia `filter.activeSkillsOnly=true` quando offri abilità per la selezione. Il filtro viene applicato anche quando si invia `ids`. Utilizza `state` restituito, non il nome, per determinare se un’abilità è attiva.
- **Vengono restituite solo le abilità con almeno un livello.**
- **Le abilità allineate al settore non vengono restituite.** Utilizza `GET /skillInterest/search` con `INDUSTRY_ALIGNED` per trovarli.
- **`filter.excludeSkillInterest=true`utilizza gli interessi del chiamante.** Con un token Allievo dà &quot;Abilità che non ho ancora scelto&quot;, che è utile per un selettore di interessi. Con un token di amministratore vengono utilizzati gli interessi dell’amministratore, pertanto per creare un selettore per un altro Allievo, leggi gli interessi di quell’Allievo e filtra l’elenco nell’applicazione. Questo filtro non viene applicato quando si invia `ids`.
- **`ids`:** ID sconosciuti, ID non numerici, ID di un altro account e abilità senza livelli vengono esclusi dal risultato senza errori. La risposta può essere una matrice vuota. I risultati vengono ordinati in base al nome.
- Il riferimento API indica l’ordinamento in base al punteggio consigliato per alcuni oggetti di apprendimento. Non applicabile alle abilità. Sono disponibili solo `name` e `-name`.

**Operazione riuscita:** HTTP 200 con una matrice `skill`, `links.self` e `links.next` quando la pagina è piena. **Errori tipici:** una dimensione della pagina superiore al limite, più di 10 ID, un valore di ordinamento non supportato, un percorso di inclusione non valido o un token senza l&#39;ambito richiesto.

### Risoluzione di un errore di richiesta

1. Controllare lo stato e il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors).
2. Se manca un’abilità prevista, chiedi all’**Amministratore** di controllarla nella pagina **Abilità**: conferma che esiste in questo account, che ha almeno un livello e che si trovi nella scheda **Ritirata**.
3. Non è necessario modificare l’Autore per elencare le definizioni di abilità.

### Esempi

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills?page[offset]=0&page[limit]=10&sort=name&filter.activeSkillsOnly=true&include=levels
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills?ids=41002,41017&filter.activeSkillsOnly=false
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Risposta di esempio (abbreviata)**

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/skills?page[offset]=0&page[limit]=2&sort=name",
    "next": "https://learningmanager.adobe.com/primeapi/v2/skills?page[offset]=2&page[limit]=2&sort=name"
  },
  "data": [
    {
      "id": "41002",
      "type": "skill",
      "attributes": {"name": "Data Visualization", "state": "Active"},
      "relationships": {"levels": {"data": [{"id": "41002_1", "type": "skillLevel"}]}}
    },
    {
      "id": "41017",
      "type": "skill",
      "attributes": {"name": "Negotiation", "state": "Retired"},
      "relationships": {"levels": {"data": [{"id": "41017_1", "type": "skillLevel"}]}}
    }
  ]
}
```

## Endpoint 2

**GET/abilità/{id}**

Leggi una definizione di abilità. Aggiungi `include=levels` per leggere i nomi dei livelli, i crediti e i distintivi configurati.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Allievo:read | 20 rpm |
| Amministrazione | amministratore:read | Non pubblicato |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `id` | percorso/stringa | Necessario | Entrambi | ID abilità, ad esempio `41002` |
| `include` | query / stringa | Facoltativo | Entrambi | Risorse correlate da restituire, ad esempio `levels` e `levels.badge` |

### Comportamento e dipendenze

- Questa operazione non dispone di un filtro di sola attivazione e può restituire definizioni ritirate o eliminate mantenute. Verifica `state` prima di offrire un’abilità restituita per la selezione.
- Un ID sconosciuto, un ID di un altro account, un ID non numerico o un’abilità senza livelli restituisce HTTP 400 con `code` `OBJECT_DOESNT_EXIST` (&quot;L’oggetto non esiste&quot;). Non restituisce 404 o un `data` vuoto.
- Utilizzare l&#39;ID numerico nudo. Le abilità allineate al settore (`external:` ID) non sono abilità account e non possono essere lette con questa operazione.

**Operazione riuscita:** HTTP 200 con una risorsa `skill` e `included` quando richiesto.

### Risoluzione di un errore di richiesta

1. Per `OBJECT_DOESNT_EXIST`, copia l&#39;ID da una risposta `GET /skills` per lo stesso account regionale e riprova.
2. Chiedi all&#39;amministratore **di confermare nella pagina** Abilità&#x200B;**che l&#39;abilità esiste, ha almeno un livello e non è stata eliminata.**
3. Per altri errori, segui [la risoluzione dei problemi](#troubleshoot-errors).

### Esempi

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills/41002?include=levels,levels.badge
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Per una risposta di esempio, vedere [Esempio di abilità B](#skill-example-b-resolve-the-levels).

## Endpoint 3

**GET/skillInterest/search**

Cerca le abilità attive per nome, in modo che un Allievo possa scegliere le abilità da aggiungere come interessi.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Allievo:read | 15 rpm |
| Amministrazione | amministratore:read | Non pubblicato |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `filter.skillInterestTypes` | query / stringa | Necessario | Entrambi | Consentito: `ADMIN_DEFINED`, `INDUSTRY_ALIGNED` |
| `nameStartsWith` | query / stringa | Facoltativo | Entrambi | Testo da cercare nei nomi delle abilità |
| `page[cursor]` | query / stringa | Facoltativo | Entrambi | Cursore da `links.next` della pagina precedente |
| `page[limit]` | query / numero intero | Facoltativo; `10` | Entrambi | Record per pagina. Usa 10 o meno |

### Comportamento e dipendenze

- Vengono restituite solo **abilità attive** per entrambi i tipi di interesse. Le abilità ritirate non vengono visualizzate.
- `ADMIN_DEFINED` esegue la ricerca nelle abilità dell&#39;account. `INDUSTRY_ALIGNED` esegue la ricerca nell&#39;elenco delle abilità del settore e richiede che le abilità allineate al settore siano abilitate per l&#39;account. In caso contrario, la richiesta restituisce HTTP 400 con &quot;Le abilità allineate al settore non sono abilitate per questo account. Contatta il tuo amministratore.&quot; (scritto come restituito).
- Il riferimento API descrive la corrispondenza come nomi che contengono il testo, mentre il parametro è denominato `nameStartsWith`. La corrispondenza viene eseguita dal servizio di ricerca, quindi verifica con i nomi delle tue abilità e invia sempre almeno alcuni caratteri anziché basarti sui risultati di una ricerca vuota.
- I risultati hanno solo `id`, `type` (`skillInterestSearchResult`) e `name`. Nessun parametro `include`.
- Continua con `links.next`. Un collegamento a `next` viene restituito solo quando il servizio di ricerca segnala un&#39;altra pagina. Il cursore è opaco.
- Per `ADMIN_DEFINED` risultati, `id` è l’ID abilità account. Per i risultati di `INDUSTRY_ALIGNED`, passare `id` restituito all&#39;operazione di aggiunta esattamente come restituito e confermare il formato nell&#39;account di test prima di generare nuovi risultati.

**Operazione riuscita:** HTTP 200 con una matrice `skillInterestSearchResult`, che può essere vuota. **Errori tipici:** tipo di interesse mancante o errato, abilità allineate al settore non abilitate o token senza l&#39;ambito richiesto.

### Risoluzione di un errore di richiesta

1. Per &quot;Parametro mancante&quot; o `FIELD_TYPE_INCORRECT`, invia `filter.skillInterestTypes=ADMIN_DEFINED` o `INDUSTRY_ALIGNED` in lettere maiuscole.
2. Per il messaggio allineato al settore, chiedi all&#39;**Amministratore** di confermare che le abilità allineate al settore sono abilitate per l&#39;account. Usa `ADMIN_DEFINED` finché non lo sono.
3. Se non viene trovata alcuna competenza definita dall&#39;amministratore, chiedi all&#39;**amministratore** di verificare che sia attiva nella pagina **Abilità**.

### Esempi

```http
GET https://learningmanager.adobe.com/primeapi/v2/skillInterest/search?filter.skillInterestTypes=ADMIN_DEFINED&nameStartsWith=Data&page[limit]=10
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Risposta di esempio**

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/skillInterest/search?filter.skillInterestTypes=ADMIN_DEFINED&nameStartsWith=Data&page[limit]=10"
  },
  "data": [
    {"id": "41002", "type": "skillInterestSearchResult", "attributes": {"name": "Data Visualization"}},
    {"id": "41055", "type": "skillInterestSearchResult", "attributes": {"name": "Data Governance"}}
  ]
}
```

## Endpoint 4

**GET /users/{userId}/skillInterests**

Elenca le abilità scelte come interessi da un utente, per un tipo di interesse alla volta.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Allievo:read | 15 rpm |
| Amministrazione | amministratore:read | Non pubblicato |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `userId` | percorso/stringa | Necessario | Entrambi | L&#39;utente di cui si desidera definire gli interessi. Gli Allievi devono utilizzare il proprio ID |
| `filter.skillInterestTypes` | query / stringa | Necessario | Entrambi | Consentito: `ADMIN_DEFINED`, `INDUSTRY_ALIGNED` |
| `include` | query / stringa | Facoltativo | Entrambi | Risorse correlate, ad esempio `skill`, `userSkills` e `userSkills.skillLevel` |
| `page[offset]` | query / numero intero | Facoltativo; `0` | Entrambi | Indice iniziale dei record da restituire |
| `page[limit]` | query / numero intero | Facoltativo; `10` | Entrambi | Record per pagina. Il riferimento API indica un massimo di 10; un massimo di 100 è accettato senza `include` |
| `sort` | query / stringa | Facoltativo; `dateCreated` | Entrambi | Consentito: `dateCreated` (prima la meno recente), `-dateCreated` (prima la più recente) |

### Comportamento e dipendenze

- **Un tipo per richiesta.** Gli interessi definiti dall&#39;amministratore e allineati al settore non sono mai combinati. Per mostrare entrambi, invia due richieste.
- Il tipo `INDUSTRY_ALIGNED` richiede che le abilità allineate al settore siano abilitate per l&#39;account. Questo controllo viene eseguito prima di qualsiasi altro controllo, quindi la richiesta non riesce anche per un Allievo che legge i propri interessi.
- **I token degli Allievi sono autonomi.** L&#39;ID di un altro utente restituisce `USER_MISMATCH` (&quot;Utente non corrispondente&quot;).
- **Token amministratore:** un ID utente sconosciuto o inattivo non viene segnalato come errore. La risposta è una matrice vuota. Conferma l’utente con le API utente quando non è previsto un risultato vuoto.
- Il record `id` è l’ID abilità. `relationships.skill.data.id` è l’ID abilità dell’account per gli interessi definiti dall’amministratore e `external:<number>` per gli interessi allineati al settore.
- Gli interessi sulle competenze in pensione sono ancora restituiti. Controlla `state` abilità con `include=skill` se devi nasconderle.
- `userSkills` collega le abilità utente dell’Allievo per la stessa abilità. Viene restituito solo per gli interessi definiti dall’amministratore e può essere vuoto se l’Allievo non ha ancora compiuto progressi.
- `externalSkillName` viene restituito per gli interessi allineati al settore nelle risposte degli allievi, ma potrebbe mancare nelle risposte degli amministratori. Utilizza `include=skill` e leggi `name` abilità inclusa come fallback.
- Il riferimento API indica l’ordinamento in base al punteggio consigliato per alcuni oggetti di apprendimento. Ciò non vale nel caso di specie.

**Operazione riuscita:** HTTP 200 con una matrice `userSkillInterest`, che può essere vuota. **Errori tipici:** tipo di interesse mancante, abilità allineate al settore non abilitate, ID di un altro utente con token Allievo, dimensioni pagina o errori di inclusione.

### Risoluzione di un errore di richiesta

1. Per &quot;Parametro mancante&quot; o `FIELD_TYPE_INCORRECT`, aggiungere `filter.skillInterestTypes=ADMIN_DEFINED` o `INDUSTRY_ALIGNED`.
2. Per `USER_MISMATCH`, chiama `GET /user` con lo stesso token Allievo e utilizza tale ID.
3. Per il messaggio allineato al settore, chiedi all&#39;**Amministratore** di confermare che le abilità allineate al settore sono abilitate per l&#39;account.
4. Per ottenere un risultato di amministratore inaspettatamente vuoto, chiedere all&#39;**Amministratore** di confermare l&#39;utente in **Utenti** e che l&#39;Allievo abbia aggiunto interessi di questo tipo.

### Esempi

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[offset]=0&page[limit]=10&sort=-dateCreated&include=skill,userSkills
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/skillInterests?filter.skillInterestTypes=INDUSTRY_ALIGNED&page[limit]=10&include=skill
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Risposta di esempio (definita dall&#39;amministratore, abbreviata)**

```json
{
  "data": [
    {
      "id": "41002",
      "type": "userSkillInterest",
      "attributes": {
        "dateCreated": "2026-03-04T09:15:00.000Z"
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}},
        "user": {"data": {"id": "10234567", "type": "user"}},
        "userSkills": {"data": [{"id": "10234567_41002_1", "type": "userSkill"}]}
      }
    }
  ],
  "included": [
    {
      "id": "41002",
      "type": "skill",
      "attributes": {"name": "Data Visualization", "state": "Active"}
    },
    {
      "id": "10234567_41002_1",
      "type": "userSkill",
      "attributes": {"pointsEarned": 4, "dateCreated": "2026-02-11T08:00:00.000Z"}
    }
  ]
}
```

**Risposta di esempio (allineata al settore, abbreviata)**

```json
{
  "data": [
    {
      "id": "903417",
      "type": "userSkillInterest",
      "attributes": {
        "dateCreated": "2026-05-20T14:02:11.000Z",
        "externalSkillName": "Cloud Security"
      },
      "relationships": {
        "skill": {"data": {"id": "external:903417", "type": "skill"}},
        "user": {"data": {"id": "10234567", "type": "user"}}
      }
    }
  ]
}
```

## Punto finale 5

**POST /users/{userId}/skillInterest/{id}**

Aggiungi un’abilità agli interessi di un utente. Gli Allievi possono aggiungere interessi per se stessi; gli Amministratori possono aggiungerli per un utente nell’account.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Allievo:write | 15 rpm |
| Amministrazione | amministratore:write | Non pubblicato |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `userId` | percorso/stringa | Necessario | Entrambi | Utente per cui aggiungere l&#39;interesse. Gli Allievi devono utilizzare il proprio ID |
| `id` | percorso/stringa | Necessario | Entrambi | ID di abilità numerica semplice, senza prefisso `external:` |
| `filter.skillInterestTypes` | query / stringa | Necessario | Entrambi | Consentito: `ADMIN_DEFINED`, `INDUSTRY_ALIGNED`. Deve corrispondere al tipo di abilità in `id` |

**Corpo della richiesta: nessuno.** Questo POST utilizza valori di percorso e un parametro di query. Non inviare un corpo JSON.

### Ordine di convalida

I controlli seguenti vengono eseguiti in questo ordine. Il primo errore che non riesce determina l&#39;errore.

1. **Parametro di query obbligatorio:** un `filter.skillInterestTypes` mancante restituisce &quot;Parametro mancante&quot;.
2. **Autorizzazioni e valori consentiti:** un token senza ambito richiesto restituisce `UNAUTHORIZED_ACCESS` (HTTP 401). Un tipo di interesse che non è uno dei valori consentiti restituisce `FIELD_TYPE_INCORRECT`.
3. **Abilità allineate al settore abilitate:** solo per `INDUSTRY_ALIGNED`. Errore: &quot;Le abilità allineate al settore non sono abilitate per questo account. Contatta il tuo amministratore.&quot;
4. **La verifica autonoma dell’Allievo:** un token Allievo con ID di un altro utente restituisce `USER_MISMATCH`.
5. **Già aggiunto:** &quot;Questa abilità di interesse è già stata aggiunta per l’utente&quot;.
6. **L’abilità esiste:** &quot;ID abilità non valido&quot; quando l’ID non è un’abilità nell’account (definito dall’amministratore) o nell’elenco delle abilità del settore (allineato al settore).
7. **Elaborazione:** se non è possibile salvare l&#39;interesse, la risposta è &quot;L&#39;utente non è autorizzato ad aggiungere interessi di abilità&quot;, &quot;Si è verificato un errore interno durante la registrazione degli interessi di abilità per l&#39;utente specificato&quot;, &quot;L&#39;interesse di abilità non viene aggiunto per l&#39;utente&quot; o HTTP 401 con &quot;L&#39;utilizzo non è autorizzato a registrare gli interessi di abilità&quot; (scritto come restituito).

Tutti questi errori restituiscono HTTP 400, ad eccezione degli errori di autorizzazione che restituiscono HTTP 401.

### Comportamento e dipendenze

- **Le abilità definite dall&#39;amministratore ritirate ed eliminate non possono essere aggiunte come nuovi interessi.** Richiesta rifiutata con HTTP 400. Scegli ID attivi da `GET /skillInterest/search` o `GET /skills?filter.activeSkillsOnly=true`.
- Utilizza lo stesso tipo di interesse utilizzato per trovare l’abilità. Un ID abilità definito dall’amministratore e inviato con `INDUSTRY_ALIGNED` viene confrontato con l’elenco di abilità del settore e potrebbe non riuscire o fare riferimento a un’abilità diversa.
- L’API non conferma separatamente che l’utente di destinazione di un amministratore esiste ed è attivo. Conferma l’utente con le API utente prima di aggiungervi gli interessi.
- Non esiste una chiave di prevenzione duplicati e la richiesta non è ideale: inviarla di nuovo dopo che il successo restituisce &quot;già aggiunto&quot;.

**Operazione riuscita:** HTTP 200 con un **corpo vuoto**. La risposta non contiene il nuovo interesse.

### Aggiungere un interesse per un Allievo di prova

**Prima del test:**

- **Ruolo e autorizzazione:** selezionare **Allievo** con un token Allievo:write per l’ID dello stesso Allievo o **Amministratore** con un token Amministratore:write.
- **ID da sostituire:** sostituire `10234567` con l’ID utente dell’Allievo di prova (da `GET /user` per un token Allievo) e `41002` con un ID abilità attivo da `GET /skillInterest/search`.
- **Prerequisiti:** l’abilità è attiva nell’account, l’Allievo non ha già questo interesse e per `INDUSTRY_ALIGNED` l’Amministratore ha confermato che sono abilitate le abilità allineate al settore.

Gli ID di esempio sono segnaposto e non funzioneranno nell’account così come sono scritti.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/10234567/skillInterest/41002?filter.skillInterestTypes=ADMIN_DEFINED
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Nessun corpo della richiesta.

**Confermare il risultato:** chiamare `GET /users/10234567/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&sort=-dateCreated&page[limit]=10` e verificare la presenza di una voce il cui `id` è `41002`. Per un interesse allineato al settore, utilizzare `filter.skillInterestTypes=INDUSTRY_ALIGNED` e cercare `relationships.skill.data.id` `external:<id>`.

### Risoluzione di un errore di richiesta

1. In &quot;già aggiunto&quot;, leggi gli interessi dell’Allievo; l’interesse è già presente e non è necessario alcun cambiamento.
2. Per &quot;ID abilità non valido&quot;, copia l’ID da `GET /skillInterest/search` utilizzando lo stesso tipo di interesse. Chiedi all&#39;**Amministratore** di confermare che l&#39;abilità definita dall&#39;amministratore esiste in questo account.
3. Per `USER_MISMATCH`, utilizza l’ID dell’Allievo di `GET /user`.
4. Per il messaggio allineato al settore, chiedi all&#39;**Amministratore** di confermare che le abilità allineate al settore sono abilitate per l&#39;account.
5. Per HTTP 400 con titolo &quot;NON CONSENTITO&quot; e `source.info` &quot;L’utente non è autorizzato ad aggiungere interessi relativi alle abilità&quot;, chiedi all’**Amministratore** di verificare se Esplora abilità è abilitato per la selezione degli interessi degli Allievi. Per il messaggio di elaborazione HTTP 401, chiedere all&#39;**Amministratore dell&#39;integrazione** di controllare le autorizzazioni dell&#39;applicazione.
6. Per HTTP 400 con titolo &quot;Si è verificato un errore interno&quot; e `source.info` &quot;Questa abilità di interesse non è stata aggiunta per l’utente&quot;, controlla che l’abilità selezionata definita dall’amministratore sia attiva; non ritentare un’abilità ritirata o eliminata non modificata. Per altri errori di elaborazione, leggi gli interessi dell’Allievo prima di decidere se riprovare.

## Punto finale 6

**DELETE /users/{userId}/skillInterest/{id}**

Rimuovere un’abilità dagli interessi di un utente.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Allievo:write | 15 rpm |
| Amministrazione | amministratore:write | Non pubblicato |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `userId` | percorso/stringa | Necessario | Entrambi | Utente da cui rimuovere l&#39;interesse. Gli Allievi devono utilizzare il proprio ID |
| `id` | percorso/stringa | Necessario | Entrambi | ID di abilità numerica semplice, senza prefisso `external:` |
| `filter.skillInterestTypes` | query / stringa | Necessario | Entrambi | Consentito: `ADMIN_DEFINED`, `INDUSTRY_ALIGNED` |

**Corpo della richiesta: nessuno.**

### Ordine di convalida

1. `filter.skillInterestTypes` mancante: &quot;Parametro mancante&quot;.
2. Autorizzazioni e valori consentiti: `UNAUTHORIZED_ACCESS` (HTTP 401) o `FIELD_TYPE_INCORRECT`.
3. Abilità allineate al settore abilitate (solo `INDUSTRY_ALIGNED`).
4. Verifica automatica Allievo: `USER_MISMATCH`.
5. Interesse presente: &quot;Questa abilità di interesse non viene aggiunta per l’utente&quot; quando l’utente non ha questo interesse.
6. Abilità esistente: &quot;ID abilità non valido&quot;.

### Comportamento e dipendenze

- La rimozione di un interesse non modifica le abilità utente, i crediti, i distintivi o le iscrizioni dell’Allievo.
- **HTTP 200 con un corpo vuoto viene restituito una volta superati i controlli, anche se la rimozione non può essere completata in seguito.** Confermare sempre il risultato con una lettura.
- Se si invia nuovamente la richiesta dopo una rimozione riuscita, viene restituito il messaggio &quot;Questa abilità di interesse non è stata aggiunta per l’utente&quot;.

### Rimozione di un interesse per un Allievo che partecipa al test

**Prima del test:** utilizzare lo stesso ruolo, le stesse autorizzazioni e le stesse regole ID dell&#39;operazione di aggiunta. Sostituisci `10234567` con l’ID dell’Allievo di prova e `41002` con un ID interesse di `GET /users/{userId}/skillInterests`.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/10234567/skillInterest/41002?filter.skillInterestTypes=ADMIN_DEFINED
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Nessun corpo della richiesta.

**Confermare il risultato:** leggere gli interessi dell&#39;Allievo con lo stesso tipo di interesse e verificare che `41002` non sia più presente nell&#39;elenco. Se è ancora presente nell’elenco, attendi brevemente e rileggi prima di ripetere l’operazione di DELETE.

### Risoluzione di un errore di richiesta

1. In &quot;Questa abilità di interesse non viene aggiunta per l’utente&quot;, leggi gli interessi dell’Allievo. L&#39;interesse non è presente, quindi non è necessario apportare alcuna modifica. Verificare inoltre di aver utilizzato il tipo di interesse corretto.
2. Per &quot;ID abilità non valido&quot;, copia l’ID dall’elenco degli interessi dell’Allievo.
3. Per `USER_MISMATCH` o il messaggio allineato al settore, seguire gli stessi passaggi dell&#39;operazione di aggiunta.

## Punto finale 7

**GET /users/{userId}/userSkills**

Elenca i record delle abilità di un utente, uno per livello di abilità, con i crediti acquisiti e le date dei risultati.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Allievo:read | 20 rpm |
| Amministrazione | amministratore:read | Non pubblicato |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `userId` | percorso/stringa | Necessario | Entrambi | L&#39;utente di cui desideri le abilità. Gli Allievi devono utilizzare il proprio ID |
| `include` | query / stringa | Facoltativo | Entrambi | Risorse correlate, ad esempio `skill`, `skillLevel`, `learningObject` e `learnerBadge` |
| `page[offset]` | query / numero intero | Facoltativo; `0` | Entrambi | Indice iniziale dei record da restituire |
| `page[limit]` | query / numero intero | Facoltativo; `10` | Entrambi | Record per pagina. Il riferimento API indica un massimo di 10; un massimo di 100 è accettato senza `include` |
| `sort` | query / stringa | Facoltativo; `dateAchieved` | Entrambi | Consentito: `dateAchieved` (prima la meno recente), `-dateAchieved` (prima la più recente) |
| `ids` | query / matrice | Facoltativo | Entrambi | Fino a 10 ID di abilità utente appartenenti all’utente del percorso. Il paging non viene applicato quando viene inviato `ids` |
| `restrictPageLimitIncludes` | query / booleano | Facoltativo; `false` | Entrambi | Non ha alcun effetto. Lascialo disattivato |

### Comportamento e dipendenze

- **I token degli Allievi sono autonomi.** L&#39;ID di un altro utente restituisce `USER_MISMATCH` (&quot;Utente non corrispondente&quot;).
- **Ogni ID in `ids` deve iniziare con l&#39;ID dell&#39;utente del percorso**, per entrambi i ruoli. In caso contrario, la richiesta restituisce `INCORRECT_FIELD_VALUE` con &quot;Alcuni degli ID non appartengono all&#39;utente&quot;. Gli ID con l’utente corretto ma che non esistono vengono omessi senza errori.
- **Un record per livello di abilità.** Un utente può avere un record per un livello senza crediti o data di raggiungimento. I record senza `dateAchieved` sono elencati dopo i record con data.
- **Token amministratore:** una richiesta di elenco amministratore per un utente che non è nell&#39;account può restituire `OBJECT_DOESNT_EXIST`. Le richieste con `ids` non controllano l&#39;utente.
- Il riferimento API indica l’ordinamento in base al punteggio consigliato per alcuni oggetti di apprendimento. Ciò non vale nel caso di specie.

**Operazione riuscita:** HTTP 200 con una matrice `userSkill`, che può essere vuota per un utente senza abilità. **Errori tipici:** ID di un altro utente con un token Allievo, ID appartenenti a un altro utente, più di 10 ID, dimensioni pagina o errori di inclusione.

### Risoluzione di un errore di richiesta

1. Per `USER_MISMATCH`, chiama `GET /user` con il token dell’Allievo e utilizza tale ID.
2. Per &quot;Alcuni degli ID non appartengono all&#39;utente&quot;, copiare gli ID dalla risposta all&#39;elenco dell&#39;utente.
3. Se mancano le abilità previste, chiedi all’**Amministratore** di verificare che l’abilità sia assegnata all’Allievo o mappata all’apprendimento a cui è iscritto l’Allievo e chiedi all’**Autore** di controllare **Impostazioni > Abilità corso** nel corso.

### Esempi

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills?page[offset]=0&page[limit]=10&sort=-dateAchieved&include=skill,skillLevel
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills?ids=10234567_41002_1,10234567_41002_2
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Risposta di esempio (abbreviata)**

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills?page[offset]=0&page[limit]=10&sort=-dateAchieved&include=skill,skillLevel"
  },
  "data": [
    {
      "id": "10234567_41002_1",
      "type": "userSkill",
      "attributes": {
        "pointsEarned": 10,
        "dateCreated": "2026-02-11T08:00:00.000Z",
        "dateAchieved": "2026-04-02T16:45:10.000Z"
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}},
        "skillLevel": {"data": {"id": "41002_1", "type": "skillLevel"}},
        "user": {"data": {"id": "10234567", "type": "user"}},
        "learningObject": {"data": [{"id": "course:5503321", "type": "learningObject"}]}
      }
    },
    {
      "id": "10234567_41002_2",
      "type": "userSkill",
      "attributes": {
        "pointsEarned": 6.5,
        "dateCreated": "2026-04-02T16:45:10.000Z"
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}},
        "skillLevel": {"data": {"id": "41002_2", "type": "skillLevel"}},
        "user": {"data": {"id": "10234567", "type": "user"}},
        "learningObject": {"data": [{"id": "learningProgram:88012", "type": "learningObject"}]}
      }
    }
  ],
  "included": [
    {"id": "41002", "type": "skill", "attributes": {"name": "Data Visualization", "state": "Active"}},
    {"id": "41002_1", "type": "skillLevel", "attributes": {"level": "1", "name": "Beginner", "maxCredits": 10}},
    {"id": "41002_2", "type": "skillLevel", "attributes": {"level": "2", "name": "Proficient", "maxCredits": 25}}
  ]
}
```

Il primo record ha un `dateAchieved`, quindi viene raggiunto il livello 1. Il secondo ha ottenuto 6,5 dei 25 crediti richiesti per il livello 2 e non ha `dateAchieved`, quindi è in corso.

## Punto finale 8

**GET /users/{userId}/userSkills/{id}**

Leggi un record di abilità utente.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Allievo:read | 15 rpm |
| Amministrazione | amministratore:read | Non pubblicato |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `userId` | percorso/stringa | Necessario | Entrambi | Utente a cui appartiene il record. Gli Allievi devono utilizzare il proprio ID |
| `id` | percorso/stringa | Necessario | Entrambi | ID delle abilità utente, ad esempio `10234567_41002_1` |
| `include` | query / stringa | Facoltativo | Entrambi | Risorse correlate, ad esempio `skill`, `skillLevel`, `learningObject` e `learnerBadge` |

### Comportamento e dipendenze

- La prima parte di `id` deve essere il percorso `userId`. In caso contrario, la richiesta restituisce `USER_MISMATCH`, anche per i token di amministratore.
- I token degli Allievi possono leggere solo i propri record. L&#39;ID di un altro utente restituisce `USER_MISMATCH`.
- Un ID ben formato che non esiste per questo utente restituisce HTTP 400 con `code` `OBJECT_DOESNT_EXIST`.
- Copia l’ID da una risposta all’elenco. Non crearlo da abilità e ID livello a meno che tu non abbia confermato l’esistenza del record.

**Operazione riuscita:** HTTP 200 con una risorsa `userSkill` e `included` quando richiesto.

### Risoluzione di un errore di richiesta

1. Per `USER_MISMATCH`, controlla che l’ID inizi con lo stesso ID utente del percorso e, per un token Allievo, che sia l’ID del chiamante di `GET /user`.
2. Per `OBJECT_DOESNT_EXIST`, elenca le abilità dell&#39;utente e copia un ID esistente.
3. Se l’Allievo deve disporre di questo livello, chiedi all’**Amministratore** di controllare l’assegnazione delle abilità dell’Allievo e all’**Autore** di controllare i crediti assegnati al relativo apprendimento.

### Esempi

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills/10234567_41002_1?include=skillLevel,skillLevel.badge,learnerBadge
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Quando l’Allievo ha ottenuto il badge del livello, `data.relationships.learnerBadge.data` collega un `userBadge`. Leggilo tramite `included` e mantieni il suo ID esattamente come restituito. `skillLevel.badge` restituisce la definizione del badge configurato, che esiste indipendentemente dal fatto che l’allievo l’abbia guadagnato o meno.

## Risoluzione degli errori

Controlla lo stato della risposta e i dettagli dell&#39;errore. Gli errori restituiscono un oggetto JSON con `status`, `title` e in genere `source.info`. Solo `OBJECT_DOESNT_EXIST` imposta anche `code`. Le risposte che provengono da un gateway davanti all’API possono avere un corpo diverso o nessun JSON.

L’API restituisce HTTP 400 per ogni errore ad eccezione dei problemi di autorizzazione e accesso, che restituiscono HTTP 401. Gli stati 403, 404, 405, 406, 415, 429 e 5xx provengono dal gateway.

**Importante:** una risposta 400 descrive un problema con la richiesta o i dati. Se lo invii nuovamente senza modifiche, restituisce lo stesso risultato. Correggi prima la richiesta; per POST o DELETE, leggi gli interessi dell’Allievo prima di riprovare.

### Problema con il token di accesso o l&#39;autorizzazione (`UNAUTHORIZED_ACCESS`, HTTP 401)

1. Verificare che la richiesta invii `Authorization: Bearer <access-token>`, che il token non sia scaduto e che sia stato emesso per l&#39;account e l&#39;area geografica che si sta chiamando.
2. Controllare la tabella delle autorizzazioni dell&#39;endpoint. Un token Allievo non può chiamare un’operazione con autorizzazioni di amministratore e un token Amministratore non può chiamarla con autorizzazioni Allievo. Un token a cui sono stati concessi solo ambiti di lettura non può aggiungere o rimuovere interessi.
3. Chiedi all&#39;**Amministratore dell&#39;integrazione** di aprire **Applicazioni**, selezionare l&#39;applicazione e confermare i relativi ambiti Allievo o Amministratore. Chiedere all&#39;amministratore **di confermare che la persona che ha autorizzato l&#39;applicazione disponga del ruolo richiesto e di un account attivo.**
4. Chiama `GET /user` con il token per confermare chi ha effettuato l&#39;accesso. Non è necessario modificare l’Autore.

### Tipo di interesse richiesto mancante (parametro mancante)

1. Aggiungi `filter.skillInterestTypes=ADMIN_DEFINED` o `filter.skillInterestTypes=INDUSTRY_ALIGNED`. È obbligatorio nelle operazioni di ricerca, elenco degli interessi, aggiunta e rimozione. Il nome del parametro viene visualizzato in `source.info`.
2. Non è necessaria alcuna modifica dell’interfaccia utente di Amministratore o Autore.

### Un valore non è uno dei valori consentiti (`FIELD_TYPE_INCORRECT`)

1. Leggi `source.info`, che mostra il parametro e i valori inviati.
2. Utilizzare i valori consentiti dalla tabella endpoint esattamente, nello stesso caso di lettere: `ADMIN_DEFINED` e `INDUSTRY_ALIGNED` per i tipi di interesse e `name`/`-name`, `dateCreated`/`-dateCreated` o `dateAchieved`/`-dateAchieved` per l&#39;ordinamento.
3. Nessuna modifica dell&#39;interfaccia utente può abilitare un valore non elencato.

### Le abilità allineate al settore non sono abilitate (&quot;Le abilità allineate al settore non sono abilitate per questo account...&quot;)

1. Usa `ADMIN_DEFINED` per ora o nascondi l&#39;opzione allineata al settore nella tua applicazione.
2. Chiedi all&#39;**Amministratore** di confermare se le abilità allineate al settore sono abilitate per l&#39;account. In tal caso, l’amministratore può contattare il supporto tecnico di Adobe Learning Manager.
3. Riprovare dopo che l&#39;amministratore ha confermato la modifica. Il modello di account del riferimento API elenca anche `enableExternalSkills`, che può aiutare l&#39;applicazione a decidere se visualizzare l&#39;opzione.

### L&#39;utente non corrisponde (`USER_MISMATCH`)

1. Per un token Allievo, chiama `GET /user` e utilizza tale ID nel percorso. Le richieste degli Allievi per gli interessi e le competenze degli utenti sono autonome.
2. Per `GET /users/{userId}/userSkills/{id}`, controlla che l&#39;ID inizi con lo stesso ID utente del percorso, per entrambi i ruoli.
3. Chiedi all’**Amministratore** di confermare l’Allievo previsto in **Utenti**. Non è necessario modificare l’Autore.

### Alcuni ID non appartengono all&#39;utente (`INCORRECT_FIELD_VALUE`)

1. Copia gli ID delle abilità dell’utente dalla risposta all’elenco dello stesso utente. Ciascuno deve iniziare con l&#39;ID dell&#39;utente del percorso.
2. Rimuovi gli ID degli altri utenti e invia nuovamente la richiesta. Non è necessaria alcuna modifica dell’interfaccia utente.

### Record non disponibile (`OBJECT_DOESNT_EXIST`, HTTP 400)

1. Controllare l’host e l’account regionali, quindi copiare l’ID da una risposta a un elenco autorizzato. Un record mancante restituisce HTTP 400 e non 404.
2. Per un’abilità, chiedi all’**Amministratore** di confermare nella pagina **Abilità** che esiste in questo account, che ha almeno un livello e che non è stata eliminata.
3. Per le abilità di un utente, elenca le abilità dell’utente e verifica che il record esista. Per una richiesta di elenco degli amministratori, chiedere all&#39;**amministratore** di confermare l&#39;utente in **utenti**.

### Abilità non valida (&quot;ID abilità non valido&quot;)

1. Utilizza il solo ID numerico e lo stesso tipo di interesse utilizzato per trovare l’abilità. Non inviare il prefisso `external:`.
2. Copia l’ID da `GET /skillInterest/search` per un’aggiunta o dall’elenco degli interessi dell’Allievo per una rimozione.
3. Chiedi all&#39;**Amministratore** di confermare che in questo account esiste un&#39;abilità definita dall&#39;amministratore. Un ID non numerico può anche restituire &quot;Errore generico. Controlla il tuo input.&quot;; correggi l&#39;ID invece di riprovare.

### L&#39;interesse esiste già o non è presente

1. &quot;Questa abilità di interesse è già stata aggiunta per l’utente&quot; significa che l’aggiunta non è necessaria. &quot;Questa abilità di interesse non viene aggiunta per l’utente&quot; indica che l’abilità di interesse non è presente nella rimozione o che hai utilizzato un tipo di interesse diverso.
2. Leggi gli interessi dell’Allievo con ogni tipo di interesse per confermare lo stato corrente.
3. Non è necessaria alcuna modifica dell’interfaccia utente.

### Impossibile salvare l’interesse (&quot;all’utente non è consentito aggiungere interessi di abilità&quot;, &quot;si è verificato un errore interno per registrare gli interessi di abilità per l’utente specifico&quot; o &quot;l’utilizzo non è autorizzato a registrare gli interessi di abilità&quot;)

1. Leggi gli interessi dell’Allievo per verificare se sono stati salvati.
2. Chiedere all&#39;**Amministratore dell&#39;integrazione** di confermare l&#39;ambito di scrittura dell&#39;applicazione e all&#39;**Amministratore** di confermare che l&#39;utente di destinazione è attivo nell&#39;account.
3. Se il messaggio di errore interno continua per un utente e un’abilità validi e attivi, contatta il supporto Adobe Learning Manager con la richiesta e la risposta redatta.

### Dimensioni pagina troppo grandi (`PAGE_LIMIT_OVER_MAX`)

1. Imposta `page[limit]=10` e riprova. Le richieste con `include` sono limitate a 10. Le richieste senza `include` accettano fino a 100 negli elenchi di offset.
2. Nessuna modifica apportata dall’Amministratore o dall’Autore può aumentare il limite.

### Troppi ID (BAD_REQUEST, &quot;il numero massimo di ID che possono essere passati contemporaneamente è 10&quot;)

1. Invia al massimo 10 ID separati da virgole per richiesta, contando i valori ripetuti.
2. Suddividere le ricerche più grandi in batch. Nessuna impostazione dell&#39;interfaccia utente aumenta questo limite.

### Un valore di pagina negativo (BAD_REQUEST, &quot;Bad request&quot;. controlla url, parametri e intestazioni&quot;)

1. Utilizzare numeri interi uguali o superiori a zero per `page[offset]` e `page[limit]`.
2. Verificare la codifica URL delle parentesi in `page[offset]` e `page[limit]` se lo strumento le modifica.

### Percorso di inclusione non valido (`MODEL_PATH_DOESNT_EXIST` o `TOO_LONG_MODEL_PATH`)

1. Rimuovere `include` e confermare che la chiamata di base funzioni.
2. Aggiungi un nome di relazione alla volta utilizzando i nomi in [Includi supporto per tutte le 8 operazioni sulle abilità](#include-support-for-all-8-skill-operations). Usa `levels`, non `skillLevels`, per un’abilità.
3. Mantenete ogni tracciato fino a un massimo di sette segmenti. Se un percorso valido non restituisce dati correlati, chiedere all&#39;**Amministratore** di controllare i livelli e i distintivi dell&#39;abilità.

### Le richieste sono limitate (HTTP 429, dal gateway)

1. Sospendi e segui `Retry-After` quando viene restituito. Le tariffe degli Allievi sono al minuto.
2. Chiedere all&#39;**Amministratore dell&#39;integrazione** di verificare la presenza di processi paralleli e altre applicazioni che utilizzano lo stesso account.
3. Riprova con un ritardo limitato. Per POST e DELETE, leggi gli interessi dell’Allievo prima di inviare nuovamente la modifica.

### Impossibile completare la richiesta (HTTP 5xx, `ERROR_INTERNAL` o `ERROR_OTHER`)

1. Registra lo stato, il messaggio e l’ora della richiesta. Rimuovi token e dati personali prima di condividere la diagnostica.
2. Per POST e DELETE, leggi gli interessi dell’Allievo per vedere se la modifica è diventata effettiva prima di ripeterla.
3. Se il problema persiste, contatta il supporto Adobe Learning Manager con la richiesta e la risposta redatta.

### Risultati vuoti o abilità mancante

1. Per `GET /skills`, controlla `filter.activeSkillsOnly` e `filter.excludeSkillInterest`. Abilità allineate al settore e competenze senza livelli non sono mai elencate.
2. Per gli interessi, selezionare il tipo di interesse; ogni richiesta restituisce un solo tipo. Per una richiesta di amministratore, confermare l&#39;ID utente, poiché un utente sconosciuto restituisce un elenco vuoto.
3. Per le abilità utente, chiedi all&#39;**Amministratore** di controllare l&#39;assegnazione delle abilità dell&#39;Allievo e all&#39;**Autore** di controllare i crediti assegnati in **Impostazioni > Abilità corso**. Se un Allievo ha completato un corso ma non ha raggiunto un livello, confronta i crediti acquisiti con quelli richiesti dal livello, ad esempio in un report Trascrizione Allievo che include i dati sulle abilità.

### Esempio di risposta

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {
    "info": "41099",
    "debugInfo": "RequestId : <request-id> : RequestUrl : <request-url>"
  }
}
```

Le risposte POST e DELETE riuscite hanno un corpo vuoto. Non analizzarli come JSON.

## Note importanti sull’utilizzo

1. **Le definizioni, l&#39;avanzamento e gli interessi sono risorse diverse.** Utilizza `skills` per le definizioni, `userSkills` per l’avanzamento e il raggiungimento e `skillInterests` per ciò che un Allievo desidera sviluppare.
2. **Il ruolo di amministratore non è un superset del ruolo di Allievo.** Ogni operazione controlla separatamente il ruolo del chiamante e l&#39;utente nel percorso.
3. **Le chiamate degli Allievi sono autonome** per interessi e abilità degli utenti. Utilizza `GET /user` per ottenere l&#39;ID del chiamante.
4. **Le abilità ritirate vengono restituite per impostazione predefinita** in `GET /skills` e `GET /skills/{id}` e possono essere aggiunte come interessi. Filtra con `filter.activeSkillsOnly=true` o utilizza l&#39;operazione di ricerca, che restituisce solo abilità attive.
5. **Le abilità senza livelli non vengono restituite** da alcuna operazione di abilità.
6. **Le abilità allineate al settore non sono abilità dell&#39;account.** Non vengono mai visualizzati in `/skills`, utilizzano `external:` ID nelle relazioni e richiedono l&#39;impostazione dell&#39;account.
7. **Le abilità importate da un provider di contenuti sono abilità definite dall&#39;amministratore.**
8. **`filter.excludeSkillInterest`utilizza gli interessi del chiamante,** ed è ignorato quando `ids` viene inviato.
9. **Invia l’ID nudo delle abilità** per aggiungere o rimuovere un interesse. L&#39;API aggiunge il prefisso `external:`.
10. **Un DELETE riuscito non è una prova di rimozione.** Confermare con una lettura.
11. **Gli interessi non hanno una chiave di prevenzione duplicati.** Leggi lo stato corrente dopo un risultato non chiaro.
12. **`pointsEarned`sono crediti di abilità,** non i punti di gamification dell’Allievo.
13. **`dateAchieved`è assente fino al raggiungimento del livello.**
14. **Un badge di livello non è un badge acquisito.** Usa `learnerBadge` per il premio ottenuto.
15. **Dimensioni pagina:** utilizza 10. Negli elenchi di offset senza `include` è possibile utilizzare fino a 100. Qualsiasi inclusione limita la pagina a 10.
16. **ID batch:** al massimo 10 per richiesta.
17. **I cursori e gli offset non sono checkpoint di sincronizzazione.**
18. **I record mancanti restituiscono HTTP 400**, non 404, e gli errori non sono sempre presenti in `meta`.
19. **Le letture dell&#39;amministratore per un utente sconosciuto possono restituire un elenco vuoto** anziché un errore.

### Note sul riferimento API

| Argomento | Testo di riferimento API | Comportamento effettivo |
| --- | --- | --- |
| Massimo `page[limit]` | 10 | 10 con `include`; fino a 100 senza `include` negli elenchi di offset |
| Ricerca corrispondenza | &quot;contiene il nome della query di input&quot; | Il parametro è `nameStartsWith`. La corrispondenza viene eseguita dal servizio di ricerca |
| `filter.excludeSkillInterest` | Esclude interesse abilità | Esclude gli interessi del chiamante. Ignorato con `ids` |
| Filtro dello stato delle abilità | Non descritto | Le abilità ritirate vengono restituite a meno che `filter.activeSkillsOnly=true` |
| Abilità senza livelli | Non descritto | Mai restituito |
| `restrictPageLimitIncludes` | Descrizione segnaposto | Non ha effetto |
| `userSkill.dateCreated` | &quot;Data di creazione degli interessi delle abilità&quot; | Data di creazione del record delle abilità dell’utente |
| `externalSkillName` | &quot;associato a un oggetto di apprendimento&quot; | Nome dell’abilità allineata al settore in un interesse |
| `skillLevel.type` | Elencato | Non restituito |
| Ordinare le descrizioni | Punteggio consigliato menzione | Vengono applicati solo gli ordinamenti di data o nome elencati |
| Modello di errore | `meta.error` e `meta.detail` | Livello principale `status`, `title`, `source` e talvolta `code` |
| DELETE riuscito | 200 | 200 con un corpo vuoto, anche quando non è stato possibile completare la rimozione |

### Comportamento dell’interfaccia utente e comportamento dell’API

| Osservazione dell’interfaccia utente | Interpretazione API | Azione corretta |
| --- | --- | --- |
| La pagina Abilità contiene schede Attive e Ritirate. | `GET /skills` restituisce entrambi per impostazione predefinita | Usa `filter.activeSkillsOnly=true` per abilità attive |
| Un Allievo vede &quot;In corso&quot; e &quot;2 su 10 raggiunti&quot; | `pointsEarned` rispetto a `maxCredits`, senza `dateAchieved` | Calcola l’avanzamento da questi due valori |
| Un livello mostra un&#39;immagine badge | `skillLevel.badge` è il badge configurato | Usa `userSkill.learnerBadge` per il badge guadagnato |
| Le abilità di LinkedIn Learning o Go1 importate vengono visualizzate nella pagina Abilità | Sono abilità definite dall&#39;amministratore | Usa `ADMIN_DEFINED` |
| L’app di amministrazione può creare, ritirare ed eliminare abilità | Le API delle abilità sono di sola lettura per le definizioni | Apportare modifiche alle definizioni nell’app per amministratori |

## Creare flussi di lavoro comuni

### Dashboard delle abilità degli Allievi

1. Chiama `GET /user` con il token dell’Allievo e mantieni l’ID utente restituito.
2. Chiama `GET /users/{userId}/userSkills?page[limit]=10&sort=-dateAchieved&include=skill,skillLevel` e segui `links.next` finché non raggiungi una pagina vuota.
3. Per ogni record, risolvere `skillLevel` e `skill` in `included` per (tipo, id). Mostra il nome dell’abilità, il nome del livello e `pointsEarned` rispetto a `maxCredits`.
4. Contrassegna un livello come raggiunto solo quando è presente `dateAchieved`.
5. Per mostrare il relativo apprendimento, aggiungi `learningObject` all’inclusione e leggi il nome e il tipo di ogni oggetto di apprendimento da `included`.

**Dipendenze:** abilità con livelli e crediti, apprendimento mappato sui livelli di abilità e iscrizioni dell’Allievo. **Evitare:** di considerare i punti di gamification come crediti di abilità o di elencare `GET /skills` come abilità dell’Allievo.

### Selettore interesse Allievo

1. Leggi gli interessi correnti dell’Allievo per ogni tipo supportato: `ADMIN_DEFINED` e `INDUSTRY_ALIGNED` solo quando è abilitato per l’account.
2. Come tipo di Allievo, chiama `GET /skillInterest/search` con `nameStartsWith` e il tipo selezionato. Nascondi risultati già disponibili per l’Allievo.
3. Quando l’Allievo seleziona un risultato, chiama `POST /users/{userId}/skillInterest/{id}` con il risultato `id` e lo stesso tipo. Nessun corpo inviato.
4. Leggi nuovamente gli interessi per confermare la modifica e aggiornare la schermata.
5. Per rimuovere un interesse, chiamare `DELETE` con `id` dell&#39;interesse e digitare, quindi leggere di nuovo per confermare.

Per un semplice selettore definito dall’amministratore, un token Allievo può anche utilizzare `GET /skills?filter.activeSkillsOnly=true&filter.excludeSkillInterest=true` per elencare le abilità attive che l’Allievo non ha ancora scelto.

**Dipendenze:** abilità attive e impostazione allineata al settore per `INDUSTRY_ALIGNED`. **Evitare:** l&#39;invio del prefisso `external:`, l&#39;invio di un corpo o il presupposto che una risposta DELETE indichi che l&#39;interesse è stato rimosso.

### Report sulle abilità amministrative

1. Con un token amministratore in un backend attendibile, elenca le definizioni di abilità con `GET /skills?page[limit]=10&include=levels`.
2. Per ogni utente nell&#39;ambito, elenca le abilità utente con `page[limit]=10` e un include o fino a 100 per pagina senza un include e una ricerca di livello separata dal passaggio 1.
3. Aggiungi abilità utente a livelli per `relationships.skillLevel.data.id` e abilità per `relationships.skill.data.id`.
4. Avvia una nuova analisi per ogni esecuzione pianificata, rimuovi i duplicati per tipo e ID e accelera le richieste.
5. Limita gli utenti autorizzati a visualizzare il report e rimuovi i dati personali dai registri.

**Dipendenze:** amministratore:read, elenco di utenti dalle API utente. **Evitare:** salvataggio degli offset come posizioni di sincronizzazione ed esposizione del backend a ID utente arbitrari.

### Seminare gli interessi di un Allievo da un backend amministrativo

1. Conferma l’utente di destinazione con le API utente e conferma l’elenco di abilità approvate.
2. Leggi gli interessi correnti dell’Allievo in modo da aggiungere solo quelli mancanti.
3. Chiama l&#39;operazione POST una volta per ogni abilità con l&#39;amministratore :write. Considera &quot;già aggiunto&quot; come nessuna modifica necessaria.
4. Leggi nuovamente gli interessi e registra il risultato.

**Dipendenze:** un motivo aziendale approvato, amministratore:write, abilità attive. **Evita:** di aggiungere interessi nelle abilità ritirate o di riprovare dopo un timeout senza leggere prima.

## Risoluzione dei problemi e preparazione per l’avvio

### Tabella per la risoluzione dei problemi

| Sintomo | Probabile spiegazione/azione |
| --- | --- |
| Un Allievo non può leggere le abilità di un altro Allievo | Gli interessi e le abilità degli utenti sono autonomi per i token degli Allievi |
| Le abilità ritirate vengono visualizzate in un selettore | Invia `filter.activeSkillsOnly=true` o utilizza l&#39;operazione di ricerca |
| Un’abilità esiste nell’app di amministrazione ma non viene restituita | Non ha livelli, è stato eliminato o è un’abilità allineata al settore |
| `GET /skills/{id}` restituisce 400 per un ID dall&#39;aspetto valido | L’abilità non ha livelli, appartiene a un altro account o non esiste |
| `excludeSkillInterest` non nasconde gli interessi di un Allievo per un Amministratore | Utilizza gli interessi del chiamante; filtra nell&#39;applicazione |
| `excludeSkillInterest` non ha alcun effetto con `ids` | Viene ignorato quando viene inviato `ids` |
| Ogni richiesta allineata al settore non riesce | Le abilità allineate al settore non sono abilitate per l’account |
| L’aggiunta di un interesse restituisce &quot;ID abilità non valido&quot; | Tipo di interesse errato, prefisso `external:` inviato o abilità non presente nell’account o nell’elenco del settore |
| Aggiunta di un rendimento interessi &quot;già aggiunto&quot; | L&#39;interesse esiste; non è necessario alcun cambiamento |
| DELETE ha restituito 200 ma l’interesse è ancora elencato | Impossibile completare la rimozione. Leggere di nuovo e riprovare |
| Un interesse allineato al settore non ha `externalSkillName` | Usa `include=skill` e leggi il nome dell’abilità inclusa |
| Un interesse non ha `userSkills` | L’Allievo non ha ancora alcun progresso per quell’abilità o l’interesse è allineato al settore |
| Un&#39;abilità utente ha crediti ma non `dateAchieved` | Livello in corso |
| Un Allievo ha completato un corso ma non ha raggiunto un livello | I crediti guadagnati sono inferiori ai crediti richiesti del livello |
| `PAGE_LIMIT_OVER_MAX` con `include` | Le richieste con `include` sono limitate a 10 |
| L&#39;ultimo collegamento `next` restituisce una pagina vuota | Previsto quando il totale è un multiplo delle dimensioni della pagina |
| Un elenco degli interessi degli amministratori è vuoto | L&#39;ID utente potrebbe essere errato; non viene restituito alcun errore per un utente sconosciuto |
| Una risposta POST o DELETE vuota interrompe l&#39;analisi JSON | Le risposte di esito positivo non hanno alcun corpo |

### Prima di andare in diretta

Utilizza l’elenco di controllo seguente in un account di prova che rappresenta i flussi di lavoro dell’Allievo e dell’Amministratore.

- [ ] Correggere l&#39;host regionale, gli ambiti dell&#39;applicazione per ogni ruolo e un token Allievo per ogni Allievo di prova.
- [ ] abilità con uno, due e tre livelli; abilità ritirata e abilità con un badge di livello.
- [ ] `GET /skills` con e senza `filter.activeSkillsOnly`, con `ids` (incluso un ID sconosciuto) e con `include=levels,levels.badge`.
- [ ] `GET /skills/{id}` per un’abilità attiva, un’abilità ritirata e un ID sconosciuto.
- [ ] Cerca con tipi di interesse, testo breve e lungo e almeno due pagine.
- [ ] Elenco di interessi per ogni tipo, con ID dello studente e ID di un altro utente e richiesta dell&#39;amministratore per un utente sconosciuto.
- [ ] Aggiungere e rimuovere un interesse per entrambi i tipi; aggiungere due volte; rimuovere due volte; confermare ogni modifica con una lettura.
- [ ] richieste allineate al settore con l&#39;impostazione abilitata e disabilitata, se sono disponibili entrambi gli stati.
- [ ] abilità utente con livelli raggiunti e in corso, `ids` batch con ID di un altro utente e l&#39;operazione di dettaglio con un ID non corrispondente.
- [ ] Dimensioni pagina 10 con `include`, pagine più grandi senza `include`, ultime pagine vuote e rilevamento dei collegamenti ripetuti.
- [ ] Gestione degli errori per i corpi HTTP 400 e 401, errori del gateway senza JSON, corpi riusciti vuoti e `Retry-After`.
- [ ] Nessun token, segreto client o dati Allievo nel codice client, nei registri, negli URL o nelle analisi.

## Domande frequenti

**`GET /skills` restituisce le abilità assegnate a un Allievo?**
N. Restituisce le definizioni di abilità dell’account per qualsiasi chiamante. Utilizza `GET /users/{userId}/userSkills` per le abilità di un Allievo.

**Perché nei miei risultati è presente un’abilità ritirata?**
Le abilità ritirate vengono restituite per impostazione predefinita. Invia `filter.activeSkillsOnly=true` oppure utilizza l&#39;operazione di ricerca, che restituisce solo le abilità attive.

**Perché manca un&#39;abilità dall&#39;app di amministrazione?**
Le abilità senza livelli non vengono restituite e le abilità allineate al settore non fanno mai parte di `/skills`. Chiedi all’Amministratore di controllare i livelli e lo stato dell’abilità.

**Differenza tra `ADMIN_DEFINED` e `INDUSTRY_ALIGNED`**
Le abilità definite dall’amministratore sono le abilità dell’account, incluse quelle importate da un provider di contenuti. Le abilità allineate al settore provengono dall&#39;elenco delle abilità del settore, richiedono l&#39;impostazione dell&#39;account e sono identificate con un prefisso `external:` nelle relazioni.

**Posso aggiungere un interesse con un corpo JSON o in blocco?**
N. Ogni POST aggiunge un interesse utilizzando i valori di percorso e il parametro di query richiesto, senza corpo.

**L’aggiunta di un interesse assegna crediti agli Allievi o li iscrive?**
N. Gli interessi non cambiano i crediti, le iscrizioni, le abilità degli utenti o i distintivi.

**Perché DELETE ha restituito 200 ma l&#39;interesse è ancora presente?**
La risposta corretta viene restituita una volta superati i controlli, anche se la rimozione non può essere completata. Leggi nuovamente gli interessi e riprova una volta se necessario.

**Un amministratore può utilizzare `filter.excludeSkillInterest` per un Allievo?**
N. Utilizza sempre gli interessi del chiamante. Leggi gli interessi dell’Allievo e filtra nell’applicazione.

**Come si mostra l&#39;avanzamento verso un livello?**
Confrontare `userSkill.pointsEarned` con `maxCredits` del livello. Il livello viene raggiunto quando è presente `dateAchieved`.

**`pointsEarned` sono i punti di gamification dell’Allievo?**
N. Sono i crediti relativi alle abilità acquisiti per quel livello.

**Come trovo il distintivo guadagnato da un Allievo per un livello?**
Includi `learnerBadge` (e `learnerBadge.badge` per la definizione) nell’abilità utente. `skillLevel.badge` è solo il badge configurato.

**È possibile creare personalmente un ID abilità utente?**
Copia ID dalle risposte. L’ID combina l’utente, la competenza e il livello, ma un record esiste solo quando l’utente dispone di tale livello.

**È possibile utilizzare un cursore o un offset per recuperare solo le modifiche dall&#39;ultima esecuzione?**
N. Avviare una nuova analisi per ogni esecuzione e rimuovere i duplicati per tipo e ID.

**Perché per un record mancante viene visualizzato HTTP 400 anziché 404?**
L&#39;API segnala record mancanti come HTTP 400 con `code` `OBJECT_DOESNT_EXIST`.

## Risorse aggiuntive

Continua a creare la tua integrazione con queste risorse Adobe Learning Manager:

- [Manuale per sviluppatori: autenticazione, modelli API, parametri ed esempi](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual).
- [Riferimento API Swagger per area geografica](#test-in-the-swagger-api-reference). Selezionare il ruolo corrispondente all&#39;applicazione.
- [Creazione e modifica di abilità e livelli](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/skills-levels).
- [Abilità e livelli per gli Allievi](https://experienceleague.adobe.com/en/docs/learning-manager/using/learner/skills-levels).
- [Importare abilità da origini esterne](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/import-skills-external-sources).
- [Impossibile ottenere un’abilità dopo aver completato un corso](https://experienceleague.adobe.com/en/docs/learning-manager/using/knowledge-base/skill-not-achieved).

Per un errore persistente, contatta il supporto Adobe Learning Manager con l&#39;endpoint, l&#39;account e gli ID record interessati, lo stato della risposta e i dettagli dell&#39;errore redatto. Non includere mai token di accesso o segreti client.
