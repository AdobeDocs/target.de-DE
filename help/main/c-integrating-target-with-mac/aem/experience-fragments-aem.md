---
keywords: experience;json;aem;adobe experience manager;in adobe target exportieren;experience fragments;fragments;XF
description: Erfahren Sie, wie Sie [!DNL Adobe Experience Manager] [!UICONTROL Experience Fragments] in [!DNL Adobe Target] Aktivitäten verwenden.
title: AEM [!UICONTROL Experience Fragments]
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 400d0cde-e435-4cac-9bf0-64a6cad98995
TQID: https://experienceleague.adobe.com/-W1ELJx0ajes6BPEVIiS8q6ebmRLTTgIrxvGMUEWEaM
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1188'
ht-degree: 15%
---
# AEM [!UICONTROL Experience Fragments] {#aem-experience-fragments}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie [!DNL Adobe Experience Manager] (AEM) **[!UICONTROL Experience Fragments]** einrichten und in [!DNL Target]-Aktivitäten verwenden.

>[!ENDSHADEBOX]

**[!UICONTROL Experience Fragments]** (XFs), die in [!DNL Adobe Experience Manager] (AEM) erstellt wurden, können in [!DNL Target]-Aktivitäten verwendet werden, um eine Optimierung oder Personalisierung zu ermöglichen.

