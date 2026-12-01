---
keywords: Recommendations
description: Erfahren Sie mehr über die Implementierungsanforderungen für Analytics für [!DNL Target] (A4T) und darüber, was Sie vor der Implementierung dieser Integration beachten müssen.
title: Vor der Implementierung von A4T mit at.js
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: 1c98b20b-4dd1-4011-b0cd-5096471af095
TQID: 'https://experienceleague.adobe.com/KtHxPpwI1XiyK-Wz8BegBgsBfdPpcW8f9v08jCgVv0k'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '929'
ht-degree: 8%
---
# Vor der Implementierung von Analytics for Target (A4T) mit at.js {#before-implement-a4t}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Lernen Sie die Bibliotheksversionen, den Bereitstellungsschritt und die zu überprüfenden Datenerfassungsänderungen kennen, bevor Sie [!DNL Analytics for Target] (A4T) mit at.js implementieren.

>[!ENDSHADEBOX]

Die Aktivierung von [!DNL Adobe Analytics] als Berichtsquelle für [!DNL Adobe Target] (A4T) ändert mehrere Aspekte des Datenerfassungsprozesses. Die Überprüfung der folgenden Abschnitte hilft bei der Entscheidung, ob die Integration verwendet werden soll, und bei der Bewertung ihrer Auswirkungen auf Reporting-Prozesse.

>[!NOTE]
>
>Diese Seite gilt nur für at.js-Implementierungen. Informationen zur Implementierung von [!UICONTROL Analytics for Target] (A4T) mit dem [!DNL Adobe Experience Platform Web SDK] finden Sie unter [Protokollierung von Adobe Analytics for Target (A4T) in der Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/a4t/overview-a4t.html?lang=de){target=_blank}.

## Implementierungsanforderungen {#section_A0D2EF18033D4C3997B08A6EBB34C17A}

Die A4T-Integration erfordert die folgenden Bibliotheksversionen oder neuere Versionen. Die erforderlichen Versionen hängen davon ab, ob Umleitungsangebote mit A4T verwendet werden. Die Zeilen folgen der Reihenfolge der Vorgänge.

| Bibliothek | Ohne Umleitungsangebote | Mit Umleitungsangeboten |
|---|---|---|
| [!DNL Experience Cloud Visitor ID Service] (visitorAPI.js) | 1.8.0 | 2.3.0 |
| [!DNL Adobe Target] (at.js) | 0.9.1 | 1.6.2 |
| Adobe Analytics (appMeasurement.js) | 1.7.0 | 2.1 |

at.js 1.8.0 und höher und at.js 2.x und höher funktionieren nicht mehr mit Visitor API-Versionen älter als 2.5.0 im Hinblick auf die Übergabe von Adobe Audience Manager (AAM)-Parametern.

>[!NOTE]
>
>Die aufgeführten Versionen sind die **minimalen** at.js-Versionen, die für die Implementierung von A4T erforderlich sind. Das [!DNL Target]-Team verwaltet nur zwei Versionen von [!DNL at.js]: die aktuelle Version und die zweitneueste Version. Aktualisieren Sie [!DNL at.js] nach Bedarf, um eine unterstützte Version auszuführen. Weitere Informationen zu den einzelnen Versionen finden Sie unter [at.js-Versionsdetails](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=de){target=_blank}.

Anweisungen zum Herunterladen und Bereitstellen für die Bibliotheken finden Sie unter [Analytics for Target-Implementierung](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md). Informationen zur Implementierung von A4T mit [!DNL Platform Web SDK] finden Sie unter [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=de){target=_blank}.

## Bereitstellung {#provisioning}

Die Integration wird für neue Aktivitäten aktiviert, wenn [!DNL Analytics] als Berichtsquelle ausgewählt ist. Bestehende Aktivitäten sind von den auf dieser Seite beschriebenen Implementierungsänderungen nicht betroffen.

Das Einrichten von [!DNL Analytics] als Berichtsquelle für [!DNL Target] umfasst mehrere Implementierungsschritte, gefolgt von einem Bereitstellungsschritt. Es empfiehlt sich, den gesamten Prozess vor der Implementierung zu durchlesen. Nach Abschluss der Schritte kann [!DNL Analytics] als Berichtsquelle verwendet werden, sobald die Integration für das Konto aktiviert wurde.

>[!IMPORTANT]
>
>Das Konto muss für die Integration bereitgestellt werden, bevor A4T verwendet werden kann. Um die Bereitstellung anzufordern, verwenden Sie das Bereitstellungsformular für [Marketing Cloud-Integrationen](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}. Der Bereitstellungsprozess kann bis zu fünf Werktage dauern.

### Freigegebene Zielgruppen {#shared-audiences}

Das Bereitstellungsformular enthält die Option **[!UICONTROL Freigegebene Zielgruppen]** unter &quot;[!UICONTROL Für welche Funktionen fordern Sie die Bereitstellung an]?“. Beachten Sie die folgenden Informationen, bevor Sie das Formular ausfüllen.

![Anfrageformular](/help/main/c-integrating-target-with-mac/a4t/assets/request-form.png)

Durch das Anfordern von **[!UICONTROL freigegebenen Zielgruppen]** können [!UICONTROL Target] und [!UICONTROL Adobe Audience Manager] (AAM) Informationen freigeben, in diesem Fall Zielgruppen.

