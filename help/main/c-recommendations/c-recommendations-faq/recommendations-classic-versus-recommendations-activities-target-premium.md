---
keywords: Recommendations; Recommendations-Algorithmen; Recommendations-Aktivitäten; Recommendations Classic
description: Informationen zu den Unterschieden zwischen den herkömmlichen Recommendations Classic- und Recommendations-Aktivitäten in [!DNL Target] Premium.
title: Was ist der Unterschied zwischen Recommendations Classic und Recommendations in [!DNL Target] Premium?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=de#premium newtab=true" tooltip="Hier finden Sie Informationen zum Lieferumfang von Target Premium."
feature: Recommendations
role: User
level: Intermediate
exl-id: 07548155-9548-4870-b886-6cb4ff37a0bd
TQID: 'https://experienceleague.adobe.com/EoTkyY0kOwRKT52WIwOuTCoUziIJOnNtTo6llsTNpsM'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '629'
ht-degree: 19%
---
# Recommendations Classic und Recommendations-Aktivitäten in [!DNL Target] Premium {#classic-versus-activities}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie sich [!DNL Recommendations Classic] von [!DNL Recommendations] Aktivitäten in [!DNL Target Premium] unterscheidet, um zwischen ihnen zu wählen.

>[!ENDSHADEBOX]

>[!NOTE]
>
>[!DNL Recommendations] Activities sind als Teil der [!DNL Target Premium]-Lösung verfügbar. Sie sind in [!DNL Target Standard] nicht ohne [!DNL Target Premium]-Lizenz verfügbar.

Im klassischen [!DNL Recommendations]-Produkt wurden Empfehlungen durch Erstellen einer Datenerfassungs-Mbox auf einer Seite und anschließendes Hinzufügen einer Anzeige-Mbox an einem bestimmten Ort auf der Seite angezeigt. Die Aktivität [!DNL Recommendations] in [!DNL Target Premium] erfasst Besucherinformationen und erstellt die Recommendations an jeder beliebigen Stelle auf der Seite, ohne Mbox für jeden Ort, an dem Produkte oder Inhalte empfohlen werden. Eine JavaScript-Referenz in der Kopfzeile der Seite ermöglicht Empfehlungen an jeder beliebigen Stelle auf der Seite. Diese Referenz übergibt Schlüssel wie die Schlüssel `entity.id` und `entity.categoryId` an die globale [!DNL Target]-Mbox.

[!DNL Recommendations Classic] erscheint als eigene Karte in der [!DNL Experience Cloud]-Benutzeroberfläche. Eine [!DNL Recommendations]-Aktivität steht im [!DNL Target Premium]-Workflow zur Verfügung.

[!DNL Recommendations Classic]-Benutzer können weiterhin ihre [!DNL Recommendations]-Mboxes in [!DNL Target Recommendations] verwenden. Die klassischen Ansätze und [!DNL Target] können auch kombiniert werden, indem die Mboxes beibehalten und der JavaScript-Code in der Kopfzeile verwendet wird, um die [!DNL Recommendations]-Funktion für die anderen Elemente auf der Seite zu aktivieren. Um die volle [!DNL Target]-Funktionalität zu erhalten, möchten [!DNL Recommendations Classic]-Benutzer möglicherweise die alte Mbox löschen und verlassen sich ausschließlich auf [!DNL Target Recommendations].

Die Aktivität [!DNL Recommendations] in [!DNL Target] verbessert sich gegenüber [!DNL Recommendations Classic] in den folgenden Hauptbereichen.

## Empfehlungen als Angebot {#recs-as-offer}

Recommendations können in **[!UICONTROL A/B-Tests]** (einschließlich **[!UICONTROL der automatischen Zuordnungs-]** und **[!UICONTROL der automatischen Targeting]**) und **[!UICONTROL Erlebnis-Targeting]** (XT) eingeschlossen werden. Dies ermöglicht unter anderem das Testen und Targeting von Recommendations und Nicht-Recommendations-Inhalten innerhalb derselben Aktivität. Weitere Informationen finden Sie unter [Empfehlungen als Angebot](/help/main/c-recommendations/recommendations-as-an-offer.md).

