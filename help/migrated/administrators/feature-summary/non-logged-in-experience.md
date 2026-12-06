---
description: Spiega come gli Amministratori possono pubblicare pagine di apprendimento e cataloghi rivolti al pubblico per i visitatori anonimi, tra cui funzionalità chiave, widget supportati, prerequisiti (Connettore di accesso ai dati di formazione), limitazioni e indicazioni per la configurazione, la scalabilità e la migrazione dalla home page legacy senza accesso.
jcr-language: en_us
title: Configurare e gestire le pagine senza accesso
exl-id: e4685cab-08ca-4b6b-93f4-a9eecf382dc4
source-git-commit: 08bee52ef36e08ec7c1d5904b422a5e13a246037
workflow-type: tm+mt
source-wordcount: '2946'
ht-degree: 4%
---

# Apprendimento senza accesso in Adobe Learning Manager

L’esperienza senza accesso in Adobe Learning Manager consente alle organizzazioni di rendere accessibili ai visitatori i contenuti di apprendimento e le pagine del portale senza dover effettuare l’accesso. Questo aiuta le organizzazioni a raggiungere un pubblico esterno, promuovere programmi di formazione e fornire a potenziali Allievi, clienti e partner l’accesso a risorse di apprendimento disponibili pubblicamente.

Gli amministratori possono creare e personalizzare pagine pubbliche mediante un’interfaccia di trascinamento. Possono mostrare corsi, percorsi di apprendimento, categorie e contenuti promozionali utilizzando i widget supportati. Le opzioni di branding e localizzazione aiutano le organizzazioni a personalizzare l&#39;esperienza di apprendimento in base all&#39;identità del marchio e alle esigenze del pubblico.

I visitatori possono sfogliare cataloghi pubblici, cercare e filtrare i contenuti di apprendimento e visualizzare pagine di panoramica per corsi, percorsi di apprendimento e certificazioni.

<!-- When Administrators enable content playback, visitors can also play eligible self-paced learning modules that authors have marked for public consumption. Enrollment and personalized learning features continue to require visitors to sign in.-->

La pagina Catalogo pubblico in Impostazioni consente agli Amministratori di selezionare i cataloghi accessibili pubblicamente e di gestire il modo in cui i motori di ricerca e gli assistenti AI rilevano le pagine di apprendimento pubbliche. Gli Amministratori possono anche configurare i metadati delle pagine e la distribuzione dei dati per esperienze di apprendimento personalizzate o headless.

>[!NOTE]
>
> Le funzioni del catalogo pubblico nelle impostazioni Amministratore sostituiscono il connettore Accesso ai dati di formazione (TDA) precedentemente disponibile nell’Amministratore di integrazione. Per i clienti esistenti, le configurazioni vengono mantenute e i cataloghi abilitati in precedenza vengono selezionati automaticamente nelle impostazioni del catalogo pubblico.

## Casi d&#39;uso reali di esperienza senza accesso

- **Marketing e sensibilizzazione**: le organizzazioni possono promuovere i propri programmi di formazione a un pubblico esterno, ad esempio potenziali clienti, partner o candidati, rendendo pubblicamente accessibili i cataloghi dei corsi e i dettagli dei programmi.
- **Portali di formazione aziendali**: le aziende possono fornire un portale pubblico per informazioni sulla conformità o sull&#39;onboarding, consentendo ai nuovi assunti o appaltatori di vedere quale formazione è disponibile prima di ricevere le credenziali.
- **Pagine di destinazione evento o campagna**: le organizzazioni che eseguono campagne di apprendimento o eventi possono creare pagine pubbliche dedicate per evidenziare corsi, pianificazioni o risorse in primo piano, aumentando la visibilità e il coinvolgimento.
- **Ricerca e individuazione dell&#39;intelligenza artificiale**: rendi individuabili le pagine di apprendimento pubbliche da parte dei motori di ricerca e degli assistenti dell&#39;intelligenza artificiale supportati.
<!-- **Public learning**: Allow visitors to access eligible learning content without creating an account or signing in. -->

## Concetti chiave dell’esperienza senza accesso

L’esperienza senza accesso consente di mostrare pubblicamente i contenuti di apprendimento e le pagine del portale, consentendo ai visitatori di sfogliarli senza effettuare l’accesso.

