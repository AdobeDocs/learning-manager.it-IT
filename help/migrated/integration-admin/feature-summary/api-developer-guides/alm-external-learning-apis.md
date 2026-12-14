---
title: API di apprendimento esterno di Adobe Learning Manager - Guida per gli sviluppatori
description: Acquisisci l’apprendimento completato al di fuori di Adobe Learning Manager e aiuta gli Allievi a gestire i loro invii.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: external learning
endpoint_count: 5
http_methods:
  - GET
  - POST
  - PUT
source-git-commit: d01a03e81ca961e40458be16fa0fcc6425e382dc
workflow-type: tm+mt
source-wordcount: '10794'
ht-degree: 1%
---

# API di apprendimento esterne Adobe Learning Manager

**URL della richiesta regionale:** Gli esempi di richiesta in questa guida utilizzano l&#39;area geografica degli Stati Uniti. Conferma l’area geografica dell’account e utilizza gli URL di richiesta internazionali corrispondenti. Gli esempi sono stati testati in un conto di regione USA e non sono stati testati separatamente nelle altre regioni.

**Risposte e limiti applicabili a ogni operazione in questa guida**

- **Formato errore.** Una risposta di errore API contiene lo stato HTTP, un `title` in inglese e un messaggio `source.info` con i dettagli. Un campo `code` viene restituito solo per gli errori &quot;l&#39;oggetto non esiste&quot;. Corrispondenza sullo stato e `title`.
- **Errori imprevisti.** Un errore imprevisto sul lato server restituisce HTTP 400 con il titolo `Generic Error. Check your input.`
- **Token di accesso rifiutato.** Una richiesta con token di accesso non valido, scaduto o con ambito insufficiente viene rifiutata dal servizio di autorizzazione con HTTP 401 e il titolo `Execution Error` prima che raggiunga l&#39;API.
- **Troppe richieste.** Le frequenze di richiesta mostrate nel riferimento API sono etichette informative. La tariffa applicata è configurata da Adobe Learning Manager e può variare a seconda dell’account, dell’applicazione o dell’utente. Le operazioni che non dispongono di una tariffa propria possono condividere un budget di richiesta per ogni utente e metodo HTTP. Una richiesta oltre il limite è stata rifiutata con HTTP 429 e il corpo `{"message":"429 Too many requests"}`, che non segue il formato di errore precedente. La risposta include `Retry-After` (il numero di secondi di attesa), `x-rate-limit` (la frequenza configurata) e `x-burst` (la frammentazione configurata). Attendere `Retry-After`, quindi riprovare più lentamente e con una concorrenza minore.

Inserimento dell’apprendimento completato al di fuori di Adobe Learning Manager nella cronologia di invio dell’apprendimento esterno di un Allievo. Utilizza queste API per leggere i campi di invio dell’account, acquisire un’esperienza di apprendimento esterna e mostrare all’Allievo il suo stato di invio e revisione.

Questa guida descrive cinque operazioni relative alle API di apprendimento esterne. Tutti e cinque utilizzano l’accesso come Allievo e operano nell’account dell’Allievo che ha effettuato l’accesso. Le responsabilità di configurazione amministrativa e revisione non rendono questi endpoint API di amministrazione.

**Prima di iniziare:** registrare l&#39;applicazione e ottenere le autorizzazioni necessarie per l&#39;Allievo. Utilizza un account di prova per creare o aggiornare gli invii. Gli ID di esempio, gli UUID, i nomi, le marche temporali e gli URL sono illustrativi; sostituiscili con i valori dell’account. Gli esempi non garantiscono l’esito positivo con i valori campione o con una configurazione di campo diversa.

