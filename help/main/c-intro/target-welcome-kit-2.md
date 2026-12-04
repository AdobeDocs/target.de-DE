---
keywords: Welcome Kit; Target Welcome Kit; Intro; Einführung; Erste Schritte
description: Hier erhalten Sie einen Überblick über Adobe Target. Sie erfahren, welche Aktivitäten, Kanäle und Integrationen es gibt, wie die Lösung implementiert wird und vieles mehr.
title: 'Kapitel 2: Target auf einen Blick'
feature: Overview
role: User
level: Beginner
exl-id: 19238d4c-b7e1-418d-96e5-c46a3769f7bf
TQID: 'https://experienceleague.adobe.com/nPXW07lMjkfeUeuElqoTVYd7-JG7N7uVVZ-m9cOKE8w'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f599e456-545c-47e5-8e50-b7dfe3579517
    internal-label: Governance and control
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: a94ced60-8199-4549-b453-ede2acb4101e
    internal-label: Hybrid implementation
  - id: b06652e6-189f-46a9-90c5-677f6d9cc699
    internal-label: Adobe Admin Console for Enterprise
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '2464'
ht-degree: 17%
---

# Kapitel 2: Target auf einen Blick {#welcome-kit-2}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Verschaffen Sie sich einen Überblick über [!DNL Adobe Target]: die Funktionen, Kanäle, Implementierungsoptionen, Aktivitätselemente, Tools zur Erstellung von Aktivitäten, Governance-Funktionen und Integrationen.

>[!ENDSHADEBOX]

Dieses Kapitel bietet einen allgemeinen Überblick über [!DNL Adobe Target]: die wichtigsten Funktionen, die Marken-Touchpoints, an denen es verwendet werden kann, Implementierungsoptionen, wichtige Funktionen und Workflows der Benutzeroberfläche, Governance-Funktionen und seine Rolle in der gesamten [!DNL Adobe Experience Cloud].

>[!NOTE]
>
>Sofern nicht mit einem [!DNL Adobe Target Premium]-Badge versehen, sind die in diesem Kapitel beschriebenen Funktionen sowohl in [!DNL Adobe Target Premium] als auch in [!DNL Adobe Target Standard] verfügbar. Weitere Informationen finden Sie unter [Einführung in Target](/help/main/c-intro/intro.md).

## Funktionen und Aktivitäten

Tests und Personalisierung sind die beiden übergeordneten Funktionen von [!DNL Target] beim Erstellen einer „Aktivität“. Der Begriff „Testen“ wird manchmal synonym mit „Optimierung“ und „Personalisierung“ mit „Targeting“ verwendet.

In einer Testaktivität wird eine Variante eines digitalen Erlebnisses mit einer oder mehreren anderen Varianzen verglichen, um die zu ermitteln, die die meisten Besucher zu einer gewünschten Aktion veranlasst. [!DNL Target] bietet die folgenden Testfunktionen: A/B-Tests, Multivariate Testing (MVT) und automatische Zuordnung.

Eine Personalisierungsaktivität liefert ein digitales Erlebnis, das auf eine bestimmte Besuchergruppe oder auf einzelne Besucher zugeschnitten ist. [!DNL Target] bietet die folgenden Personalisierungsfunktionen: Erlebnis-Targeting, automatisches Targeting, Automated Personalization und Recommendations.