- **Configura catalogo pubblico:** Attiva catalogo pubblico da **Impostazioni > Catalogo pubblico** e seleziona i cataloghi che desideri rendere accessibili al pubblico.
- **Personalizzare le pagine pubbliche:** creare pagine e menu, aggiungere widget supportati, configurare il branding e la localizzazione e visualizzare in anteprima le esperienze con accesso effettuato e non effettuato. La visibilità del widget si adatta in base allo stato di accesso del visitatore.
- **Abilita individuazione contenuti di apprendimento:** consente ai visitatori di sfogliare cataloghi pubblici, cercare e filtrare contenuti di apprendimento e visualizzare pagine di panoramica per corsi, percorsi di apprendimento e certificazioni senza accedere.
- **Configura la ricerca e l&#39;individuazione dell&#39;intelligenza artificiale:** controlla il modo in cui i motori di ricerca e gli assistenti dell&#39;intelligenza artificiale rilevano le pagine di apprendimento pubbliche. Configurare i metadati predefiniti e individuali degli oggetti di apprendimento per supportare l’individuazione.
- **Configura il recapito dei dati:** gestisci i domini e gli endpoint del servizio elencati come consentiti per esperienze di apprendimento personalizzate o headless. <!-- Use Public Catalog reports to monitor anonymous content consumption and monthly active visitors.-->
<!-- **Enable content playback:** Allow visitors to play eligible self-paced learning modules that authors have marked for public consumption. Enrollment and personalized learning features continue to require authentication. -->

## Esperienza senza accesso in ALM nativo

### Prerequisiti per l’esperienza senza accesso

Prima di configurare l’esperienza senza accesso in Adobe Learning Manager, assicurati di quanto segue:

- Disponi dell&#39;accesso come Amministratore a Adobe Learning Manager.
- I cataloghi che desideri rendere accessibili ai visitatori non connessi sono configurati come cataloghi pubblici.
- Il tuo account Adobe Learning Manager è configurato con un dominio personalizzato se desideri abilitare l&#39;individuazione pubblica tramite i motori di ricerca e gli assistenti AI.

### Cosa possono fare i visitatori senza effettuare l’accesso

A seconda della configurazione del catalogo pubblico, i visitatori possono:

- Sfoglia i cataloghi pubblici e filtra gli oggetti di apprendimento disponibili.
- Cerca contenuti di apprendimento disponibili pubblicamente.
- Visualizza pagine di panoramica su corsi, percorsi di apprendimento e certificazioni.
- Esplora i contenuti promozionali, i banner e i widget supportati sulle pagine pubbliche.
<!-- Play eligible self-paced learning modules when content playback is enabled and the modules are marked for public consumption by the author. -->
- I visitatori devono accedere per iscriversi agli oggetti di apprendimento o accedere alle funzionalità che richiedono un utente autenticato.

### Cosa non è disponibile senza effettuare l’accesso

In un sito non connesso, i visitatori non possono accedere a funzionalità o contenuti che richiedono l&#39;autenticazione dell&#39;utente. Non sono in grado di iscriversi ai corsi di formazione, avviare o seguire corsi o accedere a widget personalizzati come Il mio apprendimento, Calendario, Conformità, Classifica o Apprendimento sociale. Questi widget dipendono dai dati specifici dell&#39;utente e sono disponibili solo dopo l&#39;accesso.

### Widget supportati in modalità senza accesso

In modalità senza accesso, sono supportati solo i widget che non richiedono dati specifici dell’utente. Queste comprendono:

- Widget Categorie, che visualizza le categorie di formazione disponibili.
- Widget di corsi e percorsi, che mostra corsi e percorsi di apprendimento dal catalogo pubblico.
- Casella dei contenuti per l&#39;aggiunta di testo statico, immagini o contenuto promozionale.
- widget HTML, per incorporare contenuti HTML personalizzati.
- Widget Iframe, per visualizzare siti, video o strumenti esterni all’interno della pagina.
- I widget che richiedono un contesto utente, ad esempio Il mio apprendimento, Calendario, Conformità, Classifica e Apprendimento sociale, non sono disponibili in modalità di accesso non effettuato.

