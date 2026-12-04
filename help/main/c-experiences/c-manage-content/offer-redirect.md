---
keywords: Umleitungsangebot;Umleitungsangebot erstellen;HTML-Angebot hinzufügen;alle URL-Parameter bei der Umleitung übergeben
description: Erfahren Sie, wie Sie Umleitungsangebote erstellen, die Besucher zu einer anderen Seite senden, und wie Sie sie in -Aktivitäten anwenden.
title: Erstellen von Umleitungsangeboten
feature: Experiences and Offers
role: User
level: Intermediate
exl-id: b7b960cb-5057-455b-8fab-86dd37343a04
TQID: 'https://experienceleague.adobe.com/-kFkgCCbzb34aNAxW-Q1CqmyK9rETL0qVMQeEP9JtrY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1076'
ht-degree: 1%
---
# Erstellen von Umleitungsangeboten {#create-redirect-offers}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Umleitungsangebote erstellen, die Besucher an eine andere Seite senden, und wie Sie sie in Aktivitäten anwenden.

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>Konsultieren Sie den Implementierungsberater, bevor Sie Tests starten, die Umleitungsangebote verwenden.

Ein Umleitungsangebot sendet Besucher zu einer anderen Seite, anstatt Inhaltselemente innerhalb einer Seite zu ändern. Er eignet sich für den Vergleich zweier völlig unterschiedlicher Seiten, bei denen ein A/B-Test Seite A mit Seite B vergleicht. Die Aktivität **[!UICONTROL A/B-Test]** verfügt über zwei Erlebnisse: eine verweist auf die Standardseite A, und die andere verwendet ein Umleitungsangebot, um den Besucher auf Seite B zu senden.

Das Umleitungsangebot führt JavaScript-Code aus, der den Browser umleitet. Der Code verwendet die Methode `window.location.replace();`, sodass die Seite, von der der Besucher umgeleitet wird, nicht im Browser-Verlauf gespeichert wird. Besucher können daher weiterhin die Schaltfläche Zurück des Browsers verwenden. Um den Referrer-Wert der Landingpage zu übergeben, verwenden Sie ein HTML-Angebot anstelle eines Umleitungsangebots.

