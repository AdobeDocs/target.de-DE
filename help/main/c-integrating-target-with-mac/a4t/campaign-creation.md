---
keywords: a4t; A4T; Analytics als Berichtsquelle für Target
description: Erfahren Sie, wie Sie eine Aktivität in Adobe [!DNL Target] konfigurieren, die Adobe Analytics als Berichtsquelle (A4T) verwendet.
title: Wie erstelle ich eine Aktivität, die A4T verwendet?
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 6a09764a-8bf1-4f69-b871-fb23136f933e
TQID: 'https://experienceleague.adobe.com/7fdf22c0HzpPYQbKgGjHEy23oJQsjQTJpfqy93mG1kI'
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
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '666'
ht-degree: 24%
---
# Erstellen einer Aktivität mit Analytics als Berichtsquelle

Sie können eine Aktivität in [!DNL Adobe Target] so konfigurieren, dass [!DNL Adobe Analytics] als Berichtsquelle (A4T) verwendet wird.

Bevor Sie eine Aktivität einrichten, die [!DNL Analytics] als Berichtsquelle verwendet, legen Sie das Ziel der Aktivität fest, z. B. die Steigerung des Umsatzes pro Besucher (Revenue per Visitor, RPV) oder die Steigerung der Klicks auf Ihren Warenkorb. Wählen Sie eine finale Erfolgsmetrik für die Aktivität aus. Sie können in [!DNL Analytics] zwar jederzeit weitere Metriken auswählen, müssen aber dennoch eine bestimmte Metrik angeben, auf die sich dieser Test voraussichtlich auswirken wird.

## Erstellen der Aktivität

Das Erstellen einer [!DNL Target]-Aktivität, die [!DNL Analytics] als Berichtsquelle verwendet, ähnelt dem Einrichten einer regulären [!DNL Target]-Aktivität, mit einigen wichtigen Unterschieden. Sie können beispielsweise beim Erstellen der Aktivität kein Segment für das Reporting auswählen, da alle in [!DNL Analytics] verfügbaren Segmente beim Anzeigen eines Berichts angewendet werden können.

1. Klicken Sie auf **[!UICONTROL Aktivität erstellen]**.

   >[!NOTE]
   >
   >Ein Aktivitätsname darf nicht das Zeichen &quot;%&quot; enthalten, wenn [!DNL Analytics] als Berichtsquelle verwendet wird.
   >
   >Verwenden Sie nicht denselben Aktivitätsnamen für zwei Aktivitäten aus separaten [Arbeitsbereichen](/help/main/administrating-target/c-user-management/property-channel/property-channel.md), die A4T-Berichte verwenden.

1. Wählen Sie den Aktivitätstyp aus und beginnen Sie mit der Einrichtung der Aktivität.

   Wenn Sie eine [!UICONTROL Aktivität mit automatisierter Zuordnung] oder [!UICONTROL automatischem Targeting] erstellen möchten, finden Sie weitere Informationen unter [A4T-Unterstützung für Aktivitäten mit automatisierter Zuordnung und automatischem Targeting](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md).