I widget che richiedono un contesto utente, ad esempio Il mio apprendimento, Calendario, Conformità, Classifica e Apprendimento sociale, non sono disponibili in modalità di accesso non effettuato.

### Avvia le opzioni della pagina principale

Nella pagina principale di Adobe Learning Manager, seleziona **Branding**. Quindi, nel riquadro a sinistra, seleziona Pagina principale senza accesso.

![opzioni della pagina principale](assets/non-logged-in-homepage.png)

*Seleziona la pagina principale senza accesso*

### Aggiungi un banner

Aggiungi un banner per qualsiasi annuncio di marketing o presenta l’argomento di tendenza del giorno. Seleziona **Aggiungi banner**.

![banner](assets/add-banner-image.png)

*Aggiungi un banner*

Individua la posizione dell’immagine da utilizzare come banner. Fornisci quindi un collegamento come pulsante di azione sull’immagine del banner.

### Aggiungi categorie

Questo componente può essere utilizzato per filtrare il catalogo in base a tag, abilità e catalogo. Questa sezione contiene un’intestazione e una descrizione per ciascuna categoria. Facendo clic, l’utente viene reindirizzato alla pagina del catalogo con i filtri applicati.

Selezionare **[!UICONTROL Aggiungi categoria]**. Quindi inserisci i dettagli per la categoria.

![aggiungi categoria](assets/add-category.png)

*Aggiungere le categorie*

Salva la categoria. La categoria viene aggiunta alla sezione.

### Aggiungi un catalogo

Aggiungi un catalogo per gli utenti che non hanno effettuato l’accesso in modo che possano sfogliare tutti i corsi di formazione sulla piattaforma.

![aggiungi catalogo](assets/add-catalog.png)

*Aggiungere un catalogo*

Saranno presenti tutti i corsi di formazione esportati.

## Attivazione del catalogo pubblico in Adobe Learning Manager {#activate-public-catalog}

Le impostazioni del **Catalogo pubblico** sostituiscono il connettore TDA precedentemente disponibile in **Amministratore dell’integrazione**, necessario per rendere accessibili i contenuti didattici ai visitatori non connessi. Ora puoi gestire l’accesso del pubblico ai contenuti di apprendimento direttamente da **Impostazioni** > **Catalogo pubblico** senza configurare un connettore separato.

>[!NOTE]
>
> A partire dalla versione di dicembre 2026, il connettore TDA non è più disponibile in **Amministratore integrazione**. Per i clienti esistenti, le configurazioni vengono mantenute e i cataloghi abilitati in precedenza vengono selezionati automaticamente nelle impostazioni **Catalogo pubblico**.

Prima dell&#39;attivazione, nella pagina **Catalogo pubblico** viene visualizzato un banner con un pulsante **Attiva catalogo pubblico**. Le impostazioni sotto il banner non saranno disponibili fino a quando non attiverete il catalogo pubblico. Una volta attivato, è possibile configurare l&#39;accesso al catalogo, la ricerca e l&#39;individuazione dell&#39;intelligenza artificiale <!--content playback -->, i metadati della pagina di panoramica e la distribuzione dei dati.

Per attivare il **catalogo pubblico**:

1. Accedi a Adobe Learning Manager come **Amministratore**.

