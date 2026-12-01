---
keywords: Analytics-Trackingserver;A4T;Analytics-Segmente;Report Suites;falsche Daten;verwaist;sdid;VisitorAPI.js;mboxMCSDID;Phantom;Unspecified
description: Erfahren Sie mehr über häufige Probleme bei der Verwendung von Analytics für [!DNL Target] (A4T).
title: Fehlerbehebung bei der Analytics- und [!DNL Target]-Integration (A4T)
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: 7d155cbe-e799-43b5-afc2-1aea43f432ba
TQID: 'https://experienceleague.adobe.com/R-gDENE45OcDN1OmptsqpH3iMF9f2pllHJbJl2Vmk2o'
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
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '1016'
ht-degree: 24%
---
# Fehlerbehebung bei der Analytics- und [!DNL Target]-Integration (A4T) {#troubleshoot-a4t}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie häufige Probleme beheben können, die auftreten, wenn [!DNL Adobe Analytics] als Berichtsquelle für [!DNL Adobe Target] (A4T) verwendet wird.

>[!ENDSHADEBOX]

Auf dieser Seite werden häufig auftretende Probleme mit A4T beschrieben. Es wird jeweils die Ursache oder die durchzuführenden Prüfungen angegeben. Jedes der unten aufgeführten Probleme beginnt mit einer kurzen Antwort. Erweitern Sie ein Problem für die Details.


+++ Aktivitäten werden in Analytics als „Unspecified“ aufgeführt

**Die Klassifizierung ist nicht abgeschlossen, die Report Suite hat noch keine Treffer, oder der Klassifizierungsaufruf ist fehlgeschlagen.**

Es gibt mehrere Gründe, warum Daten als „nicht angegeben“ angezeigt werden:

