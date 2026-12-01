---
keywords: FAQ; häufig gestellte Fragen; Analytics für Target; a4T; überhöht; Besuch; Besucher; partieller Treffer; verwaist; Waise; partielle Treffer
description: Hier finden Sie Antworten auf Fragen zu überhöhten Besuchs- und Besucherzahlen bei der Verwendung von Analytics for [!DNL Target] (A4T). Erfahren Sie, wie Sie „partielle Daten“ minimieren.
title: Wo finde ich häufig gestellte Fragen zu überhöhten Besuchs- und Besucherzahlen bei A4T?
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate
exl-id: e936b1f6-dc72-4ab2-9bb5-169d1710edbe
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
source-git-commit: 227570cabfbc788a00fff746867b0ddb01569605
workflow-type: tm+mt
source-wordcount: '211'
ht-degree: 69%
---
# Überhöhte Besuchs- und Besucherzahlen – Häufig gestellte Fragen zu A4T

Dieses Thema enthält Antworten auf häufig zu überhöhten Besuchs- und Besucherzahlen bei der Verwendung von Analytics als Berichtsquelle für Target (A4T) gestellte Fragen.

## In meinen Besuchszahlen gibt es einen starken Anstieg. Wie kann ich feststellen, ob diese Besuche durch partielle Datentreffer verursacht werden? {#section_28506672C6224ED18AC74F6A02F6F811}

+++Antwort
Um einen partiellen Datenbericht zu erhalten, wenden Sie sich an die [Adobe-Kundenunterstützung](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C). In der Benutzeroberfläche von [!DNL Analytics] ist diese Information nicht angegeben.

+++

## Welche möglichen Ursachen gibt es für Treffer mit partiellen Daten? {#section_C4BB9925CE6444BE8CB9FBEFE5085546}

+++Antwort
Treffer mit partiellen Daten resultieren meist aus einer fehlerhaften Implementierung (z. B. wenn Report Suite-IDs nicht übereinstimmen). Es gibt auch ganz normale Ursachen, wie zum Beispiel langsame Seiten, Seitenfehler, Umleitungsangebote in einer Aktivität oder veraltete Bibliotheksversionen.

+++

## Gibt es bestimmte Arten von [!DNL Target], die mit höherer Wahrscheinlichkeit zu partiellen Datentreffern führen? {#section_69837442A9B84366BEFDA4588B31E574}

+++Antwort
Umleitungsangebote senden einen Benutzer unverzüglich auf eine andere Seite - was bedeutet, dass der [!DNL Analytics]-Aufruf auf der ersten Seite nicht ausgelöst wird.

+++
