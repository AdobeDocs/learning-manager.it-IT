---
description: Creazione, gestione e ritiro di server Model Context Protocol in Adobe Learning Manager in modo che i client di intelligenza artificiale possano raggiungere in modo sicuro i corsi di formazione degli Allievi.
jcr-language: en_us
title: Configurare un server Model Context Protocol
exl-id: 3130c36d-e63e-4cd6-b0ed-561371b9b261
source-git-commit: 7e1fc94ef04248d9fe863ceedd7c9b2b4d9e5e97
workflow-type: tm+mt
source-wordcount: '740'
ht-degree: 1%
---

# Configurare un server Model Context Protocol

## Panoramica

Ogni server MCP registra un’applicazione client OAuth 2.0 che autorizza i client di intelligenza artificiale ad agire per conto degli Allievi. In qualità di amministratore, puoi creare il server e copiarne le credenziali, quindi inviarle all&#39;amministratore del client AI che completa la connessione. Potete visitare nuovamente un server in qualsiasi momento per modificarlo, perfezionarne le descrizioni degli strumenti, copiarne le credenziali o eliminarlo.

>[!NOTE]
>
>Il server fornisce accesso in lettura solo agli utenti con il ruolo di Allievo.

## Creare il server MCP

1. Accedi a Adobe Learning Manager come amministratore.
2. Passa a **AI in Learning** > **Server MCP**.
3. Selezionare **Nuovo server MCP**.
4. Immettere i dettagli del server, inclusa una descrizione.

   * **Nome server:** Immettere un nome composto da un massimo di 50 caratteri.
   * **Descrizione:** Immettere una breve descrizione di massimo 150 caratteri.
   * **URL:** Immettere l&#39;URL dell&#39;azienda o dell&#39;applicazione.
   * **Domini di reindirizzamento:** Immettere il dominio HTTPS di ogni client di intelligenza artificiale che si connetterà, un dominio per riga. Ad esempio, immetti https://chatgpt.com o https://claude.ai. Immettere solo il dominio e non l&#39;URL di richiamata completo e non includere un percorso o parametri di query. Questo campo è obbligatorio.

   ![](/help/migrated/administrators/feature-summary/assets/2_Administrator--Configure-MCP-image1.png)

5. Seleziona **Avanti**.
6. Nella pagina **Strumenti disponibili**, esamina gli strumenti per gli allievi esposti dal server. Fornire descrizioni dettagliate, contestuali e specifiche per gli strumenti MCP.Fornire descrizioni dettagliate e contestuali per ciascuno strumento. Una descrizione precisa aiuta i client compatibili con MCP a selezionare e richiamare lo strumento appropriato. Include lo scopo dello strumento, le attività supportate, gli input previsti e i casi d&#39;uso tipici.

   ![](/help/migrated/administrators/feature-summary/assets/2_Administrator--Configure-MCP-image2.png)

   Seleziona **Visualizza** per ciascuno strumento per visualizzare le istruzioni che indicano quando è selezionato e come risponde lo strumento.

   ![](/help/migrated/administrators/feature-summary/assets/2_Administrator--Configure-MCP-image3.png)

7. Seleziona **Credenziali client** nel riquadro di navigazione a sinistra.
8. Copia l&#39;**URL endpoint MCP**, l&#39;**ID client** e la **chiave privata**. Selezionare **Copia** accanto a ogni valore.

   ![](/help/migrated/administrators/feature-summary/assets/2_Administrator--Configure-MCP-image4.png)

9. Selezionare **Chiudi**.

>[!NOTE]
>
>Il server fornisce accesso in lettura solo agli utenti con il ruolo di Allievo.

Fornisci l&#39;URL dell&#39;endpoint, l&#39;ID client e la chiave segreta all&#39;amministratore del client AI.

## Modificare la descrizione di uno strumento

Una descrizione dello strumento indica al client AI quando selezionare lo strumento e come risponde. Potete anche aggiungere degli esempi di prompt. Le descrizioni ben scritte degli strumenti consentono ai client compatibili con MCP di individuare e richiamare gli strumenti appropriati con maggiore precisione. Include lo scopo dello strumento, le attività supportate, gli input previsti e i casi d&#39;uso tipici.

1. Nella pagina **Strumenti disponibili**, selezionate il menu **Azioni** per uno strumento.
2. Selezionare **Configurazione strumento MCP** \> **Modifica**.

   ![](/help/migrated/administrators/feature-summary/assets/2_Administrator--Configure-MCP-image5.png)

3. Nella finestra di dialogo **Strumento di modifica**, aggiornare **Istruzioni/Descrizione**.

   ![](/help/migrated/administrators/feature-summary/assets/2_Administrator--Configure-MCP-image6.png)

4. In **Suggerimenti di esempio**, modificare i prompt. Per aggiungere una richiesta, seleziona **Aggiungi un altro esempio**.
5. Seleziona **Salva**.

Per ripristinare la formulazione originale di uno strumento, selezionate il menu **Azioni** per lo strumento, quindi selezionate **Configurazione strumento MCP** > **Ripristina**.

## Modificare un server MCP

1. Seleziona **IA in Learning** > **Server MCP**.
2. Selezionare il nome del server.
3. Seleziona **Modifica**.
4. Aggiorna i campi nella pagina **Dettagli applicazione** e salva le modifiche.

## Eliminare un server MCP

1. Seleziona **IA in Learning** > **Server MCP**.
2. Nella riga del server, seleziona il menu **Azioni**.
3. Selezionare **Elimina**.
4. Nella finestra di dialogo di conferma, seleziona **Elimina**.

>[!WARNING]
>
>L&#39;eliminazione di un server rimuove l&#39;accesso a tutti i suoi strumenti per le applicazioni di intelligenza artificiale connesse. Le sessioni attive potrebbero smettere di funzionare immediatamente e non è possibile annullare l&#39;eliminazione.

## Risoluzione dei problemi

**Le modifiche apportate allo strumento non vengono visualizzate immediatamente.**
L&#39;applicazione delle modifiche alle descrizioni degli strumenti richiede del tempo. Attendi e riprova.

**Un client AI ha smesso di funzionare dopo l&#39;eliminazione di un server.**
Create un nuovo server e assegnate le nuove credenziali all&#39;amministratore del client AI.

**Il client AI utilizza lo strumento errato.**
Esaminare le descrizioni degli strumenti modificate. Selezionare **Ripristina** per ripristinare la formulazione originale.

**Se si seleziona Avanti durante l&#39;installazione, viene restituito il messaggio &quot;Non fornire parametri di percorso o query&quot;.**
Controlla **Domini di reindirizzamento** nella pagina dei dettagli dell&#39;applicazione. Sostituisci qualsiasi URL di richiamata completo con il relativo dominio HTTPS. Ad esempio, sostituire https://claude.ai/api/mcp/auth_callback con https://claude.ai. Rimuovere tutti i parametri di query, quindi continuare l&#39;installazione.

## Procedure ottimali

* Conservare le descrizioni originali degli strumenti a meno che non si abbia un motivo specifico per modificarle.
* Scrivete descrizioni di strumenti specifiche e non ambigue e visualizzate istruzioni quando le modificate.
* Archivia la chiave segreta in modo sicuro e condividila solo con l&#39;amministratore del client AI.
* Create un server separato per ciascuna applicazione di intelligenza artificiale, in modo da poterne revocare uno senza influire sugli altri.
* Prima di eliminarla, verificate che nessuna applicazione basata su IA dipenda da un server.