>[!NOTE]
>
>* Umleitungsangebote können auf der Seite **[!UICONTROL Angebote]** > **[!UICONTROL Code-Angebote]** oder im [formularbasierten Experience Composer](/help/main/c-experiences/form-experience-composer.md) erstellt werden. Sie können nicht in **[!UICONTROL Visual Experience Composer]** (VEC) erstellt oder angewendet werden, da Inhalte an den [!DNL Target] Anfragespeicherorten eingefügt werden, die für eine globale [!DNL Target]-Anfrage höchstwahrscheinlich nicht geeignet sind.
>
>* Umleitungsangebote können nicht in AJAX-Mboxes (`mboxUpdate`) verwendet werden.
>
>* Umleitungsangebote in Aktivitäten, die [**[!UICONTROL Analytics als Berichtsquelle]**](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T) verwenden, erfordern eine Implementierung, die die Mindestanforderungen erfüllt, und es gelten weitere wichtige Informationen. Siehe [Umleitungsangebote - A4T-FAQ](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md).
>
>* Informationen zum Einrichten eines Erlebnisses, das umgeleitet wird, finden Sie unter [Umleiten zu einer URL](/help/main/c-experiences/c-visual-experience-composer/redirect-offer.md#redirect-to-url).


## Umleitungs-URL und Optionen {#redirect-url-and-options}

Die URL und die Optionen eines Umleitungsangebots definieren, wohin Besucher gesendet werden und welche Informationen an die Zielseite weitergeleitet werden. Bei beiden Erstellungsverfahren auf dieser Seite werden sie verwendet.

Die Umleitungs-URL muss eine absolute URL sein.

>[!NOTE]
>
>Ein Umleitungsangebot verursacht eine Endlosschleife, wenn die Umleitungs-URL den Besucher ebenfalls für dieselbe Aktivität qualifiziert. Um die Schleife zu verhindern, fügen Sie einen Abfrageparameter zur Umleitungs-URL hinzu (z. B. `?redirect=true`) und überprüfen Sie dann in der Aktivitätszielgruppe oder in der Vorlagenregel, dass dieser Parameter nicht vorhanden ist. Der Besucher qualifiziert sich dann nach der Umleitung nicht erneut für die Aktivität.

Die folgenden Optionen passen ein Umleitungsangebot an:

* **[!UICONTROL Alle URL-Parameter einschließen]:** Gibt alle auf der vorherigen Seite vorhandenen URL-Parameter an die umgeleitete Seite weiter.

  Beispielsweise kann eine Umleitung von einer Männerseite zur Kategorieseite für Herren-Shirts die dynamischen Parameter der URL beibehalten, die verfolgt, ob Besucher die Website per E-Mail, Banneranzeige, Suchanzeige oder organisch erreicht haben. Wenn diese Option aktiviert ist, wird das Umleitungsangebot auf der Seite `https://www.mycompany.com/mens.html?emailId=123` automatisch zu `https://www.mycompany.com/mensShirts.html?emailId=123`, wenn nur `https://www.mycompany.com/mensShirts.html` in das URL-Feld eingegeben wurde.

* **[!UICONTROL Sitzungs-ID der Mbox weitergeben]:** Schließt `sessionId` automatisch in die Umleitung ein. Diese Option ist erforderlich, um zu einer anderen Domain umzuleiten, jedoch nur, wenn Klicks aus E-Mails oder von einer Domain zu einer anderen getestet werden. `sessionId` entspricht dem Cookie des Besuchers, sodass der Besucher weiterhin verfolgt wird und der richtige Inhalt angezeigt wird.

  Bei der Einrichtung von Erstanbieter- und Drittanbieter-Cookies muss die Sitzungs-ID der Mbox beim Wechsel von Domains nicht übergeben werden. Die ID bleibt im Drittanbieter-Cookie bestehen, sodass sie in der URL nicht erforderlich ist.

## Erstellen eines Umleitungsangebots über die Seite [!UICONTROL Code-Angebote] {#create-from-code-offers}

Ein auf der Seite **[!UICONTROL Code-Angebote]** erstelltes Umleitungsangebot sendet Besucher zu einer anderen Seite, um beispielsweise zwei völlig verschiedene Seiten in einem A/B-Test zu vergleichen.

1. Klicken Sie auf **[!UICONTROL Angebote]** und wählen Sie anschließend die Registerkarte **[!UICONTROL Code-Angebote]** aus.

1. Klicken Sie auf **[!UICONTROL Angebot erstellen]** > **[!UICONTROL Umleitungsangebot]**.

   ![Registerkarte „Code-Angebote“ auf der Seite „Angebote“, wobei das Menü „Angebot erstellen“ geöffnet und das Umleitungsangebot hervorgehoben ist](assets/offer_redirect_1.png)

1. Geben Sie einen beschreibenden Namen für das Angebot ein.

   Ein beschreibender Name hilft Benutzenden, das Angebot schnell in der Bibliothek **[!UICONTROL Assets]** zu finden.

1. (Bedingt) Wählen Sie für ein [[!DNL Target Premium] Konto](/help/main/c-intro/intro.md#premium) den [Arbeitsbereich](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#create-workspace) aus.

1. Geben Sie die absolute URL des Inhalts oder Ziels ein, zu dem umgeleitet werden soll.

1. Wählen Sie die Optionen zum Anpassen des Umleitungsangebots aus. Siehe [Umleitungs-URL und Optionen](#redirect-url-and-options).

   ![Das Dialogfeld „Umleitungsangebot erstellen“ mit den hervorgehobenen Feldern „Name“, &quot;Workspace&quot; und „Umleitungs-URL“, „Alle URL-Parameter einschließen“ und „Sitzungs-ID der Mbox übergeben“](assets/offer_redirect_2.png)

1. Klicken Sie auf **[!UICONTROL Erstellen]**.

## Erstellen eines Umleitungsangebots im [!UICONTROL formularbasierten Experience Composer] {#create-from-form-composer}

Ein Umleitungsangebot kann auch erstellt werden, während eine Aktivität im [formularbasierten Experience Composer](/help/main/c-experiences/form-experience-composer.md) erstellt wird, um die Besucher eines Standorts in dieser Aktivität auf eine andere Seite zu senden.

1. Wählen Sie beim Erstellen der Aktivität den Speicherort aus, um den Abschnitt **[!UICONTROL Inhalt]** anzuzeigen.

1. Klicken Sie auf die Dropdown-Liste **[!UICONTROL Inhalt]**, klicken Sie auf das Symbol **[!UICONTROL Weitere Aktionen]** ( Symbol ![Weitere Aktionen](/help/main/assets/icons/MoreSmallList.svg) ) und dann auf **[!UICONTROL Umleitungsangebot ändern]**.

   ![Inhaltsmenü eines Speicherorts im formularbasierten Experience Composer mit hervorgehobener Option „Umleitungsangebot ändern“](assets/offer_redirect_3.png)

1. Klicken Sie auf **[!UICONTROL Angebot erstellen]** > **[!UICONTROL Umleitungsangebot]**.

   ![Dialogfeld „Umleitungsangebot ändern“ mit hervorgehobenem Menü „Angebot erstellen“ und hervorgehobenem Umleitungsangebot](assets/offer_redirect_4.png)

1. Geben Sie einen beschreibenden Namen für das Angebot ein.

   Ein beschreibender Name hilft Benutzenden, das Angebot schnell in der Bibliothek **[!UICONTROL Assets]** zu finden.

1. Geben Sie die absolute URL des Inhalts oder Ziels ein, zu dem umgeleitet werden soll.

1. Wählen Sie die Optionen zum Anpassen des Umleitungsangebots aus. Siehe [Umleitungs-URL und Optionen](#redirect-url-and-options).

   ![Das Dialogfeld „Umleitungsangebot erstellen“ mit den hervorgehobenen Feldern „Name“, &quot;Workspace&quot; und „Umleitungs-URL“, „Alle URL-Parameter einschließen“ und „Sitzungs-ID der Mbox übergeben“](assets/offer_redirect_2.png)

1. Klicken Sie auf **[!UICONTROL Erstellen]**.

## Verwenden von Umleitungsangeboten in -Aktivitäten {#use-redirect-offers}

Umleitungsangebote werden mit dem [[!UICONTROL formularbasierten Experience Composer]](/help/main/c-experiences/form-experience-composer.md) angewendet, einer nicht visuellen Benutzeroberfläche zum Erstellen von Erlebnissen und Angeboten. Der Composer ist nützlich bei **[!UICONTROL A/B-Tests]**, **[!UICONTROL Erlebnis-Targeting]** (XT), **[!UICONTROL Automated Personalization]** (AP) und **[!UICONTROL Recommendations]**, wenn der **[!UICONTROL Visual Experience Composer]** nicht verfügbar oder praktisch ist, z. B. um Erlebnisse zu erstellen, die Umleitungsangebote verwenden. Umleitungsangebote können derzeit nicht in **[!UICONTROL Visual Experience Composer]** (VEC) angewendet werden.

1. Erstellen oder bearbeiten Sie eine Aktivität im **[!UICONTROL formularbasierten Experience Composer]**.

   Eine detaillierte schrittweise Anleitung finden Sie unter [Form-Based Experience Composer](/help/main/c-experiences/form-experience-composer.md).

1. Geben Sie den Speicherort an und fügen Sie ggf. Zielgruppenverfeinerungen hinzu.

1. Klicken Sie auf die Dropdown-Liste **[!UICONTROL Inhalt]**, klicken Sie auf das Symbol **[!UICONTROL Weitere Aktionen]** ( Symbol ![Weitere Aktionen](/help/main/assets/icons/MoreSmallList.svg) ) und dann auf **[!UICONTROL Umleitungsangebot ändern]**.

   ![Inhaltsmenü eines Speicherorts im formularbasierten Experience Composer mit hervorgehobener Option „Umleitungsangebot ändern“](assets/offer_redirect_3.png)

1. Wählen Sie das Umleitungsangebot im Dialogfeld **[!UICONTROL Umleitungsangebot ändern]** aus und klicken Sie dann auf **[!UICONTROL Hinzufügen]**.

   ![Dialogfeld „Umleitungsangebot ändern“ mit einem ausgewählten Umleitungsangebot und der Schaltfläche Hinzufügen](assets/offer_redirect_5.png)

1. Schließen Sie die Konfiguration der Aktivität ab.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-offer-redirect.md}}
