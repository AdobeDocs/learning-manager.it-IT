---
title: API utente di Adobe Learning Manager - Guida per gli sviluppatori
description: Collega profili Allievo, iscrizioni, risultati, abilità, notifiche e premi con le tue applicazioni.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: user
endpoint_count: 34
http_methods:
  - GET
  - POST
  - PATCH
  - DELETE
source-git-commit: ec9f7b8592f2b85937b45ed504c2c1465c9f8977
workflow-type: tm+mt
source-wordcount: '32405'
ht-degree: 2%
---

# API utente Adobe Learning Manager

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

Connetti le persone e i flussi di lavoro di apprendimento con le API utente di Adobe Learning Manager. Crea esperienze Allievi personalizzate, automatizza le attività supportate per utenti e iscrizioni e aggiungi risultati, abilità, notifiche e premi alle tue applicazioni.

Questa guida spiega 34 operazioni delle API utente, tra cui l’accesso per Allievi e Amministratori, esempi di richieste, informazioni correlate, requisiti di configurazione e risoluzione dei problemi. Utilizzare le tabelle delle autorizzazioni degli endpoint per scegliere l&#39;accesso corretto per ogni attività.

**Prima di iniziare:** registrare l&#39;applicazione e ottenere un token di accesso con le autorizzazioni necessarie. Prima di utilizzare i dati dell’Allievo, verifica le modifiche, le iscrizioni, i ripristini di avanzamento, i livelli e le transazioni point degli utenti in un account di prova.

