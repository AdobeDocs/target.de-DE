---
keywords: Fehlerbehebung; häufig gestellte Fragen; FAQ; FAQs; Targets; Zielgruppen
description: Häufig gestellte Fragen (FAQs) zu Erlebnis-Targeting und Zielgruppen für Adobe-[!DNL Target]-Aktivitäten anzeigen.
title: Wo finde ich Fragen und Antworten zu Zielen und Zielgruppen?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: f829bd4a-852a-4eb1-85d1-89e74c14b37e
TQID: https://experienceleague.adobe.com/WI8A9wqYpjiCCUABg5cBxJ92WwFLYN7qM-0DeYkrxOk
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
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1007'
ht-degree: 49%
---
# Häufig gestellte Fragen zu Zielen und Zielgruppen

Liste der häufig gestellten Fragen zu Erlebnis-Targeting und Zielgruppen

## Wie wertet [!DNL Target] URLs beim Targeting aus? {#url}

Target bewertet URLs unterschiedlich, je nachdem, ob Sie beim Erstellen einer Aktivität das Zielgruppen-URL-Targeting verwenden oder beim Erstellen einer Zielgruppe das URL-Targeting verwenden.

Betrachten Sie die folgende URL:

`http://www.example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`

### Zielgruppen-URL-Targeting

Um beim Erstellen einer Aktivität das Audience-URL-Targeting anzuwenden, klicken Sie auf der Seite **[!UICONTROL Erlebnisse]** (Schritt 1 des Drei-Schritte-Workflows) auf das Symbol **[!UICONTROL Konfigurieren]** (Symbol ![Konfigurieren](/help/main/assets/icons/Setting.svg) ), klicken Sie auf **[!UICONTROL Seitenbereitstellung]** und geben Sie dann die gewünschte URL an.

![Seitenbereitstellungs-URL](/help/main/c-target/c-troubleshooting-targets-and-audiences/assets/activity-url.png)

Die Zielgruppen-URL-Zielgruppenbestimmung sucht nach einer exakten URL-Übereinstimmung. Wenn die URL übereinstimmt, berücksichtigt Target keine weitere Logik. Wenn in der obigen URL die Aktivität auf `www.example.com` ausgelöst werden soll, stimmt die URL mit den folgenden URLs überein, da das Targeting von Zielgruppen-URLs abfragenunabhängig ist:

* `www.example.com?query=something`
* `www.example.com?query=anything`
* `www.example.com?query=nothing&qa=true&stuff=random&product=shoes&height=superTall`

Über die Audience-Bestimmung auf der URL hinaus können Sie auch bestimmte Werte angeben, die in der Abfrage verwendet werden können.

Zielgruppen-URL-Targeting und URL-Targeting, die über **[!UICONTROL Vorlagenregeln]** hinzugefügt wurden, werden als URL-Targeting ausgewertet (siehe URL-Targeting unten).

### URL-Targeting {#url-targeting}

Um das URL-Targeting beim Erstellen einer Zielgruppe anzuwenden, klicken Sie auf **[!UICONTROL Seiten der Website]** ziehen und ziehen Sie sie in den Fensterbereich **[!UICONTROL Zielgruppen erstellen]**, klicken Sie auf **[!UICONTROL Seiten der Website]**, wählen Sie eine Option aus der ersten Dropdown-Liste (**[!UICONTROL Aktuelle Seite]**, **[!UICONTROL Vorherige Seite]** oder **[!UICONTROL Landingpage]**), wählen Sie **[!UICONTROL URL]** aus der zweiten Dropdown-Liste aus, geben Sie einen Auswerter an und geben Sie dann die gewünschte URL an.

![Seiten der Site > Aktuelle Seite > URL](/help/main/c-target/c-troubleshooting-targets-and-audiences/assets/site-url.png)

Beim URL-Targeting wird aus der URL ein Satz auszuwertender Regeln:

* URL = `example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`
* Domain = `example.com`
* Pfad = `path1/path2/path3`
* Abfrage = `queryStringParam1=test123&queryStringParam2=test7`