| Aktivitätstyp | Details |
|---|---|
| A/B-Tests | Vergleicht zwei oder mehr Varianten von Erlebnissen oder Angeboten auf einer Website oder einem anderen digitalen Kunden-Touchpoint, um zu ermitteln, welche Varianz die wichtigsten geschäftlichen Messwerte während eines vorab festgelegten Testzeitraums am meisten verbessert. A/B-Tests eignen sich gut für große Änderungen, z. B. für neue Web-Seiten-Layouts, verschiedene Ansätze für die Site-Navigation oder drastisch unterschiedliche Behandlungen einzelner Elemente eines digitalen Erlebnisses wie Kopieren, Bilder und call-to-action-Schaltflächen. [Mehr Info](/help/main/c-activities/t-test-ab/test-ab.md). |
| Automatische Zuordnung | Identifiziert das Erlebnis mit der besten Leistung aus zwei oder mehr Erlebnissen und ordnet automatisch dem Gewinner mehr Traffic zu, um die Konversionen während der Fortführung des Tests und des Lernens zu erhöhen. Verwendet künstliche Intelligenz, die von [!DNL Adobe AI] unterstützt wird. [Mehr Info](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md). |
| Automatisches Targeting<br>(Premium) | Verwendet [!DNL Adobe AI] in [!DNL Target], um für jeden Besucher das beste aus mehreren Erlebnissen zu ermitteln und bereitzustellen, basierend auf dem individuellen Kundenprofil und dem Verhalten früherer Besucher mit ähnlichen Profilen. Automatisches Targeting ermöglicht Personalisierung in jedem Maßstab. [Mehr Info](/help/main/c-activities/auto-target/auto-target-to-optimize.md). |
| Automated Personalization<br>(Premium) | Verwendet fortschrittliche Machine-Learning-Algorithmen und Automatisierung auf Basis von [!DNL Adobe AI], um verschiedene Kombinationen aus Bildern, Kopien und anderen Elementen in einem Angebot zu prüfen und für jeden Besucher die beste Kombination hinsichtlich der Erreichung Ihrer Geschäftsziele bereitzustellen (z. B. mehr Konversionen oder höhere Umsätze pro Besucher). [Mehr Info](/help/main/c-activities/t-automated-personalization/automated-personalization.md). |
| Erlebnis-Targeting (XT) | Stellt Inhalte für eine bestimmte Zielgruppe basierend auf einem Satz benutzerdefinierter Regeln und Kriterien bereit. **[!UICONTROL Erlebnis-Targeting]** ist nützlich für die Ausrichtung eines bestimmten Erlebnisses oder Inhalts auf eine bestimmte Zielgruppe, wenn bekannt ist, dass die Zielgruppe nützlich ist, und es ein gutes Gefühl dafür gibt, welche Erlebnisse bei ihr Anklang finden. [Mehr Info](/help/main/c-activities/t-experience-target/experience-target.md). |
| Multivariate Testing (MVT) | Vergleicht alle möglichen Kombinationen von Varianten von Elementen auf einer Seite oder in einem digitalen Erlebnis, z. B. drei verschiedene Hintergrundbilder, zwei Varianten einer Kopie und zwei verschiedene Schaltflächenfarben. MVT bestimmt, welche Kombination für eine bestimmte Zielgruppe am besten funktioniert und welche Elemente sich am meisten auf die Ergebnisse auswirken. [Mehr Info](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md). |
| Recommendations<br>(Premium) | Verwendet [!DNL Adobe AI], um automatisch Produkte oder Inhalte vorzuschlagen, die basierend auf ihrer vorherigen Aktivität und der anderer Kunden für Kunden interessant sein könnten. [Mehr Info](/help/main/c-recommendations/recommendations.md). |

Weitere Informationen zu diesen Funktionen, deren Anwendungsbereichen und deren Verwendung finden Sie unter [Target-Aktivitätstypen](/help/main/c-activities/target-activities-guide.md).

## Kanäle

[!DNL Target] kann digitale Erlebnisse an herkömmlichen digitalen Touchpoints wie einer Website, einer mobilen Site und einer mobilen App sowie an Touchpoints wie Kiosks, E-Mails, IoT-Geräten, Spielekonsolen und Sprachassistenten wie Alexa und Cortana testen und personalisieren. Viele Unternehmen beginnen auf ihrer Website. Jüngste Studien deuten jedoch darauf hin, dass mehr Menschen über Mobilgeräte auf Marken zugreifen, weshalb die Optimierung mobiler Kanäle jetzt unverzichtbar ist. Idealerweise werden die Erlebnisse eines Besuchers über alle Berührungspunkte hinweg miteinander verbunden, um ein nahtloses, konsistentes Erlebnis zu bieten.

