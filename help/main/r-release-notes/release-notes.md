---
keywords: Versionshinweise;neue Funktionen;Versionen;Updates;Update;Version;Verbesserung;Verbesserungen;Fehlerbehebungen;Fehlerkorrekturen;Aktualisierungen;aktuelle Updates
description: Erfahren Sie mehr über die neuen Funktionen, Verbesserungen und Fehlerbehebungen in der aktuellen Version von [!DNL Adobe Target], einschließlich SDKs, APIs und JavaScript-Bibliotheken.
landing-page-description: Erfahren Sie mehr über die neuen Funktionen, Verbesserungen und Fehlerbehebungen in der aktuellen Version von [!DNL Adobe Target].
short-description: Erfahren Sie mehr über die neuen Funktionen, Verbesserungen und Fehlerbehebungen in der aktuellen Version von [!DNL Target].
title: Was ist in der aktuellen Version enthalten?
feature: Release Notes
exl-id: 3ffead4f-113c-4153-b0b1-fc2aff710063
TQID: 'https://experienceleague.adobe.com/-Unx6cVsw3wch2LJgPtvBYPe-10rdpiJ4v9F7tMSP08'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: c5abb976-5170-45d6-bcac-66d15d10a4d4
    internal-label: Release notes
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: e528afd968224c17c21d4f45d7ace4e726ba89eb
workflow-type: tm+mt
source-wordcount: '1267'
ht-degree: 13%
---
# [!DNL Target] Versionshinweise (aktuell)

Erkunden Sie die neuesten Funktionen, Verbesserungen und Fehlerbehebungen in [!DNL Adobe Target]. In diesen Versionshinweisen werden auch Aktualisierungen von [!DNL Target] APIs, SDKs, der [!DNL Adobe Experience Platform Web SDK], at.js und ggf. anderen Plattformkomponenten behandelt.

Die Problemnummern, z. B. TGT-12345, dienen internen [!DNL Adobe]-Zwecken.

## [!DNL Target Standard/Premium] 26.12.2 (11. Dezember 2026)

<table>
<thead>
<tr>
<th><strong>Umsetzbare Prioritäten zum Menü „Aktivitäten“ hinzugefügt</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Die neue Seite <strong>Umsetzbare Prioritäten</strong> zentralisiert die Situationen in Ihrem [!DNL Target]-Konto, die eine Entscheidung oder Aktion erfordern, wodurch die Notwendigkeit entfällt, jede Aktivität einzeln zu überprüfen. [!DNL Target] analysiert die Daten Ihres Kontos täglich und zeigt jede erkannte Situation als Karte an, die sie beschreibt und den nächsten Schritt empfiehlt.</p>
<ul>
<li>Die Registerkarte <strong>Aufmerksamkeit erforderlich</strong> identifiziert die Live-Tests, die für eine Entscheidung bereit sind, die zu einem Gewinner tendieren oder die wahrscheinlich kein eindeutiges Ergebnis liefern.</li>
<li>Die Registerkarte <strong>Testkandidaten</strong> kennzeichnet Orte mit hohem Traffic, die keine Aktivität verwendet, sowie Personalisierungsfunktionen, die Ihr Konto noch nicht verwendet.</li>
<li>Auf der Registerkarte <strong>Bereinigung</strong> werden die gespeicherten Zielgruppen aufgelistet, die nicht mehr geändert oder verwendet werden, sodass Sie sie wiederverwenden oder löschen können.</li>
<li>Mit [!DNL Coworker] können Sie auf den Karten einen Test diagnostizieren, einen Test entwerfen oder die nicht verwendeten Zielgruppen überprüfen.</li>
</ul>
<p>Um auf diese Seite zuzugreifen, wählen Sie <strong>Aktivitäten</strong> &gt; <strong>Umsetzbare Prioritäten</strong> aus.</p>
<p>Weitere Informationen finden Sie auf der Seite <a href="../c-activities/actionable-priorities.md">Umsetzbare Prioritäten</a>.</p>
<p>Anfrage-Referenz: TGT-56868</p>
<img src="../r-release-notes/assets/actionable.gif">
</td>
</tr>
</tbody>
</table>


