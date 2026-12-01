---
keywords: SPA VEC;React;Angular;react.js;SPA Visual Experience Composer;Optionen in SPA Experience Composer;Einzelseiten-App;Single-Page-App;SPA;Optionen für mobile Erlebnisse;Target-Ansicht
description: Erfahren Sie, wie Sie mit dem SPA VEC in Adobe [!DNL Target] selbst Tests erstellen und Inhalte in SPAs personalisieren können, ohne von der kontinuierlichen Entwicklung abhängig zu sein.
title: Erste Schritte mit SPA Visual Experience Composer
feature: Visual Experience Composer (VEC)
role: User, Developer
level: Experienced
exl-id: fd3dcfaa-e5c6-45a1-8229-9c206562e5b0
TQID: 'https://experienceleague.adobe.com/SilMhoqEp7o5GvyO2vzBt83e8EmiULUvo14Y-E-PcJA'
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
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c18d9e03-ac7d-4811-9c92-3e92ddc70ade
    internal-label: Mobile experience
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 1379069678c1705b3268c68de6c1999878eebd78
workflow-type: tm+mt
source-wordcount: '1030'
ht-degree: 13%
---
# Erste Schritte mit SPA Visual Experience Composer {#spa-vec}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie mit dem [!DNL Adobe Target] **[!UICONTROL Visual Experience Composer]** (VEC) A/B-Test- und Erlebnis-Targeting-Aktivitäten für Einzelseitenanwendungen erstellen können.

>[!ENDSHADEBOX]

Mit dem **[!UICONTROL Visual Experience Composer]** (VEC) können Marketing-Fachleute Aktivitäten selbst erstellen und Erlebnisse in herkömmlichen mehrseitigen Anwendungen über die globale Mbox von [!DNL Adobe Target] personalisieren. Dieser Ansatz beruht auf dem Abrufen von Angeboten beim Laden der Seite oder durch nachfolgende Server-Aufrufe, wodurch Latenzen eingeführt werden, wie in der folgenden Abbildung dargestellt. Bei Single Page Applications (SPAs) beeinträchtigt diese Latenz das Benutzererlebnis und die Anwendungsleistung.

![Herkömmlicher Lebenszyklus und SPA-Lebenszyklus](/help/main/c-experiences/assets/trad-vs-spa.png)

Der VEC für SPAs ermöglicht es Marketing-Experten, ohne Abhängigkeit von der kontinuierlichen Entwicklung Tests zu erstellen und Inhalte für SPAs zu personalisieren. Sie kann verwendet werden, um [A/B-Test](/help/main/c-activities/t-test-ab/test-ab.md)- und [Erlebnis-Targeting](/help/main/c-activities/t-experience-target/experience-target.md) (XT)-Aktivitäten in beliebten Frameworks wie React und Angular zu erstellen.

## Ansichten und Single Page Applications {#spa-views}

VEC für SPAs basiert auf einem Konzept namens Ansichten: einer logischen Gruppe visueller Elemente, die zusammen ein SPA-Erlebnis bilden. Bei einer SPA wird davon ausgegangen, dass sie basierend auf Benutzerinteraktionen durch Ansichten anstelle von URLs wechselt. Eine Ansicht kann eine ganze Site oder eine Gruppe visueller Elemente innerhalb einer Site darstellen.

In der folgenden Tabelle sind Beispielansichten einer hypothetischen E-Commerce-Site aufgeführt, die in React implementiert ist. Die Links öffnen die Demo-Site in einer neuen Browser-Registerkarte.

