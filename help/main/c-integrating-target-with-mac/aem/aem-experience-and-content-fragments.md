---
keywords: AEM;Experience Manager;Adobe Experience Manager;integrieren;Integration;Experience Fragments;Inhaltsfragmente
description: Erfahren Sie, wie Sie [!DNL Adobe Experience Manager] Experience Fragments und Inhaltsfragmente in [!DNL Adobe Target] Aktivitäten verwenden.
title: Erste Schritte mit AEM-[!UICONTROL Experience Fragments] und [!UICONTROL Inhaltsfragmenten]
feature: Integrations
role: User
level: Beginner, Intermediate
exl-id: 6f1a02da-8f59-4a8b-8e97-c20444ef53c8
TQID: https://experienceleague.adobe.com/OlgveSjoE0rh1orFsbEZVCSbjd3TKEk8fdBbbXtLxhA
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
  - id: e6ff21d3-dec6-4298-8590-7c749fffaf78
    internal-label: Content and assets
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '390'
ht-degree: 12%
---
# Erste Schritte mit AEM-[!UICONTROL Experience Fragments] und [!UICONTROL Inhaltsfragmenten] {#aem-fragments}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie [!DNL Adobe Experience Manager] (AEM) **[!UICONTROL Experience Fragments]** und **[!UICONTROL Inhaltsfragmente]** in [!DNL Target] Aktivitäten verwendet werden und wo jeder Fragmenttyp verfügbar ist.

>[!ENDSHADEBOX]

**[!UICONTROL Experience Fragments]** (XFs) und **[!UICONTROL Inhaltsfragmente]** (CFs), die in [!DNL Adobe Experience Manager] (AEM) erstellt wurden, können in [!DNL Target]-Aktivitäten zur Optimierung und Personalisierung verwendet werden.

## Überblick {#overview}

Durch die Verwendung von **[!UICONTROL Experience Fragments]** und **[!UICONTROL Inhaltsfragmenten]**, die in [!DNL AEM] in [!DNL Target]-Aktivitäten erstellt wurden, werden die Benutzerfreundlichkeit und Leistungsfähigkeit von [!DNL AEM] mit den Funktionen für künstliche Intelligenz (KI) und maschinelles Lernen (ML) von [!DNL Target] kombiniert, um Erlebnisse in großem Umfang zu testen und zu personalisieren.

[!DNL AEM] führt alle Inhalte und Assets an einem zentralen Ort zusammen, was die Personalisierungsstrategie fördert. [!DNL AEM] ermöglicht es, Inhalte für Desktops, Tablets und Mobilgeräte an einem Ort zu erstellen, ohne Code zu schreiben. Es ist nicht erforderlich, Seiten für jedes Gerät zu erstellen, da [!DNL AEM] jedes Erlebnis für jedes Gerät mithilfe des Inhalts automatisch anpasst.

[!DNL Target] bietet personalisierte Erlebnisse in großem Umfang. Diese basieren auf einer Kombination aus regelbasierten und KI-gestützten Ansätzen des maschinellen Lernens, zu denen Verhaltens-, Kontext- und Offline-Variablen zählen.

**[!UICONTROL Experience Fragments]** und **[!UICONTROL Inhaltsfragmente]** verknüpfen die Ersteller und Manager von Inhalten und Erlebnissen mit den Optimierungs- und Personalisierungsexperten, die Geschäftsergebnisse mithilfe von [!DNL Target] optimieren.

## Verfügbarkeit und Anforderungen {#availability}

Für diese Funktionen ist ein [!DNL Adobe Experience Manager] (AEM)-Kundenkonto erforderlich. Die Anforderungen und die Komponisten unterscheiden sich je nach Fragmenttyp.

| Fragmenttyp | Voraussetzungen | Komponisten, die das Fragment verwenden können |
|---|---|---|
| **[!UICONTROL Experience Fragments]** | [Anforderungen an Experience Fragments](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md#requirements) | Der [Visual Experience Composer](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC) und der [formularbasierte Experience Composer](/help/main/c-experiences/form-experience-composer.md) |
| **[!UICONTROL Inhaltsfragmente]** | [Anforderungen an Inhaltsfragmente](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md#requirements) | Nur der [formularbasierte Experience Composer](/help/main/c-experiences/form-experience-composer.md) |

Die Verfügbarkeit von **[!UICONTROL Experience Fragments]** und **[!UICONTROL Inhaltsfragmenten]** hängt vom Aktivitätstyp ab.

| Aktivitätstyp | Verfügbar |
|---|---|
| [**[!UICONTROL A/B-Test]**](/help/main/c-activities/t-test-ab/test-ab.md) | Ja |
| [**[!UICONTROL Automatische Zuordnung]**](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | Ja |
| [**[!UICONTROL Automatisches Targeting]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | Ja |
| [**[!UICONTROL Automated Personalization &#x200B;]**(AP)](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | Ja |
| [**[!UICONTROL Erlebnis-Targeting &#x200B;]**(XT)](/help/main/c-activities/t-experience-target/experience-target.md) | Ja |
| [**[!UICONTROL Multivarianz-Test &#x200B;]**(MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | Nein |
| [**[!UICONTROL Recommendations]**](/help/main/c-recommendations/recommendations.md) | Nein |

## Unterschied zwischen Experience Fragments und Inhaltsfragmenten {#difference}

[!DNL Adobe Experience Manager] **[!UICONTROL Experience Fragments]** und **[!UICONTROL Inhaltsfragmente]** können auf der Oberfläche ähnlich aussehen, aber jeder Fragmenttyp spielt Schlüsselrollen in verschiedenen Anwendungsfällen.

Weitere Informationen dazu, wo **[!UICONTROL Experience Fragments]** und **[!UICONTROL Inhaltsfragmente]** ähnlich und unterschiedlich sind und wann und wie welche verwendet werden, finden Sie unter [Grundlegendes zu [!UICONTROL Inhaltsfragmenten] und [!UICONTROL Experience Fragments]](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/content-fragments/understand-content-fragments-and-experience-fragments.html?lang=de){target=_blank}.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-aem-experience-and-content-fragments.md}}