[Scegli il riferimento API Swagger locale](#test-in-the-swagger-api-reference).

## Sommario

1. [Ambito e mappa delle risorse](#scope-and-resource-map)
2. [Riferimento rapido e matrice dei ruoli](#quick-reference-and-role-matrix)
3. [Dipendenze della configurazione dell’amministratore e dell’integrazione](#admin-and-integration-setup-dependencies)
4. [Autenticazione, aree geografiche, privacy e sicurezza in scrittura](#authentication-regions-privacy-and-write-safety)
5. [Convenzioni, impaginazione e supporto incluso](#conventions-pagination-and-include-support)
6. [Campi risorsa e valori consentiti](#resource-fields-and-allowed-values)
7. [Endpoint 1: GET /externalLearningSettings](#endpoint-1)
8. [Endpoint 2: GET /externalLearnings](#endpoint-2)
9. [Endpoint 3: POST /externalLearnings](#endpoint-3)
10. [Endpoint 4: GET /externalLearnings/{id}](#endpoint-4)
11. [Endpoint 5: PUT /externalLearnings/{id}](#endpoint-5)
12. [Risoluzione degli errori](#troubleshoot-errors)
13. [Note importanti sull’utilizzo](#important-usage-notes)
14. [Creare flussi di lavoro comuni](#build-common-workflows)
15. [Preparazione per l&#39;avvio](#prepare-for-launch)
16. [Domande frequenti](#faq)
17. [Risorse aggiuntive](#17-additional-resources)

## Ambito e mappa delle risorse

La famiglia di API **per l’apprendimento esterno** supporta gli invii di un Allievo. È separata dalla registrazione come utente esterno e dalle operazioni di iscrizione o avanzamento per i corsi di formazione forniti tramite Adobe Learning Manager.

| Risorsa o attività | Che cosa rappresenta | Supportato qui |
| --- | --- | --- |
| Impostazioni di apprendimento esterno | Lo stato e le definizioni abilitate dell’account per i campi di base e di invio personalizzati | Lettura |
| Invio di apprendimento esterno | Campi inviati di un Allievo, URL dell’allegato facoltativo e informazioni sulla revisione | Elenco, creazione, lettura, aggiornamento in sospeso |
| Definizione del campo | ID, etichetta, tipo, stato abilitato, stato obbligatorio di un campo ed eventuali opzioni del menu a discesa | Leggi nelle impostazioni |
| Risposta campo | Una risposta con un ID, un tipo facoltativo e un valore | Invia in un inoltro |
| Revisore | Utente che ha esaminato un inoltro, quando è disponibile un collegamento | Lettura del collegamento; ricerca di utenti autorizzati separatamente |
| Modifiche relative ad approvazione, rifiuto o impostazioni | Attività di amministrazione e revisione dell’account | Nessuna operazione di scrittura in questa famiglia di API pubbliche |

### Terminologia importante

- **Apprendimento esterno** indica un’esperienza di apprendimento inviata tramite questa famiglia. Non indica un utente esterno o un profilo di registrazione esterno.
- **Invio** è la risorsa primaria, con tipo JSON `externalLearning`. Un nuovo inoltro creato è in attesa di revisione e non viene approvato automaticamente.
- **Le impostazioni** utilizzano il tipo JSON `externalLearningSettings`. L’ID risorsa delle impostazioni identifica l’account; non è un ID di invio.
- **Il campo principale** è un campo di invio definito dalla piattaforma. **Il campo personalizzato** è un campo definito dall&#39;account. Utilizzare le definizioni restituite per l&#39;account anziché presupporre che ogni campo sia abilitato.
- **Il tipo di campo** descrive il valore di una risposta, ad esempio `TEXT` o `DROPDOWN`. Non è un tipo di risorsa correlato JSON:API.
- **Contesto Allievo** indica un Allievo autenticato registrato che utilizza il proprio accesso. Una persona che ha anche un ruolo di amministratore o manager deve comunque disporre di un token del contesto dell’Allievo per queste chiamate.

### Dove ottenere identificatori

| Identificatore utilizzato o visualizzato | Ottieni da | Dove leggerlo | Come utilizzarlo |
| --- | --- | --- | --- |
| ID invio | `POST /externalLearnings` o `GET /externalLearnings` | Creazione `data.id` o elenco `data[].id` | Usa invariato in `GET` o `PUT /externalLearnings/{id}` |
| Impostazioni/ID account | `GET /externalLearningSettings` | `data.id` | Identifica le impostazioni restituite; non è presente alcun parametro account-ID in queste cinque operazioni |
| ID campo di base o personalizzato | `GET /externalLearningSettings` | `data.attributes.coreFields[].id` o `data.attributes.customFields[].id` | Invia come `id` di risposta; non generare un nuovo UUID |
| ID opzione menu a discesa | `GET /externalLearningSettings` | La definizione selezionata è `options[].option_id` | Invia come `value` della risposta del menu a discesa, non come etichetta |
| ID utente Allievo corrente | `GET /user`, con `learner:read` | `data.id` | Conferma il contesto Allievo del token; non è un parametro di destinazione per questi invii |
| ID utente revisore | `GET /externalLearnings/{id}` | `data.relationships.reviewerUserId.data.id` quando restituito | Utilizzo in un `GET /users/{id}` autorizzato separatamente; la visibilità dell&#39;utente è ancora valida |

Considera tutti gli ID come stringhe e conservali esattamente. Gli UUID e gli ID numerici negli esempi sono valori fittizi, non ID da utilizzare in una richiesta di produzione.

## Riferimento rapido e matrice dei ruoli

Tutti i percorsi sono relativi all&#39;host regionale dell&#39;account seguito da **/primeapi/v2**. I nomi dei percorsi e dei campi fanno distinzione tra maiuscole e minuscole.

| # | Funzionamento | Scopo | Autorizzazione Allievo | Contesto amministratore | Risposta corretta |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /externalLearningSettings` | Leggi la configurazione di invio dell&#39;account | `learner:read` | Non supportato | 200, una risorsa impostazioni |
| 2 | `GET /externalLearnings` | Elenca gli invii dell’Allievo che ha effettuato l’accesso | `learner:read` | Non supportato | 200, array di risorse |
| 3 | `POST /externalLearnings` | Crea un invio per l’Allievo che ha effettuato l’accesso | `learner:write` | Non supportato | **201 creato**, un invio |
| 4 | `GET /externalLearnings/{id}` | Leggi l’invio dell’Allievo | `learner:read` | Non supportato | 200, una presentazione |
| 5 | `PUT /externalLearnings/{id}` | Aggiorna l’invio in sospeso dell’Allievo | `learner:write` | Non supportato | 200, una presentazione |

Il riferimento API elenca **15 richieste al minuto** per ogni operazione supportata. Questo valore è un’etichetta informativa, non il limite applicato (consulta la nota sui limiti delle richieste nella parte superiore di questa guida). Mantenere il traffico di lettura e scrittura ben al suo interno, rispettare HTTP 429 e `Retry-After` e gestire la risposta effettiva restituita dal servizio.

**L’Amministratore non è un superset dell’accesso degli Allievi.** La selezione di Admin nel riferimento API o l’utilizzo di un token admin-context non autorizza questa famiglia. Sotto questo tag non è presente alcuna operazione di approvazione pubblica, rifiuto, eliminazione, elenco amministrativo o aggiornamento delle impostazioni.

## Dipendenze della configurazione dell’amministratore e dell’integrazione

### Prepara l’applicazione e l’account

1. **Amministratore di integrazione:** Aprire **Applicazioni**, registrare l’applicazione e selezionare le autorizzazioni dell’Allievo necessarie per il flusso di lavoro. La lettura delle impostazioni e la verifica degli invii richiede `learner:read`; la creazione o l&#39;aggiornamento richiede `learner:write`. Un flusso di lavoro che richiede entrambe le concessioni.
2. **Amministratore:** verifica che l’apprendimento esterno sia disponibile per l’account e verifica le impostazioni di apprendimento esterno dell’account. Decidi quali campi sono abilitati e obbligatori, compresi il campo degli allegati e le opzioni del menu a discesa.
3. **Sviluppatore:** ha letto `GET /externalLearningSettings` con il token Allievo. Compilare il modulo di invio da `coreFields` e `customFields`, inclusi gli ID campo e opzione restituiti.
4. **Allievo:** invia la propria esperienza di apprendimento nel proprio contesto di Allievo registrato. Non utilizzare un token di Allievo condiviso per più persone.
5. **Manager o revisore designato:** esaminare gli invii tramite il flusso di lavoro di revisione dell&#39;account. Queste cinque operazioni pubbliche non eseguono tale revisione.
6. **Sviluppatore:** Leggere l&#39;invio in seguito per visualizzarne lo stato corrente e le informazioni di revisione disponibili.

### Mappa di dipendenza da configurazione a API

| Proprietario o impostazione | Impatto API | Elementi da controllare |
| --- | --- | --- |
| Amministratore di integrazione: concessioni di applicazioni e autorizzazioni degli allievi | Accesso alle operazioni di lettura e scrittura supportate | Autorizzazioni di lettura/scrittura degli Allievi dell’applicazione e contesto effettivo degli Allievi del token |
| Amministratore: stato abilitato per l’apprendimento esterno | I nuovi invii richiedono l’attivazione della funzione | `GET /externalLearningSettings` e le impostazioni di apprendimento esterno dell’account |
| Amministratore: campi abilitati e obbligatori | ID di campo accettati, risposte obbligatorie e completezza dell’array di aggiornamenti | Definizioni correnti di `coreFields` e `customFields` |
| Amministratore: opzioni a discesa | Valori di risposta del menu a discesa accettati | `options[].option_id` corrente; le etichette sono testo di visualizzazione |
| Amministratore: campo allegati | Se un nuovo URL viene accettato e se la creazione ne richiede uno | Valori `enabled` e `mandatory` della definizione `attachments` |
| Allievo e revisore: stato dell’invio | Gli invii in sospeso possono essere modificati; gli invii approvati e rifiutati non possono essere modificati | `attributes.status` dell&#39;inoltro |
| Autore | Nessun prerequisito per la creazione del corso o esclusione delle autorizzazioni per questa famiglia | Non modificare la pubblicazione, i moduli o i livelli del corso per correggere una richiesta di apprendimento esterno |

### Responsabilità dell’interfaccia utente e delle API

L’amministrazione dell’account determina la configurazione dei campi, mentre le API degli Allievi leggono tale configurazione e gestiscono gli invii degli Allievi. Configurare le impostazioni tramite il flusso di lavoro di amministrazione supportato, non una chiamata `PUT /externalLearningSettings` inventata.

Un token API non concede l’autorità di revisione solo perché il suo proprietario è un manager nell’interfaccia utente. Allo stesso modo, un autore non può ignorare le restrizioni relative alla proprietà dell’invio o allo stato di revisione. Prima di una scrittura, verifica il contesto effettivo dell’Allievo e l’invio corrente.

## Autenticazione, aree geografiche, privacy e sicurezza in scrittura

Gli ambiti OAuth sono concessioni a un&#39;applicazione; non sono semplicemente i ruoli elencati nel profilo di una persona. Utilizza l’host regionale assegnato dell’account per le richieste di autorizzazione e API. Le credenziali amministrative non devono essere esposte in un’applicazione rivolta agli Allievi.

### Prova nel riferimento API Swagger

| Area Conto | Informazioni di riferimento sulle API Swagger | Host API |
| --- | --- | --- |
| USA | [Apri il riferimento API Swagger USA](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Apri il riferimento API Swagger UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Aprire il riferimento API Swagger APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Francia | [Aprire il riferimento API di France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. Aprire il riferimento per l&#39;area del conto. In **Seleziona ruolo**, seleziona **Allievo** per questa famiglia. Il selettore di ruolo modifica il riferimento visualizzato, non concede autorizzazioni né modifica un token esistente.
2. Seleziona **Autorizza** e autorizza l’accesso per l’account corrispondente e il contesto dell’Allievo. Chiedere all’Amministratore di integrazione di confermare le concessioni dell’applicazione quando l’autorizzazione è insufficiente.
3. Espandi **apprendimento esterno** e apri un&#39;operazione. Leggete i relativi requisiti di autorizzazione e parametri. Iniziare con le impostazioni lette prima di creare un inoltro.
4. Immettere i valori effettivi di percorso/query. Per POST o PUT, incolla un corpo della richiesta JSON completo dopo aver sostituito gli ID e i valori dei campi di esempio e aver soddisfatto i prerequisiti dell&#39;account.
5. Seleziona **Prova!**. Invia una richiesta reale. Inspect **Richiedi URL**, il valore **Curl** generato e lo stato e il corpo della risposta. Conferma che l’URL della richiesta utilizzi l’host assegnato all’account.
6. Rimuovi i token di accesso, le informazioni sulla firma, i dati personali e gli URL degli allegati sensibili da Richiedi URL, Curl e risposte prima di condividerli.

Utilizza un account di test per le scritture. Non inviare una modifica di produzione solo per verificare che un esempio venga analizzato.

L’Amministratore di integrazione può utilizzare **Risorse sviluppatore > Token di accesso per test e sviluppo** per l’accesso allo sviluppo. Mantieni privati i token di test e utilizza il flusso OAuth supportato per il flusso di lavoro distribuito dell’applicazione.

### Intestazioni richieste

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Per i corpi JSON POST e PUT, invia anche:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

Le richieste GET non hanno **alcun corpo**. Entrambe le mutazioni in questa famiglia usano i corpi JSON; non esiste una mutazione di sola query per sostituirle.

### Privacy e modifiche sicure

- Utilizza queste API solo per flussi di lavoro Allievo registrati e autenticati. Non esporre un token Allievo come feed di invio anonimo o condiviso.
- Gli invii, gli allegati, i commenti di revisione e il collegamento del revisore possono contenere informazioni personali. Limita l’accesso, la registrazione e la conservazione al flusso di lavoro desiderato.
- L&#39;ID revisore non è l&#39;autorizzazione per la visualizzazione di ogni campo del profilo utente di quella persona. Applicare le regole di visibilità dell’API dell’utente autorizzato separatamente.
- Registrare l&#39;inoltro e i campi desiderati prima di una scrittura. Queste operazioni non forniscono una chiave documentata di prevenzione dei duplicati o un parametro di aggiornamento condizionale.
- Dopo un timeout o un errore incerto, esamina gli invii dell’Allievo prima di ripetere POST. È possibile che si verifichi un errore durante la restituzione di una risorsa dopo che è già stata apportata una modifica.
- PUT può avanzare di `modifiedAt` anche quando non cambia alcun valore sostanziale. Evitare scritture periodiche senza modifiche.

## Convenzioni, impaginazione e supporto incluso

### Navigazione risorse JSON

| Informazioni | Singola risorsa | Elenco |
| --- | --- | --- |
| Risorsa primaria | `data` | Ogni membro di `data[]` |
| Tipo di risorsa e ID | `data.type`, `data.id` | `data[index].type`, `data[index].id` |
| Valori ordinari | `data.attributes` | `data[index].attributes` |
| Risposte ai campi | `data.attributes.fields[]` | `attributes.fields[]` di ogni risorsa |
| Collegamento revisore | `data.relationships.reviewerUserId.data` se presente | Relazione corrispondente di ogni risorsa, se presente |
| Risorse correlate espanse da include | Non supportato da questa famiglia | Non supportato da questa famiglia |
| Paginazione | Non applicabile a dettagli/impostazioni | Livello principale `links.self` e `links.next` nell&#39;elenco di invio |

Una risposta di campo contiene `id`, `type` e `value` facoltativi. Associa il relativo ID alla definizione del campo del conto corrispondente. Non considerare queste voci di risposta come risorse in una matrice `included`.

È possibile omettere attributi Null o il collegamento del revisore. Un revisore assente non stabilisce, di per sé, che non si è verificata alcuna revisione: ad esempio, una modifica del ciclo di vita di un utente può rimuovere le informazioni identificative del revisore. Usa lo stato disponibile e verifica la marca temporale.

### Paginazione, ordinamento e limiti

Solo `GET /externalLearnings` è impaginato.

| Parametro o controllo | Comportamento |
| --- | --- |
| `page[offset]` | Valore predefinito 0; numero intero non negativo inferiore a 5000 |
| `page[limit]` | Valore predefinito 10; massimo 100 senza inclusione; utilizzare un valore positivo |
| Limite maggiore | Rifiutato con un errore di limite di pagina, non ridotto in modo invisibile |
| Limite 0 | Accettato come valore numerico, ma può produrre un collegamento successivo non avanzato; non utilizzarlo per le scansioni |
| Ordinamento fisso | Prima l&#39;ultima modifica; non dipende da un ordine secondario per timestamp uguali |
| `sort`, `filter`, `ids`, `page[cursor]` | Non supportato da questo elenco |
| Limite batch ID | Non applicabile: nessuna query batch ID supportata |
| Includi profondità | Non applicabile: include non è supportato |

1. Inizia con `page[offset]=0&page[limit]=10` e nessun parametro di query non supportato.
2. Leggi tutte le voci in `data`, non solo la prima. Mantiene invariate le dimensioni di pagina positive richieste.
3. Segui `links.next` se disponibile, dopo aver verificato che avanzi e resti sull&#39;origine regionale approvata e al di sotto del massimale di offset.
4. Arresto in presenza di un risultato vuoto o in assenza di continuazione. Un&#39;ultima pagina completa può comunque fornire un collegamento successivo che restituisce un risultato vuoto.
5. Interrompi prima di richiedere l&#39;offset di 5000 o superiore, anche se vi si trova un collegamento successivo. Non sostituire l&#39;offset con un cursore o un batch di ID inventati.
6. Per eseguire una scansione successiva, avviare una nuova sequenza e confrontare i record in base al tipo di risorsa e all&#39;ID. Gli invii possono essere spostati nell’elenco quando modificati o revisionati, pertanto il paging offset non è un checkpoint di sincronizzazione stabile o di snapshot.

Non presumere che l&#39;intera cronologia di ogni utente possa essere recuperata oltre la soglia di offset utilizzando questi parametri. Evita chiavi di query non supportate: includi modifiche alla convalida dei limiti di pagina e una query ID può sopprimere la generazione di collegamenti successivi senza diventare un filtro supportato.

### Seleziona campi risposta

La selezione comune dei campi di risposta può ridurre gli attributi restituiti. Non modifica le autorizzazioni, seleziona un altro Allievo o modifica i campi di scrittura accettati.

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=0&page[limit]=10&fields[externalLearning]=title,status,modifiedAt
Authorization: Bearer <access-token>
```

Utilizzare `fields[externalLearningSettings]` per la risorsa impostazioni e `fields[externalLearning]` per le risposte di invio. Separa i nomi con virgole e usa i nomi esatti delle risorse e dei campi. Includi `reviewerUserId` nei nomi selezionati quando è necessario il collegamento disponibile. Le chiavi di risorsa o i nomi di campo non validi possono restituire un errore di selezione campo 400.

### Includi supporto per operazione e ruolo

| Funzionamento | Gli Allievi includono | Gli amministratori includono | Chiamata pulita e alternativa supportata |
| --- | --- | --- | --- |
| `GET /externalLearningSettings` | Non supportato | Operazione non supportata | Leggere le impostazioni senza includere; le definizioni sono attributi |
| `GET /externalLearnings` | Non supportato | Operazione non supportata | Leggere l&#39;elenco impaginato senza includere; ispezionare ogni risorsa |
| `POST /externalLearnings` | Non supportato | Operazione non supportata | Crea con JSON; usa l’ID di invio restituito per la lettura dettagliata |
| `GET /externalLearnings/{id}` | Non supportato | Operazione non supportata | Leggere i dettagli; utilizzare una ricerca di utenti autorizzati per informazioni sui revisori |
| `PUT /externalLearnings/{id}` | Non supportato | Operazione non supportata | Aggiorna con JSON; analizza la risorsa restituita e rileggi quando necessario |

Per queste operazioni non sono disponibili percorsi di inclusione nidificati o di primo livello supportati. Una relazione del revisore nel modello di risorse non aggiunge un parametro include. L&#39;aggiunta di `include=reviewerUserId` non espande il revisore. Nell&#39;elenco, una query di inclusione non vuota riduce anche il limite massimo di pagine a 10. Ometterlo.

### Avviare la pulizia, quindi recuperare le informazioni aggiuntive necessarie

Ottieni l’ID di invio dalla creazione o dall’elenco dell’Allievo prima della seguente richiesta di dettagli. Gli ID numerici seguenti sono valori fittizi.

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86002
Authorization: Bearer <access-token>
```

Esempio abbreviato di invio con revisione:

```json
{
  "data": {
    "id": "86002",
    "type": "externalLearning",
    "attributes": {
      "title": "Data visualization clinic",
      "status": "APPROVED",
      "reviewedAt": "2026-05-18T12:00:00.000Z",
      "reviewerComment": "Completion evidence accepted."
    },
    "relationships": {
      "reviewerUserId": {
        "data": {
          "id": "48201",
          "type": "user"
        }
      }
    }
  }
}
```

1. Leggi l&#39;invio da `data`. Confermare `type=externalLearning` e l&#39;ID di invio restituito.
2. Leggi i valori visualizzati in `data.attributes`. Non cercare una relazione `model` generica.
3. Se è presente il collegamento del revisore, leggere `data.relationships.reviewerUserId.data`. `type=user` e `id=48201` identificano un utente, non un altro invio.
4. Per recuperare i dettagli utente consentiti, invia di seguito la chiamata autorizzata separatamente. Le letture utente del contesto dell’Allievo richiedono `learner:read`; una ricerca amministrativa approvata richiede `admin:read`. Nessuna delle due concessioni rende disponibili letture amministrative per l’apprendimento esterno.

   ```http
   GET https://learningmanager.adobe.com/primeapi/v2/users/48201
   Authorization: Bearer <access-token-with-required-user-read-permission>
   ```

5. Corrispondenza della risposta utente per **tipo e ID**, quindi lettura degli attributi restituiti. Non presumere che l’e-mail o altri campi privati siano visibili a un Allievo.
6. Se il collegamento è assente o la ricerca utente non è disponibile, mantieni lo stato e il commento disponibili dell&#39;invio senza inventare i dettagli del revisore. Non esiste un percorso di inclusione dell&#39;apprendimento esterno approfondito da utilizzare.

Anche `value` in una risposta di campo è variabile nella forma: può essere un valore di testo, un numero, un valore booleano, un ID opzione elenco a discesa o un oggetto strutturato. Selezionare la relativa interpretazione dalla definizione del campo e, per i campi di sistema sottostanti, dall&#39;ID campo. Si tratta della navigazione del valore, non dell&#39;espansione di risorse correlate.

## Campi risorsa e valori consentiti

### Invio di apprendimento esterno

| Posizione JSON | Valore | Comportamento di lettura/scrittura |
| --- | --- | --- |
| `data.id` | Stringa ID invio | Restituito in fase di creazione/elenco/dettaglio; PUT imposta come destinazione l’ID percorso e non l’ID corpo. |
| `data.type` | `externalLearning` | Utilizza questo tipo esatto nei corpi di richiesta |
| `attributes.title` | Titolo invio | Proiezione di sola lettura della risposta con ID `title`. Scrivere la risposta in `fields` |
| `attributes.submissionUrl` | URL allegato se disponibile | Scrittura condizionale; regole URL di creazione/aggiornamento diverse |
| `attributes.fields` | Matrice di oggetti risposta | Obbligatorio al momento della creazione; facoltativo al momento dell&#39;aggiornamento; un array fornito sostituisce le risposte memorizzate |
| `attributes.creationSource` | Origine creazione | Set di creazione `LEARNER`; non scrivibili qui |
| `attributes.status` | `PENDING`, `APPROVED` o `REJECTED` | Set di creazione in sospeso; lo stato della revisione non è scrivibile qui |
| `attributes.createdAt` | Timestamp creazione | Assegnato al server, sola lettura |
| `attributes.modifiedAt` | Timestamp modifica | Manutenzione server, sola lettura |
| `attributes.reviewedAt` | Verifica timestamp se disponibile | Sola lettura; può essere omesso |
| `attributes.reviewerComment` | Commento del revisore se disponibile | Sola lettura; può essere omesso |
| `relationships.reviewerUserId.data` | Collegamento tipo utente/ID se disponibile | Sola lettura; espansione non inclusa |

### Impostazioni e definizioni dei campi

| Attributo Settings | Significato |
| --- | --- |
| `enabled` | Se i nuovi invii per apprendimento esterno sono abilitati per l’account |
| `coreFields` | Definizioni dei campi principali con configurazione dell’account |
| `customFields` | Definizioni dei campi definiti dal conto |
| `updatedAt` | Le impostazioni aggiornano il timestamp quando disponibile |

| Chiave di definizione del campo | Significato dell&#39;integrazione |
| --- | --- |
| `id` | ID di campo stabile da utilizzare in una risposta di invio |
| `label`, `description` | Per un campo principale, una stringa della chiave di localizzazione come `text.externallearning.title` e `text.externallearning.title.desc`; questa non è una mappa delle impostazioni internazionali. Per un campo personalizzato, mappa da lingua a testo per la presentazione del campo |
| `type` | Tipo di valore; utilizzalo per scegliere l’input e il valore JSON appropriati |
| `enabled` | Solo le definizioni abilitate accettano le risposte inviate |
| `mandatory` | Quando viene fornito un array di campi, deve essere presente un campo obbligatorio abilitato; gli allegati vengono gestiti separatamente |
| `editable` | Indica se la definizione può essere configurata tramite l’amministrazione e non consente a un Allievo di modificare le impostazioni |
| `default` | Indica una definizione di base/predefinita anziché un campo creato dall&#39;account |
| `order` | Ordine di presentazione dei campi |
| `options` | Voci a discesa contenenti `option_id` e informazioni sull&#39;etichetta |

Le matrici contengono oggetti, non stringhe semplici. Se il riferimento API presenta queste matrici come elenchi di stringhe, utilizzare le forme oggetto e le chiavi esatte mostrate qui.

### Valori dei campi consentiti

| Tipo | Valore da inviare | Regola importante |
| --- | --- | --- |
| `TEXT` | Stringa non vuota | In POST e PUT, una risposta `TEXT` (inclusi i campi di base `title` e `description_notes`) viene rifiutata con HTTP 400 e &quot;Campo&quot;<fieldId>&quot; ha un valore non valido&quot; se contiene una di queste sequenze, confrontate senza tenere conto del caso: `<script`, `javascript:`, `--`, `/*`, `*/`, `; drop ` o di una virgoletta singola o doppia seguita da uno spazio, `or` e uno spazio. Si tratta di un elenco fisso di sequenze rifiutate, non di un programma sanitario generale. Invia informazioni di apprendimento chiare e precise |
| `NUMBER` | Valore compatibile con numeri interi | Mantenere entro l&#39;intervallo di numeri interi; questo tipo scalare è distinto dal campo del punteggio strutturato |
| `CHECKBOX` | JSON `true` o `false` | Sono accettate anche stringhe normalizzate true/false; sì/no e 1/0 non sono equivalenti |
| `DROPDOWN` | Stringa `option_id` selezionata | Utilizza l’ID opzione restituito dalle impostazioni, non l’etichetta |
| `TIMESTAMP` | Marca temporale ISO 8601 per una definizione scalare | Usa un valore UTC con Z; il campo data di sistema utilizza invece un oggetto |
| `FILE_UPLOAD` | URL allegato in `attributes.submissionUrl` | Non inserire una risposta di caricamento file in `fields` |
| `JSON_OBJECT` | Valore di sistema strutturato | Utilizzato per punteggio, data e durata; non una risposta arbitraria a un oggetto personalizzato |

È possibile omettere `type` della risposta. Se viene fornito per un campo ordinario, deve corrispondere alla definizione. I campi di sistema strutturati `score`, `date` e `duration` accettano anche le etichette di tipo valide meno recenti, ma i relativi valori utilizzano ancora le strutture oggetto seguenti. Preferisci il tipo corrente restituito dalle impostazioni.

### Campi di sistema strutturati

Di seguito sono riportate **singole voci di risposta**, corpi POST o PUT non completi. Ottenere ogni ID di campo da `GET /externalLearningSettings`, verificare che sia abilitato e includere altre risposte obbligatorie in un invio completo.

**Durata** utilizza `timeSpan` e `period`:

```json
{
  "id": "duration",
  "type": "JSON_OBJECT",
  "value": {
    "timeSpan": 6,
    "period": "HOURS"
  }
}
```

`timeSpan` deve essere un numero intero positivo. I valori dei periodi consentiti sono **MINUTI, ORE, GIORNI, SETTIMANE, MESI, ANNI**, esattamente in maiuscolo.

**Date** utilizza `start_date` e `end_date`:

```json
{
  "id": "date",
  "type": "JSON_OBJECT",
  "value": {
    "start_date": "2026-05-15T09:00:00Z",
    "end_date": "2026-05-15T15:00:00Z"
  }
}
```

Fornire almeno un indicatore orario quando la risposta data è obbligatoria o compilata. La data di inizio non deve essere precedente a **1900-01-01T00:00:00Z**. Se vengono fornite entrambe le date, l&#39;inizio deve essere precedente o uguale alla fine. Le date di inizio future non vengono rifiutate da questa regola di data, quindi applica i controlli di precisione del flusso di lavoro di apprendimento. I valori di data interni Null vengono rimossi anziché mantenuti come timestamp.

**Il punteggio** utilizza `max_score` e `achieved_score`:

```json
{
  "id": "score",
  "type": "JSON_OBJECT",
  "value": {
    "max_score": 100,
    "achieved_score": 88
  }
}
```

Entrambi i valori di punteggio devono essere numeri interi quando vengono popolati. Il punteggio massimo non può essere negativo e il punteggio ottenuto non può superarlo. Imposta il punteggio ottenuto su un valore non negativo nell’integrazione; un punteggio ottenuto negativo non viene esplicitamente rifiutato con lo stesso controllo negativo-massimo.

In una risposta omessa non viene inserito alcun punteggio predefinito, data di apprendimento o durata. Una risposta strutturata facoltativa può essere vuota, ma è preferibile omettere una risposta facoltativa quando non è presente alcun valore da registrare. Le definizioni e le regole di valore obbligatorie sono ancora valide.

### I campi della richiesta sono più ristretti dei campi della risposta

Solo `submissionUrl` e `fields` sono accettati come attributi di scrittura per l&#39;invio. Non copiare una risposta di GET direttamente in una scrittura. In particolare, non inviare `attributes.title`, stato, origine creazione, data e ora, commenti di revisione o relazioni con i revisori come modifiche.

I valori non scrivibili noti possono restituire **Campo imprevisto**, mentre gli attributi sconosciuti possono essere ignorati. Gli attributi ignorati non sono la prova di un aggiornamento supportato. Ometti `data.id` in entrambi gli esempi di scrittura: la creazione assegna un ID e PUT utilizza l&#39;ID percorso.

Su PUT, null o omesso `fields` lascia invariate le risposte esistenti. Vengono sostituiti da un array fornito. Un elemento `submissionUrl` null, omesso o vuoto non elimina l&#39;allegato esistente. In questa famiglia non è presente alcuna operazione pubblica di eliminazione degli allegati.

## Endpoint 1

**GET /externalLearningSettings**

### Scopo e accesso

Leggi la configurazione di apprendimento esterno dell’account prima di presentare un modulo o preparare una scrittura. La risposta fornisce gli ID dei campi effettivi, i valori abilitati/obbligatori, i tipi di valore e gli ID delle opzioni del menu a discesa necessari per le altre operazioni.

| Allievo | Amministrazione | Autorizzazione | Velocità | Operazione completata |
| --- | --- | --- | --- | --- |
| Supportato nell’account dell’Allievo | Non supportato | `learner:read` | 15 richieste/minuto | 200; risorsa `externalLearningSettings` |

La possibilità per un amministratore di configurare l’account non autorizza questo GET con un token admin-context.

### Parametri e richiesta

| Parametro | Posizione | Necessario | Predefinito o significato |
| --- | --- | --- | --- |
| Nessuno per la selezione dell’account | Percorso/query | Non applicabile | L’account proviene dal contesto dell’Allievo autenticato |
| `fields[externalLearningSettings]` | Richiesta | No | Selezione facoltativa dei campi restituiti; in caso contrario, sono disponibili campi non Null |

**Nessun corpo.** La richiesta di pulizia è:

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearningSettings
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Risposte e individuazione dei campi

L&#39;account dispone di sei campi di base predefiniti: `title`, `description_notes`, `date`, `score`, `duration` e `attachments`. Solo `title` è obbligatorio per impostazione predefinita e non è possibile modificarlo. `title`Un amministratore può modificare le impostazioni abilitate e obbligatorie degli altri campi principali, quindi leggi le definizioni correnti prima di creare un inoltro. Nell&#39;abbreviazione **configurazione dell&#39;account di esempio** seguente vengono visualizzati `title` come obbligatori, gli altri campi principali elencati come facoltativi e un menu a discesa personalizzato facoltativo. Il campo principale `description_notes` viene omesso. Questi flag di esempio e UUID non sono valori predefiniti universali.

```json
{
  "data": {
    "id": "51001",
    "type": "externalLearningSettings",
    "attributes": {
      "enabled": true,
      "updatedAt": "2026-05-01T09:00:00.000Z",
      "coreFields": [
        {
          "id": "title",
          "label": "text.externallearning.title",
          "description": "text.externallearning.title.desc",
          "type": "TEXT",
          "enabled": true,
          "mandatory": true,
          "editable": false,
          "default": true,
          "order": 0
        },
        {
          "id": "duration",
          "label": "text.externallearning.duration",
          "description": "text.externallearning.duration.desc",
          "type": "JSON_OBJECT",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": true,
          "order": 1
        },
        {
          "id": "date",
          "label": "text.externallearning.date",
          "description": "text.externallearning.date.desc",
          "type": "JSON_OBJECT",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": true,
          "order": 2
        },
        {
          "id": "score",
          "label": "text.externallearning.score",
          "description": "text.externallearning.score.desc",
          "type": "JSON_OBJECT",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": true,
          "order": 3
        },
        {
          "id": "attachments",
          "label": "text.externallearning.attachments",
          "description": "text.externallearning.attachments.desc",
          "type": "FILE_UPLOAD",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": true,
          "order": 4
        }
      ],
      "customFields": [
        {
          "id": "11111111-2222-4333-8444-555555555555",
          "label": {
            "en_US": "Learning category"
          },
          "type": "DROPDOWN",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": false,
          "order": 0,
          "options": [
            {
              "option_id": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee"
            },
            {
              "option_id": "bbbbbbbb-cccc-4ddd-8eee-ffffffffffff"
            }
          ]
        }
      ]
    }
  }
}
```

Leggi `data.id` come identificatore di impostazioni/account. Per ogni campo inviato, copia `id` da `coreFields` o `customFields`. Per il menu a discesa di esempio, copiare `options[].option_id` restituito in `value` della risposta. Per un campo personalizzato o un&#39;opzione a discesa, risolvere l&#39;etichetta dalla relativa mappa delle impostazioni internazionali per la visualizzazione. Per un campo principale, `label` e `description` sono chiavi di localizzazione come `text.externallearning.title`, non visualizzano il testo e non le mappe delle impostazioni internazionali; non analizzarle come mappe e visualizzano il testo personalizzato per i campi principali. Non sostituire mai un&#39;etichetta per il campo `id`.

Quando non è configurato alcun record di impostazioni account, è comunque possibile restituire una risorsa di impostazioni con `enabled=false`, definizioni di base predefinite e `customFields=[]`. `updatedAt` può essere assente. Uno schema predefinito non è una prova che la creazione sia abilitata.

### Paginazione, ordinamento e inclusione

Esiste una risorsa impostazioni, senza controlli di impaginazione o ordinamento. L’opzione Includi non è supportata per le chiamate degli Allievi; le chiamate degli Amministratori non sono supportate. Le definizioni di base e personalizzate sono attributi, non risorse incluse.

### Errori e controlli

| Condizione | Risposta all’ispezione | Controllo successivo |
| --- | --- | --- |
| Ruolo effettivo errato | 401; `Unauthorized Access` | L’Amministratore di integrazione controlla le concessioni delle applicazioni; lo sviluppatore utilizza il contesto dell’Allievo |
| Chiave o valore di campo sparse non valido | 400; `Incorrect field key` o `Incorrect field value` | Lo sviluppatore corregge la query; questa non è una modifica alla configurazione dei campi account |
| Errore di richiesta interna | Titolo/dettagli errore, che può includere un titolo di errore interno 400 | Segui i [passaggi dell&#39;errore interno](#troubleshoot-errors) |

Una risposta `enabled=false` è costituita da dati di configurazione, non da un GET non riuscito. Chiedere all&#39;amministratore di verificare la disponibilità e le impostazioni dei campi prima di un nuovo invio.

## Endpoint 2

**GET /externalLearnings**

### Scopo e accesso

Visualizza la cronologia di invio dell’Allievo che ha effettuato l’accesso e gli stati di revisione correnti. L&#39;elenco non può essere indirizzato a un altro utente o trasformato in un&#39;esportazione di account amministrativi.

| Allievo | Amministrazione | Autorizzazione | Velocità | Operazione completata |
| --- | --- | --- | --- | --- |
| Invii propri nell’account del token | Non supportato | `learner:read` | 15 richieste/minuto | 200; matrice `data` |

### Parametri

| Parametro | Posizione | Necessario | Predefinito | Uso consentito |
| --- | --- | --- | --- | --- |
| `page[offset]` | Richiesta | No | 0 | Numero intero non negativo inferiore a 5000 |
| `page[limit]` | Richiesta | No | 10 | Massimo 100 senza inclusione; utilizzare un limite positivo |
| `fields[externalLearning]` | Richiesta | No | Campi disponibili non Null | Nomi dei campi di risposta separati da virgole |

Non sono supportati i parametri ID utente, filtro di stato, batch di ID, ordinamento o cursore. Non aggiungere includi: non espande i risultati e riduce la convalida del limite di pagina a 10.

### Esempio di richiesta Clean e impaginazione

**Nessun corpo.** Inizia senza aggiunte query:

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Per mostrare una pagina piccola:

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=0&page[limit]=2
Authorization: Bearer <access-token>
```

Una pagina abbreviata a due record, che utilizza l’host statunitense solo come esempio:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=0&page[limit]=2",
    "next": "https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=2&page[limit]=2"
  },
  "data": [
    {
      "id": "86001",
      "type": "externalLearning",
      "attributes": {
        "title": "Project facilitation workshop",
        "creationSource": "LEARNER",
        "status": "PENDING",
        "createdAt": "2026-05-18T14:20:00.000Z",
        "modifiedAt": "2026-05-18T14:20:00.000Z",
        "fields": [
          {
            "id": "title",
            "type": "TEXT",
            "value": "Project facilitation workshop"
          }
        ]
      }
    },
    {
      "id": "86002",
      "type": "externalLearning",
      "attributes": {
        "title": "Data visualization clinic",
        "creationSource": "LEARNER",
        "status": "APPROVED",
        "createdAt": "2026-05-18T10:00:00.000Z",
        "modifiedAt": "2026-05-18T12:00:00.000Z",
        "reviewedAt": "2026-05-18T12:00:00.000Z",
        "reviewerComment": "Completion evidence accepted.",
        "fields": [
          {
            "id": "title",
            "type": "TEXT",
            "value": "Data visualization clinic"
          },
          {
            "id": "duration",
            "type": "JSON_OBJECT",
            "value": {
              "timeSpan": 2,
              "period": "HOURS"
            }
          }
        ]
      },
      "relationships": {
        "reviewerUserId": {
          "data": {
            "id": "48201",
            "type": "user"
          }
        }
      }
    }
  ]
}
```

I record vengono ordinati in base all&#39;ora della modifica, non in base al titolo o alla data di creazione. Leggere ogni membro della matrice e mantenere ogni `data[].id` per le chiamate di dettaglio o di aggiornamento. Utilizza l’host regionale dell’account per continuare.

Un risultato vuoto è una risposta corretta, ad esempio:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=2&page[limit]=2"
  },
  "data": []
}
```

### Paginazione, ordinamento e inclusione

Segui le [misure di protezione della paginazione](#conventions-pagination-and-include-support), tra cui limiti positivi, controlli dei collegamenti ripetuti e il tetto di offset. Un collegamento successivo non garantisce un altro record. Le scansioni con scostamento non sono checkpoint incrementali durevoli.

L&#39;ordinamento è corretto solo in base all&#39;ultima modifica apportata. L’opzione Includi non è supportata per gli Allievi; le operazioni di amministrazione non sono supportate. La presenza del collegamento del revisore non espande un profilo utente.

### Errori e controlli

| Condizione | HTTP/title | Controllo successivo |
| --- | --- | --- |
| Offset o limite negativo | 400; titolo richiesta non valida | Lo sviluppatore corregge la query numerica |
| Limite superiore al massimo | 400; `Page limit exceeded` | Lo sviluppatore usa fino a 100 utenti senza includere; rimuovi inclusione non supportata |
| Offset 5000 o superiore | 400; `Page limit exceeded` | Lo sviluppatore si arresta al tetto supportato; non è disponibile un sostituto del cursore |
| Valore di query non integer | 400; titolo errore di input | Lo sviluppatore fornisce numeri interi |
| Accesso al ruolo o al token errato | 401; errore di autorizzazione | L’Amministratore di integrazione controlla le concessioni; lo sviluppatore utilizza il contesto dell’Allievo |
| Errore di richiesta interna | Titolo/dettagli errore | Segui [risoluzione dei problemi](#troubleshoot-errors) |

Nessuna corrispondenza restituisce `data=[]`, non è un errore non trovato. Un Amministratore non può rendere visibili gli invii di un altro Allievo aggiungendo una query ID utente a questo endpoint.

## Endpoint 3

**POST /externalLearnings**

### Scopo e accesso

Crea un nuovo invio per l’Allievo autenticato. Ogni POST riuscito crea un nuovo record. Il nuovo record inizia nello stato `PENDING` con `creationSource=LEARNER`.

| Allievo | Amministrazione | Autorizzazione | Velocità | Operazione completata |
| --- | --- | --- | --- | --- |
| Crea invio personalizzato | Non supportato | `learner:write` | 15 richieste/minuto | **201 creato**; una risorsa `externalLearning` |

Utilizzare `learner:read` anche quando il flusso di lavoro legge le impostazioni, prepara le informazioni di caricamento o conferma il risultato. In questa famiglia non è presente alcun parametro di query/percorso ID utente e non è presente alcuna creazione amministrativa per conto di.

### Parametri e payload

| Parametro o chiave JSON | Posizione | Necessario | Significato |
| --- | --- | --- | --- |
| `data.type` | Corpo JSON | Sì | Valore esatto `externalLearning` |
| `data.attributes.fields` | Corpo JSON | Sì | Matrice di risposte; include tutti i campi non allegati obbligatori attivati |
| `data.attributes.submissionUrl` | Corpo JSON | Condizionale | URL di caricamento S3 supportato; obbligatorio per la creazione se gli allegati sono abilitati e obbligatori |
| `fields[externalLearning]` | Richiesta | No | Selezione facoltativa dei campi di risposta; non modifica la convalida del payload |

Non inviare `data.id`, una relazione Allievo, uno stato, timestamp, una modifica del titolo di primo livello o informazioni sul revisore. Inserire la risposta al titolo in `fields`.

### Prerequisiti e valori da sostituire

1. **Amministratore di integrazione:** confermare `learner:write` e il contesto dell’Allievo; concedere `learner:read` per il flusso di lavoro di lettura/conferma.
2. **Amministratore e sviluppatore:** Leggere le impostazioni correnti e confermare `enabled=true`. Confermare i campi abilitati/obbligatori e la definizione degli allegati.
3. **Sviluppatore:** ottieni tutti gli ID campo e gli ID opzione elenco a discesa da `GET /externalLearningSettings`. Sostituisci gli UUID fittizi e i valori di apprendimento nell’esempio scelto.
4. **Allievo:** conferma che l’esperienza, le date, la durata, il punteggio e le prove inviati descrivono il proprio apprendimento.
5. **Sviluppatore:** se includi un allegato, completa il caricamento supportato e sostituisci l&#39;URL S3 fittizio con l&#39;URL effettivo del file caricato prima di inviare POST.

Scegli uno degli esempi seguenti; si tratta di alternative, non di una sequenza di due richieste. L’invio di entrambi crea due invii.

### Esempio A: invio solo con titolo, nessun allegato

**Metodo/percorso:** `POST https://learningmanager.adobe.com/primeapi/v2/externalLearnings`.

**Autorizzazione richiesta:** `learner:write`.

**Prerequisito account:** La definizione `title` è abilitata ed è l&#39;unico campo non allegato obbligatorio. Gli allegati sono facoltativi o disabilitati. Questo corrisponde alle ipotesi dei campi obbligatori nelle impostazioni di esempio. Se l’account dispone di ulteriori campi obbligatori o allegati obbligatori, questo organismo non è sufficiente.

**Sostituisci:** il titolo del corso. Confermare l&#39;ID campo `title` in base alle impostazioni restituite.

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalLearnings
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corpo JSON pronto per l’operazione Incolla:

```json
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop"
        }
      ]
    }
  }
}
```

### Esempio B: campi e prove di completamento

**Metodo/percorso:** `POST https://learningmanager.adobe.com/primeapi/v2/externalLearnings`.

**Autorizzazione richiesta:** `learner:write`; per le letture delle informazioni di caricamento e delle impostazioni è necessario `learner:read`.

**Prerequisiti dell&#39;account:** sono abilitati il titolo, la durata, la data, il punteggio, il menu a discesa personalizzato selezionato e gli allegati. Includi tutti gli altri campi obbligatori configurati dall’account. I flag facoltativi/obbligatori dell&#39;esempio non sono valori predefiniti universali.

**Sostituire:** URL S3, UUID del campo personalizzato, UUID dell&#39;opzione, titolo, date, durata e punteggio. Gli UUID di campo/opzione provengono da `GET /externalLearningSettings`; l&#39;URL dell&#39;allegato proviene dal caricamento supportato completato e non da un percorso CDN costruito.

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalLearnings
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corpo JSON pronto per l’operazione Incolla:

```json
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "https://example-upload-bucket.s3.us-east-1.amazonaws.com/external-learning/33333333-4444-4555-8666-777777777777/workshop.pdf",
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop"
        },
        {
          "id": "duration",
          "type": "JSON_OBJECT",
          "value": {
            "timeSpan": 6,
            "period": "HOURS"
          }
        },
        {
          "id": "date",
          "type": "JSON_OBJECT",
          "value": {
            "start_date": "2026-05-15T09:00:00Z",
            "end_date": "2026-05-15T15:00:00Z"
          }
        },
        {
          "id": "score",
          "type": "JSON_OBJECT",
          "value": {
            "max_score": 100,
            "achieved_score": 88
          }
        },
        {
          "id": "11111111-2222-4333-8444-555555555555",
          "type": "DROPDOWN",
          "value": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee"
        }
      ]
    }
  }
}
```

Questo URL è un esempio di archiviazione fittizia e non identifica un file caricato. Il campo `attachments` è rappresentato da `submissionUrl`. Non inserire anche una risposta `FILE_UPLOAD` in `fields`.

### Supporto delle API di caricamento

Queste supportano operazioni **varie**, non operazioni aggiuntive con il tag di apprendimento esterno.

| Lettura di supporto | Autorizzazione Allievo | Parametri | Informazioni restituite |
| --- | --- | --- | --- |
| `GET /uploadInfo` | `learner:read` | Nessuno; nessun corpo | Informazioni sul caricamento di oggetti semplici con chiavi `awsKey`, `bucket`, `key`, `region` |
| `GET /uploadSignature` | `learner:read` | Query richiesta `to_sign` e `datetime`; nessun corpo | Valore `Signature` oggetto normale |

Utilizza il caricatore supportato dall’account con le informazioni di caricamento e i requisiti di firma. Non pubblicare credenziali di caricamento, input di firma, firme o URL di file riservati. External Learning POST invia l’URL del file caricato e i campi di invio, non il contenuto del file binario.

Un URL di creazione fornito deve essere un URL HTTPS S3 supportato. Un sito Web arbitrario, un percorso di file locale o un URL CDN restituito non sostituisce l&#39;input di creazione. Il servizio trasferisce le prove accettate alla relativa posizione di recapito del contenuto, pertanto `submissionUrl` restituito può differire dall&#39;URL S3 inviato.

### Risposta e conferma

Ad esempio A, un successo illustrativo è **201 Creato**:

```json
{
  "data": {
    "id": "86001",
    "type": "externalLearning",
    "attributes": {
      "title": "Project facilitation workshop",
      "creationSource": "LEARNER",
      "status": "PENDING",
      "createdAt": "2026-05-18T14:20:00.000Z",
      "modifiedAt": "2026-05-18T14:20:00.000Z",
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop"
        }
      ]
    }
  }
}
```

1. Lettura di `data.id` e `data.type` restituiti. Mantieni l’ID di invio assegnato dalla risposta; non utilizzare l’ID campione come input senza rilevare un record reale.
2. Confermare la matrice di titoli e risposte. Per l&#39;invio di un allegato, esaminare `submissionUrl` restituito anziché presupporre che sia uguale all&#39;input S3.
3. Conferma `status=PENDING`. Una creazione riuscita non significa che le prove siano state approvate o che siano stati assegnati altri risultati di apprendimento.
4. Lettura di `GET /externalLearnings/{id}` con lo stesso contesto dell’Allievo e ID restituito effettivo quando è necessaria la conferma. L’elenco fornisce anche gli ID di invio.
5. Se una richiesta si interrompe o restituisce un errore incerto, esamina l’elenco prima di inviare nuovamente POST. La restituzione del risultato può non riuscire dopo una modifica e un altro POST può creare un invio duplicato.

Il pannello di risposta di riferimento API può elencare 200 per la creazione; gestire la risposta di risorsa **201 Created** per questa operazione. Non richiedere una relazione con il revisore o un commento di revisione per un record in sospeso. Il recapito delle notifiche non è un criterio di successo per la creazione.

### Paginazione, ordinamento, inclusione ed errori

La risposta di creazione è una risorsa, non un elenco impaginato. Non sono presenti controlli di ordinamento o inclusione. Le funzioni di creazione e inclusione amministratore non sono supportate.

| Condizione | Risposta del pubblico | Recupero |
| --- | --- | --- |
| Dati mancanti o matrice di campi obbligatori | 400; titolo mancante in dati/campi | Correggere il corpo JSON completo |
| Funzione disabilitata | 403; `ERROR_NO_PERMISSION` | L’Amministratore controlla lo stato abilitato per l’apprendimento esterno |
| Campo o risposta mancante/disabilitato/non valido | 400; `ERROR_BAD_REQUEST` con dettagli campo | Aggiorna le impostazioni e correggi ID, risposte obbligatorie e valori |
| URL allegato non consentito o non valido | 400; `ERROR_BAD_REQUEST` con dettagli URL | Verifica le impostazioni degli allegati e l’URL di caricamento effettivo per S3 |
| Valori payload di sola lettura | 400; `Field Unexpected` | Rimuovi modifiche solo risposta |
| Accesso/ruolo token errato | 401; errore di autorizzazione | Verifica contesto Allievo e concessioni |
| Errore di trasferimento, interno o di rilettura | Dettagli errore; un errore interno può essere 400 | Verifica lo stato esistente prima di ripetere la creazione |

Utilizza i passaggi ordinati specifici del proprietario in [Risoluzione degli errori](#troubleshoot-errors).

## Endpoint 4

**GET /externalLearnings/{id}**

### Scopo e accesso

Leggi l’invio dell’Allievo autenticato, inclusi i campi disponibili e le informazioni di revisione. Utilizzarlo per confermare una scrittura o visualizzare lo stato di un invio.

| Allievo | Amministrazione | Autorizzazione | Velocità | Operazione completata |
| --- | --- | --- | --- | --- |
| Invio proprio nell’account del token | Non supportato | `learner:read` | 15 richieste/minuto | 200; una risorsa `externalLearning` |

### Parametri e richiesta

| Parametro | Posizione | Necessario | Significato |
| --- | --- | --- | --- |
| `id` | Tracciato | Sì | ID di invio restituito da POST o elenco dell’Allievo |
| `fields[externalLearning]` | Richiesta | No | Selezione facoltativa dei campi di risposta |

**Nessun corpo.** Sostituisci l’ID fittizio con un ID reale ottenuto da `POST /externalLearnings` o `GET /externalLearnings` nello stesso contesto dell’Allievo.

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86002
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Esempio abbreviato di invio approvato:

```json
{
  "data": {
    "id": "86002",
    "type": "externalLearning",
    "attributes": {
      "title": "Data visualization clinic",
      "creationSource": "LEARNER",
      "status": "APPROVED",
      "createdAt": "2026-05-18T10:00:00.000Z",
      "modifiedAt": "2026-05-18T12:00:00.000Z",
      "reviewedAt": "2026-05-18T12:00:00.000Z",
      "reviewerComment": "Completion evidence accepted.",
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Data visualization clinic"
        },
        {
          "id": "duration",
          "type": "JSON_OBJECT",
          "value": {
            "timeSpan": 2,
            "period": "HOURS"
          }
        }
      ]
    },
    "relationships": {
      "reviewerUserId": {
        "data": {
          "id": "48201",
          "type": "user"
        }
      }
    }
  }
}
```

### Leggi la risposta

- `data.id` e `data.type` identificano l&#39;invio.
- `data.attributes.fields` contiene voci di risposta. Associa ogni voce alle impostazioni in base all&#39;ID campo, quindi interpreta le relative `value` utilizzando le regole dei campi di definizione/sistema.
- È possibile omettere `reviewedAt`, `reviewerComment` e `relationships.reviewerUserId`. La loro assenza non è una garanzia universale di non revisione.
- Quando esiste il collegamento del revisore, è possibile utilizzare `type=user` e ID in un `GET /users/{id}` autorizzato. Vedere la procedura dettagliata per [chiamata pulita](#conventions-pagination-and-include-support). Questo endpoint non restituisce alcun profilo utente incluso.

### Paginazione, ordinamento, inclusione ed errori

Lettura a risorsa singola senza impaginazione o ordinamento. Gli Allievi non possono includere e nidificare i percorsi di inclusione; le operazioni di amministrazione non sono supportate.

Un ID di invio mancante, esterno o non numerico restituisce **400**, con `code=OBJECT_DOESNT_EXIST` e titolo **L&#39;oggetto non esiste**. Non si tratta di una risposta di dettaglio vuota. L’elenco degli Allievi, invece, può restituire correttamente una matrice vuota.

| Condizione | Risposta all’ispezione | Controllo successivo |
| --- | --- | --- |
| Invio non disponibile per l’Allievo | 400; `OBJECT_DOESNT_EXIST` | Riscopri un ID di invio personalizzato dall’elenco; mantieni il contesto del token o dell’account |
| Ruolo/accesso errato | 401; errore di autorizzazione | L’Amministratore di integrazione controlla le concessioni; lo sviluppatore utilizza il contesto dell’Allievo |
| Campi selezionati non validi | 400; titolo di selezione dei campi | Correggere la query sui campi di risposta |
| Errore interno | Titolo/dettagli errore | Segui [Risoluzione degli errori](#troubleshoot-errors) |

Un Amministratore non può autorizzare questa lettura fornendo un ID copiato dall’account o dall’invio di un altro Allievo.

## Punto finale 5

**PUT /externalLearnings/{id}**

### Scopo e accesso

Aggiorna l’invio in sospeso dell’Allievo. Questa operazione utilizza PUT, ma gli attributi di scrittura omessi rimangono invariati. Una matrice `fields` fornita sostituisce tutte le risposte archiviate. Non si tratta di un&#39;unione delle sole voci modificate.

| Allievo | Amministrazione | Autorizzazione | Velocità | Operazione completata |
| --- | --- | --- | --- | --- |
| Presentazione in sospeso | Non supportato | `learner:write` | 15 richieste/minuto | 200; risorsa `externalLearning` aggiornata |

Impossibile modificare gli invii approvati e rifiutati con questa operazione. Gli invii in sospeso esistenti possono rimanere modificabili quando l’account disabilita i nuovi invii per l’apprendimento esterno. Le verifiche relative alla proprietà e ai campi/valori sono ancora valide.

### Parametri e payload

| Parametro o chiave JSON | Posizione | Necessario | Significato |
| --- | --- | --- | --- |
| `id` | Tracciato | Sì | ID di invio proprio ottenuto da POST o dall’elenco/dettaglio dell’Allievo |
| `data.type` | Corpo JSON | Sì | `externalLearning` |
| `data.attributes.fields` | Corpo JSON | No | Se fornito, completare l&#39;array di risposte sostitutivo con campi obbligatori abilitati |
| `data.attributes.submissionUrl` | Corpo JSON | No | Nuovo URL S3 supportato per la sostituzione degli allegati; l&#39;URL CDN restituito effettivo non è una sostituzione |
| `fields[externalLearning]` | Richiesta | No | Selezione facoltativa dei campi di risposta |

La richiesta è un **PUT JSON-body**, non una chiamata solo query o un PATCH. Non includere `data.id`: il percorso identifica la destinazione e un ID corpo non viene utilizzato come controllo di uguaglianza o concorrenza.

### Prerequisiti e valori da sostituire

1. **Amministratore di integrazione:** confermare `learner:write` e il contesto dell’Allievo, più `learner:read` per la preparazione e la conferma.
2. **Sviluppatore:** Ottenere l&#39;ID di invio effettivo da POST o `GET /externalLearnings`, quindi leggerne i dettagli con lo stesso contesto dell&#39;Allievo.
3. **Allievo e sviluppatore:** Conferma `status=PENDING`. L&#39;esempio approvato con ID 86002 è per un esempio di sola lettura; gli esempi di aggiornamento indicano il 86001 ID in sospeso del fittizio di destinazione.
4. **Amministratore e sviluppatore:** rivedere le definizioni dei campi correnti. Includi tutti i campi obbligatori abilitati durante la sostituzione delle risposte e conserva tutte le risposte facoltative che devono rimanere memorizzate.
5. **Sviluppatore:** Sostituire tutti gli ID/UUID e i valori di esempio. Per un nuovo allegato, utilizzare il caricamento effettivo di S3 completato e confermare che gli allegati accettino il nuovo URL.

### Esempio A: sostituire la matrice di risposte, mantenere l&#39;allegato

**Metodo/percorso:** `PUT https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86001`.

**Autorizzazione richiesta:** `learner:write`.

**Prerequisiti:** La destinazione effettiva è di proprietà dell&#39;Allievo ed è in sospeso. Tutte e cinque le definizioni di risposta elencate sono abilitate; il corpo include tutti i campi obbligatori abilitati. Il campo elenco a discesa fittizio e gli ID opzione devono essere sostituiti con valori da `GET /externalLearningSettings`.

**Sostituire:** ID di invio del percorso dalla creazione/elenco, UUID a discesa dalle impostazioni e i valori di apprendimento. L&#39;omissione di `submissionUrl` lascia invariati tutti gli allegati archiviati.

```http
PUT https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86001
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corpo JSON pronto per l’operazione Incolla:

```json
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop - completed"
        },
        {
          "id": "duration",
          "type": "JSON_OBJECT",
          "value": {
            "timeSpan": 6,
            "period": "HOURS"
          }
        },
        {
          "id": "date",
          "type": "JSON_OBJECT",
          "value": {
            "start_date": "2026-05-15T09:00:00Z",
            "end_date": "2026-05-15T15:00:00Z"
          }
        },
        {
          "id": "score",
          "type": "JSON_OBJECT",
          "value": {
            "max_score": 100,
            "achieved_score": 92
          }
        },
        {
          "id": "11111111-2222-4333-8444-555555555555",
          "type": "DROPDOWN",
          "value": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee"
        }
      ]
    }
  }
}
```

Non ridurre questo corpo alla sola voce del punteggio se il titolo o altri campi sono obbligatori. Una risposta facoltativa omessa da un array sostitutivo fornito non viene mantenuta automaticamente.

### Esempio B: sostituire solo l’allegato

**Metodo/percorso:** `PUT https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86001`.

**Autorizzazione richiesta:** `learner:write`; le impostazioni/letture di caricamento richiedono `learner:read`.

**Prerequisiti:** possedere una destinazione in sospeso e un caricamento S3 completato supportato; gli allegati accettano un nuovo URL. Nessuna matrice di risposte specificata, pertanto le risposte esistenti rimangono invariate.

**Sostituire:** l&#39;ID percorso dalla creazione/elenco e l&#39;URL fittizio con l&#39;URL S3 caricato effettivo.

```http
PUT https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86001
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corpo JSON pronto per l’operazione Incolla:

```json
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "https://example-upload-bucket.s3.us-east-1.amazonaws.com/external-learning/88888888-9999-4aaa-8bbb-cccccccccccc/workshop-updated.pdf"
    }
  }
}
```

L’URL di esempio non è un caricamento reale. Non modificare un allegato modificando un URL CDN o inviando di nuovo un URL CDN restituito diverso: un input CDN riconosciuto viene ignorato per la sostituzione. Un URL null, mancante o vuoto non cancella l&#39;allegato.

### Risposta e conferma

Ad esempio A, una risorsa illustrativa **200 OK** è:

```json
{
  "data": {
    "id": "86001",
    "type": "externalLearning",
    "attributes": {
      "title": "Project facilitation workshop - completed",
      "creationSource": "LEARNER",
      "status": "PENDING",
      "createdAt": "2026-05-18T14:20:00.000Z",
      "modifiedAt": "2026-05-18T14:30:00.000Z",
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop - completed"
        },
        {
          "id": "duration",
          "type": "JSON_OBJECT",
          "value": {
            "timeSpan": 6,
            "period": "HOURS"
          }
        },
        {
          "id": "date",
          "type": "JSON_OBJECT",
          "value": {
            "start_date": "2026-05-15T09:00:00Z",
            "end_date": "2026-05-15T15:00:00Z"
          }
        },
        {
          "id": "score",
          "type": "JSON_OBJECT",
          "value": {
            "max_score": 100,
            "achieved_score": 92
          }
        },
        {
          "id": "11111111-2222-4333-8444-555555555555",
          "type": "DROPDOWN",
          "value": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee"
        }
      ]
    }
  }
}
```

1. Confermare che `data.id` è la destinazione del percorso prevista e `data.type=externalLearning`.
2. Confrontare la matrice di risposte restituita con la sostituzione completa prevista. Controllare il titolo tramite la risposta `title` e la proiezione del titolo di sola lettura.
3. Per la sostituzione degli allegati, esaminare il `submissionUrl` restituito e il flusso di lavoro di visualizzazione/download delle prove consentito. Può essere un URL di recapito del contenuto anziché l&#39;URL S3 inviato.
4. Leggi `GET /externalLearnings/{id}` con lo stesso contesto di Allievo quando è necessaria la conferma. Non considerare un aggiornamento vuoto o un `modifiedAt` modificato solo come prova che un attributo ignorato è stato modificato.
5. Prima di ritentare una scrittura incerta, controllare il record. Non utilizzare richieste PUT ripetute come meccanismo di aggiornamento dello stato; utilizzare GET.

### Paginazione, ordinamento, inclusione ed errori

La risposta è una risorsa, senza impaginazione, ordinamento o inclusione. L’aggiornamento amministratore e l’inclusione amministratore non sono supportati.

| Condizione | Dettaglio HTTP/pubblico | Recupero |
| --- | --- | --- |
| Destinazione numerica mancante quando la funzione è abilitata | 404; `ERROR_NOT_FOUND` | Riscopri un ID di destinazione e un contesto dell&#39;account |
| Proprietario diverso | 403; `ERROR_NO_PERMISSION` | Utilizza il contesto dell’Allievo corretto; non aggiungere una query ID utente |
| Già approvato/rifiutato | 409; `ERROR_UPDATE_CONFLICT` | Stato di lettura e utilizzo del flusso di lavoro di revisione/nuovo invio, non di un altro tentativo di modifica |
| Funzione disabilitata senza una destinazione in sospeso idonea | 403; `ERROR_NO_PERMISSION` | L&#39;amministratore verifica lo stato abilitato; lo sviluppatore conferma la destinazione effettiva |
| Matrice di risposte incompleta/non valida | 400; `ERROR_BAD_REQUEST` | Aggiorna le impostazioni e invia la sostituzione completa prevista |
| Nuovo URL non consentito/non valido | 400; `ERROR_BAD_REQUEST` | Verifica allegati e caricamento S3 completato |
| Valori di sola lettura o corpo non valido | 400; titolo/dettagli payload | Correggere il codice JSON; non copiare l’intera risorsa di GET |
| Ruolo/accesso errato | 401; errore di autorizzazione | Verifica contesto Allievo e concessioni |
| Errore interno/di riavvio | Dettagli errore | Stato di Inspect prima di ripetere la modifica |

La convalida può segnalare prima un prerequisito precedente non riuscito; una richiesta di account disabilitata con una destinazione non disponibile non ha la garanzia di raggiungere lo stesso controllo non trovato di una richiesta di account abilitata. Utilizza i passaggi ordinati in [Risoluzione degli errori](#troubleshoot-errors).

## Risoluzione degli errori

Leggere prima lo **stato HTTP**, quindi i `code`, `errorId`, `title` e `source.info` disponibili. Non assumere una singola struttura `meta.error` per questa famiglia. Non tutti gli errori contengono sia code che errorId.

Una risposta al conflitto abbreviata può essere simile alla seguente:

```json
{
  "errorId": "ERROR_UPDATE_CONFLICT",
  "title": "An internal error occurred",
  "source": {
    "info": "Submission cannot be updated as it is already APPROVED"
  }
}
```

L’ID errore e le informazioni specifici possono essere più utili del titolo generale. Nelle tabelle seguenti vengono descritti i passaggi di risoluzione dei problemi **in ordine**. Sostituire i segnaposto dei messaggi come `<fieldId>`, `<type>` e `<submissionId>` con i valori riportati nella risposta effettiva.

**Proprietà interfaccia utente:** l&#39;amministratore dell&#39;integrazione possiede le autorizzazioni dell&#39;applicazione e la configurazione delle autorizzazioni in **Applicazioni**. L’Amministratore possiede la configurazione del campo di apprendimento esterno dell’account. Le decisioni di revisione sono di proprietà del Manager/revisore designato. Gli autori non risolvono i blocchi di formati token, JSON di risposta ai campi, proprietà o revisione modificando le impostazioni del corso. Se non viene applicata alcuna modifica dell’interfaccia utente, lo sviluppatore corregge la richiesta e non inventa una soluzione alternativa alla configurazione.

### Errori di autenticazione e di ruolo

| Risposta o condizione | Procedure ordinate per la risoluzione dei problemi |
| --- | --- |
| 401; `Unauthorized Access`, ruolo effettivo errato o errore di accesso al token | &#x200B;1. **Sviluppatore:** Controllare l&#39;host regionale e l&#39;autorizzazione al portatore. Utilizzare il token dell&#39;Allievo connesso anziché il contesto di amministrazione.<br>2. **Amministratore dell’integrazione:** verifica le autorizzazioni di lettura/scrittura degli allievi dell’applicazione nelle applicazioni e nel contesto account/utente autorizzato. Un token scaduto o non valido deve essere corretto tramite OAuth, non tramite un&#39;impostazione della funzionalità Autore/Amministratore.<br>3. **Sviluppatore:** riprova la lettura o la scrittura richiesta con l’autorizzazione dell’Allievo corretta; non modificare il selettore di riferimenti API come correzione dell’autorizzazione. |

Per un token non valido, utilizza il flusso di lavoro di rinnovo/riautorizzazione OAuth supportato. Non inviare mai segreti client o token di aggiornamento a un’interfaccia Allievo pubblica né includerli in un esempio di supporto.

### Campi per i corpi delle richieste, i parametri e le risposte

| Titolo o condizione pubblica | Procedure ordinate per la risoluzione dei problemi |
| --- | --- |
| 400; `Data object missing` | &#x200B;1. **Sviluppatore:** Aggiungi l&#39;oggetto `data` di primo livello e `type=externalLearning` esatti al corpo JSON.<br>2. **Sviluppatore:** Confronto con l&#39;esempio completo di POST/PUT. Nessuna impostazione dell&#39;interfaccia utente amministratore o autore consente di correggere la busta.<br>3. **Sviluppatore:** inviare nuovamente il corpo corretto in un account di test e ispezionare la risorsa restituita. |
| 400; `Field Missing`, con `source.info=fields` in fase di creazione | &#x200B;1. **Sviluppatore:** Specificare una matrice `data.attributes.fields` non Null.<br>2. **Amministratore e sviluppatore:** rivedere le definizioni dei campi obbligatori abilitate. L&#39;array deve inoltre soddisfare i requisiti dell&#39;account. Non rimuovere le impostazioni obbligatorie per compensare un membro JSON mancante.<br>3. **Sviluppatore:** Inviare il corpo di creazione completo e confermare le risposte nella risposta 201. |
| 400; `Field Unexpected` | &#x200B;1. **Sviluppatore:** Rimuovi le modifiche note relative alla sola risposta, ad esempio lo stato, le marche temporali, `attributes.title` o le relazioni tra revisori. Solo i campi e l&#39;URL di invio sono attributi di scrittura.<br>2. **Sviluppatore:** Utilizzare l&#39;esempio di scrittura, non una risorsa di GET copiata. Nessuna autorizzazione dell&#39;interfaccia utente amministratore/autore rende scrivibili questi membri.<br>3. **Sviluppatore:** Riprovare e confermare le modifiche supportate previste. |
| 400; `Field Type incorrect` | &#x200B;1. **Sviluppatore:** Controllare il tipo JSON dell&#39;attributo denominato; fields è una matrice e submissionUrl è una stringa.<br>2. **Amministratore e sviluppatore:** Per i valori di risposta, confrontare con la definizione del campo dell&#39;account. Nessuna modifica dell&#39;interfaccia utente corregge una mancata corrispondenza tra matrice e stringa.<br>3. **Sviluppatore:** invia valori digitati correttamente e analizza la matrice dei campi risultante. |
| 400; `Allowed fields` o un titolo in formato corpo/attributo non valido | &#x200B;1. **Sviluppatore:** Ripristinare la forma dati/tipo/attributi completa e utilizzare solo gli attributi di scrittura consentiti.<br>2. **Sviluppatore:** Controllare il codice JSON valido e il corpo effettivo, non solo il modello di risposta del riferimento. Nessuna modifica dell&#39;interfaccia utente amministratore/autore si applica al formato JSON non valido.<br>3. **Sviluppatore:** invia nuovamente l&#39;esempio di POST o PUT appropriato con valori di account reali. |
| 400; `Incorrect field key` | &#x200B;1. **Sviluppatore:** Utilizza `fields[externalLearning]` o `fields[externalLearningSettings]` per il tipo di risposta effettivo.<br>2. **Sviluppatore:** Correggere la chiave di query; questa non è una richiesta di modifica della definizione del campo di un account nell&#39;interfaccia utente amministratore.<br>3. **Sviluppatore:** riprova prima senza selezionare il campo, quindi aggiungi la selezione corretta. |
| 400; `Incorrect field value` per la selezione della risposta | &#x200B;1. **Sviluppatore:** utilizzare il nome esatto dell&#39;attributo della risorsa o della relazione, ad esempio title, status o reviewerUserId.<br>2. **Sviluppatore:** Separa la selezione delle risposte dagli ID di risposta personalizzati; la configurazione del campo Amministratore/Autore non è una correzione per una query errata del campo di risposta.<br>3. **Sviluppatore:** Riprovare una chiamata pulita e quindi la query corretta. |
| 400; paginazione negativa/non intera o errore generico di input numerico | &#x200B;1. **Sviluppatore:** Utilizzare numeri interi; l&#39;offset deve essere non negativo e il limite deve essere positivo.<br>2. **Sviluppatore:** Rimuovere le chiavi di query non supportate. Nessuna modifica dell&#39;interfaccia utente amministratore/autore corregge la sintassi numerica delle query.<br>3. **Sviluppatore:** Riprovare con offset 0/limit 10, quindi avanzare normalmente. |
| 400; `Page limit exceeded` perché il limite è troppo grande | &#x200B;1. **Sviluppatore:** Utilizza fino a 100 senza inclusione; rimuovi inclusione non supportata. Una query di inclusione non vuota ha un limite di 10.<br>2. **Sviluppatore:** correggere le dimensioni della pagina anziché modificare le impostazioni dell&#39;account o dell&#39;autore.<br>3. **Sviluppatore:** Avviare nuovamente la sequenza di pagine con un limite positivo valido. |
| 400; `Page limit exceeded` a offset 5000 o superiore | &#x200B;1. **Sviluppatore:** Fermatevi prima del limite massimo; non seguite un collegamento successivo oltre.<br>2. **Sviluppatore:** non introdurre un batch di ID o un cursore per ignorare il limite. Nessun override dell&#39;interfaccia utente amministratore/autore fa parte di questo endpoint.<br>3. **Sviluppatore:** Riavvia le scansioni successive dalla prima pagina con le protezioni per collegamento duplicato/ripetuto. |
| 400; `Unsupported Media Types` | &#x200B;1. **Sviluppatore:** invia l&#39;intestazione Accetta API JSON e, per POST/PUT, il tipo di contenuto JSON mostrato in questa guida.<br>2. **Sviluppatore:** Controllare le intestazioni e il corpo effettivi della richiesta. Nessuna impostazione dell&#39;interfaccia utente amministratore/autore modifica una richiesta di supporto non valida.<br>3. **Sviluppatore:** Riprovare il metodo o il percorso supportato con intestazioni corrette. |
| 400; `Method Not Supported` | &#x200B;1. **Sviluppatore:** Utilizzare il metodo nella matrice dell&#39;endpoint; l&#39;aggiornamento dell&#39;invio è PUT, non PATCH.<br>2. **Sviluppatore:** non aggiungere metodi di revisione, eliminazione o scrittura delle impostazioni in questi percorsi. Nessuna modifica del ruolo nell&#39;interfaccia utente crea un&#39;operazione pubblica mancante.<br>3. **Sviluppatore:** Riprovare la richiesta supportata. |

Gli attributi sconosciuti possono anche essere ignorati anziché rifiutati. Una risposta corretta non è una prova che un campo non documentato sia cambiato; leggere i campi dei risultati supportati.

### Destinazione, proprietà, stato di revisione e disponibilità

| Risposta e messaggio | Procedure ordinate per la risoluzione dei problemi |
| --- | --- |
| Dettagli GET: 400; `code=OBJECT_DOESNT_EXIST`, titolo `Object doesn't exist` | &#x200B;1. **Sviluppatore:** ottieni un ID di invio personale da POST o dall&#39;elenco degli Allievi; non indovinare gli ID né utilizzare l&#39;ID di un altro Allievo.<br>2. **Amministratore/Allievo:** Conferma il contesto dell’account e dell’Allievo previsti. L&#39;accesso all&#39;interfaccia utente dell&#39;amministratore non sovrascrive la visibilità dell&#39;API per soli allievi.<br>3. **Sviluppatore:** Riprovare con lo stesso Allievo autorizzato; gestire il record non disponibile senza creare dati. |
| PUT: 404; `ERROR_NOT_FOUND`; Invio apprendimento esterno con ID &#39;<submissionId>&#39; non trovato | &#x200B;1. **Sviluppatore:** Riscopri un ID di invio numerico dall&#39;elenco dell&#39;Allievo e controlla il contesto regionale/dell&#39;account.<br>2. **Amministratore/Allievo:** confermare l’Allievo e il record previsti; non considerare un token di amministratore come un lettore di destinazione alternativo.<br>3. **Sviluppatore:** Aggiornare solo un record in sospeso proprio esistente. Un controllo precedente della disponibilità può produrre un errore diverso quando la funzione è disattivata. |
| PUT: 403; `ERROR_NO_PERMISSION`; l&#39;invio non appartiene all&#39;utente specificato | &#x200B;1. **Sviluppatore:** Interrompere la richiesta di proprietà incrociata e confermare quale token dell&#39;Allievo è in uso.<br>2. **Amministratore/Amministratore di integrazione:** rivedere l&#39;autorizzazione utente/account prevista; né le impostazioni Autore né le concessioni API del contesto di amministrazione consentono l&#39;invio di modifiche da parte di un altro Allievo.<br>3. **Sviluppatore:** utilizza un flusso di lavoro autorizzato per record propri, non una query con ID utente aggiunto. |
| PUT: 409; `ERROR_UPDATE_CONFLICT`; impossibile aggiornare l&#39;invio perché è già APPROVATO o RIFIUTATO | &#x200B;1. **Sviluppatore:** Leggere lo stato corrente e interrompere i tentativi della stessa modifica.<br>2. **Manager/revisore designato:** Controllare la decisione di revisione registrata. Nessun interruttore delle autorizzazioni Amministratore/Autore rende modificabile un record chiuso tramite questo PUT.<br>3. **Allievo:** utilizza un flusso di lavoro appropriato per l’invio di nuovi corsi se è necessario un nuovo record di apprendimento e la creazione dell’account è abilitata; non sovrascrivere lo stato di revisione. |
| Creazione o inidoneità dell’aggiornamento: 403; `ERROR_NO_PERMISSION`; la funzione di apprendimento esterno non è abilitata per questo account | &#x200B;1. **Sviluppatore:** lettura delle impostazioni e, per l&#39;aggiornamento, lettura/identificazione del record desiderato.<br>2. **Amministratore:** verifica lo stato abilitato per l’apprendimento esterno e l’account previsto. Le autorizzazioni di integrazione o le impostazioni dei corsi per Autori non abilitano una funzione disabilitata.<br>3. **Sviluppatore:** crea solo se abilitato; un record esistente in sospeso di proprietà può essere idoneo per l&#39;aggiornamento, ma non si tratta di un aggiramento generale della proprietà, dello stato di revisione o dei controlli dei campi. |

### Definizioni dei campi e valori ordinari

Questi errori del campo aziendale utilizzano **400**, `errorId=ERROR_BAD_REQUEST` e il messaggio dettagliato in `source.info`.

| Messaggio | Procedure ordinate per la risoluzione dei problemi |
| --- | --- |
| Campi obbligatori mancanti: <fieldIds> | &#x200B;1. **Sviluppatore:** leggere le impostazioni e includere tutti i campi non allegati obbligatori abilitati.<br>2. **Amministratore:** verifica la configurazione del campo obbligatorio/abilitato. In PUT, verificare che la sostituzione prevista contenga risposte obbligatorie, non solo voci modificate.<br>3. **Sviluppatore:** invia nuovamente l&#39;array di campi previsto completo ed esamina le risposte restituite. |
| Campo con ID &#39;<fieldId>&#39; non è definito nelle impostazioni dell&#39;account | &#x200B;1. **Sviluppatore:** Sostituire l&#39;ID indovinato/non aggiornato con quello restituito in coreFields/customFields.<br>2. **Amministratore:** rivedere le definizioni dei campi configurati dell&#39;account. Non creare un UUID nella richiesta.<br>3. **Sviluppatore:** riprova con l&#39;ID corrente esatto e la forma del valore corretta. |
| Campo &#39;<fieldId>&#39; non è abilitato | &#x200B;1. **Sviluppatore:** Rimuovere la risposta disabilitata dalla richiesta a meno che non venga modificata la configurazione dell&#39;account.<br>2. **Amministratore:** Verificare lo stato abilitato del campo. L&#39;abilitazione deve essere una decisione di criterio intenzionale e non una soluzione di formattazione.<br>3. **Sviluppatore:** Aggiorna le impostazioni e invia nuovamente l&#39;array completo appropriato. |
| Campo &#39;<fieldId>&#39; tipo non corrispondente: previsto &#39;<type>&#39; | &#x200B;1. **Sviluppatore:** Utilizzare il tipo della definizione restituita o omettere il tipo di risposta. Mantenere il valore digitato correttamente.<br>2. **Amministratore:** Verificare il tipo di campo configurato e il controllo modulo desiderato. Gli autori non modificano questa impostazione pubblicando il contenuto del corso.<br>3. **Sviluppatore:** riprova con la definizione/valore corretto; il punteggio/data/durata del sistema richiede ancora le forme degli oggetti. |
| Campo &#39;<fieldId>&#39; ha un valore non valido | &#x200B;1. **Sviluppatore/Allievo:** Specificare un valore valido. Le risposte obbligatorie non possono essere null e `TEXT` risposte non devono contenere le sequenze rifiutate elencate in [Valori dei campi consentiti](#allowed-field-values).<br>2. **Amministratore:** Verificare il tipo, lo stato abilitato e lo stato obbligatorio della definizione. Non ignorare un&#39;autorizzazione o il controllo del contenuto tramite impostazioni dell&#39;interfaccia utente non correlate.<br>3. **Sviluppatore:** Inviare il valore corretto e confermarlo nella risposta. |
| Campo &#39;<fieldId>Il valore &#39; deve essere un numero compreso nell&#39;intervallo integer | &#x200B;1. **Sviluppatore:** Inviare una scalare compatibile con numeri interi all&#39;interno di un intervallo di numeri interi, non un oggetto o un valore frazionario/di forma stringa che non può essere analizzato.<br>2. **Amministratore:** Verificare che la definizione prevista sia un NUMERO scalare, non il campo del punteggio strutturato.<br>3. **Sviluppatore:** Riprovare con la risposta numerica corretta. |
| Campo &#39;<fieldId>&#39; valore deve essere booleano (true/false) | &#x200B;1. **Sviluppatore:** Invia JSON vero o falso; non utilizzare sì/no o 1/0.<br>2. **Amministratore:** Verificare che il campo sia CHECKBOX e che l&#39;integrazione utilizzi il controllo corretto.<br>3. **Sviluppatore:** Riprovare e controllare il valore booleano. |
| Campo &#39;<fieldId>&#39; valore non valido | &#x200B;1. **Sviluppatore:** Invia l&#39;opzione_id corrente dalle opzioni di quel campo, non un&#39;etichetta di visualizzazione.<br>2. **Amministratore:** rivedere il menu a discesa configurato e i relativi ID opzione; lo sviluppatore aggiorna le impostazioni dopo la modifica dell&#39;opzione.<br>3. **Sviluppatore:** riprova utilizzando l&#39;ID opzione del campo selezionato. |
| Campo &#39;<fieldId>Il valore &#39; deve essere un timestamp UTC ISO 8601 valido | &#x200B;1. **Sviluppatore:** Invia un timestamp UTC ISO 8601 valido con Z; il messaggio dettagliato include un timestamp di esempio.<br>2. **Amministratore:** confermare la definizione scalare di TIMESTAMP prevista. Per il campo data di sistema, lo sviluppatore utilizza invece l&#39;oggetto data. Nessuna modifica dell&#39;interfaccia utente corregge una stringa di timestamp non valida.<br>3. **Sviluppatore:** Riprovare a leggere il valore dalla forma corretta. |
| Campo &#39;<fieldId>&#39; ha un tipo non supportato | &#x200B;1. **Sviluppatore:** Utilizzare una combinazione di definizione/valore supportata. JSON_OBJECT è per i campi di sistema strutturati e non per un oggetto personalizzato arbitrario.<br>2. **Amministratore:** Controllare il tipo configurato del campo. Non reinterpretare una definizione disabilitata o incompatibile nel client.<br>3. **Sviluppatore:** Aggiorna le impostazioni e invia la forma di risposta supportata. |

### Errori relativi a punteggio, data e durata

Questi errori utilizzano anche **400 ERROR_BAD_REQUEST**. Le risposte strutturate opzionali vuote non creano valori di apprendimento predefiniti.

| Messaggio o condizione | Procedure ordinate per la risoluzione dei problemi |
| --- | --- |
| il campo del punteggio deve contenere i valori numerici max_score e achievements_score | &#x200B;1. **Sviluppatore:** Invia un oggetto punteggio con entrambe le chiavi popolate; se la risposta è facoltativa e sconosciuta, omettetela.<br>2. **Amministratore:** verifica se il punteggio è abilitato e obbligatorio. Nessuna impostazione di valutazione Autore riempie un punteggio di apprendimento esterno.<br>3. **Sviluppatore:** Riprovare il punteggio completo e confermare i valori archiviati. |
| il campo punteggio max_score e achievements_score deve essere un numero intero | &#x200B;1. **Sviluppatore:** Utilizzare valori interi, non frazioni o stringhe non numeriche.<br>2. **Amministratore:** confermare la definizione del punteggio strutturato; nessuna impostazione dell&#39;interfaccia utente corregge il JSON numerico.<br>3. **Sviluppatore:** Riprovare con numeri interi validi. |
| max_score non può essere negativo | &#x200B;1. **Sviluppatore/Allievo:** Correggere il punteggio massimo a un numero intero non negativo e assicurarsi che i dati di apprendimento siano esatti.<br>2. **Amministratore:** verifica i requisiti del campo del punteggio, non i livelli del corso non correlati.<br>3. **Sviluppatore:** Invia il punteggio corretto; mantieni il punteggio raggiunto non negativo anche nell&#39;integrazione. |
| completed_score non può superare max_score | &#x200B;1. **Sviluppatore/Allievo:** ha ottenuto il punteggio massimo o corretto in base al risultato effettivo.<br>2. **Amministratore:** rivedere la definizione del punteggio. Una modifica delle autorizzazioni non è una correzione numerica.<br>3. **Sviluppatore:** Riprovare e controllare entrambi i valori di punteggio. |
| il valore del campo data deve essere un oggetto JSON con almeno uno dei valori start_date o end_date forniti | &#x200B;1. **Sviluppatore:** Utilizzare l&#39;oggetto data visualizzato in questa guida e includere un valore start_date o end_date valido quando richiesto/compilato. Il testo completo dell&#39;errore include anche l&#39;esempio dell&#39;oggetto.<br>2. **Amministratore:** data di revisione abilitata/configurazione obbligatoria. Nessun&#39;impostazione del modulo Autore fornisce questo valore.<br>3. **Sviluppatore:** Riprovare la voce di data dalla forma corretta. |
| Il valore &#39;start_date&#39; o &#39;end_date&#39; del campo deve essere un timestamp UTC ISO 8601 valido | &#x200B;1. **Sviluppatore:** Correggere la stringa del timestamp denominato all&#39;interno dell&#39;oggetto data.<br>2. **Amministratore:** Conferma i requisiti del campo data. Nessuna modifica dell&#39;interfaccia utente rende valida una stringa di timestamp non valida.<br>3. **Sviluppatore:** Riprovare i valori UTC validi e confermare la navigazione della data nei campi[].value. |
| start_date deve essere precedente o uguale a end_date | &#x200B;1. **Sviluppatore/Allievo:** correggere l&#39;ordine cronologico per riflettere l&#39;esperienza di apprendimento effettiva.<br>2. **Amministratore:** rivedere la definizione della data. Non è presente alcuna sostituzione Autore/autorizzazione per le date stornate.<br>3. **Sviluppatore:** Riprovare e controllare entrambe le date restituite. |
| start_date non deve essere precedente a 1900-01-01T00:00:00Z | &#x200B;1. **Sviluppatore/Allievo:** Correggere un valore storico non valido in una data di inizio supportata accurata.<br>2. **Amministratore:** rivedere il requisito della data; non creare una data solo per ignorare la convalida.<br>3. **Sviluppatore:** Inviare il valore supportato corretto. |
| il valore del campo duration deve essere un oggetto JSON con timeSpan e period forniti | &#x200B;1. **Sviluppatore:** Specificare l&#39;oggetto di durata completo. Il messaggio completo include un esempio timeSpan/period.<br>2. **Amministratore:** verifica la durata abilitata/configurazione obbligatoria. Nessuna impostazione relativa alla durata del corso per Autore riempie questa risposta esterna.<br>3. **Sviluppatore:** Riprovare con entrambi i valori e controllare il risultato. |
| duration timeSpan deve essere un numero intero positivo | &#x200B;1. **Sviluppatore/Allievo:** Fornire una durata intera positiva accurata; non utilizzare valori zero, negativi o frazionari.<br>2. **Amministratore:** Confermare la definizione della durata prevista; nessuna impostazione dell&#39;interfaccia utente corregge un numero non valido.<br>3. **Sviluppatore:** Riprovare e leggere il valore della durata. |
| la durata deve essere compresa tra MINUTI, ORE, GIORNI, SETTIMANE, MESI, ANNI (con distinzione tra maiuscole e minuscole) | &#x200B;1. **Sviluppatore:** Utilizzare uno di questi valori maiuscoli esatti.<br>2. **Sviluppatore:** Formattazione richiesta corretta. Non è necessaria alcuna modifica dell&#39;interfaccia utente di amministratore/autore per le lettere maiuscole/minuscole.<br>3. **Sviluppatore:** Riprovare l&#39;oggetto di durata completo. |

### Errori allegati

Questi errori utilizzano **400 ERROR_BAD_REQUEST** a meno che non venga superato in precedenza un altro prerequisito.

| Messaggio o condizione | Procedure ordinate per la risoluzione dei problemi |
| --- | --- |
| submissionUrl è obbligatorio | &#x200B;1. **Sviluppatore:** completare il caricamento supportato e includere l&#39;URL S3 effettivo al momento della creazione.<br>2. **Amministratore:** verifica allegati abilitata/configurazione obbligatoria. Modificare i criteri solo se previsto, per non ignorare le prove richieste.<br>3. **Sviluppatore:** ritentare il corpo di creazione completo e ispezionare l&#39;URL dell&#39;allegato restituito. |
| submissionUrl non accettato quando il campo allegati è disabilitato | &#x200B;1. **Sviluppatore:** Rimuovere il nuovo URL dalla richiesta quando gli allegati non sono consentiti.<br>2. **Amministratore:** Verificare lo stato degli allegati abilitati. Un&#39;impostazione di concessione o di creazione non la ignora.<br>3. **Sviluppatore:** Aggiorna le impostazioni e invia nuovamente la richiesta appropriata. |
| submissionUrl deve essere un URL S3 valido | &#x200B;1. **Sviluppatore:** utilizzare l&#39;URL di caricamento S3 HTTPS supportato completato, non un percorso locale, un sito arbitrario o l&#39;URL di esempio CDN.<br>2. **Amministratore/sviluppatore dell’integrazione:** verificare l’autorizzazione di lettura dell’Allievo per le chiamate di firma/informazioni sul caricamento supportate; l’Amministratore verifica se gli allegati vengono accettati. Nessuna impostazione dell&#39;interfaccia utente corregge un URL non valido.<br>3. **Sviluppatore:** riprova con l&#39;URL effettivo del file caricato e conferma il risultato. |
| Campo &#39;<fieldId>&#39; di tipo FILE_UPLOAD deve essere fornito come submissionUrl, non nei campi | &#x200B;1. **Sviluppatore:** Spostare la gestione degli allegati in attributes.submissionUrl e rimuovere la risposta FILE_UPLOAD.<br>2. **Amministratore:** rivedere la configurazione degli allegati; non modificare il tipo di valore per far finta che il contenuto del file sia testo.<br>3. **Sviluppatore:** invia il corpo dalla forma corretta. |
| Impossibile scaricare l&#39;invio da S3 o caricare l&#39;invio su CDN | &#x200B;1. **Sviluppatore:** Verificare che il caricamento effettivo supportato esista e che l&#39;URL sia intatto. Rimuovere i segreti dagli esempi di diagnostica.<br>2. **Amministratore/sviluppatore dell&#39;integrazione:** controllare l&#39;autorizzazione del flusso di lavoro di caricamento; l&#39;amministratore conferma la configurazione degli allegati. Gli errori di trasferimento/servizio non sono stati corretti tramite le impostazioni del corso Autore.<br>3. **Sviluppatore:** invii esistenti di Inspect prima di ritentare la creazione; riassegnazione di un errore di trasferimento persistente con dettagli della richiesta redatta. |

Un URL CDN esistente riconosciuto su PUT può essere ignorato senza errori. Confermare la sostituzione dell&#39;allegato dall&#39;URL archiviato restituito, non solo dallo stato di operazione completata.

### Guasti interni ed esiti incerti

1. **Sviluppatore:** stato di Inspect, errorId/code, title e source.info redatta. Alcuni errori interni o restituiti da risorse utilizzano 400 con **Si è verificato un errore interno**; non si supponga che ogni 400 sia un errore di formato JSON.
2. **Sviluppatore:** Leggere l&#39;elenco/i dettagli dell&#39;Allievo per determinare se la modifica prevista si è verificata prima di ripetere una mutazione. Mantieni disponibili l’ID di destinazione e i valori previsti.
3. **Amministratore di integrazione:** Confermare l&#39;autorizzazione dell&#39;applicazione ancora valida. **Amministratore:** Confermare l&#39;account e la configurazione previsti. Né il ruolo né l&#39;Autore devono modificare le impostazioni non correlate per nascondere un errore del servizio.
4. **Sviluppatore/supporto:** Riprovare le letture appropriate con ritardi limitati quando l&#39;errore è transitorio. Ridimensiona gli errori persistenti con metodo/percorso, stato HTTP, campi di errore pertinenti e configurazione/ID rediti. Non includere token, segreti, valori di firma, URL di prove riservate o diagnostica interna.

## Note importanti sull’utilizzo

- **In sospeso non approvato.** POST crea un record in sospeso. La revisione non è stata completata né con la creazione né con il caricamento di un certificato.
- **Qui vengono esposti solo i record dell’Allievo.** In questa famiglia non sono supportati filtri ID utente o route di elenco/creazione/aggiornamento amministrative.
- **PUT non è una sostituzione completa delle risorse.** Gli attributi di scrittura omessi rimangono invariati, mentre una matrice di campi fornita sostituisce la matrice di risposte memorizzata. Le risposte facoltative omesse nell&#39;array non vengono unite automaticamente.
- **Nessuna operazione di eliminazione/cancellazione in questo punto.** L&#39;URL di invio Null, mancante o vuoto non rimuove un allegato. Un URL CDN restituito non è un nuovo input di allegato.
- **I campi di sola lettura rimangono di sola lettura.** Invia titolo come risposta al campo, non attributi.titolo. Le informazioni relative a stato, origine di creazione, data e ora e revisore non possono essere modificate tramite queste operazioni di scrittura.
- **L&#39;ID percorso controlla PUT.** L’ID del corpo non è un controllo di uguaglianza, prevenzione dei duplicati o concorrenza per l’identità. Omettetela.
- **La disattivazione della funzionalità non chiude i record esistenti in sospeso.** Gli invii in sospeso di proprietà possono rimanere idonei per l&#39;aggiornamento. Quando è disattivata, la convalida dei campi principali per tali modifiche segue le definizioni di base predefinite anziché presumere che le sostituzioni dei campi principali memorizzate rimangano attive; rivedere le risposte di base richieste con l’Amministratore se la convalida dei campi differisce dalla configurazione memorizzata visualizzata.
- **Nessun valore inventato inserito.** Il punteggio, la durata o le date di apprendimento omessi non diventano una data di conseguimento o completamento predefinita. Le marche temporali create/modificate dal server sono distinte dalle date di apprendimento inviate.
- **L&#39;assenza non è una prova di inesistenza.** Gli attributi nullable e il collegamento del revisore possono essere omessi; le modifiche del ciclo di vita dell&#39;utente possono rimuovere le informazioni di revisione identificate senza cancellare lo stato di revisione.
- **La paginazione non è un feed di modifica.** I record modificati possono spostarsi tra le pagine offset. In questa posizione non è presente un cursore supportato, una query modificata dopo l&#39;esecuzione, un checkpoint durevole o un flusso di eliminazione.
- **Un collegamento successivo non è una garanzia.** Può portare a una pagina vuota o oltre il soffitto di offset. Per l&#39;attraversamento affidabile delle pagine sono necessari limiti positivi, controlli dell&#39;origine e protezioni a collegamento ripetuto.
- **Non dipendere dall&#39;input ignorato.** Attributi sconosciuti e chiavi di query non supportate non consentono di aggiungere funzionalità. L’inclusione non supportata influisce sui limiti degli elenchi e gli id possono influire sulla generazione di collegamenti successivi senza selezionare un batch supportato.
- **Questi invii sono record di apprendimento separati.** Non presumere che questa famiglia iscriva l’Allievo a un corso di formazione, aggiorni l’avanzamento del corso o rilasci un premio ALM come effetto collaterale.

## Creare flussi di lavoro comuni

### Creare un modulo di invio basato sulla configurazione

1. Ottenere l’autorizzazione di lettura/scrittura per l’Allievo per il flusso di lavoro desiderato.
2. Leggi GET /externalLearningSettings. Verifica lo stato abilitato prima di offrire la creazione; i record propri esistenti possono ancora essere visualizzati quando i nuovi invii sono disattivati.
3. Presenta i campi principali/personalizzati abilitati utilizzando etichette, tipi di valore, ordine e valori obbligatori restituiti. Utilizza una casella di controllo per i valori booleani e gli ID di opzione effettivi per i valori a discesa.
4. Separa l&#39;input dell&#39;allegato dalle risposte normali. Determinare se il campo degli allegati accetta o richiede un caricamento.
5. Conserva gli ID dei campi e delle opzioni presenti nella risposta con il modulo. Aggiornare le definizioni prima di inviare un modulo obsoleto dopo la modifica della configurazione.
6. Invia solo gli attributi consentiti e mostra l’ID o lo stato di invio restituito. Non impostare l’invio di un modulo come campo di revisione di sola lettura o timestamp.

### Invia apprendimento con prove

1. Conferma che l’apprendimento e le evidenze appartengano all’Allievo autenticato.
2. Leggi i requisiti correnti per campi e allegati con accesso in lettura per gli Allievi.
3. Completa il caricamento supportato utilizzando le informazioni di caricamento e i requisiti di firma. Mantieni private le credenziali di caricamento e gli URL sensibili.
4. Send POST /externalLearnings con l’URL S3 effettivo e l’array di risposte completo richiesto.
5. Handle 201 Created e keep data.id. Visualizzare lo stato in sospeso restituito e le informazioni sugli allegati archiviati disponibili.
6. Leggere il record più tardi per lo stato di revisione. Non derivare l’approvazione solo da un messaggio e-mail, dal caricamento di file o dal completamento HTTP.

### Rivedere un inoltro in sospeso

1. Scopri l’ID di invio personalizzato dalla creazione o l’elenco dell’Allievo.
2. Leggere i dettagli correnti e confermare lo stato in sospeso prima della modifica. Il revisore può modificare lo stato mentre il modulo dell’Allievo è aperto.
3. Aggiorna le impostazioni. Creare l&#39;array di risposte previsto completo, mantenendo le risposte facoltative che devono rimanere memorizzate.
4. Invia PUT con quella matrice, un nuovo URL S3 supportato se si sostituisce l&#39;evidenza o entrambi. Omettere un attributo che deve rimanere invariato.
5. Confrontare il record restituito con i valori desiderati. Gestire 409 leggendo lo stato di revisione corrente invece di ritentare la stessa modifica.
6. Per un record approvato/rifiutato, utilizza il flusso di lavoro appropriato per invio/revisione; queste API non lo riaprono.

### Aggiornare la cronologia di invio di un Allievo

1. Avvia GET /externalLearnings allo scostamento 0 con un limite positivo e con lo stesso contesto di Allievo/account durante l’analisi.
2. Elabora ogni membro dati e confronta i record utilizzando il tipo e l&#39;ID. Considera modifiedAt come informazioni restituite, non come filtro modificato da.
3. Seguire i collegamenti successivi solo per l&#39;origine regionale approvata e inferiore a offset 5000. Arresto in caso di risultati vuoti o di assenza della continuazione.
4. Protezione da record duplicati, record spostati e collegamenti ripetuti mentre la cronologia dell’Allievo cambia.
5. Inizia aggiornamenti successivi dalla prima pagina. Non salvare uno scostamento o un cursore inventato come posizione di sincronizzazione durevole.

## Preparazione per l&#39;avvio

| Verifica | Proprietario | Conferma |
| --- | --- | --- |
| Account regionale e contesto Allievo | Amministratore/sviluppatore dell’integrazione | Le autorizzazioni e le richieste utilizzano l’host assegnato e l’Allievo previsto |
| Concessioni OAuth richieste | Amministratore di integrazione | Le letture utilizzano l&#39;Allievo:read; le scritture utilizzano l&#39;Allievo:write; un flusso di lavoro combinato presenta entrambi |
| Configurazione dell’account e dei campi | Amministratore/sviluppatore | Le impostazioni lette forniscono i campi abilitati/obbligatori correnti e gli ID campi/opzioni reali |
| Scrivi forma corpo | Sviluppatore | inviluppo dati/tipo/attributi; solo campi/inoltroUrl; nessun valore di sola lettura o ID corpo copiato |
| Accuratezza del valore di apprendimento | Allievo/sviluppatore | Date/durata/punteggio validi e informazioni veritiere sull’apprendimento; nessuna impostazione predefinita creata |
| Flusso di prova | Sviluppatore/Amministratore | URL di caricamento supportato effettivo completato e configurazione degli allegati appropriata |
| Crea/aggiorna risultati | Sviluppatore | Gestisci 201 per POST, 200 per PUT e conferma ID/campi/stato effettivi |
| Blocchi di proprietà e revisione | Sviluppatore/revisore | Le modifiche tra proprietari e approvate/rifiutate vengono gestite senza soluzioni alternative di autorizzazione. |
| Paginazione e inclusione | Sviluppatore | Limiti positivi, offset soffitto, gestione di collegamenti vuoti/ripetuti; nessun tasto include/filter/ID/cursor non supportato |
| Privacy e ripristino | Sviluppatore/Amministratore di integrazione | Nessun URL segreto o prova sensibile in registri/esempi; scritture incerte verificate prima di riprovare |

Utilizza un account di test per le creazioni di rappresentanti, gli aggiornamenti in sospeso, la convalida dei campi, la gestione degli allegati e il comportamento dello stato di revisione. Prepara un record di supporto redatto contenente il metodo/percorso, lo stato HTTP, i campi di errore pubblici pertinenti e l&#39;azione desiderata. Separa la prova dell&#39;azione dell&#39;applicazione dai token al portatore e dalle prove personali.

## Domande frequenti

**Un token di amministratore può leggere tutti gli invii di apprendimento esterno?**
N. Tutte e cinque le operazioni di questa famiglia sono di soli utenti in formazione e riguardano l’account o gli invii autenticati dell’Allievo. Le responsabilità amministrative di impostazione e revisione sono separate da questi endpoint pubblici.

**L’apprendimento esterno è uguale a un profilo di registrazione esterno?**
N. Questa famiglia registra gli invii di apprendimento esterni. Non crea un profilo di registrazione utente esterno né esegue un flusso di lavoro di iscrizione.

**Perché viene creato Return 201 quando il pannello di riferimento ne elenca 200?**
L&#39;handle **201 creato** con la risorsa externalLearning restituita per POST /externalLearnings. Mantieni data.id e conferma stato/risposte da quella risorsa.

**È presente un&#39;operazione PATCH?**
N. Update utilizza PUT /externalLearnings/{id}. Gli attributi omessi vengono mantenuti; una matrice di campi fornita sostituisce le risposte memorizzate.

**È possibile inviare solo il punteggio modificato in una matrice di campi?**
Solo se tale matrice è anche il set di risposte archiviato completo e soddisfa i campi obbligatori abilitati. Una matrice sostitutiva non unisce le risposte non modificate del record precedente.

**È possibile modificare gli attributi.title, status o reviewerComment?**
N. Modificare la risposta del titolo all&#39;interno dei campi. Stato revisione/commenti, origine creazione e timestamp sono di sola lettura attraverso queste mutazioni.

**È possibile modificare un inoltro rifiutato o riaprirne uno approvato?**
Non con questo PUT. Gli invii approvati e rifiutati sono bloccati per le modifiche degli allievi. Quando è necessario un nuovo record, utilizza un flusso di lavoro appropriato per invio/revisione.

**Perché un aggiornamento in sospeso può ancora funzionare se abilitato è false?**
I record in sospeso esistenti presentano un&#39;eccezione di idoneità all&#39;aggiornamento. La nuova creazione rimane bloccata e la proprietà, la convalida dei campi e le restrizioni relative allo stato di revisione sono ancora applicabili.

**È necessario inviare un URL CDN o S3?**
Per la creazione con evidenza, utilizza l’URL di caricamento S3 supportato. Per la sostituzione degli allegati su PUT, utilizza un nuovo URL S3 supportato. Un URL CDN restituito riconosciuto su PUT non sostituisce l&#39;allegato memorizzato, ma viene ignorato a tale scopo.

**Come rimuovere un allegato?**
Nessuna operazione di eliminazione degli allegati supportata. L&#39;elemento SubmitUrl mancante, null o vuoto non viene cancellato.

**Dove posso ottenere gli ID dei campi personalizzati e delle opzioni del menu a discesa?**
Leggi GET /externalLearningSettings. Gli ID campo si trovano in coreFields/customFields; gli ID opzione di un menu a discesa si trovano nelle relative opzioni[].option_id. Le etichette e gli UUID generati dal client non sono sostitutivi.

**È possibile utilizzare include=reviewerUserId o un percorso di revisore più approfondito?**
N. Non sono disponibili percorsi di inclusione supportati per queste cinque operazioni. Leggi il collegamento del revisore disponibile e utilizza un GET /users/{id} autorizzato separatamente; abbina tipo e ID e rispetta la visibilità dell&#39;utente.

**Un revisore assente indica che il record non è mai stato rivisto?**
Non necessariamente. Il concatenamento e altri valori che ammettono i valori Null possono essere omessi, anche dopo una modifica del ciclo di vita di un utente. Anziché inventare un’identità, utilizza lo stato disponibile e il timestamp di revisione.

**È possibile salvare un cursore o un offset per la sincronizzazione successiva?**
In questo punto non esiste alcun cursore supportato e le pagine con offset non sono checkpoint durevoli. Avvia una nuova scansione e utilizza limiti positivi, il soffitto di scostamento e le salvaguardie a collegamento duplicato/ripetuto.

**Ogni 400 indica che il formato JSON non è corretto?**
N. Inspect indica il titolo effettivo, il codice/errorId e source.info. Alcuni errori interni o restituiti utilizzano il valore 400 e una mutazione potrebbe essere stata completata prima della restituzione della relativa risorsa. Verificare lo stato prima di riprovare POST.

## &#x200B;17. Risorse aggiuntive

- [Scegliere il riferimento API Swagger USA, UE o APAC](#test-in-the-swagger-api-reference).
- [Manuale per sviluppatori Adobe Learning Manager](https://experienceleague.adobe.com/it/docs/learning-manager/using/integration/developer-manual).
- [Guida utente di Adobe Learning Manager](https://experienceleague.adobe.com/it/docs/learning-manager/using/user-guide).

Utilizzare il riferimento a livello di area per l&#39;host assegnato dell&#39;account. Seleziona Ruolo modifica la vista API, non le autorizzazioni dell’applicazione. Escludi token e dati personali dagli esempi condivisi di URL di richiesta, URL breve e risposta.
