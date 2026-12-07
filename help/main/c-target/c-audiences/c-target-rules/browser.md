---
keywords: Browseroptionen; Typ; Browsertyp; Browsersprache; Sprache; Version; Browserversion
description: Erfahren Sie, wie Sie in [!DNL Adobe Target] Zielgruppen erstellen, um Benutzende anzusprechen, die beim Besuch Ihrer Seite einen bestimmten Browser oder bestimmte Browser-Optionen verwenden.
title: Kann ich Besuchende nach Browser-Typ auswählen?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 8420bbe3-b58a-4ddb-89bb-0265dab6b5fc
TQID: https://experienceleague.adobe.com/D7cLw1OVT61u8SgkjpzEvWylcX1uz14Ia4rf8jAJyXs
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 8f73984fe921e25296d5b7d30f186936c127a3ea
workflow-type: tm+mt
source-wordcount: '831'
ht-degree: 21%
---
# [!UICONTROL Browser] {#browser}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Besuchende in einer Zielgruppe anhand des von ihnen verwendeten Browsers, der Sprache oder der Version ansprechen oder ausschließen und wie die iPad- und iPhone-Attribute aktualisiert wurden.

>[!ENDSHADEBOX]

Die Kategorie [!UICONTROL Browser] des Audience Builders richtet sich an Benutzende, die beim Besuch einer Seite einen bestimmten Browser oder bestimmte Browser-Optionen verwenden. Die folgenden Browser können als Ziel ausgewählt werden:

* **[!UICONTROL Chrome]**
* **[!UICONTROL Firefox]**
* **[!UICONTROL Safari]**
* **[!UICONTROL Internet Explorer]**
* **[!UICONTROL Microsoft Edge]**
* **[!UICONTROL Oper]**
* [!DNL iPad]
* [!DNL iPhone]

## Auswählen, wie Browser ausgewählt werden {#how-to-target}

Es gibt zwei Möglichkeiten, Browser als Ziel auszuwählen.

### Vorkonfigurierte Zielgruppe {#pre-built-audience}

Verwenden Sie die vordefinierte Zielgruppe, um nur Besucher anzusprechen, die einen bestimmten Browser verwenden, um die Website zu besuchen. Für eine [!DNL Chrome]-Erweiterung sollten Sie beispielsweise nur [!DNL Chrome] Benutzer als Ziel auswählen.

Wählen Sie beim Einrichten der Aktivität den Browser aus der Dropdown-Liste aus. Diese Option richtet die Aktivität nur auf Besucher aus, die den angegebenen Browser verwenden.

![Chrome-Zielbenutzer](/help/main/c-target/c-audiences/c-target-rules/assets/target-chrome.png)

### Benutzerdefinierte Regel für Browserzielgruppe {#customized-rule}

Eine benutzerdefinierte Zielgruppe richtet sich an mehrere Browser oder richtet Regeln oder Ausschlüsse für bestimmte Browser, Browser-Versionen oder Browser-Sprachen ein. Diese Funktion bietet eine erhebliche Flexibilität beim Targeting von Aktivitäten auf der Grundlage von Browser-Attributen.

1. Klicken Sie in der [!DNL Target]-Benutzeroberfläche auf **[!UICONTROL Zielgruppen]** > **[!UICONTROL Zielgruppe erstellen]**.

1. Benennen Sie die Zielgruppe und fügen Sie eine optionale Beschreibung hinzu.

1. Ziehen Sie **[!UICONTROL Browser]** per Drag-and-Drop in den Audience Builder-Bereich.

   ![Regeln > Browser](assets/target_browser.png)

