---
keywords: Recommendations-Feed;Feed;SAINT;FTP;SFTP;CSV;Klassifizierungen;Analytics-Klassifizierungen
description: Erfahren Sie, wie -Feeds Entitäten mithilfe von CSV-Dateien, dem [!DNL Google Product Search]-Feed-Format und [!DNL Analytics]-Produktklassifizierungen in [!DNL Adobe Target] [!DNL Recommendations] importieren.
title: Wie verwende ich [!UICONTROL Feeds] in [!DNL Target Recommendations]?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=de#premium newtab=true" tooltip="Hier finden Sie Informationen zum Lieferumfang von Target Premium."
feature: Recommendations
role: User, Developer
level: Intermediate, Experienced
exl-id: 7b336a9e-23f4-4b09-9c8f-b9cb68162b1b
TQID: 'https://experienceleague.adobe.com/lXXX8XEXGtt1DDMI63Ck4AbCGDjzkxs60oW2nEnc0Go'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 1a728b8cbedd47b1ecd6f3030d4853b444f5791b
workflow-type: tm+mt
source-wordcount: '2810'
ht-degree: 25%
---
# Feeds {#feeds}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Feeds Entitäten in [!DNL Adobe Target Recommendations] importieren, welche Quelltypen verfügbar sind und wie Sie einen Feed erstellen und überwachen.

>[!ENDSHADEBOX]

Mithilfe von Feeds können Entitäten in [!DNL Adobe Target Recommendations] importiert werden. Entitäten können mithilfe von CSV-Dateien, dem [!DNL Google Product Search]-Feed-Format und [!DNL Adobe Analytics] Produktklassifizierungen gesendet werden.

## Übersicht über Feeds {#concept_D1E9C7347C5D4583AA69B02E79607890}

Mit Feeds können Sie [Entitäten](/help/main/c-recommendations/c-products/products.md) übergeben oder Ihre Mbox-Daten um Informationen erweitern, die entweder auf der Seite nicht verfügbar sind oder die nicht sicher sind, direkt von der Seite aus gesendet zu werden. Beispielsweise die Spanne, die Kosten der verkauften Waren (COGS) usw. Mit Feeds können Sie auch detaillierte Elementinformationen an [!DNL Recommendations] übergeben, z. B. Produkt-ID, Kategorie, Name, Nachricht und andere Attribute.

Sie können auswählen, welche Spalten aus Ihrer [!DNL Target]-Produktklassifizierungsdatei oder [!DNL Google Product Search]-Datei an den [!DNL Recommendations]-Server gesendet werden sollen.

Diese Daten zu jedem Element können dann verwendet werden, um:

* Werte in Designs anzeigen
* Definieren von Einschlussregeln für Kriterien
* Sortieren von Elementen in verschiedene Sammlungen
* Ausschlüsse auf Empfehlungen anwenden

Elementbeschreibungen können mithilfe von Feeds oder Mboxes an [!DNL Target] übergeben werden. Wenn [!DNL Target] Daten sowohl mit einem Entitäts-Feed als auch mit einer Mbox erfasst, gewinnen die neuesten Daten. In der Regel stammen die aktuellen Daten von einer mbox, da sie häufiger angezeigt wird. Für den seltenen Fall, dass die Entitäts-Feed-Daten und die Mbox-Daten gleich aktuell sind, werden die Mbox-Daten verwendet.

Hochgeladene Entitäten und Entitätsattribute laufen nach 61 Tagen ab. Das bedeutet:

* Ihr Feed sollte mindestens monatlich ausgeführt werden, um sicherzustellen, dass Ihr Kataloginhalt nicht abläuft.

* Wenn Sie ein Element aus Ihrer Feed-Datei entfernen, wird dieses Element nicht aus Ihrem Katalog entfernt. Um das Element aus dem Katalog zu entfernen, löschen Sie es manuell über die [!DNL Target]-Benutzeroberfläche oder -API. Oder ändern Sie die Artikelattribute (z. B. Bestand), um sicherzustellen, dass der Artikel von der Berücksichtigung ausgeschlossen ist.

* Laden Sie mindestens alle 60 Tage Ihre Feed-Datei hoch, um eine Unterbrechung Ihrer Recommendations-Aktivitäten zu vermeiden. Wenn ein Element nicht mindestens einmal alle 60 Tage in einer Feed-Datei (oder einer anderen Methode zur Aktualisierung der Entität) enthalten ist, leitet [!DNL Target] ab, dass das Element nicht mehr relevant ist, und entfernt es aus dem Katalog.

### Liste der Nachrichtenquellen

Die Liste [!UICONTROL Feeds] (**[!UICONTROL Recommendations]** > **[!UICONTROL Feeds]**) enthält Informationen zu allen Feeds, die Sie erstellt haben. Sie enthält die folgenden Spalten:

| Spalte | Beschreibung |
|---|---|
| **Name** | Der Name des Feeds, der bei der Erstellung angegeben wurde. Um den Namen eines Feeds zu bearbeiten, müssen Sie den Feed bearbeiten. Wenn Sie den Feed unter dem neuen Namen speichern, wird der Feed aktualisiert. |
| **Status** | Der aktuelle [Status](/help/main/c-recommendations/c-products/feeds.md#concept_E475986720D1400999868B3DFD14A7A0) des Feeds. |
| **Typ** | Zu den Typen gehören [CSV](/help/main/c-recommendations/c-products/feeds.md#section_65CC1148C7DD448FB213FDF499D35FCA), [[!DNL Google Product Feed]](/help/main/c-recommendations/c-products/feeds.md#section_8EFA98B5BC064140B3F74534AA93AFFF) und [Analytics Classifications](/help/main/c-recommendations/c-products/feeds.md#section_79E430D2C75443BEBC9AA0916A337E0A). |
| **Elemente** | Zeigt die Anzahl der Elemente im Feed an. |
| **Zeitplan** | Zeigt den Aktualisierungsplan für den Feed an: **[!UICONTROL Täglich]**, **[!UICONTROL Wöchentlich]**, **[!DNL Every 2 Weeks]** oder **[!UICONTROL Nie]**. |
| **Zuletzt aktualisiert** | Zeigt das Datum und die Uhrzeit der letzten Aktualisierung des Feeds sowie den Namen der Person an, die den Feed aktualisiert hat. |

* Klicken Sie auf das Symbol **[!UICONTROL Tabelle anpassen]** ( ![Symbol zum Anpassen der Tabelle](/help/main/assets/icons/ColumnSetting.svg) ), um die Spalten, die angezeigt werden sollen, auszuwählen oder deren Auswahl aufzuheben.
* Klicken Sie auf das Symbol **[!UICONTROL Informationen]** ( ![Informationssymbol](/help/main/assets/icons/InfoOutline.svg) ), um eine Karte anzuzeigen, die das Datum des letzten Uploads und die URL des Feeds anzeigt.
* Klicken Sie auf das Symbol **[!UICONTROL Weitere Aktionen]** ( ![Symbol für weitere Aktionen](/help/main/assets/icons/MoreSmallList.svg) ), um auf die folgenden Aktionen zuzugreifen: **[!UICONTROL Deaktivieren]**, **[!DNL Edit]**, **[!UICONTROL Kopieren]** und **[!UICONTROL Löschen]**.

## Source-Typen {#source-types}

In den folgenden Abschnitten werden die Quelltypen beschrieben, die Sie zum Senden von Entitäten verwenden können.

### CSV {#section_65CC1148C7DD448FB213FDF499D35FCA}

Sie können eine CSV-Datei mit dem proprietären CSV-Upload-Format [!DNL Adobe] erstellen. Die Datei enthält Anzeigeinformationen über die reservierten und benutzerspezifischen Attribute für Ihre Produkte. Ersetzen Sie zum Hochladen von für Ihre Implementierung spezifischen Attributen `CustomN` in der Kopfzeile durch den Namen des gewünschten Attributs. Im folgenden Beispiel wurde `entity.Custom1` ersetzt durch: `entity.availability`. Sie können die Datei anschließend per Massenvorgang auf den [!DNL Recommendations]-Server hochladen.

Die Verwendung des CSV-Formats hat die folgenden Vorteile gegenüber dem Feed-Format [!DNL Google]:

* Das CSV-Format erfordert keine Feldzuordnungen.
* Das CSV-Format unterstützt Attribute mit mehreren Werten (siehe Beispiel unten).
* Das CSV-Format unterstützt bis zu 100 benutzerdefinierte Attribute. Wenn Sie mehr als 100 benutzerspezifische Attribute benötigen, können Sie eine zweite Feed-Datei erstellen, in dem ein anderer Satz an benutzerspezifischen Attributen angegeben wird.

Verwenden Sie die Bulk-Upload-Methode zum Senden von Anzeigeinformationen, wenn auf Ihrer Seite keine Mboxes vorhanden sind oder wenn Sie Ihre Anzeigeinformationen durch Elemente ergänzen möchten, die auf Ihrer Site nicht verfügbar sind. So können Sie z. B. Lagerbestandsinformationen versenden, die auf der Site nicht zur Verfügung stehen.

Daten, die mit der CSV-Datei, dem Google-Produkt-Feed oder dem [!DNL Analytics]-Produkt-Classification-Feed hochgeladen werden, überschreiben den vorhandenen Entitätsattributwert in der Datenbank. Wenn Sie Preisinformationen über Mbox-Anfragen und anschließend andere Preiswerte in einer Datei senden, überschreiben die Werte in der Datei die mittels Mbox-Anfrage festgelegten Werte. Eine Ausnahme bildet das Entitätsattribut `categoryId`, für das Kategoriewerte bis zu einer Längenbeschränkung von 250 Zeichen angehängt statt überschrieben werden.

>[!IMPORTANT]
>
>Verwenden Sie in Ihrer CSV-Datei keine Werte in doppelten Anführungszeichen (&quot;), sofern dies nicht beabsichtigt ist. Wenn Sie Werte in doppelte Anführungszeichen einschließen, müssen Sie sie mit Escape-Zeichen versehen, indem Sie sie in einen anderen Satz doppelter Anführungszeichen einschließen. Doppelte Anführungszeichen ohne Escape-Zeichen verhindern das ordnungsgemäße Laden des Recommendations-Feeds.

Die folgende Syntax ist falsch:

```
"Apples "Bananas" Grapes"",
```

Die folgenden Syntax ist richtig:

```
"Apples ""Bananas"" Grapes""",
```

Beachten Sie, dass Sie einen vorhandenen Wert nicht mit einem leeren Wert überschreiben können. Übergeben Sie stattdessen einen anderen Wert, um den vorhandenen Wert zu überschreiben. Im Falle eines Verkaufspreises besteht eine gängige Lösung darin, entweder eine tatsächliche „NULL“ oder eine andere Nachricht zu übergeben. Sie können dann eine Vorlagenregel verfassen, um Artikel mit diesem Wert auszuschließen.

Das Produkt ist auf der Admin-Oberfläche ungefähr zwei Stunden nach dem erfolgreichen Upload seiner Entität verfügbar.

+++ CSV-Beispieldatei

```
## RECSRecommendations Upload File 
## RECS''## RECS'' indicates a Recommendations pre-process header. Please do not remove these lines. 
## RECS 
## RECSUse this file to upload product display information to Recommendations. Each product has its own row. Each line must contain 19 values and if not all are filled a space should be left. 
## RECSThe last 100 columns (entity.custom1 - entity.custom100) are custom. The name 'customN' can be replaced with a custom name such as 'onSale' or 'brand'. 
## RECSIf the products already exist in Recommendations then changes uploaded here will override the data in Recommendations. Any new attributes entered here will be added to the product''s entry in Recommendations. 
## RECSentity.id,entity.name,entity.categoryId,entity.message,entity.thumbnailUrl,entity.value,entity.pageUrl,entity.inventory,entity.margin,entity.last_updated_by,entity.multi_english,entity.availability,entity.tax_country,entity.tax_region,entity.tax_rate,entity.product_type,entity.item_group_id,entity.color,entity.size,entity.brand,entity.gtin 
na3456,RipCurl Watch with Titanium Dial,Watches & Sport,Cutting edge titanium with round case,https://example.com/s7/na3456_Viewer,425,https://example.com/shop/en-us/na3456_RipCurl,24,0.25,csv,"[""New"",""Web"",""Sales"",""[1,2,34,5]""]",in stock,US,CA,9.25,Shop by Category > Watches,dz1,Titanium,44mm,RipCurl,"075380 01050 5" 
na3457,RipCurl Watch with Black Dial,Watches & Sport,Cutting edge matte black with round case,https://example.com/s7/na3457_Viewer,275,https://example.com/shop/en-us/na3457_RipCurl,24,0.27,csv,"[""New"",""Web"",""Sales"",""[1,2,34,5]""]",in stock,US,CA,9.25,Shop by Category > Watches,dz1,Black,44mm,RipCurl,"075340 01060 7"
```

+++

### [!DNL Google] {#section_8EFA98B5BC064140B3F74534AA93AFFF}

>[!NOTE]
>
>Sie müssen Ihre Daten nicht an [!DNL Google] senden. Sie können Ihre eigenen Daten importieren und Aktualisierungen planen, sofern die Datei die vordefinierten [!DNL Google] Attributnamen verwendet.

Der Feed-Typ [!DNL Google Product Search] verwendet das Format [!DNL Google] anstelle des proprietären CSV-Formats [!DNL Adobe]. Sie können eine vorhandene [!DNL Google Product Feed] wiederverwenden, um Produktdaten in [!DNL Recommendations] zu importieren.

[!DNL Recommendations] akzeptiert XML-, TXT- und TSV-Dateien, die der Feed-Spezifikation [!DNL Google] entsprechen und die von Google definierten [Attribute](https://support.google.com/merchants/answer/188494?hl=en&topic=2473824&ctx=topic#US) verwenden. Geben Sie die URL oder den FTP-Speicherort des Feeds an, damit der [!DNL Recommendations]-Server die Datei abrufen und Ihren Katalog erstellen kann.

Beachten Sie, dass der Server, der den Feed [!DNL Google] hostet, die POST-Methode zulassen muss.

Beachten Sie die folgenden Anforderungen und Einschränkungen:

* Eine Mbox für Produktseiten ist weiterhin erforderlich, um Empfehlungen auf dieser Seite anzuzeigen oder Produktansichten für ansichtsbasierte Algorithmen zu verfolgen.
* [!DNL Google] Feeds unterstützen nicht mehrere Werte für ein benutzerdefiniertes Attribut.

Der Feed wird ausgeführt, wenn Sie ihn speichern und aktivieren, und dann täglich eine Stunde später als die ursprüngliche Laufzeit.

+++ Beispielfeed [!DNL Google Product Search] im .xml-Format

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?> 
<feed xmlns="https://www.w3.org/2005/Atom" xmlns:ns2="https://base.google.com/ns/1.0" xmlns:ns3="https://base.google.com/cns/1.0"> 
    <title>Product Feed</title> 
    <link href="https://example.com"/> 
    <updated>2017-12-13T08:45:04.918-08:00</updated> 
    <author> 
        <name>Product Feed Author</name> 
    </author> 
    <id>https://example.com</id> 
    <entry> 
        <title>RipCurl Watch with Titanium Dial</title> 
        <description>Cutting edge Titanium with Round case</description> 
        <ns2:id>na3452</ns2:id> 
        <ns2:link>https://example.com/shop/en-us/na3452_RipCurl</ns2:link> 
        <ns2:availability>in stock</ns2:availability> 
        <ns2:condition>NEW</ns2:condition> 
        <ns2:google_product_category>Watches &amp; Sport</ns2:google_product_category> 
        <ns2:gtin>075380 01050 5</ns2:gtin> 
        <ns2:image_link>https://example.com/s7/na3452_Viewer</ns2:image_link> 
        <ns2:mobile_link>https://m.example.com/s7/na3452_Viewer</ns2:mobile_link> 
        <ns2:mpn>71050</ns2:mpn> 
        <ns2:price>425</ns2:price> 
        <ns2:product_review_average>5.0</ns2:product_review_average> 
        <ns2:product_review_count>30</ns2:product_review_count> 
        <ns2:product_type>Shop by Category > Watches </ns2:product_type> 
        <ns2:brand>RipCurl</ns2:brand> 
        <ns2:sale_price>375</ns2:sale_price> 
        <ns2:tax> 
          <ns2:country>US</ns2:country> 
          <ns2:region>CA</ns2:region> 
          <ns2:rate>9.25</ns2:rate> 
          <ns2:tax_ship>y</ns2:tax_ship> 
        </ns2:tax> 
        <ns2:is_bundle>N</ns2:is_bundle> 
    </entry> 
    <entry> 
        <title>RipCurl Watch with Black Dial</title> 
        <description>Cutting edge matte black with Round case</description> 
        <ns2:id>na3453</ns2:id> 
        <ns2:link>https://example.com/shop/en-us/na3453_RipCurl</ns2:link> 
        <ns2:availability>in stock</ns2:availability> 
        <ns2:condition>NEW</ns2:condition> 
        <ns2:google_product_category>Watches &amp; Sport</ns2:google_product_category> 
        <ns2:gtin>075380 013450 5</ns2:gtin> 
        <ns2:image_link>https://example.com/s7/na3453_Viewer</ns2:image_link> 
        <ns2:mobile_link>https://m.example.com/s7/na3453_Viewer</ns2:mobile_link> 
        <ns2:mpn>71050</ns2:mpn> 
        <ns2:price>275</ns2:price> 
        <ns2:product_review_average>4.8</ns2:product_review_average> 
        <ns2:product_review_count>23</ns2:product_review_count> 
        <ns2:product_type>Shop by Category > Watches </ns2:product_type> 
        <ns2:brand>RipCurl</ns2:brand> 
        <ns2:sale_price>249</ns2:sale_price> 
        <ns2:tax> 
          <ns2:country>US</ns2:country> 
          <ns2:region>CA</ns2:region> 
          <ns2:rate>9.25</ns2:rate> 
          <ns2:tax_ship>y</ns2:tax_ship> 
        </ns2:tax> 
        <ns2:is_bundle>N</ns2:is_bundle> 
    </entry> 
</feed> 
```

+++

+++ Beispielfeed [!DNL Google Product Search] im .tsv-Format

```
id    title    description    link    price    condition    availability    image_link    tax    shipping_weight    shipping    google_product_category    product_type    item_group_id    color    size    gender    age_group    pattern    brand    gtin    mpn 
na3454    RipCurl Watch with Titanium Dial    Cutting edge titanium with round case    https://example.com/shop/en-us/na3454_RipCurl    425    new    in stock    https://example.com/s7/na3452_Viewer    US:CA:9.25:y    1.5 oz    US:::0.00 USD    Watches & Sport    Shop by Category > Watches    dz1    Black    44mm    male    adult    Solid    RipCurl    075380 01050 5    DZ1437 
na3455    RipCurl Watch with Black Dial    Cutting edge matte black with round case    https://example.com/shop/en-us/na3455_RipCurl    275    new    in stock    https://example.com/s7/na3452_Viewer    US:CA:9.25:y    1.5 oz    US:::0.00 USD    Watches & Sport    Shop by Category > Watches    dz1    Black    44mm    male    adult    Solid    RipCurl    075340 01060 7    DZ1446
```

+++

### [!DNL Analytics] Produktklassifizierungen {#section_79E430D2C75443BEBC9AA0916A337E0A}

Die [!DNL Adobe Analytics]-Produktklassifizierung ist die einzige für Recommendations verfügbare Klassifizierung. Weitere Informationen zu dieser Klassifizierungsdatei finden Sie unter [Informationen zu Klassifizierungen](https://experienceleague.adobe.com/docs/analytics/components/classifications/c-classifications.html?lang=de) im *Analytics-Komponenten*-Handbuch. Es ist möglich, dass in Ihrer aktuellen Implementierung nicht alle Informationen verfügbar sind, die Sie für Recommendations benötigen. Befolgen Sie daher dieses Benutzerhandbuch, wenn Sie zu Ihrer Classifications-Datei hinzufügen möchten.

>[!IMPORTANT]
>
>Bevor Sie Entitätsdaten mithilfe von [!DNL Analytics]-Produktklassifizierungen in [!DNL Recommendations] importieren, beachten Sie, dass dies nicht die bevorzugte Methode ist.
>
> Beachten Sie die folgenden Einschränkungen:
>
>* Aktualisierungen an den Entitätsattributen umfassen eine zusätzliche Verzögerung von bis zu 24 Stunden.
>* [!DNL Target] unterstützt nur **[!UICONTROL Produktklassifizierungen]**. Die [!DNL Analytics]-Produkt-SKU muss derselben Ebene wie die [!DNL Recommendations] `entity.id` zugeordnet sein. Benutzerdefinierte [!DNL Analytics] Klassifizierungen können mit **[!UICONTROL Adobe Consulting Services]** erstellt werden. Wenden Sie sich bei Fragen an Ihren Kundenbetreuer.

## Erstellen eines Feeds {#steps}

Erstellen Sie einen Feed, um Informationen über Ihre Produkte oder Services in [!DNL Recommendations] einzufügen.

Die Quelle bestimmt, wo [!DNL Recommendations] die Entitätsdaten abruft, die Ihren Katalog erstellen.

1. Klicken Sie in der [!DNL Target]-Benutzeroberfläche auf **[!UICONTROL Recommendations]** > **[!UICONTROL Feeds]** > **[!UICONTROL Feed erstellen]**.

   ![Feed-Seite erstellen](../assets/feeds_1.png)

1. Geben Sie einen beschreibenden Namen für Ihren Feed an.

1. Wählen Sie einen **[!UICONTROL Source-Typ]**.

   * **[!UICONTROL CSV]**
   * **[!UICONTROL Google-Produkt-Feed]**
   * **[!UICONTROL Analytics-Klassifizierungen]**

   Informationen zu den Feed-Typen **[!UICONTROL CSV]** und **[!UICONTROL Google-Produkt-Feed]** finden Sie unter [Source-Typen](#source-types). Sie können auch [ein Modell-CSV-Handbuch herunterladen](/help/main/c-recommendations/c-products/assets/EntityFileUploadTemplate.csv), um den Feed korrekt zu formatieren.

   ![Feed-Seite erstellen](../assets/feeds_2.png)

1. (Bedingt) Wenn Sie **[!UICONTROL CSV]** oder **[!UICONTROL Google-Produkt-Feed]** ausgewählt haben, geben Sie den Speicherort an, an dem der Feed aufgerufen werden kann.

   * **FTP**: Wenn Sie „FTP“ ausgewählt haben, geben Sie die FTP-Serverdaten, die Anmeldedaten, den Dateinamen und das FTP-Verzeichnis an. Sie können FTP mit SSL (FTPS) für sicherere Uploads verwenden.

     +++ Unterstützte FTP-Server-Einstellungen

     * FTP und FTPS müssen für die Verwendung von passivem FTP eingestellt sein.
     * Konfigurieren Sie den Server für FTPS so, dass explizite FTPS-Verbindungen akzeptiert werden.
     * Sie können manuell einen Port angeben, über den die Verbindung initiiert werden soll (z. B. `ftp://ftp.yoursite.com:2121`). Wenn Sie keinen Port angeben, wird der standardmäßige FTP- oder FTPS-Port verwendet.

     +++

   * **SFTP**: Geben Sie den Hostnamen oder die IP-Adresse Ihres SFTP-Servers, den Port (Standard: 22), den Benutzernamen, das Verzeichnis und den Dateinamen ein. Geben Sie zur Authentifizierung ein Passwort, einen privaten SSH-Schlüssel oder beides an.

     +++ Unterstützte SFTP-Server-Einstellungen und Einschränkungen

     * Die Authentifizierung verwendet ein Passwort, einen privaten SSH-Schlüssel oder beides. Mindestens eine ist erforderlich.
     * Der Kunde generiert das Schlüsselpaar und ist Eigentümer des Schlüsselpaars. Installieren Sie den öffentlichen Schlüssel in der Datei `authorized_keys` des SFTP-Benutzers und fügen Sie dann den privaten Schlüssel als PEM-Text in Target ein. Akzeptierte Schlüsseltypen sind RSA, Ed25519 und ECDSA im PEM- (`-----BEGIN RSA PRIVATE KEY-----`), PKCS#8- (`-----BEGIN PRIVATE KEY-----`) oder OpenSSH-Format (`-----BEGIN OPENSSH PRIVATE KEY-----`).
     * Passwortgeschützte private Schlüssel werden nicht unterstützt, ein Feed kann nicht mit einem gespeichert werden.
     * Target speichert den privaten Schlüssel verschlüsselt und zeigt ihn nicht mehr an. Um ihn zu drehen, bearbeiten Sie den Feed und geben Sie den neuen Schlüssel ein.
     * Geben Sie einen einfachen Hostnamen oder eine IP-Adresse ohne `sftp://`-Präfix, -Port oder -Pfad ein. Verwenden Sie das Feld Port für einen nicht standardmäßigen Port.
     * Der Server-Hostschlüssel wird bei der ersten Verbindung akzeptiert, es ist kein Austausch von Fingerabdrücken mit Adobe erforderlich.
     * SFTP ist in der Target-Benutzeroberfläche und der Recommendations-API verfügbar, nicht aber in der Admin-Benutzeroberfläche von Legacy Recommendations Classic. Adobe hostet keinen SFTP-Endpunkt, sondern einen vom Kunden gehosteten Server.
     * Der SFTP-Server muss über das Internet erreichbar sein und eingehende Verbindungen von den Download-Adressen von Adobe Target zulassen.

     +++

   * **URL**: Wenn Sie **[!UICONTROL URL]** auswählen, geben Sie die URL an.

1. (Bedingt) Wenn Sie **[!UICONTROL Analytics Classifications]** ausgewählt haben, wählen Sie die Report Suite aus der Dropdown-Liste aus.

1. Klicken Sie auf den Pfeil **[!UICONTROL Weiter]**, um die **[!UICONTROL Zeitplan]**-Optionen anzuzeigen und eine Aktualisierungsoption auszuwählen:

   * **[!UICONTROL Täglich]**
   * **[!UICONTROL Wöchentlich]**
   * **[!UICONTROL Alle 2 Wochen]**
   * **[!UICONTROL Nie]**: plant keine Aktualisierung. Wählen Sie diese Option aus, wenn Sie nicht möchten, dass dieser Feed ausgeführt wird.

   ![Feed-Seite erstellen](../assets/feeds_3.png)

1. Geben Sie die Zeit an, zu der Ihr Feed ausgeführt werden soll.

   Diese Option basiert auf der Zeitzone, die in Ihrem Browser verwendet wird. Wenn Sie einen Zeitpunkt in einer anderen Zeitzone verwenden möchten, müssen Sie diesen Zeitpunkt anhand Ihrer Zeitzone berechnen.

1. Klicken Sie auf den Pfeil **[!UICONTROL Weiter]**, um die **[!UICONTROL Zuordnungsoptionen]** anzuzeigen, und geben Sie dann an, wie Sie Ihre Daten [!DNL Target] Definitionen zuordnen möchten.

   ![Feed-Seite erstellen](../assets/feeds_4.png)

1. (Optional) Wenn der Feed einer Umgebung (Hostgruppe) zugeordnet werden soll, wählen Sie die Hostgruppe aus.

   Standardmäßig gehört der Feed zu allen Hostgruppen. So wird sichergestellt, dass Artikel in diesem Feed in jeder Umgebung verfügbar sind. Weitere Informationen finden Sie unter [Hosts](/help/main/administrating-target/hosts.md#concept_516BB01EBFBD4449AB03940D31AEB66E).

1. Klicken Sie auf **[!UICONTROL Speichern]**.

Nachdem Sie einen Feed erstellt oder bearbeitet haben, wird er sofort ausgeführt und dann entsprechend Ihren Einstellungen aktualisiert. Der Feed muss synchronisiert, verarbeitet und indiziert werden, bevor seine Daten verfügbar sind. Die Verarbeitung wird auch dann fortgesetzt, wenn [!DNL Target] geschlossen wird, und Sie können den Fortschritt in der Liste **[!UICONTROL Feeds]** mit dem Status [Feed](/help/main/c-recommendations/c-products/feeds.md#status) verfolgen.

Während der Indizierung werden Produkte und Feed-Kopfzeilen vor den einzelnen Werten angezeigt, sodass Sie bereits nach Produkten suchen und Sammlungen, Ausschlüsse, Designs und Aktivitäten erstellen können.

Der Status „Erfolg“ bedeutet, dass die Datei gefunden und korrekt geparst wurde. Die zugehörigen Daten sind nur nach der Indizierung verfügbar, die bei größeren Dateien länger dauert. Ein Fehler kann durch eine falsche URL- oder FTP-Information, eine fehlende Datei oder einen Parsing-Fehler verursacht werden.

## Status und Indikatoren des Feeds {#concept_E475986720D1400999868B3DFD14A7A0}

In diesem Abschnitt werden die möglichen Feed-Status und deren Indikatoren beschrieben.

### Feed-Status {#status}

Folgende Statusoptionen stehen für Feeds zur Verfügung:

| Status | Beschreibung |
|--- |--- |
| **[!UICONTROL Synchronisierung]** | Feed-Setup-Details werden in [!DNL Target] gespeichert. |
| **[!UICONTROL Synchronisierung fehlgeschlagen]** | Feed-Setup-Details konnten nicht in [!DNL Target] gespeichert werden. Erneut versuchen. |
| **[!UICONTROL Keine Feed-Ausführung]** | Sie haben einen Feed erstellt, aber er wurde nicht geplant (die Häufigkeit ist auf „Niemals“ festgelegt). |
| Geplant am *Tag und Uhrzeit* | Der Feed wurde nicht ausgeführt, jedoch für eine bestimmte Uhrzeit an einem bestimmten Tag geplant. |
| **[!UICONTROL Warten auf Download]** | [!DNL Target] bereitet den Download der Feed-Datei vor. |
| **[!UICONTROL Feed-Datei wird heruntergeladen]** | [!DNL Target] lädt die Feeddatei herunter. |
| **[!UICONTROL Elemente importieren]** | [!DNL Target] importiert Elemente aus der Feed-Datei. |
| Feed erfolgreich importiert um *Zeit* | [!DNL Target] hat die Feed-Datei in sein Inhaltsbereitstellungssystem importiert. Änderungen an Elementattributen wurden im Inhaltsbereitstellungssystem vorgenommen und werden in Kürze in den bereitgestellten Empfehlungen berücksichtigt. Wenn die erwarteten Änderungen nicht angezeigt werden, versuchen Sie es erneut und aktualisieren Sie die Seite mit den Empfehlungen.<br>Hinweise:<ul><li>Wenn Änderungen an den Attributen eines Elements dazu führen, dass ein Element aus den Empfehlungen ausgeschlossen wird, wird der Ausschluss sofort angezeigt. Wenn ein Element neu hinzugefügt wird oder Änderungen an Attributen dazu führen, dass ein Element nicht mehr ** von den Empfehlungen ausgeschlossen wird, wird es erst bei der nächsten Algorithmusaktualisierung angezeigt, die innerhalb von 24 Stunden erfolgt.</li><li>Wenn dieser Status angezeigt wird, werden Aktualisierungen möglicherweise noch nicht in der Benutzeroberfläche der **[!UICONTROL Katalogsuche]** angezeigt. In **[!UICONTROL Katalogsuche]** wird ein separater Status aufgeführt, der angibt, wann der durchsuchbare Katalog zuletzt aktualisiert wurde.</li></ul> |
| Partieller Import fehlgeschlagen | Nicht alle Zeilen der Feed-Datei wurden hochgeladen. Siehe [Partieller Import fehlgeschlagen](#partial-import-failed). |
| **[!UICONTROL Fehler beim Indizieren]** | Die Index-Operation ist fehlgeschlagen. Erneut versuchen. |
| **[!UICONTROL Server nicht gefunden]** | FTP-, SFTP- oder URL-Speicherorte sind ungültig oder anderweitig nicht erreichbar. |

#### Partieller Import fehlgeschlagen {#partial-import-failed}

Zuvor war der Feed, wenn nicht alle Zeilen hochgeladen wurden, noch als erfolgreich markiert. Dadurch wurde der falsche Eindruck erweckt, dass alle Zeilen hochgeladen wurden. Die Meldung gibt nun an, was passiert ist: Der Feed wird als Teilimport fehlgeschlagen anstelle von Erfolg markiert.

Das folgende Szenario zeigt, warum ein partieller Feed-Import auftreten kann:

* Sie haben eine Feed-Datei für die Produktionsumgebung hochgeladen, z. B. 100 Zeilen.
* Der Feed wurde ausgeführt, 80 dieser Zeilen wurden hochgeladen und 20 Zeilen wurden aufgrund falscher Formatierung, Feldüberschreibungen usw. entfernt.
* Der Feed wurde in der Benutzeroberfläche als erfolgreich markiert, sodass der Eindruck entsteht, dass alle 100 Zeilen hochgeladen wurden.
* Sie erwarten einige dieser 20 Produkte bei der Lieferung einer Aktivität, aber es passiert nicht.
* Der Feed, den Sie hochgeladen haben, enthält die Produktdetails für die betreffenden Produkte, sie werden jedoch nicht im Backend angezeigt, wenn Sie die Abfrage über die Entitäts-API durchführen. Dies zeigt, dass sie sich nicht im Backend befinden.

Möchten Sie einen Feed aktualisieren (beispielsweise, um Änderungen an der Feedkonfigurierung oder -datei vorzunehmen), öffnen Sie den Feed, nehmen Sie die gewünschten Änderungen vor und klicken Sie auf **[!UICONTROL Speichern]**. Hochgeladene Entitäten laufen nach 61 Tagen ab. Siehe den Hinweis in der [Übersicht über Feeds](#concept_D1E9C7347C5D4583AA69B02E79607890) für die Upload-Häufigkeit.

### Feed-Statusindikatoren {#section_3C8A236C5CB84C769A9E9E36B8BFABA4}

Die folgenden Feedstatus-Indikatoren werden in der Spalte **[!UICONTROL Status]** angezeigt:

| Statusindikator | Beschreibung |
|--- |--- |
| Grüner Statusindikator | Wenn die Indexierung eines Feeds erfolgreich abgeschlossen wurde, zeigt ein grüner Statuspunkt an, dass der Feed einen erfolgreichen Status hat. |
| Gelber Statusindikator | Wenn ein Feed oder Feed-Index um 25 % der Feed-Frequenz verzögert wird, wird ein gelber Punkt für den Status angezeigt. Beispielsweise wird ein gelber Punkt angezeigt, damit ein Feed-Set täglich ausgeführt wird, wenn der Index sechs Stunden nach der geplanten Zeit nicht abgeschlossen wurde. Hinweis: Sobald der Feed-Status „Warten auf Index-Warteschlange“ lautet, sind die neu aktualisierten Werte in den Versand- und Verarbeitungskriterien verfügbar. |
| Weißer Statusindikator | Wenn ein Feed nicht geplant ist, gibt ein weißer Punkt für den Status an, dass der Feed noch nicht ausgeführt wurde. |
| Roter Statusindikator | Wenn der Feed keine Daten auf den Server hochladen kann, wird eine rote Statusanzeige angezeigt. |

Sehen Sie sich folgende Beispiele an:

**Beispiel 1:**

* Tag 1: Tägliche Zufuhr um 9:00 Uhr PST.
* Tag 2: Es ist 15:30 Uhr und der Feed läuft seit gestern um 9:00 Uhr nicht mehr.

Der Status ist gelb, da der Index vor rund 6,5 Stunden erstellt werden sollte. 6,5 Stunden + 24 ergibt 127 % des Feed-Zeitfensters.

**Beispiel 2:**

* &#x200B;1. Januar: monatliche Zufuhrvorgänge um 9:00 Uhr PST.
* &#x200B;3. Februar: Es ist 10:00 Uhr und der Feed läuft seit einem Monat, einem Tag und einer Stunde nicht mehr.

Der Status ist gelb, da der Index vor rund einem Tag und einer Stunde hätte ausgeführt werden müssen. Auch wenn dies nur (31 + (1 / 25)) / 30 = 1,03 % der Häufigkeitseinstellung ergibt, wurde der Höchstwert von einem Tag für die Verzögerung überschritten.

## Schulungsvideos

In den folgenden Videos erhalten Sie weitere Informationen zu den in diesem Artikel behandelten Konzepten.

+++ Grundlegendes zu -Feeds in Recommendations

Dieses Video enthält die folgenden Informationen:

* Den Zweck von Feeds verstehen
* Den Wert von Feeds verstehen

>[!VIDEO](https://video.tv.adobe.com/v/33908?captions=ger)

+++

+++ Erstellen eines Feeds

Dieses Video enthält die folgenden Informationen:

* Einen Feed einrichten
* Welchen Feed-Typ Sie verwenden sollten

>[!VIDEO](https://video.tv.adobe.com/v/33907?captions=ger)

+++

{{$include /help/_includes/do-not-localize/c-recommendations/ai-augmented-c-products-feeds.md}}