| Kanal | Details |
|---|---|
| Website | [!DNL Target] kann A/B-Tests, Multivariate Testing, Erlebnis-Targeting, automatische Zuordnung, automatisches Targeting, Automated Personalization und Recommendations auf Seiten von mehrseitigen, Einzelseiten-Apps (SPA) und mobilen Websites ausführen, um die Besucher- und Kundeninteraktion zu verbessern und Konversionen und Umsätze zu steigern. |
| Mobiles Web | [!DNL Target] kann auf Seiten mobiler Websites dieselben Aktivitätstypen wie auf einer Website ausführen, um auf ähnliche Weise die Besucher- und Kundeninteraktion zu verbessern und Konversionen und Umsätze zu steigern. |
| Mobile App | [!DNL Target] kann Erlebnisse in mobilen Apps basierend auf dem Benutzerverhalten und dem mobilen Kontext testen und personalisieren. Es liefert Interaktionen, die durch iterative Tests, Erlebnis-Targeting und KI-gestützte Personalisierung anregen und konvertieren. Für die Verwendung von [!DNL Target] in einer Mobile App ist die Adobe Mobile Services SDK erforderlich. |
| IoT/An jedem Ort | [!DNL Target] bietet eine serverseitige Implementierung. Damit können dieselben Test- und Personalisierungsfunktionen, die auf einer herkömmlichen Website, auf einer mobilen Site und in mobilen Apps verwendet werden, auch in E-Mails und auf Touchpoints verwendet werden, für die kein Browser zur Verfügung steht oder die keinen JavaScript-Code verwenden. So können beispielsweise Kiosks, Set-Top-Boxen, Spielekonsolen, Sprachassistenten und andere nicht traditionelle Touchpoints getestet und personalisiert werden. |

## Implementierungen

[!DNL Target] kann an vielen verschiedenen digitalen Touchpoints testen und personalisieren, einschließlich herkömmlicher Web- und mobiler Touchpoints und Touchpoints, für die kein Browser zur Verfügung steht oder kein JavaScript-Code verwendet wird. In einigen Fällen erfordern interne oder externe Richtlinien zusätzliche Kontroll- und Sicherheitsstufen, und einige Prozesse müssen aus Leistungsgründen auf einem Backend-Server ausgeführt werden. Um diese Vielzahl von Verwendungszwecken zu erfüllen, kann [!DNL Target] auf verschiedene Weise implementiert werden: Client-seitig, Server-seitig oder eine Kombination aus beiden.

### Clientseitig

Bei einer Client-seitigen Implementierung stellt [!DNL Target] die mit einer Aktivität verknüpften Erlebnisse direkt dem Client-Browser bereit. Der Browser entscheidet, welches Erlebnis angezeigt werden soll, und zeigt es an. Erlebnisse können mit einem WYSIWYG-Editor, dem **[!UICONTROL Visual Experience Composer]** (VEC) oder einer nicht visuellen Schnittstelle, dem **[!UICONTROL formularbasierten Experience Composer]**, erstellt werden. [Mehr Info](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/at-js/how-atjs-works.html?lang=de){target=_blank}.

### Serverseitig

Bei einer serverseitigen Implementierung fordert ein Client-Gerät über den Server ein Erlebnis an. Diese Anforderung sendet der Server an [!DNL Target], [!DNL Target] sendet die Antwort zurück an den Server und der Server entscheidet, welches Erlebnis zum Rendern an das Client-Gerät gesendet werden soll. Das Erlebnis muss nicht in einem Browser angezeigt werden. Es kann in einer E-Mail oder an einem Kiosk, über einen Sprachassistenten oder über ein anderes nicht visuelles Erlebnis oder nicht browserbasiertes Gerät angezeigt werden. Da sich der Server zwischen dem Client und [!DNL Target] befindet, ist diese Art der Implementierung auch dann optimal, wenn mehr Kontrolle und Sicherheit erforderlich sind oder komplexe Backend-Prozesse auf dem Server ausgeführt werden müssen. [Mehr Info](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/server-side-overview.html?lang=de){target=_blank}.

### Hybridimplementierung

Bei einer Hybridimplementierung wird der Ansatz gewählt, der für einen bestimmten Anwendungsfall am besten geeignet ist. Beispielsweise kann eine Client-seitige Implementierung A/B-Tests für ein Angebot in einem Hero-Banner auf der Startseite durchführen, während eine Server-seitige Implementierung die internen Suchergebnisse bestimmt, die in einem Client-Browser angezeigt werden, das Erlebnis, das in einem Smart Car-Dashboard angezeigt wird, oder die Sprachantwort, die von einem Sprachassistenten bereitgestellt wird.

## Aktivitätselemente

