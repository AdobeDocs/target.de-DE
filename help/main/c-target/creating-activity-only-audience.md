---
keywords: Zielgruppe; Zielgruppenregeln; Zielgruppe erstellen; Erstellen von Zielgruppen; nur Aktivität; nur Activity; adhoc
description: Erfahren Sie, wie Sie in Adobe Target Zielgruppen erstellen, die nur in einer Aktivität verwendet werden.
title: Erstellen einer Zielgruppe „Nur Aktivität“
feature: Audiences
role: User
level: Intermediate
exl-id: 5fe0507a-75d1-47bc-a941-8c8eeeaf3b75
TQID: https://experienceleague.adobe.com/IWQT8Lw7uXxY8znUlzOIB-92M2sdjvMj91Ut-gAvZVU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '499'
ht-degree: 15%
---
# Erstellen einer Zielgruppe „Nur Aktivität“ {#activity-only-audience}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie eine Zielgruppe erstellen, die nur in einer Aktivität verwendet wird, und was Sie bei der Arbeit mit Audiences, die nur in einer Aktivität verwendet werden, beachten sollten.

>[!ENDSHADEBOX]

Zielgruppen auf Aktivitätsbasis werden beim Erstellen einer Aktivität im angeleiteten dreistufigen Workflow [!DNL Adobe Target] erstellt. Diese Ad-hoc-Zielgruppen können innerhalb derselben Aktivität wiederverwendet werden, sie werden jedoch nicht in der **[!UICONTROL Zielgruppenbibliothek]** gespeichert, sodass sie von anderen Aktivitäten nicht verwendet werden können.

Zielgruppen „Nur Aktivität“ bieten die folgenden Vorteile:

* Sie sind nützlich, wenn eine Zielgruppe nur einmal benötigt wird. Sie verhindern, dass die **[!UICONTROL Zielgruppenbibliothek]** mit Zielgruppen überladen wird, die nie wieder verwendet werden.
* Sie sind nicht in der **[!UICONTROL Zielgruppenbibliothek]** sichtbar, sodass sie vor unerwünschten Änderungen durch andere Personen in der Organisation geschützt sind.

## Erstellen einer Zielgruppe „Nur Aktivität“ {#create}

Erstellen Sie eine Zielgruppe „Nur Aktivität“, wenn die Zielgruppe nur in einer Aktivität benötigt wird, sodass sie nicht in der **[!UICONTROL Zielgruppenbibliothek]** gespeichert wird und nicht von anderen Personen in der Organisation geändert werden kann.

1. Wählen Sie beim Erstellen einer [Aktivität](/help/main/c-activities/activities.md) auf der Seite **[!UICONTROL Zielgruppenbestimmung]** Ihre Zielgruppe aus und klicken Sie im Menü des rechten Fensterbereichs auf **[!UICONTROL Zielgruppe ersetzen]**.

   ![Option „Zielgruppe ersetzen“](assets/edit_audience.png)

1. Klicken Sie auf **[!UICONTROL Zielgruppe erstellen]**.

1. Klicken Sie auf **[!UICONTROL Nur diese Aktivität]**.

   ![Nur diese Aktivitätsoption](assets/activity-only-aud.png)

1. Geben Sie einen beschreibenden Namen für die Zielgruppe ein.

1. Ziehen Sie die gewünschten Attribute per Drag-and-Drop in den Audience Builder.

   Regeln ermöglichen es, die Zielgruppe auf eine Untergruppe der Site-Besucher zu beschränken. Jeder Regeltyp hat eigene Parameter. Weitere Informationen finden Sie unter [Kategorien für Zielgruppen](/help/main/c-target/c-audiences/c-target-rules/target-rules.md#get-started-categories).

1. Klicken Sie auf **[!UICONTROL Fertig]**.

## Zu beachten {#considerations}

Beachten Sie bei der Arbeit mit Audiences, die nur für Aktivitäten bestimmt sind, die folgenden Informationen.

### Wo Audiences nur für Aktivitäten erstellt werden {#where-created}

* Zielgruppen, die nur für Aktivitäten bestimmt sind, können im **[!UICONTROL Visual Experience Composer]** (VEC) oder im **[!UICONTROL formularbasierten Experience Composer]** erstellt werden. Diese Funktion ersetzt Verfeinerungsregeln in früheren Versionen von [!DNL Target].
* Verfeinerungen für vorhandene Aktivitäten werden in Zielgruppen „Nur Aktivität“ migriert.
* Der Typ einer Zielgruppe (nur Bibliothek oder Aktivität) kann nach dem Speichern der Zielgruppe nicht mehr geändert werden.

### Status und Sichtbarkeit {#status}

* Zielgruppen, die nur eine Aktivität enthalten, haben den Status **[!UICONTROL Verwendet]** oder **[!UICONTROL Nicht verwendet]**. Nicht verwendete Zielgruppen „Nur Aktivität“ werden angezeigt, bis die Aktivität gespeichert wird. Wenn eine Zielgruppe beim Speichern der Aktivität nicht verwendet wird, wird in einer Warnmeldung angegeben, dass nicht verwendete Zielgruppen, die nur für Aktivitäten verwendet werden, gelöscht werden.
* Die Details der Zielgruppendefinition können auf einer Popup-Karte angezeigt werden, auf die über die Zielgruppenauswahl zugegriffen werden kann, ohne die Zielgruppe zu öffnen.

### Kombinieren von Audiences und Ausschlussregeln {#combine-exclude}

* Mehrere Zielgruppen können [kombiniert](/help/main/c-target/combining-multiple-audiences.md#combine-audiences) werden, um Zielgruppen zu erstellen, die nur für Aktivitäten bestimmt sind.
* Ausschlussregeln werden von Zielgruppen, die nur auf Aktivitäten beschränkt sind, nicht unterstützt. Die folgenden Alternativen ermöglichen die Verwendung von Ausschlussregeln:

  * [Erstellen und verwenden Sie eine Bibliotheks-Zielgruppe](/help/main/c-target/c-audiences/create-audience.md) anstelle einer Zielgruppe, die nur für Aktivitäten vorgesehen ist.
  * [Mehrere](/help/main/c-target/combining-multiple-audiences.md#combine-audiences) (bis zu 20) Bibliotheks-Zielgruppen zu einer Zielgruppe nur für Aktivitäten kombinieren. Beim Kombinieren von Zielgruppen können die Regeln zum Ein- und Ausschließen in einzelnen Bibliotheks-Zielgruppen auch dann verwendet werden, wenn die kombinierte Zielgruppe als reine Aktivitäts-Zielgruppe gespeichert wird.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-creating-activity-only-audience.md}}
