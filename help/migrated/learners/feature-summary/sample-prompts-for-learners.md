---
description: Trova suggerimenti di esempio a cui gli Allievi possono chiedere in Claude o ChatGPT Enterprise di cercare corsi, controllare le iscrizioni e creare percorsi di apprendimento
jcr-language: en_us
title: Suggerimenti di esempio per gli Allievi Adobe Learning Manager
exl-id: e5d64ac4-03e9-49bc-95d0-bb074d55987f
source-git-commit: 4dd14225ae90a344f9090e7a415077c3b449240b
workflow-type: tm+mt
source-wordcount: '260'
ht-degree: 1%
---

# Suggerimenti di esempio per gli Allievi Adobe Learning Manager

## Panoramica

Utilizza questi suggerimenti in Claude o ChatGPT Enterprise per cercare corsi, controllare le iscrizioni e creare percorsi di apprendimento.

Collega prima il tuo client AI. Visualizza [connetti il client AI a Adobe Learning Manager](/help/migrated/learners/feature-summary/connect-ai-client-to-alm-learner.md). Ogni prompt viene mappato su uno strumento nel [riferimento agli strumenti per gli allievi](/help/migrated/learners/feature-summary/learner-tools-reference.md).

>[!TIP]
>
>Assegna un nome alle tue esigenze, ad esempio un argomento, uno stato del corso o una scadenza. Richieste specifiche aiutano il client AI a selezionare lo strumento giusto. Per domande sui contenuti di apprendimento, puoi anche richiedere un formato di risposta o un livello di dettaglio, ad esempio un breve riepilogo o una spiegazione dettagliata. Il client AI determina la presentazione finale, pertanto il risultato può essere diverso da quello di Adobe Learning Manager Learning Assistant.

## Iscrizioni

| **Richiedi** | **Strumento** |
|------------------------------------------|------------------------------|
| A quali corsi sono iscritto? | list_my_learning_enrollments |
| Quali dei miei corsi stanno per scadere? | list_my_learning_enrollments |

## Cerca

| **Richiedi** | **Strumento** |
|-----------------------------------------|-----------------------|
| Quali corsi di leadership sono disponibili? | search_learning_items |
| Mostra corsi di formazione sulla sicurezza disponibili. | search_learning_items |

## Conoscenza

| **Richiedi** | **Strumento** |
|----|----|
| Cosa significa gestione dei rischi della catena di approvvigionamento in FedRAMP? | response_learning_content_question |
| Spiegare i requisiti nel mio corso sulla conformità. | response_learning_content_question |
| Spiegare i requisiti nel mio corso sulla conformità in tre punti elenco concisi e includere i riferimenti di origine. | response_learning_content_question |
| Illustrare i requisiti nel mio corso sulla conformità passo dopo passo e includere i riferimenti di origine. | response_learning_content_question |

## Percorsi di apprendimento

| **Richiedi** | **Strumento** |
|----|----|
| Aiutami a trovare una serie di corsi per migliorare le competenze nella gestione dei progetti. | personalized_learning_path |
| Salva questo percorso di apprendimento. | personalized_learning_path |
