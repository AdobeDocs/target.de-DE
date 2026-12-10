---
keywords: Recommendations-Feed;Feed-Status;Upload-Fehler;Verbindung testen;Fehlerbehebung
description: Erfahren Sie, wie Sie den Status eines Feeds lesen, Fehler beim Hochladen verstehen und häufige Feed-Fehler in [!DNL Adobe Target] [!DNL Recommendations] beheben.
title: Feed-Status und Upload-Fehler in [!DNL Target Recommendations]
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="Hier finden Sie Informationen zum Lieferumfang von Target Premium."
feature: Recommendations
role: User, Developer
level: Intermediate, Experienced
hide: true
hidefromtoc: true
exl-id: 2068cbdb-da07-4013-94fe-e28d8c1b4d68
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
source-git-commit: ca9a0f01ffff5c8a32c2a9d8d36c18042587c3fa
workflow-type: tm+mt
source-wordcount: '1039'
ht-degree: 4%
---
# Feed-Status und Upload-Fehler {#feed-statuses}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie den Status eines Feeds lesen, Fehler beim Hochladen verstehen und häufige Feed-Fehler beheben können.

>[!ENDSHADEBOX]

Verwenden Sie die Feed-Status und Indikatoren in der Liste **[!UICONTROL Feeds]**, um den Fortschritt eines Feeds zu verfolgen. Informationen zum Erstellen eines Feeds finden Sie unter [Feeds](/help/main/c-recommendations/c-products/feeds.md).

