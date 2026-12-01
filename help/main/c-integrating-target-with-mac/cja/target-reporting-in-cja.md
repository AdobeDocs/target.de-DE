---
keywords: Customer Journey Analytics;Customer Journey Analytics for Target;Customer Journey Analytics-Berichtsquelle;Customer Journey Analytics als Berichtsquelle für Target;Target-Reporting in CJA;Target-Reporting in Customer Journey Analytics
description: Verwenden Sie die [!DNL Target]-Berichterstellung in [!DNL Adobe Customer Journey Analytics], um Aktivitäten auf der Grundlage von [!DNL Customer Journey Analytics] Konversionsmetriken und Zielgruppensegmenten zu erstellen, und untersuchen Sie die Ergebnisse mithilfe von [!DNL Customer Journey Analytics]-Berichten.
title: Was bedeutet Berichterstellung von [!DNL Target] in [!DNL Adobe Customer Journey Analytics]?
feature: Integrations
role: User, Admin
level: Intermediate, Experienced
exl-id: 67b20bf6-ffbe-4220-9455-cb3886bb9227
TQID: https://experienceleague.adobe.com/bEwtqdwOsXyDbBUdxZKMl3I3LLTgxdxURvXjrfco-WI
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '1935'
ht-degree: 21%
---
# [!DNL Target] Berichte in [!DNL Adobe Customer Journey Analytics]

