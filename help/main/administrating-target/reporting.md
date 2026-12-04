---
keywords: Bericht;Berichte;Reporting;Experience Cloud-Lösung;Zeitzone;Zeitzone;Währung;IP ausschließen;geschätzte Steigerung des Umsatzes;Umsatz;Steigerung des Umsatzes;detailliertere Prioritäten;detailliert
description: Verwenden Sie [!DNL Target], [!DNL Adobe Analytics] oder [!DNL Adobe Customer Journey Analytics] als Berichtsquelle, geben Sie das standardmäßige Zeitzonen- und Währungsformat an, fügen Sie IP-Adressen hinzu, die vom Reporting ausgeschlossen werden sollen, und vieles mehr.
title: Konfigurieren der Berichterstellung in [!DNL Target]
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
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '686'
ht-degree: 6%
---
# Konfigurieren der Berichterstellung in [!DNL Target] {#reporting}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie die kontoweiten Reporting-Einstellungen konfigurieren können: die Reporting-Lösung, die Zeitzone und Währung, die auszuschließenden IP-Adressen, die geschätzte Steigerung des Umsatzes und die detaillierten Prioritäten.

>[!ENDSHADEBOX]

Konfigurieren Sie die allgemeinen Einstellungen, die in Berichten zu [!DNL Adobe Target] verwendet werden. Diese Einstellungen gelten für das gesamte Konto [!DNL Target].

{{permissions-update}}

Um auf die Konfigurationsseite für **[!UICONTROL Berichte]** zuzugreifen, klicken Sie auf **[!UICONTROL Administration]** > **[!UICONTROL Berichte].**

>[!NOTE]
>
>Die Einstellungen für die Zeitzone, Währung und IP-Adressen zum Ausschließen gelten für Aktivitäten, die Berichte vom Typ [!DNL Target] verwenden. Diese Einstellungen gelten nicht für Aktivitäten, die [Analytics for Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md) oder [!DNL Customer Journey Analytics] als Berichtsquelle verwenden.

![Berichterstellungsseite](/help/main/administrating-target/assets/reporting.png)

