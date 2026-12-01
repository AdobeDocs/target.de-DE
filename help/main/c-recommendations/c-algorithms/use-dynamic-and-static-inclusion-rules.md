---
keywords: Einschlussregeln; Aufnahmekriterien; Empfehlungen; neue Kriterien erstellen; Promotion; Promotions; dynamischer Filter; dynamisch; leere Werte; Filterregel ignorieren; statischer Filter; Filtern nach Wert; Entitätsattributübereinstimmung; Profilattributübereinstimmung; Parameterübereinstimmung; Filtern nach Wert; statischer Filter
description: Erfahren Sie, wie Sie in [!DNL Target] Recommendations für Kriterien und Promotions Einschlussregeln erstellen.
title: Verwenden dynamischer und statischer Einschlussregeln
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=de#premium newtab=true" tooltip="Hier finden Sie Informationen zum Lieferumfang von Target Premium."
feature: Recommendations
role: User
level: Intermediate
mini-toc-levels: 3
exl-id: 49b20e75-ee55-4239-94a0-6d175e2d4811
TQID: 'https://experienceleague.adobe.com/PM9h863-uQWm3wrU7OVWfmnqQgyUGmF7QFpTUaAZuCQ'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 1a728b8cbedd47b1ecd6f3030d4853b444f5791b
workflow-type: tm+mt
source-wordcount: '2164'
ht-degree: 7%
---
# Verwenden dynamischer und statischer Einschlussregeln {#inclusion-rules}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie in [!DNL Adobe Target Recommendations] dynamische und statische Filterregeln zu Kriterien und Promotions hinzufügen.

>[!ENDSHADEBOX]

Einschlussregeln grenzen die Elemente ein, die in Empfehlungen angezeigt werden können. Sie werden für Kriterien und Promotions in [!DNL Adobe Target] mit dynamischen oder statischen Filterregeln erstellt. Der Prozess, die Anwendungsfälle und die Beispiele für sind bei Kriterien und Promotions ähnlich, sodass diese Seite beide abdeckt.

## Filterregeln hinzufügen {#add-filtering-rules}

Die folgenden Schritte fügen Kriterien eine Filterregel hinzu.