Die Integration zwischen [Adobe Customer Journey Analytics](https://experienceleague.adobe.com/de/docs/customer-journey-analytics){target=_blank} und [!DNL Target] bietet leistungsstarke Analyse- und Zeitspartools für Ihr Optimierungsprogramm.

Die wichtigsten Vorteile des Verwendens von [!DNL Customer Journey Analytics] als Berichtsquelle für [!DNL Target] sind folgende:

* Marketing-Fachleute können jederzeit dynamisch [!DNL Customer Journey Analytics]-Erfolgsmetriken auf [!DNL Target] Aktivitätsberichte anwenden. Es ist nicht erforderlich, vor Ausführung der Aktivität alles zu spezifizieren.
* Marketing-Experten können [!DNL Customer Journey Analytics] Funktionen nutzen, z. B. das [Experimentier-Bedienfeld](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-workspace/panels/experimentation){target=_blank}, um die Personalisierung ihrer Website weiter zu analysieren.
* Marketing-Experten können über eine einzige Berichtsquelle für [!DNL Adobe Journey Optimizer] und [!DNL Target] verfügen. Beide Personalisierungsprodukte können mit [!DNL Customer Journey Analytics] verbunden werden, um eine ganzheitlichere Ansicht Ihrer Web-Personalisierung zu bieten.

## Zu beachten

Beachten Sie die folgenden Informationen, bevor Sie die Integration mit [!DNL Customer Journey Analytics] und [!DNL Target] verwenden:

>[!IMPORTANT]
>
>Diese Integration unterscheidet sich von [[!UICONTROL Adobe Analytics for Target]](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T). Die unterstützten Implementierungs- und Aktivitätstypen unterscheiden sich. Lesen Sie diesen Artikel sorgfältig durch, bevor Sie diese Integration für Ihre [!DNL Target]-Aktivitäten verwenden.

* Zur Verwendung von [!DNL Customer Journey Analytics] als Berichtsquelle für [!DNL Target] müssen Sie und Ihr Unternehmen Zugriff auf [!DNL Customer Journey Analytics] und [!DNL Target] haben. Wenn Sie Zugriff auf eine der Lösungen benötigen, wenden Sie sich an die Admins Ihrer Organisation oder an Ihre Kundenkontaktperson.
* Um [!DNL Target] Aktivitäten mit [!DNL Customer Journey Analytics] Berichten zu erstellen, benötigen Sie entweder die Rolle &quot;[!UICONTROL Genehmiger]&quot; oder &quot;[!UICONTROL Bearbeiter]&quot; in [!DNL Target].
  * Wenn Sie ein [Target Standard](/help/main/c-intro/intro.md#section_ACD5EFF17AAB4E979CBEFA0145CCD905)-Konto besitzen, lesen Sie [Festlegen von Rollen und Berechtigungen](/help/main/administrating-target/c-user-management/c-user-management/user-management.md#roles-permissions) in *Benutzende*.
  * Wenn Sie ein [Target Premium](/help/main/c-intro/intro.md#premium)-Konto besitzen, lesen Sie [Rollen und Berechtigungen](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#roles-permissions) in *Berechtigungen für Unternehmensbenutzende*.

* Seien Sie Teil einer Rolle in [!DNL Adobe Experience Platform], um eine [!DNL Target]-Aktivität mit [!DNL Customer Journey Analytics] als Berichtsquelle einzurichten. Weitere Informationen finden Sie unter [Rolle hinzufügen in [!DNL Adobe Experience Platform]](https://experienceleague.adobe.com/de/docs/platform-learn/getting-started-for-data-architects-and-data-engineers/configure-permissions#add-a-role-in-adobe-experience-platform-requires-a-system-administrator-or-product-admin){target=_blank} in *Konfigurieren von Berechtigungen* im *Tutorial für Datenarchitekten und -ingenieure.*
* Je nach Ihren Einstellungen kann das Reporting pro Aktivität oder auf Unternehmensebene geändert werden. Weitere Informationen finden Sie unter [Berichte zur Cloud-Lösung](/help/main/administrating-target/reporting.md#solution) in *Konfigurieren von Berichten in Target*.
* Sie können eine der beiden Berichtsquellen verwenden. Es ist nicht möglich, Daten für eine einzelne Aktivität für mehrere Berichtsquellen zu sammeln.
* Wenn Sie [!DNL Customer Journey Analytics] als Berichtsquelle angeben, werden Sie aufgefordert, die Sandbox für das Reporting anzugeben. Für A/B-Aktivitäten mit manueller Traffic-Aufteilung oder [!UICONTROL automatischer Zuordnung] können Sie in [!DNL Target] auch eine Datenansicht und eine [!DNL Customer Journey Analytics]-Metrik auswählen. Diese Auswahloptionen sind für die Aktivitäten [!UICONTROL Erlebnis-Targeting], [!UICONTROL Multivarianz-Test] oder [!UICONTROL Recommendations] nicht verfügbar. Während der Konfiguration werden nur die Sandboxes und Datenansichten angezeigt, auf die Sie Zugriff haben.
* Vorhandene [!DNL Target] Aktivitäten verwenden weiterhin die [!DNL Target]-Datenerfassung und sind von der Aktivierung dieser Integration nicht betroffen.
* Um diese Integration zu verwenden, ist es die bevorzugte Implementierungsmethode, [[!DNL Adobe Experience Platform]](https://experienceleague.adobe.com/de/docs/experience-platform){target=_blank} und [!DNL Target] über [[!DNL Adobe Experience Platform Web SDK]](https://experienceleague.adobe.com/de/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank} zu implementieren.

  Wenn Sie [!DNL Adobe Experience Platform Web SDK] derzeit nicht implementiert haben, können Sie auch eine [[!DNL Adobe Analytics] Quellverbindung](https://experienceleague.adobe.com/de/docs/experience-platform/sources/ui-tutorials/create/adobe-applications/analytics) erstellen, um die Daten in [!DNL Adobe Experience Platform] zu importieren. Wenn Sie diese Methode verwenden möchten, müssen Sie eine [!DNL Analytics] Report Suite zusammen mit der Sandbox [!DNL Adobe Experience Platform] auswählen, die Sie mit [!DNL Customer Journey Analytics] verwenden.

  ![Sandbox-Option im Dialogfeld „Reporting-Einstellungen“](/help/main/c-integrating-target-with-mac/cja/assets/aep-sandbox.png)

  >[!NOTE]
  >
  >Wenn Sie eine [!DNL Adobe Analytics]-Quellverbindung verwenden, befinden sich die Berichte sowohl in [!DNL Adobe Analytics] als auch in [!DNL Customer Journey Analytics]. Aufgrund unterschiedlicher Algorithmen zwischen diesen beiden Lösungen ist es jedoch unwahrscheinlich, dass die Ergebnisse übereinstimmen.

* Fragen zum Timing finden Sie unter [Latenzüberlegungen](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-faq#latency){target=_blank} in *Häufig gestellte Fragen* im *[!DNL Adobe Customer Analytics]-Handbuch*.

## Unterstützte Aktivitätstypen {#supported-activities}

Die folgenden Aktivitätstypen werden bei der Verwendung der [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/de/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank} oder der [at.js](https://experienceleague.adobe.com/de/docs/target-dev/developer/client-side/at-js-implementation/overview){target=_blank} JavaScript-Bibliothek unterstützt:

| Aktivitätstypen | Unterstützt? | Unterstützte Datenansicht? |
|--- |--- |--- |
| [A/B-Aktivität mit manueller Traffic-Aufteilung](/help/main/c-activities/t-test-ab/test-ab.md) | Ja | Ja |
| [A/B-Aktivität mit automatisierter Zuordnung](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | Ja | Ja |
| [A/B-Aktivität mit automatischem Targeting](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | Nein | Nein |
| [Erlebnis-Targeting (XT)](/help/main/c-activities/t-experience-target/experience-target.md) | Ja | Nein |
| [Multivarianz-Tests (MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | Ja | Nein |
| [AP-Aktivität (Automated Personalization)](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | Nein | Nein |
| [Recommendations-Aktivität](/help/main/c-recommendations/recommendations.md) | Ja | Nein |

[!UICONTROL Aktivitäten mit automatischem Targeting] und [!UICONTROL Automated Personalization] unterstützen [!DNL Customer Journey Analytics] noch nicht als Berichtsquelle.

## Erstellen einer Aktivität, die [!DNL Customer Journey Analytics] als Berichtsquelle verwendet {#create-an-activity-that-uses-customer-journey-analytics-as-the-reporting-source}

Das Erstellen einer [!DNL Target]-Aktivität, die [!DNL Customer Journey Analytics] als Berichtsquelle verwendet, ähnelt dem Einrichten einer regulären [!DNL Target]-Aktivität. Dieser Workflow gilt für alle unterstützten Aktivitätstypen in der obigen Tabelle, einschließlich [!UICONTROL A/B-Tests mit automatisierter Zuordnung].

>[!TIP]
>
>Sie können auch angeben, dass [!DNL Target] das Reporting in [!DNL Customer Journey Analytics] für alle in Ihrem Konto erstellten Aktivitäten verwendet (**[!UICONTROL Administration]** > **[!UICONTROL Berichterstellung]** > **[!UICONTROL Reporting Experience Cloud-Lösung]**). Weitere Informationen finden Sie unter *Reporting-Cloud-Lösung* in [Konfigurieren der Berichterstellung in [!DNL Target]](/help/main/administrating-target/reporting.md#solution).

1. Klicken Sie in der Liste **[!UICONTROL Aktivitäten]** auf **[!UICONTROL Aktivität erstellen]**, wählen Sie dann den Aktivitätstyp aus (gemäß dem oben[&#128279;](#supported-activities) gezeigten unterstützten Aktivitätsplan) und beginnen Sie mit der Einrichtung der Aktivität.

1. Wenn Sie zur Seite **[!UICONTROL Ziele und Einstellungen]** des dreiteiligen Arbeitsablaufs für die Erstellung von Aktivitäten gelangen, wählen Sie **[!DNL Customer Journey Analytics]** als Berichtsquelle aus.

   ![Customer Journey Analytics als Berichtsquellenoption](/help/main/c-integrating-target-with-mac/cja/assets/cja-as-reporting-source.png)

   >[!NOTE]
   >
   >Die Berichtsquelle kann nicht mehr geändert werden, nachdem eine [!DNL Target]-Aktivität live geschaltet wurde.

1. Wählen Sie die Sandbox [!DNL Adobe Experience Platform] aus, die den Daten entspricht, die Sie für das Reporting von [!DNL Customer Journey Analytics] verwenden. In dieser Dropdown-Liste werden nur die Sandboxes angezeigt, auf die Sie Zugriff haben. Wenn eine oder mehrere Sandboxes, auf die Sie Zugriff haben, nicht in der Liste enthalten sind, überprüfen Sie, ob Sie Zugriff auf die Sandbox haben. Kontaktieren Sie die [Kundenunterstützung](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C), wenn weiterhin Probleme auftreten.

   ![Option „Sandbox auswählen“](/help/main/c-integrating-target-with-mac/cja/assets/sandbox.png)

1. Wählen Sie für A/B-Aktivitäten mit manueller Traffic-Aufteilung oder [!UICONTROL automatischer Zuordnung] eine **[!UICONTROL Datenansicht]**. Eine Datenansicht funktioniert wie eine [!DNL Analytics] Report Suite für [!DNL Customer Journey Analytics]-Berichte. Es werden nur Datenansichten in der ausgewählten Sandbox angezeigt, auf die Sie Zugriff haben.

   Die Datenansicht ist für [!UICONTROL Aktivitäten mit automatisierter Zuordnung] erforderlich. Sie ist optional für A/B-Aktivitäten mit manueller Traffic-Aufteilung.

   ➡️ [Weitere Informationen zur Datenansicht finden Sie in der Dokumentation zu Adobe Customer Journey Analytics](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-dataviews/data-views)

1. Geben Sie die Zielmetrik an. Wählen Sie eine der folgenden Optionen:

   * **[!UICONTROL Konversion]**: Wählen Sie die Aktion aus, die Ihre Audience durchführen muss, um anzugeben, dass das Ziel erreicht wurde. [Weitere Informationen zu Erfolgsmetriken](/help/main/c-activities/r-success-metrics/success-metrics.md).

   * **[!UICONTROL Customer Journey Analytics-Metrik verwenden]**: Nur für A/B-Aktivitäten mit manueller Traffic-Aufteilung oder [!UICONTROL automatisierter Zuordnung] verfügbar. Wählen Sie in der ausgewählten Datenansicht eine [!DNL Customer Journey Analytics]-Metrik oder berechnete Metrik aus. Diese Metrik dient als Optimierungskriterium. Das Modell wird mit [!DNL Customer Journey Analytics] Daten ausgeführt und aktualisiert Leistungsdaten mit derselben Kadenz, die für das Reporting von [!DNL Customer Journey Analytics] verwendet wird.

     Die Metrik ist für [!UICONTROL Aktivitäten mit automatisierter Zuordnung] erforderlich. Sie ist optional für A/B-Aktivitäten mit manueller Traffic-Aufteilung. Wenn Sie eine Metrik auswählen, müssen Sie auch eine Datenansicht auswählen.

   ![Verwenden Sie eine Customer Journey Analytics-Metrikoption unter Zielmetrik](/help/main/c-integrating-target-with-mac/cja/assets/goal-metric.png)

1. Klicken Sie auf **[!UICONTROL Speichern &amp; Schließen]**.

## Einrichten einer [!DNL Customer Journey Analytics]-Verbindung

Nachdem Sie die Aktivität [!DNL Target] erstellt haben, konfigurieren Sie [!DNL Customer Journey Analytics] so, dass Daten für das Reporting abgerufen werden. Die Einrichtung folgt dem standardmäßigen Verbindungs-Workflow [!DNL Customer Journey Analytics]. Wenn Sie bereits eine Verbindung eingerichtet haben, können Sie Ihre bestehende Verbindung verwenden und zu [Einrichten von Datenansichten](#set-up-data-views) springen.

1. Gehen Sie in [!DNL Customer Journey Analytics] zu **[!UICONTROL Daten-Management]** > **[!UICONTROL Verbindungen]** und klicken Sie dann auf **[!UICONTROL Neue Verbindung erstellen]**.

   ![Neuen Verbindungslink in [!DNL Customer Journey Analytics]](/help/main/c-integrating-target-with-mac/cja/assets/create-connection.png) erstellen

1. Konfigurieren Sie Ihre [Verbindungs- und Dateneinstellungen](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-connections/overview){target=_blank} mit den richtigen Informationen, einschließlich derselben [!DNL Adobe Experience Platform] Sandbox, die Sie für die Aktivität ausgewählt haben.
1. Fügen Sie den Ereignis-Datensatz hinzu, den Sie beim Konfigurieren Ihres Datenstroms verwendet haben.
1. Fügen Sie den Suchdatensatz **[!UICONTROL Adobe Target-Klassifizierungsereignisse]** hinzu und klicken Sie dann auf **[!UICONTROL Weiter]**.

   ![Dialogfeld zum Hinzufügen von Datensätzen in Customer Journey Analytics](/help/main/c-integrating-target-with-mac/cja/assets/add-datasets.png)

1. Konfigurieren Sie Ihren Ereignisdatensatz.

   Weitere Informationen finden Sie unter [Hinzufügen und Konfigurieren von Datensätzen](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-connections/create-connection#add-dataset){target=_blank} in *Erstellen einer Verbindung* im *[!DNL Adobe Customer Journey Analytics]-Handbuch*.

1. Konfigurieren Sie Ihren Lookup-Datensatz mit dem Feld [!UICONTROL Schlüssel] als „Schlüssel“ und dem Feld [!UICONTROL Übereinstimmender] Schlüssel mit dem folgenden Pfad:

   ```
   _experience.decisioning.propositions.scopeDetails.correlationID
   ```

   ![Adobe Target-Klassifizierungen-Ereignisdialogfeld in Customer Journey Analytics](/help/main/c-integrating-target-with-mac/cja/assets/classifications-events.png)

1. Klicken Sie auf **[!UICONTROL Datensätze hinzufügen]** und anschließend auf **[!UICONTROL Speichern]** im nächsten Bildschirm, um die Verbindung abzuschließen.

## Einrichten von Datenansichten {#set-up-data-views}

Richten Sie in [!DNL Customer Journey Analytics] eine Datenansicht ein, die auf die von Ihnen erstellte Verbindung verweist. Eine Datenansicht stellt sicher, dass die Daten aus Ihrer Verbindung ordnungsgemäß für die Analyse und für das Bedienfeld [!UICONTROL Experimentieren] verwendet werden können.

1. Richten Sie Ihre Datenansicht ein und vergewissern Sie sich, dass sie auf die oben erstellte Verbindung verweist.

   Weitere Informationen finden Sie unter [Erstellen oder Bearbeiten einer Datenansicht](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-dataviews/create-dataview){target=_blank} im *[!DNL Adobe Customer Journey Analytics]-Handbuch*.

1. Um Ihre [!DNL Target]-Daten in [!DNL Customer Journey Analytics] ordnungsgemäß anzuzeigen, fügen Sie die folgenden Felder aus Ihrem Lookup-Datensatz als Dimensionen hinzu (einschließlich [!UICONTROL Erlebnis-ID] und [!UICONTROL Aktivitäts-ID]):

   * [!UICONTROL Erlebnisname]
   * [!UICONTROL Erlebnis-ID]
   * [!UICONTROL Aktivitätsname]
   * [!UICONTROL Aktivitäts-ID]

   ![Namen- und ID-Optionen in Customer Journey Analytics](/help/main/c-integrating-target-with-mac/cja/assets/names-and-ids.png){width="600" zoomable="yes"}

1. Um sicherzustellen, dass [!DNL Customer Journey Analytics] Metriken dem richtigen [!DNL Target]-Erlebnis auf der Besucher-Journey zuordnet, konfigurieren Sie die Persistenz für die Dimensionen [!UICONTROL Aktivitätsname] und [!UICONTROL Aktivitäts-ID].

   Ohne konfigurierte Persistenz verknüpft [!DNL Customer Journey Analytics] nur Metriken, die beim selben Ereignis auftreten wie das Erlebnis [!DNL Target]. Wenn ein Besucher beispielsweise auf der Homepage ein Target-Erlebnis sieht, wird die Umsatzmetrik dieses Besuchers aus einem Kauf auf einer späteren Seite nicht der Target-Aktivität zugeordnet.

   Weitere Informationen zur Persistenz finden Sie in der [Dokumentation zu Adobe Customer Journey Analytics](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-dataviews/component-settings/persistence){target=_blank}.

1. Um [!DNL Target] Dimensionen im Bedienfeld [!UICONTROL Experimentieren] zu verwenden, richten Sie die folgenden Kontextkennzeichnungen ein:

   * Verwenden Sie für den [!UICONTROL Aktivitätsnamen] „Experimentierexperiment“.
   * [!UICONTROL Erlebnisname], „Experimentationsvariante“ verwenden.

   ![Kontextbeschriftungen im Bedienfeld „Experimentierung“](/help/main/c-integrating-target-with-mac/cja/assets/context-labels.png){width="600" zoomable="yes"}

1. Richten Sie alle anderen Felder ein, klicken Sie dann auf **[!UICONTROL Speichern und anschließend auf]**.

## Erstellen und Anzeigen von Aktivitätsberichten in [!DNL Customer Journey Analytics]

>[!BEGINSHADEBOX]

Diese Integration unterscheidet sich von [!UICONTROL Adobe Analytics for Target] (A4T).

* Die [!DNL Target]/[!DNL Customer Journey Analytics]-Integration enthält keinen vorkonfigurierten Bericht wie A4T. Aktivitätsberichte müssen in [!DNL Customer Journey Analytics] erstellt werden.

* Wenn [!UICONTROL CJA-Metrik verwenden] als Zielmetrik der Aktivität ausgewählt ist, bietet diese Option Flexibilität bei der Bestimmung bestimmter Erfolgsmetriken. Die Erfolgsmetrik wird beim Konfigurieren des Bedienfelds [!UICONTROL Experimentieren] ausgewählt. Anstieg und Konfidenz werden anhand der ausgewählten CJA-Metrik berechnet.

>[!ENDSHADEBOX]

Nachdem die Aktivität live ist und Sie die Einrichtung der Verbindung und der Datenansicht abgeschlossen haben, sind Berichtsdaten in [!DNL Customer Journey Analytics] verfügbar. Verwenden Sie auf der Registerkarte **[!UICONTROL Berichte]** der Aktivität in [!DNL Target] **[!UICONTROL In Customer Journey Analytics anzeigen]**, um [!DNL Customer Journey Analytics] zur Analyse zu öffnen. Derzeit werden Sie über diesen Link zur Landingpage der Startseite von [!DNL Customer Journey Analytics] weitergeleitet.

![Berichtlink für CJA](/help/main/c-integrating-target-with-mac/cja/assets/report-link.png)

1. Erstellen Sie in [!DNL Customer Journey Analytics] ein Experimentier-Bedienfeld und wählen Sie dann die Aktivität aus dem Dropdown-Menü **[!UICONTROL Experiment]**.

   Weitere Informationen finden Sie in der Dokumentation zum [Experimentier-Bedienfeld](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-workspace/panels/experimentation?lang=en#use){target=_blank}.

   ![Experimentier-Bedienfeld in Customer Journey Analytics](/help/main/c-integrating-target-with-mac/cja/assets/experimentation-panel.png)

   >[!IMPORTANT]
   >
   >Wenn die Aktivität nicht in der Dropdown-Liste [!UICONTROL Experiment] angezeigt wird, stellen Sie sicher, dass die richtige Datenansicht ausgewählt ist und dass die [!DNL Target] Dimensionen die erforderlichen Kontextkennzeichnungen enthalten (siehe Schritt 3 in [Einrichten von Datenansichten](https://experienceleague.adobe.com/de/docs/target/using/integrate/cja/target-reporting-in-cja#set-up-data-views){target=_blank}).

1. Klicken Sie auf **[!UICONTROL Erstellen]**.

   Das Bedienfeld [!UICONTROL Experimentieren] gibt umfangreiche Daten und Visualisierungen zurück, mit denen Sie die Leistung Ihrer Experimente besser verstehen können. Weitere Informationen finden Sie unter [[!UICONTROL Bedienfeldausgabe]](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-workspace/panels/experimentation#panel-output){target=_blank} unter *Experimentier-Bedienfeld* im *[!DNL Customer Journey Analytics]*-Handbuch.

   ![Experimentieren](/help/main/c-integrating-target-with-mac/cja/assets/experimentation.png)

Wenn im Bedienfeld [!UICONTROL Experimentieren] für die Spalten Erfolgsmetrik, [!UICONTROL Konversion], [!UICONTROL Steigerung] und [!UICONTROL Konfidenz] 0 angezeigt wird, tritt die Erfolgsmetrik möglicherweise nicht im selben Ereignis wie die Aktivität [!DNL Target] auf. Überprüfen Sie, ob die [Persistenz](#set-up-data-views) für Ihre [!DNL Target] Dimensionen aktiviert ist und ob sie für Ihren Anwendungsfall geeignet ist. Weitere Informationen finden Sie unter [Persistenz](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-dataviews/component-settings/persistence){target=_blank}.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-cja-target-reporting-in-cja.md}}