Zusätzlich zur [Reporting-Lösung](#solution) sind auf dieser Seite die folgenden Einstellungen verfügbar:

* **Zeitzone für das Reporting:** Geben Sie die Zeitzone für das Reporting an.
* **Währung für die Berichterstellung:** Geben Sie die Währung an, die für die Berichterstellung verwendet werden soll.
* **Aus [!DNL Target] Berichtsdaten auszuschließende IPs:** Geben Sie alle IP-Adressen an, die aus den Berichtsdaten ausgeschlossen werden sollen, und geben Sie jede IP-Adresse in eine neue Zeile ein. Der Ausschluss interner Firmenadressen hilft beispielsweise dabei, sicherzustellen, dass die Berichtsdaten die Kundeninteraktionen auf der Website widerspiegeln.
* **Geschätzte Steigerung des Umsatzes anzeigen:** Die geschätzte Steigerung des Umsatzes kann angezeigt werden, wenn ein monetärer Wert für das Ziel eingegeben wird. [!DNL Target] kann den Umsatzanstieg schätzen, der erzielt würde, wenn alle Benutzer das erfolgreichste Erlebnis sehen. Die Funktion zur Schätzung der Steigerung ist standardmäßig deaktiviert.

  Nur [!DNL Experience Cloud] Admin-Benutzer können diese Funktion aktivieren oder deaktivieren. Wenn die geschätzte Steigerung deaktiviert ist, werden die entsprechenden Felder nicht in der Benutzeroberfläche angezeigt. Die Deaktivierung der Funktion führt nicht zu einem Datenverlust, auch nicht bei den für die Schätzungen verwendeten Daten, da die Schätzungen auf Daten basieren, die unabhängig davon erfasst werden, ob die Funktion aktiviert ist oder nicht. Weitere Informationen finden Sie unter [Geschätzte Umsatzsteigerung](/help/main/administrating-target/r-target-account-preferences/estimating-lift-in-revenue.md).

* **Detaillierte Prioritäten aktivieren:** Ermöglicht numerische Prioritätseinträge von 0 bis 999. Abhängig von den Einstellungen variieren die Benutzeroberfläche und die Optionen für **[!UICONTROL Priorität]**: Die Legacy-Einstellungen „Niedrig“, &quot;Medium&quot; oder „Hoch“ sind verfügbar oder es können feinabgestimmte Prioritäten von 0 bis 999 aktiviert werden.

  Die Priorität wird verwendet, wenn mehrere Aktivitäten dem gleichen Ort mit der gleichen Zielgruppe zugewiesen sind. Wenn dem Ort zwei oder mehr Aktivitäten zugewiesen sind, wird die Aktivität mit der höchsten Priorität angezeigt.

## Reporting-Lösung {#solution}

Legen Sie die Optionen fest, die bestimmen, welche Daten für Ergebnisse und Berichte verwendet werden.

Die Berichtsquelle für Aktivitäten in Select: [!DNL Target], [!DNL Adobe Analytics] oder [!DNL Adobe Customer Journey Analytics]. Die Berichtsquelle kann auch pro Aktivität im dreiteiligen geleiteten Workflow beim Erstellen der Aktivität ausgewählt werden.

Die Einstellung auf Kontoebene bestimmt, welche Aktivitäten erstellt und aktiviert werden können:

| Einstellung auf Kontoebene | Aktivitäten, die erstellt und aktiviert werden können |
|---|---|
| **[!DNL Adobe Target]** | Aktivitäten, die [!DNL Target]-Berichte verwenden |
| **[!DNL Adobe Analytics]** | Aktivitäten, die die Berichterstellung von [!DNL Analytics] (A4T) verwenden |
| **[!DNL Adobe Customer Journey Analytics]** | Aktivitäten, die [!DNL Customer Journey Analytics]-Berichte verwenden |
| **[!UICONTROL Select pro Aktivität]** | Jede Aktivität, die von der dafür ausgewählten Berichtsquelle unterstützt wird |

Um eine Aktivität mit einer anderen Berichtsquelle als der Kontoeinstellung zu verwenden, ändern Sie die Einstellung in **[!UICONTROL Select pro Aktivität]**.

Einige Aktivitätstypen haben Ausnahmen:

* **[!UICONTROL Automated Personalization]** (AP): Die Erstellung und Aktivierung sind unabhängig von der ausgewählten Berichtsquelle zulässig. AP-Aktivitäten werden nicht unterstützt, wenn [!DNL Analytics] ([Adobe Analytics als Berichtsquelle für Adobe Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md)) oder [!DNL Customer Journey Analytics] ([Adobe Customer Journey Analytics als Berichtsquelle](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md)) für eine Aktivität ausgewählt wird. Selbst wenn eine der beiden als Berichtsquelle angegeben ist, wird [!DNL Target] als Berichtsquelle für AP-Aktivitäten verwendet.
* **[!UICONTROL Automatisches Targeting]**: Erstellung und Aktivierung sind unabhängig von der auf Kontoebene ausgewählten Berichtsquelle zulässig. Automatische Targeting -Aktivitäten werden nicht unterstützt, wenn [!DNL Customer Journey Analytics] als Berichtsquelle für eine Aktivität ausgewählt ist. Wenn [!DNL Customer Journey Analytics] als Berichtsquelle für automatische Targeting-Aktivitäten angegeben ist, können [!DNL Target] oder [!DNL Analytics] als Berichtsquelle verwendet werden.
* **[!UICONTROL Automatische Zuordnung]**: Diese Aktivitäten können [!DNL Customer Journey Analytics] als Berichtsquelle verwenden. Siehe [Erstellen einer Aktivität, die  [!DNL Customer Journey Analytics]  als Berichtsquelle verwendet](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md#create-an-activity-that-uses-customer-journey-analytics-as-the-reporting-source).

Eine Matrix der unterstützten Aktivitäten finden Sie unter [Unterstützte Aktivitätstypen](/help/main/c-integrating-target-with-mac/a4t/a4t.md#section_F487896214BF4803AF78C552EF1669AA) für [!DNL Analytics] (A4T) und [Unterstützte Aktivitäten](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md#supported-activities) für [!DNL Customer Journey Analytics].

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-reporting.md}}
