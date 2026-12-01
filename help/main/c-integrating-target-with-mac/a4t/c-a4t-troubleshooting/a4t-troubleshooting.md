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
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '972'
ht-degree: 78%
---
# Fehlerbehebung bei der Analytics- und [!DNL Target]-Integration (A4T)

In diesem Abschnitt werden einige allgemeine Probleme behandelt, die auftreten, wenn [!DNL Adobe Analytics] als Berichtsquelle für [!DNL Adobe Target] (A4T) verwendet wird.

## Aktivitäten weisen keine Daten in Analytics auf, werden jedoch stattdessen als „Unspecified“ aufgeführt. {#unspecified}

Es gibt verschiedene Gründe, warum Daten als „Unspecified“ angezeigt werden:

* Die Klassifizierung in [!DNL Target] wurde nicht vollständig verarbeitet.

  Die Classification von Berichten dauert normalerweise nach dem ersten Speichern zwischen 24 und 72 Stunden.

* Die Report Suite enthält keine Daten, [!DNL Target] hat jedoch versucht, Treffer zu klassifizieren. [!DNL Target] kann Daten so lange nicht klassifizieren, bis ein erster Treffer registriert wird.

  Stellen Sie sicher, dass in der Report Suite mindestens ein Treffer registriert wurde.