Die Aktivitätstypen und die Composer, die **[!UICONTROL Experience Fragments]** und **[!UICONTROL Inhaltsfragmente]** unterstützen, sowie weitere Informationen zu den beiden Fragmenttypen finden Sie in der Übersicht über [AEM Experience Fragments und Inhaltsfragmente](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md#availability).

## Voraussetzungen {#requirements}

Für diese Funktion ist ein [!DNL Adobe Experience Manager] (AEM)-Kundenkonto erforderlich. Die **[!UICONTROL Experience Fragments]**-Funktionen müssen in [!DNL Target] bereitgestellt werden und [!DNL AEM] as a Cloud Service oder [!DNL AEM] 6.5 (oder höher) müssen verwendet werden. Der Kundenbetreuer kann Ihnen dabei helfen, sicherzustellen, dass die folgenden Anforderungen für die Verwendung dieser Funktion erfüllt sind:

| Produkt | Anforderung |
|---|---|
| [!DNL Adobe Experience Manager] | [!DNL Adobe Experience Manager] as a Cloud Service oder [!DNL Adobe Experience Manager] 6.5 |
| [!DNL Adobe Target] | [!DNL Adobe Target Standard]- oder [!DNL Adobe Target Premium]-Konto. |

Wenden Sie sich an die [Adobe Target-Kundenunterstützung](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C), um die Integration zu aktivieren und die Authentifizierungsdetails zu erhalten.

## [!UICONTROL Experience Fragments] in [!DNL AEM] einrichten {#section_745C8EFE29F547A2958FDBF61A5ADF7B}

Um [!DNL AEM] **[!UICONTROL Experience Fragments]** in [!DNL Target] zu verwenden, müssen die folgenden Schritte ausgeführt werden.

### Schritt 1: Integrieren von [!DNL AEM] mit [!DNL Target]

Die Integration wird in der folgenden Dokumentation beschrieben:

| Version | Dokumentation |
|---|---|
| [!DNL AEM] as a Cloud Service | [Integration mit Adobe Target](https://experienceleague.adobe.com/de/docs/experience-manager-cloud-service/content/sites/integrations/integrating-adobe-target){target=_blank} |
| Adobe Developer | [Integration mit Adobe Target mithilfe von Adobe I/O](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/integration-target-ims-adobe-io.html?lang=de){target=_blank} |
| [!DNL AEM] 6.5 | [Einbindung in Adobe Analytics und Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/opt-in.html?lang=de){target=_blank} |

### Schritt 2: Erstellen des Experience Fragments

**[!UICONTROL Experience Fragments]** werden in [!DNL AEM] erstellt. Weitere Informationen finden Sie in der folgenden Dokumentation:

| Version | Dokumentation |
|---|---|
| [!DNL AEM] as a Cloud Service | [[!UICONTROL Experience Fragments]](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/authoring/fundamentals/experience-fragments.html?lang=de){target=_blank} |
| [!DNL AEM] 6.5 | [[!UICONTROL Experience Fragments]](https://experienceleague.adobe.com/docs/experience-manager-65/authoring/authoring/experience-fragments.html?lang=de){target=_blank} |

### Schritt 3: Konfigurieren von [!DNL AEM] für das Freigeben des [!UICONTROL Experience Fragments] für [!DNL Target]

Bei den folgenden Schritten wird davon ausgegangen, dass jemand in der Organisation die Konfiguration [!DNL Adobe Target] erstellt hat.

1. Wählen Sie in [!DNL AEM] das gewünschte **[!UICONTROL Experience Fragment]** oder den Ordner aus, der es enthält, und klicken Sie dann auf **[!UICONTROL Eigenschaften]**.

1. Klicken Sie auf die Registerkarte **[!UICONTROL Cloud-Services]** und wählen Sie dann in der Dropdown-Liste **[!UICONTROL Cloud Service-Konfiguration]** **[!UICONTROL Adobe Target]** aus.

1. Klicken Sie auf **[!UICONTROL Speichern &amp; Schließen]**.

### Schritt 4: [!UICONTROL Experience Fragment] veröffentlichen und nach [!DNL Target] exportieren

Eine schrittweise Anleitung hängt von der [!DNL AEM]-Version ab:

| Version | Dokumentation |
|---|---|
| [!DNL AEM] as a Cloud Service | [Exportieren von [!UICONTROL Experience Fragments] nach Adobe Target](https://experienceleague.adobe.com/de/docs/experience-manager-cloud-service/content/sites/integrations/experience-fragments-target?lang=en){target=_blank} |
| [!DNL AEM] 6.5 | [Exportieren eines Experience Fragments nach Target](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/experience-fragments-target.html?lang=de){target=_blank} |

## [!UICONTROL Experience Fragments] in [!DNL Target] Aktivitäten verwenden {#section_17CE4BE6B2B74CCEBAE0C68DEB84ABB9}

Nachdem die zuvor genannten Aufgaben ausgeführt wurden, wird das **[!UICONTROL Experience Fragment]** auf der Seite **[!UICONTROL Angebote]** in [!DNL Target] angezeigt.

### Importverhalten {#import-behavior}

Die folgenden Punkte beschreiben, wie **[!UICONTROL Experience Fragments]** in [!DNL Target] importiert werden:

* [!DNL Target] sucht derzeit alle zehn Minuten nach **[!UICONTROL zu importierenden Experience Fragments]**. Das importierte **[!UICONTROL Experience Fragment]** sollte innerhalb von zehn Minuten in [!DNL Target] verfügbar sein. Dieser Zeitraum soll in Zukunft weiter reduziert werden.
* Das **[!UICONTROL Experience Fragment]** wird in [!DNL Target] als HTML- oder JSON-Angebot importiert. Die „primäre“ Version des **[!UICONTROL Experience Fragments]** verbleibt in [!DNL AEM]. Das **[!UICONTROL Experience Fragment]** kann in [!DNL Target] nicht bearbeitet werden.
* **[!UICONTROL Experience Fragments]** können nicht mit [!DNL Adobe Developer] erstellt werden. Erstellen Sie **[!UICONTROL Experience Fragments]** mithilfe von AEM, wie oben beschrieben.
* Wenn das **[!UICONTROL Experience Fragment]** in AEM aktualisiert wird, muss es erneut veröffentlicht und in [!DNL Target] exportiert werden, damit [!DNL Target] die neuesten Änderungen verwenden kann.

### Anzeigen der Experience Fragments in Target {#view-fragments}

Die Liste der Angebote kann nach **[!UICONTROL HTML-XFs]** und **[!UICONTROL JSON-XFs]** gefiltert und durchsucht werden, um zwischen den **[!UICONTROL Experience Fragment]**-Typen zu unterscheiden, die nach [!DNL Target] exportiert werden.

![Filtern nach Experience Fragment-Typen: HTML oder JSON in der Target-Benutzeroberfläche](/help/main/c-integrating-target-with-mac/aem/assets/fragment-types.png)

Um zusätzliche Informationen zu einem **[!UICONTROL Experience Fragment]** anzuzeigen, bewegen Sie den Mauszeiger über ein Experience Fragment in der Liste und klicken Sie dann auf das Symbol **[!UICONTROL Anzeigen]** ![Info-Symbol](/help/main/assets/icons/InfoOutline.svg). Zu den Informationen gehören **[!UICONTROL Name]**, **[!UICONTROL Typ]**, **[!UICONTROL Angebots-ID]**, **[!UICONTROL Angebotspfad]** und die letzten Änderungen. Klicken Sie auf **[!UICONTROL Vollständige Details anzeigen]**, um die Aktivitäten anzuzeigen, die auf dieses Angebot verweisen.

![Popup mit Experience Fragment-Informationen](/help/main/c-integrating-target-with-mac/aem/assets/xf-info-popup.png)

### Verwenden von Experience Fragments in -Aktivitäten {#consume-fragments}

**[!UICONTROL Experience Fragments]** können mit dem [Visual Experience Composer](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC) und dem [formularbasierten Experience Composer](/help/main/c-experiences/form-experience-composer.md) in [!DNL Target] Aktivitäten genutzt werden.

>[!TIP]
>
>Verwenden von künstlicher Intelligenz, maschinellem Lernen und Recommendations mit **[!UICONTROL Experience Fragments]**:
>
>* Um die KI- und ML-Funktionen von [!DNL Target] in vollem Umfang zu nutzen, wählen Sie beim Erstellen einer Aktivität [Automatische Zuordnung](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) oder [Automatisches Targeting](/help/main/c-activities/auto-target/auto-target-to-optimize.md) aus.
>
>* **[!UICONTROL Experience Fragments]** werden in [!DNL Recommendations] Aktivitäten nicht unterstützt. Um jedoch **[!UICONTROL Experience Fragments]** für Recommendations zu verwenden, erstellen Sie eine **[!UICONTROL A/B-Test]**-Aktivität (einschließlich **[!UICONTROL Automatische Zuordnung]** und **[!UICONTROL Automatisches Targeting]**) oder eine **[!UICONTROL Experience Targeting]** (XT)-Aktivität und [schließen Sie Recommendations als Angebote ein](/help/main/c-recommendations/recommendations-as-an-offer.md).

#### Verwenden von Experience Fragments mit dem VEC {#consume-vec}

1. Klicken Sie in [!DNL Target] beim Erstellen oder Bearbeiten eines Erlebnisses im [Visual Experience Composer](/help/main/c-experiences/experiences.md#experiences-overview) auf die Position der Seite, an der der [!DNL AEM]-Inhalt eingefügt werden soll, und klicken Sie dann auf **[!UICONTROL Inhalt ersetzen]** > **[!UICONTROL Experience Fragment]**, um das Dialogfeld **[!UICONTROL Experience Fragment]** anzuzeigen.

   Das Dialogfeld **[!UICONTROL Experience Fragment]** zeigt den in [!DNL AEM] erstellten Inhalt an, der jetzt nativ in [!DNL Target] verfügbar ist.

   >[!NOTE]
   >
   >Die Option **[!UICONTROL Inhalt ersetzen]** ist für Bilder nicht verfügbar. Um diese Option mit einem Bild zu verwenden, klicken Sie auf das Container-Element, das das gewünschte Bild enthält.

   ![experience_fragment_list image](/help/main/c-integrating-target-with-mac/aem/assets/experience_fragment_list.png)

1. Wählen Sie das gewünschte **[!UICONTROL Experience Fragment]** aus und klicken Sie dann auf **[!UICONTROL Hinzufügen]**.

1. Schließen Sie die Konfiguration der Aktivität ab. Die Konfiguration hängt vom Aktivitätstyp ab:

   | Aktivitätstyp | Dokumentation |
   |---|---|
   | **[!UICONTROL A/B-Test]** | [Erstellen eines A/B-Tests](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md) |
   | **[!UICONTROL Automatische Zuordnung]** | [Automatische Zuordnung](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) |
   | **[!UICONTROL Automatisches Targeting]** | [Automatisches Targeting](/help/main/c-activities/auto-target/auto-target-to-optimize.md) |
   | **[!UICONTROL Automated Personalization]** (AP) | [Erstellen einer Automated Personalization-Aktivität](/help/main/c-activities/t-automated-personalization/create-ap-activity.md#create-ap-activity) |
   | **[!UICONTROL Experience Targeting]** (XT) | [Erstellen einer Erlebnis-Targeting-Aktivität](/help/main/c-activities/t-experience-target/t-xt-create/xt-create.md#create-xt-activity) |
   | **Recommendations** in einer **[!UICONTROL A/B-Test]**- oder **[!UICONTROL XT]**-Aktivität | [Recommendations als Angebot](/help/main/c-recommendations/recommendations-as-an-offer.md) |

>[!NOTE]
>
>**[!UICONTROL Experience Fragments]**, die in [!DNL Target] als JSON exportiert wurden, können nicht in Aktivitäten verwendet werden, die mit dem VEC erstellt wurden. Nur HTML **[!UICONTROL Experience Fragments]** werden in VEC-basierten Aktivitäten unterstützt. Um JSON-**[!UICONTROL Experience Fragments]** zu verwenden, verwenden Sie sie in Aktivitäten, die mit dem [formularbasierten Experience Composer](/help/main/c-experiences/form-experience-composer.md) erstellt wurden.

#### Verwenden von Experience Fragments mit dem formularbasierten Experience Composer {#consume-fbec}

1. Klicken Sie in [!DNL Target] beim Erstellen oder Bearbeiten eines Erlebnisses im [formularbasierten Experience Composer](/help/main/c-experiences/form-experience-composer.md#form-experience-composer) an die Stelle der Seite, an der der [!DNL AEM]-Inhalt eingefügt werden soll, klicken Sie auf das Symbol **[!UICONTROL Weitere Details]** (![Symbol für weitere Details](/help/main/assets/icons/MoreSmall.svg) ) und wählen Sie dann **[!UICONTROL Experience Fragment ändern]** aus, um das Dialogfeld **[!UICONTROL Experience Fragment ändern]** anzuzeigen.

   ![experience_fragment_list image](/help/main/c-integrating-target-with-mac/aem/assets/experience_fragment_list.png)

   Das Dialogfeld **[!UICONTROL Experience Fragment]** zeigt den in [!DNL AEM] erstellten Inhalt an, der jetzt nativ in [!DNL Target] verfügbar ist.

1. Wählen Sie das gewünschte **[!UICONTROL Experience Fragment]** aus und klicken Sie dann auf **[!UICONTROL Hinzufügen]**.

1. Schließen Sie die Konfiguration der Aktivität ab.

## Entfernen Sie Client-Bibliotheken und irrelevante HTML aus [!UICONTROL nach [!DNL Target] exportierten Experience Fragments]. {#remove-clientlibs}

Wenn **[!UICONTROL Experience Fragment]**-Angebote mit [!DNL Target] auf einer von AEM bereitgestellten Seite verwendet werden, enthält die Zielseite bereits die erforderlichen Client-Bibliotheken. Überflüssige HTML-Elemente im Angebot sind ebenfalls nicht erforderlich.

Manchmal umschließen komplette HTML-Seiten das **[!UICONTROL Experience Fragment]**, was Probleme verursachen kann. Stellen Sie sicher, dass das **[!UICONTROL Experience Fragment]** ein kleines Stück HTML und keine vollständige HTML-Seite mit HTML, HEAD, BODY usw. ist.

Weitere Informationen finden Sie unter [AEM 6.5: Entfernen von Clientlibs aus nach Target exportierten [!UICONTROL Experience Fragments]](https://www.linkedin.com/pulse/aem-65-removing-clientlibs-from-experience-fragments-exported-haser/){target=_blank}.

## Schulungsvideo: Verwenden von AEM [!UICONTROL Experience Fragments] mit [!DNL Adobe Target] {#training-video}

Das folgende Video zeigt, wie Sie **[!UICONTROL Experience Fragments]** einrichten und verwenden:

>[!VIDEO](https://video.tv.adobe.com/v/38083?captions=ger)

>[!NOTE]
>
>Die in 4:54 beschriebene Deeplink-Funktion [!DNL AEM] wurde entfernt.

Weitere Informationen finden Sie unter [Verwenden von [!UICONTROL Experience Fragments] mit Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/personalization/experience-fragment-target-offer-feature-video-use.html?lang=de).

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-experience-fragments-aem.md}}