>[!IMPORTANT]
>
>Diese Integration zwischen [!UICONTROL Target] und AAM verursacht zusätzliche Kosten. Jeder [!UICONTROL Target]-Aufruf in AAM wird in Rechnung gestellt.

## Änderungen an der Datenerfassung {#data-collection-changes}

In den folgenden Abschnitten wird beschrieben, wie sich die Integration auf die Besucheridentifizierung, die Latenz von [!DNL Analytics] Daten und die zusätzliche ID auswirkt, auf die A4T angewiesen ist.

### Besucher-ID-Dienst {#visitor-id-service}

[!DNL Visitor ID service] erstellt ein freigegebenes [!DNL Visitor ID] für [!DNL Adobe Experience Cloud]. Sie ersetzt nicht die [!DNL Target] mboxPC-ID oder die [!DNL Audience Manager]-UUID, sondern die Art und Weise, wie [!DNL Analytics] neue Besucher identifiziert. Wenn der Service ordnungsgemäß eingerichtet ist, werden wiederkehrende [!DNL Analytics] Besucher auch anhand ihrer alten [!DNL Analytics]-ID identifiziert. Außerdem bleibt die [!DNL Target]-mboxPCid intakt, sodass beim Upgrade auf [!DNL Visitor ID service] keine [!DNL Target]-Besucherprofildaten verloren gehen.

[!DNL Visitor ID service] muss vor dem Seiten-Code [!DNL Analytics] und [!DNL Target] ausgeführt werden. Stellen Sie sicher, dass `VisitorAPI.js` für alle anderen [!DNL Experience Cloud]-Lösungen über den Tags angezeigt wird.

### Latenz {#section_9489BE6FD21641A4844E591711E3F813}

Nach der Aktivierung der Integration erhöht sich die [!DNL Analytics]-Latenz um weitere 5-10 Minuten. Durch die Erhöhung können Daten von [!DNL Analytics] und [!DNL Target] im selben Treffer gespeichert werden, was es ermöglicht, Aktivitäten nach Seite und Site-Abschnitt aufzuschlüsseln.

Dieser Anstieg spiegelt sich in allen [!DNL Analytics] Services und Tools wider, einschließlich Live-Stream- und Echtzeitberichten, und gilt in den folgenden Szenarien:

* Bei Live-Streams, Echtzeitberichten und API-Anfragen sowie aktuellen Daten zu Traffic-Variablen werden nur Treffer mit einer zusätzlichen Daten-ID verzögert.
* Bei aktuellen Daten zu Konversionsmetriken, finalisierten Daten und Daten-Feeds werden alle Treffer um zusätzliche 5-7 Minuten verzögert.

Die Latenzsteigerung beginnt nach der Implementierung des Besucher-ID-Service [!DNL Experience Cloud], auch wenn die Integration nicht vollständig implementiert ist.

### Zusätzliche ID {#section_2C1F745A2B7D41FE9E30915539226E3A}

Damit A4T ordnungsgemäß funktioniert, muss jeder [!DNL Target]-Aufruf, den eine A4T-Aktivität zum Bereitstellen von Inhalten oder Aufzeichnen der Zielmetrik verwendet, über einen entsprechenden [!DNL Analytics]-Treffer verfügen, der die zusätzliche ID teilt.

Treffer, die Daten aus [!DNL Analytics] und [!DNL Target] enthalten, haben eine zusätzliche Daten-ID. Diese ID ist im [Adobe Experience Cloud Debugger](https://experienceleague.adobe.com/docs/debugger/using/experience-cloud-debugger.html?lang=de) als `sdid`-Parameter sichtbar, z. B. `sdid=2F3C18E511F618CC-45F83E994AEE93A0`. Die ID wird immer dann generiert, wenn die folgenden Kriterien erfüllt sind:

* Der Besucher-ID-Dienst ist implementiert.

Bestätigen Sie bei der [Fehlerbehebung](/help/main/c-integrating-target-with-mac/a4t/c-a4t-troubleshooting/a4t-troubleshooting.md), dass die zusätzliche ID bei [!DNL Analytics] Treffern vorhanden ist.

## Client-seitige Analytics-Protokollierung {#client-side}

Wenn sich at.js, [!DNL Experience Cloud Visitor ID Service] und appMeasurement.js auf der Seite befinden, fügen [!DNL Analytics] und [!DNL Target] Ereignisse zu Reporting- und Analysezwecken im Backend korrekt zusammen, sofern die richtige zusätzliche ID von der Seite stammt. Damit A4T ordnungsgemäß funktioniert, sind keine zusätzlichen Vorgänge erforderlich.

In einigen Fällen ist möglicherweise eine bessere Kontrolle darüber erforderlich, wann und wie Analysedaten, die sich auf [!DNL Target] beziehen, an [!DNL Analytics] gesendet werden. Beispielsweise kann ein internes Analysetool für interne Zwecke verwendet werden, während die Daten über dieses Tool auch an [!DNL Analytics] gesendet werden müssen, damit andere Mitglieder des Unternehmens [!DNL Analytics] weiterhin als visuelle Berichtsquelle verwenden können. Weitere Informationen finden Sie im Schritt „at.js“ auf allen Seiten der Site in [Implementierungsschritte für at.js](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md#section_73961BAD5BB4430A95E073DE5C026277) in *Analytics for Target-Implementierung*&quot;.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-before-implement.md}}