<table>
<thead><tr><th>Seite</th><th>Inhalt der Ansicht</th><th>Ansichtname</th><th>Beispiel</th></tr></thead>
<tbody>
<tr><td>Startseite</td><td>Die gesamte Startseite, die ein Hero-Image enthält, das für einen Osterverkauf und die neuesten Produkte wirbt.</td><td><code>home</code></td><td><img src="/help/main/c-experiences/assets/home.png" alt="Screenshot der Startseite" width="600"></td></tr>
<tr><td>Produktseite</td><td>Die gesamte Produktseite oder die vier Produkte, die auf dieser Seite angezeigt werden, wenn sie als Ansicht gruppiert sind.</td><td><code>products</code></td><td><img src="/help/main/c-experiences/assets/product-site.png" alt="Screenshot der Produktseite" width="600"><img src="/help/main/c-experiences/assets/product-site-2.png" alt="Screenshot der Produktseite mit den vier Produkten, gruppiert als Ansicht" width="600"></td></tr>
<tr><td>Produkt-Site nach dem Klicken auf <strong>Mehr laden</strong></td><td>Nur die zweite Produktreihe. Die URL ändert sich nicht.</td><td><code>PRODUCTS-PAGE-2</code></td><td><img src="/help/main/c-experiences/assets/product-site-3.png" alt="Screenshot der Produktseite mit der zweiten Produktreihe" width="600"></td></tr>
<tr><td>Checkout</td><td>Die Versandoptionen (normaler Versand oder Express-Versand).</td><td><code>View Delivery Preferences</code></td><td><img src="/help/main/c-experiences/assets/checkout.png" alt="Checkout-Screenshot" width="600"></td></tr>
<tr><td>Checkout mit <strong>normalem Versand</strong> ausgewählt</td><td>Eine Ansicht für jede Versandvoreinstellung, um den Inhalt je nach Auswahl zu personalisieren.</td><td><code>Normal Delivery</code></td><td><img src="/help/main/c-experiences/assets/checkout-normal.png" alt="Checkout-Screenshot mit ausgewähltem normalem Versand" width="600"></td></tr>
<tr><td>Checkout mit <strong>Express-Versand</strong> ausgewählt</td><td>Eine Ansicht für jede Versandvoreinstellung, um den Inhalt je nach Auswahl zu personalisieren.</td><td><code>Express Delivery</code></td><td><img src="/help/main/c-experiences/assets/checkout-express.png" alt="Checkout-Screenshot mit ausgewähltem Express-Versand" width="600"></td></tr>
</tbody>
</table>

Mit diesen Ansichten können Marketing-Fachleute einen A/B-Test durchführen, um herauszufinden, ob das Ändern der Farbe einer Schaltfläche von Blau in Rot bei Auswahl von **[!UICONTROL Express-Versand]** die Konversionen erhöht, wenn die Schaltfläche für beide Versandoptionen blau bleibt.

## Einrichten und Verwenden des SPA VEC {#spa-vec-workflow}

Die Verwendung des VEC in einer SPA umfasst eine einmalige Einrichtung für Entwickler, gefolgt von der Erstellung von Aktivitäten durch Marketing-Experten. Auf den folgenden Seiten werden die Einrichtung von Entwicklern und die erweiterten Szenarien beschrieben, und im nächsten Abschnitt wird beschrieben, wie Sie Aktivitäten erstellen:

* [Ansichten für den SPA-VEC implementieren](/help/main/c-experiences/spa-implement-views.md): installieren Sie at.js 2.x und rufen Sie `triggerView()` für jede Ansicht auf.
* [Erweiterte Themen für den SPA-VEC](/help/main/c-experiences/spa-advanced-topics.md): Ansichten mit aktuellen Profildaten abrufen, Analytics for Target (A4T) verwenden und Seitenbereitstellungseinstellungen konfigurieren.

## Erstellen von Aktivitäten in VEC {#create-spa-activities}

Wenn `adobe.target.triggerView()` in der SPA implementiert ist und die Ansichtsnamen als Parameter übergeben werden (siehe [Implementieren von Ansichten für den SPA-VEC](/help/main/c-experiences/spa-implement-views.md)), erkennt der VEC diese Ansichten und Benutzer können Aktionen und Änderungen für ihre A/B- oder XT-Aktivitäten erstellen.

>[!NOTE]
>
>Der VEC für SPAs entspricht dem VEC, der auf regulären Web-Seiten verwendet wird. Zusätzliche Funktionen sind verfügbar, wenn eine SPA, die `triggerView()` implementiert, geöffnet wird.

Zwei Verbesserungen am Bedienfeld [Änderungen](/help/main/c-experiences/c-visual-experience-composer/c-vec-code-editor/vec-code-editor.md) und an Aktionen, die es VEC ermöglichen, mit SPAs zu arbeiten.

* **Bedienfeld „Änderungen“:** Das Bedienfeld **[!UICONTROL Änderungen]** erfasst die für eine Ansicht erstellten Aktionen und gruppiert alle Aktionen einer Ansicht unter dieser Ansicht.
* **Aktionen:** Durch Klicken auf eine Aktion wird das Element der Site hervorgehoben, für die die Aktion gilt. Jede Aktion, die unter einer Ansicht erstellt wird, verfügt über ein Menü, das mit **[!UICONTROL Mehr]** (**…**) geöffnet wird Schaltfläche mit den Optionen, die im folgenden Screenshot gezeigt werden.

