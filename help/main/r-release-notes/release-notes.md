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
source-git-commit: 32d9f9b0ebb37f558bce5ea327eba5c7388cfd20
workflow-type: tm+mt
source-wordcount: '689'
ht-degree: 24%
---
# [!DNL Target] Versionshinweise (aktuell)

Erkunden Sie die neuesten Funktionen, Verbesserungen und Fehlerbehebungen in [!DNL Adobe Target]. In diesen Versionshinweisen werden auch Aktualisierungen von [!DNL Target] APIs, SDKs, der [!DNL Adobe Experience Platform Web SDK], at.js und ggf. anderen Plattformkomponenten behandelt.

[!BADGE Neu]{type=Positive} kennzeichnet eine neue Funktion oder eine Erweiterung. Die Problemnummern, z. B. TGT-12345, dienen internen [!DNL Adobe]-Zwecken.

## [!DNL Target Standard/Premium] 26.11.1 (12. November 2026)

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>Einstiegspunkte von Kollegen wurden zur Aktivitätenliste hinzugefügt</strong><br/></th>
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

## [!DNL Target Standard/Premium] 26.10.2 (15. Oktober 2026)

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
<p>[!DNL Target] wird jetzt im Browser [!DNL Safari] unterstützt. Beachten Sie, dass Visual Experience Composer und [!DNL Enhanced Experience Composer] in [!DNL Safari] nicht unterstützt werden. Daher wird jetzt eine Überlagerung in [!DNL VEC] angezeigt, um Benutzende darüber zu informieren, dass sie zu [!DNL Chrome] wechseln müssen, um den Editor zu verwenden.</p>
<p>Weitere Informationen finden Sie in den <a href="../c-experiences/c-visual-experience-composer/visual-experience-composer.md#browser-requirements">Browser-Anforderungen</a>.</p>
<p>Anfrage-Referenz: TGT-55853</p>
</td>
</tr>
</tbody>
</table>

| Bereich | Fehlerbehebung | Fehler |
|---|---|---|
| [!UICONTROL Aktivitäten] | **Falsche Zieleinstellungen, die in der Aktivitätsübersicht angezeigt werden**<br> Es wurde ein Problem behoben, bei dem die Zieleinstellungen, die auf der Seite **[!UICONTROL Übersicht]** einer Aktivität angezeigt werden, falsch waren. Beispielsweise wurde `https://` zur Seiten-URL hinzugefügt und die Bedingung **[!UICONTROL URL enthält]** wurde nicht angezeigt, obwohl die tatsächliche Zielkonfiguration korrekt war. | TGT-56326 |
| [!UICONTROL Recommendations] | **Sicherungsempfehlungen, die nach der Aktualisierung einer Promotion in einer Live-Aktivität angezeigt werden**<br> Es wurde ein Problem behoben, durch das die Bearbeitung einer Promotion in einer Live-Aktivität [!DNL Recommendations] dazu führte, dass [!DNL Target] neue Promotion- und Empfehlungseinheiten erstellte, auch wenn sich deren Definition nicht änderte. | TGT-56369 |
| [!UICONTROL Berichte] | **Berichtsvoreinstellungen, die nach zwei Wochen gelöscht wurden**<br> Es wurde ein Problem behoben, bei dem die Berichtsvoreinstellungen, die Benutzer für eine Aktivität gespeichert haben, nach etwa zwei Wochen automatisch gelöscht wurden. | TGT-56374 |

## [!DNL Target Standard/Premium] 26.10.1 (13. Oktober 2026)

| Bereich | Fehlerbehebung | Fehler |
|---|---|---|
| [!UICONTROL Analytics for Target] | Das **A4T-Reporting schlägt mit dem Fehler „Etwas ist schiefgelaufen“ fehl**<br> Es wurde ein Problem behoben, bei dem bei [!DNL A4T] Aktivitäten mit einer neu hinzugefügten Report Suite im Bericht [!DNL Target] anstelle der Ergebnisse der Fehler „Etwas ist schiefgelaufen“ angezeigt wurde. Beim Klicken auf **[!UICONTROL In Analytics anzeigen]** wurde auch die Meldung „Inkompatible Report Suite“ angezeigt, der zufolge [!DNL Analytics for Target] Klassifizierungsinformationen fehlten. | TGT-56389 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Rohe HTML wird anstelle des Angebotsnamens für [!DNL Experience Fragments] angezeigt, die über eine Mbox bereitgestellt wurde**<br> Es wurde ein Problem behoben, bei dem im Bedienfeld **[!UICONTROL Änderungen]** rohe HTML/Code anstelle des Angebotsnamens angezeigt wurde, wenn eine [!DNL Experience Fragment] über eine Mbox bereitgestellt wurde. | TGT-56241 |

## Zeitkritische Updates, die Sie kennen sollten {#time-sensitive}

>[!IMPORTANT]
>
>Für zeitkritische Updates im Zusammenhang mit [!DNL Adobe Target] und Ihrer Implementierung bietet [!DNL Adobe] detaillierte Versionshinweise und Dokumentation über [!UICONTROL Experience League]. Sehen Sie sich die folgenden wichtigen Highlights an, die für Ihre Implementierung relevant sind.

### Veraltungs-Umschalter für Benutzeroberflächenversion von [!DNL Target]

Weitere Informationen finden Sie unter Häufig gestellte Fragen zur Aktualisierung der [[!DNL Target] Benutzeroberfläche](/help/main/c-intro/updated-ui-faq.md).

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
