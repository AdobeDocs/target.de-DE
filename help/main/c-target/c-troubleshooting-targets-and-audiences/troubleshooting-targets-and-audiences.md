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
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1019'
ht-degree: 20%
---
# Häufig gestellte Fragen zu Zielen und Zielgruppen {#targets-audiences-faq}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Hier finden Sie Antworten auf häufig gestellte Fragen zu Erlebnis-Targeting und Zielgruppen in [!DNL Adobe Target].

>[!ENDSHADEBOX]

Die folgenden Fragen werden häufig zum Erlebnis-Targeting und zu Zielgruppen gestellt und dazu, wie [!DNL Target] die für ihre Zielgruppenbestimmung verwendeten Werte bewertet.

## Auswerten von URLs und Werten {#evaluate}

+++ Wie wertet [!DNL Target] URLs beim Targeting aus?

[!DNL Target] wertet URLs unterschiedlich aus, je nachdem, ob das Zielgruppen-URL-Targeting beim Erstellen einer Aktivität oder das URL-Targeting beim Erstellen einer Zielgruppe verwendet wird.

Betrachten Sie die folgende URL:

`http://www.example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`

Zielgruppen-URL im Zielgruppen-Targeting **1**

Um beim Erstellen einer Aktivität das Audience-URL-Targeting anzuwenden, klicken Sie auf der Seite **[!UICONTROL Erlebnisse]** (Schritt 1 des Drei-Schritte-Workflows) auf das Symbol **[!UICONTROL Konfigurieren]** (Symbol ![Konfigurieren](/help/main/assets/icons/Setting.svg) ), klicken Sie auf **[!UICONTROL Seitenbereitstellung]** und geben Sie dann die gewünschte URL an.

![Seitenbereitstellungs-URL](/help/main/c-target/c-troubleshooting-targets-and-audiences/assets/activity-url.png)

Die Zielgruppen-URL-Zielgruppenbestimmung sucht nach einer exakten URL-Übereinstimmung. Wenn die URL übereinstimmt, berücksichtigt [!DNL Target] keine weitere Logik. Wenn in der obigen URL die Aktivität auf `www.example.com` ausgelöst werden soll, stimmt die URL mit den folgenden URLs überein, da das Targeting von Zielgruppen-URLs abfragenunabhängig ist:

* `www.example.com?query=something`
* `www.example.com?query=anything`
* `www.example.com?query=nothing&qa=true&stuff=random&product=shoes&height=superTall`

Über die Audience-Bestimmung auf der URL hinaus können auch bestimmte Werte angegeben werden, die in der Abfrage enthalten sein können.

Zielgruppen-URL-Targeting und URL-Targeting, die über **[!UICONTROL Vorlagenregeln]** hinzugefügt wurden, werden als URL-Targeting ausgewertet (siehe URL-Targeting unten).

**URL-Targeting**

Um das URL-Targeting beim Erstellen einer Zielgruppe anzuwenden, ziehen Sie **[!UICONTROL Seiten der Website]** und legen Sie sie im Bereich **[!UICONTROL Zielgruppen erstellen]** ab, klicken Sie auf **[!UICONTROL Seiten der Website]**, wählen Sie eine Option aus der ersten Dropdown-Liste (**[!UICONTROL Aktuelle Seite]**, **[!UICONTROL Vorherige Seite]** oder **[!UICONTROL Landingpage]**), wählen Sie **[!UICONTROL URL]** aus der zweiten Dropdown-Liste aus, geben Sie einen Auswerter an und geben Sie dann die gewünschte URL an.

![Seiten der Site > Aktuelle Seite > URL](/help/main/c-target/c-troubleshooting-targets-and-audiences/assets/site-url.png)

Beim URL-Targeting wird aus der URL ein Satz auszuwertender Regeln:

* URL = `example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`
* Domain = `example.com`
* Pfad = `path1/path2/path3`
* Abfrage = `queryStringParam1=test123&queryStringParam2=test7`

+++

+++ Wertet [!DNL Target] beim Erstellen komplexer URL-Zeichenfolgen die gesamte URL aus?

Wenn derselbe Parametername mehrmals in einer URL-Zeichenfolge verwendet wird, berücksichtigt HTTP den ersten Parameternamen und ignoriert nachfolgende Parameter mit demselben Namen.

Beispiel: in der folgenden URL-Zeichenfolge:

`https://www.adobe.com/SearchResults.aspx?sc=BM&fi=1&fr=1&ps=0&av=0&Category=C0010438&Category=C000047`

Die erste Instanz des Parameters `Category` wird ausgewertet, der zweite Parameter `Category` wird ignoriert.

Es empfiehlt sich, mehrere Werte einer einzelnen Kategorie zuzuordnen, wie unten dargestellt:

`https://www.adobe.com/SearchResults.aspx?sc=BM&fi=1&fr=1&ps=0&av=0&Category=C0010438,C000047`

+++

+++ Wie vergleicht [!DNL Target] Zeichenfolgen, die Zahlen darstellen?

Zeichenfolgen, die Zahlen darstellen (Fließkommazahlen werden ebenfalls unterstützt), werden als Zahlen verglichen. Wenn der linke und rechte Teil der Gleichheitsausdrücke als eine Zahl analysiert werden kann, werden die beiden Teile als Zahlen und nicht als Zeichenfolgen verglichen.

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

Zahlen, die in wissenschaftlicher Schreibweise geschrieben sind, werden immer als Zeichenfolgen verglichen. Beispiel: „4e-2“ ist nur gleich „4e-2“. *ist nicht* gleich „0.04“.

+++

