---
keywords: Targeting; mobil; target mobile; deviceatlas; iPhone; iPhone-Modelle; deviceatlas; Displaybreite; Display Breite; Displayhöhe; Gerätetyp; Displayhöhe; Mobiltelefon; Tablet; Gerätemodell
description: Erfahren Sie, wie Sie in [!DNL Adobe Target] Zielgruppen erstellen, um Mobilgeräte auszuwählen.
title: Kann ich meine Besucher auf der Grundlage mobiler Optionen ansprechen?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 73d5c80c-bfa2-4806-8c04-652781b70bf2
TQID: https://experienceleague.adobe.com/oCyCtd21XayR3G4ClrQwyqcrgyxS4nmUONE-iIwavOY
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '873'
ht-degree: 23%
---
# Mobile {#mobile}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie mobile Geräte in einer Zielgruppe auswählen, wie die mobile Zielgruppenbestimmung funktioniert und was Sie bei der Zielgruppenbestimmung für bestimmte Geräte beachten müssen.

>[!ENDSHADEBOX]

Die Kategorie [!UICONTROL Mobil] des Audience Builders richtet sich nach mobilen Geräten, basierend auf Parametern wie Mobilgerät, Gerätetyp, Geräteanbieterfirma, Bildschirmabmessungen und mehr.

Um beispielsweise Benutzern, die eine Seite mit einem Telefon besuchen, andere Inhalte anzuzeigen als Benutzern, die mit einem Computer kommen, wählen Sie die Zielgruppe **[!UICONTROL Mobiltelefon]** und dann die Option **[!UICONTROL Ist Mobiltelefon]** aus. Anschließend können bestimmte Details hinzugefügt werden, die für die Aktivität wichtig sind, z. B. der Typ des Telefons und die Größe des Bildschirms (in Pixel).

## Erstellen einer Zielgruppe für Mobilgeräte {#create}

Erstellen Sie die Zielgruppe, um Besuchenden je nach verwendetem Gerät unterschiedliche Inhalte anzuzeigen.

1. Klicken Sie in der [!DNL Target]-Benutzeroberfläche auf **[!UICONTROL Zielgruppen]** > **[!UICONTROL Zielgruppe erstellen]**.

1. Benennen Sie die Zielgruppe und fügen Sie eine optionale Beschreibung hinzu.

1. Ziehen Sie **[!UICONTROL Mobile]** per Drag-and-Drop in den Audience Builder-Bereich.

