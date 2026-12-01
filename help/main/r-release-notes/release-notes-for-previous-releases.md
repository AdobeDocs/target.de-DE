---
keywords: Versionshinweise;Vorabversionshinweise;zukünftige Verbesserungen;zukünftige Fehlerbehebungen;zukünftige Funktionen;bevorstehende Version
description: Dieser Abschnitt enthält eine Liste der Funktionen, Verbesserungen und Fehlerbehebungen früherer Versionen von Adobe Target.
title: Welche Funktionen sind in früheren Versionen enthalten?
feature: Release Notes
exl-id: e4d261a1-d3aa-46ea-b1ce-efa76a90dc71
TQID: 'https://experienceleague.adobe.com/cjheajZKokzwCNspfQckh6PHh5ecetdj7vZrrq9IqXw'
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
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
  - id: c5abb976-5170-45d6-bcac-66d15d10a4d4
    internal-label: Release notes
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c18d9e03-ac7d-4811-9c92-3e92ddc70ade
    internal-label: Mobile experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: c4147b6e-073b-4d3c-9ab1-d60f2f4434ef
    internal-label: Behavioral data
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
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
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: e6ff21d3-dec6-4298-8590-7c749fffaf78
    internal-label: Content and assets
  - id: e9001ce2-5245-4a8e-8601-dd958009072f
    internal-label: Web experience
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 32d9f9b0ebb37f558bce5ea327eba5c7388cfd20
workflow-type: tm+mt
source-wordcount: '6542'
ht-degree: 4%
---
# Versionshinweise für vorherige Versionen

Versionshinweise für frühere Versionen von [!DNL Adobe Target] einschließlich Versionshinweisen für [!DNL Target Standard/Premium], die [!DNL Target]-Plattform und die [!DNL Target] JavaScript-Bibliothek (at.js).

Die Versionshinweise sind in absteigender Reihenfolge nach Monat und Jahr der Veröffentlichung aufgeführt.

[!BADGE Neu]{type=Positive} kennzeichnet eine neue Funktion oder eine Erweiterung. Die Problemnummern, z. B. TGT-12345, dienen internen [!DNL Adobe]-Zwecken.

>[!NOTE]
>
>Informationen zu den Target-Versionen (Plattform und Target Standard/Premium) finden Sie unter [Target-Versionshinweise (aktuell)](/help/main/r-release-notes/release-notes.md).

## Versionshinweise 2026

## [!DNL Target Standard/Premium] 26.9.8 (30. September 2026)

### Funktionen

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>Rechner für den Stichprobenumfang</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Der Rechner für den Stichprobenumfang hilft Ihnen bei der Planung von Experimenten vor dem Start, indem Sie den erforderlichen Traffic, die Testdauer, die Anzahl der Erlebnisse oder den minimalen Effekt schätzen, den Sie zuverlässig erkennen können. Diese Funktion steht im Menü Aktivitäten zur Verfügung und verwendet Ihre Eingaben, um die für Ihren Test erforderlichen Ressourcen und Laufzeiten zu ermitteln.</p>
<p>Die Funktion zur Berechnung des Stichprobenumfangs ist derzeit als Beta-Funktion verfügbar.</p>
<p>Weitere Informationen finden Sie in der <a href="../c-activities/sample-size-calculator.md">ausführlichen Dokumentation</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th>[!BADGE NEW]{type=positive} <strong>AI Insights</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>KI-Einblicke bieten KI-generierte Experimenterfahrungen und Optimierungsmöglichkeiten für A/B-Test -Aktivitäten mit manueller Traffic-Zuordnung. Sobald ein Experiment statistische Signifikanz erreicht, heben Einblicke Attribute des erfolgreichsten Erlebnisses hervor, die wahrscheinlich zu seiner Leistung beigetragen haben. Zu den vorgeschlagenen Möglichkeiten gehören neue Ideen, Hypothesen und Implementierungshandbücher zur Verbesserung der Konversionsraten.</p>
<p>Die Funktion für KI-Einblicke ist derzeit als Beta-Funktion verfügbar.</p>
<p>Weitere Informationen finden Sie in der <a href="../c-activities/ai-insights.md">ausführlichen Dokumentation</a>.</p>
</td>
</tr>
</tbody>
</table>

### Verbesserungen

| Bereich | Ändern | Fehler |
|---|---|---|
| [!UICONTROL Administration] | **Benutzenden mit Produktadministrator- und Systemadministratorzugriff können keine KI-Berechtigungen gewährt werden**<br> Benutzenden mit Produktadministrator- und Systemadministratorzugriff konnten keine KI-Berechtigungen an andere Benutzende erteilen. Der Versuch, die KI-Berechtigung zu aktivieren, führte zu einem `Unauthorized`-Fehler, selbst wenn die KI für die Organisation aktiviert war. | TGT-56261 |

## [!DNL Target Standard/Premium] 26.9.7 (28. September 2026)


| Bereich | Ändern | Fehler |
|---|---|---|
| [!UICONTROL Recommendations] | **Fehler „Ungültige Benutzereingabe“ in Visual Experience Composer**<br> Beim Bearbeiten einer Recommendations-Aktivität in Visual Experience Composer trat beim Versuch, die Aktivität zu speichern und zu schließen, der Fehler „Ungültige Benutzereingabe“ auf. |  |


## [!DNL Target Standard/Premium] 26.9.6 (24. September 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| [!UICONTROL Visual Experience Composer] (VEC) | **Endlose Umleitungsschleife beim Zugriff auf eine SSO-authentifizierte Seite über Visual Experience Composer**<br> Wenn eine in Visual Experience Composer geladene Seiten-URL einen SSO-/Anmelde-Umleitungsfluss durchlief, trat Visual Experience Composer in eine endlose Umleitungsschleife ein und erreichte nie die beabsichtigte Seite. | TGT-56233 |

## [!DNL Target Standard/Premium] 26.9.5 (21. September 2026)

### Funktion

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>Inhalt wird vorab ausgeblendet</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Durch das Vorab-Ausblenden von Inhalten wird das Flackern der Seite reduziert, da nur die Abschnitte ausgeblendet werden, die durch die Adobe Target-Personalisierung geändert werden sollen. So wird das Erlebnis beim Laden von Inhalten reibungsloser. Dadurch wird vermieden, dass die gesamte Seite ausgeblendet wird, und der Implementierungsaufwand beim Starten neuer Aktivitäten wird minimiert.</p>
<p>Diese Funktion wurde bereits in eingeschränkter Verfügbarkeit veröffentlicht und steht nun allen Umgebungen zur Verfügung (allgemeine Verfügbarkeit).</p>
<p>Weitere Informationen finden Sie in der <a href="../administrating-target/content-pre-hiding.md">ausführlichen Dokumentation</a>.</p>
</td>
</tr>
</tbody>
</table>

### Verbesserungen

| Bereich | Ändern | Fehler |
|---|---|---|
| [!UICONTROL Analytics for Target] | **Berichtlink von A4T nicht in der Benutzeroberfläche von [!DNL Target] generiert**<br> Für [!DNL A4T] Aktivitäten wurde der Berichtlink nicht im Abschnitt **[!UICONTROL Berichte]** generiert, obwohl die zugrunde liegenden Berichtsdaten sowohl in der Benutzeroberfläche von [!DNL Target] als auch in der Benutzeroberfläche von [!DNL Adobe Analytics] sichtbar waren. | TGT-56247 |

## [!DNL Target Standard/Premium] 26.9.4 (17. September 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| [!UICONTROL Visual Experience Composer] (VEC) | **[!UICONTROL Steuerelement vor] einfügen, auf das für [!DNL Experience Fragments] im obersten Seitenelement nicht zugegriffen werden kann**<br> Wenn Sie im Visual Experience Composer das oberste Element auf einer Seite auswählen, wird die Seite nach oben gescrollt, wodurch das Steuerelement **[!UICONTROL Einfügen vor]** über dem sichtbaren Ansichtsfenster dargestellt wird, in dem es nicht ausgewählt werden konnte. | TGT-55829 |

## [!DNL Target Standard/Premium] 26.9.3 (16. September 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| [!UICONTROL Berichterstellung] | **Fehlende [!UICONTROL Werte für Steigerung] und [!UICONTROL Konfidenz] in einigen [!DNL A4T Auto-Target] Berichten**<br> Für [!DNL A4T Auto-Target] Aktivitäten, die das Optimierungsziel **[!UICONTROL Konversionsrate der Besuche maximieren]** verwenden, wurde die standardmäßige Berichtsmetrik **[!UICONTROL Meine Primäre Metrik]** nicht korrekt aufgelöst. Dadurch blieben **[!UICONTROL Steigerung]** und **[!UICONTROL Konfidenz]** leer. | TGT-56137 |
| [!UICONTROL Analytics for Target] | Das Feld **[!UICONTROL Reporting-Source] ist jetzt schreibgeschützt für Live-Aktivitäten ohne [!DNL Analytics]-Zugriff**<br> Wenn der Eigentümer einer Live-Aktivität keinen Zugriff auf [!DNL Adobe Analytics] hatte, blieben das Feld **[!UICONTROL Reporting-Source]** und das zugehörige Feld weiterhin bearbeitbar. | TGT-56089 |

## [!DNL Target Standard/Premium] 26.9.2 (8. September 2026)


| Bereich | Ändern | Fehler |
|---|---|---|
| [!UICONTROL Recommendations] | Die **[!DNL New]-Benutzeroberfläche codiert Feed-URLs falsch**<br> Beim Erstellen eines Recommendations-Feeds über eine URL in der neuen [!DNL Target]-Benutzeroberfläche wurde die Feed-URL falsch codiert, was dazu führte, dass die Feed-Erstellung mit einem unbekannten Fehler fehlschlug. | TGT-56084 |
| [!UICONTROL Berichterstellung] | **Der Bericht „Automatisierte Segmente“ zeigt Attributwerte nicht konsistent an**<br> Der Bericht „Automatisierte Segmente“ zeigt Attributwerte und -bereiche für [!DNL Automated Personalization] und [!DNL Auto-Target] Aktivitäten inkonsistent an. Einige automatisierte Segmente zeigen nur den Attributnamen anstelle des zugehörigen Werts oder Bereichs an. | TGT-55855 |

