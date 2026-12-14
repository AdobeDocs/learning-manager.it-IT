---
title: API del gruppo utenti di Adobe Learning Manager - Guida per gli sviluppatori
description: Organizza i gruppi di Allievi e gestisci i flussi di lavoro supportati per l’iscrizione ai gruppi di utenti.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: user group
guide_version: v3
endpoint_count: 12
http_methods:
  - GET
  - POST
  - PUT
  - DELETE
source-git-commit: ec9f7b8592f2b85937b45ed504c2c1465c9f8977
workflow-type: tm+mt
source-wordcount: '15326'
ht-degree: 3%
---

# API dei gruppi di utenti Adobe Learning Manager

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
| `FIELD_TYPE_INCORRECT` | `Field Type incorrect` |
| `BAD_REQUEST` | `Bad request. Check url, params and headers` |
| `ERROR_INTERNAL`, `ERROR_OTHER` | `An internal error occurred` |

Organizza i gruppi di Allievi e mantiene gli abbonamenti ai gruppi supportati allineati con le tue applicazioni, utilizzando le API dei gruppi di utenti Adobe Learning Manager. Recupera gruppi, crea gruppi personalizzati con un set iniziale di utenti, aggiorna i dettagli del gruppo e aggiungi o rimuovi membri diretti tramite richieste sincrone o asincrone.

Questa guida descrive le 12 operazioni in **gruppo di utenti** nel riferimento API. In questo documento vengono descritti separatamente l’accesso di Allievi e Amministratori, i formati delle richieste, i limiti delle informazioni correlate, la configurazione dell’account e la risoluzione dei problemi.

**Prima di iniziare:** Registra l&#39;applicazione con le autorizzazioni OAuth richieste. Utilizzare un account di test e gruppi di test per creare, aggiornare, modificare l&#39;appartenenza ed eliminare. Tutti gli ID di esempio e gli UUID sono valori fittizi e vengono sostituiti con valori autorizzati dell’account. Esempi illustrano le forme richiesta e risposta, non la promessa che una richiesta avrà esito positivo con i valori di esempio.

## Sommario

