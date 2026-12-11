---
jcr-language: en_us
title: Scarica, condividi e iscriviti a un report utilizzando Report Builder
description: Genera, condividi con altri amministratori e pianifica la consegna dei report nel Report Builder Adobe Learning Manager.
contentowner: mmanuel
product_v2:
  - id: ed12e5b7-96e3-45e7-a17f-de222065ebcb
    internal-label: Learning Manager
source-git-commit: 95c2bacbc78fa155a28c6ef69aa7e82db86a6f18
workflow-type: tm+mt
source-wordcount: '733'
ht-degree: 2%
---

# Scarica, condividi e iscriviti a un report

## Panoramica

Scarica report, condividi report con altri amministratori e pianifica la consegna dei report agli utenti nel tuo account Adobe Learning Manager, indipendentemente dai ruoli loro assegnati.

Dopo aver salvato un report nel Report Builder, puoi scaricarlo su richiesta, condividerlo con altri amministratori del tuo account o pianificare la distribuzione di e-mail ricorrenti a utenti e gruppi di utenti nel tuo account Adobe Learning Manager. I destinatari dell’abbonamento possono ricevere e scaricare report indipendentemente dai ruoli assegnati.

## Scarica report

1. Nella scheda **Report**, individua il report che desideri scaricare.
2. Seleziona **Scarica**.
3. Seleziona **OK**.

   ![](assets/report-builder-0048.png)

   La generazione del report viene eseguita in modo asincrono. Riceverai una notifica in-app quando il file sarà pronto.

4. Apri la notifica e scarica il file.

>[!NOTE]
>
>Se il report non contiene dati corrispondenti, ad esempio perché i filtri non restituiscono risultati, viene comunque generato un file vuoto. Non riceverai un errore; il file scaricato avrà intestazioni ma nessuna riga.

## Condividere e sottoscrivere un report nel Report Builder

Condividi i report salvati con altri amministratori e configura il recapito e-mail pianificato a utenti e gruppi di utenti in Adobe Learning Manager.

La finestra di dialogo **Condividi e abbonati** dispone di due funzionalità indipendenti:

* Condivisione: consente ad altri amministratori di accedere a un report salvato nel Report Builder.
* Abbonati: pianifica la consegna dei report agli utenti nel tuo account Adobe Learning Manager, indipendentemente dai ruoli assegnati.

È possibile configurare la condivisione e le sottoscrizioni in modo indipendente.

## Autorizzazioni per condivisione report e abbonamento

| Funzionalità | Condividi | Iscriviti |
|---|---|---|
| Scopo | Fornire l’accesso a un report salvato | Pianifica consegna report |
| Destinatari idonei | Amministratori | Qualsiasi utente nell&#39;account ALM |
| Gruppi utente | Soggetto a restrizione di condivisione solo per amministratori | Tutti gli iscritti ricevono l’e-mail di iscrizione |
| Accesso al report | Report Builder passante | Tramite l’e-mail di iscrizione |
| Scarica | Report Builder passante | Dall’e-mail di iscrizione |
| Consegna ricorrente | No | Giornaliera, settimanale o mensile |


## Condividere un report con altri amministratori

Gli amministratori condivisi possono visualizzare, duplicare e modificare il report.

1. Apri il report da condividere.
2. Seleziona **Azione** > **Condividi e abbonati**.

   ![](assets/report-builder-0049.png)

3. In **Amministratori con accesso condiviso**, seleziona **Modifica**. Quindi seleziona il campo **Seleziona utenti / gruppi di utenti**.
4. Cerca e seleziona gli amministratori o i gruppi di utenti con cui desideri condividere le informazioni.
5. Seleziona **Salva**.

>[!NOTE]
>
>La condivisione e la sottoscrizione dei report sono funzionalità separate. La condivisione di un report è limitata agli amministratori. Gli utenti che ricevono un report tramite un abbonamento possono accedere e scaricare il report dall’e-mail dell’abbonamento, ma l’abbonamento non concede loro l’accesso condiviso al report in Report Builder. In questo modo si evita che gli utenti possano confondere l’accesso ai report tramite e-mail con le autorizzazioni di condivisione del Report Builder.


Gli amministratori selezionati possono ora accedere al report nella vista Report Builder.

Crea un report una volta e condividilo con tutti gli amministratori che necessitano degli stessi dati per le loro normali attività. In questo modo si evitano report duplicati in cui amministratori diversi creano in modo indipendente variazioni dello stesso report, rendendo più difficile mantenere la coerenza e tenere traccia della versione autorevole. Quando condividi un report, i destinatari possono visualizzarlo, duplicarlo e modificarlo, in modo che un report correttamente configurato possa fungere da base per qualsiasi variazione specifica del team.

>[!NOTE]
>
>Gli amministratori con accesso condiviso possono visualizzare, duplicare e modificare il report. Per rimuovere l&#39;accesso, torna a **Condividi e abbonati** e deseleziona l&#39;utente o il gruppo di utenti.

## Sottoscrivere gli utenti a un report

Configura la distribuzione e-mail ricorrente di un report a utenti o gruppi di utenti nel tuo account Adobe Learning Manager. I destinatari dell’abbonamento possono ricevere e scaricare report indipendentemente dai ruoli assegnati.

1. Apri il report a cui vuoi iscrivere gli amministratori.
2. Seleziona **Azioni** **Condividi e abbonati**.
3. In **Amministratori con abbonamento**, seleziona Modifica.
4. Seleziona il menu a discesa **Frequenza e-mail**.
5. Scegli una frequenza:

   * **Invia giornalmente**

   * **Invia settimanalmente**

   * **Invia mensilmente**

6. Nel campo **Seleziona utenti/gruppi di utenti**, cerca e seleziona gli amministratori o i gruppi di utenti a cui iscriverti.
7. Seleziona **Salva**.

I destinatari ricevono il messaggio e-mail di iscrizione al report in base alla frequenza selezionata.

>[!TIP]
>
>Applicare almeno un ordinamento al report prima di impostare una sottoscrizione. Ciò garantisce che l&#39;ordine delle righe sia coerente in ogni consegna programmata.

>[!NOTE]
>
>Le sottoscrizioni ai report non sono limitate agli amministratori.


* Qualsiasi utente appartenente all&#39;account Adobe Learning Manager può ricevere un&#39;e-mail di iscrizione, indipendentemente dal ruolo assegnato.
* Quando selezioni un gruppo di utenti, tutti gli iscritti di quel gruppo ricevono l’e-mail di iscrizione.
* I destinatari dell’abbonamento possono accedere e scaricare il report dall’e-mail.
* La ricezione dell’e-mail di un abbonamento non concede all’amministratore del destinatario l’accesso al Report Builder.