## [!DNL Target Standard/Premium] 26.9.1 (1. September 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| [!UICONTROL Zielgruppe] | **Das Kopieren einer Aktivität mit einer Zielgruppe, die nur eine Aktivität enthält, schlägt fehl**<br> Wenn eine A/B-Aktivität eine Zielgruppenregel „Nur Aktivität“ (lokal) und eine Änderung am benutzerdefinierten Code verwendet, schlägt das Kopieren und Speichern der Kopie mit dem Fehler „Ungültige Zielgruppen-IDs“ fehl. | TGT-55785 |

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} MCP-Server <strong>[!DNL Adobe Target] — Recommendations-Tools (Public Beta)</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Der [!DNL Adobe Target] MCP-Server stellt jetzt Recommendations-Tools bereit, mit denen Sie Kriterien, Sammlungen, Designs, Promotions und Ausschlüsse auflisten, überprüfen, erstellen und aktualisieren und den Produktkatalog direkt über Ihren KI-Assistenten durchsuchen können.</p>
<p>Für diese Funktion ist ein Recommendations-aktivierter Mandant mit <strong>Target Premium</strong> erforderlich. Sie ist nicht für Nicht-Premium-Konten verfügbar.</p>
<p>Weitere Informationen finden Sie in der <a href="../c-integrating-target-with-mac/mcp/target-mcp-tools-reference.md">MCP Server Tools-Referenz</a>.</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.8.5 (18. August 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| Recommendations | **Null-Wert-Filter für Ausschlüsse und Sammlungen**<br> Sie können jetzt die Operatoren **Wert ist vorhanden** und **Wert ist nicht vorhanden** verwenden, wenn Sie Ausschlussregeln und Sammlungsfilter in [!DNL Recommendations] definieren. | TGT-55790 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Klickmetriken-Elemente werden nach dem Speichern der Aktivität nicht im VEC-Editor angezeigt**<br> Es wurde ein Problem behoben, bei dem zuvor konfigurierte Klickmetriken nicht angezeigt wurden, wenn Sie die Ziele und Metriken für eine Aktivität im [!UICONTROL Visual Experience Composer] bearbeitet haben, obwohl die Metriken in den Aktivitätsberichten weiterhin korrekt verfolgt wurden. | TGT-55826 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Zeitweise auftretende Meldung „Keine Änderungen“ in VEC**<br> Es wurde ein Problem behoben, bei dem im Bedienfeld **[!UICONTROL Änderungen]** zeitweise „Keine Änderungen“ für vorhandene Änderungen in aktiven Experience Targeting-Aktivitäten angezeigt wurde. | TGT-55842 |

## [!DNL Target Standard/Premium] 26.8.3 (13. August 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| Aktivitäten, Angebote und Audiences | **Die Bearbeitung ist für API/MCP-erstellte Aktivitäten, Angebote und Zielgruppen aktiviert**<br> Aktivitäten, Angebote und Zielgruppen, die über die [!DNL Adobe Target] Admin-API und die [!DNL Target] MCP erstellt wurden, können jetzt in der [!DNL Target]-Benutzeroberfläche bearbeitet werden. Nachdem eine von einer API erstellte Aktivität in der Benutzeroberfläche bearbeitet wurde, wird sie als in der Benutzeroberfläche geändert behandelt. Zuvor eingeschränkte Aktionen, einschließlich [!UICONTROL Kopieren] und [!UICONTROL Löschen], werden vorbehaltlich Ihrer Berechtigungen und des Aktivitätsstatus verfügbar. | TGT-55116 |

## [!DNL Target Standard/Premium] 26.8.2 (11. August 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| Zielgruppen | **Benutzerdefinierte Code-Änderung kann nicht in einer Aktivität mit einer Zielgruppe „Nur Aktivität“ kopiert und gespeichert werden**<br> Fehlerkorrektur: Beim Kopieren einer Aktivität, die eine Zielgruppe „Nur Aktivität“ verwendet, konnte nach dem Hinzufügen einer benutzerdefinierten Code-Änderung keine Speicherung mit dem Fehler „Ungültige Zielgruppen-IDs“ durchgeführt werden. | TGT-55785 |
| Lokalisierung | **Beschädigte Multi-Byte-Zeichen in der Aktivitäts-URL**<br> Es wurde ein Problem behoben, bei dem Multi-Byte-Zeichen in der Aktivitäts-URL im [!UICONTROL Visual Experience Composer] und auf der Registerkarte **[!UICONTROL Kollisionen]** beschädigt zu sein schienen. | TGT-55708 |
| Lokalisierung | **Fehlermeldung „Nicht lokalisiert“ beim Öffnen eines gelöschten Designs**<br> Es wurde ein Problem behoben, bei dem die **[!UICONTROL angeforderte Ressource nicht gefunden wurde]** Fehlermeldung beim Versuch, ein Design zu öffnen, das von einem anderen Benutzer gelöscht wurde, nicht lokalisiert wurde. | TGT-50902 |

## [!DNL Target Standard/Premium] 26.8.1 (4. August 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| [!UICONTROL Visual Experience Composer] (VEC) | **Abgeschnittene Symbole im Bedienfeld [!UICONTROL Erlebniszielgruppen]**<br> Es wurde ein Problem behoben, bei dem die Symbole **[!UICONTROL Hinzufügen]** und Erweitern/Reduzieren im Bedienfeld **[!UICONTROL Erlebniszielgruppen]** während der Erstellung einer Aktivität ausgeblendet oder abgeschnitten wurden. | TGT-55372 |

## [!DNL Target Standard/Premium] 26.7.5 (30. Juli 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| Aktivitäten | **Bayes-Statistiken für [!DNL A/B Test (Manual)] Aktivitäten**<br>[!DNL A/B Test (Manual)] Aktivitäten unterstützen jetzt Bayes-Statistiken als Alternative zum T-Test von Welch. Wählen Sie die statistische Methodik in [!UICONTROL Ziele und Einstellungen]: Der Bericht einer Bayes&#39;schen Aktivität zeigt wahrscheinlichkeitsbasierte Entscheidungsmetriken wie [!UICONTROL Chance zur Überwindung der Kontrolle] und glaubwürdige Intervalle anstelle des Häufigkeitsvertrauensintervalls an. |  |
| Aktivitäten | **[!DNL Customer Journey Analytics]Berichte für [!DNL Auto-Allocate] Aktivitäten**<br>[!DNL Auto-Allocate] können jetzt [!DNL Customer Journey Analytics] als Berichtsquelle zusätzlich zu [!DNL Target] und [!DNL Adobe Analytics] (A4T) verwenden. |  |
| [!UICONTROL Visual Experience Composer] (VEC) | **HTML-Angebote können in einer Aktivität nicht ausgewählt oder geändert werden**<br> Es wurde ein Problem behoben, durch das das Hinzufügen bestimmter HTML- oder Experience Fragment-Angebote zu einer Aktivität zum Absturz von [!UICONTROL Visual Experience Composer] führte, wodurch Angebote nicht ausgewählt oder geändert werden konnten. | TGT-55732 |

## [!DNL Target Standard/Premium] 26.7.4 (23. Juli 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| Berichterstellung | **Konversionsratendiagramm nicht verfügbar für bestimmte mobile Zielgruppen**<br> Es wurde ein Problem behoben, bei dem das Diagramm [!UICONTROL Konversionsrate] für bestimmte mobile Zielgruppen nicht gerendert wurde. | TGT-55611 |
| Berichterstellung | **Konversionsziel „Angezeigt eine Mbox“ funktioniert nicht, wenn es aus der Dropdown-Liste ausgewählt wird**<br> Es wurde ein Problem behoben, bei dem bei Auswahl einer Mbox aus der Dropdown-Liste in [!UICONTROL Ziele und Einstellungen] für ein Konversionsziel „Angezeigt eine Mbox“ der Mbox-Name falsch gespeichert wurde, was die Aufzeichnung von Konversionen verhinderte. | TGT-55588 |
| Zielgruppen | **Layout-Problem auf der Seite mit der Zielgruppenbibliothek**<br> Es wurde ein Layout-Problem behoben, das auftrat, wenn Filter auf der Seite mit der [!UICONTROL Zielgruppenbibliothek] aktiviert waren, während die seitliche Navigation reduziert war. | TGT-55502 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Mobile-Version wird nicht korrekt geladen**<br> Es wurde ein Problem behoben, bei dem der [!UICONTROL Visual Experience Composer] keine Möglichkeit zur Aktualisierung bot, wodurch die Mobile-Ansicht nicht korrekt geladen wurde. | TGT-54408 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Die Aktionen zum Bearbeiten oder Löschen von Änderungen funktionieren nicht**<br> Es wurde ein Problem behoben, bei dem das Bearbeiten oder Löschen einer Änderung aus der Ansicht [!UICONTROL Erlebnis bearbeiten] nicht funktionierte. | TGT-55250 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Durchsuchen-Modus reagiert nicht nach dem Laden der Aktivität**<br> Es wurde ein Problem behoben, bei dem der [!UICONTROL Durchsuchen-Modus] für Erlebnisse, die eine Änderung enthielten, nicht mehr reagierte, was eine weitere Navigation und Bearbeitung verhinderte. | TGT-55306 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Elemente innerhalb des Salesforce-LWC (Shadow-DOM) können nicht ausgewählt werden.**<br> Es wurde ein Problem behoben, bei dem der [!UICONTROL Visual Experience Composer] keine Elemente auswählen konnte, die in Salesforce Lightning-Web-Komponenten mit dem Shadow-DOM verschachtelt waren. Dies führte zu einem Fehler „Auswahl nicht gefunden“. | TGT-54956 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Doppelte Angebote in [!UICONTROL Visual Experience Composer]**<br>Es wurde ein Problem behoben, bei dem Änderungen und Angebote zeitweise in der Benutzeroberfläche für die Bearbeitung von Aktivitäten doppelt vorkamen. | TGT-55685 |
| Administration | **Der Assistent zur Inhaltserstellung wurde in [!UICONTROL Inhalt generieren]**<br>Die Inhaltserstellungsfunktion „KI-Assistent“ wurde in [!UICONTROL Inhalt generieren] auf [!DNL Target] Benutzeroberflächenoberflächen umbenannt. | TGT-55689 |
| Recommendations | **Popularitätsbasierte Empfehlungen mit Profilattributen**<br>[!DNL Target] unterstützt jetzt die Gruppierung von Popularitätsempfehlungen, am häufigsten angezeigten und Topverkäufe, dynamisch nach Besucherprofilattributen wie Land, bevorzugte Sprache oder Mitgliedschaftsstufe. (TAPER-7614) |  |
| Recommendations | **Fehlende Übereinstimmung der Empfehlungssammlung zwischen [!UICONTROL Sammlungen] und der Aktivitätskonfiguration**<br> Es wurde ein Problem behoben, bei dem eine [!UICONTROL Recommendations]-Sammlung zusätzliche, nicht qualifizierte Entitäten zurückgab, wenn sie in der Aktivitätskonfiguration im Vergleich zur Ansicht [!UICONTROL Recommendations] > [!UICONTROL Sammlungen] angezeigt wurde. | TGT-55554 |

## [!DNL Target Standard/Premium] 26.7.2 (16. Juli 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| Aktivitäten | **Falsche Zielinformationen auf der Seite [!UICONTROL Aktivitätsübersicht]**<br> Es wurde ein Problem behoben, bei dem auf der Seite [!UICONTROL Aktivitätsübersicht] für [!DNL Automated Personalization] Aktivitäten zusätzliche Ziele anstelle des Optimierungsziels angezeigt wurden. | TGT-55553 |
| Aktivitäten | **Nicht reagierender Bildschirm beim Navigieren auf Seiten im [!UICONTROL Durchsuchen]-Modus**<br> Es wurde ein Problem behoben, bei dem der Bildschirm beim Navigieren zwischen Seiten im [!UICONTROL Durchsuchen]-Modus nicht mehr reagierte. | TGT-55565 |
| Homepage | **Änderung der Benutzeroberfläche für [!UICONTROL Die besten Ergebnisse] und [!UICONTROL Speichert]**<br>Die Benutzeroberfläche für die besten Ergebnisse wurde aktualisiert und speichert Erlebnis. | TGT-54975 |
| Zielgruppen | **Nicht lokalisierte Zeichenfolgen im Dialogfeld [!UICONTROL Profilskript erstellen]**<br> Es wurde ein Problem behoben, bei dem Zeichenfolgen im Dialogfeld [!UICONTROL Profilskript erstellen] nicht lokalisiert wurden. | TGT-51527 |

## [!DNL Target Standard/Premium] 26.7.1 (9. Juli 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| Aktivitäten | **Inkonsistente Quellanzeige auf [!UICONTROL Aktivitäten], [!UICONTROL Zielgruppen] und [!UICONTROL Angeboten]-Seiten**<br> Es wurde ein Problem behoben, bei dem die Quelle auf den [!UICONTROL Aktivitäten], [!UICONTROL Zielgruppen] und [!UICONTROL Angeboten]-Seiten inkonsistent angezeigt wurde. | TGT-55247 |
| Aktivitäten | **Die Aktivitätsquelle ändert sich beim Bearbeiten über die Benutzeroberfläche**<br> Es wurde ein Problem behoben, durch das beim Bearbeiten einer Aktivität über die Benutzeroberfläche die ursprüngliche Aktivitätsquelle geändert wurde. | TGT-55248 |
| Zielgruppen | **Falscher Standardarbeitsbereich beim Bearbeiten einer Zielgruppe**<br> Es wurde ein Problem behoben, bei dem der Standardarbeitsbereich nach der Bearbeitung einer Zielgruppe falsch war. | TGT-55510 |
| Berichterstellung | **Fehler beim CSV-Download für Mai-Berichte**<br> Es wurde ein Problem behoben, bei dem das Herunterladen eines CSV-Berichts für Mai fehlgeschlagen ist. | TGT-55524 |

## [!DNL Target Standard/Premium] 26.6.8 (24. Juni 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| Aktivitäten | **Source-Filter für API- und MCP-erstellte Ressourcen**<br> Es wurde ein Problem behoben, bei dem das Filtern nach [!UICONTROL Adobe Target-API] oder [!UICONTROL Adobe Target-MCP] bei den Listenseiten für Aktivitäten, Audiences und Angebote nicht funktionierte. | TGT-55236 |
| Aktivitäten | **Aktivitätsquellenfilterwerte**<br> Es wurde ein Problem behoben, bei dem der [!UICONTROL Adobe Target-API] oder der [!UICONTROL Adobe Target-MCP]-Quellfilter nicht die neu von der API erstellten Zielgruppen anzeigte. | TGT-55237 |
| Lokalisierung | **Nicht lokalisierte Zeichenfolgen im [!UICONTROL JSON-Angebot erstellen]-Modal**<br> Es wurde ein Problem behoben, bei dem Zeichenfolgen im [!UICONTROL JSON-Angebot erstellen]-Modal, einschließlich [!UICONTROL Name] und [!UICONTROL Workspace], während der Erstellung einer Aktivität nicht lokalisiert wurden. | TGT-50084 |
| Lokalisierung | **Nicht lokalisierte Popup-Nachricht in einer [!UICONTROL Recommendations]-Aktivität**<br> Es wurde ein Problem behoben, bei dem beim Hinzufügen von Recommendations in einer formularbasierten [!UICONTROL Recommendations]-Aktivität eine nicht lokalisierte Popup-Nachricht angezeigt wurde. | TGT-50463 |
| Lokalisierung | **Nicht lokalisierte Zeichenfolge in den [!UICONTROL Sammlungen]- und [!UICONTROL Ausschlüssen]-Dialogfeldern**<br> Es wurde ein Problem behoben, bei dem die Zeichenfolge „Element-Payload“ in den [!UICONTROL Sammlungen]- und [!UICONTROL Ausschlüssen]-Dialogfeldern in [!UICONTROL Empfehlungen] nicht lokalisiert war. | TGT-51542 |
| Lokalisierung | **Nicht lokalisierte Zeichenfolge „Genehmigende Person“ auf der Registerkarte [!UICONTROL Zielgruppen]**<br> Es wurde ein Problem behoben, bei dem die Zeichenfolge „Genehmigende Person“ nicht in der Spalte [!UICONTROL Workspace] auf der Seite [!UICONTROL Zielgruppenbibliothek] lokalisiert wurde. | TGT-51751 |

## [!DNL Target Standard/Premium] 26.6.5 (17. Juni 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| Aktivitäten | **Fehler, wenn eine Aktivität an der Quelle gelöschte Zielgruppen verwendet**<br> Es wurde ein Problem behoben, bei dem ein Fehler angezeigt wurde, der angibt, dass eine Aktivität eine oder mehrere Zielgruppen verwendet, die an der Quelle gelöscht wurden. | TGT-55272 |
| [!UICONTROL Analytics for Target] (A4T) | **A4T-Berichte nicht sichtbar**<br> Es wurde ein Problem behoben, bei dem [!UICONTROL Analytics for Target]&#x200B;(A4T)-Berichte nicht angezeigt wurden. | TGT-55432 |

## [!DNL Target Standard/Premium] 26.6.4 (16. Juni 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| Aktivitäten | **[!UICONTROL Speichern und schließen] in der aktualisierten [!DNL Target]-Benutzeroberfläche**<br> Die Option **[!UICONTROL Speichern und schließen]** in der aktualisierten [!DNL Target]-Benutzeroberfläche wurde wiederhergestellt. | TGT-55152 |
| Aktivitäten | **QA-URLs in der aktualisierten [!DNL Target]-Benutzeroberfläche**<br> Es wurde ein Problem behoben, bei dem QA-URLs in der aktualisierten [!DNL Target]-Benutzeroberfläche nicht korrekt funktionierten. ([TGT-55110](https://jira.corp.adobe.com/browse/TGT-55110)) |  |
| Lokalisierung | **Nicht lokalisiertes Prozentformat in Diagrammberichten zur Aktivitätsübersicht**<br> Es wurde ein Problem behoben, bei dem das Prozentformat im Diagramm in **[!UICONTROL Diagrammansicht]** auf der Registerkarte **[!UICONTROL Berichte]** auf der Seite **[!UICONTROL Aktivitätsübersicht]** nicht lokalisiert war. | TGT-50100 |
| Lokalisierung | **Japanische Zeichen in der Aktivitäts-URL**<br> Es wurde ein Problem behoben, bei dem japanische Zeichen in der Aktivitäts-URL auf der Seite **[!UICONTROL Aktivitätsübersicht]** und in der Aktivitätsliste beschädigt erschienen, nachdem Sie eine Aktivität gespeichert hatten. | TGT-53459 |
| Lokalisierung | **Nicht lokalisierter Zeitstempel im Standardaktivitätsnamen**<br> Fehlerkorrektur: Der Zeitstempel wurde im Aktivitätstitel nicht lokalisiert, wenn der Standardaktivitätsname bei der Aktivitätserstellung beibehalten wurde. | TGT-53273 |
| [!UICONTROL Recommendations] | **Multi-Byte-Zeichen in der URL nach der Erstellung von Feeds**<br> Es wurde ein Problem behoben, bei dem Multi-Byte-Zeichen nach der Erstellung von Feeds in der URL beschädigt erschienen. | TGT-54793 |

<!--
* **Blank page or CORS errors with Enhanced Experience Composer.** Fixed an issue where the [!UICONTROL Visual Experience Composer] could fail to load when Enhanced Experience Composer (EEC) was enabled. (TGT-54576)

|Area|Change|Issue|
|---|---|---|
|[!UICONTROL Visual Experience Composer] (VEC)|**Click tracking for Experience B**<br>Fixed an issue where click tracking was not saved for **[!UICONTROL Experience B]** in the [!UICONTROL Visual Experience Composer].|TGT-54843|
-->

## [!DNL Target Standard/Premium] 26.6.3 (11. Juni 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| Lokalisierung | **Die Lokalisierung des ersten Wochentags in Zielgruppenkalender-Modalen während der Aktivitätserstellung wurde aufgehoben**<br> Es wurde ein Problem behoben, bei dem der erste Wochentag in den Modalen **[!UICONTROL Erstellen]**, **[!UICONTROL Bearbeiten]** und **[!UICONTROL Duplizieren der Zielgruppe]** während der Aktivitätserstellung nicht im Kalender lokalisiert wurde. | TGT-50510 |
| Lokalisierung | **Nicht lokalisiertes Prozentformat in Aktivitätsübersichtsberichten**<br> Es wurde ein Problem behoben, bei dem das Prozentformat nicht in einer Tabelle auf der Registerkarte **[!UICONTROL Berichte]** auf der Seite **[!UICONTROL Aktivitätsübersicht]** lokalisiert war. | TGT-50094 |
| Lokalisierung | **Nicht lokalisiertes Zahlenformat im Dialogfeld [!UICONTROL Kriterien erstellen]**<br> Es wurde ein Problem behoben, bei dem das Zahlenformat im Dialogfeld **[!UICONTROL Kriterien erstellen]** in **[!UICONTROL Recommendations]** nicht lokalisiert war. | TGT-52250 |

## [!DNL Target Standard/Premium] 26.6.1 (4. Juni 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| Aktivitäten | **Unvollständige Aktivitäts-URL in [!UICONTROL Aktivitätsübersicht]**<br>Es wurde ein Problem behoben, bei dem in der [!UICONTROL Aktivitätsübersicht] nicht die vollständige URL für eine Aktivität angezeigt wurde. | TGT-54029 |
| Aktivitäten | **Nicht lokalisiertes Datumsformat in Aktivitätsberichten**<br> Fehlerkorrektur: Das Datumsformat wurde auf der Registerkarte **[!UICONTROL Berichte]** nicht lokalisiert, wenn Sie eine Option **Letzte X Tage** aus der Dropdown-Liste **[!UICONTROL Vorgegebener Datumsbereich]** ausgewählt haben. | TGT-51637 |
| Aktivitäten | **Die formularbasierte Aktivität kann mit bestimmten GB18030-Zeichen nicht am [!UICONTROL Speicherort]**<br> gespeichert werden. Es wurde ein Problem behoben, bei dem eine formularbasierte Aktivität nicht gespeichert werden konnte, wenn das Feld&#x200B;**[!UICONTROL &#x200B; Speicherort &#x200B;]**&#x200B;bestimmte GB18030-Zeichen enthielt. | TGT-46980 |
| [!UICONTROL Zielgruppen] | **Nicht lokalisierter Kalender im Zielgruppen-Fluss für vereinfachtes und traditionelles Chinesisch erstellen**<br> Es wurde ein Problem behoben, bei dem der Kalender in den Feldern **[!UICONTROL Start]** und **[!UICONTROL Ende]** der Attribute **[!UICONTROL Zeitrahmen]** während des Flusses „Zielgruppe erstellen“ nicht in den Gebietsschemata „Vereinfachtes Chinesisch“ (CHS) und „Traditionelles Chinesisch (CHT)“ lokalisiert wurde. | TGT-50619 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Nicht lokalisierte QuickInfos im aktualisierten Activity Builder**<br> Es wurden Lokalisierungsprobleme behoben, bei denen **[!UICONTROL Optimierungen]** und **[!UICONTROL Inhalts-QuickInfos]** in dem aktualisierten [!UICONTROL Visual Experience Composer]-Activity Builder nicht lokalisiert waren. | TGT-53721 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Nicht lokalisierte [!UICONTROL Alle Besucher] in [!UICONTROL Erlebniszielgruppen]**<br>Es wurde ein Problem behoben, bei dem die Zeichenfolge&#x200B;**[!UICONTROL &#x200B; Alle Besucher &#x200B;]**&#x200B;in&#x200B;**[!UICONTROL &#x200B; Erlebniszielgruppen &#x200B;]**&#x200B;in der linken Leiste nicht in [!UICONTROL Visual Experience Composer] lokalisiert war. | TGT-50086 |
| [!UICONTROL Berichte] | **Nicht lokalisiertes Datumsformat im Fenster [!UICONTROL Vorgabe erstellen]**<br> Es wurde ein Problem behoben, bei dem das Datumsformat im Feld **[!UICONTROL Datumsbereich]** des Fensters **[!UICONTROL Vorgabe erstellen]** nicht lokalisiert war. | TGT-49239 |
| Lokalisierung | **GB18030-Zeichen werden in mehreren Bereichen angezeigt**<br> Es wurden Probleme behoben, bei denen einige Zeichen des Bereichs für die private Verwendung fälschlicherweise als Briefe in der **[!UICONTROL Zielgruppen]**-Benutzeroberfläche, der **[!UICONTROL Administration]** > **[!UICONTROL Eigenschaften]**, der Konfiguration mobiler Viewports und von Popup-Benachrichtigungen angezeigt wurden. | TGT-49622, TGT-49623, TGT-49624 UND TGT-49625 |

## [!DNL Target Standard/Premium] 26.5.2 (14. Mai 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| Administration | **Regex-Validierung für zulässige URLs**<br> Es wurde ein Problem behoben, bei dem ungültige reguläre Ausdrücke ohne ordnungsgemäße Validierung in das Feld **[!UICONTROL Zulässige URLs]** eingegeben werden konnten. | TGT-55095 |
| Zielgruppen | **Schaltflächen im Dialogfeld [!UICONTROL Zielgruppe bearbeiten]**<br> Es wurde ein Problem behoben, bei dem Schaltflächen im Dialogfeld **[!UICONTROL Zielgruppe bearbeiten]** nicht mehr korrekt gerendert wurden. | TGT-54638 |

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>[!DNL Adobe Target] MCP-Server (Public Beta)</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>[!DNL Adobe Target] bietet jetzt einen MCP-Server (Model Context Protocol), der Experimentier-, Personalisierungs- und Berichtsvorgänge direkt in jeder MCP-kompatiblen Anwendung aufzeigt. Mit dieser Integration können Marketing- und technische Fachleute A/B-Tests untersuchen, Leistungsberichte analysieren und Audiences und Angebote untersuchen - und dies alles mithilfe von Aufforderungen in natürlicher Sprache, anstatt in mehreren Bildschirmen der Benutzeroberfläche zu navigieren oder Abfragen für die [!DNL Adobe Target] REST-API zu schreiben. Diese Funktion ist derzeit verfügbar in <strong>Claude Web</strong>, <strong>Claude Desktop</strong>, <strong>Claude Code</strong>, <strong>Cursor</strong> und <strong>ChatGPT</strong>.</p>
<p>Diese Funktion steht allen Kunden in Public Beta zur Verfügung.</p>
<p>Weitere Informationen finden Sie unter [[!DNL Adobe Target] MCP Server](../c-integrating-target-with-mac/mcp/target-mcp.md).</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.5.3 (21. Mai 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| [!UICONTROL Neue Funktionen] Seite | **Neu [!UICONTROL Neue Funktionen] Seite**<br> Es wurde eine neue Seite **[!UICONTROL Neue Funktionen]** in der [!DNL Adobe Target]-Benutzeroberfläche hinzugefügt, auf der Sie die neuesten Funktionen, Verbesserungen und Aktualisierungen kennenlernen können, ohne das Produkt verlassen zu müssen. | TGT-55137 |
| Aktivitäten | **Falsches Erlebnis beim Bearbeiten von Targeting in [!UICONTROL Automated Personalization]-Aktivitäten**<br> Es wurde ein Problem behoben, bei dem beim Bearbeiten des Schritts **[!UICONTROL Targeting]** in einer [!UICONTROL Automated Personalization] (AP)-Aktivität das falsche Erlebnis ausgewählt werden konnte. | TGT-55176 |
| Aktivitäten | **Früheres Datum beim Schließen einer geplanten Aktivität**<br> Es wurde ein Problem behoben, das die Auswahl eines früheren Datums zum Schließen einer geplanten Aktivität verhinderte. | TGT-55163 |

<!--
* **Blank page or CORS errors with Enhanced Experience Composer.** Fixed an issue where the [!UICONTROL Visual Experience Composer] could fail to load when Enhanced Experience Composer (EEC) was enabled. (TGT-54576)

|Area|Change|Issue|
|---|---|---|
|[!UICONTROL Visual Experience Composer] (VEC)|**Click tracking for Experience B**<br>Fixed an issue where click tracking was not saved for **[!UICONTROL Experience B]** in the [!UICONTROL Visual Experience Composer].|TGT-54843|
-->

## [!DNL Target Standard/Premium] 26.5.1 (7. Mai 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| Aktivitäten | **[!UICONTROL Diagrammansicht] ist nicht mit Tabelle und Download synchronisiert**<br> Es wurde ein Problem behoben, bei dem Aktivitätsberichte in **[!UICONTROL Diagrammansicht]** für einige Datumsbereiche fehlende oder Null-Metriken anzeigen konnten, obwohl in **[!UICONTROL Tabellenansicht]** und im heruntergeladenen Bericht weiterhin die richtigen Werte angezeigt wurden. | TGT-54998 |
| [!UICONTROL Zielgruppen] | **Liste der Zielgruppennutzung nicht vollständig gerendert**<br> Es wurde ein Problem behoben, bei dem im Abschnitt **[!UICONTROL Nutzung]** in den Zielgruppendetails nur eine Teilmenge der zugeordneten Aktivitäten angezeigt werden konnte, selbst wenn dieser Zielgruppe zusätzliche Aktivitäten zugeordnet waren. | TGT-55094 |
| [!UICONTROL Administration] | **Klarere Bestätigung für IP-Verschleierung des letzten Oktetts**<br> Wenn Sie **[!UICONTROL IP-Adressen der Besucher verschleiern]** zu **[!UICONTROL Letztes Oktett]** in der **[!UICONTROL Administration]** > **[!UICONTROL Implementierung]** ändern, wird im Bestätigungsdialogfeld jetzt erklärt, dass [!DNL Target] das letzte Oktett der IP-Adresse des Besuchers ausblendet. | TGT-44821 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Leere oder unvollständige Seite mit Enhanced Experience Composer (EEC)**<br> Es wurde ein Problem behoben, bei dem der [!UICONTROL Visual Experience Composer] die Site nicht im Editor laden konnte, wenn der **[!UICONTROL Enhanced Experience Composer]** aktiviert war. | TGT-54576 |

## [!DNL Target Standard/Premium] 26.4.4 (28. April 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| Aktivitäten | **Fehler mit Zielgruppenfilter in Berichten**<br> Es wurde ein Problem behoben, bei dem das Ändern des Zielgruppenfilters in **[!UICONTROL Zielen und Einstellungen]** zu einem Fehler im Bereich Reporting der [!DNL Target]-Benutzeroberfläche führte. | TGT-55006 |
| Aktivitäten | **Aktivitäten nach Priorität sortieren**<br> Es wurde eine Sortierung nach Priorität auf der Aktivitätenliste unter Verwendung der Spaltenüberschrift **[!UICONTROL Priorität]** hinzugefügt, wobei aufsteigende und absteigende Reihenfolge mit anderen sortierbaren Spalten übereinstimmt. | TGT-54948 |
| Aktivitäten | **Zusätzliche Aktivitätseigenschaften werden nach dem Speichern nicht beibehalten**<br> Es wurde ein Problem behoben, bei dem bestimmte **[!UICONTROL Eigenschaften]** nach dem Speichern und erneuten Öffnen einer Aktivität nicht beibehalten wurden. | TGT-53889 |
| Lokalisierung | **Japanische Kennzeichnungen für [!UICONTROL Seitenbereitstellungs-Regel-Operatoren]Korrigierte unlesbare oder beschädigte Zeichenfolgen für Beschriftungen von Seitenbereitstellungs-Regel-Operatoren in der japanischen Benutzeroberfläche.**<br> | TGT-53097 |
| APIs | Unterstützung der **Reporting-[!DNL GraphQL]-API für `segmentId`**<br> hat `segmentId` zur Reporting-[!DNL GraphQL]-API hinzugefügt. | TGT-55021 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Änderungen am falschen Erlebnis im Editor angezeigt**<br> Es wurde ein Problem behoben, bei dem ein Löschvorgang oder eine andere Änderung am falschen Erlebnis angezeigt werden konnte, nachdem zwischen Erlebnissen im [!UICONTROL Visual Experience Composer] gewechselt wurde. | TGT-54955 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Änderungen beim Löschen von Einfüge-HTML entfernt**<br> Es wurde ein Problem behoben, bei dem beim Löschen des zusätzlichen **[!UICONTROL HTML]**-Blocks, der mit **[!UICONTROL Einfügen vor]** oder **[!UICONTROL Einfügen nach]** hinzugefügt wurde, auch eine verknüpfte Änderung entfernt wurde, die keine CSS-Auswahl hatte. | TGT-54530 |

## [!DNL Target Standard/Premium] 26.4.3 (9. April 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| Aktivitäten | **Standort fehlt in einigen Aktivitäten**<br> Es wurde ein Problem behoben, bei dem **[!UICONTROL Standort]** in einigen Aktivitäten fehlte. | TGT-54951 |
| Aktivitäten | **Spaltenreihenfolge der Berichtsmetriken**<br> Die aktualisierte Schnittstelle [!DNL Target] ermöglicht die Neuanordnung von Berichtsmetriken, ohne die vollständige Auswahl zu löschen und Metriken der Reihe nach neu hinzuzufügen. Zuvor mussten Benutzende die Auswahl aller Metriken aufheben und sie in der gewünschten Reihenfolge erneut auswählen, was zeitaufwendig war, wenn viele Metriken aktiviert waren und die Spaltenplatzierung angepasst wurde, um das horizontale Scrollen zu begrenzen. | TGT-53044 |

<!--
|Area|Change|Issue|
|---|---|---|
|[!UICONTROL Visual Experience Composer] (VEC)|**Click tracking for Experience B**<br>Fixed an issue where click tracking was not saved for **[!UICONTROL Experience B]** in the [!UICONTROL Visual Experience Composer].|TGT-54843|
-->

## [!DNL Target Standard/Premium] 26.4.2 (7. April 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| Aktivitäten | **Benutzerdefinierter Code wird beibehalten, wenn er auf zusätzliche Ansichten angewendet wird**<br> Es wurde ein Problem behoben, bei dem benutzerdefinierter Code, der auf eine **[!UICONTROL Ansicht]** angewendet wurde, entfernt werden konnte, wenn ein benutzerdefinierter Code für eine andere **[!UICONTROL Ansicht]** in derselben **[!UICONTROL Aktivität hinzugefügt oder gespeichert wurde]**. | TGT-53933 |

## [!DNL Target Standard/Premium] 26.4.1 (2. April 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| Aktivitäten | **Zielgruppenattribute, die in der Aktivitätsansicht sichtbar sind**<br> Es wurde ein Problem behoben, bei dem in einer **[!UICONTROL Aktivität]** angezeigte Zielgruppenregeldetails bestimmte Attribute, die beim Öffnen derselben Zielgruppe im Abschnitt **[!UICONTROL Zielgruppen]** erschienen sind, nicht anzeigten. | TGT-54742 |
| Aktivitäten | **CSV über die Listenseite „Aktivitäten“ exportieren**<br> Es wurde eine **[!UICONTROL CSV exportieren]**-Aktion hinzugefügt, mit der Sie Aktivitätslisten über die Benutzeroberfläche exportieren können, auch wenn Filter angewendet werden, ohne sich ausschließlich auf APIs für Routineexporte zu verlassen. | TGT-51466 |
| Aktivitäten | **Erlebnisänderungen werden gekennzeichnet, wenn keine Selektoren gefunden werden**<br> Erlebnisänderungen führen jetzt eine Selektorexistenzprüfung durch. Wenn kein Selektor auf der Seite gefunden wird, wird die Änderung als ungültig markiert. | TGT-54815 |
| Aktivitäten | **[!UICONTROL Automated Personalization]-Aktivitäten**<br> Es wurden Probleme mit der Benutzeroberfläche und dem Laden von Aktivitäten behoben, aufgrund derer Benutzer keine Automated Personalization-Aktivitäten zuverlässig erstellen, bearbeiten oder verwalten konnten. Dadurch wurden die Kampagneneinrichtung blockiert und Anwendungsfälle für die Personalisierung verzögert. | TGT-54421 |
| Zielgruppen | **Zielgruppenname und -beschreibung, die beim Erstellen von Zielgruppen aus einer Aktivität sichtbar sind**<br> Es wurde ein Problem behoben, bei dem die Felder **[!UICONTROL Name]** und **[!UICONTROL Beschreibung]** der Zielgruppe beim Erstellen oder Bearbeiten einer Zielgruppe aus dem Aktivitätsfluss nicht deutlich hervorzuheben waren, im Vergleich zum Erstellen der Zielgruppe direkt unter **[!UICONTROL Zielgruppen]**. | TGT-54837 |
| Erkenntnisse | **[!UICONTROL Live-Aktivitäten] zählen auf Insights**<br> Es wurde ein Problem behoben, bei dem die Metrik **[!UICONTROL Live-Aktivitäten]** im Insights-Dashboard eine höhere Gesamtzahl als die Anzahl der Aktivitäten zurückgab, die in **[!UICONTROL Alle Aktivitäten]** als live erschienen. | TGT-54788 |
| Recommendations | **Lange ID-Listen in [!UICONTROL Globale Ausschlüsse]**<br>Es wurde ein Problem behoben, bei dem das Einfügen oder Eingeben einer langen Liste von IDs in&#x200B;**[!UICONTROL &#x200B; Globale Ausschlüsse &#x200B;]**&#x200B;in der aktualisierten Oberfläche im Vergleich zur veralteten Liste abgeschnitten werden konnte, was zu einer unvollständigen Ausschlussliste führte. | TGT-54422 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Statusanzeige von Enhanced Experience Composer (EEC) im [!UICONTROL Visual Experience Composer]**<br>Der EEC-Indikator gibt an, ob Enhanced Experience Composer aktiviert ist. Die Darstellung wurde überarbeitet, sodass sie nicht mehr einem interaktiven Umschalter ähnelt, da sie nur als nicht interaktive Statusanzeige dient. | TGT-54828 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Reduzierbare linke Leiste in [!UICONTROL Visual Experience Composer]**<br>Die linke Leiste kann jetzt reduziert werden, während eine Aktivität zur Bearbeitung geöffnet ist. Dadurch wird der Zugriff auf&#x200B;**[!UICONTROL &#x200B; Komponenten &#x200B;]**&#x200B;und&#x200B;**[!UICONTROL &#x200B; Eigenschaften &#x200B;]**&#x200B;für Aktivitäten verbessert, die mehrere Zielgruppen und Seiten enthalten, einschließlich auf kleineren Displays. | TGT-54269 |

## [!DNL Target Standard/Premium] 26.3.7 (26. März 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| Zielgruppen | **Genauigkeit der Beschriftung der Zielgruppenquelle in der Zielgruppenschnittstelle**<br> Es wurde ein Problem behoben, bei dem Zielgruppen aus dem Adobe Target v2-Ziel in Adobe Experience Platform mit **Adobe Experience Cloud** als Quelle anstelle von **Adobe Experience Platform** angezeigt wurden. Diese Aktualisierung verbessert die Konsistenz der Quellkennzeichnung beim Filtern und Überprüfen von Zielgruppen. | TGT-54802 |

## [!DNL Target Standard/Premium] 26.3.6 (23. März 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| [!UICONTROL Visual Experience Composer] (VEC) | **Intermittierender Graubildschirm nach der Authentifizierung in der neuen Visual Experience Composer-Benutzeroberfläche**<br> Es wurde ein Problem behoben, bei dem Benutzer nach der Anmeldung beim neuen Visual Experience Composer gelegentlich einen Graubildschirm sehen konnten, was eine weitere Bearbeitung verhinderte. Diese Aktualisierung verbessert die Ladezuverlässigkeit nach der Authentifizierung. | TGT-54626 |

## [!DNL Target Standard/Premium] 26.3.4 (19. März 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| [!UICONTROL Visual Experience Composer] (VEC) | **Auswahl des Design-/Durchsuchen-Modus, die im Web-Editor von Visual Experience Composer sichtbar ist**<br> Mit dieser Fehlerbehebung wird ein Problem behoben, bei dem der Wechsel zwischen dem Design-, Durchsuchen- und Vorschaumodus ordnungsgemäß funktionierte, der aktive Modus jedoch in der Benutzeroberfläche nicht deutlich angezeigt wurde. Der ausgewählte Modus ist jetzt sichtbar hervorgehoben, sodass Sie sehen können, in welchem Modus Sie sich befinden. | TGT-54790 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Private Netzwerk-URLs im Visual Experience Composer (Chrome)**<br> Chrome können Seiten in einem privaten Netzwerk blockieren, es sei denn, der Zugriff auf das lokale Netzwerk ist zulässig. Der **[!UICONTROL Visual Experience Composer]** fordert diese Berechtigung jetzt beim Einrahmen an, den Experience Cloud verwendet, damit Chrome eine Eingabeaufforderung mit „Zulassen“ anzeigen kann, anstatt im Hintergrund zu fehlschlagen. Nachdem Sie den Zugriff zugelassen haben, können interne URLs in VEC geladen werden, wenn Ihre Umgebung dies unterstützt. | TGT-54346 |

## [!DNL Target Standard/Premium] 26.3.2 (10. März 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| Aktivitäten | **Direkte Angebotsänderungen im Erlebnis werden nicht gespeichert**<br> Mit dieser Fehlerbehebung wird ein Problem behoben, bei dem Änderungen an direkten Angeboten innerhalb eines Aktivitätserlebnisses nicht gespeichert wurden. Zuvor, als Benutzer ein Direktangebot öffneten, Änderungen vornahmen und speicherten, schienen die Änderungen zunächst widergespiegelt, gingen aber beim erneuten Öffnen des Angebots verloren. Die Korrektur stellt sicher, dass Änderungen an direkten Angeboten ordnungsgemäß gespeichert werden und beim erneuten Öffnen des Angebots beibehalten werden. | TGT-54653 |
| Implementierung | **Im Bildschirm „Implementierung“ einen Umschalter für die Flimmerverwaltung hinzufügen**<br> Zum Bildschirm [!UICONTROL Implementierung] wurde ein neuer Umschalter hinzugefügt, um die Aktivierung der Einstellung für die Flimmerverwaltung zu steuern. Mit diesem Umschalter können Administratoren die Flimmerverwaltung direkt im Bildschirm Implementierung konfigurieren. | TGT-52247 |
| Überblick | **Vollständigen Namen der Zielgruppe und des Erlebnisses auf der Seite „Überblick“ anzeigen**<br> Diese Verbesserung aktualisiert die Seite [!UICONTROL Übersicht], um den vollständigen Namen der Zielgruppen und Erlebnisse anzuzeigen. Zuvor waren lange Namen abgeschnitten und nicht vollständig sichtbar, sodass Benutzende dreifach klicken mussten, um den gesamten Text auszuwählen und den vollständigen Namen anzuzeigen. Die Aktualisierung stellt sicher, dass vollständige Zielgruppen- und Erlebnisnamen sichtbar sind, sodass Benutzende Aktivitätskonfigurationen leichter identifizieren und überprüfen können. | TGT-53323 |
| [!UICONTROL Visual Experience Composer] (VEC) | **VEC-Änderungen werden nicht auf Sites angezeigt, die Shadow DOM (Salesforce Lightning Web Components) verwenden.**<br> Mit dieser Fehlerbehebung wird ein Problem behoben, bei dem in Adobe Target vorgenommene Änderungen (z. B. Farbänderungen von CTA) nicht auf der Live-Site für Salesforce-basierte Sites, die Lightning Web Components (LWC) verwenden, gespeichert oder widergespiegelt wurden. Der CMS akzeptierte keine Aktualisierungen von Target-Aktivitäten, und dieses Problem trat in A/B-Tests und anderen Aktivitätstypen durchgängig auf. | TGT-54059 |

### [!DNL Target Standard/Premium] 26.3.1 (3. März 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| Aktivitäten | **Benutzerdefinierter Code ging bei der Anwendung auf zusätzliche Ansichten verloren**<br> Diese Fehlerbehebung behebt ein Problem, bei dem benutzerdefinierter Code, der auf eine Ansicht angewendet wurde, beim Hinzufügen und Anwenden von benutzerdefiniertem Code zu einer zusätzlichen Ansicht verloren ging. Wenn Benutzende zuvor benutzerdefinierten Code auf mehrere Ansichten in einer Aktivität angewendet haben, verschwindet der zuvor angewendete benutzerdefinierte Code. Durch die Korrektur wird sichergestellt, dass benutzerdefinierter Code in allen Ansichten beim Anwenden von Änderungen an zusätzlichen Ansichten ordnungsgemäß beibehalten wird. | TGT-54230 |
| Kriterien | **Profilparameter &#39;In Between&#39;-Regel wird nicht in Kriterien gespeichert**<br> Mit dieser Fehlerbehebung wird ein Problem behoben, bei dem Kriterienregeln, die den Operator **In Between** für Profilparameter verwenden, nicht korrekt gespeichert wurden. Wenn Benutzende zuvor eine Regel mit dem Operator **zwischen** konfiguriert und Bereichswerte eingegeben haben, schienen die Kriterien erfolgreich gespeichert zu werden, aber die Regel verschwand beim erneuten Öffnen oder Bearbeiten der Kriterien. Die Fehlerbehebung stellt sicher, dass **Regeln zwischen** ordnungsgemäß gespeichert werden und bestehen bleiben, wenn Kriterien erneut geöffnet werden. | TGT-54498 |
| Erkenntnisse | **Position der Insights-Seite nach allen Aktivitäten ändern**<br> Die Position der **Insights-Seite** wurde aktualisiert, um nach der Seite **Alle Aktivitäten** in der Navigation angezeigt zu werden. Die Seite „Alle Aktivitäten“ ist jetzt die Standardseite des Target-Programms. | TGT-54672 |
| Navigation | **Die linke Navigation ausblendbar machen**<br> Die linke Navigation ist jetzt ausblendbar und kann für alle Registerkarten erweitert werden. In ausgeblendetem Zustand werden Symbole mit QuickInfos angezeigt. Nach dem Erweitern werden sowohl Symbole als auch Text angezeigt. Diese Verbesserung bietet Benutzenden bei Bedarf mehr Platz auf dem Bildschirm und ermöglicht gleichzeitig einen schnellen Zugriff auf Navigationsoptionen. | TGT-54608 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Standard-ExperienceEditorType auf „Visual“, wenn das Backend null zurückgibt**<br> Mit dieser Fehlerbehebung wird ein Problem behoben, bei dem der Wert `experienceEditorType` in einigen Szenarien als null zurückgegeben wurde, was zu unbeabsichtigtem Verhalten in der Benutzeroberfläche führte, in der der Editor-Typ nicht ordnungsgemäß initialisiert wurde. | TGT-54690 |

### [!DNL Target Standard/Premium] 26.2.2 (16. Februar 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| [!UICONTROL Visual Experience Composer] (VEC) | **Bilder können nicht zu Aktivitäten hinzugefügt werden - Unbekannter Fehler**<br> Mit dieser Fehlerbehebung wird ein Problem behoben, bei dem Benutzende beim Versuch, Bilder in Aktivitäten hinzuzufügen oder zu ersetzen, auf einen „unbekannten Fehler“ gestoßen sind. Das Problem stand im Zusammenhang mit Scene7-URL-Synchronisierungs- und Authentifizierungsfehlern. Durch die Korrektur wird sichergestellt, dass Bilder im Visual Experience Composer korrekt hinzugefügt und ersetzt werden können. | TGT-54137 |

### [!DNL Target Standard/Premium] 26.2.1 (8. Februar 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| Eigenschaften | **Eigenschafts-Token wird nach dem Entfernen nicht automatisch erneut hinzugefügt**<br> Mit dieser Fehlerbehebung wird ein Problem behoben, bei dem Eigenschafts-Token, die von Benutzenden deaktiviert wurden, beim Bearbeiten einer Aktivität automatisch erneut hinzugefügt wurden. Wenn Benutzende eine automatisch erkannte Eigenschaft entfernt und zwischen Schritten navigiert haben, hat das System die entfernte Eigenschaft zuvor ohne Warnhinweis oder Eingabeaufforderung wieder eingeführt, was dazu führte, dass Aktivitäten für unerwartete Eigenschaften aktiviert wurden. Die Aktualisierung stellt sicher, dass ein Eigenschafts-Token nach dem Entfernen bei allen nachfolgenden Bearbeitungen und Navigationsvorgängen entfernt bleibt. | TGT-54040 |

### [!DNL Target Standard/Premium] 26.1.2 (30. Januar 2026)

<table>
<thead>
<tr>
<th>[!BADGE NEU]{type=Positive} <strong>Adobe Target Insights-Dashboard</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Adobe Target enthält jetzt ein neues Insights-Dashboard, das einen Überblick darüber bietet, wie Ihr Unternehmen Target zum Experimentieren und Personalisieren verwendet. Das Dashboard enthält Schlüsselmetriken wie Live-Aktivitäten, Live-Aktivitäten und geänderte Aktivitäten, abgeschlossene Aktivitäten, veröffentlichte Aktivitäten und A/B-Test-Aktivitäten. Verwenden Sie die Zeitbereichsauswahl, um Trends über verschiedene Zeiträume zu untersuchen, einschließlich einer Zusammenfassungsansicht für 2025. Dieses Dashboard bleibt als fortlaufende Möglichkeit zur Verfolgung von Akzeptanz und Aktivitäten im Zeitverlauf verfügbar.</p>
<p>Siehe <a href="/help/main/c-activities/insights-dashboard.md">Adobe Target Insights-Dashboard</a></p>
</td>
</tr>
</tbody>
</table>

| Bereich | Ändern | Fehler |
|---|---|---|
| Administration | **Verwaltung von URLs**<br> Im Abschnitt [!UICONTROL Verwaltung] wurde eine neue Verwaltungsfunktion für &quot;Auf die Zulassungsliste gesetzt URLs“ hinzugefügt, um zulässige Muster für Remote-Angebots-URLs zu verwalten. Diese Funktion bietet die Möglichkeit, URLs in einer Tabelle anzuzeigen, URLs zu suchen und zu filtern, über das modale Dialogfeld neue URLs hinzuzufügen und URLs mit Bestätigung zu löschen. Mit dieser Funktion können Kunden steuern, welche URLs für Remote-Angebote verwendet werden können. Dies verbessert die Sicherheit und Compliance. | TGT-54486 |
| Erkenntnisse | **Unterstützung für die Filterung nach createdAt und modifiedAt in GraphQL**<br> Unterstützung für die Filterung von Aktivitäten nach den Datumsfeldern `createdAt` und `modifiedAt` wurde zur GraphQL-API hinzugefügt. Diese Verbesserung ermöglicht eine genaue Filterung in der Target-Benutzeroberfläche, reduziert die Client-seitige Datenverarbeitung und eliminiert die Notwendigkeit, mehrere API-Aufrufe zum Abrufen gefilterter Aktivitätsdaten zu verwenden. | TGT-54499 |


### [!DNL Target Standard/Premium] 26.1.1 (18. Januar 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| Aktivitäten | **Aktivität kann nicht kopiert werden - ungültige Benutzereingabe**<br> Es wurde ein Problem behoben, durch das beim Kopieren einer Aktivität der Fehler „Ungültige Benutzereingabe“ angezeigt wurde. Zuvor wurden beim Duplizieren einer Aktivität die Workspace-spezifischen Eigenschaftszuweisungen nicht beibehalten, sodass das Backend die Speicheranfrage ablehnt, da für die ABA-Aktivität mindestens eine Eigenschaft erforderlich ist, die zu einem nicht standardmäßigen Workspace gehört. Diese Diskrepanz hat einen allgemeinen Fehler in der Benutzeroberfläche ausgelöst, sodass Benutzende ohne Anleitung bleiben. Durch die Korrektur wird sichergestellt, dass Arbeitsbereichszuweisungen bei Kopiervorgängen korrekt beibehalten werden, sodass Benutzende die kopierte Aktivität speichern können, ohne Änderungen vorzunehmen, und keine irreführenden Validierungsfehler auftreten. | TGT-54282 |
| Aktivitäten | **Workspace-Spalte im Web-Editor-Angebot aktivieren**<br> Mit dieser Aktualisierung wird der Verwirrung von Kunden begegnet, die dadurch verursacht wird, dass Angebote der [!UICONTROL Standard-Workspace] in anderen Arbeitsbereichen des Web-Editors angezeigt werden. Obwohl dieses Verhalten wie vorgesehen funktioniert, werden [!UICONTROL Standardangebote für Workspace] absichtlich in allen Arbeitsbereichen angezeigt. Kunden berichteten, dass die Benutzeroberfläche den Ursprung des Arbeitsbereichs nicht klar gemacht hat, insbesondere beim Erstellen von Aktivitäten in einem nicht standardmäßigen Arbeitsbereich wie „Genehmigende Personen“. Zur besseren Übersichtlichkeit wurde die Spalte [!UICONTROL Workspace] jetzt in der Angebotsliste des Web-Editors aktiviert, sodass Benutzende einfach erkennen können, zu welchem Arbeitsbereich die einzelnen Angebote gehören, und eine Fehlinterpretation der angezeigten zusätzlichen Angebote vermieden werden kann. | TGT-54138 |
| Aktivitäten | **Links mit target=„_blank“ werden in einer neuen Registerkarte geöffnet**<br> Mit dieser Fehlerbehebung wird ein Problem behoben, bei dem erstellte Websites, die Links mit ~target=„_blank“~ enthalten, sich beim Klicken im [!UICONTROL Durchsuchen]-Modus in einer neuen Browser-Registerkarte öffnen würden, was das Editor-interne Vorschauerlebnis stört. Das Verhalten trat auf, weil die nativen Link-Attribute der erstellten Seite nicht von der eingefügten JavaScript der Erweiterung abgefangen wurden, anders als in der alten Benutzeroberfläche, in der Ankerelemente transformiert und ihre Ziele überschrieben wurden, um die Navigation im Editor zu behalten. Die Aktualisierung stellt sicher, dass Links, die ~target=„_blank“~ verwenden, jetzt im Web-Editor ordnungsgemäß verarbeitet werden, sodass sie keine externen Registerkarten mehr während des Authorings öffnen. | TGT-54134 |
| Aktivitäten | **Warnung zur Aufhebung der Auswahl einer Eigenschaft**<br> Mit diesem Update wird eine visuelle Warnung eingeführt, die Benutzerinnen und Benutzer deutlich informiert, wenn sie die Auswahl einer automatisch erkannten Eigenschaft im Aktivitätseditor aufheben. Zuvor gab das Entfernen einer automatisch erkannten Eigenschaft keinen Hinweis darauf, dass die Eigenschaft dauerhaft gelöscht würde, was zu einem versehentlichen Verlust der Targeting-Konfiguration führen könnte. Durch die Korrektur wird ein Warnsymbol hinzugefügt, das dem Verhalten in der veralteten Benutzeroberfläche entspricht und Benutzer darüber informiert, dass durch Deaktivieren der Eigenschaft diese aus der Aktivität entfernt wird. | TGT-54121 |
| Aktivitäten | Die Dropdown-Liste **[!UICONTROL Arbeitsbereiche] ist im Abschnitt [!UICONTROL Benutzer] auf 20 beschränkt**<br> Mit dieser Fehlerbehebung wird ein Problem behoben, bei dem in der Dropdown-Liste [!UICONTROL Arbeitsbereiche] im Abschnitt [!UICONTROL Administration] > [!UICONTROL Benutzer] nur 20 Arbeitsbereiche angezeigt wurden, selbst wenn ein Benutzer Zugriff auf viele weitere Arbeitsbereiche hatte. Der zugrunde liegende GraphQL-Aufruf für `licenseGroups` war ebenfalls auf 20 Ergebnisse beschränkt, was dazu führte, dass die Benutzeroberfläche eine unvollständige Liste anzeigte, obwohl die Benutzerin oder der Benutzer Zugriff auf mehr Arbeitsbereiche in der Organisation hatte. Durch das Update wird diese feste Grenze entfernt, sodass der vollständige Satz verfügbarer Arbeitsbereiche jetzt zurückgegeben und korrekt angezeigt wird. | TGT-53820 |
| Aktivitäten | **Es wurde ein Problem behoben, bei dem das Modal „Angebote“ die Spalte „Arbeitsbereich“ nicht anzeigte.**<br> Es wurde ein Problem behoben, bei dem das Modal „Angebote“ die Spalte „Arbeitsbereich“ in der aktualisierten Benutzeroberfläche nicht anzeigte. Dies führte zu Verwirrung bei den Kunden, da Angebote aus der [!UICONTROL Standard-Workspace] neben Angeboten aus dem ausgewählten Arbeitsbereich ohne Angabe ihrer Herkunft angezeigt wurden. Die Spalte Arbeitsbereich ist jetzt aktiviert, sodass Kunden eindeutig identifizieren können, zu welchem Arbeitsbereich die einzelnen Angebote gehören. | TGT-52320 |
| Eigenschaften | **Die Aktivitätsbearbeitung sollte keine automatisch erkannte Eigenschaft hinzufügen, wenn sie bereits entfernt wurde**<br> Diese Fehlerbehebung behebt ein Problem, bei dem durch die Bearbeitung einer Aktivität automatisch eine automatisch erkannte Eigenschaft wieder eingeführt wird, die der Benutzer zuvor entfernt hatte. Beim erneuten Öffnen einer Aktivität zur Bearbeitung hat das System die entfernte Eigenschaft fälschlicherweise wiederhergestellt, was zu inkonsistentem Verhalten und Verwirrung in der Liste [!UICONTROL Eigenschaften] geführt hat. Die Aktualisierung stellt sicher, dass eine automatisch erkannte Eigenschaft nach dem Entfernen bei allen nachfolgenden Bearbeitungen entfernt bleibt und nicht wieder angezeigt wird, es sei denn, die Benutzerin oder der Benutzer fügt sie explizit wieder hinzu. | TGT-54182 |
| Eigenschaften | **Automatisch erkannte Eigenschaften nicht hinzufügen, wenn sie bereits entfernt wurden**<br> Mit dieser Fehlerbehebung wird sichergestellt, dass eine automatisch erkannte Eigenschaft, die ein Benutzer manuell aus einer Aktivität entfernt hat, bei der nachfolgenden Navigation im Aktivitätseditor nicht mehr erneut eingeführt wird. Wenn ein(e) Benutzende(r) zuvor die Auswahl einer automatisch erkannten Eigenschaft aufgehoben, zum Schritt [!UICONTROL Targeting] verschoben und dann zu [!UICONTROL Erlebnisse] zurückgekehrt hat, befüllt der Editor die entfernte Eigenschaft erneut auf der Grundlage der automatisch erkannten Liste, die im Statusbereich des Aktivitäts-Editors gespeichert ist. Die aktualisierte Logik vergleicht jetzt die automatisch erkannten Eigenschaften mit den aktuellen Eigenschaften im ~ActivityState~-Bereich und verhindert, dass automatisch erkannte Eigenschaften, die der Benutzer bereits entfernt hat, erneut hinzugefügt werden. Dies führt zu einem konsistenten Verhalten über alle Schritte hinweg und respektiert die Benutzerabsicht. | TGT-54181 |
| Eigenschaften | **Automatisch erkannten Text zur Eigenschaftenliste hinzufügen**<br> Diese Verbesserung aktualisiert die [!UICONTROL Eigenschaftenliste], um jede Eigenschaft, die automatisch vom System erkannt wurde, eindeutig zu kennzeichnen. Wenn eine automatisch erkannte Eigenschaft auch in der für den Benutzer sichtbaren [!UICONTROL Eigenschaftenliste] vorhanden ist, wird jetzt neben ihrem Namen der Text „(Automatisch erkannt)“ angezeigt, wobei der im Status ~ActivityEditorSlice~ gespeicherte Wert verwendet wird. Dies spiegelt das Verhalten der alten Benutzeroberfläche wider und hilft Benutzenden, einfach zwischen manuell ausgewählten Eigenschaften und den automatisch identifizierten Eigenschaften zu unterscheiden. | TGT-54120 |
| Eigenschaften | **Automatisch erkannte [!UICONTROL Eigenschaften] in den Status einfügen**<br> Diese Aktualisierung stellt sicher, dass der Status ~ActivityEditorSlice.ExperienceEditor~ eine stets aktuelle Liste aller automatisch erkannten Eigenschafts-IDs verwaltet, die vom Web-Editor in die Registerkarte [!UICONTROL Erlebnisse] der Aktivität übergeben werden. Jedes Mal, wenn der/die Benutzende zur Registerkarte [!UICONTROL Erlebnisse] navigiert, wird der Status mit allen neu erkannten Eigenschaften aktualisiert, wobei Duplikate vermieden werden, wodurch ein genaues Tracking und ein zuverlässiges nachgelagertes Verhalten sichergestellt sind. | TGT-54119 |
| Recommendations | Die Dropdown-Liste **[!UICONTROL Umgebung] enthält nur 100 Ergebnisse**<br> Mit dieser Korrektur wird eine Einschränkung behoben, bei der Kunden mit mehr als 100 Umgebungen nur die ersten 100 Einträge in der Dropdown-Liste [!UICONTROL Umgebung] in [!UICONTROL Recommendations] sehen konnten. Die zugrunde liegende GraphQL-Abfrage (~getEnvironmentsV2~) wurde mit einer hartcodierten Seitengröße von 100 paginiert, was dazu führte, dass die Benutzeroberfläche auch dann nur eine Teilliste anzeigte, wenn zusätzliche Seiten verfügbar waren. Für Kunden mit mehr als 100 Umgebungen führte dieses Problem zu fehlenden Optionen und einer unvollständigen Auswahl. Durch die Aktualisierung wird das Limit erhöht, sodass alle Umgebungen zurückgegeben und angezeigt werden. So wird unabhängig von der Anzahl der Umgebungen eine vollständige Sichtbarkeit sichergestellt. | TGT-53903 |
| Berichte | **Es wurde ein Problem behoben, bei dem der Pfeil [!UICONTROL Berichte] nicht eindeutig erweiterbare Spalten anzeigte**<br> Es wurde ein Problem behoben, bei dem die Berichtstabelle nicht eindeutig zeigte, dass zusätzliche Spalten in der aktualisierten Benutzeroberfläche erweitert werden konnten. Dem Pfeil [!UICONTROL Berichte] neben den Spaltenüberschriften wurde eine QuickInfo hinzugefügt, die verschwindet, damit Kunden verstehen, dass mehr Spalten verfügbar sind. | TGT-53479 |
| Ansichten | **Auf Ansichten angewendete Änderungen können nicht gelöscht werden**<br> Mit dieser Fehlerbehebung wird ein Problem behoben, bei dem Benutzende Änderungen innerhalb einer Aktivität nicht löschen konnten, es sei denn, die Änderung wurde zuerst auf zusätzliche Ansichten angewendet. Beim Bearbeiten einer Aktivität (z. B. der Aktivitäts-ID 302467) hatte der Versuch, eine Änderung zu löschen, keinerlei Wirkung, weshalb die Benutzer keine unerwünschten Änderungen entfernen konnten. Nachdem eine Änderung jedoch mit „Auf weitere Ansichten anwenden“ erneut angewendet und einem `Page Load`-Ereignis zugewiesen wurde, funktionierte der Löschvorgang plötzlich wie erwartet. | TGT-54088 |
| [!UICONTROL Visual Experience Composer] (VEC) | Der Name von **[!UICONTROL Experience Fragment] wurde in der neuen VEC-Benutzeroberfläche abgeschnitten**<br> | TGT-54312 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Die [!UICONTROL erweiterten Einstellungen] für die Metrik [!UICONTROL Umsatz] können nicht verwendet werden**<br> Mit dieser Fehlerbehebung wird ein Problem behoben, bei dem beim Konfigurieren der [!UICONTROL erweiterten Einstellungen] für die Metrik [!UICONTROL Umsatz] in [!UICONTROL Ziele und Einstellungen] der Fehler „Zugriff verweigert“ aufgetreten ist. Das Problem trat beim Hinzufügen einer Abhängigkeitsbedingung auf, die mit dem primären Ziel verknüpft war. Das Backend benötigte fälschlicherweise die Berechtigung zum Bearbeiten selbst für Benutzer, die bereits über ausreichende Berechtigungen zum Erstellen und Bearbeiten von Aktivitäten verfügten. Daher ist das Speichern der Aktivität trotz gültiger Konfiguration fehlgeschlagen. Durch die Aktualisierung wird die Berechtigungsprüfung korrigiert, sodass Benutzende mit geeignetem Zugriff erfolgreich Abhängigkeiten von Umsatzmetriken hinzufügen können, ohne einen Fehler wegen verbotener Ressourcen auszulösen. | TGT-54092 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Es wurde ein Problem behoben, bei dem die Schaltfläche „Hinzufügen“ nicht für ausgewählte Bilder galt**<br> Es wurde ein Problem behoben, durch das Kunden beim Auswählen oder Aktualisieren eines Bildes im Prozess zum Erstellen einer Aktivität bestimmte Bilder nicht hinzufügen konnten. Wenn Kundinnen und Kunden nach bestimmten Assets suchen, z. B. nach Bildern, die bei der Suche nach „ipp“ zurückgegeben wurden, wurde durch Klicken auf die Schaltfläche [!UICONTROL Hinzufügen] das ausgewählte Bild nicht angewendet und es wurde keine Änderung erstellt. Die Auswahl anderer Bilder, z. B. `Homepage-banner-1-moz.jpg`, funktionierte weiterhin erwartungsgemäß. Diese Aktualisierung stellt sicher, dass alle gültigen Bilder in der aktualisierten Benutzeroberfläche konsistent angewendet werden können. | TGT-53610 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Es wurde ein Problem behoben, durch das beim Löschen einer URL-Bedingung die Konfiguration der Zielmetrik zurückgesetzt wurde**<br> Es wurde ein Problem behoben, durch das beim Entfernen einer einzelnen URL-Bedingung in der [!UICONTROL Ziel]-Metrik die gesamte Konfiguration in der aktualisierten Benutzeroberfläche zurückgesetzt wurde. Als Kundinnen und Kunden versuchten, eine gespeicherte URL-Bedingung unter [!UICONTROL Konversion] > [!UICONTROL Seite angezeigt] zu löschen, wechselte der Zieltyp unerwartet zu [!UICONTROL Eine Mbox angezeigt], und alle zuvor konfigurierten Einstellungen wurden entfernt. Durch diese Aktualisierung wird sichergestellt, dass nur die ausgewählte URL-Bedingung gelöscht wird und alle verbleibenden Zieleinstellungen erhalten bleiben. | TGT-53271 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Es wurde ein Problem behoben, bei dem die Suche nicht in Unterordnern erfolgte**<br> Es wurde ein Problem behoben, bei dem bei der Suche nach Angeboten keine Ergebnisse aus Unterordnern in der aktualisierten Benutzeroberfläche zurückgegeben wurden. Kunden konnten ein Angebot nur finden, wenn sie manuell zu dem Ordner navigiert sind, in dem es gespeichert war, wodurch das Suchverhalten nicht mit den API-Funktionen konsistent war. Die Suche unterstützt jetzt das rekursive Durchsuchen von Ordnern, damit Kunden Angebote finden können, ohne jeden Ordner einzeln öffnen zu müssen. | TGT-51954 |
