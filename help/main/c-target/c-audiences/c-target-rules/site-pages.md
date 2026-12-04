---
keywords: Seiten der Site; Seiten der Ziel-Site; Targeting; aktuelle Seite; aktuelle Seite; vorige Seite; vorige Seite als Ziel; Landingpage; Ziel-Landingpage; HTTP-Kopfzeile
description: Erfahren Sie, wie Sie Besucherinnen und Besucher mit [!DNL Adobe Target] ansprechen können, die sich auf einer bestimmten Seite Ihrer Site befinden.
title: Kann ich Besuchende basierend auf den Seiten der Website ansprechen?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 4c770b7b-775f-4483-aced-43f18a9a68c1
TQID: https://experienceleague.adobe.com/ROMKabnbH3yE-W61IQk9CtNpKMg7zA6-qdxu272EVOI
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '930'
ht-degree: 19%
---
# Seiten der Site

Sie können Besucherinnen und Besucher mit [!DNL Adobe Target] ansprechen, die auf eine bestimmte Seite Ihrer Website zugreifen.

1. Klicken Sie in der [!DNL Target]-Benutzeroberfläche auf **[!UICONTROL Zielgruppen]** > **[!UICONTROL Zielgruppe erstellen]**.
1. Benennen Sie die Zielgruppe und fügen Sie eine optionale Beschreibung hinzu.
1. Ziehen Sie **[!UICONTROL Site-Seiten]** per Drag-and-Drop in den Audience Builder-Bereich.

   ![Seiten der Site als Zielgruppe](assets/target_site_pages.png)