In [!DNL Target] kann eine Personalisierungs- oder Optimierungsaktivität oder eine Aktivität, die einen Personalisierungsansatz optimiert, erstellt werden. Jede Aktivität weist Schlüsselelemente auf: die Erlebnisse oder Angebote, die getestet oder personalisiert werden, die Zielgruppen oder Einzelpersonen, denen ein Erlebnis bereitgestellt wird, die Metriken, mit denen die Wirkung der Aktivität gemessen wird, und die Berichte, die diese Wirkung visuell darstellen.

| Elementtyp | Details |
|---|---|
| Erlebnisse | Ein Angebot, Bild, Text, Schaltfläche, Video, eine Kombination dieser Elemente auf einer Seite, eine gesamte Web-Seite oder eine Reihe von Seiten, die möglicherweise eine Kauf-funnel oder eine andere logische Seitensequenz bilden. Ein Erlebnis kann auch die Antwort eines Sprachassistenten, ein Skript für den Kundendienst oder sogar ein personalisierter Geschmack in einem Getränkeautomaten sein. Erlebnisse werden in [!DNL Target] Aktivitäten getestet oder personalisiert. [Mehr Info](/help/main/c-experiences/experiences.md). |
| Angebote | Ein Inhaltsblock, der Bilder, Text, HTML, Links, Videos, eine Aktionsaufrufschaltfläche, die Antwort eines Sprachassistenten oder einen anderen Inhaltstyp enthalten kann. Ein Angebot kann für einen Rabatt, einen kostenlosen Versand oder ähnliches verwendet werden. Ein Angebot kann auf einer Web-Seite angezeigt werden, aber auch auf jedem Kunden-Touchpoint, wie z. B. einem Sprachassistenten oder einer Spielkonsole, angezeigt werden. Wenn ein Angebot getestet wird, wird sein Erfolg im Vergleich zu anderen Angeboten oder zu einem Angebot ohne Testadressen gemessen. [Mehr Info](/help/main/c-experiences/c-manage-content/manage-content.md). |
| Zielgruppen | Eine Gruppe von Personen mit denselben Merkmalen, wie beispielsweise „neue Besucher“, „wiederkehrende Besucher“ oder „wiederkehrende Besucher aus einem bestimmten Bundesland“. Die Zielgruppenfunktion richtet sich bei der Optimierung des digitalen Marketings an bestimmte Zielgruppen, indem den richtigen Personen zur richtigen Zeit die richtigen Botschaften angezeigt werden. Wird ein Besucher als Teil einer Zielgruppe identifiziert, bestimmt [!DNL Target] basierend auf den Kriterien, die bei der Erstellung der Aktivität festgelegt wurden, welches Erlebnis ihm angezeigt wird. [Mehr Info](/help/main/c-target/target.md). |
| Erfolgsmetriken | Die wichtigsten geschäftlichen Messwerte, die den Erfolg eines bestimmten Erlebnisses oder Angebots in einer [!DNL Target]-Aktivität bestimmen. Beispielsweise kann eine Erfolgsmetrik anzeigen, ob ein neues Angebot den Umsatz pro Besucher steigert oder Besucher auffordert, einen Artikel zum Warenkorb hinzuzufügen. Erfolgsmetriken können nützlich sein, um Probleme mit der Registrierung, der Sortierung oder dem Kauftrichter sowie mit der Besucher- oder Kundeninteraktion zu ermitteln. [Mehr Info](/help/main/c-activities/r-success-metrics/success-metrics.md). |
| Berichte | Informationen über den Fortschritt und die Ergebnisse von Aktivitäten, die datenbasierte Entscheidungen unterstützen. Berichtsdaten können bei der Entscheidung helfen, wann ein Test beendet werden soll, zeigen, welches Erlebnis oder Angebot der Gewinner ist, und liefern die Einblicke oder Erkenntnisse, die zur Bestimmung der nächsten Aktionen benötigt werden. [Mehr Info](/help/main/c-reports/reports.md). |

## Tools zum Erstellen von Aktivitäten

[!DNL Target] bietet drei wichtige Möglichkeiten zum Einrichten von Test- und Personalisierungsaktivitäten: den **[!UICONTROL Visual Experience Composer]** (VEC), den **[!UICONTROL formularbasierten Experience Composer]** und den **[!UICONTROL Visual Experience Composer für Einzelseiten-Apps (SPA)]**. Alle führen Sie in drei Schritten durch den Einrichtungsprozess der Aktivität: Definieren der Erlebnisse, Auswählen oder Definieren der Zielgruppen und Auswählen der primären und sekundären Erfolgsmetriken, mit denen die Ergebnisse der Aktivität gemessen werden.