## Wertet [!DNL Target] beim Erstellen komplexer URL-Zeichenfolgen die gesamte URL aus?

Wenn Sie denselben Parameternamen mehrmals in einer URL-Zeichenfolge verwenden, berücksichtigt HTTP den ersten Parameternamen und ignoriert nachfolgende Parameter mit demselben Namen.

Beispiel: in der folgenden URL-Zeichenfolge:

`https://www.adobe.com/SearchResults.aspx?sc=BM&fi=1&fr=1&ps=0&av=0&Category=C0010438&Category=C000047`

Die erste Instanz des Parameters `Category` wird ausgewertet, der zweite Parameter `Category` wird ignoriert.

Es empfiehlt sich, mehrere Werte einer einzelnen Kategorie zuzuordnen, wie unten dargestellt:

`https://www.adobe.com/SearchResults.aspx?sc=BM&fi=1&fr=1&ps=0&av=0&Category=C0010438,C000047`

## Warum werden beim Erstellen von Zielgruppen vorgefertigte Zielgruppen unter der Bibliothek [!DNL Target] unter anderen Kategorien gefunden? {#section_9EBF5B0F9DF94168A15B92B905CCF7E0}

Vorab eingestellte Zielgruppen in der Target-Bibliothekskategorie sind veraltete Zielgruppen und bestehen auch in anderen Kategorien. Beispiel: Die veraltete Target-Bibliothek > Zielgruppe „Neue Besucher“ verfügt über ein aktuelleres Gegenstück: Besucherprofil > Neuer Besucher.

Best Practice ist, die neuen Zielgruppen einzusetzen, da diese eine bessere Leistung erzielen. Einigen Kunden verwenden möglicherweise ältere, voreingestellte Zielgruppen, die aus diesem Grund nicht aus der Target-Oberfläche gelöscht wurden.

## Wie erkenne ich, wie Traffic zwischen Zielgruppen aufgeteilt wird? {#section_067EEFB956E7465CBF77EC86834470AB}

Standardmäßig wird Traffic gleichmäßig zwischen Erlebnissen aufgeteilt. Sie können jedoch für jedes Erlebnis Prozentziele angeben. In diesem Fall wird eine zufällige Nummer generiert und diese Nummer wird verwendet, um das anzuzeigende Erlebnis auszuwählen. Die sich ergebenden Prozentzahlen entsprechen möglicherweise nicht genau den festgelegten Zielen, allerdings bedeutet mehr Traffic, dass die Erlebnisse enger auf die beabsichtigen Ziele aufgeteilt werden sollten.

## Welches Erlebnis wird angezeigt, wenn sich ein Benutzer für eine Aktivität qualifiziert, in der mehrere Erlebnisse mit verschiedenen qualifizierten Zielgruppen enthalten sind? {#section_94A60B11212D48FD8AB0803C6C7E7253}

Der Benutzer qualifiziert sich für das erste Erlebnis/die erste Zielgruppe, das/die auf der **[!UICONTROL Target]**-Seite der Aktivität angezeigt wird.

Angenommen, in Erlebnis/Zielgruppe werden Windows als Erlebnis A, iOS als Erlebnis B und Kalifornien als Erlebnis C aufgeführt. Ein Benutzer aus Kalifornien, der ein Windows-Gerät verwendet, qualifiziert sich sowohl für Experience A (Windows-Zielgruppe) als auch für Experience C (Kalifornische Zielgruppe). Dem Benutzer wird in diesem Fall Erlebnis A angezeigt, da es in der Liste auf der Target-Seite vor Erlebnis C aufgeführt wird.

## Warum unterscheiden sich die Namen für dieselbe Zielgruppe in [!DNL Target] , Adobe Audience Manager (AAM) und die Zielgruppenbibliothek in den zentralen Services? {#section_F67E61A607B6444C8DAA4F99C3E95AED}

