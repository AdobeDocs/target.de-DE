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
source-git-commit: b432211b33d700e8a06c8433734f465fd80481e2
workflow-type: tm+mt
source-wordcount: '1617'
ht-degree: 29%
---
# Kundenattribute

Informationen zur Verwendung von Unternehmens-Kundendaten aus CRM-Datenbanken (Customer Relationship Management) für das Content-Targeting in [!DNL Adobe Target] mithilfe von Kundenattributen im [!DNL Adobe Experience Cloud People]-Service.

Unternehmenskundendaten, die über mehrere Quellen erfasst und in CRM-Datenbanken gespeichert werden, können in [!DNL Target] verwendet werden, um Kunden strategisch die relevantesten Inhalte bereitzustellen, wobei der Schwerpunkt auf die wiederkehrenden Kunden gelegt wird. Zielgruppen und Kundenattribute im [!DNL People]-Service (früher Profile und Zielgruppen) führen die Datenerfassung und -analyse mit Tests und Optimierung zusammen, sodass Daten und Einblicke umsetzbar sind.

## Übersicht über Kundenattribute {#section_B4099971FA4B48598294C56EAE86B45A}

[Kundenattribute](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/attributes.html?lang=de) im [!DNL People]-Service sind Teil von [!DNL Adobe Experience Cloud] und bieten Unternehmen ein Tool, um ihre Kundendaten an die [!DNL Experience Cloud]-Plattform zu übertragen.

In [!DNL Experience Cloud] integrierte Daten sind für alle [!DNL Experience Cloud]-Workflows verfügbar. [!DNL Target] verwendet diese Daten für die Zielgruppenbestimmung der wiederkehrenden Kundinnen und Kunden basierend auf Attributen. [!DNL Adobe Analytics] verwendet diese Attribute, und sie können für die Analyse und Segmentierung herangezogen werden.

![CRS-Beispiel](/help/main/c-target/c-visitor-profile/assets/crs.png)

Beachten Sie die folgenden Informationen bei der Arbeit mit Kundenattributen und [!DNL Target]:

