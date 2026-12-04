---
keywords: QA; QA-Modus; Aktivitäts-QA; QA-URL; QA-URL; Vorschau-URL; Vorschau-URLs
description: Erfahren Sie, wie Sie mit Adobe [!DNL Target]-QA-URLs eine einfache End-to-End-Aktivitäts-QA mit Vorschau-Links, die sich nie ändern, eine optionale Zielgruppen-Zielgruppenbestimmung und QA-Berichte durchführen können, die weiterhin aus Live-Aktivitätsdaten segmentiert sind.
title: Wie führe ich QA-Aktivitäten aus?
feature: Activities
role: User, Developer
level: Intermediate
exl-id: 5c606d61-6d13-4a9b-9a23-4840f1754d3c
TQID: 'https://experienceleague.adobe.com/glE1Kx2xhqagq9v-SgSkdwr6lYwpioe4DlSkLRFQ0jI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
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
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1868'
ht-degree: 12%
---
# Erste Schritte mit Aktivitäts-QA {#activity-qa}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie mit Aktivitäts-QA-Links eine Aktivität von Anfang bis Ende testen, die QA-Berichte überprüfen und sich vom QA-Modus freigeben können.

>[!ENDSHADEBOX]

**[!UICONTROL Aktivitäts-QA]** ermöglicht es Ihnen, Ihre [!DNL Adobe Target] Aktivitäten vor dem Start live zu testen. Vorschau-Links, die sich nie ändern, optionale Zielgruppen-Targeting und QA-Berichte, die von Live-Aktivitätsdaten getrennt bleiben, sorgen für eine umfassende Prüfung. Die Funktionalität der **[!UICONTROL Aktivitäts-QA]** umfasst:

* **Permanente Links:** Geben Sie Links für Team-Mitglieder frei, die sich nie ändern oder neu generiert werden müssen, unabhängig von Aktualisierungen an den Erlebnissen oder Aktivitäten.
* **Optionales Audience-Targeting:** Testen Sie die Targeting-Kriterien oder ignorieren Sie sie, um das Erscheinungsbild von Erlebnissen zu überprüfen, ohne die Audience-Bedingungen erfüllen zu müssen.
* **Separate QA-Berichte:** Bestätigen Sie, dass die Metriken erwartungsgemäß inkrementiert werden. Die QS-Berichtsdaten werden vom Produktions-Reporting getrennt aufbewahrt (für Nicht-A4T-Reporting).
* **Vorschau mit anderen Aktivitäten:** Vorschau eines Erlebnisses isoliert oder mit anderen Live-Aktivitäten, die den Versandkriterien entsprechen (Seite/[!DNL Target]-Anfrage/Zielgruppe).
* **Vollständige Benutzer-Journey:** Greifen Sie mit dem QA-Link einmal auf Ihre Website zu und durchsuchen Sie dann die gesamte Website, während Sie sich in der **[!UICONTROL Aktivitäts-QA]** befinden. Sie verbleiben in **[!UICONTROL Aktivitäts-QA]**, bis Sie die Sitzung beenden oder die [QA-Ziel-Lesezeichenliste](/help/main/c-activities/c-activity-qa/activity-qa-bookmark.md) verwenden, um sich selbst herauszudrängen. Diese Funktion ist nützlich, wenn Sie eine Aktivität haben, die mehrere Web-Seiten umfasst.

  >[!NOTE]
  >
  >Diese Funktion gilt für at.js-Implementierungen mit Version 2.*x* oder höher. Bei at.js-Implementierungen des Typs 1.*x* ist diese Funktion nur dann wahr, wenn der Browser des Besuchers keine Drittanbieter-Cookies blockiert.

## Zugreifen auf und Freigeben einer QA-URL {#section_1C59BAA247B247BDB125D1BE8EAD4547}

Mit Aktivitäts-QA-Links können Sie und Ihr Team jedes Erlebnis einer Aktivität auf Ihrer Site anzeigen, bevor diese Aktivität live geschaltet wird. Der QA-Traffic wird getrennt vom Live-Traffic gemeldet, sodass die Tests keine Auswirkungen auf Ihre Live-Berichte haben.

