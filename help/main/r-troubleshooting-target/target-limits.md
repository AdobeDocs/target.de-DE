---
keywords: zeichenbeschränkung;mbox-parameter;batch-bereitstellungs-api;profilparameter;beschränkungen;integrierte profile;maximum;beschränkung;bedingung;zeichen;best practice;orderid;orderTotal;mbox3rdPartyID;kategorie;categoryID;fehlerbehebung
description: Zeigen Sie eine Liste der Zeichenbeschränkungen und anderer Beschränkungen an, die Aktivitäten und andere Elemente in [!DNL Adobe Target] betreffen.
title: Welche Zeichen, Größen und sonstigen Beschränkungen gibt es in [!DNL Adobe Target]?
feature: Troubleshooting
role: Admin, Developer
level: Intermediate
mini-toc-levels: 3
exl-id: b318ab16-1382-4f3a-8764-064adf384d6b
TQID: 'https://experienceleague.adobe.com/C9NXf7sgqNPwX-vH5VmU-GhJApj-tHzQcf7t7w-P8i4'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: b1d5cd6a-4ed3-43f6-9a52-2721acea1129
    internal-label: Troubleshooting
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: d0d868ba40d84043a1ca27146e363cc9c2675baf
workflow-type: tm+mt
source-wordcount: '1814'
ht-degree: 28%
---

# Beschränkungen {#target-limits}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Suchen Sie nach den Zeichen- und anderen Beschränkungen (Angebotsgröße, Zielgruppen, Profile, Werte, Parameter usw.), die sich auf Aktivitäten und andere Elemente in [!DNL Adobe Target] auswirken, gruppiert nach Bereich.

>[!ENDSHADEBOX]

Die Kenntnis der Beschränkungen von [!DNL Adobe Target] hilft Ihnen beim Entwerfen von Aktivitäten, Zielgruppen und Implementierungen, die erwartungsgemäß funktionieren. In den Tabellen zeigt die Spalte **Typ** an, ob eine Beschränkung hart oder empfohlen ist.

>[!NOTE]
>
>Die auf dieser Seite aufgeführten Beschränkungen sind feste Beschränkungen, es sei denn, sie werden als empfohlen angegeben.
>
>Wenn sich ein empfohlenes Limit nähert oder überschritten wird, kann die Leistung langsamer werden. Langsame Ladezeiten der Oberfläche können ebenfalls durch eine sehr komplexe Aktivität bedingt sein, die viele Zielgruppen, Ziele und Erlebnisse enthält.
>
>Überprüfen Sie hochkomplexe Aktivitäten mit [!DNL Adobe] Consulting und testen Sie sie in einer eingeschränkten Umgebung, bevor Sie sie für die Produktion freigeben.

## Aktivitäten und Erlebnisse

| Element | Grenze | Typ | Details |
|---|---|---|---|
| Aktivitätsname | 250 Zeichen | Hard | |
| Aktive Live-Aktivitäten pro Konto | 10,000 | Empfohlen | |
| Aktive gespeicherte (und nicht beendete) Aktivitäten pro Konto | 10,000 | Empfohlen | |
| Erlebnisnamen | 50 Zeichen | Hard | |
| Erlebnisse pro **[!UICONTROL Erlebnis-Targeting]** (XT)-, **[!UICONTROL A/B-Test]**-, **[!UICONTROL Multivarianz-Test]** (MVT)- und **[!UICONTROL Automatisches Targeting]**-Aktivität | 2,000 | Hard | |
| Erlebnisse pro Automated Personalization-Aktivität (AP) | 30,000 | Hard | |
| Änderungen pro Erlebnis | 50 | Hard | Gilt für jede Aktivität. |
| Erfolgsmetriken pro Aktivität | 200 | Hard | |

## Zielgruppen, Zielgruppenbestimmung und Reporting

