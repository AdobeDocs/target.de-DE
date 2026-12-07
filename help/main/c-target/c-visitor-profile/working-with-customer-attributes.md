---
keywords: Customer Relationship Management;Kundeneintragsdienst;crs;crm;mbox3rdPartyID;Kundenattribute;Targeting;CSV;crm;Adobe Experience Cloud People
description: Erfahren Sie, wie Sie Enterprise-Kundendaten aus einer CRM-Datenbank (Customer Relationship Management) für das Content-Targeting in [!DNL Adobe Target] verwenden.
title: Was sind Kundenattribute und wie verwende ich sie?
feature: Audiences
role: User, Admin, Developer
level: Intermediate, Experienced
exl-id: 4a36230a-ae86-42a2-b6fe-60e7ab45e1a8
TQID: https://experienceleague.adobe.com/Ahg5FSw4ugzcnpccVs6s5r5JMe37Oet4lEbC8CS21u4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1531'
ht-degree: 14%
---
# Kundenattribute {#customer-attributes}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Enterprise-Kundendaten aus einer CRM-Datenbank (Customer Relationship Management) für das Content-Targeting in [!DNL Adobe Target] verwenden und wie Sie die häufigsten Probleme lösen können.

>[!ENDSHADEBOX]

Unternehmens-Kundendaten aus CRM-Datenbanken (Customer Relationship Management) können für das Content-Targeting in [!DNL Adobe Target] verwendet werden, indem der Kundenattribut-Service verwendet wird.

Unternehmenskundendaten, die über mehrere Quellen erfasst und in CRM-Datenbanken gespeichert werden, können in [!DNL Target] verwendet werden, um Kunden strategisch die relevantesten Inhalte bereitzustellen, wobei der Schwerpunkt auf die wiederkehrenden Kunden gelegt wird. Zielgruppen und Kundenattribute führen Datenerfassung und -analyse mit Tests und Optimierung zusammen, sodass Daten und Erkenntnisse umsetzbar sind.

## So funktionieren Kundenattribute {#overview}

Der Service [Kundenattribute](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/attributes.html?lang=de) ist Teil von [!DNL Adobe Experience Cloud] und bietet Unternehmen ein Tool zum Übertragen ihrer Kundendaten auf die [!DNL Experience Cloud]-Plattform.

In [!DNL Experience Cloud] integrierte Daten sind für alle [!DNL Experience Cloud]-Workflows verfügbar. [!DNL Target] verwendet diese Daten für die Zielgruppenbestimmung wiederkehrender Kunden anhand von Attributen. [!DNL Adobe Analytics] nutzt diese Attribute und kann für Analysen und Segmentierungen verwendet werden.

![CRS-Beispiel](/help/main/c-target/c-visitor-profile/assets/crs.png)

## Bevor Sie beginnen {#before-you-begin}

Beachten Sie beim Arbeiten mit Kundenattributen und [!DNL Target] die folgenden Informationen.

### Voraussetzungen und Uploads {#prerequisites-uploads}