1. Klicken Sie auf der Seite **[!UICONTROL Übersicht]** der Aktivität auf **[!UICONTROL Aktivitäts-QA]**.

   ![Schaltfläche für Aktivitäts-QA im Abschnitt „Speicherort der Aktivität“ auf der Seite „Übersicht“](../assets/activity-qa.png)

1. Legen Sie **[!UICONTROL Regeln für den Abgleich von Zielgruppen fest, um Erlebnisse anzuzeigen]**, um auszuwählen, ob sich Tester für die Zielgruppe qualifizieren müssen. Aktivieren Sie sie, um zu bestätigen, dass der Zielgruppenabgleich funktioniert, oder deaktivieren Sie sie, um das Erscheinungsbild der Aktivität zu überprüfen.

   * **Ein:** Tester müssen die Zielgruppenbestimmungsanforderungen erfüllen, um die Erlebnisse sehen zu können. Für Experience Targeting(XT)-Aktivitäten wird eine einzelne Aktivitäts-URL bereitgestellt. Das angezeigte Erlebnis hängt von der Targeting-Regel ab, für die Sie sich qualifizieren.
   * **Aus:** Die Links zeigen die Erlebnisse an, unabhängig davon, ob Sie sich qualifizieren. Sie können während der Qualitätssicherung jederzeit zwischen den beiden Einstellungen wechseln.

   ![Fenster für Aktivitäts-QA mit den beiden Einstellungen und der QA-URL jedes Erlebnisses](../assets/activity-qa-1.png)