| Tool | Details |
|---|---|
| **[!UICONTROL Visual Experience Composer]** (VEC) | Eine WYSIWYG-Benutzeroberfläche zum Erstellen und Testen personalisierter Erlebnisse und Angebote im Kontext der Site. Erlebnisse und Angebote für [!DNL Target] Aktivitäten werden durch Ziehen und Ablegen, Austauschen und Ändern des Layouts und Inhalts einer Web-Seite (oder eines Angebots) oder einer mobilen Web-Seite erstellt. [Mehr Info](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md). |
| **[!UICONTROL Form-Based Experience Composer]** | Eine nicht visuelle Benutzeroberfläche zur Erstellung von Erlebnissen und Angeboten. Diese Erlebnisse können für A/B-Tests, Erlebnis-Targeting, Automated Personalization und Recommendations-Aktivitäten genutzt werden, wenn der Visual Experience Composer nicht verfügbar oder unpraktisch ist. Der formularbasierte Composer kann beispielsweise Erlebnisse und Angebote für den Versand in E-Mails, Kiosks und Sprachassistenten erstellen. [Mehr Info](/help/main/c-experiences/form-experience-composer.md). |
| **[!UICONTROL Visual Experience Composer für Einzelseiten-Apps (SPA)]** | VEC für SPAs ermöglicht es Marketing-Experten, selbst Tests zu erstellen und Inhalte für SPAs zu personalisieren, ohne von der kontinuierlichen Entwicklung abhängig zu sein. Damit können Sie A/B-Test- und Erlebnis-Targeting-Aktivitäten (XT) in gängigen Frameworks wie React und Angular erstellen. [Mehr Info](/help/main/c-experiences/spa-visual-experience-composer.md). |

## Governance und Kontrolle

[!DNL Target] verfügt über eine Verwaltungskonsole, um den richtigen Personen die richtigen Rollen und zugehörigen Zugriffsebenen und Berechtigungen bereitzustellen. Für **[!UICONTROL Target Premium]**-Benutzer bieten **[!UICONTROL Unternehmensberechtigungen]** eine detailliertere Governance und Kontrolle.

| Tool | Details |
|---|---|
| **[!UICONTROL Adobe Admin Console for Enterprise]** | Fügt Benutzende zu Adobe Target hinzu und weist Berechtigungen von Adobe Admin Console zu. [Mehr Info](/help/main/administrating-target/c-user-management/c-user-management/user-management.md). |
| **[!UICONTROL Enterprise-Berechtigungen]**<br>(Premium) | Eine Möglichkeit zur formalen Verwaltung des unternehmensweiten Benutzerzugriffs auf [!DNL Target]. Benutzer werden [!DNL Target] hinzugefügt, Berechtigungen werden auf Grundlage von Rollen zugewiesen und Arbeitsbereiche werden für Teams basierend auf verschiedenen Abteilungen, globalen Standorten, Kanälen und anderen logischen Gruppierungen erstellt. Benutzern können die Rollen „Beobachter“, „Bearbeiter“, „Publisher“ oder „Genehmiger“ zugewiesen werden. [Mehr Info](/help/main/administrating-target/c-user-management/property-channel/property-channel.md). |

## Integrationen

[!DNL Target] kann mit vielen Systemen von Erst-, Zweit- und Drittanbietern integriert werden. Diese Integrationen bieten Zugriff auf Besucher- und Kundendaten, die in diesen Systemen verfügbar sind, und können zur Erstellung von Zielgruppen für Tests und Personalisierung verwendet werden. Als Teil von [!DNL Adobe Experience Cloud]integriert sich [!DNL Target] eng in [!DNL Experience Cloud]-Lösungen und deren Core Services.

