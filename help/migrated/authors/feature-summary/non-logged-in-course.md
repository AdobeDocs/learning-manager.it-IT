---
title: Gestire i metadati di ricerca per gli oggetti di apprendimento
description: Modifica i meta titoli e le meta descrizioni per controllare la modalità di visualizzazione di corsi, percorsi di apprendimento e certificazioni nei motori di ricerca e negli assistenti AI in Adobe Learning Manager.
source-git-commit: d0e6ca1bc7e74c18b555ee253caae2ee4b7c8943
workflow-type: tm+mt
source-wordcount: '426'
ht-degree: 0%
---
<!--
# Create a course for non-logged-in Learners

Adobe Learning Manager allows Authors to make selected self-paced modules available to visitors without requiring them to sign in. This helps prospective learners preview course content before creating an account and allows organizations to make learning content accessible to a wider audience.

As an Author, you can control which supported course modules are publicly consumable, restrict public access when needed, and manage metadata for courses, learning paths and certifications to improve discoverability through search engines and AI assistants.
-->

# Gestire i metadati di ricerca per gli oggetti di apprendimento

Adobe Learning Manager consente agli Autori di gestire i metadati per corsi, percorsi di apprendimento e certificazioni per migliorare la loro individuazione tramite motori di ricerca e assistenti AI. Ciò aiuta i potenziali Allievi a scoprire opportunità di apprendimento pertinenti.

In qualità di Autore, puoi gestire i titoli dei metadati e le descrizioni dei metadati per gli oggetti di apprendimento per controllare il modo in cui le informazioni vengono visualizzate nei risultati della ricerca.

>[!NOTE]
> 
> Gli oggetti di apprendimento sono individuabili pubblicamente solo quando un Amministratore attiva il Catalogo pubblico e rende pubblici i cataloghi associati. La modifica di metadati personalizzati richiede la configurazione Amministratore. La ricerca e l&#39;individuazione dell&#39;intelligenza artificiale sono disponibili solo per gli account con un dominio personalizzato.

## Modificare i metadati di ricerca e intelligenza artificiale per gli oggetti di apprendimento

Quando l’Amministratore abilita la generazione automatica dei metadati, Adobe Learning Manager genera automaticamente metadati per corsi, percorsi di apprendimento e certificazioni, inclusi titoli meta, descrizioni e dati strutturati. I motori di ricerca e gli assistenti AI utilizzano queste informazioni per scoprire e visualizzare i dettagli degli oggetti di apprendimento. Non ricevono il contenuto del modulo.

La pagina **Metadati di ricerca e intelligenza artificiale** è disponibile solo per i corsi, i percorsi di apprendimento e le certificazioni pubblicati quando un Amministratore abilita **Compilazione Autori per ogni oggetto di apprendimento** nelle impostazioni **Catalogo pubblico**. Se questa opzione non è attivata, Adobe Learning Manager utilizza i metadati generati automaticamente.

Gli Autori possono fornire un meta titolo e una meta descrizione per corsi, percorsi di apprendimento e certificazioni. I valori predefiniti sono i seguenti:

- **Titolo meta**: utilizza il titolo dell’oggetto di apprendimento.

- **Meta description**: utilizza la descrizione breve dell’oggetto di apprendimento.

Per personalizzare i metadati per un corso pubblicato:

1. Passa alla pagina **Catalogo corsi**.

2. Apri il corso per il quale desideri modificare i metadati.

   ![Pagina dei metadati di ricerca del corso](./assets/course-search-metadata-page.png)

3. Selezionare **Cerca metadati**.

   Viene aperta la pagina **Cerca metadati** per il corso con i seguenti dettagli:

   1. **Titolo meta**: visualizza il titolo dell’oggetto di apprendimento.

   2. **Meta description**: visualizza la descrizione breve dell’oggetto di apprendimento.

4. Seleziona **Modifica**.

   ![Modificare i metadati di ricerca del corso](./assets/edit-course-search-metadata.png)

5. Immetti un **titolo** e una **descrizione** per il corso.

6. Seleziona **Salva**.

   I motori di ricerca e gli assistenti AI utilizzano valori personalizzati anziché valori generati automaticamente per i campi modificati. Se si personalizza solo il titolo meta o la descrizione meta, l&#39;altro campo mantiene il valore generato automaticamente.

### Domande frequenti

<!--
+++ Why cannot an Author see the public consumption option?

The public consumption controls are available to Authors only after the Administrator enables public content playback in the Public Catalog settings. The Administrator must verify that public content playback is enabled in **Admin Settings** > **Public Catalog**.

+++
-->

+++ Perché un Autore non può aggiungere o modificare i metadati di ricerca?

Le opzioni per modificare il titolo e la descrizione della meta diventano disponibili solo dopo la pubblicazione dell’oggetto di apprendimento. L’Autore deve pubblicare l’oggetto di apprendimento prima di aggiungere o modificare i metadati di ricerca.

+++
