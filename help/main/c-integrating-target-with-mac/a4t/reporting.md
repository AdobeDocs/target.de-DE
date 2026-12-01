---
keywords: Analytics for Target;A4T;Analytics als Berichtsquelle;Analytics
description: Erfahren Sie, wie Sie Analytics für [!DNL Target] (A4T) verwenden. A4T bietet Zugriff auf Analytics-Berichte für [!DNL Target] Aktivitäten, die Analytics-Metriken und Zielgruppensegmente verwenden.
title: A4T-Reporting
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: cab5dc5f-166a-468e-8382-ae734684afdd
TQID: 'https://experienceleague.adobe.com/oYF9-9IHLmdxfWV-k3FLYd26rkXgOE9CddNTldF9TSY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '1378'
ht-degree: 14%
---
# A4T-Reporting {#a4t-reporting}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie [!DNL Analytics for Target] (A4T)-Berichte in [!DNL Analytics] und [!DNL Target] funktionieren und wie Sie die Konfidenz für A4T-Aktivitäten offline berechnen können.

>[!ENDSHADEBOX]

Die Verwendung von [!DNL Adobe Analytics] als Berichtsquelle für [!DNL Adobe Target] (A4T) bietet Zugriff auf [!DNL Analytics] Berichte für [!DNL Target] Aktivitäten. Die Berichte einer Aktivität können sowohl in [!DNL Analytics] als auch in [!DNL Target] angezeigt werden. Best Practices für das Reporting mit [!DNL Analytics] für [!DNL Target] finden Sie auf [dieser Adobe Express-Seite](https://express.adobe.com/page/Lo3Spm4oBOvwF/).

## Überblick {#section_035A62D65608423285D8A5A54731E2C5}

Sowohl der [!DNL Analytics]- als auch der [!DNL Target]-Bericht messen Teilnehmer (die Personen, die an den Tests teilnehmen) und nicht Besucher der Website.

Jedes Mal, wenn ein Besucher Aktivitätsinhalte auf der Seite sieht, führt [!DNL Target] einen direkten Server-zu-Server-Aufruf an [!DNL Analytics] durch, einschließlich der Aktivitäten und des Erlebnisses, die der Besucher gesehen hat. [!DNL Target] ruft [!DNL Analytics] auch auf, wenn die Konvertierung durchgeführt wird. [!DNL Analytics] fügt die Konversion als spezifisches neues [!DNL Analytics]-Ereignis mit dem Namen „Aktivitätskonversion“ hinzu, das zusammen mit den anderen Daten verfolgt wird, die [!DNL Analytics] erfasst.

Wenn der Vorgang **[!UICONTROL Auswählen]** verwendet wird und der Bericht nach *Eintritten* sortiert ist, werden in den Berichten nur die Erlebnisse angezeigt, die während des ausgewählten Zeitraums Eintritte erhalten haben.

>[!NOTE]
>
>Von [!DNL Target] unterstützte Berichte haben eine Latenz von vier Minuten. Bei Aktivitäten, die von A4T unterstützt werden, kann es sowohl in den [!DNL Target]- als auch in den [!DNL Analytics]-Berichten bis zu 24 Stunden nach dem ersten Speichern der Aktivität dauern, bis die Berichtsdaten nach Erlebnissen aufgeschlüsselt werden können. Die in den ersten 24 Stunden erfassten Daten sind weiterhin korrekt und werden dem richtigen Erlebnis zugewiesen.

## Berichte in Analytics {#analytics}

Nachdem die A4T-Integration aktiviert wurde, stellt [!DNL Analytics] mehrere Dimensionen und Metriken für die A4T-Berichte bereit.

### Dimensionen

| Dimension | Beschreibung |
|---|---|
| **[!UICONTROL Analytics for Target]** | Die übergeordnete ID, die durch die Integration übergeben wird. Das Format dieser Dimension ist `Activity ID:Experience ID:3rd ID`. Die anderen Dimensionen sind Klassifizierungen dieser Dimension. |
| **[!UICONTROL Target-Aktivitäten]** | Eine Klassifizierung der Dimension **[!UICONTROL Analytics for Target]**. |
| **[!UICONTROL Target-Erlebnisse]** | Eine Klassifizierung der Dimension **[!UICONTROL Analytics for Target]**. |
| **[!UICONTROL Target-Aktivität]** > **[!UICONTROL Erlebnis]** | Eine Klassifizierung der Dimension **[!UICONTROL Analytics for Target]**. |
| **[!UICONTROL 3. ID]** | Kann ignoriert werden. |

### Metrik

| Metrik | Beschreibung |
|---|---|
| **[!UICONTROL Aktivitätsimpressionen]** | Stimmt mit der Zahl **[!UICONTROL Teilnehmer]** im Bericht [!DNL Target] überein. |
| **[!UICONTROL Aktivitätskonversionen]** | Stimmt mit der **[!UICONTROL Zahl für benutzerdefinierte Konversionen]** im Bericht [!DNL Target] überein. |

Verwenden Sie in [!DNL Analysis Workspace] das Bedienfeld **[!UICONTROL Analytics for Target]**, um [!DNL Target] Aktivitäten und Erlebnisse mit Leichtigkeit zu analysieren. Weitere Informationen finden Sie unter Bedienfeld [Analytics for Target (A4T)](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/panels/a4t-panel.html?lang=de).

>[!IMPORTANT]
>
>Wenn der Bericht **[!UICONTROL Zielaktivitäten]** in [!DNL Analytics] „Nicht angegeben“ auflistet, anstatt die Aktivitäten aufzulisten, ist eine Aktualisierung des bereitgestellten Kontos erforderlich. Wenden Sie sich an die Kundenunterstützung, um dieses Problem zu beheben.

Detaillierte Informationen und Beispiele finden Sie im Tutorial [Analytics und Target: Best Practices für Analysen](https://express.adobe.com/page/Lo3Spm4oBOvwF/) von Adobe Experience League.

## Berichte in [!DNL Target] {#section_C0D1F17F88374B6690BF904D7B83B42E}

Wenn [!DNL Analytics] als Berichtsquelle verwendet wird, zeigen Berichte in [!DNL Target] die von [!DNL Analytics] erfassten Daten an. Der Bericht unterscheidet sich geringfügig von anderen [!DNL Target] Berichten:

* Die Liste **[!UICONTROL Zielgruppen]** zeigt die Zielgruppen, die für die Report Suite [!DNL Analytics] verfügbar sind.
* Die Liste **[!UICONTROL Metrik]** zeigt alle Metriken an, die über [!DNL Analytics] verfügbar sind, einschließlich benutzerdefinierter oder berechneter Metriken, die in [!DNL Analytics] erstellt wurden.
* Jede Zahl, die steigt, wird im Bericht als positiv angezeigt, auch wenn eine Erhöhung unerwünscht ist. Obwohl beispielsweise eine niedrigere Absprungrate das Ziel ist, wird eine höhere Absprungrate als Gewinner mit der höchsten Steigerung angezeigt. Beachten Sie diese und ähnliche Metriken sowie die Frage, ob eine Erhöhung oder Verringerung vorzuziehen ist, wenn Sie Entscheidungen auf der Grundlage der Berichte treffen.

Eine Metrik oder eine Zielgruppe kann auf den Bericht in [!DNL Target] angewendet werden, nachdem die Aktivität gestartet wurde oder sogar nachdem der Test abgeschlossen ist. Es ist nicht notwendig, im Voraus genau zu wissen, was zu messen ist. Der vollständige Bericht [!DNL Analytics] kann direkt von der Seite mit dem Aktivitätsbericht aus eingesehen werden.

## Aktivitätserstellung {#section_311586E3FF5541E7A91D1A3CE5F9ACE3}

Bei der Erstellung einer Aktivität muss auf der Seite **[!UICONTROL Einstellungen]** ein Ziel für die Aktivität angegeben werden. Dieses Ziel wird zur Standardmetrik für den Bericht und wird immer als erste Option in der Metrikauswahl aufgeführt. Segmente für das Reporting können nicht wie in einer regulären [!DNL Target]-Aktivität ausgewählt werden, da ein Test mit [!DNL Analytics] [!DNL Adobe Analytics] Segmente anstelle von [!DNL Target] Zielgruppen verwendet. Eine vollständige Anleitung finden Sie unter [Erstellen einer Aktivität, die Analytics als Berichtsquelle verwendet](/help/main/c-integrating-target-with-mac/a4t/campaign-creation.md).

## Offline-Konfidenzberechnungen {#section_B34BD016C8274C97AC9564F426B9607E}

Die Konfidenz- und Konfidenzintervalle für A4T können offline mit der Excel-Datei [!DNL Target] [Complete Confidence Calculator](/help/main/assets/complete_confidence_calculator.xlsx) berechnet werden. Die Berechnung erfordert einen Datenexport aus [!DNL Analytics].

### Wie die Konfidenz berechnet wird {#offline-concept}

Für A4T wird eine t-test[&#128279;](https://en.wikipedia.org/wiki/Welch%27s_t-test){target=_blank}-Berechnung von Welch für kontinuierliche Variablen (anstelle binärer Metriken) verwendet. In [!DNL Analytics] wird ein Besucher immer verfolgt, und jede ausgeführte Aktion wird gezählt. Wenn ein Besucher also mehrmals kauft oder eine Erfolgsmetrik mehrmals erreicht, werden die zusätzlichen Treffer gezählt. Daher ist die Metrik eine kontinuierliche Variable.

Zur Berechnung des t-Tests von Welch wird die „Summe der Quadrate“ benötigt, um die Varianz zu berechnen, die im Nenner der t-Statistik verwendet wird. [Statistische Berechnungen in A/Bn-Tests](/help/main/c-reports/statistical-methodology/statistical-calculations.md) erläutern die Details der verwendeten mathematischen Formeln. Die Summe der Quadrate kann von [!DNL Analytics] abgerufen werden. Um die Summe der Quadratdaten abzurufen, ist für die Metrik, die optimiert wird, ein Export auf Besucherebene für einen Beispielzeitraum erforderlich.

Bei der Optimierung von Seitenansichten pro Besucher wird beispielsweise ein Beispiel der Gesamtzahl der Seitenansichten pro Besucher für einen bestimmten Zeitraum, vielleicht für einige Tage, exportiert (es sind nur einige tausend Datenpunkte erforderlich). Quadrieren Sie dann jeden Wert und addieren Sie die Summen (die Reihenfolge der Vorgänge ist hier entscheidend). Dieser „Quadratsummen“-Wert wird anschließend im Complete Confidence Calculator verwendet. Verwenden Sie für diese Werte den Bereich „Umsatz“ dieses Arbeitsblatts.

### Exportieren von Daten auf Besucherebene {#export-visitor-data}

In den folgenden Schritten wird die Datenexportfunktion [!DNL Analytics] verwendet, um die Daten auf Besucherebene anzufordern.

1. Melden Sie sich bei [!DNL Adobe Analytics] an.

1. Klicken Sie auf **[!UICONTROL Werkzeuge]** > **[!UICONTROL Data Warehouse]**.

1. Füllen Sie auf der Registerkarte **[!UICONTROL Data Warehouse-Anforderung]** die Felder aus. Weitere Informationen zu den einzelnen Feldern finden Sie unter „Data Warehouse-Beschreibungen“ in [Data Warehouse](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/data-warehouse.html?lang=de).

   +++ Data Warehouse-Anfragefelder

   | Feld | Anleitung |
   |---|---|
   | **[!UICONTROL Anforderungsname]** | Geben Sie einen Namen für die Anfrage an. |
   | **[!UICONTROL Berichtsdatum]** | Geben Sie einen Zeitraum und eine Granularität an. |
   | **[!UICONTROL Verfügbare Segmente]** | Wenden Sie bei Bedarf ein Segment an. |
   | **[!UICONTROL Aufschlüsselung]** | Wählen Sie die gewünschten Dimensionen aus. Standard ist vorkonfiguriert (OOTB), während benutzerdefiniert eVars und Props umfasst. |
   | **[!UICONTROL Metriken]** | Wählen Sie die gewünschten Metriken aus. Die Standardeinstellung lautet OOTB, während die benutzerdefinierte Einstellung benutzerdefinierte Ereignisse einschließt. |
   | **[!UICONTROL Berichtsvorschau]** | Überprüfen Sie die Einstellungen, bevor Sie den Bericht planen. |
   | **[!UICONTROL Bereitstellung planen]** | Geben Sie eine E-Mail-Adresse ein, an den die Datei gesendet wird. Benennen Sie die Datei und wählen Sie dann **[!UICONTROL Sofort senden]** aus. |

   **[!UICONTROL Berichtsdatum]**: Es empfiehlt sich, für die erste Anfrage maximal eine Stunde oder einen Tag mit Daten auszuwählen. Die Verarbeitung von Data Warehouse-Dateien dauert umso länger, je länger der angeforderte Zeitraum ist. Daher empfiehlt es sich immer, zunächst einen kleinen Zeitraum mit Daten anzufordern, um sicherzustellen, dass die Datei das erwartete Ergebnis zurückgibt. Gehen Sie dann zum Anforderungs-Manager, duplizieren Sie die Anforderung und fragen Sie beim zweiten Mal nach weiteren Daten. Wenn die Granularität auf einen anderen Wert als „Keine“ umgeschaltet wird, wird die Dateigröße ebenfalls drastisch erhöht.

   ![Data Warehouse](/help/main/c-reports/assets/datawarehouse.png)

   **[!UICONTROL Aufschlüsselungen]**: Es wird empfohlen, „Besucher-ID“ zu verwenden, wenn Informationen auf Besucher-ID-Ebene erforderlich sind, und nicht „Experience Cloud-Besucher-ID“.

   * Besucher-ID ist die endgültige ID, die von [!DNL Analytics] verwendet wird. Hierbei handelt es sich entweder um AID (wenn der Kunde veraltet ist) oder MID (wenn der Kunde neu ist oder die Cookies seit dem Start des MC Besucher ID-Service gelöscht hat).
   * Die Experience Cloud-Besucher-ID wird nur für Kunden festgelegt, die neu sind oder die Cookies seit dem Start des MC Besucher-ID-Service gelöscht haben.

   **[!UICONTROL Berichtsvorschau]**:

   ![Data Warehouse 2](/help/main/c-reports/assets/datawarehouse2.png)

   **[!UICONTROL Versand planen]**: Die Datei kann über FTP unter **[!UICONTROL Erweiterte Versandoptionen]** bereitgestellt werden.

   ![Bereitstellung planen](/help/main/c-reports/assets/datawarehouse3.png)

   +++

1. Klicken Sie auf **[!UICONTROL Diesen Bericht anfordern]**.

   Die Dateibereitstellung kann je nach Umfang der angeforderten Daten bis zu 72 Stunden in Anspruch nehmen. Der Fortschritt der Anfrage kann jederzeit durch Klicken auf **[!UICONTROL Tools]** > **[!UICONTROL Data Warehouse]** > **[!UICONTROL Anforderungs-Manager]** überprüft werden. Um Daten erneut anzufordern, die in der Vergangenheit angefordert wurden, duplizieren Sie die alte Anfrage vom **[!UICONTROL Anforderungs-Manager]**.

Weitere Informationen über [!DNL Data Warehouse] finden Sie in der [!DNL Analytics]-Hilfsdokumentation unter den folgenden Links:

* [Erstellen einer Data Warehouse-Anforderung](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/t-dw-create-request.html?lang=de)
* [Best Practices für Data Warehouse](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/data-warehouse-bp.html?lang=de)

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-reporting.md}}
