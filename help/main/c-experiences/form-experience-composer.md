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
source-git-commit: 227570cabfbc788a00fff746867b0ddb01569605
workflow-type: tm+mt
source-wordcount: '891'
ht-degree: 4%
---
# Form-Based Experience Composer {#form-experience-composer}

>[!BEGINSHADEBOX]

**Auf dieser Seite** Erfahren Sie, wie Sie mit dem [!DNL Adobe Target]Form-Based Experience Composer **[!UICONTROL Erlebnisse und Angebote für eine Aktivität]**.

>[!ENDSHADEBOX]

Der **[!UICONTROL formularbasierte Experience Composer]** ist eine nicht visuelle Benutzeroberfläche zum Erstellen der Erlebnisse und Angebote einer Aktivität. Verwenden Sie ihn für **[!UICONTROL A/B-]**-, **[!UICONTROL Erlebnis-Targeting]**-, **[!UICONTROL Automated Personalization]**- und **[!UICONTROL Recommendations]**-Aktivitäten, wenn der **[!UICONTROL Visual Experience Composer]** (VEC) nicht verfügbar oder nicht praktisch ist, z. B. zum Bereitstellen von Erlebnissen und Angeboten in E-Mails, Kiosks und Sprachassistenten.

Eine **[!UICONTROL Recommendations]**-Aktivität enthält keine Erlebnisse. Wählen Sie stattdessen die Kriterien und das Design aus. Wenn mehrere Kriterien oder Designs ausgewählt sind, generiert [!DNL Target] die Erlebnisse automatisch.

## Composer öffnen

Öffnen Sie im Dialogfeld für die Aktivitätserstellung den **[!UICONTROL formularbasierten Experience Composer]**.

1. Klicken Sie **[!UICONTROL Aktivität erstellen]** und wählen Sie dann den Aktivitätstyp aus: **[!UICONTROL A/B-Test]**, **[!UICONTROL Experience Targeting]**, **[!UICONTROL Automated Personalization]** oder **[!UICONTROL Recommendations]**.

1. Wählen **[!UICONTROL Dialogfeld Aktivität erstellen]** &quot;**[!UICONTROL &quot;]**.

   ![](assets/form_1.png)

