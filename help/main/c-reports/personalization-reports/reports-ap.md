---
keywords: Zielgruppenbestimmung;AP-Berichte;Automated Personalization-Berichte;Bericht auf Aktivitätsebene;Bericht auf Angebotsebene;Bericht mit Angebotsdetails;FAQ
description: Erfahren Sie, wie der Automated Personalization-Zusammenfassungsbericht in Adobe Target interpretiert wird. Von diesem Bericht aus können Sie zu den Berichten Automatisierte Segmente und Wichtige Attribute wechseln.
title: Wie verwende ich die Automated Personalization-Zusammenfassungsberichte?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="Hier finden Sie Informationen zum Lieferumfang von Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: 2708eba4-72d5-4e6b-b01b-d27de03463b2
TQID: 'https://experienceleague.adobe.com/Gj9Jo0NHnSxGE4BpvFbd0SudYjbkP4yrV3GFHWHNPjw'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '758'
ht-degree: 7%
---
# Automated Personalization-Zusammenfassungsberichte {#ap-summary-reports}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie die Zusammenfassungsberichte der **[!UICONTROL Aktivitätsebenen]** und **[!UICONTROL Angebotsebene]** einer **[!UICONTROL Automated Personalization]**-Aktivität anzeigen und interpretieren.

>[!ENDSHADEBOX]

Spezielle Zusammenfassungsberichte stehen Benutzern von **[!UICONTROL Automated Personalization]**-Aktivitäten in [!DNL Adobe Target] zur Verfügung. Sie vergleichen die Leistung des Personalisierungsalgorithmus mit nach dem Zufallsprinzip bereitgestellten Inhalten auf Aktivitäts- und Angebotsebene.

