---
keywords: Target; Berichte; Berichtseinstellungen; Voreinstellung; Target-Vorgabe; Metrik; Zielgruppe; Datumsbereich; Einstellungen; Download; Tabellenansicht; Graphansicht; durchschnittliche Steigerung; Steigerung; Steigerungsgrenzen; Konfidenzintervall; Konfidenz; Ortseinfluss; laufender Durchschnitt; Zählmethodik
description: Erfahren Sie, wie Sie Berichteinstellungen in Adobe Target konfigurieren, einschließlich Metriken, Zielgruppen, Datumsbereiche und mehr.
title: Wie konfiguriere ich Berichteinstellungen?
feature: Reports
role: User
level: Beginner, Intermediate
exl-id: 337579d1-c678-43b6-9e80-b5abe159c2d3
TQID: 'https://experienceleague.adobe.com/Nz7EFST7BeVE2FqfFkbWnp-hRJug7HPlOodak73H-Uo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1932'
ht-degree: 15%
---
# Erste Schritte mit Berichtseinstellungen {#report-settings}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Berichtvorgaben speichern, die Metrik, die Audience und den Datumsbereich eines Berichts auswählen und die Einstellungen, die Tabellenansicht und die Diagrammansichtsoptionen verwenden.

>[!ENDSHADEBOX]

Berichteinstellungen bestimmen die Elemente, die in einem Bericht in [!DNL Adobe Target] angezeigt werden, z. B. die Metrik, die Zielgruppe, den Datumsbereich, die Zählmethodik und die Ansicht. Berichtseinstellungen können zur späteren Verwendung als Voreinstellungen gespeichert werden.

So zeigen Sie einen Bericht an:

1. Klicken Sie auf **[!UICONTROL Aktivitäten]** und anschließend in der Liste auf die gewünschte Aktivität.

1. Klicken Sie auf die Registerkarte **[!UICONTROL Berichte]**.

   ![Benutzeroberfläche für den Bericht](/help/main/c-reports/c-report-settings/assets/report-ui-refresh.png)

## Zielvorgabe {#section_51F67341465045BEB4F1A2FB638A8EB1}

Nachdem Sie den Bericht einer einzelnen Aktivität wie gewünscht konfiguriert haben (Metriken, Datumsbereiche, Zielgruppen, erweiterte Einstellungen usw.), können Sie bis zu zehn verschiedene Voreinstellungen davon speichern. Alle [!DNL Target] Benutzer können die Vorgaben anzeigen, bearbeiten und löschen, unabhängig davon, wer sie erstellt hat.

Sie können die Konfiguration auch als Standardvorgabe (Favorit) speichern. Diese Ansicht wird immer dann angezeigt, wenn Sie den Bericht dieser Aktivität anzeigen.

### Voreinstellungen erstellen und verwalten

1. Konfigurieren Sie den Bericht der Aktivität nach Bedarf.

   Die verfügbaren Einstellungen werden in den folgenden Abschnitten beschrieben.

1. Klicken Sie neben **[!UICONTROL Zielvorgabe]** auf das Symbol **[!UICONTROL Weitere Optionen]** (![Symbol für weitere Optionen](/help/main/assets/icons/MoreSmallListVert.svg) ) und dann auf **[!UICONTROL Als neu speichern]**.

   Das Dialogfeld **[!UICONTROL Voreinstellung erstellen]** wird angezeigt.

   ![Dialogfeld für neue Voreinstellung](/help/main/c-reports/c-report-settings/assets/report_preset_dialog-new.png)

1. Fügen Sie einen **[!UICONTROL Vorgabenamen]** hinzu und überprüfen Sie die Informationen im Abschnitt **[!UICONTROL Filter]**, um sicherzustellen, dass der Bericht wie gewünscht konfiguriert ist.

1. (Bedingt) Um diese Vorgabe zu Ihrer standardmäßigen Berichtsansicht zu machen, schieben Sie den Umschalter **[!UICONTROL Als Standardvorgabe festlegen]** auf „Ein“.