1. Klicken Sie auf **[!UICONTROL Select]** und wählen Sie dann eine der folgenden Optionen aus. Weitere Informationen finden Sie unter [Browseroptionen](#browser-options).

   * **Typ:** Schließen Sie einen bestimmten Browser ein oder aus.
   * **Sprache:** Wählen Sie bestimmte Browser, die bestimmte Sprachen verwenden sollen, aus oder schließen Sie sie aus.
   * **Version:** Schließen Sie bestimmte Browserversionen ein oder aus.

1. (Optional) Richten Sie zusätzliche Regeln für die Zielgruppe ein.

1. Klicken Sie auf **[!UICONTROL Fertig]**.

Das folgende Beispiel zeigt eine Zielgruppe, die [!DNL Microsoft Edge] Benutzer in den Versionen 91 oder 92 enthält:

![Target Edge 91 oder 92](assets/target_edge.png)

## Browser-Optionen {#browser-options}

Targeting oder Ausschließen von Aktivitätsteilnehmern basierend auf ihrem Browser-Typ, ihrer Sprache oder ihrer Version. Mehrfachoptionen sind mit einem ODER verbunden.

| Option | Verwenden Sie ihn, um | Benutzer |
| --- | --- | --- |
| **[!UICONTROL Typ]** | Schließen Sie einen bestimmten Browser als Ziel ein oder aus. Wählen Sie einen oder mehrere Browser aus. | **[!UICONTROL Gleich]** bezieht sich auf die ausgewählten Browser. **[!UICONTROL Ist nicht gleich]** Schließt die ausgewählten Browser aus. |
| **[!UICONTROL Sprache]** | Schließen Sie bestimmte Browserversionen, die spezifische Sprachen verwenden, als Ziel ein oder aus. Wählen Sie eine oder mehrere Sprachen aus. | **[!UICONTROL Gleich]** bezieht sich auf die ausgewählten Browser-Sprachen. **[!UICONTROL Ist nicht gleich]** Schließt die ausgewählten Browser-Sprachen aus. |
| **[!UICONTROL Version]** | Schließen Sie bestimmte Browserversionen als Ziel ein oder aus. | **[!UICONTROL Gleich]**, **[!UICONTROL Ist nicht gleich]**, **[!UICONTROL Ist größer als]**, **[!UICONTROL Ist größer oder gleich]**, **[!UICONTROL Ist kleiner als]** und **[!UICONTROL Ist kleiner oder gleich]** |

### Sprache {#language}

Wenn ein Angebot beispielsweise nur auf Englisch verfügbar ist, wählen Sie Browser mit englischer Sprache als Zielsprache aus. Wenn für eine Seite kein Doppelbyte-Modus aktiviert ist, schließen Sie Browser aus, die auf ostasiatische Sprachen eingestellt sind.

In Fällen, in denen die Sprache wichtiger als der Standort ist, bietet das Ein- oder Ausschließen von Browsersprachen eine zielgerichtetere Besucheransprache als die geografisch basierte Kundenansprache. Um beispielsweise einen Artikel in englischer Sprache anzubieten, wählen Sie entweder englischsprachige Länder oder englischsprachige Target-Browser aus. Wenn Sie den Browser als Ziel einschließen, steht der Artikel Personen zur Verfügung, die Englisch verstehen, sich jedoch in Ländern befinden, in denen Englisch nicht die Hauptsprache ist.

Die folgenden Browser-Sprachen können angesprochen oder ausgeschlossen werden: Englisch, Französisch, Deutsch, Japanisch, Koreanisch, Portugiesisch, Russisch, Spanisch und Traditionelles Chinesisch.

### Version {#version}

Wenn eine Seite beispielsweise in [!DNL Internet Explorer] Version 11 oder früher nicht korrekt angezeigt wird, erstellen Sie eine Zielgruppe, die diese Versionen ausschließt. Richten Sie eine Regel ein, bei der der Browser-Typ [!DNL Internet Explorer] entspricht, und fügen Sie eine zweite Regel hinzu, bei der die Version kleiner oder gleich 11 ist.

Es können nur Hauptversionen in das Textfeld eingegeben werden. Die angegebene Version enthält alle kleineren Versionen dieser Version. Wenn beispielsweise Version 10 angegeben ist, werden auch Besucher in Version 10.1 einbezogen.

### Zielgruppen, die mithilfe der [!DNL Target]-Benutzeroberfläche erstellt wurden {#ui}

Die folgenden Einstellungen können in Zukunft verwendet werden:

* **Für Browser-Übereinstimmungen[!DNL Apple]**: **[!UICONTROL Mobile]** > **[!UICONTROL Geräteanbieter]** **[!UICONTROL Stimmt überein]** [!DNL Apple]

  ![Apple](/help/main/r-release-notes/assets/apple.png)

* **Für Browser stimmt überein mit Tablet**: **[!UICONTROL Mobile]** > **[!UICONTROL ist Tablet]** > **[!UICONTROL true]**

  ![Mobil ist Tablet](/help/main/r-release-notes/assets/is-tablet.png)

* **Für Browser stimmt überein mit iPad**: **[!UICONTROL Mobile]** > **[!UICONTROL Gerätemarketing-Name]** **[!UICONTROL stimmt überein mit]** [!DNL iPad] mit einem Und-Container mit **[!UICONTROL Mobile]** > **[!UICONTROL Ist Tablet]** ist [!DNL true]

  ![iPad](/help/main/r-release-notes/assets/ipad.png)

* **Für Browser stimmt überein mit iPhone**: **[!UICONTROL Mobile]** > **[!UICONTROL Geräte-Marketing-Name]** **[!UICONTROL stimmt überein mit]** [!DNL iPhone] mit einem Und-Container mit **[!UICONTROL Mobile]** > **[!UICONTROL Ist Mobiltelefon]** ist [!DNL true]

  ![iPhone](/help/main/r-release-notes/assets/iphone.png)

Viele andere Einstellungen sind möglich, z. B. wenn Bedingungen negiert werden. Beispiele für negierte Bedingungen sind:

* **Für Browser stimmt nicht mit iPhone überein**: **[!UICONTROL Mobile]** > **[!UICONTROL Geräteanbieter]** **[!UICONTROL stimmt nicht überein mit]** **[!UICONTROL Apple]** mit einem ODER-Container mit **[!UICONTROL Mobile]** > **[!UICONTROL Ist Mobiltelefon]** ist **[!UICONTROL falsch]**

  ![Kein Mobiltelefon](/help/main/r-release-notes/assets/mobile-phone-false.png)

* **Für Browser stimmt nicht mit iPad überein**: **[!UICONTROL Mobile]** > **[!UICONTROL Geräteanbieter]** **[!UICONTROL stimmt nicht überein mit]** **[!UICONTROL Apple]** mit einem ODER-Container mit **[!UICONTROL Mobile]** > **[!UICONTROL Ist Tablet]** ist **[!UICONTROL falsch]**

  ![Nicht Tablet](/help/main/r-release-notes/assets/tablet-false.png)

### Zielgruppen, die mithilfe von Profilskripten erstellt wurden {#profile-scripts}

Wenn `user.browserType` in veralteten [!DNL Target Classic] Zielgruppen oder in Profilskripten verwendet wird, nehmen Sie die folgenden Änderungen vor:

* **BrowserType ist iPhone:** Ersetzen Sie `user.browserType=="iphone"` durch `profile.mobile.deviceVendor == "Apple" && profile.mobile.isMobilePhone`.
* **BrowserType ist nicht iPhone:** Ersetzen Sie `user.browserType!="iphone"` durch `profile.mobile.deviceVendor != "Apple" || !profile.mobile.isMobilePhone`.
* **BrowserType ist iPad:** Ersetzen Sie `user.browserType=="ipad"` durch `profile.mobile.deviceVendor == "Apple" && profile.mobile.isTablet`.
* **BrowserType ist nicht iPad:** Ersetzen Sie `user.browserType!="ipad"` durch `profile.mobile.deviceVendor != "Apple" || !profile.mobile.isTablet`.

## Schulungsvideo {#training-video}

+++ Erstellen von Zielgruppen

Dieses Video enthält Informationen zur Verwendung von Zielgruppenkategorien:

* Erstellen von Zielgruppen
* Festlegen von Zielgruppenkategorien

>[!VIDEO](https://video.tv.adobe.com/v/3507777?captions=ger)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-browser.md}}
