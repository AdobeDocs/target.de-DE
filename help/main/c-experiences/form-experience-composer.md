---
keywords: Form-Based Experience Composer;Form-Based Composer;Verfeinerungen
description: Erfahren Sie, wie Sie den formularbasierten Experience Composer von Adobe [!DNL Target] für die Erstellung nicht visueller Erlebnisse verwenden. Verwenden Sie diesen Composer, wenn VEC nicht verfügbar oder unpraktisch in der Anwendung ist.
title: Wie verwende ich den formularbasierten Experience Composer?
feature: Form-based Experience Composer
role: User
level: Intermediate
exl-id: d06a271b-f058-4c83-af75-da2a29774967
TQID: 'https://experienceleague.adobe.com/X67IwQIWaOUNZECFjyXCAFsxEr3-FunVIhlRugKsWm8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c3941678-bb9e-4bea-bdba-ce89c7d01eba
    internal-label: Activity tools
subfeature_v2:
  - id: b39680ca-97f2-4fca-8fdd-bea7ed8010de
    internal-label: Form based Experience Composer
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '891'
ht-degree: 4%
---
# Form-Based Experience Composer {#form-experience-composer}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie mit dem [!DNL Adobe Target] **[!UICONTROL formularbasierten Experience Composer]** Erlebnisse und Angebote für eine Aktivität erstellen.

>[!ENDSHADEBOX]

Der **[!UICONTROL formularbasierte Experience Composer]** ist eine nicht visuelle Benutzeroberfläche zum Erstellen der Erlebnisse und Angebote einer Aktivität. Verwenden Sie ihn für **[!UICONTROL A/B-Tests]**, **[!UICONTROL Erlebnis-Targeting]**, **[!UICONTROL Automated Personalization]** und **[!UICONTROL Recommendations]**, wenn der **[!UICONTROL Visual Experience Composer]** (VEC) nicht verfügbar oder nicht praktisch ist, z. B. um Erlebnisse und Angebote in E-Mails, Kiosks und Sprachassistenten bereitzustellen.

Eine **[!UICONTROL Recommendations]**-Aktivität enthält keine Erlebnisse. Wählen Sie stattdessen die Kriterien und das Design aus. Wenn mehrere Kriterien oder Designs ausgewählt sind, generiert [!DNL Target] die Erlebnisse automatisch.

## Composer öffnen

Im Dialogfeld für die Aktivitätserstellung öffnen, um den **[!UICONTROL formularbasierten Experience Composer]** zu öffnen.

1. Klicken Sie auf **[!UICONTROL Aktivität erstellen]** und wählen Sie dann den Aktivitätstyp aus: **[!UICONTROL A/B-Test]**, **[!UICONTROL Erlebnis-Targeting]**, **[!UICONTROL Automated Personalization]** oder **[!UICONTROL Recommendations]**.

1. Wählen Sie im Dialogfeld **[!UICONTROL Aktivität erstellen]** die Option **[!UICONTROL Formular]** aus.

   ![](assets/form_1.png)

