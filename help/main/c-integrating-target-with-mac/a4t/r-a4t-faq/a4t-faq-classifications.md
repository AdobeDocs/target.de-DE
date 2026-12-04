---
keywords: FAQ;häufig gestellte Fragen;Analytics for Target;a4T;Klassifizierungen;Klassifizierung;Klassifizierungs-Importer;Post-TNT-Aktion;Ereignis-Codes
description: Hier finden Sie Antworten auf Fragen zur Klassifizierung und Verwendung von [!UICONTROL Analytics for Target] (A4T).
title: Classifications - Häufig gestellte Fragen zu A4T
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 875f6c1c-1bda-40a9-96f2-d58c00d91d20
TQID: 'https://experienceleague.adobe.com/-BIklVbPaO9QGmnjN0eQdbLFXGA7c2sR-3s6OUli8BM'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '343'
ht-degree: 7%
---
# Classifications - Häufig gestellte Fragen zu A4T {#a4t-faq-classifications}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie den Wert `post_tnt_action` mithilfe der Klassifizierungen von [!DNL Analytics] für [!DNL Target] (A4T) mit einem Aktivitätsnamen abgleichen.

>[!ENDSHADEBOX]

Nachdem der **[!UICONTROL Classifications-Importer]** zum Herunterladen von Classifications verwendet wurde, kann der Wert `post_tnt_action` mit einem Aktivitätsnamen abgeglichen werden. Auf dieser Seite wird erläutert, wie und das Format der TNT-Zeichenfolge beschrieben.

## Herunterladen der Klassifizierungen

Die Klassifizierungen für die A4T/TNT-Zeichenfolge können vom Admin Tools [Classification Importer](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/c-working-with-saint.html?lang=de) heruntergeladen werden. Die Variable wird in der Exportliste als „TNT“ bezeichnet. Die heruntergeladenen Daten enthalten die Anzeigenamen für Aktivitäten, Erlebnisse usw.

Diese Lookup-Datei ist für Kunden nützlich, die den Clickstream-Daten-Feed von [!DNL Adobe] erhalten. In der Tabelle sind die Anzeigenamen für die Spalten `post_tnt` und `post_tnt_action` angegeben.

## TNT-Zeichenfolgenformat {#tnt-string-format}

Das Format der TNT-Zeichenfolge hängt vom Aktivitätstyp ab.

| Aktivitätstyp | Format |
|---|---|
| Standard-**[!UICONTROL A/B-Test]** und **[!UICONTROL Erlebnis-Targeting]** (XT) | `activityID:experienceID:targettype\|event` |
| **[!UICONTROL Automatische Zuordnung]** und **[!UICONTROL Automatisches Targeting]** | `activityId:experienceId:targettype:algorithmId\|event` |

Die Werte `targettype` und `algorithmId` sind interne Kennungen, die von **[!UICONTROL Aktivitäten mit automatischer Zuordnung]** und **[!UICONTROL automatischem Targeting]** verwendet werden.

Der Wert `event` ist einer der folgenden:

| Ereignis | Beschreibung |
|---|---|
| 0 | Ein Erlebniseintritt. |
| 1 | Ein Erlebnisbesuch. |
| 2 | Eine Aktivitätsimpression. |
| 3-32766 | Eine Erfolgsmetrik-ID [!DNL Analytics]. |
| 32767 | Eine Aktivitätskonvertierung. |
| -1 oder 65535 | Der Benutzer wird aus der Aktivität oder dem Erlebnis entfernt. Diese Situation tritt häufig auf, wenn der Besucher konvertiert. Der Besucher wird aus dem Erlebnis entlassen und kann sich jetzt für jedes andere Erlebnis qualifizieren. |

## Klassifizierungsdatei importieren

Die Klassifizierungsdatei kann häufig über die Benutzeroberfläche importiert werden, indem ein [Browser-Import](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/browser-import.html?lang=de) oder ein [FTP-Import](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/import-file.html?lang=de) verwendet wird. Engineering Services kann auch damit beauftragt werden, die Datei zusammen mit einem Clickstream-Daten-Feed als Lookup-Tabelle abzurufen.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-classifications.md}}