| Element | Grenze | Typ | Details |
|---|---|---|---|
| Zielgruppennamen | 255 Zeichen | Hard | |
| Wiederverwendbare Zielgruppen pro Konto | 20,000 | Empfohlen | |
| Zielgruppen pro Mbox, Metrik oder Erlebnis | 50 | Hard | |
| Berichterstellung für Zielgruppen/Segmente pro Aktivität | 50 | Hard | |
| Zielwerte der Bedingung | 1,000 | Empfohlen | Die Anzahl der zeilengetrennten Werte im Textbereich der Zielgruppenbestimmung, z. B. Eingabe von 1.000 Postleitzahlen in ein Postleitzahlziel. |

### Targeting-Regeln {#targeting-rules}

| Element | Grenze | Typ |
|---|---|---|
| Zeichen pro Targeting-Regelwert | 2,500 | Empfohlen |
| Eindeutige Werte pro Zielgruppe in allen Zielgruppenbestimmungsregeln | 50,000 | Empfohlen |
| Eindeutige Werte der Zielgruppenbestimmungsregeln pro Aktivität | 100,000 | Empfohlen |

## Mboxes und Parameter

| Element | Grenze | Typ |
|---|---|---|
| In-Mbox-Profilnamen | 128 Zeichen | Hard |
| URL-Adressen zur Mbox-Anfrage | 2.083 Zeichen | Hard |
| mbox3rdPartyId-Parameter | 256 Zeichen | Hard |

### Mbox-Namen {#mbox-names}

Das Limit für Mbox-Namen beträgt 250 Zeichen (feste Grenze).

Für [!DNL Delivery API] (at.js 2.*x*)-, Batch-Mbox-V2- und [!DNL Adobe Experience Platform Web SDK] (alloy.js)-Integrationen können Mbox-Namen ** alphanumerische Zeichen (A-Z, a-z, 0-9) und eines der folgenden Zeichen enthalten:

```
- , . _ / = ` : ; & ! @ # $ % ^ & * ( ) _ + | ? ~ [ ] { }
```

Bei at.js 1.*x*-Integrationen dürfen Mbox-Namen ** keines der folgenden Zeichen enthalten:

```
' " %22 %27 < > %3C %3E 
```

### In-Mbox-Profilattributwert {#in-mbox}

Die Beschränkung für In-Mbox-Profilattributwerte beträgt 256 Zeichen (feste Grenze).

Bei Verwendung von at.js 1.*x* werden Werte mit mehr als 256 Zeichen abgeschnitten. Bei Verwendung von at.js 2.*x* oder [!DNL Adobe Experience Platform Web SDK] wird beim Senden von Werten mit mehr als 256 Zeichen eine Fehlermeldung zurückgegeben. Werte werden nicht automatisch abgeschnitten.

### Mbox-Parameter {#mbox-parameters}

Die folgenden Beschränkungen gelten für mBox-Parameter (harte Beschränkungen).

+++ Für Standard-Mbox-Aufrufe

| Parametertyp | Grenze |
|---|---|
| Mbox-Parameter | 500 pro Mbox |
| Profilparameter | 500 pro Mbox |
| Andere Parameter (URL, verweisende URL usw.) | 50 pro Mbox für jeden anderen Parametertyp |

Diese Beschränkungen gelten, sofern die Anfrage nicht durch Webbrowser-Beschränkungen gekürzt wird.

+++

+++ Für die Batch-Bereitstellungs-API

Für die Batch-Bereitstellungs-API gelten die folgenden Einschränkungen:

| Anfrage | Grenze |
|---|---|
| Batch-Bereitstellungs-API | 50 Mboxes pro Batch-Anfrage |
| Batch-Bereitstellungs-API in der Mobile Services SDK | 50 Mbox-Parameter, 50 Profilparameter und 50 für jeden anderen Parametertyp |

Die Einschränkungen der Mobile Services SDK sind Einschränkungen der API selbst, sodass es nicht möglich ist, eine Anfrage zu senden, die mehr als diese Zahlen enthält. Wenn eine Anfrage diese Beschränkungen überschreitet, gibt die API die folgende Fehlermeldung zurück:

„Die Anzahl der mboxParameters darf 50 nicht überschreiten.“
+++

+++ Für die Endpunkte der **Batch-Mbox v2** und **Bereitstellungs-API**

Die folgenden Beschränkungen sind für die Endpunkte der **Batch-Mbox v2** und der **Bereitstellungs-API** festgelegt (die Beschränkungen sind für beide identisch):

| Parameter | Grenze |
|---|---|
| Mbox-Parameter | 100 |
| Mbox-Parametername | Maximale Länge von 128 |
| Mbox-Parameterwert | Darf nicht null sein. Limit von 5000. |
| Profilparameter | 50 |
| Name des Profilparameters | Maximale Länge von 128 |
| Profilparameterwert | Darf nicht null sein. Maximale Länge von 256. |

+++

### sessionID

Die Sitzungs-ID kann eine beliebige druckbare Zeichenfolge sein, mit Ausnahme von Leerzeichen, Fragezeichen ( ? ), geschweifte Klammern ( { } ) oder Schrägstriche ( / ). Die Länge muss zwischen 1 und 128 Zeichen betragen.

## Inhaltsbereitstellung und API-Aufrufe

### Target-API-Aufrufe

Das Limit beträgt 50 Aufrufe pro Minute für die APIs zur Aktualisierung von Admin-, Berichts- und Massenprofilen (feste Grenze). Diese Beschränkung gilt nicht für die APIs zu Versand und einfacher Profilaktualisierung.

Wenn Sie mehr als 50 API-Aufrufe pro Minute ausführen, gibt [!DNL Target] die Fehlermeldung „503 HTTP-Status“ zurück.

### Inhaltsbereitstellung {#content-delivery}

| Element | Grenze | Typ |
|---|---|---|
| Gleichzeitige [!DNL Target] Anfragen zur Inhaltsbereitstellung pro Benutzersitzung | 100 | Hard |
| Mboxes pro [!DNL Target] Mbox-Anfrage für Inhaltsbereitstellungs-Batch | 50 | Hard |
| HTTP-POST-Textgröße für [!DNL Target] Inhaltsbereitstellungsanfragen | 60 MB | Hard |
| Benachrichtigungen pro [!DNL Target] Versand-Batch-Anfrage | 50 | Empfohlen |

#### Gleichzeitige Anfragen

Wenn mehr als 100 gleichzeitige [!DNL Target] Anfragen zur Inhaltsbereitstellung für eine bestimmte Benutzersitzung gesendet werden, werden alle nachfolgenden Anfragen für diese Benutzersitzung blockiert. Zwei oder mehr Anfragen gelten als gleichzeitig, wenn sie alle an den [!DNL Target]-Server gesendet werden, bevor die Antwort für eine dieser Anfragen empfangen wird. [!DNL Target] verarbeitet gleichzeitige Anfragen für dieselbe Sitzung sequenziell.

Das Fehlerverhalten hängt von der Integration ab:

| Integration | Fehlerverhalten |
|---|---|
| Bereitstellungs-API und Batch-Mbox v2 | Fehlercode: HTTP 420: Zu viele Anfragen<br>Fehlermeldung: „Zu viele Anfragen mit derselben Sitzungs-ID“ |
| Legacy-Mbox-API | Standardinhalt mit Kommentar „Zu viele Anfragen mit derselben Sitzungs-ID“ |
| at.js | Standardinhalt wird angezeigt |

#### Batch-Mbox-Anfragen

Wenn mehr als 50 Mboxes pro [!DNL Target] Mbox-Anfrage für die Inhaltsbereitstellung angefordert werden, führt dies zu einem Antwort-Fehler-Code `HTTP 400` mit Fehlermeldung `size must be between 0 and 50`.

Batch-Mbox-Anfragen werden sequenziell verarbeitet, wodurch die gesamte Antwortzeit mit jeder Iteration erhöht wird. Je mehr Mboxes eine Batch-Anfrage enthalten, desto höher ist die zu erwartende Antwortlatenz und desto größer ist das Potenzial für Zeitüberschreitungen. Wenn das Erlebnis-Rendering bei Batch-Anfragen mit hoher Latenz blockiert wird, kann die Latenz zu einem schlechteren Benutzererlebnis führen, wenn Benutzer auf das Rendern von Erlebnissen warten.

#### Größe des Anfragetexts

Wenn die Größe des HTTP-POST-Textkörpers einer [!DNL Target] Inhaltsbereitstellungsanfrage 60 MB überschreitet, wird ein Antwort-Fehler-Code `HTTP 413 Request Entity Too Large` ausgegeben.

#### Batch-Benachrichtigungen

Das Überschreiten von 50 Benachrichtigungen pro [!DNL Target] Versand-Batch-Anfrage führt wahrscheinlich zu einer höheren Antwortlatenz und zu Timeouts.

Batch-Benachrichtigungsanfragen werden sequenziell verarbeitet, wodurch die gesamte Antwortzeit mit jeder Iteration verlängert wird. Je mehr Benachrichtigungen über die Batch-Anfrage erfolgen, desto höher ist die zu erwartende Antwortlatenz und desto größer ist das Potenzial für Zeitüberschreitungen. Einige zusätzliche Latenzen bei Batch-Benachrichtigungsanfragen können für einige Kunden akzeptabel sein, aber beachten Sie, dass Zeitüberschreitungen und nachfolgende erneute Versuche zu noch mehr Latenz führen können.

## Angebote

| Element | Grenze | Typ | Details |
|---|---|---|---|
| Angebotsnamen | 250 Zeichen | Hard | |
| Anzahl der Angebote | 150.000 Angebote insgesamt | Hard | Aktivitätssynchronisierungsfehler treten auf, wenn die Beschränkung von 150.000 Angeboten überschritten wird. |

### Angebotsgröße {#offer-size}

Die folgenden Größenbeschränkungen gelten für Angebote (harte Beschränkungen):

* 1024 KB für HTML-Angebote.
* 1024 KB (pro Erlebnis) für visuelle Angebote der Benutzeroberfläche.
* 1024 KB aus der API.

Bei der Verwendung einer globalen Mbox gilt die Beschränkung für den kompletten Satz an zurückgegebenen Inhalten für die Seite. Die Beschränkung der Angebotsseite optimiert die Seitenladezeit. Wenn der Grenzwert überschritten wird, wird folgende Meldung angezeigt:

„Der Inhalt für das Erlebnis ist für die Bereitstellung zu groß. Ändern Sie das Erlebnis, damit weniger Seiten-Code betroffen ist.“

## Profile und Skripte

| Element | Grenze | Typ | Details |
|---|---|---|---|
| Aktive Profilskripte (die aktiviert sind) | 300 | Empfohlen | |
| Profilskripte insgesamt pro Konto | 2,000 | Empfohlen | |
| Skriptprofil-Eingabefeld in der [!DNL Target]-Benutzeroberfläche | 2.000 Zeichen | Empfohlen | Das Limit hängt von der Größe der codierten Zeichenfolge ab, die viel länger als die unformatierte Zeichenfolge sein könnte. Wenn die Zeichenfolge zu groß ist, schlägt sie fehl, bevor sie [!DNL Adobe Target] erreicht. |
| Skriptprofilnamen | 50 Zeichen | Hard | |
| Skriptprofilwerte | 2.048 Zeichen | Hard | Siehe folgenden Abschnitt. |

Profilskripte können nur eine begrenzte Anzahl von Anweisungen ausführen. Weitere Informationen zur Reduzierung der Komplexität von Profilskripten finden Sie unter [Best Practices](/help/main/c-target/c-visitor-profile/profile-parameters.md#best).

### Skriptprofilwerte

Aus Leistungsgründen wird ein Rückgabewert empfohlen, der nicht länger als 256 Zeichen ist.

* Bei einem Zeichenfolgen-Rückgabewert wird das Skript vom System deaktiviert, wenn die Größe des Rückgabewerts 2.048 Zeichen überschreitet.
* Wenn für einen Array-Rückgabewert die Größe der verketteten Werte des Arrays größer als 2.048 Zeichen ist, wird das Skript vom System deaktiviert.

## Recommendations

| Element | Grenze | Typ | Details |
|---|---|---|---|
| categoryId-Parameter | 256 Zeichen | Hard | |
| orderId-Parameter | 120 Zeichen | Empfohlen | |
| orderTotal-Parameter | 120 Zeichen | Empfohlen | |
| productPurchasedId-Parameter | 50 Zeichen pro kommagetrenntem Wert, 250 Zeichen insgesamt | Hard | Einzelwerte mit einer Länge von mehr als 50 Zeichen werden vom System abgeschnitten. Gesamtlängen über 250 Zeichen führen zu einem Fehler 400. |

### Anzahl der Entitäten

| Element | Grenze | Typ | Details |
|---|---|---|---|
| Entitäten, auf die in einem Entwurf verwiesen wird, entweder hartcodiert oder durch Schleifen | 99 | Maximum | |
| Kataloggröße für optimale Leistung | Weniger als eine Million Elemente pro Umgebung und weniger als zehn Millionen Elemente in allen Umgebungen | Empfohlen | |
| Kataloggröße | 10 Millionen Elemente pro Umgebung und 100 Millionen Elemente in allen Umgebungen | Maximum | Wenn Sie zwischen einer Million und zehn Millionen Elemente pro Umgebung haben, wird die Leistung der Benutzeroberfläche **[!UICONTROL Katalogsuche]** beeinträchtigt. [!DNL Target Recommendations] produziert und sendet jedoch weiterhin Empfehlungen. |

### Benutzerdefinierte Entitätsattribute

Die maximale Anzahl von benutzerdefinierten Entitätsattributen ist 100. Die maximale Länge hängt vom Attributtyp und von der Sprache ab.

| Attributtyp | Grenze |
|---|---|
| Einzelwert | 15.000 Zeichen für 1-Byte- und 2-Byte-UTF-8-codierte Sprachen wie Englisch und andere lateinische Skript-Alphabete<br>10.000 Zeichen für 3-Byte-UTF-8-codierte Sprachen wie Chinesisch, Japanisch und Koreanisch |
| Mehrere Werte | 500 Werte mit 100 Zeichen pro Wert |

Die Gesamtanzahl der Zeichen über alle Werte eines Attributs mit mehreren Werten hinweg muss den Beschränkungen für die maximale Länge benutzerdefinierter Einzelwert-Entitätsattribute entsprechen.

### entity.id

| Implementierung | Grenze |
|---|---|
| Implementierungen, die die Erfassung von Kaufinformationen erfordern | 50 Zeichen |
| Implementierungen, für die nur ansichtsbasierte Algorithmen erforderlich sind | 1.000 Zeichen |

Die Beschränkung von 50 Zeichen wird erzwungen, da der mBox-Parameter `productPurchasedId` die entity.ids erfasst, wodurch die Zeichenanzahl auf 50 begrenzt wird.

Zu den ansichtsbasierten Algorithmen gehören „Ansicht/Ansicht“, „Am häufigsten angezeigt“, „Zuletzt angezeigt“ usw.

### excludedIds {#excludedid}

Das Limit beträgt 5 KB für POST-Anfragen und 2.083 Zeichen minus der Länge der URL für GET-Anfragen.

Bei GET-Anfragen begrenzt Microsoft Internet Explorer die URL auf 2.083 Zeichen, obwohl der Grenzwert für das Backend 5 KB beträgt, sodass der tatsächliche Grenzwert 2.083 Zeichen minus der aktuellen URL-Länge beträgt.

## Kundenattribute und -eigenschaften

| Element | Grenze | Typ | Details |
|---|---|---|---|
| Kundenattributnamen | 250 Zeichen | Hard | Über Feed oder API. |
| Kundenattribut-Alias-ID | 50 Zeichen | Hard | |
| Maximale Dateigröße für jeden Upload von Kundenattributen mithilfe der HTTP-Methode | 100 MB | Hard | |
| Maximale Dateigröße für jeden Upload von Kundenattributen mithilfe der FTP-Methode | 4 GB | Hard | |
| Kundenattribute zum Abonnieren zugelassen | 5 für [!DNL Target Standard] und 200 für [!DNL Target Premium] | Hard | |
| Eigenschaften | 5,000 | Empfohlen | |

{{$include /help/_includes/do-not-localize/r-troubleshooting-target/ai-augmented-target-limits.md}}