* Die Klassifizierung in [!DNL Target] wurde nicht vollständig verarbeitet. Die Classification dauert in der Regel zwischen 24 und 72 Stunden nach dem ersten Speichern.
* Die Report Suite enthält keine Daten, [!DNL Target] hat jedoch versucht, Treffer zu klassifizieren. [!DNL Target] kann Daten so lange nicht klassifizieren, bis ein erster Treffer registriert wird. Stellen Sie sicher, dass in der Report Suite mindestens ein Treffer registriert wurde.
* Der Classification-Aufruf von [!DNL Target] an [!DNL Analytics] ist fehlgeschlagen. [Wenden Sie sich für Unterstützung an den Kundendienst](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

Wenn die Zeile „Unspecified“ durch die Dimension **[!UICONTROL Analytics for Target]** aufgeschlüsselt ist und keine Aktivitäts-IDs aufgelistet werden, wird alles ordnungsgemäß klassifiziert. Wenn Aktivitäts-IDs aufgelistet sind, wird ein Classification-Problem angezeigt.

>[!NOTE]
>
>Manchmal werden Daten korrekt in Berichten angezeigt, dann jedoch erneut als „Unspecified“ gekennzeichnet, da eine neue Aktivität hinzugefügt wurde, deren Klassifizierung noch nicht abgeschlossen ist. Die Classification dauert in der Regel zwischen 24 und 72 Stunden nach dem ersten Speichern.
>
>Wenn die Meldung „Unspecified“ angezeigt wird, gehen keine Daten verloren. Die Daten werden nach erfolgreicher Classification den entsprechenden Aktivitäten oder Erlebnissen zugeordnet.

+++

+++ Eine Zeile „Unspecified“ mit vielen Ereignissen in A4T-Aktivitätsberichten

**Dies wird bei Metriken erwartet, die nicht [!DNL Target]-spezifisch sind.**

Eine Ereigniszeile &quot;[!UICONTROL Nicht angegeben]&quot; kann je nach der zur Anzeige der Daten verwendeten Metrik in einem Bericht angezeigt werden.

In der Regel wird diese Zeile angezeigt, wenn eine allgemeine Metrik, die nicht [!DNL Target]-spezifisch ist, im Bericht ausgewählt wird (z. B. **[!UICONTROL Seitenansichten]**, **[!UICONTROL Besuche]** oder **[!UICONTROL Unique Visitors]**). In diesem Fall enthält die Zeile &quot;[!UICONTROL Nicht angegeben]&quot; alle Seitenansichten, Besuche und Unique Visitors, die nicht mit [!DNL Target] Aktivitäten verknüpft sind.

Diese Zeile enthält keine [!DNL Target]-zugehörigen Informationen (z. B. keine Besucher, Besuche oder Impressionen). Weitere Informationen finden Sie unter [„Unspezifiziert“, „Keine“, „Andere“ und „Nicht bekannt“ in Berichten](https://experienceleague.adobe.com/docs/analytics/technotes/unspecified.html?lang=de) in den *Technotes zu Analytics*.

Wenn eine [!DNL Target]-spezifische Metrik im Bericht ausgewählt wird, wird die Zeile &quot;[!UICONTROL Nicht angegeben]&quot; nicht angezeigt. Die einzige Möglichkeit, die Zeile im Bericht ganz zu vermeiden, besteht darin, für jede von dieser Seite gesendete Anfrage einen [!DNL Target]-Aufruf festzulegen, was weder üblich noch erforderlich ist.

+++

+++ Geschätzte Steigerung der Umsatzmetriken zeigt keine korrekten Daten

**Steigerung und Konfidenz sind nur in [!DNL Target] Berichten verfügbar.**

Details zur Steigerung und Konfidenz sind in [!DNL Analytics] nicht verfügbar. Sie sind jedoch in den [!DNL Target]-Berichten verfügbar.

+++

+++ Aktivitäten werden nicht in Analytics-Berichten angezeigt

**Es muss ein [!DNL Analytics] Trackingserver angegeben werden.**

Für A4T-Aktivitäten muss ein [!DNL Analytics]-Tracking-Server angegeben werden. Siehe [Verwenden eines Analytics-Tracking-Servers](/help/main/c-integrating-target-with-mac/a4t/analytics-tracking-server.md#analytics-tracking-server), um sicherzustellen, dass der Tracking-Server ordnungsgemäß eingerichtet ist.

>[!NOTE]
>
>Bei der Erstellung einer Aktivität mit at.js-Version 0.9.1 (oder höher) muss kein Trackingserver angegeben werden. Die at.js-Bibliothek sendet automatisch Tracking-Server-Werte an [!DNL Target], sodass das Feld **[!UICONTROL Tracking-Server]** auf der Seite **[!UICONTROL Ziele und Einstellungen]** bei der Erstellung einer Aktivität leer bleiben kann.

+++

+++ Analytics-Segmente werden nicht in Target angezeigt

**Überprüfen Sie die Berechtigungen und den Zugriff auf [!DNL Analytics] und [!DNL Target].**

Stellen Sie sicher, dass die folgenden Berechtigungen vorhanden sind, bevor A4T-Aktivitäten erstellt werden:

* Mitgliedschaft in der Zugriffsgruppe für Webservices in [!DNL Adobe Analytics], um [!DNL Analytics] als Berichtsquelle für [!DNL Target] verwenden zu können.
* Mitgliedschaft in einer oder mehreren [!DNL Experience Cloud] Gruppen, die Zugriff auf [!DNL Analytics] und [!DNL Target] haben.
* [!DNL Analytics] und [!DNL Target] werden im Abschnitt „Marketing-Apps“ der linken Navigation angezeigt.

Weitere Informationen finden Sie unter [Berechtigungen für A4T](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md).

+++

+++ Bounce-Raten, Bounces und Exits-Metriken werden in Berichten als positiv angezeigt

**Dieses Problem ist bekannt. Die Steigerung wird angezeigt, als ob die Metriken positiv wären.**

Diese Metriken, die in Berichten als positiv erscheinen, sind ein bekanntes Problem.

Obwohl diese Metriken negativ sind, wird die Steigerung in den [!DNL Target] Berichten so angezeigt, als wären sie positiv. Obwohl beispielsweise eine niedrigere Absprungrate das Ziel ist, wird eine höhere Absprungrate als Gewinner mit der höchsten Steigerung angezeigt. Beachten Sie diese und ähnliche Metriken sowie die Frage, ob eine Erhöhung oder Verringerung vorzuziehen ist, wenn Sie Entscheidungen auf der Grundlage der Berichte treffen.

+++

+++ Die erforderliche Report Suite wird nicht angezeigt

**Es werden nur für A4T konfigurierte Report Suites aufgelistet.**

Die Liste der Report Suites, die in  angezeigt wird, ist die Liste der Report Suites, die für  als Berichtsquelle für  konfiguriert wurden.--Die Liste der Report Suites, die in [!DNL Target Standard/Premium] angezeigt wird, ist die Liste der Report Suites, die für [!DNL Analytics] als Berichtsquelle für [!DNL Target] (A4T) konfiguriert wurden. Es werden nicht unbedingt alle verfügbaren Report Suites aufgelistet.

Wenn mehrere Berichtsquellen verwendet werden, müssen die Report Suites auch in der standardmäßigen Berichtsquelle vorhanden sein, die in [!DNL Target] festgelegt ist. Wenn sich die Report Suites nicht in der standardmäßigen Berichtsquelle befinden, werden die Report Suites nicht angezeigt.

Wenn die Report Suite immer noch nicht aufgeführt ist, wenden Sie sich an die [Kundenunterstützung](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C), um sie aktivieren zu lassen.

+++

+++ Weniger Daten in Berichten als erwartet

**Die zusätzlichen Daten-IDs müssen in den [!DNL Target]- und [!DNL Analytics]-Aufrufen übereinstimmen.**

Überprüfen Sie die Implementierung, insbesondere auf Seiten, auf denen Besucher die Kriterien für Erlebnisse erfüllen, und stellen Sie sicher, dass die zusätzlichen Daten-IDs in den [!DNL Target]- und [!DNL Analytics]-Aufrufen übereinstimmen.

* **at.js 1.x**: Im [!DNL Target]-Aufruf ist die zusätzliche ID im Parameter `mboxMCSDID` enthalten. Im [!DNL Analytics]-Aufruf ist die zusätzliche ID im Parameter `sdid` enthalten.
* **at.js 2.x**: Im [!DNL Target]-Aufruf wird die zusätzliche ID in der HTTP-Kopfzeile als der Wert für `experienceCloud.analytics.supplementalDataId` zurückgegeben. Im [!DNL Analytics]-Aufruf ist die zusätzliche ID im Parameter `sdid` enthalten.

Die zusätzliche ID wird am einfachsten mit dem [!DNL Adobe Experience Platform Debugger] untersucht. Wenn der Debugger nicht installiert ist, finden Sie weitere Informationen unter [Einführung in Adobe Experience Platform Debugger](https://experienceleague.adobe.com/docs/platform-learn/tutorials/data-ingestion/web-sdk/introduction-to-the-experience-platform-debugger.html?lang=de).

![Debugger](/help/main/c-integrating-target-with-mac/a4t/assets/debugger.png)

Falls im [!DNL Target]-Aufruf keine zusätzliche Daten-ID enthalten ist, prüfen Sie, ob die Datei [!DNL VisitorAPI.js] vor [!DNL at.js] geladen wird. Falls im [!DNL Analytics]-Aufruf keine zusätzliche Daten-ID enthalten ist, prüfen Sie, ob der [!DNL Target]-Aufruf vor dem [!DNL Analytics]-Aufruf erfolgt.

Weitere Informationen finden Sie unter [Analytics for Target-Implementierung](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md#a4t-implementation) oder wenden Sie sich an den [Kundendienst](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-c-a4t-troubleshooting-a4t-troubleshooting.md}}