[Apri il riferimento API Swagger per l’area dell’account](#test-in-the-swagger-api-reference).

## Sommario

1. [Ambito e mappa delle risorse](#scope-and-resource-map)
2. [Riferimento rapido e matrice dei ruoli](#quick-reference-and-role-matrix)
3. [Dipendenze di impostazione dell’amministratore, dell’autore e dell’integrazione](#admin-author-and-integration-setup-dependencies)
4. [Autenticazione, aree geografiche, privacy e sicurezza in scrittura](#authentication-regions-privacy-and-write-safety)
5. [Convenzioni, famiglie di payload, paginazione e limiti](#conventions-payload-families-pagination-and-limits)
6. [Riferimento a campo risorsa e relazione](#resource-field-and-relationship-reference)
7. [Endpoint 1: GET /user](#endpoint-1)
8. [Endpoint 2: GET /userGroups/{userGroupId}/users](#endpoint-2)
9. [Endpoint 3: GET /users](#endpoint-3)
10. [Endpoint 4: POST /users](#endpoint-4)
11. [Endpoint 5: GET /users/{email}/accounts](#endpoint-5)
12. [Endpoint 6: DELETE /users/{id}](#endpoint-6)
13. [Endpoint 7: GET /users/{id}](#endpoint-7)
14. [Endpoint 8: PATCH /users/{id}](#endpoint-8)
15. [Endpoint 9: GET /users/{id}/enrollments](#endpoint-9)
16. [Endpoint 10: POST /users/{id}/enrollments](#endpoint-10)
17. [Endpoint 11: DELETE /users/{id}/enrollments/{enrollmentId}](#endpoint-11)
18. [Endpoint 12: GET /users/{id}/enrollments/{enrollmentId}](#endpoint-12)
19. [Endpoint 13: PATCH /users/{id}/enrollments/{enrollmentId}](#endpoint-13)
20. [Endpoint 14: POST /users/{id}/userRedeemGamificationPoints](#endpoint-14)
21. [Endpoint 15: GET /users/{userId}/learningObjects/{loId}/userBadges](#endpoint-15)
22. [Endpoint 16: POST /users/{userId}/moduleResetPost](#endpoint-16)
23. [Endpoint 17: GET /users/{userId}/skillInterests](#endpoint-17)
24. [Endpoint 18: GET /users/{userId}/userBadges](#endpoint-18)
25. [Endpoint 19: GET /users/{userId}/userBadges/{id}](#endpoint-19)
26. [Endpoint 20: GET /users/{userId}/userGroups](#endpoint-20)
27. [Endpoint 21: POST /users/{userId}/userModuleGrade](#endpoint-21)
28. [Endpoint 22: GET /users/{userId}/userNotifications](#endpoint-22)
29. [Endpoint 23: GET /users/{userId}/userSkills](#endpoint-23)
30. [Endpoint 24: GET /users/{userId}/userSkills/{id}](#endpoint-24)
31. [Endpoint 25: POST /users/externalGamificationPoint](#endpoint-25)
32. [Endpoint 26: POST /avatar](#endpoint-26)
33. [Endpoint 27: DELETE /avatar](#endpoint-27)
34. [Endpoint 28: GET /users/{id}/calendar](#endpoint-28)
35. [Endpoint 29: GET /users/userNotifications/{id}](#endpoint-29)
36. [Endpoint 30: PATCH /users/{userId}/userNotifications/{id}](#endpoint-30)
37. [Endpoint 31: PUT /users/{userId}/userNotificationsMarkRead](#endpoint-31)
38. [Endpoint 32: GET /userSettings](#endpoint-32)
39. [Endpoint 33: PATCH /userSettings](#endpoint-33)
40. [Endpoint 34: GET /loResourceGrades/{id}](#endpoint-34)
41. [Risoluzione degli errori](#troubleshoot-errors)
42. [Note importanti sull’utilizzo](#important-usage-notes)
43. [Creare flussi di lavoro comuni](#build-common-workflows)
44. [Risoluzione dei problemi e preparazione per l’avvio](#resolve-issues-and-prepare-for-launch)
45. [Domande frequenti](#faq)
46. [Risorse aggiuntive](#additional-resources)

Per le chiavi JSON esatte e i passaggi di espansione di tipo clean-call, vedere [Utilizzare include per recuperare informazioni correlate](#use-include-to-retrieve-related-information).

## Ambito e mappa delle risorse

Il tag **utente** è un raggruppamento di riferimenti API, non un singolo limite di autorizzazione uniforme. Queste operazioni si svolgono su più tipi di risorse e flussi di lavoro delle applicazioni.

| Area | Operazioni | Preoccupazione principale |
| --- | --- | --- |
| Identità e ciclo di vita dell&#39;utente | Utente corrente; elenco utenti/dettagli/creazione/aggiornamento/eliminazione; individuazione account e-mail | Identità, titolarità da parte del sistema responsabile per questi dettagli, privacy, modificabilità sul campo |
| Gruppi | Membri del gruppo; gruppi di utenti | Iscrizione e visibilità del pubblico, non iscrizione automatica |
| Iscrizioni | Elenco/crea/dettaglio/aggiorna/elimina in /users/{id}/enrollments | Date di accesso al contenuto e di assegnazione amministrativa del corso |
| Credenziali | Elenco/dettagli dei distintivi per utente e distintivi per LO | Riconoscimenti ottenuti e definizioni di badge configurate |
| Abilità | Interessi sulle abilità e abilità utente acquisite/in corso | L’interesse non è un successo e un’abilità dell’utente non è una definizione di abilità |
| Notifiche | Elenco delle notifiche utente, dettagli, aggiornamento e contrassegno di lettura | L’elenco è di sola lettura nell’API, incluso il contesto di amministratore; i dettagli, l’aggiornamento e il contrassegno di lettura sono di sola lettura |
| Avanzamento e valutazione | moduleResetPost; userModuleGrade | Modifiche distruttive del progresso, effetti collaterali dei risultati, identità di contenuto/istanza |
| Gamification | Riscattare punti; aggiungere punti esterni | Disciplina delle transazioni di tipo finanziario e controlli dei risultati |
| Allievo self-service | Avatar; calendario; impostazioni per non disturbare; livello di risorsa di un modulo | Operazioni solo per gli Allievi che agiscono sull’Allievo che ha effettuato l’accesso |

### Terminologia importante

- **Utente**: utente dell&#39;account ALM identificato da un ID utente stringa. Una persona/e-mail può essere associata a più account. Un record utente ALM non è un&#39;API di eliminazione delle identità di Adobe.
- **Interno/Esterno**: popolazioni di utenti; non ruoli OAuth. L’operazione di creazione dell’utente accetta solo INTERNAL, anche se l’interfaccia utente supporta altri flussi di lavoro di onboarding per utenti esterni.
- **Allievo/Amministratore**: ruoli API validi. Una persona che detiene entrambi i ruoli nell’interfaccia utente non fa sì che un token del contesto dell’Allievo si comporti come token di amministratore.
- **Oggetto di apprendimento (LO)**: corso, programma di apprendimento, certificazione o risorsa formativa. I Programmi di apprendimento (chiamati anche Percorsi di apprendimento) mantengono il termine API learningProgram.
- **Istanza LO**: istanza/pianificazione concreta di un LO. Un ID istanza pubblico non è un ID di registrazione utente.
- **Iscrizione**: l&#39;iscrizione di un utente specifico in un&#39;istanza. Gli ID restituiti devono essere mantenuti; non derivarli dividendo gli altri ID nel codice dell&#39;applicazione.
- **Iscrizione primaria e aggiuntiva**: quando un corso consente l’iscrizione multipla, un Allievo ha un’iscrizione primaria al corso e può avere iscrizioni aggiuntive in altre istanze dello stesso corso. Ciascuno ha il proprio ID di iscrizione. L’elenco di iscrizioni predefinito restituisce solo le iscrizioni principali. Vedere l&#39;endpoint 10.
- **Badge utente/abilità utente/interesse abilità**: un record di riconoscimento, un record di abilità/avanzamento dell’Allievo e un interesse dell’Allievo. Nessuno è intercambiabile con la definizione di abilità/badge sottostante.

## Riferimento rapido e matrice dei ruoli

Tutti i percorsi sono relativi all&#39;host regionale seguito da **/primeapi/v2**. I percorsi e i nomi dei parametri fanno distinzione tra maiuscole e minuscole. &quot;Non supportato&quot; significa assente dal riferimento API Swagger di quel ruolo, non che l’aggiunta di ulteriori parametri di query lo autorizzi.

| # | Funzionamento | Contesto Allievo | Contesto amministratore | Restrizione principale |
| --- | --- | --- | --- | --- |
| 1 | `GET /user` | Allievo:read | amministratore:read | Chiamante autenticato |
| 2 | `GET /userGroups/{userGroupId}/users` | Non supportato | amministratore:read | Lettura iscrizione al gruppo di amministratori |
| 3 | `GET /users` | Allievo:read | amministratore:read | Regole di visibilità e gamification degli Allievi |
| 4 | `POST /users` | Non supportato | amministratore:write | Solo creazione ACTIVE interna |
| 5 | `GET /users/{email}/accounts` | Nessun ambito specifico del ruolo | Nessun ambito specifico del ruolo | Dichiarazione speciale di individuazione account (cfr. endpoint 5) |
| 6 | `DELETE /users/{id}` | Non supportato | amministratore:write | 204 in API; non un&#39;operazione di rimozione permanente |
| 7 | `GET /users/{id}` | Allievo:read | amministratore:read | Destinazione esplicita; visibilità e restrizioni dei campi condivisi tra pari |
| 8 | `PATCH /users/{id}` | Allievo:write | amministratore:write | Sottoinsieme di Allievi modificabile/autonomo; le differenze tra gli Amministratori |
| 9 | `GET /users/{id}/enrollments` | Non supportato | amministratore:read | Solo amministratore; corso di tipo LO predefinito |
| 10 | `POST /users/{id}/enrollments` | Non supportato | amministratore:write | Assegnazione amministratore; parametri di query, nessun corpo JSON |
| 11 | `DELETE /users/{id}/enrollments/{enrollmentId}` | Non supportato | amministratore:write | Solo amministratore; annullamento dell’iscrizione JobAid rifiutato |
| 12 | `GET /users/{id}/enrollments/{enrollmentId}` | Non supportato | amministratore:read | L&#39;iscrizione deve appartenere all&#39;utente del percorso |
| 13 | `PATCH /users/{id}/enrollments/{enrollmentId}` | Non supportato | amministratore:write | Solo LastAccessDate del corso |
| 14 | `POST /users/{id}/userRedeemGamificationPoints` | Non supportato | amministratore:write | Scrittura con riscatto automatico amministratore |
| 15 | `GET /users/{userId}/learningObjects/{loId}/userBadges` | Non supportato | amministratore:read | Solo amministratore; impaginazione del cursore |
| 16 | `POST /users/{userId}/moduleResetPost` | allievo:write, allievo:read | admin:read, admin:write | Modifica l’avanzamento dell’Allievo; controlli specifici dei ruoli |
| 17 | `GET /users/{userId}/skillInterests` | Allievo:read | amministratore:read | Filtro tipo di interesse richiesto |
| 18 | `GET /users/{userId}/userBadges` | Allievo:read | amministratore:read | Scostamento Allievo; cursore Amministratore |
| 19 | `GET /users/{userId}/userBadges/{id}` | Allievo:read | amministratore:read | Autonomia dell’Allievo; controlli sulla proprietà dei riconoscimenti |
| 20 | `GET /users/{userId}/userGroups` | Allievo:read | amministratore:read | Allievo self-service; annuncio filter solo Allievo |
| 21 | `POST /users/{userId}/userModuleGrade` | Non supportato | amministratore:write | Livello modulo; aggiornamento non parziale |
| 22 | `GET /users/{userId}/userNotifications` | Allievo:read | amministratore:read | Autonomo anche per l&#39;amministratore |
| 23 | `GET /users/{userId}/userSkills` | Allievo:read | amministratore:read | Autonomo Allievo; controlli di proprietà con ID esplicito |
| 24 | `GET /users/{userId}/userSkills/{id}` | Allievo:read | amministratore:read | Autonomo Allievo; proprietà ID abilità utente |
| 25 | `POST /users/externalGamificationPoint` | Non supportato | amministratore:write | Scrittura evento punto esterno amministratore |
| 26 | `POST /avatar` | Allievo:write | Non supportato | L’Allievo stesso; l’immagine viene fornita tramite URL |
| 27 | `DELETE /avatar` | Allievo:write | Non supportato | L’Allievo se stesso; rimuove l’avatar |
| 28 | `GET /users/{id}/calendar` | Allievo:read | Non supportato | Calendario Allievo; scegli una finestra per il mese, il trimestre o l’anno |
| 29 | `GET /users/userNotifications/{id}` | Allievo:read | Non supportato | Una notifica; nessun ID utente nel percorso |
| 30 | `PATCH /users/{userId}/userNotifications/{id}` | Allievo:write | Non supportato | Autonomo Allievo; stato di lettura e azione |
| 31 | `PUT /users/{userId}/userNotificationsMarkRead` | Allievo:write | Non supportato | Se stesso Allievo; corpo dell’array JSON |
| 32 | `GET /userSettings` | Allievo:read | Non supportato | Le impostazioni di non disturbare del chiamante |
| 33 | `PATCH /userSettings` | Allievo:write | Non supportato | Aggiornamento parziale delle impostazioni del chiamante |
| 34 | `GET /loResourceGrades/{id}` | Allievo:read | Non supportato | Il livello deve appartenere al chiamante |

### Regole di autorizzazione non ovvie

- Tutte e cinque le operazioni /users/{id}/enrollments sono **solo amministratore**. Esistono altri endpoint separati per l’iscrizione degli Allievi; non sono disponibili sostituendo l’ID di un Allievo in questi percorsi.
- GET /user risolve sempre il chiamante autenticato. GET /users/{id} è un profilo di destinazione esplicito soggetto a visibilità, non necessariamente un&#39;operazione autonoma.
- Profile PATCH di un Allievo è di sola lettura, con un sottoinsieme modificabile con restrizioni. Admin PATCH non è un suo superset: i due ruoli possono cambiare campi diversi (vedi Endpoint 8).
- GET /users/{userId}/userNotifications è **autonoma anche per un token di amministrazione** nell&#39;API. L&#39;amministratore elencato:read non significa &quot;leggere la posta in arrivo di ogni utente&quot;.
- Gli interessi relativi alle abilità, le abilità degli utenti, i distintivi degli utenti e i gruppi di utenti limitano le chiamate degli Allievi a se stessi. Le letture per amministratori sono soggette ai controlli per account e operazioni.
- `moduleResetPost` modifica l&#39;avanzamento anche se il riferimento API Swagger elenca le autorizzazioni di lettura e scrittura. Puoi utilizzarlo solo in un flusso di lavoro di Allievo o supporto approvato. Chiedere all’Amministratore di integrazione di confermare le autorizzazioni dell’applicazione; non trattare l’azione come di sola lettura a causa di un’etichetta di autorizzazione.
- L’individuazione dell’account e-mail viene descritta nel riferimento API come non richiede un controllo di autenticazione e non dichiara alcun ambito specifico del ruolo. Confermare i requisiti del gateway o della rete prima di esporlo e vedere l&#39;endpoint 5 per le avvertenze sulla privacy applicabili.
- Gli endpoint da 26 a 34 (avatar, calendario, dettagli delle notifiche, aggiornamento e contrassegno di lettura, impostazioni e livello risorsa) sono **solo per utenti in formazione**. Sono assenti dal riferimento API dell’Amministratore, pertanto un token di amministratore non può chiamarli, nemmeno con l’ID dell’Allievo.

## Dipendenze di impostazione dell’amministratore, dell’autore e dell’integrazione

### Configurazione dell’identità e della gestione degli utenti

1. Registra l’applicazione di integrazione/OAuth solo con le autorizzazioni necessarie. Mantieni le credenziali amministrative in un backend attendibile.
2. Confermare l&#39;account regionale ALM, la popolazione di utenti, i requisiti di licenza/registrazione e il sistema previsto responsabile dei dati per ogni campo.
3. Nell’interfaccia utente amministratore, analizza **Utenti > Interni/Esterni**, campi attivi/personalizzati, valori consentiti, regole per identificatori univoci, assegnazioni di manager e criteri account applicabili.
4. Se un&#39;integrazione HR, directory, CSV, SSO o connettore gestisce i dettagli degli utenti, concorda il sistema a cui appartiene ciascun valore. Aggiornare il sistema responsabile o le modifiche alle coordinate in modo che la sincronizzazione successiva non sostituisca i valori di profilo desiderati.
5. Per gli utenti esterni, configura il flusso di lavoro **profilo di registrazione esterno** supportato: abilitazione, limiti di partecipanti, scadenza, domini consentiti e verifica della posta elettronica, a seconda dei casi. POST /users non è un endpoint di registrazione utente esterno.
6. Configura gruppi di utenti/regole gruppo di destinatari e profili di iscrizione esterni prima di presumere che un Allievo possa scoprire un altro Allievo o che un utente appaia nel catalogo/classifica desiderato.
7. Prova separatamente con i token effettivi di Allievo/Amministratore. La visibilità dell’interfaccia utente dell’Amministratore non è un test di visibilità adeguato per gli allievi.

### Mappa di dipendenza da configurazione a API

| Proprietario/impostazione | Impatto API | Regola di integrazione |
| --- | --- | --- |
| Amministratore: campi attivi/metadati personalizzati | Campi di profilo scrivibili, valori consentiti, raggruppamento, possibili errori di univocità/convalida | Utilizza nomi di campo esatti e valori supportati dall’account; non creare un elenco di campi da un account |
| Sistema di identità amministratore/a monte: e-mail e ID univoco | Collisioni di identità, collegamento di accesso, sincronizzazione futura | Considera le modifiche come operazioni di identità e non come modifiche di sola visualizzazione |
| Amministratore: tipo di utente/profilo di registrazione esterno | Individuazione degli utenti e limiti di visibilità tra pari degli Allievi | Non presumere che gli Allievi interni ed esterni condividano una directory globale |
| Amministratore: Manager e ruoli | Gerarchia organizzativa e autorizzazioni | Un campo di risposta non prova che ogni chiamante possa modificarlo. |
| Amministratore: abilitazione gamification / ambito / riservatezza | Comportamento dell’elenco di utenti e della classifica; presentazione punti | I risultati vuoti/con restrizioni per gli Allievi possono essere intenzionali; rispetta gli utenti riservati e la concorrenza mirata |
| Amministratore: impostazioni di Apprendimento sociale e visibilità dell’Allievo | Può influire sull’individuazione di altri utenti da parte degli Allievi nella logica di visibilità | Non utilizzare l’elenco degli Allievi come esportazione amministrativa senza restrizioni |
| Amministratore: gruppi/regole di raggruppamento dinamico | Elenchi dei membri del gruppo e appartenenza al gruppo di utenti | L’aggiornamento dei campi può influire sui gruppi dopo l’elaborazione; l’iscrizione non implica automaticamente l’iscrizione diretta a un corso |
| Autore: pubblicazione LO, moduli, tag di abilità, distintivi | Elementi che possono essere assegnati, reimpostati, valutati o acquisiti | Leggi prima la configurazione; un allegato di distintivo/abilità non è una credenziale acquisita |
| Amministratore/Autore: istanze, postazioni, scadenze, tipo di iscrizione | Idoneità all’iscrizione/annullamento dell’iscrizione e selezione delle istanze | La visibilità o un LO ID da solo non è sufficiente per identificare l’iscrizione prevista |
| Amministratore/Autore: impostazioni di iscrizione multipla/switch di istanza | Più istanze del corso e attribuzione dei livelli | Selezionare in modo esplicito l&#39;istanza corretta; allowMultiEnrollment non è una rinuncia universale ai criteri account |
| Amministratore/Autore: reimpostazione modulo/tentativi multipli | Controlli di reimpostazione Allievo e flussi di lavoro dei tentativi consentiti | Utilizza la semantica di riproduttore/ripristino supportata; non creare timestamp dei tentativi o ignorare regole di blocco/criteri |
| Amministratore: flusso di lavoro di gamification/reward esterno | Riconoscimenti di punti e controlli dei risultati di riscatto | Gestisci il tuo giornale di registrazione eventi/rimborsi; questi payload non stabiliscono alcuna chiave di prevenzione dei duplicati |
| Amministratore: competenze interne/allineate al settore | Tipi di competenza-interesse e definizioni disponibili | Gli interessi allineati al settore richiedono la funzionalità/configurazione applicabile |
| Amministratore: canali di notifica e localizzazione | Notifiche esistenti e lingua di rendering | L&#39;inserzione non invia notifiche né le contrassegna come lette |
| Amministratore: criteri di eliminazione/conservazione degli utenti | Ciclo di vita ed effetti a valle | DELETE /users/{id} è un&#39;eliminazione temporanea e non è una prova di rimozione o eliminazione irreversibile da ogni Adobe; la rimozione è un passaggio amministrativo separato |

### Prerequisiti per la registrazione e il contenuto

Prima della scrittura di un’iscrizione, leggi l’LO previsto e le relative istanze tramite le API dei contenuti documentate separatamente. Utilizzare gli ID restituiti per l&#39;account di destinazione e controllare il tipo di LO, la pubblicazione/il ciclo di vita, lo stato dell&#39;istanza, le date e i criteri di iscrizione pertinenti. Per la creazione di report, includere la risorsa LO/istanza correlata appropriata invece di dedurla da un ID di iscrizione.

Prima di pubblicare i livelli o reimpostare l’avanzamento, confermare l’Allievo, l’iscrizione, l’istanza del corso e l’ID modulo/risorsa corrente. Chiedi all’Autore di confermare la versione del modulo e i requisiti di completamento. Controlla il risultato in seguito perché queste modifiche possono influire sui progressi dell’apprendimento e sui relativi risultati.

### Interfaccia utente e limiti API

Oltre a questo set di 34 operazioni, l’interfaccia utente amministratore può supportare le importazioni in blocco, la registrazione esterna, la gestione dei ruoli, la rimozione, la creazione di rapporti e la configurazione delle notifiche. L’interfaccia utente Autore gestisce i contenuti/le istanze e la configurazione di completamento. Queste API utente non sostituiscono ogni azione dell&#39;interfaccia utente e non stabiliscono endpoint di scrittura non documentati per abilità, distintivi, notifiche o creazione di account.

## Autenticazione, aree geografiche, privacy e sicurezza in scrittura

La maggior parte delle operazioni utilizza token di connessione OAuth con Allievo:read, Allievo:write, Amministratore:read o Amministratore:write, come mostrato per l’endpoint. L’individuazione dell’account e-mail presenta una dichiarazione distinta: il riferimento API indica che non richiede un controllo di autenticazione. Vedere la sezione relativa all’endpoint. Il selettore del ruolo di riferimento modifica il riferimento API visualizzato, non i privilegi di un token esistente.

### Prova nel riferimento API Swagger

Apri il riferimento per l’area che ospita il tuo account Adobe Learning Manager. Utilizza lo stesso host regionale per le richieste di autorizzazione e API. Se non sei sicuro di quale area geografica utilizzare, chiedi all&#39;amministratore di confermare l&#39;area di accesso del tuo account.

| Area Conto | Informazioni di riferimento sulle API Swagger | Host API |
| --- | --- | --- |
| USA | [Apri il riferimento API Swagger USA](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Apri il riferimento API Swagger UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Aprire il riferimento API Swagger APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Francia | [Aprire il riferimento API di France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. In **Seleziona ruolo**, scegli **Allievo** o **Amministratore** come specificato per l’endpoint. Seleziona **Autorizza** e accedi all&#39;account corrispondente. La selezione di un ruolo nel riferimento API modifica gli endpoint visualizzati, ma non concede all’applicazione autorizzazioni aggiuntive.
2. Espandere **utente** e aprire l&#39;endpoint da testare. Immettere il percorso e i valori di query richiesti. Per gli endpoint che accettano un corpo JSON, incolla il corpo di esempio nel campo del corpo della richiesta dopo aver sostituito i valori di esempio con i dettagli dell&#39;account di test.
3. Seleziona **Prova!** per inviare la richiesta. Puoi provare gli endpoint disponibili per il tuo ruolo e account. Controlla **URL richiesta**, il valore **Curl** generato e lo stato e il corpo della risposta nella stessa pagina. Conferma che l’URL di richiesta utilizza l’host regionale del tuo account.
4. Rimuovi eventuali token di accesso e dati personali dall&#39;URL di richiesta, dal valore Curl o dalla risposta prima di condividerli.

**Importante:** utilizzare un account di test e i record di test per le richieste che modificano i dati. **Prova!** invia una richiesta reale e può modificare profili, iscrizioni, livelli, avanzamento o punti.

### Intestazioni

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Per le scritture JSON-body, utilizza anche:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

POST non significa sempre un corpo JSON. La creazione dell’iscrizione amministrativa e il ripristino del modulo utilizzano parametri di query; i relativi esempi non devono essere riscritti in un corpo JSON non documentato.

### Privacy e privilegi minimi

- Utilizza le API degli Allievi per gli Allievi registrati che hanno effettuato l’accesso. Mantieni individuale l’accesso di ogni Allievo; non utilizzare un token di Allievo condiviso per fornire un feed di dati anonimo.
- Richiedi l&#39;autorizzazione nel tuo back-end. Non esporre un endpoint che accetta ID utente arbitrari e li inoltra con un potente token di amministrazione.
- Gli indirizzi e-mail, i profili, i campi personalizzati, la cronologia delle iscrizioni, le notifiche, i record delle abilità, le asserzioni e l’iscrizione ai gruppi possono essere tutti personali o sensibili dal punto di vista organizzativo. Restituire i dati approvati e ridurre al minimo le operazioni di registrazione e memorizzazione nella cache.
- La ricerca dell&#39;account può rivelare le associazioni dell&#39;account. Non trasformarlo in enumerazione e-mail; proteggi il flusso di individuazione circostante e limitalo alla velocità.
- Non pubblicare token di connessione, segreti client, interi oggetti utente inclusi, URL firmati, contenuti di notifica o diagnostica di debug del server. Redigi esempi e registri.
- La condivisione delle credenziali pubbliche richiede un consenso separato, riferimenti a condivisioni con ambito di validità, scadenza/revoca e verifica supportata dall&#39;emittente. include=badge da solo non recupera il nome dell’allievo; include=allievo non autorizza la divulgazione pubblica di ogni campo restituito.

### Trattamento sicuro delle modifiche

Prima di inviare una modifica, mantenere un riferimento all&#39;operazione e la destinazione desiderata nell&#39;applicazione. Queste richieste non forniscono una chiave documentata di prevenzione della duplicazione. Dopo un timeout, controlla se l&#39;azione è già stata completata prima di inviarla di nuovo. Ciò è particolarmente importante per la creazione di utenti, la modifica di gradi o tentativi e l&#39;assegnazione o il riscatto di punti. Correggere errori di convalida identificabili prima di inviare un&#39;altra richiesta. Un HTTP 400 generico non identifica di per sé la causa; se un risultato di scrittura è incerto, controllare prima il risultato.

Per i flussi di lavoro distruttivi, utilizzare un account di test e una conferma intenzionale dell&#39;operatore. Un DELETE senza un corpo di risposta può essere un successo, non un errore di analisi JSON. Non confondere ogni risposta HTTP 200 per una risorsa JSON e non utilizzare i tentativi di GET come modello di policy per tutte le chiamate POST/PATCH/DELETE.

## Convenzioni, famiglie di payload, paginazione e limiti

### Identificatori e dotazioni di risorse

Utilizza gli ID stringa esattamente come restituito. Un ID utente, un ID gruppo, un ID account, un ID iscrizione, un ID modulo/risorsa e un ID utente/abilità identificano risorse diverse. Utilizzare un generatore di URL per codificare i valori di percorso/query; per la ricerca e-mail, codificare il segmento di percorso e-mail, inclusi caratteri speciali come + (codificato come %2B), anziché concatenare un URL senza escape.

L&#39;individuazione LO utilizza ID pubblici prefissi come course:77341 e learningProgram:9102. Le istanze e le iscrizioni dispongono di moduli di ID pubblici propri. **I payload di livello modulo utilizzano le relazioni separate course/module/courseInstance mostrate nell&#39;esempio**; in tali relazioni non sostituire meccanicamente un identificatore learningObject o loResource.

Struttura tipica di risposta delle risorse:

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {"name": "Jordan Lee", "email": "jordan.lee@example.com"},
    "relationships": {
      "manager": {"data": {"id": "48001", "type": "user"}}
    }
  }
}
```

Questo esempio abbreviato di profilo amministrativo/self non garantisce che un Allievo peer possa leggere e-mail/manager. Gli elenchi normalmente restituiscono dati sotto forma di matrice. Le richieste Include restituiscono le risorse correlate in incluse se disponibili. Partecipa in base a (tipo, id), non solo in base alla posizione della matrice o all&#39;ID. Handle di dati correlati assenti, nulli, vuoti, redatti e parzialmente non disponibili.

### Gli organismi di richiesta non sono uniformi

| Funzionamento | Formato richiesta | Regola importante |
| --- | --- | --- |
| POST /users | Dati/tipo/attributi JSON:API-style | type=user; no data.id; e-mail richiesta, name, userType=INTERNAL |
| PATCH /users/{id} | Dati/ID/tipo/attributi JSON:API-style e relazioni supportate | data.id deve essere uguale all’ID percorso; l’allievo non può modificare ogni campo leggibile dell’utente |
| POST /users/{id}/enrollments | Parametri di query | LoId e loInstanceId richiesti; include allowMultiEnrollment deliberatamente; nessun corpo JSON pubblicato |
| Iscrizione PATCH | Dati/ID/tipo/attributi JSON:API-style | Solo corso lastAccessDate; non avanzamento/punteggio/stato arbitrario PATCH |
| Punti riscattati dal POST | JSON piatto | pointsToBeRedented; nessun wrapper dati |
| Modulo POSTResetPost | Parametri di query | Identificatori di corso/risorsa; controlli dei tentativi dell’Allievo; non un corpo JSON |
| POST userModuleGrade | Dati/tipo/attributi/relazioni JSON:API-style | Allievo, modulo, corso obbligatorio; courseInstance non è richiesto dall’API, ma invia l’istanza prevista per la valutazione specifica dell’istanza |
| POST externalGamificationPoint | JSON piatto | userId, eventTime, points, source; nessun wrapper dati |
| POST /avatar | JSON piatto | Attributo singolo `imageUrl`; nessun wrapper dati |
| PATCH /users/{userId}/userNotifications/{id} | Dati/ID/tipo/attributi JSON:API-style | `attributes.read` è obbligatorio |
| PUT /users/{userId}/userNotificationsMarkRead | Matrice JSON di ID di notifica | Tipo di contenuto `application/json`; nessun wrapper dati |
| PATCH /userSettings | Dati/ID/tipo/attributi JSON:API-style | `data.id` è `<userId>_setting`. Vengono modificati solo i valori DND inviati |
| Operazioni GET/DELETE | Nessun corpo della richiesta JSON pubblicato | Non inventare un corpo per sostituire i parametri di percorso/query |

Le chiavi o gli attributi del payload sconosciuti possono essere ignorati in alcune parti dell’API, anziché essere rifiutati in modo affidabile. Il valore JSON null può anche essere trattato in modo diverso da &quot;cancella questo campo&quot;. Non dedurre la semantica di aggiornamento/eliminazione da una risposta 200; utilizza campi specifici dell’endpoint e rileggi i valori desiderati.

### La paginazione è specifica per ruolo ed endpoint

| Elenco | Riferimento API Allievo | Informazioni di riferimento sulle API degli amministratori | Note |
| --- | --- | --- | --- |
| /users | Scostamento (utilizzare scostamento; un cursore restituito non viene utilizzato per gli Allievi) | Cursore per `sort=id` o `sort=-id` senza `ids`; altrimenti scostare | Preferisci continuazione restituita; l’offset è limitato da un tetto (500 per impostazione predefinita; può differire per account) e gli ordinamenti dei nomi sono rifiutati per impostazione predefinita |
| /userGroups/{userGroupId}/users | Non supportato | Scostamento | Usa il paging offset, non quello cursore |
| /users/{id}/enrollments | Non supportato | Cursore | Default filter.loTypes=course, non tutti e quattro i tipi di LO |
| /users/{userId}/learningObjects/{loId}/userBadges | Non supportato | Cursore | Il riferimento all’API del ruolo non pubblica l’offset qui |
| /users/{userId}/skillInterests | Scostamento | Scostamento | Filtro di tipo obbligatorio; default sort=dateCreated |
| /users/{userId}/userBadges | **Scostamento** | **Cursore** | Non copiare lo schema di continuazione di un ruolo nell&#39;altro |
| /users/{userId}/userGroups | Scostamento | Scostamento | Il filtro solo annuncio dell’Allievo non è un parametro di amministrazione |
| /users/{userId}/userNotifications | Cursore | Cursore, solo se stesso | Il cursore è una posizione a numero intero; considera i valori restituiti come continuazione e non come feed di modifica |
| /users/{id}/calendar | Non di paging | Non supportato | Scegliere un mese, un trimestre, un anno con il mese o il mese corrente invece del paging |
| /users/{userId}/userSkills | Scostamento | Scostamento | Default sort=dateAchieved; gli ID hanno controlli di proprietà |
| Ricerca account e-mail | Nessun parametro di pagina pubblicato | Nessun parametro di pagina pubblicato | Non inventare un’interfaccia di paging/esportazione |

Avvia una nuova sequenza di richieste per le scansioni pianificate. Restituire i cursori restituiti solo all&#39;interno dello stesso contesto di richiesta: area/account, ruolo/utente, filtri, include e ordinamento. Un cursore non è una posizione salvata per una sincronizzazione successiva, un&#39;istantanea stabile, un feed esatto di una volta o un flusso di eliminazione. Rimuovere i record duplicati e confrontare i risultati per tipo di risorsa e ID. Non utilizzate schemi di offset/cursore o ID di analisi per creare un cursore.

Per le scansioni offset, preferisci i collegamenti di assistenza successivi dove vengono forniti; in caso contrario, fai avanzare in base alle dimensioni di pagina richieste, usa i controlli di terminazione e ricontrolla i risultati quando l&#39;elenco sta cambiando. Una breve pagina filtrata/parzialmente caricata non stabilisce universalmente il completamento; controllate la continuazione e gli errori. Rifiuta cursori/collegamenti ripetuti per evitare loop infiniti.

### Limiti di pagina, limiti di batch e unità di misura

- Per impostazione predefinita, le descrizioni delle pagine pubblicate sono in genere impostate su 10 e indicano un massimo di 10. In questa guida, ad esempio, se ne usano 10 in modo portatile.
- Utilizza `page[limit]=10` come punto di partenza standard. Anche diversi endpoint di elenco (`/users`, membri del gruppo, iscrizioni, interessi sulle abilità, gruppi di utenti, abilità degli utenti ed elenchi di distintivi) accettano fino a 100 quando `include` non è utilizzato; qualsiasi richiesta con `include` è limitata a 10. Prima di usare una pagina più grande, controlla l’endpoint nel riferimento API Swagger.
- Per le richieste di notifica, utilizzare una dimensione pagina pari a 10. Non copiare un’impostazione di dimensioni pagina maggiori da un punto finale di elenco diverso.
- Le abilità utente pubblicano `restrictPageLimitIncludes`. È riservato e non ha alcun effetto, quindi lascialo disattivato. Gestisci PAGE\_LIMIT\_OVER\_MAX e torna a 10.
- I batch di ID espliciti hanno un limite di 10 nella convalida predefinita condivisa per queste operazioni, contati come valori separati da virgole (un ID ripetuto conta di nuovo). Le pagine più grandi senza inclusione non sollevano il limite degli ID. Gli ID possono ignorare la paginazione normale o utilizzare un percorso di ricerca diretta; non presumere che la semantica normale di pagina/ordinamento/filtro resti identica.
- Ogni singolo tracciato di inclusione è limitato a 7 segmenti separati da punti. Il limite si applica per percorso, non alla stringa di inclusione totale separata da virgole.
- Per impostazione predefinita, gli elenchi di membri utente/gruppo utilizzano l’ordinamento ID / -id nel riferimento API. Name / -name è obsoleto e viene rifiutato a meno che l’ordinamento dei nomi legacy non sia abilitato per l’account. Non fare in modo che un client dipenda dall&#39;ordinamento dei nomi non incluso nei valori consentiti correnti.
- L&#39;offset `/users` ha un limite massimo: 500 per impostazione predefinita e un account può avere un valore diverso. Un offset maggiore restituisce `BAD_REQUEST` con il messaggio &quot;Il valore di offset della pagina supportato è N&quot;, dove N è il tetto massimo applicabile. Utilizza il paging del cursore (amministratore, `sort=id`) per scansioni più approfondite.

Ogni sezione di endpoint elenca le proprie tariffe annunciate. **rpm** indica richieste al minuto e **rph** richieste all&#39;ora. Diverse operazioni di utenti/iscrizioni amministratori annunciano 500 rpm, non 500 rpm. L’assenza di un numero pubblicato non è un utilizzo illimitato; potrebbero essere applicati i limiti di account/app/gateway condiviso. Rispetta Riprova-Dopo se fornito, riduci la concomitanza e utilizza il backoff limitato con variazione per errori temporanei/di limitazione appropriati.

### Includi informazioni correlate

Utilizzare i nomi delle relazioni in `include`. Ad esempio, un utente ha `manager` e `account`; un&#39;iscrizione ha `learningObject` e `loInstance`; un badge utente ha `badge`, `learner` e `model`. Aggiungi include solo quando l&#39;endpoint elenca il parametro. Le letture delle notifiche non lo supportano. Il calendario pubblica le relazioni `course`, `containerLO`, `instructors` e `room` e l&#39;elenco dei gruppi dell&#39;utente lo ignora.

```text
/user?include=manager,account
/users/48213/enrollments?include=learningObject,loInstance
/users/48213/userBadges?include=badge,model
/users/48213/userSkills?include=skill,skillLevel
```

Ogni esempio richiede ancora il ruolo e il contesto utente appropriati. La richiesta di un utente tramite un&#39;altra risorsa non rimuove le restrizioni relative a privacy/visibilità dei campi. I campi selezionati, se supportati dal framework condiviso, non sono un limite di autorizzazione e non garantiscono la scomparsa di tutti i dati non specificati/applicati. Mantieni ogni include utile; i grafici delle grandi relazioni aumentano i costi e la superficie di errore.

### Utilizzare Includi per recuperare informazioni correlate

**Nota:** esempi utilizzano ID di esempio e risposte abbreviate. Sostituisci gli ID con i valori del tuo account. I campi disponibili e le relative informazioni dipendono dalle autorizzazioni del chiamante e dalle impostazioni dell’account.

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

**il modello non è una chiave JSON universale.** È una relazione su userBadge. Un profilo utente utilizza relazioni come manager/account; un’iscrizione utilizza learningObject/loInstance; un LO utilizza abilità/istanze/subLO. Gli attributi modelIds/modelTypes/modelNames di notifica non sono relazioni generiche.model che è possibile espandere utilizzando include=model.

I dati di una relazione possono essere un oggetto **{type,id}**, una matrice di tali oggetti oppure null/vuoto. Un oggetto di concatenamento tipo/ID non è l&#39;oggetto correlato completo. I relativi attributi completi, se restituiti, vengono trovati in base a **type e id** in inclusi, non utilizzando inclusi\[0].

#### Inizia con una chiamata pulita, quindi espandi deliberatamente

1. Chiamare l&#39;endpoint supportato **senza includere** e confermare il ruolo/account, il tipo di dati primario, gli attributi necessari e qualsiasi collegamento di relazione effettivamente restituito.
2. Se la relazione desiderata è assente, non concludere immediatamente che non esistono record correlati. Alcune risposte predefinite/parziali omettono il collegamento. Inspect il modello di risorse nel riferimento con **stesso ruolo** e confermare che l&#39;endpoint pubblicato includa.
3. Richiedi un nome di relazione valido, ad esempio include=model su un userBadge o include=manager su un utente. Mantenere invariati i filtri, l&#39;ordinamento, le dimensioni di pagina e il ruolo esistenti. Utilizzare **?include=...** quando non sono presenti parametri di query. Utilizzare **\&amp;include=...** quando esiste già una stringa di query.
4. Leggere `relationships.<name>.data` della risorsa primaria. Risolvere ogni collegamento rispetto alla matrice flat inclusa dalla coppia **(type,id)**, quindi leggere gli attributi della risorsa corrispondente.
5. Inspect le relazioni della risorsa corrispondente o il relativo elenco di campi. Estende il percorso di inclusione originale con un punto e il **nome della relazione successiva**, non il tipo, l&#39;ID o il nome dell&#39;attributo.
6. Ripetere l&#39;operazione solo per le informazioni effettivamente necessarie. La profondità del percorso di inclusione è limitata a sette segmenti; un percorso valido sotto il profilo sintattico non sovrascrive tuttavia le autorizzazioni, i dati non disponibili, le restrizioni degli endpoint o la configurazione delle funzionalità.

Alcuni esempi elencano esplicitamente i percorsi principali insieme a percorsi più profondi per garantirne la leggibilità. Non fare affidamento su un ordine presunto in incluso. Una risposta composta più profonda rimane **piatta al livello superiore incluso**; ALM non deve nidificare l’oggetto abilità completo all’interno dell’oggetto skillLevel completo.

#### Grammatica del percorso: solo nomi delle relazioni

| Includi valore | Interpretazione |
| --- | --- |
| **badge,modello** | Due relazioni di pari livello dal badge utente primario |
| **model.skill** | Segui il modello, quindi la relazione di abilità del livello di abilità incluso |
| **skill.skillLevel.skill** | Segui le abilità LO, quindi learningObjectSkill.skillLevel e skillLevel.skill |
| **manager.manager** | Segui user.manager, quindi il manager di quell’utente, soggetto a visibilità |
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
- Un modello con relazioni di per sé non dimostra che **questo endpoint/ruolo** supporti include. Controllare innanzitutto la tabella dei parametri dell&#39;endpoint.
- Non costruire endpoint di follow-up mediante la pluralizzazione di ID di tipo o la divisione. Utilizzare solo API di dettaglio documentate separatamente per la famiglia di risorse restituita e il ruolo consentito o un collegamento correlato supportato. Prima di inviare un token di connessione a un URL restituito, applica i criteri di origine e autorizzazione approvati.
- Nomi di relazioni non validi possono produrre MODEL\_PATH\_DOESNT\_EXIST; percorsi troppo profondi possono produrre TOO\_LONG\_MODEL\_PATH. Altre restrizioni degli endpoint possono avere esito negativo come BAD\_REQUEST. Inspect ha inserito dei campi di errore effettivi anziché presupporre che ogni risposta contenga una proprietà di errore semplice.
- L’opzione Includi riduce una pagina più grande consentita al limite normale di 10 record. Inizia con page\[limit]=10 e mantieni la normale impaginazione; l’inclusione di una raccolta correlata non prova che ogni record correlato sia restituito senza i propri limiti.
- Un errore durante il caricamento di una risorsa inclusa non sempre genera una risposta di errore. `included` può essere parziale. Confrontare ogni collegamento in `data` con `included` prima di basarsi sul risultato.
- Si tratta di procedure dettagliate di lettura, non di una prova di apprendimento completato, di una credenziale acquisita, dell’idoneità corrente o dell’autorizzazione a esporre pubblicamente i dati.

#### Includi il supporto per tutte le operazioni dei 34 utenti

I numeri corrispondono al riferimento dell&#39;endpoint. &quot;Non pubblicato&quot; indica che **non si basa su include per questa operazione**, non che ogni server restituisce necessariamente lo stesso rifiuto per un parametro di query sconosciuto. Una risposta create/PATCH contenente relazioni non aggiunge un parametro include non documentato a tale scrittura.

| # | Funzionamento | Includi pubblicati per | Prima/più profonda espansione o alternativa supportata | Collegamento JSON / chiave da ispezionare |
| --- | --- | --- | --- | --- |
| 1 | GET /user | Allievo/Amministratore | manager, account; quindi manager.manager se consentito | data.relations.manager.data |
| 2 | GET /userGroups/{userGroupId}/users | Amministrazione | manager; quindi manager.manager | data\[].relations.manager.data |
| 3 | GET /users | Allievo/Amministratore | manager, account; quindi manager.manager se consentito | data\[].relations.manager.data |
| 4 | POST /users | Non pubblicato | Nessuna inclusione; seguire un GET autorizzato /users/{id} dopo la creazione | I dati di creazione non sono una richiesta di inclusione |
| 5 | GET /users/{email}/accounts | Non pubblicato | Nessuna ricerca account inclusa | data\[].attributes; non deduce una relazione modello generica |
| 6 | DELETE /users/{id} | Non pubblicato | Nessuna inclusione; il successo vuoto può essere normale | Nessuna espansione di risorse correlate su DELETE |
| 7 | GET /users/{id} | Allievo/Amministratore | manager, account; quindi manager.manager se consentito | data.relations.manager.data |
| 8 | PATCH /users/{id} | Non pubblicato | Nessuna inclusione; rilettura con GET /users/{id} supportato | I campi payload scrivibili sono separati da include di lettura |
| 9 | GET /users/{id}/enrollments | Amministrazione | learningObject; quindi learningObject.skills.skillLevel.skill | data\[].relations.learningObject.data |
| 10 | POST /users/{id}/enrollments | Non pubblicato | Nessun include. Utilizza l’ID di iscrizione restituito nel GET supportato. | Mantieni invariati i parametri della query di registrazione richiesti |
| 11 | DELETE /users/{id}/enrollments/{enrollmentId} | Non pubblicato | Nessuna inclusione in caso di annullamento dell’iscrizione | Nessuna risposta correlata alla risorsa richiesta |
| 12 | GET /users/{id}/enrollments/{enrollmentId} | Amministrazione | learningObject, loInstance; quindi loInstance.badge | data.relations.loInstance.data |
| 13 | PATCH /users/{id}/enrollments/{enrollmentId} | Non pubblicato | Nessuna inclusione; per l’espansione utilizza il GET di registrazione supportato | La scrittura lastAccessDate del corso non è una query di relazione |
| 14 | POST /users/{id}/userRedeemGamificationPoints | Non pubblicato | Nessuna inclusione; mantieni il payload dei punti piatti | Nessun corpo di risorsa JSON:API richiesto al completamento dell&#39;operazione |
| 15 | GET /users/{userId}/learningObjects/{loId}/userBadges | Amministrazione | badge, allievo, modello; quindi model.skills.skillLevel.skill per un modello LO | data\[].relations.model.data |
| 16 | POST /users/{userId}/moduleResetPost | Non pubblicato | Nessuna inclusione in fase di ripristino; utilizzare separatamente le letture di avanzamento/dettaglio autorizzate | La risposta di ripristino è un corpo del servizio non elaborato, probabilmente JSON o vuoto, non un grafico incluso |
| 17 | GET /users/{userId}/skillInterests | Allievo/Amministratore | userSkills; quindi userSkills.skillLevel.skill | data\[].relations.userSkills.data\[]; mantieni il filtro tipo di interesse richiesto |
| 18 | GET /users/{userId}/userBadges | Autonomo Allievo/Amministratore | badge, allievo, modello; scegli model.skill o model.skills in base al tipo di modello effettivo | data\[].relations.model.data |
| 19 | GET /users/{userId}/userBadges/{id} | Autonomo Allievo/Amministratore | badge, allievo, modello; scegliere la forma della risorsa effettiva prima di estendere | data.relations.model.data |
| 20 | GET /users/{userId}/userGroups | Non pubblicato | Nessuna inclusione in questa operazione di appartenenza. Un valore di inclusione viene ignorato | data\[].attributes; non un elenco di utenti da espandere con include=users |
| 21 | POST /users/{userId}/userModuleGrade | Non pubblicato | Nessuna inclusione; le relazioni di livello sono input/eco, non controlli di espansione | Verifica dei risultati tramite le letture dei livelli/iscrizioni autorizzate supportate |
| 22 | GET /users/{userId}/userNotifications | Non pubblicato | Nessun include; modelIds/modelTypes/modelNames sono attributi | data\[].attributes.modelIds / modelTypes / modelNames |
| 23 | GET /users/{userId}/userSkills | Autonomo Allievo/Amministratore | skill, skillLevel; quindi skillLevel.skill; o learnerBadge.badge | data\[].relations.skillLevel.data |
| 24 | GET /users/{userId}/userSkills/{id} | Autonomo Allievo/Amministratore | skill, skillLevel; quindi skillLevel.skill; o learnerBadge.badge | data.relations.skillLevel.data |
| 25 | POST /users/externalGamificationPoint | Non pubblicato | Non includere; mantieni JSON evento fisso | Nessuna risorsa o ID transazione restituito promesso |
| 26 | POST /avatar | Non pubblicato | Nessuna inclusione; la risposta è la risorsa utente | data.attributes.avatarUrl |
| 27 | DELETE /avatar | Non pubblicato | Nessuna inclusione; la risposta è la risorsa utente | data.attributes.avatarUrl |
| 28 | GET /users/{id}/calendar | Allievo | corso, contenitoreLO, istruttori, sala | data\[].relations.course.data |
| 29 | GET /users/userNotifications/{id} | Non pubblicato | Nessun include; modelIds/modelTypes/modelNames sono attributi | data.attributes.modelIds / modelTypes / modelNames |
| 30 | PATCH /users/{userId}/userNotifications/{id} | Non pubblicato | Nessuna inclusione; rileggere con l&#39;endpoint 29 | Nessuna risposta alla risorsa correlata per la scrittura |
| 31 | PUT /users/{userId}/userNotificationsMarkRead | Non pubblicato | Nessuna inclusione; rilettura con l&#39;elenco delle notifiche | Nessuna risposta alla risorsa correlata per la scrittura |
| 32 | GET /userSettings | Non pubblicato | Non includere | data.attributes.dndSetting |
| 33 | PATCH /userSettings | Non pubblicato | Nessuna inclusione; rilettura con endpoint 32 | data.attributes.dndSetting |
| 34 | GET /loResourceGrades/{id} | Non pubblicato | Non includere; seguire il collegamento loResource con il dettaglio LO | data.relations.loResource.data |

Tutte le restrizioni relative alla visibilità per gli Allievi stessi/utenti condivisi tra pari e all’account Amministratore sono ancora valide. Il grafico dell&#39;elenco campi mostra come viene costruito un percorso, ma non promette che siano disponibili i dati utente o della catena del responsabile privato di un&#39;altra persona. Per skillInterests conserva **filter.skillInterestTypes=ADMIN\_DEFINED** o l&#39;altro tipo richiesto supportato e per gli elenchi mantiene la paginazione corretta del ruolo.

#### Esempio utente A: lettura di un profilo pulito

I prossimi esempi di manager-chain utilizzano un contesto **amministratore autorizzato:read** per l&#39;utente di destinazione. Un Allievo può utilizzare /user per se stesso e richiedere una relazione di manager consentita, ma il manager del collega successivo può essere redatto. Un percorso manager.manager valido non consente di aggirare tale restrizione.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    }
  }
}
```

Leggere **data.type = user** e gli attributi del profilo. Questa risposta non ha una relazione di modello generica e omette deliberatamente il collegamento del manager. L&#39;elenco dei campi utente pubblica il manager e i dettagli dell&#39;utente di GET includono, quindi richiedere **include=manager**.

#### Esempio di utente B: risoluzione del Direct Manager

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager
Authorization: Bearer <admin-read-token>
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
          "id": "48001",
          "type": "user"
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

Leggere **data.relations.manager.data**, quindi type=user/id=48001 in incluso e leggere **attributes.name**. Non è previsto un oggetto utente completo in data.attributes.manager o data.relations.manager.data.attributes.

#### Esempio utente C: richiedi il manager

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager,manager.manager
Authorization: Bearer <admin-read-token>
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
          "id": "48001",
          "type": "user"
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
      },
      "relationships": {
        "manager": {
          "data": {
            "id": "47001",
            "type": "user"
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

Il primo segmento inizia dal profilo principale. Il secondo manager è una relazione del 48001 utente corrispondente, non un secondo campo manager dell’utente principale. Entrambe le risorse di gestione completa rimangono voci separate in incluse.

Il collegamento nullo/mancante/redatto deve rimanere distinguibile da un utente completamente risolto nell&#39;applicazione. Non creare un nome, presupporre che nessun manager esista a livello globale o divulgare campi condivisi tra pari solo perché sono elencati dallo stesso elenco di campi pubblici.

#### Esempio di iscrizione A: pulizia dell&#39;elenco di iscrizioni amministrative

Questo percorso di iscrizione degli utenti è di sola amministrazione. La richiesta dell’ID dell’Allievo non ne fa una chiamata.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": [
    {
      "id": "course:77341_81401_48213",
      "type": "learningObjectInstanceEnrollment",
      "attributes": {
        "state": "ENROLLED"
      }
    }
  ]
}
```

Il tipo di dati primario è **learningObjectInstanceEnrollment**, non learningObject. La relazione **learningObject** fa riferimento alla definizione del contenuto. Inizia con:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&include=learningObject
Authorization: Bearer <admin-read-token>
```

Quindi risolvi i dati\[index].relations.learningObject.data per tipo/id e leggi gli attributi dell’LO corrispondenti.localizedMetadata per un titolo di visualizzazione. Non utilizzare include=model: il modello di iscrizione dispone di learningObject/loInstance, non di una relazione di modello generica.

#### Esempio di iscrizione B: espansione dall’iscrizione alle abilità del corso

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&include=learningObject,learningObject.skills,learningObject.skills.skillLevel,learningObject.skills.skillLevel.skill
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": [
    {
      "id": "course:77341_81401_48213",
      "type": "learningObjectInstanceEnrollment",
      "attributes": {
        "state": "ENROLLED"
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
  ],
  "included": [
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
    },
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

Segui la sequenza esatta:

1. Iscrizione primaria **relations.learningObject.data** -> learningObject completo incluso.
2. I record **relations.skills.data\[]** -> di learningObjectSkill di quell’LO sono inclusi.
3. Ogni tag di abilità **relations.skillLevel.data** -> skillLevel.
4. Definizione delle **relazioni.abilità.dati** -> competenze di ogni livello; leggetene attributes.name.

Questo percorso ha quattro segmenti di relazione. Nessuno dei segmenti è un attributo, un ID, dati, relazioni o incluso. Ad ogni passaggio, associare `type` e `id` collegati all&#39;oggetto corrispondente in `included`. L’ordine degli oggetti può variare.

Ad esempio, per la configurazione di un&#39;istanza, un ramo diverso è **include=loInstance,loInstance.badge** in un GET di registrazione amministrativa supportato. Un badge configurato non è un premio ottenuto; la relazione learnerBadge dell’iscrizione, se disponibile e consentita, punta invece a un userBadge effettivo.

#### Più chiamate pulite e aggiunte deliberate

```text
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills?page[offset]=0&page[limit]=10
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills?page[offset]=0&page[limit]=10&include=skillLevel,skillLevel.skill

GET https://learningmanager.adobe.com/primeapi/v2/users/48213/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[limit]=10
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[limit]=10&include=userSkills,userSkills.skillLevel,userSkills.skillLevel.skill
```

Queste righe associate illustrano la modifica dell’URL, non una singola richiesta HTTP combinata; utilizza le intestazioni di autorizzazione dell’endpoint e correggi il contesto Allievo/Amministratore. Un interesse non deve necessariamente avere un&#39;abilità utente acquisita, pertanto il ramo userSkills può essere vuoto. Un userSkill non è la definizione di abilità e ne segue le relazioni abilità/livello di abilità.

Per i record userBadge, analizza **attributes.modelType** e **relations.model.data.type** prima di estendere. Utilizza **model.skill** per un modello skillLevel o **model.skills.skillLevel.skill** per un modello learningObject. Si applicano le stesse regole di risoluzione del collegamento degli esempi di pulizia, modello o profondità della guida badge.

#### Quando la risposta ha modelIds, ma nessun parametro include

Le notifiche pubblicano **attributes.modelIds**, **modelTypes** e **modelNames** per i riferimenti ai messaggi. Tali matrici non sono un concatenamento di relazioni JSON:API generico e questo GET di notifica non pubblica include. Non aggiungere include=model o costruire URL di follow-up arbitrari da questi tipi. Utilizzare i dati di visualizzazione consentiti già restituiti o un&#39;API dei dettagli autorizzati documentata separatamente per la famiglia di risorse effettiva quando il flusso di lavoro ne supporta uno.

L&#39;elenco dei gruppi dell&#39;utente (endpoint 20) ignora `include` e la ricerca di indirizzi e-mail/account non lo supporta. Per una scrittura, usa il suo payload documentato e segui con una lettura supportata separatamente se hai bisogno di ulteriori informazioni correlate. Non aggiungere `include` a un livello, a punti, a una richiesta di reimpostazione, creazione o eliminazione, a meno che l&#39;endpoint non elenchi tale parametro.

## Riferimento a campo risorsa e relazione

Nelle tabelle seguenti vengono descritti i campi di risposta principali per l’accesso come Allievo e Amministratore. Un campo che può essere letto non è automaticamente scrivibile. Gestire i valori mancanti o vuoti e seguire l&#39;esempio di richiesta dell&#39;endpoint durante l&#39;invio delle modifiche.

### Profilo utente (`user`)

| Attributo | Tipo | Disponibile per | Descrizione |
| --- | --- | --- | --- |
| `avatarUrl` | stringa | Entrambi | URL dell&#39;avatar utente |
| `binUserId` | stringa | Entrambi | ID utente nel file binario |
| `bio` | stringa | Entrambi | Biografia dell&#39;utente |
| `contentLocale` | stringa | Entrambi | La lingua del contenuto preferita utilizzata dall&#39;utente |
| `email` | stringa | Entrambi | ID e-mail dell’utente |
| `enrollOnClick` | booleano | Entrambi | Indica se facendo clic su un modulo l&#39;utente viene iscritto e viene avviato l&#39;LO |
| `fields` | oggetto | Entrambi | Set di campi utente definiti per account |
| `gamificationEnabled` | booleano | Entrambi | Flag booleano che indica se la gamification è abilitata per l&#39;utente o meno |
| `lastLoginDate` | stringa | Entrambi | Ora ultimo accesso dell&#39;utente |
| `metadata` | oggetto | Entrambi | Insieme di attributi utente che non formano attributi raggruppabili |
| `name` | stringa | Entrambi | Nome dell’utente |
| `pointsEarned` | numero intero | Entrambi | Punti guadagnati dall’utente |
| `pointsRedeemed` | numero intero | Entrambi | Punti riscattati dall&#39;utente finora |
| `preferredResolution` | stringa | Entrambi | Risoluzione preferita dall’utente. I valori possibili sono AUTO, 1080px, 720px, 480px, 360px, 240px, 144px |
| `profile` | stringa | Entrambi | Profilo utente nell&#39;organizzazione |
| `roles` | matrice | Entrambi | Ruoli associati all&#39;utente in Adobe Learning Manager. I valori possibili in una risposta sono Amministratore, Autore, Manager, Allievo e Amministratore di integrazione. I nomi di ruolo accettati da una richiesta sono diversi; vedere Endpoint 8 |
| `state` | stringa | Entrambi | Valore restituito del ciclo di vita dell&#39;utente, ad esempio ATTIVO o ELIMINATO. Mantenerne il maiuscolo/minuscolo. La creazione accetta solo ACTIVE e PATCH ignora questo campo |
| `timeZoneCode` | stringa | Entrambi | Fuso orario dell’utente registrato in Adobe Learning Manager |
| `uiLocale` | stringa | Entrambi | Lingua preferita utilizzata dall&#39;utente per l&#39;interfaccia utente |
| `userType` | stringa | Entrambi | Tipo di utente interno o esterno |
| `userUniqueId` | stringa | Entrambi | ID univoco utente |

| Relazione | Destinazione/descrizione |
| --- | --- |
| `account` | account: id account utente |
| `manager` | utente: id utente del manager dell’utente |

### Iscrizione (`learningObjectInstanceEnrollment`)

| Attributo | Tipo | Disponibile per | Descrizione |
| --- | --- | --- | --- |
| `completionDeadline` | stringa | Entrambi | Data di scadenza di completamento dell’iscrizione agli oggetti di apprendimento |
| `dateCompleted` | stringa | Entrambi | Data di completamento dell’iscrizione agli oggetti di apprendimento. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `dateEnrolled` | stringa | Entrambi | Data di iscrizione dell’oggetto di apprendimento. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `dateStarted` | stringa | Entrambi | Data di inizio dell’iscrizione agli oggetti di apprendimento. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `enrollmentSource` | stringa | Entrambi | Origine dell’iscrizione agli oggetti di apprendimento. I valori possibili sono SELF\_ENROLL, ADMIN\_ENROLL, MGR\_ENROLL, MGR\_APPROVAL, AUTO\_ENROLL e LMS\_MIGRATION |
| `hasPassed` | booleano | Entrambi | \[enforced] Indica se l’iscrizione agli oggetti di apprendimento è stata superata |
| `lastAccessDate` | stringa | Entrambi | Ultima data fino alla quale è possibile accedere al contenuto (applicabile solo per i corsi) |
| `previousExpiryDate` | stringa | Entrambi | \[applicato] data di scadenza precedente della certificazione |
| `previousState` | stringa | Entrambi | \[imposto] stato precedente della certificazione |
| `progressPercent` | numero intero | Entrambi | \[imposto] Percentuale di avanzamento dell’iscrizione agli oggetti di apprendimento |
| `purchasedPrice` | numero | Entrambi | Prezzo acquistato per l’oggetto di apprendimento |
| `rating` | numero | Entrambi | \[imposto] Valutazione di un oggetto di apprendimento fornita dall’Allievo |
| `score` | numero | Entrambi | \[imposto] Punteggio ottenuto nell’iscrizione a questo oggetto di apprendimento |
| `state` | stringa | Entrambi | Stato corrente dell’iscrizione agli oggetti di apprendimento. I valori possibili sono STARTED, ENROLLED, WAITING, PENDING\_APPROVAL, PENDING\_ACCEPTANCE, COMPLETED, EXPIRED, REJECTED, EXPIRING |
| `url` | stringa | Entrambi | URL del file da caricare come prova. |

| Relazione | Destinazione/descrizione |
| --- | --- |
| `learner` | utente: id allievo dell’iscrizione agli oggetti di apprendimento |
| `learnerBadge` | userBadge: badge associato all’iscrizione all’oggetto di apprendimento |
| `learningObject` | learningObject: id oggetto di apprendimento dell’iscrizione all’oggetto di apprendimento |
| `loInstance` | learningObjectInstance: istanza dell’oggetto di apprendimento per l’iscrizione all’oggetto di apprendimento |
| `loResourceGrades` | \[imposto] learningObjectResourceGrade: ID livello risorsa oggetto di apprendimento validi per questo oggetto di apprendimento. Disponibile solo per i corsi. |

### Badge utente (`userBadge`)

| Attributo | Tipo | Disponibile per | Descrizione |
| --- | --- | --- | --- |
| `assertionUrl` | stringa | Entrambi | URL dell&#39;asserzione del badge per l&#39;utente |
| `dateAchieved` | stringa | Entrambi | Data di conseguimento del badge per l’utente. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `expiryDate` | stringa | Entrambi | Data di scadenza del badge per l’utente. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `modelType` | stringa | Entrambi | Tipo di modello collegato |

| Relazione | Destinazione/descrizione |
| --- | --- |
| `badge` | badge: ID badge associato all’utente |
| `learner` | utente: nome dell’allievo associato al badge |
| `model` | learningObject\|skillLevel: oggetto di apprendimento o abilità attraverso cui viene acquisito o acquisito questo badge |

### Interesse abilità (`userSkillInterest`)

| Attributo | Tipo | Disponibile per | Descrizione |
| --- | --- | --- | --- |
| `dateCreated` | stringa | Entrambi | Data di creazione dell’interesse abilità dell’utente. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `externalSkillName` | stringa | Entrambi | Nome dell’abilità esterna associata a un oggetto di apprendimento |
| `source` | stringa | Entrambi | Descrizione della fonte di interesse delle abilità dell’utente quando viene aggiunta |

| Relazione | Destinazione/descrizione |
| --- | --- |
| `skill` | abilità: id dell’abilità |
| `user` | utente: allievo associato a questo modello |
| `userSkills` | userSkill: ID abilità utente dell’utente |

### Abilità utente (`userSkill`)

| Attributo | Tipo | Disponibile per | Descrizione |
| --- | --- | --- | --- |
| `dateAchieved` | stringa | Entrambi | Data acquisizione competenza dell’utente. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `dateCreated` | stringa | Entrambi | Data di creazione dell’interesse abilità dell’utente. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `pointsEarned` | numero | Entrambi | Punti di abilità dell’utente |

| Relazione | Destinazione/descrizione |
| --- | --- |
| `learnerBadge` | userBadge: badge associato alle abilità dell’utente |
| `learningObject` | learningObject: abilità dell’utente durante il corso |
| `skill` | abilità: descrizione dell’abilità |
| `skillLevel` | skillLevel: livello di abilità dell’utente |
| `user` | utente: allievo associato a questo modello |

### Notifica utente (`userNotification`)

| Attributo | Tipo | Disponibile per | Descrizione |
| --- | --- | --- | --- |
| `actionTaken` | booleano | Entrambi | Indica se l&#39;utente ha intrapreso o meno un&#39;azione. Il valore è true se l&#39;utente ha intrapreso un&#39;azione |
| `channel` | stringa | Entrambi | Canali di comunicazione all&#39;utente. Attualmente supporta le iscrizioni degli amministratori, le iscrizioni autonome e gli annunci |
| `dateCreated` | stringa | Entrambi | Data di creazione della notifica. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `message` | stringa | Entrambi | Messaggio di notifica utente. #idX, #typeX, #nameX sono variabili. X può essere un numero che inizia da 0. Per ogni X, ci sarà un&#39;entità corrispondente in tutte e tre le matrici: modelIds, modelTypes e modelNames. |
| `metadata` | matrice di oggetti | Entrambi | Voci dei metadati di notifica con `id` e `type`; non una matrice di stringhe |
| `modelIds` | matrice | Entrambi | Matrice di ID modello a cui viene fatto riferimento nel messaggio |
| `modelNames` | matrice | Entrambi | Matrice di nomi di modello a cui viene fatto riferimento nel messaggio |
| `modelTypes` | matrice | Entrambi | Matrice di tipi di modello a cui viene fatto riferimento nel messaggio |
| `read` | booleano | Entrambi | Se la notifica è letta |
| `role` | stringa | Entrambi | Ruolo utente associato alla notifica |
| `announcement` | oggetto | Entrambi | oggetto annuncio: metadati annuncio |

### Gruppo di utenti (`userGroup`)

| Attributo | Tipo | Disponibile per | Descrizione |
| --- | --- | --- | --- |
| `dateCreated` | stringa | Entrambi | Data di creazione del gruppo di utenti. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `description` | stringa | Entrambi | Descrizione del gruppo di utenti |
| `name` | stringa | Entrambi | Nome del gruppo di utenti |
| `readOnly` | booleano | Entrambi | Indica se il gruppo di utenti è di sola lettura; `true` indica che il gruppo non è modificabile |
| `state` | stringa | Entrambi | Stato del gruppo di utenti. I valori possibili sono Attivo ed Eliminato |
| `userCount` | numero intero | Entrambi | \[imposto] numero di utenti nel gruppo di utenti |

### Livello modulo (`userModuleGrade`)

| Attributo | Tipo | Disponibile per | Descrizione |
| --- | --- | --- | --- |
| `completed` | booleano | Amministrazione | Completata |
| `dateCompleted` | stringa | Amministrazione | Data di completamento |
| `dateStarted` | stringa | Amministrazione | Data di inizio |
| `dateSuccess` | stringa | Amministrazione | Data acquisizione |
| `duration` | numero intero | Amministrazione | Durata |
| `highestScore` | numero intero | Amministrazione | Punteggio Raw Più Alto |
| `maxScore` | numero intero | Amministrazione | Punteggio massimo |
| `minScore` | numero intero | Amministrazione | Punteggio minimo |
| `score` | numero intero | Amministrazione | punteggio |
| `started` | booleano | Amministrazione | Avviato |
| `success` | booleano | Amministrazione | Ottenuto |

| Relazione | Destinazione/descrizione |
| --- | --- |
| `course` | corso: id corso per il livello del modulo |
| `courseInstance` | courseInstance: ID istanza del corso per il livello del modulo |
| `learner` | utente: id allievo del livello del modulo |
| `module` | courseModule: id modulo per il grado del modulo |

### Modello payload gamification esterno (`externalGamificationPoint`)

| Attributo | Tipo | Disponibile per | Descrizione |
| --- | --- | --- | --- |
| `eventTime` | stringa | Amministrazione | La marca temporale in cui sono stati ottenuti i punti (formato ISO 8601) |
| `points` | numero intero | Amministrazione | Numero di punti guadagnati (tra 1 e 100000) |
| `source` | stringa | Amministrazione | Sistema di origine in cui sono stati guadagnati i punti (massimo 128 caratteri) |
| `userId` | stringa | Amministrazione | ID utente dell’utente che ha guadagnato i punti |

### Account restituito dall&#39;individuazione (`account`)

| Attributo | Tipo | Disponibile per | Descrizione |
| --- | --- | --- | --- |
| `catalogsVisible` | booleano | Entrambi | Se i cataloghi sono visibili agli Allievi |
| `complianceLabelDefaultValueId` | numero intero | Entrambi | ID valore predefinito impostato per l&#39;etichetta di conformità |
| `currencyCode` | stringa | Amministrazione | Codice valuta del conto. Le risposte dell’Allievo non restituiscono questo valore |
| `customDomain` | stringa | Entrambi | Dominio personalizzato account |
| `dateCreated` | stringa | Entrambi | Data di creazione dell’account in Adobe Learning Manager. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `disabledApps` | Imposta | Entrambi | Gruppo di app disabilitate per questo account (ad esempio: dispositivi mobili) |
| `elthorLocation` | stringa | Entrambi | Percorso di download dell&#39;app desktop Elthor |
| `enableAiCoach` | booleano | Allievo | Se questa opzione è attivata, i filtri Allenamento virtuale saranno visibili agli allievi. |
| `enableCardIcons` | booleano | Entrambi | Se le icone delle schede sono abilitate per gli Allievi |
| `enableCreditDuration` | booleano | Entrambi | Se la durata del credito è abilitata per il conto |
| `enableECommerce` | booleano | Entrambi | Se l’e-commerce è abilitato |
| `enableEnhancedLp` | booleano | Entrambi | Se i programmi di apprendimento avanzati sono abilitati in questo account |
| `enableExternalLearning` | booleano | Entrambi | Se l’apprendimento esterno è abilitato per l’account |
| `enableExternalSkills` | booleano | Entrambi | Se le abilità esterne sono abilitate |
| `enableLaunchMode` | booleano | Entrambi | \[imposto] Se la modalità di avvio è abilitata |
| `enableModulePreview` | booleano | Entrambi | Se l’anteprima del modulo è abilitata |
| `enableOffline` | booleano | Entrambi | Abilita la creazione di rapporti offline per questo account |
| `enableSidebar` | booleano | Entrambi | Se la barra laterale è abilitata |
| `enableSocialAsHome` | booleano | Entrambi | Indica se il social è la pagina di destinazione predefinita per l’account |
| `enableSocialLearning` | booleano | Entrambi | Se l’apprendimento sociale è abilitato o meno dall’Amministratore |
| `evcEnabled` | booleano | Allievo | Se attivata, la funzione dei canali video è disponibile per gli Allievi. |
| `expireSubmissionDuration` | numero intero | Allievo | Numero di giorni trascorsi i quali gli invii scadranno |
| `exploreSkills` | booleano | Entrambi | Se l’esplorazione delle abilità è abilitata |
| `flexLPValidationsEnabled` | booleano | Entrambi | Verifica se sono attivate le convalide per i programmi di apprendimento flessibili, come il limite di partecipanti e la scadenza di iscrizione |
| `gamificationEnabled` | booleano | Entrambi | Se la gamification è abilitata per l’account |
| `gradebookVisibleLearner` | booleano | Entrambi | Se la Gradebook è visibile agli Allievi |
| `hasExternalLearningSubmissions` | booleano | Allievo | Se l’Allievo ha precedenti invii di apprendimento esterno |
| `hideRetiredTrainings` | booleano | Entrambi | Se i corsi di formazione ritirati sono nascosti per gli Allievi |
| `lastSyncedDateCreatedForMagento` | stringa | Entrambi | Data di creazione del Magento nell&#39;ultima sincronizzazione |
| `learnerLayout` | stringa | Entrambi | Tipo di layout Allievo (Classico, Immersivo) |
| `lmsBaseUrl` | stringa | Entrambi | URL di base per lms |
| `locale` | stringa | Entrambi | Impostazioni locali predefinite per questo account |
| `loginInBrowser` | booleano | Entrambi | Richiedere l&#39;accesso dell&#39;utente tramite un browser Web nell&#39;app per dispositivi mobili |
| `loginUrl` | stringa | Entrambi | URL di accesso per questo account |
| `logoStyling` | stringa | Entrambi | Stile del logo dell&#39;account specificato |
| `logoUrl` | stringa | Entrambi | URL del logo per questo account |
| `moduleResetEnabled` | booleano | Entrambi | Abilita la reimpostazione dell’avanzamento del modulo per questo account |
| `multiItemCartEnabled` | booleano | Entrambi | Se questa opzione è attivata, l’Allievo può aggiungere più oggetti al carrello e acquistarli insieme. |
| `multienrollmentEnabled` | booleano | Entrambi | Se per l’account è abilitata l’iscrizione multipla |
| `name` | stringa | Entrambi | Nome account Adobe Learning Manager |
| `pageSetting` | stringa | Entrambi | Impostazione della pagina per il tipo di visualizzazione |
| `personalizedPathEnabled` | booleano | Allievo | Se questa opzione è attivata, gli Allievi possono creare e gestire percorsi di apprendimento personalizzati |
| `recommendationAccountType` | stringa | Entrambi | Tipo di account consigliato (Generale, CPE, LMS) |
| `reportingUserIdPreference` | stringa | Entrambi | Definisce la preferenza di reporting per gli identificatori utente a livello di account, specificando se utilizzare user\_id, user\_uuid o user\_email durante la chiamata API di reporting LMS |
| `shouldPreReqConsiderPassStatus` | booleano | Entrambi | Indica se i criteri di completamento devono considerare lo stato di superamento |
| `showComplianceLabel` | booleano | Entrambi | Indica se visualizzare l&#39;etichetta di conformità |
| `showEffectiveness` | booleano | Entrambi | Mostra l’efficacia degli oggetti di apprendimento |
| `showLoRatingInPlayer` | booleano | Entrambi | Se la valutazione lo deve essere mostrata nel lettore |
| `showRating` | booleano | Entrambi | Se le valutazioni LO sono abilitate |
| `socialPostApprovalType` | stringa | Entrambi | Tipo di approvazione per la cura dei contenuti dei post social viz. AUTOMATICO,MANUALE,NESSUNO |
| `subdomain` | stringa | Entrambi | Dominio secondario per questo account |
| `themeData` | stringa | Entrambi | Dati URL tema utilizzati da questo account |
| `timeZoneCode` | stringa | Entrambi | Codice fuso orario predefinito per questo account |
| `viewType` | stringa | Entrambi | tipi di visualizzazione allievi |
| `accountTerminologies` | matrice | Entrambi | Matrice di oggetti accountTerminologia: terminologie utilizzate in un account dell&#39;utente |
| `contentLocales` | matrice | Entrambi | Matrice di oggetti localizationMetadata: impostazioni locali del contenuto supportate per questo account |
| `extensions` | matrice | Entrambi | \[imposto] Matrice di oggetti nativeExtension: estensioni native configurate |
| `filterPanelSetting` | oggetto | Entrambi | oggetto filterPanelSetting: impostazioni per il pannello filtri |
| `gamificationLevels` | matrice | Entrambi | Array di oggetti gamificationLevel: livelli di gamification per questo account |
| `learnerHelpLinks` | matrice | Entrambi | Matrice di oggetti helpLink: collegamenti della guida dell&#39;account |
| `prlCriteria` | oggetto | Entrambi | oggetto prlCriteria: se i criteri PRL sono abilitati nell&#39;account |
| `templateResources` | oggetto | Entrambi | Oggetto templateResources: campo delle iniezioni personalizzato per l’Allievo impostato dall’Amministratore per il modello |
| `timeZones` | matrice | Entrambi | Matrice di oggetti fuso orario: fusi orari supportati per questo account |
| `uiLocales` | matrice | Entrambi | Matrice di oggetti localizationMetadata: impostazioni internazionali dell&#39;interfaccia utente supportate per questo account |

### Sessione calendario (`userCalendar`)

| Attributo | Tipo | Disponibile per | Descrizione |
| --- | --- | --- | --- |
| `course` | stringa | Allievo | \[DEPRECATO] Nome del corso della sessione. Usa `courseName` |
| `courseInstanceName` | stringa | Allievo | Nome dell’istanza del corso della sessione |
| `courseName` | stringa | Allievo | Nome del corso della sessione |
| `courseType` | stringa | Allievo | Tipo di corso: ONLINE, F2F, BLENDED, VC o ACTIVITY |
| `dateEnd` | stringa | Allievo | Data di fine pianificata della sessione. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `dateStart` | stringa | Allievo | Data di inizio pianificata della sessione. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `enrolled` | booleano | Allievo | Se l’Allievo è iscritto al corso che contiene la sessione |
| `enrolledToCourseInstance` | booleano | Allievo | Se l’Allievo è iscritto all’istanza del corso che contiene la sessione |
| `instructorNames` | matrice | Allievo | Nomi degli istruttori della sessione. Applicabile solo alle sessioni in aula virtuale. Gli istruttori possono essere esterni a Adobe Learning Manager |
| `location` | stringa | Allievo | Posizione della sessione. Nome della room quando la gestione della room è disponibile per l&#39;account |
| `month` | numero intero | Allievo | Mese di calendario in cui cade la sessione |
| `quarter` | numero intero | Allievo | Trimestre, in base alla data di inizio finanziario configurata nelle impostazioni di amministrazione dell’account |
| `sessionName` | stringa | Allievo | Nome della sessione |

| Relazione | Destinazione/descrizione |
| --- | --- |
| `containerLO` | learningObject: un oggetto di apprendimento che contiene un altro oggetto di apprendimento |
| `course` | learningObject: corso della sessione |
| `instructors` | utente: gli istruttori della sessione |
| `room` | sala: la sala della sessione. Compilato quando la gestione della sala è abilitata per l’account |

### Impostazione utente (`userSetting`)

| Attributo | Tipo | Disponibile per | Descrizione |
| --- | --- | --- | --- |
| `type` | stringa | Allievo | Gruppo di impostazioni. `dnd` è l&#39;unico gruppo restituito dalle operazioni |
| `dndSetting.blockDirectEmail` | booleano | Allievo | `true` blocca le e-mail dirette e `false` le sblocca |
| `dndSetting.blockDirectReportsEmail` | booleano | Allievo | `true` blocca i messaggi di posta elettronica per i report diretti e `false` li sblocca |
| `dndSetting.blockEscalationEmailToMgr` | booleano | Allievo | `true` blocca le e-mail di escalation e `false` le sblocca |
| `dndSetting.blockSkipLevelReportsEmail` | booleano | Allievo | `true` blocca e sblocca i messaggi di posta elettronica per i report salta livello`false` |

La risorsa `id` è l’ID utente dell’Allievo seguito da `_setting`. Non ha relazioni.

### Livello risorsa (`learningObjectResourceGrade`)

| Attributo | Tipo | Disponibile per | Descrizione |
| --- | --- | --- | --- |
| `completed` | booleano | Allievo | Se il livello viene completato per la risorsa dell’oggetto di apprendimento |
| `dateCompleted` | stringa | Allievo | Data di completamento dell&#39;iscrizione alla risorsa. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `dateStarted` | stringa | Allievo | Data di inizio dell&#39;iscrizione alla risorsa. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `dateSuccess` | stringa | Allievo | Data di completamento dell&#39;iscrizione alla risorsa. La data è nel formato ISO 8601 aaaa-MM-ggTHH:mm:ss.fffZ |
| `duration` | numero | Allievo | Tempo in secondi impiegato per la risorsa |
| `hasPassed` | booleano | Allievo | Se l&#39;iscrizione alla risorsa è stata superata |
| `highestScore` | numero | Allievo | Punteggio massimo raggiunto nell&#39;iscrizione alle risorse |
| `maxScore` | numero | Allievo | Punteggio massimo che può essere ottenuto nella registrazione delle risorse |
| `progressPercent` | numero intero | Allievo | Percentuale di avanzamento dell&#39;iscrizione alle risorse |
| `score` | numero | Allievo | Punteggio ottenuto nell&#39;iscrizione alle risorse |

| Relazione | Destinazione/descrizione |
| --- | --- |
| `loResource` | learningObjectResource: la risorsa oggetto di apprendimento (modulo) del livello |

### Note di interpretazione che prevalgono su ipotesi non sicure

- Un Allievo che legge il profilo di un’altra persona potrebbe non ricevere campi personali come e-mail, ID univoco, ruoli, campi personalizzati, profilo o manager. Le informazioni disponibili dipendono dal chiamante e dalla visualizzazione del profilo consentita. Leggere i campi e le relazioni effettivamente restituiti; la richiesta di informazioni correlate non consente la divulgazione al pubblico.
- La chiave del campo attivo nel modello utente pubblico è **fields**. Invia `fields`, non `activeFields`, in un payload JSON. `fields` e `metadata` sono strutture distinte e potrebbero essere governate dall&#39;account.
- GET /user non ha un ID percorso e risolve il chiamante. Un ID percorso in GET /users/{id} non seleziona &quot;utente corrente&quot; a meno che non sia effettivamente l&#39;ID del chiamante.
- I valori dello stato di iscrizione vengono pubblicati in maiuscolo, ad esempio ENROLLED, STARTED, COMPLETED, WAITING, PENDING\_APPROVAL e EXPIRED. Non sono il vocabolario dei filtri di ricerca degli allievi in minuscolo.
- Con l’iscrizione **lastAccessDate** si intende l’ultima data entro la quale è possibile accedere ai contenuti del corso, non l’indicatore orario della visualizzazione dei contenuti più recente. Non rietichettarlo come &quot;ultimo accesso&quot; o &quot;ultima attività&quot;.
- progressPercent, score, hasPassed, state, completed dates e simili campi di iscrizione leggibili non sono scritture arbitrarie supportate tramite il PATCH di iscrizione qui documentato.
- userBadge.assertionUrl è un&#39;asserzione JSON, non un&#39;immagine o un PDF badge eseguito i baking. Leggere modelType e la relazione modello collegata anziché dividere l&#39;ID userBadge. I campi Scadenza/Asserzione possono essere assenti.
- I record di interesse delle abilità non possono avere un’abilità utente acquisita. pointsEarned per un utenteSkill non è il saldo di gamification generale dell’utente; sono i crediti guadagnati per l’abilità. userSkill.dateAchieved può essere assente quando un record di interesse/avanzamento non è diventato un’abilità acquisita.
- I messaggi di notifica possono contenere segnaposto indicizzati (#idX, #typeX, #nameX) associati a modelIds/modelTypes/modelNames. Mantieni la corrispondenza e salva il testo o i collegamenti sottoposti a rendering con escape; non rendere il testo di notifica non attendibile come HTML eseguibile.
- Una risorsa account restituita durante l&#39;individuazione è costituita dai metadati dell&#39;account e non da una prova di accesso, ruolo utente, consenso o accesso a ogni record utente. Tratta le associazioni di account come sensibili e verifica successivamente il contesto dell&#39;account autenticato.
- Alcune descrizioni pubblicate sono generiche. Utilizzare il contesto della risorsa per interpretare un campo anziché basarsi su un singolo nome nella relativa descrizione.
- I campi contrassegnati come \[enforced] nel riferimento vengono esclusi dalla risposta a meno che non vengano richiesti con il parametro di query `enforcedFields`, ad esempio `enforcedFields[learningObjectInstanceEnrollment]=progressPercent` (un elenco separato da virgole di nomi di campi per un tipo di risorsa). Alcuni campi con tag vengono comunque restituiti senza essere richiesti, quindi considerali come facoltativi. Potrebbero inoltre non essere disponibili, dipendere dalle funzionalità o essere solo risorse di collegamento, invece che risorse completamente incluse. Nessun parser deve presumere che tutte le risorse correlate siano popolate in ogni risposta.
- La tabella del modello externalGamificationPoint non modifica il **corpo della richiesta flat** dell&#39;endpoint; non eseguirne il wrapping solo perché l&#39;elenco dei campi esegue il rendering di un modello di risorse.

## Endpoint 1

**GET /user**

Leggere il profilo utente del chiamante autenticato. Questa è la chiamata bootstrap preferita per determinare la relazione effettiva ID utente/account associata al token corrente.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Allievo:read | 15 rpm |
| Amministrazione | amministratore:read | Non pubblicato |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `include` | query / stringa | Facoltativo | Entrambi | Risorse correlate da restituire con l&#39;utente, ad esempio `manager` e `account` |

### Comportamento e dipendenze

Nessun selettore di query ID di destinazione o ID utente. Entrambi i ruoli possono richiedere relazioni utente supportate, ad esempio manager e account. La stessa persona può avere ID utente o contesti di account diversi tra gli account; non identificare il chiamante solo tramite un&#39;e-mail fornita dal browser.

**Operazione riuscita:** una risorsa utente sotto i dati, più le risorse incluse quando richiesto e disponibile. Utilizza questa identità restituita per le chiamate successive dell’Allievo. Non equiparare la conservazione di un ruolo di amministratore nella matrice dei ruoli restituiti alla richiesta corrente che dispone di un&#39;autorizzazione OAuth amministrativa.

**Errori/avvertenze:** token non valido/ambito effettivo, inclusione non valida/profonda, contesto regionale/account errato, record correlati non disponibili. Mantenere privati i dati del profilo personale; le modifiche apportate al profilo/ruolo nella cache richiedono una riconvalida appropriata per l&#39;applicazione.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedi all’Amministratore di integrazione di confermare le autorizzazioni dell’applicazione e all’Amministratore di confermare l’utente e l’account che hanno effettuato l’accesso.
3. Non è necessaria alcuna modifica del contenuto dell’Autore per un errore di profilo o di token.

### Esempi

```http
GET https://learningmanager.adobe.com/primeapi/v2/user?include=manager,account
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Endpoint 2

**GET /userGroups/{userGroupId}/users**

Recuperare i membri di un gruppo di utenti valido. Questa direzione della relazione è di sola amministrazione ed è diversa dalla richiesta di informazioni sui gruppi a cui appartiene un Allievo.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Non supportato | Non applicabile |
| Amministrazione | amministratore:read | Non pubblicato |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `include` | query / stringa | Facoltativo | Amministrazione | Risorse correlate da restituire con ogni utente, ad esempio `manager` |
| `userGroupId` | percorso/stringa | Necessario | Amministrazione | ID del gruppo di utenti di cui recuperare gli utenti |
| `page[offset]` | query / numero intero | Facoltativo; `0` | Amministrazione | Indice iniziale dei record da visualizzare nella pagina |
| `page[limit]` | query / numero intero | Facoltativo; `10` | Amministrazione | Numero massimo di record da visualizzare per pagina. Il riferimento API indica un massimo di 10; se non si utilizza `include`, è possibile accettare fino a 100 |
| `sort` | query / stringa | Facoltativo; `"id"` | Amministrazione | Tipo di ordinamento da applicare ai risultati. Consentito: `id`, `-id` |

### Comportamento e dipendenze

- userGroupId deve identificare un gruppo valido nell’account autorizzato. L&#39;API rifiuta un gruppo non valido con BAD\_REQUEST e &quot;UserGroupId non valido.&quot;
- Viene pubblicata la paginazione di offset. L&#39;ordinamento predefinito è id. Utilizzare id o -id. Gli ordinamenti dei nomi precedenti potrebbero essere rifiutati se la compatibilità dell’account non è abilitata.
- Le richieste di inclusione utilizzano le relazioni del modello utente, non una relazione utente fittizia nell&#39;elenco utenti.
- Le popolazioni statiche/personalizzate, derivate da regole e con profilo esterno possono influire sull&#39;appartenenza. Una lettura di gruppo riuscita non è un’assegnazione di iscrizione e non modifica la condivisione del catalogo.

**Operazione riuscita:** elenco di risorse utente. **Errori tipici:** ruolo Allievo, ID gruppo mancante/non valido, valori pagina non validi, errori di inclusione, ordinamento deprecato/non valido. Nessun cursore pubblicato per questo endpoint.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedi all’Amministratore di confermare il gruppo e i suoi membri nell’interfaccia utente amministratore. Utilizza l’ID gruppo restituito per l’account.
3. Non è necessaria alcuna modifica dell’Autore per errori di identità, appartenenza o paging dei gruppi.

### Esempi

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/210/users?page[offset]=0&page[limit]=10&sort=id&include=manager
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Endpoint 3

**GET /users**

Elenca gli utenti dell&#39;account nel contesto di directory/gamification consentito del chiamante effettivo. Una risposta dell’Allievo non è un’esportazione completa di directory di amministrazione.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Allievo:read | 15 rpm |
| Amministrazione | amministratore:read | 500 rph |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `include` | query / stringa | Facoltativo | Entrambi | Risorse correlate da restituire con ogni utente, ad esempio `manager` e `account` |
| `page[offset]` | query / numero intero | Facoltativo; `0` | Entrambi | Indice iniziale dei record da visualizzare nella pagina. Soggetto a un massimale di compensazione (cfr. sotto) |
| `page[limit]` | query / numero intero | Facoltativo; `10` | Entrambi | Numero massimo di record da visualizzare per pagina. Il riferimento API indica un massimo di 10; se non si utilizza `include`, è possibile accettare fino a 100 |
| `page[cursor]` | query / stringa | Facoltativo | Entrambi | Cursore restituito dalla pagina precedente. Utilizzato dagli amministratori con `sort=id` o `sort=-id` |
| `sort` | query / stringa | Facoltativo; `"id"` | Entrambi | Tipo di ordinamento da applicare ai risultati. Consentito: `id`, `-id` |
| `filter` | query / stringa | Facoltativo | Entrambi | Scegliere `gamification` per recuperare 10 utenti per l&#39;utente specificato da `userId`. Scegli `gamificationAll` per recuperare tutti gli utenti nell’ambito dell’Allievo corrente. Consentito: `gamification`, `gamificationAll` |
| `userId` | query / stringa | Facoltativo | Entrambi | ID dell&#39;utente attorno al quale recuperare gli utenti collegati con gamification, soggetto alle autorizzazioni. Questo campo funziona solo se `gamification` è selezionato nel parametro `filter` |
| `ids` | query / matrice | Facoltativo | Entrambi (ID utente); moduli Amministratore (`email:` e `uuid:`) | Identificatori utente separati da virgole. Un Allievo o un Amministratore può inviare ID utente. Nel contesto dell&#39;amministratore, ogni valore può anche essere `email:<email address>` (ad esempio `email:jordan.lee@example.com`) o `uuid:<user unique ID>` (ad esempio `uuid:emp102029`) e i valori di moduli diversi possono essere combinati in una richiesta. Un token Allievo non può utilizzare i moduli `email:` o `uuid:`. I valori `uuid:` vengono utilizzati solo quando l&#39;account è abilitato per gli UUID. In un account non valido, i valori `uuid:` vengono eliminati dalla ricerca e la risposta include un avviso con il titolo `Failed to load some resources` nelle relative informazioni `meta`. Tali valori non vengono segnalati come ID non validi. Impossibile utilizzare `filter` e `userId` con questo campo. `page[offset]` e `page[limit]` non vengono rispettati quando questo campo viene fornito. Massimo 10 valori |

### Filtrare regole e visibilità

| Modulo query | Significato/limitazione |
| --- | --- |
| Nessun filtro | Elenco comune di utenti visibili nell&#39;account o nel ruolo corrente |
| filter=gamification | Contesto/area di gamification attorno a un utente; il set/ordine/impaginazione restituito non è un sottoinsieme di directory generico |
| filter=gamificationAll | Solo il contesto dell’Allievo, nonostante venga visualizzato nell’elenco dei campi Amministratore |
| userId=`<id>` | Consentito solo con un filtro di gamification; non è un selettore &quot;lookup one user&quot; ordinario |
| id=\&lt;fino a 10 valori> | Ricerca diretta in batch in base all&#39;ID utente. Gli amministratori possono inoltre utilizzare `email:<email>` o `uuid:<unique ID>` (il modulo `uuid:` richiede un account abilitato per UUID). Impossibile combinare con userId o filtro nell’API |
| filter=gamificationAll più userId | Rifiutato |

Per gli Allievi, l’API considera se l’individuazione della directory è disponibile tramite funzionalità di gamification/social e la popolazione di utenti dell’Allievo. La visibilità per gli utenti esterni può essere limitata dal profilo di iscrizione. Non semplificare questo passaggio in &quot;l’Allievo può leggere tutti&quot; o &quot;l’Allievo può vedere solo se stesso&quot;. Un elenco vuoto può essere un risultato di visibilità intenzionale, non un token errato. L&#39;eccezione di visibilità autore/istruttore si applica a `GET /users/{id}`, non a questo elenco.

Quando il profilo di un altro utente è visibile a un Allievo, i campi riservati possono comunque essere rimossi. Le impostazioni di riservatezza e ambito della gamification possono modificare ulteriormente la popolazione visibile della classifica. Non dedurre gli utenti riservati dalle differenze di conteggio o ripubblicare un elenco con ambito come classifica pubblica globale.

### Paginazione, ordinamento e risposte

- Pagina **Allievi** solo con scostamento; per gli Allievi non viene utilizzato un cursore.
- **Gli amministratori** possono utilizzare un cursore solo quando `sort` è `id` o `-id` e `ids` non è specificato. In caso contrario, utilizzare l&#39;offset.
- **Scostamento massimo:** lo scostamento massimo predefinito è 500 e un account può avere un valore diverso. Un offset maggiore restituisce `BAD_REQUEST` con il messaggio &quot;Il valore di offset della pagina supportato è N&quot;. La verifica è valida anche quando viene specificato `ids`.
- **Ordinamento:** i valori di ordinamento correnti sono `id` e `-id`. `name` e `-name` sono rifiutati a meno che l&#39;ordinamento dei nomi legacy non sia abilitato per l&#39;account.
- I percorsi di gamification possono avere un proprio ordine basato sui punti e le combinazioni di offset/filtro non supportate possono apparire come avvisi di metadati anziché come risposta pulita basata solo sulle risorse.

**Operazione riuscita:** array di dati utente, risorse incluse facoltative e collegamenti/meta. Confronta gli ID restituiti con gli ID richiesti; gli ID diretti non rinunciano ai controlli sulla privacy. **Errori:** ID più userId/filter, gamificationAll in admin, userId senza filtro, offset/limit/ID eccessivo, ordinamento/inclusione non valido, ruolo insufficiente o utenti non disponibili.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedi all’Amministratore di confermare la popolazione degli utenti, il profilo esterno, se applicabile, e le impostazioni di gamification/visibilità social.
3. Per un profilo di Autore del corso, conferma che il corso correlato sia disponibile per l’Allievo; non esporre i campi condivisi tra pari nascosti.

### Esempi

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?page[limit]=10&sort=id&include=manager
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?filter=gamificationAll&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?ids=48213,48214
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Cerca un utente in base a un ID univoco (`:` è codificato come `%3A`):

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?page[offset]=0&page[limit]=10&sort=id&ids=uuid%3Aemp102029
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Cerca due utenti per indirizzo e-mail (i valori sono separati da una virgola, codificati come `%2C` e `@` è codificato come `%40`):

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?page[offset]=0&page[limit]=10&sort=id&ids=email%3Ajordan.lee%40example.com%2Cemail%3Acasey.chen%40example.com
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Cerca gli utenti con una combinazione di un ID utente, un indirizzo e-mail e un ID univoco in una richiesta:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?page[offset]=0&page[limit]=10&sort=id&ids=48213%2Cemail%3Acasey.chen%40example.com%2Cuuid%3Aemp102029
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Endpoint 4

**POST /users**

Crea un utente interno. Si tratta di una scrittura di provisioning amministrativo, non di registrazione automatica anonima, importazione CSV in blocco o registrazione con profilo esterno.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Non supportato | Non applicabile |
| Amministrazione | amministratore:write | Non pubblicato |

### Parametri

Nessun percorso o parametro di query; invia il corpo JSON qui sotto.

### Campi payload obbligatori e facoltativi

| Posizione | Requisito | Significato |
| --- | --- | --- |
| dati | Oggetto richiesto | wrapper JSON:API-style |
| data.type | Obbligatorio; utente | Seleziona il modello utente. |
| data.id | Deve essere assente | L’API assegna l’ID utente; la precompilazione viene rifiutata |
| data.attributes.email | Necessario | E-mail utente valida e univoca; i criteri di identità e gli utenti esistenti possono causare collisioni. Invia sempre: un&#39;e-mail vuota viene rifiutata con &quot;L&#39;e-mail dell&#39;utente non è valida&quot;. |
| data.attributes.name | Necessario | Nome visualizzato utente |
| data.attributes.userType | Obbligatorio; **INTERNAL** (maiuscolo) | EXTERNAL è stato rifiutato. Anche un valore in un&#39;altra lettera maiuscola, ad esempio `Internal`, viene rifiutato con HTTP 400 e il messaggio &quot;UserType dovrebbe essere solo INTERNAL&quot;. Le risposte restituiscono `Internal` |
| data.attributes.state | Ometti per l&#39;impostazione predefinita ACTIVE o fornisci ACTIVE | I nuovi utenti sono limitati ad ACTIVE da questa API |
| Profilo/campi/metadati e relazione di gestione supportati | Dipendente da account/flusso di lavoro | Sono ancora validi altri campi attivi obbligatori, la policy degli identificatori, la validità del manager e la proprietà da parte del sistema responsabile di questi dettagli |

Il riferimento API di base pubblicato chiama tre attributi obbligatori: email, name, userType. Non descrivi questo minimo come una garanzia che ogni account accetterà un utente senza i campi attivi richiesti, l’identificatore univoco o la policy di connessione. Il flusso di lavoro di onboarding/registrazione/e-mail di benvenuto dell’interfaccia utente non è identico alla convalida di base dell’API; il solo successo della creazione non è la prova del completamento dell’autenticazione della persona, della verifica e-mail o di tutti i passaggi di registrazione.

**Operazione riuscita:** l&#39;API restituisce una risorsa utente (normalmente HTTP 200 in questo caso, non una 201 universale presunta). Mantenere l’ID restituito. Non presumere che una richiesta assegni automaticamente ruoli di amministratore arbitrari o iscriva l&#39;utente al contenuto.

**Problemi comuni:** valori obbligatori mancanti, e-mail non valida, e-mail esistente o ID univoco, `EXTERNAL` anziché `INTERNAL`, ID fornito dal chiamante o valori di profilo non supportati. Un messaggio e-mail duplicato, un ID univoco duplicato o caratteri non validi nei campi attivi restituiscono tutti HTTP 400 `ERROR_GENERIC` con lo stesso messaggio: &quot;ID e-mail o UUID già esistente o caratteri non validi nei campi attivi&quot;. Controllare quindi tutte queste cause. Chiedi all’Amministratore di confermare il profilo desiderato e i campi obbligatori. I conflitti di identità restituiscono HTTP 400 e non HTTP 409.

**Riprova sicurezza:** questa non è una richiesta di creazione o aggiornamento documentata che può essere ripetuta in modo sicuro. I ruoli vengono allegati in un secondo passaggio dopo la creazione dell&#39;utente, pertanto una richiesta che non riesce in ritardo può lasciare un utente che esiste senza i ruoli desiderati. Dopo un timeout o un errore tardivo, stabilire se l&#39;utente esiste già tramite un flusso di lavoro di ricerca/esportazione supportato autorizzato prima di eseguire un&#39;altra creazione. Non utilizzare l&#39;endpoint di individuazione account in sostituzione dell&#39;autorizzazione utente o completare la logica di risoluzione duplicata.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedi all’Amministratore di selezionare Utenti > E-mail interna esistente/ID univoco, campi attivi obbligatori e proprietario del profilo.
3. Non è necessario modificare il contenuto dell’Autore. Confermare se l&#39;utente è già stato creato prima di riprovare.

### Esempi

#### Creazione di un utente di test interno

**Prima del test:** Seleziona **Amministratore** e autorizza con `admin:write`. Sostituisci l’e-mail di esempio con un indirizzo e-mail univoco controllato. Se **Amministratore > Utenti** richiede campi attivi, un identificatore univoco o un manager, utilizza i valori dell&#39;account. Non aggiungere un ID utente al corpo.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Corpo della richiesta di esempio (JSON)**

```json
{
  "data": {
    "type": "user",
    "attributes": {
      "email": "jordan.lee@example.com",
      "name": "Jordan Lee",
      "userType": "INTERNAL"
    }
  }
}
```

**Controllare il risultato:** Controllare la risposta per il nuovo ID utente. Usalo per i test successivi.

## Punto finale 5

**GET /users/{email}/accounts**

Scopri gli account ALM associati a un indirizzo e-mail. Si tratta dell&#39;individuazione dei metadati per la selezione dell&#39;account, non di un accesso utente, di un&#39;operazione di creazione di un account o di una ricerca amministrativa dell&#39;utente.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Nessun ambito specifico del ruolo (il riferimento API indica che non è richiesto alcun controllo di autenticazione) | 15 rpm |
| Amministrazione | Nessun ambito specifico del ruolo (il riferimento API indica che non è richiesto alcun controllo di autenticazione) | Non pubblicato |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `email` | percorso/stringa | Necessario | Entrambi | E-mail dell’utente per il quale vengono richiesti gli account |
| `onlyActive` | query / booleano | Facoltativo; `true` | Entrambi | Solo account attivi |
| `socialEnabledAccounts` | query / booleano | Facoltativo; `false` | Entrambi | Account abilitati per i social |

### Autenticazione e limiti di privacy

Il riferimento API indica che questa operazione non richiede un controllo di autenticazione e non dichiara alcun ambito. Tuttavia, è possibile applicare controlli gateway e di rete personalizzati e utilizzare la ricerca dell&#39;account solo come parte del flusso di lavoro supportato per la selezione dell&#39;account dell&#39;applicazione. L&#39;esempio seguente viene inviato senza un&#39;intestazione Authorization; aggiungerne una solo se il gateway lo richiede. Un&#39;associazione di account restituita non è un accesso o un&#39;autorizzazione a leggere il profilo di quella persona. Protect: ricerca dall&#39;enumerazione e-mail.

Codifica l&#39;e-mail come un segmento di percorso: codifica `+` come `%2B` e `@` come `%40` e mantieni altri caratteri validi. `onlyActive` ha valore true come valore predefinito; `socialEnabledAccounts` ha valore false come valore predefinito. I filtri selezionano le associazioni/funzionalità dell’account restituito, non se l’indirizzo e-mail ha autorizzato la divulgazione dei dati.

**Operazione riuscita:** un elenco di risorse dell&#39;account. Una persona può avere più associazioni; non selezionare il primo account o assumere lo stesso ID utente in tutti gli account. Ristabilisci il contesto dell’utente o dell’account autenticato dopo la selezione tramite il flusso di accesso/OAuth supportato.

**Errori/avvertenze:** e-mail con formato non valido o codificato in modo non corretto, valori di richiesta non supportati, restrizioni del gateway, backend non disponibile e risultati di associazioni vuote. Non presumere una garanzia di 404 o di esistenza tramite e-mail. Protect utilizza l’enumerazione account/e-mail, evita di registrare URL contenenti e-mail inutilmente e divulga solo le informazioni minime per la selezione dell’account.

Completa il flusso di accesso supportato prima di richiedere informazioni specifiche per l’utente.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedi all’Amministratore di confermare l’associazione all’account e l’indirizzo e-mail previsti e di utilizzare il flusso di lavoro di selezione/accesso dell’account supportato.
3. Non è necessario modificare l’Autore. Un&#39;associazione account non stabilisce un utente connesso.

### Esempi

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/jordan.lee%2Btraining%40example.com/accounts?onlyActive=true&socialEnabledAccounts=false
Accept: application/vnd.api+json;charset=UTF-8
```

## Punto finale 6

**DELETE /users/{id}**

Eliminare l&#39;utente ALM identificato tramite l&#39;operazione del ciclo di vita amministrativo. Consideralo come una modifica distruttiva dell&#39;account e dell&#39;utente con implicazioni a valle su iscrizione, reporting e identità.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Non supportato | Non applicabile |
| Amministrazione | amministratore:write | Non pubblicato |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `id` | percorso/stringa | Necessario | Amministrazione | ID dell’utente da eliminare, soggetto alle autorizzazioni |

### Comportamento e salvaguardie

- Imposta come destinazione l&#39;ID restituito da ALM nell&#39;account corretto; non mappare un&#39;e-mail a un ID cross-account memorizzato arbitrariamente nella cache.
- Nessun corpo JSON o flag di eliminazione/modalità pubblicato qui.
- L&#39;eliminazione di un utente ha restituito **HTTP 204 Nessun contenuto**. Accetta lo stato di operazione completata senza tentare di analizzare un corpo vuoto come JSON.
- L’eliminazione è un’eliminazione temporanea. Un utente eliminato non può più essere aggiornato o iscritto tramite l’API.
- Questo endpoint **non è una rimozione irreversibile documentata della privacy**, non è un&#39;eliminazione dell&#39;Adobe ID della persona e non prova che tutti i dati di apprendimento/reporting cronologici scompaiono. La rimozione è un passaggio amministrativo separato; utilizza il flusso di lavoro di conservazione ed eliminazione supportato, ove necessario.
- Coordina con il proprietario dell’identità a monte/HR/connettore, in modo che una sincronizzazione successiva non ricrei o alteri in modo imprevisto l’utente dell’account eliminato. Confermare i requisiti di conservazione e di audit prima dell&#39;esecuzione.

**Problemi comuni:** autorizzazioni non corrette, criteri dell&#39;account che impediscono l&#39;azione, un utente con il ruolo Manager (rifiutato con `INCORRECT_FIELD_VALUE` &quot;Impossibile eliminare Manager&quot;) o un utente sconosciuto (HTTP 400 &quot;Impossibile trovare l&#39;utente&quot;). Gli ultimi due non sono temporanei, quindi non riprovarli invariati. Se il risultato di una richiesta è incerto, chiedi all’Amministratore di controllare lo stato corrente dell’utente prima di riprovare. Utilizza il processo di conservazione/eliminazione amministrativa supportato per i requisiti di cancellazione permanente.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedi all’Amministratore di confermare la persona corretta in Utenti e di coordinare la rimozione prevista con qualsiasi sistema di identità connesso.
3. Non è necessario modificare il contenuto dell’Autore. L&#39;eliminazione dell&#39;utente è separata dall&#39;eliminazione irreversibile.

### Esempi

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/48213
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Punto finale 7

**GET /users/{id}**

Leggere un utente specifico in base all&#39;ID. Nonostante il riepilogo generico che fa riferimento all&#39;&quot;utente corrente&quot;, il percorso identifica una destinazione esplicita; GET /user è l&#39;operazione non ambigua di profilo automatico.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Allievo:read | 15 rpm |
| Amministrazione | amministratore:read | 500 rph |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `include` | query / stringa | Facoltativo | Entrambi | Risorse correlate da restituire con l&#39;utente, ad esempio `manager` e `account` |
| `id` | percorso/stringa | Necessario | Entrambi | ID dell&#39;utente di cui vengono richiesti i dati, soggetto ad autorizzazioni |

### Ruolo e visibilità dei campi

Le letture dell&#39;amministratore funzionano nell&#39;account autorizzato. Le letture degli Allievi da parte di un altro utente sono vincolate dalle regole di individuazione utente/visibilità dei peer, inclusi autore/istruttore pertinente, popolazione interna/esterna e logica del profilo di iscrizione. Un ID noto non consente l’accesso.

Quando un ruolo non amministratore legge il profilo di un altro utente, questi campi vengono rimossi: `email`, `userUniqueId`, `timeZoneCode`, `uiLocale`, `contentLocale`, `userType`, `roles`, `fields`, `metadata`, `profile`, `lastLoginDate` e `manager`. La relazione `account` non è stata rimossa. Lo stesso modello utente esteso viene visualizzato in entrambe le visualizzazioni ruolo del riferimento API, quindi non si supponga che questi campi siano presenti solo perché la risorsa utente stessa è visibile.

**Operazione riuscita:** una risorsa utente in dati e risorse incluse consentite. **Errori/avvertenze:** account/area geografica non corretto, utente non disponibile o invisibile, include non valido, ambito non supportato e dati correlati parzialmente non disponibili. Le risorse mancanti/invisibili possono essere segnalate con HTTP 400 anziché con un 404 uniforme; utilizzare il corpo e lo stato dell&#39;errore effettivo.

Non utilizzare i campi include o selezionati per ignorare la privacy dei colleghi. Le chiavi della cache devono includere il contesto autenticato, non solo l&#39;ID utente di destinazione.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedi all’Amministratore di confermare il profilo di destinazione e la visibilità prevista. Le letture di un collega da parte dell’Allievo possono omettere i campi personali.
3. Normalmente non è necessario modificare il contenuto dell’Autore; utilizza le informazioni di profilo consentite.

### Esempi

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager,account
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Punto finale 8

**PATCH /users/{id}**

Modifica un utente esistente con autorizzazioni di campo specifiche per il ruolo. Il payload è una risorsa utente JSON:API-style, non un oggetto flat e non una matrice dell&#39;operazione Patch JSON.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Allievo:write | 10 rpm |
| Amministrazione | amministratore:write | Non pubblicato |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `id` | percorso/stringa | Necessario | Entrambi | ID dell&#39;utente da modificare, soggetto alle autorizzazioni |

### Payload richiesto e controlli di identità

| Campo | Regola |
| --- | --- |
| data.type | utente |
| data.id | Obbligatorio; deve essere uguale all&#39;ID del percorso |
| data.attributes | Solo le modifiche supportate previste |
| attributes.email, quando non vuoto | Deve superare la convalida dell’e-mail; la modificabilità dell’Allievo è ancora limitata |
| relations.manager, se autorizzato/supportato | Un identificatore di risorsa utente, non un nome visualizzato del manager |

**`state`non è mai applicato da questa operazione.** Un valore `state` nel corpo viene ignorato per entrambi i ruoli, pertanto PATCH non può attivare, sospendere o disattivare un utente. L&#39;unica protezione è che un utente eliminato non può essere aggiornato (HTTP 400 `OBJECT_DOESNT_EXIST` &quot;L&#39;utente eliminato non può essere aggiornato.&quot;). Non utilizzare PATCH per le modifiche del ciclo di vita.

### Confronto tra i campi modificabili dall’Allievo e dall’Amministratore

Admin PATCH **non è un superset** di Allievo PATCH. Ogni ruolo può modificare un diverso set di campi.

| Contesto | Comportamento |
| --- | --- |
| L’ID del percorso dell’Allievo non è autonomo | Rifiutato con HTTP 401 `UNAUTHORIZED_ACCESS`, &quot;L&#39;utente connesso non corrisponde all&#39;utente richiesto&quot; |
| Preferenze di base degli Allievi | Gli Allievi possono aggiornare bio, uiLocale, contentLocale, timeZoneCode, enrollOnClick e preferredResolution sui propri profili |
| Campi Allievo/metadati | Condizionale al comportamento di aggiornamento automatico supportato dall’account; può essere elaborato in modo asincrono. Non promettere che ogni campo attivo sia modificabile dagli Allievi |
| Nome/e-mail/ruoli/manager/stato dell’Allievo e altri campi di lettura | L’esempio più ampio nel riferimento API non è un elenco di campi approvato; non promettere che questi siano modificabili tramite Learner PATCH |
| Amministrazione | Può impostare **nome**, **e-mail**, **profilo**, **risoluzione preferita**, **enrollOnClick**, **userUniqueId** (ignorato in modalità invisibile quando la funzione ID univoco è disattivata), **campi** (solo campi abilitati per l’account, altrimenti `INCORRECT_FIELD_VALUE`; i valori vengono uniti da campo), **metadati** (sostituisce l’intera mappa), **manager** (il manager deve esistere, non deve esistere eliminato e non deve essere l&#39;utente; non può essere modificato per gli utenti registrati autonomamente, esterni o principali) e **ruoli** (vedere il paragrafo seguente). Admin PATCH ignora bio, uiLocale, contentLocale, timeZoneCode, avatarUrl, userType e state e un attributo ignorato non causa un errore |

**Ruoli in una richiesta.** Utilizzare i nomi di ruolo `Admin`, `Author` e `Integration Admin` (la lettera non è significativa). Le etichette `Administrator` e `Integration Administrator` visualizzate nelle risposte non sono accettate in una richiesta: restituiscono HTTP 400 con il titolo `Incorrect field value` e il messaggio &quot;Alcuni ruoli non esistono e non possono essere impostati&quot;. Un elenco `roles` non vuoto **sostituisce** il set di questi tre ruoli, pertanto viene rimosso un ruolo che l&#39;utente detiene e che si esclude dall&#39;elenco. L&#39;invio di `Learner` non ha alcun effetto. L&#39;aggiunta di `Manager` restituisce HTTP 400 con il messaggio &quot;Impossibile aggiungere il ruolo Manager dal campo dei ruoli&quot;. Impossibile aggiungere `Instructor` tramite questo campo. L’Amministratore può essere concesso o revocato solo per utenti interni. Leggi sempre prima i ruoli correnti dell&#39;utente e invia l&#39;elenco completo che desideri mantenere.

Se si esce da un campo o si imposta il campo su `null`, il campo non viene necessariamente cancellato. Dopo aver aggiornato una preferenza o un campo attivo, leggi di nuovo il profilo per confermare il nuovo valore. La visualizzazione delle modifiche ai campi attivi può richiedere del tempo.

**Operazione riuscita:** una risorsa utente. Verificare i valori scrivibili previsti tramite un read-back autorizzato in modo appropriato. **Errori:** corpo/dati/ID mancante, ID corpo/percorso non corrispondente, e-mail/tipi/relazioni non validi, identità dell’Allievo errata, collisioni o campi attivi non validi, ambito insufficiente, convalida a monte o ricaricamento della risposta non riuscito dopo la modifica. Se il ricaricamento non riesce dopo una scrittura, rileggi l&#39;utente invece di inviare ciecamente una modifica dell&#39;identità. Un indirizzo e-mail o un ID univoco duplicato o caratteri non validi in un campo attivo restituiscono HTTP 400 `ERROR_GENERIC` con il messaggio &quot;ID e-mail o UUID già esistente o caratteri non validi nei campi attivi&quot;.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedere all’amministratore di selezionare Modifica profilo, stato account, campi obbligatori e sistema che gestisce i valori.
3. Non è necessario modificare l’Autore. Confermare il risultato dell&#39;aggiornamento prima di riprodurre una modifica del profilo.

### Esempi

#### Aggiornamento del profilo Allievo di prova

**Prima di provare:** Seleziona **Allievo** e autorizza con `learner:write`. Esegui `GET /user` con accesso in lettura da parte dell’Allievo per lo stesso Allievo che ha effettuato l’accesso. Sostituisci `48213` nel percorso e `data.id` con l&#39;ID di quella chiamata.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Corpo della richiesta di esempio (JSON)**

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "bio": "Learning Manager test profile"
    }
  }
}
```

**Controllare il risultato:** Leggere nuovamente il profilo dell’Allievo per confermare la biografia.

#### Aggiornare un campo definito dall&#39;account in un utente di prova

**Prima del test:** Seleziona **Amministratore** e autorizza con `admin:write`. Utilizzare un utente di prova. Chiedere all&#39;amministratore quali campi attivi sono abilitati in **Amministratore > Utenti** e quali valori accettano. Sostituire `48213` in entrambe le posizioni con l&#39;ID dell&#39;utente di test e sostituire `<enabledFieldName>` e `<value>` con un nome di campo abilitato e un valore consentito. Un campo non abilitato per l&#39;account restituisce `INCORRECT_FIELD_VALUE`.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Corpo della richiesta di esempio (JSON)**

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "fields": {
        "<enabledFieldName>": "<value>"
      }
    }
  }
}
```

**Controllare il risultato:** Leggere nuovamente l&#39;utente con `GET /users/{id}` per confermare il valore del campo. La visualizzazione delle modifiche apportate ai campi attivi può richiedere del tempo.

## Punto finale 9

**GET /users/{id}/enrollments**

Elencare le iscrizioni di un utente specificato all’istanza dell’oggetto di apprendimento utilizzando una lettura amministrativa. Un token Allievo non può utilizzare questo endpoint anche se l’ID percorso è il proprio.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Non supportato | Non applicabile |
| Amministrazione | amministratore:read | 500 rph |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `include` | query / stringa | Facoltativo | Amministrazione | Risorse correlate da restituire con ogni iscrizione, ad esempio `learningObject` e `loInstance` |
| `id` | percorso/stringa | Necessario | Amministrazione | ID dell’utente di cui si richiedono le iscrizioni, soggetto ad autorizzazioni |
| `page[cursor]` | query / stringa | Facoltativo | Amministrazione | Cursore restituito dalla pagina precedente |
| `page[limit]` | query / numero intero | Facoltativo; `10` | Amministrazione | Numero massimo di record da visualizzare per pagina. Il riferimento API indica un massimo di 10; se non si utilizza `include`, è possibile accettare fino a 100 |
| `filter.loTypes` | query / matrice | Facoltativo; `"course"` | Amministrazione | Filtro basato sul tipo di oggetto di apprendimento. Consentito: `course`, `learningProgram`, `jobAid`, `certification` |
| `filter.states` | query / stringa | Facoltativo | Amministrazione | Seleziona Attivo per ottenere solo le iscrizioni attive. Consentito: `active` |
| `sort` | query / stringa | Facoltativo; `"dateEnrolled"` | Amministrazione | Tipo di ordinamento da applicare ai risultati. Consentito: `dateEnrolled`, `-dateEnrolled` |

### Filtri e semantica dei risultati

- filter.loTypes imposta come impostazione predefinita **corso**, non tutti i tipi di apprendimento a cui è iscritto. Richiedi corso,programma di apprendimento,certificazione,risorsa formativa esplicitamente quando questo è l’ambito di reporting previsto.
- Il valore filter.states pubblicato è **attivo**. Non è un filtro generale che accetta ogni stato di risposta dell’iscrizione, ad esempio COMPLETATO o AVVIATO. Limita solo le iscrizioni ai corsi.
- l&#39;ordinamento supporta dateEnrolled e -dateEnrolled; il valore predefinito è crescente. Questo è diverso dall’ordinamento badge/skill achievements-date.
- La continuazione del cursore deve mantenere lo stesso utente, i tipi di LO, i filtri, l’inclusione e l’ordinamento. Non è un feed di iscrizione incrementale durevole.
- learningObject e loInstance sono utili include per le etichette dei report/il contesto dell&#39;istanza. La risorsa di iscrizione può esporre l&#39;avanzamento e il collegamento di livello. Ciò non autorizza scritture arbitrarie in tali campi.

**Elementi esclusi dall&#39;elenco per impostazione predefinita.** L’elenco mostra le iscrizioni dirette di un utente. Non include i corsi seguiti dall’utente solo nell’ambito di un programma di apprendimento o di un’iscrizione a una certificazione, né i programmi di apprendimento nidificati all’interno di un altro programma di apprendimento. Le iscrizioni aggiuntive di un utente in altre istanze dello stesso corso (creato con `allowMultiEnrollment=true`) non fanno parte di questo elenco predefinito. Mantieni gli ID di iscrizione restituiti quando li crei e leggi ciascuno con ID (vedi Iscrizioni multiple in un corso nell’endpoint 10). Le righe delle risorse formative vengono generate dall’API: mostrano sempre Completato, avanzamento 100% e superato. La registrazione `state` può anche essere `OTHER` per uno stato senza valore elencato.

**Operazione riuscita:** matrice learningObjectInstanceEnrollment, risorse incluse facoltative e metadati/collegamenti di continuazione. Non comprimere le iscrizioni a più istanze in un&#39;unica riga solo per ID LO. **Errori:** ambito Allievo, utente di destinazione non disponibile, valori consentiti/pagina/inclusione non validi, account errato ed errori di caricamento/visibilità. Un set vuoto che ha esito positivo non dimostra che l’utente non ha una cronologia di apprendimento al di fuori dell’ambito di tipo/stato richiesto.

Utilizzare solo i parametri pubblicati in questa guida, a meno che non siano supportati separatamente.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedi all’Amministratore di confermare l’Allievo e il corso o l’istanza del programma di apprendimento previsti, nonché all’Autore di confermare la disponibilità di contenuti/istanze.
3. Verifica i tipi di oggetti di apprendimento richiesti; il corso è l’impostazione predefinita.

### Esempi

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course,learningProgram,certification,jobAid&page[limit]=10&sort=-dateEnrolled&include=learningObject,loInstance
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Endpoint 10

**POST /users/{id}/enrollments**

Iscrizione amministrativa dell’utente di destinazione in un’istanza LO. Questa operazione non è il flusso di lavoro di iscrizione autonoma degli Allievi documentato separatamente.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Non supportato | Non applicabile |
| Amministrazione | amministratore:write | Non pubblicato |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `id` | percorso/stringa | Necessario | Amministrazione | ID dell’utente a cui iscriversi, soggetto alle autorizzazioni |
| `loId` | query / stringa | Necessario | Amministrazione | ID dell’oggetto di apprendimento soggetto alle autorizzazioni |
| `loInstanceId` | query / stringa | Necessario | Amministrazione | ID dell’istanza dell’oggetto di apprendimento |
| `allowMultiEnrollment` | query / booleano | Necessario | Amministrazione | Se è consentita un’iscrizione aggiuntiva in caso di applicazione di un’iscrizione multipla. Impostazione predefinita: false. Invia esplicitamente |

### Forma richiesta obbligatoria

| Input | Regola |
| --- | --- |
| ID percorso | ID utente ALM di destinazione |
| Query loId | ID LO pubblico richiesto |
| Query loInstanceId | Istanza richiesta appartenente all&#39;LO |
| Query allowMultiEnrollment | Pubblicato come richiesto con impostazione predefinita false; invialo esplicitamente. Si applica ai corsi e non ignora i criteri dell’account |
| Corpo della richiesta | Nessun corpo JSON pubblicato |

L’API verifica che l’LO e l’istanza corrispondano prima dell’invio per corso/programma di apprendimento/certificazione/tipo di risorsa formativa. Utilizza gli ID restituiti dalle letture di contenuto/istanza, non un ID modulo vuoto o un’istanza predefinita ipotizzata. La gestione delle iscrizioni multiple è specifica del corso nell’API; non presumere che l’impostazione allowMultiEnrollment bypassi la policy o si applichi in modo identico a ogni tipo di LO.

### Dipendenze e risultati

Prima di assegnare il corso, conferma l’Allievo, il contenuto e l’istanza selezionata. Le regole account, le postazioni, le date, le approvazioni, i prerequisiti e l’accesso a pagamento possono influire sul risultato. Leggi lo stato di iscrizione restituito e segui il flusso di lavoro dell’amministratore supportato per l’assegnazione prevista. Impossibile registrare un utente eliminato.

**Operazione riuscita:** risorsa di registrazione per l&#39;utente o l&#39;istanza di destinazione. Il riferimento API pubblico elenca 200; non si suppone che tutte le operazioni di creazione restituiscano 201. Per un corso con un’iscrizione già valida, l’API può restituire l’iscrizione esistente anche quando il passaggio di iscrizione segnala un errore, quindi 200 non è la prova che è stata creata una nuova iscrizione durante questa richiesta.

**Errori:** associazione LO/istanza non valida, campi di query mancanti, utente/istanza/LO non disponibile, ruolo non supportato ed errori dei criteri di registrazione. Il servizio è in grado di mappare le condizioni di iscrizione, scadenza e postazione in errori dell&#39;applicazione; controllare la diagnostica effettiva invece di inventare uno stato universale per ogni errore.

**Riprovare la protezione:** controllare l&#39;esatta registrazione di utenti/LO/istanze dopo un timeout. Non abilitare accidentalmente l&#39;iscrizione multipla o creare assegnazioni ripetute tramite un ciclo di tentativi non limitato.

### Più iscrizioni a un corso

Un corso può consentire a un Allievo di mantenere più di un’iscrizione: **iscrizione primaria** e **iscrizioni aggiuntive** in altre istanze dello stesso corso. Questo vale solo per i corsi. L’iscrizione multipla deve essere abilitata per l’account e per il corso. La guida per sviluppatori di oggetti di apprendimento descrive le regole in modo più dettagliato.

Un’iscrizione aggiuntiva viene creata solo quando tutte queste condizioni sono vere:

1. L’Allievo ha già un’iscrizione primaria attiva in un’altra istanza del corso.
2. Il corso consente l’iscrizione multipla.
3. La richiesta invia `allowMultiEnrollment=true`. Con `false` predefinito la richiesta è stata rifiutata.
4. L’Allievo non ha ancora effettuato l’iscrizione all’istanza richiesta.
5. La nuova iscrizione sarebbe stata attiva immediatamente. Viene rifiutata una richiesta che inserirebbe l’Allievo in lista d’attesa o in stato di approvazione.

| Iscrizioni dell’Allievo al corso | `allowMultiEnrollment` | Risultato |
| --- | --- | --- |
| Nessuno | Qualsiasi | L’iscrizione viene creata come iscrizione principale. |
| Un&#39;iscrizione nell&#39;istanza richiesta, in qualsiasi stato | Qualsiasi | Risposta corretta con l&#39;iscrizione esistente. Non viene creato nulla |
| Iscrizione primaria attiva in un’altra istanza e il corso consente l’iscrizione multipla | `true` | Viene creata un’iscrizione aggiuntiva |
| Iscrizione primaria in un’altra istanza e il corso consente l’iscrizione multipla | `false` | HTTP 400, `errorId` `ERROR_LEARNER_ALREADY_ENROLLED` |
| Iscrizione primaria in un’altra istanza e il corso non consente l’iscrizione multipla | Qualsiasi | HTTP 400, `errorId` `ERROR_CRS_DOESNT_SUPPORT_ME` |
| Iscrizione primaria in un’altra istanza non attiva e il corso consente l’iscrizione multipla | `true` | HTTP 400, `errorId` `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE` |

Per questi errori vengono utilizzati il titolo `Creation failed. Check inputs.`, `errorId` visualizzato e un messaggio in `source.info`: `Course doesn't support Multi enrollments` per `ERROR_CRS_DOESNT_SUPPORT_ME`, `Learner is already enrolled into this instance` per `ERROR_LEARNER_ALREADY_ENROLLED` e `Learner is already enrolled into another instance` per `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE`. Una richiesta che non è in grado di creare un&#39;iscrizione aggiuntiva perché non sarebbe attiva restituisce immediatamente lo stesso titolo con il messaggio `Given (Course, Learning Path OR Certification) is not available for enrollment.` e nessun `errorId`.

**Lettura e rimozione di altre iscrizioni.** L&#39;elenco predefinito (endpoint 9) restituisce solo le iscrizioni primarie, quindi mantenere l&#39;ID di iscrizione restituito dalla richiesta di creazione e leggerlo con l&#39;endpoint 12. `DELETE` (Endpoint 11) utilizza l’istanza nell’ID di iscrizione. Se si rimuove un’iscrizione aggiuntiva, l’iscrizione principale resta in sede. La rimozione dell’iscrizione principale mentre sono presenti iscrizioni aggiuntive ne promuove una al livello principale, quindi elenca nuovamente le iscrizioni dell’Allievo e sostituisci gli ID archiviati.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedi all’Amministratore di controllare l’iscrizione dell’Allievo, le postazioni dell’istanza, le scadenze e qualsiasi flusso di lavoro di approvazione.
3. Richiedere all&#39;Autore di verificare la pubblicazione, il tipo di iscrizione, i prerequisiti e l&#39;istanza desiderata.

### Esempi

#### Iscrizione di un Allievo di prova in un’istanza del corso

**Prima del test:** Seleziona **Amministratore** e autorizza con `admin:write`. Ottieni l’ID dell’Allievo di prova e l’ID del corso dallo stesso account. Leggere il corso con `include=instances` e utilizzare un ID istanza restituito per tale corso. Chiedi all’Amministratore o all’Autore di confermare che l’istanza accetta l’iscrizione e che l’Allievo può essere assegnato. Mantieni `allowMultiEnrollment=false` per una registrazione iniziale.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?loId=course:77341&loInstanceId=course:77341_81401&allowMultiEnrollment=false
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Corpo della richiesta:** Nessuno. Immetti il percorso e i valori della query nei campi corrispondenti del riferimento API.

**Controllare il risultato:** Controllare la registrazione e l&#39;istanza restituite. Utilizzare l&#39;ID di registrazione della risposta, non un ID assemblato dall&#39;esempio.

## Punto finale 11

**DELETE /users/{id}/enrollments/{enrollmentId}**

Annullare l&#39;iscrizione dell&#39;utente di destinazione dall&#39;iscrizione specificata. Non elimina l’utente o l’oggetto di apprendimento.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Non supportato | Non applicabile |
| Amministrazione | amministratore:write | Non pubblicato |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `id` | percorso/stringa | Necessario | Amministrazione | ID dell’utente di cui viene rimossa l’iscrizione, soggetto ad autorizzazioni |
| `enrollmentId` | percorso/stringa | Necessario | Amministrazione | ID di registrazione da rimuovere |

### Regole sulla proprietà e sul tipo di LO

L’ID utente del percorso deve corrispondere all’utente associato all’identificatore di iscrizione. Una registrazione valida da parte di un altro utente non viene accettata solo perché il chiamante è un amministratore; l’API restituisce USER\_MISMATCH. Mantiene l&#39;ID di registrazione restituito da ALM e convalida la destinazione dell&#39;applicazione prima dell&#39;eliminazione.

L’API supporta l’annullamento dell’iscrizione a corsi, programmi di apprendimento e certificazioni. **L&#39;annullamento della registrazione delle risorse formative è esplicitamente rifiutato come BAD\_REQUEST**, nonostante jobAid sia un tipo supportato in alcuni percorsi di lettura/creazione delle iscrizioni. Non descrivere ogni tipo di iscrizione come eliminabile simmetricamente.

**Operazione riuscita:** l&#39;API restituisce un corpo della risposta vuoto (elenchi di riferimenti pubblici 200). Non richiedere un oggetto dati JSON o presupporre che questa operazione condivida lo stato 204 esplicito di DELETE /users/{id}.

Conferma l’account, l’Allievo e l’iscrizione esatta prima di annullare l’iscrizione. Utilizza un corso, un programma di apprendimento o un obiettivo di certificazione supportato; l’annullamento dell’iscrizione come risorsa formativa non è supportato in questa posizione. L’annullamento dell’iscrizione non garantisce la rimozione di tutta la cronologia di apprendimento. Dopo un timeout ambiguo, controllare lo stato corrente dell&#39;iscrizione tramite una lettura amministrativa autorizzata prima di ripetere l&#39;operazione. Se il record è già assente/non disponibile, classificare il risultato deliberatamente anziché riprovare continuamente.

**Più di un&#39;iscrizione al corso.** L’istanza nell’ID di iscrizione seleziona gli elementi rimossi. La rimozione di un&#39;iscrizione aggiuntiva lascia in sede l&#39;iscrizione principale e le altre iscrizioni aggiuntive. La rimozione dell’iscrizione principale in presenza di altre iscrizioni promuove l’iscrizione di uno di essi al livello principale; elenca nuovamente le iscrizioni dell’Allievo e sostituisce gli ID memorizzati. Vedere l&#39;endpoint 10.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedi all’Amministratore di confermare l’esatta iscrizione degli allievi e l’azione di annullamento dell’iscrizione consentita.
3. Non modificare il contenuto per risolvere un problema relativo a un ID di iscrizione errato o a un&#39;eliminazione della risorsa formativa non supportata.

### Esempi

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_81401_48213
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Punto finale 12

**GET /users/{id}/enrollments/{enrollmentId}**

Leggi l&#39;iscrizione di un utente di destinazione specifico nel contesto amministrativo. Non si tratta di una lettura del profilo utente o di una richiesta per tutte le istanze di un corso.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Non supportato | Non applicabile |
| Amministrazione | amministratore:read | 500 rph |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `include` | query / stringa | Facoltativo | Amministrazione | Risorse correlate da restituire con la registrazione, ad esempio `learningObject` e `loInstance` |
| `id` | percorso/stringa | Necessario | Amministrazione | ID dell’utente di cui viene richiesta l’iscrizione, soggetto ad autorizzazioni |
| `enrollmentId` | percorso/stringa | Necessario | Amministrazione | ID di registrazione per cui vengono richieste le informazioni |

### Interpretazione e controlli

Utilizza un ID di registrazione restituito per l’utente di destinazione. Sono applicabili i controlli di proprietà/account; un errore è dovuto a una mancata corrispondenza di utente/iscrizione e non a una ricerca dell’iscrizione in un altro utente. Includi learningObject e loInstance quando il consumatore ha bisogno del titolo del corso e dell’identità dell’istanza.

**Operazione riuscita:** una risorsa learningObjectInstanceEnrollment in dati, più dati correlati selezionati. stato, punteggio, progressPercent, date e campi superati/di livello possono essere dipendenti dal tipo o dal flusso di lavoro. lastAccessDate è la data di fine dell’accesso al contenuto per i corsi, non &quot;ultima visualizzazione&quot;.

**Errori:** contesto Allievo/Amministratore insufficiente, registrazione/utente non disponibile, proprietà non corrispondenti, identificatori non validi/non validi e include non valide/profonde. Non presumere che un record mancante restituisca sempre 404 o che tutti i campi contrassegnati come applicati siano non nulli.

Per più iscrizioni, leggi l’ID di iscrizione restituito specifico anziché sostituire un’iscrizione primaria memorizzata nella cache o derivare un ID da LO e numeri utente.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedi all’Amministratore di confermare che l’iscrizione appartenga all’Allievo di destinazione e all’istanza selezionata.
3. Chiedere all’Autore di verificare la disponibilità di contenuti/istanze solo quando l’errore identifica il contenuto.

### Esempi

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_81401_48213?include=learningObject,loInstance
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Punto finale 13

**PATCH /users/{id}/enrollments/{enrollmentId}**

Aggiorna la data di fine per l’accesso al contenuto della **iscrizione al corso**. Non si tratta di un’API generica per lo stato di iscrizione, il punteggio, l’avanzamento, il completamento o la modifica della scadenza.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Non supportato | Non applicabile |
| Amministrazione | amministratore:write | Non pubblicato |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `id` | percorso/stringa | Necessario | Amministrazione | ID dell’utente di cui si sta aggiornando la registrazione, soggetto ad autorizzazioni |
| `enrollmentId` | percorso/stringa | Necessario | Amministrazione | ID di registrazione da aggiornare |

### Payload e modifiche supportate

| Posizione | Requisito |
| --- | --- |
| dati | Oggetto JSON:API-style richiesto |
| data.type | learningObjectInstanceEnrollment |
| data.id | Obbligatorio; utilizza lo stesso ID di registrazione dell’URL |
| data.attributi.dataAccessoUltimo | Timestamp ISO 8601 richiesto non vuoto |
| Limite superiore | **2038-01-19T03:14:07.000Z**, inclusi |

L’API convalida la marca temporale e il limite superiore, controlla l’utente codificato dall’iscrizione all’URL di destinazione e aggiorna la data di accesso al contenuto del corso. Rifiuta gli aggiornamenti di **learningProgram, certification e jobAid**. Non stabilisce un’API generale per modificare progressPercent, state, score, dateCompleted, completionDeadline o altri campi leggibili.

Utilizza l’ID di iscrizione effettivo restituito da ALM e inserisci lo stesso ID nell’URL e nel corpo. Prima di modificare la data di accesso, controlla questa coppia nell’applicazione in modo che la richiesta sia indirizzata all’iscrizione prevista per gli Allievi.

L’API non richiede che la data sia futura. Verifica solo che il valore sia un timestamp ISO 8601 non vuoto che non superi il limite superiore, quindi applica le tue policy aziendali prima di ridurre o estendere l&#39;accesso.

**Operazione riuscita:** risorsa di registrazione ricaricata. **Errori tipici:** dati/ID/data mancanti, timestamp non valido, data superiore al massimo 2038, mancata corrispondenza percorso-utente, destinazione non corso, iscrizione non disponibile, ruolo errato o aggiornamento/ricaricamento non riuscito. Un timeout ambiguo richiede controlli dei risultati prima di un&#39;altra scrittura della finestra di accesso.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedere all’Amministratore di confermare l’iscrizione al corso e la data di fine approvata per l’accesso al contenuto.
3. Non è necessario modificare il contenuto dell’Autore per un timestamp non valido, un ID non corrispondente o un tipo di destinazione non supportato.

### Esempi

#### Aggiornare la data di fine dell’accesso di un’iscrizione a un corso

**Prima del test:** Seleziona **Amministratore** e autorizza con `admin:write`. Usa `GET /users/{id}/enrollments?filter.loTypes=course` con accesso in lettura da amministratore. Sostituire `48213` con l&#39;ID utente di test e utilizzare l&#39;ID di registrazione restituito sia nell&#39;URL che in `data.id`. Sostituisci la data con la data di fine dell&#39;accesso approvata in UTC, non oltre `2038-01-19T03:14:07.000Z`.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_81401_48213
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Corpo della richiesta di esempio (JSON)**

```json
{
  "data": {
    "id": "course:77341_81401_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "lastAccessDate": "2027-12-31T23:59:59.000Z"
    }
  }
}
```

**Controllare il risultato:** Leggere nuovamente la stessa registrazione e controllare `lastAccessDate`. Questo non modifica il completamento o l’avanzamento.

## Punto finale 14

**POST /users/{id}/userRedeemGamificationPoints**

Punti record da riscattare per l&#39;utente di destinazione tramite una scrittura amministrativa. Non è un endpoint per l&#39;assegnazione di punti guadagnati, l&#39;acquisto di una ricompensa o l&#39;impostazione diretta di ogni punto totale.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Non supportato | Non applicabile |
| Amministrazione | amministratore:write | Non pubblicato |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `id` | percorso/stringa | Necessario | Amministrazione | ID dell’utente i cui punti vengono riscattati, soggetto ad autorizzazioni |

### Payload JSON piatto

| Proprietà | Requisito | Interpretazione |
| --- | --- | --- |
| pointsToBeRedid | Valore numerico obbligatorio, non nullo | Punti richiesti per il rimborso |

Specificare un valore `pointsToBeRedeemed` positivo approvato dal flusso di lavoro di ricompensa. Controlla i record Allievo e premio prima del riscatto, gestisci eventuali saldi o errori delle policy restituiti da ALM e non utilizzare questa richiesta per impostare o reimpostare i punti totali dell&#39;utente.

Mantieni il giornale di registrazione autorizzazioni ricompense, evasione e conversione in un servizio attendibile. Un’azione dell’interfaccia utente attivata dall’Allievo non deve diventare un proxy admin-token non autenticato. Non ripetere mai in modo cieco un riscatto dopo un timeout: verifica se è stato applicato prima di emettere un&#39;altra richiesta.

**Operazione completata prevista:** non viene restituito alcun corpo della risorsa. Il riferimento ne elenca 200. Accetta una risposta vuota effettiva, quindi conferma il riscatto con una rilettura. **Errori:** ruolo Allievo, corpo/valore mancante/non valido, utente di destinazione non disponibile e convalida punti/account. L&#39;aggiornamento di un token Allievo non lo converte in Admin:write.

**Se un Allievo verificato riceve &quot;ID utente non trovato&quot;:** HTTP 400 con `OBJECT_DOESNT_EXIST` e `source.info` di &quot;ID utente non trovato&quot;. può verificarsi anche quando `GET /users/{id}` conferma un utente ATTIVO con `gamificationEnabled=true` e un numero sufficiente di punti disponibili. Acquisisci l&#39;errore esatto e impostalo come problema di servizio. Non considerare il messaggio come prova che l&#39;utente non esiste, modificare un ID già verificato come prima correzione o presentare l&#39;esempio seguente come un riscatto garantito. La causa precisa richiede un&#39;indagine da parte del supporto Adobe.

### Risoluzione di un errore di richiesta

1. **Utente verificato rifiutato con &quot;ID utente non trovato&quot;** (proprietario: sviluppatore): acquisire lo stato HTTP, il corpo/codice esatto della risposta, il metodo e il percorso della richiesta, l&#39;area dell&#39;account, l&#39;ora della richiesta e l&#39;identificatore della richiesta, se restituito. Redigi token al portatore e dati personali. Inoltrare questa prova prima di modificare un ID utente già verificato.
2. **Verifiche dell&#39;account ed escalation** (proprietario: amministratore): conferma lo stesso utente in Utenti e verifica l&#39;abilitazione della gamification, l&#39;ambito applicabile, l&#39;idoneità e i punti disponibili. Se le verifiche sono già state effettuate o se il rifiuto persiste, contatta l’assistenza Adobe come problema di servizio; non sostituire un altro Allievo per evitare semplicemente l’errore.
3. **Altri errori di richiesta** (proprietario: sviluppatore; amministratore di integrazione per le autorizzazioni): seguire [la risoluzione dei problemi](#troubleshoot-errors) e verificare il corpo, l&#39;endpoint, l&#39;area geografica e l&#39;autorizzazione `admin:write` prima di riprovare. L’Autore non può correggere le autorizzazioni dei token o questo rifiuto della ricerca dell’utente.
4. **Rilettura prima della riproduzione** (proprietario: sviluppatore e amministratore): leggi lo stesso utente e rivedi il giornale di registrazione premi/riscatti. Confronta i totali dei punti con i valori registrati prima della richiesta. Conferma se il rimborso è stato effettuato prima di inviarlo di nuovo.

### Esempi

#### Registrare un riscatto dei punti di test

**Prima del test:** Seleziona **Amministratore** e autorizza con `admin:write`. Sostituisci `48213` con un Allievo di prova idoneo dello stesso account. Leggi `GET /users/{id}` con accesso in lettura da parte dell&#39;amministratore e registra lo stato dell&#39;utente, l&#39;idoneità alla gamification e i totali dei punti. Chiedi all’Amministratore di confermare la configurazione del premio, l’ambito di gamification applicabile e un numero sufficiente di punti disponibili. Utilizza un numero intero positivo che l’Allievo è idoneo a riscattare. Una richiesta valida può ancora incontrare il rifiuto verificato dall&#39;utente descritto in precedenza.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/userRedeemGamificationPoints
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Corpo della richiesta di esempio (JSON)**

```json
{
  "pointsToBeRedeemed": 10
}
```

**Controllare il risultato:** Una risposta corretta può essere vuota. Leggere nuovamente `GET /users/{id}` con accesso in lettura da parte dell&#39;amministratore e confrontare `pointsEarned` e `pointsRedeemed` con i valori registrati. Conferma il giornale di registrazione premi/riscatti con l&#39;amministratore. Se si verifica il rifiuto da parte dell&#39;utente verificato, acquisiscilo e aumentalo di livello; non segnalare un riscatto completato o ripetere la richiesta senza verificarne il risultato.

## Punto finale 15

**GET /users/{userId}/learningObjects/{loId}/userBadges**

Leggi i distintivi guadagnati da un utente specificato tramite un oggetto di apprendimento. Si tratta di una lettura amministrativa, non di un’anteprima configurata del badge o di una scelta rapida da tastiera autonoma dell’Allievo.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Non supportato | Non applicabile |
| Amministrazione | amministratore:read | Non pubblicato |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `include` | query / stringa | Facoltativo | Amministrazione | Risorse correlate da restituire con ogni distintivo, ad esempio `badge`, `learner` e `model` |
| `page[limit]` | query / numero intero | Facoltativo; `10` | Amministrazione | Numero massimo di record da visualizzare per pagina. Il riferimento API indica un massimo di 10; se non si utilizza `include`, è possibile accettare fino a 100 |
| `page[cursor]` | query / stringa | Facoltativo | Amministrazione | Cursore restituito dalla pagina precedente |
| `sort` | query / stringa | Facoltativo; `"dateAchieved"` | Amministrazione | Tipo di ordinamento da applicare ai risultati. Consentito: `dateAchieved`, `-dateAchieved` |
| `userId` | percorso/stringa | Necessario | Amministrazione | ID dell’utente di cui vengono richiesti i badge |
| `loId` | percorso/stringa | Necessario | Amministrazione | ID dell’oggetto di apprendimento **con prefisso di tipo**, ad esempio `course:77341` (anche `learningProgram:<id>` e `certification:<id>`). Un ID senza prefisso o un ID `jobAid:` restituisce HTTP 400 |

### Dipendenze e risposta

Utilizza l’ID utente dell’account corretto e l’identificatore LO restituito dall’API dei contenuti, compreso il prefisso del tipo. L’utente di destinazione è stato convalidato: un utente non valido restituisce HTTP 400 &quot;userId non valido&quot; anziché un elemento riuscito vuoto.

**Operazione riuscita:** array di dati userBadge, facoltativamente con badge, Allievo e risorse modello collegate. **Quando l’utente non riceve alcun riconoscimento per l’oggetto di apprendimento, l’API restituisce HTTP 400 con il messaggio &quot;Nessun badge utente esiste per la combinazione di utente e oggetto di apprendimento specificata&quot;, non un elenco vuoto.** Lo stesso messaggio viene restituito per un ID `jobAid:` o bare, quindi controlla prima il formato dell&#39;ID. Non comprimere &quot;nessun riconoscimento&quot; in &quot;il corso non è stato completato&quot;, perché il completamento e la configurazione/il rilascio dei distintivi sono fatti separati.

Il ruolo di amministratore pubblica la paginazione del cursore, non la pagina\[offset]. Nessun filtro ID disponibile qui. Richiedi sort=-dateAchieved per il primo output più recente, se appropriato. Crea batch per un gruppo di utenti deliberatamente e accelera le richieste; in questa operazione non è presente alcuna chiamata di badge multiutente a livello di organizzazione.

**Errori/avvertenze:** token dell’Allievo (anche se stesso), utente non valido, identificatore di account/LO errato, valori di inclusione/ordinamento/pagina non validi, errori di caricamento delle risorse e utente senza riconoscimento per l’oggetto di apprendimento. Nessun distintivo non fornisce una nuova funzionalità API per il rilascio. Il formato JSON dell’asserzione non è un’esportazione di immagini/PDF eseguita i baking.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedi all’Amministratore di confermare l’Allievo e il distintivo nei distintivi e all’Autore di confermare l’istanza del corso e la configurazione del risultato corretti.
3. Conferma il completamento effettivo; un riconoscimento restituito non è uguale a un distintivo configurato.

### Esempi

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/learningObjects/course:77341/userBadges?include=badge,model&page[limit]=10&sort=-dateAchieved
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Punto finale 16

**POST /users/{userId}/moduleResetPost**

Ripristina/chiudi il tentativo di modulo del corso di un Allievo o esegui un ripristino del modulo amministrativo, in base al ruolo. Si tratta di una modifica dell&#39;avanzamento anche se la dichiarazione dell&#39;ambito pubblicata include ambiti di lettura.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | allievo:write, allievo:read | 20 rpm |
| Amministrazione | admin:read, admin:write | Non pubblicato |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `loId` | query / stringa | Necessario | Entrambi | ID LO per il quale è richiesto il ripristino del modulo |
| `loResourceId` | query / stringa | Necessario | Entrambi | ID loResource per il quale è richiesto il ripristino del modulo |
| `userId` | percorso/stringa | Necessario | Entrambi | ID utente per il quale è richiesto il ripristino del modulo nell’LO |
| `i_qp_reset` | query / booleano | Richiesto per le richieste degli Allievi (vedi di seguito) | Allievo | Se è true, il tentativo corrente verrà chiuso e verrà creato un nuovo tentativo. i\_qp\_started\_time verrà utilizzato come ora di fine del tentativo corrente e ora di inizio del nuovo tentativo. |
| `i_qp_started_time` | query / numero intero | Richiesto per le richieste degli Allievi (vedi di seguito) | Allievo | Valore del tempo dell’epoca in secondi |
| `close` | query / booleano | Richiesto per le richieste degli Allievi (vedi di seguito) | Allievo | Se è true, il tentativo corrente verrà chiuso e l&#39;ora di chiusura del tentativo corrente verrà impostata su i\_qp\_started\_time. Non verrà creato alcun nuovo tentativo. Se i\_qp\_reset e close sono entrambi impostati su true, allora close avrà la precedenza, il che significa che il tentativo corrente verrà chiuso con i\_qp\_started\_time come ora di fine, ma non verrà creato un nuovo tentativo. |

### Prerequisiti condivisi

loId e loResourceId sono obbligatori. L’API verifica che gli identificatori LO/resource corrispondano e accettino solo **corso**; gli oggetti learningProgram, certification e jobAid vengono rifiutati. Utilizza l’ID di `learningObjectResource` restituito per l’istanza del corso prevista, ad esempio `course:77341_81401_3532430_1`. L&#39;oggetto `resource` correlato può avere un ID che termina in `_resource`. L&#39;oggetto correlato non è `loResourceId` per questa richiesta. Associa la relazione tra istanza e risorsa nella risposta dei dettagli del corso anziché costruire un ID dai numeri di modulo.

### Controlli dei tentativi degli Allievi

| Campo query | Descrizione pubblicata | Requisito Allievo |
| --- | --- | --- |
| i\_qp\_reset | Chiude il tentativo corrente e ne avvia uno nuovo se è true | Richiesto in pratica (non deve essere vuoto), sebbene il riferimento API lo contrassegni come facoltativo. Un valore mancante restituisce BAD\_REQUEST &quot;Valore i_qp_reset non valido&quot; |
| i\_qp\_started\_time | Timestamp epoca **in secondi** | Richiesto in pratica, sebbene contrassegnato come facoltativo nel riferimento API. Un valore mancante restituisce BAD_REQUEST &quot;Valore i_qp_started_time non valido&quot; |
| chiudi | Chiudi il tentativo corrente senza crearne un altro | Richiesto in pratica, sebbene contrassegnato come facoltativo nel riferimento API. Un valore mancante restituisce BAD_REQUEST &quot;Valore i_qp_close non valido&quot;. Ha la precedenza quando sia close che i_qp_reset sono true |

Invia tutti e tre i controlli Allievo utilizzando i nomi di query pubblici `i_qp_reset`, `i_qp_started_time` e `close`. Un errore può fare riferimento a `i_qp_close`, ma il parametro della query pubblicata è `close`, non `i_qp_close`. Questi controlli non vengono pubblicati per le richieste degli amministratori.

Il percorso dell’Allievo `userId` deve essere l’Allievo che ha effettuato l’accesso; in caso contrario, l’API restituisce BAD\_REQUEST &quot;ID utente non valido&quot;. L’API richiede inoltre una registrazione valida del corso per la risorsa e restituisce &quot;Nessuna registrazione trovata per loResource specificato&quot; se non ne è presente nessuna. Non inventare un timestamp, non utilizzare millisecondi per errore o reimpostare le chiamate per ignorare le regole di tentativo, blocco o contenuto.

### Reimpostazione amministrativa

Le richieste di amministrazione pubblicano solo loId, loResourceId e userId. Il riferimento API indica che la reimpostazione da parte dell’Amministratore è applicabile solo quando sono disattivati più tentativi per il corso o quando tutti i tentativi sono esauriti e che un tentativo aggiuntivo viene accreditato all’Allievo. Chiedi all’Amministratore o all’Autore di confermare le impostazioni dei tentativi del corso prima di fare affidamento su di esso.

L’API controlla queste condizioni in ordine e restituisce:

| Condizione | Errore |
| --- | --- |
| L’utente non ha alcuna iscrizione al corso | `FIELD_TYPE_INCORRECT` (`UNENROLLED_COURSE`) |
| L’ID del modulo e la versione non sono nell’elenco dei moduli correnti del corso | `FIELD_TYPE_INCORRECT` (`COURSE_MODULE_MISMATCH`) |
| L’iscrizione al corso appartiene a un programma di apprendimento o certificazione | `BAD_REQUEST` (`MODULE_RESET_NON_EXCLUSIVE_COURSE`) |

Un corso utilizzabile nell’interfaccia utente non è necessariamente reimpostabile tramite questo percorso. La reimpostazione della disponibilità dipende dalle impostazioni del corso, dell’iscrizione, del modulo e dell’account. Chiedi all’Amministratore o all’Autore di confermare le opzioni di ripristino e tentativo per l’Allievo previsto. Prima di riprovare, utilizza il flusso di lavoro consentito e risolvi eventuali messaggi di policy.

**Risposta:** l&#39;endpoint restituisce il corpo non elaborato del servizio di apprendimento con HTTP 200 e non una risorsa dati JSON:API. I tipi di supporto dichiarati sono `application/json;charset=UTF-8` e `application/vnd.api+json;charset=UTF-8`. Il corpo non elaborato può essere JSON, un messaggio di errore o vuoto. Non richiedere `data` o classificarlo come `text/plain` solo perché il corpo viene restituito come testo. Leggi il corpo della risposta e lo stato: un ripristino rifiutato dal servizio di apprendimento può tornare con il suo messaggio nel corpo. **Errori:** utente errato, controlli Allievo mancanti, registrazione mancante, associazione corso/risorsa non valida, versione/modulo errato, corso non iscritto, destinazione non prevista per il corso, limitazione del programma di apprendimento o della certificazione, ambito e errori di reimpostazione segnalati dal servizio di apprendimento. Un errore causato dall&#39;input, ad esempio una mancata corrispondenza utente, è un HTTP 400 non ripetibile.

**Confermare il risultato:** HTTP 200 da solo non dimostra che un tentativo è stato reimpostato o che il completamento è stato rimosso. Una risposta dell’Allievo può essere costituita da metadati di capacità anziché da un record di avanzamento modificato. Il corpo seguente, ad esempio, segnala `canReset=false`, ma non indica che si è verificato un ripristino. Non dedurre un significato non documentato per `attemptsRemaining=-1`.

```json
{
  "canReset": false,
  "canLaunch": true,
  "attemptsRemaining": -1,
  "statusCode": 0
}
```

Una richiesta di amministratore può inoltre restituire HTTP 200 con un corpo vuoto, mentre l&#39;avanzamento del modulo e della registrazione rimane invariato. Registra l’iscrizione e lo stato del modulo prima della richiesta, quindi leggi la stessa iscrizione e analizza nuovamente il modulo/tentativo dopo la richiesta. Confrontare `state`, `progressPercent` e `dateCompleted` dove restituito, insieme allo stato del modulo o del tentativo. Se lo stato è invariato, il ripristino non viene confermato; non segnalare il completamento solo in base allo stato o riprodurlo automaticamente.

**Riprovare la protezione:** confermare il tentativo corrente e l&#39;avanzamento dopo ogni richiesta di reimpostazione/chiusura, inclusa una risposta corretta o vuota. La riproduzione di una richiesta di reimpostazione/chiusura può modificare la sequenza dei tentativi. Utilizza i valori per Allievo di prova, corso e tentativo.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedi all’Amministratore di controllare l’iscrizione, l’azione di ripristino disponibile e la partecipazione al programma di apprendimento/certificazione.
3. Chiedere all’Autore di controllare la versione del modulo e le impostazioni di ripristino/tentativi multipli.

### Esempi

#### Reimpostazione di un tentativo di verifica dell’Allievo

**Prima del test:** Selezionare **Allievo** e autorizzare il flusso di lavoro di ripristino approvato. Utilizza l’ID Allievo che ha effettuato l’accesso alla prova, l’ID del corso e il relativo ID `learningObjectResource` corrente dall’istanza del corso prevista. Chiedere all&#39;Autore di confermare l&#39;esistenza di un tentativo di test e l&#39;abilitazione della reimpostazione. Sostituisci `{attemptTimeInSeconds}` con il tempo di ripristino effettivo in secondi dal 1 gennaio 1970, non in millisecondi. Per questo esempio, immettere `true` per `i_qp_reset` e `false` per `close`.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/moduleResetPost?loId=course:77341&loResourceId=course:77341_81401_3532430_1&i_qp_reset=true&i_qp_started_time={attemptTimeInSeconds}&close=false
Authorization: Bearer <authorized-learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Corpo della richiesta:** Nessuno. Immetti il percorso e i valori della query nei campi corrispondenti del riferimento API.

**Controllare il risultato:** Leggere `GET /enrollments/{id}` per la stessa iscrizione all&#39;Allievo connesso e controllare il modulo/tentativo nel lettore Allievi. Confrontare il risultato con lo stato registrato prima della richiesta. HTTP 200 o `canLaunch=true` non stabilisce una reimpostazione. Una risposta con `canReset=false` non deve essere presentata come completamento della reimpostazione.

#### Ripristinare un modulo come amministratore

**Prima del test:** Selezionare **Amministratore** e autorizzare il flusso di lavoro di ripristino approvato. Utilizza l’ID dell’Allievo che ha effettuato il test e l’ID della risorsa corrente per il corso e l’istanza. Chiedi all’Amministratore e all’Autore di confermare che l’iscrizione al corso non fa parte di un programma di apprendimento o di una certificazione e che il modulo sia quello che intendi reimpostare. Non inviare i campi dei tentativi dell’Allievo per questo esempio.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/moduleResetPost?loId=course:77341&loResourceId=course:77341_81401_3532430_1
Authorization: Bearer <authorized-admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Corpo della richiesta:** Nessuno. Immetti il percorso e i valori della query nei campi corrispondenti del riferimento API.

**Controllare il risultato:** leggere `GET /users/{id}/enrollments/{enrollmentId}` con accesso in lettura da amministratore per l&#39;Allievo e l&#39;iscrizione esatti. Verificare lo stato del modulo/tentativo e i valori `state`, `progressPercent` e `dateCompleted` della registrazione, dove restituiti. Un corpo HTTP 200 vuoto può accompagnare l&#39;avanzamento invariato. Se non viene confermata alcuna modifica, chiedi all’Amministratore e all’Autore di rivedere l’idoneità alla reimpostazione prima di ripetere la richiesta.

## Punto finale 17

**GET /users/{userId}/skillInterests**

Leggi gli interessi dell’abilità dell’utente di destinazione per una tassonomia di interessi selezionata in modo esplicito. Un interesse significa che l’Allievo è interessato a un’abilità, non che l’ha raggiunta.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Allievo:read | 15 rpm |
| Amministrazione | amministratore:read | Non pubblicato |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `include` | query / stringa | Facoltativo | Entrambi | Risorse correlate da restituire con ogni interesse, ad esempio `skill` e `userSkills` |
| `page[offset]` | query / numero intero | Facoltativo; `0` | Entrambi | Indice iniziale dei record da visualizzare nella pagina |
| `page[limit]` | query / numero intero | Facoltativo; `10` | Entrambi | Numero massimo di record da visualizzare per pagina. Il riferimento API indica un massimo di 10; se non si utilizza `include`, è possibile accettare fino a 100 |
| `sort` | query / stringa | Facoltativo; `"dateCreated"` | Entrambi | Tipo di ordinamento da applicare ai risultati. Consentito: `dateCreated`, `-dateCreated` |
| `userId` | percorso/stringa | Necessario | Entrambi | ID dell’utente di cui vengono richiesti gli interessi di abilità |
| `filter.skillInterestTypes` | query / stringa | Necessario | Entrambi | Scegli un tipo di abilità di interesse. Sono supportati AdminDefined e IndustryAligned. Consentito: `ADMIN_DEFINED`, `INDUSTRY_ALIGNED` |

### Regole di tipo e ruolo obbligatorie

filter.skillInterestTypes è **obbligatorio**, anche per una richiesta senza altri filtri. Utilizzare i valori consentiti esatti **ADMIN\_DEFINED** o **INDUSTRY\_ALIGNED**, non le etichette in prosa AdminDefined/IndustryAligned.

Gli Allievi possono leggere i propri interessi; gli Amministratori possono leggere gli utenti consentiti nell’account. Gli interessi allineati al settore richiedono che tale funzione sia abilitata. In caso contrario, la richiesta restituisce `BAD_REQUEST` con `EXTERNAL_SKILLS_UNSUPPORTED` (un errore, non un elenco vuoto) e questo controllo viene eseguito prima della verifica eseguita dall’Allievo. Un elenco vuoto indica che non sono stati restituiti interessi del tipo selezionato, né che l’Allievo non ha abilità acquisite.

### Include e impaginazione

Offset paging e sort=dateCreated / -dateCreated sono pubblicati. abilità, utente e abilità utente sono relazioni. Per un interesse definito dall’amministratore, userSkills può collegarsi ai record effettivi di avanzamento/raggiungimento delle abilità; non presumere che ogni interesse ne abbia già uno o che gli interessi allineati al settore si risolvano esattamente attraverso la stessa struttura di abilità.

**Operazione riuscita:** matrice userSkillInterest. **Errori:** tipo di interesse richiesto mancante/non valido, funzionalità non supportata, Allievo che richiede un altro utente, utente non disponibile, include/pagina/ordinamento non valido ed errori downstream. Questo GET non aggiunge/rimuove un interesse; le API di abilità separate non sono incluse in questa guida.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedi all’Amministratore di confermare il tipo di abilità selezionato e le funzionalità dell’account disponibili.
3. Se hai bisogno di progressi nelle abilità acquisite, chiedi all’Autore di confermare le assegnazioni di abilità/crediti e di leggere le abilità utente.

### Esempi

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[offset]=0&page[limit]=10&sort=-dateCreated&include=skill,userSkills
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/skillInterests?filter.skillInterestTypes=INDUSTRY_ALIGNED&page[limit]=10
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Punto finale 18

**GET /users/{userId}/userBadges**

Elenca i record dei badge guadagnati per un utente. Questa operazione non restituisce il catalogo dei badge dell’account o le porzioni dei badge bloccate/non guadagnate.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Allievo:read | 21 rpm |
| Amministrazione | amministratore:read | Non pubblicato |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `include` | query / stringa | Facoltativo | Entrambi | Risorse correlate da restituire con ogni distintivo, ad esempio `badge`, `learner` e `model` |
| `page[offset]` | query / numero intero | Facoltativo; `0` | Allievo | Indice iniziale dei record da visualizzare nella pagina |
| `page[limit]` | query / numero intero | Facoltativo; `10` | Entrambi | Numero massimo di record da visualizzare per pagina. Il riferimento API indica un massimo di 10; se non si utilizza `include`, è possibile accettare fino a 100 |
| `sort` | query / stringa | Facoltativo; `"dateAchieved"` | Entrambi | Tipo di ordinamento da applicare ai risultati. Consentito: `dateAchieved`, `-dateAchieved` |
| `userId` | percorso/stringa | Necessario | Entrambi | ID dell’utente di cui vengono richiesti i badge |
| `ids` | query / matrice | Facoltativo | Entrambi | ID degli userBadge per i quali vengono richiesti i dati. Massimo 10 ID |
| `page[cursor]` | query / stringa | Facoltativo | Amministrazione | Cursore restituito dalla pagina precedente |

### Proprietà e paging specifici del ruolo

| Contesto | Target | Continuazione pubblicata |
| --- | --- | --- |
| Allievo | Solo userId proprio | page\[offset]; nessuna pagina\[cursore] nel riferimento API di questo ruolo |
| Amministrazione | Destinazione account autorizzato | page\[cursor]; no page\[offset] in this role&#39;s API reference |

L&#39;ordinamento predefinito è dateAchieved (dal meno recente); utilizzare prima -dateAchieved per il più recente. ID accetta al massimo 10 **ID record userBadge**, non ID di definizione del badge. I controlli API per i quali sono stati richiesti gli ID riconoscimento appartengono al percorso utente: un Allievo che passa gli ID riconoscimento di un altro utente riceve `INCORRECT_FIELD_VALUE`, mentre il ruolo di Amministratore non applica tale controllo di proprietà. I parametri di paging non vengono applicati quando viene fornito l&#39;ID.

include=badge restituisce la definizione necessaria per la grafica/il nome; include=model restituisce l’LO o il livello di abilità di apprendimento; include=learner richiede i dati utente in base alle regole sulla privacy applicabili. Leggere modelType e il collegamento di relazione invece di dividere gli ID userBadge. Si tratta di stringhe composte, non di numeri sequenziali o di un elenco di campi pubblici per l’estrazione di ID corso/abilità.

**Operazione riuscita:** elenco userBadge; nessun riconoscimento può essere un normale risultato vuoto per un utente valido. Un risultato di riconoscimento vuoto non stabilisce l&#39;esistenza dell&#39;utente. Confermare la destinazione tramite `GET /users/{id}` prima di interpretarla. **Errori:** condizioni USER\_MISMATCH/ERRATE\_FIELD\_VALUE, utente/riconoscimento non disponibile, inclusione/pagina/ordinamento non valido e batch di ID di grandi dimensioni.

**Avviso di sincronizzazione:** avviare una nuova sequenza di richieste per le esecuzioni pianificate, utilizzare lo schema di continuazione per il ruolo effettivo e aggiungere o aggiornare i record e rimuovere i duplicati in base all&#39;ID riconoscimento. Non esiste un checkpoint del cursore duraturo o una promessa garantita di non saltare/non duplicare su un set di dati modificato. AssertionUrl è un&#39;asserzione JSON, non un download di immagini/PDF in blocco.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedi all’Amministratore di confermare l’Allievo e il distintivo e all’Autore di controllare l’istanza o l’impostazione del raggiungimento del livello di abilità desiderato.
3. Usa paging offset Allievo o paging cursore Amministratore come elencato per questo endpoint.

### Esempi

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges?include=badge,model&page[offset]=0&page[limit]=10&sort=-dateAchieved
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges?include=badge,model&page[limit]=10&sort=-dateAchieved
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Punto finale 19

**GET /users/{userId}/userBadges/{id}**

Leggi un record di userBadge guadagnato. L’ID percorso identifica il record di riconoscimento dell’utente, non la definizione del badge sottostante.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Allievo:read | 15 rpm |
| Amministrazione | amministratore:read | Non pubblicato |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `include` | query / stringa | Facoltativo | Entrambi | Risorse correlate da restituire con il badge, ad esempio `badge`, `learner` e `model` |
| `userId` | percorso/stringa | Necessario | Entrambi | ID dell’utente di cui viene richiesto il badge |
| `id` | percorso/stringa | Necessario | Entrambi | ID dell&#39;userBadge per il quale vengono richiesti i dettagli |

### Autorizzazione e risposta

Le chiamate degli Allievi sono autonome. I chiamanti amministratore devono comunque fornire un record appartenente all’account o all’utente di destinazione; a seconda della verifica, i valori di proprietà non corrispondenti possono essere segnalati come USER\_MISMATCH o ERRATE\_FIELD\_VALUE. Il parametro include supporta i percorsi di relazione badge, Allievo e modello collegato, se validi.

**Operazione riuscita:** una risorsa userBadge con i dati inclusi selezionati. modelType distingue learningObject da skillLevel; per un LO, loType del modello incluso distingue corso, learningProgram e certificazione. dateAchieved, expiryDate e assertionUrl non sostituiscono un processo separato di verifica di validità/revoca supportato da emittenti/fornitori.

**Privacy:** include=il badge da solo non recupera il nome dell’Allievo. Se un flusso di lavoro autorizzato e autorizzato per la condivisione delle credenziali richiede un nome, richiedi all’Allievo un backend affidabile ed espone solo un payload di visualizzazione approvato. Non pubblicare mai l’oggetto Allievo incluso completo o lasciare che gli ID utente/riconoscimento pubblici arbitrari fungano da proxy tramite un token di amministratore. L&#39;API ALM stessa non viene resa anonima da una pagina di credenziali pubbliche.

**Errori:** identità dell’Allievo errata, mancata corrispondenza record/utente, riconoscimento non disponibile, errori include-path, account/area geografica errati e ambito insufficiente. I record mancanti in genere utilizzano 400 anziché un 404 garantito. Il recupero di assertionUrl recupera l’asserzione JSON; la grafica configurata non è necessariamente un’immagine badge eseguita i baking specifica dell’Allievo.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedi all’Amministratore di confermare che il premio appartiene all’Allievo e all’account di destinazione.
3. Chiedi all’Autore se il contenuto è stato completato solo se non è stato ottenuto il premio previsto.

### Esempi

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1067320_COURSE_3750881_4186917?include=badge,learner,model
Authorization: Bearer <authorized-token-for-this-user-context>
Accept: application/vnd.api+json;charset=UTF-8
```

## Endpoint 20

**GET /users/{userId}/userGroups**

Elenca i gruppi associati a un utente specificato. Questa è la direzione opposta dell’elenco dei membri del gruppo solo per amministratori e non è un’API per aggiungere l’utente a un gruppo.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Allievo:read | 15 rpm |
| Amministrazione | amministratore:read | Non pubblicato |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `page[offset]` | query / numero intero | Facoltativo; `0` | Entrambi | Indice iniziale dei record da visualizzare nella pagina |
| `page[limit]` | query / numero intero | Facoltativo; `10` | Entrambi | Numero massimo di record da visualizzare per pagina. Il riferimento API indica un massimo di 10; possono essere accettati fino a 100 |
| `sort` | query / stringa | Facoltativo; `"name"` | Entrambi | Tipo di ordinamento da applicare ai risultati. Consentito: `name`, `-name` |
| `filter.announcedGroupsOnly` | query / booleano | Facoltativo; `false` | Allievo | Filtra solo i gruppi di utenti annunciati dall&#39;amministratore. Il valore predefinito è false. |
| `userId` | percorso/stringa | Necessario | Entrambi | ID dell’utente di cui vengono richiesti i gruppi |

### Regole di ruolo e filtro

Le richieste degli Allievi sono limitate al proprio ID utente nel percorso corrente. Le richieste dell&#39;amministratore funzionano all&#39;interno dell&#39;account autorizzato. filter.announGroupsOnly è pubblicato **solo per il contesto dell’Allievo**. Impostazione predefinita: false; non è un parametro di selezione del gruppo dell’Amministratore generale, sebbene una richiesta dell’Amministratore che la invia non venga rifiutata.

Qui vengono pubblicati la paginazione di offset e l&#39;ordinamento nome / -name, a differenza dell&#39;elenco dei membri del gruppo con ordinamento ID. Nessun parametro include pubblicato per questa operazione e un valore include viene ignorato. Non copiare le opzioni relative a elenchi di utenti, includi o cursori su di essi solo perché sono supportate da altre API relative ai gruppi.

**Operazione riuscita:** matrice di dati userGroup con metadati di gruppo come nome, stato, sola lettura, userCount dove restituito. Un gruppo con readOnly impostato su true non è modificabile; la visualizzazione di qualsiasi gruppo non autorizza modifiche dirette dell&#39;iscrizione. Il filtro per gruppi annunciati non è uguale a tutti i gruppi di account o a tutti i gruppi di destinatari del catalogo.

**Dipendenze/errori:** gruppi/annunci configurati, appartenenza corrente/elaborazione regola, utente valido, ruolo/account corretto, pagina/ordinamento non valido o mancata corrispondenza utente/Allievo. Una modifica dell’iscrizione a un gruppo può richiedere un’elaborazione separata di cataloghi/assegnazioni; questa lettura non dimostra un’autorizzazione specifica per l’iscrizione o la visibilità.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedi all’amministratore di verificare l’appartenenza a gruppi corrente dell’utente e qualsiasi regola di appartenenza basata sui campi nell’interfaccia utente amministratore.
3. Non è necessario modificare il contenuto dell’Autore per gli errori di appartenenza a gruppi di utenti o di ordinamento/paging.

### Esempi

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?page[offset]=0&page[limit]=10&sort=name&filter.announcedGroupsOnly=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?page[offset]=0&page[limit]=10&sort=name
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Endpoint 21

**POST /users/{userId}/userModuleGrade**

Invia il livello del modulo di un Allievo tramite una scrittura amministrativa. Il riepilogo &quot;Livello Allievo&quot; descrive il livello scritto, non l’autorizzazione all’invio da parte di un token Allievo.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Non supportato | Non applicabile |
| Amministrazione | amministratore:write | Non pubblicato |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `userId` | percorso/stringa | Necessario | Amministrazione | ID dell’utente per il quale viene inviato il livello del modulo, soggetto ad autorizzazioni |
| `sourceUserId` | query / stringa | Facoltativo | Amministrazione | ID utente di origine facoltativo di chi sta aggiornando il livello del modulo utente |
| `sourceUserRole` | query / stringa | Facoltativo | Amministrazione | Ruolo utente di origine facoltativo di chi sta aggiornando il livello del modulo utente. I valori validi di sourceUserRole possono essere ADMIN,MANAGER,INSTRUCTOR,MIGRATION,CONFIG\_ROLE,SELF |

### Payload JSON:API-style richiesto

| Posizione | Requisito/significato |
| --- | --- |
| data.type | **userModuleGrade**; obbligatorio per selezionare il modello di livello. Non utilizzare l&#39;utente o un altro tipo di risorsa |
| relations.learner | Relazione utente richiesta; la destinazione deve corrispondere al percorso userId |
| relations.module | Relazione courseModule richiesta. Utilizzare l&#39;identificatore del modulo effettivo della famiglia di risorse |
| relations.course | Relazione richiesta per il corso; non learningObject |
| relations.courseInstance | Invialo per i casi d&#39;uso di iscrizione a più istanze. L’API non lo richiede e lo ignora se vuoto, pertanto la sua omissione non stabilisce un valore predefinito sicuro per ogni account. |
| attributi | Contrassegni livello, punteggi, durata e marche temporali corrispondenti per l&#39;aggiornamento previsto. I valori numerici devono essere numeri JSON interi |
| coppia di query sourceUserId / sourceUserRole | Facoltativo insieme; se ne specifica solo uno, il rifiuto verrà annullato. Utilizza solo l’attribuzione della sorgente autorizzata supportata; non è un bypass di rappresentazione |

Nell&#39;esempio viene inviato un record nella matrice `data` di ogni relazione. Per questi collegamenti a record singolo viene accettato anche un singolo oggetto relazione. Quando viene inviato un elenco, viene utilizzato solo il primo elemento e un elenco vuoto restituisce `MISSING_PARAM`. Invia un Allievo, un corso e un modulo per richiesta; l’aggiunta di più voci non crea un aggiornamento di livello in blocco.

Utilizza `data.type=userModuleGrade` e includi le relazioni richieste tra Allievo, corso e modulo. Aggiungi l’istanza del corso per un’iscrizione a più istanze. Questa è una richiesta di livello modulo, non un aggiornamento del profilo utente.

### Aggiornamento non parziale

Includere tutti i valori di livello che si intende salvare. I flag `started`, `completed` e `success` omessi diventano `false` e i valori di punteggio omessi, inclusi `highestScore`, diventano zero. `duration` e i campi data rimangono vuoti quando vengono omessi. Prepara il risultato desiderato completo e controlla l&#39;iscrizione o il livello elaborato in seguito.

I punteggi, i contrassegni di avvio/completamento/esito positivo e `dateStarted`, `dateCompleted` e `dateSuccess` devono essere coerenti con il risultato desiderato dell’Allievo. Conferma l’unità di durata richiesta dal flusso di lavoro di livello prima di convertire i valori. Utilizza le stringhe ISO 8601 per i campi data; per la reimpostazione dell’Allievo vengono invece utilizzati i secondi di epoca.

**Avviso di durata di lettura/scrittura:** Una durata restituita da un&#39;iscrizione o da una lettura di livello può essere frazionaria, ad esempio `621.09`. Per il POST `userModuleGrade` è prevista una durata intera. Non incollare un valore GET frazionario direttamente in questo corpo. Convertilo in un numero JSON intero utilizzando l’unità di durata concordata e la politica di arrotondamento della tua integrazione prima di inviare la richiesta. Un numero intero numerico, ad esempio `621`, soddisfa il requisito di tipo del campo. `621.09` e la stringa tra virgolette `"621"` non lo soddisfano. Un valore frazionario può restituire HTTP 400 &quot;Tipo di campo non corretto&quot; con `source.info` di `duration`. La sola correttezza del tipo di intero non determina l&#39;idoneità a un modulo, un&#39;istanza o un livello.

### Convalida, effetti indesiderati e risposta

La relazione Allievo è obbligatoria, deve corrispondere al percorso e deve identificare un utente account valido. Un Allievo nel corpo che differisce dall’utente del percorso restituisce HTTP 400 (`ERROR_INTERNAL`, &quot;L’ID Allievo non corrisponde all’ID nell’URL&quot;). prima che qualcosa sia scritto; non è riprovabile, quindi correggere la richiesta. La validità di contenuti/moduli/istanze, lo stato di iscrizione, le regole di completamento, il comportamento di quiz/gradebook e l&#39;elaborazione a valle dei risultati possono influire sul risultato effettivo. Un invio di livello riuscito non prova che ogni effetto collaterale di corso/badge/abilità/notifica sia già osservabile in ogni lettura.

**Operazione riuscita:** la risposta riecheggia i dati inviati, inclusi eventuali attributi non riconosciuti dall’API, con un identificatore creato dagli ID dell’Allievo, del corso, dell’istanza del corso e del modulo. L&#39;identificatore non è un ID livello salvato, quindi non memorizzarlo come un ID livello. Leggi l’iscrizione o il livello risultante dopo l’elaborazione per confermare il risultato finale di apprendimento e gli eventuali risultati correlati.

**Errori:** relazioni mancanti, mancata corrispondenza percorso/Allievo, Allievo non valido, attribuzione origine non associata, tipi/contenuto/istanza non validi, ambito errato ed errori di convalida livello. Non è stata stabilita alcuna garanzia di prevenzione esatta di una volta/duplicazione; dopo un timeout ambiguo, leggere il record di iscrizione o livello elaborato dell’Allievo prima di inviare nuovamente una scrittura che cambia il progresso.

### Risoluzione di un errore di richiesta

1. **&quot;Tipo di campo non corretto&quot; per la durata** (proprietario: sviluppatore): ispeziona `data.attributes.duration`. Se è stato copiato da una risposta di lettura, convertire qualsiasi valore frazionario in un numero intero utilizzando l&#39;unità concordata e i criteri di arrotondamento. Invia un numero JSON intero, non una stringa tra virgolette, e controlla il corpo prima di riprovare. Una modifica alle impostazioni per Amministratore o Autore non corregge un tipo di campo JSON non valido.
2. **Altri errori di richiesta** (proprietario: sviluppatore; amministratore integrazione per le autorizzazioni): seguire [Risoluzione degli errori](#troubleshoot-errors), quindi confermare le autorizzazioni dell&#39;endpoint, gli ID relazione e i valori di livello previsti completi.
3. **Controlli iscrizione** (proprietario: amministratore): conferma l’istanza di corso selezionata dell’Allievo.
4. **Controlli del contenuto** (proprietario: autore): controlla la versione del modulo, i requisiti di completamento e le impostazioni applicabili del passaggio/gradebook.

### Esempi

#### Sottomettere un livello per un modulo di test

**Prima del test:** Seleziona **Amministratore** e autorizza con `admin:write`. Utilizza lo stesso ID Allievo nel percorso e `relationships.learner`. Utilizza gli ID del corso, del modulo e dell’istanza del corso per lo stesso modulo iscritto, esattamente come il tuo account li restituisce (l’API trasmette gli ID come indicato, quindi gli ID di esempio sono solo segnaposto). Chiedere all’Autore di confermare il modulo e all’Amministratore di confermare l’iscrizione. Non incollare `learningObject` o `loResourceId` in tali relazioni. Sostituire i contrassegni campione, i punteggi, la durata e le marche temporali UTC con i valori per il tentativo di test. Utilizzare un numero intero per `duration`; non copiare una durata frazionaria direttamente da una risposta di GET. Nell&#39;esempio viene registrato un tentativo di superamento.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/userModuleGrade
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Corpo della richiesta di esempio (JSON)**

```json
{
  "data": {
    "type": "userModuleGrade",
    "attributes": {
      "score": 100,
      "minScore": 10,
      "maxScore": 100,
      "started": true,
      "completed": true,
      "success": true,
      "duration": 10,
      "dateCompleted": "2025-06-10T11:02:07.000Z",
      "dateSuccess": "2025-06-10T11:02:07.000Z",
      "dateStarted": "2025-06-10T11:02:07.000Z",
      "highestScore": 100
    },
    "relationships": {
      "learner": {
        "data": [
          {
            "id": "48213",
            "type": "user"
          }
        ]
      },
      "module": {
        "data": [
          {
            "id": "3334461_3532430",
            "type": "courseModule"
          }
        ]
      },
      "course": {
        "data": [
          {
            "id": "3334461",
            "type": "course"
          }
        ]
      },
      "courseInstance": {
        "data": [
          {
            "id": "3516053",
            "type": "courseInstance"
          }
        ]
      }
    }
  }
}
```

**Controllare il risultato:** Controllare l&#39;iscrizione o il report relativo al livello dell&#39;Allievo per confermare il risultato. La sola risposta non conferma l’aggiornamento di tutti i dettagli relativi allo stato di avanzamento e al completamento.

## Endpoint 22

**GET /users/{userId}/userNotifications**

Leggi le notifiche per l&#39;utente che ha effettuato l&#39;accesso. Sia le richieste degli Allievi che quelle degli Amministratori devono utilizzare l’ID utente del chiamante.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Allievo:read | 27 rpm |
| Amministrazione | amministratore:read | Non pubblicato |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `page[cursor]` | query / stringa | Facoltativo | Entrambi | Cursore restituito dalla pagina precedente |
| `page[limit]` | query / numero intero | Facoltativo; `10` | Entrambi | Numero massimo di record da visualizzare per pagina. Massimo 10; usare 10 per questo endpoint |
| `read` | query / booleano | Facoltativo | Entrambi | Scegli true per tutte le notifiche lette e false per tutte le notifiche non lette. |
| `announcementsOnly` | query / booleano | Facoltativo; `false` | Entrambi | Scegli true per ottenere solo gli annunci. |
| `userId` | percorso/stringa | Necessario | Entrambi | ID dell’utente di cui si richiedono le notifiche; deve essere l’utente che ha effettuato l’accesso |
| `language` | query / stringa | Facoltativo; `"en_US"` | Entrambi | Ottiene le notifiche nella lingua specificata. Le abbreviazioni en\_US, de\_DE, fr\_FR, es\_ES, zh\_CN, it\_IT, pt\_BR e ja\_JP rappresentano rispettivamente l&#39;inglese, il tedesco, il francese, lo spagnolo, il cinese semplificato, l&#39;italiano, il portoghese e il giapponese degli Stati Uniti. |
| `userSelectedChannels` | query / matrice | Facoltativo | Entrambi | Scegliere uno o più canali di notifica dall&#39;elenco. Consentito: `jobAid::adminEnrollment`, `certification::adminEnrollment`, `certification::autoEnrollment`, `certification::completed`, `certification::badgeIssued`, `certification::completionReminder`, `certification::expired`, `certification::recurrenceEnrollment`, `certification::republished`, `certification::learnerCertificationApprovalRequestApproved`, `certification::learnerCertificationApprovalRequestDenied`, `certification::deadlineMissed`, `course::adminEnrollment`, `course::autoEnrollment`, `course::badgeIssued`, `course::l1FeedbackPrompt`, `course::deadlineMissed`, `course::completed`, `course::completionReminder`, `course::sessionReminder`, `course::republished`, `course::courseOpenForEnrollment`, `course::learnerEnrollmentRequestApproved`, `course::learnerEnrollmentRequestDenied`, `course::waitListCleared`, `course::learnerNominationRequest`, `learningProgram::adminEnrollment`, `learningProgram::autoEnrollment`, `learningProgram::badgeIssued`, `learningProgram::republished`, `learningProgram::deadlineMissed`, `learningProgram::completionReminder`, `learningProgram::completed`, `learningProgram::l1Feedback`, `competency::assigned`, `competency::badgeIssued`, `competency::achieved`, `manager::added`, `admin::added`, `author::added`, `integrationAdmin::added`, `social::commentedOnPost`, `social::curationRequest`, `social::commentedOnComment`, `social::postLive`, `social::postRejected`, `social::reportAbuse`, `social::addedAsModerator`, `social::postUploadFailed`, `social::userTaggedOnPostCommentReply`, `announcement::received` |

### Accesso autonomo e comportamento filtro

- Un token di amministrazione non autorizza la lettura delle notifiche di un altro utente tramite questo percorso. Il controllo di uguaglianza userId restituisce USER\_MISMATCH (HTTP 400), anche per i token di amministrazione.
- read=true filters read notifications; read=false filters unread notifications. L’omissione della lettura è diversa dalla selezione esplicita di uno dei sottoinsiemi.
- announcementsOnly ha valore predefinito false. Se è true, vengono restituite solo le notifiche di annuncio (il canale annuncio::ricevuto) e un valore userSelectedChannels inviato non restringe il risultato, anche se deve essere ancora valido.
- userSelectedChannels accetta tutti i valori consentiti riprodotti nella tabella dei parametri. Un elenco vuoto o omesso seleziona un set predefinito di canali incorporato. Non è una promessa di ogni categoria di notifica cronologica.
- impostazioni predefinite lingua **it\_IT**. Utilizzate i valori delle impostazioni internazionali documentate, ad esempio en\_US, de\_DE, fr\_FR, es\_ES, zh\_CN, it\_IT, pt\_BR, ja\_JP; se il valore non è supportato, viene restituito il valore inglese. Questo influisce sul contenuto della notifica di cui è stato eseguito il rendering, non sul limite di autorizzazione.

### Paginazione e avvertenze sulla risposta

Il paging del cursore viene pubblicato. Il cursore è una posizione a numero intero. Un cursore che non è un numero viene reimpostato su zero, quindi un cursore non valido ripete la prima pagina anziché non riuscire correttamente, e un numero negativo viene rifiutato con HTTP 400. Un cursore successivo viene emesso solo quando la pagina restituita è piena, in modo che un&#39;ultima pagina completa possa essere seguita da una pagina vuota. Non esiste alcun parametro di ordinamento, pertanto non si deve assumere che l&#39;ordinamento sia il più recente. Segui la continuazione restituita, convalida localmente, rileva le ripetizioni e non riutilizzarla come token timestamp/change-stream.

**Operazione riuscita:** elenco userNotification. Questo GET non invia notifiche, non le contrassegna come lette, non conferma un&#39;azione né esporta la cartella Posta in arrivo di ogni utente. Nessun parametro di inclusione pubblicato qui.

Il messaggio può contenere segnaposto indicizzati che fanno riferimento a modelIds/modelTypes/modelNames. Mantieni la corrispondenza ed esci da tutti i contenuti renderizzati. La descrizione del canale nella tabella degli attributi è più breve rispetto all&#39;elenco consentito precedente. Utilizzare l&#39;elenco consentito.

**Problemi comuni:** l&#39;utente del percorso non è l&#39;utente connesso, un valore di canale o pagina non è valido oppure il servizio di notifica non è in grado di restituire i dati richiesti. Verifica prima l’utente e i filtri. Le notifiche riflettono gli eventi e i canali abilitati; utilizza i record di iscrizione o dei risultati per la creazione di report sulla cronologia di apprendimento.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedi all’amministratore di controllare i destinatari dell’evento; utilizza solo le notifiche dell’utente che ha effettuato l’accesso.
3. Per i promemoria del corso, chiedi all’Amministratore o all’Autore di controllare gli avvisi di notifica dell’istanza.

### Esempi

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userNotifications?read=false&announcementsOnly=false&language=en_US&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userNotifications?announcementsOnly=true&language=fr_FR&page[limit]=10
Authorization: Bearer <token-whose-current-user-is-48213>
Accept: application/vnd.api+json;charset=UTF-8
```

## Endpoint 23

**GET /users/{userId}/userSkills**

Elenca i record relativi all’avanzamento/raggiungimento delle abilità dell’utente di destinazione. Questo non è un elenco di tutte le definizioni di abilità dell’account e non è identico agli interessi sulle abilità.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Allievo:read | 20 rpm |
| Amministrazione | amministratore:read | Non pubblicato |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `include` | query / stringa | Facoltativo | Entrambi | Risorse correlate da restituire con ogni record, ad esempio `skill`, `skillLevel` e `learnerBadge` |
| `page[offset]` | query / numero intero | Facoltativo; `0` | Entrambi | Indice iniziale dei record da visualizzare nella pagina |
| `page[limit]` | query / numero intero | Facoltativo; `10` | Entrambi | Numero massimo di record da visualizzare per pagina. Il riferimento API indica un massimo di 10; se non si utilizza `include`, è possibile accettare fino a 100 |
| `restrictPageLimitIncludes` | query / booleano | Facoltativo; `false` | Entrambi | Riservato. Non ha alcun effetto; lasciatelo disattivato |
| `sort` | query / stringa | Facoltativo; `"dateAchieved"` | Entrambi | Tipo di ordinamento da applicare ai risultati. Consentito: `dateAchieved`, `-dateAchieved` |
| `userId` | percorso/stringa | Necessario | Entrambi | ID dell’utente di cui vengono richieste le abilità |
| `ids` | query / matrice | Facoltativo | Entrambi | ID abilità utente per i quali vengono richiesti dati. Massimo 10 ID |

### Autorizzazione e ID

Gli Allievi possono richiedere solo il proprio ID utente. Le letture amministratore funzionano ancora all’interno dell’account. Gli ID contengono al massimo 10 **ID record userSkill**, non ID di definizione delle abilità semplici. Gli ID che non appartengono all&#39;utente di destinazione vengono rifiutati con `INCORRECT_FIELD_VALUE` (&quot;Alcuni degli ID non appartengono all&#39;utente&quot;).

Viene pubblicata la paginazione di offset. L&#39;ordinamento predefinito è dateAchieved; utilizzare prima -dateAchieved per i record raggiunti più recenti. Possono verificarsi date di conseguimento nulle/assenti. Utilizza 10 in modo portatile e gestisci PAGE\_LIMIT\_OVER\_MAX con un fallback a 10. Le risposte possono essere memorizzate nella cache, pertanto una modifica apportata pochi istanti fa potrebbe non essere visualizzata immediatamente.

### Lettura dello stato di avanzamento delle abilità

skill, skillLevel, user, learnerBadge e learningObject sono relazioni pubblicate. Un’abilità utente può connettersi a un distintivo acquisito tramite learnerBadge; i dettagli della definizione del distintivo possono quindi essere recuperati tramite la relazione di riconoscimento, se supportata. `pointsEarned` sono i crediti guadagnati per l’abilità. Non si tratta di un saldo di punti di gamification generale e l&#39;assenza di una data di raggiungimento non è automaticamente una richiesta non riuscita.

**Operazione riuscita:** array userSkill con risorse incluse selezionate. **Errori:** mancata corrispondenza utente/Allievo, mancata corrispondenza proprietà di riconoscimenti/ID abilità utente, ID di dimensioni eccessive, inclusione/ordinamento/pagina non validi, record utente o abilità account non disponibile e errori di caricamento.

La lettura di questi record non consente di assegnare crediti né di impostare un livello di esperienza. Utilizza i flussi di lavoro di apprendimento/abilità supportati al di fuori di questo GET per modificare gli obiettivi raggiunti; non inventare payload di POST/PATCH dall’elenco dei campi di lettura.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedi all’Amministratore di confermare i record relativi alle abilità e agli Allievi.
3. Chiedi all’Autore di controllare il livello di abilità/l’assegnazione di crediti e che l’apprendimento pertinente sia stato completato.

### Esempi

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills?include=skill,skillLevel,learnerBadge&page[offset]=0&page[limit]=10&sort=-dateAchieved
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills?page[offset]=0&page[limit]=10&sort=dateAchieved
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Endpoint 24

**GET /users/{userId}/userSkills/{id}**

Leggi un record userSkill per l’utente di destinazione. L’ID è un identificatore del record di abilità specifico dell’Allievo restituito dall’elenco userSkills, non l’ID della definizione di abilità.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Allievo:read | 15 rpm |
| Amministrazione | amministratore:read | Non pubblicato |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `include` | query / stringa | Facoltativo | Entrambi | Risorse correlate da restituire con il record, ad esempio `skill`, `skillLevel` e `learnerBadge` |
| `userId` | percorso/stringa | Necessario | Entrambi | ID dell’utente di cui viene richiesto il record di abilità |
| `id` | percorso/stringa | Necessario | Entrambi | ID dell&#39;userSkill per il quale vengono richiesti i dettagli |

### Identità e risposta

L’API verifica che l’ID userSkill appartenga al percorso dell’utente e, nel contesto dell’Allievo, che l’utente del percorso sia il chiamante. Un token di amministrazione non esime dall’uniformità utente/record. Considera l’ID come una stringa opaca; non crearlo unendo gli ID utente e le abilità.

**Operazione riuscita:** risorsa userSkill più dati skill/skillLevel/learnerBadge richiesti, se disponibili. dateAchieved, pointsEarned e le relazioni descrivono il record, non una soglia &quot;expert&quot; universale o un saldo del portafoglio di gamification.

**Errori:** mancata corrispondenza utente/percorso/record, record non valido o non disponibile, include non validi, account/ruolo errato e errori di caricamento. I simboli USER\_MISMATCH e ERRATO\_FIELD\_VALUE possono essere visualizzati lungo controlli diversi; analizzare i campi di errore effettivi anziché assumere una struttura di risposta di errore semplice.

Utilizza un ID record restituito dall’endpoint 23 al posto del segnaposto illustrativo seguente.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedi all’Amministratore di confermare che l’ID abilità dell’utente appartenga all’Allievo di destinazione.
3. Chiedi all’Autore di controllare la configurazione abilità/credito pertinente se manca il risultato atteso.

### Esempi

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills/<user-skill-id>?include=skill,skillLevel,learnerBadge
Authorization: Bearer <authorized-token-for-this-user-context>
Accept: application/vnd.api+json;charset=UTF-8
```

## Endpoint 25

**POST /users/externalGamificationPoint**

Aggiungi i punti di gamification guadagnati in un sistema esterno all’account ALM dell’Allievo identificato tramite una scrittura amministrativa. Si tratta di un flusso di lavoro di eventi aggiuntivi, non di un&#39;impostazione generale per i totali dei punti.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Non supportato | Non applicabile |
| Amministrazione | amministratore:write | Non pubblicato |

### Parametri

Nessun percorso o parametro di query; invia il corpo JSON qui sotto.

### Payload e limiti JSON flat

| Proprietà | Requisito/convalida |
| --- | --- |
| userID | ID Allievo account di destinazione sotto forma di stringa. L’API non controlla l’esistenza dell’utente, quindi conferma prima l’ID con un’API utente. |
| eventTime | Obbligatorio: timestamp ISO 8601 per l&#39;evento di reddito esterno effettivo. Un valore non analizzabile non è rifiutato; i punti sono registrati al 1970-01-01. I valori validi vengono troncati a interi secondi |
| punti | Numero intero da 1 a 100000 |
| sorgente | Stringa obbligatoria, massimo **128 caratteri**. Un valore mancante restituisce &quot;Sono consentiti al massimo 128 caratteri nell&#39;origine&quot;. Viene accettata una stringa vuota. |

La prosa di riferimento dice &quot;tre attributi obbligatori&quot; ma ne elenca quattro. Specificare **tutti e quattro**. Nessun wrapper di dati JSON:API e nessuna proprietà esterna ID/chiave di prevenzione duplicata pubblicata per evento in questo payload.

Invia un valore ISO 8601 `eventTime` valido, un numero intero JSON per `points`, valori stringa per `userId` e `source` e un valore `source` entro 128 caratteri. Convalidarle nell&#39;applicazione prima della registrazione. L&#39;API non rifiuta un `eventTime` digitato in modo errato, pertanto i punti verrebbero registrati in modalità invisibile al 1970-01-01 e un valore `userId` o `source` non stringa o un valore `points` mancante causa un errore generico del server anziché un messaggio chiaro.

### Configurazione, duplicati e controlli dei risultati

L’abilitazione alla gamification, le impostazioni per Allievi interni/esterni, l’ambito/riservatezza e l’integrazione dei premi prevista determinano la presentazione/idoneità nell’account. L’assegnazione di punti non prevede il rilascio di un distintivo, il completamento di un corso, l’aggiunta di un’abilità di interesse o l’iscrizione dell’Allievo. Non utilizzare l&#39;endpoint per emulare tutte le regole di attività di gamification native.

Mantenere il proprio identificatore di eventi esterni stabili e un registro di elaborazione durevole, senza pretendere che la chiave dell&#39;evento sia deduplicata in modo nativo da ALM. La riproduzione di una richiesta può duplicare i punti. La combinazione di timestamp e sorgente non è una chiave documentata di prevenzione dei duplicati. Un timeout dopo la registrazione è un risultato di transazione sconosciuto, non prova che non sono stati applicati punti.

**Operazione riuscita:** l&#39;API restituisce un corpo vuoto. Il riferimento ne elenca 200. Non richiedere una risorsa utente/punti o un ID transazione restituito. Leggi i totali autorizzati/i rapporti pertinenti per confermare il risultato in base al flusso di lavoro di ricompensa supportato. **Errori:** ruolo errato, punti esterni da 1 a 100000, origine mancante o troppo lunga, valore `points` non stringa o `userId` non stringa ed errori dei criteri dell&#39;account. `source`L&#39;input non valido deve essere impedito localmente anche quando la diagnostica del server è generica.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Chiedi all’Amministratore di selezionare Gamification > Settings e i record esterni relativi a eventi/premi per l’Allievo.
3. Non è necessario modificare il contenuto dell’Autore. Correggi il corpo dell&#39;evento e verifica la presenza di un riconoscimento precedente prima di inviarlo di nuovo.

### Esempi

#### Aggiungere punti da un evento di apprendimento di prova

**Prima del test:** Seleziona **Amministratore** e autorizza con `admin:write`. Sostituisci l’ID e `eventTime` dell’Allievo con l’Allievo di prova e l’ora effettiva dell’evento in UTC. Invia `points` come numero intero da 1 a 100000 e utilizza un `source` di massimo 128 caratteri. Chiedi all’Amministratore di confermare l’impostazione di gamification prevista.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/externalGamificationPoint
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Corpo della richiesta di esempio (JSON)**

```json
{
  "userId": "48213",
  "eventTime": "2026-11-20T08:00:00.000Z",
  "points": 10,
  "source": "External Training Portal"
}
```

**Controllare il risultato:** Una risposta corretta può essere vuota. Verifica che i punti siano stati applicati prima di inviare nuovamente un evento.

## Punto finale 26

**POST /avatar**

Sostituisci l’avatar dell’Allievo che ha effettuato l’accesso con un’immagine fornita tramite URL. L’operazione agisce sull’Allievo a cui appartiene il token. Nessun ID utente nel percorso.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Allievo:write | 20 rpm |
| Amministrazione | Non supportato | Non applicabile |

### Parametri

Nessun percorso o parametro di query; invia il corpo JSON qui sotto.

### Corpo della richiesta

| Proprietà | Tipo | Requisito |
| --- | --- | --- |
| `imageUrl` | stringa | Obbligatorio. URL della nuova immagine dell&#39;avatar. Il riferimento API lo descrive come URL S3. |

Invia un oggetto JSON flat con il singolo attributo `imageUrl`. Nessun wrapper JSON:API `data`. Un corpo senza un elemento `imageUrl` non vuoto viene rifiutato con HTTP 400, il titolo `Bad request. Check url, params and headers` e il messaggio `Missing attribute imageUrl in the request body`.

### Risultato

**Operazione riuscita:** HTTP 200 con la risorsa `user` dell&#39;Allievo (`data.type` è `user`). Leggi `data.attributes.avatarUrl` nella risposta, quindi leggi di nuovo il profilo con `GET /user` per confermare l&#39;avatar archiviato. L&#39;operazione non ha un parametro `include`.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Verifica che il corpo sia un oggetto JSON con un oggetto `imageUrl` non vuoto e che l&#39;URL dell&#39;immagine sia uno che il servizio può leggere.
3. Nessuna impostazione Amministratore o Autore consente di correggere un `imageUrl` mancante. Correggere la richiesta. Chiedere all&#39;amministratore dell&#39;integrazione di verificare l&#39;autorizzazione `learner:write` se la risposta è HTTP 401.

### Esempi

**Prima di provare:** Seleziona **Allievo** e autorizza con `learner:write`. Utilizza un URL di immagine dalla memoria di cui disponi e sostituisci l’URL di esempio.

```http
POST https://learningmanager.adobe.com/primeapi/v2/avatar
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Corpo della richiesta di esempio (JSON)**

```json
{
  "imageUrl": "https://example-bucket.s3.amazonaws.com/avatars/jordan-lee.png"
}
```

**Risposta abbreviata**

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee",
      "avatarUrl": "https://example.com/avatars/48213.png"
    }
  }
}
```

**Controllare il risultato:** Confermare `data.attributes.avatarUrl`, quindi chiamare `GET /user`. Il valore `avatarUrl` nella risposta è l’URL restituito da Learning Manager; non deve necessariamente essere uguale a `imageUrl` inviato.

## Punto finale 27

**DELETE /avatar**

Rimuovi l’avatar dell’Allievo che ha effettuato l’accesso. L’operazione agisce sull’Allievo a cui appartiene il token. Nessun ID utente nel percorso.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Allievo:write | 15 rpm |
| Amministrazione | Non supportato | Non applicabile |

### Parametri

Nessun parametro di percorso, query o corpo.

### Risultato

**Operazione riuscita:** HTTP 200 con la risorsa `user` dell&#39;Allievo (`data.type` è `user`). Il servizio cancella l’URL dell’avatar. Leggere `GET /user` in seguito e confermare che `avatarUrl` è vuoto prima di aggiornare l&#39;interfaccia. Se non è possibile trovare l&#39;utente, la richiesta restituisce HTTP 400 con il messaggio `User doesn't exist`.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Non inviare un corpo. Verifica che il token appartenga all’Allievo di cui intendi rimuovere l’avatar e che disponga di `learner:write`.
3. Nessuna impostazione Amministratore o Autore modifica questa operazione. Un token di amministratore non può rimuovere l’avatar di un altro Allievo tramite questo percorso.

### Esempi

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/avatar
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Controllare il risultato:** Chiamare `GET /user` e confermare che `data.attributes.avatarUrl` è vuoto.

## Punto finale 28

**GET /users/{id}/calendar**

Elenca le sessioni pianificate nel calendario di un Allievo. Scegliere un mese, un trimestre, un anno con un mese o il mese corrente. Per impostazione predefinita, la risposta contiene solo la prima sessione di ogni corso. Impostare `filter.allSessions=true` per la ricezione di ogni sessione.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Allievo:read | 12 rpm |
| Amministrazione | Non supportato | Non applicabile |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `id` | percorso/stringa | Necessario | Allievo | ID utente dell’Allievo. Utilizza l’ID Allievo che ha effettuato l’accesso da `GET /user` |
| `include` | query / stringa | Facoltativo | Allievo | Risorse correlate da restituire con ogni sessione. Relazioni: `course`, `containerLO`, `instructors`, `room` |
| `month` | query / numero intero | Facoltativo | Allievo | Mese da elencare, da 1 a 12 |
| `year` | query / numero intero | Facoltativo | Allievo | Anno da elencare. Richiede `month`. La finestra può iniziare al massimo 2 anni dopo il mese corrente |
| `quarter` | query / numero intero | Facoltativo | Allievo | Trimestre da elencare, da 1 a 4. I trimestri seguono la data di inizio finanziario configurata dall’amministratore per l’account. Non combinare con `month` |
| `currentMonthOnly` | query / booleano | Facoltativo; `false` | Allievo | `true` elenca solo il mese corrente. Non combinare con `month`, `year` o `quarter` |
| `filter.allSessions` | query / booleano | Facoltativo; `false` | Allievo | `true` restituisce ogni sessione. `false` restituisce solo la prima sessione di ogni corso |
| `filter.catalogIds` | query / matrice | Facoltativo | Allievo | ID catalogo separati da virgole. Limita l’elenco ai corsi presenti in tali cataloghi che l’Allievo può visualizzare. Il filtro viene ignorato quando l’elenco include il catalogo predefinito dell’account. |

### Regole finestra e convalida

- `month` senza `year` utilizza l&#39;anno corrente quando il mese è il mese corrente o successivo (UTC) e l&#39;anno successivo quando il mese è precedente al mese corrente.
- `year` senza `month` restituisce HTTP 400 con il messaggio `Month must be provided when year is specified.`
- Una finestra a più di 2 anni dal mese corrente restituisce HTTP 400 con il messaggio `Requested date exceeds maximum allowed queryable duration. Maximum allowed is 2 years from current month.`
- `currentMonthOnly=true` con `month`, `year` o `quarter` restituisce HTTP 400 con il messaggio `currMonthOnly parameter cannot be used with month, year, or quarter parameters.`
- `month` insieme a `quarter` restituisce HTTP 400 con il messaggio `Both quarter and month field can not be set.`

Questi errori di convalida utilizzano il titolo `Bad request. Check url, params and headers`, con il messaggio in `source.info`.

### Risultato

**Operazione riuscita:** un elenco di `userCalendar` risorse, ordinato per `dateStart` con prima sessione. Vedere [Sessione calendario (`userCalendar`)](#calendar-session-usercalendar) per i campi. La voce `id` è un valore opaco. Non utilizzarla come ID di sessione, corso o iscrizione. Leggi `courseType`, `sessionName`, `dateStart` e `dateEnd` per la visualizzazione. Utilizza `enrolled` e `enrolledToCourseInstance` per raccontare una sessione nell’istanza dell’Allievo da una sessione di un’altra istanza dello stesso corso.

- Le sessioni di un corso che utilizza l’iscrizione nominata dal manager vengono visualizzate solo per le istanze a cui è iscritto l’Allievo.
- Una matrice `data` vuota non prova che l’Allievo non abbia sessioni. Se non si legge il calendario, è possibile che venga restituito un elenco vuoto e che la finestra `filter.catalogIds` e le iscrizioni dell&#39;Allievo restringano il risultato.
- L&#39;elenco non contiene parametri di paging. Restringere la finestra invece di richiedere altri record.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Confrontare i parametri della finestra con le regole precedenti e inviare una finestra alla volta. Chiedi all’Amministratore di confermare le iscrizioni dell’Allievo e l’accesso al catalogo, nonché la data di inizio finanziario dell’account per i trimestri.
3. Non è necessario modificare il contenuto dell’Autore per correggere una finestra. Controlla le sessioni del corso con l’Autore solo quando una sessione prevista non è presente nell’iscrizione dell’Allievo.

### Esempi

**Prima di provare:** Seleziona **Allievo** e autorizza con `learner:read`. Sostituisci l’ID utente con l’ID Allievo che ha effettuato l’accesso.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/calendar?month=11&year=2026&filter.allSessions=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/calendar?quarter=4&include=course
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/calendar?currentMonthOnly=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Risposta abbreviata**

```json
{
  "data": [
    {
      "id": "userCalendar_48213_90011",
      "type": "userCalendar",
      "attributes": {
        "courseName": "Workplace Safety Essentials",
        "courseInstanceName": "November Cohort",
        "courseType": "F2F",
        "sessionName": "Day 1: Equipment Safety",
        "dateStart": "2026-11-18T09:00:00.000Z",
        "dateEnd": "2026-11-18T12:00:00.000Z",
        "enrolled": true,
        "enrolledToCourseInstance": true,
        "location": "Room 4B",
        "month": 11,
        "quarter": 4
      },
      "relationships": {
        "course": {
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

**Controllare il risultato:** leggere `data[].attributes` per ogni sessione. Risolvi il collegamento `course` solo quando hai richiesto `include=course`, che corrisponde a `type` e `id` in `included`.

## Punto finale 29

**GET /users/userNotifications/{id}**

Leggere una notifica in base al relativo ID. Usalo per aprire una notifica trovata nell&#39;elenco delle notifiche (endpoint 22).

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Allievo:read | 15 rpm |
| Amministrazione | Non supportato | Non applicabile |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `id` | percorso/stringa | Necessario | Allievo | ID di notifica restituito da `GET /users/{userId}/userNotifications` |
| `language` | query / stringa | Facoltativo; `"en_US"` | Allievo | Lingua del messaggio di notifica. Consentito: `en_US`, `de_DE`, `fr_FR`, `es_ES`, `zh_CN`, `it_IT`, `pt_BR`, `ja_JP` |

### Comportamento e risultato

Il percorso non ha un ID utente: è `/users/userNotifications/{id}`. Utilizza un ID dall’elenco di notifiche dello stesso Allievo che ha effettuato l’accesso.

**Operazione riuscita:** HTTP 200 con una risorsa `userNotification`. Vedere [Notifica utente (`userNotification`)](#user-notification-usernotification) per i campi. Il messaggio utilizza le stesse variabili `#idX`, `#typeX` e `#nameX` dell&#39;elenco e `modelIds`, `modelTypes` e `modelNames` sono attributi, non relazioni. Questo GET non contrassegna la notifica come già letta e non dispone di un parametro `include`. Un ID sconosciuto restituisce HTTP 400 con codice `OBJECT_DOESNT_EXIST` e ID in `source.info`.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Copia l’ID notifica dalla risposta all’elenco e non aggiungi un ID utente al percorso.
3. Chiedere all&#39;amministratore di controllare il gruppo di destinatari dell&#39;evento se una notifica prevista non esiste. Non è necessario modificare il contenuto dell’Autore.

### Esempi

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/userNotifications/5403117?language=en_US
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Risposta abbreviata**

```json
{
  "data": {
    "id": "5403117",
    "type": "userNotification",
    "attributes": {
      "actionTaken": false,
      "channel": "course::adminEnrollment",
      "dateCreated": "2026-11-18T08:00:00.000Z",
      "message": "You have been enrolled in #name0.",
      "modelIds": ["course:77341"],
      "modelNames": ["Workplace Safety Essentials"],
      "modelTypes": ["learningObject"],
      "read": false
    }
  }
}
```

## Endpoint 30

**PATCH /users/{userId}/userNotifications/{id}**

Imposta lo stato di lettura di una notifica e registra se l’Allievo ha eseguito l’azione richiesta dalla notifica.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Allievo:write | 60 rpm |
| Amministrazione | Non supportato | Non applicabile |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `userId` | percorso/stringa | Necessario | Allievo | ID utente dell’Allievo che ha effettuato l’accesso |
| `id` | percorso/stringa | Necessario | Allievo | ID di notifica restituito dall&#39;elenco delle notifiche |
| corpo | corpo/oggetto JSON:API-style | Necessario | Allievo | Corpo `userNotification` descritto di seguito |

### Corpo della richiesta

| Proprietà | Requisito/convalida |
| --- | --- |
| `data.id` | ID notifica |
| `data.type` | `userNotification` |
| `data.attributes.read` | Valore booleano obbligatorio. Un corpo senza `read` è rifiutato con HTTP 400 |
| `data.attributes.actionTaken` | Valore booleano facoltativo. `true` record per i quali l’allievo ha eseguito l’azione |
| `data.attributes.announcement` | Ignorato. Non fare affidamento su questa operazione per modificare i dati dell&#39;annuncio |

Invia solo `read` e, se necessario, `actionTaken`. Gli altri attributi di notifica restituiti da una lettura non sono modifiche.

### Risultati ed errori

**Operazione riuscita:** HTTP 204 con un corpo vuoto (il riferimento API elenca 200). Non analizzare un corpo JSON e rileggere la notifica (endpoint 29) per confermare il nuovo stato.

**Errori:** un `userId` che non è l’Allievo connesso restituisce HTTP 401 con il titolo `Unauthorized Access` e il messaggio `Logged in user is not same as requested user!`. Un ID di notifica sconosciuto restituisce HTTP 400 con codice `OBJECT_DOESNT_EXIST`.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Utilizza `GET /user` per confermare l’ID dell’Allievo che ha effettuato l’accesso e utilizzarlo nel percorso. Un token di amministratore non modifica la notifica di un altro Allievo.
3. Invia `Content-Type: application/vnd.api+json;charset=UTF-8` con un corpo con `data.attributes.read`. Nessuna impostazione Amministratore o Autore modifica questa operazione.

### Esempi

**Prima di provare:** Seleziona **Allievo** e autorizza con `learner:write`. Utilizzare un ID di notifica dal proprio elenco di notifiche.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213/userNotifications/5403117
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Corpo della richiesta di esempio (JSON)**

```json
{
  "data": {
    "id": "5403117",
    "type": "userNotification",
    "attributes": {
      "read": true,
      "actionTaken": false
    }
  }
}
```

**Controllare il risultato:** Una risposta corretta è vuota. Leggi `GET /users/userNotifications/5403117` e controlla `read` e `actionTaken`.

## Endpoint 31

**PUT /users/{userId}/userNotificationsMarkRead**

Contrassegna varie notifiche come lette in una richiesta.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Allievo:write | 5 rpm |
| Amministrazione | Non supportato | Non applicabile |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `userId` | percorso/stringa | Necessario | Allievo | ID utente dell’Allievo che ha effettuato l’accesso. L&#39;ID di un altro utente restituisce `USER_MISMATCH` (HTTP 400) |
| corpo | body/array JSON | Necessario | Allievo | ID di notifica da contrassegnare come letti |

### Corpo della richiesta

Invia una matrice JSON di stringhe ID notifica. Questa operazione non utilizza un oggetto `data` e utilizza un tipo di contenuto diverso dalle altre operazioni di scrittura in questa guida:

```http
Content-Type: application/json;charset=UTF-8
```

Il riferimento elenca 5 rpm, la frequenza più bassa tra le operazioni di notifica, quindi contrassegnare un batch di ID in una richiesta invece di inviare una richiesta per ogni ID. Invia ID letti dall’applicazione dall’elenco di notifiche dello studente.

### Risultati ed errori

**Operazione riuscita:** HTTP 204 con un corpo vuoto (il riferimento API elenca 200). Non analizzare un corpo JSON. Leggi l&#39;elenco delle notifiche con `read=false` per confermare quali notifiche non sono ancora state lette.

**Errori:** un `userId` che non è l’Allievo connesso restituisce HTTP 400 con il titolo `User mismatch`.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Verificare che il corpo sia una matrice JSON normale e che `Content-Type` sia `application/json;charset=UTF-8` e non il tipo di supporto JSON:API.
3. Nessuna impostazione Amministratore o Autore modifica questa operazione. Utilizza `GET /user` per confermare l’ID dello studente che ha effettuato l’accesso.

### Esempi

**Prima di provare:** Seleziona **Allievo** e autorizza con `learner:write`. Sostituisci gli ID con gli ID di notifica del tuo elenco.

```http
PUT https://learningmanager.adobe.com/primeapi/v2/users/48213/userNotificationsMarkRead
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/json;charset=UTF-8
```

**Corpo della richiesta di esempio (JSON)**

```json
["5403117", "5403118"]
```

**Controllare il risultato:** Una risposta corretta è vuota. Elenca le notifiche con `read=false` e conferma che gli ID non sono più restituiti.

## Endpoint 32

**GET /userSettings**

Leggi le impostazioni dell’Allievo che ha effettuato l’accesso. Questa operazione restituisce un gruppo di impostazioni: le impostazioni e-mail di non disturbare (DND).

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Allievo:read | 15 rpm |
| Amministrazione | Non supportato | Non applicabile |

### Parametri

Nessun parametro di percorso, query o corpo. L’operazione risolve l’Allievo che ha effettuato l’accesso.

### Risultato

**Operazione riuscita:** HTTP 200 con una risorsa `userSetting`. Vedere [Impostazione utente (`userSetting`)](#user-setting-usersetting) per i campi. Leggi `data.id` (ID utente dell’Allievo seguito da `_setting`) e `data.attributes.dndSetting`. Ogni valore DND è un valore booleano; `true` blocca questo tipo di e-mail.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Verifica che il token sia un token Allievo con `learner:read`. Un token di amministratore non può leggere le impostazioni di un Allievo tramite questo percorso.
3. Nessuna impostazione Amministratore o Autore modifica questa operazione.

### Esempi

```http
GET https://learningmanager.adobe.com/primeapi/v2/userSettings
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Risposta abbreviata**

```json
{
  "data": {
    "id": "48213_setting",
    "type": "userSetting",
    "attributes": {
      "type": "dnd",
      "dndSetting": {
        "blockDirectEmail": false,
        "blockDirectReportsEmail": false,
        "blockEscalationEmailToMgr": false,
        "blockSkipLevelReportsEmail": false
      }
    }
  }
}
```

## Endpoint 33

**PATCH /userSettings**

Modifica le impostazioni e-mail di non disturbare (DND) dell’Allievo che ha effettuato l’accesso. L’aggiornamento è parziale: vengono modificate solo le impostazioni inviate.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Allievo:write | 15 rpm |
| Amministrazione | Non supportato | Non applicabile |

### Parametri

Nessun percorso o parametro di query. Inviare il corpo JSON:API-style di seguito.

### Corpo della richiesta

| Proprietà | Requisito/convalida |
| --- | --- |
| `data.id` | Obbligatorio. `id` restituito da `GET /userSettings`: ID utente dell’Allievo che ha effettuato l’accesso seguito da `_setting`. `id` mancante restituisce HTTP 400 con titolo `Data object missing` e messaggio `userSetting id not found`. Un `id` per un altro utente restituisce `USER_MISMATCH` |
| `data.type` | `userSetting` |
| `data.attributes.type` | `dnd` |
| `data.attributes.dndSetting` | Oggetto obbligatorio. Invia uno o più di `blockDirectEmail`, `blockDirectReportsEmail`, `blockEscalationEmailToMgr` e `blockSkipLevelReportsEmail`, ciascuno come valore booleano. Vengono modificati solo i valori inviati |

Un corpo senza un valore DND supportato viene rifiutato con HTTP 400, il titolo `Bad request. Check url, params and headers` e il messaggio `Either some of the DND settings are not allowed or request payload not provided`.

### Risultato

**Operazione riuscita:** HTTP 200 con la risorsa `userSetting` aggiornata. Leggere `data.attributes.dndSetting` per confermare i valori.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Leggere `GET /userSettings` e copiarne `data.id` nel corpo. Invia booleani come `true` o `false`, non come stringhe.
3. Nessuna impostazione Amministratore o Autore modifica questa operazione. Un token di amministratore non può modificare le impostazioni di un Allievo tramite questo percorso.

### Esempi

**Prima di provare:** Seleziona **Allievo** e autorizza con `learner:write`. Utilizza `id` dalla tua risposta `GET /userSettings`.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/userSettings
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Corpo della richiesta di esempio (JSON)**

```json
{
  "data": {
    "id": "48213_setting",
    "type": "userSetting",
    "attributes": {
      "type": "dnd",
      "dndSetting": {
        "blockDirectEmail": true
      }
    }
  }
}
```

**Controllare il risultato:** Leggere la risposta o chiamare `GET /userSettings` e confermare che `blockDirectEmail` è `true` e che gli altri valori siano invariati.

## Endpoint 34

**GET /loResourceGrades/{id}**

Risultato a livello di modulo di lettura per l’Allievo che ha effettuato l’accesso: tempo impiegato, stato del passaggio, avanzamento e punteggio di una risorsa oggetto di apprendimento (modulo) in un’iscrizione.

| Contesto | Autorizzazioni | Tariffa annunciata |
| --- | --- | --- |
| Allievo | Allievo:read | 15 rpm |
| Amministrazione | Non supportato | Non applicabile |

### Parametri

| Parametro | Posizione/tipo | Obbligatorio/predefinito | Disponibile per | Significato/valori consentiti |
| --- | --- | --- | --- | --- |
| `id` | percorso/stringa | Necessario | Allievo | ID `learningObjectResourceGrade`. Leggilo da `data.relationships.loResourceGrades.data[]` di `GET /enrollments/{id}?include=loResourceGrades` (l’operazione di iscrizione degli Allievi nella guida agli oggetti di apprendimento). Utilizza l’ID esattamente come restituito |

### Comportamento e risultato

**Operazione riuscita:** HTTP 200 con una risorsa `learningObjectResourceGrade`. Vedere [Livello risorsa (`learningObjectResourceGrade`)](#resource-grade-learningobjectresourcegrade) per i campi e seguire `relationships.loResource` per identificare il modulo. Non creare un ID livello da altri ID e non dividerne uno per trovare il relativo modulo. Un livello appartenente a un altro utente restituisce HTTP 400 con il titolo `User mismatch` e il messaggio `Requested grade for another user!`. L&#39;operazione non ha un parametro `include` ed è di tipo read: la scrittura di livello amministratore nell&#39;endpoint 21 è un&#39;operazione diversa.

### Risoluzione di un errore di richiesta

1. Controllare lo stato o il messaggio della risposta e seguire i passaggi corrispondenti in [Risoluzione degli errori](#troubleshoot-errors). Confermare le autorizzazioni dell&#39;endpoint e l&#39;esempio di richiesta prima di riprovare.
2. Leggi nuovamente l’iscrizione dell’Allievo con `include=loResourceGrades` e copia l’ID livello dallo stesso token di Allievo.
3. Chiedi all’Amministratore di confermare l’iscrizione dell’Allievo nell’istanza prevista. Chiedere all’Autore di controllare il modulo solo quando l’iscrizione non ha un livello per un modulo previsto.

### Esempi

**Prima di provare:** Seleziona **Allievo** e autorizza con `learner:read`. Sostituire il segnaposto con un ID livello restituito dall’iscrizione dello studente.

```http
GET https://learningmanager.adobe.com/primeapi/v2/loResourceGrades/<grade-id-from-enrollment>
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Risposta abbreviata**

```json
{
  "data": {
    "id": "<grade-id-from-enrollment>",
    "type": "learningObjectResourceGrade",
    "attributes": {
      "completed": true,
      "dateCompleted": "2026-11-20T10:15:00.000Z",
      "dateStarted": "2026-11-18T09:05:00.000Z",
      "duration": 2700,
      "hasPassed": true,
      "highestScore": 90,
      "maxScore": 100,
      "progressPercent": 100,
      "score": 90
    }
  }
}
```

## Risoluzione degli errori

Controllare lo stato della risposta e le informazioni sull&#39;errore restituite con la richiesta. I dettagli dell&#39;errore potrebbero essere visualizzati in `code`, `title`, `source.info` o `meta`. Non tutte le risposte contengono gli stessi campi. Associa il messaggio ai passaggi seguenti.

Gli errori di convalida delle richieste utilizzano normalmente HTTP 400 e i controlli del ruolo API utilizzano HTTP 401. Gli errori del servizio possono restituire altri stati, tra cui HTTP 503; non classificare ogni 5xx come risposta solo gateway. Inspect specifica lo stato HTTP effettivo e i campi degli errori disponibili.

**Importante:** correggere gli errori di convalida identificabili prima di riprovare. Un HTTP 400 generico non identifica di per sé la causa; ispezionare il messaggio e la configurazione di destinazione invece di presumere che ogni errore sia permanente. Non ripetere una modifica di punti, livelli, ripristini o iscrizioni senza controllare il risultato precedente.

### Problema di accesso o token di accesso (`UNAUTHORIZED_ACCESS`, HTTP 401)

1. Verificare che la richiesta includa `Authorization: Bearer <access-token>` e che il token appartenga all&#39;account regionale corretto. Aggiorna un token scaduto tramite il flusso OAuth supportato.
2. Con HTTP 401 viene rifiutato anche un token le cui autorizzazioni concesse non corrispondono al ruolo richiesto dall&#39;endpoint. Chiedi all&#39;**Amministratore dell&#39;integrazione** di aprire **Applicazioni**, selezionare l&#39;applicazione e verificare le relative autorizzazioni di Allievo o Amministratore. Chiedere all&#39;**amministratore** di confermare che la persona che autorizza l&#39;applicazione abbia il ruolo richiesto e un account attivo.
3. Chiamare `GET /user` con il token per confermare l&#39;utente connesso prima di ripetere la richiesta originale. L’Autore non deve modificare il contenuto del corso per risolvere un problema relativo al token.

### L&#39;applicazione non è autorizzata a utilizzare questa operazione (HTTP 401 o HTTP 403)

1. Controllare la tabella delle autorizzazioni dell&#39;endpoint. Un token Allievo non diventa un token amministratore quando si modifica un ID utente nell’URL.
2. Chiedere all&#39;**Amministratore di integrazione** di controllare le autorizzazioni dell&#39;applicazione in **Applicazioni**. Chiedere all&#39;amministratore **di confermare il ruolo utente previsto in** Utenti **e l&#39;accesso approvato per questa integrazione.**
3. Utilizzare un&#39;operazione supportata per il ruolo. Non concedere agli Allievi un accesso più ampio semplicemente per aggirare una restrizione degli endpoint.

### Record non disponibile (`OBJECT_DOESNT_EXIST`, HTTP 400)

1. Controllare l’host e l’account regionali, quindi copiare l’ID da una risposta a un elenco autorizzato. Utilizzare l&#39;ID completo e il tipo di risorsa corretto. Un record mancante o nascosto restituisce HTTP 400 anziché 404.
2. Chiedi all&#39;**Amministratore** di confermare che l&#39;utente o l&#39;elemento esiste nell&#39;account e che l&#39;Allievo disponga dell&#39;accesso previsto.
3. Chiedere all&#39;**Autore** di confermare che il contenuto è pubblicato e che l&#39;istanza prevista è disponibile. Se il record viene eliminato, ritirato o non condiviso intenzionalmente con l’Allievo, utilizza il record disponibile appropriato anziché ritentare lo stesso ID.

### L&#39;utente e il record non corrispondono (`USER_MISMATCH`, `INCORRECT_FIELD_VALUE` o un messaggio di proprietà)

1. Utilizzare `GET /user` per identificare il chiamante corrente. Per l’accesso autonomo solo per gli Allievi, utilizza tale ID utente. Per una richiesta di amministratore, conferma che l’iscrizione, il badge o il record di abilità appartenga all’utente nell’URL.
2. Chiedi all’**Amministratore** di confermare l’Allievo previsto in **Utenti** e, se pertinente, l’iscrizione o il risultato di quell’Allievo. Copia gli ID record dall’API di lettura specifica dell’utente appropriata invece di crearli.
3. Correggere la coppia utente/record e riprovare. Per l’endpoint delle notifiche, utilizza l’ID del chiamante corrente anche con un token di amministratore. Una modifica del ruolo Autore o dell’interfaccia utente non può rimuovere tale restrizione dell’endpoint.

### Informazioni obbligatorie mancanti (`DATA_OBJECT_MISSING`, `FILED_MISSING`, `MISSING_PARAM` o parametro mancante)

1. Confrontare la richiesta con l&#39;esempio di endpoint. Specificare i valori di query/percorso richiesti e la struttura del corpo corretta. Alcune scritture utilizzano un oggetto `data`, mentre le transazioni point utilizzano un oggetto JSON semplice.
2. Per un campo utente mancante, chiedi all&#39;**Amministratore** di controllare il profilo richiesto e le informazioni del campo attivo per l&#39;account. Per informazioni mancanti sul corso o sull&#39;istanza, chiedi all&#39;**Autore** o all&#39;**Amministratore** di confermare il contenuto e l&#39;istanza previsti.
3. Invia la richiesta corretta. La modifica di un&#39;impostazione dell&#39;interfaccia utente non è necessaria quando il problema è semplicemente un parametro o un campo del corpo omesso.

### Valore o tipo di dati non accettato (`FIELD_TYPE_INCORRECT`, `INCORRECT_FIELD_VALUE` o HTTP 400)

1. Controlla il nome del campo, le maiuscole, i valori consentiti e il tipo JSON nella tabella degli endpoint. Invia un numero come numero, un valore booleano come `true` o `false` e gli ID come stringhe.
2. Se il valore proviene dalla configurazione dell&#39;account, chiedere all&#39;**Amministratore** di confermare il nome del campo e le scelte consentite. Se si riferisce a un corso, un modulo, un’abilità o un’istanza, chiedi all’**Autore** di verificare che l’elemento sia configurato come previsto.
3. Recupera gli ID aggiornati tramite l’API di lettura appropriata e riprova una volta corretta la richiesta. Non modificare le impostazioni dell&#39;account non correlate per passare un valore non valido.

### Percorso informazioni correlate non disponibile (`MODEL_PATH_DOESNT_EXIST`)

1. Rimuovere `include` e confermare che la chiamata di base ha esito positivo. Verificare che l&#39;endpoint e il ruolo supportino `include`.
2. Utilizza le relazioni di risposta e il modello nel riferimento API Swagger per aggiungere una relazione alla volta. Utilizzare solo nomi di relazione, non `data`, `included`, nomi di attributo o ID.
3. Se il percorso è valido ma un valore correlato è vuoto, chiedere all&#39;**Autore** di verificare l&#39;abilità, il badge, l&#39;istanza o l&#39;associazione di contenuto applicabile. Chiedi all&#39;amministratore **di controllare l&#39;accesso.** Una modifica della configurazione non può rendere valido un nome di relazione non supportato.

### Percorso di inclusione troppo lungo (`TOO_LONG_MODEL_PATH`)

1. Contare i nomi delle relazioni separate da punti in ogni percorso di inclusione separato da virgole. Mantieni ogni tracciato all&#39;interno di sette segmenti.
2. Dividi una richiesta lunga in una più piccola include e una chiamata di dettaglio supportata separatamente. Mantieni lo stesso account e le stesse autorizzazioni utente.
3. Non è necessaria alcuna modifica dell’interfaccia utente di Amministratore o Autore per la lunghezza del percorso. Confermare l&#39;accesso separatamente se la richiesta più breve non riesce ancora a recuperare l&#39;elemento correlato.

### Sono stati forniti troppi ID (`BAD_REQUEST`; messaggio: il numero massimo di ID che è possibile passare alla volta è 10)

1. Contare gli ID inviati, inclusi i duplicati. Mantieni ogni richiesta al massimo a 10 ID e utilizza il formato elenco esatto richiesto dall’endpoint.
2. Rimuovere voci vuote, parentesi quadre o virgolette da elenchi di query separati da virgole. Mantieni le matrici JSON effettive solo dove previste dal corpo della richiesta.
3. Suddividere le ricerche più grandi in batch. Nessuna impostazione Amministratore o Autore aumenta questo limite di richieste.

### Le dimensioni di pagina richieste sono troppo grandi (`PAGE_LIMIT_OVER_MAX`)

1. Imposta `page[limit]=10` e riprova. Qualsiasi richiesta con `include` è limitata a 10 record per pagina.
2. Durante la lettura delle pagine successive, mantieni gli stessi ruoli, filtri e valori di continuazione supportati. Controllare il riferimento all&#39;API Swagger prima di utilizzare una pagina più grande senza `include`.
3. Un Amministratore o un Autore non deve modificare alcuna impostazione di contenuto.

### Campo selezionato non riconosciuto (`INCORRECT_FIELD_KEY` o `INCORRECT_FIELD_VALUE`)

1. Verifica `fields[resourceType]` e i nomi dei campi selezionati nel riferimento API Swagger. Attributo letto da `attributes`. Non è automaticamente una relazione `include`.
2. Se si utilizzano campi utente personalizzati, chiedere all&#39;**amministratore** di confermare i nomi esatti e i valori consentiti. In caso di contenuto tradotto mancante, chiedi all&#39;**Autore** di controllare la voce della lingua per il corso o il programma di apprendimento.
3. Correggere la selezione o rimuoverla per controllare la risposta standard. Un errore di ortografia o di tipo risorsa deve essere corretto nella richiesta, non modificando le autorizzazioni di un Allievo.

### L&#39;ordinamento selezionato non è supportato (`INCORRECT_SORT_FIELD` o `SORT_FIELD_NOT_SUPPORTED`)

1. Utilizzare uno dei valori di ordinamento elencati per l&#39;endpoint e il ruolo. Non presumere che tutti i tipi supportino un segno meno iniziale.
2. Chiedere all&#39;**Amministratore** di controllare l&#39;iscrizione dell&#39;Allievo e all&#39;**Autore** di controllare le date dell&#39;istanza pertinenti solo quando mancano i dati previsti. Un ordinamento non elencato per l&#39;endpoint non può essere abilitato da una modifica dell&#39;interfaccia utente.
3. Scegliete un diverso ordinamento supportato. La modifica della scadenza di un corso non abilita un ordinamento non disponibile per tale endpoint o ruolo. In `/users` e nell&#39;elenco dei membri del gruppo, l&#39;ordinamento di `name` viene rifiutato a meno che l&#39;ordinamento dei nomi legacy non sia abilitato per l&#39;account.

### Impossibile combinare i filtri (`INCORRECT_FILTER`, `FILED_UNEXPECTED` o `BAD_REQUEST`)

1. Inizia con la chiamata di base e aggiungi i filtri uno alla volta. Segui le regole per gli endpoint per ID, gamification e tipi di abilità-interesse.
2. Chiedi all&#39;**Amministratore** di controllare i valori dell&#39;account utilizzati dal filtro, ad esempio i gruppi di utenti o le impostazioni di gamification.
3. Utilizzare richieste separate per selezioni incompatibili. Un&#39;impostazione dell&#39;interfaccia utente non può rendere valida una combinazione di filtri non supportata.

### Il corpo, il metodo o le intestazioni della richiesta non sono corretti (HTTP 400; potrebbero verificarsi anche altri stati HTTP)

HTTP 400 può utilizzare `Method Not Supported`, `Unsupported Media Types`, `Missing Parameter` o `Invalid format supplied for attributes/body, please check your input payload`. Correggi la richiesta in base al titolo e alle informazioni restituite.

1. Controllare il metodo HTTP, l&#39;URL, l&#39;intestazione `Accept` e l&#39;esempio di richiesta dell&#39;endpoint. Per un corpo JSON, utilizza il tipo di contenuto richiesto e il JSON valido.
2. Non spostare i parametri di query in un corpo JSON né aggiungere un wrapper `data` a un&#39;operazione flat-body. Controllare i tipi di relazione richiesti e gli ID percorso/corpo.
3. Non è richiesta alcuna modifica del contenuto Autore o Amministratore. Chiedere all&#39;**Amministratore dell&#39;integrazione** di controllare un proxy o un middleware solo se sta riscrivendo il metodo, le intestazioni o il corpo.

### Le richieste sono limitate (HTTP 429)

1. Sospendi le richieste e segui `Retry-After` quando viene restituito. Controllare se il limite dell&#39;endpoint è al minuto o all&#39;ora.
2. Chiedi all&#39;**Amministratore dell&#39;integrazione** di controllare i processi paralleli, i polling ripetuti e altre applicazioni che utilizzano lo stesso account. Ridurre le richieste parallele e utilizzare il paging o i batch entro i limiti supportati.
3. Riprova con un ritardo limitato. L’Autore non deve modificare i contenuti di apprendimento. Per una scrittura con un risultato incerto, controlla il risultato prima di inviarlo di nuovo.

### Impossibile completare la richiesta (`ERROR_OTHER`, `ERROR_INTERNAL`, `CREATION_FAILED` o HTTP 5xx)

1. Registra lo stato della risposta, il messaggio di errore e qualsiasi ID di richiesta. Rimuovi token, segreti, URL firmati e dati personali prima di condividere la diagnostica.
2. Per una risposta HTTP 5xx o un risultato sconosciuto dopo un timeout, verificare se la modifica dell&#39;utente, dell&#39;iscrizione, del livello, del ripristino o dei punti ha già avuto effetto prima di ripeterla. Un HTTP 400 con un nome di errore generico non identifica di per sé la causa. Correggere gli errori di convalida noti prima di riprovare. Alcuni esempi sono l’eliminazione di un utente sconosciuto (&quot;Impossibile trovare l’utente&quot;). e una richiesta di livello modulo il cui allievo è diverso dal percorso dell’utente. Correggi la richiesta invece di ritentarla invariata.
3. Chiedere all&#39;**amministratore** di controllare il record di destinazione e all&#39;**autore** di controllare il contenuto correlato quando il messaggio identifica un problema di contenuto. Se il problema persiste, contatta il supporto Adobe Learning Manager con la richiesta e la risposta redatta.

### Un utente esiste già o i valori di profilo richiesti non sono validi (`ERROR_GENERIC`)

1. Controllare l&#39;indirizzo e-mail, `userUniqueId` e i campi personalizzati obbligatori. Lo stesso messaggio, &quot;ID e-mail o UUID esiste già o Caratteri non validi nei campi attivi&quot;, copre un messaggio e-mail duplicato, un ID univoco duplicato e caratteri non validi nei campi attivi. Non ritentare la creazione con un&#39;ortografia diversa solo per ignorare un&#39;identità esistente.
2. Chiedi all&#39;**Amministratore** di cercare **Utenti > Interni** e **Utenti > Esterni**, ispezionare il profilo corrispondente e confermare i valori corretti del campo attivo. Coordina con il proprietario di HR, directory, CSV o connettore quando il sistema gestisce il profilo.
3. Utilizza l&#39;utente esistente e, se appropriato, un aggiornamento supportato. L’Autore non deve modificare il contenuto del corso. Dopo un timeout, verificare se l&#39;utente è stato creato prima di inviare un&#39;altra richiesta di creazione.

### Aggiornamento del profilo rifiutato o modifica non visibile

1. Associa `data.id` all&#39;ID utente dell&#39;URL e invia solo i campi supportati per il chiamante. Un Allievo può aggiornare le sue preferenze supportate, non ogni campo restituito in un profilo, e admin PATCH cambia un diverso set di campi (vedi Endpoint 8).
2. Chiedere all&#39;**amministratore** di aprire la visualizzazione **Modifica profilo** dell&#39;utente e verificare i valori desiderati, lo stato dell&#39;account corrente, i campi attivi richiesti e il sistema proprietario di tali dettagli. PATCH non modifica mai lo stato di un utente. Un valore `state` nel corpo viene ignorato.
3. Leggi nuovamente il profilo dopo l&#39;elaborazione. Se un&#39;integrazione upstream ripristina un valore precedente, risolvere il conflitto di proprietà dei dati. Non è richiesta alcuna modifica dell’Autore per un campo del profilo utente o per un errore di autorizzazione.

### Richiesta di registrazione bloccata

1. Conferma l&#39;utente di destinazione, completa `loId` e corrisponde a `loInstanceId`. Queste operazioni di iscrizione degli utenti richiedono l’accesso come amministratore; la creazione utilizza parametri di query, non un corpo JSON.
2. Chiedi all’**Amministratore** di controllare l’iscrizione dell’Allievo al corso o all’istanza del programma di apprendimento previsto e di controllare eventuali restrizioni di posto, scadenza, approvazione o account identificate dalla risposta.
3. Chiedere all&#39;**Autore** di controllare la pubblicazione, la configurazione dell&#39;istanza, il tipo di registrazione e i prerequisiti. Riprova con il flusso di lavoro supportato dopo aver confermato la configurazione desiderata. L’annullamento dell’iscrizione a risorsa formativa e il PATCH di iscrizione al di fuori del corso non vengono abilitati modificando le impostazioni dell’interfaccia utente.

### L’aggiornamento della data di accesso al corso non riesce

1. Utilizza lo stesso ID di iscrizione nell’URL e nel corpo. Specificare `attributes.lastAccessDate` come timestamp ISO 8601 valido entro `2038-01-19T03:14:07.000Z`.
2. Chiedi all’**Amministratore** di confermare l’iscrizione al corso dell’Allievo e la data di fine prevista per l’accesso al contenuto. Questo non è un timestamp visualizzato per ultimo o un aggiornamento generale di completamento.
3. Correggi la data o la destinazione nella richiesta e rileggi l’iscrizione. L’Autore non deve modificare il contenuto del corso per correggere una data non valida o un tipo di oggetto di apprendimento non supportato.

### Reimpostazione modulo rifiutata

1. Utilizza un corso e il relativo `loResourceId` corrente. In una richiesta dell’Allievo, utilizza l’ID del chiamante (altrimenti `BAD_REQUEST` &quot;ID utente non valido&quot;) e fornisci `i_qp_reset`, `i_qp_started_time` in pochi secondi e `close`. Per una richiesta di amministratore, i nomi di errore `UNENROLLED_COURSE`, `COURSE_MODULE_MISMATCH` e `MODULE_RESET_NON_EXCLUSIVE_COURSE` fanno riferimento all&#39;iscrizione mancante, a un modulo non incluso nell&#39;elenco dei moduli correnti del corso e a un corso appartenente a un programma di apprendimento o a una certificazione.
2. Chiedi all’**Amministratore** di confermare che l’Allievo è iscritto, che il modulo selezionato appartiene a quell’istanza del corso e che l’azione di ripristino è disponibile per quell’iscrizione. Verifica se il corso fa parte di un programma di apprendimento o di una certificazione e se i tentativi multipli sono disabilitati o esauriti.
3. Chiedere all&#39;**Autore** di confermare la versione del modulo e le relative impostazioni di reimpostazione/tentativi multipli. Non modificare il completamento o l’iscrizione semplicemente per ignorare una restrizione di ripristino. Controllare il tentativo corrente prima di ripetere una richiesta di ripristino incerta e leggere il corpo della risposta, non solo lo stato.

### Un livello del modulo viene rifiutato o l&#39;avanzamento non è quello previsto

1. Associa il percorso dell’Allievo alla relazione `learner` e utilizza gli ID `course`, `module` e, per l’iscrizione a più istanze, `courseInstance` corretti. Fornire i contrassegni e i punteggi completi previsti per il livello. Un Allievo con un corpo diverso dal percorso restituisce HTTP 400 (`ERROR_INTERNAL`) prima che venga scritto qualsiasi elemento. Risolvi il problema invece di riprovare.
2. Chiedi all&#39;**Amministratore** di confermare l&#39;iscrizione dell&#39;Allievo nell&#39;istanza selezionata. Chiedi all&#39;**Autore** di controllare la versione del modulo, i requisiti di completamento, i criteri di superamento e le impostazioni del gradebook, se applicabili.
3. Leggere il livello o l&#39;iscrizione elaborati prima di riprovare. L’identificatore nella risposta non è un ID livello salvato e non significa che ogni corso, abilità, distintivo e notifica sia già stato aggiornato. Se viene utilizzata l&#39;attribuzione dell&#39;origine, specificare entrambi i parametri di origine supportati.

### I punti di gamification vengono rifiutati, mancanti o duplicati

1. Per i punti esterni, invia JSON flat con `userId`, un timestamp ISO valido in `eventTime`, un numero intero `points` da 1 a 100000 e un `source` di massimo 128 caratteri. Controlla `eventTime` perché l&#39;API registra un valore non analizzabile in 1970-01-01 anziché rifiutarlo. Per riscatto, invia il valore `pointsToBeRedeemed` approvato nel corpo piatto richiesto.
2. Chiedi all’**Amministratore** di controllare le **Gamification > Impostazioni**, incluse la **Funzionalità Gamification**, l’ambito e le impostazioni di riservatezza per l’Allievo interno o esterno previsto. Confronta i punti ALM dell’Allievo con i record di premi esterni.
3. Verifica se il riconoscimento o il riscatto precedente è già stato applicato prima di inviarlo nuovamente. Mantieni il tuo riferimento di evento/conversione per evitare duplicati. Un Autore non deve modificare i contenuti di apprendimento per correggere il formato della richiesta di punti o premiare l’autorizzazione.

### Interessi sulle abilità o abilità acquisite mancanti

1. Utilizza `filter.skillInterestTypes=ADMIN_DEFINED` o `INDUSTRY_ALIGNED` per gli interessi e l’ID del chiamante per le richieste degli allievi. Leggi `userSkills` separatamente quando hai bisogno di risultati o progressi.
2. Chiedi all’**Amministratore** di controllare le definizioni delle abilità dell’account e se gli Allievi dispongono di abilità allineate al settore (in caso contrario, la richiesta restituisce `EXTERNAL_SKILLS_UNSUPPORTED`). Per un&#39;abilità acquisita, chiedi all&#39;**Autore** di controllare il livello di abilità e i crediti assegnati al contenuto completato.
3. Ripeti la lettura corretta dopo aver confermato il risultato di apprendimento. Un interesse da solo non assegna crediti né dimostra che è stato raggiunto un livello di abilità.

### Le notifiche sono mancanti o la richiesta dell&#39;utente errata non riesce

1. Usa `GET /user` e richiedi notifiche per lo stesso ID utente, anche con un token amministratore. Controllare `read`, `announcementsOnly`, `language` e i canali selezionati.
2. Chiedere all&#39;**amministratore** di controllare il pubblico della notifica o dell&#39;annuncio relativo all&#39;evento. Per informazioni sulla tempistica dei promemoria del corso, chiedi all&#39;**Amministratore** o all&#39;**Autore** di controllare gli **Avvisi di notifica** nell&#39;istanza del corso prevista.
3. Utilizzate un cursore restituito e verificate la presenza di pagine ripetute. Una modifica del ruolo dell&#39;interfaccia utente non consente a questo endpoint di leggere la cartella Posta in arrivo di un altro utente e le notifiche dell&#39;elenco non ne indicano la lettura o l&#39;invio.

### Richiesta autonoma Allievo rifiutata (avatar, calendario, aggiornamento notifiche, impostazioni o livello risorsa)

1. Controlla il corpo per l&#39;operazione. Il caricamento dell&#39;avatar richiede un oggetto JSON piatto con `imageUrl`. Un aggiornamento di notifica richiede un corpo JSON:API-style con `attributes.read`. Mark-read accetta un array JSON normale con `Content-Type: application/json;charset=UTF-8`. Un aggiornamento delle impostazioni richiede `data.id` nel formato `<userId>_setting` e un oggetto `dndSetting` con almeno un valore booleano.
2. Utilizza l’ID Allievo che ha effettuato l’accesso. Un altro utente restituisce `Unauthorized Access` per un aggiornamento delle notifiche e `USER_MISMATCH` per il contrassegno letto, un aggiornamento delle impostazioni e un livello di risorsa. Un token di amministratore non è accettato da queste operazioni.
3. Per il calendario, inviare una finestra e seguire le regole: `year` richiede `month`, `currentMonthOnly` non è combinato con `month`, `year` o `quarter` e `month` non è combinato con `quarter`. Chiedi all&#39;**Amministratore** di controllare le iscrizioni dell&#39;Allievo, l&#39;accesso al catalogo e la data di inizio finanziario. Per un errore di formato della richiesta non è necessaria alcuna modifica dell&#39;autore.

### Esempi di risposta

Utilizzare lo stato HTTP ed eventuali dettagli nella risposta per scegliere i passaggi di risoluzione dei problemi appropriati. L’esempio seguente mostra una risposta di errore. Non è necessario analizzare una risposta vuota come JSON.

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {"info": "48213"}
}
```

## Note importanti sull’utilizzo

1. Le operazioni utente dispongono di autorizzazioni diverse. Alcune sono di sola amministrazione e diverse operazioni degli allievi sono limitate alle informazioni del chiamante. Controllare ogni endpoint prima di scegliere le autorizzazioni dell&#39;applicazione.
2. **L&#39;amministratore non è un override di dati illimitato.** Le notifiche sono autonome anche durante l&#39;amministrazione:read; i controlli di proprietà record/utente sono comunque validi per iscrizioni, abilità e distintivi.
3. **Gli ambiti di lettura elencati in un&#39;operazione di reimpostazione non rendono sicura la reimpostazione.** Classificalo in base alle sue modifiche e utilizza un flusso di lavoro esplicitamente autorizzato.
4. **I modelli di lettura non sono elenchi di autorizzazioni di scrittura.** Un PATCH del profilo Allievo non può essere creato modificando i campi utente restituiti arbitrariamente.
5. **L&#39;utente corrente e l&#39;utente di destinazione sono argomenti.** /user non ha una destinazione di percorso. /users/{id} è una lettura di destinazione esplicita con controlli di visibilità.
6. **Le popolazioni interne/esterne non sono intercambiabili.** La visibilità esterna degli Allievi può essere limitata al profilo di iscrizione e POST /users crea solo INTERNAL.
7. **L&#39;individuazione degli utenti può restituire intenzionalmente risultati vuoti.** Le regole di gamification dell’account, visibilità social e popolamento possono limitare l’inserimento degli Allievi nell’elenco indipendentemente dall’autenticazione valida.
8. **I campi utente peer sono stati rediti.** Un elenco di campi condivisi nel riferimento API non garantisce agli Allievi l’accesso alla posta elettronica, all’ID univoco, ai ruoli, ai campi attivi/personalizzati, al profilo, alle impostazioni locali/al fuso orario, alla data dell’ultimo accesso o al Manager per un altro utente. La relazione dell&#39;account non viene redatta.
9. **I campi attivi sono la configurazione dell&#39;account.** I nomi e i valori dei campi, la modificabilità, gli identificatori obbligatori e la proprietà a monte sono diversi; il payload di un account non è l’elenco dei campi di un altro account.
10. **PATCH non modifica mai lo stato e i due ruoli modificano campi diversi.** Valore `state` ignorato. Admin PATCH non è un superset di Allievo PATCH e l’elaborazione asincrona condizionale dei campi è un motivo per la rilettura piuttosto che un presupposto degli aggiornamenti parziali atomici.
11. **Tutti e cinque i percorsi di registrazione degli utenti sono di sola amministrazione.** Un ID utente autonomo non li converte in endpoint Allievo.
12. **La creazione della registrazione utilizza parametri di query.** Un corpo JSON copiato da un’API diversa può essere ignorato o avere esito negativo nell’associazione.
13. **Il PATCH dell’iscrizione è solo lastAccessDate del corso.** Il campo è la data di fine per l’accesso al contenuto, non l’ultima attività, lo stato di avanzamento, punteggio o stato di completamento.
14. **Le operazioni di registrazione delle risorse formative non sono simmetriche.** L’elencabilità o la possibilità di creazione tramite un percorso di iscrizione generico non rende supportata l’annullamento dell’iscrizione come risorsa formativa.
15. **Più istanze richiedono un&#39;identità esplicita.** Un’iscrizione agli oggetti di apprendimento primari non è la cronologia completa di più istanze. L’attribuzione a livello di modulo richiede courseInstance per l’iscrizione a più istanze. Un&#39;iscrizione aggiuntiva richiede `allowMultiEnrollment=true` nell&#39;operazione di amministrazione, ha un proprio ID di registrazione e non è presente nell&#39;elenco predefinito. La rimozione dell’iscrizione primaria può promuoverne un’altra.
16. **La reimpostazione del modulo è specifica per il corso e il ruolo.** L’Allievo controlla che i punti di riferimento API facoltativi siano obbligatori in pratica; l’Amministratore reimposta i corsi che fanno parte di un programma di apprendimento o di una certificazione.
17. **Il livello del modulo non è parziale.** I contrassegni/punteggi mancanti diventano falsi/zero. Creazione dello stato desiderato completo e utilizzo delle relazioni esatte corso/modulo/istanza del corso.
18. **La risposta relativa al livello fa eco alla richiesta.** Il suo identificatore non è un ID livello salvato, una trascrizione ricalcolata o una prova che ogni distintivo, abilità o notifica downstream sia immediatamente visibile.
19. **Gli interessi non sono obiettivi.** skillInterests e userSkills rispondono a domande diverse; il supporto allineato al settore è una dipendenza e il tipo di interesse è obbligatorio.
20. **La paginazione dell&#39;elenco di distintivi differisce in base al ruolo.** Scostamento Allievo, cursore Amministratore; i distintivi per LO sono solo amministratore e riportano &quot;nessun riconoscimento&quot; come HTTP 400. Nessun cursore deve essere descritto come una posizione salvata per una sincronizzazione successiva.
21. **Le asserzioni non sono download.** assertionUrl punta a JSON, non a un&#39;immagine o a un PDF eseguito i baking. La grafica è una definizione di distintivo, non automaticamente una credenziale scaricabile specifica dell’Allievo.
22. **Il GET di notifica è di sola lettura.** Non contrassegna i messaggi di lettura o invio; un flusso di notifica non è un libro contabile di completamento/riconoscimento canonico.
23. **I cursori di notifica non validi possono ripetere i dati.** Un cursore non numerico viene reimpostato sulla prima pagina; controlla localmente e rileva la continuazione ripetuta.
24. **Gli errori di ambito/visibilità possono essere 400.** Non tutte le condizioni adiacenti all’autorizzazione utilizzano 401 e i record mancanti in genere non utilizzano 404.
25. **Le forme della risposta di errore variano.** Gestisce codice/titolo/origine di primo livello, diagnostica dei metadati, operazioni di scrittura riuscite vuote e gateway non JSON.
26. **Gli estremi delle pagine pubblicate e il comportamento effettivo possono differire.** Usate 10 in modo portatile; alcuni elenchi accettano fino a 100 senza inclusione e qualsiasi richiesta con inclusione è limitata a 10. Gli ID batch rimangono separati.
27. **Le tariffe hanno unità.** 500 rph è molto più stretto di 500 rpm. Non creare un’esportazione per utente in parallelo come se ogni endpoint condividesse una quota.
28. **Gli eventi di punti esterni sono sensibili ai duplicati.** In questo caso non viene stabilita alcuna proprietà di tipo chiave/ID evento per la prevenzione dei duplicati; la marca temporale/l&#39;origine non sono una garanzia di deduplicazione.
29. **Il riscatto non è un metodo di impostazione del saldo totale.** Mantieni l’approvazione/evasione della ricompensa e un registro di elaborazione; non utilizzare valori negativi/ambigui come API di reimpostazione dei punti.
30. **L&#39;eliminazione non è stata eseguita.** La rimozione degli utenti è una cancellazione temporanea e non una promessa di cancellazione irreversibile di identità, report, apprendimento storico o ogni sistema connesso.
31. **La creazione non è stata completata.** Un record creato non è una prova di verifica e-mail, accesso, onboarding completato o autorizzazione automatica ai contenuti.
32. **L&#39;individuazione dell&#39;account di posta elettronica non è un&#39;autenticazione.** Un&#39;associazione account non stabilisce un utente connesso né autorizza la lettura del profilo di quella persona.
33. **I riconoscimenti configurati e quelli effettivamente ottenuti differiscono.** Un distintivo o un’abilità nella configurazione di un corso non è una prova che l’utente se l’è meritato; la scrittura di un livello può avere effetti a valle regolati dalle regole di completamento.
34. **I modelli di lettura ritardati richiedono controlli dei risultati.** Non è necessario che l’elaborazione dei campi dell’account, i report, la cache e i risultati raggiunti vengano aggiornati tutti contemporaneamente; in questa sezione non viene pubblicato alcun impegno di propagazione universale.
35. **Le operazioni autonome degli Allievi sono di soli Allievi.** Avatar, calendario, dettagli delle notifiche, aggiornamento delle notifiche, lettura del contrassegno, impostazioni e letture di livello risorsa (endpoint da 26 a 34) non sono disponibili nel contesto di amministrazione. Un token di amministratore non può agire per conto di un Allievo tramite il token.
36. **Alcune delle nuove scritture non restituiscono alcun corpo.** L&#39;aggiornamento delle notifiche e il valore mark-read restituiscono HTTP 204. Il caricamento e la rimozione dell’avatar restituiscono la risorsa utente e l’aggiornamento delle impostazioni ne restituisce l’impostazione. Non richiedere JSON da un 204.
37. **Mark-read non è JSON:API.** A differenza delle altre operazioni di scrittura in questa guida, richiede una matrice JSON normale con il tipo di contenuto `application/json`.
38. **Il calendario è una finestra, non un feed.** Non ha paging; scegli un mese, un trimestre, un anno con il mese o il mese corrente. Un elenco vuoto non prova alcuna sessione.

### Comportamento dell’interfaccia utente e comportamento dell’API

| Osservazione dell’interfaccia utente | Interpretazione API | Azione corretta |
| --- | --- | --- |
| L’Amministratore può creare profili di registrazione esterni | POST /users accetta comunque solo INTERNAL | Utilizzo del flusso di lavoro di onboarding esterno supportato |
| L’interfaccia utente mostra il nome di un collega | Il profilo dell’Allievo può ancora redigere i campi e-mail/personalizzati | Rendering dei campi facoltativi e rispetto della privacy degli altri utenti |
| L&#39;utente può modificare le preferenze di profilo selezionate | Learning PATCH non è una modifica arbitraria del profilo di amministratore | Utilizza il set di campi specifici del ruolo e la funzionalità di aggiornamento automatico configurata |
| L’interfaccia utente offre molte azioni di iscrizione | Questi percorsi hanno ambiti di amministrazione e limitazioni specifiche del tipo | Utilizza l&#39;operazione autorizzata effettiva e convalida l&#39;identità dell&#39;istanza |
| L’interfaccia utente visualizza l’attività &quot;ultimo accesso&quot; | Data di fine dell’accesso per l’iscrizione API lastAccessDate | Usa un campo attività/report supportato separatamente per l’ultima visualizzazione |
| L’Allievo rileva più tentativi | Controlli di reimpostazione Allievo per gestire chiusura/nuovo comportamento dei tentativi | Usa secondi di epoca reale e correggi la precedenza di chiusura |
| L’amministratore ha un’opzione di ripristino | L’iscrizione al corso/il modulo/la versione e i controlli del programma di apprendimento o della certificazione possono ancora rifiutare la chiamata API | Verifica i prerequisiti prima di offrire il ripristino |
| L’interfaccia utente mostra un’abilità come interesse | Può non essere raggiunto e può non avere una dataRaggiunto | Leggi skillInterest separatamente da userSkills |
| L’interfaccia utente scarica un PDF/immagine badge | userBadge restituisce l&#39;URL dell&#39;asserzione e la definizione correlata | Non sostituire il JSON dell’asserzione per il download dell’interfaccia utente |
| L&#39;amministratore può visualizzare i dati dell&#39;organizzazione | L&#39;endpoint delle notifiche controlla ancora l&#39;ID utente automatico | Non creare un proxy di posta in arrivo utente arbitrario |
| L’interfaccia utente aggiorna una visualizzazione punti/premi | Il premio esterno e il riscatto sono scritture distinte | Mantieni un giornale di registrazione eventi/riscatti e controlla il risultato di risultati ambigui |
| Gestione eliminazione/rimozione interfaccia utente | L’utente DELETE è un flusso di lavoro di eliminazione non documentato, ma un’eliminazione temporanea | Seguire il ciclo di vita/le azioni di conservazione supportate |

## Creare flussi di lavoro comuni

### Dashboard e profilo Allievo autenticato

1. Bootstrap l&#39;identità con GET /user e mantieni il contesto effettivo del chiamante/account.
2. Recupera i dati di self-badge, abilità di interesse, abilità, gruppo e notifica utilizzando la paginazione specifica del ruolo di ogni endpoint e i filtri richiesti.
3. Distinguere l&#39;interesse dai risultati e dalla definizione del distintivo dai premi ottenuti.
4. Esegui normalmente il rendering dei campi mancanti/redatti e degli elenchi vuoti; analizza gli errori di caricamento parziale.
5. Aggiorna solo le preferenze dell’Allievo supportate tramite PATCH /users/{id} utilizzando l’ID del chiamante; rilegge i valori interessati dall’elaborazione dei campi asincroni/configurati.

**Dipendenze:** Allievo autenticato con licenza, funzionalità dell’account, interessi/gruppi/contenuti configurati. **Evitare:** credenziali di amministratore nel codice del browser, selettori utente arbitrari, schema di paginazione copiato ovunque e campi attività/obiettivi compilati.

### Provisioning interno-utente controllato

1. Determinare l’origine dell’identità autorevole e una mappatura stabile della persona sul lato dell’integrazione.
2. Build POST /users senza data.id e i valori INTERNAL/name/email richiesti, oltre ai campi supportati obbligatori per l&#39;account.
3. Al termine, persistere l&#39;ID ALM restituito. Esegui aggiornamenti di manager/campo/profilo supportati separatamente solo se autorizzati e di proprietà di questa integrazione.
4. Dopo un timeout, verificare se il record esiste già prima di riprovare. Non cambiare in modo casuale l’indirizzo e-mail/UUID per &quot;far funzionare la creazione&quot;.
5. Verificare separatamente la registrazione, l&#39;accesso o l&#39;autorizzazione; una risorsa utente restituita non completa tutte le attività di inserimento.

**Dipendenze:** criteri active-field/unique-ID, manager valido, proprietà connettore identità, autorizzazioni OAuth. **Evitare di:** trattare POST come un componente aggiuntivo o un&#39;API di registrazione esterna.

### Controllo dell&#39;elenco amministrativo e dei gruppi

1. Usa le letture utente amministratore e membro del gruppo; mantieni separate le richieste di directory e filtro gamification.
2. Attraversa le pagine con i limiti di continuazione/scostamento supportati effettivi e l’ordinamento ID corrente.
3. Confronta l’appartenenza a un gruppo e lo stato dell’utente senza sommare i duplicati come singoli utenti.
4. Gestisce le modifiche del ciclo di vita e i record eliminati/nascosti deliberatamente; non chiamare un&#39;analisi di lettura un feed di eliminazione duraturo.
5. Redigi i campi personali/personalizzati in registri/esportazioni e accesso al report dell&#39;ambito.

**Dipendenze:** ID gruppo validi, autorizzazioni account, criteri di conservazione/privacy. **Evitare:** un&#39;esportazione della directory degli Allievi, i presupposti per l&#39;ordinamento dei nomi obsoleti e il trattamento dei gruppi di sola lettura come direttamente modificabili.

### Assegnare un corso e verificare l’iscrizione effettiva alle istanze

1. Scopri il corso previsto e le relative istanze tramite le API dei contenuti.
2. Convalida i criteri di assegnazione e utente/account di destinazione; scegli in modo esplicito il comportamento allowMultiEnrollment. Utilizzare `true` solo per aggiungere un&#39;iscrizione in una seconda istanza per un Allievo che ha già un&#39;iscrizione primaria attiva nel corso.
3. POST i parametri della query di registrazione amministratore.
4. Mantenere in vita l’ID di iscrizione restituito, rileggerlo con learningObject/loInstance incluso e controllarne lo stato effettivo.
5. Controllare l&#39;iscrizione corrente prima di inviare nuovamente un&#39;assegnazione ambigua. Separa il completamento del corso, i voti e le modifiche alla scadenza per l’accesso ai contenuti dall’assegnazione.

**Dipendenze:** pubblicazione, configurazione istanza, validità utente, postazioni/scadenze/criteri, configurazione di più iscrizioni. **Evitare:** ID di istanza individuati e 200 come prova di una nuova iscrizione completata.

### Modificare la finestra di accesso a un corso

1. Leggi l’iscrizione dell’utente corretto e conferma che la destinazione è un’iscrizione a un corso.
2. Ottenere l’approvazione per la data di fine prevista per l’accesso al contenuto.
3. LastAccessDate PATCH con URL/ID corpo corrispondente e un timestamp ISO valido entro il massimale 2038.
4. Leggi indietro la data; non dedurre una modifica a completamentoScadenza o ultima attività visualizzata.

**Dipendenze:** autorizzazione account e criteri di accesso previsti. **Evitare:** campi arbitrari di avanzamento/completamento e destinazioni non del corso.

### Inserimento livello modulo esterno

1. Associa l’Allievo esterno, il corso, l’istanza del corso e il modulo alle identità esatte delle risorse di livello supportate.
2. Leggi/costruisci lo stato completo del contrassegno/punteggio/timestamp previsto; non emettere payload parziali di solo punteggio.
3. Specifica le relazioni Allievo/modulo/corso e l’istanza richiesta per l’iscrizione a più istanze.
4. Pubblica con attribuzione origine autorizzata solo quando sono necessari entrambi i parametri di origine supportati.
5. Verifica iscrizione/livello/reporting dopo l’elaborazione; il payload/ID della risposta non è una trascrizione ricalcolata autorevole.

**Dipendenze:** iscrizione, versione del contenuto corretta, regole di completamento/gradebook, autorizzazioni di scrittura. **Evitare:** tentativi non vedenti, istanza errata e trattamento dell&#39;inserimento di livelli come scelta rapida da tastiera di rilascio di distintivi.

### Flusso di lavoro di supporto per la reimpostazione sicura

1. Verifica l’Allievo/l’iscrizione, la versione della risorsa o del modulo del corso, il tentativo corrente e i criteri di reimpostazione consentiti.
2. Distingue i nuovi controlli tentati dall’Allievo da quelli ripristinati dall’amministrazione.
3. Per il flusso degli Allievi, specifica i secondi dell’epoca reale e i booleani espliciti; comprendi la precedenza ravvicinata.
4. Per il flusso di amministrazione, controlla la restrizione del programma di apprendimento/corso di certificazione e le impostazioni dei tentativi (tentativi multipli disattivati o esauriti).
5. Confermare l’avanzamento/il risultato del tentativo prima di qualsiasi ripetizione; conservare una traccia di audit con intento di ripristino approvato redatto.

**Dipendenze:** destinazione solo del corso, registrazione valida, configurazione account/reimpostazione contenuto/tentativo. **Evitare:** trattando il ripristino come di sola lettura a causa degli ambiti di lettura e delle marche temporali create.

### Bridge di eventi di gamification esterno

1. Convalida degli eventi esterni attendibili utilizzando un ID di evento esterno stabile nel sistema.
2. Gestione di un registro duraturo di deduplicazione/elaborazione; registrazione esatta di Allievo, tempo, punti e origine.
3. Invia un JSON semplice con tutti e quattro i campi, punti interi 1..100000, caratteri di origine &lt;=128 e un timestamp di evento valido convalidato dall’utente (l’API accetta un tempo non analizzabile).
4. Contrassegna i risultati incerti per i controlli dei risultati anziché riprodurli immediatamente.
5. Separa i premi in punti da quelli per il riscatto, il punteggio nativo delle attività, le abilità, i distintivi e il completamento dell’apprendimento.

**Dipendenze:** autorizzazione premio, configurazione gamification account, Allievo di destinazione valido. **Evitare:** presupponendo che source+timestamp sia una chiave di prevenzione dei duplicati supportata dal server.

### Riscatto del premio autorizzato

1. Autentica/autorizza il richiedente e ricompensa la selezione su un backend affidabile.
2. Controlla la policy per saldi/conti supportati e crea il tuo record dell&#39;intento di riscatto.
3. Invia il campo pointsToBeReeded obbligatorio in Admin:write.
4. Accetta una risposta vuota corretta; controlla l’evasione e punti i risultati tramite il flusso di lavoro supportato.
5. Non riscattare mai due volte dopo un timeout senza verificare se è stata applicata l&#39;azione precedente.

**Dipendenze:** criteri di ricompensa/bilanciamento, amministrazione sicura, conservazione dei record e requisiti di privacy. **Evitare:** ID utente arbitrari forniti dal client, trucchi con punti negativi o un risultato previsto non incluso nel riferimento API.

### Condivisione delle credenziali senza esporre la directory utente

1. Utilizza le letture Autonomo/Amministratore autorizzato per risolvere il badge utente effettivo e la definizione.
2. Add include=Allievo solo quando è richiesto e consentito un nome autorizzato.
3. Associa un riferimento di condivisione a un Allievo/riconoscimento autorizzato; pubblica solo i campi di visualizzazione approvati.
4. Supporto della scadenza/revoca e utilizzo della verifica dell&#39;emittente/del fornitore per la validità.
5. Non esporre un proxy di token di amministratore anonimo o un feed Allievo generico; verifica che la condivisione esterna prevista sia supportata.

**Dipendenze:** consenso, riconoscimento legittimo, controlli sulla privacy, verifica del provider. **Evitare:** divulgazione completa degli utenti inclusi, presupposti di asserzione come PDF e ID di riconoscimento pubblico illimitati.

### Elabora le notifiche di un Allievo

1. Elenca le notifiche per l’Allievo che ha effettuato l’accesso (endpoint 22), ad esempio con `read=false`, e conserva gli ID restituiti.
2. Aprire una notifica in base al proprio ID (endpoint 29) quando l&#39;applicazione richiede il messaggio completo e i relativi riferimenti.
3. Quando l’Allievo legge o agisce su di esso, invia `PATCH` (endpoint 30) con `read` e, se pertinente, `actionTaken`. Per cancellare un batch, invia un `PUT` (endpoint 31) con una matrice JSON di ID.
4. Elenca nuovamente le notifiche con `read=false` per confermare il risultato. Considera HTTP 204 come un successo e non analizzare un corpo.

**Dipendenze:** un token Allievo con `learner:read` e `learner:write` e l&#39;ID dell&#39;Allievo che ha effettuato l&#39;accesso da `GET /user`. **Evitare:** un token di amministratore, un ID utente nel percorso dei dettagli della notifica e una richiesta di contrassegno lettura per ogni notifica.

## Risoluzione dei problemi e preparazione per l’avvio

### Tabella per la risoluzione dei problemi

| Sintomo | Probabile spiegazione/azione |
| --- | --- |
| La richiesta di iscrizione degli Allievi non riesce anche con il proprio ID | Questi cinque percorsi di iscrizione degli utenti sono di sola amministrazione |
| Le notifiche per l’amministratore non vengono inviate a un altro utente | Il controllo di sola persona si applica a entrambi i ruoli |
| /users restituisce un elenco di allievi vuoto | La visibilità può dipendere dalla gamification/social e dalla popolazione degli utenti; non è un errore automatico del token |
| E-mail/ruoli/manager di un altro utente mancante | Reazione tra pari dell’Allievo: l’elenco dei campi condivisi non garantisce tali valori. |
| query utente id non riuscita | Batch > 10 o combinato con filter/userId; separa la ricerca diretta dalle viste di gamification. Ogni valore deve essere un ID utente, un indirizzo e-mail:<address> o uuid:<unique ID>, con : codificato come %3A nell&#39;URL |
| gamificationAll non riesce come amministratore | È disponibile solo nel contesto dell’Allievo, nonostante sia incluso nell’elenco dei campi Amministratore |
| L&#39;ordinamento dei nomi non riesce | Rifiutato per impostazione predefinita; usa id/-id se pubblicato |
| Lo scostamento grande non riesce | /users offset tetto (500 per impostazione predefinita, può differire per account); utilizzare cursor paging con sort=id per gli amministratori |
| La creazione dell&#39;utente non riesce con EXTERNAL | Funzionamento solo INTERNO; utilizzo della funzione di onboarding esterna supportata |
| La creazione minima di utenti non riesce | Campi attivi obbligatori per l’account, UUID, collisione di identità, manager o criteri a monte |
| Le modifiche al profilo scompaiono in seguito | Un’altra sorgente HR/directory/connettore potrebbe possedere e sovrascrivere campi |
| L’Allievo PATCH ignora i campi di amministrazione copiati | Sottoinsieme modificabile stretto; il modello leggibile non è un elenco di campi approvati in scrittura |
| PATCH non ha modificato lo stato dell&#39;utente | PATCH ignora lo stato. Impossibile modificare lo stato con questa operazione |
| I campi attivi aggiornati non vengono riflessi immediatamente | Elaborazione/cache asincrona condizionale; rilettura senza presupporre un ritardo fisso |
| L&#39;utente DELETE ha esito positivo, ma l&#39;analisi JSON non riesce | Contenuto esplicito 204/no nell’API |
| L’utente DELETE restituisce 400 &quot;Impossibile trovare l’utente&quot;. | ID utente sconosciuto; la condizione non è temporanea, quindi correggere l&#39;ID |
| L’annullamento dell’iscrizione non restituisce alcun dato | Un corpo vuoto riuscito può essere normale; non richiede dati JSON:API |
| l’annullamento dell’iscrizione a jobAid non riesce | Esplicitamente non supportato da questa API |
| Corsi mancanti nell’elenco di iscrizione degli amministratori | Per impostazione predefinita, vengono nascosti i corsi seguiti tramite le iscrizioni al programma di apprendimento o alla certificazione e i programmi di apprendimento nidificati in un altro; è possibile che manchino anche le iscrizioni aggiuntive create con allowMultiEnrollment=true |
| Il PATCH di iscrizione di punteggio/avanzamento non esegue alcuna operazione | La modifica supportata è solo lastAccessDate del corso |
| lastAccessDate ha un aspetto diverso dall&#39;ultima attività dell&#39;interfaccia utente | Indica la data di fine dell&#39;accesso al contenuto, non l&#39;ultima visualizzazione |
| Data PATCH iscrizione rifiutata | Formato ISO richiesto/limite superiore 2038-01-19T03:14:07.000Z |
| La reimpostazione non riesce senza valori booleani/tempo dell’Allievo | Il riferimento API li contrassegna come facoltativi, ma le richieste degli allievi li richiedono |
| Reimposta rifiuta un corso visibile | Registrazione/modulo/versione, destinazione non prevista per il corso o limitazione al programma di apprendimento/certificazione |
| Intervallo tentativi errato dopo il ripristino | Inviati millisecondi anziché secondi, tempo generato o precedenza di chiusura non compresa |
| L’elenco delle abilità e degli interessi ha esito negativo | Il filtro richiesto ADMIN\_DEFINED/INDUSTRY\_ALIGNED manca o la funzione è disabilitata |
| Gli interessi esistono ma nessuna data di conseguimento delle abilità | L’interesse non viene raggiunto; analizza le abilità degli utenti separatamente |
| Il paging dell&#39;elenco di distintivi differisce in base al token | Differenza Allievo/cursore Amministratore |
| La chiamata al badge per LO restituisce 400 &quot;Nessun badge utente esistente...&quot; | L’utente non ha alcun riconoscimento per quell’oggetto di apprendimento o loId non ha il prefisso di tipo (ad esempio corso:77341) |
| L’asserzione badge scarica JSON | Previsto; non è un’immagine/PDF eseguita i baking |
| Abilità utente/ID badge rifiutato in Admin | Il record deve ancora appartenere all&#39;utente o account di destinazione |
| Ripetizione della prima pagina di notifica | Un cursore non numerico viene azzerato; convalida e rileva le ripetizioni |
| La richiesta di calendario restituisce 400 | `year` richiede `month`; `currentMonthOnly` non è combinato con `month`, `year` o `quarter`; `month` non è combinato con `quarter`; una finestra con più di 2 anni di anticipo viene rifiutata |
| L&#39;elenco dei calendari è vuoto | Un elenco vuoto non dimostra l’assenza di sessioni: controlla la finestra, `filter.catalogIds`, `filter.allSessions` e le iscrizioni dell’Allievo |
| Il caricamento dell&#39;avatar restituisce 400 con `Missing attribute imageUrl in the request body` | Invia un oggetto JSON flat con un oggetto `imageUrl` non vuoto |
| Il PATCH di notifica o il parametro mark-read non restituisce alcun corpo | HTTP 204 è la risposta corretta; non analizzare JSON |
| Mark-read o aggiornamento delle impostazioni rifiutato con mancata corrispondenza utente | Utilizza l’ID dell’Allievo che ha effettuato l’accesso; per le impostazioni, `data.id` è `<userId>_setting` |
| Non viene creata un’iscrizione aggiuntiva | Administrator POST richiede `allowMultiEnrollment=true`, un&#39;iscrizione primaria attiva in un&#39;altra istanza, un corso che consente l&#39;iscrizione multipla e un&#39;istanza che attiva immediatamente l&#39;iscrizione |
| Evento di notifica assente | Canale/configurazione/generazione/filtro/cronologia non è una garanzia completa della cronologia di apprendimento |
| I contrassegni e i punteggi dei ripristini di scrittura per livello non sono previsti | Campi omessi mappati su false/zero; stato di costruzione completo previsto |
| Il livello ha restituito un ID ma il completamento a valle differisce | La risposta riprende la richiesta; controlla l’iscrizione/livello/report elaborati |
| Grado a più istanze applicato al contesto errato | Identità del modulo o dell’istanza di corso mancante o errata |
| Punti riscattati/esterni duplicati | La richiesta ambigua è stata riprodotta senza controlli dei risultati; nessuna prevenzione dei duplicati è stabilita nel riferimento API |
| I punti esterni mostrano una data del 1970 | L’API accetta un eventTime non analizzabile e lo registra al 1970-01-01; impone una rigorosa convalida dell’input locale |
| Rifiutato corpo punti esterni | Forma piatta, tutti e quattro i campi, numero intero 1..100000, origine &lt;=128, stringa userId e origine |
| Svuota completata erroneamente per errore | Endpoint senza corpo della risposta; decodificare il corpo solo se non vuoto |
| 400 usati invece dei 404/409 previsti | Mappatura degli errori delle applicazioni; analisi del codice/titolo/origine/meta disponibile |
| Client di arresti anomali di errore del gateway non JSON | Mantieni stato/diagnostica redatta prima di analizzare le ipotesi |
| L’esportazione per amministratori viene limitata rapidamente | Verifica di rph rispetto a rpm e quote condivise; richieste di spazio |

### Prima di andare in diretta

Utilizza il seguente elenco di controllo in un account di prova che rappresenta i flussi di lavoro Allievo e Amministratore desiderati.

- [ ] Correggere l’account locale, le autorizzazioni OAuth/i ruoli effettivi e l’utilizzo degli Allievi con licenza.
- [ ] Allievi interni ed esterni separati, inclusi diversi profili esterni, più esempi di Autore/Istruttore, ove rilevante per la visibilità.
- [ ] Profilo autonomo, profilo peer consentito, peer nascosto, profilo amministratore e controlli di redazione dei campi sensibili.
- [ ] gruppi validi/non validi, gruppi derivati da regole/sola lettura, gruppi di destinazione dell&#39;annuncio e almeno due pagine di utenti/membri.
- [ ] Ricerca utente con ID per ID utente, e-mail:<address> e uuid:<unique ID>, incluso un elenco misto e un valore sconosciuto.
- [ ] utente con campi attivi o identificatori obbligatori, identità duplicata, e-mail non valida, ID fornito non consentito e rifiuto ESTERNO.
- [ L’amministratore ] e l’Allievo hanno approvato l’elenco dei campi, hanno un percorso/ID corpo non corrispondente, hanno confermato che PATCH non cambia stato, ha sincronizzato a monte la proprietà e ha ripreso il comportamento.
- [ Utente di ] DELETE in uno staffaggio usa e getta, gestione prevista 204 e criteri di rimozione/conservazione separati in modo esplicito.
- [ ] La registrazione a Corso/Programma di apprendimento/Certificazione/JobAid viene letta con tipi di LO espliciti; il comportamento predefinito del corso è stato verificato.
- [ ] ID LO/istanza validi e non corrispondenti; proprietà esatta dell&#39;utente/della registrazione; selezione della registrazione a più istanze.
- [ ] corso di DELETE per l&#39;iscrizione rispetto a JobAid non supportato; gestione delle risposte senza esito positivo.
- [ ] Aggiornamento di lastAccessDate del corso, formato non valido, limite superiore a 2038, convalida dell&#39;uguaglianza corpo/URL e rifiuto di destinazioni non rientranti nel corso.
- [ ] Allievo reimpostato con valori booleani/secondi richiesti, priorità di chiusura, registrazione non valida, versione/modulo corretta e restrizioni di certificazione/programma di apprendimento dell’amministratore.
- [ ] ADMIN\_defined e enabled/disabled INDUSTRIA\_ALIGNED domande di interesse, limitazioni di se stessi e interesse rispetto alla distinzione tra abilità acquisite.
- [ ] Scostamento del badge Allievo e cursore del badge Amministratore; batch di abilità/riconoscimenti validi e proprietari errati; chiamata del badge per LO con uno loId prefisso, con e senza un riconoscimento.
- [ Confronto tra il comportamento di notifica di ] e quello di altri utenti in entrambi i ruoli, filtri di canale, localizzazione, cursori non validi/ripetuti e pagina terminale vuota.
- [ ] Operazioni autonome degli Allievi: caricamento e rimozione di avatar, finestre del calendario e maiuscole/minuscole negli elenchi vuoti, dettagli delle notifiche, aggiornamento e contrassegno lettura (204, corpo semplice della matrice), aggiornamento parziale delle impostazioni DND e livello di risorsa per il chiamante e per un altro utente.
- [ ] Più iscrizioni: amministratore `allowMultiEnrollment=true` e `false`, iscrizione esistente nell&#39;istanza richiesta, rimozione di un&#39;iscrizione aggiuntiva e dell&#39;iscrizione primaria e rimessa in vendita degli ID in seguito.
- [ ] Tipi di risorse/relazioni di livello modulo, istanza obbligatoria, contrassegni/punteggi completi, attribuzione di origine accoppiata e controlli dei risultati a valle.
- [ ] Punti esterni 1 e limiti 100000; punti zero/negativi/stringa/float/oversize, un tempo non analizzabile (registrato in 1970-01-01), sorgente mancante, origine >128 e recupero di eventi duplicati.
- [ Flusso di lavoro di convalida/bilanciamento del point-redemption ], prevenzione duplicati, risposta vuota e controlli dei risultati di timeout ambiguo.
- [ ] Includi/profondità/capilettera pagina, modalità facoltativa maggiore senza inclusione, convalida rigorosa del filtro locale e diagnostica del carico parziale.
- [ ] Riesecuzione delle quote, Riprova dopo, errori di rete, esito positivo vuoto, errori non JSON e nessuna ripetizione di scrittura automatica.
- [ ] Nessun token al portatore/segreto client/oggetto personale completo in bundle client, log, URL, analisi o condivisioni pubbliche.

## Domande frequenti

**Un amministratore può chiamare ogni endpoint per ogni utente?**
N. L&#39;elenco delle notifiche è di sola lettura anche con l&#39;amministratore :read. La proprietà del record/account e altri controlli degli endpoint sono ancora validi. L’individuazione dell’account non richiede un controllo di autenticazione e non offre funzionalità di amministrazione aperta.

**Come si iscrive un Allievo a una seconda istanza dello stesso corso?**
Utilizzare l&#39;operazione di registrazione amministratore (endpoint 10) con l&#39;ID dell&#39;altra istanza e `allowMultiEnrollment=true`. Il corso deve consentire l’iscrizione multipla e l’iscrizione principale dell’Allievo deve essere attiva. L’elenco predefinito non restituisce l’iscrizione aggiuntiva, quindi mantieni l’ID restituito dalla richiesta.

**L’applicazione può modificare l’avatar o le impostazioni di notifica di un Allievo?**
Sì, solo in un token Allievo. Utilizzare `POST /avatar` con `imageUrl`, `DELETE /avatar` e `PATCH /userSettings` per le impostazioni di posta elettronica non disturbare. I token di amministratore non sono accettati da queste operazioni.

**L&#39;operazione del calendario restituisce ogni sessione a cui è iscritto l&#39;Allievo?**
Non per impostazione predefinita. Restituisce la prima sessione di ogni corso nella finestra scelta, a meno che tu non imposti `filter.allSessions=true`. Scegliere un mese, un trimestre, un anno con il mese o il mese corrente, perché l&#39;operazione non ha paging.

**Un Allievo può utilizzare i percorsi di iscrizione qui per l’iscrizione autonoma?**
N. Le operazioni /users/{id}/enrollments sono di sola amministrazione. In alternativa, utilizza il flusso di lavoro di iscrizione degli allievi documentato separatamente.

**/users/{id} indica sempre l&#39;utente corrente?**
N. /user risolve il chiamante corrente. /users/{id} identifica una destinazione esplicita soggetta a visibilità e /users/{id} PATCH dispone di autorizzazioni specifiche per il ruolo.

**Posso cercare gli utenti tramite indirizzo e-mail o ID univoco invece dell&#39;ID utente?**
Sì. In GET /users, ogni valore in `ids` può essere un ID utente, `email:<email address>` o `uuid:<unique ID>` e i moduli possono essere combinati in una richiesta di un massimo di 10 valori. Codifica `:` come `%3A`, `,` come `%2C` e `@` come `%40` nell&#39;URL (vedere gli esempi nell&#39;endpoint 3).

**Perché un Allievo può vedere il nome di un collega ma non l’indirizzo e-mail o il manager?**
Alcuni campi del profilo personale non sono disponibili in una visualizzazione Allievo di un altro utente. Visualizza i campi consentiti restituiti dall’API e escludi le informazioni private dalle pagine pubbliche.

**È possibile creare POST/utenti esterni?**
Operazione non eseguita. Richiede userType=INTERNAL. La registrazione/provisioning esterno utilizza il flusso di lavoro/configurazione separato supportato.

**L&#39;esempio di creazione utente a tre campi è sufficiente per ogni account?**
Fornisci `name`, `email` e `userType=INTERNAL`, più eventuali valori di profilo aggiuntivi richiesti per il tuo account. Chiedi all’Amministratore di confermare i campi attivi richiesti, gli identificatori univoci e le informazioni sul manager.

**Profile PATCH è una matrice di patch JSON o una modifica arbitraria restituita dall&#39;utente?**
Nemmeno. Utilizza un payload di dati/id/tipo/attributi utente, abbina l’ID percorso e rispetta i campi modificabili del ruolo. I campi sconosciuti/di sola lettura e i valori null non sono garantiti con i comandi &quot;set/clear&quot;.

**PATCH può modificare lo stato di un utente?**
N. Un valore `state` nel corpo viene ignorato, pertanto l&#39;attivazione, la sospensione o la disattivazione di un utente non è possibile tramite questa operazione.

**I PATCH di iscrizione possono contrassegnare un corso completato?**
Non è stata stabilita alcuna scrittura di completamento generale. L’API modifica solo il corso lastAccessDate (data di fine dell’accesso al contenuto), con il limite superiore documentato.

**Perché alcune operazioni di scrittura riuscite non hanno un oggetto dati?**
Diverse operazioni non restituiscono alcun corpo o un corpo del servizio non elaborato anziché una risorsa JSON:API e l&#39;utente DELETE restituisce esplicitamente 204. Un requisito di risposta JSON:API generico non è corretto per tali operazioni.

**Perché l&#39;elenco moduleResetPost legge le autorizzazioni?**
L&#39;operazione cambia ancora l&#39;avanzamento. Utilizza un flusso di lavoro di ripristino approvato e chiedi all’Amministratore di integrazione di confermare le autorizzazioni dell’applicazione prima di abilitarla nell’applicazione.

**Le booleane di reimpostazione dell’Allievo sono facoltative?**
Il riferimento API li contrassegna come facoltativi, ma le richieste degli Allievi richiedono i\_qp\_reset, i\_qp\_started\_time e close. Il tempo è di epoch secondi e la chiusura ha la precedenza sull&#39;avvio di un nuovo tentativo.

**UserModuleGrade conserva i valori omessi?**
Non è sicuro. I contrassegni omessi vengono impostati su false e i punteggi omessi su zero. Non è un PATCH parziale; prepara e verifica lo stato completo previsto.

**Quale formato di richiesta utilizzare per un livello di modulo?**
Utilizza `type=userModuleGrade` con le relazioni Allievo, Corso e Modulo nell’esempio. Includi `courseInstance` per l&#39;iscrizione a più istanze.

**Perché skillInterest e userSkills differiscono?**
Uno esprime interesse; l’altro tiene traccia dei progressi e dei risultati specifici dell’utente. Un interesse non deve necessariamente avere un record o una data di abilità acquisita.

**È possibile riutilizzare il cursore della scorsa notte per recuperare solo i nuovi record?**
Avvia una nuova analisi per una nuova esecuzione della sincronizzazione o utilizza un flusso di lavoro di modifica/sincronizzazione supportato separatamente. Utilizza i cursori restituiti per continuare la sequenza di richieste corrente, non come punto di partenza salvato garantito per un&#39;esecuzione successiva.

**AssertionUrl scarica un PDF o prova che una credenziale è attualmente valida?**
N. Identifica l&#39;asserzione JSON. Utilizza i flussi di lavoro supportati per il download e la verifica dell’emittente/del fornitore; la condivisione pubblica richiede il consenso e l’autorizzazione.

**Il server impedisce la presenza di punti esterni duplicati con la stessa origine e eventTime?**
Non presumere che sia così. Mantieni il tuo ID/giornale di registrazione eventi stabile e controlla il risultato di esiti incerti; il payload non ha una chiave di prevenzione duplicati stabilita.

**Un file 400 indica che il formato JSON è sempre errato?**
N. Può indicare convalida dell’input, mancata corrispondenza utente/record, dati non disponibili/nascosti, operazione non supportata o errore generico. Campi e stato di diagnostica effettivi di Inspect.

**L’utente DELETE utilizza l’API di rimozione GDPR?**
Tale garanzia non è stata costituita. DELETE è un soft delete. Utilizza il flusso di lavoro supportato di conservazione ed eliminazione dell’account o dell’utente per requisiti di cancellazione irreversibili.

**La ricerca dell&#39;account di posta elettronica autentica una persona?**
N. Restituisce le associazioni dell&#39;account, non una prova di identità o autorizzazione al profilo di un altro utente.

## Risorse aggiuntive

Continua a creare la tua integrazione con queste risorse Adobe Learning Manager:

- [Manuale per sviluppatori: autenticazione, modelli API, parametri ed esempi](https://experienceleague.adobe.com/it/docs/learning-manager/using/integration/developer-manual).
- [Riferimento API Swagger per area geografica](#test-in-the-swagger-api-reference). Selezionare il ruolo corrispondente all&#39;applicazione.
- [Aggiungere e gestire utenti](https://experienceleague.adobe.com/it/docs/learning-manager/using/admin/user-management/add-users-user-groups).
- [Configurazione dei cataloghi e condivisione](https://experienceleague.adobe.com/it/docs/learning-manager/using/admin/catalogs).
- [Creare corsi e configurare istanze](https://experienceleague.adobe.com/it/docs/learning-manager/using/authors/courses).
- [Imposta gamification](https://experienceleague.adobe.com/it/docs/learning-manager/using/admin/gamification).

Per un errore persistente, contatta il supporto Adobe Learning Manager con l’endpoint, gli ID account/record interessati, lo stato della risposta e i dettagli dell’errore redatto. Non includere mai token di accesso o segreti client.