2. Seleziona **Impostazioni** dal riquadro di navigazione a sinistra.

   ![Navigazione delle impostazioni dell&#39;amministratore](./assets/administrator-settings-navigation.png)

3. Seleziona **Catalogo pubblico**.

   Viene aperta la pagina **Catalogo pubblico**.

   ![Pagina delle impostazioni del catalogo pubblico](./assets/public-catalog-settings-page.png)

4. Seleziona **Attiva catalogo pubblico**.

   Viene visualizzata la finestra a comparsa **Attiva catalogo pubblico**.

   >[!NOTE]
   > 
   > L’attivazione del catalogo pubblico per un account non può essere annullata.

   ![Attiva conferma catalogo pubblico](./assets/activate-public-catalog-confirmation.png)

5. Seleziona **Procedi**.

   Viene visualizzato un messaggio di conferma che indica che **Catalogo pubblico** è stato attivato. È ora possibile configurare le impostazioni del **catalogo pubblico**.

   ![Attivazione del catalogo pubblico riuscita](./assets/public-catalog-activation-success.png)

Nella pagina **Catalogo pubblico** sono inoltre visualizzate le impostazioni del connettore **Accesso ai dati di formazione (TDA)** precedentemente disponibili in **Amministratore dell’integrazione**, inclusi i domini consentiti e gli URL del servizio nella sezione **Recapito dei dati**. Per ulteriori informazioni, visualizzare [Recapito dati](#update-training-data-access-integrations-for-public-catalog).

## Selezionare i cataloghi per l&#39;accesso pubblico

Scegli i cataloghi che i visitatori possono consultare. Solo gli oggetti di apprendimento in questi cataloghi appaiono pubblicamente e sono disponibili per i motori di ricerca e gli assistenti AI. Solo i cataloghi abilitati sono idonei per le esperienze senza accesso.

Per abilitare l’accesso al catalogo:

1. Seleziona **Modifica cataloghi** da **Accesso al catalogo**.

   Viene visualizzata la finestra di dialogo **Seleziona cataloghi pubblici**.

   ![Finestra di dialogo Seleziona cataloghi pubblici](./assets/select-public-catalogs-dialog.png)

2. Utilizza le seguenti opzioni per selezionare i cataloghi da rendere pubblici:

   | Opzione | Descrizione |
   | --- | --- |
   | Cerca cataloghi | Cerca un catalogo specifico per nome. |
   | Rendi pubblici tutti i cataloghi | Rendi pubblici tutti i cataloghi abilitati. Tutti i cataloghi aggiunti o abilitati in seguito vengono resi automaticamente pubblici. |
   | Seleziona tutto | Seleziona tutti i cataloghi attualmente elencati nella finestra di dialogo. |
   | Selezionare singoli cataloghi | Seleziona le caselle di controllo accanto ai cataloghi che desideri rendere pubblici. <br> **Nota**: per i nuovi account, tutti i cataloghi sono deselezionati per impostazione predefinita. Per gli account esistenti, i cataloghi abilitati in precedenza vengono selezionati automaticamente. |

3. Selezionare **Applica**.

   Gli oggetti di apprendimento dai cataloghi selezionati vengono visualizzati nel sito pubblico.

   ![Riepilogo selezione catalogo pubblico](./assets/public-catalog-selection-summary.png)

4. Seleziona **Salva**.

## Configurare l&#39;individuazione del corso pubblico

Le impostazioni di ricerca e individuazione dell&#39;intelligenza artificiale si applicano alle accademie ospitate da Adobe Learning Manager, note anche come accademie native, e richiedono un dominio personalizzato. Le accademie headless gestiscono il rendering e la ricerca per indicizzazione sul proprio front-end e utilizzano i metadati forniti da Adobe Learning Manager tramite l’API pubblica.

Adobe Learning Manager può rendere le pagine dei corsi pubblici per corsi, percorsi di apprendimento e certificazioni reperibili dai motori di ricerca e dagli assistenti AI. In qualità di Amministratore, puoi scegliere quali crawler possono accedere alle pagine pubbliche e quali titoli e descrizioni mostrare.

### Informazioni sull&#39;individuazione di corsi pubblici

I motori di ricerca e gli assistenti AI utilizzano programmi automatizzati, chiamati crawler, per leggere le pagine Web. Adobe Learning Manager consente di consentire o bloccare due gruppi di crawler per i cataloghi resi pubblici. Per ogni corso pubblico, Adobe Learning Manager genera un meta titolo dal titolo del corso, una meta descrizione dalla breve descrizione e dati strutturati.

Quando un crawler visita la pagina, Adobe Learning Manager fornisce una versione pre-renderizzata della pagina che include il titolo, la descrizione, i dettagli del corso e l’elenco dei moduli. Adobe Learning Manager genera anche una mappa del sito e un file robots.txt per ogni accademia, in base alle tue impostazioni. La mappa del sito elenca solo i corsi nei cataloghi selezionati e utilizza URL leggibili che includono il titolo del corso.

I crawler visualizzano solo ciò che un visitatore può vedere senza effettuare l’accesso. Consentendo un crawler non si garantisce che un motore di ricerca o un assistente AI indicizzi, classifichi o citi le pagine.

>[!NOTE]
> 
> Quando è abilitata l&#39;opzione **Scoperta pubblica**, i crawler basati su intelligenza artificiale possono leggere i metadati del corso quali titolo, descrizione, ID corso, tipo di apprendimento, durata, abilità e informazioni di completamento. I crawler non ricevono il contenuto del modulo.

Per abilitare l&#39;individuazione pubblica:

1. Abilita **Individuabilità pubblica**.

   Vengono visualizzate le opzioni **crawler consentiti** e **metadati pagina predefiniti**.

   >[!NOTE]
   > 
   > È possibile abilitare l&#39;individuazione pubblica solo per gli account con un dominio personalizzato.

   ![Impostazioni di individuazione pubblica](./assets/public-discoverability-settings.png)

2. Selezionare uno o entrambi i tipi di crawler dai **crawler consentiti**:

   1. **Crawler di ricerca**: consente ai motori di ricerca, ad esempio Googlebot, Bingbot e altri crawler di ricerca, di individuare le pagine del corso pubblico.

   2. **crawler basati su intelligenza artificiale**: consente agli assistenti basati su intelligenza artificiale quali OAI-SearchBot, Claude-SearchBot, PerplexityBot e altri di scoprire e fare riferimento ai corsi pubblici.

   >[!NOTE]
   > 
   > Adobe Learning Manager aggiorna il file **robots.txt** in base alla selezione del crawler. Quando **Individuazione pubblica** è disattivato, le pagine pubbliche restano accessibili tramite collegamenti diretti, ma i crawler gestiti da queste impostazioni non possono accedervi.

3. Immetti quanto segue nei **metadati di pagina predefiniti**:

   1. **Titolo meta**: immetti il titolo visualizzato come titolo nei risultati della ricerca. Puoi inserire fino a 60 caratteri.

   2. **Descrizione metadati**: immetti la descrizione visualizzata sotto il titolo nei risultati di ricerca. È possibile immettere un massimo di 160 caratteri.

      Adobe Learning Manager utilizza questi metadati per le pagine di catalogo e di ricerca e come fallback per gli oggetti di apprendimento senza metadati generati o specificati dall’autore.

4. Seleziona **Salva**.

### Controllare i metadati per singoli oggetti di apprendimento

La sezione **Metadati della pagina Panoramica** consente di configurare i metadati, ad esempio i titoli dei metadati e le descrizioni dei metadati, per i singoli oggetti di apprendimento. Puoi scegliere se Adobe Learning Manager deve generare automaticamente i metadati o consentire agli Autori di fornire i metadati per ogni corso, percorso di apprendimento e certificazione.

Per configurare i metadati della pagina Panoramica:

1. Se l’individuazione pubblica è abilitata, abilita i **metadati per oggetto di apprendimento** per utilizzare i singoli metadati per corsi, percorsi di apprendimento e certificazioni. Se è deselezionata, tutte le pagine di panoramica utilizzano i metadati di pagina predefiniti.

   **Nota:** Adobe Learning Manager genera automaticamente dati strutturati (JSON-LD) indipendentemente dall&#39;impostazione dei metadati. I metadati sono disponibili tramite API pubbliche sia per le accademie ospitate da Adobe che per quelle headless.

   ![Impostazioni metadati pagina di panoramica](./assets/overview-page-metadata-settings.png)

2. Selezionate una delle seguenti opzioni:

   | **Opzione** | **Descrizione** |
   |----|----|
   | **Generazione automatica per ogni oggetto di apprendimento** | Learning Manager scrive i metadati per ogni corso, percorso di apprendimento e certificazione dai relativi contenuti. |
   | **Compilazione da parte degli autori per ogni oggetto di apprendimento** | Gli autori scrivono il titolo e la descrizione della meta. |

   >[!NOTE]
   > 
   > Adobe Learning Manager genera automaticamente dati strutturati (JSON-LD), indipendentemente dal fatto che i metadati della pagina siano generati automaticamente o immessi manualmente dall’Autore. Aggiunge il codice JSON-LD alla sezione HTML head della pagina per aiutare i motori di ricerca e altri crawler a comprendere il contenuto e la struttura delle pagine di apprendimento pubbliche.
   >
   > Quando l’amministratore abilita l’opzione, gli autori possono fornire metadati, come il titolo e la descrizione dei metadati, ma non devono creare manualmente file JSON-LD.

3. Seleziona **Salva**.

   >[!NOTE]
   > 
   > Le modifiche al titolo del corso, alla descrizione del corso, al metotitolo o alla metadescrizione vengono visualizzate sul sito non connesso in circa 10-15 minuti.

## Aggiornamento delle integrazioni di Accesso ai dati di formazione per il catalogo pubblico

La sezione **Distribuzione dei dati** consente di configurare gli endpoint del servizio e i domini consentiti per la distribuzione e la ricerca di contenuti di apprendimento pubblici tramite un front-end personalizzato o headless.

Se in precedenza hai utilizzato il connettore Accesso ai dati di formazione (TDA) per fornire contenuti di apprendimento tramite un sito headless o un&#39;esperienza senza accesso, Adobe Learning Manager ora determina quali cataloghi visualizzare in base alle impostazioni del **catalogo pubblico**. Verifica i cataloghi selezionati, i domini consentiti e gli endpoint del servizio per assicurarti che l&#39;esperienza di apprendimento pubblica esistente continui a funzionare.

### Verifica i cataloghi per l’integrazione

La sezione **Recapito dei dati** fornisce gli endpoint di recupero e ricerca necessari per recapitare ed eseguire ricerche nel contenuto del catalogo pubblico su un front-end personalizzato o headless. Adobe Learning Manager genera automaticamente questi endpoint quando si attiva **Catalogo pubblico**. Utilizza gli endpoint generati per configurare l’integrazione.

Completa questi passaggi per ogni catalogo utilizzato dalla tua esperienza pubblica:

1. Immetti i domini in **Consenti domini elencati** in **Endpoint**. **Consenti domini elencati** specifica i domini autorizzati a chiamare gli endpoint. Questo campo è obbligatorio per front-end personalizzati o headless. In caso contrario, è facoltativo.

   ![Impostazioni endpoint recapito dati](./assets/data-delivery-endpoints-settings.png)

2. Selezionare **Copia** per copiare gli URL del servizio che si desidera utilizzare:

   1. **URL del servizio di recupero dati**: endpoint CDN che fornisce contenuti e risorse di formazione al front-end.

   2. **URL servizio di ricerca**: endpoint che consente di eseguire ricerche e filtraggi nel catalogo pubblico.

3. Seleziona **Salva**.

<!--
## Download Public Catalog Reports

Public Catalog Reports in Adobe Learning Manager allow Administrators to track learning content consumption by visitors who access public catalogs without signing in. These reports provide insights into the content accessed by visitors and the number of unique non-logged-in users who consume learning content each month.

The following reports are available:
- **Content consumption**: Provides details of the learning content accessed by non-logged-in visitors within a selected date range, including the visitor ID, access date and time, content type, and associated learning objects.
- **Monthly active users**: Provides a monthly count of unique non-logged-in visitors who consume learning content. Multiple content accesses by the same visitor within a month are counted as a single user.

Both reports are available for download in CSV format.

View [Download Public Catalog reports](../feature-summary/reports.md#public-catalog-reports) for more information.
-->

### Informazioni su quando visualizzare le modifiche nel sito pubblico

La visualizzazione delle modifiche apportate a oggetti di apprendimento, cataloghi e impostazioni del catalogo pubblico in Adobe Learning Manager potrebbe richiedere del tempo nel sito pubblico. Nella tabella seguente viene descritto il tempo previsto per l&#39;applicazione di ogni modifica.

| **Azione** | **Modalità di elaborazione delle modifiche** | **Ora di visualizzazione** |
|----|----|----|
| Creazione, aggiornamento o eliminazione di un oggetto di apprendimento | La sincronizzazione viene eseguita ogni 15 minuti, seguiti da 1 a 5 minuti di elaborazione. | Da 15 a 20 minuti |
| Aggiunta o rimozione di un oggetto di apprendimento da un catalogo | La sincronizzazione viene eseguita ogni 15 minuti, seguiti da 1 a 5 minuti di elaborazione. | Da 15 a 20 minuti |
| Aggiungi o rimuovi cataloghi in **Impostazioni** > **Catalogo pubblico** > **Modifica cataloghi** | La sincronizzazione viene eseguita ogni 30 minuti, seguiti da 5-30 minuti di elaborazione. Consente di visualizzare le modifiche fino a un giorno. | Fino a 1 giorno |
| Attivazione o disattivazione di Public Discoverability | Le modifiche vengono applicate una volta al giorno. | Fino a 1 giorno |

## Utilizzare il contenuto del catalogo pubblico sui siti AEM

Scopri come rendere disponibili ai visitatori anonimi gli oggetti di apprendimento e i moduli del corso sui siti Adobe Experience Manager (AEM) utilizzando la funzione Catalogo pubblico di Adobe Learning Manager.

Adobe Learning Manager estende la funzionalità del Catalogo pubblico alle esperienze di apprendimento AEM supportate. I visitatori anonimi possono scoprire oggetti di apprendimento associati ai cataloghi pubblici. <!-- and access eligible course modules that authors have enabled for public consumption. -->

### Visibilità del catalogo pubblico

AEM rispetta la configurazione del catalogo pubblico in Adobe Learning Manager. A sostegno delle esperienze di apprendimento dell’AEM:

- Solo i cataloghi configurati come pubblici sono disponibili per i visitatori anonimi.
- I visitatori anonimi possono visualizzare solo corsi e percorsi di apprendimento associati a cataloghi pubblici.
- Gli oggetti di apprendimento non associati a un catalogo pubblico non vengono visualizzati dai visitatori che non hanno effettuato l’accesso.

Gli amministratori possono gestire la visibilità del catalogo pubblico selezionando **Impostazioni** > **Catalogo pubblico** in Adobe Learning Manager.

>[!NOTE]
>
> Solo gli oggetti di apprendimento associati ai cataloghi pubblici sono disponibili per i visitatori anonimi nelle esperienze di apprendimento AEM supportate.

### Accesso ai contenuti formativi sui siti AEM

I visitatori anonimi possono sfogliare i cataloghi pubblici e visualizzare i dettagli degli oggetti di apprendimento associati senza accedere a Adobe Learning Manager.

Nella pagina Oggetto di apprendimento nell’AEM:

- I visitatori possono visualizzare i dettagli degli oggetti di apprendimento e i moduli disponibili senza accedere.
- I visitatori devono accedere per avviare i moduli e accedere ai contenuti di apprendimento.

Le organizzazioni possono rendere pubblicamente disponibili le informazioni sugli oggetti di apprendimento, limitando l’accesso ai contenuti di apprendimento agli Allievi che hanno effettuato l’accesso.

>[!NOTE]
>
> Rendere pubblico un catalogo consente ai visitatori di scoprire gli oggetti di apprendimento associati, ma non consente l’accesso ai contenuti di apprendimento sottostanti.

## Domande frequenti

+++ Perché le modifiche agli oggetti di apprendimento non vengono riportate immediatamente nel sito pubblico?

Le modifiche agli oggetti di apprendimento e ai metadati associati potrebbero richiedere del tempo per essere visualizzate nell’esperienza senza accesso. Rispetto al precedente ciclo di esportazione giornaliero, gli aggiornamenti si riflettono in circa 10-15 minuti.

Se le modifiche recenti non sono visibili nel sito pubblico, gli amministratori e gli autori devono consentire il completamento del processo di sincronizzazione prima di controllarlo di nuovo.

>[!NOTE]
>
>Durante la dimostrazione delle feature è stato osservato un intervallo di sincronizzazione di 10-15 minuti. Per informazioni sui tempi di produzione supportati, consultare il contratto di servizio (SLA) per la sincronizzazione Adobe Learning Manager pubblicato.

+++

+++ Perché un amministratore non può abilitare l&#39;accesso del crawler?

L&#39;accesso del crawler per la pubblica individuazione richiede che l&#39;account Adobe Learning Manager utilizzi un dominio personalizzato. Prima di abilitare l&#39;accesso del crawler, l&#39;amministratore deve verificare che un dominio personalizzato sia configurato per l&#39;account.

+++
