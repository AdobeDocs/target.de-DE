---
keywords: Zielgruppe; Zielgruppenregeln; Zielgruppe erstellen; Erstellen von Zielgruppen
description: Erfahren Sie, wie Sie benutzerdefinierte Zielgruppen erstellen und in der [!DNL Adobe Target] [!UICONTROL Zielgruppen]-Bibliothek speichern, um sie in Aktivitäten zu verwenden.
title: Wie erstelle ich Zielgruppen?
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 59057461-d958-4d38-9725-53aacbe1f7eb
TQID: https://experienceleague.adobe.com/-t5UqbGCl2EwCyScCq1B8X9bWxQQYWSd0e7RBoUoYQg
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '544'
ht-degree: 18%
---
# Erstellen von Zielgruppen in [!DNL Target] {#create-audience}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Zielgruppenregeln funktionieren und wie Sie eine Zielgruppe erstellen, oder kopieren Sie eine vorhandene und speichern Sie sie in der Bibliothek **[!UICONTROL Zielgruppen]**.

>[!ENDSHADEBOX]

Benutzerdefinierte Zielgruppen, die in der Bibliothek [!DNL Adobe Target] **[!UICONTROL Zielgruppen]** gespeichert sind, können in jeder Aktivität wiederverwendet werden. Eine vorhandene Zielgruppe kann auch kopiert und bearbeitet werden, um eine ähnliche Zielgruppe zu erstellen. Mehrere Zielgruppen können [kombiniert werden](/help/main/c-target/combining-multiple-audiences.md).

## Funktionsweise von Zielgruppenregeln {#audience-rules}

Zielgruppen werden durch Regeln definiert, die bestimmen, wer in eine [!DNL Target]-Aktivität eingeschlossen und wer davon ausgeschlossen wird. Eine Zielgruppendefinition kann mehrere Regeln enthalten, wobei die einzelnen Regeln wiederum mehrere Parameter aufweisen können. Komplexe Zielgruppendefinitionen verwenden die booleschen Operatoren AND und OR zum Kombinieren von Regeln und Parametern, wodurch eine detaillierte Steuerung darüber erfolgt, welche Site-Besucher als Aktivitätseintritte gezählt werden.

| Operator | Ein potenzielles Zielgruppenmitglied wird als Teilnehmer einbezogen, wenn | Beispiel |
| --- | --- | --- |
| UND | Der Besucher erfüllt *alle* definierten Bedingungen. | Mit einer Betriebssystemregel UND einer Browser-Regel werden nur Besucher in die Aktivität aufgenommen, die sowohl das definierte Betriebssystem *als auch* den definierten Browser verwenden. |
| ODER- | Der Besucher erfüllt *eine beliebige* einzelne definierte Bedingung. | Da mehrere mobile Regeln über ODER verbunden sind, werden Besucher, die *eines* der definierten Kriterien erfüllen, in die Aktivität aufgenommen. |

Beide booleschen Operatoren können gemischt werden, um komplexe Regeln zu erstellen. Operatoren auf derselben Regelebene müssen jedoch übereinstimmen. Die Benutzeroberfläche wendet automatisch den richtigen Operator an.

Die folgende Regel zielt beispielsweise auf Besucher ab, die [!DNL Chrome] *oder* [!DNL Firefox] auf einem [!DNL Windows]-Computer verwenden:

![Zielgruppe erstellen](assets/audience_create.png)

>[!NOTE]
>
>Achten Sie darauf, dass Ihre Regeln nicht alle Mitglieder der Zielgruppe ausschließen. Beispielsweise ist es nicht möglich, dass jemand eine Seite besucht, indem er [!DNL Chrome] *und* [!DNL Firefox] gleichzeitig verwendet.

## Erstellen von Zielgruppen {#create}

Erstellen Sie eine Zielgruppe, um einmal zu definieren, wer ein Erlebnis sehen soll, und um diese Definition in anderen Aktivitäten aus der **[!UICONTROL Zielgruppen]**-Bibliothek wiederzuverwenden.

1. Klicken Sie in der oberen Menüleiste auf **[!UICONTROL Zielgruppen]**.

   ![Audiences_List-Bild](assets/audiences_list.png)

1. Wählen Sie aus der Liste **[!UICONTROL Zielgruppen]** eine der folgenden Optionen aus:

   * **Neue Zielgruppe erstellen:** Klicken Sie auf **[!UICONTROL Zielgruppe erstellen]**.
   * **Vorhandene Zielgruppe kopieren:** Klicken Sie auf das Symbol **[!UICONTROL Mehr Aktionen]** ( Symbol ![Mehr Aktionen](/help/main/assets/icons/MoreSmallListVert.svg) ), damit die Zielgruppe kopiert werden kann, und klicken Sie dann auf **[!UICONTROL Duplizieren]**. Die Kopie kann dann bearbeitet werden, um eine ähnliche Zielgruppe zu erstellen.

1. Geben Sie einen eindeutigen, beschreibenden Zielgruppennamen und eine optionale Beschreibung ein. Zielgruppennamen müssen die folgenden Regeln befolgen:

   | Regel | Zeichen |
   | --- | --- |
   | Namen dürfen nicht mit beginnen. | `=  +  -  !  @` |
   | Namen dürfen keine der folgenden Zeichenfolgen enthalten | `;=  ;+  ;-  ;@  ,=  ,+  ,-  ,@  ["  "]  ['  ]'` |

1. Ziehen Sie die gewünschten Attribute per Drag-and-Drop aus der Liste **[!UICONTROL Attribute]** auf der linken Seite in den Bereich Audience Builder .

   ![Attribute per Drag-and-Drop verschieben](assets/drag-attribute.png)

   Jeder Regeltyp hat eigene Parameter. Weitere Informationen finden Sie unter [Kategorien für Zielgruppen](/help/main/c-target/c-audiences/c-target-rules/target-rules.md#get-started-categories).

1. Definieren Sie die Regelparameter.

   Die folgende Zielgruppe richtet sich beispielsweise an Besucher aus Utah, die das Betriebssystem [!DNL Macintosh] verwenden.

   ![Utah-/Macintosh-Zielgruppe](assets/adience-builder.png)

1. (Optional) Fahren Sie mit dem Hinzufügen und Definieren der gewünschten Attribute fort.

   Um einen weiteren Container zu erstellen, klicken Sie auf **[!UICONTROL Container hinzufügen]** oder ziehen Sie ein anderes Attribut in den Audience Builder-Bereich. Stellen Sie dann den Operator (UND oder ODER) in der Dropdown-Liste ein.

1. Klicken Sie auf **[!UICONTROL Fertig]**.

   Neu erstellte Zielgruppen werden erst nach einigen Sekunden Verarbeitungszeit in der Liste angezeigt. Wenn die Zielgruppe nicht sofort angezeigt wird, suchen Sie danach oder aktualisieren Sie die Liste.

## Schulungsvideo {#training-video}

+++ Erstellen von Zielgruppen

Dieses Video enthält Informationen zum Erstellen von Zielgruppen:

* Erstellen von Zielgruppen
* Festlegen von Zielgruppenkategorien

>[!VIDEO](https://video.tv.adobe.com/v/3507777?captions=ger)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-create-audience.md}}
