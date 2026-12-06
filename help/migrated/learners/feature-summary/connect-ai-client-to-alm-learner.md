---
description: Autorizza il tuo client di intelligenza artificiale ad accedere a Adobe Learning Manager una volta, in modo da poter chiedere informazioni su corsi, iscrizioni e percorsi di apprendimento in lingua naturale.
jcr-language: en_us
title: Collega il tuo client di intelligenza artificiale a Adobe Learning Manager
exl-id: dfb3d08d-405d-468c-9126-71a345815d5c
source-git-commit: 4dd14225ae90a344f9090e7a415077c3b449240b
workflow-type: tm+mt
source-wordcount: '271'
ht-degree: 0%
---

# Collega il tuo client di intelligenza artificiale a Adobe Learning Manager

## Panoramica

L’amministratore dell’integrazione deve prima configurare il connettore. Se non vedi un connettore Adobe Learning Manager, contatta il tuo amministratore. **Il connettore è disponibile solo per gli account di livello Adobe Learning Manager Ultimate**. Gli amministratori possono visualizzare [Aggiungere Adobe Learning Manager al client di intelligenza artificiale aziendale](/help/migrated/administrators/feature-summary/add-alm-to-ai-client.md).

1. Apri il client AI della tua organizzazione, ad esempio Claude o ChatGPT Enterprise.
2. Individua il connettore Adobe Learning Manager nell’elenco dei connettori.
3. Seleziona **Connetti**.
4. Autentica la connessione e fornisci i dettagli del tuo account Adobe Learning Manager quando richiesto.
5. Fai una domanda sul tuo apprendimento. Per le idee, visualizza [Suggerimenti di esempio per gli Allievi](/help/migrated/learners/feature-summary/sample-prompts-for-learners.md).

>[!NOTE]
>
>L&#39;autenticazione viene eseguita una volta. Le tue richieste vengono eseguite con le tue autorizzazioni, quindi puoi visualizzare solo ciò a cui puoi accedere in Adobe Learning Manager. Le risposte alle domande sui contenuti di apprendimento possono differire in termini di formulazione, formattazione e livello di dettaglio dalle risposte fornite in Adobe Learning Manager Learning Assistant. Il client AI compone la risposta visualizzata utilizzando il proprio modello e le proprie istruzioni. Questo è il comportamento previsto.

## Risoluzione dei problemi

**Impossibile trovare il connettore**
Chiedi all’amministratore di abilitare il connettore.

**Il client AI non ricorda la domanda precedente**
Ogni richiesta viene considerata come nuova dal server. La continuazione di una conversazione dipende dal client di intelligenza artificiale. Riprova i dettagli pertinenti nella tua prossima domanda.

**Il client AI non chiama il connettore Adobe Learning Manager**
Specifica il nome che desideri nella domanda, ad esempio le iscrizioni o un argomento del corso.