## Audiences und Profile {#audiences-profiles}

+++ Warum werden beim Erstellen von Zielgruppen vorgefertigte Zielgruppen unter der Bibliothek [!DNL Target] unter anderen Kategorien gefunden?

Vorab eingestellte Zielgruppen in der Target-Bibliothekskategorie sind veraltete Zielgruppen und bestehen auch in anderen Kategorien. Beispiel: Die veraltete Target-Bibliothek > Zielgruppe „Neue Besucher“ verfügt über ein aktuelleres Gegenstück: Besucherprofil > Neuer Besucher.

Best Practice ist es, die neueren Zielgruppen zu verwenden, da sie die Leistung verbessert haben. Einige Kunden verwenden möglicherweise veraltete, vordefinierte Zielgruppen, sodass sie nicht aus der Oberfläche [!DNL Target] entfernt wurden.

+++

+++ Warum unterscheiden sich die Namen für dieselbe Zielgruppe in [!DNL Target], Adobe Audience Manager (AAM) und die Zielgruppenbibliothek in den zentralen Services?

Zielgruppennamen in [!DNL Target] sind eindeutig. In [!DNL AAM] und im [!DNL Audience Library] kann derselbe Name jedoch für mehrere Zielgruppen verwendet werden (wenn sie sich in verschiedenen Ordnern befinden). Wenn [!DNL Target] auf einen Zielgruppennamen trifft, der einer [!DNL AAM]- oder [!DNL Audience Library]-Zielgruppe entspricht, hängt [!DNL Target] &quot;#&lt;number>&quot; an den Namen an.

Beispielsweise könnten die folgenden Zielgruppen angezeigt werden: „PC-Benutzer“ (in [!DNL AAM]) und „PC-Benutzer-#1“ (in [!DNL Target]).

+++

+++ Warum kann ich eine Zielgruppe nicht umbenennen?

Einige [!DNL Target] Zielgruppen sind vordefiniert, z. B. „Neue Besucher“ und „Wiederkehrende Besucher“. Diese voreingestellten Zielgruppen können von Benutzern nicht umbenannt werden.

+++

+++ Warum werden nicht alle Profilparameter in der Benutzeroberfläche von [!DNL Target] angezeigt?

[!DNL Target] erlaubt pro Mbox-Aufruf maximal 50 eindeutige Profilattribute. Wenn mehr als 50 Profilattribute an [!DNL Target] übergeben werden müssen, übergeben Sie sie mithilfe der API-Methode **[!UICONTROL Profil-Update]**. Weitere Informationen finden Sie unter [Profil-Update](https://developers.adobetarget.com/api/#authentication-tokens).

+++

+++ Warum werden Änderungen an über die API erstellten Zielgruppen nicht in der Benutzeroberfläche von [!DNL Target] angezeigt?

Im Gegensatz zu Angeboten und Profilskripten werden Änderungen, die von der API an über [!DNL Target Standard] erstellten Zielgruppen vorgenommen werden, derzeit nicht mit der Benutzeroberfläche von [!DNL Target] synchronisiert.

+++

## Erlebnisse und Traffic {#experiences-traffic}

+++ Wie erkenne ich, wie Traffic zwischen Zielgruppen aufgeteilt wird?

Standardmäßig wird Traffic gleichmäßig zwischen Erlebnissen aufgeteilt. Für jedes Erlebnis können jedoch Prozentziele angegeben werden. In diesem Fall wird eine zufällige Nummer generiert und diese Nummer wird verwendet, um das anzuzeigende Erlebnis auszuwählen. Die resultierenden Prozentsätze entsprechen möglicherweise nicht genau den angegebenen Zielen, aber mehr Traffic bedeutet, dass die Erlebnisse näher an den Zielzielen aufgeteilt werden.

+++

+++ Welches Erlebnis wird angezeigt, wenn sich ein Benutzer für eine Aktivität qualifiziert, in der mehrere Erlebnisse mit verschiedenen qualifizierten Zielgruppen enthalten sind?

Der Benutzer ist für das erste Erlebnis/die erste Zielgruppe qualifiziert, das/die auf der Seite **[!UICONTROL Target]** der Aktivität angezeigt wird.

Angenommen, in Erlebnis/Zielgruppe werden Windows als Erlebnis A, iOS als Erlebnis B und Kalifornien als Erlebnis C aufgeführt. Ein Benutzer aus Kalifornien, der ein Windows-Gerät verwendet, qualifiziert sich sowohl für Experience A (Windows-Zielgruppe) als auch für Experience C (Kalifornische Zielgruppe). Diesem Benutzer wird Erlebnis A angezeigt, da es in der Liste über Erlebnis C auf der Seite **[!UICONTROL Target]** angezeigt wird.

+++

+++ Warum sehen Besucher Erlebnisse für eine AP-Aktivität, die sie nicht sehen sollten?

Aktivitäten vom Typ „Automatisierte Personalisierung“ werden einmal pro Sitzung ausgewertet. Wenn es aktive Sitzungen gab, die sich für ein bestimmtes Erlebnis qualifiziert haben, und ihnen seitdem neue Angebote hinzugefügt wurden, sehen die Benutzer den neuen Inhalt zusammen mit den zuvor angezeigten Angeboten. Benutzer, die sich zuvor für diese Erlebnisse qualifiziert haben, sehen diese weiterhin für die Dauer der Sitzung. Um dies bei jedem einzelnen Seitenbesuch auszuwerten, ändern Sie in den Aktivitätstyp Erlebnis-Targeting (XT) .

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-troubleshooting-targets-and-audiences-troubleshooting-targets-and-audiences.md}}
