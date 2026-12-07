---
keywords: Zielgruppenbestimmung;Zielgruppenfilter;Zielgruppen;Filter
description: Erfahren Sie, wie Sie in [!DNL Adobe Target] Zielgruppenfilter verwenden, um Daten von Besucherinnen und Besuchern mit gemeinsamen Merkmalen anzuzeigen.
title: Zielgruppenfilter für Reporting
feature: Audiences
role: User
level: Intermediate
exl-id: af8dae97-4b10-4edb-a0e6-0d8daf2f0d22
TQID: https://experienceleague.adobe.com/7h16ay64Y1IVu2CbkEJny-rnGms80q8X7G6gOM1P900
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: b6f5758b-84f7-4943-8b05-1297a046943c
    internal-label: Experience target
  - id: e73b329c-f712-4a22-abe7-bfbf3be6d0f9
    internal-label: Multivariate test
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: fcc3eaa6fcd6182dba6efeb475fff9b44375b3fd
workflow-type: tm+mt
source-wordcount: '503'
ht-degree: 15%
---
# Zielgruppenfilter für Reporting {#audience-filters}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie mithilfe von Zielgruppenfiltern die Leistung von Erlebnissen für bestimmte Besuchergruppen vergleichen können und welche Richtlinien bei der Einrichtung befolgt werden sollten.

>[!ENDSHADEBOX]

Zielgruppenfilter (oder Zielgruppen) in [!DNL Adobe Target] sind Besuchergruppen, die ein bestimmtes Merkmal oder eine Reihe von Merkmalen gemeinsam haben. Sie geben die für die Berichterstellung verwendeten Zielgruppen an, damit die Leistung einer Zielgruppe mit dem gesamten Traffic verglichen werden kann. Sie zeigen beispielsweise, ob sich die Gewinner bei den verschiedenen Traffic-Quellen im Vergleich zum allgemeinen Traffic unterschieden. Zielgruppenfilter helfen bei der Suche nach Zielgruppen, die möglicherweise mit unterschiedlichen Inhalten angesprochen werden sollten, da in vielen Fällen ein Gewinner nicht dem gesamten Traffic entspricht.

Eine Zielgruppe können beispielsweise Besucher sein, die über eine bestimmte Suchmaschine zu einer Seite gelangen. Andere Zielgruppen basieren möglicherweise auf Geschlecht, Alter, Standort, Registrierungsstatus, Kaufverlauf oder nahezu allen anderen Details, die über Besucher erfasst werden können. Zielgruppenfilter teilen den Besucher-Traffic auf und vergleichen die Erlebnisleistung für jedes Traffic-Segment.

## Richtlinien {#guidelines}

Berücksichtigen Sie bei der Planung der Verwendung von Zielgruppenfiltern für eine Aktivität die folgenden Richtlinien:

* **Besucher können sich in mehreren Zielgruppen befinden.** Wenn zwei Audiences eingerichtet sind (z. B. „neue Besucher“ und „Besucher aus Google„) und eine Person beide Kriterien erfüllt, wird diese Person in beiden Audiences gezählt und verfolgt. Daher stimmt die Summe der Besucher in den Zielgruppen nicht mit der Anzahl der Besucher in einer Aktivität überein.
* **Richten Sie Zielgruppen ein, bevor Sie die Aktivität starten.** Zielgruppendaten können nicht rückwirkend abgerufen werden. Wenn Zielgruppenfilter vor dem Beginn der Aktivität nicht konfiguriert und dann nach einer Weile Ausführung der Aktivität verwendet werden, werden die Daten für die bereits verstrichene Zeit nicht erfasst.
* **Mit zwei bis vier Zielgruppen beginnen.** Fokussieren Sie sich auf grundlegenden Informationen, wie z. B. der Traffic-Quelle.
* **Benennen Sie Zielgruppen nach Bedarf um.** Eine Zielgruppe kann umbenannt werden, ohne dass sich dies auf die Daten auswirkt, damit der Name der Zielgruppe für die erfassten Ergebnisse aussagekräftiger wird, auch wenn die Aktivität aktiv ist.
* **Geben Sie genaue Werte ein.** Bei den Werten des Zielgruppenfilters wird zwischen Groß- und Kleinschreibung unterschieden. Verwenden Sie für eine Zielgruppe, die nach Städten filtert, beispielsweise eine „OR“-Bedingung, um mögliche Schreibweisen und Groß-/Kleinschreibung einzuschließen, wie „Wien“, „Wien“, „Wien“ und „Wien“.
* Aus der Liste [!UICONTROL Zielgruppen] erstellte **Zielgruppen sind wiederverwendbar.** Zielgruppen, die im Rahmen einer Aktivität erstellt wurden, können nicht wiederverwendet werden.

## Einrichten von Audiences und Erstellen von Berichten zu ihnen {#set-up-audiences}

In der folgenden Tabelle sind die Aufgaben zum Einrichten von und Erstellen von Berichten für Zielgruppen mit den entsprechenden Beschreibungsseiten aufgeführt:

| Aufgabe | Thema |
|--- |--- |
| Geeignete Aktivität oder geeigneten Test erstellen. | [Aktivitäten und Tests](/help/main/c-intro/target-key-concepts.md) |
| Zielgruppen erstellen, sofern erforderlich. | [Erstellen von Zielgruppen](/help/main/c-target/c-audiences/create-audience.md) |
| Mehrere Zielgruppen kombinieren, sofern erforderlich. | [Mehrere Zielgruppen kombinieren](/help/main/c-target/combining-multiple-audiences.md) |
| Wenden Sie Zielgruppen auf der Seite Ziele und Einstellungen der Aktivität an. | A/B-Tests, Erlebnis-Targeting und Multivarianz-Tests: [Ziele und Einstellungen](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#ab-goals-and-settings)<br>Automated Personalization: [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md)<br>Recommendations-Aktivitätseinstellungen: [Aktivitätseinstellungen für Recommendations](/help/main/c-recommendations/t-create-recs-activity/recs-activity-settings.md)<br>Aktivitätseinstellungen: [Aktivitätseinstellungen](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_DCBDC354261F420EBD4B43EA34947BAC) |
| Zeigen Sie Berichte mit Informationen zu den Zielgruppenfiltern an. | [Berichtseinstellungen](/help/main/c-reports/c-report-settings/report-settings.md) |

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-managing-audience-filters.md}}
