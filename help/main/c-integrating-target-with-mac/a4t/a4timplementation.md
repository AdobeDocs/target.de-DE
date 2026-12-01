---
keywords: A4T;Adobe Analytics;Analytics-basierte Aktivität;Analytics Report Suite;Report Suite;Analytics Target-Integration;Report Suite konfigurieren;at.js;atjs;Adobe Experience Platform Web SDK;aep web sdk;platform web sdk
description: Erfahren Sie, wie Sie Analytics für [!DNL Target] (A4T) in Adobe [!DNL Target] und Adobe Analytics implementieren.
title: Implementierung von Analytics für [!DNL Target]
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: b5269b9e-01ef-449a-bb03-3dcc2cd68af7
TQID: 'https://experienceleague.adobe.com/1e51ngQ1R8qogTPpEQ-mNo601s7zq2DGgKi62VhnfYA'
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
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '1048'
ht-degree: 4%
---
# Implementierung von Analytics für [!DNL Target] {#a4t-implementation}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie [!DNL Analytics for Target] (A4T) mit dem [!DNL Adobe Experience Platform Web SDK] oder mit at.js implementieren.

>[!ENDSHADEBOX]

Die Implementierung von [!DNL Adobe Analytics] als Berichtsquelle für [!DNL Adobe Target] (A4T) erfordert mehrere Schritte. Die Schritte hängen davon ab, ob A4T mit [[!DNL Adobe Experience Platform Web SDK]](https://experienceleague.adobe.com/docs/experience-platform/edge/home.html?lang=de) oder mit at.js implementiert ist.

## ![Adobe Experience Platform Web SDK Badge](/help/main/assets/platform.png) Implementierungsschritte für Adobe Experience Platform Web SDK {#platform}

Mit den folgenden Schritten wird die Integration auf einer Site bereitgestellt, die die Platform Web SDK verwendet.

1. Bereitstellung für [!DNL Analytics] und [!DNL Target] anfordern. Das Konto muss bereitgestellt werden, bevor A4T implementiert wird. [Verwenden Sie dieses Formular, um die Bereitstellung anzufordern](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}.

1. Einrichten der Benutzerberechtigungen. Die Anforderungen an das Benutzerkonto müssen erfüllt sein, damit eine Aktivität, die auf [!DNL Analytics] basiert, in [!DNL Target] erstellt werden kann. Siehe [Anforderungen an Benutzerberechtigungen](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md).

1. Erstellen Sie mithilfe des Edge-Konfigurations-Tools eine Edge-Konfiguration in [!DNL Adobe Experience Platform]. Informationen zur Konfiguration finden Sie unter [Erstellen und Konfigurieren von Datenströmen](https://experienceleague.adobe.com/docs/experience-platform/datastreams/configure.html?lang=de).

1. [Installieren](https://experienceleague.adobe.com/docs/experience-platform/edge/fundamentals/installing-the-sdk.html?lang=de) und [Konfigurieren](https://experienceleague.adobe.com/docs/experience-platform/edge/fundamentals/configuring-the-sdk.html?lang=de) von Platform Web SDK auf den Seiten der Site. Die SDK stellt [!DNL Target] Erlebnisse bereit und wendet [!DNL Analytics] für Tracking- und Analysezwecke an.

1. Aktivieren der Reporting-Optionen. Klicken Sie in der Benutzeroberfläche von [!DNL Target] auf **[!UICONTROL Administration]** > **[!UICONTROL Berichterstellung]** und wählen Sie dann entweder **[!UICONTROL Pro Aktivität auswählen]** oder **[!UICONTROL Adobe Analytics]**.

   * **[!UICONTROL Auswahl pro Aktivität]** ermöglicht die Auswahl zwischen [!DNL Target] und [!DNL Analytics], wenn jede Aktivität erstellt wird.
   * **[!UICONTROL Adobe Analytics]** legt [!DNL Analytics] als Berichtsquelle für alle erstellten Aktivitäten fest.

## ![at.js-Badge](/help/main/assets/atjs.png) Implementierungsschritte für at.js {#section_73961BAD5BB4430A95E073DE5C026277}

Mit den folgenden Schritten wird die Integration für eine Site bereitgestellt, die at.js verwendet. Die erforderlichen Bibliotheksversionen sind unter [Implementierungsanforderungen](/help/main/c-integrating-target-with-mac/a4t/before-implement.md#section_A0D2EF18033D4C3997B08A6EBB34C17A) aufgeführt.

1. Bereitstellung für [!DNL Analytics] und [!DNL Target] anfordern. Nachdem [!DNL Analytics] als Berichtsquelle für [!DNL Target] implementiert wurde, muss das Konto bereitgestellt werden. [Verwenden Sie dieses Formular, um die Bereitstellung anzufordern](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}.

1. Einrichten der Benutzerberechtigungen. Die Anforderungen an das Benutzerkonto müssen erfüllt sein, bevor eine [!DNL Analytics]-basierte Aktivität in [!DNL Target] erstellt werden kann. Siehe [Anforderungen an Benutzerberechtigungen](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md).

1. Implementieren Sie den Besucher-ID-Service von Experience Cloud, der Benutzer über [!DNL Adobe Experience Cloud] Lösungen hinweg identifiziert. Implementieren oder migrieren Sie zur erforderlichen Version der Experience Cloud-Besucher-ID.

   Einrichtungsanweisungen finden Sie unter [Implementieren des Experience Cloud ID-Service für Target](https://experienceleague.adobe.com/docs/id-service/using/implementation/setup-target.html?lang=de) in der Dokumentation *Experience Cloud-Besucher-ID-Service*.

1. Aktualisieren von AppMeasurement für JavaScript oder s_code. Implementieren oder migrieren Sie zur erforderlichen Version von appMeasurement.js.

   Eine neue Implementierung finden Sie unter [Übersicht über die JavaScript-Implementierung](https://experienceleague.adobe.com/docs/analytics/implementation/js/overview.html?lang=de) im *Analytics-Implementierungshandbuch*. Eine Migration finden Sie unter [Migrieren nach AppMeasurement für JavaScript](https://experienceleague.adobe.com/docs/analytics/implementation/js/migrate-from-hcode.html?lang=de) im selben Handbuch.

1. Herunterladen und Aktualisieren von at.js. Implementieren oder migrieren Sie mithilfe des Produktionskontos zur erforderlichen Version von at.js. Der Code muss nicht geändert werden.

1. Host „at.js“. Wenn at.js zuvor bereitgestellt wurde, ersetzen Sie die vorhandene Datei durch die aktualisierte Version. Andernfalls hosten Sie die Datei zusammen mit dem Besucher-ID-Dienst und den AppMeasurement for JavaScript-Dateien. Diese Dateien müssen auf einem Webserver gehostet werden, auf den alle Seiten der Website zugreifen können. Der Pfad zu diesen Dateien wird im nächsten Schritt benötigt.

1. Referenzieren Sie at.js auf allen Sites-Seiten. Fügen Sie at.js unter VisitorAPI.js ein, indem Sie die folgende Codezeile im -Tag auf jeder Seite hinzufügen:

   ```javascript
   <script language="JavaScript" type="text/javascript"
   src="http://INSERT-DOMAIN-AND-PATH-TO-CODE-HERE/at.js"></script>
   ```

   VisitorAPI.js muss vor at.js geladen werden. Wenn eine vorhandene at.js-Datei aktualisiert wird, überprüfen Sie die Ladereihenfolge.

   Standardmäßig verknüpft die von der Seite übergebene SDID die [!DNL Target]- und [!DNL Analytics]-Anfragen automatisch im Backend. Wie und wann Analysedaten, die sich auf [!DNL Target] beziehen, zur Berichterstellung an [!DNL Analytics] gesendet werden, können ebenfalls gesteuert werden. Um die Standardzuordnung zu deaktivieren, verwenden Sie einen der folgenden Ansätze. Versionen von at.js unter 2.1 unterstützen sie nicht.

   +++ Payload für jede Anfrage senden (globale Einstellung)

   **analyticsLogging = client_side** über **window.targetGlobalSettings** festlegen.

   Beispiel:

   ```javascript
   window.targetGlobalSettings = {
     analyticsLogging: "client_side"
   };
   ```

   Diese Einrichtung hat globale Auswirkungen: Jeder Aufruf von at.js sendet **analyticsLogging: „client_side“** innerhalb der [!DNL Target] Anfragen, und für jede Anfrage wird eine Analytics-Payload zurückgegeben. Die zurückgegebene Payload weist das folgende Format auf:

   ```javascript
   "analytics": {
     "payload": {
         "pe": "tnt",
         "tnta": "167169:0:0|0|100,167169:0:0|2|100,167169:0:0|1|100"
     }
   }
   ```

   Die Payload kann dann über die [Dateneinfüge-API](https://helpx.adobe.com/de/analytics/kb/data-insertion-api-post-method-adobe-analytics.html) an [!DNL Analytics] weitergeleitet werden. Bei Aktivitäten der automatischen Zuordnung und des automatischen Targetings muss die Sitzungs-ID ebenfalls weitergeleitet werden. Weitere Informationen finden Sie unter [Berichterstellung von Analytics for Target (A4T)](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/integration/a4t-reporting.html?lang=de){target=_blank} im Handbuch *Adobe Target SDKs*.

   +++

   +++ Payload für einen einzigen Aufruf senden (on demand)

   Wenn eine globale Einstellung nicht gewünscht ist und ein eher bedarfsorientierter Ansatz vorzuziehen ist, verwenden Sie die Funktion at.js [getOffers()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffers-atjs-2.html?lang=de){target=_blank} und übergeben Sie **analyticsLogging: „client_side“**. Die Analytics-Payload wird nur für diesen Aufruf zurückgegeben und das Backend [!DNL Target] leitet die Payload nicht an [!DNL Analytics] weiter. Bei diesem Ansatz wird die Payload nur zurückgegeben, wenn sie angegeben wird, und nicht standardmäßig für jede at.js-[!DNL Target]-Anfrage.

   Beispiel:

   ```javascript
   adobe.target.getOffers({
     request: {
       experienceCloud: {
         analytics: {
           logging: "client_side"
         }
       },
       prefetch: {
         mboxes: [{
           index: 0,
           name: "a1-serverside-xt"
         }]
       }
     }
   })
   .then(console.log)
   ```

   Dieser Aufruf ruft eine Antwort auf, aus der die Analytics-Payload extrahiert werden kann. Die Antwort sieht wie folgt aus:

   ```javascript
   {
     "prefetch": {
       "mboxes": [{
         "index": 0,
         "name": "a1-serverside-xt",
         "options": [{
           "content": "<img src=\"http://s7d2.scene7.com/is/image/TargetAdobeTargetMobile/L4242-xt-usa?tm=1490025518668&fit=constrain&hei=491&wid=980&fmt=png-alpha\"/>",
           "type": "html",
           "eventToken": "n/K05qdH0MxsiyH4gX05/2qipfsIHvVzTQxHolz2IpSCnQ9Y9OaLL2gsdrWQTvE54PwSz67rmXWmSnkXpSSS2Q==",
           "responseTokens": {
             "profile.memberlevel": "0",
             "geo.city": "bucharest",
             "activity.id": "167169",
             "experience.name": "USA Experience",
             "geo.country": "romania"
           }
         }],
         "analytics": {
           "payload": {
             "pe": "tnt",
             "tnta": "167169:0:0|0|100,167169:0:0|2|100,167169:0:0|1|100"
           }
         }
       }]
     }
   }
   ```

   Die Payload kann dann über die [Dateneinfüge-API](https://helpx.adobe.com/de/analytics/kb/data-insertion-api-post-method-adobe-analytics.html) an [!DNL Analytics] weitergeleitet werden.

   +++

1. Validieren Sie die Implementierung. Nachdem die JavaScript-Bibliotheken aktualisiert wurden, laden Sie die Seiten, um zu bestätigen, dass die `mboxMCSDID` Parameterwerte in [!DNL Target]-Aufrufen mit dem `sdid`-Parameterwert im [!DNL Analytics]-Seitenansichtsaufruf übereinstimmen. Die Bestätigung der Übereinstimmung ist insbesondere bei Single Page Applications (SPAs) wichtig, bei denen die Reihenfolge der Aufrufe nicht immer vorhersehbar ist.

   >[!NOTE]
   >
   >Die Übereinstimmung dieser Werte ist erforderlich, damit A4T ordnungsgemäß funktioniert.

1. (Optional) Entfernen Sie den vorherigen Integrations-Code. Adobe empfiehlt, die vorherige Integration zu entfernen, um die Implementierung zu vereinfachen und die Notwendigkeit zu beseitigen, Diskrepanzen zwischen den Systemen zu beseitigen. Jeder Code, der für eine frühere SC/T-Integration bereitgestellt wurde, kann entfernt werden, einschließlich `mboxLoadSCPlugin`.

1. Aktivieren der Reporting-Optionen. Klicken Sie in der Benutzeroberfläche von [!DNL Target] auf **[!UICONTROL Administration]** > **[!UICONTROL Berichterstellung]** und wählen Sie dann entweder **[!UICONTROL Pro Aktivität auswählen]** oder **[!UICONTROL Adobe Analytics]**.

   * **[!UICONTROL Auswahl pro Aktivität]** ermöglicht die Auswahl zwischen [!DNL Target] und [!DNL Analytics], wenn jede Aktivität erstellt wird.
   * **[!UICONTROL Adobe Analytics]** legt [!DNL Analytics] als Berichtsquelle für alle erstellten Aktivitäten fest.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4timplementation.md}}