## Feed-Status {#status}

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
| **[!UICONTROL Teilweise importiert]** | Nicht alle Zeilen der Feed-Datei wurden hochgeladen. Siehe [Gründe für den Fehler bei einem Feed finden](#upload-errors). |
| **[!UICONTROL Fehler beim Indizieren]** | Die Index-Operation ist fehlgeschlagen. Erneut versuchen. |
| **[!UICONTROL Server nicht gefunden]** | FTP-, SFTP- oder URL-Speicherorte sind ungültig oder anderweitig nicht erreichbar. |

## Erfahren Sie, warum ein Feed fehlgeschlagen ist {#upload-errors}

Wenn ein Feed nur einige seiner Elemente nicht hochladen oder importieren kann, zeigt die Spalte **[!UICONTROL Status]** der Liste **[!UICONTROL Feeds]** **[!UICONTROL Fehler beim Hochladen]**, **[!UICONTROL Fehler beim Analysieren von Dateien]** oder **[!UICONTROL Teilweise importiert]** an. Um herauszufinden, was schiefgelaufen ist, verwenden Sie eine der folgenden Optionen.

**Option 1: Feed-Details öffnen**

1. Wählen Sie in der Liste **[!UICONTROL Feeds]** den Feed mit dem Status **[!UICONTROL Hochladen fehlgeschlagen]**, **[!UICONTROL Datei-Parsing fehlgeschlagen]** oder **[!UICONTROL Teilweise importiert]** aus.

   Das Dialogfeld Details zeigt das Datum und die Uhrzeit des letzten Versuchs, den Quelltyp, den Speicherort der Feed-Datei und die Anzahl der importierten Elemente im Vergleich zur Anzahl der Elemente in der Datei an.

1. Klicken Sie für einen teilweise importierten Feed auf **[!UICONTROL Fehlgeschlagene Elemente überprüfen]**, um die Elemente anzuzeigen, die nicht importiert werden konnten, und den Grund für jeden Fehler mit der Zeile und der Entitäts-ID.

   ![Feed-Seite erstellen](../assets/feeds_7.png)

1. Klicken Sie auf **[!UICONTROL Upload-Verlauf anzeigen]**, um die vorherigen Uploads des Feeds anzuzeigen.

1. Wenn Ihre Organisation Zugriff auf „Mitarbeiter“ hat, können Sie auch auf **[!UICONTROL Mitarbeiter um Hilfe bitten]** klicken, um Hilfe zur Behebung des Fehlers zu erhalten.

   ![Feed-Seite erstellen](../assets/feeds_8.png)

**Option 2: Upload-Verlauf öffnen**

1. Klicken Sie in der Liste **[!UICONTROL Feeds]** auf das Symbol **[!UICONTROL Weitere Aktionen]** (![Symbol für weitere Aktionen](/help/main/assets/icons/MoreSmallList.svg) ) des Feeds und wählen Sie **[!UICONTROL Upload-Verlauf anzeigen]**.

   ![Feed-Seite erstellen](../assets/feeds_5.png)

1. Select **[!UICONTROL Fehler]** bei der Ausführung anzeigen, für die der Grund nicht angezeigt wurde.

   ![Feed-Seite erstellen](../assets/feeds_6.png)

1. Wenn Ihre Organisation Zugriff auf „Mitarbeiter“ hat, können Sie auch auf **[!UICONTROL Mitarbeiter um Hilfe bitten]** klicken, um Hilfe zur Behebung des Fehlers zu erhalten.

Nachdem Sie den Grund gefunden haben, klicken Sie auf **[!UICONTROL Feed bearbeiten]**, ändern Sie die Feed-Konfiguration oder die Feed-Datei und klicken Sie dann auf **[!UICONTROL Speichern]**.

Die Ursachen für häufige Fehler finden Sie unter [Fehlerbehebung bei Fehlern beim Hochladen von Feeds](#troubleshoot-upload-errors).


## Fehlerbehebung bei Fehlern beim Hochladen von Feeds {#troubleshoot-upload-errors}

In der folgenden Tabelle sind die Fehler aufgeführt, die auftreten können, wenn ein Feed nicht alle seine Elemente hochladen oder importieren kann, und wie Sie diese beheben können.

| Fehler | Lösung |
|---|---|
| **Datei nicht gefunden (404)** | Unter der Feed-URL wurde keine Datei gefunden. Überprüfen Sie, ob der Dateipfad korrekt ist und ob die Datei noch vorhanden ist. |
| **Zugriff verweigert (403)** | Der Server, der die Datei hostet, hat keinen Zugriff. Stellen Sie sicher, dass die Datei öffentlich zugänglich ist oder dass [!DNL Target] sie herunterladen darf. |
| **Authentifizierung fehlgeschlagen (401 oder Anmeldeinformationen)** | [!DNL Target] konnte sich nicht bei dem Server anmelden, der die Datei hostet. Aktualisieren Sie den Benutzernamen und das Kennwort des Feeds. |
| **Server nicht gefunden (DNS)** | Die Server-Adresse wurde nicht gefunden. Überprüfen Sie den Host-Namen in der Feed-URL. |
| **Verbindung verweigert oder mit Zeitüberschreitung** | [!DNL Target] konnte keine Verbindung mit dem Server herstellen, der die Datei hostet. Stellen Sie sicher, dass der Server online ist und Verbindungen akzeptiert. |
| **Server-Fehler des Kunden** | Der Server, der die Datei hostet, hat einen Fehler zurückgegeben. Prüfen Sie, ob Ihr Server ordnungsgemäß funktioniert. |
| **FTP- oder FTPS-Download fehlgeschlagen** | [!DNL Target] konnte die Datei nicht von Ihrem FTP-Server herunterladen. Überprüfen Sie den FTP-Host, den Dateipfad und die Anmeldeinformationen. |
| **Datei konnte nicht abgerufen werden** | [!DNL Target] konnte die Datei nicht abrufen. Überprüfen Sie, ob die Feed-URL korrekt und erreichbar ist. |
| **Nicht unterstütztes Dateiformat** | Die Datei weist kein unterstütztes Format auf. Feeds müssen CSV- oder [!DNL Google Product Feed]-Dateien sein. |
| **Fehlende oder ungültige Kopfzeile** | Die Kopfzeile fehlt oder ist unvollständig. Stellen Sie sicher, dass die erste Zeile alle erforderlichen Spaltennamen enthält. Siehe das [CSV-Format](/help/main/c-recommendations/c-products/feeds.md#section_65CC1148C7DD448FB213FDF499D35FCA). |
| **FTP-Ordner nicht gefunden** | Der FTP-Ordner in den Feed-Einstellungen wurde nicht gefunden. Überprüfen Sie den Ordnerpfad. |
| **Analytics-Klassifizierung nicht gefunden** | [!DNL Target] konnte die [!DNL Analytics]-Klassifizierung, die der Feed verwendet, nicht finden. Überprüfen Sie die Klassifizierung in den Feed-Einstellungen. |
| **Teilweise importiert** | Einige Zeilen wurden übersprungen, da sie ungültig waren, sodass [!DNL Recommendations] möglicherweise einige Elemente übersehen hat. Überprüfen Sie die fehlgeschlagenen Elemente und korrigieren Sie dann die Quelldatei. Siehe das [CSV-Format](/help/main/c-recommendations/c-products/feeds.md#section_65CC1148C7DD448FB213FDF499D35FCA). |
| **Leerung fehlgeschlagen** | Beim Speichern des Feeds ist auf der Seite [!DNL Adobe] ein Fehler aufgetreten. Erstellen Sie ein Ticket für die Kundenunterstützung. |
| **Alle anderen Fehler** | Wenn Ihre Organisation Zugriff auf Kollegen hat, klicken Sie auf **[!UICONTROL Kollegen um Hilfe bitten]**, um den Fehler zu beheben. |

Nachdem Sie das Problem behoben haben, bearbeiten Sie den Feed und verwenden Sie **[!UICONTROL Verbindung testen]**, um zu bestätigen, dass [!DNL Target] den Feed erreichen kann, und speichern Sie dann den Feed.
