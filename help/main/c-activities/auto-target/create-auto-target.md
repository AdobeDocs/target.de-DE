---
keywords: Automatisches Targeting erstellen;A/B-Test;automatische Targeting-Aktivität;neue A/B-Aktivität;automatisches Targeting;automatisches Targeting für personalisierte Erlebnisse;personalisierte Optimierung
description: Erfahren Sie, wie Sie mit dem [!UICONTROL Visual Experience Composer] (VEC) eine [!UICONTROL automatische Targeting]-A/B-Test -Aktivität erstellen.
title: Wie erstelle ich eine [!UICONTROL automatische Targeting]-Aktivität?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=de#premium newtab=true" tooltip="Hier finden Sie Informationen zum Lieferumfang von Target Premium."
feature: Auto-Target
role: User
level: Intermediate
exl-id: 5521740c-eee2-4ba2-8931-cf56d56a4561
TQID: 'https://experienceleague.adobe.com/qbt-h-4C4uVz6r6xmwKmSeU-RuBdWikmtDQq40dBq9k'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: db15a02f-03cd-46fe-a53e-02064cdeadfa
    internal-label: Auto target
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1168'
ht-degree: 12%
---
# Erstellen einer [!UICONTROL automatischen Targeting]-Aktivität {#create-auto-target-activity}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie im **[!UICONTROL Visual Experience Composer]** (VEC) eine **[!UICONTROL Aktivität vom Typ Automatisches Targeting]** erstellen. Erstellen Sie Ihre Erlebnisse, legen Sie die Zielgruppenbestimmung fest und wählen Sie die Zuordnungsmethode Automatisches Targeting für Traffic aus. Anschließend konfigurieren Sie Ziele und Einstellungen.

>[!ENDSHADEBOX]

Verwenden Sie den **[!UICONTROL Visual Experience Composer]** (VEC) in [!DNL Adobe Target], um Ihre Aktivität vom Typ **[!UICONTROL Automatisches Targeting]** **[!UICONTROL A/B-Test]** direkt auf einer für [!DNL Target] aktivierten Seite zu erstellen und um Teile der Seite in [!DNL Target] zu ändern.

>[!NOTE]
>
>**[!UICONTROL Automatisches Targeting]** ist als Teil der [!DNL Target Premium]-Lösung verfügbar. Diese Funktion ist in [!DNL Target Standard] nicht ohne eine [!DNL Target Premium]-Lizenz verfügbar. Weitere Informationen zu den erweiterten Funktionen dieser Lizenz finden Sie unter [Target Premium](/help/main/c-intro/intro.md).

Die Aktivität folgt dem in VEC angeleiteten dreistufigen Workflow:

