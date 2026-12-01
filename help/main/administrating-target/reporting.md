---
keywords: Bericht;Berichte;Reporting;Experience Cloud-Lösung;Zeitzone;Zeitzone;Währung;IP ausschließen;geschätzte Steigerung des Umsatzes;Umsatz;Steigerung des Umsatzes;detailliertere Prioritäten;detailliert
description: Verwenden Sie [!DNL Target], [!DNL Adobe Analytics] oder [!DNL Adobe Customer Journey Analytics] als Berichtsquelle, geben Sie das standardmäßige Zeitzonen- und Währungsformat an, fügen Sie IP-Adressen hinzu, die vom Reporting ausgeschlossen werden sollen, und vieles mehr.
title: Wie konfiguriere ich das Reporting in [!DNL Target]?
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: fd83e60e-64a6-4d0e-909f-480d13bac32b
TQID: 'https://experienceleague.adobe.com/Vdi1o6bvCbgrhWUrJfCOyxqN3JkhEe3Rd9J-3NmLVyY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 3c19f1871b617d86c6ba2ce7842db3aa6e03edab
workflow-type: tm+mt
source-wordcount: '825'
ht-degree: 21%
---
# Konfigurieren der Berichterstellung in [!DNL Target]

Konfigurieren Sie allgemeine Einstellungen zur Verwendung in Berichten zu [!DNL Adobe Target], die für Ihr gesamtes [!DNL Target]-Konto gelten.

{{permissions-update}}

Um auf die Konfigurationsseite für [!UICONTROL Berichte] zuzugreifen, klicken Sie auf **[!UICONTROL Administration]** > **[!UICONTROL Berichte].**

Sie können die folgenden Einstellungen auf dieser Seite festlegen:

* Die für das Reporting zu verwendende Adobe Experience Cloud-Lösung
* Die für das Reporting zu verwendende Zeitzone
* Die für das Reporting zu verwendende Währung
* Auszuschließende IP-Adressen aus Berichten
* Ob die geschätzte Steigerung des Umsatzes im Reporting angezeigt werden soll
* Ob differenzierte Prioritäten aktiviert werden sollen

>[!NOTE]
>
>Beachten Sie, dass die Einstellungen für Zeitzone, Währung und IP-Adressen zum Ausschließen für Aktivitäten gelten, die Berichte vom Typ [!DNL Target] verwenden. Diese Einstellungen gelten nicht für Aktivitäten, die [Analytics for Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md) oder [!DNL Customer Journey Analytics] als Berichtsquelle verwenden.

![Berichterstellungsseite](/help/main/administrating-target/assets/reporting.png)

## Reporting Cloud-Lösung {#solution}

Festlegen von Optionen, mit denen bestimmt wird, welche Daten für Ergebnisse und Berichte verwendet werden

Berichtsquelle für Ihre Aktivitäten auswählen, entweder [!DNL Target], [!DNL Adobe Analytics] oder [!DNL Adobe Customer Journey Analytics]. Sie können bei der Erstellung der Aktivität auch die Berichtsquelle pro Aktivität als Teil eines dreiteiligen geleiteten Workflows auswählen.

Beachten Sie bei der Auswahl der Berichtsquelle folgende Informationen:

* **[!DNL Adobe Target]**: Wenn die Berichtsquelle hier auf **[!DNL Target]** festgelegt ist, dürfen Sie keine Aktivität erstellen oder aktivieren, die [!DNL Analytics] oder [!DNL Customer Journey Analytics] als Berichtsquelle verwendet. Sie müssen die Berichtsquelle in **[!UICONTROL Pro Aktivität auswählen]** ändern.
* **[!DNL Adobe Analytics]**: Wenn die Berichtsquelle hier auf **[!DNL Analytics]** festgelegt ist, dürfen Sie keine Aktivität erstellen oder aktivieren, die [!DNL Target] oder [!DNL Customer Journey Analytics] als Berichtsquelle verwendet. Sie müssen die Berichtsquelle in **[!UICONTROL Pro Aktivität auswählen]** ändern.
* **[!DNL Adobe Customer Journey Analytics]**: Wenn die Berichtsquelle hier auf **[!DNL Customer Journey Analytics]** festgelegt ist, dürfen Sie keine Aktivität erstellen oder aktivieren, die [!DNL Target] oder [!DNL Analytics] als Berichtsquelle verwendet. Sie müssen die Berichtsquelle in **[!UICONTROL Pro Aktivität auswählen]** ändern.
* **Pro Aktivität auswählen**: Wenn die Berichtsquelle auf **[!UICONTROL Pro Aktivität auswählen]** eingestellt ist, können Sie hier Aktivitäten erstellen und aktivieren, die von der ausgewählten Berichtsquelle unterstützt werden.

Beachten Sie bei der Bestimmung Ihrer Berichtsquelle die folgenden Informationen:

* **[!DNL Analytics]**: Eine Matrix der unterstützten Aktivitäten, die [!DNL Analytics] als Berichtsquelle (A4T) verwenden, finden Sie unter [Unterstützte Aktivitätstypen](/help/main/c-integrating-target-with-mac/a4t/a4t.md#section_F487896214BF4803AF78C552EF1669AA) in *Adobe Analytics als Berichtsquelle für Adobe Target (A4T)*.

  Erstellung und Aktivierung von [!UICONTROL Automated Personalization] (AP)-Aktivitäten sind unabhängig von der ausgewählten Berichtsquelle zulässig. [!UICONTROL Automated Personalization]-Aktivitäten werden nicht unterstützt, wenn Sie [Adobe Analytics als Berichtsquelle für Adobe Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md) auswählen.

  Selbst wenn Sie [!DNL Analytics] als Berichtsquelle angeben, wird [!DNL Target] als Berichtsquelle für [!DNL Automated Personalization] Aktivitäten verwendet.

* **[!DNL Customer Journey Analytics]**: Eine Matrix der unterstützten Aktivitäten, die die Berichterstellung [!DNL Target] in [!DNL Customer Journey Analytics] verwenden, finden Sie unter [Unterstützte Aktivitätstypen](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md#supported-activities) in *[!DNL Target]Berichten in[!DNL Adobe Customer Journey Analytics]*.

  Die Erstellung und Aktivierung von [!UICONTROL Automated Personalization] (AP) und [!UICONTROL automatischen Targeting]-Aktivitäten ist unabhängig von der auf Kontoebene ausgewählten Berichtsquelle zulässig. Diese Aktivitätstypen werden nicht unterstützt, wenn Sie [Adobe Customer Journey Analytics als Berichtsquelle](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md) für eine Aktivität auswählen.

  Selbst wenn Sie [!DNL Customer Journey Analytics] als Berichtsquelle auf Kontoebene angeben, wird [!DNL Target] als Berichtsquelle für [!DNL Automated Personalization] Aktivitäten verwendet.

  [!UICONTROL Aktivitäten mit automatisierter Zuordnung] können [!DNL Customer Journey Analytics] als Berichtsquelle verwenden. Siehe [Erstellen einer Aktivität, die  [!DNL Customer Journey Analytics] als Berichtsquelle](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md#create-an-activity-that-uses-customer-journey-analytics-as-the-reporting-source) in *[!DNL Target]Berichten in[!DNL Adobe Customer Journey Analytics]* verwendet. Wenn Sie [!DNL Customer Journey Analytics] als Berichtsquelle für [!UICONTROL Aktivitäten mit automatischem Targeting] angeben, können [!DNL Target] oder [!DNL Analytics] als Berichtsquelle verwendet werden.

## Zeitzone für die Berichterstellung

Geben Sie die Zeitzone für das Reporting an.

## Währung für Berichte

Geben Sie die Währung an, die für das Reporting verwendet werden soll.

## Auszuschließende IPs aus [!DNL Target]-Berichtsdaten

Geben Sie alle IP-Adressen an, die Sie aus den Berichtsdaten ausschließen möchten. Beispielsweise können Sie durch den Ausschluss interner Unternehmensadressen sicherstellen, dass Ihre Berichtsdaten die Kundeninteraktionen auf Ihrer Website widerspiegeln.

Geben Sie jede IP-Adresse in einer neuen Zeile ein.

## Geschätzte Umsatzsteigerung anzeigen

Sie können die geschätzte Steigerung des Umsatzes anzeigen, wenn Sie einen Geldwert für Ihr Ziel eingeben. [!DNL Target] kann die Umsatzsteigerung schätzen, die Sie erzielen könnten, wenn sich alle Benutzer das erfolgreichste Erlebnis ansehen würden. Die Funktion zur Schätzung der Steigerung ist standardmäßig deaktiviert.

Nur [!DNL Experience Cloud] Admin-Benutzer können diese Funktion aktivieren oder deaktivieren. Wenn die Schätzung der Steigerung deaktiviert ist, werden die entsprechenden Felder nicht auf der Benutzeroberfläche angezeigt. Durch die Deaktivierung der Funktion gehen keine Daten verloren, auch nicht die Daten, die für Ihre Schätzungen verwendet werden. Die Schätzungen basieren auf den erfassten Daten, unabhängig davon, ob die Funktion aktiviert ist oder nicht.

Ausführliche Informationen finden Sie unter [Schätzen der Umsatzsteigerung](/help/main/administrating-target/r-target-account-preferences/estimating-lift-in-revenue.md).

## Aktivieren der feinjustierten Prioritäten

Lassen Sie numerische Einträge für den Prioritätsbereich von 0-999 zu.

Je nach Ihren Einstellungen variieren die Benutzeroberfläche und die Optionen für die Priorität . Sie können die veralteten Einstellungen „Hoch“, „Mittel“ und „Niedrig“ verwenden oder eine genauere Einstufung mit Werten von 0 bis 999 aktivieren.

Die Priorität wird verwendet, wenn mehrere Aktivitäten dem gleichen Ort mit der gleichen Zielgruppe zugewiesen sind. Wenn dem Ort zwei oder mehr Aktivitäten zugewiesen sind, wird die Aktivität mit der höchsten Priorität angezeigt.

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-reporting.md}}