1. (Bedingt) Wählen Sie für [!DNL Target Premium] Kunden einen [Arbeitsbereich](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) aus der Dropdown **[!UICONTROL Liste &quot;Workspace auswählen]** aus.

   Die Option **[!UICONTROL Workspace auswählen]** ist eine [[!DNL Target Premium]](/help/main/c-intro/intro.md#premium) Funktion und wird möglicherweise nicht mit einer [!DNL Target Standard]-Lizenz angezeigt.

1. Eigenschaft auswählen.

1. Klicken Sie **[!UICONTROL Erstellen]**.

   Der Komponist wird geöffnet. Der Bildschirm unterscheidet sich bei einer **[!UICONTROL Recommendations]**-Aktivität, da dieser Aktivitätstyp über keine Erlebnisse verfügt.

## Konfigurieren der Aktivität

Jede Aktivität benötigt einen Namen, mindestens einen Speicherort und die Zielgruppen, die für sie qualifiziert sind.

1. Klicken Sie auf **[!UICONTROL Umbenennen]**-Symbol ( ![Umbenennen](/help/main/assets/icons/MoreSmallListVert.svg) ), klicken Sie auf **[!UICONTROL Umbenennen]**, geben Sie einen Namen für die Aktivität ein und klicken Sie dann auf **[!UICONTROL Speichern]**.

   {{activity-name-rules}}

1. Wählen Sie in **[!UICONTROL Dropdown-Liste]** Speicherort auswählen“ einen Speicherort aus der Liste der verfügbaren Speicherorte aus.

   Ein Speicherort, der nicht aufgeführt ist, kann ebenfalls eingegeben werden, z. B. wenn die Mbox noch nicht auf einer Seite erstellt oder angezeigt wurde. Geben Sie den Ortsnamen sorgfältig ein: Wenn sich die Schreibweise oder Groß-/Kleinschreibung vom Mbox-Aufruf unterscheidet, liefert die Aktivität keinen Treffer. Ein manuell eingegebener Speicherort wird in der Liste der Speicherorte dieser Aktivität gespeichert und kann daher erneut aus der Dropdown-Liste **[!UICONTROL Speicherort auswählen]** ausgewählt werden.

   >[!NOTE]
   >
   >Ein manuell eingegebener Speicherort wird nur im Kontext der Aktivität gespeichert. Sie wird erstellt, wenn ein Aufruf zur Inhaltsbereitstellung erfolgt. Danach wird sie in anderen Aktivitäten, in Zielgruppen und in anderen Dropdown-Listen mit Speicherorten verfügbar.

   ![](assets/form_2.png)

1. Klicken Sie auf **[!UICONTROL Zielgruppenverfeinerungen hinzufügen]**, wählen Sie eine oder mehrere [Zielgruppen](/help/main/c-target/target.md#concept_A782F8481A5041EBA75103CB26376522) aus und klicken Sie dann auf **[!UICONTROL Fertig]**.

   Im **[!UICONTROL formularbasierten Experience Composer]** wurden Verfeinerungen durch die vollständige Funktionalität von Audiences ersetzt. Verfeinerungen vorhandener Aktivitäten wurden auf [Zielgruppen nur für Aktivitäten“ &#x200B;](/help/main/c-target/creating-activity-only-audience.md#concept_A6BADCF530ED4AE1852E677FEBE68483).

## Hinzufügen von Inhalten zu einem Speicherort {#add-content}

Wählen Sie im erweiterten Menü (![Symbol im erweiterten Menü](/help/main/assets/icons/MoreSmallList.svg) ) des Abschnitts **[!UICONTROL Inhalt]** den Inhaltstyp aus, der am Speicherort bereitgestellt werden soll, und geben Sie dann diesen Inhalt an. Die verfügbaren Optionen hängen vom Aktivitätstyp ab.

![](assets/form_3.png)

### Vorhandenen Inhalt auswählen

Verwenden Sie diese Optionen, um Inhalte bereitzustellen, die bereits in [!DNL Target] vorhanden sind.

* **[!UICONTROL HTML-Angebot ändern]**: Wählen Sie ein vorhandenes HTML-Angebot aus.
* **[!UICONTROL JSON-]** ändern: Wählen Sie ein vorhandenes JSON-Angebot aus.
* **[!UICONTROL Bildangebot ändern]**: Wählen Sie ein Bild aus, das in der [!DNL Target]-Inhaltsbibliothek gespeichert wird. So fügen Sie einen Link zum Bild hinzu (Clickthrough, Ziel, Landingpage usw.):

  1. Klicken Sie auf **[!UICONTROL Bildangebot ändern]**.
  1. Wählen Sie das Bild aus und klicken Sie dann auf **[!UICONTROL Links bearbeiten]**.
  1. Geben Sie die URL ein oder wählen Sie die Seite der Site aus und klicken Sie dann auf **[!UICONTROL Aktualisieren]**.

* **[!UICONTROL Experience Fragment ändern]**: Ein Experience Fragment auswählen. Siehe [Experience Fragments](/help/main/c-experiences/c-manage-content/aem-experience-fragments.md).
* **[!UICONTROL Inhaltsfragment ändern]**: Ein Inhaltsfragment auswählen. Siehe [Inhaltsfragmente](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md).
* **[!UICONTROL Umleitungsangebot ändern]**: Wählen Sie ein vorhandenes Umleitungsangebot aus. Siehe [Umleitungsangebote erstellen](/help/main/c-experiences/c-manage-content/offer-redirect.md).
* **[!UICONTROL Remote-Angebot ändern]**: Wählen Sie ein vorhandenes Remote-Angebot aus. Siehe [Remote-Angebote erstellen](/help/main/c-experiences/c-manage-content/about-remote-offers.md).

### Neuen Inhalt erstellen

Verwenden Sie diese Optionen, um ein neues Code-Angebot für den Standort zu erstellen.

**Erstellen eines HTML-Angebots:**

1. Klicken Sie im erweiterten Menü ![Symbol „Erweitertes Menü](/help/main/assets/icons/MoreSmallList.svg) ) des Abschnitts **[!UICONTROL Inhalt]** auf **[!UICONTROL HTML-Angebot erstellen]**.
1. Geben Sie einen Angebotsnamen ein.
1. Geben Sie den HTML-Code in das Feld **[!UICONTROL Code]** ein.
1. Klicken Sie auf **[!UICONTROL Speichern]**.

**Erstellen eines JSON-Angebots:**

1. Klicken Sie im erweiterten Menü ( ![Symbol „Erweitertes Menü](/help/main/assets/icons/MoreSmallList.svg) ) des Abschnitts **[!UICONTROL Inhalt]** auf **[!UICONTROL JSON-Angebot erstellen]**.

1. Geben Sie einen Angebotsnamen ein.

1. Geben Sie den JSON-Code in das Feld **[!UICONTROL Code]** ein.

1. Klicken Sie auf **[!UICONTROL Speichern]**.

### Hinzufügen einer Empfehlung oder einer Angebotsentscheidung

* **[!UICONTROL Empfehlung hinzufügen]**: verfügbar für **[!UICONTROL Recommendations]**-Aktivitäten. Wählen Sie den Seitentyp aus und folgen Sie dann den Schritten in der Benutzeroberfläche. Die Karte Ausgewählte Kriterien enthält auch einen direkten Link zur Bearbeitung dieser Kriterien. Siehe [Erstellen einer Recommendations-Aktivität](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md#create-recs-activity).
* **[!UICONTROL Angebotsentscheidung hinzufügen]**: Diese Option ist nur auf der Seite **[!UICONTROL Targeting]** des dreistufigen geleiteten Workflows für manuelle **[!UICONTROL A/B-Test]**- und **[!UICONTROL Experience Targeting]** (XT)-Aktivitäten verfügbar. Fügt der Aktivität ein in [!DNL Adobe Journey Optimizer] erstelltes Angebot hinzu, um bei der Angebotsentscheidung das beste dynamische Angebot und Erlebnis zu bieten. Siehe [Verwenden von &#x200B;](/help/main/c-integrating-target-with-mac/ajo/offer-decision.md).

## Aktivität abschließen

Nachdem der Inhalt definiert wurde, fügen Sie bei Bedarf weitere Speicherorte hinzu und fahren Sie mit dem Aktivitäts-Workflow fort.

1. (Optional, für **[!UICONTROL A/B-]**, **[!UICONTROL Automated Personalization]** und **[!UICONTROL Experience Targeting]**-Aktivitäten) Um Inhalte an zusätzlichen Orten bereitzustellen, klicken Sie auf **[!UICONTROL Standort hinzufügen]** und konfigurieren Sie dann den Ort und den Inhalt.

1. Klicken Sie **[!UICONTROL Weiter]** und führen Sie dann die restlichen Schritte für den Aktivitätstyp aus:

   * [Erstellen eines A/B-Tests](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)
   * [Erstellen einer Erlebnis-Targeting-Aktivität](/help/main/c-activities/t-experience-target/t-xt-create/xt-create.md#create-xt-activity)
   * [Erstellen einer Recommendations-Aktivität](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md#create-recs-activity)

## Schulungsvideo: Formularbasierter Composer ![Tutorial-Badge](/help/main/assets/tutorial.png)

In diesem Video werden die folgenden Themen gezeigt:

* Erstellen Sie eine Aktivität mit dem **[!UICONTROL formularbasierten Experience Composer]**.
* Erfahren Sie, wann der **[!UICONTROL formularbasierte Experience Composer]** anstelle des **[!UICONTROL Visual Experience Composer]** verwendet wird.
* Verwenden Sie Verfeinerungen, um einen Standort auszuwählen.

>[!VIDEO](https://video.tv.adobe.com/v/3507887?captions=ger)
