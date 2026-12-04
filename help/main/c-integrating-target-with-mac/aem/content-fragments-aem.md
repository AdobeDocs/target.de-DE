---
keywords: Erlebnis;JSON;AEM;Adobe Experience Manager;in Adobe Target exportieren;Inhaltsfragmente;Fragmente;CF;cf;Headless;Personalisierung;Experimente
description: Erfahren Sie, wie Sie [!DNL Adobe Experience Manager] [!UICONTROL Inhaltsfragmente] in [!DNL Adobe Target] Aktivitäten verwenden.
title: AEM [!UICONTROL Inhaltsfragmente]
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 2057d9fe-c0f9-41d5-82e1-529db9ef7ca5
TQID: https://experienceleague.adobe.com/tb500kFSZoR3czs10Gs3EIOWEX2ybnd7tSWwDmWSMWQ
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '661'
ht-degree: 13%
---
# AEM [!UICONTROL Inhaltsfragmente] {#aem-content-fragments}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie [!DNL Adobe Experience Manager] (AEM) **[!UICONTROL Inhaltsfragmente]** einrichten und in [!DNL Target]-Aktivitäten verwenden.

>[!ENDSHADEBOX]

**[!UICONTROL Inhaltsfragmente]** (CFs), die in [!DNL Adobe Experience Manager] (AEM) erstellt wurden, können in [!DNL Target]-Aktivitäten verwendet werden, um die Headless-Personalisierung und -Experimentierung zu unterstützen.