1. Beim [Erstellen von Kriterien](/help/main/c-recommendations/c-algorithms/create-new-algorithm.md#create-criteria) (**[!UICONTROL Recommendations]** > **[!UICONTROL Kriterien]** > **[!UICONTROL Kriterien erstellen]** > **[!UICONTROL Kriterien erstellen]**) klicken Sie unter **[!UICONTROL Einschlussregeln]** auf **[!UICONTROL Filterregel hinzufügen]**.

   ![Filterregel hinzufügen](/help/main/c-recommendations/c-algorithms/assets/add-fitering-rule.png)

1. Klicken Sie im Feld „Welchen anderen Regeln sollte die Empfehlung entsprechen?“ auf die Dropdown-Liste **[!UICONTROL Statischer Filter]** und wählen Sie dann die gewünschte Option aus.

   ![Dropdown-Liste „Statischer Filter“](/help/main/c-recommendations/c-algorithms/assets/dynamic-and-static.png)

   Die verfügbaren Optionen variieren je nach vertikalem Markt und Empfehlungsschlüssel.

Um eine Filterregel zu einer Promotion hinzuzufügen, wählen Sie **[!UICONTROL Nach Attribut bewerben]** beim [Erstellen der Promotion](/help/main/c-recommendations/t-create-recs-activity/adding-promotions.md) aus und klicken Sie dann auf **[!UICONTROL Filterregel hinzufügen]**.

## Filtertypen {#filter-types}

In den folgenden Abschnitten werden die Filteroptionen für **[!UICONTROL Dynamische Filterung]** und **[!UICONTROL Nach Wert filtern]** für Kriterien und Promotions beschrieben.

### Dynamische Filterung

Dynamische Einschlussregeln passen sich an den Besucher oder die Anfrage an, während statische Einschlussregeln feste Werte verwenden.

* Dynamische Einschlussregeln liefern Empfehlungen, indem sie ein -Attribut in einem Profilparameter des Benutzers oder in einem Mbox-Aufruf zuordnen.

  Beispielsweise kann eine Empfehlung des Typs „Beliebteste Kriterien“ erstellt werden. Aus dem Satz der zurückgegebenen Empfehlungen kann jede Empfehlung (in Echtzeit) anhand eines Attributs herausgefiltert werden, das übergeben wird, wenn der Benutzer auf eine Seite zugreift, auf der die Empfehlungen angezeigt werden.

* Es können beliebig viele dynamische Einschlussregeln erstellt werden. Die Einschlussregeln sind mit einem AND-Operator verknüpft, sodass alle Regeln erfüllt sein müssen, damit ein Element in einer Empfehlung enthalten ist.

Die folgenden Optionen stehen für die dynamische Filterung zur Verfügung:

| Dynamische Filteroption | Details |
| --- | --- |
| [**[!UICONTROL Entitätsattributübereinstimmung]**](/help/main/c-recommendations/c-algorithms/entity-attribute-matching.md) | Dynamisches Filtern durch Vergleichen eines Pools potenzieller empfohlener Elemente mit einem bestimmten Element, mit dem der Besucher interagiert hat.<P>Verwenden Sie **[!UICONTROL Übereinstimmung der Entitätsattribute]**, um Empfehlungen anzuzeigen, die für den Besucher am wahrscheinlichsten interessant sind, z. B. die Lieblingsmarke des Besuchers. |
| [**[!UICONTROL Profilattributübereinstimmung]**](/help/main/c-recommendations/c-algorithms/profile-attribute-matching.md) | Dynamisches Filtern durch Vergleichen von Elementen (Entitäten) mit einem Wert im Profil des Besuchers.<P>Verwenden Sie **[!UICONTROL Übereinstimmung der Profilattribute]**, um Empfehlungen anzuzeigen, die mit einem im Profil des Besuchers gespeicherten Wert übereinstimmen, z. B. Größe oder Lieblingsmarke. |
| [**[!UICONTROL Parameterübereinstimmung]**](/help/main/c-recommendations/c-algorithms/parameter-matching.md) | Dynamisches Filtern durch Vergleichen von Elementen (Entitäten) mit einem Wert in der Anfrage (API oder Mbox).<P>Verwenden Sie **[!UICONTROL Parameterübereinstimmung]**, um Inhalte zu empfehlen, die mit den Seitenparametern oder den Parametern des Besuchers übereinstimmen, z. B. Geräteabmessungen oder Geografie. |

### Nach Wert filtern

Statische Regeln beschränken, welche Elemente in der Empfehlung enthalten sind, anstatt Sammlungen zu verwenden. Die folgende Option ist zum Filtern nach Wert verfügbar:

| Option „Nach Wert filtern“ | Details |
| --- | --- |
| [**[!UICONTROL Statischer Filter]**](/help/main/c-recommendations/c-algorithms/static-value.md) | Filtert nach einem oder mehreren statischen Werten, die manuell eingegeben werden. |

## Verfügbare Operatoren {#operators}

Die folgenden Beispiele zeigen, wie dynamische Promotions und Ausschlüsse für das Marketing verwendet werden können.

>[!NOTE]
>
>Die „list“-Operatoren erfordern, dass sowohl die Entitäten als auch die Profilattribute als Arrays gespeichert werden. Eine kommagetrennte Liste funktioniert nicht.

| Benutzerin oder Benutzer | Verfügbar in | Beispiele |
|--- |--- |--- |
| **[!UICONTROL ist gleich einem von]** | **[!UICONTROL Übereinstimmung der Entitätsattribute]**, **[!UICONTROL Übereinstimmung der Profilattribute]**, **[!UICONTROL Parameterübereinstimmung]** und **[!UICONTROL Statischer Filter]** | Wenn ein Besucher ein Element auf der Website anzeigt (z. B. ein Produkt, einen Artikel oder einen Film), können dynamische Promotions, die den Operator „Gleich“ verwenden, andere Elemente über Folgendes bewerben:<ul><li>Dieselbe Marke</li><li>Dieselbe Kategorie</li><li>Dieselbe Kategorie UND von der Hausmarke</li><li>Selber Store</li></ul> |
| **[!UICONTROL Ist keines von]** | **[!UICONTROL Übereinstimmung der Entitätsattribute]**, **[!UICONTROL Übereinstimmung der Profilattribute]**, **[!UICONTROL Parameterübereinstimmung]** und **[!UICONTROL Statischer Filter]** | Wenn ein Besucher ein Element auf der Website anzeigt (z. B. ein Produkt, einen Artikel oder einen Film), können dynamische Promotions, die den Operator &quot;**[!UICONTROL ist nicht gleich eines von]**&quot; verwenden, andere Elemente über Folgendes bewerben:<ul><li>Eine andere Fernsehserie</li><li>Ein anderes Genre</li><li>Eine andere Produktreihe</li><li>Eine andere Stil-ID</li></ul> |
| **[!UICONTROL ist größer oder gleich einem von]** | **[!UICONTROL Übereinstimmung der Entitätsattribute]**, **[!UICONTROL Übereinstimmung der Profilattribute]**, **[!UICONTROL Parameterübereinstimmung]** und **[!UICONTROL Statischer Filter]** | Wenn ein Besucher ein Element auf der Website anzeigt (z. B. ein Produkt), kann der Operator &quot;**[!UICONTROL &quot; größer oder gleich einem von]** anderen Elementen bewerben, die:<ul><li>Kosten gleich oder sind teurer</li></ul> |
| **[!UICONTROL ist kleiner oder gleich einem von]** | **[!UICONTROL Übereinstimmung der Entitätsattribute]**, **[!UICONTROL Übereinstimmung der Profilattribute]**, **[!UICONTROL Parameterübereinstimmung]** und **[!UICONTROL Statischer Filter]** | Wenn ein Besucher ein Element auf der Website anzeigt (z. B. ein Produkt), kann der Operator &quot;**[!UICONTROL &quot; alle oder weniger von]** Elementen bewerben, die:<ul><li>Die Kosten sind gleich oder billiger</li></ul> |
| **[!UICONTROL enthält beliebige von]** | **[!UICONTROL Übereinstimmung der Entitätsattribute]**, **[!UICONTROL Übereinstimmung der Profilattribute]**, **[!UICONTROL Parameterübereinstimmung]** und **[!UICONTROL Statischer Filter]** | Wenn ein Besucher ein Element auf der Website anzeigt (z. B. ein Produkt), kann der Operator &quot;**[!UICONTROL enthält beliebige von]**&quot; andere Elemente weiterleiten, die:<ul><li>Titel enthält dieselbe Marke</li></ul> |
| **[!UICONTROL enthält keinen von]** | **[!UICONTROL Übereinstimmung der Entitätsattribute]**, **[!UICONTROL Übereinstimmung der Profilattribute]**, **[!UICONTROL Parameterübereinstimmung]** und **[!UICONTROL Statischer Filter]** | Wenn ein Besucher ein Element auf der Website anzeigt (z. B. ein Produkt), kann der Operator &quot;**[!UICONTROL &quot; keines von]** enthalten, andere Elemente weiterleiten, die:<ul><li>Titel enthält kein Schimpfwort</li></ul> |
| **[!UICONTROL Beginnt mit einem von]** | **[!UICONTROL Übereinstimmung der Entitätsattribute]**, **[!UICONTROL Übereinstimmung der Profilattribute]**, **[!UICONTROL Parameterübereinstimmung]** und **[!UICONTROL Statischer Filter]** | Wenn ein Besucher ein Element auf der Website anzeigt (z. B. ein Produkt), kann der Operator &quot;**[!UICONTROL &quot; mit einem von]** beginnen, andere Elemente weiterleiten, die:<ul><li>Produktname beginnt mit iPhone</li></ul> |
| **[!UICONTROL Endet mit einem von]** | **[!UICONTROL Übereinstimmung der Entitätsattribute]**, **[!UICONTROL Übereinstimmung der Profilattribute]**, **[!UICONTROL Parameterübereinstimmung]** und **[!UICONTROL Statischer Filter]** | Wenn ein Besucher ein Element auf der Website anzeigt (z. B. ein Produkt), endet &quot;**[!UICONTROL mit einem von]**&quot;-Operator, der andere Elemente weiterleiten kann, die:<ul><li>Der Inhalt endet mit EN, was die englische Sprache angibt</li></ul> |
| **[!UICONTROL liegt zwischen]** | **[!UICONTROL Übereinstimmung der Entitätsattribute]**, **[!UICONTROL Übereinstimmung der Profilattribute]** und **[!UICONTROL Parameterübereinstimmung]** | Wenn ein Besucher ein Element auf der Website anzeigt (z. B. ein Produkt, einen Artikel oder einen Film), können dynamische Promotions, die den Operator &quot;**[!UICONTROL is between]**&quot; verwenden, für andere Elemente werben, die:<ul><li>teurer</li><li>Weniger teuer</li><li>Kosten plus oder minus 30 %</li><li>Spätere Folgen in derselben Staffel</li><li>Vorherige Bücher in einer Reihe</li></ul> |
| **[!UICONTROL Liste enthält ein Element in]** (Liste rechts) | **[!UICONTROL Profilattributübereinstimmung]** und **[!UICONTROL Parameterübereinstimmung]** | Wenn bei der Zuordnung von Profilattributen ein Besucher ein Element auf der Website anzeigt (z. B. ein Produkt, einen Artikel oder einen Film), kann die **[!UICONTROL Liste ein Element in]** enthalten. Der Operator kann andere Elemente weiterleiten, die:<ul><li>Verfügbar in der Geografie des Besuchers</li></ul>**Beispiel**: Empfehlen Sie Elemente, die nur im geografischen Bereich des Besuchers verfügbar sind.<P>Die Filterregel könnte wie folgt aussehen:<P>`availableGeographies list contains an item in user.currentGeography`<P>**Hinweis**: Wenn dieser Operator verwendet wird, wird eine Liste auf der [rechten Seite](#caveats) der Regel erwartet. |
| **[!UICONTROL Liste enthält kein Element in]** (Liste rechts) | **[!UICONTROL Profilattributübereinstimmung]** und **[!UICONTROL Parameterübereinstimmung]** | Wenn ein Besucher bei der Zuordnung von Profilattributen ein Element auf der Website anzeigt (z. B. ein Produkt, einen Artikel oder einen Film), enthält die **[!UICONTROL Liste kein Element im]**-Operator und kann andere Elemente ausschließen, die:<ul><li>In der Liste der letzten zehn Elemente, die der Besucher angezeigt hat</li></ul>**Beispiel**: Elemente, die der Besucher kürzlich angesehen und an denen er kein Interesse gezeigt hat, werden nicht beworben.<P>Die Filterregel könnte wie folgt aussehen:<P>`id is not contained in list user.lastViewedItems`<P>**Hinweis**: Wenn dieser Operator verwendet wird, wird eine Liste auf der [rechten Seite](#caveats) der Regel erwartet. |
| **[!UICONTROL Liste enthält ein Element in]** (Listen auf beiden Seiten) | **[!UICONTROL Übereinstimmung der Entitätsattribute]**, **[!UICONTROL Übereinstimmung der Profilattribute]** und **[!UICONTROL Parameterübereinstimmung]** | Wenn bei der Zuordnung von Profilattributen ein Besucher ein Element auf der Website aufruft (z. B. ein Sportereignis oder ein Konzert), kann der Operator &quot;**[!UICONTROL list enthält ein Element in]**&quot; andere Elemente bewerben, die:<ul><li>Einer der Lieblingsmannschaften des Besuchers zugeordnet</li></ul>**Beispiel**: Empfehlen Sie Spiele, die einem der Lieblingsteams des Besuchers zugeordnet sind.<P>Die Filterregel könnte wie folgt aussehen:<P>`teamsPlaying list contains an item in user.favoriteTeams`<P>**Hinweis**: Wenn dieser Operator verwendet wird, wird auf [beiden Seiten](#caveats) der Regel eine Liste erwartet. |
| **[!UICONTROL Liste enthält kein Element in]** (Listen auf beiden Seiten) | **[!UICONTROL Übereinstimmung der Entitätsattribute]**, **[!UICONTROL Übereinstimmung der Profilattribute]** und **[!UICONTROL Parameterübereinstimmung]** | Wenn ein Besucher bei der Parameterübereinstimmung ein Element auf der Website anzeigt (z. B. ein Produkt, einen Artikel oder einen Film), enthält die **[!UICONTROL Liste kein Element im]**-Operator und kann andere Elemente ausschließen, die:<ul><li>In einer Liste verbotener Typen enthalten</li></ul>**Beispiel**: Elemente, die nur für erwachsene Besucher verfügbar sind, wie Tabak und Alkohol, sind ausgeschlossen.<P>Die Filterregel könnte wie folgt aussehen:<P>`itemType is not contained in list mbox.prohibitedTypes`<P>**Hinweis**: Wenn dieser Operator verwendet wird, wird auf [beiden Seiten](#caveats) der Regel eine Liste erwartet. |
| **[!UICONTROL Liste enthält alle Elemente in]** | **[!UICONTROL Übereinstimmung der Entitätsattribute]**, **[!UICONTROL Übereinstimmung der Profilattribute]** und **[!UICONTROL Parameterübereinstimmung]** | Wenn bei der Zuordnung von Profilattributen ein Besucher ein Element auf der Website aufruft (z. B. eine Stellenausschreibung oder ein Rezept), kann der Operator &quot;**[!UICONTROL Liste enthält alle Elemente in]**&quot; andere Elemente hochstufen, die:<ul><li>Eine Reihe von Fähigkeiten einschließen</li><li>Eine Reihe erforderlicher Inhaltsstoffe einschließen</li></ul>**Beispiel 1**: Ein Besucher verfügt über bestimmte Fähigkeiten (Java, C++ und HTML). Die Elemente im Katalog sind Aufträge mit den erforderlichen Kenntnissen (Java und HTML). Das Besucherprofil muss alle erforderlichen Fähigkeiten enthalten, bevor der Auftrag dem Besucher empfohlen wird.<P>Die Filterregel könnte wie folgt aussehen:<P>`profile.jobSeekerSkills contains all items in entity.requiredSkills`<P>**Beispiel 2**: Ein Benutzer hat eine Liste von Speisekammer-Inhaltsstoffen. Das Rezept enthält eine Liste der erforderlichen Zutaten. Das Besucherprofil muss alle erforderlichen Zutaten enthalten, bevor das Rezept dem Besucher empfohlen wird.<P>Die Filterregel könnte wie folgt aussehen:<P>`profile.ingredientsInPantry contains all items in recipe.ingredientsRequired`<P>**Hinweis**: Wenn dieser Operator verwendet wird, wird auf [beiden Seiten](#caveats) der Regel eine Liste erwartet. |
| **[!UICONTROL Liste enthält nicht alle Elemente in]** | **[!UICONTROL Übereinstimmung der Entitätsattribute]**, **[!UICONTROL Übereinstimmung der Profilattribute]** und **[!UICONTROL Parameterübereinstimmung]** | Wenn bei der Zuordnung von Entitätsattributen ein Besucher ein Element auf der Website anzeigt (z. B. ein Sportereignis oder ein Konzert), enthält die **[!UICONTROL Liste nicht alle Elemente im]**-Operator, um andere Elemente zu bewerben, die:<ul><li>Keine Gruppe von Teams einschließen</li></ul>**Beispiel**: Ein Sportereignis umfasst zwei Teams. Das Profil des Besuchers gibt an, dass dieser Besucher keine Spiele für diese Teams anzeigen möchte. Daher darf ein Spiel nicht empfohlen werden, wenn diese Teams spielen.<P>Die Filterregel könnte wie folgt aussehen:<P>`profile.leastfavoriteTeams does not contain all items in entity.teamsPlaying`<P>**Hinweis**: Wenn dieser Operator verwendet wird, wird auf [beiden Seiten](#caveats) der Regel eine Liste erwartet. |

## Verarbeiten leerer Werte {#empty-values}

Es stehen mehrere Optionen zur Verfügung, um leere Werte beim Filtern nach **[!UICONTROL Übereinstimmung der Entitätsattribute]**, **[!UICONTROL Übereinstimmung der Profilattribute]** und **[!UICONTROL Übereinstimmung der Parameter]** für Kriterien und Promotions zu verarbeiten.

Zuvor wurden bei einem leeren Wert keine Ergebnisse zurückgegeben. Die Dropdown-Liste „Wenn *x* leer ist“ gibt die Aktion an, die ausgeführt werden soll, wenn die Kriterien leere Werte aufweisen, wie in der folgenden Abbildung dargestellt:

![Leere Wertoptionen](/help/main/c-recommendations/c-algorithms/assets/empty_value.png)

Um die gewünschte Aktion auszuwählen, bewegen Sie den Mauszeiger über das Zahnradsymbol ( ![Zahnradsymbol](/help/main/c-recommendations/c-algorithms/assets/icon_gear.png) ) und wählen Sie dann die gewünschte Aktion aus:

| Aktion | Verfügbar für | Details |
|--- |--- |--- |
| **[!UICONTROL Diese Filterregel ignorieren]** | **[!UICONTROL Profilattributübereinstimmung]** und **[!UICONTROL Parameterübereinstimmung]** | Diese Aktion ist der Standard für **[!UICONTROL Profilattributübereinstimmung]** und **[!UICONTROL Parameterübereinstimmung]**.<P>Die Regel wird ignoriert. Wenn es beispielsweise drei Filterregeln gibt und die dritte Regel keine Werte übergibt, kann die dritte Regel mit den leeren Werten ignoriert werden, anstatt keine Ergebnisse zurückzugeben. |
| **[!UICONTROL Keine Ergebnisse für diese Kriterien anzeigen]**<P>(Nur Kriterien) | **[!UICONTROL Übereinstimmung der Entitätsattribute]**, **[!UICONTROL Übereinstimmung der Profilattribute]** und **[!UICONTROL Parameterübereinstimmung]** | Diese Aktion ist der Standard für **[!UICONTROL Übereinstimmung der Entitätsattribute]**.<P>Mit dieser Aktion wurden leere Werte von [!DNL Target] behandelt, bevor diese Option hinzugefügt wurde: Für diese Kriterien werden keine Ergebnisse angezeigt. |
| **[!UICONTROL Keine Elemente hochstufen]**<P>(Nur Promotions) | **[!UICONTROL Übereinstimmung der Entitätsattribute]**, **[!UICONTROL Übereinstimmung der Profilattribute]** und **[!UICONTROL Parameterübereinstimmung]** | Diese Aktion ist der Standard für **[!UICONTROL Übereinstimmung der Entitätsattribute]**.<P>Mit dieser Aktion wurden leere Werte von [!DNL Target] verarbeitet, bevor diese Option hinzugefügt wurde: Für diese Promotion werden keine Ergebnisse angezeigt. |
| **[!UICONTROL Einen statischen Wert verwenden]** | **[!UICONTROL Übereinstimmung der Entitätsattribute]**, **[!UICONTROL Übereinstimmung der Profilattribute]** und **[!UICONTROL Parameterübereinstimmung]** | Ein statischer Wert kann verwendet werden, wenn ein Wert leer ist. |

## Einschränkungen {#caveats}

>[!IMPORTANT]
>
>Verschiedene Datentypattribute sind in dynamischen Kriterien oder Promotions zur Laufzeit möglicherweise nicht mit den Operatoren „ist gleich“ und „ist nicht gleich“ kompatibel. Wenn die linke Seite vordefinierte Attribute oder benutzerdefinierte Attribute enthält, wählen Sie sorgfältig **[!UICONTROL Wert]**, **[!UICONTROL Spanne]**, **[!UICONTROL Inventar]** und **[!UICONTROL Umgebung]** auf der rechten Seite.

![Linke und rechte Seiten einer Filterregel](/help/main/c-recommendations/c-algorithms/assets/left_right.png)

Die folgende Tabelle zeigt kompatible Regeln und Regeln, die zur Laufzeit möglicherweise nicht kompatibel sind:

| Kompatible Regeln | Potenziell inkompatible Regeln |
|--- |--- |
| value - ist zwischen - 90 % und 110 % des aktuellen Elements - salesValue | salesValue - ist zwischen - 90 % und 110 % des aktuellen Elements - value |
| value - ist zwischen - 90 % und 110 % des aktuellen Elements - value | clearancePrice - ist zwischen - 90 % und 110 % des aktuellen Elements - margin |
| margin - ist zwischen - 90 % und 110 % des aktuellen Elements - margin | storeInventory - gleich - dem aktuellen Element - inventory |
| inventory - gleich - dem aktuellen Element - inventory |  |

{{$include /help/_includes/do-not-localize/c-recommendations/ai-augmented-c-algorithms-use-dynamic-and-static-inclusion-rules.md}}