1. Klicken Sie auf **[!UICONTROL Select]** und wählen Sie dann eine der folgenden Optionen aus. Es kann mehr als eine Mobilgeräteeigenschaft ausgewählt werden, und mehrere Auswahlen werden mit einem OR-Operator verbunden.

   * Gerätemarketingbezeichnung
   * Gerätemodell
   * Gerätehersteller
   * Ist Mobilgerät
   * Ist Mobiltelefon
   * Ist Tablet
   * Betriebssystem
   * Bildschirmhöhe (px)
   * Bildschirmbreite (px)

   >[!NOTE]
   >
   >Die Zielgruppenbestimmung durch den Mobilgeräteträger ist in den [Geo-Einstellungen](/help/main/c-target/c-audiences/c-target-rules/geo.md#geo) verfügbar.

1. (Optional) Richten Sie zusätzliche Regeln für die Zielgruppe ein.

1. Klicken Sie auf **[!UICONTROL Fertig]**.

Die folgende Abbildung zeigt eine Zielgruppe, die Besuchende anspricht, die von Google hergestellte Geräte verwenden, bei denen es sich um Mobilgeräte handelt.

![Zielgruppe mit Mobilgeräten](assets/target_mobile.png)

## Funktionsweise von Mobile Targeting {#how-it-works}

Das mobile Targeting wird von [DeviceAtlas](https://deviceatlas.com/device-data/user-agent-tester), einem Service von DotMobi bereitgestellt. DeviceAtlas ist eine umfassende Datenbank mobiler Geräte, die auf Daten beruht, die aus zahlreichen Quellen zusammengefasst wurden, einschließlich von Herstellern und Netzwerkbetreibern. Diese Daten werden dann überprüft, abgeglichen und validiert, um eine große und genaue Mobilgerätedatenbank zu erstellen.

Für die Geräteerkennung werden die User-Agent-Zeichenfolgen analysiert. Einige Gerätehersteller, z. B. Apple, deaktivieren diese Funktion, indem sie in den User-Agent-Zeichenfolgen keine ausreichenden Informationen bereitstellen. Beispielsweise geben Apple-Geräte in der Benutzeroberfläche keine gerätemodellspezifischen Token frei. Daher ist es nicht möglich, iPhone-Modelle (wie iPhone 12 Pro, iPhone 12 und iPhone 11 Pro Max) mit einer einfachen schlüsselwortbasierten Methode zu erkennen.

### Für Apple-Geräte erfasste Parameter {#apple-parameters}

Um iPhones und andere Apple-Geräte genau zu erkennen, erfasst [!DNL Target] zusätzliche Daten anhand der folgenden Parameter:

| Parameter | Typ | Beschreibung |
|--- |--- |--- |
| devicePixelRatio | Zeichenfolge | Ein Verhältnis zwischen physischen Pixeln und geräteunabhängigen Pixeln (Dips) im Browser, Beispiel: „1.5“ oder „2“ |
| screenOrientation | Zeichenfolge | Das Gerät und die JavaScript-Engine des Browsers unterstützen die Bildschirmdrehung. Mögliche Werte: Querformat oder Hochformat. |
| webGLRenderer | Zeichenfolge | Browser-Renderer des Grafiktreibers. |

>[!NOTE]
>
>Kundinnen und Kunden, die die Mobile SDK verwenden, müssen nichts tun, um diese Funktion anzuwenden. Kunden, die at.js verwenden, müssen auf at.js Version 1.5.0[&#128279;](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=de){target=_blank} (oder höher)  aufrüsten.

Kunden, die eine benutzerspezifische Integration (also weder at.js noch das Mobile SDK) verwenden, können diese Parameter selbst erfassen und als Mbox-Parameter übergeben.

## Zu beachten {#considerations}

Beachten Sie beim Targeting von Mobilgeräten die folgenden Informationen.

### Targeting von Geräten mit iOS 12.2 oder höher

Aufgrund der neuen Änderungen in iOS 12.2 ist die Erstellung einer Zielgruppe mit Regeln, die durch **[!UICONTROL Device Marketing Name]** und **[!UICONTROL Device Model]** definiert sind und iPhone-Modelle angeben, betroffen. [!DNL Target] kann keine Benutzer mehr ansprechen, auf denen iPhones mit iOS 12.2 (oder höher) installiert sind. Wenn diese Benutzenden jedoch nicht über iOS 12.2 (oder höher) verfügen, funktioniert das iPhone-Modell-Targeting weiterhin ordnungsgemäß.

Das Update von iOS 12.2 (oder höher) wirkt sich nicht auf die Identifizierung der folgenden Modelle aus, da diese das Upgrade auf iOS 12.2 nicht unterstützen: iPhone, iPhone 3G, iPhone 3GS, iPhone 4, iPhone 4s, iPhone 5, iPhone 5c, iPad, iPad 2, iPad / Retina-Display, iPad Retina (4. Generation), iPod Touch 4 und iPod Touch 5.

### Targeting von Geräten, auf denen Safari 14.0.2 (oder höher) ausgeführt wird

Bei Verwendung mobiler Regeln zum Targeting von Geräten, auf denen Safari-Version 14.0.2 (oder höher) auf macOS ausgeführt wird, identifiziert [!DNL Target] Safari auf Mac- und iPad-Geräten aufgrund eines bekannten Problems mit Apples Benutzeragenten und DeviceAtlas fälschlicherweise. Diese Frage wird in Zukunft behandelt.

### Benutzerdefinierte Skripte, die den Benutzeragenten überschreiben {#custom-scripts-overwrite-user-agent}

Das Targeting für Mobilgeräte basiert auf der Benutzeragenten-Zeichenfolge, sodass jedes benutzerdefinierte Skript auf der Seite, das `navigator.userAgent` ändert, bevor [!DNL Target] es liest, dazu führen kann, dass das Geräte-Targeting fehlschlägt.

Wenn eine Website über ein benutzerdefiniertes Skript verfügt, das auf alle Ereignisse anstatt auf das erforderliche spezifische Ereignis wartet, könnte das Skript unbeabsichtigt ein [!DNL Web SDK]-Ereignis abfangen und `navigator.userAgent` überschreiben. Daher erhält [!DNL Target] falsche Geräteinformationen anstelle des tatsächlichen Geräts des Besuchers, und das erwartete Erlebnis wird nicht bereitgestellt.

Wenn sich das Targeting für Mobilgeräte nicht wie erwartet verhält, überprüfen Sie, ob benutzerdefinierte Skripte oder Ereignis-Listener auf der Seite `navigator.userAgent` ändern, und beschränken Sie diese Listener so eng wie möglich, damit sie nicht unbeabsichtigt [!DNL Target]- oder Web-SDK-Ereignisse abfangen.

## Schulungsvideo {#training-video}

+++ Erstellen von Zielgruppen

Dieses Video enthält Informationen zur Verwendung von Zielgruppenkategorien:

* Erstellen von Zielgruppen
* Festlegen von Zielgruppenkategorien

>[!VIDEO](https://video.tv.adobe.com/v/3507777?captions=ger)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-mobile.md}}
