---
keywords: Target-Benutzeroberfläche;Benutzeroberfläche;Benutzeroberfläche;Benutzeroberfläche;häufig gestellte Fragen;FAQ
description: Fragen und Antworten zur aktualisierten [!DNL Target]t-Benutzeroberfläche.
title: Wo finde ich häufig gestellte Fragen zur aktualisierten [!DNL Target]-Benutzeroberfläche?
feature: Overview
hide: true
hidefromtoc: true
role: User, Admin, Developer
level: Intermediate
exl-id: 75db4791-ca51-472d-99dd-583f7a74b222
TQID: 'https://experienceleague.adobe.com/yMMNq7GL-lvpzJL9nw9mPm8QHmp0A0hgDK3spB1Z2r0'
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
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '2010'
ht-degree: 1%
---
# Häufig gestellte Fragen zur Aktualisierung der [!DNL Target]-Benutzeroberfläche

Neu im Jahr 2025: Die neu gestaltete Benutzeroberfläche [!DNL Adobe Target] bietet ein saubereres, intuitiveres Erlebnis für alle Benutzer. In diesen häufig gestellten Fragen werden wichtige Aktualisierungen der [!DNL Target]-Benutzeroberfläche und des **[!UICONTROL Visual Experience Composer]** (VEC) behandelt, einschließlich Navigationsänderungen, Funktionsplatzierungen und der Entfernung des temporären Umschalters für die Benutzeroberfläche. Ob Marketing-Experte, Entwickler oder Administrator - es ist Ihr Leitfaden für einen reibungslosen Übergang und intelligentere Workflows.

## Wurde die Zeitleiste für die Einstellung des Umschalters für die Version der Target-Benutzeroberfläche aktualisiert?

+++Details anzeigen
Das [!DNL Target]-Team bietet eine temporäre Funktion, mit der Sie mithilfe einer Umschalter-Schaltfläche zwischen der aktualisierten [!DNL Target]-Benutzeroberfläche und der Legacy-Version wechseln können. Diese Option ist nur während der letzten Phase des Rollouts der Benutzeroberfläche verfügbar.

![Umschalten zwischen Target-Benutzeroberflächenversionen](/help/main/r-release-notes/assets/toggle.png)

Sobald der Rollout abgeschlossen ist, wird der Umschalter entfernt und alle Benutzer wechseln dauerhaft zur aktualisierten Benutzeroberfläche. [!DNL Adobe] empfiehlt, vorauszuplanen, da diese Funktion bald auslaufen wird.

### Zeitleiste der Einstellung

Aufgrund von kürzlich festgestellten Problemen, die in erster Linie mit komplexen Kundenanpassungen zusammenhängen, hat das [!DNL Target]-Team den Zeitplan für die Einstellung angepasst:

* **17. Juni 2025**: Alle IMS-Organisationen wurden für die aktualisierte [!DNL Target]-Benutzeroberfläche aktiviert, entweder für bestimmte Benutzer oder unternehmensweit, um mit dem Testen des neuen Erlebnisses zu beginnen.