<table>
<thead>
<tr>
<th><strong>Zum Banner AI Insights hinzugefügte Empfehlungen</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Das Banner <strong>Aktivitätsstatus</strong> auf der Registerkarte <strong>KI-Einblicke</strong> der auswählbaren manuellen A/B-Aktivitäten zeigt jetzt den Status der Aktivität, Empfehlungen und Warnungen an, um Sie bei der Entscheidung zu unterstützen, was als Nächstes getan werden soll. </p>
<p>Der Rat dient nur zu Informationszwecken. [!DNL Target] beendet keine Aktivität und stellt auch kein Erlebnis nicht automatisch bereit.</p>
<p>Weitere Informationen finden Sie auf der Seite <a href="../c-activities/ai-insights.md">AI Insights</a>.</p>
<img src="../r-release-notes/assets/activity-status-banner.png">
<p>Anfrage-Referenz: TOP-6063</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Testen der Verbindung und Hochladen von Fehlermeldungen zu Recommendations-Feeds hinzugefügt</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<!-- Image placeholder: add a screenshot of the Test Connection button and the feed details panel here -->
<p>[!DNL Target] Gibt jetzt detaillierteres Feedback zu [!DNL Recommendations] Feed-Uploads. Wenn ein Upload fehlschlägt oder nur teilweise importiert wird, zeigt die Benutzeroberfläche von [!DNL Target] die Ursache des Problems und den empfohlenen nächsten Schritt an, wodurch Sie Feed-Probleme beheben können, bevor sie sich auf Ihre Empfehlungen auswirken.</p>
<ul>
<li>Eine Schaltfläche <strong>Verbindung testen</strong> prüft, ob [!DNL Target] den Feed erreichen kann, bevor er gespeichert wird.</li>
<li>Die Feed-Details zeigen den letzten Upload-Versuch, die fehlgeschlagenen Elemente eines partiellen Imports mit dem Grund für jeden Fehler und den Upload-Verlauf des Feeds an.</li>
<li>Wenn Ihre Organisation Zugriff auf [!DNL Coworker] hat, hilft Ihnen <strong>Mitarbeiter um Hilfe bitten</strong>, den Fehler zu beheben.</li>
</ul>
<p>Weitere Informationen finden Sie unter <a href="../c-recommendations/c-products/feed-statuses.md#upload-errors">Gründe für den Fehler eines Feeds finden</a>.</p>
<p>Problem-Referenz: TAPER-8762</p>
</td>
</tr>
</tbody>
</table>

| Bereich | Ändern | Fehler |
|---|---|---|
| [!UICONTROL Berichte] | **Segmente überschneiden sich im seitlichen Bedienfeld automatisierter Segmentberichte**<br> Es wurde ein Problem behoben, bei dem sich die Segmentdetails im seitlichen Bedienfeld des automatisierten Segmentberichts überschnitten und dadurch unlesbar wurden. | TGT-56780 |

## [!DNL Target Standard/Premium] 26.12.1 (3. Dezember 2026)

<table>
<thead>
<tr>
<th><strong>Menü „Mitarbeiter“ zu den Zielgruppen- und Angebotsbibliotheken hinzugefügt</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Wenn Ihre Organisation Zugriff auf [!DNL Coworker] hat, verfügt jede Zielgruppe in der Bibliothek <strong>Zielgruppen</strong> und jedes Code-Angebot in der Bibliothek <strong>Angebote</strong> jetzt über ein Menü <strong>Mitarbeiter fragen</strong>. Wählen Sie eine Frage aus, um [!DNL Coworker] mit einer Eingabeaufforderung zur ausgewählten Zielgruppe oder zum ausgewählten Angebot zu öffnen, oder wählen Sie das letzte Element aus, um einen Chat mit der Zielgruppe oder dem Angebot als Kontext zu starten.</p>
<ul>
<li>Für Zielgruppen, die in [!DNL Target] erstellt wurden, hilft Ihnen das Menü, die Regeln einer Zielgruppe zu erklären, eine verbesserte Kopie zu erstellen, doppelte oder sich überschneidende Zielgruppen zu finden und zu überprüfen, wo eine Zielgruppe verwendet wird. Weitere Informationen finden Sie unter <a href="../c-target/c-audiences/audiences.md#coworker">Kollegen aus der Liste „Zielgruppen“ verwenden</a>.</li>
<li>Bei Code-Angeboten können Sie im Menü ein Angebot auf Fehler überprüfen, A/B-Testvarianten schreiben, ein Angebot für Ihre Audiences personalisieren, ein Angebot in einen anderen Arbeitsbereich kopieren und überprüfen, wo ein Angebot verwendet wird. Weitere Informationen finden Sie unter <a href="../c-experiences/c-manage-content/assets-working.md#coworker">Verwenden von Kollegen aus der Code-Angebotsbibliothek</a>.</li>
</ul>
<img src="../r-release-notes/assets/offer-coworker.gif">
<p>Anfrage-Referenz: TGT-56798</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.11.1 (12. November 2026)

