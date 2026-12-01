---
keywords: Mbox debuggen;Fehlerbehebung für Mbox;Mbox-Probleme;Flackern;mboxDebug;mboxTrace;Token;Debugger;Priorität;Aktivitätspriorität;Adobe Experience Cloud Debugger;orderConfirmPage mbox;SiteCatalyst Mbox kaufen;bester Verkauf;bestverkauftes Produkt
description: Hier finden Sie Tipps zur Fehlerbehebung, wenn der Inhalt auf Ihrer Seite nicht wie erwartet angezeigt wird. Erfahren Sie, wie Sie Fehler bei der Inhaltsbereitstellung beheben.
title: Wie kann ich Fehler bei der Inhaltsbereitstellung beheben?
feature: Activities
role: Developer, User
level: Intermediate, Experienced
exl-id: 887b7956-1d61-439a-8339-c150deb9a378
TQID: 'https://experienceleague.adobe.com/nkaoqcuoqMm67AnEjSg6dCnFDy-jvlwvD1a6YeXTkwk'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 6efa6b7a-8062-5c41-aef4-b4853cc306ae
    internal-label: Activities
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '1677'
ht-degree: 55%
---
# Fehlerbehebung bei der Inhaltsbereitstellung {#content-trouble}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie die Inhaltsbereitstellung in [!DNL Adobe Target] debuggen, wenn Ihre Seite nicht den erwarteten Inhalt anzeigt.

>[!ENDSHADEBOX]

Wenn auf einer Seite der erwartete Inhalt nicht angezeigt wird, kann die Ursache ein Fehler im Aktivitäts-Code, eine fehlende oder falsch platzierte [!DNL Target]-Anfrage oder ein Konflikt mit einer anderen Aktivität sein. Überprüfen Sie Ihre Aktivität oder Ihren Kampagnen-Code sorgfältig, da ein Tippfehler oder ein anderer Fehler die Anzeige des erwarteten Inhalts verhindern kann. Verwenden Sie dann mboxTrace, mboxDebug oder Adobe Experience Cloud Debugger, um die [!DNL Target]-Anfrage zu überprüfen.

**mboxDebug** ist besonders hilfreich, wenn Sie [!DNL Target] auf Ihrer Seite einrichten, um sicherzustellen, dass die [!DNL Target]-Anfrage ausgelöst und das Cookie gesetzt wird. Es geht jedoch nicht auf Details ein, die beim Debuggen der Inhaltsbereitstellung nützlich sind. Wenn Ihre Aktivität nicht auf Ihrer Seite erscheint oder unerwünschter Inhalt eingeblendet wird, verwenden Sie mboxTrace, um die Seite ausführlich zu untersuchen und Fehler zu diagnostizieren.

## Debugging-Tools {#debugging-tools}

### Abrufen des Autorisierungs-Tokens {#section_BED130298E794D1FA229DB7C3358BA54}

mboxTrace und mboxDebug können Kampagnendaten und Profildaten für externe Parteien verfügbar machen. Daher ist ein Autorisierungs-Token erforderlich. Das Autorisierungstoken kann in der [!DNL Target]-Benutzeroberfläche abgerufen werden. Das Token ist sechs Stunden lang gültig.

Für die Generierung eines Authentifizierungstokens benötigen Sie eine der folgenden Benutzerberechtigungen:

* Mindestens **[!UICONTROL Editor]**-Berechtigung (oder **[!UICONTROL Genehmiger]**)

  Weitere Informationen für [!DNL Target Standard]-Kunden finden Sie unter [Festlegen von Rollen und Berechtigungen](/help/main/administrating-target/c-user-management/c-user-management/user-management.md#roles-permissions) für *Benutzer*. Weitere Informationen für [!DNL Target Premium]-Kunden finden Sie unter [Konfigurieren von Enterprise-Berechtigungen](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md).

* Administratorrolle auf der Ebene Arbeitsbereich/Produktprofil

  Arbeitsbereiche stehen nur [!DNL Target Premium]-Kunden zur Verfügung. Weitere Informationen finden Sie unter [Konfigurieren von Enterprise-Berechtigungen](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md).

* Administratorrechte (Berechtigung „Sysadmin“) auf der [!DNL Adobe Target]-Produktebene

So wird das Autorisierungstoken abgerufen:

1. Zugriff auf **[!UICONTROL Administration]** > **[!UICONTROL Implementierung]**.
1. Klicken Sie im Abschnitt mit den Debuggingwerkzeugen auf **[!UICONTROL Neues Authentifizierungstoken erstellen]**.

   ![Neues Authentifizierungstoken erstellen](/help/main/c-implementing-target/c-considerations-before-you-implement-target/c-methods-to-get-data-into-target/assets/debugger-auth-token.png)

1. Fügen Sie das generierte Token Ihrer URL als Parameter hinzu, um eines der erweiterten Debuggingwerkzeuge zu aktivieren.

   ![Autorisierungstoken](/help/main/c-implementing-target/c-considerations-before-you-implement-target/c-methods-to-get-data-into-target/assets/auth-token.png)

### mboxTrace {#section_256FCF7C14BB435BA2C68049EF0BA99E}

Mit mboxTrace können Sie an [!DNL Target]-Antworten angehängte Trace-Informationen abrufen. Trace-Informationen spiegeln das Ergebnis eines [!DNL Target]-Aufrufs (z. B. eine Konversion oder eine Impression) sowie alle weiteren Daten wider, die dazu beitragen festzustellen, weshalb es zu diesem Ergebnis gekommen ist, beispielsweise eine Reihe verfügbarer Niederlassungen, zwischen denen während einer Kampagne eine Auswahl getroffen wurde. Verwenden Sie diese Informationen für eine Fehlerdiagnose der Inhaltsbereitstellung.

Die folgenden Parameter stehen zur Verfügung:

| mboxTrace-Optionen | Resultat |
|--- |--- |
| `?mboxTrace=console` | Wird im Konsolenprotokoll als Objekt ausgegeben.<br>Bei „at.js“ können Sie kein neues Browser-Fenster öffnen oder wie bei „mbox.js“ (inzwischen nicht mehr unterstützt) eine Ausgabe in der Konsole veranlassen. Sie müssen stattdessen die Netzwerkanforderung prüfen und unter „Vorschau“ (Chrome) oder „Antwort“ (Firefox) nachsehen. |
| `?mboxTrace=json` | Wird im Konsolenprotokoll als buchstäbliche JSON-Zeichenfolge ausgegeben |
| `?mboxTrace=window` | Wird im Pop-up-Fenster als JSON-Zeichenfolge ausgegeben |
| `?mboxTrace=disable` | Schaltet den Trace-Sitzungsmodus ab |

**Beispiel für mboxTrace-Aufruf**

`https://www.mysite.com/page.html?mboxTrace=window&authorization=f543abf-0111-4061-9619-d41d665c59a6`

Die Ausgabe zeigt detaillierte Informationen über Ihren Inhalt an. mboxTrace zeigt Details zu Ihrer Kampagne oder Aktivität und Ihrem Profil an. Außerdem enthält es eine Momentaufnahme des Profils vor der Ausführung sowie eine Momentaufnahme der Änderungen nach der Ausführung. Es zeigt außerdem, welche Kampagnen oder Aktivitäten für jeden Ort ausgewertet wurden.

Ein Teil der Informationen umfasst übereinstimmende und nicht übereinstimmende Segment- und Ziel-IDs:

* **SegmentId**: IDs von Segmenten, entweder aus der Bibliothek mit den wiederverwendbaren Segmenten oder anonyme Segmente, die für die spezifische Kampagne erstellt wurden.
* **TargetId**: IDs von Zielen, entweder aus der Bibliothek mit den Zielausdrücken oder anonyme Ziele für beliebige Segmente aus der Kampagne.
* **Unmatched**: Die Anforderung in diesem Aufruf wurde für diese Segmente oder Ziele nicht zugelassen.
* **Matched**: Die Anforderung wurde für die angegebenen Segmente oder Ziele zugelassen.

**Verwenden von mboxTrace auf Seiten mit Empfehlungen**: Wenn Sie mboxTrace als Abfrageparameter auf Seiten mit Empfehlungen hinzufügen, wird das Recommendations-Design der Seite durch ein mboxTrace-Detailfenster ersetzt. In diesem Fenster werden ausführliche Informationen zu Ihren Empfehlungen angezeigt, darunter:

* Zurückgegebene Empfehlungen im Vergleich zu abgefragten Empfehlungen
* Der verwendete Schlüssel und ob er Empfehlungen generiert
* Nach Kriterien erstellte Empfehlungen im Vergleich zu Backup-Empfehlungen
* Kriterienkonfiguration
* Angewendete Aus- und Einschlüsse
* Auflistungsregeln

`=console`, `=json` oder `=window` müssen nicht in den Abfrageparameter aufgenommen werden. Wenn Sie mit den mboxTrace-Details fertig sind, fügen Sie `=disable` hinzu und drücken Sie die **[!UICONTROL Eingabetaste]**, um zum normalen Anzeigemodus zurückzukehren.

Die normale Funktionsweise und Erscheinung Ihrer Website wird durch mboxTrace nicht beeinträchtigt. Besucher sehen Ihr normales Recommendations-Design.

### mboxDebug {#mboxdebug}

Ergänzen Sie zur Verwendung von mboxDebug Ihre URL um einen mboxDebug-Parameter. Die folgende Tabelle enthält Informationen zu URL-Parametern von [!DNL Target] für Antworten.

Beachten Sie, dass einige mboxDebug-Parameter mit oder ohne Authentifizierung verfügbar sind.

| URL-Parameter | Zielsetzung |
|--- |--- |
| `mboxDebug=1` | Debugger<br>Wenn Sie diesen Parameter zu einer URL mit definierten Target-Anforderungen hinzufügen, wird ein Pop-up-Fenster mit hilfreichen Details zur Fehlerbehebung geöffnet. Cookie-Informationen, die PCid und Sitzungs-ID-Werte sind ausgeschrieben und alle URLs sind sichtbar. Klicken Sie auf eine Target-Anforderungs-URL, um die Antwort für diese [!DNL Target]-Anforderung einzublenden. Weitere Details finden Sie unter [mbox_debug.pdf](/help/main/assets/mbox_debug.pdf). |
| `mboxDisable=1` | Deaktivieren von Mboxes auf der Seite |
| `mboxOverride.browserIp=<Insert IP address>` | Geotargeting-Test<br>Mit diesem URL-Parameter wird das Geotargeting getestet. Geben Sie eine IP-Adresse als Wert für dieses Attribut ein, und das Geotargeting [!DNL Target] bewertet diese IP-Adresse als mit einem in einer Kampagne festgelegten Geotargeting oder einer festgelegten Segmentierung abgeglichen. |

>[!NOTE]
>
>Geben Sie das URL-Fragment nach den Zeichenfolgeparametern der Abfrage ein. Alles nach dem ersten `#` wird als Fragmentkennung interpretiert und würde dazu führen, dass die Debugging-Parameter nicht korrekt funktionieren.

### Adobe Experience Cloud-Debugger {#section_A2798ED3A431409690A4BE08A1BFCF17}

Der Adobe Experience Cloud-Debugger hilft Ihnen, Ihre [!DNL Target]-Implementierung zu verstehen. Sie können die Bibliothekskonfiguration anzeigen, sicherstellen, dass Ihre benutzerdefinierten Parameter korrekt weitergeleitet werden, die Konsolenprotokollierung aktivieren und alle [!DNL Target] Anfragen deaktivieren. Nachdem Sie sich bei Experience Cloud authentifiziert haben, können Sie mboxTrace verwenden, um Ihre Aktivität und Zielgruppenqualifikationen sowie Ihr Besucherprofil zu überprüfen.

Weitere Informationen finden Sie in den [Schulungsvideos](#training-videos) am Ende dieser Seite und [Debugging von at.js mit Adobe Experience Cloud Debugger](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/target-debugging-atjs.html?lang=de){target=_blank}.

## Häufige Probleme {#common-problems}

+++ Topverkäufe werden nicht in Recommendations angezeigt.

Der Aufruf *`SiteCatalyst: purchase`* kann nicht für Traffic-Daten des Einkaufsalgorithmus verwendet werden. Verwenden Sie stattdessen den Aufruf *`orderConfirmPage`*.

+++

</br>

+++ Formularbasierte Aktivitäten kollidieren mit Target Classic-Aktivitäten

Formularbasierte Aktivitäten, die mit [!DNL Target Standard/Premium] erstellt wurden, kollidieren möglicherweise mit Aktivitäten, die in der Benutzeroberfläche von [!DNL Target Classic] erstellt wurden und die gleiche [!DNL Target]-Anforderung verwenden. Weitere Informationen finden Sie unter [Aktivitätspriorität](/help/main/c-activities/priority.md).

+++

</br>

+++ Das Cookie [!DNL Target] wird nicht gesetzt

Wenn Ihre Website eine Subdomain hat, z. B. [!DNL us.domain.com], Sie jedoch das Cookie [!DNL Target] auf [!DNL domain.com] (anstelle von [!DNL us.domain.com]) setzen müssen, müssen Sie die Einstellung von `cookieDomain` überschreiben. Weitere Informationen finden Sie unter [targetGlobalSettings()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/targetglobalsettings.html?lang=de){target=_blank}.

+++

</br>

+++ Inhalte flackern oder werden nicht angezeigt, wenn ein Element auch Teil der Adobe Experience Manager-Personalisierung ist

Wenn ein DOM-Element zum Personalisierungs-Targeting von Adobe Experience Manager (AEM) und zu einer [!DNL Target]-Aktivität gehört, flackert der Inhalt von [!DNL Target] möglicherweise, oder er wird nicht angezeigt.

Um dies zu beheben, können Sie die AEM-Personalisierung für Seiten deaktivieren, auf denen [!DNL Target] ausgeführt wird.

+++

</br>

+++ Umleitungs- und Remote-Angebote können aufgrund einer ungültigen URL nicht bereitgestellt werden

Wenn das Umleitungs- oder Remote-Angebot eine ungültige URL verwendet, kann es möglicherweise nicht bereitgestellt werden.

* Bei Umleitungsangeboten kann die Antwort [!DNL Target] `/* invalid redirect offer URL */` enthalten.
* Bei Remote-Angeboten kann die Antwort [!DNL Target] `/* invalid remote offer URL */` enthalten.

Sie können die [!DNL Target]-Antwort im Browser oder mit mboxTrace überprüfen. Weitere Informationen zu gültigen URLs finden Sie unter [https://tools.ietf.org/html/std66](https://tools.ietf.org/html/std66).

+++

</br>

+++ [!DNL Target] Anfragen werden auf meiner Site nicht ausgelöst

at.js löst [!DNL Target] Anfragen nicht aus, wenn Sie einen ungültigen Doctype verwenden. at.js erfordert den Doctype HTML 5.

+++

## Aktivitäten mit Abfragezeichenfolgen-Parametern in der URL {#query-strings}

Die **[!UICONTROL Aktivitäts-URL]** bestimmt die Seite, die Besucher für die Aktivität qualifiziert, und rendert die Aktivitätserlebnisse für Benutzer. Wenn Sie bei der Aktivitätserstellung dazu aufgefordert werden, stellt das Eingeben der vollständigen URL nicht immer sicher, dass der Inhalt auf dieser Website auch bereitgestellt wird, insbesondere bei URLs, die Abfragezeichenfolgen-Parameter enthalten.

Standardmäßig öffnet [!UICONTROL Visual Experience Composer] (VEC) die Seite, die in Ihren [Visual Experience Composer-Einstellungen](/help/main/administrating-target/visual-experience-composer-set-up.md) angegeben ist. Sie können während der Erstellung der Aktivität eine andere Seite angeben.

Um nach dem Öffnen von VEC eine andere Seite anzuzeigen, klicken Sie auf das Zahnradsymbol **[!UICONTROL Konfigurieren]**, wählen Sie **[!UICONTROL Seitenbereitstellung]** aus und geben Sie dann die gewünschte URL im Feld **[!UICONTROL Aktivitäts-URL]** an.

![Konfigurieren der Benutzeroberfläche für Seitenbereitstellungseinstellungen](assets/configure-page-delivery.png)

Wenn die URL Abfragezeichenfolgenparameter enthält, ist die Seite möglicherweise nicht für die Aktivität qualifiziert oder zeigt den personalisierten Inhalt an. Unabhängig von Ihrer Zielgruppe können Sie zur Definition Ihrer Abfrageparameter zusätzlich zur Basis-URL Vorlagenregeln einfügen.

Die folgenden Optionen können verwendet werden, um zusätzliche Vorlagenregeln einzuschließen:

* **Option 1:** Replizieren Sie die URL und behalten Sie sie in der Vorlagenregel bei - mit der Option „contains“

  +++ Anzeigen der Vorlagenregel-Einrichtung

  Diese Option stellt sicher, dass diese URL für die Aktivität geeignet ist. Beachten Sie jedoch, dass damit Sonderfälle verbunden sind, die Ihre Berichtsdaten mit zusätzlichen Einträgen zu URLs beeinflussen können, die die Basis-URL enthalten.

  In diesem Szenario lautet die URL `https://shopping.mycart.com?type=Summers%20Offers`, und zusätzliche Vorlagenregeln „enthalten“ dieselbe URL, getrennt durch einen OR-Operator:

  ![Replizieren einer URL in Vorlagenregeln](assets/option1.png)

  +++

* **Option 2:** Schränken Sie die URL-Bedingung „contains“ auf die Abfragezeichenfolge ein.

  +++ Anzeigen der Vorlagenregel-Einrichtung

  Der in der vorherigen Option beschriebene Sonderfall wird in dieser Option angewendet, aber hier ist die bedingte Einrichtung auf die Abfragezeichenfolge beschränkt.

  In diesem Szenario lautet die URL `https://shopping.mycart.com?type=Summers%20Offers` und zusätzliche Vorlagenregeln „enthalten“ nur die Abfragezeichenfolge, getrennt durch einen OR-Operator:

  ![Vorlagenregel enthält nur die Abfragezeichenfolge](assets/option2.png)

  +++

* **Option 3:** Anstatt die vollständige URL anzugeben, nutzen Sie einen bestimmten Teil der URL

  +++ Anzeigen der Vorlagenregel-Einrichtung

  In diesem Szenario lautet die URL `https://shopping.mycart.com?type=Summers%20Offers`, und zusätzliche Vorlagenregeln geben eine **[!UICONTROL Abfrage]** mit **[!UICONTROL Typ]** > **[!UICONTROL ist (von Schreibweise abhängig)]** > type=Summers%20Offers an, getrennt durch einen OR-Operator:

  ![Vorlagenregel, die einen bestimmten Teil der URL nutzt](assets/option3.png)

  +++

## Maskieren von Anführungszeichen in Profilattributwerten {#escape}

Wenn Sie Werte senden, die doppelte Anführungszeichen in einem [!DNL Target]-Profilattribut enthalten, müssen Sie sie wie unten dargestellt doppelt mit Escape-Zeichen versehen.

```
adobe.target.trackEvent({
    "mbox": "data-collection",
    "params":    {
        "profile.tagLine": "Escape \\\"Double Quotes\\\" like this."
    }
});
```

## Schulungsvideos {#training-videos}

In den folgenden Videos erhalten Sie weitere Informationen zu den in diesem Artikel behandelten Konzepten.

### Hinzufügen der Erweiterung ![Tutorial-Badge](/help/main/assets/tutorial.png)

>[!VIDEO](https://video.tv.adobe.com/v/33823?captions=ger)

### Grundlegende Fehlerbehebung in Adobe Target ![Tutorial-Badge](/help/main/assets/tutorial.png)

>[!VIDEO](https://video.tv.adobe.com/v/33824?captions=ger)

### Mbox Trace ![Tutorial-Badge](/help/main/assets/tutorial.png)

>[!VIDEO](https://video.tv.adobe.com/v/33896?captions=ger)

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-c-troubleshooting-activities-content-trouble.md}}
