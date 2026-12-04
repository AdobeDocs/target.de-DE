---
keywords: Visual Experience Composer-Optionen;Experience Composer-Optionen;Erlebnisoptionen;Text bearbeiten;HTML bearbeiten;Text/HTML bearbeiten;Hintergrundfarbe bearbeiten;Hintergrundfarbe;Element einfügen;Link bearbeiten;Visual Experience Composer-Link;CSS-Klasse bearbeiten;CSS-Klasse;CSS-Klasse;Angebot wechseln;Angebot vertauschen;Bild vertauschen;Bild vertauschen;Element entfernen;Element entfernen;Element ausblenden;Element neu anordnen;Element verschieben;Elementgröße ändern;Element vergrößern;Auswahl erweitern;zu diesem Link navigieren;Link navigieren;navigieren;Link navigieren;Link navigieren;Link;Rückgängig;Wiederholen;Wiederholen;benutzerspezifische Ereignisse;Ereignisse;Web-Komponenten;Angebot Entscheidung;Offer Decisioning
description: Erkunden Sie die in [!DNL Adobe Target] [!UICONTROL Visual Experience Composer] (VEC) verfügbaren Optionen.
title: Visual Experience Composer-Optionen
feature: Visual Experience Composer (VEC)
role: User
level: Intermediate
exl-id: 50993d6c-5025-488a-8b33-9ed7c142de6e
TQID: 'https://experienceleague.adobe.com/pC9GSE2Uf3f-WCG72O6gUxVwgYY18y6frQ0VCk-jvpA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '2045'
ht-degree: 3%
---
# [!UICONTROL Optionen von Visual Experience Composer] {#vec-options}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie mehr über die Optionen des aktualisierten [!DNL Adobe Target] **[!UICONTROL Visual Experience Composer]** (VEC): die Leisten, die **[!UICONTROL Arbeitsfläche für Design]**, die Bearbeitungsoptionen für Bilder, Text und HTML und den DOM-Pfad.

>[!ENDSHADEBOX]

Der aktualisierte **[!UICONTROL Visual Experience Composer]** (VEC) wurde mit der Version [!DNL Adobe Target Standard/Premium] 25.2.1 eingeführt. Auf dieser Seite werden die Benutzeroberfläche und die Optionen beschrieben, die sie bietet.

>[!TIP]
>
>Informationen dazu, wie sich der aktualisierte VEC vom alten VEC unterscheidet, finden Sie unter [Änderungen an Visual Experience Composer](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md).

>[!IMPORTANT]
>
>Der aktualisierte **[!UICONTROL Visual Experience Composer]** erfordert die Erweiterung [!DNL Adobe Experience Cloud] [[!UICONTROL Visual Editing Helper]](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md), die auf [!DNL Chrome Web Store] verfügbar ist.

VEC wird geöffnet, wenn eine Aktivität erstellt oder bearbeitet wird.

![Visual Experience Composer (VEC)](/help/main/c-experiences/c-visual-experience-composer/assets/new-vec.png)

## Übersicht über die VEC-Benutzeroberfläche

In den folgenden Abschnitten werden die Optionen des aktualisierten VEC für eine **[!UICONTROL A/B-Test]**-Aktivität beschrieben. Die verfügbaren Optionen variieren je nach Aktivitätstyp.

### [!UICONTROL Erlebnis]-Leiste

Die Leiste **[!UICONTROL Erlebnisse]** auf der linken Seite des VEC verwaltet die Erlebnisse der Aktivität: Sie zeigt sie an, erstellt sie, benennt sie um und entfernt sie.

![Leiste „Erlebnisse“](/help/main/c-experiences/c-visual-experience-composer/assets/experiences-panel.png)

Die folgenden Optionen sind in der Leiste **[!UICONTROL Erlebnisse]** verfügbar:

* **Erlebnis anzeigen**: Klicken Sie auf das Erlebnis, um es auf der Arbeitsfläche **[!UICONTROL Design]** anzuzeigen.
* **Erlebnis hinzufügen**: Klicken Sie auf das Symbol **[!UICONTROL Hinzufügen]** (![Symbol hinzufügen](/help/main/assets/icons/Add.svg) ), um ein Erlebnis zu erstellen, und konfigurieren Sie es dann nach Bedarf.
* **Erlebnis umbenennen**: Klicken Sie auf das Symbol **[!UICONTROL Umbenennen]** (![Symbol zum Umbenennen](/help/main/assets/icons/Rename.svg) ), um das Dialogfeld **[!UICONTROL Erlebnis umbenennen]** anzuzeigen. Geben Sie den neuen Namen an und klicken Sie dann auf **[!UICONTROL Speichern]**.
* **Erlebnis duplizieren, löschen oder umleiten**: Klicken Sie auf das Symbol **[!UICONTROL Weitere Aktionen]** (![Symbol für weitere Aktionen](/help/main/assets/icons/MoreSmall.svg) ) und wählen Sie dann **[!UICONTROL Duplizieren]**, **[!UICONTROL Löschen]** oder **[!UICONTROL Umleiten zur URL]**.

### Aktivitätseinstellungen/-konfiguration {#settings}

Klicken Sie auf das Symbol **[!UICONTROL Konfigurieren]** ( ![Symbol konfigurieren](/help/main/assets/icons/Setting.svg) ) oben auf der Arbeitsfläche **[!UICONTROL Design]**, um das Menü mit den Eigenschaften der Aktivität anzuzeigen.

![Optionen für Aktivitätskonfigurationen](/help/main/c-experiences/c-visual-experience-composer/assets/configure-options.png)

Die folgenden Optionen sind verfügbar:

* **[!UICONTROL Eigenschaften]**: Weisen Sie der Aktivität Eigenschaften zu oder entfernen Sie Eigenschaften daraus. **[!UICONTROL Eigenschaften]** ist eine [[!DNL Target Premium]](/help/main/c-intro/intro.md#premium)-Funktion. Weitere Informationen finden Sie unter [Enterprise-Benutzerberechtigungen](/help/main/administrating-target/c-user-management/property-channel/property-channel.md).
* **[!UICONTROL Seitenbereitstellung]**: Bietet dasselbe Erlebnis auf ähnlichen Seiten der Site. Diese Option eignet sich für Seiten mit einer Vorlage oder ähnlichen Elementen zum Testen von Varianten in ähnlich strukturierten Seitenelementen oder für eine gesamte Domain. Weitere Informationen finden Sie unter [Gleiches Erlebnis auf ähnlichen Seiten](/help/main/c-experiences/c-visual-experience-composer/temtest.md).
* **[!UICONTROL Site-Voreinstellungen]**: Konfigurieren Sie die Site-Voreinstellungen, um anzugeben, wie [!DNL Target] CSS-Selektoren generiert. Weitere Informationen finden Sie unter _CSS-Selektoren_ in [Konfigurieren des [!UICONTROL Visual Experience Composer]](/help/main/administrating-target/visual-experience-composer-set-up.md).
* **Zusätzliche Seiten hinzufügen**: Fügen Sie Seiten zur Aktivität hinzu, um eine mehrseitige Aktivität zu erstellen, eine Geschichte, die auf mehreren Seiten erzählt wird, mit einem für jede Seite spezifischen Design. Weitere Informationen finden Sie unter [Mehrseitige Aktivität](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md).
* **Einzelne Zielgruppe**: Verwenden Sie eine einzelne Zielgruppe für die Aktivität.
* **Mehrere Zielgruppen**: Weisen Sie der Aktivität mehrere Zielgruppen zu. Klicken Sie auf das Symbol „Zielgruppen hinzufügen“ ( ![Symbol hinzufügen](/help/main/assets/icons/Add.svg) ) und wählen Sie eine oder mehrere Zielgruppen aus der Liste aus. Zielgruppen können auch [kombiniert](/help/main/c-target/combining-multiple-audiences.md) oder [erstellt](/help/main/c-target/c-audiences/create-audience.md) im Dialogfeld **[!UICONTROL Zielgruppen hinzufügen]** werden.

### [!UICONTROL Design]/[!UICONTROL Durchsuchen]-Modi

Verwenden Sie die Umschalter **[!UICONTROL Design]**/**[!UICONTROL Durchsuchen]** oben auf der Arbeitsfläche **[!UICONTROL Design]**, um zwischen dem Design-Modus und dem Durchsuchen-Modus zu wechseln.

![Umschalter zum Entwerfen und Durchsuchen](/help/main/c-experiences/c-visual-experience-composer/assets/design-browse-mode.png)

**[!UICONTROL Im Durchsuchen]**-Modus wird die Site navigiert, um die Ansicht oder Seite auszuwählen, die aktualisiert werden soll. Der Modus **[!UICONTROL Design]** fügt die Änderungen hinzu oder bearbeitet sie.

### [!UICONTROL Rückgängig]/[!UICONTROL Wiederholen]

Klicken Sie auf das Symbol **[!UICONTROL Rückgängig]** ( ![Symbol zum Rückgängigmachen](/help/main/assets/icons/Undo.svg) ), um Änderungen rückgängig zu machen.

![Symbol „Rückgängig“ in VEC](/help/main/c-experiences/c-visual-experience-composer/assets/undo.png)

Um eine Aktion wiederherzustellen, erweitern Sie die Schaltflächengruppe **[!UICONTROL Rückgängig]**/**[!UICONTROL Wiederholen]** und wählen Sie **[!UICONTROL Wiederholen]**.

### [!UICONTROL Komponenten]-Leiste {#components}

Die Leiste **[!UICONTROL Komponenten]** fügt Komponenten in die Web-Seite ein. Die eingefügten Komponenten können nach Bedarf bearbeitet werden.

![Komponentenleiste](/help/main/c-experiences/c-visual-experience-composer/assets/components-panel.png)

>[!NOTE]
>
>Wenn die Leiste **[!UICONTROL Änderungen]** in diesem Bereich anstelle der Leiste **[!UICONTROL Komponenten]** angezeigt wird, klicken Sie auf das Symbol **[!UICONTROL Komponenten anzeigen]** (![Symbol „Komponenten anzeigen“](/help/main/assets/icons/Add.svg) ). Das Symbol **[!UICONTROL Komponenten anzeigen]** und das Symbol **[!UICONTROL Änderungen anzeigen]** ( ![Leiste „Änderungen anzeigen“](/help/main/assets/icons/History.svg) ) dienen als Umschalter zum Anzeigen der entsprechenden Optionen.
>
>Um die **[!UICONTROL Komponenten]**-Leiste zu reduzieren und die **[!UICONTROL Design]**-Arbeitsfläche zu vergrößern, klicken Sie auf das **[!UICONTROL Symbol „Komponenten anzeigen“]** ( ![Symbol „Komponenten anzeigen“](/help/main/assets/icons/Add.svg) ), während die Leiste geöffnet ist.

So fügen Sie einem Erlebnis eine neue Komponente hinzu:

1. Klicken Sie auf die hinzuzufügende Komponente, um sie zu markieren.

   Die verfügbaren Komponenten werden in logischen Containern gruppiert:

   * **[!UICONTROL Standard]**
     * **[!UICONTROL Trennlinie]**
     * **[!UICONTROL HTML]**
     * **[!UICONTROL Bild]**
   * **[!UICONTROL Text]**
     * **[!UICONTROL Überschrift]**
     * **[!UICONTROL Absatz]**
     * **[!UICONTROL Link]**
   * **[!UICONTROL Dynamisch]**
     * [[!UICONTROL Empfehlung]](/help/main/c-recommendations/recommendations-as-an-offer.md)
     * [[!UICONTROL Experience Fragment]](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md)
     * [[!UICONTROL HTML-Angebot]](/help/main/c-experiences/c-manage-content/manage-content.md)

1. Ziehen Sie die Komponente auf ein vorhandenes Seitenelement in der Arbeitsfläche **[!UICONTROL Design]**.
1. Ersetzen Sie das ausgewählte Element oder fügen Sie die Komponente vor oder nach dem Element ein.

### [!UICONTROL Änderungen] Leiste

Um die Leiste **[!UICONTROL Änderungen]** zu öffnen, klicken Sie auf das Symbol **[!UICONTROL Änderungen anzeigen]** ( ![Leiste „Änderungen anzeigen“](/help/main/assets/icons/History.svg) ) in der Leiste **[!UICONTROL Komponenten]**.

![Leiste „Änderungen“](/help/main/c-experiences/c-visual-experience-composer/assets/modifications-panel.png)

>[!NOTE]
>
>Das Symbol **[!UICONTROL Komponenten anzeigen]** ( ![Symbol „Komponenten anzeigen“](/help/main/assets/icons/Add.svg) ) und das Symbol **[!UICONTROL Änderungen anzeigen]** ( ![Leiste „Änderungen anzeigen“](/help/main/assets/icons/History.svg) ) dienen als Umschalter zum Anzeigen der entsprechenden Optionen.
>
>Um die **[!UICONTROL Änderungsleiste]** zu reduzieren und die **[!UICONTROL Design]**-Arbeitsfläche zu vergrößern, klicken Sie auf das Symbol **[!UICONTROL Änderungen anzeigen]**, während die Leiste geöffnet ist.

Die Leiste **[!UICONTROL Änderungen]** zeigt alle Änderungen an, die im **[!UICONTROL Visual Experience Composer]** (VEC) an der Seite vorgenommen wurden, und ermöglicht zusätzliche Änderungen, z. B. CSS-Auswahl, Mbox und benutzerspezifischen Code.

Klicken Sie auf das Symbol **[!UICONTROL Weitere Optionen]** ( ![Symbol für weitere Aktionen](/help/main/assets/icons/MoreSmall.svg) ) in der Kopfzeile der Leiste, um eine Änderung hinzuzufügen, alle Änderungen zu löschen oder alle ungültigen Änderungen zu löschen. Klicken Sie auf **[!UICONTROL Auswählen]**, um Massenvorgänge durchzuführen: **[!UICONTROL Auf alle Seiten anwenden]** oder **[!UICONTROL Löschen]**.

Klicken Sie auf das Symbol **[!UICONTROL Weitere Optionen]** ( ![Symbol für weitere Aktionen](/help/main/assets/icons/MoreSmall.svg) ) neben einer Änderung, um die zugehörigen Informationen anzuzeigen, zu löschen oder auf weitere Ansichten anzuwenden.

### [!UICONTROL Arbeitsfläche entwerfen]

Die **[!UICONTROL Arbeitsfläche „Design]**&quot; ermöglicht die Auswahl von Viewports, einschließlich Bildschirmanpassung, **[!UICONTROL Desktop]**, **[!UICONTROL Tablet]**, **[!UICONTROL Mobiles Querformat]** und **[!UICONTROL Mobiles Hochformat]**. Standardmäßig passt die Arbeitsfläche die Seite zusammen mit den im Abschnitt [Administration](/help/main/administrating-target/visual-experience-composer-set-up.md) definierten Darstellungsfeldern an den Bildschirm an.

![Viewport-Optionen](/help/main/c-experiences/c-visual-experience-composer/assets/viewports.png)

Klicken Sie auf die Zoom-Symbole, um hineinzuzoomen ( ![Zoom-Symbol](/help/main/assets/icons/ZoomIn.svg) ) oder herauszuzoomen ( ![Zoom-Symbol](/help/main/assets/icons/ZoomOut.svg) ).

Wenn Sie auf ein Seitenelement auf der Arbeitsfläche **[!UICONTROL Design]** klicken, wird ein Menü mit den für diesen Elementtyp verfügbaren Optionen geöffnet und unten auf der Seite ein DOM-Pfad angezeigt, über den Sie durch die Seitenstruktur navigieren können.

Der VEC gruppiert seine Aktionen in Menüoptionen, um die Arbeit zu beschleunigen:

![VEC-Optionen-Menü](/help/main/c-experiences/c-visual-experience-composer/assets/vec-options.png)

>[!NOTE]
>
>Die verfügbaren Optionen hängen vom Aktivitätstyp und dem Element ab, das erstellt oder bearbeitet wird. Weitere Informationen zum Bearbeiten von Bildern und Angeboten in einer **[!UICONTROL A/B-Test]**-Aktivität finden Sie unter [Elemente mit der [!UICONTROL Design]-Arbeitsfläche bearbeiten](#design).

### [!UICONTROL Eigenschaften]-Leiste

Die Leiste **[!UICONTROL Eigenschaften]** bearbeitet die Eigenschaften des ausgewählten Elements, unabhängig davon, ob es sich um ein HTML-Element oder ein [!DNL Target]-spezifisches Objekt handelt, z. B. eine Empfehlung oder ein Angebot.

![Leiste „Eigenschaften“](/help/main/c-experiences/c-visual-experience-composer/assets/properties-panel.png)

Über die Symbole oben in der Leiste kann der HTML-Code bearbeitet bzw. das Element gelöscht, dupliziert oder ausgeblendet werden. Die resultierenden Änderungen werden in der Leiste **[!UICONTROL Änderungen]** angezeigt.

Um die Arbeitsfläche **[!UICONTROL Design]** zu vergrößern, reduzieren Sie die Leiste **[!UICONTROL Eigenschaften]** mit dem Symbol **[!UICONTROL Eigenschaften anzeigen/ausblenden]** ( Symbol ![Eigenschaften](/help/main/assets/icons/Propertie.svg) ) rechts neben der Leiste. Klicken Sie erneut auf das Symbol, um die Leiste anzuzeigen.

## Elemente mit der Arbeitsfläche [!UICONTROL Design] bearbeiten {#design}

Zusammen mit den Leisten **[!UICONTROL Komponenten]**, **[!UICONTROL Änderungen]** und **[!UICONTROL Eigenschaften]** stellt die Arbeitsfläche **[!UICONTROL Design]** die Werkzeuge zum Erstellen der Erlebnisse einer Aktivität bereit. In den folgenden Abschnitten wird beschrieben, wie Sie Bilder und Text bearbeiten.

Bilder und Text nutzen in einer **[!UICONTROL A/B-Test]**-Aktivität die folgenden Teile des VEC:

* **[!UICONTROL Komponenten]-Frame**: Fügen Sie die im Abschnitt [[!UICONTROL Komponenten]-Rail](#components) aufgelisteten Elemente ein, indem Sie im Frame auf der linken Seite Komponenten auswählen.
* **Symbole oben im Rahmen**: Bearbeiten Sie die HTML ( ![HTML-Symbol einfügen](/help/main/assets/icons/Code.svg) ), duplizieren Sie das Element ( ![Symbol duplizieren](/help/main/assets/icons/Duplicate.svg) ), löschen Sie es ( ![Symbol löschen](/help/main/assets/icons/Delete.svg) ) oder blenden Sie es aus ( ![Symbol ausblenden](/help/main/assets/icons/VisibilityOff.svg) ). Weitere Informationen zum Bearbeiten von HTML finden Sie unter [HTML bearbeiten](#html).
* **[!UICONTROL Eigenschaften]-Bereich**: Der Bereich auf der rechten Seite konfiguriert weitere Eigenschaften des Elements.

### Bildoptionen

Wenn ein Bild in einer **[!UICONTROL A/B-Test]**-Aktivität ausgewählt wird, sieht der VEC in etwa wie in der folgenden Abbildung aus:

![VEC mit ausgewähltem Bild](/help/main/c-experiences/c-visual-experience-composer/assets/vec-image.png)

Das Menü am oberen Rand des Bildes bietet die folgenden Möglichkeiten:

* Fügen Sie einen Link ein ( ![Link-Symbol einfügen](/help/main/assets/icons/Link.svg) ).
* Bild ändern ( ![Symbol für Bildauswahl](/help/main/assets/icons/Images.svg) ).
* Personalisierung hinzufügen ( ![Personalization-Symbol hinzufügen](/help/main/assets/icons/PersonalizationField.svg) ).
* Löschen Sie das Bild ( ![Löschsymbol](/help/main/assets/icons/Delete.svg) ).

Die Optionen im rechten Rahmen haben folgende Möglichkeiten:

* Bearbeiten Sie die CSS-Klasse.
* Konfigurieren Sie die Eigenschaften des Bildes (Quelle, Titel, Alternativtext).
* Link-URL bearbeiten.
* Konfigurieren Sie die Größe des Bildes (Höhe und Breite). Klicken Sie auf **[!UICONTROL Erweiterte Optionen anzeigen]**, um die Mindest- und Höchstgröße, Breite, Höhe, Überlauf und Objektanpassung zu konfigurieren.
* Konfigurieren Sie die Position des Bildes auf der Seite (absolut, fest, relativ, statisch oder fixierbar).
* Konfigurieren Sie den Abstand des Elements, einschließlich Rand und Abstand.
* Konfigurieren Sie die Effekte des Elements (Deckkraft). Klicken Sie auf **[!UICONTROL Erweiterte Optionen anzeigen]**, um die Sepia-, Graustufen-, Kontrast-, Helligkeits- und Unschärfewerte des Bildes zu konfigurieren. Das Bild kann auch invertiert oder gedreht werden.
* Konfigurieren Sie die Inline-Stile des Bildes.

### Textoptionen

Wenn Text in einer **[!UICONTROL A/B-Test]**-Aktivität ausgewählt wird, sieht der VEC in etwa wie in der folgenden Abbildung aus:

![VEC mit ausgewähltem Text](/help/main/c-experiences/c-visual-experience-composer/assets/vec-text.png)

Klicken Sie auf das Symbol **[!UICONTROL Änderungen anzeigen]** ( ![Symbol „Änderungen anzeigen“](/help/main/assets/icons/History.svg) ), um die Änderungen am Erlebnis anzuzeigen.

Das Menü am oberen Rand des Textelements bietet die folgenden Möglichkeiten:

* Konfigurieren Sie die Eigenschaften des Textes (Überschriftenebene, Absatz, Blockzitat oder Monospace).
* Select : Die Textfarbe ( ![Textfarbsymbol](/help/main/assets/icons/TextColor.svg) ).
* Konfigurieren Sie die Attribute des Textes (fett, kursiv, unterstrichen oder durchgestrichen) ( ![Symbol für Texteigenschaften auswählen](/help/main/assets/icons/Text.svg) ).
* Konfigurieren Sie die Ausrichtung des Textes (links, zentriert, rechts oder Blocksatz) ( ![Symbol für die Textausrichtung](/help/main/assets/icons/TextAlignCenter.svg) ).
* Fügen Sie einen Link ein ( ![Link-Symbol einfügen](/help/main/assets/icons/Link.svg) ).
* Ersetzen Sie den Inhalt durch ein HTML-Angebot, [Experience Fragment](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md) oder [Empfehlung](/help/main/c-recommendations/recommendations-as-an-offer.md).
* Bearbeiten Sie die HTML ( ![Symbol &quot;HTML einfügen“](/help/main/assets/icons/Code.svg) ).
* Personalisierung hinzufügen ( ![Personalization-Symbol hinzufügen](/help/main/assets/icons/PersonalizationField.svg) ).
* Löschen Sie den Text ( ![Löschsymbol](/help/main/assets/icons/Delete.svg) ).

Die Optionen im rechten Rahmen haben folgende Möglichkeiten:

* Bearbeiten Sie die CSS-Klasse.
* Konfigurieren Sie die Hintergrundfarbe und das Bild des Textes.
* Konfigurieren Sie die Typografie des Textes (Überschriftenstil, Schriftgröße, Schriftstärke, Zeilenhöhe, Ausrichtung, Textfarbe und Textstil: fett, kursiv, unterstrichen oder durchgestrichen).
* Konfigurieren von Listen, einschließlich Aufzählungszeichen, nummerierten Listen oder A, B, C.
* Wählen Sie die Rahmenfarbe.
* Konfigurieren Sie die Größe des Textfelds (Höhe und Breite). Klicken Sie auf **[!UICONTROL Erweiterte Optionen anzeigen]**, um die Mindest- und Höchstgröße, Breite, Höhe, Überlauf und Objektanpassung zu konfigurieren.
* Konfigurieren Sie die Position des Textfelds auf der Seite (absolut, fest, relativ, statisch oder fixiert) und legen Sie die Anzahl der Pixel von oben, rechts, unten und links fest.
* Konfigurieren Sie den Abstand des Elements, einschließlich Rand und Abstand.
* Konfigurieren Sie die Effekte des Elements (Deckkraft). Klicken Sie auf **[!UICONTROL Erweiterte Optionen anzeigen]**, um die Werte für Sepia, Graustufen, Kontrast, Helligkeit und Weichzeichnung zu konfigurieren. Der Text kann auch invertiert oder gedreht werden.
* Konfigurieren Sie die Inline-Stile.

## HTML bearbeiten {#html}

Der HTML-Editor verarbeitet sowohl HTML-Code als auch benutzerdefinierte JavaScript, die bearbeitet und eingefügt werden können.

Aktivitäten vom Typ **[!UICONTROL A/B]** und **[!UICONTROL Erlebnis-Targeting]** bieten Rich-Text-Formatierungen für Text und HTML, z. B. die Schriftart, den Schriftstil, die Textausrichtung und andere Standardoptionen. Wenn HTML geändert wird, sind sowohl die Code-Ansicht als auch die Rich-Editing-Ansicht verfügbar.

Die folgenden HTML 5-Tags können verschachtelt sein:

| Tag | Zulässige verschachtelte Tags |
| --- | --- |
| `<a>` | `<h1-h6>`, `<p>`, `<ul>`, `<ol>`, `<menu>`, `<div>`, `<figure>`, `<figcaption>` |
| `<ins>` | `<h1-h6>`, `<p>`, `<ul>`, `<ol>`, `<menu>` |
| `<del>` | `<ul>`, `<ol>`, `<menu>`, `<h1-h6>`, `<p>` |
| `<label>` | `<p>` |

## Navigieren in Elementen mithilfe des DOM-Pfads {#dom-path}

Wenn Sie auf ein Element auf der Seite klicken, wird das Menü VEC-Optionen geöffnet und der entsprechende DOM-Pfad wird unten auf der Seite angezeigt.

![DOM-Pfad](/help/main/c-experiences/c-visual-experience-composer/assets/dom-path-refresh.png)

Wenn der DOM-Pfad nicht angezeigt wird, klicken Sie auf das Symbol **[!UICONTROL DOM anzeigen]** ( ![DOM-Symbol anzeigen](/help/main/assets/icons/LayersBringToFront.svg) ).

Der DOM-Pfad zeigt den Typ, die ID und die Klasse des ausgewählten Elements an. Durch Auf- oder Abwärtsbewegen des Pfads wird das übergeordnete, gleichrangige oder untergeordnete Element ausgewählt, das benötigt wird.

Die DOM-Pfad-Funktion ist auch verfügbar, wenn Sie das [Klick-Tracking](/help/main/c-activities/r-success-metrics/click-tracking.md) einrichten.

## Weitere Informationen zur aktualisierten Benutzeroberfläche

* [[!DNL Target Standard/Premium] 25.2.1 (17. Februar 2025) Versionshinweise](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-2): Eine Zusammenfassung der wichtigsten Änderungen an der Benutzeroberfläche in [!DNL Target] für **[!UICONTROL Aktivitäten]**, **[!UICONTROL Recommendations]** und den **[!UICONTROL Visual Experience Composer]** (VEC).
* [[!DNL Target Standard/Premium] 25.1.1 (9. Januar 2025) Versionshinweise](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-1): Eine Zusammenfassung der wichtigsten Änderungen an der Benutzeroberfläche in [!DNL Target] für die **[!UICONTROL Angebotsbibliothek]**.
* [Die [!DNL Target] Benutzeroberfläche verstehen](/help/main/c-intro/understand-the-target-ui.md): Ein kurzer Überblick, um sich mit [!DNL Target] vertraut zu machen, mit Links zu detaillierteren Informationen und schrittweisen Anweisungen.
* [[!UICONTROL Änderungen in Visual Experience Composer]: Die Unterschiede zwischen den alten und den aktualisierten Versionen des VEC.](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md)
* Häufig gestellte Fragen zur Aktualisierung der [[!DNL Target] Benutzeroberfläche](/help/main/c-intro/updated-ui-faq.md): Antworten auf häufige Fragen zur neuen [!DNL Target] Benutzeroberfläche und zum **[!UICONTROL Visual Experience Composer]** (VEC), einschließlich Navigationsänderungen, Funktionsspeicherorte und der Einstellung des Umschalters für die temporäre Benutzeroberfläche.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-visual-experience-composer-viztarget-options.md}}