<table>
<thead>
<tr>
<th><strong>Einstiegspunkte für Kollegen zur Aktivitätenliste hinzugefügt</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<!-- Image placeholder: add a screenshot or GIF of the Coworker entry points in the Activities list here, for example <p><img src="assets/do-not-localize/coworker-entry-points.gif"></p> -->
<p>Wenn Ihre Organisation Zugriff auf [!DNL Coworker] hat, enthält die Liste <strong>Aktivitäten</strong> jetzt eine Schaltfläche <strong>Meine Live-Tests überprüfen</strong> und ein Menü <strong>Kollegen fragen</strong> für jede Aktivität. Verwenden Sie sie, damit [!DNL Coworker] Ihre Live-Aktivitäten überprüfen oder Fragen zu einer bestimmten Aktivität beantworten kann.</p>
<p>Weitere Informationen finden Sie in der Liste <a href="../c-activities/activities.md#coworker">Aktivitäten</a>.</p>
<p>Anfrage-Referenz: TGT-56536</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Safari-Unterstützung zu Adobe Target hinzugefügt</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<!-- Image placeholder: add a screenshot or GIF of the Safari overlay in the VEC here, for example <p><img src="assets/do-not-localize/safari-support.gif"></p> -->
<p>[!DNL Target] wird jetzt im Browser [!DNL Safari] unterstützt. Beachten Sie, dass Visual Experience Composer und [!DNL Enhanced Experience Composer] in [!DNL Safari] nicht unterstützt werden. Daher wird jetzt eine Überlagerung in [!DNL VEC] angezeigt, um Benutzende darüber zu informieren, dass sie zu [!DNL Chrome] wechseln müssen, um den Editor zu verwenden.</p>
<p>Weitere Informationen finden Sie in den <a href="../c-experiences/c-visual-experience-composer/visual-experience-composer.md#browser-requirements">Browser-Anforderungen</a>.</p>
<p>Anfrage-Referenz: TGT-55853</p>
</td>
</tr>
</tbody>
</table>

| Bereich | Ändern | Fehler |
|---|---|---|
| [!UICONTROL Aktivitäten] | **Falsche Zieleinstellungen, die in der Aktivitätsübersicht angezeigt werden**<br> Es wurde ein Problem behoben, bei dem die Zieleinstellungen, die auf der Seite **[!UICONTROL Übersicht]** einer Aktivität angezeigt werden, falsch waren. Beispielsweise wurde `https://` zur Seiten-URL hinzugefügt und die Bedingung **[!UICONTROL URL enthält]** wurde nicht angezeigt, obwohl die tatsächliche Zielkonfiguration korrekt war. | TGT-56326 |
| [!UICONTROL Recommendations] | **Sicherungsempfehlungen, die nach der Aktualisierung einer Promotion in einer Live-Aktivität angezeigt werden**<br> Es wurde ein Problem behoben, durch das die Bearbeitung einer Promotion in einer Live-Aktivität [!DNL Recommendations] dazu führte, dass [!DNL Target] neue Promotion- und Empfehlungseinheiten erstellte, auch wenn sich deren Definition nicht änderte. | TGT-56369 |
| [!UICONTROL Berichte] | **Berichtsvoreinstellungen, die nach zwei Wochen gelöscht wurden**<br> Es wurde ein Problem behoben, bei dem die Berichtsvoreinstellungen, die Benutzer für eine Aktivität gespeichert haben, nach etwa zwei Wochen automatisch gelöscht wurden. | TGT-56374 |

## [!DNL Target Standard/Premium] 26.10.1 (13. Oktober 2026)