Zielgruppennamen in [!DNL Target] sind eindeutig; in [!DNL AAM] und [!DNL Audience Library] können Sie jedoch für mehrere Zielgruppen denselben Namen haben (wenn sie sich in verschiedenen Ordnern befinden). Wenn [!DNL Target] auf einen Zielgruppennamen trifft, der einer [!DNL AAM]- oder [!DNL Audience Library]-Zielgruppe entspricht, hängt [!DNL Target] ein &quot;#&lt;Nummer>&quot; an den Namen an.

So könnten Ihnen beispielsweise folgende Zielgruppen angezeigt werden: „PC-Nutzer“ (in [!DNL AAM]) und „PC-Nutzer #1“ (in [!DNL Target]).

## Warum kann ich eine Zielgruppe nicht umbenennen? {#section_54E420556F534D20836E261E253D8B97}

Einige Zielgruppen wurden vorab eingerichtet, darunter „Neue Besucher“ und „Wiederkehrende Besucher“. Diese voreingestellten Zielgruppen können von Benutzern nicht umbenannt werden.

## Warum werden nicht alle Profilparameter in der Benutzeroberfläche von [!DNL Target] angezeigt? {#section_3CD947D15C984EE9AD19550220E0E8BD}

[!DNL Target] erlaubt pro Mbox-Aufruf maximal 50 eindeutige Profilattribute. Wenn Sie mehr als 50 Profilattribute an [!DNL Target] übergeben müssen, können Sie sie mit der API-Methode **[!UICONTROL Profil-Update]** übergeben. Weitere Informationen finden Sie unter [Profilupdate](https://developers.adobetarget.com/api/#authentication-tokens) in der Dokumentation zur Adobe Target-API.

## Warum sehen Besucher Erlebnisse für eine AP-Aktivität, die sie nicht sehen sollten? {#section_41CECEAE0881446A8D9F3B016857914B}

Aktivitäten vom Typ „Automatisierte Personalisierung“ werden einmal pro Sitzung ausgewertet. Wenn für ein bestimmtes Erlebnis qualifizierte aktive Sitzungen vorhanden waren und diesen nun neue Angebote hinzugefügt werden, wird Benutzern der neue Inhalt zusammen mit den zuvor angezeigten Angeboten angezeigt. Da sie zuvor für diese Erlebnisse qualifiziert wurden, werden sie ihnen weiterhin für die Dauer der Sitzung angezeigt. Wenn Sie dies bei jedem einzelnen Seitenbesuch auswerten möchten, sollten Sie zum Aktivitätstyp Erlebnis-Targeting (XT) wechseln.

## Warum werden Änderungen an über die API erstellten Zielgruppen nicht in der Benutzeroberfläche von [!DNL Target] angezeigt? {#section_6BEB237CAC004A06A290F9644E5BF0FB}

Im Gegensatz zu Angeboten und Profilskripten werden Änderungen, die per API an mit Target Standard erstellten Zielgruppen vorgenommen werden, derzeit nicht mit der Target-UI synchronisiert.

## Zeichenfolgen, die Zahlen darstellen (Fließkommazahlen werden ebenfalls unterstützt), werden als Zahlen verglichen.{#strings-that-represent-numbers}

Wenn der linke und rechte Teil der Gleichheitsausdrücke als eine Zahl analysiert werden kann, werden die beiden Teile als Zahlen und nicht als Zeichenfolgen verglichen.

Beispiel:

| Wert | Targeting-Kriterien | Ergebnis |
| --- | --- | --- |
| 1.0 | gleich 1 | wahr |
| 1 | equalsIgnoreCase 1.0 | wahr |
| 1.230 | gleich 1 | wahr |
| 1.500 | gleich 1,5 | wahr |
| 1.200 | ist kleiner als 2 | wahr |
| 2 | ist größer als 3.0 | false |
| 045 | gleich 45 | wahr |

Zahlen in wissenschaftlicher Schreibweise werden immer als Zeichenfolgen verglichen.

Beispiel:

„4e-2“ entspricht nur „4e-2“. Es wird *nicht* „0,04“ entsprechen.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-troubleshooting-targets-and-audiences-troubleshooting-targets-and-audiences.md}}