1. [Erstellen von Erlebnissen](#build-experiences)
1. [Zielgruppenbestimmung und Traffic-Zuordnung festlegen](#set-targeting)
1. [Ziele und Einstellungen konfigurieren](#configure-goals-and-settings)

## Schritt 1: Erstellen Sie Erlebnisse {#build-experiences}

Erstellen Sie die Aktivität und entwerfen Sie dann die alternativen Erlebnisse, die Sie mit dem Steuerelement testen möchten.

### Erstellen der Aktivität {#create-activity}

Öffnen Sie die Seite, die Sie im **[!UICONTROL Visual Experience Composer]** testen möchten, und benennen Sie die Aktivität.

1. Klicken Sie in der Liste **[!UICONTROL Aktivitäten]** auf **[!UICONTROL Aktivität erstellen]** > **[!UICONTROL A/B-Test]**.

   ![](../assets/create-ab-1.png)

1. Wählen Sie im Dialogfeld **[!UICONTROL A/B-Test-Aktivität erstellen]** Ihren Experience Composer:

   * **[!UICONTROL Visual]**.
   * **[!UICONTROL Form-Based Experience Composer]**, siehe [Form-Based Experience Composer](/help/main/c-experiences/form-experience-composer.md) für weitere Informationen.

   >[!NOTE]
   >
   >Zusätzlich zum VEC und dem **[!UICONTROL formularbasierten Experience Composer]** bietet [!DNL Target] den **[!UICONTROL VEC für Einzelseiten-Apps]**. Weitere Informationen zu den verschiedenen Composern finden Sie unter [Erlebnisse und Angebote](/help/main/c-experiences/experiences.md).
   >
   >Informationen zur Fehlerbehebung bei VEC finden Sie unter [Fehlerbehebung bei Visual Experience Composer](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshoot-composer.md).

1. (Bedingt) Wenn Sie [Target Premium-Kunde](/help/main/c-intro/intro.md#premium) sind, wählen Sie aus der Dropdown-Liste **[!UICONTROL Workspace auswählen]** einen [Arbeitsbereich](/help/main/administrating-target/c-user-management/property-channel/property-channel.md).

1. Geben Sie im Feld **[!UICONTROL Aktivitäts-URL eingeben]** Ihre [Aktivitäts-URL](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-activity-url.md) an.

   Wenn Ihr Konto [mit einer Standard-URL konfiguriert wurde](/help/main/administrating-target/visual-experience-composer-set-up.md), dann wird diese URL standardmäßig angezeigt. Sie können bei Bedarf von der Standardeinstellung zu einer anderen URL wechseln.

1. Klicken Sie auf **[!UICONTROL Erstellen]**. Der **[!UICONTROL Visual Experience Composer]** wird geöffnet und zeigt die Seite an, auf die die URL verweist.

1. Um die Aktivität zu benennen, klicken Sie auf das Symbol **[!UICONTROL Bearbeiten]** (Symbol ![Bearbeiten](/help/main/assets/icons/Edit.svg) ), geben Sie einen beschreibenden Namen für die Aktivität ein und klicken Sie dann auf **[!UICONTROL Speichern]**.

   {{activity-name-rules}}

   ![](../assets/create-ab-2.png)

### Gestalten der Erlebnisse {#design-experiences}

Erstellen Sie neue Erlebnisse, indem Sie die Elemente auf der Seite ändern.

Nachdem Sie eine neue Aktivität erstellt haben, zeigt **[!UICONTROL Visual Experience Composer]** auf der linken Seite zwei Registerkarten an: Erlebnis A und Erlebnis B.

* **Erlebnis A** ist das Kontrollerlebnis. Sie können sie löschen, wenn Sie kein standardmäßiges Site-Erlebnis als Option einbeziehen möchten.
* **Erlebnis B** ist das alternative Erlebnis, das Sie Ihrem Test hinzufügen. Der Fokus liegt auf dieser Registerkarte, die Sie nach Bedarf ändern können.

Um dem Test weitere Erlebnisse hinzuzufügen, klicken Sie auf das Symbol **[!UICONTROL Hinzufügen]** ( ![Symbol hinzufügen](/help/main/assets/icons/Add.svg) ).

![](../assets/create-ab-3.png)

Weitere Informationen zum Hinzufügen und Ändern von Erlebnissen im **[!UICONTROL Visual Experience Composer]** finden Sie unter [Erlebnis hinzufügen](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-add-experience.md#ab-add-experience).

## Schritt 2: Zielgruppenbestimmung und Traffic-Zuordnung festlegen {#set-targeting}

Nach dem Zugriff auf das Menü **[!UICONTROL Zielgruppenbestimmung]** wird das Flussdiagramm geöffnet.

![Targeting-Schritt im A/B-Test](/help/main/c-activities/t-test-ab/t-test-create-ab/assets/ab_flow-new-ui.png)

Das Flussdiagramm führt Sie durch die Zuweisung einer Zielgruppe und ihres Traffic-Prozentsatzes, die Auswahl der Traffic-Zuordnungsmethode und die Angabe der Traffic-Zuordnung für jedes Erlebnis in der Aktivität.

1. (Bedingt) Klicken Sie auf das Steuerelement **[!UICONTROL Alle Besucher]**, um eine andere Zielgruppe für die Aktivität auszuwählen.

   Die Zielgruppe **[!UICONTROL Alle Besucher]** ist als Standard festgelegt. Wenn Sie eine andere Zielgruppe auswählen, wird deren Name im Steuerelement ganz links angezeigt. Beispiel: Sie können Einträge auf 50 % aller Besucher oder 45 % der Zielgruppe aus Kalifornien begrenzen.

   +++ Schritte zur Auswahl einer anderen Audience

   Daraufhin wird der rechte Rahmen angezeigt, über den Sie eine Zielgruppe hinzufügen oder löschen und den Prozentsatz der Besuchenden für die Aktivität zuweisen können.

   1. Um die Audience zu ändern, klicken Sie auf das Symbol **[!UICONTROL Ersetzen]** ( ![Ersetzen-Symbol](/help/main/assets/icons/Retweet.svg) ) im rechten Rahmen.
   1. Wählen Sie im Dialogfeld **[!UICONTROL Audience hinzufügen]** die gewünschte Audience aus[und klicken Sie dann auf **[!UICONTROL Audience zuweisen]**.](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-audience.md)

      Um eine Zielgruppe zu erstellen, die mehrere Zielgruppen kombiniert, klicken Sie auf **[!UICONTROL Zielgruppen kombinieren]**. Weitere Informationen finden Sie unter [Mehrere Zielgruppen kombinieren](/help/main/c-target/combining-multiple-audiences.md).

      Um eine neue Zielgruppe zu erstellen, die sich noch nicht in der **[!UICONTROL Zielgruppenbibliothek]** befindet, klicken Sie auf **[!UICONTROL Zielgruppe erstellen]**. Wählen Sie im Workflow [Zielgruppe erstellen](/help/main/c-target/c-audiences/create-audience.md) eine der folgenden Optionen:

      * **[!UICONTROL Zielgruppenbibliothek]**: Erstellen Sie eine On-Demand-Zielgruppe, die in der **[!UICONTROL Zielgruppenbibliothek]** gespeichert wird und bei anderen Aktivitäten wiederverwendet werden kann.
      * **[!UICONTROL Nur diese Aktivität]**: Erstellen Sie eine [aktivitätsspezifische Zielgruppe](/help/main/c-target/creating-activity-only-audience.md), die nicht in der **[!UICONTROL Zielgruppenbibliothek]** gespeichert ist und nur in der aktuellen Aktivität verwendet werden kann.

   1. Klicken Sie im rechten Frame auf **[!UICONTROL Besucherprozentsatz]** und wählen Sie dann den Prozentsatz der qualifizierten Besucher aus, die Sie in die Aktivität eingeben möchten.

   +++

1. Klicken Sie auf das Steuerelement **[!UICONTROL Traffic-Zuordnung]** und wählen Sie dann im rechten Bereich die gewünschte Traffic-Zuordnungsmethode aus. Klicken Sie in diesem Szenario auf **[!UICONTROL Automatisches Targeting für personalisierte Erlebnisse]**.

   ![Einstellungen für die Traffic-Zuordnungsmethode](/help/main/c-activities/assets/auto-target.png)

   +++ Traffic-Zuordnungsmethoden

   | Methode | Funktion |
   |---|---|
   | **[!UICONTROL Manuell (Standard)]** | Geben Sie den Prozentsatz der Eintritte an, die für jedes Erlebnis angezeigt werden sollen. Sie können den Prozentsatz gleichmäßig auf alle Erlebnisse aufteilen oder für jedes Erlebnis einen höheren oder niedrigeren Prozentsatz festlegen. Die gesamte Anzahl aller Erlebnisse muss 100 % betragen. |
   | **[!UICONTROL Automatische Zuordnung zu bestem Erlebnis]** | Die meisten Aktivitätsteilnehmer werden automatisch zu Erlebnissen mit höherer Leistung weitergeleitet. Einige Besucher werden allen Erlebnissen zugeordnet, um die Erforschung von Erlebnissen beizubehalten und Änderungen an Leistungstrends zu erkennen. Weitere Informationen finden Sie unter [**[!UICONTROL Automatische Zuordnung &#x200B;]**- Überblick](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview). |
   | **[!UICONTROL Automatisches Targeting für personalisierte Erlebnisse]** | [!DNL Target] nutzt fortschrittliche Machine Learning-Algorithmen zur Personalisierung von Inhalten und Förderung von Konversionen, indem mehrere leistungsstarke, von Marketingexperten definierte Erlebnisse identifiziert werden. Anschließend wird Besuchern auf der Grundlage ihrer individuellen Kundenprofile und des bisherigen Verhaltens ähnlicher Besucher das passendste Erlebnis bereitgestellt. Weitere Informationen finden Sie unter [Automatisches Targeting - Übersicht](/help/main/c-activities/auto-target/auto-target-to-optimize.md). |

   +++

1. Klicken Sie im rechten Bereich auf **[!UICONTROL Erlebnisse]** und geben Sie dann für jedes Erlebnis die gewünschte Traffic-Zuordnung an.

1. Wenn Sie mit der Auswahl Ihrer Audience, Erlebnisoptionen und der Traffic-Zuordnung zufrieden sind, klicken Sie auf **[!UICONTROL Weiter]**, um zum dritten Schritt des Drei-Schritte-Workflows überzugehen.

## Schritt 3: Ziele und Einstellungen konfigurieren {#configure-goals-and-settings}

Auf der Seite **[!UICONTROL Ziele und Einstellungen]** geben Sie [!DNL Target] an, wie die Aktivität gemessen werden soll. Die verfügbaren Einstellungen hängen davon ab, ob Sie [!DNL Target] oder [Analytics als Berichtsquelle](/help/main/c-integrating-target-with-mac/a4t/a4t.md) verwenden.

1. Legen Sie [Ziele und Einstellungen](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md) für die Aktivität fest. Überprüfen Sie die Abschnitte der Seite und legen Sie fest, was Sie benötigen.

   | Abschnitt | Was Sie festgelegt haben |
   |---|---|
   | **[!UICONTROL Aktivitätseinstellungen]** | Ein optionales Ziel, die **[!UICONTROL Priorität]** (verwendet, wenn mehrere Aktivitäten einen Standort und eine Zielgruppe gemeinsam haben) und die **[!UICONTROL Dauer]** (Start- und Enddatum). |
   | **[!UICONTROL Berichterstellungseinstellungen]** | Die Berichtsquelle, die Zielmetrik (z. B. eine **[!UICONTROL Konversions]**-Metrik), zusätzliche Metriken, Zielgruppen für das Reporting und die statistische Methodik. |
   | **[!UICONTROL Erweiterte Einstellungen]** | Abhängigkeiten zwischen Erfolgsmetriken, was passiert, wenn ein Besucher die Zielmetrik erreicht, und wie die Anzahl erhöht wird. |
   | **[!UICONTROL Sonstige Metadaten]** | Hinweise zu den Aktivitäten, die für Sie oder andere Team-Mitglieder nützlich sind. |

   >[!NOTE]
   >
   >Wenn Sie [Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T) mit dieser Aktivität verwenden möchten, lesen Sie die wichtigen Informationen unter [A4T-Unterstützung für automatische Zuordnungs- und automatische Targeting-Aktivitäten](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md).

1. Klicken Sie auf **[!UICONTROL Speichern und schließen]** oder **[!UICONTROL Speichern]**.

Nachdem Sie die Aktivität erstellt haben, werden auf der Registerkarte **[!UICONTROL Übersicht]** Informationen zur Aktivität angezeigt, einschließlich eines Diagramms Ihrer Aktivität.

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-auto-target-create-auto-target.md}}