* Der Classification-Aufruf von [!DNL Target] an [!DNL Analytics] ist fehlgeschlagen.

  [Wenden Sie sich für Unterstützung an den Kundendienst](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

Wenn Sie die Zeile „Unspecified“ mit der Dimension „Analytics for Target“ aufschlüsseln und sie keine Aktivitäts-IDs enthält, bedeutet dies, dass alles ordnungsgemäß klassifiziert wurde. Wenn dort Aktivitäts-IDs aufgelistet sind, ist dies ein Hinweis für ein Classification-Problem.

>[!NOTE]
>
>Manchmal werden Daten korrekt in Berichten angezeigt, dann jedoch erneut als „Unspecified“ gekennzeichnet, da eine neue Aktivität hinzugefügt wurde, deren Klassifizierung noch nicht abgeschlossen ist. Beachten Sie, dass die Klassifizierung von Berichten nach dem ersten Speichern normalerweise zwischen 24 und 72 Stunden dauert.
>
>Daten, die als „unspezifisch“ eingestuft werden, gehen nicht verloren. Die Daten werden nach erfolgreicher Classification den entsprechenden Aktivitäten oder Erlebnissen zugeordnet.

## A4T-Aktivitätsberichte enthalten eine Zeile mit vielen „Unspecified“ Ereignissen. {#added_unspecified_events}

Abhängig von der Metrik, mit der Sie Ihre Daten anzeigen, kann Ihr Bericht eine Ereigniszeile aufweisen, in der &quot;[!UICONTROL Unspecified]&quot; angezeigt wird.

In der Regel wird diese Zeile angezeigt, wenn Sie eine allgemeine Metrik im Bericht auswählen, die nicht [!DNL Target]-spezifisch ist (z. B. [!UICONTROL Seitenansichten], [!UICONTROL Besuche], [!UICONTROL Unique Visitors] usw.). In diesem Fall enthält die Zeile [!UICONTROL „Unspecified“] alle [!UICONTROL Seitenansichten], [!UICONTROL Besuche] und [!UICONTROL Unique Visitors], die nicht mit [!DNL Target] Aktivitäten verknüpft sind.

Diese Zeile enthält keine [!DNL Target]-zugehörigen Informationen (z. B. keine Besucher, Besuche oder Impressionen). Weitere Informationen finden Sie unter [„Unspezifiziert“, „Keine“, „Andere“ und „Nicht bekannt“ in Berichten](https://experienceleague.adobe.com/docs/analytics/technotes/unspecified.html?lang=de) in den *Technotes zu Analytics*.

Wenn Sie im Bericht eine [!DNL Target]-spezifische Metrik auswählen, wird diese [!UICONTROL &#x200B; Zeile „Nicht angegeben“] nicht angezeigt. Die einzige Möglichkeit, dies im Bericht ganz zu vermeiden, besteht darin, für jede von dieser Seite gesendete Anfrage einen [!DNL Target]-Aufruf einzurichten, was weder üblich noch erforderlich ist.

## Die geschätzte Steigerung der Umsatzmetriken zeigt keine korrekten Daten. {#section_35D766E5E4D347C39E15D08AA883FBB0}

Steigerungs- und Vertrauensdaten sind in Analytics nicht verfügbar. Sie stehen jedoch in den Target-Berichten zur Verfügung.

## Aktivitäten erscheinen nicht in Analytics-Berichten. {#section_F7001EB4670F4B3497CC7DA60BBDA6D5}

Für A4T-Aktivitäten ist ein Trackingserver erforderlich, der zuvor festgelegt werden muss. Siehe [Verwenden eines Analytics-Tracking-Servers](/help/main/c-integrating-target-with-mac/a4t/analytics-tracking-server.md#task_72077BA7E93C4A65A715A18F32228823), um sicherzustellen, dass der Analytics-Tracking-Server ordnungsgemäß eingerichtet ist.

>[!NOTE]
>
>Bei Verwendung von at.js Version 0.9.1 (oder höher) müssen Sie bei der Erstellung einer Aktivität keinen Tracking-Server angeben. Die at.js-Bibliothek sendet automatisch Tracking-Server-Werte an [!DNL Target]. Bei der Erstellung einer Aktivität können Sie das Feld [!UICONTROL „Tracking Server“] auf der Seite [!UICONTROL „Ziele und Einstellungen“] freilassen.

## Meine Analytics-Segmente werden nicht in Target angezeigt. {#section_DEE87F1557834F448E99381D3D02EEEF}

Vergewissern Sie sich, dass Sie die entsprechenden Berechtigungen haben, bevor Sie A4T-Aktivitäten erstellen:

* Sie müssen zur Zugriffsgruppe für Webservices in Adobe Analytics gehören, um Analytics als Berichtsquelle für Target nutzen zu können
* Sie müssen Mitglied in mindestens einer Experience Cloud-Gruppe sein, die Zugriff auf Analytics und Target hat.
* Überprüfen Sie, ob Analytics und Target im Abschnitt Marketing-Apps in der linken Navigation angezeigt wird.

## Absprungraten, Absprünge und Ausstiegsmetriken erscheinen in Berichten als positiv. {#section_B5C3D56EF0344407AE67ABEB93037F5A}

Diese Metriken, die in Berichten als positiv erscheinen, sind ein bekanntes Problem.

Obwohl diese Metriken negativ sind, wird die Steigerung in den Target-Berichten als positiv gezeigt. Beispiel: Obwohl Sie eine geringere Absprungrate wünschen, wird die höhere Absprungrate als Gewinner mit der höchsten Steigerung angezeigt. Wenn Sie Entscheidungen auf Basis Ihrer Berichte treffen, müssen Sie auf diese und ähnliche Metriken achten und darauf, ob Sie diese Zahlen senken oder erhöhen möchten.

## Die benötigte Report Suite wird nicht angezeigt. {#section_BD8F956E41D6475B98B7BF0C74CC387C}

Die Liste der Report Suites, die in  angezeigt wird, ist die Liste der Report Suites, die für  als Berichtsquelle für  konfiguriert wurden.--Die Liste der Report Suites, die in [!DNL Target Standard/Premium] angezeigt wird, ist die Liste der Report Suites, die für [!DNL Analytics] als Berichtsquelle für [!DNL Target] (A4T) konfiguriert wurden. Möglicherweise sehen Sie nicht alle Report Suites, die Sie besitzen.

Wenn Sie mehrere Berichtsquellen verwenden, müssen die Report Suites in der standardmäßigen Berichtsquelle vorhanden sein, die auch in [!DNL Target] eingestellt ist. Wenn sich die Report Suites nicht in der Standard-Berichtsquelle befinden, werden die Report Suites nicht angezeigt.

Wenn die Report Suite, nach der Sie suchen, immer noch nicht angezeigt wird, wenden Sie sich an die [Kundenunterstützung](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C), um sie aktivieren zu lassen.

## In meinen Berichten sind weniger Daten vorhanden als erwartet. {#section_75002584FA63456D8D9086172925DD8D}

Überprüfen Sie Ihre Implementierung, insbesondere auf Seiten, auf denen Ihre Besucher die Kriterien für Erlebnisse erfüllen und stellen Sie sicher, dass die zusätzlichen Daten-IDs in den [!DNL Target]- und den [!DNL Analytics]-Aufrufen übereinstimmen.

* **at.js 1.x**: Im [!DNL Target]-Aufruf ist die zusätzliche ID im Parameter `mboxMCSDID` enthalten. Im [!DNL Analytics]-Aufruf ist die zusätzliche ID im Parameter `sdid` enthalten.
* **at.js 2.x**: Im [!DNL Target]-Aufruf wird die zusätzliche ID in der HTTP-Kopfzeile als der Wert für `experienceCloud.analytics.supplementalDataId` zurückgegeben. Im [!DNL Analytics]-Aufruf ist die zusätzliche ID im Parameter `sdid` enthalten.

Die einfachste Möglichkeit, die zusätzliche ID zu prüfen, besteht in der Verwendung von Adobe Experience Platform Debugger.

Wenn Sie Debugger nicht installiert haben, finden Sie weitere Informationen unter [Einführung in Adobe Experience Platform Debugger](https://experienceleague.adobe.com/docs/platform-learn/tutorials/data-ingestion/web-sdk/introduction-to-the-experience-platform-debugger.html?lang=de).

![Debugger](/help/main/c-integrating-target-with-mac/a4t/assets/debugger.png)

Falls im [!DNL Target]-Aufruf keine zusätzliche Daten-ID enthalten ist, prüfen Sie, ob die Datei [!DNL VisitorAPI.js] vor [!DNL at.js] geladen wird. Falls im [!DNL Analytics]-Aufruf keine zusätzliche Daten-ID enthalten ist, prüfen Sie, ob der [!DNL Target]-Aufruf vor dem [!DNL Analytics]-Aufruf erfolgt.

Weitere Informationen finden Sie unter [Analytics for Target-Implementierung](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md#concept_CE78750AC2A4487D8ACD9369B3EAC85A) oder wenden Sie sich an den [Kundendienst](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-c-a4t-troubleshooting-a4t-troubleshooting.md}}