| Integration | Details |
|---|---|
| Adobe Experience Cloud | [!DNL Target] verfügt über Integrationen mit anderen [!DNL Adobe Experience Cloud]-Lösungen, durch die Erlebnisse in jedem Maßstab personalisiert werden können. [!DNL Target] kann zusammen mit [Adobe Analytics](/help/main/c-integrating-target-with-mac/a4t/a4t.md), [Experience Cloud-Zielgruppen](/help/main/c-integrating-target-with-mac/mmp.md), [Adobe Campaign](/help/main/c-integrating-target-with-mac/campaign-and-target.md), [Adobe Audience Manager](/help/main/c-integrating-target-with-mac/audience-manager-target-integration.md) (AAM) und [Adobe Experience Manager](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md) (AEM) verwendet werden. |
| Target-APIs (Premium) | [!DNL Target] bietet mehr als 40 APIs zur Integration von [!DNL Adobe Target] in Erst-, Zweit- und Drittanbietersysteme. [Mehr Info](/help/main/api/api-overview.md). |

## Bitte beachten Sie

Bevor wir zu [Kapitel 3: Entwickeln Sie Ihre Test- und Personalisierungsideen](/help/main/c-intro/target-welcome-kit-3.md).

### Best Practices für die Optimierung

* **Gute Strategie:** Ziel und Hypothese werden definiert und aufeinander abgestimmt. Um beispielsweise die Anzahl der eingereichten Kreditanträge zu erhöhen, wird angenommen, dass Sie durch Verringerung der Anzahl der Felder im Antragsformular genau das erreichen.
* **Disziplinierte Methodik:** Tests beginnen an den richtigen Stellen. Standorte benötigen beispielsweise ausreichend Traffic und müssen sich auf die Metriken auswirken, die für das Unternehmen wichtig sind.
* **Ordnungsgemäßes Setup:** Die Aktivität ist so eingerichtet, dass sie das Ziel erreicht. Um beispielsweise die Zahl der eingereichten Kreditanträge zu erhöhen, richten Sie sich an Kreditanbieter und messen Sie die Klicks auf die Schaltfläche „Senden“.
* **Gründliche Analyse:** Die Testaktivität wurde bis zum Abschluss ausgeführt und die Ergebnisse werden verstanden. Führen Sie die Aktivität so lange aus, bis sie eine statistische Konfidenz von 95 % bis 99 % erreicht. Dokumentieren Sie, warum das erfolgreichste Erlebnis gewonnen wurde, und wenden Sie das erworbene Wissen an anderer Stelle an.
* **Iterative Tests:** Jede Aktivität baut auf den Erfahrungen aus früheren Aktivitäten auf. Wenn eine erfolgreiche Taktik gefunden wird, versuchen Sie, sie zu verbessern oder Änderungen vorzunehmen, die damit funktionieren, um die Erfolgsmetrik weiter zu verbessern.

### Meinungen können die Ergebnisse negativ beeinflussen

* Meinungen wie die HIPPO (Highest Paid Person&#39;s Opinion), Einstellungen und Voreingenommenheiten können die Effektivität negativ beeinflussen. Beispielsweise möchte der Geschäftsführer das Suchfeld verkleinern, um auf den Seiten mehr Platz zu schaffen. Ein Test zeigt an, ob dadurch die Anzahl der Suchvorgänge reduziert wird.
* Die Reaktion auf Meinungen klingt so: „Mir gefällt dieser Test nicht.“ „Dem Kunden wird dieses Erlebnis überhaupt nicht gefallen.“ Obwohl Intuition oft hilfreich ist, haben A/B-Tests immer wieder bewiesen, dass sie nicht immer richtig funktioniert.
* Eine Optimierungsmentalität klingt wie diese: „Ich bin gespannt zu sehen, welche Erfahrung gewinnt.“ „Haben wir genügend Optionen zum Testen?“

### Auch Annahmen können die Ergebnisse negativ beeinflussen

* Annahmen wie Herdenmentalität („so machen es unsere Konkurrenten„) können die Effektivität negativ beeinflussen. Beispielsweise verwenden alle Wettbewerber Hero-Banner mit rotierenden Bildern, also sollten wir das auch tun.
* Die Annahme, warum etwas funktioniert oder nicht funktioniert, oder die Annahme, dass etwas nicht getestet werden muss, hat die gleiche Wirkung. Beispielsweise werden Hotelzimmer standardmäßig immer vom höchsten bis zum niedrigsten Preis aufgeführt.
* Die Reaktion auf Annahmen klingt wie folgt: „Wir müssen das nicht testen, wir haben die Analyse überprüft.“ Analysen zeigen, dass an der Geschichte noch viel mehr dran ist.
* Ein Optimierungs-Ansatz klingt wie dieser: „Wir testen alles.“

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-welcome-kit-2.md}}