1. (Bedingt) Wählen Sie für [!DNL Target Premium] Kunden einen [Arbeitsbereich](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) aus der Dropdown-Liste **[!UICONTROL Workspace auswählen]**.

   Die Option **[!UICONTROL Workspace auswählen]** ist eine [[!DNL Target Premium]](/help/main/c-intro/intro.md#premium)-Funktion und wird möglicherweise nicht mit einer [!DNL Target Standard]-Lizenz angezeigt.

1. Eigenschaft auswählen.

1. Klicken Sie auf **[!UICONTROL Erstellen]**.

   Der Komponist wird geöffnet. Der Bildschirm unterscheidet sich bei einer **[!UICONTROL Recommendations]**-Aktivität, da dieser Aktivitätstyp über keine Erlebnisse verfügt.

## Konfigurieren der Aktivität

Jede Aktivität benötigt einen Namen, mindestens einen Speicherort und die Zielgruppen, die für sie qualifiziert sind.

1. Klicken Sie auf das Symbol **[!UICONTROL Umbenennen]** (Symbol ![Umbenennen](/help/main/assets/icons/MoreSmallListVert.svg) ), klicken Sie auf **[!UICONTROL Umbenennen]**, geben Sie einen Namen für die Aktivität ein und klicken Sie dann auf **[!UICONTROL Speichern]**.

   {{activity-name-rules}}

1. Wählen Sie im Dropdown-Menü **[!UICONTROL Speicherort auswählen]** einen Speicherort aus der Liste der verfügbaren Speicherorte aus.

   Ein Speicherort, der nicht aufgeführt ist, kann ebenfalls eingegeben werden, z. B. wenn die Mbox noch nicht auf einer Seite erstellt oder angezeigt wurde. Geben Sie den Ortsnamen sorgfältig ein: Wenn sich die Schreibweise oder Groß-/Kleinschreibung vom Mbox-Aufruf unterscheidet, liefert die Aktivität keinen Treffer. Ein manuell eingegebener Speicherort wird in der Liste der Speicherorte dieser Aktivität gespeichert, sodass er erneut aus der Dropdownliste **[!UICONTROL Speicherort auswählen]** ausgewählt werden kann.

   >[!NOTE]
   >
   >Ein manuell eingegebener Speicherort wird nur im Kontext der Aktivität gespeichert. Sie wird erstellt, wenn ein Aufruf zur Inhaltsbereitstellung erfolgt. Danach wird sie in anderen Aktivitäten, in Zielgruppen und in anderen Dropdown-Listen mit Speicherorten verfügbar.

   ![](assets/form_2.png)

1. Klicken Sie auf **[!UICONTROL Zielgruppenverfeinerungen hinzufügen]**, wählen Sie eine oder mehrere [Zielgruppen](/help/main/c-target/target.md#concept_A782F8481A5041EBA75103CB26376522) aus und klicken Sie dann auf **[!UICONTROL Fertig]**.

   Im **[!UICONTROL formularbasierten Experience Composer]** wurden Verfeinerungen durch die vollständige Funktionalität der Zielgruppe ersetzt. Verfeinerungen vorhandener Aktivitäten wurden auf [Audiences, die nur Aktivitäten betreffen](/help/main/c-target/creating-activity-only-audience.md#concept_A6BADCF530ED4AE1852E677FEBE68483), migriert.

## Hinzufügen von Inhalten zu einem Speicherort {#add-content}

Wählen Sie im erweiterten Menü ( ![Symbol für das erweiterte Menü](/help/main/assets/icons/MoreSmallList.svg) ) des Abschnitts **[!UICONTROL Inhalt]** den Inhaltstyp aus, der am Speicherort bereitgestellt werden soll, und geben Sie dann diesen Inhalt an. Die verfügbaren Optionen hängen vom Aktivitätstyp ab.

![](assets/form_3.png)

### Vorhandenen Inhalt auswählen

Verwenden Sie diese Optionen, um Inhalte bereitzustellen, die bereits in [!DNL Target] vorhanden sind.

* **[!UICONTROL HTML-Angebot ändern]**: Wählen Sie ein bestehendes HTML-Angebot aus.
* **[!UICONTROL JSON-Angebot ändern]**: Wählen Sie ein vorhandenes JSON-Angebot aus.
* **[!UICONTROL Bildangebot ändern]**: Wählen Sie ein Bild aus, das in der Inhaltsbibliothek [!DNL Target] gespeichert ist. So fügen Sie einen Link zum Bild hinzu (Clickthrough, Ziel, Landingpage usw.):

  1. Klicken Sie auf **[!UICONTROL Bildangebot ändern]**.
  1. Wählen Sie das Bild aus und klicken Sie dann auf **[!UICONTROL Links bearbeiten]**.
  1. Geben Sie die URL ein oder wählen Sie die Seite der Site aus und klicken Sie dann auf **[!UICONTROL Aktualisieren]**.

* **[!UICONTROL Experience Fragment ändern]**: Wählen Sie ein Experience Fragment aus. Siehe [Experience Fragments](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md).
* **[!UICONTROL Inhaltsfragment ändern]**: Wählen Sie ein Inhaltsfragment aus. Siehe [Inhaltsfragmente](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md).
* **[!UICONTROL Umleitungsangebot ändern]**: Wählen Sie ein vorhandenes Umleitungsangebot aus. Siehe [Umleitungsangebote erstellen](/help/main/c-experiences/c-manage-content/offer-redirect.md).
* **[!UICONTROL Remote-Angebot ändern]**: Wählen Sie ein vorhandenes Remote-Angebot aus. Siehe [Remote-Angebote erstellen](/help/main/c-experiences/c-manage-content/about-remote-offers.md).

### Neuen Inhalt erstellen

Verwenden Sie diese Optionen, um ein neues Code-Angebot für den Standort zu erstellen.

**HTML-Angebot erstellen:**

1. Klicken Sie im erweiterten Menü ( ![Symbol für das erweiterte Menü](/help/main/assets/icons/MoreSmallList.svg) ) des Abschnitts **[!UICONTROL Inhalt]** auf **[!UICONTROL HTML-Angebot erstellen]**.
1. Geben Sie einen Angebotsnamen ein.
1. Geben Sie den HTML-Code in das Feld **[!UICONTROL Code]** ein oder fügen Sie ihn ein.
1. Klicken Sie auf **[!UICONTROL Speichern]**.

**JSON-Angebot erstellen:**

1. Klicken Sie im erweiterten Menü ( ![Symbol für das erweiterte Menü](/help/main/assets/icons/MoreSmallList.svg) ) des Abschnitts **[!UICONTROL Inhalt]** auf **[!UICONTROL JSON-Angebot erstellen]**.

1. Geben Sie einen Angebotsnamen ein.

1. Geben Sie den JSON-Code in das Feld **[!UICONTROL Code]** ein oder fügen Sie ihn ein.

1. Klicken Sie auf **[!UICONTROL Speichern]**.

### Hinzufügen einer Empfehlung oder einer Angebotsentscheidung

* **[!UICONTROL Empfehlung hinzufügen]**: verfügbar für **[!UICONTROL Recommendations]**-Aktivitäten. Wählen Sie den Seitentyp aus und folgen Sie dann den Schritten in der Benutzeroberfläche. Die Karte Ausgewählte Kriterien enthält auch einen direkten Link zur Bearbeitung dieser Kriterien. Siehe [Erstellen einer Recommendations-Aktivität](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md#create-recs-activity).
* **[!UICONTROL Angebotsentscheidung hinzufügen]**: ist auf der Seite **[!UICONTROL Zielgruppenbestimmung]** des angeleiteten dreistufigen Workflows verfügbar und gilt nur für manuelle **[!UICONTROL A/B-Test]**- und **[!UICONTROL Erlebnis-Targeting]** (XT)-Aktivitäten. Fügt der Aktivität ein in [!DNL Adobe Journey Optimizer] erstelltes Angebot hinzu, um das beste dynamische Angebot und Erlebnis mit Offer Decisioning zu bieten. Siehe [Angebotsentscheidungen verwenden](/help/main/c-integrating-target-with-mac/ajo/offer-decision.md).

## Aktivität abschließen

Nachdem der Inhalt definiert wurde, fügen Sie bei Bedarf weitere Speicherorte hinzu und fahren Sie mit dem Aktivitäts-Workflow fort.

1. (Optional, für **[!UICONTROL A/B-Tests]**, **[!UICONTROL Automated Personalization]** und **[!UICONTROL Erlebnis-Targeting]**-Aktivitäten) Um Inhalte an zusätzlichen Orten bereitzustellen, klicken Sie auf **[!UICONTROL Standort hinzufügen]** und konfigurieren Sie dann den Ort und den Inhalt.

1. Klicken Sie auf **[!UICONTROL Weiter]** und führen Sie dann die restlichen Schritte für den Aktivitätstyp aus:

   * [Erstellen eines A/B-Tests](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)
   * [Erstellen einer Erlebnis-Targeting-Aktivität](/help/main/c-activities/t-experience-target/t-xt-create/xt-create.md#create-xt-activity)
   * [Erstellen einer Recommendations-Aktivität](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md#create-recs-activity)

## Schulungsvideo: Formularbasierter Composer ![Tutorial-Badge](/help/main/assets/tutorial.png)

In diesem Video werden die folgenden Themen gezeigt:

* Erstellen Sie eine Aktivität mit dem **[!UICONTROL formularbasierten Experience Composer]**.
* Erfahren Sie, wann der **[!UICONTROL formularbasierte Experience Composer]** anstelle des **[!UICONTROL Visual Experience Composer]** verwendet werden sollte.
* Verwenden Sie Verfeinerungen, um einen Standort auszuwählen.

>[!VIDEO](https://video.tv.adobe.com/v/3507887?captions=ger)

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-form-experience-composer.md}}