Die Aktivitätstypen und die Composer, die **[!UICONTROL Experience Fragments]** und **[!UICONTROL Inhaltsfragmente]** unterstützen, sowie weitere Informationen zu den beiden Fragmenttypen finden Sie in der Übersicht über [AEM Experience Fragments und Inhaltsfragmente](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md#availability).

## Voraussetzungen {#requirements}

Für diese Funktion ist ein [!DNL Adobe Experience Manager as a Cloud Service]-Kundenkonto erforderlich. Daher muss [[!DNL AEM] as a Cloud Service](https://experienceleague.adobe.com/docs/experience-manager-cloud-service.html?lang=de){target=_blank} verwendet werden. Der Kundenbetreuer kann Ihnen dabei helfen, sicherzustellen, dass die Voraussetzungen für die Verwendung dieser Funktion erfüllt sind.

Wenden Sie sich an die [Adobe Target-Kundenunterstützung](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C), um die Integration zu aktivieren und die Authentifizierungsdetails zu erhalten.

## [!UICONTROL Inhaltsfragmente] in [!DNL AEM] einrichten {#section_745C8EFE29F547A2958FDBF61A5ADF7B}

Um **[!UICONTROL Inhaltsfragmente]** zur Verwendung in [!DNL Target]-Aktivitäten zu exportieren, müssen einige vorbereitende Schritte in [!DNL AEM] durchgeführt werden. In der folgenden Dokumentation werden sie beschrieben:

| Aufgabe | Dokumentation |
|---|---|
| **[!UICONTROL Inhaltsfragmente]** werden nach [!DNL Target] exportiert | [Exportieren von Inhaltsfragmenten nach Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/integrations/content-fragments-target.html?lang=de){target=_blank} |
| **[!UICONTROL Inhaltsfragmente]** entwerfen, erstellen, kuratieren und veröffentlichen | [[!UICONTROL Inhaltsfragmente]](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/authoring/fundamentals/content-fragments.html?lang=de){target=_blank} und [Arbeiten mit Inhaltsfragmenten](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/administering/content-fragments/content-fragments.html?lang=de){target=_blank} |

## [!UICONTROL Inhaltsfragmente] in [!DNL Target] Aktivitäten verwenden {#section_17CE4BE6B2B74CCEBAE0C68DEB84ABB9}

Nachdem die zuvor genannten Aufgaben ausgeführt wurden, wird das **[!UICONTROL Inhaltsfragment]** auf der Seite **[!UICONTROL Angebote]** in [!DNL Target] angezeigt.

### Importverhalten {#import-behavior}

Die folgenden Punkte beschreiben, wie **[!UICONTROL Inhaltsfragmente]** in [!DNL Target] importiert werden:

* [!DNL Target] sucht derzeit alle zehn Minuten nach **[!UICONTROL zu importierenden Inhaltsfragmenten]**. Das importierte **[!UICONTROL Inhaltsfragment]** sollte innerhalb von zehn Minuten in [!DNL Target] verfügbar sein. Dieser Zeitraum soll in Zukunft weiter reduziert werden.
* Das **[!UICONTROL Inhaltsfragment]** wird als JSON-Angebot in [!DNL Target] importiert. Die „primäre“ Version des **[!UICONTROL Inhaltsfragments]** verbleibt in [!DNL AEM]. Das **[!UICONTROL Inhaltsfragment]** kann in [!DNL Target] nicht bearbeitet werden.
* **[!UICONTROL Inhaltsfragmente]** können nicht mit [!DNL Adobe I/O] erstellt werden. Erstellen Sie **[!UICONTROL Inhaltsfragmente]** mithilfe von AEM, wie oben beschrieben.
* Wenn das **[!UICONTROL Inhaltsfragment]** in AEM aktualisiert wird, muss es erneut veröffentlicht und in [!DNL Target] exportiert werden, damit [!DNL Target] die neuesten Änderungen verwenden kann.

### Anzeigen der Inhaltsfragmente in Target {#view-fragments}

Die Liste der Angebote kann gefiltert und nach **[!UICONTROL HTML-XFs]**, **[!UICONTROL JSON-XFs]** und **[!UICONTROL Inhaltsfragmenten]** durchsucht werden, um zwischen den verschiedenen Angebotstypen zu unterscheiden, die nach [!DNL Target] exportiert werden.

![Filtern nach Inhaltsfragmenttypen: HTML oder JSON in der Target-Benutzeroberfläche](/help/main/c-integrating-target-with-mac/aem/assets/fragment-types.png)

Um zusätzliche Informationen zu einem **[!UICONTROL Inhaltsfragment]** anzuzeigen, bewegen Sie den Mauszeiger in der Liste darüber und klicken Sie dann auf das Symbol **[!UICONTROL Anzeigen]** ![Info-Symbol](/help/main/assets/icons/InfoOutline.svg). Zu den Informationen gehören **[!UICONTROL Name]**, **[!UICONTROL Typ]**, **[!UICONTROL Angebots-ID]**, **[!UICONTROL Angebotspfad]** und die letzten Änderungen. Klicken Sie auf **[!UICONTROL Vollständige Details anzeigen]**, um die Aktivitäten anzuzeigen, die auf dieses Angebot verweisen.

### Verwenden von Inhaltsfragmenten in Aktivitäten {#consume-fragments}

**[!UICONTROL Inhaltsfragmente]** können nur mit dem [formularbasierten Experience Composer](/help/main/c-experiences/form-experience-composer.md) in [!DNL Target] Aktivitäten genutzt werden. Sie *können* nicht in [!DNL Target]-Aktivitäten mit dem **[!UICONTROL Visual Experience Composer]** (VEC) verwendet werden, da **[!UICONTROL Inhaltsfragmente]** als JSON in [!DNL Target] exportiert und nicht in Aktivitäten verwendet werden können, die mit dem [VEC](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) erstellt wurden.

>[!TIP]
>
>Verwenden von künstlicher Intelligenz, maschinellem Lernen und Recommendations mit **[!UICONTROL Inhaltsfragmenten]**:
>
>* Um die KI- und ML-Funktionen von [!DNL Target] in vollem Umfang zu nutzen, wählen Sie beim Erstellen einer **[!UICONTROL A/B-Test]** die Option [Automatische Zuordnung](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) oder [Automatisches Targeting](/help/main/c-activities/auto-target/auto-target-to-optimize.md) aus.
>
>* **[!UICONTROL Inhaltsfragmente]** werden in [!DNL Recommendations] Aktivitäten nicht unterstützt. Um jedoch **[!UICONTROL Inhaltsfragmente]** für Recommendations zu verwenden, erstellen Sie eine **[!UICONTROL A/B-Test]**-Aktivität (einschließlich **[!UICONTROL Automatische Zuordnung]** und **[!UICONTROL Automatisches Targeting]**) oder eine **[!UICONTROL Experience Targeting]** (XT)-Aktivität und [schließen Sie Recommendations als Angebote ein](/help/main/c-recommendations/recommendations-as-an-offer.md).

Mit den folgenden Schritten wird ein **[!UICONTROL Inhaltsfragment]** in ein Erlebnis im **[!UICONTROL formularbasierten Experience Composer]** eingefügt.

1. Klicken Sie in [!DNL Target] beim Erstellen oder Bearbeiten eines Erlebnisses im [formularbasierten Experience Composer](/help/main/c-experiences/form-experience-composer.md#form-experience-composer) an die Stelle der Seite, an der der [!DNL AEM]-Inhalt eingefügt werden soll, und wählen Sie dann **[!UICONTROL Inhaltsfragment ändern]** aus, um die Liste **[!UICONTROL Inhaltsfragment ändern]** anzuzeigen.

   Die Liste **[!UICONTROL Inhaltsfragment]** zeigt den in [!DNL AEM] erstellten Inhalt an, der jetzt nativ in [!DNL Target] verfügbar ist.

1. Wählen Sie das gewünschte **[!UICONTROL Inhaltsfragment]** aus und klicken Sie dann auf **[!UICONTROL Speichern]**.

1. Schließen Sie die Konfiguration der Aktivität ab.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-content-fragments-aem.md}}
