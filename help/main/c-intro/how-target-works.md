---
keywords: Adobe Experience Platform Web SDK;aep web sdk;aep sdk;Suchmaschinenoptimierung;seo;Edge-Cluster;zentrale Cluster;at.js;mbox.js;
description: Erfahren Sie, wie [!DNL Adobe Target] funktioniert. Sie erhalten hier auch Informationen zu JavaScript-Bibliotheken (AEP Web SDK und at.js), Aktivitätstypen, Adobe-Rechenzentren, SEO-Tests und Bots.
title: Funktionsweise von [!DNL Target]
feature: Overview
role: User, Developer
level: Intermediate
exl-id: 8a93e061-0be7-4ecc-b511-2210094547f2
TQID: 'https://experienceleague.adobe.com/KZR3HivCPj0FVhB7fmt-WEjsniUsupTK1-52UqwtbKE'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: a09a5a04-e30b-4d55-b031-38e6f5ec86db
    internal-label: Experience design
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '2140'
ht-degree: 14%
---
# Funktionsweise von [!DNL Adobe Target] {#how-target-works}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie [!DNL Target] mit JavaScript-Bibliotheken implementiert ist, wie jeder Aktivitätstyp Inhalte bereitstellt und wie sich die [!DNL Target] Edge Network, SEO-Richtlinien und Bot-Erkennung auf das Erlebnis auswirken.

>[!ENDSHADEBOX]

Das Verständnis der Funktionsweise von [!DNL Adobe Target] hilft bei der Implementierung, der Auswahl des richtigen Aktivitätstyps und dem Schutz des Besuchererlebnisses. Dieser Artikel behandelt die JavaScript-Bibliotheken ([!DNL Adobe Experience Platform Web SDK] und at.js), die Aktivitätstypen, die [!DNL Target]-Edge Network, den Schutz des Benutzererlebnisses, SEO-Richtlinien und die Bot-Erkennung.

## [!DNL Adobe Target] JavaScript-Bibliotheken {#libraries}

[!DNL Target] lässt sich über [!DNL Experience Platform Web SDK] oder at.js mit Websites integrieren:

* **[Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/de/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank}:** Diese Client-seitige JavaScript-Bibliothek ermöglicht es [!DNL Adobe Experience Cloud]-Kunden, über [!DNL Experience Platform Edge Network] mit verschiedenen Services zu interagieren. [!DNL Adobe] empfiehlt neuen [!DNL Target]-Kunden, [!DNL Experience Platform Web SDK] zu implementieren.
* **[at.js](https://experienceleague.adobe.com/de/docs/target-dev/developer/client-side/at-js-implementation/deploy-at-js/how-to-deployatjs){target=_blank}:** Diese Implementierungsbibliothek für [!DNL Target] verbessert die Seitenladezeiten für Web-Implementierungen und bietet bessere Optionen für Single Page Applications (SPA). Die Bibliothek wird häufig mit neuen Funktionen aktualisiert. Daher empfiehlt [!DNL Adobe], dass alle at.js-Benutzer [auf die neueste Version](https://experienceleague-review.corp.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html){target=_blank} aktualisieren.

>[!NOTE]
>
>Die Bibliothek „mbox.js“ ist eine veraltete Implementierung für [!DNL Target] und wird nach dem 31. März 2021 nicht mehr unterstützt. Aktualisieren Sie auf **[!UICONTROL Experience Platform Web SDK]** (empfohlen) oder auf die neueste Version von at.js.

Verweisen Sie auf jeder Seite der Site auf **[!UICONTROL Experience Platform Web SDK]** oder at.js, z. B. in der globalen Kopfzeile. Verwenden Sie alternativ [Tags in Adobe Experience Platform](https://experienceleague.adobe.com/de/docs/experience-platform/tags/home){target=_blank}, um [!DNL Target] zu implementieren.

Die folgenden Ressourcen enthalten detaillierte Informationen zur Implementierung von [!DNL Experience Platform Web SDK] oder „at.js“:

* [[!DNL Adobe Experience Platform Web SDK]-Erweiterung](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/target/overview.html?lang=de){target=_blank}
* [&#x200B; [!DNL Target] implementieren mit [!DNL Adobe Experience Platform]](https://experienceleague.adobe.com/de/docs/target-dev/developer/client-side/at-js-implementation/deploy-at-js/implement-target-using-adobe-launch){target=_blank}

Jedes Mal, wenn ein Besucher eine für [!DNL Target] optimierte Seite anfordert, wird eine Echtzeit-Anfrage an das Targeting-System gesendet, um den bereitzustellenden Inhalt zu bestimmen. Diese Anfrage wird jedes Mal beim Laden einer Seite gestellt und erfüllt. Sie wird durch Aktivitäten und Erlebnisse gesteuert, die vom Marketing-Experten gesteuert werden. Die Inhalte sind auf die einzelnen Besucher der Website ausgerichtet, wodurch die Antwort- und Akquiseraten sowie der Umsatz maximiert werden. Personalisierte Inhalte helfen sicherzustellen, dass Besucher reagieren, interagieren oder Käufe tätigen.

## Aktivitätstypen {#activity-types}

In [!DNL Target] ist jedes Element auf der Seite Teil eines einzigen Erlebnisses, das mehrere Elemente enthalten kann. Der angezeigte Inhalt hängt vom Aktivitätstyp ab.

| Aktivität | Auswahl von Inhalten | Für weitere Informationen |
|---|---|---|
| **[!UICONTROL A/B-Test]** | Inhalte werden nach dem Zufallsprinzip aus den zugewiesenen Erlebnissen entsprechend dem für jedes Erlebnis festgelegten Traffic-Zuordnungsprozentsatz ausgewählt. | [Erstellen eines A/B-Tests](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md) |
| **[!UICONTROL Automatische Zuordnung]** | Identifiziert das erfolgreichste Erlebnis aus zwei oder mehr Optionen und ordnet dann dem Gewinner automatisch mehr Traffic zu, wodurch die Konversionen während der Fortführung des Tests und des Lernens zunehmen. | [[!UICONTROL Automatische Zuordnung]](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) |
| **[!UICONTROL Automatisches Targeting]** (AT) | Nutzt fortschrittliche Machine Learning-Algorithmen zur Auswahl eines maßgeschneiderten Erlebnisses aus mehreren leistungsstarken, von Marketingexperten definierten Erlebnissen und stellt jedem Besucher basierend auf seinen individuellen Kundenprofilen und dem Verhalten früherer Besucher mit ähnlichen Profilen das passendste Erlebnis bereit. | [Automatisches Targeting](/help/main/c-activities/auto-target/auto-target-to-optimize.md) |
| **[!UICONTROL Automated Personalization]** (AP) | Kombiniert Angebote oder Nachrichten und ordnet den einzelnen Besucher/innen durch fortschrittliche Machine Learning-Algorithmen verschiedene Varianten zu. AP personalisiert Inhalte anhand individueller Kundenprofile, um die Steigerung zu fördern. | [Automatisierte Personalisierung](/help/main/c-activities/t-automated-personalization/automated-personalization.md#automated-personalization-overview) |
| **[!UICONTROL Experience Targeting]** (XT) | Stellt Inhalte für bestimmte Zielgruppen basierend auf von Marketingexperten definierten Regeln und Kriterien bereit. XT wertet Besucher aus, um festzustellen, ob sie die Kriterien erfüllen. Besucherinnen und Besucher, die sich qualifizieren, treten in die Aktivität ein und sehen das für sie entwickelte Erlebnis. Eine einzelne Aktivität kann Erlebnisse für mehrere Zielgruppen mit mehreren Regeln enthalten. | [Erlebnis-Targeting](/help/main/c-activities/t-experience-target/experience-target.md#get-started-xt) |
| **[!UICONTROL Multivariate Tests]** (MVT) | Vergleicht Kombinationen von Angeboten in Seitenelementen, um zu bestimmen, welche Kombination für eine bestimmte Zielgruppe am besten funktioniert, und identifiziert, welches Element den größten Einfluss auf den Erfolg der Aktivität hat. | [Multivarianz-Test](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md#get-started-mvt) |
| **[!UICONTROL Recommendations]** | Zeigt automatisch Produkte oder Inhalte an, die Kundinnen und Kunden aufgrund ihrer vorherigen Aktivität oder anderer Algorithmen interessieren könnten, und leitet Kundinnen und Kunden zu relevanten Elementen weiter, die sie andernfalls möglicherweise nicht entdecken würden. | [Recommendations](/help/main/c-recommendations/recommendations.md) |

Bei einem einfachen A/B-Test kann der Traffic aufgrund der zufälligen Aufteilung zunächst ungleichmäßig verteilt sein, gleicht sich aber mit zunehmendem Traffic aus. Bei zwei Erlebnissen wird beispielsweise das Starterlebnis nach dem Zufallsprinzip ausgewählt, und geringer Traffic kann die Besucherprozentsätze in Richtung eines Erlebnisses verschieben. Es wird eine zufällige Zahl generiert, um das anzuzeigende Erlebnis auf der Grundlage des für jedes Erlebnis angegebenen Prozentsatzes auszuwählen. Die resultierenden Prozentsätze stimmen möglicherweise nicht genau mit den Zielen überein, aber ein höheres Traffic-Volumen führt zu einer engeren Aufteilung.

Ein A/B-Test liefert Inhalte wie folgt:

1. Ein Kunde fordert eine Seite vom Server an, die im Browser angezeigt wird.
1. Im Browser des Kunden wird ein Erstanbieter-Cookie gesetzt, um das Verhalten des Kunden zu speichern.
1. Die Seite ruft das Targeting-System auf.
1. Inhalte werden anhand der Aktivitätsregeln angezeigt.

<!--
## How [!DNL Target] counts server-call usage {#usage}

[!DNL Target] counts only server calls that provide value to customers. The following table shows how [!DNL Target] counts endpoints, single mbox, batch mbox calls, execute, prefetch, and notification calls.

The following information helps you understand the counting strategy used for [!DNL Target] server calls, as shown in the table below:

* **Count Once**: Counts once per API call.
* **Count the Number of mboxes**: Counts the number of mboxes under the array in the payload of a single API call.
* **Ignore**: Is not counted at all.
* **Count the Number of Views (Once)**: Counts the number of views under the array in the payload. In a typical implementation, a view notification has only one view under the notifications array, making this equivalent to counting once in most implementations.

|Endpoint|Fetch type|Options|Counting strategy|
|--- |--- |--- |-- |
|`rest//v1/mbox`|Single|[!UICONTROL execute]|Count once|
|`rest/v2/batchmbox`|Batch|[!UICONTROL execute]|Count the number of mboxes|
||Batch|[!UICONTROL prefetch]|Ignore|
||Batch|[!UICONTROL notifications]|Count the number of mboxes|
|`/ubox/[raw\|image\|page]`|Single|[!UICONTROL execute]|Count once|
|`rest/v1/delivery`<p>`/rest/v1/target-upstream`|Single|[!UICONTROL execute] > [!UICONTROL pageLoad]|Count once|
||Single|[!UICONTROL prefetch] > [!UICONTROL pageLoad]|Ignore|
||Single|[!UICONTROL prefetch] > [!UICONTROL views]|Ignore|
||Batch|[!UICONTROL execute] > [!UICONTROL mboxes]|Count the number of mboxes|
||Batch|[!UICONTROL prefetch] > [!UICONTROL mboxes]|Ignore|
||Batch|[!UICONTROL notifications] > [!UICONTROL views]|Count the number of views (once)|
||Batch|[!UICONTROL notifications] > [!UICONTROL pageLoad]|Count once|
||Batch|[!UICONTROL notifications] > type ([!UICONTROL conversions])|Count once|
||Batch|[!UICONTROL notifications] > [!UICONTROL mboxes]|Count the number of mboxes|

-->

## Das Edge-Netzwerk {#edge-network}

Ein *Edge* ist eine geografisch verteilte Serving-Architektur, die Besuchenden die angeforderten Inhalte unabhängig von ihrem Standort optimal beantwortet.

Zur Verbesserung der Reaktionszeiten werden auf [!DNL Target]-Edges nur Aktivitätslogik, zwischengespeicherte Profile und Angebotsinformationen gehostet. Die Aktivitäts- und Inhaltsdatenbanken, [!DNL Analytics]-Daten, APIs und die Benutzeroberflächen der Werbungtreibenden werden in [!DNL Adobe] zentralen Clustern gespeichert. Aktualisierungen werden an die [!DNL Target]-Edges gesendet, die automatisch mit den zentralen Clustern synchronisiert werden, um zwischengespeicherte Aktivitätsdaten kontinuierlich zu aktualisieren. Außerdem wird die gesamte 1:1-Modellierung an jedem Edge gespeichert, sodass komplexe Anforderungen lokal verarbeitet werden können.

Jeder Edge-Cluster enthält alle Informationen, die erforderlich sind, um auf Inhaltsanfragen von Besuchern zu reagieren und Analysedaten zu verfolgen. Anstatt alle Targeting-Anfragen von einem einzigen Ort aus zu verarbeiten, werden die Anfragen von dem Edge-Cluster verarbeitet, der dem Besucher am nächsten liegt. Dadurch werden die Auswirkungen von Netzwerk- und Internet-Reisezeiten minimiert.

Weitere Informationen erhalten Sie im Whitepaper [Sicherheitsübersicht über Adobe Target](https://www.adobe.com/content/dam/cc/en/security/pdfs/AdobeTargetSecurityOverview.pdf).

[!DNL Target] wird weltweit auf von Adobe verwalteten und von Adobe geleasten Rechenzentren gehostet. An den Standorten der zentralen Cluster befinden sich sowohl Datenerfassungs- als auch Datenverarbeitungszentren, während an den Standorten der Edge-Cluster nur Datenerfassungszentren vorhanden sind. Jede Report Suite ist einem speziellen Datenverarbeitungscenter zugewiesen.

Die Site-Aktivitätsdaten der Kunden werden vom nächstgelegenen der sieben Edge-Cluster erfasst. Diese Daten werden dann zur Verarbeitung an ein vordefiniertes zentrales Cluster-Ziel (Oregon, Dublin oder Singapur) weitergeleitet. Die Daten des Besucherprofils werden im Edge Cluster gespeichert, der der Besucherin oder dem Besucher der Website am nächsten ist.

![Karte mit den verschiedenen Typen von Target-Servern](/help/main/c-intro/assets/target-servers.png)

In der folgenden Tabelle sind die Speicherorte der [!DNL Target] Cluster aufgeführt, die auf Amazon Web Services (AWS) gehostet werden.

| Standort | Zentraler Cluster | Edge-Cluster |
|---|---|---|
| Oregon, USA | Ja | Ja |
| Dublin, Irland | Ja | Ja |
| Republik Singapur | Ja | Ja |
| Mumbai, Indien | Nein | Ja |
| Tokio, Japan | Nein | Ja |
| Virginia, USA | Nein | Ja |
| Sydney, Australien | Nein | Ja |

Der [!DNL Target Recommendations]-Service wird in einem Rechenzentrum von [!DNL Adobe] in Oregon gehostet.

>[!IMPORTANT]
>
>[!DNL Target] hat derzeit keinen Edge-Cluster in China, was die Besucherleistung für [!DNL Target] Kunden in der Region einschränkt. Die Firewall und das Fehlen von Edge-Clustern können Site-Erlebnisse beeinträchtigen und zu langsamen Rendering- und Seitenladezeiten führen. Auch Marketer können bei Verwendung der Authoring-Benutzeroberfläche von [!DNL Target] Latenzen feststellen.

Bei Bedarf können [!DNL Target] Edge-Cluster auf die Zulassungsliste gesetzt werden. Weitere Informationen finden Sie unter [Target-Edge-Knoten auf Zulassungslisten setzen](https://experienceleague.adobe.com/de/docs/target-dev/developer/implementation/privacy/allowlist-edges){target=_blank}.

## Geschütztes Benutzererlebnis {#protected-user-experience}

[!DNL Adobe] arbeitet daran, die Targeting-Infrastruktur so verfügbar und leistungsfähig wie möglich zu halten. Kommunikationsstörungen zwischen dem Browser eines Besuchers und [!DNL Adobe] Servern können jedoch die Inhaltsbereitstellung unterbrechen.

Zum Schutz vor Dienstunterbrechungen und Verbindungsproblemen werden an allen Standorten vom Client definierte Standardinhalte gespeichert. Dieser Standardinhalt wird angezeigt, wenn der Browser des Besuchers keine Verbindung zu [!DNL Target] herstellen kann. An der Seite werden keine Änderungen vorgenommen, wenn der Browser innerhalb eines definierten Timeout-Zeitraums (Standard: 15 Sekunden) keine Verbindung herstellen kann und stattdessen der Standardinhalt des Speicherorts angezeigt wird.

[!DNL Adobe] schützt das Benutzererlebnis durch die Optimierung und Sicherung der Leistung:

* [!DNL Adobe] stellt Leistungsbenchmarks auf Grundlage von Branchenstandards sicher, die durch die Dienstgütevereinbarung (Service Level Agreement, SLA) von Adobe gewährleistet werden.
* Das Edge-Netzwerk stellt eine rechtzeitige Datenbereitstellung sicher.
* [!DNL Adobe] setzt einen mehrstufigen Ansatz zur Sicherung seiner Anwendungen ein, der Kunden ein Höchstmaß an Verfügbarkeit und Zuverlässigkeit bietet.
* [!DNL Target] Consulting bietet Unterstützung bei der Implementierung und laufenden Produktsupport.

## SEO-freundliche Tests {#seo}

[!DNL Adobe Target] ist an den Suchoptimierungsrichtlinien für Prüfungen ausgerichtet. [!DNL Google] unterstützt Benutzertests und gibt an, dass A/B und **[!UICONTROL Multivariate Testing]** das organische Suchmaschinenranking nicht beeinträchtigen, wenn bestimmte Richtlinien eingehalten werden. Weitere Informationen finden Sie in der [Dokumentation zu Google](https://developers.google.com/search/docs/crawling-indexing/website-testing).

* **Kein Cloaking:** Beim Cloaking (Maskierung) wird Benutzern ein Satz von Inhalten und Suchmaschinenbots ein anderer Satz angezeigt, indem Bots speziell identifiziert und ihnen unterschiedliche Inhalte zugeführt werden.

  [!DNL Target] ist so konfiguriert, dass Suchmaschinenbots wie normale Benutzer behandelt werden. Daher können Bots in Aktivitäten eingeschlossen werden, wenn sie zufällig ausgewählt werden und die Testvarianzen „sehen“.

* **Verwenden Sie rel=„canonical“:** Manchmal erfordert ein A/B-Test unterschiedliche URLs für Varianten. In diesen Fällen sollten alle Varianzen das Tag rel=„canonical“ enthalten, das auf die ursprüngliche (Kontroll-)URL verweist. Wenn [!DNL Adobe] beispielsweise seine Startseite mit verschiedenen URLs für jede Variante testet, sollte das folgende kanonische Tag für die Startseite im `<head>`-Tag jeder Variante platziert werden:

  `<link rel="canonical" href="https://www.adobe.com/de" />`

* **302-Umleitungen (temporär) verwenden:** Wenn für Varianz-Seiten in einem Test separate URLs verwendet werden, empfiehlt [!DNL Google] die Verwendung einer 302-Umleitung, um Traffic an die Testvarianzen umzuleiten. Die 302-Umleitung informiert Suchmaschinen darüber, dass die Umleitung temporär und nur während des Tests aktiv ist.

  Eine 302-Umleitung ist eine Server-seitige Umleitung, während [!DNL Target] und die meisten Optimierungsanbieter Client-seitige Funktionen verwenden. Daher ist [!DNL Target] nicht vollständig konform mit den Umleitungsempfehlungen von [!DNL Google]. Dies betrifft jedoch nur einen kleinen Teil der Tests. Der Standardansatz zum Ausführen von Tests über [!DNL Target] umfasst das Ändern von Inhalten innerhalb einer einzelnen URL, wodurch Umleitungen überflüssig werden. Wenn mehrere URLs für Testvarianzen erforderlich sind, verwendet [!DNL Target] den JavaScript-Befehl `window.location`, der nicht angibt, ob die Umleitung 301 oder 302 ist.

  [!DNL Adobe] sucht aktiv nach Lösungen, um die Suchmaschinenrichtlinien vollständig zu erfüllen. Für Clients, die separate URLs für Tests benötigen, ist [!DNL Adobe] der Ansicht, dass die korrekte Implementierung kanonischer Tags die damit verbundenen Risiken mindert.

* **Experimente nur so lange wie nötig durchführen:** [!DNL Adobe] definiert „so lange wie nötig“ als die Zeit, die zum Erreichen der statistischen Signifikanz erforderlich ist. [!DNL Target] bietet Best Practices und den [!DNL Adobe Target] [Rechner für den Stichprobenumfang](/help/main/c-activities/t-test-ab/sample-size-determination.md#section_6B8725BD704C4AFE939EF2A6B6E834E6), um zu bestimmen, wann ein Test diesen Punkt erreicht hat. [!DNL Adobe] empfiehlt, die hart codierte Implementierung erfolgreicher Tests in den Test-Workflow einzubinden und die entsprechenden Ressourcen zuzuweisen.

  Die „Veröffentlichung“ erfolgreicher Tests mit [!DNL Target] wird nicht als dauerhafte Lösung empfohlen. Wenn der erfolgreichste Test für 100 % der Benutzer ständig veröffentlicht wird, kann dieser Ansatz vorübergehend verwendet werden, während der erfolgreichste Test hartcodiert wird.

  Beachten Sie, was sich durch den Test geändert hat. Geringfügige Aktualisierungen wie Schaltflächenfarben wirken sich nicht auf die organische Rangfolge aus, aber Textänderungen sollten hartcodiert sein.

  Beachten Sie auch die Barrierefreiheit der getesteten Seite. Wenn die Seite für Suchmaschinen nicht zugänglich ist und nie für eine organische Suche vorgesehen war, gelten diese Überlegungen nicht. Ein Beispiel wäre eine dedizierte Landingpage für eine E-Mail-Kampagne.

Google gibt an, dass Varianten in einem Test oft nur geringe oder gar keine Auswirkungen auf das Suchergebnis-Snippet oder das Ranking einer Seite haben. [!DNL Adobe] ist der Ansicht, dass eine unbeabsichtigte Änderung der Bedeutung des ursprünglichen Inhalts in Testvarianzen kaum möglich ist. [!DNL Adobe] empfiehlt jedoch, sich der Keyword-Designs auf einer Seite bewusst zu sein und diese Designs zu pflegen. Änderungen am Seiteninhalt, insbesondere das Hinzufügen oder Löschen relevanter Keywords, können das Ranking der URL in der organischen Suche ändern. [!DNL Adobe] empfiehlt außerdem, einen SEO-Partner als Teil des Testprotokolls einzubinden.

## Bots {#bots}

[!DNL Target] verwendet die [DeviceAtlas](https://deviceatlas.com/device-data/user-agent-tester/)-Metrik „isRobot“ zur Erkennung bekannter Bots anhand der im Anforderungsheader übergebenen Benutzeragenten-Zeichenfolge.

>[!NOTE]
>
>Bei [!DNL Server-Side] Anforderungen hat der im [Kontextknoten der Anforderung](https://developers.adobetarget.com/api/delivery-api/#tag/Delivery-API) übergebene Wert eine höhere Priorität als die für die Bot-Erkennung verwendete Benutzeragenten-Zeichenfolge.

Als Bot-generiert identifizierter Traffic wird weiterhin als Inhalt bereitgestellt. Um sicherzustellen, dass [!DNL Target] den SEO-Richtlinien entspricht, werden Bots wie reguläre Benutzer behandelt. Bot-Traffic kann jedoch A/B-Tests oder Personalisierungsalgorithmen verfälschen, wenn er wie normaler Benutzer-Traffic behandelt wird, sodass der bekannte Bot-Traffic in einer [!DNL Target]-Aktivität anders gehandhabt wird. Das Entfernen des Bot-Traffics bietet eine genauere Messung der Benutzeraktivität.

Für bekannten Bot-Traffic tut [!DNL Target] Folgendes nicht:

* Ein Besucherprofil erstellen oder abrufen
* Profilattribute protokollieren oder Profilskripte ausführen
* Nach [!DNL Adobe Audience Manager] (AAM)-Segmenten suchen (falls zutreffend).
* Bot-Traffic bei der Modellierung oder Bereitstellung personalisierter Inhalte für **[!UICONTROL Recommendations]**-, **[!UICONTROL Automatisches Targeting]**-, **[!UICONTROL Automated Personalization]**- oder **[!UICONTROL automatische Zuordnung]**-Aktivitäten verwenden
* Einen Aktivitätsbesuch für Berichte erfassen
* Daten für die Weitergabe an die [!DNL Adobe Experience Cloud]-Plattform aufzeichnen

Bei bekanntem Bot-Traffic tut **[!UICONTROL Analytics for Target]** (A4T) [!DNL Target] Folgendes nicht:

* Ereignisse an [!DNL Analytics] senden

Für bekannten Bot-Traffic gibt [!DNL Target] bei Verwendung der Protokollierung `client_side` Folgendes nicht zurück:

* `tnta payload`

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-how-target-works.md}}
