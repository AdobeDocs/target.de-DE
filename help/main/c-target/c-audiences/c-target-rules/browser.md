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
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1117'
ht-degree: 35%
---
# [!UICONTROL Browser]

Sie können Benutzer, die einen speziellen Browser oder spezielle Browseroptionen beim Besuch Ihrer Seite verwenden, als Ziel auswählen.

Die folgenden Browser können als Ziel ausgewählt werden:

* **[!UICONTROL Chrome]**
* **[!UICONTROL Firefox]**
* **[!UICONTROL Safari]**
* **[!UICONTROL Internet Explorer]**
* **[!UICONTROL Microsoft Edge]**
* **[!UICONTROL Oper]**
* [!DNL iPad]
* [!DNL iPhone]

>[!IMPORTANT]
>
>Seit Einführung von [!DNL Target] Standard/Premium 24.3.1 (4.-6. März 2024) wurden integrierte Zielgruppen, die mit der Target-Benutzeroberfläche erstellt wurden, wie z. B. `Browser:iPad` und `Browser:iPhone`, aktualisiert, um eine ordnungsgemäße Zielgruppenbestimmung für [!DNL iPad] und [!DNL iPhone] mit `profile.mobile.deviceVendor`, `profile.mobile.isMobilePhone` und `profile.mobile.isTablet` durchzuführen.
>
>Diese Aktualisierung erfordert keine Maßnahmen auf Kundenseite. Die Beschriftungen in der [!DNL Target]-Benutzeroberfläche werden in Zukunft geändert und in den [[!DNL Target] Versionshinweisen (aktuell)](/help/main/r-release-notes/release-notes.md) angekündigt, sobald diese Änderungen vorgenommen werden.
>
>Informationen zu Problemumgehungseinstellungen finden Sie unten unter [Aktualisierungen für [!DNL iPad] und [!DNL iPhone] in [!UICONTROL Browser]-Zielgruppenattributen (30. April 2024)](#updates).

Es gibt zwei Möglichkeiten, Browser auszurichten:

* **Vordefinierte Zielgruppe:** Verwenden Sie diesen Typ, wenn Sie nur Besucher ansprechen möchten, die für den Besuch auf Ihrer Site einen speziellen Browser verwenden. Wenn Sie beispielsweise eine Erweiterung [!DNL Chrome] anbieten, richten Sie sich an nur [!DNL Chrome] Benutzende.

  1. Wählen Sie beim Einrichten Ihrer Aktivität den Browser aus der Dropdown-Liste aus.

     Diese Option richtet die Aktivität nur auf Besucher aus, die den angegebenen Browser verwenden.

     ![Chrome-Zielbenutzer](/help/main/c-target/c-audiences/c-target-rules/assets/target-chrome.png)

* **Benutzerdefinierte Browser-Zielgruppenregel:** Mit einer benutzerdefinierten Zielgruppe können Sie mehrere Browser als Ziel auswählen oder Regeln oder Ausschlüsse für bestimmte Browser, Browser-Versionen oder Browser-Sprachen einrichten. Diese Funktion bietet eine erhebliche Flexibilität beim Targeting von Aktivitäten auf der Grundlage von Browser-Attributen.

  1. Klicken Sie in der [!DNL Target]-Benutzeroberfläche auf **[!UICONTROL Zielgruppen]** > **[!UICONTROL Zielgruppe erstellen]**.
  1. Benennen Sie die Zielgruppe und fügen Sie eine optionale Beschreibung hinzu.
  1. Ziehen Sie **[!UICONTROL Browser]** per Drag-and-Drop in den Audience Builder.

     ![Regeln > Browser](assets/target_browser.png)

  1. Klicken Sie auf **[!UICONTROL Auswählen]** und wählen Sie anschließend eine der folgenden Optionen aus:

     * **Typ:** Schließen Sie einen bestimmten Browser ein oder aus. Weitere Informationen finden Sie unter [Typ](/help/main/c-target/c-audiences/c-target-rules/browser.md#section_6ADC758F23F145B3A310151546D83D56).
     * **Sprache:** Wählen Sie bestimmte Browser, die bestimmte Sprachen verwenden sollen, aus oder schließen Sie sie aus. Weitere Informationen finden Sie unter [Sprache](/help/main/c-target/c-audiences/c-target-rules/browser.md#section_7520D1AA464A45A6843EABE2D2B431A1).
     * **Version:** Schließen Sie bestimmte Browserversionen ein oder aus. Weitere Informationen finden Sie unter [Version](/help/main/c-target/c-audiences/c-target-rules/browser.md#section_37CC8CE45DA04E8682AE6388321BA6EF).

  1. (Optional) Richten Sie zusätzliche Regeln für die Zielgruppe ein.
  1. Klicken Sie auf **[!UICONTROL Fertig]**.

  Das folgende Beispiel zeigt eine Zielgruppe, die [!DNL Microsoft Edge] Benutzer in den Versionen 91 oder 92 enthält:

  ![Target Edge 91 oder 92](assets/target_edge.png)

## Browser-Optionen {#concept_221D8EEF53CC45AEACEB17CF336A3658}

Wählen Sie Aktivitätsteilnehmer basierend auf ihrem Browsertyp, ihrer Sprache oder Version als Zielgruppe aus oder schließen Sie sie aus.

### Typ {#section_6ADC758F23F145B3A310151546D83D56}

Schließen Sie einen bestimmten Browser als Ziel ein oder aus.

Wählen Sie **[!UICONTROL Typ]** und entscheiden Sie, ob gleich oder nicht gleich.

* **[!UICONTROL Gleich]**: Targeting der ausgewählten Browser.
* **[!UICONTROL Ist nicht gleich]**: Ausgewählte Browser ausschließen.

Wählen Sie einen oder mehrere Browser aus. Mehrfachoptionen sind mit einem ODER verbunden.

### Sprache {#section_7520D1AA464A45A6843EABE2D2B431A1}

Schließen Sie bestimmte Browserversionen, die spezifische Sprachen verwenden, als Ziel ein oder aus.

Wenn zum Beispiel ein Angebot nur auf Englisch verfügbar ist, können Sie Browser als Ziel einschließen, deren Sprache auf Englisch festgelegt ist. Oder wenn Ihre Seite keine Doppel-Byte-Zeichen unterstützt, können Sie Browser ausschließen, die für asiatische Sprachen eingestellt sind.

In Fällen, in denen die Sprache wichtiger als der Standort ist, bietet das Ein- oder Ausschließen von Browsersprachen eine zielgerichtetere Besucheransprache als die geografisch basierte Kundenansprache. Wenn Sie zum Beispiel einen auf Englisch geschriebenen Artikel anbieten, können Sie entweder englischsprachige Länder oder Länder, deren Sprache auf Englisch festgelegt ist, als Ziel einschließen. Wenn Sie den Browser als Ziel einschließen, steht der Artikel Personen zur Verfügung, die Englisch verstehen, sich jedoch in Ländern befinden, in denen Englisch nicht die Hauptsprache ist.

Wählen Sie **[!UICONTROL Sprache]** aus und entscheiden Sie dann, ob gleich oder nicht gleich.

* **[!UICONTROL Gleich]**: Wählen Sie die ausgewählten Browser-Sprachen aus.
* **[!UICONTROL Ist nicht gleich]**: Ausgewählte Browser-Sprachen ausschließen.

Wählen Sie eine oder mehrere Sprachen aus. Mehrfachoptionen sind mit einem ODER verbunden.

Folgende Browsersprachen können als Ziel ein- oder ausgeschlossen werden.

* Englisch
* Französisch
* Deutsch
* Japanisch
* Koreanisch
* Portugiesisch
* Russisch
* Spanisch
* Traditionelles Chinesisch

### Version {#section_37CC8CE45DA04E8682AE6388321BA6EF}

Schließen Sie bestimmte Browserversionen als Ziel ein oder aus.

Wenn Ihre Seite beispielsweise in [!DNL Internet Explorer] Version 11 oder früher nicht korrekt angezeigt wird, können Sie eine Zielgruppe erstellen, die diese Versionen ausschließt. In diesem Fall würden Sie eine Regel einrichten, bei der der Browser-Typ [!DNL Internet Explorer] entspricht, und eine zweite Regel hinzufügen, bei der die Version kleiner oder gleich 11 ist.

Wählen Sie **[!UICONTROL Version]** und anschließend einen Betreiber aus:

* **[!UICONTROL Gleich]**
* **[!UICONTROL Ist nicht gleich]**
* **[!UICONTROL Ist größer als]**
* Größer als oder gleich
* **[!UICONTROL Ist kleiner als]**
* **[!UICONTROL Ist kleiner oder gleich]**

Geben Sie die Versionsnummer ein. Es können nur Hauptversionen in das Textfeld eingegeben werden. Die angegebene Version enthält alle kleineren Versionen dieser Version. Wenn Sie beispielsweise Version 10 angeben, werden auch Besucher in Version 10.1 einbezogen.

Mehrfachoptionen sind mit einem ODER verbunden.

## Schulungsvideo: Erstellen von Zielgruppen ![Tutorial-Badge](/help/main/assets/tutorial.png)

Dieses Video enthält Informationen zur Verwendung von Zielgruppenkategorien.

* Erstellen von Zielgruppen
* Festlegen von Zielgruppenkategorien

>[!VIDEO](https://video.tv.adobe.com/v/3507777?captions=ger)

## Aktualisierungen für [!DNL iPad] und [!DNL iPhone] in [!UICONTROL Browser]-Zielgruppenattributen (30. April 2024) {#updates}

Mit [!DNL Adobe Target] können Sie [&#x200B; für eines von mehreren Kategorieattributen &#x200B;](/help/main/c-target/c-audiences/c-target-rules/target-rules.md) auswählen, einschließlich von Benutzern, die beim Besuch Ihrer Seite eine bestimmte Browser- oder Browser-Option verwenden.

Seit Einführung von [!DNL Target] Standard/Premium 24.3.1 (4.-6. März 2024) wurden integrierte Zielgruppen, die mit der Target-Benutzeroberfläche erstellt wurden, wie z. B. `Browser:iPad` und `Browser:iPhone`, aktualisiert, um eine ordnungsgemäße Zielgruppenbestimmung für [!DNL iPad] und [!DNL iPhone] mit `profile.mobile.deviceVendor`, `profile.mobile.isMobilePhone` und `profile.mobile.isTablet` durchzuführen.

Integrierte Zielgruppen, die mit der Benutzeroberfläche von [!DNL Target] erstellt wurden, wie z. B. `Browser:iPad` und `Browser:iPhone`, werden automatisch in die neue Zielgruppendefinition verschoben und erfordern keine Aktion seitens der Kundinnen und Kunden. In Zukunft sollten Sie jedoch die unten beschriebenen Einstellungen [&#x200B; verwenden](#ui).

Wenn Sie `user.browserType` in Profilskripten verwenden, um zu überprüfen, ob es sich um [!DNL iPhone] oder [!DNL iPad] handelt (z. B. `user.browserType == 'iphone'` oder `user.browserType != 'ipad'`), sollten diese Profilskripte vor dem 30. April 2024 wie unten [angewiesen](#profile-scripts) geändert werden, um sicherzustellen, dass diese Zielgruppen weiterhin wie erwartet funktionieren.

JavaScript-Zielgruppen sind veraltete Zielgruppen, die [!DNL Target] Ausdrücke verwenden, welche in der Benutzeroberfläche von [!DNL Target Classic] veraltet sind. Diese Zielgruppen können nur über die API geändert werden. Kunden dürfen diese Zielgruppen nur aktualisieren, wenn sie weiterhin ältere Zielgruppen in -Aktivitäten verwenden.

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

Es gibt viele andere mögliche Einstellungen, die verwendet werden können, zum Beispiel wenn Bedingungen negiert werden. Beispiele für negierte Bedingungen könnten wie folgt aussehen:

* **Für Browser stimmt nicht mit iPhone überein**: **[!UICONTROL Mobile]** > **[!UICONTROL Geräteanbieter]** **[!UICONTROL stimmt nicht überein mit]** **[!UICONTROL Apple]** mit einem ODER-Container mit **[!UICONTROL Mobile]** > **[!UICONTROL Ist Mobiltelefon]** ist **[!UICONTROL falsch]**

  ![Kein Mobiltelefon](/help/main/r-release-notes/assets/mobile-phone-false.png)

* **Für Browser stimmt nicht mit iPad überein**: **[!UICONTROL Mobile]** > **[!UICONTROL Geräteanbieter]** **[!UICONTROL stimmt nicht überein mit]** **[!UICONTROL Apple]** mit einem ODER-Container mit **[!UICONTROL Mobile]** > **[!UICONTROL Ist Tablet]** ist **[!UICONTROL falsch]**.

  ![Nicht Tablet](/help/main/r-release-notes/assets/tablet-false.png)

### Zielgruppen, die mithilfe von Profilskripten erstellt wurden {#profile-scripts}

Wenn Sie `user.browserType` in veralteten [!DNL Target Classic] Zielgruppen oder in Profilskripten verwenden, sollten die Änderungen Folgendes umfassen:

* **BrowserType ist iPhone**:

  Ersetzen:

  `user.browserType=="iphone"`

  Mit:

  `profile.mobile.deviceVendor == "Apple" && profile.mobile.isMobilePhone`

* **BrowserType ist nicht iPhone**:

  Ersetzen:

  `user.browserType!="iphone"`

  Mit:

  `profile.mobile.deviceVendor != "Apple" || !profile.mobile.isMobilePhone`

* **BrowserType ist iPad**:

  Ersetzen:

  `user.browserType=="ipad"`

  Mit:

  `profile.mobile.deviceVendor == "Apple" && profile.mobile.isTablet`

* **BrowserType ist nicht iPad**:

  Ersetzen:

  `user.browserType!="ipad"`

  Mit:

  `profile.mobile.deviceVendor != "Apple" || !profile.mobile.isTablet`

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-browser.md}}