![Bedienfeld für Änderungen](/help/main/c-experiences/assets/modifications.png)

| Option | Beschreibung |
| --- | --- |
| Info | Zeigt die Details der Aktion an. |
| Bearbeiten | Bearbeitet die Eigenschaften der Aktion direkt. |
| Auf weitere Ansichten anwenden | Wendet die Aktion auf eine oder mehrere Ansichten an, die im Bedienfeld **[!UICONTROL Änderungen]** vorhanden sind, oder auf eine oder mehrere Ansichten, die im VEC durchsucht und aufgerufen wurden. Die Aktion muss nicht im Bedienfeld **[!UICONTROL Änderungen]** vorhanden sein.<br>**Hinweis**: Navigieren Sie nach diesem Vorgang mit **[!UICONTROL Durchsuchen]** zur Ansicht im VEC, um zu überprüfen, ob die Aktion gültig ist. Wenn die Aktion nicht auf die Ansicht angewendet werden kann, wird ein Fehler angezeigt. |
| Änderung löschen | Löscht die Aktion. |

>[!NOTE]
>
>Viele Aktionen können ausgeführt werden, bevor die Seite in VEC geladen wird, oder auch wenn die Seite nicht geladen werden kann. Aktionen, die vor dem Laden der Site nicht bearbeitet werden können, werden in der -Benutzeroberfläche deaktiviert.

Erweiterte Szenarien finden Sie unter [Erweiterte Themen für den SPA VEC](/help/main/c-experiences/spa-advanced-topics.md).

## Unterstützte Aktivitäten

| Aktivitätstyp | Unterstützt? |
| --- | --- |
| [A/B-Test](/help/main/c-activities/t-test-ab/test-ab.md) | Ja |
| [Recommendations als Angebot](/help/main/c-recommendations/recommendations-as-an-offer.md)<br>in A/B-Test- und Erlebnis-Targeting(XT)-Aktivitäten | Ja |
| [Automatische Zuordnung](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | Ja |
| [Erlebnis-Targeting](/help/main/c-activities/t-experience-target/experience-target.md) | Ja |
| [Multivarianz-Test](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | Nein |
| [Automatisches Targeting](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | Nein |
| [Automatisierte Personalisierung](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | Nein |
| [Recommendations](/help/main/c-recommendations/recommendations.md) | Nein |

Der SPA VEC unterstützt kein automatisches Targeting, aber automatische Targeting-A/B-Aktivitäten können weiterhin auf einer Site ausgeführt werden, auf der at.js 2.x installiert und `triggerView()` implementiert ist.

## Unterstützte Integrationen

| Integration | Unterstützt? |
| --- | --- |
| [Analytics for Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md) | Ja |
| [Experience Cloud Audiences](/help/main/c-integrating-target-with-mac/mmp.md) | Ja |
| [Kundenattribute](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/customer-attributes.html?lang=de){target=_blank} | Ja |
| [AEM-Experience Fragments](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md) | Ja |

## Unterstützte Funktionen {#supported-features}

| Funktion | Unterstützt? |
| --- | --- |
| [Arbeitsbereiche und Eigenschaften](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) | Ja |
| [QA-Links](/help/main/c-activities/c-activity-qa/activity-qa.md) | Ja |
| [Form-Based Experience Composer](/help/main/c-experiences/form-experience-composer.md) | Nein |
| [Benutzerspezifischer Code &#x200B;](/help/main/c-experiences/c-visual-experience-composer/c-vec-code-editor/vec-code-editor.md) | Ja |
| [VEC-Optionen](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md) | Alle |
| [Klick-Tracking](/help/main/c-activities/r-success-metrics/click-tracking.md) | Ja |
| [Bereitstellung mehrerer Aktivitäten](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md) | Ja |

## Schulungsvideo: Verwendung von VEC für SPAs in Adobe Target

>[!VIDEO](https://video.tv.adobe.com/v/34777?captions=ger)

Weitere Informationen finden Sie unter [Verwenden des Visual Experience Composer für Einzelseiten-Apps (SPA VEC) in Adobe Target](https://helpx.adobe.com/target/kt/using/visual-experience-composer-for-single-page-applications-feature-video-use.html).

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-visual-experience-composer.md}}