1. Klicken Sie auf **[!UICONTROL Erstellen]**.

1. Führen Sie einen der folgenden Schritte aus, um mit einer vorhandenen Vorgabe zu arbeiten:

   * **Select-Vorgabe:** Select die gewünschte Vorgabe aus der Dropdown-Liste **[!UICONTROL Zielvorgabe]**.
   * **Vorgabe bearbeiten:** Select die Vorgabe und anschließend die Konfiguration des Berichts nach Bedarf bearbeiten. Nachdem Sie die Konfiguration bearbeitet und auf **[!UICONTROL Speichern]** geklickt haben, wird nach dem Namen der Vorgabe ein Sternchen ( &#42; ) angezeigt, um anzugeben, dass die Vorgabe geändert wurde. Um eine neue Vorgabe aus den Änderungen zu erstellen, klicken Sie auf das Symbol **[!UICONTROL Weitere Optionen]** ( ![Symbol für weitere Optionen](/help/main/assets/icons/MoreSmallListVert.svg) ) > **[!UICONTROL Aktualisieren]**.

     ![Dialogfeld für neue Voreinstellung](/help/main/c-reports/c-report-settings/assets/report_preset.png)

   * **Vorgabe löschen:** Select die Vorgabe, klicken Sie auf das Symbol **[!UICONTROL Weitere Optionen]** (![Symbol für weitere Optionen](/help/main/assets/icons/MoreSmallListVert.svg) ) > **[!UICONTROL Löschen]**, und klicken Sie dann zur Bestätigung erneut auf **[!UICONTROL Löschen]**. Gelöschte Voreinstellungen können nicht wiederhergestellt werden.

### Behandlung von Voreinstellungsfehlern

Warnhinweise und Meldungen in Berichten geben an, wann eine Vorgabe ungültig wird. Die Hinweise oder Meldungen enthalten Anweisungen zur Auswahl einer anderen Zielgruppe, Metrik oder Hostgruppe oder eines anderen Erlebnisses, um das Problem zu beheben.

Eine Voreinstellung kann in folgenden Situationen ungültig werden:

* Eine Berichtsgruppe wurde aus der Aktivität entfernt, ist jedoch noch in der Definition der Voreinstellung enthalten.
* Mindestens eine Metrik wurde gelöscht, wird aber in der Voreinstellungsdefinition referenziert. (wenn Sie beispielsweise eine oder mehrere Metriken aus der Aktivität löschen und anschließend neue Metriken hinzufügen).
* Eine oder mehrere Hostgruppen (Umgebungen) sind nicht vorhanden, werden aber in der Voreinstellungsdefinition referenziert.
* Ein oder mehrere Erlebnisse wurden gelöscht, nachdem die Voreinstellung erstellt wurde, werden aber in der Voreinstellungsdefinition referenziert.
* Die Entitäten, auf die verwiesen wird, sind noch vorhanden, wurden jedoch so aktualisiert, dass die Bedeutung der Vorgabendefinition geändert wird. Angenommen, Sie erstellen eine Vorgabe mit dem Namen „Umsatz in Chrome&quot; und aktualisieren die Aktivität später, um die Metrik **[!UICONTROL Konversion]** anstelle von **[!UICONTROL Umsatz]** zu messen. Diese Aktualisierung macht die Voreinstellungsdefinition semantisch ungültig.

## Berichts-Symbolleiste {#report-toolbar}

In der Symbolleiste des Berichts können Sie auswählen, was der Bericht anzeigt und wie er gespeichert, aktualisiert oder heruntergeladen wird.

![Berichtssymbolleiste](/help/main/c-reports/c-report-settings/assets/report-toolbar.png)

| Nr. | Feld | Details |
|--- |--- |--- |
| 1 | **[!UICONTROL Voreinstellungen]** | Select hat eine Vorgabe aus der Dropdown-Liste gespeichert. Siehe [Erstellen und Verwalten von Voreinstellungen](#create-and-manage-presets). |
| 2 | **[!UICONTROL Weitere Optionen]** ( ![Symbol für weitere Optionen](/help/main/assets/icons/MoreSmallListVert.svg) ) | Greifen Sie auf die Optionen **[!UICONTROL Als neu speichern]** und **[!UICONTROL Löschen]** zu. |
| 3 | **[!UICONTROL Berichtsmetrik]** | Select : Eine andere [Erfolgsmetrik](/help/main/c-activities/r-success-metrics/success-metrics.md#overview) oder mehrere Metriken, die im Diagramm angezeigt werden sollen. Standardmäßig ist die primäre Metrik die Metrik, die im Setup für Erfolgsmetriken beim Erstellen der Aktivität festgelegt wird. Wenn Sie die Einrichtung ändern und die Aktivität erneut speichern, wird die primäre Metrik für das Reporting aktualisiert. Weitere Informationen zur Auswahl mehrerer Metriken finden Sie unter [Anzeigen mehrerer Metriken in einem Bericht](/help/main/c-reports/c-report-settings/view-multiple-metrics.md#view-multiple-metrics). |
| 4 | **[!UICONTROL Zielgruppe]** | Ändern Sie die im Bericht angezeigte Zielgruppe. Weitere Informationen finden Sie unter [Zielgruppen](/help/main/c-target/target.md#concept_A782F8481A5041EBA75103CB26376522). |
| 5 | **[!UICONTROL Vorgegebener Datumsbereich]** | Einen voreingestellten Datumsbereich auswählen. Siehe [Datumsbereich](#date-range). |
| 6 | **[!UICONTROL Startdatum]** | Zeigt das Startdatum des aktuellen Datumsbereichs des Berichts an. |
| 7 | Enddatum **[!UICONTROL 1]** | Zeigt das Enddatum des aktuellen Datumsbereichs des Berichts an. Klicken Sie auf das Symbol **[!UICONTROL Kalender]** ( ![Kalendersymbol](/help/main/assets/icons/Calendar.svg) ), um neue Datumsangaben für **[!UICONTROL Beginn]** und **[!UICONTROL Ende]** auszuwählen. |
| 8 | **[!UICONTROL Berichteinstellungen]** ( ![Symbol für Berichteinstellungen](/help/main/assets/icons/Setting.svg) ) | Konfigurieren Sie die Zählmethodik, die Kontrolle, die Umgebung und mehr. Siehe [Berichteinstellungen](#section_D99CE462107D45CABE0960F820E1E972). |
| 9 | **[!UICONTROL Download]** ( ![Download-Symbol](/help/main/assets/icons/Download.svg) ) | Laden Sie die Berichtsdaten im [!DNL .csv]-Format herunter, um sie schnell in Excel, Access oder andere Datenanalyseprogramme zu importieren. Weitere Informationen finden Sie unter [Herunterladen von Daten in einer CSV-Datei](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md). |
| 10 | **[!UICONTROL Aktualisieren]** ( ![Aktualisierungssymbol](/help/main/assets/icons/Refresh.svg) ) | Aktualisieren Sie die Tabellen- und Diagrammansicht des Berichts, ohne die gesamte Seite, ihre Konfiguration oder ihren Datumsbereich zu aktualisieren. |

### Datumsbereich {#section_A410A768403C4E01891F95CB357E63ED}

Sie können den Bereich **[!UICONTROL Letzte 7 Tage]**, **[!UICONTROL Letzte 15 Tage]** oder **[!UICONTROL Letzte 30 Tage]** oder den Bereich **[!UICONTROL Aktivitätsbeginn]** und **[!UICONTROL Aktivitätsbeginn - Ende der Aktivität]** auswählen. Diese Bereiche sind rollierende Bereiche: Wenn das Startdatum der Aktivität kleiner ist als die Anzahl der ausgewählten Tage, zeigt der Kalender den Bereich ab dem Startdatum an. Der Bereich wird dann vorwärts gerollt, sobald das Startdatum älter wird als die Anzahl der ausgewählten Tage, wenn die Aktivitätsdauer zunimmt.

Für Berichte gelten folgende Datenbeschränkungen:

| Bericht | Einschränkung |
|--- |--- |
| Alle Berichte | Das Startdatum muss innerhalb der letzten zwei Jahre liegen. |
| Berichte zu Angebotsgruppen | Auf 99 Tage ab dem aktuellen Tag beschränkt. |
| Stündliche Berichte | Auf 15 Tage beschränkt. |

### Berichtseinstellungen {#section_D99CE462107D45CABE0960F820E1E972}

Die verfügbaren Optionen variieren je nach ausgewähltem Aktivitätstyp. So konfigurieren Sie die Berichteinstellungen:

1. Klicken Sie auf das Symbol **[!UICONTROL Berichteinstellungen]** (![Berichteinstellungen-Symbol](/help/main/assets/icons/Setting.svg) ) (**8** in der Abbildung).

1. Nehmen Sie die gewünschten Änderungen vor, wie in den folgenden Optionen beschrieben:

   +++ Zählmethodik

   Select die gewünschte Methode: **[!UICONTROL Besucher]**, **[!UICONTROL Besuche]** oder **[!UICONTROL Aktivitätsimpressionen]**.

   Die Zählmethodik kann auch für das Diagramm des Berichts ausgewählt werden, wenn Sie einen Bericht im Diagrammmodus anzeigen. Klicken Sie dazu auf die Dropdown-Liste **[!UICONTROL Mein Primäres Ziel]** und wählen Sie dann die Zählmethodik aus. Die Methodik entspricht der im Dialogfeld **[!UICONTROL Berichteinstellungen]** ausgewählten. Die Zählmethodik für Diagramme wird für **[!UICONTROL Automated Personalization]** (AP)-Aktivitäten nicht unterstützt.

   Beachten Sie die folgenden Einschränkungen:

   * Für [**[!UICONTROL Aktivitäten mit automatischem Targeting &#x200B;]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md) gibt es keine Option,**[!UICONTROL &#x200B; Besucher &#x200B;]**&#x200B;als Zählmethodik auszuwählen. Der einzige Aktivitätstyp, den Sie nicht nach Besuchern grafisch darstellen können, ist&#x200B;**[!UICONTROL &#x200B; Automatisches Targeting &#x200B;]**.
   * Für Aktivitäten, die [Analytics als Berichtsquelle (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md) verwenden, können keine Besuchende, Besuche oder Impressions kumulativ dargestellt werden.

   +++

   +++ Kontrolle

   Select : Das Kontrollerlebnis, das beim Berechnen und Vergleichen der Steigerung zu verwenden ist.

   +++

   +++ Umgebung

   Die für den Bericht zu verwendende Select-Umgebung (Hostgruppe). Weitere Informationen finden Sie unter [Hosts](/help/main/administrating-target/hosts.md#hosts).

   Wenn Ihr Unternehmen [Adobe Experience Platform](https://experienceleague.adobe.com/docs/experience-platform/landing/home.html?lang=de){target=_blank} (AEP) verwendet, um Metrikdaten an [!DNL Target] zu senden, muss die Umgebung im AEP-Datenstrom mit der Umgebung in Ihren [!DNL Target] Berichteinstellungen übereinstimmen.

   +++

   +++ Extremwerte ausschließen

   Der Umschalter **[!UICONTROL Extreme Werte ausschließen]** gilt nur für Aktivitäten mit den Metriktypen **[!UICONTROL Umsatz]** und **[!UICONTROL Interaktion]**. Weitere Informationen finden Sie unter [Ausschließen extremer Bestellungen](/help/main/c-reports/c-report-settings/excluding-extreme-orders.md#exclude-extreme-values).

   +++

   +++ Berichtsdaten zurücksetzen

   Klicken Sie auf **[!UICONTROL Berichtsdaten zurücksetzen]**, um alte Berichtsdaten zu entfernen. Aktuelle Besucher verbleiben in der Aktivität. Diese Option steht nur Benutzenden mit **[!UICONTROL Berechtigungen der genehmigenden Person]** zur Verfügung.

   >[!IMPORTANT]
   >
   >Dies ist eine dauerhafte Aktion und kann nicht rückgängig gemacht werden.

   +++

   +++ Dimension

   Die Dimension Select : Umsatz pro Besucher (RPV), Bestellsatz, durchschnittlicher Bestellwert (AOV) oder Gesamtumsatz.

   +++

1. Klicken Sie auf **[!UICONTROL Speichern]**, wenn Sie fertig sind.

## Optionen anzeigen

Je nach Aktivitätstyp kann der Bericht in verschiedenen Formaten angezeigt werden. Select das gewünschte Symbol:

| Ansicht | Details |
|--- |--- |
| **[!UICONTROL Tabellenansicht]** ( ![Tabellenansichtssymbol](/help/main/assets/icons/Table.svg) ) | Zeigt den Bericht als Tabelle an. |
| **[!UICONTROL Diagrammansicht]** ( ![Symbol für Diagrammansicht](/help/main/assets/icons/GraphTrend.svg) ) | Zeigt den Bericht als Diagramm an. |
| **[!UICONTROL Automatisierte Segmente]** (![Symbol für automatisierte Segmente](/help/main/assets/icons/AutomatedSegment.svg) ) | Zeigt den Bericht [Automatisierte Segmente](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md) an. Nur verfügbar für die Aktivitäten **[!UICONTROL Automated Personalization]** (AP) und **[!UICONTROL Automatisches Targeting]** (AT). |
| **[!UICONTROL Wichtige Attribute]** ( ![Symbol für wichtige Attribute](/help/main/assets/icons/ViewList.svg) ) | Zeigt den Bericht [Wichtige Attribute](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md) an. Nur verfügbar für die Aktivitäten **[!UICONTROL Automated Personalization]** (AP) und **[!UICONTROL Automatisches Targeting]** (AT). |

## Optionen für Tabellenansichten

### Durchschnittliche Steigerung, Steigerungsgrenzen und Konfidenzintervall {#section_0D87615B1D3344B3858BA494EEBC16FB}

Berichte enthalten mehrere Datenpunkte und Visualisierungen, die die Steigerungsgrenzen und das mit Ihrer Aktivität verknüpfte Konfidenzniveau anzeigen. Diese Elemente helfen Ihnen, einen Gewinner genauer zu bestimmen. Weitere Informationen finden Sie unter [Statistische Berechnungen in A/Bn-Tests](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

Beachten Sie Folgendes:

* Diese Funktion ist nur verfügbar, wenn Berichte in **[!UICONTROL Tabellenansicht]** angezeigt werden.
* Diese Funktion steht nicht für Aktivitäten zur Verfügung, die [Analytics als Berichtsquelle verwenden (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md).

### Ortsbeschränkung {#section_5832F126AC114AE1ABFFF4D9B904393B}

Klicken Sie auf das Symbol [**[!UICONTROL Location Contribution]**](/help/main/c-reports/multivariate-test-reports/location-contribution-report.md) ( ![Location Contribution-Symbol](/help/main/assets/icons/LocationContribution.svg) ), um den Bericht zu wechseln und den Beitrag nach Standort für Aktivitäten des Typs Multivariater Test (MVT) anzuzeigen.

## Optionen für Diagrammansichten

Die folgenden Optionen sind nur verfügbar, wenn Sie den Bericht in der **[!UICONTROL Diagrammansicht]** anzeigen.

### Erlebnisse {#section_3A450DE1FA7E43F0AAB73165EC3D1C34}

Select oder Deaktivieren Sie die Auswahl von Erlebnissen auf der linken Seite des Diagramms, um die entsprechenden Erlebnisse im Diagramm anzuzeigen oder auszublenden.

### Gleitendes Mittel {#section_59066693158C4433B87D07402C2BC6CD}

Der gleitende Durchschnitt spiegelt die kumulativen Konversionen (vom Beginn des Reporting-Fensters bis zum im Diagramm dargestellten Datum) dividiert durch die kumulativen Besucher wider.

Select erstellt die gewünschte Diagrammansicht aus der Dropdown-Liste. Der Name dieser Dropdown-Liste variiert je nach ausgewählter Ansicht und ist einer der folgenden:

* **[!UICONTROL Gleitendes Mittel]**
* **[!UICONTROL Durchschnittliche Steigerung bei Betrieb]**
* **[!UICONTROL Täglich]**
* **[!UICONTROL Tägliche Steigerung]**

Standardmäßig wird das Diagramm im Modus **[!UICONTROL Täglich]** gezeichnet. Um den Modus zu ändern, klicken Sie auf die Dropdown-Liste **[!UICONTROL Täglich]** und wählen Sie dann eine kumulative Option aus. Der Name dieser Dropdown-Liste hängt vom ausgewählten Modus ab.

Es gibt vier Modi für **[!UICONTROL Aktivitäten mit automatischem Targeting]**: **[!UICONTROL Tägliche Kontrolle]**, **[!UICONTROL Tägliches Targeting]**, **[!UICONTROL Kumulative Kontrolle]** und **[!UICONTROL Kumulatives Targeting]**.

### Zeichnungsreihenfolge

Die Standardreihenfolge für das Diagramm hängt vom Aktivitätstyp ab:

| Aktivitätstyp | Bestellung |
|--- |--- |
| **[!UICONTROL A/B-Test]** (einschließlich **[!UICONTROL Automatische Zuordnung]** und **[!UICONTROL Automated Personalization]**) | Reihenfolge der Erlebniserstellung in absteigender Reihenfolge. |
| **[!UICONTROL Experience Targeting]** (XT) | Reihenfolge der Erfahrungen in der Aktivität. |
| **[!UICONTROL Multivariate Tests]** (MVT) | Alphabetisch nach Erlebnisname. |
| **[!UICONTROL Recommendations]** | Reihenfolge der Erlebniserstellung in absteigender Reihenfolge. |

### Diagramme mit mehr als 16 Erlebnissen

Wenn eine Aktivität weniger als 16 Erlebnisse umfasst, wird jedes Erlebnis im Diagramm mit einer anderen Farbe gezeichnet.

Wenn eine Aktivität über mehr als 16 Erlebnisse verfügt, werden die farbigen Linien für die ersten 16 Erlebnisse im Diagramm angezeigt (einige Linien überschneiden sich, sodass weniger als 16 Linien angezeigt werden). Es können jeweils nur die Linien für 16 Erlebnisse angezeigt werden. Ein farbiger Punkt neben jedem Erlebnisnamen im Bereich **[!UICONTROL Erlebnisse]** auf der linken Seite zeigt an, dass die Zeichnungslinie des Erlebnisses in der entsprechenden Farbe angezeigt wird.

Die verbleibenden Erlebnisse sind im Bereich **[!UICONTROL Erlebnisse]** ausgegraut und es werden keine entsprechenden Plotlinien im Diagramm angezeigt. Wenn Sie im Bereich **[!UICONTROL Erlebnisse]** nach unten scrollen, werden die Namen der 17. bis 26. Erlebnisse ausgegraut, wie in der folgenden Abbildung dargestellt:

Wenn Sie den Mauszeiger über ein graues Erlebnis bewegen, wird vorübergehend eine neue graue Linie für dieses Erlebnis im Diagramm angezeigt.

Um die Zeichnungslinie eines grauen Erlebnisses in Farbe anzuzeigen, heben Sie die Auswahl eines Erlebnisses auf, das in Farbe angezeigt wird, indem Sie auf den Namen klicken, und wählen Sie dann das gewünschte graue Erlebnis aus, indem Sie auf den Namen klicken. Angenommen, Sie möchten die Zeichnungslinie für Erlebnis R anzeigen und möchten die Linie für Erlebnis P nicht sehen. Klicken Sie auf den Namen von Erlebnis P, um die Auswahl aufzuheben, und klicken Sie dann auf den Namen von Erlebnis R, um es auszuwählen, wie unten dargestellt:

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-report-settings.md}}
