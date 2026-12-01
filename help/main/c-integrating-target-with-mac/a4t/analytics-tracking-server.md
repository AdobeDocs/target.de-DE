---
keywords: Analytics-Tracking-Server;A4T;Adobe Experience Cloud Debugger;Adobe Experience Platform Debugger;Berichtsquelle;Entwickler-Tools
description: Erfahren Sie, wie Sie einen Analytics-Tracking-Server für Aktivitäten angeben, die Analytics for [!DNL Target] (A4T) mit einer älteren Version von at.js verwenden.
title: Verwenden eines Analytics-Trackingservers
feature: Analytics for Target (A4T)
role: User, Developer
level: Intermediate
exl-id: 8066d6a6-661e-428b-9d5c-18537a80fb43
TQID: 'https://experienceleague.adobe.com/mJM5kZPQfnWodzwQ3qDKxu1e1Oq2Y53fA2LpSB4SVSc'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '550'
ht-degree: 8%
---
# Trackingserver [!DNL Analytics] verwenden {#analytics-tracking-server}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wann ein [!DNL Analytics]-Tracking-Server für A4T-Aktivitäten angegeben werden muss, wie Sie ihn identifizieren und wo Sie ihn eingeben können.

>[!ENDSHADEBOX]

Aktivitäten, die [!DNL Adobe Analytics] für [!DNL Adobe Target] (A4T) mit einer älteren Version von at.js verwenden, erfordern einen [!DNL Analytics]-Tracking-Server. Um sicherzustellen, dass Daten von [!DNL Target] an den richtigen Speicherort in [!DNL Analytics] gelangen, muss bei allen Aufrufen von [!DNL Target] an Modstats ein [!DNL Analytics]-Trackingserver an A4T gesendet werden. Bei Implementierungen, die mehrere Tracking-Server verwenden, verwenden Sie die [!DNL Adobe Experience Platform Debugger] oder die Entwickler-Tools des Browsers, um den richtigen Tracking-Server für die Aktivität zu ermitteln.

>[!NOTE]
>
>Bei der Erstellung einer Aktivität mit at.js-Version 0.9.1 (oder höher) muss kein Trackingserver angegeben werden. Die at.js-Bibliothek sendet automatisch Tracking-Server-Werte an [!DNL Target], sodass das Feld **[!UICONTROL Tracking-Server]** auf der Seite **[!UICONTROL Ziele und Einstellungen]** bei der Erstellung einer Aktivität leer bleiben kann.

Das [!DNL Target]-Team unterstützt sowohl at.js 1.*x* als auch at.js 2.*x*. Aktualisieren Sie auf die neueste Version einer der Hauptversionen von at.js, um sicherzustellen, dass eine unterstützte Version ausgeführt wird. Weitere Informationen finden Sie unter [at.js-Versionsdetails](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=de){target=_blank}.

## Tracking-Server-Typen {#tracking-server-types}

Der Hostname einer Anfrage identifiziert den Tracking-Server. In der folgenden Tabelle werden die Typen von Tracking-Servern beschrieben.

| Typ | So erkennen Sie es | Beispiel |
|---|---|---|
| First-Party-Tracking-Server | Der Hostname der Anfrage entspricht der Domain der Seite. | Auf `adobe.com` ist `adobe.com` der Erstanbieter-Tracking-Server. |
| Trackingserver eines Drittanbieters | Der Hostname ist normalerweise `[company].sc.omtrdc.net`, wobei Firma der Name des Unternehmens ist und immer auf `sc.omtrdc.net` endet. | `[company].sc.omtrdc.net` |
| CNAME-Implementierung | Ein CNAME-First-Party-Tracking-Server. | `sstats.adobe.com` für eine HTTPS-Anfrage (sicher). `stats.adobe.com` für eine HTTP-Seite (nicht sicher). |

## Suchen des Tracking-Servers {#find-tracking-server}

Zeigen Sie den Tracking-Server auf einer Seite an, auf der die Aktivität bereitgestellt wird, um sicherzustellen, dass der richtige Tracking-Server ausgewählt ist. Für jedes Konto kann auch ein standardmäßiger Tracking-Server angegeben werden. Wenden Sie sich an die Kundenunterstützung, wenn Sie die Standardeinstellung bearbeiten oder festlegen möchten.

### Verwenden des Debuggers {#use-debugger}

1. Öffnen Sie auf der Seite, auf der die Aktivität erstellt wird, die [!DNL Adobe Experience Platform Debugger].

   Wenn der Debugger nicht installiert ist, finden Sie weitere Informationen unter [Übersicht über Adobe Experience Platform Debugger](https://experienceleague.adobe.com/docs/platform-learn/data-collection/debugger/overview.html?lang=de).

1. Klicken Sie im linken Navigationsmenü auf **[!UICONTROL Analytics]**. Der Trackingserver [!DNL Analytics] befindet sich im Abschnitt **[!UICONTROL Hostname]** des Debuggers.

   ![Screen_DebuggerTrackServ-Bild](assets/Screen_DebuggerTrackServ.png)

### Verwenden der Browser-Entwickler-Tools {#use-developer-tools}

1. Öffnen Sie auf der Seite, auf der die Aktivität erstellt wird, die Entwickler-Tools des Browsers. Klicken Sie in Google Chrome oben rechts auf die drei vertikalen Auslassungszeichen > **Weitere Tools** > **Entwickler-Tools**.

   ![Chrome-Entwickler-Tools](/help/main/c-integrating-target-with-mac/a4t/assets/chrome-dev-tools.png)

1. Klicken Sie auf die Registerkarte **[!UICONTROL Netzwerk]**.

1. Filter für `/ss,`, um die [!DNL Analytics] Anfragen anzuzeigen. Der Tracking-Server ist der Host-Name der Anfrage.

   ![Chrome-Entwickler-Tools mit /ss-Suche](/help/main/c-integrating-target-with-mac/a4t/assets/chrome-search.png)

## Tracking-Server eingeben {#enter-tracking-server}

Nachdem der Trackingserver identifiziert wurde, geben Sie ihn in die Einstellungen der Aktivität ein.

1. Kopieren Sie den Inhalt des Felds vollständig.

1. Fügen Sie im Abschnitt **[!UICONTROL Berichterstellungseinstellungen]** der Seite **[!UICONTROL Ziele und Einstellungen]** der Aktivität die Informationen zum Tracking-Server in das Feld **[!UICONTROL Tracking-Server]** ein.

   >[!NOTE]
   >
   >Wählen Sie **[!UICONTROL Analytics]** als **[!UICONTROL Reporting-Source]** für die Aktivität aus, damit das Feld **[!UICONTROL Trackingserver]** verfügbar ist.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-analytics-tracking-server.md}}