* Einige Voraussetzungen müssen erfüllt sein, bevor der **[!UICONTROL Service Kundenattribute]** verwendet werden kann. Weitere Informationen finden Sie unter [Kundenattribute](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/attributes.html?lang=de#section_BD38693AFBF34926BA28E964963B4EA0).
* Beachten Sie die Einschränkungen beim Hochladen von Dateien, die in [Datendateien und Quellen für Kundenattribute](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/crs-data-file.html?lang=de) dokumentiert sind. Als Best Practice gilt:

  * Laden Sie einzelne große Dateien hoch (innerhalb der [Grenzen &#x200B;](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/crs-data-file.html?lang=de)). Einzelne große Dateien werden gegenüber mehreren kleineren Dateien bevorzugt.
  * Wenn der Upload in mehrere Dateien aufgeteilt werden muss, stellen Sie sicher, dass jede Datei in einem Batch vollständig verarbeitet ist, bevor Sie die nächste Datei im Batch übermitteln.

### Datenverfügbarkeit {#data-availability}

* [!DNL Adobe] garantiert nicht, dass 100 % der Kundenattributdaten (Besucherprofil) aus CRM-Datenbanken in die [!DNL Experience Cloud] integriert werden und somit für die Targeting-Verwendung in [!DNL Target] verfügbar sind. Beim aktuellen Design besteht die Möglichkeit, dass ein kleiner Prozentsatz der Daten (bis zu 0,1 % bei großen Produktionschargen) nicht für das Targeting erfasst wird.
* Die Lebensdauer der aus [!DNL Experience Cloud] in [!DNL Target] importierten Kundenattributdaten hängt von der Lebensdauer des Besucherprofils ab, die standardmäßig 14 Tage beträgt. Weitere Informationen finden Sie unter [Lebensdauer des Besucherprofils](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md#visitor-profile-lifetime).

### Besucheridentifizierung {#visitor-identification}

* Wenn die `vst.*`-Parameter das einzige sind, das den Besucher identifiziert, wird das vorhandene „authentifizierte“ Profil nicht abgerufen, solange `authState` NICHT AUTHENTIFIZIERT ist (0). Das Profil kommt nur ins Spiel, wenn `authState` in AUTHENTIFIZIERT (1) geändert wird.

  Wenn beispielsweise der Parameter `vst.myDataSource.id` zur Identifizierung des Besuchers verwendet wird (wobei `myDataSource` der Datenquellenalias ist) und es keine MCID oder Drittanbieter-ID gibt, ruft der Parameter `vst.myDataSource.authState=0` nicht das Profil ab, das möglicherweise durch einen Kundenattribut-Import erstellt wurde. Wenn das gewünschte Verhalten darin besteht, das authentifizierte Profil abzurufen, muss `vst.myDataSource.authState` den Wert 1 (AUTHENTICATED) haben.

* Die folgenden Zeichen können nicht in `mbox3rdPartyID` gesendet werden: Pluszeichen (+) und Schrägstrich (/).

## CRM-Daten in [!DNL Target] verwenden {#use-crm-data}

Verwenden Sie CRM-Daten in [!DNL Target], indem Sie eine Kundendatendatei in den [!DNL Customer Attributes]-Service hochladen und [!DNL Target] für die Attribute abonnieren.

Führen Sie die folgenden Schritte aus, um CRM-Daten in [!DNL Target] zu verwenden, wie unten dargestellt:

![CRM-Workflow](/help/main/c-target/c-visitor-profile/assets/crm_workflow.png)

Detaillierte Anweisungen zum Ausführen der folgenden Aufgaben finden Sie unter [Erstellen einer Kundenattributquelle und Hochladen der Datendatei](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/t-crs-usecase.html?lang=de).

1. Klicken Sie in [!DNL Experience Cloud] auf das Menüsymbol ( ![Menüsymbol](/help/main/c-target/c-visitor-profile/assets/menu-icon.png) ) und dann auf **[!UICONTROL Kundenattribute]**.

   ![Personen](/help/main/c-target/c-visitor-profile/assets/people.png)

1. Erstellen Sie eine Datendatei

   Exportieren Sie Kundendaten aus dem CRM in das CSV-Format, um eine CSV-Datei zu erstellen. Alternativ kann eine ZIP- oder GZIP-Datei für den Upload erstellt werden. Stellen Sie sicher, dass die erste Zeile der CSV-Datei die Kopfzeile ist und alle Zeilen (Kundendaten) die gleiche Anzahl von Einträgen aufweisen.

   Die folgende Abbildung zeigt eine Beispiel-Kundendatendatei für ein Unternehmen:

   ![CRS-Beispiel](/help/main/c-target/c-visitor-profile/assets/CRS_sample.png)

   Die folgende Abbildung zeigt ein Beispiel für eine CSV-Datei für Unternehmenskunden:

   ![CSV-Beispiel](/help/main/c-target/c-visitor-profile/assets/CRS_CSV_sample.png)

1. Erstellen der Attributquelle und Hochladen der Datendatei.

   Geben Sie einen Namen und eine Beschreibung der Datenquelle sowie die Alias-ID an. Die Alias-ID ist eine eindeutige ID, die im Kundenattributcode in `VisitorAPI.js` verwendet werden soll.

   >[!IMPORTANT]
   >
   >Der Name der Datenquelle und der Attributname dürfen keinen Punkt enthalten.

   Die Datendatei muss den Anforderungen für den Datei-Upload entsprechen und darf 100 MB nicht überschreiten. Wenn die Datei zu groß ist oder Daten wiederholt hochgeladen werden müssen, können die Dateien stattdessen über FTP hochgeladen werden.

   * **HTTPS:** Ziehen Sie die CSV-Datendatei per Drag-and-Drop oder klicken Sie auf **[!UICONTROL Durchsuchen]**, um sie aus dem Dateisystem hochzuladen.
   * **FTP:** Klicken Sie auf den FTP-Link, um [die Datei über FTP hochzuladen](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/t-upload-attributes-ftp.html?lang=de). Geben Sie zunächst ein Passwort für den von Adobe bereitgestellten FTP-Server an. Geben Sie das Kennwort an und klicken Sie dann auf **[!UICONTROL Fertig]**.

   Übertragen Sie dann die CSV-, ZIP- oder GZIP-Datei auf den FTP-Server. Nachdem diese Dateiübertragung erfolgreich abgeschlossen wurde, erstellen Sie eine Datei mit demselben Namen und der Erweiterung `.fin`. Übertragen Sie diese leere Datei auf den Server. Dies gibt das Ende der Übertragung an, und [!DNL Experience Cloud] beginnt mit der Verarbeitung der Datendatei.

1. Prüfen Sie das Schema.

   Der Validierungsprozess ermöglicht die Zuordnung von Anzeigenamen und Beschreibungen zu hochgeladenen Attributen (Zeichenfolgen, Ganzzahlen, Zahlen usw.). Ordnen Sie jedes Attribut dem richtigen Datentyp, Anzeigenamen und der richtigen Beschreibung zu.

   Klicken Sie auf **[!UICONTROL Speichern]**, nachdem die Schemavalidierung abgeschlossen ist. Die Zeit für den Datei-Upload variiert je nach Größe.

   ![Schema validieren](/help/main/c-target/c-visitor-profile/assets/SchemaValidate.png)

1. Konfigurieren Sie Abonnements und aktivieren Sie die Attributquelle.

   Klicken Sie auf **[!UICONTROL Abonnement hinzufügen]** und wählen Sie dann die Lösung zum Abonnieren dieser Attribute aus. [Abonnements konfigurieren](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/subscription.html?lang=de) richtet den Datenfluss zwischen den [!DNL Experience Cloud] und den Lösungen ein. Durch die Aktivierung der Attributquelle können die Daten an die abonnierten Lösungen übertragen werden. Die hochgeladenen Kundendatensätze werden mit eingehenden ID-Signalen von der Website oder Anwendung abgeglichen. Die für diesen Schritt geltenden Beschränkungen finden Sie unter [Beschränkungen](#limits).

### Beschränkungen {#limits}

Beachten Sie die folgenden Einschränkungen beim Hochladen von Datendateien und beim Abonnieren von Attributen:

| Grenze | Wert |
| --- | --- |
| Maximale Dateigröße pro Upload über HTTP | 100 MB |
| Maximale Dateigröße pro Upload über FTP | 4 GB |
| Anzahl der zum Abonnieren zulässigen Attribute | 5 für [!DNL Target Standard] und 200 für [!DNL Target Premium] |

## Kundenattribute in [!DNL Target] verwenden {#use-in-target}

Kundenattribute können in [!DNL Target] auf folgende Weise verwendet werden.

### Zielgruppen erstellen {#targeting-audiences}

Wählen Sie in [!DNL Target] beim Erstellen einer Zielgruppe im Abschnitt **[!UICONTROL Besucherprofil]** ein Kundenattribut aus. Alle Kundenattribute haben das Präfix &lt; data_source_name > in der Liste. Sie können die Attribute beim Aufbau von Zielgruppen beliebig mit anderen Datenattributen kombinieren.

![Zielgruppe](/help/main/c-target/c-visitor-profile/assets/TargetAudience.png)

### Erstellen von Profilskripten mit Token {#profile-scripts}

Kundenattribute können in Profilskripten im Format `crs.get('<Datasource Name>.<Attribute name>')` referenziert werden.

Dieses Profilskript kann direkt in Angeboten verwendet werden, um Attribute bereitzustellen, die zum aktuellen Besucher gehören.

### Verwenden von mbox3rdPartyID auf der Website {#mbox3rdpartyid}

Für eine erfolgreiche Implementierung übergeben Sie `mbox3rdPartyId` als Parameter an die globale Mbox innerhalb der Methode `targetPageParams()`. Für den Wert `mbox3rdPartyId` sollte die Kunden-ID festgelegt werden, die in der CSV-Datendatei vorhanden war.

```javascript
<script type="text/javascript">
            function targetPageParams() {
               return 'mbox3rdPartyId=2000578';
            }
</script>
```

### Verwenden des Experience Cloud ID-Service {#experience-cloud-id}

Wenn der Experience Cloud ID-Service verwendet wird, müssen eine Kunden-ID und ein Authentifizierungsstatus festgelegt werden, um Kundenattribute beim Targeting zu verwenden. Weitere Informationen finden Sie unter [Kunden-IDs und Authentifizierungsstatus](https://experienceleague.adobe.com/docs/id-service/using/reference/authenticated-state.html?lang=de).

Weitere Informationen zur Verwendung von Kundenattributen in [!DNL Target] finden Sie unter [Erstellen und Hochladen von Kundenattributdaten](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/t-crs-usecase.html?lang=de).

## Häufig auftretende Probleme {#issues}

Beim Arbeiten mit Kundenattributen und [!DNL Target] können die folgenden Probleme auftreten.

| Fehler | Details |
| --- | --- |
| Kundenattribute werden entfernt, weil das Profil zu groß ist | Für ein bestimmtes Feld im Profil des Benutzers gibt es keine Zeichenbeschränkung. Wenn das Profil jedoch größer als 64 K wird, wird es durch Entfernen der ältesten Attribute gekürzt, bis das Profil wieder unter 64 K ist. |
| Attribute werden in [!DNL Target] nicht in der Zielgruppenbibliothek aufgelistet, auch nicht nach mehreren Tagen | Dies ist normalerweise ein Pipeline-Verbindungsproblem. Bitten Sie zur Lösung das Team Kundenattribute, den Feed erneut zu veröffentlichen. |
| Auf dem Attribut basierende Bereitstellung funktioniert nicht | Das Profil wurde in Edge noch nicht aktualisiert. Bitten Sie zur Lösung das Team Kundenattribute, den Feed erneut zu veröffentlichen. |
| Implementierungsprobleme | Die Besucher-ID wurde nicht korrekt übergeben (die ID wurde in `mboxMCGVID` statt in `setCustomerId` übergeben) oder die Besucher-ID wurde korrekt übergeben, aber der Authentifizierungsstatus wurde nicht auf „Authentifiziert“ gesetzt oder `mbox3rdPartyId` wurde nicht korrekt übergeben. |
| `mboxUpdate` nicht ordnungsgemäß ausgeführt | `mboxUpdate` wurde mit `mbox3rdPartyId` nicht ordnungsgemäß ausgeführt. |
| Kundenattribute werden nicht in [!DNL Target] importiert | Wenn Kundenattributdaten in [!DNL Target] nicht gefunden werden können, stellen Sie sicher, dass der Import innerhalb der letzten *x* Tage erfolgte, wobei *x* der Wert für die [!DNL Target] [Lebensdauer des Besucherprofils](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md) ist (standardmäßig 14 Tage). |

## Schulungsvideo {#training-video}

+++ Hochladen von Offline-Daten mithilfe von Kundenattributen

In diesem Video wird gezeigt, wie Sie Offline-CRM-, Helpdesk-, Point-of-Sale- und andere Marketing-Daten in den [!DNL Customer Attributes]-Service importieren und sie mit Besuchern mithilfe ihrer bekannten IDs verknüpfen.

>[!VIDEO](https://video.tv.adobe.com/v/17802t1/)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-working-with-customer-attributes.md}}