1. [Ambito e mappa delle risorse](#scope-and-resource-map)
2. [Riferimento rapido e matrice dei ruoli](#quick-reference-and-role-matrix)
3. [Configurazione dell’amministratore e dell’integrazione](#administrator-and-integration-setup)
4. [Autenticazione, aree geografiche e sicurezza in scrittura](#authentication-regions-and-write-safety)
5. [Richieste, impaginazione, ordinamento e include](#requests-pagination-sorting-and-includes)
6. [Riferimento campo risorsa](#resource-field-reference)
7. [Endpoint 1: GET /userGroups](#endpoint-1)
8. [Endpoint 2: POST /userGroups](#endpoint-2)
9. [Endpoint 3: GET /userGroups/search](#endpoint-3)
10. [Endpoint 4: GET /userGroups/{id}](#endpoint-4)
11. [Endpoint 5: PUT /userGroups/{id}](#endpoint-5)
12. [Endpoint 6: DELETE /userGroups/{id}](#endpoint-6)
13. [Endpoint 7: POST /userGroups/{id}/users](#endpoint-7)
14. [Endpoint 8: DELETE /userGroups/{id}/users](#endpoint-8)
15. [Endpoint 9: POST /async/userGroups/{id}/users](#endpoint-9)
16. [Endpoint 10: DELETE /async/userGroups/{id}/users](#endpoint-10)
17. [Endpoint 11: GET /userGroups/{userGroupId}/userGroups](#endpoint-11)
18. [Endpoint 12: GET /users/{userId}/userGroups](#endpoint-12)
19. [Tenere traccia del completamento asincrono](#track-asynchronous-completion)
20. [Risoluzione degli errori](#troubleshoot-errors)
21. [Note importanti sull’utilizzo](#important-usage-notes)
22. [Creare flussi di lavoro comuni](#build-common-workflows)
23. [Preparazione per l&#39;avvio](#prepare-for-launch)
24. [Domande frequenti](#faq)
25. [Risorse aggiuntive](#additional-resources)

## Ambito e mappa delle risorse

Un gruppo di utenti organizza gli utenti in un gruppo di destinatari. Un gruppo può essere utilizzato da altri flussi di lavoro ALM, ad esempio condivisione di cataloghi, consigli, creazione di report o assegnazioni di apprendimento. La creazione o l’adesione a un gruppo non stabilisce di per sé che un Allievo possa accedere a un catalogo o sia iscritto a un corso di formazione specifico.

| Risorsa o concetto | Significato | Distinzione importante |
| --- | --- | --- |
| `userGroup` | Un gruppo identificato dall’ID gruppo specifico dell’account. | Un gruppo non è un profilo utente o un’iscrizione |
| Gruppo generato automaticamente | Gruppo gestito da ruoli di sistema o attributi utente | Queste API non consentono di riscrivere le regole o di renderle modificabili |
| Gruppo personalizzato | Un gruppo creato dall&#39;amministratore | Gli aggiornamenti dei metadati supportati e l’eliminazione dei gruppi richiedono un gruppo personalizzato modificabile |
| Iscritto diretto | Un utente incluso esplicitamente nell’elenco degli utenti diretti del gruppo. | L’iscrizione diretta è diversa dall’iscrizione ereditata tramite i gruppi inclusi |
| Gruppo incluso | Gruppo utilizzato come parte dei criteri di appartenenza di un altro gruppo | L&#39;endpoint del gruppo figlio restituisce figli immediati, non una gerarchia ricorsiva completa |
| Utente o gruppo escluso | Eccezione configurata nei criteri del gruppo | La rimozione di un utente diretto tramite queste API non crea un’esclusione |
| `userGroupSearchResult` | Risultato della ricerca di un gruppo leggero | Leggere i dettagli del gruppo per recuperare gli attributi di gruppo completi |
| Richiesta asincrona | Un batch di modifica dell&#39;iscrizione inviato | Un `event_id` immediato conferma l&#39;invio; il completamento viene segnalato separatamente |

L&#39;interfaccia utente di amministrazione supporta i set di inclusione, i set di esclusione e le regole di combinazione di gruppi oltre ai corpi di scrittura in questa guida. Non inviare criteri non documentati, ID gruppo invece di ID utente o indirizzi e-mail in un campo di identificatore utente.

**L&#39;API correlata esterna al tag** `GET /userGroups/{userGroupId}/users` appartiene alla famiglia di API **utente**. Si tratta di una lettura di appartenenza dell&#39;amministratore ed è utile per confermare l&#39;appartenenza effettiva. Questa guida di 12 operazioni non contiene operazioni aggiuntive. Le relative autorizzazioni e la paginazione devono essere verificate nel riferimento User API.

## Riferimento rapido e matrice dei ruoli

I percorsi seguenti sono relativi all&#39;host regionale dell&#39;account seguito da `/primeapi/v2`. I nomi dei parametri e dei tasti JSON fanno distinzione tra maiuscole e minuscole. Non supportato indica che l’operazione non è pubblicata per quel ruolo; se si sostituisce l’ID dello studente, non è disponibile un’operazione dell’amministratore.

| # | Funzionamento | Contesto Allievo | Contesto amministratore | Operazione completata |
| --- | --- | --- | --- | --- |
| 1 | `GET /userGroups` | Non supportato | `admin:read` | 200, elenco dei gruppi |
| 2 | `POST /userGroups` | Non supportato | `admin:write` | 201, gruppo creato |
| 3 | `GET /userGroups/search` | Non supportato | `admin:read` | 200, elenco dei risultati della ricerca |
| 4 | `GET /userGroups/{id}` | Non supportato | `admin:read` | 200, gruppo |
| 5 | `PUT /userGroups/{id}` | Non supportato | `admin:write` | 200, gruppo aggiornato |
| 6 | `DELETE /userGroups/{id}` | Non supportato | `admin:write` | 204, nessun corpo della risposta |
| 7 | `POST /userGroups/{id}/users` | Non supportato | `admin:write` | 204, nessun corpo della risposta |
| 8 | `DELETE /userGroups/{id}/users` | Non supportato | `admin:write` | 204, nessun corpo della risposta |
| 9 | `POST /async/userGroups/{id}/users` | Non supportato | `admin:write` | 200, identificatore di presentazione |
| 10 | `DELETE /async/userGroups/{id}/users` | Non supportato | `admin:write` | 200, identificatore di presentazione |
| 11 | `GET /userGroups/{userGroupId}/userGroups` | Non supportato | `admin:read` | 200, gruppi figlio diretti |
| 12 | `GET /users/{userId}/userGroups` | `learner:read`, solo se stesso | `admin:read`, destinazione con ambito account | 200, elenco dei gruppi |

### Tariffe e autorizzazioni

| Operazione e ruolo | Frequenza specifica dell&#39;operazione pubblicata |
| --- | --- |
| Aggiunta asincrona, Amministratore | 500 richieste all&#39;ora |
| Rimozione asincrona, Amministratore | 500 richieste all&#39;ora |
| Gruppi di utenti, Allievo | 15 richieste al minuto |
| Tutte le altre combinazioni di operazioni/ruoli in questa guida | Non pubblicato; ciò non significa utilizzo illimitato |

Gli ambiti OAuth sono concessioni di applicazioni, non ruoli account. Un Amministratore di integrazione registra l’applicazione e ne seleziona gli ambiti; i controlli effettivi per utente, account, ruolo e operazioni del token sono ancora validi. L’accesso come Amministratore non è un superset universale del comportamento dell’Allievo. In particolare, `filter.announcedGroupsOnly` è pubblicato solo per la lettura dell’iscrizione degli allievi.

## Configurazione dell’amministratore e dell’integrazione

### Preparare gruppi e utenti

1. In qualità di **Amministratore**, seleziona **Utenti > Gruppi di utenti**. Identifica il gruppo desiderato e se è generato automaticamente o personalizzato.
2. Per un nuovo gruppo nell’interfaccia utente, seleziona **Aggiungi**, immetti il nome e la descrizione e configura i criteri **Includi Allievi** e **Escludi Allievi**. Utilizzare l&#39;interfaccia utente quando sono necessarie regole di inclusione, esclusione o AND/OR basate su gruppi non rappresentate da questi organismi di scrittura pubblici.
3. Confermare gli utenti di destinazione in **Utenti** e la popolazione interna o esterna appropriata. Le richieste API utilizzano ID utente numerici rappresentati come stringhe, non indirizzi e-mail o UUID definiti dal cliente.
4. Per la creazione di API, scegli tra 1 e 100 utenti ATTIVI distinti nello stesso account. I gruppi esistenti possono avere più membri; il limite iniziale per l&#39;utente è 100, non la dimensione massima del gruppo.
5. Prima di modificare un gruppo esistente, confermarne lo stato corrente, la modificabilità, le inclusioni dirette e l’appartenenza ereditata. Un utente visualizzato nell&#39;elenco dei membri effettivi non deve essere incluso direttamente.
6. Se una directory, un&#39;integrazione HR, un&#39;importazione CSV o un altro processo di amministratore controlla gli attributi utente, coordina le modifiche con quel proprietario. Le modifiche agli attributi possono influire sui gruppi generati automaticamente e sui gruppi che dipendono da essi.

Leggi [Gruppi di utenti in Adobe Learning Manager](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/user-management/user-group) per i flussi di lavoro di inclusione ed esclusione supportati dall&#39;interfaccia utente.

### Registra l’applicazione

1. In qualità di **Amministratore di integrazione**, apri **Applicazioni > Registra**.
2. Registra l&#39;applicazione con i domini di reindirizzamento e le autorizzazioni necessarie per le operazioni pianificate. Seleziona Accesso in lettura/scrittura amministratore solo per flussi di lavoro amministrativi attendibili.
3. Salva l’applicazione e completa il flusso di autorizzazione OAuth per l’account previsto e il ruolo effettivo.
4. Mantieni i token amministrativi su un back-end affidabile. Non esporre un servizio di inoltro che consente a un chiamante non attendibile di inviare gruppi arbitrari o ID utente con il token amministratore.

Un Autore non ottiene l’autorizzazione per modificare un gruppo in quanto possiede corsi di formazione che utilizzano il gruppo. Coinvolgi un Autore solo per controllare la pubblicazione del corso di formazione, il contenuto del catalogo o altri prerequisiti del contenuto per il flusso di lavoro di apprendimento a valle.

### Dipendenze di configurazione

| Controllo proprietario e interfaccia utente | Perché è importante | Cosa non sostituiscono queste API |
| --- | --- | --- |
| Amministratore: Utenti > Gruppi di utenti | Stato del gruppo, stato personalizzato e generato automaticamente, utenti diretti, regole di inclusione ed esclusione | Editor completo delle regole di gruppo |
| Amministratore: utenti | Correggere account, identità utente e stato ATTIVO per gli utenti della creazione iniziale | Registrazione degli utenti, attivazione o gestione dell&#39;identità |
| Amministratore: Cataloghi > catalogo selezionato > Condividi internamente | Il pubblico con cui è condiviso un catalogo | Creazione, abilitazione o pubblicazione di contenuti del catalogo |
| Amministratore: Annunci > Consiglio | Consigli pubblicati o pianificati per il gruppo | Pubblicazione di ogni tipo di annuncio |
| Amministratore di integrazione: applicazioni | Ambito applicazione OAuth e autorizzazione account | Concessione dei ruoli di account semplicemente modificando una richiesta |
| Amministratore di integrazione: Webhook | URL di destinazione, autenticazione, eventi di attivazione, attivazione e test per risultati asincroni | Trattamento dell’invio come iscrizione completata |
| Autore o Amministratore proprietario dei contenuti: dettagli della formazione | Contenuto e prerequisiti dell’istanza per un’assegnazione o un consiglio successivo | Autorizzazioni gruppo di utenti o gestione diretta dell’iscrizione |

### Prepara la gestione del completamento asincrono

In qualità di **Amministratore di integrazione**, seleziona **Webhook > Aggiungi webhook**. Configura l&#39;URL di destinazione, il metodo di autenticazione supportato, gli eventi trigger pertinenti e **Stato attivazione**. Utilizzare **Test Webhook** per testare la connettività del listener, quindi completare una richiesta di appartenenza all&#39;account di test reale e verificarne il callback.

Gli eventi di completamento sono:

- `RESPONSE:ASYNCAPI_USERGROUP_USER_ADDED`
- `RESPONSE:ASYNCAPI_USERGROUP_USER_REMOVED`

Un test di connettività webhook riuscito non è la prova che un determinato batch di appartenenza sia stato completato. Vedere [Monitoraggio del completamento asincrono](#track-asynchronous-completion).

## Autenticazione, aree geografiche e sicurezza in scrittura

### Prova nel riferimento API Swagger

Utilizza l’area assegnata del tuo account per le richieste di autorizzazione e API. I collegamenti seguenti forniscono punti di ingresso regionali; non si supponga che la selezione di un’area diversa sposti il proprio account o che ogni area abbia un comportamento identico.

| Area Conto | Informazioni di riferimento sulle API Swagger | Host API |
| --- | --- | --- |
| USA | [Aprire il riferimento API USA](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Aprire il riferimento API UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Aprire il riferimento API APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Francia | [Aprire il riferimento API France](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. Aprire il riferimento per l&#39;area del conto. In **Seleziona ruolo**, scegli **Allievo** o **Amministratore** per l’operazione che intendi utilizzare.
2. Selezionare **Autorizza** e autorizzare l&#39;account corrispondente. Il selettore di ruolo modifica il riferimento visualizzato, ma non le autorizzazioni di un token esistente.
3. Espandere **gruppo utenti**, aprire l&#39;operazione e immettere i valori richiesti. Per una richiesta di supporto del corpo, utilizza il suo esempio JSON autonomo dopo aver sostituito gli ID fittizi e il testo.
4. Seleziona **Prova!**. Invia una richiesta reale e può modificare o eliminare un gruppo o modificarne l’iscrizione.
5. Inspect **Richiedi URL**, il valore **Curl** generato, lo stato HTTP e la risposta. Confermare l&#39;host regionale e il metodo/percorso esatto. Non condividere mai il valore Curl generato o la risposta senza rimuovere token, informazioni personali e dati sensibili dei gruppi.

Utilizzare un account di prova per le modifiche. Gli esempi di richieste statunitensi in questa guida illustrano il percorso e la forma. Sostituire l&#39;host quando l&#39;account utilizza un&#39;altra area e controllare il riferimento di tale area prima dell&#39;uso.

### Intestazioni

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Per le richieste con un corpo JSON, invia anche:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

Il riferimento API pubblica questo tipo di supporto per le operazioni in questa guida. Utilizzare le intestazioni e la forma del corpo dell&#39;operazione anziché presupporre l&#39;applicazione di un esempio JSON generale di un&#39;altra famiglia API.

### Privacy e modifiche sicure

I nomi dei gruppi e l&#39;appartenenza possono rivelare la struttura organizzativa o le informazioni personali. Limita le esportazioni e i registri agli scopi approvati. Non esporre i token di amministratore, i profili di membri completi, le credenziali del webhook o i dettagli della richiesta di diagnostica.

Prima di una scrittura, registra il gruppo, gli utenti e l’azione nell’applicazione. Dopo un timeout ambiguo, controlla l&#39;invio o l&#39;appartenenza prima di riprovare. Un ID di correlazione non è una promessa di prevenzione della richiesta di duplicati. Evitate modifiche simultanee allo stesso gruppo quando sono necessari risultati prevedibili e rileggete lo stato finale.

L’eliminazione di un gruppo è diversa dall’eliminazione degli utenti. La modifica dell’iscrizione a un gruppo è diversa dall’iscrizione o dall’annullamento dell’iscrizione. Controllare le dipendenze di catalogo, consiglio, assegnazione e reporting a valle prima di modificare un pubblico di produzione.

## Richieste, impaginazione, ordinamento e include

### Formati corpo

| Funzionamento | Formato richiesta | Regola chiave |
| --- | --- | --- |
| Crea gruppo | JSON flat: `name`, `description` facoltativo, array `data` obbligatorio | Ogni identificatore è `{"type":"user","id":"48213"}`; nessun wrapper `attributes` |
| Aggiorna gruppo | JSON flat: `name` e/o `description` | Non includere `data`, anche come matrice vuota |
| Aggiungi/rimuovi membri diretti | Oggetto JSON con una matrice `data` | Questo include le richieste di iscrizione DELETE |
| Aggiunta/rimozione asincrona membri | Oggetto JSON con `data` obbligatorio e `metadata` facoltativo | L&#39;invio restituisce `event_id`. Lo stato finale è separato |
| GET operations e DELETE group | Nessun corpo | Utilizza il percorso pubblicato e i parametri della query |

In questo tag non sono presenti operazioni di scrittura o PATCH di sola query. Le operazioni PUT e di membership DELETE meritano gli stessi passaggi di preparazione e conferma del corpo di POST.

**Nota di riferimento API:** il modello di corpo generato può mostrare campi `id/type/attributes` in stile risorsa anche se il relativo esempio utilizza un corpo piatto. Utilizzare i corpi specifici dell&#39;operazione in questa guida. Una risposta `userGroup` non è un payload di creazione o aggiornamento.

### Paginazione e ordinamento

| Elenco | Paginazione | Predefinito | Ordina valori |
| --- | --- | --- | --- |
| Gruppi di conti | Scostamento | `page[offset]=0`, `page[limit]=10` | `name`, `-name`, `dateCreated`, `-dateCreated` |
| Ricerca di gruppo | Cursore | Nessun cursore iniziale; `page[limit]=10` | `name`, `-name` |
| Gruppi figlio immediati | Scostamento | `page[offset]=0`, `page[limit]=10` | `name`, `-name`, `dateCreated`, `-dateCreated` |
| Gruppi di utenti, entrambi ruoli supportati | Scostamento | `page[offset]=0`, `page[limit]=10` | `name`, `-name` |

L&#39;ordinamento predefinito è `name`. Un segno meno iniziale richiede un ordine decrescente. Non sostituire gli ordinamenti ID API utente o punteggi dei consigli non supportati.

Inizia con una chiamata pulita e una pagina di dimensioni pari a 10. Segui `links.next` quando viene restituito, mantenendo account, utente, ruolo, ordinamento e filtri. Gli elenchi Scostamento possono restituire una pagina completa finale seguita da una pagina vuota. Controllare i metadati di risposta e evitare collegamenti ripetuti. Le modifiche apportate durante un&#39;analisi possono spostare i risultati; eseguire la quadratura in base al tipo di risorsa e all&#39;ID invece di assumere uno snapshot stabile.

Per la ricerca, passare il cursore restituito all&#39;interno della stessa sequenza di richieste. **Un cursore non è un checkpoint di sincronizzazione durevole, un feed di eliminazione o un flusso di modifica esattamente una volta.** Avvia una nuova sequenza per una scansione successiva. Non costruire o decodificare un cursore di ricerca.

Il percorso `filter.announcedGroupsOnly=true` dell’Allievo ignora `page[offset]` e `page[limit]`: restituisce ogni gruppo idoneo in un’unica risposta e i valori di paging vengono visualizzati solo nei collegamenti della risposta. Non utilizzare tale risposta filtrata come esportazione a livello di account paginabile.

### Limiti e valori consentiti

| Elemento | Limite o comportamento | Guida all’integrazione |
| --- | --- | --- |
| Dimensioni pagina predefinite | 10 | Gli esempi mantengono questa dimensione di partenza portatile |
| Dimensioni pagina senza `include` | Fino a 100 per queste operazioni di elenco | Le descrizioni di riferimento possono ancora contenere 10; gestire una richiesta più grande rifiutata e ridurla a 10 |
| Valore query `include` non vuoto | Limite di pagine generico pari a 10; nessuna espansione supportata in questa famiglia | Ometti completamente `include` |
| `ids` nell&#39;elenco dei gruppi di account | Al massimo 10 ID separati da virgole | La paginazione viene ignorata; non combinare gli ID con filtri per il comportamento portatile |
| Utenti iniziali durante la creazione | 1-100 utenti ATTIVI distinti dallo stesso account | Non è consentito un numero massimo di membri in un gruppo |
| Batch utente asincrono | Per impostazione predefinita, fino a 20 identificatori | Mantenere i batch entro la dimensione documentata di 20 utenti |
| Metadati asincroni | Per impostazione predefinita, fino a 50 voci e 1.000 caratteri combinati chiave/valore | Utilizzare chiavi stringa e valori stringa non Null, con spazio per i dati di correlazione |
| Gruppi personalizzati attivi in un account | La creazione verifica un limite di 15.000 | Chiedere all’amministratore di esaminare i gruppi personalizzati inutilizzati prima di richiederne un altro |
| `filter.readOnly` | `true` o `false` | Pubblicati su elenchi di account e di gruppi secondari |
| `filter.states` | `Active` o `Deleted` | Un valore del filtro di stato pubblicato; con distinzione tra maiuscole e minuscole |
| `filter.announcedGroupsOnly` | Booleano, impostazione predefinita `false` | Pubblicato solo su richieste di gruppi di utenti Allievi |

I valori di offset e limite devono essere non negativi; utilizzare un limite positivo nelle richieste normali. Non è stato pubblicato alcuno scostamento massimo per tutta la famiglia. Non copiare il massimale di offset dell&#39;API utente o trattare l&#39;assenza di un massimale pubblicato come capacità di esportazione illimitata. Una pagina senza inclusione di grandi dimensioni non genera un limite batch di ID esplicito o di corpo di scrittura.

Gli ID numerici mancanti possono essere omessi dai risultati degli elenchi. Identificatori non validi, query non valide, errori di autorizzazione e record non disponibili non sono intercambiabili. Una risposta 200 vuota non prova che un catalogo, un utente o ogni ID gruppo richiesto sia valido.

### Includi supporto per operazione e ruolo

Nessuna operazione in questo tag pubblica `include`. I due modelli di risposta non hanno relazioni espandibili. La tabella distingue un&#39;operazione non supportata da un&#39;operazione supportata senza supporto di inclusione.

| Funzionamento | Gli Allievi includono il supporto | L’amministratore include il supporto |
| --- | --- | --- |
| `GET /userGroups` | Operazione non supportata | Non supportato |
| `POST /userGroups` | Operazione non supportata | Non supportato |
| `GET /userGroups/search` | Operazione non supportata | Non supportato |
| `GET /userGroups/{id}` | Operazione non supportata | Non supportato |
| `PUT /userGroups/{id}` | Operazione non supportata | Non supportato |
| `DELETE /userGroups/{id}` | Operazione non supportata | Non supportato |
| `POST /userGroups/{id}/users` | Operazione non supportata | Non supportato |
| `DELETE /userGroups/{id}/users` | Operazione non supportata | Non supportato |
| `POST /async/userGroups/{id}/users` | Operazione non supportata | Non supportato |
| `DELETE /async/userGroups/{id}/users` | Operazione non supportata | Non supportato |
| `GET /userGroups/{userGroupId}/userGroups` | Operazione non supportata | Non supportato |
| `GET /users/{userId}/userGroups` | Non supportato, solo se stesso | Non supportato |

Un valore `include` sconosciuto può essere inefficace anziché essere rifiutato in modo coerente. Non fare affidamento su di esso, prevedere una matrice `included` o tentare di recuperare i membri del gruppo utilizzando un percorso di inclusione inventato. Il limite di profondità di inclusione API generale non crea un percorso valido per queste risorse.

### Leggi le chiavi di risposta esatte

| Informazioni | Gruppo singolo | Elenco di gruppi o elenco di ricerca |
| --- | --- | --- |
| Risorsa primaria | `data` oggetto | Ogni voce nella matrice `data` |
| Identità risorsa | `data.type` e `data.id` | `data[index].type` e `data[index].id` |
| Valori ordinari | `data.attributes` | `data[index].attributes` |
| Continuazione | Richiesta di dettagli non di paging | `links.next` se presente |
| Collegamento risorse correlate | Nessuna relazione pubblicata su questi modelli | Nessuna relazione pubblicata su questi modelli |
| Oggetti correlati espansi | Nessuna espansione `included` supportata | Nessuna espansione `included` supportata |

`userCount` è un attributo, non un elenco di utenti. È stata immessa una matrice `data` del corpo di creazione, non una relazione di risposta. L&#39;asincronia `metadata` appartiene al batch inviato, non alla risorsa del gruppo.

Associa risorse di **(tipo, id)** durante la gestione di un archivio risorse. Un risultato di ricerca e un gruppo completo possono avere lo stesso ID ma tipi diversi: `userGroupSearchResult` rispetto a `userGroup`. Non sovrascrivere l’intero gruppo con il record di ricerca più piccolo solo perché gli ID corrispondono.

### Iniziate a pulire, quindi recuperate deliberatamente ulteriori informazioni

1. Recupera l&#39;operazione di elenco o dettaglio supportata senza `include`. Confermare il chiamante e leggere `type`, `id` e `attributes` primari.
2. Per un risultato della ricerca, utilizza l’ID gruppo restituito nell’operazione con i dettagli del gruppo amministratore. Questa è una richiesta autorizzata separata, non un&#39;espansione di inclusione.
3. Per i figli diretti, utilizzare l’endpoint del gruppo figlio. Non presumere che restituisca ogni discendente o crei una relazione di gruppo in JSON.
4. Per i membri effettivi, utilizzare l&#39;API utente amministratore `GET /userGroups/{userGroupId}/users` documentata separatamente. Un Allievo non può utilizzare un’inclusione per acquisire l’accesso di solo amministratore.
5. Se un attributo è assente, non produrre un valore predefinito o non concludere che l&#39;oggetto sottostante non esiste. Gestire i valori facoltativi e non disponibili e leggere la risorsa autorizzata appropriata.

In questa famiglia non sono presenti percorsi di inclusione nidificati o modelli di relazione polimorfici. La progressione corretta è una risposta pulita seguita da un’appropriata richiesta supportata, non un’inclusione più approfondita separata da punti.

Chiamata amministratore pulita:

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Risposta illustrativa abbreviata:

```json
{
  "data": {
    "id": "73120",
    "type": "userGroup",
    "attributes": {
      "name": "Safety cohort",
      "readOnly": false,
      "state": "Active",
      "userCount": 2
    }
  }
}
```

Leggi il nome del gruppo da `data.attributes.name`. Nessuna risposta è un collegamento `relationships.users` da espandere. L&#39;assenza di una chiave `relationships` non significa che il gruppo non abbia membri o dipendenze configurate.

## Riferimento campo risorsa

### Gruppo di utenti

| Posizione JSON | Tipo | Significato e avvertimento |
| --- | --- | --- |
| `id` | Stringa | ID gruppo restituito; non sostituire con nome, e-mail o UUID |
| `type` | Stringa | `userGroup` |
| `attributes.name` | Stringa | Nome gruppo |
| `attributes.description` | Stringa | Descrizione gruppo; può essere assente; il fallback della creazione memorizzata può utilizzare il nome |
| `attributes.dateCreated` | Stringa | Data e ora di creazione in formato ISO 8601, se restituita |
| `attributes.readOnly` | Booleano | Indica se il gruppo è di sola lettura; `false` da solo non stabilisce che ogni scrittura è consentita |
| `attributes.state` | Stringa | Valori pubblicati `Active` e `Deleted` |
| `attributes.userCount` | Intero | Conteggio dei membri del gruppo se fornito; non l’elenco degli utenti diretti, un segnale di completamento o un totale di paginazione |

Entrambi i riferimenti a ruoli supportati pubblicano gli stessi campi di gruppo, ma l&#39;accesso del chiamante, la selezione e la disponibilità dei valori sono ancora importanti. Non presumere che ogni risposta in scrittura includa lo stato, la data di creazione e il numero di utenti. Etichette di riferimento API `userCount` applicate. I client devono comunque gestirne l&#39;assenza e non devono utilizzarle per dimostrare il completamento di una richiesta asincrona.

È possibile scrivere solo i campi di creazione/aggiornamento documentati e le operazioni di iscrizione. I campi di risposta come `state`, `readOnly`, `dateCreated` e `userCount` non sono un&#39;interfaccia di aggiornamento generale. L&#39;eliminazione utilizza un&#39;operazione propria.

### Risultato della ricerca del gruppo di utenti

| Posizione JSON | Tipo | Significato e avvertimento |
| --- | --- | --- |
| `id` | Stringa | ID gruppo restituito dalla ricerca; utilizzalo per una richiesta di dettagli autorizzata |
| `type` | Stringa | `userGroupSearchResult`, non `userGroup` |
| `attributes.name` | Stringa | Nome risultato della ricerca |
| `attributes.type` | Stringa | Elencato nel riferimento ma mai compilato in un risultato di ricerca. Non richiederlo o dedurne le autorizzazioni |

La ricerca non restituisce la descrizione, lo stato, la modificabilità, il numero di membri o le relazioni complete del gruppo come record garantito. Leggere i dettagli del gruppo prima di offrire un&#39;opzione di scrittura.

### Identificatori asincroni

La risposta asincrona immediata è un oggetto flat con `event_id`. Non ha una busta `data` di gruppo. Il webhook utilizza `events[index].eventId` per la correlazione dell’evento e `events[index].data.status` per il risultato segnalato. Per l&#39;esempio di navigazione completo, vedere [Traccia completamento asincrono](#track-asynchronous-completion).

## Endpoint 1

**GET /userGroups**

`GET /userGroups` recupera i gruppi per l&#39;account. Usalo per selezionare un pubblico, ispezionare lo stato e la modificabilità o recuperare un piccolo set di ID gruppo noti. Non è un endpoint di individuazione Allievi.

| Contesto | Autorizzazione | Tariffa pubblicata | Disponibilità |
| --- | --- | --- | --- |
| Allievo | Nessuna per questa operazione | Non applicabile | Non supportato |
| Amministrazione | `admin:read` | Non pubblicato | Lettura gruppo con ambito account |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Significato e valori consentiti |
| --- | --- | --- | --- |
| `page[offset]` | Query/numero intero | Opzionale / 0 | Offset iniziale; non negativo |
| `page[limit]` | Query/numero intero | Opzionale/10 | Dimensioni pagina; usare 10 inizialmente; vedere la nota sul limite di esclusione |
| `ids` | ID separati da virgole/query | Facoltativo | Massimo 10 ID gruppo; la paginazione ordinaria non viene rispettata se fornita |
| `sort` | Query/stringa | Facoltativo / `name` | `name`, `-name`, `dateCreated`, `-dateCreated` |
| `filter.readOnly` | Query/stringa | Facoltativo | `true` per gruppi di sola lettura; `false` per gruppi modificabili |
| `filter.states` | Query/stringa | Facoltativo | `Active` o `Deleted` |
| `catalogId` | Query/stringa | Facoltativo | Limita la selezione ai gruppi associati al catalogo |
| Corpo della richiesta | Nessuno | Non applicabile | Non inviare JSON per questo GET |

### Richiesta e risposta pulite

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups?page[limit]=10
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Risposta 200 abbreviata illustrativa:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/userGroups?page[offset]=0&page[limit]=10"
  },
  "data": [
    {
      "id": "73120",
      "type": "userGroup",
      "attributes": {
        "name": "Safety cohort",
        "description": "Learners included in the safety onboarding cohort",
        "dateCreated": "2026-01-15T09:00:00.000Z",
        "readOnly": false,
        "state": "Active",
        "userCount": 2
      }
    }
  ]
}
```

Chiamata filtrata per gruppi modificabili attivi:

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups?filter.readOnly=false&filter.states=Active&sort=name&page[limit]=10
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Chiamata ID nota, separata da filtro e paging:

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups?ids=73120,73121
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Paginazione, ordinamento e include

Utilizza il paging offset per un elenco normale e segui `links.next` se presente. L’ordinamento predefinito è crescente; sono supportati anche gli ordinamenti data di creazione. Le richieste con `ids` ignorano il paging ordinario. Nessuna espansione `include` supportata.

**Nota sulla combinazione di parametri:** i filtri possono essere ignorati quando si specifica `ids`. Non dipendere da `ids` combinato con `catalogId`, `filter.readOnly` o `filter.states` per applicare la selezione. Utilizza una ricerca solo ID e analizza gli attributi restituiti o effettua una richiesta filtrata separata. I filtri non sono un limite di autorizzazione.

### Errori, avvertenze e conferma

- Troppi ID, dimensioni di pagina non valide, valori di paging negativi e valori di ordinamento/filtro non supportati sono errori di richiesta. Vedere [Errori di query e di paginazione](#query-and-pagination-errors).
- Un ID numerico valido senza un gruppo di conti corrispondente può essere omesso dal risultato di un ID. Confronta gli ID richiesti con gli ID restituiti; non considerare un elenco parziale come prova del fatto che sono stati trovati tutti.
- Un elenco filtrato da catalogo vuoto non è una prova che l&#39;ID catalogo era valido. Confermate il catalogo separatamente.
- Senza `filter.states`, l&#39;elenco include i gruppi nello stato Eliminato. Specificare `filter.states=Active` quando il flusso di lavoro richiede gruppi attivi.
- Un conteggio dei gruppi non è un elenco di membri diretti. Utilizza l’API utente correlata quando hai bisogno di membri effettivi.

1. **Sviluppatore:** confermare i parametri, i valori, le dimensioni della pagina e il ruolo esatti. Riprovare solo dopo aver corretto una richiesta non valida.
2. **Amministratore:** controlla **Utenti > Gruppi di utenti** e controlla la configurazione **Condividi internamente** del catalogo selezionato se viene utilizzato `catalogId`.
3. **Amministratore di integrazione:** controllare le autorizzazioni dell&#39;applicazione quando la richiesta non è autorizzata. Un Autore non può concedere l’accesso in lettura al gruppo.

## Endpoint 2

**POST /userGroups**

`POST /userGroups` crea un gruppo personalizzato modificabile con un elenco di utenti diretti iniziale. Non crea un gruppo generato automaticamente né accetta i criteri di regola completi dell&#39;interfaccia utente.

| Contesto | Autorizzazione | Tariffa pubblicata | Disponibilità |
| --- | --- | --- | --- |
| Allievo | Nessuna per questa operazione | Non applicabile | Non supportato |
| Amministrazione | `admin:write` | Non pubblicato | Creazione di un gruppo personalizzato per l’account |

### Parametri e campi corpo

| Parametro o campo | Posizione/tipo | Obbligatorio/predefinito | Significato |
| --- | --- | --- | --- |
| Corpo della richiesta | Oggetto JSON | Necessario | Oggetto flat; nessun wrapper `attributes` |
| `name` | Corpo/stringa | Necessario | Nome gruppo non vuoto |
| `description` | Corpo/stringa | Facoltativo | Descrizione; la descrizione memorizzata omessa/vuota può tornare al nome |
| `data` | Corpo/matrice | Necessario | 1-100 identificatori utente distinti |
| `data[index].type` | Corpo/stringa | Necessario | Esattamente `user` |
| `data[index].id` | Corpo/stringa | Necessario | ID numerico di un utente ATTIVO nello stesso account |
| Parametri percorso o query | Nessuna pubblicazione | Non applicabile | Non aggiungere ID gruppo, stato o definizione regola |

### Prerequisiti e valori da sostituire

1. **L&#39;amministratore dell&#39;integrazione:** confermare che l&#39;applicazione dispone dell&#39;autorizzazione di scrittura dell&#39;amministratore e di un token autorizzato per l&#39;account previsto.
2. **Amministratore:** confermare che gli utenti sono ATTIVI nello stesso account. Scegli ID distinti e conferma che l’account disponga di spazio per un altro gruppo personalizzato attivo.
3. Sostituisci `48213` e `48214` con questi ID utente. Sostituisci il nome e la descrizione dell’esempio con i dettagli del gruppo desiderato.
4. Esaminare il gruppo di destinatari prima di inviare la richiesta. Questa operazione crea un nuovo gruppo; un nome non è una chiave di richiesta duplicata verificata.

Metodo e percorso:

```http
POST https://learningmanager.adobe.com/primeapi/v2/userGroups
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corpo JSON autonomo:

```json
{
  "name": "Safety cohort",
  "description": "Learners included in the safety onboarding cohort",
  "data": [
    {
      "type": "user",
      "id": "48213"
    },
    {
      "type": "user",
      "id": "48214"
    }
  ]
}
```

### Risposta e conferma

Operazione completata **201 Creato**, con una risorsa `userGroup`. L&#39;ID gruppo creato viene restituito da ALM; non sceglierlo o riutilizzare l&#39;ID gruppo di esempio seguente.

Risposta illustrativa abbreviata:

```json
{
  "data": {
    "id": "73120",
    "type": "userGroup",
    "attributes": {
      "name": "Safety cohort",
      "description": "Learners included in the safety onboarding cohort",
      "readOnly": false
    }
  }
}
```

1. Registra `data.id` restituito e conferma `data.type=userGroup`.
2. Leggi `GET /userGroups/{id}` utilizzando l&#39;ID restituito e un token di lettura di amministratore autorizzato. Confermare il nome, la descrizione, lo stato e la modificabilità archiviati.
3. Conferma i membri effettivi tramite l&#39;API utente correlata o **Amministratore > Utenti > Gruppi di utenti** e il **No del gruppo. di persone**. Se non è stata aggiornata una vista di appartenenza separata, ricontrollarla prima di inviare richieste di creazione duplicate.

Il limite utente iniziale non è un limite dimensione gruppo permanente. Il gruppo è stato creato come modificabile e personalizzato; `state`, `readOnly`, `dateCreated`, `userCount`, i criteri di gruppo e i gruppi figlio non sono campi di creazione controllati dal chiamante. Una risposta di scrittura non deve contenere tutti i campi restituiti da una lettura di dettaglio successiva.

### Paginazione, ordinamento e include

Non applicabile alla creazione. Nessun parametro `include` o variante di sola query della richiesta.

### Errori e avvertenze

La presenza del nome e l’elenco iniziale vengono controllati prima dell’idoneità dell’iscrizione utente. Gli identificatori devono contenere un tipo e un ID, utilizzare `type=user`, rimanere entro 100 voci, utilizzare ID di stringa numerici e risolvere il problema al numero richiesto di utenti ATTIVI dello stesso account. La verifica del conteggio degli utenti può pertanto non riuscire con un ID duplicato.

Consulta [Errori di creazione](#creation-errors) e [Errori di corpo e identificatore](#body-and-identifier-errors). Le lunghezze massime esatte di nomi/descrizioni e un criterio per i nomi duplicati non sono specificate in questa sezione. Non creare una garanzia di univocità o deduplicazione.

**Nota di riferimento API:** il riferimento può elencare HTTP 200 e omettere la restrizione iniziale richiesta per l&#39;utente. Prepararsi per la risposta 201 e utilizzare il corpo piatto sopra riportato, inclusi gli utenti richiesti.

## Endpoint 3

**GET /userGroups/search**

`GET /userGroups/search` recupera i risultati della ricerca lightweight group-name. Utilizzalo per un flusso di selezione dell’amministratore, quindi leggi i dettagli del gruppo selezionato prima di agire.

| Contesto | Autorizzazione | Tariffa pubblicata | Disponibilità |
| --- | --- | --- | --- |
| Allievo | Nessuna per questa operazione | Non applicabile | Non supportato |
| Amministrazione | `admin:read` | Non pubblicato | Ricerca gruppo di account |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Significato e valori consentiti |
| --- | --- | --- | --- |
| `page[cursor]` | Query/stringa | Facoltativo | Cursore di continuazione restituito. Omettere la prima richiesta |
| `page[limit]` | Query/numero intero | Opzionale/10 | Dimensioni pagina; utilizzane inizialmente 10 |
| `nameStartsWith` | Query/stringa | Facoltativo | Testo da cercare nei nomi dei gruppi |
| `sort` | Query/stringa | Facoltativo / `name` | `name` o `-name` |
| Corpo della richiesta | Nessuno | Non applicabile | Nessun corpo JSON |

### Richiesta e risposta pulite

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/search?nameStartsWith=Safety&page[limit]=10&sort=name
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Risposta 200 abbreviata illustrativa:

```json
{
  "data": [
    {
      "id": "73120",
      "type": "userGroupSearchResult",
      "attributes": {
        "name": "Safety cohort"
      }
    }
  ]
}
```

Una richiesta di dettagli successiva utilizza l’ID gruppo restituito:

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Paginazione, ordinamento e include

La ricerca utilizza **paginazione cursore**, non `page[offset]`. Segui `links.next` se presente o copia il cursore restituito esattamente nella stessa richiesta di ricerca. Durante la continuazione, mantenere invariate la query, il ruolo, l&#39;account, le dimensioni della pagina e l&#39;ordinamento. Non è supportata alcuna espansione di inclusione.

Il parametro è denominato `nameStartsWith`, mentre il riferimento descrive il contenimento del nome. Non si deve presumere una corrispondenza esatta tra prefisso, maiuscole e minuscole, tokenizzazione e sottostringa. Inspect ha restituito nomi e testato i termini di ricerca necessari per l’applicazione nell’account di destinazione. Questa ricerca non è un controllo di univocità del nome esatto.

### Errori, avvertenze e conferma

- Gestire i limiti e i valori di ordinamento non validi come descritto in [Errori di query e di paginazione](#query-and-pagination-errors).
- Mantenere intatto un cursore restituito. Testo dell&#39;errore del cursore esatto non valido/scaduto non specificato in questa posizione. Riavviare la ricerca se la continuazione non è più utilizzabile.
- Non richiedere metadati di `attributes.type` o gruppo completo nei risultati di ricerca. Leggi invece il gruppo selezionato.
- Un risultato della ricerca non dimostra che il gruppo è attivo, modificabile, compilato o consentito per la scrittura proposta.
- I risultati della ricerca e dei dettagli del gruppo non devono essere trattati come istantanee atomiche.

1. **Sviluppatore:** controllare la query e i nomi restituiti, mantenere il cursore corretto e leggere separatamente l&#39;ID gruppo selezionato.
2. **Amministratore:** confermare il gruppo in **Utenti > Gruppi di utenti** se un risultato è assente, obsoleto, eliminato o non adatto per il flusso di lavoro previsto.
3. **Amministratore di integrazione:** controllare la concessione di lettura dell&#39;amministratore dell&#39;applicazione per richieste non autorizzate. Non modificare le regole di gruppo per correggere un cursore non valido.

## Endpoint 4

**GET /userGroups/{id}**

`GET /userGroups/{id}` recupera un gruppo nel contesto dell&#39;account dell&#39;amministratore. Utilizzalo per confermare i metadati del gruppo prima o dopo una scrittura.

| Contesto | Autorizzazione | Tariffa pubblicata | Disponibilità |
| --- | --- | --- | --- |
| Allievo | Nessuna per questa operazione | Non applicabile | Non supportato, inclusi i gruppi dell’Allievo |
| Amministrazione | `admin:read` | Non pubblicato | Dettagli gruppo di conti |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Significato |
| --- | --- | --- | --- |
| `id` | Percorso/stringa | Necessario | ID gruppo restituito da ALM per l’account |
| Corpo della richiesta | Nessuno | Non applicabile | Nessun corpo JSON |
| Parametri di query | Nessuna pubblicazione per questa operazione | Non applicabile | Nessuna espansione di paging, ordinamento o inclusione |

### Richiesta e risposta pulite

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Risposta 200 abbreviata illustrativa:

```json
{
  "data": {
    "id": "73120",
    "type": "userGroup",
    "attributes": {
      "name": "Safety cohort",
      "description": "Learners included in the safety onboarding cohort",
      "dateCreated": "2026-01-15T09:00:00.000Z",
      "readOnly": false,
      "state": "Active",
      "userCount": 2
    }
  }
}
```

### Paginazione, ordinamento e include

Non applicabile a questa lettura di una singola risorsa. Un conteggio non è un elenco di membri incorporati. Utilizzare l&#39;endpoint del gruppo figlio per gli elementi figlio immediati e la relativa API utente per i membri effettivi; in questo caso non è disponibile alcun percorso di inclusione.

### Errori, avvertenze e conferma

Un ID gruppo numerico mancante o di altro account genera un errore oggetto non trovato, in genere HTTP **400** con `code=OBJECT_DOESNT_EXIST` e titolo `Object doesn't exist`. Non utilizzare HTTP 404. Vedere [Errori di stato e di esistenza del gruppo](#group-existence-and-state-errors).

Un gruppo leggibile può comunque essere eliminato o di sola lettura. La leggibilità non autorizza modifiche ai metadati, eliminazione di gruppi o modifiche dirette all’iscrizione. Confermare la destinazione esatta prima di scrivere e ricontrollare dopo una risposta ambigua.

1. **Sviluppatore:** utilizza l&#39;ID gruppo restituito senza modifiche e l&#39;account regionale corretto. Distinguere un oggetto mancante dal testo in identificatore non valido.
2. **Amministratore:** individua il gruppo in **Utenti > Gruppi di utenti** e ne conferma lo stato e l&#39;idoneità per l&#39;operazione.
3. **Amministratore di integrazione:** correggere l&#39;autorizzazione dell&#39;account dell&#39;applicazione o l&#39;autorizzazione di lettura quando necessario. Un Autore non può sostituire l’accesso ai gruppi.

## Punto finale 5

**PUT /userGroups/{id}**

`PUT /userGroups/{id}` modifica il nome e/o la descrizione di un gruppo personalizzato modificabile. Non sostituisce l’appartenenza e non è un aggiornamento generale di ogni campo restituito da un gruppo letto.

| Contesto | Autorizzazione | Tariffa pubblicata | Disponibilità |
| --- | --- | --- | --- |
| Allievo | Nessuna per questa operazione | Non applicabile | Non supportato |
| Amministrazione | `admin:write` | Non pubblicato | Gruppi personalizzati modificabili non eliminati |

### Parametri e campi corpo

| Parametro o campo | Posizione/tipo | Obbligatorio/predefinito | Significato |
| --- | --- | --- | --- |
| `id` | Percorso/stringa | Necessario | ID gruppo di destinazione |
| Corpo della richiesta | Oggetto JSON | Necessario | Oggetto flat contenente i campi supportati da modificare |
| `name` | Corpo/stringa | Facoltativo | Nuovo nome non vuoto, se fornito |
| `description` | Corpo/stringa | Facoltativo | Nuova descrizione; non utilizzare un testo vuoto o null per cancellarlo |
| `data` | Corpo | Non consentito se non nullo | L’iscrizione deve utilizzare le operazioni di aggiunta/rimozione dedicate |
| Parametri di query | Nessuna pubblicazione | Non applicabile | Nessuna impaginazione, ordinamento o inclusione di espansione |

### Prerequisiti e valori da sostituire

1. **Amministratore:** ha letto il gruppo e lo ha confermato come gruppo personalizzato modificabile nell&#39;account corretto, non eliminato. Se non sei sicuro, controlla **Utenti > Gruppi di utenti**.
2. **L&#39;amministratore dell&#39;integrazione:** conferma l&#39;autorizzazione di scrittura dell&#39;amministratore dell&#39;applicazione. Concessione di lettura insufficiente per questa richiesta.
3. Sostituire `73120` con l&#39;ID gruppo desiderato. Sostituire il nome/la descrizione del campione con i valori approvati. Inviare almeno un valore supportato che si intende modificare.
4. Non includere nel corpo un wrapper `id` o `type`, dati di appartenenza, criteri, stato o conteggi.

Metodo e percorso:

```http
PUT https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corpo JSON autonomo:

```json
{
  "name": "Safety cohort - West",
  "description": "Learners included in the western region safety cohort"
}
```

### Risposta e conferma

Operazione riuscita: **200 OK**, con una risorsa di gruppo. Risposta illustrativa abbreviata:

```json
{
  "data": {
    "id": "73120",
    "type": "userGroup",
    "attributes": {
      "name": "Safety cohort - West",
      "description": "Learners included in the western region safety cohort",
      "readOnly": false
    }
  }
}
```

1. Confermare che la risposta `data.id` sia uguale all&#39;ID del gruppo di percorsi.
2. Lettura di `GET /userGroups/73120` con autorizzazione di lettura dell&#39;amministratore e conferma dei valori archiviati.
3. Se i risultati visualizzati sono diversi, chiedere all&#39;amministratore di controllare il nome e la descrizione del gruppo in **Utenti > Gruppi di utenti**.

I campi omessi vengono lasciati invariati. La descrizione Null o vuota non è un&#39;operazione di cancellazione attendibile. Un oggetto vuoto non è una richiesta di modifica utile e può lasciare invariato il gruppo. Non utilizzare una sola risposta 200 come prova che è stato applicato un campo non supportato.

### Paginazione, ordinamento e include

Non applicabile. Questa operazione non pubblica `include`. Eseguire un follow-up con un GET di dettaglio autorizzato per confermare il risultato.

### Errori e avvertenze

Un campo `data` non Null viene rifiutato prima dei controlli dello stato del gruppo esistente, anche se `data` è `[]`. Nome vuoto fornito rifiutato. I controlli di gruppo richiedono quindi un gruppo esistente, uno stato non eliminato, la modificabilità e un tipo di gruppo personalizzato.

Consulta [Errori di corpo e identificatore](#body-and-identifier-errors) e [Errori di esistenza e stato del gruppo](#group-existence-and-state-errors). Se in una risposta viene indicato il tipo di gruppo `HIGHER`, scegliere un gruppo personalizzato supportato. Non si tratta di un campo da inviare o di un ruolo che è possibile concedere.

L&#39;interfaccia utente amministratore può supportare la modifica delle regole oltre questa operazione. Utilizza tale interfaccia utente quando sono necessarie modifiche ai criteri di inclusione/esclusione. Non inventare una route PATCH o convertire questo corpo PUT in un payload in stile API utente.

## Punto finale 6

**DELETE /userGroups/{id}**

`DELETE /userGroups/{id}` elimina un gruppo personalizzato modificabile impostandone lo stato su Eliminato. Si tratta della gestione del ciclo di vita dei gruppi, non dell&#39;eliminazione dei relativi utenti o della rimozione dei dati degli utenti.

| Contesto | Autorizzazione | Tariffa pubblicata | Disponibilità |
| --- | --- | --- | --- |
| Allievo | Nessuna per questa operazione | Non applicabile | Non supportato |
| Amministrazione | `admin:write` | Non pubblicato | Gruppi personalizzati modificabili che non sono già stati eliminati |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Significato |
| --- | --- | --- | --- |
| `id` | Percorso/stringa | Necessario | Raggruppa da eliminare |
| Corpo della richiesta | Nessuno | Non applicabile | **Nessun corpo** |
| Parametri di query | Nessuna pubblicazione | Non applicabile | Nessun paging, ordinamento o inclusione |

### Prerequisiti e valori da sostituire

1. **Amministratore:** conferma lo scopo, lo stato corrente e la modificabilità del gruppo in **Utenti > Gruppi di utenti**. Prima di eliminare il pubblico, esaminare la condivisione del catalogo dipendente, i suggerimenti, le assegnazioni e i report.
2. **Amministratore di integrazione:** confermare l&#39;autorizzazione di scrittura dell&#39;amministratore e l&#39;autorizzazione dell&#39;account corretta.
3. Sostituire `73120` con l&#39;ID gruppo e ottenere l&#39;approvazione dell&#39;operatore appropriata. Non utilizzare questa richiesta per rimuovere membri selezionati.

Richiesta, con **nessun corpo**:

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Risposta corretta:

```http
HTTP/1.1 204 No Content
```

### Conferma

1. Considera 204 senza alcun corpo come successo; non provare ad analizzare un oggetto JSON di gruppo da esso.
2. Leggi i dettagli del gruppo o recupera i gruppi eliminati con una richiesta di lettura da parte di un amministratore autorizzato per confermarne lo stato.
3. Chiedere all&#39;amministratore di confermare il risultato desiderato in **Utenti > Gruppi di utenti** e rivedere la configurazione a valle interessata. Non presumere che l’eliminazione abbia annullato ogni precedente iscrizione o assegnazione.

### Paginazione, ordinamento e include

Non applicabile. Nessuna risorsa di risposta da espandere e nessun supporto `include`.

### Errori e avvertenze

Il gruppo deve esistere nell’account, non essere già stato eliminato, essere modificabile e supportato come gruppo personalizzato. La ripetizione dell’eliminazione può restituire un errore di gruppo eliminato anziché un altro errore 204. Controllare lo stato dopo una risposta incerta prima di riprovare.

Vedere [Errori di stato e di esistenza del gruppo](#group-existence-and-state-errors). Il riferimento API può elencare HTTP 200; gestisce la risposta 204 priva di contenuti mostrata qui. Nessuna operazione di ripristino pubblicata in questa famiglia. Non progettare un rollback che scriva semplicemente `state=Active`.

## Punto finale 7

**POST /userGroups/{id}/users**

`POST /userGroups/{id}/users` aggiunge utenti esistenti alle inclusioni dirette del gruppo. Utilizzalo per piccole modifiche interattive all&#39;iscrizione amministrativa. Non aggiunge un altro gruppo come secondario né sostituisce le regole di inclusione/esclusione.

| Contesto | Autorizzazione | Tariffa pubblicata | Disponibilità |
| --- | --- | --- | --- |
| Allievo | Nessuna per questa operazione | Non applicabile | Non supportato |
| Amministrazione | `admin:write` | Non pubblicato | Gruppi esistenti modificabili e non eliminati |

### Parametri e campi corpo

| Parametro o campo | Posizione/tipo | Obbligatorio/predefinito | Significato |
| --- | --- | --- | --- |
| `id` | Percorso/stringa | Necessario | ID gruppo di destinazione |
| Corpo della richiesta | Oggetto JSON | Necessario | Contiene una matrice `data` non vuota |
| `data` | Corpo/matrice | Necessario | Identificatori di risorse utente; utilizzare ID distinti |
| `data[index].type` | Corpo/stringa | Necessario | Esattamente `user` |
| `data[index].id` | Corpo/stringa | Necessario | ID numerico di un utente valido nell’account |
| Parametri di query | Nessuna pubblicazione | Non applicabile | Nessuna impaginazione, ordinamento o inclusione |

### Prerequisiti e valori da sostituire

1. **Amministratore:** esamina le inclusioni dirette e le esclusioni del gruppo di destinazione in **Utenti > Gruppi di utenti**. Il gruppo deve essere modificabile e non eliminato.
2. Conferma che i record utente sono validi e disponibili nell’account. L’aggiunta rifiuta gli utenti eliminati. Non utilizzare indirizzi e-mail o UUID come ID.
3. **Amministratore di integrazione:** confermare l&#39;autorizzazione di scrittura dell&#39;amministratore.
4. Sostituire `73120` con l&#39;ID gruppo e `48215` con l&#39;utente da aggiungere. Non inviare un utente già incluso esplicitamente come membro diretto tramite questa operazione sincrona.

Metodo e percorso:

```http
POST https://learningmanager.adobe.com/primeapi/v2/userGroups/73120/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corpo JSON autonomo:

```json
{
  "data": [
    {
      "type": "user",
      "id": "48215"
    }
  ]
}
```

Risposta corretta:

```http
HTTP/1.1 204 No Content
```

### Conferma

1. Accetta una risposta 204 senza tentare l’analisi JSON.
2. Leggi i membri effettivi tramite l&#39;API utente correlata `GET /userGroups/{userGroupId}/users` o apri **Utenti > Gruppi di utenti** e seleziona il **No del gruppo. di persone**.
3. Se l’utente non compare, chiedi all’Amministratore di controllare le regole di inclusione ed esclusione del gruppo. L&#39;inclusione diretta non deve essere utilizzata per promettere che un&#39;esclusione configurata è stata ignorata.
4. Dopo un timeout, controlla l’iscrizione prima di ripetere il POST; l’API sincrona può rifiutare un utente già incluso direttamente.

### Paginazione, ordinamento e include

Non applicabile alla scrittura. Nessun `include` supportato. Una lettura utilizzata per la conferma ha una propria paginazione, che deve essere seguita per individuare l&#39;utente.

### Errori e avvertenze

I controlli della struttura del corpo e del tipo di identificatore possono non riuscire prima dei controlli dell&#39;esistenza o dello stato del gruppo. Il gruppo e gli utenti devono quindi essere validi, l&#39;elenco non vuoto e tutti i record utente forniti devono essere risolvibili. L&#39;aggiunta sincrona rifiuta gli ID già inclusi direttamente con `INVALID_EXISTENT_USERIDS` e gli utenti eliminati con `INVALID_UNPORCESSABLE_USER`. Mantieni questi identificatori esatti quando gestisci un errore.

Consulta [Errori di corpo e identificatore](#body-and-identifier-errors), [Errori di stato e di esistenza del gruppo](#group-existence-and-state-errors) e [Errori di appartenenza](#membership-errors).

Non è stato specificato un limite massimo per il batch di appartenenza sincrono. Non copiare il limite di creazione di 100 o il limite asincrono di 20 come limite sincrono garantito. Utilizza piccole richieste testate o il flusso di lavoro batch asincrono documentato. Il riferimento può elencare HTTP 200; l&#39;aggiunta sincrona riuscita restituisce no-content 204.

## Punto finale 8

**DELETE /userGroups/{id}/users**

`DELETE /userGroups/{id}/users` rimuove gli utenti dalle inclusioni dirette del gruppo. Non si tratta di un&#39;operazione delete-user e non crea una regola di esclusione per gli utenti ereditati tramite i gruppi inclusi.

| Contesto | Autorizzazione | Tariffa pubblicata | Disponibilità |
| --- | --- | --- | --- |
| Allievo | Nessuna per questa operazione | Non applicabile | Non supportato |
| Amministrazione | `admin:write` | Non pubblicato | Gruppi esistenti modificabili e non eliminati con gli utenti diretti specificati |

### Parametri e campi corpo

| Parametro o campo | Posizione/tipo | Obbligatorio/predefinito | Significato |
| --- | --- | --- | --- |
| `id` | Percorso/stringa | Necessario | ID gruppo di destinazione |
| Corpo della richiesta | Oggetto JSON | Necessario | Il DELETE **richiede un corpo** in questa operazione di appartenenza |
| `data` | Corpo/matrice | Necessario | Elenco non vuoto di identificatori di utenti diretti da rimuovere |
| `data[index].type` | Corpo/stringa | Necessario | Esattamente `user` |
| `data[index].id` | Corpo/stringa | Necessario | ID utente numerico; deve essere risolto e incluso direttamente |
| Parametri di query | Nessuna pubblicazione | Non applicabile | Nessuna impaginazione, ordinamento o inclusione |

### Prerequisiti e valori da sostituire

1. **Amministratore:** controlla il gruppo in **Utenti > Gruppi di utenti**. Conferma che ogni utente richiesto è incluso direttamente, non solo un membro effettivo tramite un figlio o un altro gruppo incluso.
2. Assicurati che la rimozione non lasci un gruppo senza utenti diretti e senza gruppi inclusi. Se l’intero gruppo di destinatari non è più necessario, esamina il flusso di lavoro separato di eliminazione dei gruppi anziché rimuovere l’ultimo utente diretto.
3. **Amministratore di integrazione:** confermare l&#39;autorizzazione di scrittura dell&#39;amministratore e assicurarsi che eventuali proxy/client mantengano i corpi delle richieste DELETE.
4. Sostituire `73120` con l&#39;ID gruppo e `48215` con un utente incluso direttamente da rimuovere. Gli utenti/gruppi rimanenti devono soddisfare il requisito non vuoto del gruppo.

Metodo e percorso:

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/userGroups/73120/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corpo JSON autonomo:

```json
{
  "data": [
    {
      "type": "user",
      "id": "48215"
    }
  ]
}
```

Risposta corretta:

```http
HTTP/1.1 204 No Content
```

### Conferma

1. Trattare il 204 senza un corpo di risposta come un aggiornamento di inclusione diretta riuscito.
2. Chiedi all’Amministratore di ispezionare gli utenti diretti e i membri effettivi del gruppo o di utilizzare la relativa API utente per leggere i membri effettivi.
3. Se l&#39;utente rimane un membro effettivo, controlla i gruppi inclusi e altri criteri applicabili. Non rimuovere ripetutamente lo stesso ID diretto per tentare di sovrascrivere l’appartenenza ereditata.
4. Per un’eccezione obbligatoria, l’Amministratore deve utilizzare l’interfaccia utente di gruppo supportata e rivedere le esclusioni. Non creare un payload di esclusione per questa API.

### Paginazione, ordinamento e include

Non applicabile alla scrittura. Nessuna espansione `include` supportata. Seguire la pagina di conferma della lettura.

### Errori e avvertenze

Gli errori più comuni includono una matrice `data` vuota o non valida, ID non validi o non disponibili, un gruppo mancante, eliminato o di sola lettura, utenti non inclusi nell&#39;elenco diretto e rimozione che renderebbe vuoto un gruppo di sola lettura. Vedere [Errori di appartenenza](#membership-errors).

L’operazione sincrona può rifiutare gli ID assenti dalle inclusioni dirette anche se appaiono nell’iscrizione effettiva. Può anche rifiutare una rimozione ripetuta; non presumere che ogni richiesta DELETE sia un no-op idempotente. La regola utente iniziale di tipo ACTIVE-only della creazione non è un&#39;istruzione generale di ogni controllo di rimozione.

Non è stato specificato un tetto per batch sincrono. Utilizza piccole richieste testate per il tuo account e utilizza l’operazione asincrona quando il relativo modello batch/risultato si adatta all’integrazione. Il riferimento API può elencare HTTP 200; se si rimuove il file in modo sincrono, viene restituito 204 senza corpo.

## Punto finale 9

**POST /async/userGroups/{id}/users**

`POST /async/userGroups/{id}/users` invia un batch che aggiunge gli utenti alle inclusioni dirette in modo asincrono. Usalo quando l’integrazione può tenere traccia dell’invio e attendere un risultato di completamento separato.

| Contesto | Autorizzazione | Tariffa pubblicata | Disponibilità |
| --- | --- | --- | --- |
| Allievo | Nessuna per questa operazione | Non applicabile | Non supportato |
| Amministrazione | `admin:write` | 500 richieste all&#39;ora | Invio di aggiunte di appartenenze a un gruppo modificabile e non eliminato |

### Parametri e campi corpo

| Parametro o campo | Posizione/tipo | Obbligatorio/predefinito | Significato |
| --- | --- | --- | --- |
| `id` | Percorso/stringa | Necessario | ID gruppo di destinazione |
| Corpo della richiesta | Oggetto JSON | Necessario | Richiesto `data` e facoltativo `metadata` |
| `data` | Corpo/matrice | Necessario | 1-20 identificatori utente; utilizzare ID distinti |
| `data[index].type` | Corpo/stringa | Necessario | Esattamente `user` |
| `data[index].id` | Corpo/stringa | Necessario | ID numerico di un utente account valido; l’aggiunta rifiuta gli utenti eliminati |
| `metadata` | Corpo/oggetto | Facoltativo | Informazioni sulla correlazione; fino a 50 voci e 1.000 caratteri combinati chiave/valore per impostazione predefinita |
| `metadata.event_id` | Corpo/stringa non vuota | UUID facoltativo/generato | Identificatore di correlazione del chiamante quando viene fornita come stringa non vuota |
| Parametri di query | Nessuna pubblicazione | Non applicabile | Nessuna impaginazione, ordinamento o inclusione |

Utilizzare valori di metadati di stringa non Null. I valori non stringa possono essere convertiti in stringhe e i metadati non validi o non oggetto non sono supportati per mantenere lo stato dell&#39;applicazione. Le impostazioni predefinite per batch utente e metadati possono essere soggette alle impostazioni del servizio account; non progettare con dimensioni superiori a quelle documentate per i 20 utenti.

### Prerequisiti e valori da sostituire

1. **Amministratore:** verificare che il gruppo di destinazione sia modificabile e non eliminato, controllarne i criteri e confermare gli ID utente nell&#39;account.
2. **Amministratore di integrazione:** confermare l&#39;autorizzazione di scrittura dell&#39;amministratore e configurare il webhook di completamento dell&#39;aggiunta prima di basarsi sui risultati asincroni.
3. **Sviluppatore:** mantiene il gruppo, l&#39;azione, gli utenti e l&#39;ID di correlazione desiderati prima di inviare la richiesta.
4. Sostituisci `73120` e `48215` con gli ID previsti. Sostituire l&#39;UUID fittizio e il valore `sourceSystem` con le proprie informazioni di correlazione non sensibili oppure omettere `metadata` per consentire ad ALM di generare l&#39;identificatore.

Metodo e percorso:

```http
POST https://learningmanager.adobe.com/primeapi/v2/async/userGroups/73120/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corpo JSON autonomo:

```json
{
  "metadata": {
    "event_id": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20",
    "sourceSystem": "Example HR"
  },
  "data": [
    {
      "type": "user",
      "id": "48215"
    }
  ]
}
```

### Risposta immediata e conferma

Risposta illustrativa **200 OK** all&#39;invio:

```json
{
  "event_id": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20"
}
```

1. Registra `event_id` restituito. Non è una risorsa `userGroup`, un ID API dei processi o una prova di appartenenza completata.
2. Attendere `RESPONSE:ASYNCAPI_USERGROUP_USER_ADDED` e correlare `eventId` con questo invio.
3. Inspect indica lo stato segnalato. Gestire un errore senza contrassegnare il batch come completato.
4. Conferma l’effettiva iscrizione finale tramite l’API utente o l’interfaccia utente amministratore correlata, quando il flusso di lavoro lo richiede. Segui il [flusso di lavoro di completamento asincrono](#track-asynchronous-completion).

### Paginazione, ordinamento e include

Non applicabile. Dividi le modifiche più grandi previste in batch separati per un massimo di 20 utenti e tieni traccia di ciascun batch singolarmente. Nessuna espansione `include` o nessun ordine di completamento batch garantito descritto qui.

### Errori e avvertenze

Struttura del corpo non valida, utenti non validi e errori di stato/modificabilità del gruppo possono rifiutare una richiesta prima dell&#39;invio. I controlli delle dimensioni del batch e dei metadati possono restituire HTTP 400 con `Model size exceeded`, `Metadata counts exceeded` o `Metadata size exceeded`. Vedere [Errori di convalida della richiesta asincrona](#async-request-validation-errors).

A differenza dell&#39;aggiunta sincrona, l&#39;aggiunta asincrona non rifiuta la richiesta solo perché un ID è già in inclusioni dirette. Questa non è una garanzia generale per richieste duplicate. Il riutilizzo di `event_id` non è un meccanismo di idempotenza documentato e l&#39;invio di modifiche di aggiunta/rimozione sovrapposte può rendere più difficile l&#39;interpretazione dei risultati.

Dopo l’accettazione, il gruppo può cambiare prima dell’elaborazione. Un risultato successivo di Eliminato/sola lettura/gruppo mancante è un errore di completamento, non una contraddizione di invio riuscito. Non ritentare ciecamente un invio incerto.

## Endpoint 10

**DELETE /async/userGroups/{id}/users**

`DELETE /async/userGroups/{id}/users` invia la rimozione degli utenti dalle inclusioni dirette. La forma del corpo corrisponde all&#39;aggiunta asincrona, ma l&#39;azione e l&#39;evento di completamento sono diversi.

| Contesto | Autorizzazione | Tariffa pubblicata | Disponibilità |
| --- | --- | --- | --- |
| Allievo | Nessuna per questa operazione | Non applicabile | Non supportato |
| Amministrazione | `admin:write` | 500 richieste all&#39;ora | Invio di rimozioni per inclusione diretta per un gruppo modificabile e non eliminato |

### Parametri e campi corpo

| Parametro o campo | Posizione/tipo | Obbligatorio/predefinito | Significato |
| --- | --- | --- | --- |
| `id` | Percorso/stringa | Necessario | ID gruppo di destinazione |
| Corpo della richiesta | Oggetto JSON | Necessario | Il DELETE **richiede un corpo** |
| `data` | Corpo/matrice | Necessario | 1-20 identificatori utente; utilizzare ID distinti |
| `data[index].type` | Corpo/stringa | Necessario | Esattamente `user` |
| `data[index].id` | Corpo/stringa | Necessario | ID utente numerico risolto nell’account |
| `metadata` | Corpo/oggetto | Facoltativo | Per impostazione predefinita, è possibile utilizzare fino a 50 voci e 1.000 caratteri combinati chiave/valore. Utilizzare stringhe non null |
| `metadata.event_id` | Corpo/stringa non vuota | UUID facoltativo/generato | Identificatore di correlazione chiamante |
| Parametri di query | Nessuna pubblicazione | Non applicabile | Nessuna impaginazione, ordinamento o inclusione |

### Prerequisiti e valori da sostituire

1. **Amministratore:** confermare le rimozioni dirette previste e verificare se gli utenti rimarranno membri tramite i gruppi inclusi. Assicurati che il gruppo finale previsto non sia un gruppo vuoto di sola lettura.
2. **Amministratore di integrazione:** confermare l&#39;autorizzazione di scrittura dell&#39;amministratore, l&#39;evento di completamento della rimozione, l&#39;autenticazione del listener e che il client/proxy HTTP conservi i corpi DELETE.
3. **Sviluppatore:** registra questa rimozione come proprio batch con un ID di correlazione distinto. Non riutilizzare l&#39;ID campione di aggiunta per un&#39;azione diversa nel sistema di tracciamento.
4. Sostituire `73120`, `48215`, l&#39;UUID fittizio e l&#39;etichetta del sistema di origine. Negli esempi di richiesta non viene stabilito che l&#39;utente di esempio è un membro rimovibile di un gruppo reale.

Metodo e percorso:

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/async/userGroups/73120/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corpo JSON autonomo:

```json
{
  "metadata": {
    "event_id": "ac62110b-9240-49e4-a27a-2b41e5100439",
    "sourceSystem": "Example HR"
  },
  "data": [
    {
      "type": "user",
      "id": "48215"
    }
  ]
}
```

### Risposta immediata e conferma

Risposta illustrativa **200 OK** all&#39;invio:

```json
{
  "event_id": "ac62110b-9240-49e4-a27a-2b41e5100439"
}
```

1. Record `event_id` inviato, non completato.
2. Attendi `RESPONSE:ASYNCAPI_USERGROUP_USER_REMOVED` e controlla l&#39;ID di correlazione e lo stato corrispondenti.
3. Confermare i risultati diretti ed effettivi dell&#39;iscrizione, se necessario. Un utente può rimanere un membro effettivo tramite altri gruppi o criteri inclusi.
4. Se la rimozione lascia vuoto un gruppo di sola lettura, gestire l&#39;errore di completamento. Non presumere che un batch accettato abbia rinunciato alle restrizioni dello stato finale del gruppo.

### Paginazione, ordinamento e include

Non applicabile. Ogni batch ha il proprio identificatore e risultato. Nessuna espansione `include` supportata.

### Errori e avvertenze

I controlli delle richieste condivise e i limiti asincroni per batch/metadati sono ancora validi. Il comportamento corrente di appartenenza diretta e gruppo vuoto finale è diverso dalla rimozione sincrona: una rimozione può essere accettata senza il controllo `USERS_NOT_EXIST_IN_GROUP` sincrono e durante l&#39;elaborazione può essere segnalato un problema di gruppo vuoto finale.

Utilizzare [Errori di convalida della richiesta asincrona](#async-request-validation-errors) per gli errori HTTP immediati e [Errori di completamento asincrono](#async-completion-failures) per i risultati successivi. Non creare un falso successo per assenza di un errore di iscrizione sincrona immediata. Questa API non elimina l’utente né crea una regola di esclusione.

## Punto finale 11

**GET /userGroups/{userGroupId}/userGroups**

`GET /userGroups/{userGroupId}/userGroups` recupera i gruppi figlio immediati di un gruppo. Usalo per ispezionare un livello di composizione del gruppo. Non restituisce in modo ricorsivo ogni discendente e non aggiunge né rimuove un gruppo figlio.

| Contesto | Autorizzazione | Tariffa pubblicata | Disponibilità |
| --- | --- | --- | --- |
| Allievo | Nessuna per questa operazione | Non applicabile | Non supportato |
| Amministrazione | `admin:read` | Non pubblicato | Lettura padre e gruppo figlio con ambito account |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Significato e valori consentiti |
| --- | --- | --- | --- |
| `userGroupId` | Percorso/stringa | Necessario | ID gruppo padre |
| `page[offset]` | Query/numero intero | Opzionale / 0 | Offset iniziale; non negativo |
| `page[limit]` | Query/numero intero | Opzionale/10 | Dimensioni pagina; utilizzane inizialmente 10 |
| `sort` | Query/stringa | Facoltativo / `name` | `name`, `-name`, `dateCreated`, `-dateCreated` |
| `filter.readOnly` | Query/stringa | Facoltativo | `true` o `false` |
| `filter.states` | Query/stringa | Facoltativo | `Active` o `Deleted` |
| `catalogId` | Query/stringa | Facoltativo | Limita la selezione del gruppo figlio all&#39;associazione del catalogo specificata |
| Corpo della richiesta | Nessuno | Non applicabile | Nessun corpo JSON |

### Richiesta e risposta pulite

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/73130/userGroups?page[limit]=10&sort=name
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Risposta 200 abbreviata illustrativa:

```json
{
  "data": [
    {
      "id": "73120",
      "type": "userGroup",
      "attributes": {
        "name": "Safety cohort",
        "readOnly": false,
        "state": "Active"
      }
    }
  ]
}
```

`73130` è l&#39;elemento padre e `73120` è un elemento figlio restituito. L&#39;elenco non è una busta di risposta contenente l&#39;elemento padre seguito da tutti i discendenti.

### Paginazione, ordinamento e include

Utilizzare il paging offset e i quattro valori di ordinamento pubblicati. Nessun parametro `ids` o espansione `include` pubblicata qui. Filtrare un livello alla volta; seguire ciascun livello secondario pertinente separatamente solo quando il flusso di lavoro richiede un altro livello. Tenere traccia degli ID visitati ed evitare di trattare più riferimenti come gruppi distinti.

### Errori, avvertenze e conferma

Un elemento padre numerico non valido o mancante genera HTTP 400 con `Bad request. Check url, params and headers` e le informazioni di origine `Invalid userGroupId`. Un elemento padre esistente senza elementi figlio corrispondenti può produrre un elenco 200 vuoto. Questi risultati hanno significati diversi.

Vedere [Errori di query e di paginazione](#query-and-pagination-errors) e [Errori di esistenza e di stato del gruppo](#group-existence-and-state-errors). Un risultato filtrato da catalogo vuoto non convalida in modo indipendente il catalogo. Non esiste alcuna garanzia implicita di figli di tipo Active-only. Specificare il filtro di stato per tale scopo.

1. **Sviluppatore:** controllare l&#39;ID padre, i filtri e il paging e distinguere un livello dall&#39;attraversamento ricorsivo.
2. **Amministratore:** esamina l&#39;elemento padre e i gruppi inclusi in **Utenti > Gruppi di utenti**. Verifica la condivisione del catalogo separatamente quando si filtra per catalogo.
3. **Amministratore dell&#39;integrazione:** controllare l&#39;autorizzazione di lettura dell&#39;amministratore per le richieste non autorizzate. Non cercare di correggere un elemento padre non valido fornendo un ID Allievo.

## Punto finale 12

**GET /users/{userId}/userGroups**

`GET /users/{userId}/userGroups` recupera i gruppi per l&#39;utente del percorso. Questa è l’unica operazione dell’Allievo in questo tag. Elenca le risorse del gruppo, non le altre persone in quei gruppi.

| Contesto | Autorizzazione | Tariffa pubblicata | Disponibilità |
| --- | --- | --- | --- |
| Allievo | `learner:read` | 15 richieste al minuto | Solo ID utente dell’Allievo autenticato |
| Amministrazione | `admin:read` | Non pubblicato | Utente di destinazione nel contesto dell&#39;account |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato e valori consentiti |
| --- | --- | --- | --- | --- |
| `userId` | Percorso/stringa | Necessario | Allievo/Amministratore | L’Allievo deve utilizzare l’ID utente autenticato; l’Amministratore seleziona la destinazione |
| `page[offset]` | Query/numero intero | Opzionale / 0 | Allievo/Amministratore | Offset iniziale per l&#39;elenco di appartenenze ordinarie |
| `page[limit]` | Query/numero intero | Opzionale/10 | Allievo/Amministratore | Dimensioni pagina per l&#39;elenco delle iscrizioni ordinarie |
| `sort` | Query/stringa | Facoltativo / `name` | Allievo/Amministratore | `name` o `-name` |
| `filter.announcedGroupsOnly` | Query/booleano | Facoltativo / `false` | Solo Allievo | Seleziona gruppi di suggerimenti e annunci qualificati |
| Corpo della richiesta | Nessuno | Non applicabile | Allievo/Amministratore | Nessun corpo JSON |

### Pulizia della richiesta e della risposta dell’Allievo

Utilizza `48213` solo se è stato sostituito con l’ID dello stesso Allievo autenticato.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?page[limit]=10&sort=name
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Risposta 200 abbreviata illustrativa:

```json
{
  "data": [
    {
      "id": "73120",
      "type": "userGroup",
      "attributes": {
        "name": "Safety cohort",
        "readOnly": false,
        "state": "Active",
        "userCount": 2
      }
    }
  ]
}
```

Richiesta amministratore per un utente di destinazione autorizzato:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?page[limit]=10&sort=name
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Filtro Consiglio-Annuncio per gli Allievi

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?filter.announcedGroupsOnly=true&sort=name
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Questo filtro è più ristretto di tutti i destinatari dell’annuncio. Seleziona i gruppi associati agli annunci **Suggerimenti** idonei per l’Allievo, con la visualizzazione del nome del gruppo abilitata e una finestra temporale live/pianificata applicabile. Un gruppo di destinatari Notifica, Titolo o E-mail non è di per sé sufficiente.

L&#39;amministratore deve esaminare **gli annunci** e i gruppi di destinazione, la pubblicazione/pianificazione e l&#39;impostazione di visibilità dei nomi di gruppo del suggerimento disponibili nell&#39;account. Le etichette esatte dell’interfaccia utente per tale impostazione di visibilità possono variare; non interpretare questo parametro come un modo per annunciare un gruppo.

### Paginazione, ordinamento e include

Gli elenchi di appartenenze ordinarie utilizzano il paging offset con `name` o `-name`. Il percorso solo annuncio Allievo (`filter.announcedGroupsOnly=true`) ignora l&#39;offset e il limite anche se nell&#39;operazione sono elencati i parametri di paging. Non impaginare il risultato speciale aumentando ripetutamente lo scostamento o utilizzarlo come esportazione completa.

Nessuna espansione di inclusione supportata per entrambi i ruoli. `filter.announcedGroupsOnly` non è un parametro di amministratore. Non si supponga che un token di amministratore fornisca la visualizzazione filtrata dall’Allievo. Il percorso dell&#39;amministratore deve essere omesso.

### Errori, avvertenze e conferma

Un Allievo che ha come destinazione un altro utente riceve HTTP 400 `User mismatch`. Utilizza l’identità autenticata effettiva, non un token di amministratore, per simulare il filtro Allievo. Vedere [Errori di autenticazione e di contesto](#authentication-and-context-errors).

Una destinazione di amministrazione numerica inesistente può generare un elenco vuoto anziché un errore di oggetto non trovato. Conferma l&#39;identità dell&#39;utente separatamente prima di concludere che un utente reale non ha gruppi. È inoltre necessario controllare lo stato del gruppo e la disponibilità degli attributi; questo elenco non è una mappa di modifica diretta dell&#39;appartenenza.

1. **Sviluppatore:** confermare l’utente, l’account e il ruolo effettivi del token; utilizzare l’ID dello studente per le richieste degli allievi e il paging supportato per le letture ordinarie.
2. **Amministratore:** conferma l&#39;appartenenza di utenti e gruppi in **Utenti** e **Utenti > Gruppi di utenti**. Per il filtro Allievo, controlla la configurazione, la pianificazione e il pubblico dei consigli di idoneità.
3. **L&#39;Amministratore di integrazione:** conferma la concessione di lettura appropriata. Un Autore non può concedere l’accesso ai gruppi di un altro Allievo.

## Tenere traccia del completamento asincrono

### Invio e completamento sono separati

Tenere distinti questi stati nell&#39;applicazione: preparato, inviato, completato correttamente, non riuscito e risultato sconosciuto. Un timeout non equivale a un&#39;operazione non riuscita e una risposta immediata di 200 `event_id` non rappresenta una modifica di appartenenza completata.

1. **Sviluppatore:** prima dell&#39;invio, registra l&#39;ID gruppo previsto, l&#39;azione di aggiunta/rimozione, gli ID utente esatti, l&#39;ID correlazione e il riferimento batch del sistema di origine.
2. Invia il POST o il corpo del DELETE supportato e registra i `event_id` restituiti. Viene riutilizzata una stringa non vuota `metadata.event_id`, altrimenti ALM genera un UUID.
3. Ricevi il webhook di completamento appropriato tramite il listener configurato dell’Amministratore di integrazione. Autentica e convalida il callback utilizzando il metodo webhook configurato.
4. Associa il callback al batch inviato utilizzando `events[index].eventId` o i metadati della richiesta ripetuta. Controllare anche il nome dell&#39;evento operazione e l&#39;account previsti.
5. Inspect riporta lo stato di ciascun evento in modo indipendente. Mantieni il risultato e gli eventuali dettagli di errore con la richiesta inviata.
6. Conferma l’iscrizione effettiva con una lettura autorizzata impaginata o l’interfaccia utente dell’amministratore, ove necessario. Un conteggio da solo non stabilisce che l’utente specifico è stato aggiunto o rimosso.
7. Esaminare un risultato sconosciuto o non riuscito prima di inviare modifiche sovrapposte o duplicate. Non esiste alcuna operazione documentata di polling dell&#39;API dei processi per questi ID evento.

### Esempio di callback riuscito

L&#39;esempio è illustrativo e abbreviato. Non trattare l&#39;UUID di esempio o l&#39;ID account come un vero e proprio invio. Un webhook può trasportare più eventi.

```json
{
  "accountId": 24680,
  "events": [
    {
      "eventId": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20",
      "eventName": "RESPONSE:ASYNCAPI_USERGROUP_USER_ADDED",
      "timestamp": "2026-01-15T09:05:00.000Z",
      "eventInfo": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20",
      "data": {
        "status": "SUCCESS",
        "request": {
          "metadata": {
            "event_id": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20",
            "sourceSystem": "Example HR"
          },
          "data": [
            {
              "type": "user",
              "id": "48215"
            }
          ]
        }
      }
    }
  ]
}
```

Se il completamento non riesce, viene utilizzato lo stesso inviluppo. `data.status` è `FAILURE` e l&#39;evento aggiunge `data.message` e un oggetto `data.error` con un `errorCode` e un `description`:

```json
{
  "accountId": 24680,
  "events": [
    {
      "eventId": "9b3f7a10-52c8-4d1e-8a6b-0c4e2d7f1a35",
      "eventName": "RESPONSE:ASYNCAPI_USERGROUP_USER_ADDED",
      "timestamp": "2026-01-15T09:07:00.000Z",
      "eventInfo": "9b3f7a10-52c8-4d1e-8a6b-0c4e2d7f1a35",
      "data": {
        "status": "FAILURE",
        "message": "User group is read only",
        "request": {
          "metadata": {
            "event_id": "9b3f7a10-52c8-4d1e-8a6b-0c4e2d7f1a35",
            "sourceSystem": "Example HR"
          },
          "data": [
            {
              "type": "user",
              "id": "48215"
            }
          ]
        },
        "error": {
          "errorCode": "USER_GROUP_READ_ONLY",
          "description": "User group is read only"
        }
      }
    }
  ]
}
```

### Chiavi di richiamata esatte

| Percorso JSON | Significato |
| --- | --- |
| `accountId` | Account associato alla richiamata |
| `events` | Matrice; gestisce ogni evento, non solo il primo |
| `events[index].eventId` | Correlazione con `event_id` del batch inviato |
| `events[index].eventName` | Evento di completamento aggiunta o rimozione |
| `events[index].timestamp` | Ora evento riportata; non una scadenza di elaborazione promessa |
| `events[index].eventInfo` | Informazioni sulla correlazione quando vengono restituite |
| `events[index].data.status` | Risultato segnalato: `SUCCESS` o `FAILURE` |
| `events[index].data.message` | Messaggio di errore; presente solo quando lo stato è `FAILURE` |
| `events[index].data.error.errorCode` | Codice di errore, presente solo in caso di errore: `USER_GROUP_NOT_FOUND`, `USER_GROUP_DELETED`, `USER_GROUP_READ_ONLY`, `GROUP_CANNOT_BE_EMPTY`, `UPDATE_FAILED` o `INTERNAL_ERROR` |
| `events[index].data.error.description` | Testo con errore, presente solo in caso di errore. Per `INTERNAL_ERROR` può contenere un messaggio tecnico |
| `events[index].data.request.metadata.event_id` | Valore di correlazione eco |
| `events[index].data.request.data` | Matrice identificatore utente inviato |

La custodia serpente `event_id` della risposta immediata è diversa dalla custodia cammello `eventId` della busta evento. L’ID gruppo non può essere sostituito da nessuno dei due. Mantieni la tua associazione gruppo/azione con il batch inviato, perché il corpo dell&#39;iscrizione eco non deve identificare il gruppo di percorsi.

Usa i metadati stringa quando i valori esatti del round-trip sono importanti. I valori dei metadati possono essere normalizzati in stringhe e può essere aggiunto un ID di correlazione generato; non promettere metadati JSON arbitrari non modificati byte per byte.

### Errori, tentativi e iscrizione finale

Un gruppo può diventare mancante, eliminato o di sola lettura dopo l’invio. Una rimozione può anche non riuscire perché il gruppo di sola lettura finale sarebbe vuoto. Considera un errore di completamento segnalato separatamente dagli errori di convalida HTTP immediati. Se ALM non è in grado di applicare l&#39;intero batch, ritenta ogni singolo utente e segnala i singoli risultati, pertanto gestisce ogni evento e ogni `data.status` singolarmente.

Un evento ripetuto non deve indurre il consumatore ad applicare due volte lo stesso effetto indesiderato esterno. Gestire i record di elaborazione degli eventi. Questa gestione dei duplicati lato consumer è distinta dal nuovo invio di una richiesta API: `event_id` fornito dal chiamante non stabilisce l&#39;idempotenza lato server.

Non dedurre una garanzia di completamento dal limite di velocità o dalle marche temporali campione. Se non viene restituito alcun risultato, l&#39;**Amministratore di integrazione** controlla l&#39;attivazione del webhook, la selezione dei trigger, l&#39;autenticazione e la connettività del listener. L&#39;**Amministratore** controlla lo stato corrente del gruppo e l&#39;appartenenza effettiva. **Lo sviluppatore** mette in correlazione la richiesta archiviata e la risposta prima di decidere se un&#39;altra richiesta è appropriata.

## Risoluzione degli errori

Utilizzare lo stato HTTP, il titolo restituito, l&#39;identificatore di errore facoltativo e le informazioni sull&#39;origine disponibili insieme. Non presumere che ogni richiesta non riuscita restituisca HTTP 404, che ogni titolo di errore interno sia HTTP 500 o che ogni risposta utilizzi la stessa busta JSON.

Il modello di errore del riferimento API può mostrare `meta.error` e `meta.detail`. Gli errori API possono invece restituire `status`, `title`, `errorId`, `code` e `source.info` di primo livello. Non tutti i campi sono presenti. Le risposte del gateway e gli errori a valle possono differire ulteriormente. Considera un successo 204 come nessun corpo, non come JSON non valido.

I nomi di convalida nelle tabelle consentono di identificare le condizioni. **non è una promessa che ogni nome venga visualizzato in`code`**. Alcune condizioni restituiscono un `errorId`, altre solo un titolo e informazioni sull&#39;origine. Mantieni l&#39;ortografia esatta nei messaggi, incluso `INVALID_UNPORCESSABLE_USER`.

Errore illustrativo abbreviato mancante-oggetto:

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {
    "info": "73199"
  }
}
```

Errore illustrativo di gruppo di sola lettura da scrittura:

```json
{
  "status": "BAD_REQUEST",
  "errorId": "READ_ONLY_USERGROUP",
  "title": "Error",
  "source": {
    "info": "UserGroup is read only"
  }
}
```

Una risposta può contenere ulteriori dettagli diagnostici. Rimuovere i segreti, le informazioni personali e il contesto di richiesta di diagnostica prima di condividerli. Non pubblicare risposte di errore complete che espongono URL di richiesta o dati dell&#39;account riservati.

I controlli delle richieste non sono una promessa di un ordine di errore universale. I controlli generici possono analizzare gli ID e la paginazione prima dei valori consentiti o dei ruoli; in precedenza, l&#39;associazione del corpo può avere esito negativo. L&#39;analisi dell&#39;identificatore di appartenenza può non riuscire prima che venga segnalato l&#39;errore di esistenza o stato del gruppo. Correggere l&#39;errore restituito, quindi rivalutare il risultato successivo. Non dedurre mai l&#39;autorizzazione da cui viene visualizzato prima l&#39;errore.

### Errori di autenticazione e di contesto

| Condizione | HTTP e IDENTIFICATORE | Titolo o messaggio | Risoluzione dei problemi e proprietario ordinati |
| --- | --- | --- | --- |
| Token al portatore mancante, scaduto, non valido o di area errata | Comunemente 401; il corpo/stato del gateway può variare | Errore di autenticazione. L&#39;inviluppo esatto del gateway non è stato corretto. | &#x200B;1. **Sviluppatore:** controllare l&#39;host regionale e che l&#39;intestazione Autorizzazione contenga il token al portatore previsto, senza registrarlo. 2. **Amministratore di integrazione:** controllare l&#39;applicazione registrata e la relativa autorizzazione per l&#39;account previsto; rinnovare l&#39;autorizzazione tramite il flusso OAuth supportato quando necessario. 3. **Sviluppatore:** riprovare una lettura consentita prima di una scrittura. Non è stata apportata alcuna modifica all’interfaccia utente di un gruppo o dell’Autore per correggere un token scaduto o non valido. |
| Il ruolo effettivo non supporta l&#39;operazione | 401; `UNAUTHORIZED_ACCESS` | `Unauthorized Access` | &#x200B;1. **Sviluppatore:** confronta l&#39;operazione con la matrice del ruolo; un token Allievo non abilita le operazioni di amministrazione. 2. **Amministratore di integrazione:** controllare **Applicazioni**, gli ambiti richiesti e il ruolo/account autorizzato. 3. **Sviluppatore:**: ottieni il token autorizzato appropriato o seleziona un&#39;operazione Allievo supportata. La modifica del solo selettore del ruolo Swagger non consente l&#39;accesso. |
| L&#39;autorizzazione richiesta per l&#39;applicazione è assente | Errore di autorizzazione; in genere 401 o specifico del gateway | Inspect rappresenta la risposta effettiva; non tutti i livelli restituiscono un codice univoco di ambito mancante | &#x200B;1. **Sviluppatore:** confermare che l&#39;operazione richiede `admin:read`, `admin:write` o `learner:read`. 2. **Amministratore di integrazione:** ispezionare **Applicazioni** e correggere la concessione o l&#39;autorizzazione tramite il processo approvato. 3. **Sviluppatore:** eseguire nuovamente il test con le nuove autorizzazioni valide; un Autore o una modifica all&#39;iscrizione a un gruppo non può ignorare la concessione. |
| L’Allievo è indirizzato ai gruppi di un altro utente | 400; `USER_MISMATCH` | `User mismatch` | &#x200B;1. **Sviluppatore:** confronta l’ID percorso con l’ID dell’Allievo autenticato. 2. **L&#39;amministratore dell&#39;integrazione:** conferma l&#39;account e il contesto utente del token se l&#39;identità è imprevista. 3. **Sviluppatore:** utilizza l&#39;accesso autonomo o un flusso di lavoro di amministratore approvato. Non chiedere a un amministratore o a un autore di modificare le regole del gruppo per ignorare l&#39;accesso autonomo. |

### Errori di query e di paginazione

| Condizione | HTTP e IDENTIFICATORE | Informazioni titolo o origine | Risoluzione dei problemi e proprietario ordinati |
| --- | --- | --- | --- |
| Più di 10 `ids` nell&#39;elenco dei gruppi di account | 400; `BAD_REQUEST` | Titolo `Bad request. Check url, params and headers`; informazioni `Max number of ids that can be passed at a time is 10` | &#x200B;1. **Sviluppatore:** conteggia tutte le voci separate da virgole, comprese le ripetizioni, e le divide in batch di un massimo di 10. 2. **Sviluppatore:** rimuovere il paging e i filtri dalla ricerca di ID noti e riconciliare gli ID restituiti. 3. Nessuna impostazione dell’interfaccia utente di Amministratore, Autore o Amministratore dell’integrazione è un modo documentato per aumentare questa tolleranza batch. |
| Il limite di pagine supera il limite massimo applicabile | 400; `PAGE_LIMIT_OVER_MAX` | `Page limit exceeded`; le informazioni di origine possono contenere il massimo applicabile, ad esempio `100` o `10` | &#x200B;1. **Sviluppatore:** omette `include` non supportato e riduci `page[limit]` a 10. 2. **Sviluppatore:** verificare che una dimensione maggiore senza inclusione sia appropriata per questo elenco e mantenere la stessa dimensione durante la continuazione. 3. Nessuna modifica dell&#39;interfaccia utente di gruppo o autore corregge la richiesta; chiedere all&#39;**Amministratore dell&#39;integrazione** di coordinare il supporto solo se la richiesta piccola documentata continua a non riuscire. |
| Offset o limite negativo | 400; `BAD_REQUEST` | `Bad request. Check url, params and headers` | &#x200B;1. **Sviluppatore:** utilizza offset pari o superiore a 0 e dimensioni di pagina positive. 2. **Sviluppatore:** reimposta la paginazione per una query modificata anziché sottrarre da un cursore o da un identificatore. 3. Per una correzione in formato numerico non è necessaria alcuna modifica dell’interfaccia utente di Amministratore, Autore o Amministratore dell’integrazione. |
| Valore di query non integer o in formato non valido | 400; l’esatta risposta di legame/convalida può variare | Può restituire `Generic Error. Check your input.` o un titolo in formato di richiesta | &#x200B;1. **Sviluppatore:** invia valori di paging interi e moduli di parametri booleani/stringa validi. 2. **Sviluppatore:** confrontare l&#39;ortografia e la codifica con la tabella dell&#39;operazione e riprovare con una richiesta pulita. 3. Non esiste una correzione dell&#39;interfaccia utente di gestione dei gruppi; coinvolgere l&#39;**Amministratore dell&#39;integrazione** solo per un problema di autorizzazione/account identificato separatamente. |
| Ordinamento, stato o valore di sola lettura non supportati | 400; `FIELD_TYPE_INCORRECT` | `Field Type incorrect`; le informazioni identificano il parametro e i relativi valori consentiti | &#x200B;1. **Sviluppatore:** utilizza solo i valori consentiti esatti dell&#39;operazione e le maiuscole/minuscole. 2. **Amministratore:** controlla lo stato/modificabilità del gruppo desiderato in **Utenti > Gruppi di utenti** se scegli un filtro, senza modificare il gruppo solo per soddisfare la sintassi non valida. 3. **Sviluppatore:** invia un singolo valore supportato e riprova; non copiare le opzioni di ordinamento dall&#39;API utente. |
| Impossibile continuare con il cursore di ricerca | La risposta di errore può variare; il mapping esatto del cursore non valido/scaduto non è specificato qui | Inspect lo stato e il messaggio effettivi | &#x200B;1. **Sviluppatore:** utilizza lo stesso cursore restituito con lo stesso account, ruolo, query, ordinamento e dimensioni di pagina. 2. **Sviluppatore:** riavviare alla prima pagina quando la sequenza non è più utilizzabile. Non decodificare o inventare un cursore. 3. Nessuna modifica dell&#39;interfaccia utente di amministratore o autore corregge un cursore non valido. L&#39;**Amministratore di integrazione** può coordinare il supporto per un errore riproducibile con i dettagli della richiesta redatta. |
| `include` non supportato o un altro parametro di query aggiuntivo non ha alcun effetto utile | Potrebbero tornare ancora 200; non si promette un rifiuto coerente | Nessuna espansione di risorse correlate supportata qui | &#x200B;1. **Sviluppatore:** rimuovere `include` e altri parametri non pubblicati. 2. **Sviluppatore:** per le informazioni necessarie, utilizza i dettagli del gruppo autorizzato, la lettura del gruppo figlio o l&#39;API utente correlata. 3. **Amministratore:** controlla la composizione del gruppo solo se la lettura supportata fornisce ancora dati imprevisti; non cercare un interruttore dell&#39;interfaccia utente che aggiunge un percorso di inclusione API. |

### Errori del corpo e degli identificatori

| Condizione | HTTP e IDENTIFICATORE | Informazioni titolo o origine | Risoluzione dei problemi e proprietario ordinati |
| --- | --- | --- | --- |
| JSON non valido, corpo illeggibile o formato del corpo non compatibile | 400; errore di formato del corpo della richiesta | `Invalid format supplied for attributes/body, please check your input payload` | &#x200B;1. **Sviluppatore:** convalida la sintassi JSON e utilizza il corpo autonomo esatto per il metodo. 2. **Sviluppatore:** verificare che il corpo sia stato inviato, anche per l&#39;appartenenza a DELETE, ed evitare un wrapper `attributes` di tipo risorsa nelle richieste flat create/PUT. 3. Nessuna modifica dell’interfaccia utente di Amministratore, Autore o Amministratore dell’integrazione corregge la sintassi JSON, ma corregge il client o il proxy. |
| Appartenenza mancante/null `data` | 400; `DATA_OBJECT_MISSING` | `Data object missing` | &#x200B;1. **Sviluppatore:**: aggiungi l&#39;array `data` di primo livello richiesto alla richiesta di appartenenza. 2. **Sviluppatore:** ispezionare qualsiasi intermediario che rilasci un corpo DELETE. 3. L&#39;**Amministratore di integrazione** controlla la proprietà dell&#39;infrastruttura solo se necessario. Le impostazioni del gruppo o dell&#39;autore non forniscono un corpo mancante. |
| L&#39;appartenenza `data` non è una matrice | 400; `FIELD_TYPE_INCORRECT` | `Field Type incorrect`; informazioni `Expecting data list` | &#x200B;1. **Sviluppatore:** rende `data` una matrice di oggetti identificatori, anche per un utente. 2. **Sviluppatore:** confrontare l&#39;esempio dell&#39;operazione e mantenere gli ID stringa. 3. Nessuna azione dell’interfaccia utente di Amministratore, Autore o Amministratore dell’integrazione modifica il tipo JSON richiesto. |
| Nell&#39;Identificatore mancano `type` o `id` | 400; `INCORRECT_RESOURCE_IDENTIFIER` | `Either type or id is missing. Check your input` | &#x200B;1. **Sviluppatore:** ispezionare ogni voce della matrice e fornire a entrambe le chiavi valori stringa. 2. **Amministratore:** utilizza **Utenti** per confermare il record utente effettivo previsto se l&#39;origine non dispone di un ID. 3. **Sviluppatore:** sostituire gli ID segnaposto prima di riprovare; gli indirizzi e-mail non sono sostitutivi. |
| Il tipo di Identificatore non è `user` | 400; `FIELD_TYPE_INCORRECT` | `Field Type incorrect`; le informazioni di origine possono mostrare il tipo fornito | &#x200B;1. **Sviluppatore:** utilizza `type=user` per ogni iscrizione/identificatore iniziale dell&#39;utente. 2. **Amministratore:** utilizza l&#39;interfaccia utente della regola di gruppo supportata se si intende includere un altro gruppo. 3. **Sviluppatore:** non rietichettare un ID gruppo come utente per ignorare la verifica del tipo. |
| L’ID utente è vuoto, non numerico, sconosciuto, proveniente da un altro account o non completamente risolvibile | 400; `INVALID_USER_IDS` | `Invalid User IDs.`; le informazioni di origine possono essere `Invalid userIds`, `Invalid User Ids` o un elenco di ID | &#x200B;1. **Sviluppatore:** utilizza stringhe numeriche, rimuove voci duplicate e confronta gli ID con l&#39;account corretto. 2. **Amministratore:** confermare ogni utente in **Utenti** e la popolazione interna/esterna prevista; la creazione richiede inoltre utenti ATTIVI. 3. **L&#39;amministratore dell&#39;integrazione:** controlla l&#39;account autorizzato se tutti gli ID vengono visualizzati in modo errato; non creare o riattivare gli utenti senza il processo del ciclo di vita approvato dall&#39;amministratore. |
| ID gruppo non valido o identificatore numerico non compreso nell&#39;intervallo | Solitamente 400 o una ricerca vuota/non riuscita; la risposta esatta non è uniforme tra le operazioni | Inspect: titolo effettivo e informazioni sull’origine | &#x200B;1. **Sviluppatore:** utilizza un ID restituito da ALM, non un nome, un tipo di ricerca con prefisso, un indirizzo e-mail o un UUID. 2. **Amministratore:** individua il gruppo desiderato in **Utenti > Gruppi di utenti**. 3. **Sviluppatore:** ritentare la lettura supportata corretta; non considerare un ID in formato non valido come test di esistenza affidabile. |
| URL o metodo HTTP errato | 400 al gestore della richiesta API o una risposta specifica del gateway | Può restituire `Method Not Supported` o `Invalid Url` | &#x200B;1. **Sviluppatore:** controllare l&#39;host regionale, il prefisso `/primeapi/v2`, il percorso con distinzione tra maiuscole e minuscole e il metodo esatto; l&#39;aggiornamento del gruppo è PUT, non PATCH. 2. **Sviluppatore:** confronto con il riferimento del ruolo corrispondente. 3. Nessuna modifica dell&#39;interfaccia utente dell&#39;amministratore o dell&#39;autore crea una route non pubblicata; **l&#39;amministratore dell&#39;integrazione** controlla l&#39;infrastruttura di routing solo per un problema separato di tipo proxy configurato. |
| Accettazione o Content-Type non supportata | 400 al gestore della richiesta API; la risposta del gateway può essere diversa | `Unsupported Media Types` | &#x200B;1. **Sviluppatore:** utilizza le intestazioni JSON del fornitore pubblicato dell&#39;operazione. 2. **Sviluppatore:** assicurati che Content-Type sia incluso per un DELETE portante e per POST/PUT. 3. Nessuna modifica del contenuto dell&#39;interfaccia utente dell&#39;amministratore o dell&#39;autore corregge un&#39;intestazione di tipo multimediale; coinvolgere l&#39;**Amministratore dell&#39;integrazione** solo se viene riscritta da un gateway. |

### Errori di creazione

| Condizione | HTTP e IDENTIFICATORE | Titolo o informazioni esatte sull&#39;origine | Risoluzione dei problemi e proprietario ordinati |
| --- | --- | --- | --- |
| Nome mancante o vuoto durante la creazione | 400; `MISSING_PARAM` | `Missing Param`; `name is required to create a user group` | &#x200B;1. **Sviluppatore:** fornire un livello principale non vuoto `name`. 2. **L&#39;amministratore:** approva il nome del gruppo e il pubblico in **Utenti > Gruppi di utenti**. 3. **Sviluppatore:** invia nuovamente il corpo corretto; una modifica del ruolo non fornisce un valore mancante. |
| Utenti iniziali mancanti o vuoti | 400; `MISSING_PARAM` | `Missing Param`; `At least one user must be provided to create a user group` | &#x200B;1. **Sviluppatore:** fornisce un elenco di primo livello `data` non vuoto. 2. **Amministratore:** scegli almeno un utente ACTIVE con lo stesso account approvato in **Utenti**. 3. **Sviluppatore:** invia l&#39;ID numerico reale e mantiene gli altri prerequisiti di creazione. |
| Più di 100 utenti iniziali | 400; `USERGROUP_USERS_MAX_LIMIT_EXCEEDED` | `Maximum 100 users can be added while creating a user group` | &#x200B;1. **Sviluppatore:** creazione con 1-100 utenti iniziali idonei distinti. 2. **L&#39;amministratore:** esamina il gruppo di destinatari completo pianificato e le eventuali regole dipendenti. 3. **Sviluppatore:** aggiungere altri utenti tramite richieste di iscrizione supportate confermate separatamente; non si presuppone una transazione atomica tra i batch di creazione e successivi. |
| Gli utenti iniziali non sono tutti ATTIVI, con lo stesso account e distinti | 400; `INVALID_USER_IDS` | `Invalid User IDs.`; `One or more user IDs do not belong to this account or not in an active state` | &#x200B;1. **Sviluppatore:** rimuovere i duplicati e confermare l&#39;account associato a ogni ID. 2. **Amministratore:** verifica lo stato e l&#39;identità dell&#39;utente in **Utenti**; risolvi i problemi legittimi del ciclo di vita tramite il processo approvato. 3. **Lo sviluppatore:** invia di nuovo solo gli ID idonei; non deduce che la stessa regola di solo ATTIVO si applichi a ogni operazione di rimozione. |
| L’account ha raggiunto il limite di creazione di gruppi personalizzati attivi | Errore restituito dalla creazione. La busta/messaggio pubblico esatto può variare | Limite controllato: 15.000 gruppi personalizzati attivi | &#x200B;1. **Amministratore:** esamina i gruppi personalizzati in **Utenti > Gruppi di utenti** e determina se un gruppo di destinatari esistente può essere riutilizzato. 2. **L&#39;amministratore:** verifica le dipendenze prima di eliminare un gruppo inutilizzato; non eliminare i gruppi semplicemente per riprovare senza approvazione. 3. **Supporto delle coordinate dell&#39;amministratore di integrazione:** se l&#39;account richiede ulteriore capacità o se il conteggio visualizzato non è chiaro. |
| Impossibile restituire il gruppo creato | 400; `ERROR_GENERIC` per l&#39;errore specifico | `Error`; `Failed to create user group` | &#x200B;1. **Sviluppatore:** conserva la risposta e verifica se la creazione è già avvenuta prima di riprovare. 2. **Amministratore:** controlla **Utenti > Gruppi di utenti** e gli utenti iniziali previsti. 3. **Se il risultato rimane sconosciuto, l&#39;Amministratore di integrazione** coordina il supporto con i dettagli della richiesta redatta. Non presumere che questo errore provi che non è stato creato nulla. |

### Errori di esistenza e stato del gruppo

| Condizione | HTTP e IDENTIFICATORE | Titolo o informazioni esatte sull&#39;origine | Risoluzione dei problemi e proprietario ordinati |
| --- | --- | --- | --- |
| Gruppo mancante alla lettura dei dettagli | 400; `OBJECT_DOESNT_EXIST` | `Object doesn't exist`; le informazioni di origine possono contenere l&#39;ID richiesto | &#x200B;1. **Sviluppatore:** controllare l&#39;ID esatto, l&#39;host regionale e l&#39;account. 2. **Amministratore:** individua il gruppo e il relativo stato in **Utenti > Gruppi di utenti**. 3. **L&#39;Amministratore di integrazione:** controlla l&#39;autorizzazione dell&#39;account se il gruppo esiste altrove; non reinterpretare l&#39;ID di un altro account come accessibile. |
| Gruppo mancante in PUT o group DELETE | 400; `OBJECT_DOESNT_EXIST`, utilizzabile anche come ID errore | `Object doesn't exist`; `UserGroup Id provided is invalid` | &#x200B;1. **Sviluppatore:** verificare l&#39;ID del gruppo di percorsi con una lettura consentita. 2. **L&#39;amministratore:** conferma il gruppo in **Utenti > Gruppi di utenti** e se è stato eliminato o sostituito. 3. **Sviluppatore:** utilizza la destinazione esistente corretta; non ritentare le mutazioni rispetto a un ID non confermato. |
| Gruppo mancante in un&#39;iscrizione scrittura | 400; `OBJECT_DOESNT_EXIST`, utilizzabile anche come ID errore | `Object doesn't exist`; `UserGroup id incorrect` | &#x200B;1. **Sviluppatore:** confermare l&#39;ID del gruppo separatamente e tenere distinti gli identificatori utente. 2. **Amministratore:** esamina **Utenti > Gruppi di utenti**. 3. **L’Amministratore di integrazione:** conferma l’account previsto se l’ID è valido in un altro contesto. Un token Allievo non può concedere l’accesso all’iscrizione come amministratore. |
| Elemento padre mancante o non valido per l&#39;elenco dei gruppi figlio | 400; `BAD_REQUEST` | `Bad request. Check url, params and headers`; `Invalid userGroupId` | &#x200B;1. **Sviluppatore:** fornire l&#39;ID del gruppo padre, non un ID utente. 2. **Amministratore:** conferma la composizione principale e prevista in **Utenti > Gruppi di utenti**. 3. **Sviluppatore:** riprovare a eseguire una lettura pulita del gruppo figlio; un genitore esistente senza figli può restituire legittimamente un elenco vuoto. |
| Il gruppo è stato eliminato | 400; `ERROR_GENERIC` con `errorId=DELETED_USERGROUP` | `Error`; `UserGroup is in Deleted state` | &#x200B;1. **Sviluppatore:** arrestare la mutazione e leggere lo stato corrente del gruppo. 2. **L&#39;amministratore:** verifica se il gruppo è stato eliminato intenzionalmente e, se necessario, seleziona un gruppo di destinatari attivo approvato. 3. **Lo sviluppatore:** non ripete group DELETE o non inventa un corpo di ripristino `state=Active`. In questa posizione non viene pubblicata alcuna API di ripristino. |
| Gruppo di sola lettura | 400; `ERROR_GENERIC` con `errorId=READ_ONLY_USERGROUP` | `Error`; `UserGroup is read only` | &#x200B;1. **Sviluppatore:** confermare `readOnly` e interrompere la mutazione. 2. **Amministratore:** esamina **Utenti > Gruppi di utenti** e utilizza un gruppo personalizzato modificabile o il flusso di lavoro degli attributi upstream supportato. 3. **Lo sviluppatore:** non invia `readOnly=false` o non chiede a un autore di ignorare la proprietà del gruppo. |
| Il tipo di gruppo non è supportato per l&#39;aggiornamento o l&#39;eliminazione dei metadati | 400; `BAD_REQUEST` | `Only user groups of type HIGHER can be updated or deleted` | &#x200B;1. **Sviluppatore:** considera questa limitazione come una restrizione di gruppo personalizzata supportata, non come un campo scrivibile. 2. **Amministratore:** scegli il gruppo personalizzato modificabile corretto in **Utenti > Gruppi di utenti**. 3. **Lo sviluppatore:** non invia una modifica non documentata al tipo o ai criteri per la conversione del gruppo. |
| PUT contiene `data` non Null, inclusa una matrice vuota | 400; `BAD_REQUEST` | `User addition or removal is not allowed in update. Use the dedicated add/remove users endpoints.` | &#x200B;1. **Sviluppatore:** rimuovi `data` dal corpo del PUT e mantieni solo i campi di metadati supportati. 2. **Amministratore:** confermare se l&#39;intento effettivo è una modifica del nome/della descrizione o una modifica diretta dell&#39;iscrizione. 3. **Sviluppatore:** utilizza la richiesta di iscrizione dedicata corrispondente con controlli e conferme. |
| Forniture PUT vuote `name` | 400; `BAD_REQUEST` | `name cannot be blank when provided` | &#x200B;1. **Sviluppatore:** fornire un nome non vuoto o omettere quando si modifica solo la descrizione. 2. **Amministratore:** conferma il nome del gruppo approvato in **Utenti > Gruppi di utenti**. 3. **Sviluppatore:** ha riletto il risultato archiviato dopo la richiesta corretta. |
| Impossibile restituire il gruppo aggiornato | 400; `ERROR_GENERIC` per l&#39;errore specifico | `Error`; `Failed to update user group` | &#x200B;1. **Sviluppatore:** ha letto i dettagli del gruppo corrente prima di riprovare. 2. **Amministratore:** ispezionare il nome, la descrizione, lo stato e le eventuali modifiche concorrenti del gruppo. 3. **L&#39;Amministratore di integrazione:** coordina il supporto per una discrepanza non risolta con una richiesta redatta. Non presumere che un errore restituito abbia annullato ogni modifica. |

### Errori di iscrizione

| Condizione | HTTP e IDENTIFICATORE | Titolo o informazioni esatte sull&#39;origine | Risoluzione dei problemi e proprietario ordinati |
| --- | --- | --- | --- |
| L&#39;elenco di appartenenza `data` è vuoto | 400; `MISSING_PARAM` con `errorId=EMPTY_USER_IDS` | `Missing Param`; `UserIds empty` | &#x200B;1. **Sviluppatore:** fornire almeno un identificatore utente valido. 2. **Amministratore:** confermare gli utenti previsti e l&#39;azione di iscrizione diretta in **Utenti > Gruppi di utenti**. 3. **Sviluppatore:** non utilizza una matrice vuota come richiesta di cancellazione del gruppo. |
| L’aggiunta sincrona include un utente già incluso direttamente | 400; `INVALID_EXISTENT_USERIDS` | `User Id already Exists`; le informazioni di origine possono elencare gli ID | &#x200B;1. **Sviluppatore:** verifica la presenza di una richiesta precedente completata, un batch duplicato o un timeout ambiguo. 2. **Amministratore:** esamina le inclusioni dirette in **Utenti > Gruppi di utenti**, non solo il conteggio effettivo. 3. **Sviluppatore:** esegue la riconciliazione del risultato desiderato e invia solo le nuove aggiunte necessarie. |
| L’aggiunta include un utente eliminato | 400; `INVALID_UNPORCESSABLE_USER` | `Deleted Users can not be processed.`; le informazioni di origine possono elencare gli ID | &#x200B;1. **Sviluppatore:** rimuovere gli ID rifiutati dall&#39;aggiunta pianificata. 2. **Amministratore:** controlla lo stato di ogni utente in **Utenti** e segui il processo del ciclo di vita approvato se è necessaria una riattivazione legittima. 3. **Sviluppatore:** riprovare solo dopo che l&#39;idoneità è stata confermata; un Autore non può ignorare un controllo dell&#39;utente eliminato. |
| La rimozione sincrona è destinata a un utente assente da inclusioni dirette | 400; `USERS_NOT_EXIST_IN_GROUP` | `Users do not belong to the Usergroup`; le informazioni di origine possono elencare gli ID | &#x200B;1. **Sviluppatore:** confronta gli ID richiesti con le rimozioni dirette previste e qualsiasi richiesta precedente riuscita. 2. **L&#39;amministratore:** ha esaminato i gruppi ed esclusioni inclusi in **Utenti > Gruppi di utenti**; un membro effettivo potrebbe essere ereditato. 3. **Amministratore/Sviluppatore:** utilizza la modifica della regola supportata appropriata o la richiesta di rimozione diretta corretta. Non eliminare più volte l&#39;appartenenza ereditata. |
| La rimozione sincrona lascerebbe vuoto un gruppo solo diretto | 400; `PARAM_NOT_AS_EXPECTED` con `errorId=USERGROUP_CANNOT_BE_EMPTY` | `Param not as expected`; `Group should have atleast one user` | &#x200B;1. **Sviluppatore:** interrompere e ispezionare gli utenti finali diretti o i gruppi inclusi previsti. 2. **Amministratore:** mantenere un gruppo di destinatari non vuoto approvato o rivedere il flusso di lavoro separato di eliminazione dei gruppi se il gruppo non è più necessario. 3. **Sviluppatore:** non aggiunge un membro di produzione fittizio o presuppone che la route asincrona rinunci alla restrizione dello stato finale. |
| L’iscrizione effettiva differisce da una modifica riuscita dell’inclusione diretta | Può essere 204/200, non necessariamente un errore API | Regole per gruppi inclusi, esclusioni o un risultato successivo non confermato possono spiegare la differenza | &#x200B;1. **Sviluppatore:** verifica l&#39;utente esatto attraverso una lettura completa dell&#39;iscrizione supportata, non solo `userCount`. 2. **Amministratore:** esamina le inclusioni dirette, i gruppi inclusi e le esclusioni in **Utenti > Gruppi di utenti**. 3. **Sviluppatore:** esegue la riconciliazione del pubblico previsto basato su regole; non sovrascrivere criteri non correlati o ripetere scritture cieche. |

### Errori di convalida della richiesta asincrona

Gli errori di convalida immediata sono diversi dai risultati del webhook successivo. Se si verifica un errore di invio o di trasporto ambiguo, non presumere che non sia in coda nulla.

| Condizione | HTTP e IDENTIFICATORE | Titolo o informazioni esatte sull&#39;origine | Risoluzione dei problemi e proprietario ordinati |
| --- | --- | --- | --- |
| La matrice di identificatori asincroni è troppo grande | 400; `BAD_REQUEST`, potenzialmente con `errorId=BAD_REQUEST` | `Bad request. Check url, params and headers`; `Model size exceeded` | &#x200B;1. **Sviluppatore:** diviso in batch di un massimo di 20 ID utente distinti. 2. **Sviluppatore:** assegnare a ogni batch pianificato il proprio record di correlazione e mantenere il contesto di gruppo/azione. 3. Nessuna impostazione relativa all&#39;amministratore o al gruppo di autori aumenta le dimensioni della richiesta documentata; **l&#39;amministratore dell&#39;integrazione** coordina le domande relative ai limiti del servizio. |
| Troppe voci di metadati | 400; `BAD_REQUEST`, potenzialmente con `errorId=BAD_REQUEST` | `Metadata counts exceeded` | &#x200B;1. **Sviluppatore:** riduci i metadati a un massimo di 50 voci, inclusa la chiave di correlazione. 2. **Sviluppatore:** conserva solo stringhe concise non sensibili necessarie per la corrispondenza della richiamata. 3. Non è richiesta alcuna modifica dell&#39;interfaccia utente del gruppo o dell&#39;autore; l&#39;**Amministratore dell&#39;integrazione** controlla le domande del servizio specifiche dell&#39;account solo se una piccola richiesta valida non riesce. |
| La lunghezza combinata chiave/valore dei metadati è troppo grande | 400; `BAD_REQUEST`, potenzialmente con `errorId=BAD_REQUEST` | `Metadata size exceeded` | &#x200B;1. **Sviluppatore:** ridurre la somma di tutte le lunghezze di chiavi e valori a un massimo di 1.000 caratteri, con spazio di crescita. 2. **Sviluppatore:** archivia record di origine di grandi dimensioni nel proprio sistema e invia un breve riferimento. 3. Non inserire le credenziali nei metadati; nessuna modifica dell’interfaccia utente di amministratore o autore corregge un payload di dimensioni eccessive. |
| I metadati hanno valori null/non supportati o non mantengono i tipi desiderati | Può restituire 400, essere ignorato nei formati non supportati o essere normalizzato | Nessun identificatore di errore univoco promesso per ogni problema di forma metadati | &#x200B;1. **Sviluppatore:** invia un oggetto con valori stringa non Null e una stringa non vuota `event_id` se lo fornisce. 2. **Sviluppatore:** confronta l&#39;ID restituito immediato e la richiesta echeggiata anziché presumere la conservazione JSON byte per byte. 3. Nessuna modifica dell&#39;interfaccia utente del gruppo corregge la forma dei dati. L&#39;**Amministratore di integrazione** controlla la configurazione della richiamata solo per un problema di recapito separato. |
| Invio non riuscito o scaduto | L&#39;errore API specifico può essere 400; `ERROR_INTERNAL` | `An internal error occurred`; `Failed to call API` | &#x200B;1. **Sviluppatore:** conserva l&#39;ID di correlazione previsto e verifica se esiste già una modifica del risultato o dell&#39;appartenenza. 2. **Amministratore di integrazione:** verificare la connettività del listener/servizio e coordinare il supporto utilizzando i dettagli redatti. 3. **Sviluppatore:** decide su un nuovo tentativo solo dopo aver riconciliato il risultato incerto; la parola interno non significa di per sé HTTP 500 o ripetizione sicura. |

Gli errori di stato del corpo condiviso, dell&#39;ID utente e del gruppo vengono applicati anche a entrambi i metodi asincroni. I nomi e gli errori di convalida possono essere visualizzati prima del controllo delle dimensioni, pertanto non è necessario che un batch di grandi dimensioni non abbia esito negativo con un messaggio relativo alle dimensioni.

### Errori di completamento asincrono

Questi sono i problemi di completamento segnalati dopo l&#39;accettazione. Non si tratta dello stato HTTP della richiesta originale. Un completamento non riuscito segnala `data.status` come `FAILURE`, con l&#39;identificatore in `data.error.errorCode` e il testo in `data.error.description` (vedere [Chiavi di callback esatte](#exact-callback-keys)). Elabora lo stato effettivo e i dettagli restituiti.

| Problema di completamento | Possibile identificatore/messaggio | Risoluzione dei problemi e proprietario ordinati |
| --- | --- | --- |
| Il gruppo non è disponibile durante l&#39;elaborazione | `USER_GROUP_NOT_FOUND` / `User group not found` | &#x200B;1. **Sviluppatore:** corrisponde al completamento del batch di azioni/gruppi archiviato. 2. **Amministratore:** verifica se il gruppo è stato rimosso o se la destinazione non è corretta in **Utenti > Gruppi di utenti**. 3. **Sviluppatore:** scegliere una destinazione esistente approvata prima di inviare di nuovo; non sostituire automaticamente un altro gruppo. |
| Gruppo eliminato | `USER_GROUP_DELETED` / `User group is deleted` | &#x200B;1. **Sviluppatore:** interruzione delle azioni dipendenti per il batch non riuscito. 2. **Amministratore:** confermare il ciclo di vita del gruppo desiderato e, se necessario, scegliere un gruppo di destinatari attivo approvato. 3. **Sviluppatore:** non ritenta una scrittura nel gruppo Eliminato o inventa un corpo di ripristino. |
| Il gruppo è di sola lettura durante l&#39;elaborazione | `USER_GROUP_READ_ONLY` / `User group is read only` | &#x200B;1. **Errore del record dello sviluppatore:** senza considerare l&#39;invio come riuscito. 2. **Amministratore:** analizza il gruppo in **Utenti > Gruppi di utenti** e seleziona un gruppo di destinatari modificabile supportato. 3. **Sviluppatore:** inviare di nuovo solo dopo che la destinazione è appropriata; un autore non può concedere la modificabilità. |
| La rimozione lascerebbe un gruppo di sola lettura vuoto | `GROUP_CANNOT_BE_EMPTY` / `Group cannot be empty` | &#x200B;1. **Sviluppatore:**: consente di riconciliare gli utenti finali previsti e i gruppi inclusi. 2. **L&#39;amministratore:** approva un gruppo di destinatari non vuoto o una decisione di eliminazione di gruppo separata. 3. **Sviluppatore:** rivedere l&#39;operazione pianificata; non fare affidamento sull&#39;accettazione per ignorare il controllo dello stato finale. |
| Aggiornamento non completato | `UPDATE_FAILED` / `Update failed` | &#x200B;1. **Sviluppatore:** conserva la richiesta e il risultato effettivo e controlla l&#39;iscrizione corrente. 2. **Amministratore:** controlla il gruppo e le eventuali modifiche simultanee. 3. **Supporto delle coordinate dell&#39;amministratore di integrazione:** se il risultato non è chiaro. Riprovare solo dopo la riconciliazione. |
| Errore di elaborazione | `INTERNAL_ERROR`; i dettagli di accompagnamento possono variare | &#x200B;1. **Sviluppatore:** registrare lo stato effettivo/i dettagli e controllare l&#39;iscrizione corrente prima di ripetere la richiesta. 2. **Amministratore di integrazione:** controllare il problema di richiamata e servizio con il supporto utilizzando dati redatti. 3. **L&#39;amministratore:** conferma lo stato del gruppo e il pubblico previsto. Non modificare le regole di gruppo non correlate solo per eliminare un errore tecnico. |
| Impossibile trovare callback o correlazione di completamento | Nessun risultato completato stabilito | &#x200B;1. **Sviluppatore:** controllare i record `event_id` immediati, nome evento, account e callback salvati per ogni evento. 2. **Amministratore di integrazione:** controllare **Webhook**, la selezione dell&#39;attivatore, lo stato dell&#39;attivazione, l&#39;autenticazione, l&#39;URL di destinazione e **i webhook di test**. 3. **Amministratore/Sviluppatore:** confermare l&#39;appartenenza e risolvere il risultato sconosciuto prima di riprovare; un test di connettività non è un risultato batch. |

### Errori di servizio, downstream e gateway

| Condizione | HTTP e gestione dei messaggi | Risoluzione dei problemi e proprietario ordinati |
| --- | --- | --- |
| Altro errore di richiesta interna o a valle | Alcuni errori del livello API `ERROR_INTERNAL` / `ERROR_OTHER` sono 400 con `An internal error occurred`; l’esatta traduzione a valle può variare | &#x200B;1. **Sviluppatore:** ispezionare lo stato o il titolo effettivo, mantenere l&#39;operazione prevista e rileggere lo stato prima di ripetere una scrittura. 2. **Amministratore:** verificare lo stato del gruppo o dell&#39;utente e se è in esecuzione un altro processo dell&#39;account approvato. 3. **Se una richiesta minima valida continua a non riuscire, l&#39;Amministratore di integrazione** coordina il supporto. Fornisci dettagli redatti, non token o diagnostica contenenti informazioni personali. |
| Limitazione della velocità | Un gateway può restituire 429. L&#39;inviluppo di errore specifico dell&#39;operazione di questa famiglia non è promesso | &#x200B;1. **Sviluppatore:** rispetta il parametro Riprova dopo quando viene fornito, riduce la concorrenza e utilizza il backoff limitato per i tentativi appropriati. 2. **Amministratore dell&#39;integrazione:** esaminare il traffico dell&#39;applicazione aggregata e le percentuali pubblicate per operazione. 3. **Sviluppatore:** esegue la quadratura di una scrittura incerta prima di riprovare. Nessuna impostazione dell&#39;interfaccia utente di gruppo o Autore rimuove i limiti di velocità. |
| Lo stato del gateway, del metodo, del tipo di supporto o del servizio upstream non rientra negli errori API elencati | I gateway possono restituire 403, 404, 405, 406, 415, 5xx o un corpo diverso | &#x200B;1. **Sviluppatore:** verifica host, metodo, percorso, intestazioni e identificatori di richieste senza registrare segreti. 2. **L&#39;Amministratore di integrazione:** verifica la disponibilità di autorizzazioni, criteri gateway o servizi come indicato dalla risposta effettiva. 3. **Amministratore/Autore:** controllare la configurazione del gruppo o del contenuto solo quando l&#39;errore identifica la risorsa. Non utilizzare le modifiche dell&#39;interfaccia utente come ripristino universale. |
| HTTP 200 con risultati o avvisi parziali/vuoti | Inspect `data`, ID richiesti e restituiti, continuazione e `meta.errors` se presenti | &#x200B;1. **Lo sviluppatore:** non presuppone che siano stati restituiti tutti gli ID o i campi richiesti. Riconciliare la risposta completa. 2. **Amministratore:** confermare il gruppo/utente/catalogo desiderato in modo indipendente nell&#39;interfaccia utente corrispondente. 3. **Sviluppatore:** ripete solo la necessaria lettura autorizzata o la segnalazione di una discrepanza riproducibile; un elenco vuoto non è una prova di input valido o di dati dell&#39;account. |

## Note importanti sull’utilizzo

- **Scegliere deliberatamente il ruolo effettivo.** Un Allievo può elencare solo i propri gruppi tramite l’unica operazione supportata. In Accesso come Amministratore, il filtro per annunci destinato solo agli Allievi non diventa un parametro Amministratore.
- **Gestire separatamente l&#39;appartenenza diretta ed effettiva.** Un utente può apparire attraverso un gruppo incluso e un’esclusione può influire sul pubblico finale. I corpi di aggiunta/rimozione diretta non sono un editor di criteri completo.
- **Non utilizzare modelli di risposta come corpi di scrittura.** La creazione e il PUT utilizzano campi flat name/description; l’appartenenza utilizza un wrapper array di identificatori utente. Un ID gruppo non è un ID utente.
- **Non dedurre una dimensione massima del gruppo da un limite di richieste.** Il limite di creazione per 100 utenti, la dimensione batch asincrona per 20 utenti, il limite di ricerca per 10 ID e le dimensioni della pagina di lettura servono a scopi diversi.
- **Separare le ricerche di ID noti dai filtri.** È possibile ignorare i filtri con `ids`. Una combinazione di richieste non è una regola di autorizzazione o di selezione dei dati affidabile.
- **Controllare la risposta effettivamente arrivata.** Un gruppo creato utilizza 201, le tre operazioni sincrone senza contenuto ne utilizzano 204 e un invio asincrono ne utilizza 200 con `event_id`. Non richiedere una risorsa JSON in una risposta priva di contenuto.
- **Un titolo di errore non è una classe HTTP.** Diversi errori a livello di API con un titolo di errore interno sono HTTP 400. Alcuni oggetti mancanti restituiscono anche 400, non 404.
- **Nessun grafico di inclusione esistente.** Le relazioni mancanti non provano l&#39;assenza di membri. Utilizzare le letture separate supportate, non i percorsi di inclusione inventati o la pluralizzazione di risorse generiche.
- **Non trasformare la ricerca in una garanzia di unicità.** Leggere i dettagli del gruppo selezionato e confermarne l&#39;idoneità. Questa guida non garantisce la semantica esatta della corrispondenza dei nomi e i criteri per i nomi duplicati.
- **Un cursore è un contesto di continuazione temporaneo.** Non conservarlo come checkpoint di sincronizzazione durevole. Gli elenchi di gruppi non sono feed di eliminazione/modifica o snapshot atomico.
- **Utilizzare la correlazione asincrona con attenzione.** Mantieni `event_id` e correla ogni evento di richiamata. Non presumere che il riutilizzo di un valore chiamante impedisca l’invio di duplicati o che una marca temporale dimostri una scadenza di elaborazione.
- **Coordinate modifiche allo stesso gruppo.** Evitate scritture sovrapposte non rilevate o una combinazione di modifiche dell’interfaccia utente e dell’API che l’applicazione non è in grado di risolvere. Queste operazioni non documentano un token di concorrenza client o una transazione a richiesta multipla.
- **Controlla separatamente l&#39;accesso alla formazione a valle.** L’appartenenza a gruppi, la condivisione dei cataloghi, l’abilitazione dei cataloghi, i consigli, la pubblicazione dei corsi di formazione e l’iscrizione sono configurazioni distinte.
- **Mantenere i limiti di sicurezza nell&#39;integrazione.** ID gruppo Protect, dati dei membri, token, autenticazione di richiamata e registri. Un campo o un filtro di risposta selezionato non è un limite di autorizzazione.

## Creare flussi di lavoro comuni

### Creare un gruppo di destinatari personalizzato e confermarlo

1. **Amministratore:** approva il gruppo di destinatari e scegli gli utenti iniziali idonei nell&#39;account. Verificare che non esista già un gruppo personalizzato appropriato.
2. **Sviluppatore:** invia il corpo di creazione flat con 1-100 ID utente ACTIVE distinti, utilizzando un token `admin:write` autorizzato.
3. Registrare l&#39;ID gruppo della risposta 201 e leggere i dettagli del gruppo con `admin:read`.
4. Confermare i metadati archiviati e i membri effettivi. Se la descrizione è stata omessa/vuota, esaminare il fallback archiviato anziché presumere che sia rimasto assente.
5. Aggiungi altri utenti diretti tramite il flusso di lavoro di iscrizione supportato, confermando ogni richiesta o batch. Non presumere che il gruppo iniziale e le scritture successive siano una transazione.
6. **Amministratore:** configura separatamente qualsiasi condivisione del catalogo, consiglio, assegnazione o altro flusso di lavoro dipendente richiesto.

### Riconciliare un gruppo di destinatari esterno

1. **Sviluppatore:** definisce il sistema proprietario dell&#39;elenco di utenti diretti previsto. Non partire dal presupposto che ogni membro effettivo sia un membro diretto che l’integrazione deve rimuovere.
2. **Amministratore:** esamina le inclusioni e le esclusioni basate su gruppi e concorda sul modo in cui interagiscono con il pubblico del sistema esterno.
3. Leggere i dati necessari relativi all’account, all’utente o al gruppo con l’autorizzazione appropriata, seguendo tutte le pagine. Associare le identità esterne agli ID utente numerici ALM effettivi.
4. Separare le aggiunte dirette previste dagli assorbimenti diretti. Prima di modificare qualsiasi elemento, verifica l’idoneità degli utenti, la modificabilità dei gruppi e il requisito finale non vuoto.
5. Utilizza piccole richieste sincrone per un flusso interattivo approvato o invia batch asincroni di un massimo di 20 utenti con record di correlazione separati.
6. Tenere traccia degli errori indipendentemente. Conferma l’appartenenza effettiva finale dopo l’elaborazione invece di dedurla da un conteggio inviato.
7. Esaminare le appartenenze ereditate o escluse impreviste con l&#39;amministratore. Non sovrascrivere criteri non correlati o utilizzare un cursore di ricerca salvato come punto iniziale della sincronizzazione successiva.

### Modificare il nome di un gruppo senza modificare l’appartenenza

1. **Amministratore:** confermare l&#39;esatto gruppo personalizzato modificabile e il nuovo nome/descrizione approvato.
2. **Sviluppatore:** ha letto il gruppo corrente, quindi invia PUT solo con i campi flat supportati previsti. Ometti completamente `data`.
3. Controllare l&#39;ID gruppo restituito e leggere di nuovo i dettagli. Confermare i valori memorizzati anziché basarsi solo sullo stato 200.
4. Lascia inalterati l&#39;iscrizione diretta, i gruppi inclusi, le esclusioni e il ciclo di vita del gruppo. Una descrizione vuota non è un&#39;operazione chiara documentata.

### Esaminare il catalogo mancante o il suggerimento di un Allievo

1. **Sviluppatore:** confermare il token dell’Allievo e utilizzare l’ID dello stesso per la lettura dell’iscrizione. Non utilizzare un token di Allievo condiviso per un altro utente.
2. **Amministratore:** controlla l’Allievo e l’iscrizione effettiva in **Utenti > Gruppi di utenti**, incluse inclusioni ed esclusioni.
3. Per l’accesso al catalogo, selezionate **Cataloghi > catalogo selezionato > Condividi internamente**, i gruppi di destinazione e l’abilitazione del catalogo. Un risultato di gruppo da solo non concede l’accesso al catalogo.
4. Per suggerimenti, controllare **Annunci**, l&#39;impostazione di visualizzazione per il gruppo di destinatari, la pubblicazione/pianificazione e il nome del gruppo. Il filtro solo annuncio dell’Allievo non è un elenco di tutti i destinatari dell’annuncio.
5. **Autore o amministratore proprietario del contenuto:** controllare la pubblicazione/disponibilità del corso di formazione solo quando il problema a valle identifica il contenuto. La proprietà del contenuto non concede le autorizzazioni di modifica del gruppo.
6. Verifica nuovamente la visualizzazione dell’Allievo appropriata. Non modificare l’appartenenza al gruppo solo per risolvere un token non valido, un ID utente errato o una query non supportata.

### Rimozione di un pubblico gestito dall’integrazione

1. **Sviluppatore:** interrompere le nuove scritture automatizzate nel gruppo desiderato e risolvere i batch asincroni in sospeso prima di una modifica del ciclo di vita.
2. **Amministratore:** esamina le dipendenze relative a catalogo, consiglio, assegnazione e rapporti e decide se eliminare il gruppo.
3. Leggere i dettagli del gruppo per verificare che la destinazione sia un gruppo personalizzato modificabile e che non sia già stata eliminata.
4. Invia il DELETE di gruppo supportato senza corpo e considera un 204 come un successo senza analisi JSON.
5. Conferma lo stato del gruppo tramite una lettura autorizzata e aggiorna i tuoi record. Non presumere che i record utente siano stati eliminati, che le iscrizioni precedenti siano state annullate o che esista un endpoint di ripristino.
6. Se l’esito è incerto, controlla lo stato prima di riprovare. L’eliminazione ripetuta può restituire un errore di gruppo eliminato.

## Preparazione per l&#39;avvio

Utilizzare un account di test e un piccolo gruppo di record di test approvati. Gli ID di esempio in questa guida non sono veri e propri staffaggi di prova.

| Verifica | Proprietario | Criteri di completamento |
| --- | --- | --- |
| Area geografica e autorizzazione corrette | Amministratore/Sviluppatore dell’integrazione | L’autorizzazione e gli host API corrispondono all’account; i token sono protetti |
| Separazione Allievo/Amministratore | Sviluppatore | La lettura autonoma dell’Allievo funziona per l’utente che ha effettuato l’accesso; le operazioni dell’Allievo non supportate non sono disponibili |
| Richieste di lettura | Sviluppatore/Amministratore | Elenchi di conti, dettagli, ricerche, gruppi secondari e gruppi di utenti vengono interpretati come forme risorsa proprie |
| Paging e filtri | Sviluppatore | I normali flussi di offset e cursori di ricerca vengono gestiti separatamente; le ricerche con ID non si basano sui filtri; l’eccezione di annuncio dell’Allievo viene gestita |
| Corpo di creazione piatto | Sviluppatore/Amministratore | Viene creato un gruppo personalizzato di test con gli utenti iniziali idonei, gli ID restituiti registrati e i valori memorizzati confermati |
| Comportamento PUT | Sviluppatore/Amministratore | Il nome o la descrizione vengono letti di nuovo; i dati di appartenenza non vengono inviati; i valori null/vuoti non vengono utilizzati come garanzia di cancellazione |
| Iscrizione sincrona | Sviluppatore/Amministratore | I risultati di aggiunta/rimozione sono confermati, inclusi i casi già diretti, ereditati, esclusi e dell’ultimo utente |
| Invio asincrono | Sviluppatore | Ogni batch rimane entro i limiti utente/metadati e viene archiviato con il proprio record gruppo/azione/correlazione |
| Completamento asincrono | Amministratore/Sviluppatore dell’integrazione | I callback di aggiunta e rimozione effettivi corrispondono, gli stati elaborati e l&#39;iscrizione prevista confermata |
| Esiti e ripetizioni sconosciuti | Sviluppatore | Timeout, callback ripetuti, risultati mancanti e scritture ambigue non producono un nuovo invio non visibile |
| Presentazione di errore | Sviluppatore | L’app accetta varie buste di errore, conserva titoli/ID utili e non espone dati diagnostici o personali |
| Eliminazione dei gruppi | Amministratore/Sviluppatore | L’eliminazione dei test approvata non restituisce alcun contenuto ed è confermata separatamente dal ciclo di vita o dall’iscrizione dell’utente |
| Flussi di lavoro dipendenti | Amministratore/Autore, se applicabile | Condivisione del catalogo, annunci e prerequisiti del contenuto sono controllati in modo indipendente |
| Controllo del traffico | Amministratore/Sviluppatore dell’integrazione | Le frequenze operative pubblicate e le risposte al servizio osservate sono rispettate senza presupporre endpoint non elencati limitati |

Prima di apportare modifiche alla produzione, documentare l&#39;utente a cui appartengono le regole del gruppo, il sistema a cui appartiene l&#39;iscrizione diretta, l&#39;utente che può approvare l&#39;eliminazione e il modo in cui il team risolverà un batch inviato con un risultato sconosciuto. Queste operazioni non determinano l&#39;atomicità su più richieste, la consegna esatta una volta, la garanzia del tempo di completamento o la capacità illimitata di batch/esportazione.

## Domande frequenti

**Un Allievo può creare o modificare il proprio gruppo?**
Nessuna operazione in questo tag fornisce tale funzionalità. L’operazione dell’Allievo è `GET /users/{userId}/userGroups` per l’ID dello stesso Allievo autenticato. La creazione, gli aggiornamenti dei metadati, le modifiche all’iscrizione, l’eliminazione dei gruppi, gli elenchi degli account, i dettagli, la ricerca e le letture dei gruppi secondari sono operazioni di amministrazione qui.

**L’accesso come Amministratore include il filtro per l’annuncio da parte dell’Allievo?**
Non come parametro di amministrazione pubblicato. `filter.announcedGroupsOnly` è di sola lettura e ha un significato specifico per gli annunci di suggerimenti di qualificazione. Non aggiungerlo a una richiesta di amministratore che prevede la visualizzazione dell’Allievo.

**È possibile creare un gruppo vuoto o crearne uno utilizzando solo un nome?**
Non tramite questa operazione di creazione. Invia un nome non vuoto e da 1 a 100 utenti distinti dello stesso account ACTIVE. Il flusso di lavoro completo di creazione basata su regole dell’interfaccia utente amministratore è diverso dall’ente pubblico limitato illustrato qui.

**Un gruppo è limitato a 100 membri?**
Il limite di 100 utenti si applica alla richiesta di creazione iniziale. Non viene stabilita una dimensione massima permanente per i gruppi. Il limite di richieste asincrone è separatamente di 20 utenti per batch e in questo caso non viene specificato un limite di appartenenze sincrone.

**Perché la creazione restituisce 201 quando il riferimento indica 200?**
La creazione utilizza 201 Created. Gestisce la risorsa gruppo restituita e registra l&#39;ID gruppo effettivo. L&#39;eliminazione sincrona dei gruppi e l&#39;aggiunta/rimozione diretta dei membri utilizzano 204 senza corpo anche quando la voce di successo generica del riferimento è 200.

**Inserire un corpo di creazione o di PUT in data.attributes?**
N. Utilizzare l&#39;array di identificatori flat `name`, `description` e, per la creazione, l&#39;array iniziale `data` visualizzato nella sezione corrispondente. PUT rifiuta `data` non Null. Un modello di risorse di risposta non è un modello di richiesta.

**DELETE significa sempre nessun corpo?**
N. L&#39;eliminazione dei gruppi non ha corpo, ma le operazioni di DELETE dell&#39;appartenenza sincrona e asincrona richiedono il corpo della matrice `data`. Verifica che il client HTTP e i proxy lo conservino.

**È possibile utilizzare l&#39;opzione di inclusione per recuperare i membri del gruppo o i gruppi figlio?**
In questa famiglia non esiste alcun percorso di inclusione supportato. Per i membri effettivi, utilizzare la lettura immediata del gruppo figlio o l&#39;API utente dell&#39;amministratore correlata. Un&#39;inclusione ignorata non viene espansa correttamente e può comunque influire sulla convalida delle dimensioni di pagina generica.

**Perché la rimozione di un utente lo lascia nel gruppo effettivo?**
L’API rimuove un’inclusione diretta, non un percorso basato su regole, tramite un altro gruppo incluso e non crea un’esclusione. L’Amministratore deve controllare le regole di inclusione ed esclusione. La rimozione diretta ripetuta non sostituisce la modifica della regola.

**Perché la rimozione dell&#39;ultimo utente è stata rifiutata?**
L&#39;operazione non può lasciare un gruppo di sola lettura senza utenti. Una rimozione asincrona può essere accettata per prima e non riuscire più tardi in questa condizione di stato finale. Chiedere all’amministratore di approvare un gruppo di destinatari non vuoto appropriato o una decisione di eliminazione di gruppo distinta.

**Un event_id asincrono dimostra che gli utenti sono stati modificati?**
N. Conferma la presentazione. Attendere l&#39;evento di completamento di aggiunta/rimozione corrispondente, controllarne lo stato e confermare l&#39;appartenenza prevista se necessario. Non è un ID API dei processi o una chiave di identità documentata.

**I metadati forniti torneranno inalterati?**
Utilizzare valori stringa non Null concisi. È possibile normalizzare altri valori in stringhe e ALM può aggiungere o generare l&#39;ID di correlazione. Confronta l’identificatore restituito e la richiesta eco effettiva, anziché presumere l’equivalenza arbitraria del round-trip JSON.

**È possibile salvare un cursore di ricerca e utilizzarlo per la sincronizzazione giornaliera successiva?**
Non considerare un cursore come un checkpoint di sincronizzazione durevole. Appartiene alla sequenza di richiesta e non stabilisce un feed di modifica o eliminazione completo. Avviare una nuova analisi e riconciliare i risultati in base all&#39;identità della risorsa per una sincronizzazione successiva.

**Un elenco 200 vuoto dimostra che gli ID utente, catalogo o gruppo sono validi?**
N. Il comportamento di elenco vuoto o parziale è diverso dal comportamento di una singola risorsa mancante. Confermare la risorsa di destinazione separatamente. Un dettaglio gruppo mancante può restituire 400 `OBJECT_DOESNT_EXIST`, mentre una richiesta dell&#39;utente amministratore per un utente numerico sconosciuto può restituire un elenco vuoto.

**È garantito che nameStartsWith esegua una corrispondenza esatta del prefisso?**
Il nome del parametro e la dicitura di contenimento del nome del riferimento non stabiliscono una semantica di corrispondenza esatta. Verificare il comportamento di ricerca necessario per l&#39;applicazione, controllare i nomi restituiti e utilizzare l&#39;ID del gruppo selezionato per i dettagli. Non utilizzare la ricerca come controllo di univocità esatto.

**Un autore può correggere un errore OAuth o un gruppo di sola lettura?**
Un Autore non sostituisce le autorizzazioni di gruppo o le concessioni OAuth. L’Amministratore possiede la configurazione di gruppi/utenti e l’Amministratore di integrazione è proprietario dell’autorizzazione dell’applicazione e della configurazione del webhook. Coinvolgi un Autore per i prerequisiti specifici per il contenuto solo quando sono pertinenti.

## Risorse aggiuntive

| Risorsa | Utilizzalo per |
| --- | --- |
| [Riferimento API Swagger USA](https://learningmanager.adobe.com/docs/primeapi/v2/) | Seleziona il ruolo e analizza l’operazione per un account USA |
| [Riferimento API Swagger UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | Punto di ingresso di riferimento regionale per un conto UE |
| [Riferimento API Swagger APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | Punto di ingresso di riferimento regionale per un account APAC |
| [Informazioni di riferimento sulle API di France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | Punto di ingresso di riferimento regionale per un conto in Francia |
| [Manuale per sviluppatori Adobe Learning Manager](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual) | Registrazione dell’applicazione OAuth e concetti API v2 generali |
| [Gruppi di utenti in Adobe Learning Manager](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/user-management/user-group) | Impostazione del gruppo di amministratori, regole di inclusione/esclusione, modifica, membri ed eliminazione |
| [Cataloghi](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/catalogs) | Configurazione del catalogo, abilitazione e condivisione dei gruppi |
| [Annunci](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/announcements) | Gruppi di destinatari dei suggerimenti e pubblicazione/pianificazione |
| [API pubbliche asincrone per l&#39;appartenenza al gruppo di utenti](https://experienceleague.adobe.com/en/docs/learning-manager/using/api-changes/api-changes-alm#asynchronous-public-apis-for-user-group-membership) | Guida alla richiesta asincrona pubblica e alla correlazione |
| [Webhook per l&#39;aggiunta e la rimozione dell&#39;iscrizione al gruppo di utenti](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/webhooks/webhooks#webhooks-for-adding-and-removing-user-group-membership) | Eventi di completamento, esempi di richiamata e configurazione dell’Amministratore di integrazione |

Utilizza l’host regionale assegnato dell’account per le richieste di autorizzazione e API. Redigi token e informazioni personali prima di condividere i record Richiedi URL, Curl, risposte o webhook. Verificare le modifiche con i record di test approvati prima dell&#39;utilizzo in produzione.