1. Legen Sie **[!UICONTROL Standardinhalt für alle anderen Aktivitäten anzeigen]** fest, um auszuwählen, ob andere Live-Aktivitäten auf der Seite angezeigt werden sollen.

   * **Ein:** Für alle anderen Aktivitäten wird der Standardinhalt angezeigt. Die Vorschau wird isoliert angezeigt, ohne die anderen Live-Aktivitäten auf derselben Seite/[!DNL Target]-Anfrage zu berücksichtigen.
   * **Aus:** Wenn es zu Konflikten zwischen der zu testenden Aktivität und anderen Live-Aktivitäten kommt, gelten [normale Prioritätsregeln](/help/main/c-activities/priority.md#priority), sodass die Aktivität, die Sie prüfen möchten, möglicherweise nicht angezeigt wird. Die Metriken werden für die angezeigten Aktivitäten inkrementiert, jedoch nicht in der QA-Berichtsumgebung.

1. Klicken Sie auf **[!UICONTROL Fertig]**, um Ihre Änderungen zu speichern.

1. Geben Sie die Aktivitäts-Link-URLs zum Testen für Mitglieder Ihrer Organisation frei.

   Jede Link-URL (für Erlebnis A, Erlebnis B usw.) startet die Benutzer-Journey aus dem entsprechenden Erlebnis. Pro Erlebnis wird nur eine URL generiert. Dies ist selbst dann der Fall, wenn das Erlebnis mehrere Seiten überspannt (Vorlagentest oder Test mit mehreren Seiten).

   Links laufen nie ab und bei Änderungen an einer Aktivität oder einem Erlebnis müssen Sie sie nicht erneut senden. Wenn Sie jedoch eine andere Zielgruppe als die **[!UICONTROL Zielgruppenbibliothek]** anwenden, anstatt die Aktivität zu bearbeiten, wird ein neuer Link generiert, den Sie erneut freigeben müssen.

1. Klicken Sie auf die URL eines Erlebnisses und navigieren Sie dann wie gewohnt zu Ihrer Site, um die Erlebnisse auf mehreren Seiten anzuzeigen (wenn mehrere Seiten vorhanden sind).

   Sie können auf der Site navigieren, um die anderen Seiten anzuzeigen, da der **[!UICONTROL Aktivitäts-QA]**-Modus seitenübergreifend beibehalten wird. Dies gilt für at.js-Implementierungen mit Version 2.*x* oder höher. Bei at.js-Implementierungen vom Typ 1.*x* gilt dies nur, wenn der Browser des Besuchers keine Drittanbieter-Cookies blockiert.

1. Um die über die URLs des Aktivitäts-Links generierten Berichte anzuzeigen, rufen Sie die Seite **[!UICONTROL Berichte]** der Aktivität auf, klicken Sie auf das Symbol **[!UICONTROL Einstellungen]** ( ![icon_gear image](assets/icon_gear.png) ) und wählen Sie dann **[!UICONTROL QA-Modus-Traffic]** aus der Dropdown-Liste **[!UICONTROL Umgebung]** aus.

   ![Traffic-Option für QA-Modus in der Umgebungsliste der Berichtseinstellungen](../assets/activity-qa-2.png)

## QA-Modus der Aktivität beenden

Der Modus **[!UICONTROL Aktivitäts-QA]** bleibt erhalten, bis Sie ihn beenden. Nachdem Sie eine Website in **[!UICONTROL Aktivitäts-QA]** durchsucht haben, bleiben Sie im QA-Modus, bis Ihre [!DNL Target]-Sitzung abläuft oder Sie sich selbst zwingen. Sie müssen beenden, bevor Sie Ihre Site wie einen typischen Besucher anzeigen können.

### at.js 2.*x*

Wenn auf Ihrer Site at.js 2.*x* bereitgestellt ist, verwenden Sie die [Target-QA-Lesezeichenliste](/help/main/c-activities/c-activity-qa/activity-qa-bookmark.md), um sich selbst aus der **[!UICONTROL Aktivitäts-QA]** zu entfernen. Durch das Laden einer Seite auf Ihrer Site mit einem leeren Wert, wie im nächsten Abschnitt beschrieben, wird das QA-Cookie *nicht* aus dem Browser entfernt, wenn at.js 2.*x* bereitgestellt wird.

### at.js 1.*x*

Wenn auf Ihrer Site at.js 1.*x* bereitgestellt ist, können Sie zusätzlich zur Verwendung der [Target-QA-Lesezeichenliste](/help/main/c-activities/c-activity-qa/activity-qa-bookmark.md) manuell eine Abwahl vornehmen, indem Sie eine Seite auf Ihrer Site laden, deren `at_preview_token`-Parameter auf einen leeren Wert gesetzt ist. Beispiel:

`https://www.mysite.com/?at_preview_token=`

### [!DNL Adobe Experience Platform Web SDK]

Wenn auf Ihrer Site [[!UICONTROL Platform Web SDK]](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=de){target=_blank} bereitgestellt ist, können Sie sich manuell das Laden erzwingen, indem Sie eine Seite auf Ihrer Site laden, für die der Parameter `at_qa_mode` auf einen leeren Wert gesetzt ist. Beispiel:

`https://www.mysite.com/?at_qa_mode=`

## Zu beachten {#section_B256EDD7BFEC4A6DA72A8A6ABD196D78}

### Verfügbarkeit und Beschränkungen {#availability}

+++ Vorschau-URLs für Automated Personalization Experience Platform

**[!UICONTROL Aktivitäts-QA]** ist jetzt für alle [!DNL Target] Aktivitätstypen verfügbar, sodass die Funktion „Vorschau von Automated Personalization-Aktivitäten mit Erlebnisvorschau-URLs“ nicht mehr erforderlich ist.

+++

+++ Analytics als Berichtsquelle (A4T)

**[!UICONTROL Aktivitäts-QA]**-URLs sind für Aktivitäten mit [Analytics als Berichtsquelle](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T) verfügbar. Treffer, die bei der Qualitätssicherung mit **[!UICONTROL Aktivitäts-QA]** generiert werden, fließen in dieselbe Report Suite, in der auch nach der Live-Schaltung der Aktivität die Aktivitätsdaten fließen.

+++

+++ Archivierte oder beendete Aktivitäten

**[!UICONTROL Aktivitäts-QA]** zeigt keine Inhalte für archivierte Aktivitäten oder Aktivitäten an, deren Enddatum überschritten wurde. Wenn Sie eine beendete Aktivität deaktivieren, müssen Sie die Aktivität erneut speichern, damit **[!UICONTROL Aktivitäts-QA]** funktioniert.

+++

+++ Importierte Aktivitäten

In [!DNL Target Standard/Premium] importierte Aktivitäten (z. B. von [!DNL Target Classic]) unterstützen keine QA-URLs.

+++

+++ Modelle für automatische Zuordnung und Empfehlungen

In **[!UICONTROL Aktivitäten mit automatisierter Zuordnung]** und **[!UICONTROL Recommendations]** ist das Modell von den in **[!UICONTROL Aktivitäts-QA]** erfassten Besuchen nicht betroffen.

+++

### Links und Browsen {#links-and-browsing}

+++ Aktivitäten mit der Bedingung „URL ist“

Wenn Sie beim Erstellen der Aktivität in den [Verbesserungen im formularbasierten Composer](/help/main/c-experiences/form-experience-composer.md) oder den [Seitenbereitstellungsoptionen in Visual Experience Composer](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md) „URL is“ angegeben haben, funktioniert die QA-URL nicht, da **[!UICONTROL Aktivitäts-QA]** URL-Parameter anhängt. Klicken Sie zur Lösung dieses Problems auf die QA-URL, um zu Ihrer Site zu navigieren. Entfernen Sie die angehängten Parameter aus der URL und laden Sie dann die neue URL.

+++

+++ Browser, die Drittanbieter-Cookies blockieren (at.js 1.*x*)

Wenn Sie den at.js-Modus 1.*x*, **[!UICONTROL Aktivitäts-QA]** verwenden, bleibt dieser nicht seitenübergreifend bestehen, wenn Sie Safari oder einen anderen Browser verwenden, der Drittanbieter-Cookies blockiert. In diesen Fällen müssen Sie die Vorschauparameter zu jeder URL hinzufügen, zu der Sie navigieren. Dasselbe gilt, wenn Sie [CNAME](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/implement-cname-support-in-target.html?lang=de){target=_blank} implementiert haben.

+++

+++ Aktivitäten mit mehreren Erlebnis-Audiences

Wenn für eine Aktivität mehrere Erlebnis-Zielgruppen verwendet werden (z. B. eine Website aus den USA und Großbritannien, die Teil derselben Aktivität ist), werden für die vier Kombinationen (Experience A/US-Website, Experience A/UK-Website, Experience B/US-Website, Experience B/UK-Website) keine QA-Links erzeugt. Es werden nur zwei QA-Links (Erlebnis A und Erlebnis B) erstellt und Benutzer müssen sich für die entsprechende Zielgruppe qualifizieren, um die Seite sehen zu können. Eine Person, die für Fragen zur britischen Qualitätssicherung zuständig ist, kann die US-Website nicht sehen.

+++

+++ Mehrseitige Aktivitäten

Die Benutzeroberfläche von **[!UICONTROL Target-QA-Modus]** zeigt nur die erste URL eines Erlebnisses in einer mehrseitigen Aktivität an. Es wird davon ausgegangen, dass Sie einen Journey-Test erstellen und von URL1 zu URL2 wechseln. Wenn Sie jedoch unabhängig zu URL2 wechseln möchten, kopieren Sie alle für URL1 bereitgestellten URL-Parameter und wenden Sie sie nach dem Platzieren eines &quot;?“ auf URL2 an wie in URL1 zu sehen.

+++

### Vorschau von Links anzeigen, die nicht geladen werden {#preview-not-loading}

+++ Zu viele gespeicherte Aktivitäten

**[!UICONTROL Aktivitäts-QA]** Vorschau-Links für gespeicherte Aktivitäten werden möglicherweise nicht geladen, wenn in Ihrem Konto zu viele gespeicherte Aktivitäten vorhanden sind. Versuchen Sie die Vorschaulinks erneut zu laden. Um zu verhindern, dass dieses Problem erneut auftritt, archivieren Sie gespeicherte Aktivitäten, die nicht mehr aktiv verwendet werden.

+++

+++ Doppelkodierte Vorschauparameter

Alle Parameter und Werte vom Typ `at_preview` sind bereits URL-kodiert. Meistens funktioniert alles wie erwartet. Einige Kunden verwenden jedoch Lastenausgleichsmodule oder Webserver, die versuchen, die Abfragezeichenfolgenparameter erneut zu codieren.

Bei dieser doppelten Codierung kann [!DNL Target] beim Decodieren von `at_preview_token` nicht den richtigen Token-Wert extrahieren, sodass die Vorschau nicht funktioniert.

[!DNL Adobe] empfiehlt, mit Ihrem IT-Team zu sprechen, um sicherzustellen, dass alle Vorschauparameter auf die Zulassungsliste gesetzt werden, damit diese Werte in keiner Weise transformiert werden.

In der folgenden Tabelle sind die Parameter aufgeführt, die in Ihrer Domain auf die Zulassungsliste gesetzt werden können:

| Parameter | Typ | Wert | Beschreibung |
|--- |--- |--- |--- |
| `at_preview_token` | Verschlüsselte Zeichenfolge | Erforderlich; kein Standardwert | Eine verschlüsselte Entität, die die Liste der Kampagnen-IDs enthält, die im QA-Modus ausgeführt werden können. |
| `at_preview_index` | Zeichenfolge | Empty | Format des Parameters ist `<campaignIndex>` oder `<campaignIndex>_< experienceIndex>`<br>Beide Indizes beginnen mit 1. |
| `at_preview_listed_activities_only` | Boolescher Wert (true/false) | Standardwert: false | Bei „true“ werden alle in den `at_preview_index`-Parametern angegebenen Kampagnen verarbeitet.<br>Bei „false“ werden alle Kampagnen der Seite bearbeitet, selbst wenn sie nicht im Vorschau-Token angegeben wurden. |
| `at_preview_evaluate_as_true_audience_ids` | Zeichenfolge | Empty | Durch Unterstrich getrennte („_„) Liste der Segment-IDs, die immer (auf Zielgruppen- und Berichterstellungsebene) im Gültigkeitsbereich der [!DNL Target]-Anfrage als „true“ ausgewertet werden sollen. |
| `_AT_Debug` | Zeichenfolge | Fenster oder Konsole | Konsolenprotokollierung oder neues Fenster. |
| `adobe_mc_ref` |  |  | Übergibt gibt die verweisende URL der Standardseite an die neue Seite. Bei der Nutzung mit `AppMeasurement.js`-Version 2.1 (oder höher) verwendet [!DNL Adobe Analytics] diesen Parameterwert als Verweis-URL auf der neuen Seite. |
| `adobe_mc_sdid` |  |  | Übergibt die [!DNL Supplemental Data Id] (SDID) und [!DNL Experience Cloud Org Id] von der Standardseite an die neue Seite. Durch Übergeben dieser IDs kann **[!UICONTROL Analytics for Target]** (A4T) die [!DNL Target]-Anfrage auf der Standardseite mit der [!DNL Analytics]-Anfrage auf der neuen Seite „zusammenfügen“. |

+++

## Kompatibilität der Target JavaScript-Bibliothek [!UICONTROL QA-Modus] {#compatibility}

[!DNL Target] unterstützt die folgenden JavaScript-Bibliotheken:

* [at.js 1.x](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/at-js/how-atjs-works.html?lang=de)
* [at.js 2.x](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/at-js/how-atjs-works.html?lang=de)
* [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=de)

In der folgenden Tabelle sind die verschiedenen Aktivitätstypen aufgeführt und angegeben, ob der Modus **[!UICONTROL Aktivitäts-QA]** für jede Bibliothek unterstützt wird:

| Aktivitätstyp | at.js 1.x | at.js 2.x | Platform Web SDK |
| --- | --- | --- | --- |
| **[!UICONTROL A/B-Test]** | Ja | Ja | Ja |
| **[!UICONTROL Automatische Zuordnung]** | Ja | Ja | Ja |
| **[!UICONTROL Automatisches Targeting]** | Ja | Ja | Ja |
| **[!UICONTROL Automated Personalization]** (AP) | Ja | Ja | Ja |
| **[!UICONTROL Experience Targeting]** (XT) | Ja | Ja | Ja |
| **[!UICONTROL Multivariate Tests]** (MVT) | Ja | Ja | Ja |
| **[!UICONTROL Recommendations]** | Ja | Ja | Ja |

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-c-activity-qa-activity-qa.md}}