* **30. Juni 2025**: Die [aktualisierte [!DNL Target] Benutzeroberfläche](/help/main/c-intro/understand-the-target-ui.md) wurde zum Standarderlebnis für alle IMS-Organisationen, die den Umschalter für die Benutzeroberflächenversion aktiviert haben.

  * Kunden, die derzeit die veraltete Benutzeroberfläche sehen, sehen jetzt standardmäßig die aktualisierte Benutzeroberfläche bei der Anmeldung.
  * Der Umschalter für die Benutzeroberflächenversion bleibt bis Ende Juli verfügbar, sodass Benutzer bei Bedarf zurückkehren können.

  >[!IMPORTANT]
  >
  > [!DNL Adobe] empfiehlt dringend die Verwendung der aktualisierten [!DNL Target]-Benutzeroberfläche. Wechseln Sie nur dann zurück zur alten Benutzeroberfläche, wenn aufgrund von [Einschränkungen des Umschalt-Verhaltens](#limitations) ein Blocker-Problem auftritt.

* **15. Juli bis 30. Juli 2025**: Der Umschalter für die Benutzeroberflächenversion wird in Phasen dauerhaft deaktiviert. Betroffene IMS-Organisationen können nicht mehr zur alten Benutzeroberfläche zurückkehren.

  * Ausnahmen werden von Fall zu Fall überprüft.
  * Verzögerungen bei der Einstellung des Umschalters werden nur kurz (einige Tage) gewährt, während Blocker-Probleme behoben werden.

Wenden Sie sich bei Fragen oder falls Sie während dieser Umstellung Probleme erwarten, an die [Adobe-Kundenunterstützung](/help/main/cmp-resources-and-contact-information.md#/help/main/cmp-resources-and-contact-information.md).

### Einschränkungen des Umschalt-Verhaltens der Benutzeroberfläche {#limitations}

Die folgenden Informationen beschreiben die Einschränkungen, die Sie bei der Verwendung des Umschalters Version beachten sollten:

* **Sichtbarkeit neuer Aktivitäten**: In der aktualisierten Benutzeroberfläche erstellte Aktivitäten sind nicht sichtbar, wenn Sie zur alten Benutzeroberfläche zurückkehren.
* **Bestehende Aktivitäten bearbeiten**: Änderungen an bestehenden Aktivitäten (die ursprünglich in der alten Benutzeroberfläche erstellt wurden), während die aktualisierte Benutzeroberfläche verwendet wird, werden auf Ihrer Website veröffentlicht. Diese Aktualisierungen sind jedoch nicht in der alten Benutzeroberfläche sichtbar, wenn Sie zurückwechseln. Dort werden nur die letzten Aktualisierungen angezeigt, die von der alten Benutzeroberfläche vorgenommen wurden.
* **Konsistenz der Aktivitätsdetails**: Die neuesten Änderungen werden unabhängig von der von Ihnen verwendeten Benutzeroberfläche auf Ihrer Live-Website angezeigt. Die veraltete Benutzeroberfläche zeigt jedoch nur die neuesten Änderungen an, die innerhalb dieser Version vorgenommen wurden. Dies kann verwirrend sein, wenn die in der aktualisierten Benutzeroberfläche bearbeiteten Aktivitäten anders aussehen als die in der alten Benutzeroberfläche.

### Weitere Ressourcen zu Informationen über die aktualisierte Benutzeroberfläche

* Häufig gestellte Fragen zur Aktualisierung der [[!DNL Target] Benutzeroberfläche](/help/main/c-intro/updated-ui-faq.md): Diese häufig gestellten Fragen zur neuen [!DNL Target] Benutzeroberfläche und zu **[!UICONTROL Visual Experience Composer]** (VEC), einschließlich Navigationsänderungen, Funktionsspeicherorte und der Einstellung des Umschalters für die temporäre Benutzeroberfläche. Unabhängig davon, ob Sie Marketing-Experte, Entwickler oder Administrator sind, hilft Ihnen diese häufig gestellte Frage dabei, den Übergang reibungslos zu gestalten und die aktualisierte Benutzeroberfläche optimal zu nutzen.
* [[!DNL Target Standard/Premium] 25.2.1 (17. Februar 2025) Versionshinweise](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-2): Bietet eine Zusammenfassung der wichtigsten Änderungen an der Benutzeroberfläche in [!DNL Target] für **[!UICONTROL Aktivitäten]**, **[!UICONTROL Recommendations]** und den **[!UICONTROL Visual Experience Composer]** (VEC).
* [[!DNL Target Standard/Premium] 25.1.1 (9. Januar 2025) Versionshinweise](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-1): Enthält eine Zusammenfassung der wichtigsten Änderungen an der Benutzeroberfläche in [!DNL Target] für die **[!UICONTROL Angebotsbibliothek]**.
* [Die [!DNL Target] Benutzeroberfläche verstehen](/help/main/c-intro/understand-the-target-ui.md): Bietet einen kurzen Überblick, der Ihnen hilft, sich mit [!DNL Target] vertraut zu machen, und Links für detailliertere Informationen und schrittweise Anweisungen.
* [[!UICONTROL Änderungen an Visual Experience Composer]: Mit der Version [!DNL Adobe Target Standard/Premium] 25.2.1 (17. Februar 2015) wird ein aktualisierter **[!UICONTROL Visual Experience Composer]** (VEC) eingeführt. &#x200B;](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md)In diesem Artikel werden die Unterschiede zwischen der alten und der aktualisierten Version des VEC erläutert.
* [[!UICONTROL Optionen für Visual Experience Composer]](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md): In diesem Artikel werden die aktualisierte VEC-Benutzeroberfläche und ihre Optionen erläutert.

+++

## Wo finde ich weitere Informationen zur aktualisierten Benutzeroberfläche von [!DNL Target]?

+++Details
Die folgenden Ressourcen enthalten Informationen, um mehr über die aktualisierte [!DNL Target]-Benutzeroberfläche zu erfahren:

* [[!DNL Target Standard/Premium] 25.1.1 (9. Januar 2025) Versionshinweise](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-1): Enthält eine Zusammenfassung der wichtigsten Änderungen an der Benutzeroberfläche in [!DNL Target] für die **[!UICONTROL Angebotsbibliothek]**.

* [Die [!DNL Target] Benutzeroberfläche verstehen](/help/main/c-intro/understand-the-target-ui.md): Bietet einen kurzen Überblick, der Ihnen hilft, sich mit [!DNL Target] vertraut zu machen, und Links für detailliertere Informationen und schrittweise Anweisungen.

* [[!UICONTROL Änderungen an Visual Experience Composer]: Mit der Version [!DNL Adobe Target Standard/Premium] 25.2.1 (17. Februar 2015) wird ein aktualisierter **[!UICONTROL Visual Experience Composer]** (VEC) eingeführt. &#x200B;](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md)In diesem Artikel werden die Unterschiede zwischen der alten und der aktualisierten Version des VEC erläutert.

* [[!UICONTROL Optionen für Visual Experience Composer]](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md): In diesem Artikel werden die aktualisierte VEC-Benutzeroberfläche und ihre Optionen erläutert.

+++

## Ist die aktualisierte Benutzeroberfläche für alle aktuellen [!DNL Target] Kunden verfügbar, [!UICONTROL Standard] und [!UICONTROL Premium]?

+++Details
Die aktualisierte Benutzeroberfläche ist für alle [!DNL Target] Kunden verfügbar, **[!UICONTROL Standard]** und **[!UICONTROL Premium]**. Es ist keine aktualisierte Lizenz oder SKU erforderlich.

Weitere Informationen zum Rollout und zur Einstellung des Umschalters für die temporäre Benutzeroberfläche finden Sie unter [Zeitkritische Updates, die Sie kennen sollten](/help/main/r-release-notes/release-notes.md#time-sensitive).

+++

## Wird die aktuelle Liste der Fehler behoben, bevor die alte Benutzeroberfläche veraltet ist?

+++Details
Das [!DNL Target]-Team befasst sich aktiv mit Problemen im Zusammenhang mit dem Rollout der neuen Benutzeroberfläche. Aktualisierungen und laufende Verbesserungen werden in den Versionshinweisen beschrieben.

Weitere Informationen zum Rollout und zur Einstellung des Umschalters für die temporäre Benutzeroberfläche finden Sie unter [Zeitkritische Updates, die Sie kennen sollten](/help/main/r-release-notes/release-notes.md#time-sensitive).

+++

## Können Kundinnen und Kunden den Umschalter für die Benutzeroberflächenversion beantragen, damit sie für ihre Konten verbleiben, wenn sie es vorziehen, bei der alten Benutzeroberfläche zu bleiben?

+++Details
Der Umschalter für die Benutzeroberflächenversion ist eine temporäre Funktion, mit der Sie mithilfe einer Umschalter-Schaltfläche zwischen der aktualisierten [!DNL Target]-Benutzeroberfläche und der Legacy-Version wechseln können. Diese Option ist nur während der letzten Phase des Rollouts der Benutzeroberfläche verfügbar. Sobald der Rollout abgeschlossen ist, wird der Umschalter entfernt und alle Benutzer wechseln dauerhaft zur aktualisierten Benutzeroberfläche.

Die Verwendung des Umschalters für die Benutzeroberflächenversion weist mehrere Einschränkungen auf, darunter die Sichtbarkeit neuer Aktivitäten, die Bearbeitung vorhandener Aktivitäten und die Konsistenz der Aktivitätsdetails.

Weitere Informationen finden Sie unter [Zeitkritische Updates, die Sie kennen sollten](/help/main/r-release-notes/release-notes.md#time-sensitive).

+++

## Kann [!DNL Adobe] die Migration zur aktualisierten Benutzeroberfläche verzögern, bis der vollständige Rollout abgeschlossen ist?

+++Details
[!DNL Target] bietet keine Option zum Verzögern oder Anpassen des Zeitpunkts der Benutzeroberflächenmigrationen. Die Umstellung von Kunden erfolgt in Phasen, und der Rollout-Zeitplan wird von [!DNL Adobe] verwaltet. Die neuesten Aktualisierungen finden Sie in den Versionshinweisen.

Die Verwendung des Umschalters für die Benutzeroberflächenversion weist mehrere Einschränkungen auf, darunter die Sichtbarkeit neuer Aktivitäten, die Bearbeitung vorhandener Aktivitäten und die Konsistenz der Aktivitätsdetails.

Weitere Informationen finden Sie unter [Zeitkritische Updates, die Sie kennen sollten](/help/main/r-release-notes/release-notes.md#time-sensitive).

+++

## Wie handhabt der aktualisierte VEC die Optionen zum Neuanordnen, Ändern der Größe, Verschieben, Ausblenden und Entfernen und wie unterscheiden sich diese Optionen vom alten VEC? {#options}

+++Details
**[!UICONTROL Neu anordnen]**: Im alten VEC wurde für die Option „Neu anordnen“ eine Überlagerung verwendet, damit Benutzende ein Element innerhalb seiner gleichrangigen Gruppe neu positionieren können. Die Bewegung beschränkte sich auf die Änderung der Reihenfolge der gleichrangigen Elemente.

In dem aktualisierten VEC wird diese Funktionalität durch Vorwärts- und Rückwärtsaktionen optimiert. Mit diesen Steuerelementen wird die Position eines Elements im Layout - sowohl horizontal als auch vertikal - angepasst, indem es in der Stapelreihenfolge vorwärts oder rückwärts verschoben wird.

**Größe ändern**: Die Funktion **[!UICONTROL Größe ändern]** befindet sich im Bedienfeld **[!UICONTROL Eigenschaften]** unter dem Abschnitt **[!UICONTROL Größe]**. Benutzer können die Breite und Höhe eines Elements direkt anpassen. Zu den erweiterten Einstellungen gehören:

* Steuerelemente für minimale/maximale Breite und Höhe
* Einstellungen für das Überlaufverhalten.
* Optionen zur Objektanpassung für Medienelemente

Diese Werkzeuge bieten eine präzise Steuerung der Elementabmessungen und des Layoutverhaltens.

**Verschieben**: Die Option **[!UICONTROL Verschieben]** befindet sich im Bedienfeld **[!UICONTROL Eigenschaften]** im Abschnitt **[!UICONTROL Position]**. Diese Option ermöglicht Benutzern Folgendes:

* Legen Sie die Position des Elements fest (z. B. absolut, relativ, fest)
* Definieren des z-Index für die Schicht
* Positionierungstyp wählen

Die aktualisierte Leiste **[!UICONTROL Eigenschaften]** unterstützt auch benutzerdefinierte Inline-Stile und bietet Flexibilität, wenn die Voreinstellungsoptionen nicht den Layout-Anforderungen entsprechen.

**[!UICONTROL Ausblenden]**: Die Funktion **[!UICONTROL Ausblenden]** befindet sich im Bedienfeld **[!UICONTROL Eigenschaften]**. Klicken Sie nach der Auswahl eines Elements auf **[!UICONTROL Element ausblenden]**, um es aus der Ansicht zu entfernen, ohne es zu löschen. Dies ist nützlich für die Verwaltung der Sichtbarkeit während des Designs oder der Vorschau.

**[!UICONTROL Entfernen]**: Die Funktion **[!UICONTROL Entfernen]** ist über das Bedienfeld **[!UICONTROL Eigenschaften]** zugänglich. Klicken Sie nach der Auswahl eines Elements auf Element entfernen , um es von der Seite zu löschen. Durch diese Aktion wird das Element dauerhaft aus dem Layout entfernt.

+++

## Kann ich die Leisten [!UICONTROL Komponenten], [!UICONTROL Änderungen] und [!UICONTROL Eigenschaften] reduzieren, damit ich das Bedienfeld [!UICONTROL Design] vergrößern kann? {#collapse}

+++Details

Ja, Sie können diese Leisten reduzieren, damit Sie die Arbeitsfläche **[!UICONTROL Design]** erweitern können, um die Bearbeitung zu vereinfachen. So geht’s:

>[!NOTE]
>
>Das Symbol **[!UICONTROL Komponenten anzeigen]** ( ![Symbol „Komponenten anzeigen“](/help/main/assets/icons/Add.svg) ) und das Symbol **[!UICONTROL Änderungen anzeigen]** ( ![Leiste „Änderungen anzeigen“](/help/main/assets/icons/History.svg) ) dienen als Umschalter zum Anzeigen der entsprechenden Optionen.

**Leiste [!UICONTROL Komponenten] reduzieren**

Um die **[!UICONTROL Komponenten]**-Leiste zu reduzieren und die **[!UICONTROL Design]**-Arbeitsfläche zu vergrößern, während die **[!UICONTROL Komponenten]**-Leiste geöffnet ist, klicken Sie auf das Symbol ( ![Komponenten anzeigen](/help/main/assets/icons/Add.svg)).

**Leiste [!UICONTROL Änderungen] ausblenden**

Um die **[!UICONTROL Änderungsleiste]** zu reduzieren und die **[!UICONTROL Design]**-Arbeitsfläche zu vergrößern, während die **[!UICONTROL Änderungsleiste]** geöffnet ist, klicken Sie auf das Symbol **[!UICONTROL Änderungen anzeigen]** ( ![Änderungsleiste anzeigen](/help/main/assets/icons/History.svg) ).

**Leiste [!UICONTROL Eigenschaften] reduzieren**

Um die **[!UICONTROL Eigenschaften]**-Leiste zu reduzieren und die **[!UICONTROL Design]**-Arbeitsfläche zu vergrößern, klicken Sie auf das **[!UICONTROL Symbol zum Anzeigen/Ausblenden von Eigenschaften]** ( ![Eigenschaften-Symbol](/help/main/assets/icons/Propertie.svg) ) rechts neben der Leiste, um die **[!UICONTROL Eigenschaften]**-Leiste zu reduzieren oder anzuzeigen.

+++

## Sind die Status [!UICONTROL Als Entwurf speichern] und [!UICONTROL Synchronisieren] weiterhin verfügbar?

+++Details
Mit den neuesten Aktualisierungen der Benutzeroberfläche sind die Status **[!UICONTROL Als Entwurf speichern]** und **[!UICONTROL Synchronisieren]** nicht mehr verfügbar. Weitere Informationen finden Sie unter Status unter [Filter auf die Aktivitätenliste anwenden](/help/main/c-activities/activities.md#filters).

+++

## Wie kann ich feststellen, ob eine Aktivität in der veralteten oder der aktualisierten Benutzeroberfläche erstellt oder bearbeitet wurde?

+++Details
Aktivitäten, die in der aktualisierten Benutzeroberfläche erstellt oder bearbeitet wurden, folgen demselben angeleiteten dreistufigen Workflow und können benutzeroberflächenspezifische Metadaten oder Formatierungen enthalten, die in den veralteten erstellten Aktivitäten nicht vorhanden sind. Obwohl es kein sichtbares Tag oder keine Kennzeichnung in der Benutzeroberfläche gibt, können Unterschiede hinsichtlich Layout, Struktur oder verfügbaren Optionen (wie erweiterte Targeting- oder Vorschau-Funktionen) darauf hinweisen, welche Benutzeroberfläche verwendet wurde. Um eine detaillierte Identifizierung zu erhalten, überprüfen Sie den Änderungsverlauf der Aktivität oder konsultieren Sie die Implementierungsprotokolle.

+++

## Was sind die Unterschiede zwischen der Erstellung von Angeboten in der veralteten und der aktualisierten Benutzeroberfläche? Sind zusätzliche Attribute erforderlich?

+++Details
Die Benutzeroberfläche der **[!UICONTROL Angebotsbibliothek]** erfordert konsistente Attributdefinitionen für alle Angebote. Beim Erstellen eines (Ad-hoc-) Angebots, das nur für Aktivitäten bestimmt ist, müssen Benutzende auch einen Angebotsnamen angeben. Diese Informationen werden im **[!UICONTROL formularbasierten Experience Composer]** angezeigt, wodurch Angebote leichter identifiziert werden können, ohne den Code oder Inhalt zu überprüfen.

+++

## Was ist mit den Angebotsvorschau-Links in der aktualisierten Benutzeroberfläche passiert?

+++Details
**[!UICONTROL Vorschaulinks für Experience Fragment]** sind im Popup **[!UICONTROL Quick Info]** verfügbar, das beim Klicken auf das Informationssymbol ( ![Info-Symbol](/help/main/assets/icons/InfoOutline.svg) ) angezeigt wird, das dem ausgewählten Fragment entspricht.

+++

## Ich muss den [!UICONTROL Enhanced Experience Composer] deaktivieren, wenn ich vorhandene Aktivitäten mit der aktualisierten Benutzeroberfläche bearbeiten möchte. Hat [!DNL Adobe] ein ähnliches Verhalten bei anderen Kunden beobachtet?

+++Details
Ja. Bei Verwendung von [!DNL Adobe Experience Cloud] [!DNL Visual Editing Helper extension] müssen Sie möglicherweise den **[!UICONTROL Enhanced Experience Composer]** (EEC) deaktivieren.

Weitere Informationen finden Sie unter [Visual Editing Helper-Erweiterung](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md).

+++

## Können Sie mir die Details der neuen IP-Adressen für die Zulassungsauflistung nennen?

+++Details
Weitere Informationen zu IP-Adressen, die Sie bearbeiten können, finden Sie in den folgenden Artikeln:

* **Enhanced Experience Composer (EEC)**: Siehe [Der EEC lädt keine interne QA-URL, auf die über eine öffentliche IP nicht zugegriffen werden kann](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshooting-issues-related-to-the-enhanced-experience-composer-eec.md#eec-ip-addresses)
* **[!UICONTROL Recommendations]**: Siehe [IP-Adressen, die von Recommendations-Feed-verarbeitenden Servern verwendet werden](/help/main/c-recommendations/c-recommendations-faq/ip-addresses-marketing-cloud.md).

+++

## Wird die Umgebung auf der neuen Recommendations -Benutzeroberfläche standardmäßig auf Staging zurückgesetzt?

+++Details
Umgebungen verwenden jetzt standardmäßig die letzte vom Kunden verwendete Umgebung. Um die Umgebungen zu wechseln, verwenden Sie die Auswahl **[!UICONTROL Umgebung]** in der oberen rechten Ecke der Benutzeroberfläche **[!UICONTROL Katalogsuche]**.

![Umgebungs-Switch](/help/main/c-intro/assets/environmnent.png)

+++

## Wie komplex ist die Verbindung von [!DNL Adobe Analytics] oder [!DNL Customer Journey Analytics] mit [!DNL Target]?

+++Details
Die Integration von [!DNL Adobe Analytics] (AA) oder [!DNL Customer Journey Analytics] (CJA) mit [!DNL Target] kann je nach Ihrer aktuellen Einrichtung zwischen moderatem und erweitertem Aufwand variieren. Wenn Sie [!DNL Adobe Experience Platform] verwenden und [!DNL Platform Web SDK] implementiert haben, ist die Integration rationeller. Ältere Implementierungen, die at.js oder AppMeasurement verwenden, erfordern jedoch möglicherweise eine zusätzliche Konfiguration, darunter:

* Aktivieren der Integration von [Analytics for Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md)
* [[!DNL Target] Berichte in  [!DNL Adobe Customer Journey Analytics]](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md) integrieren.
* Zuordnen von Report Suites und Datenansichten
* Sicherstellung einer konsistenten Identitätsauflösung (ECID)
* Validieren der Datenerfassungs- und Attributionseinstellungen

+++

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-updated-ui-faq.md}}
