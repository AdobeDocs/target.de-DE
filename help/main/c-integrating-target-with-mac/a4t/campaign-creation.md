---
keywords: a4t; A4T; Analytics als Berichtsquelle für Target
description: Erfahren Sie, wie Sie eine Aktivität in Adobe [!DNL Target] konfigurieren, die Adobe Analytics als Berichtsquelle (A4T) verwendet.
title: Erstellen einer Aktivität mit Analytics als Berichtsquelle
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
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '663'
ht-degree: 9%
---
# Erstellen einer Aktivität mit Analytics als Berichtsquelle {#create-a4t-activity}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie eine Aktivität in [!DNL Adobe Target] erstellen, die [!DNL Adobe Analytics] als Berichtsquelle (A4T) verwendet.

>[!ENDSHADEBOX]

Eine Aktivität in [!DNL Adobe Target] kann [!DNL Adobe Analytics] als Berichtsquelle (A4T) verwenden. Das Erstellen einer solchen Aktivität ähnelt dem Einrichten einer regulären [!DNL Target]-Aktivität, mit einigen wichtigen Unterschieden. Beispielsweise kann ein Segment für das Reporting nicht ausgewählt werden, während die Aktivität erstellt wird, da alle in [!DNL Analytics] verfügbaren Segmente angewendet werden können, wenn ein Bericht angezeigt wird.

## Bevor Sie beginnen {#before-you-begin}

Bevor Sie eine Aktivität einrichten, die [!DNL Analytics] als Berichtsquelle verwendet, legen Sie das Ziel der Aktivität fest, z. B. die Verbesserung des Umsatzes pro Besucher (RPV) oder die Erhöhung der Klicks auf den Warenkorb. Wählen Sie eine finale Erfolgsmetrik für die Aktivität aus. In [!DNL Analytics] können jederzeit weitere Metriken ausgewählt werden. Eine bestimmte Metrik, auf die sich der Test voraussichtlich auswirken wird, muss jedoch noch angegeben werden.

## Zu beachten {#a4t-activity-considerations}

Die folgenden Punkte beschreiben, wie sich eine A4T-Aktivität von einer regulären Aktivität unterscheidet.

### Aktivitätsname

* Ein Aktivitätsname darf nicht das Zeichen &quot;%&quot; enthalten, wenn [!DNL Analytics] als Berichtsquelle verwendet wird.
* Derselbe Aktivitätsname darf nicht für zwei Aktivitäten aus separaten [Arbeitsbereichen](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) verwendet werden, die A4T-Berichte verwenden.

### Aktivitätsziel {#activity-goal}

Jede Aktivität erfordert eine Erfolgsmetrik als Ziel. Das Ziel ist die Konversionsaktivität, die eine erfolgreiche Aktivität signalisiert. Führen Sie als Best Practice niemals einen Test durch, ohne das Ziel einer bestimmten Verbesserung zu haben. Das Festlegen eines Ziels verhindert nicht die Verwendung einer anderen Metrik, wenn die Testergebnisse ausgewertet werden. Das Ziel ist jedoch eine Erinnerung an das eine, was mit der Aktivität zu verbessern.

Eine benutzerdefinierte [!DNL Target]-basierte Metrik kann an [!DNL Analytics] gesendet werden, anstatt nur auf [!DNL Analytics] Daten angewiesen zu sein. Beispielsweise kann das Klicken auf eine Seite, die von [!DNL Analytics] normalerweise nicht verfolgt wird, überwacht werden. Diese benutzerdefinierte Metrik wird vom Server [!DNL Target] automatisch an [!DNL Analytics] gesendet und als Metrik &quot;[!DNL Target] Konversion“ in der Metrikauswahl in [!DNL Analytics] angezeigt. Die [!DNL Target]-Konversionsmetrik ist leer, wenn [!DNL Analytics]-Metriken verwendet werden.

### Besucher nach dem Ziel

Der Besucher bleibt auch nach Erreichen des Ziels in der Aktivität. Der Besucher sieht weiterhin den Aktivitätsinhalt, wird jedoch nicht als neuer Aktivitätseintrag gezählt.

### Zielgruppen für Berichte

Wenn eine Aktivität eingerichtet wird, nachdem [!DNL Analytics] als Berichtsquelle festgelegt wurde, gibt es keine Option zum Einrichten von Zielgruppen für das Reporting. [!DNL Analytics] Segmente sind im Bericht zu [!DNL Target] Aktivitäten verfügbar.

## Erstellen der Aktivität {#create-activity}

Mit den folgenden Schritten wird eine Aktivität erstellt, deren Reporting auf [!DNL Analytics]-Daten basiert. Die A4T-Benennungsregeln finden Sie unter [Überlegungen](#a4t-activity-considerations).

1. Klicken Sie auf **[!UICONTROL Aktivität erstellen]**.

1. Wählen Sie den Aktivitätstyp aus und beginnen Sie mit der Einrichtung der Aktivität.

   Informationen zum Erstellen einer **[!UICONTROL automatischen Zuordnungs]**- oder **[!UICONTROL automatischen Targeting]**-Aktivität finden Sie unter [A4T-Unterstützung für automatische Zuordnungs- und automatische Targeting-Aktivitäten](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md).

1. Wählen Sie im Schritt **[!UICONTROL Einstellungen]** des Flusses für die Aktivitätserstellung **[!UICONTROL Adobe Analytics]** aus und geben Sie die Firma an.
   ![](assets/campaign_creation_1.png)

1. Wählen Sie eine Report Suite aus.

   Es können alle Report Suites ausgewählt werden, die in [!DNL Analytics] verfügbar sind. Die Report Suite definiert, wo die erfassten Daten verfügbar sind. Virtual Report Suites sind nicht in der Report Suite-Liste enthalten.

   +++ Fehlerbehebung bei der Report Suite-Auswahl

   **Es sind keine Report Suites verfügbar, obwohl das Konto ordnungsgemäß eingerichtet ist.** Firma [!DNL Analytics] überprüfen. Wenn das Konto [!DNL Adobe Experience Cloud] an mehr als ein [!DNL Analytics] Unternehmen gebunden ist, melden Sie sich von [!DNL Target] ab und melden Sie sich unter dem richtigen Unternehmen bei [!DNL Analytics] an. Kehren Sie dann zu [!DNL Target] zurück, und die Report Suites werden geladen.

   **Die erwartete Report Suite wird nicht aufgelistet.** Nur Report Suites, die für die Verbindung mit [!DNL Target] bereitgestellt wurden, sind zur Auswahl verfügbar. Melden Sie sich zuerst ab und wieder bei [!DNL Adobe Experience Cloud] an und versuchen Sie es dann erneut. Wenn eine oder mehrere Report Suites noch in der Liste fehlen, [wenden Sie sich an die Kundenunterstützung](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

   +++

1. Geben Sie den Tracking-Server an. Siehe [Analytics-Tracking-Server verwenden](/help/main/c-integrating-target-with-mac/a4t/analytics-tracking-server.md#analytics-tracking-server).

1. Definieren Sie das Erlebnis.

1. Legen Sie das Aktivitätsziel fest. Es können alle [!DNL Analytics] Metriken ausgewählt werden, die im Metrikselektor [!DNL Analytics] verfügbar sind. Weitere Informationen finden Sie unter [Aktivitätsziel](#activity-goal).

1. Klicken Sie auf **[!UICONTROL „Speichern“]**.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-campaign-creation.md}}