| Bereich | Ändern | Fehler |
|---|---|---|
| [!UICONTROL Analytics for Target] | Das **A4T-Reporting schlägt mit dem Fehler „Etwas ist schiefgelaufen“ fehl**<br> Es wurde ein Problem behoben, bei dem bei [!DNL A4T] Aktivitäten mit einer neu hinzugefügten Report Suite im Bericht [!DNL Target] anstelle der Ergebnisse der Fehler „Etwas ist schiefgelaufen“ angezeigt wurde. Beim Klicken auf **[!UICONTROL In Analytics anzeigen]** wurde auch die Meldung „Inkompatible Report Suite“ angezeigt, der zufolge [!DNL Analytics for Target] Klassifizierungsinformationen fehlten. | TGT-56389 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Rohe HTML wird anstelle des Angebotsnamens für [!DNL Experience Fragments] angezeigt, die über eine Mbox bereitgestellt wurde**<br> Es wurde ein Problem behoben, bei dem im Bedienfeld **[!UICONTROL Änderungen]** rohe HTML/Code anstelle des Angebotsnamens angezeigt wurde, wenn eine [!DNL Experience Fragment] über eine Mbox bereitgestellt wurde. | TGT-56241 |

## Zeitkritische Updates, die Sie kennen sollten {#time-sensitive}

>[!IMPORTANT]
>
>Für zeitkritische Updates im Zusammenhang mit [!DNL Adobe Target] und Ihrer Implementierung bietet [!DNL Adobe] detaillierte Versionshinweise und Dokumentation über [!UICONTROL Experience League]. Sehen Sie sich die folgenden wichtigen Highlights an, die für Ihre Implementierung relevant sind.

Neue Funktionen und Verbesserungen der neuesten Versionen.

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>Safari-Unterstützung zu Adobe Target hinzugefügt</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<!-- Image placeholder: add a screenshot or GIF of the Safari overlay in the VEC here, for example <p><img src="assets/do-not-localize/safari-support.gif"></p> -->
<p>[!DNL Target] im Browser [!DNL Safari] verwenden. Visual Experience Composer und [!DNL Enhanced Experience Composer] erfordern weiterhin [!DNL Chrome], und eine Überlagerung in der [!DNL VEC] führt Benutzer jetzt zum Umschalten.</p>
<p>Weitere Informationen finden Sie in den <a href="../c-experiences/c-visual-experience-composer/visual-experience-composer.md#browser-requirements">Browser-Anforderungen</a>.</p>
<p>Version 26.10.2 | 15. Oktober 2026</p>
</td>
</tr>
</tbody>
</table>

## Zusätzliche Ressourcen

| Ressource | Details |
|---|---|
| [Versionshinweise: Adobe Target Platform Experience Web SDK](https://experienceleague.adobe.com/docs/experience-platform/edge/release-notes.html?lang=de) | Details zu Änderungen in den einzelnen Versionen von Platform Web SDK. |
| [„at.js“-Versionsdetails](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=de){target=_blank} | Details zu den Änderungen in den einzelnen Versionen der at.js-JavaScript-Bibliothek von [!DNL Adobe Target] |
| [Dokumentationsänderungen](/help/main/r-release-notes/doc-change.md) | Detaillierte Informationen zu Aktualisierungen dieses Handbuchs, die nicht in diesen Versionshinweisen enthalten sind. |
| [Versionshinweise für frühere Versionen](/help/main/r-release-notes/release-notes-for-previous-releases.md) | Informationen zu neuen Funktionen und Verbesserungen in früheren Versionen von Target Standard und Target Premium. |
| [Versionshinweise zu Adobe Experience Cloud](https://experienceleague.adobe.com/docs/release-notes/experience-cloud/current.html?lang=de){target=_blank} | Aktuelle Versionshinweise für die Adobe Experience Cloud-Lösungen. |

## Vorabinformationen zu Versionen {#section_5D588F0415A2435B851A4D0113ACA3A0}

Mit den folgenden Ressourcen können Sie sehen, was in der nächsten [!DNL Target]-Version kommt.

| Ressource | Details |
|---|---|
| [Adobe Priority-Produktaktualisierung](https://www.adobe.com/de/subscription/priority-product-update.html){target=_blank} | Empfangen Sie vorab Benachrichtigungen über bevorstehende Produktverbesserungen an [!DNL Target] und anderen [!DNL Adobe Experience Cloud]-Lösungen. |
| [Target-Versionshinweise – Vorabversion](/help/main/r-release-notes/target-release-notes.md){target=_blank} | Informationen zu den [!DNL Target]-Versionen des aktuellen Monats, einschließlich Informationen zur Vorabversion. |