* Es gibt einige Voraussetzungen, die Sie erfüllen müssen, bevor Sie die Funktion [!UICONTROL Kundenattribute] im [!DNL People]-Service verwenden können. Weitere Informationen finden Sie unter „Voraussetzungen für das Hochladen von Kundenattributen“ in [Kundenattribute](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/attributes.html?lang=de#section_BD38693AFBF34926BA28E964963B4EA0) im Handbuch für die *Experience Cloud-Benutzeroberfläche und -Administration*.
* Beachten Sie die Einschränkungen beim Hochladen von Dateien, die in [Datendateien und Quellen von Kundenattributen](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/crs-data-file.html?lang=de) im Handbuch *Benutzeroberfläche und Administration von Experience Cloud* dokumentiert sind. Als Best Practice gilt:

  * Laden Sie einzelne große Dateien hoch (innerhalb der [Grenzen &#x200B;](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/crs-data-file.html?lang=de)). Einzelne große Dateien werden gegenüber mehreren kleineren Dateien bevorzugt.
  * Wenn Sie den Upload in mehrere Dateien aufteilen müssen, stellen Sie sicher, dass die Dateien vollständig verarbeitet sind, bevor Sie neue Dateien senden. Stellen Sie sicher, dass jede Datei in einem Batch vollständig verarbeitet ist, bevor Sie die nächste Datei im Batch übermitteln.

* [!DNL Adobe] garantiert nicht, dass 100 % der Kundenattributdaten (Besucherprofil) aus CRM-Datenbanken in die [!DNL Experience Cloud] integriert werden und somit für die Targeting-Verwendung in [!DNL Target] verfügbar sind. Beim aktuellen Design besteht die Möglichkeit, dass ein kleiner Prozentsatz der Daten (bis zu 0,1 % bei großen Produktionschargen) nicht für das Targeting erfasst wird.
* Die Lebensdauer der aus [!DNL Experience Cloud] in [!DNL Target] importierten Kundenattributdaten hängt von der Lebensdauer des Besucherprofils ab, die standardmäßig 14 Tage beträgt. Weitere Informationen finden Sie unter [Lebensdauer des Besucherprofils](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md#concept_D9F21B416F1F49159F03036BA2DD54FD).
* Wenn die `vst.*`-Parameter das einzige sind, das den Besucher identifiziert, wird das vorhandene „authentifizierte“ Profil nicht abgerufen, solange `authState` NICHT AUTHENTIFIZIERT ist (0). Das Profil kommt nur ins Spiel, wenn `authState` in AUTHENTIFIZIERT (1) geändert wird.

  Wenn beispielsweise der Parameter `vst.myDataSource.id` zur Identifizierung des Besuchers verwendet wird (wobei `myDataSource` der Datenquellenalias ist) und es keine MCID oder Drittanbieter-ID gibt, ruft der Parameter `vst.myDataSource.authState=0` nicht das Profil ab, das möglicherweise durch einen Kundenattribut-Import erstellt wurde. Wenn das gewünschte Verhalten darin besteht, das authentifizierte Profil abzurufen, muss `vst.myDataSource.authState` den Wert 1 (AUTHENTICATED) haben.

* Folgende Zeichen können nicht gesendet werden `mbox3rdPartyID`: Plus-Zeichen (+) und Schrägstrich (/).

## Zugreifen auf Kundenattribute im Personen-Service

1. Klicken Sie in [!DNL Experience Cloud] auf das Menüsymbol ( ![Menüsymbol](/help/main/c-target/c-visitor-profile/assets/menu-icon.png) ) und dann auf **[!UICONTROL Personen]**.

   ![Personen](/help/main/c-target/c-visitor-profile/assets/people.png)

1. Klicken Sie auf **[!UICONTROL Kundenattribute]**.

   Registerkarte ![Kundenattribute](/help/main/c-target/c-visitor-profile/assets/customer-attributes-tab.png)

## Arbeitsablauf für Kundenattribute für [!DNL Target] {#section_00DAE94DA9BA41398B6FD170BC7D38A3}

Führen Sie die folgenden Schritte aus, um CRM-Daten in [!DNL Target] zu verwenden, wie unten dargestellt:

![CRM-Workflow](/help/main/c-target/c-visitor-profile/assets/crm_workflow.png)

Detaillierte Anweisungen zum Ausführen der folgenden Aufgaben finden Sie unter [Erstellen einer Kundenattributquelle und Hochladen der Datendatei](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/t-crs-usecase.html?lang=de) im Handbuch zur *Experience Cloud-Oberfläche und -Administration*.

1. Erstellen Sie eine Datendatei

   Exportieren Sie Kundendaten aus Ihrem CRM in das CSV-Format, um eine CSV-Datei zu erstellen. Alternativ kann eine ZIP- oder GZIP-Datei für den Upload erstellt werden. Stellen Sie sicher, dass die erste Zeile der CSV-Datei die Kopfzeile ist und alle Zeilen (Kundendaten) die gleiche Anzahl von Einträgen aufweisen.

   Die folgende Abbildung zeigt eine Beispiel-Kundendatendatei für ein Unternehmen:

   ![CRS-Beispiel](/help/main/c-target/c-visitor-profile/assets/CRS_sample.png)

   Die folgende Abbildung zeigt ein Beispiel für eine CSV-Datei für Unternehmenskunden:

   ![CSV-Beispiel](/help/main/c-target/c-visitor-profile/assets/CRS_CSV_sample.png)

1. Erstellen der Attributquelle und Hochladen der Datendatei.

   Geben Sie einen Namen und eine Beschreibung der Datenquelle und die Alias-ID an. Die Alias-ID ist eine eindeutige ID, die im Kundenattributcode in `VisitorAPI.js` verwendet werden soll.

   >[!IMPORTANT]
   >
   >Der Name der Datenquelle und der Attributname dürfen keinen Punkt enthalten.

   Ihre Datendatei muss den Anforderungen zum Hochladen von Dateien entsprechen und darf 100 MB nicht überschreiten. Wenn Ihre Datei zu groß ist oder Sie Daten haben, die regelmäßig hochgeladen werden müssen, können Sie stattdessen Ihre Dateien per FTP hochladen.

   * **HTTPS:** Sie können die CSV-Datendatei per Drag-and-Drop verschieben oder auf **[!UICONTROL Durchsuchen]** klicken, um sie aus Ihrem Dateisystem hochzuladen.
   * **FTP:** Klicken Sie auf den FTP-Link, um [die Datei über FTP hochzuladen](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/t-upload-attributes-ftp.html?lang=de). Der erste Schritt besteht darin, ein Kennwort für den von Adobe bereitgestellten FTP-Server anzugeben. Geben Sie das Kennwort an und klicken Sie dann auf **[!UICONTROL Fertig]**.

   Übertragen Sie nun Ihre CSV-/ZIP-/GZIP-Datei auf den FTP-Server. Nachdem diese Dateiübertragung erfolgreich abgeschlossen wurde, erstellen Sie eine Datei mit demselben Namen und der Erweiterung `.fin`. Übertragen Sie diese leere Datei auf den Server. Dies gibt das Ende der Übertragung an und [!DNL Experience Cloud] beginnt mit der Verarbeitung der Datendatei.

1. Prüfen Sie das Schema.

   Der Prüfungsprozess ermöglicht die Zuordnung von Anzeigenamen und Beschreibungen zu den hochgeladenen Attributen (Zeichenfolgen, Ganzzahlen, Zahlen usw.). Ordnen Sie die einzelnen Attribute dem jeweils korrekten Datentyp und Anzeigenamen und der korrekten Beschreibung zu.

   Klicken Sie auf **[!UICONTROL Speichern]**, nachdem die Schemavalidierung abgeschlossen ist. Die Zeit für den Datei-Upload variiert je nach Größe.

   ![Schema validieren](/help/main/c-target/c-visitor-profile/assets/SchemaValidate.png)

   ![Schema hochladen](/help/main/c-target/c-visitor-profile/assets/upload1.png)

1. Konfigurieren Sie Abonnements und aktivieren Sie die Attributquelle

   Klicken Sie auf **[!UICONTROL Abonnement hinzufügen]** und wählen Sie dann die Lösung zum Abonnieren dieser Attribute aus. [Abonnements konfigurieren](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/subscription.html?lang=de) richtet den Datenfluss zwischen den [!DNL Experience Cloud] und den Lösungen ein. Durch die Aktivierung der Attributquelle können die Daten an die abonnierten Lösungen übertragen werden. Die von Ihnen hochgeladenen Kundeneinträge werden mit den von Ihrer Website oder Anwendung eingehenden ID-Signalen abgeglichen.

   ![Lösung konfigurieren](/help/main/c-target/c-visitor-profile/assets/solution.png)

   ![Aktivieren](/help/main/c-target/c-visitor-profile/assets/activate.png)

   Beachten Sie beim Ausführen dieses Schritts die folgenden Einschränkungen:

   * Die maximale Dateigröße pro Upload mithilfe der HTTP-Methode beträgt 100 MB.
   * Die maximale Dateigröße pro Upload mithilfe der FTP-Methode beträgt 4 GB.
   * Die Anzahl der zum Abonnieren zulässigen Attribute: 5 für [!DNL Target Standard] und 200 für [!DNL Target Premium].

## Kundenattribute in [!DNL Target] verwenden {#section_107E3A0F0EC7478E82E6DBD17B30B756}

Sie können Kundenattribute in [!DNL Target] wie folgt verwenden:

### Zielgruppen erstellen

In [!DNL Target] können Sie beim Erstellen einer Zielgruppe im Abschnitt [!UICONTROL Besucherprofil] ein Kundenattribut auswählen. Alle Kundenattribute haben das Präfix &lt; data_source_name > in der Liste. Sie können die Attribute beim Aufbau von Zielgruppen beliebig mit anderen Datenattributen kombinieren.

![Zielgruppe](/help/main/c-target/c-visitor-profile/assets/TargetAudience.png)

### Erstellen von Profilskripten mit Token

Kundenattribute können in Profilskripten mithilfe des Formats `crs.get('<Datasource Name>.<Attribute name>')` referenziert werden.

Dieses Profilskript kann direkt in Angeboten verwendet werden, um Attribute bereitzustellen, die zum aktuellen Besucher gehören.

### Verwenden Sie mbox3rdPartyID in Ihrer Website für eine erfolgreiche Implementierung und Verwendung

Übergeben Sie `mbox3rdPartyId` als Parameter an die globale Mbox innerhalb der Methode `targetPageParams()`. Für den Wert `mbox3rdPartyId` sollte die Kunden-ID festgelegt werden, die in der CSV-Datendatei vorhanden war.

```javascript
<script type="text/javascript">
            function targetPageParams() {
               return 'mbox3rdPartyId=2000578';
            }
</script>
```

### Verwenden des Experience Cloud ID-Service

Wenn Sie den Experience Cloud ID-Service verwenden, müssen Sie eine Kunden-ID und einen Authentifizierungsstatus festlegen, um Kundenattribute beim Targeting zu verwenden. Weitere Informationen finden Sie unter [Kunden-IDs und Authentifizierungsstatus](https://experienceleague.adobe.com/docs/id-service/using/reference/authenticated-state.html?lang=de) im Handbuch *Experience Cloud ID Service*.

Weitere Informationen zur Verwendung von Kundenattributen in [!DNL Target] finden Sie in den folgenden Ressourcen:

* [Erstellen und Hochladen von Kundenattributdaten](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/t-crs-usecase.html?lang=de) im Handbuch zur *Experience Cloud-Oberfläche und -Administration*

## Häufig auftretende Probleme von Kunden {#section_BE0F70E563F64294B17087DE2BC1E74C}

Beim Arbeiten mit Kundenattributen und [!DNL Target] können folgende Probleme auftreten.

>[!NOTE]
>
>Die Probleme 1 und 2 verursachen etwa 60 % der Probleme in diesem Bereich. Problem 3 verursacht etwa 30 % der Probleme. Problem 4 verursacht etwa 5 % der Probleme. Die restlichen 5 % werden durch verschiedene andere Ursachen hervorgerufen.

### Problem 1: Kundenattribute werden entfernt, da das Profil zu groß ist

Es gibt zwar keine Zeichenbeschränkung für ein bestimmtes Feld im Profil des Benutzers, wenn das Profil jedoch umfangreicher als 64 K ist, wird es durch Entfernen der ältesten Attribute so lange abgeschnitten, bis das Profil wieder kleiner als 64 K ist.

### Problem 2: Attribute werden in [!DNL Target] nicht in der Zielgruppenbibliothek aufgelistet, auch nicht nach mehreren Tagen

Dies ist normalerweise ein Pipeline-Verbindungsproblem. Bitten Sie zur Lösung das Kundenattribute-Team, den Feed erneut zu veröffentlichen.

### Problem 3: Versand funktioniert nicht basierend auf dem Attribut

Das Profil wurde in Edge noch nicht aktualisiert. Bitten Sie zur Lösung das Kundenattribute-Team, den Feed erneut zu veröffentlichen.

### Problem 4: Implementierungsprobleme

Beachten Sie die folgenden Implementierungsprobleme:

* Die Besucher-ID wurde nicht korrekt übergeben. Die ID wurde in `mboxMCGVID` anstelle von `setCustomerId` übergeben.
* Die Besucher-ID wurde korrekt übergeben, aber der Status der AUTHENTIFIZIERUNG wurde nicht auf „Authentifiziert“ festgelegt.
* `mbox3rdPartyId` wurde nicht korrekt weitergeleitet.

### Problem 5: `mboxUpdate` nicht ordnungsgemäß ausgeführt

`mboxUpdate` wurde mit `mbox3rdPartyId` nicht ordnungsgemäß ausgeführt.

### Problem 6: Kundenattribute werden nicht in [!DNL Target] importiert

Wenn Sie in Target keine Kundenattributdaten finden können, stellen Sie sicher, dass der Import innerhalb der letzten *x* Tage erfolgte, wobei *x* der Wert für die Lebensdauer des Besucherprofils in Target [ist](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md) (standardmäßig 14 Tage).

## Schulungsvideo: Hochladen von Offline-Daten mit Kundenattributen ![Tutorial-Badge](/help/main/assets/tutorial.png) {#section_9A4E0FA0D0934D06BD8D5BFA673E9BD8}

In diesem Video erfahren Sie, wie Sie Offline-CRM-, Helpdesk-, Point-of-Sale- und andere Marketing-Daten in den Service [!DNL Experience Cloud People] importieren und mit Besuchern unter Verwendung ihrer bekannten IDs verknüpfen.

>[!VIDEO](https://video.tv.adobe.com/v/17802t1/)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-working-with-customer-attributes.md}}
