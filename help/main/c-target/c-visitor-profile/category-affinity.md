---
keywords: Affinität; Kategorieaffinität
description: Erfahren Sie mehr über die Kategorieaffinität in [!DNL Adobe Target], die automatisch Kategorien erfasst, die ein Benutzer besucht, und dann die Affinität des Benutzers für die Kategorie berechnet, damit sie zielgerichtet und segmentiert werden kann.
title: Was ist Kategorieaffinität?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 9478a7fb-e4b5-46d9-be73-b72cb99c3e5e
TQID: https://experienceleague.adobe.com/B5H-MhD005gmDbRErDOmfifwk-WIsOubWUYpQagRKgU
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
source-wordcount: '961'
ht-degree: 16%
---
# Kategorieaffinität {#category-affinity}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie die Kategorieaffinität die Kategorien erfasst, die eine Besucherin oder ein Besucher ansieht, wie der Affinitätswert berechnet wird und wie Sie Besucherinnen und Besucher darauf basierend ansprechen können.

>[!ENDSHADEBOX]

Die Kategorieaffinitätsfunktion in [!DNL Adobe Target] erfasst automatisch die Kategorien einer Website, die ein Benutzer besucht, und berechnet dann die Affinität des Benutzers für jede Kategorie, damit sie zielgerichtet und segmentiert werden kann. Mit der Kategorieaffinität können Sie sicherstellen, dass Inhalte auf Besuchende ausgerichtet sind, die am ehesten auf diese Informationen reagieren.

## Verwendung der Kategorieaffinität {#when-to-use}

Die Aktivität eines Besuchers in einer Sitzung, z. B. welche Kategorie am häufigsten angezeigt wird, kann bei nachfolgenden Besuchen für die Zielgruppenbestimmung verwendet werden. Jede Kategorieseite, die eine Besucherin oder ein Besucher während einer Sitzung ansieht, wird erfasst, und die „Favoritenkategorie“ der Besucherin oder des Besuchers wird auf der Grundlage eines Neuigkeits- und Häufigkeitsmodells berechnet. Dann kann jedes Mal, wenn der Besucher zur Startseite zurückkehrt, der Hero-Bildbereich als Ziel ausgewählt werden, um Inhalte anzuzeigen, die sich auf die Lieblingskategorie dieses Benutzers beziehen.

Ein Online-Verkäufer von Musikinstrumenten möchte beispielsweise Verkaufsaktionen für Bassgitarren auf Besucher ausrichten, die bereits in der Vergangenheit Interesse an Gitarren geäußert haben. Mit der Kategorieaffinität können Angebote erstellt werden, die nur für Besucher mit dieser Kategorieaffinität angezeigt werden.

## Kategorieaffinitätsinformationen an [!DNL Target] übergeben {#pass-category-information}

Wenn ein Benutzer die Website besucht, werden für den Besucher spezifische Profilparameter in der Datenbank [!DNL Target] aufgezeichnet. Diese Daten sind an das Cookie des Nutzers gebunden. Ein nützlicher Parameter ist `user.categoryId`, ein Mbox-Parameter, der auf einer Produktseite zugewiesen wird. Wenn der Besucher weiter auf der Site surft oder für eine andere Sitzung zurückkehrt, können die Produktkategorien aufgezeichnet werden, die sich ein bestimmter Benutzer ansieht. Kategorieinformationen können auch aufgezeichnet werden, indem sie auf eine der folgenden Arten übergeben werden:

* Als Mbox-Parameter `user.categoryId` in jeder Mbox (einschließlich einer verschachtelten Mbox).
* Als URL-Parameter `user.categoryId`.
* In [!DNL Target] Seitenparametern mit einer globalen Mbox.

Weitere Informationen erhalten Sie bei Ihrem Kundenbetreuer.

Trennen Sie Kategorien durch ein Komma, um ein Element in mehrere Kategorien einzubeziehen. Beispiel:

* `user.categoryId=clothing,shoes,nike,running,nike clothing,nike shoes,nike running shoes`

Basierend auf der Häufigkeit und Häufigkeit der Besuche in den Produktkategorien wird die Kategorieaffinität (falls vorhanden) eines Benutzers aufgezeichnet. Kategorieaffinität kann verwendet werden, um Populationen für Aktivitäten auszuwählen.