1. Klicken Sie auf die Dropdown-Liste **[!UICONTROL Auswählen]**, wählen Sie eine der folgenden Optionen aus und konfigurieren Sie dann die Regel nach Bedarf.

   Die verfügbaren Optionen und Auswerter in nachfolgenden Dropdown-Listen in der Regel variieren je nach ausgewählter Option. Die folgende Abbildung zeigt die verfügbaren Optionen, wenn Sie **[!UICONTROL Aktuelle Seite]** auswählen:

   ![Aktuelle Seite](assets/current-page.png)

   Die folgenden Optionen sind in der anfänglichen Dropdown-Liste verfügbar, wenn Sie **[!UICONTROL Auswählen]** auswählen.

   * **[!UICONTROL Aktuelle Seite]:** Die Seite, die der Benutzer gerade anzeigt.

     Die folgenden Optionen sind in der zweiten Dropdown-Liste verfügbar, wenn Sie diese Option auswählen:

     * **[!UICONTROL URL]** (Weitere Informationen dazu, wie [!DNL Target] URLs auswertet, finden Sie unter [Häufig gestellte Fragen zu Zielen und Zielgruppen](/help/main/c-target/c-troubleshooting-targets-and-audiences/troubleshooting-targets-and-audiences.md).)
     * **[!UICONTROL Domain]**
     * **[!UICONTROL Abfrage]**
     * **[!UICONTROL Subdomain]**
     * **[!UICONTROL Domäne der obersten Ebene]**
     * **[!UICONTROL Pfad]**
     * **[!UICONTROL Hash-Fragment (#)]**

   * **[!UICONTROL Vorherige Seite]:** Die Seite, die der Benutzer angesehen hat, bevor er auf die aktuelle Seite geklickt hat. Der Benutzer muss von der vorherigen Seite auf die aktuelle Seite klicken, damit die Seite verfolgt werden kann. Die vorherige Seite wird nicht verfolgt, wenn Benutzende eine neue URL im Browser eingeben. Der tatsächliche Inhalt auf dieser Seite hängt vom Design Ihrer Site ab. Wenn auf der aktuellen Seite beispielsweise Informationen zu einem bestimmten Produkt angezeigt werden, kann die vorherige Seite eine Kategorieseite sein, auf der der Besucher das bestimmte Element auswählt. Zum Beispiel eine Seite, auf der mehrere Kameras eines bestimmten Typs angezeigt werden, oder es kann die Startseite sein, die zur endgültigen Seite führt.

     Die folgenden Optionen sind in der zweiten Dropdown-Liste verfügbar, wenn Sie diese Option auswählen:

     * **[!UICONTROL URL]** (Weitere Informationen dazu, wie Target URLs auswertet, finden Sie unter [Häufig gestellte Fragen zu Zielen und Zielgruppen](/help/main/c-target/c-troubleshooting-targets-and-audiences/troubleshooting-targets-and-audiences.md).)
     * **[!UICONTROL Domain]**
     * **[!UICONTROL Abfrage]**
     * **[!UICONTROL Subdomain]**
     * **[!UICONTROL Domäne der obersten Ebene]**
     * **[!UICONTROL Pfad]**

   * **[!UICONTROL Landingpage]:** Die Landingpage ist die erste Seite, die der Besucher beim Zugriff auf Ihre Website sieht. Wenn der Besucher z. B. auf einen Link in Google klickt, der zu einer Kategorieseite führt, ist die Kategorieseite die Landingpage. Wenn der Link zu Ihrer Homepage führt, ist die Homepage die Landingpage. Die Landingpage wird während der Benutzersitzung gespeichert. Sie können Ihr Ziel tiefer in die Site richten, je nachdem, welche Seite die Landingpage des Benutzers in dieser Sitzung war.

     Die folgenden Optionen sind in der zweiten Dropdown-Liste verfügbar, wenn Sie diese Option auswählen:

     * **[!UICONTROL URL]** (Weitere Informationen dazu, wie Target URLs auswertet, finden Sie unter [Häufig gestellte Fragen zu Zielen und Zielgruppen](/help/main/c-target/c-troubleshooting-targets-and-audiences/troubleshooting-targets-and-audiences.md).)
     * **[!UICONTROL Domain]**
     * **[!UICONTROL Abfrage]**
     * **[!UICONTROL Subdomain]**
     * **[!UICONTROL Domäne der obersten Ebene]**
     * **[!UICONTROL Pfad]**
     * **[!UICONTROL Hash-Fragment (#)]**

     >[!NOTE]
     >
     >Das `landing.url`-Objekt wird bei einer Änderung der Subdomäne oder einer direkten URL-Ersetzung zurückgesetzt.

   * **[!UICONTROL HTTP-Kopfzeile]:** Diese Option bewertet die Informationen in der HTTP-Kopfzeile der [!DNL Target]-Anfrage. Wenn der HTTP-Header beispielsweise Sprachinformationen enthält, können Sie eine Regel erstellen, die die Bedingung `Accept-Language: es` enthält, um Besucherinnen und Besucher anzusprechen, die auf die Seite auf Spanisch zugreifen.

     Die folgenden Optionen sind in der zweiten Dropdown-Liste verfügbar, wenn Sie diese Option auswählen:

     * **[!UICONTROL Akzeptieren]**
     * **[!UICONTROL Accept-Charset]**
     * **[!UICONTROL Accept-Encoding]**
     * **[!UICONTROL Accept-Language]**
     * **[!UICONTROL Genehmigung]**
     * **[!UICONTROL Cache-Steuerung]**
     * **[!UICONTROL Verbindung]**
     * **[!UICONTROL Inhaltslänge]**
     * **[!UICONTROL content-mds]**
     * **[!UICONTROL Inhaltstyp]**
     * **[!UICONTROL Date]**
     * **[!UICONTROL Erwarten]**
     * **[!UICONTROL Von]**
     * **[!UICONTROL Host]**
     * **[!UICONTROL If-Match]**
     * **[!UICONTROL If-Modified-Since]**
     * **[!UICONTROL If-None-Match]**
     * **[!UICONTROL If-Range]**
     * **[!UICONTROL If-Unmodified-Since]**
     * **[!UICONTROL max-forward]**
     * **[!UICONTROL Pragma]**
     * **[!UICONTROL Proxy-Autorisierung]**
     * **[!UICONTROL Bereich]**
     * **[!UICONTROL Verweisende Stelle]**
     * **[!UICONTROL TE]**
     * **[!UICONTROL Upgrade]**
     * **[!UICONTROL User-Agent]**
     * **[!UICONTROL Über]**
     * **[!UICONTROL Warnung]**

   Wenn Sie **[!UICONTROL Aktuelle Seite]**, **[!UICONTROL Vorherige Seite]** oder **[!UICONTROL Landingpage]** auswählen, sind die Optionen **[!UICONTROL Domain]** und **[!UICONTROL Abfrage]** verfügbar. Beachten Sie bei der Auswahl dieser Optionen Folgendes:

   * **Domain:** Die vollständige Domain der Seite Für das Festlegen einer Domain wird die Versendung von „contains“ empfohlen. „Domain ist gleich facebook.com“ akzeptiert beispielsweise nicht `m.facebook.com` oder `www.facebook.com`. „Domain enthält facebook.com“ akzeptiert jede Variante von facebook.com.
   * **Abfrage:** Der Inhalt der URL nach dem ersten Fragezeichen (?).

     `foo.html?e0a72cb2a2c7`

1. (Optional) Richten Sie zusätzliche Regeln für die Zielgruppe ein.
1. Klicken Sie auf **[!UICONTROL Fertig]**.

Sie können Website-Zielgruppen auch mit einem eigenen „benutzerdefinierten Abfrageparameter“ oder „benutzerdefinierten Header“ erstellen.

Verwenden Sie:

* Abfrageparameter, wenn die vom Benutzer ausgewählte Regel **[!UICONTROL Aktuelle Seite]**, **[!UICONTROL Landingpage]** oder **[!UICONTROL Vorherige Seite]** ist
* Kopfzeile, wenn die vom Benutzer ausgewählte Regel eine HTTP-Kopfzeile ist

## Fehlerbehebung {#ts}

* Damit Landingpage-Zielgruppen ordnungsgemäß funktionieren, müssen Anfragen den Parameter `mboxReferrer` aufweisen (für die Bereitstellungs-API den Parameter `context.address.referringUrl`), den die at.js-JavaScript-Bibliothek mithilfe des Attributs `document.referrer` von der Seite übernimmt. Dieses `HTMLDocument`-Attribut gibt den URI der Seite zurück, von der aus der Benutzer navigiert ist. Der Wert dieses Attributs ist eine leere Zeichenfolge, wenn der Benutzer direkt zur Seite navigiert (nicht über einen Link, sondern beispielsweise über ein Lesezeichen).

  Wenn dieses Verhalten nicht Ihren Anforderungen entspricht, sollten Sie eine der folgenden Aktionen durchführen:

  * [mbox-Parameter](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html?lang=de){target=_blank} an [!DNL Target] übergeben, die für Targeting-Zwecke verwendet werden sollen.
  * Verwenden Sie eine [A/B-Test-Aktivität](/help/main/c-activities/t-test-ab/test-ab.md) anstelle einer Landingpage-Aktivität. A/B-Test -Aktivitäten wechseln nicht die Erlebnisse desselben Besuchers.
  * Verwenden Sie stattdessen ein [Besucherprofil](/help/main/c-target/c-audiences/c-target-rules/visitor-profile.md).

* Bei Verwendung von „Beginnt/endet mit“-Auswertern für Zeichenfolgen, die Kommas enthalten, werden diese Zeichenfolgen als ein Array von Werten ausgewertet, in dem jeder durch Kommas getrennte Wert ausgewertet wird. Wenn Sie beispielsweise den Wert für eine Kopfzeile haben: `Accept-Language: en,zh;q=0.9,en-IN;q=0.8,zh-CN;q=0.7` ist er geeignet für Bedingungen wie:
  * beginnt mit zh,
  * beginnt mit en,
  * Endet mit 0,7,
  * Endet mit 0.8.

## Schulungsvideo: Erstellen von Zielgruppen

Dieses Video enthält Informationen zur Verwendung von Zielgruppenkategorien.

* Erstellen von Zielgruppen
* Festlegen von Zielgruppenkategorien

>[!VIDEO](https://video.tv.adobe.com/v/3507777?captions=ger)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-site-pages.md}}