>[!NOTE]
>
>**[!UICONTROL Automated Personalization]** ist als Teil der [!DNL Target Premium]-Lösung verfügbar. Sie ist nicht in [!DNL Target Standard] ohne [Target Premium-Lizenz](/help/main/c-intro/intro.md#premium) enthalten.

## Anzeigen der Berichte

Die Berichte sind auf der Registerkarte **[!UICONTROL Berichte]** der Aktivität verfügbar.

1. Öffnen Sie das Menü **[!UICONTROL Aktivitäten]** und wählen Sie die gewünschte **[!UICONTROL Automated Personalization]**-Aktivität aus der Liste aus.

1. Rufen Sie das Menü **[!UICONTROL Berichte]** auf.

1. (Optional) Klicken Sie auf das Symbol **[!UICONTROL Herunterladen]** ( ![Herunterladen-Symbol](/help/main/assets/icons/Download.svg) ), um die Zusammenfassungsansicht herunterzuladen (z. B. den Vergleich von Kontroll- und Targeting-Traffic), aufgeschlüsselt nach allen verfügbaren Erfolgsmetriken.

**[!UICONTROL Automatisierte Personalisierung]** liefert die folgenden Berichte:

| Bericht | Details |
|--- |--- |
| **[!UICONTROL Aktivitätsebene]** | Siehe [Bericht zur Aktivitätsebene](#section_6F72FC5C790B4492B3DCECBFFA971337). |
| **[!UICONTROL Angebotsebene]** | Siehe [Bericht auf Angebotsebene](#section_CAA6409879E349C6906E2BE8156D87A1). |
| **[!UICONTROL Automatisierte Segmente]** | Siehe [Personalization Insights-Berichte](#personalization-insights-reports). |
| **[!UICONTROL Wichtige Attribute]** | Siehe [Personalization Insights-Berichte](#personalization-insights-reports). |

Die Symbole zum Öffnen der Berichte sind in der folgenden Abbildung hervorgehoben:

![Berichtssymbolleiste einer Automated Personalization-Aktivität mit hervorgehobenen Ansichtssymbolen](/help/main/c-reports/assets/summary-report-ap.png)

## Aktivitätsstufenbericht {#section_6F72FC5C790B4492B3DCECBFFA971337}

Der Bericht **[!UICONTROL Aktivitätsebene]** vergleicht die aggregierte Leistung eines **[!UICONTROL Automated Personalization]**-Algorithmus mit der von zufällig bereitgestellten Inhalten (Kontrolle).

Die Standardregeln für die Auswertung von A/B-Testergebnissen gelten weiterhin, einschließlich Steigerung, Konfidenz, Trends, Dauer und so weiter. Weitere Informationen zur Interpretation der Ergebnisse finden Sie unter [Statistische Berechnungen in A/Bn-Tests](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

## Angebotsstufenbericht {#section_CAA6409879E349C6906E2BE8156D87A1}

Der Bericht **[!UICONTROL Angebotsebene]** für das Erlebnis „Zufällige Gesamtstruktur“ vergleicht die Leistung der einzelnen auf den Algorithmus angewendeten Angebote mit demselben zufällig bereitgestellten Angebot (Kontrolle). Vergleichen Sie aus diesem Grund die Angebote in dieser Ansicht nicht miteinander.

Klicken Sie auf den Erlebnisalgorithmus (zufällige Gesamtstruktur oder Kontrolle), um den Bericht **[!UICONTROL Angebotsebene]** anzuzeigen. Die folgenden Symbole geben den Status des Algorithmusmodells an:

| Symbol | Beschreibung |
|--- |--- |
| Taktgeber | Das Algorithmusmodell wird noch erstellt. |
| Häkchen | Der Basisalgorithmus wurde eingerichtet. |

Angebote können in [Berichtsgruppen](/help/main/c-activities/t-automated-personalization/offer-reporting-groups-in-automated-personalization.md) angezeigt werden. Diese Berichtsgruppen können reduziert und erweitert werden. Klicken Sie auf **[!UICONTROL Kontrolle]** oder **[!UICONTROL Zielgruppe]** in der Tabelle, um die Informationen nach Berichtsgruppe und nicht nach Angebot geordnet anzuzeigen.

## Berichte zu Personalization Insights {#personalization-insights-reports}

Die Symbole **[!UICONTROL Automatisierte Segmente]** und **[!UICONTROL Wichtige Attribute]** öffnen die beiden **[!UICONTROL Personalization Insights]**-Berichte. Der Bericht **[!UICONTROL Automatisierte Segmente]** zeigt, wie automatisierte Segmente, die von den [!DNL Target] Personalisierungsmodellen definiert wurden, auf die Angebote und Erlebnisse in der Aktivität reagiert haben. Der Bericht **[!UICONTROL Wichtige Attribute]** zeigt die wichtigsten Attribute an, die das Modell beeinflusst haben, sowie ihre relative Bedeutung. Weitere Informationen finden Sie im [Bericht zu automatisierten Segmenten](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md) und im Bericht [Wichtige Attribute](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md).

## Unterschiede zwischen den Daten der Aktivitätsebene und der Angebotsebene

Die Daten der beiden Berichte unterscheiden sich, da jeder Bericht ein anderes Element zählt.

### Aktivitätsstufenbericht

Die im Bericht **[!UICONTROL Aktivitätsebene]** erfassten Besuche sind die Anzahl der Besuche des Kontrollerlebnisses (oder der Kontrollerlebnisse) im Vergleich zum „Zielgruppen“-Traffic. Der zielgerichtete Traffic umfasst eine Mischung aus Exploration-Traffic und personalisiertem Traffic.

### Angebotsstufenbericht

Die im Bericht **[!UICONTROL Angebotsebene]** erfassten Impressionen sind die Anzahl der Impressionen jedes Angebots. Bei einer Aktivität mit mehr als einem Standort entspricht die Gesamtzahl der Besuche, die im Bericht **[!UICONTROL Angebotsebene]** für alle Berichtsgruppen aufgezeichnet werden, daher der Anzahl der Besuche, die für Kontroll- oder Zieldatenverkehr im Bericht **[!UICONTROL Aktivitätsebene]** aufgezeichnet wurden, multipliziert mit der Gesamtzahl der Standorte in der Aktivität.

Impressionen von Standardinhalten, die an Orten auftreten, an denen Standardinhalte eine verfügbare Option waren, werden in der Angebotsgruppe „Standardinhalt“ aufgezeichnet. Impressionen von Angeboten, die keiner Berichtsgruppe zugewiesen wurden, werden in der Angebotsgruppe „Nicht gruppiert“ erfasst.

>[!NOTE]
>
>Die Anzahl der im Bericht **[!UICONTROL Angebotsebene]** erfassten Impressionen ist möglicherweise kein exaktes ganzzahliges Vielfaches der Anzahl der Besuche, die im Bericht **[!UICONTROL Aktivitätsebene]** erfasst wurden. Dies liegt an geringfügigen Abweichungen, die bei der Erfassung des Berichtsdatenverkehrs über das Internet auftreten (die typische Diskrepanzrate liegt unter 5 %). Die Anzahl der Impressionen ist ebenfalls kein exaktes Vielfaches, wenn die Anzahl der in der Aktivität verfügbaren Standorte nach der Aktivierung der Aktivität geändert wurde.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-personalization-reports-reports-ap.md}}