Verwenden Sie `user.categoryAffinities[]` in einem Profilskript, um ein Array der Affinitäten zurückzugeben, die ein Besucher ausgefüllt hat. Weitere Informationen finden Sie unter [user.categoryAffinties unter Objekte und Methoden in Profilattributen](/help/main/c-target/c-visitor-profile/profile-parameters.md#objects).

>[!IMPORTANT]
>
>Das Attribut `user.categoryId`, das für den Kategorieaffinitätsalgorithmus verwendet wird, unterscheidet sich von dem Attribut `entity.categoryId`, das für die Produkt- und Inhaltsempfehlungen von [!DNL Adobe Target Recommendations] verwendet wird. `user.categoryId` ist erforderlich, um die Lieblingskategorie eines Benutzers zu verfolgen. `entity.categoryId` ist erforderlich, um Empfehlungen auf der Kategorie der aktuellen Seite oder des aktuellen Elements zu basieren. Übergeben Sie beide Werte an [!DNL Target], um beide Funktionen zu verwenden.

## Algorithmus der Kategorieaffinität {#algorithm}

Der Algorithmus für die Kategorieaffinität funktioniert wie folgt:

* Zehn Punkte für die erste angezeigte Kategorie
* Fünf Punkte für jede Kategorie, die nach dem ersten angeklickt wird
* Wenn auf eine neue Kategorie geklickt wird, wird 1 von allen zuvor angeklickten Kategorien subtrahiert
* Wenn eine Kategorie bereits angeklickt (angezeigt) wurde, wird beim erneuten Klicken 1 nicht von allen anderen Kategorien abgezogen
* Wenn auf eine sechste neue Kategorie geklickt wird, wird die als am niedrigsten eingestufte Kategorie der ersten fünf Kategorien aus der Berechnung entfernt
* Am Ende der Sitzung werden alle Werte durch 2 geteilt

>[!NOTE]
>
>Wenn innerhalb eines einzelnen Mbox-Aufrufs mehrere Kategorien übergeben werden, ist die Reihenfolge der Kategorien in `categoryAffinities` nicht garantiert. Eine beliebige Kategorie wird zuerst aufgezeichnet und erhält den Score 10.

### Beispiel: Kategorieaffinitäts-Algorithmus {#algorithm-example}

In der ersten Sitzung zeigt ein Benutzer die Kategorie `mens-clothing`, dann `accessories`, dann `jewelry`, dann `accessories` erneut an. Wenn die Sitzung beendet wird und der Benutzer später zur Website zurückkehrt, werden die Punktzahlen halbiert:

| Kategorie | Ergebnis am Ende der Sitzung | Berechnung | Ergebnis nach der Halbierung |
| --- | --- | --- | --- |
| `accessories` | 9 | +5 - 1 + 5 | 4.5 (9/2) |
| `mens-clothing` | 8 | +10 - 1 - 1 | 4 (8/2) |
| `jewelry` | 5 | +5 | 2.5 (5/2) |

In der nächsten Sitzung zeigt der Benutzer dann `jewelry`, `accessories`, `beauty`, `shoes` und `womens-clothing` in der richtigen Reihenfolge an. Wenn die Sitzung beendet wird und der Benutzer später zur Website zurückkehrt, werden die Punktzahlen erneut halbiert:

| Kategorie | Ergebnis am Ende der Sitzung | Berechnung | Ergebnis nach der Halbierung |
| --- | --- | --- | --- |
| `accessories` | 6.5 | 4,5 + 5 - 1 - 1 - 1 | 3.3 (6.5/2) |
| `womens-clothing` | 5 | +5 | 2.5 (5/2) |
| `jewelry` | 4.5 | 2,5 + 5 - 1 - 1 - 1 | 2.3 (4.5/2) |
| `shoes` | 4 | +5 - 1 | 2 (4/2) |
| `beauty` | 3 | +5 - 1 - 1 | 1.5 (3/2) |

Die Kategorie `mens-clothing` wird nach dem letzten Klick von `womens-clothing` als Kategorie mit der niedrigsten Bewertung mit einem Score von 1 (4 - 1 - 1 - 1) entfernt.

## Kategorieaffinität für das Targeting verwenden {#targeting}

Kategorieaffinität als Audience für das Targeting in einer Aktivität verwenden.

### Zielgruppe zur Verwendung der Kategorieaffinität erstellen {#create-audience}

Erstellen Sie die Zielgruppe, um Besucher basierend auf den Kategorien anzusprechen, die sie am häufigsten anzeigen.

1. Wählen Sie eine der folgenden Optionen:

   * **Neue Zielgruppe erstellen:** Klicken Sie in der Liste **[!UICONTROL Zielgruppen]** auf **[!UICONTROL Zielgruppe erstellen]**.
   * **Vorhandene Zielgruppe kopieren:** Bewegen Sie in der Liste **[!UICONTROL Zielgruppen]** den Mauszeiger über die gewünschte Zielgruppe und klicken Sie dann auf das Symbol **[!UICONTROL Kopieren]**. Die Kopie kann dann bearbeitet werden, um eine ähnliche Zielgruppe zu erstellen.

1. Geben Sie einen beschreibenden Namen für die Zielgruppe ein.

1. Klicken Sie auf **[!UICONTROL + Regel hinzufügen]** > **[!UICONTROL Besucherprofil]**.

1. Wählen Sie aus der Dropdownliste **[!UICONTROL Besucherprofil]** die Option **[!UICONTROL Kategorieaffinität]** aus.

   ![Besucherprofil > Kategorieaffinität](assets/affinity.png)

1. Select die gewünschte Kategorie: Favoritenkategorie, erste Kategorie, zweite Kategorie, dritte Kategorie, vierte Kategorie oder fünfte Kategorie. Die Optionen „Favoritenkategorie“ und „Erste Kategorie“ sind gleichwertig.

   ![Kategorieaffinität > Kategorie](assets/affinity-category.png)

1. Evaluator auswählen: Enthält (Groß-/Kleinschreibung nicht beachten), Enthält nicht (Groß-/Kleinschreibung nicht beachten) oder Gleich.

1. Geben Sie jeden neuen Wert in einer separaten Zeile an (z. B. „Schuhe„).

1. Klicken Sie auf **[!UICONTROL Speichern]**.

### Verwenden der Kategorieaffinitätszielgruppe in einer Aktivität {#use-in-activity}

Zielgruppen mit Kategorieaffinität können in jeder Aktivität verwendet werden. Wählen Sie während des angeleiteten dreistufigen Workflows im Schritt **[!UICONTROL Target]** die gewünschte Zielgruppe aus.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-category-affinity.md}}
