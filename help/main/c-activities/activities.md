---
keywords: Aktivitätenliste;Aktivitäten;Aktivität;Aktivitätstypen;Aktivität bearbeiten;Aktivitätsaktionen;Aktivitätsattribut;Aktivitätslistenfilter;Aktivitätsbeschränkungen;personalisieren;Personalisierung
description: Personalisieren Sie mit [!DNL Adobe Target] Aktivitäten die Inhalts- und Testseitendesigns für bestimmte Zielgruppen.
title: Wie kann ich Inhalts- und Testseitendesigns mit [!DNL Target] personalisieren?
feature: Activities
role: User
level: Beginner
exl-id: 7e61525d-b2db-44f6-a7c2-df5a8d28eca2
TQID: 'https://experienceleague.adobe.com/q3-Z8r2eEWTISBkZBBJTJ8XarLi-lTa2qsqj961hhEQ'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 6efa6b7a-8062-5c41-aef4-b4853cc306ae
    internal-label: Activities
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '2762'
ht-degree: 21%
---
# Erste Schritte mit Aktivitäten {#activities-overview}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, was Aktivitäten sind, wie Sie die Liste **[!UICONTROL Aktivitäten]** lesen und filtern, wie Sie Schnellaktionen durchführen und welche Einschränkungen für eine Aktivität gelten.

>[!ENDSHADEBOX]

Personalisieren Sie mit [!DNL Adobe Target] Aktivitäten die Inhalts- und Testseitendesigns für bestimmte Zielgruppen.

Sie können z. B. eine Aktivität entwerfen, die zwei verschiedene Landingpages testet: eine, die Informationen zu Sommerschuhen für Damen hervorhebt, und eine andere Landingpage, die allgemein Sommerbekleidung bewirbt. Die Aktivität bestimmt die Bedingungen, die steuern, wann jede dieser Landingpages angezeigt wird, und die Metriken, die bestimmen, welche Seite erfolgreicher ist. Die Aktivität ist so konfiguriert, dass sie beginnt und endet, wenn bestimmte Bedingungen erfüllt sind, z. B. zwischen bestimmten Daten. Sie können auch festlegen, dass der Vorgang beginnt, wenn die Aktivität genehmigt ist, und endet, wenn sie deaktiviert ist.

Sie sollten den Entwurf einer Aktivität sorgfältig planen. Bestimmen Sie, wann die Aktivität beginnen soll und wie lange sie dauern soll. Führen Sie dann Ihre Angebote auf, und weisen Sie jedem dieser Angebote eine Zielgruppe zu.

## Aktivitätenliste {#section_DE8E2DB30D534962A931EF8BB48240F5}

Die Liste **[!UICONTROL Aktivitäten]** ist die Standardansicht beim Öffnen von [!DNL Target]. Sie können Aktivitäten auf dieser Seite erstellen und vorhandene Aktivitäten verwalten.

Sie können die Liste **[!UICONTROL Aktivitäten]** auch anzeigen, indem Sie oben in der Benutzeroberfläche von [!DNL Target] auf die Registerkarte **[!UICONTROL Aktivitäten]** klicken.

Die Liste **[!UICONTROL Aktivitäten]** bietet einen Überblick über alle Aktivitäten in Ihrer [!DNL Target]-Implementierung und ermöglicht die Durchführung verschiedener Aktionen.

![](assets/activities-1.png)

Die folgende Tabelle hilft Ihnen, die verschiedenen Elemente der Liste **[!UICONTROL Aktivitäten]** in der Benutzeroberfläche [!DNL Target] zu verstehen:

| Element | Beschreibung |
|--- |--- |
| **[!UICONTROL Filter anzeigen]**-Symbol<P>![Symbol „Filter anzeigen“](/help/main/assets/icons/Filter.svg) | Greifen Sie auf Filter zu, indem Sie auf das Symbol **[!UICONTROL Filter anzeigen]** oben in der Liste klicken, um Aktivitäten nach **[!UICONTROL Typ]**, **[!UICONTROL Status]**, **[!UICONTROL Reporting-Source]**, **[!UICONTROL Experience Composer]**, **[!UICONTROL Metriktyp]**, **[!UICONTROL Entscheidungs-Source]**, **[!UICONTROL Aktivitäts-Source]** und **[!UICONTROL Eigenschaften]** zu filtern.<P>Filter, die Sie konfigurieren, sind für die gesamte aktuelle Sitzung persistent.<P>Weitere Informationen finden Sie unten unter [Anwenden von Filtern auf die Liste [!UICONTROL Aktivitäten]](#filters). |
| Suchfelder | Schnelles Auffinden einer Aktivität oder Reduzieren der Anzahl der in der Liste **[!UICONTROL Aktivität]** angezeigten Aktivitäten. Sie können über die Dropdown-Liste nach **[!UICONTROL Aktivitätsnamen]**, **[!UICONTROL URL]** oder **[!UICONTROL ID]** suchen.<P>Die von Ihnen konfigurierten Suchoptionen sind in der gesamten aktuellen Sitzung persistent. |
| **[!UICONTROL Aktivität erstellen]** | Erstellen Sie eine Aktivität.<P>Weitere Informationen zur Erstellung der verschiedenen Aktivitätstypen finden Sie unter: <ul><li>[Erstellen einer [!UICONTROL A/B-Test]-Aktivität](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)</li><li>[Erstellen einer [!UICONTROL Aktivität mit automatischer Zuordnung]](/help/main/c-activities/automated-traffic-allocation/create-auto-allocate-activity.md)</li><li>[Erstellen einer [!UICONTROL automatischen Targeting]-Aktivität](/help/main/c-activities/auto-target/create-auto-target.md)</li><li>[Erstellen einer [!UICONTROL Automated Personalization]-Aktivität](/help/main/c-activities/t-automated-personalization/create-ap-activity.md)</li><li>[Erstellen einer [!UICONTROL Experience Targeting]-Aktivität](/help/main/c-activities/t-experience-target/t-xt-create/xt-create.md)</li><li>[Aktivität erstellen](/help/main/c-activities/c-multivariate-testing/t-create-multivariate-test/create-multivariate-test.md)</li><li>[Erstellen einer [!UICONTROL Recommendations]-Aktivität](/help/main/c-recommendations/recommendations.md)</li></ul>Weitere Informationen zu den einzelnen Typen finden Sie unten unter [Aktivitätstypen](#types). |
| **[!UICONTROL Live-Tests überprüfen]** | (Bedingt) Überprüfen Sie alle Ihre Live-Aktivitäten mit [!DNL Coworker]. Diese Schaltfläche wird links neben **[!UICONTROL Aktivität erstellen]** nur angezeigt, wenn Ihnen Ihre Organisation die Berechtigung zur Verwendung von [!DNL Coworker] gewährt hat.<P>Weitere Informationen finden Sie unter [Verwenden von Kollegen aus der Aktivitätenliste](#coworker). |
| **[!UICONTROL Vorschau-Link für Mobilgeräte erstellen]**<P>![Menü mit weiteren Aktionen](/help/main/assets/icons/MoreVertical.svg) | Verwenden Sie [Vorschaulinks für Mobilgeräte](https://experienceleague.adobe.com/de/docs/target-dev/developer/mobile-apps/target-mobile-preview), um eine einfache End-to-End-QA für Aktivitäten von Mobile Apps durchzuführen.<P>Klicken Sie auf das Symbol **Weitere Optionen**, wählen Sie den Link **Mobile Vorschau erstellen** und dann die Aktivitäten aus, die Sie auf Mobilgeräten testen möchten. |
| Tabelle anpassen<P>![Symbol „Tabelle anpassen“](/help/main/assets/icons/ColumnSetting.svg) | Sie können ändern, welche Spalten in der Liste **[!UICONTROL Aktivität]** angezeigt werden, indem Sie oben rechts auf der Seite auf das Symbol **[!UICONTROL Tabelle anpassen]** klicken und dann die gewünschten Spalten auswählen oder abwählen.<P>Die Änderungen werden auf Ihr Konto angewendet und bleiben auch nach dem Abmelden von [!DNL Target] aktiv. |
| Kontrollkästchen für Massenvorgänge<P>![Symbol für Massenvorgänge](/help/main/assets/icons/Rectangle.svg) | Führen Sie Massenvorgänge für alle Aktivitäten oder für ausgewählte Aktivitäten durch.<P>Eine Liste der verfügbaren Aktionen (abhängig von Ihren Berechtigungen und dem Aktivitätsstatus) finden Sie unten unter [Schnellaktionen durchführen](#quick-actions). |
| **[!UICONTROL Typ]** | Der Aktivitätstyp. In der Spalte **[!UICONTROL Typ]** können Sie jede Aktivität schnell nach Typ identifizieren. <ul><li>**AB-M**: manueller **[!UICONTROL A/B-Test]**</li><li>**AB-AA**: **[!UICONTROL Automatische Zuordnung]**</li><li>**AB-AT**: **[!UICONTROL Automatisches Targeting]**</li><li>**ANFANG**: **[!UICONTROL Automated Personalization]**</li><li>**XT**: **[!UICONTROL Erlebnis-Targeting]**</li><li>**MVT**: **[!UICONTROL Multivarianz-Test]**</li><li>**REC**: **[!UICONTROL Recommendations]**</li></ul>Weitere Informationen zu den einzelnen Typen finden Sie unten unter [Aktivitätstypen](#types). |
| **[!UICONTROL Name]** | Der Name der Aktivität. Klicken Sie auf das Symbol **[!UICONTROL Quick Info]** ( ![Quick Info-Symbol](/help/main/assets/icons/InfoOutline.svg) ) neben jedem Aktivitätsnamen, um weitere Informationen zu dieser Aktivität in einer Popup-Karte anzuzeigen, einschließlich der **[!UICONTROL Aktivitäts-ID]**, **[!UICONTROL Aktivitätsziel]**, **[!UICONTROL Aktivitätsstandort]**, **[!UICONTROL Ziel]** und **[!UICONTROL Status]**.<P>Klicken Sie neben jedem Aktivitätsnamen auf das Symbol **[!UICONTROL Mehr Aktionen]** ( ![Mehr Aktionen-Symbol](/help/main/assets/icons/MoreSmallList.svg) ), um ein Menü zu öffnen, in dem Sie Schnellaktionen für eine Aktivität durchführen können. Die folgenden Aktionen sind verfügbar (abhängig von Ihren Berechtigungen und dem Aktivitätsstatus): **[!UICONTROL Bearbeiten]**, **[!UICONTROL Aktivieren]**, **[!UICONTROL Deaktivieren]**, **[!UICONTROL Kopieren]**, **[!UICONTROL Löschen]** und **[!UICONTROL Archiv]**.<P>Weitere Informationen zu den einzelnen Aktionen finden Sie unten unter [Schnellaktionen durchführen](#quick-actions).<P>Klicken Sie auf die Tabellenkopfzeile, um die Liste alphabetisch nach Namen in auf- oder absteigender Reihenfolge zu sortieren. |
| **[!UICONTROL Status]** | Der Status der Aktivität kann wie folgt lauten:<ul><li>**[!UICONTROL Live]**: Die Aktivität wird derzeit ausgeführt.</li><li>**[!UICONTROL Geplant]**: Die Aktivität kann aktiviert werden, wenn das angegebene Startdatum und die angegebene Startzeit eintreffen.</li><li>**[!UICONTROL Inaktiv]**: Die Aktivität wurde angehalten oder deaktiviert.</li><li>**[!UICONTROL Beendet]**: Das angegebene Enddatum und die angegebene Endzeit der Aktivität wurden erreicht, und die Aktivität wird nicht mehr bereitgestellt.</li><li>**[!UICONTROL Archiviert]**: Die Aktivität wurde archiviert. Sie können eine archivierte Aktivität wieder aktivieren, um sie erneut zu verwenden.</li></ul>**Hinweis**: Wenn Sie bestimmte Aktionen durchführen, wie etwa eine Aktivität außerhalb der [!DNL Target]-Benutzeroberfläche mithilfe von API-Methoden zu aktivieren, kann es bis zu zehn Minuten dauern, bis die Aktualisierung bis zur [!DNL Target]-Benutzeroberfläche propagiert wird. Wenn in [!DNL Target] erstellte Aktivitäten von außerhalb von [!DNL Target] aktualisiert werden (z. B. über die API), werden die folgenden Aktivitätsattribute wieder in [!DNL Target] importiert: `thirdpartyId`, `startDate`, `endDate`, `status`, `priority` und `marketingCloudMetadata(remoteModifiedBy)`. Dieser Importvorgang wird ausgeführt, wenn die Liste **[!UICONTROL Aktivitäten]** geöffnet wird, mit einer maximalen Verzögerung von zehn Minuten. |
| **[!UICONTROL Zuletzt aktualisiert]** | Datum und Uhrzeit der letzten Aktualisierung der Aktivität und von wem.<P>Klicken Sie auf die Tabellenkopfzeile, um die Liste in auf- oder absteigender Reihenfolge nach Datum zu sortieren. |
| **[!UICONTROL Priorität]** | Die Priorität der Aktivität.<P>Die Priorität wird verwendet, wenn mehrere Aktivitäten dem gleichen Ort mit der gleichen Zielgruppe zugewiesen sind. Wenn dem Ort zwei oder mehr Aktivitäten zugewiesen sind, wird die Aktivität mit der höchsten Priorität angezeigt.<P>Je nach Ihren [Einstellungen](/help/main/administrating-target/reporting.md) variieren die Benutzeroberfläche von [!DNL Target] und die Optionen für **[!UICONTROL Priorität]**. Sie können die Legacy-Einstellungen **[!UICONTROL Niedrig]**, **[!UICONTROL Medium]** oder **[!UICONTROL Hoch]** verwenden oder feinabgestimmte Prioritäten von 0 bis 999 aktivieren.<P>Weitere Informationen zu Prioritätseinstellungen finden Sie unter [Priorität](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_DCBDC354261F420EBD4B43EA34947BAC) unter *Aktivitätseinstellungen* in *Ziele und Einstellungen*. |
| **[!UICONTROL Eigenschaft]** | Zeigt die [Eigenschaft](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) für die Aktivität an.<P>Berechtigungen für Unternehmensbenutzer sind eine [Target Premium](/help/main/c-intro/intro.md#premium)-Funktion. |
| **[!UICONTROL Geschätzte Steigerung des Umsatzes]** | Zeigt die voraussichtliche Umsatzsteigerung an, wenn 100 % der Zielgruppe das erfolgreichste Erlebnis sehen.<P>Zur Berechnung wird folgende Formel verwendet:<P>`(<winning experience> - <control experience>)*<total number of visitors>`<P>Diese Zahl wird auf maximal eine Dezimalstelle gerundet, wenn die gekürzte Form vor der Dezimalstelle nur eine Ziffer enthält. Beispiele: 1,6 Mio. $, 60 K $, 900 $, 8,5 K $, 205 K $<P>Diese Spalte zeigt &quot;—&quot; für Aktivitäten, die nicht über genügend Daten verfügen, um einen Gewinner anzurufen, oder für die keine Kostenschätzung vorliegt.<P>Weitere Informationen finden Sie unter [Schätzen der Umsatzsteigerung](/help/main/administrating-target/r-target-account-preferences/estimating-lift-in-revenue.md). |
| **[!UICONTROL Source]** | Zeigt an, wo die Aktivität erstellt wurde: [!DNL Adobe Target], [Adobe Target-API](https://experienceleague.adobe.com/de/docs/target-dev/developer/overview), der [[!DNL Adobe Target] MCP-Server](/help/main/c-integrating-target-with-mac/mcp/target-mcp.md), [Adobe Experience Platform](https://experienceleague.adobe.com/docs/experience-platform.html?lang=de), [Adobe Experience Manager](https://experienceleague.adobe.com/docs/experience-manager-cloud-service.html?lang=de) oder [Adobe Mobile Services](https://developer.adobe.com/client-sdks/documentation/). |
| **[!UICONTROL Verfasser]** | Der Name der Person, die die Aktivität erstellt hat. |
| **[!UICONTROL Entscheidungsmethode]** | Die in den einzelnen Aktivitäten verwendete Entscheidungsmethode: [Server-seitig](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/on-device-decisioning/overview.html?lang=de) oder [Client-seitig](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/on-device-decisioning/on-device-decisioning.html?lang=de). |

<!--|[!UICONTROL Location]|The URL for the activity identifies where the activity is displayed. This column helps you quickly identify an activity and determine whether a particular page already has an activity running on it.<P>If an activity runs on multiple URLs, a link shows how many more URLs are used. Click the link to view the complete list of URLs for that activity.<P>You can search based on the URL. Use the drop-down list next to the search box and select [!UICONTROL URL].|-->

## Verwenden von Kollegen aus der Aktivitätenliste {#coworker}

Wenn Sie mit Ihrer Organisation Zugriff auf [!DNL Coworker] haben, bietet die Liste **[!UICONTROL Aktivitäten]** zwei Einstiegspunkte:

* **[!UICONTROL Meine Live-Tests überprüfen]**: [!DNL Coworker] Live-Aktivitäten überprüfen und empfehlen, welche versendet, behoben oder gestoppt werden sollen. Wenn Sie keine Live-Aktivitäten haben, ändert sich die Schaltfläche in **[!UICONTROL Nächsten Test planen]**.

  ![](assets/coworker-review.png)

* **[!UICONTROL Mitarbeiter fragen]**: Verwenden Sie dieses Menü neben einer Aktivität, um [!DNL Coworker] eine Frage zu dieser Aktivität zu stellen, z. B. nach einer Zusammenfassung zu fragen, nach Konfigurationsproblemen zu suchen oder Vorschläge zu erhalten, um den Test zu verbessern.

  ![](assets/coworker-ask.png)

Weitere Informationen zu den verfügbaren Kenntnissen finden Sie unter [Mitarbeiterqualifikationen für Adobe Target](/help/main/c-intro/coworker-skills.md).

## Aktivitätstypen {#types}

[!DNL Target] umfasst mehrere Aktivitätstypen. In der folgenden Tabelle finden Sie einen Überblick über die einzelnen Aktivitätstypen mit Links, über die Sie mehr erfahren können. Damit Sie den Aktivitätstyp für Ihre Zwecke besser auswählen können, verwenden Sie das [Handbuch für Adobe Target-Aktivitäten](/help/main/c-activities/target-activities-guide.md).

| Aktivitätstyp | Beschreibung |
|--- |--- |
| [**[!UICONTROL A/B-Test]**](/help/main/c-activities/t-test-ab/test-ab.md) | A/B-Tests vergleichen zwei oder mehr Versionen Ihres Website-Inhalts, um festzustellen, welche Version Ihre Konversionen während eines vorab festgelegten Testzeitraums am besten verbessert. |
| [**[!UICONTROL Automatische Zuordnung]**](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | **[!UICONTROL Automatische Zuordnung]**, eine Art von A/B-Test, ermittelt aus zwei oder mehr Erlebnissen den Gewinner und weist dem Gewinner automatisch mehr Traffic zu, um die Konversionen während der Fortführung des Tests und des Lernens zu erhöhen. |
| [**[!UICONTROL Automatisches Targeting]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md)<P>![Target Premium](/help/main/assets/premium.png) | Automatisches Targeting, eine Art von A/B-Test, nutzt fortschrittliche Machine Learning-Algorithmen zur Identifizierung eines maßgeschneiderten Erlebnisses aus mehreren leistungsstarken, von Marketingexperten definierten Erlebnissen. Anhand des individuellen Kundenprofils und des Verhaltens früherer Besucher mit ähnlichen Profilen wird jedem Besucher das passendste Erlebnis bereitgestellt, um die Inhalte zu personalisieren und Konversionen zu fördern. |
| [**[!UICONTROL Multivarianz-Test]**](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | **[!UICONTROL Multivariate Testing]** (MVT) vergleicht Kombinationen von Angeboten in Elementen auf einer Seite, um festzustellen, welche Kombination für eine bestimmte Zielgruppe am besten funktioniert, und ermittelt, welches Element den größten Einfluss auf den Erfolg der Aktivität hat. |
| [**[!UICONTROL Erlebnis-Targeting]**](/help/main/c-activities/t-experience-target/experience-target.md) | Beim **[!UICONTROL Erlebnis-Targeting]** (XT) werden Inhalte für eine bestimmte Zielgruppe basierend auf einem Satz aus Regeln und Kriterien, die von den Werbungtreibenden definiert werden, bereitgestellt. |
| [**[!UICONTROL Automatisierte Personalisierung]**](/help/main/c-activities/t-automated-personalization/automated-personalization.md)<P>![Target Premium](/help/main/assets/premium.png) | **[!UICONTROL Automated Personalization]** (AP) kombiniert Angebote oder Nachrichten und ordnet den einzelnen Besuchern basierend auf ihrem individuellen Kundenprofil durch fortschrittliche Machine Learning-Algorithmen verschiedene Varianzen zu, um die Inhalte zu personalisieren und Konversionen zu fördern. |
| [**[!UICONTROL Recommendations]**](/help/main/c-recommendations/recommendations.md)<P>![Target Premium](/help/main/assets/premium.png) | Eine Empfehlung bestimmt, wie einem Website-Besucher ein Produkt vorgeschlagen wird, abhängig von den Aktivitäten dieses Besuchers auf der Website.<P>So können Sie zum Beispiel Personen, die einen Rucksack kaufen, dazu anregen, den Kauf von Wanderschuhen und -stöcken zu erwägen. Mithilfe des „Kunden, die diesen Artikel gekauft haben, haben auch folgende Artikel gekauft“-Algorithmus können Sie eine Empfehlung erstellen, die Artikel anzeigt, welche oft zusammen gekauft werden. Oder Sie möchten Besucher ermutigen, mehr Zeit auf Ihrer Medienseite zu verbringen, indem Sie dem Video, das sie gerade ansehen, ähnliche Videos empfehlen, indem Sie den Algorithmus „Personen, die sich dies angesehen haben“ verwenden.<P>**HINWEIS**: Sie können Empfehlungen auch in **[!UICONTROL A/B-Test]**-, **[!UICONTROL Automatische Zuordnung]**-, **[!UICONTROL Automatisches Targeting]**- und **[!UICONTROL Erlebnis-Targeting]** (XT)-Aktivitäten einbeziehen. Weitere Informationen finden Sie unter [Empfehlungen als Angebot](/help/main/c-recommendations/recommendations-as-an-offer.md). Diese Funktion erfordert, dass Sie über eine [Target Premium-Lizenz](/help/main/c-intro/intro.md#premium) verfügen. |

## Filter auf die Aktivitätenliste anwenden {#filters}

Greifen Sie auf Filter zu, indem Sie auf das Symbol **[!UICONTROL Filter anzeigen]** (![Symbol „Filter anzeigen“](/help/main/assets/icons/Filter.svg) ) oben in der Liste klicken.

![](assets/activities-2.png)

Im Menü können Sie Aktivitäten nach den folgenden Attributen filtern:

| Attribut | Details |
| --- | --- |
| **[!UICONTROL Typ]** | Filtern nach [Aktivitätstyp](#types). |
| **[!UICONTROL Status]** | Nach Aktivitätsstatus filtern. Die Werte sind **[!UICONTROL Live]**, **[!UICONTROL Geplant]**, **[!UICONTROL Inaktiv]**, **[!UICONTROL Beendet]** und **[!UICONTROL Archiviert]**. Definitionen finden Sie unter [Status](#section_DE8E2DB30D534962A931EF8BB48240F5) in der Listentabelle **[!UICONTROL Aktivitäten]**.<P>In dem Hinweis unter dieser Tabelle finden Sie weitere Informationen zu den veralteten Status **[!UICONTROL Als Entwurf speichern]** und **[!UICONTROL Synchronisieren]**. |
| **[!UICONTROL Berichterstellungs-Source]** | Nach Berichtsquelle filtern.<ul><li>[[!DNL Analytics]](/help/main/c-integrating-target-with-mac/a4t/a4t.md): Zeigt Aktivitäten an, die **[!UICONTROL Analytics for Target]** (A4T) als Berichtsquelle verwenden.</li><li>[[!DNL Target]](/help/main/c-reports/reports.md): Zeigt Aktivitäten an, die [!DNL Target] als Berichtsquelle verwenden.</li><li>[[!DNL Customer Journey Analytics]](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md): Zeigt Aktivitäten an, die [!DNL Adobe Customer Analytics] als Berichtsquelle verwenden.</li></ul> |
| **[!UICONTROL Experience Composer]** | Filtern Sie, nach dem Experience Composer während der Aktivitätserstellung verwendet wurde:<ul><li>[Visual](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md): Zeigt Aktivitäten an, die mit dem **[!UICONTROL Visual Experience Composer]** (VEC) erstellt wurden.</li><li>[Formularbasiert](/help/main/c-experiences/form-experience-composer.md): Zeigt Aktivitäten an, die mit dem **[!UICONTROL formularbasierten Experience Composer]** erstellt wurden.</li></ul> |
| **[!UICONTROL Metriktyp]** | Filtern Sie nach der [Erfolgsmetrik](/help/main/c-activities/r-success-metrics/success-metrics.md), die bei der Erstellung der Aktivität ausgewählt wurde.<ul><li>**[!UICONTROL Konversion]**</li><li>**[!UICONTROL Umsatz]**</li><li>**[!UICONTROL Interaktion]**</li><li>**[!UICONTROL Analytics-Metrik verwenden]**</li></ul> |
| **[!UICONTROL Entscheidungsmethode]** | Filtern Sie nach der in den einzelnen Aktivitäten verwendeten Entscheidungsmethode.<ul><li>[Server-seitig](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/on-device-decisioning/overview.html?lang=de): Zeigt Aktivitäten an, die Server-seitige Entscheidungsfindung verwenden.</li><li>[Client-seitig](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/on-device-decisioning/on-device-decisioning.html?lang=de): Zeigt Aktivitäten an, die Client-seitige Entscheidungsfindung verwenden.</li></ul> |
| **[!UICONTROL Aktivitäts-Source]** | Filtern Sie nach der Aktivitätsquelle, die zur Erstellung der einzelnen Aktivitäten verwendet wurde.<ul><li>[!DNL Adobe Target]</li><li>[[!DNL Adobe Target] API](https://experienceleague.adobe.com/docs/target-dev/developer/overview.html?lang=de)</li><li>[[!DNL Adobe Target] MCP-Server](/help/main/c-integrating-target-with-mac/mcp/target-mcp.md)</li><li>[[!DNL Adobe Experience Platform]](https://experienceleague.adobe.com/docs/experience-platform.html?lang=de)</li><li>[[!DNL Adobe Experience Manager]](https://experienceleague.adobe.com/docs/experience-manager-cloud-service.html?lang=de)</li><li>[[!DNL Adobe Mobile Services]](https://developer.adobe.com/client-sdks/home/)</li></ul> |
| **[!UICONTROL Eigenschaft]** | Filtern Sie nach der [Eigenschaft](/help/main/administrating-target/c-user-management/property-channel/property-channel.md), in der die Aktivität erstellt wurde. |


>[!NOTE]
>
>**Aktualisierung der Aktivitätsstatus in der aktualisierten Benutzeroberfläche**: Mit den neuesten Aktualisierungen der Benutzeroberfläche sind die Status **[!UICONTROL Als Entwurf speichern]** und **[!UICONTROL Synchronisieren]** nicht mehr verfügbar. Dies liegt daran, dass die gesamte Erstellung und Bearbeitung von Aktivitäten jetzt direkt im Backend-[!DNL Target]-Bereitstellungssystem mithilfe der GraphQL-Ebene erfolgt, was einen optimierten und effizienteren Prozess gewährleistet.
>
>Zuvor wurden Aktivitäten zunächst im Frontend [!DNL Target] gespeichert und dann mit dem Bereitstellungssystem des Backends [!DNL Target] synchronisiert, wofür diese Zwischenzustände erforderlich waren. Da dies nicht mehr der Fall ist, wurden diese Staaten entfernt.
>
>[!DNL Adobe] weiß, dass einige Kunden Interesse an der Funktion **[!UICONTROL Als Entwurf speichern]** gezeigt haben. Obwohl wir dieses Feedback schätzen, wird diese Funktion derzeit nicht unterstützt.

## Ausführen von Schnellaktionen {#quick-actions}

Klicken Sie neben jedem Aktivitätsnamen auf das Symbol **[!UICONTROL Mehr Aktionen]** ( Menü ![Mehr Aktionen](/help/main/assets/icons/MoreVertical.svg) ), um ein Menü zu öffnen, in dem Sie Schnellaktionen für eine Aktivität durchführen können.

![](assets/activities-3.png)

Die folgenden Aktionen sind verfügbar (abhängig von Ihren Berechtigungen und dem Aktivitätsstatus):

| Aktion | Beschreibung |
| --- | --- |
| **[!UICONTROL Bearbeiten]** | Aktivität ändern. Jede Aktivität kann bearbeitet werden, einschließlich Aktivitäten, die über die API [!DNL Adobe Target] oder den MCP-Server [!DNL Adobe Target] erstellt wurden. Nachdem eine von einer API erstellte Aktivität in der Benutzeroberfläche bearbeitet wurde, wird sie als in der Benutzeroberfläche geändert behandelt. Zuvor eingeschränkte Aktionen, einschließlich **[!UICONTROL Kopieren]** und **[!UICONTROL Löschen]**, werden vorbehaltlich Ihrer Berechtigungen und des Aktivitätsstatus verfügbar.<P>Weitere Informationen zu den verschiedenen Bearbeitungsmöglichkeiten für Aktivitäten finden Sie unter [Aktivität bearbeiten oder als Entwurf speichern](/help/main/c-activities/edit-activity.md). |
| **[!UICONTROL Deaktivieren]** | Eine laufende oder geplante Änderung anhalten. Eine deaktivierte Aktivität kann reaktiviert oder archiviert werden.<P>Wenn Sie eine Aktivität deaktivieren oder archivieren und später erneut aktivieren, gehören die Besucher, die vor der Deaktivierung oder Archivierung Teil der Aktivität waren, nach der erneuten Aktivierung weiterhin zur Aktivität. Konversionsmetriken, die in der Zeit zwischen den beiden Ereignissen aufgezeichnet wurden, werden dieser Aktivität nicht zugeordnet. |
| **[!UICONTROL Aktivieren]** | Startet eine inaktive oder eine zur Aktivierung bereite Aktivität. |
| **[!UICONTROL Archivieren]** | Die Aktivitätenliste an das Archiv senden. Standardmäßig werden archivierte Aktivitäten nicht mehr in der Liste **[!UICONTROL Aktivitäten]** angezeigt. Ändern Sie den Filter für die Liste **[!UICONTROL Aktivitäten]**, um archivierte Aktivitäten einzuschließen und anzuzeigen. Sie können eine archivierte Aktivität wieder aktivieren, um sie erneut zu verwenden.<P>Was passiert mit Besuchern und Konversionsmetriken, wenn Sie eine archivierte Aktivität erneut aktivieren, finden Sie weiter oben unter **[!UICONTROL Deaktivieren]**. |
| **[!UICONTROL Kopieren]** | Eine Aktivität kopieren. Jede Aktivität kann kopiert werden. Beim Kopieren einer Aktivität wird eine neue Aktivität mit dem gleichen Namen und dem Appendix „Copy“ erstellt. Beispielsweise wird ein Test mit der Bezeichnung „Browser Offers“ in „Browser Offers Copy“ umbenannt.<P>Visuelle Angebote werden mit der Aktivität kopiert. Sie können die Angebote in der Kopie sicher bearbeiten, ohne dass sich dies auf die ursprüngliche Aktivität auswirkt. Die einzige Ausnahme sind gespeicherte Angebote und Bilder im Inhalts-/Assets-Ordner. |
| **[!UICONTROL Löschen]** | Einen Entwurf oder eine Aktivität löschen.<P>**HINWEIS**: Gelöschte Aktivitäten können nicht wiederhergestellt werden. Verwenden Sie die Aktion **[!UICONTROL Archivieren]**, es sei denn, Sie sind sicher, dass Sie diese Aktivität nie wieder benötigen. Anschließend können Sie die Aktivität bei Bedarf reaktivieren. |

## Zu beachten {#considerations}

Beachten Sie folgende Details zur Liste **[!UICONTROL Aktivität]**:

* **[!UICONTROL Archivierte]** und **[!UICONTROL Beendete]** Aktivitäten werden nicht in der Liste **[!UICONTROL Aktivitäten]** angezeigt. Um diese Aktivitäten anzuzeigen, filtern Sie sie mithilfe des [Filtersymbols](#filters) ( ![Filtersymbol anzeigen](/help/main/assets/icons/Filter.svg) ) oben in der Liste.
* Wenn eine ursprünglich in [!DNL Target Classic] erstellte Aktivität deaktiviert oder gelöscht wird, wird sie aus [!DNL Target Standard/Premium] gelöscht. Gelöschte Aktivitäten, die ursprünglich in [!DNL Target Classic] erstellt wurden, werden nicht an den Ordner **[!UICONTROL Archiv]** in [!DNL Target Standard/Premium] gesendet. Die Funktion für archivierte Ordner gilt nur für in [!DNL Target Standard/Premium] erstellte Aktivitäten.
* Bei allen Aktivitätstypen außer **[!UICONTROL Automated Personalization]** (AP), **[!UICONTROL Automatische Zuordnung]** und **[!UICONTROL Automatisches Targeting]** haben Sie die Wahl, entweder [!DNL Target] oder [!DNL Adobe Analytics] als Datenquelle zu verwenden. **[!UICONTROL Automated Personalization]**, **[!UICONTROL Automatische Zuordnung]** und **[!UICONTROL Automatisches Targeting]** *Immer* verwenden [!DNL Target] Daten.
* Für mehrere Kanäle verfügbare Aktivitäten:

  * Web- und Mobilseiten
  * Mit dem Internet verbundene Bildschirme und Geräte, einschließlich Telefonzellen und Geldautomaten
  * E-Mail und andere Akquisekanäle oder Partnersites
  * Mobile Anwendungen
  * Weitere Möglichkeiten zur Bereitstellung getaggter Inhalte

## Einschränkungen {#section_049D4684403A4E07B998067EB8E9BE56}

Für jede Aktivität vom Typ [!DNL Target] gelten die folgenden Inhaltsbeschränkungen:

| Element | Grenze |
|--- |--- |
| Eindeutige Selektoren | &#x200B;300. Wenn ein Selektor in einem anderen Erlebnis wiederholt wird, wird er nur einmal gezählt. Wenn sie jedoch im selben Erlebnis wiederholt wird, wird sie erneut gezählt. |
| Angebote in jedem Erlebnis | 350 |
| Klick-Tracking-Selektoren in Metriken | 50 |
| Mboxes in Metriken | 50 |
| Zielgruppen und Orte | Die Anzahl der Kombinationen von Zielgruppen und Standorten (mbox) darf 50 nicht überschreiten. |

Die Aktivität kann nicht gespeichert werden, wenn Sie diese Beschränkungen überschreiten.

Wenn Sie die Anzahl dieser Elemente in Ihrer Aktivität erhöhen, wird auch die Zeit verlängert, die für die Synchronisierung der Aktivität in [!DNL Target] benötigt wird.

Weitere Einschränkungen von **[!UICONTROL Visual Experience Composer]** (VEC) finden Sie unter [Einschränkungen von Visual Experience Composer](/help/main/c-experiences/c-visual-experience-composer/experience-composer-best-practices.md#section_F33C2EA27F2E417AA036BC199DD6C721).

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-activities.md}}