1. Wenn Sie zum Abschnitt **[!UICONTROL Einstellungen]** des Arbeitsablaufs für die Erstellung von Aktivitäten gelangen, wählen Sie **[!UICONTROL Adobe Analytics]** aus und geben Sie Ihr Unternehmen an.
1. Wählen Sie eine Report Suite aus.

   Sie können jede Report Suite auswählen, die Ihnen in [!DNL Analytics] zur Verfügung steht. Die Report Suite definiert, wo die erfassten Daten verfügbar sind. Virtual Report Suites sind nicht in der Report Suite-Liste enthalten.

   Beim Auswählen der Report Suite kann es vorkommen, dass Ihnen zwei Fehler gemeldet werden:

   * Sie erhalten die Fehlermeldung, dass keine Report Suites verfügbar sind, obwohl Ihr Konto korrekt eingerichtet ist.

     Überprüfen Sie Ihre [!DNL Analytics] Firma. Wenn Ihr [!DNL Adobe Experience Cloud]-Konto an mehr als ein [!DNL Analytics]-Unternehmen gebunden ist, melden Sie sich von [!DNL Target] ab und melden Sie sich unter dem richtigen Unternehmen bei [!DNL Analytics] an. Kehren Sie dann zu [!DNL Target] zurück, und die Report Suites werden geladen.

   * Die Report Suite wird nicht wie erwartet angezeigt.

     Nur Report Suites, die für die Verbindung mit [!DNL Target] bereitgestellt wurden, sind zur Auswahl verfügbar. Wenn die erwarteten Report Suites nicht angezeigt werden, versuchen Sie zunächst, sich abzumelden und sich wieder bei [!DNL Adobe Experience Cloud] anzumelden, um es erneut zu versuchen.

   Wenn mindestens eine Report Suite noch in der Liste fehlt, [wenden Sie sich an die Kundenunterstützung](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

1. Legen Sie den Trackingserver fest.

   Siehe [Verwenden eines Analytics-Tracking-Servers](/help/main/c-integrating-target-with-mac/a4t/analytics-tracking-server.md#task_72077BA7E93C4A65A715A18F32228823).

1. Definieren Sie das Erlebnis.
1. Legen Sie das Aktivitätsziel fest.

   Sie müssen eine Erfolgsmetrik auswählen, die als Ziel für jede Aktivität verwendet werden soll. Ihr Aktivitätsziel ist die Konversionsaktivität, die eine erfolgreiche Aktivität signalisiert. Die Best Practice ist, niemals einen Test ohne ein Ziel durchzuführen, das auf eine bestimmte Art und Weise verbessert werden soll. Sie können jede beliebige [!DNL Analytics] Metrik auswählen, die in der Metrikauswahl [!DNL Analytics] verfügbar ist.

   >[!NOTE]
   >
   >Sie können eine benutzerdefinierte Target-basierte Metrik an [!DNL Analytics] senden, anstatt sich nur auf [!DNL Analytics] Daten zu verlassen. Sie können beispielsweise das Klicken auf eine Seite überwachen, was normalerweise nicht von [!DNL Analytics] verfolgt wird. Diese benutzerdefinierte Metrik wird vom Server [!DNL Target] automatisch an [!DNL Analytics] gesendet und in der Metrikauswahl in [!DNL Analytics] als Konversionsmetrik &quot;[!DNL Target]&quot; angezeigt. Die [!DNL Target]-Konversionsmetrik ist leer, wenn Sie [!DNL Analytics]-Metriken verwenden.

   Das Festlegen eines Ziels bedeutet nicht, dass Sie bei der Bewertung von Testergebnissen keine andere Metrik verwenden können. Das Ziel ist jedoch eine Erinnerung an den einen Aspekt, den Sie durch die Aktivität verbessern möchten.

   Der Besucher bleibt nach Erreichen des Ziels in der Aktivität. Der Besucher sieht weiterhin den Aktivitätsinhalt, wird jedoch nicht als neuer Aktivitätseintrag gezählt.

   >[!NOTE]
   >
   >Beim Einrichten einer Aktivität nach der Einrichtung von [!DNL Analytics] als Berichtsquelle gibt es keine Option zum Einrichten von Zielgruppen für die Berichterstellung. [!DNL Analytics] Segmente sind im Bericht zu [!DNL Target] Aktivitäten verfügbar.

1. Klicken Sie auf **[!UICONTROL Speichern]**.

## A4T- und automatische Zuordnungs- und automatische Targeting-Aktivitäten

Weitere Informationen finden Sie unter [A4T-Unterstützung für Aktivitäten der automatischen Zuordnung und des automatischen Targetings](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md).

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-campaign-creation.md}}