## Kriterien {#criteria-comparison}

[!DNL Target Recommendations] enthält eine Kriterienbibliothek mit vorkonfigurierten Regelsätzen und Konfigurationen. In [!DNL Recommendations Classic] wurde jede Empfehlung manuell erstellt, indem ein Formular ausgefüllt und aus einer großen Liste von Regeln ausgewählt wurde. Wenn eine [!DNL Recommendations]-Aktivität erstellt wird, wird ein vorkonfigurierter Kriteriensatz ausgewählt. Benutzerdefinierte Empfehlungen können weiterhin erstellt werden, aber die Kriterienbibliothek enthält viele der gängigsten Konfigurationen, die vorkonfiguriert wurden, um den Prozess zu vereinfachen, und in denen die Sprache verwendet wird, die von Personen verstanden wird. Die vorkonfigurierten Kriterien können unverändert verwendet oder kopiert und bearbeitet werden, um spezifischen Anforderungen gerecht zu werden.

![Folie mit einer Kriterienkarte, „Up-Sell“, mit der Sprache, die von den Leuten verstanden wird, den Regeln und der Logik sowie der Konfiguration mit der Bezeichnung](assets/overview_criteria.png)

Kriterien werden nach vertikalen Märkten, Seitentypen und Implementierung vorkonfiguriert. Die Kriterien, die für die vertikale Einzelhandelsseite gelten, können beispielsweise auf einer Produktseite gefunden werden, auf der Produkte aus einer bestimmten Kategorie angezeigt werden (wie durch den Parameter `entity.categoryID` definiert).

Weitere Informationen zur Verwendung und Erstellung von Kriterien finden Sie unter [Kriterien](/help/main/c-recommendations/c-algorithms/algorithms.md).

## Workflow {#workflow-comparison}

Der Workflow [!DNL Recommendations] ist vereinfacht. Anstelle von komplizierten Formularen führt ein visueller Workflow durch die folgenden Schritte:

1. die Kriterien auszuwählen,
1. Wählen Sie ein vorkonfiguriertes [Design](/help/main/c-recommendations/c-design-overview/create-design.md#create-design) aus.
1. die resultierenden Empfehlungen in der Vorschau zu betrachten.

## Visuelle Vorschau {#visual-preview}

Empfehlungen können nach dem Einrichten in der Vorschau angezeigt werden. Alle erforderlichen Änderungen können vorgenommen werden, ohne die Empfehlungen auf der Seite zu erstellen und anschließend zu testen. Die Vorschau steht in [!DNL Target] zur Verfügung.

## Targeting {#targeting-comparison}

[!DNL Recommendations Classic] hatte sechs Zielgruppenbestimmungsoptionen. [!DNL Recommendations] Aktivitäten nutzen den gesamten Bereich von [!DNL Target] Targeting-Optionen. Eine Zielgruppe wird mithilfe von [!DNL Target] oder anderen [!DNL Adobe Experience Cloud] Zielgruppen (z. B. [!DNL Audience Manager] und [!DNL Analytics]) definiert. Der Prozentsatz der Aktivitätseinsteiger, die die einzelnen Designs sehen, und der Prozentsatz, der das Steuerelement sieht, werden dann ausgewählt.

![Flussdiagramm mit der Zielgruppe „Alle Besucher“, den Upsell-Kriterien, drei Designs mit jeweils 30 % Traffic und der Kontrollgruppe „Keine Empfehlung“](assets/overview_targeting.png)

## Berichterstellung {#reporting-comparison}

In [!DNL Target] bietet [!DNL Recommendations] ein verbessertes Reporting, das die Funktionen von [!DNL Target] und [!DNL Experience Cloud] nutzt. Anstatt nur die Steigerung anzuzeigen, die [!DNL Recommendations] im Vergleich zu den Ergebnissen ohne sie bietet, enthalten die Berichte vollständige Informationen zur Aktivität [!DNL Recommendations].

{{$include /help/_includes/do-not-localize/c-recommendations/ai-augmented-c-recommendations-faq-recommendations-classic-versus-recommendations-activities-target-premium.md}}
