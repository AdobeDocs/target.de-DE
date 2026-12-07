---
keywords: Targeting; Zielkategorien; Targeting-Bedingungen; Zielgruppenmanager; benutzerdefinierte Profilparameter; Besucherprofil; benutzerdefinierte Benutzerparameter; Zielregeln
description: Erfahren Sie, wie Sie Kategorien (wie Browser, Geografie, Netzwerk, Betriebssystem, Besucherprofil) verwenden können, um Inhalte anzusprechen.
title: Erste Schritte mit Kategorien für Zielgruppen
feature: Audiences
role: User
level: Beginner
exl-id: 37d6435d-4139-47c5-a871-6595e089d052
TQID: https://experienceleague.adobe.com/gdwPSImsbXfvaX2Z4bL9-hGyLwo0b0q-At0fokUfYN8
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: fcc3eaa6fcd6182dba6efeb475fff9b44375b3fd
workflow-type: tm+mt
source-wordcount: '431'
ht-degree: 11%
---
# Erste Schritte mit Kategorien für Zielgruppen {#get-started-categories}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Besucher mit den Kategorien von Audience Builder ansprechen, wie Regeln kombiniert werden und wie Sie die Liste der Zielgruppen durchsuchen und sortieren können.

>[!ENDSHADEBOX]

[!DNL Adobe Target] kann auf eines von mehreren Kategorieattributen abzielen. Um Targeting-Regeln (oder -Gruppen) für jedes Attribut zu erstellen, ziehen Sie die gewünschten Attribute per Drag-and-Drop in den Audience Builder-Bereich.

![Attribute für Zielgruppen](/help/main/c-target/c-audiences/assets/attributes.png)

Bei Auswahl einer bestimmten Kategorie können eine oder mehrere Zielgruppenbestimmungsbedingungen angewendet werden. Definieren Sie beispielsweise in der Kategorie **[!UICONTROL Geo]** eine Regel wie City=San Francisco. Nachdem eine Regel erstellt wurde, klicken Sie auf **[!UICONTROL Fertig]**. Neben dem Zielgruppenbestimmungs-Link wird für die jeweilige Ebene eine Zusammenfassung der Regel angezeigt.

## Kombinieren von Bedingungen und Regeln {#combine-rules}

Eine Regel kann verfeinert werden, indem weitere Bedingungen hinzugefügt oder zusätzliche Regeln in anderen Kategorien erstellt werden:

* **Mehrere Werte in einer Kategorie:** Durch das Hinzufügen mehrerer Werte wird eine OR-Bedingung erstellt. Für den Besucher muss nur einer dieser Werte zutreffen, um die Targeting-Bedingung zu erfüllen. Für UND-Bedingungen desselben Parameters erstellen Sie ein benutzerspezifisches Ausdrucksziel.
* **Regeln kategorieübergreifend:** Die kategorieübergreifend erstellten Regeln werden mit dem AND-Operator kombiniert. Um beispielsweise nur Firefox-Benutzer aus San Francisco anzusprechen, die über Google auf die Website zugreifen, legen Sie die Kategorie **[!UICONTROL Geo]** auf die Zielgruppe für Benutzer aus San Francisco, die Kategorie **[!UICONTROL Browser]** auf die Zielgruppe für Benutzer fest, die Firefox verwenden, und die Kategorie **[!UICONTROL Traffic-Quellen]** auf die Zielgruppe für Benutzer, die aus **[!UICONTROL Von Google]** kommen. Um komplexe Zielgruppenbestimmungsregeln zu erstellen, die OR-Vorgänge kategorieübergreifend enthalten, erstellen Sie ein Ausdrucksziel.

## Zielgruppenprofilparameter {#profile-parameters}

Benutzerdefinierte Profilparameter und `user.` Parameter können ebenfalls als Ziel ausgewählt werden. Wenn Sie eine Zielgruppe hinzufügen, ziehen Sie **[!UICONTROL Besucherprofil]** per Drag-and-Drop und wählen Sie dann den Parameter aus, der für die Zielgruppenaktivität verwendet werden soll. Wenn der gewünschte Parameter nicht angezeigt wird, wurde der Parameter nicht von einer Mbox ausgelöst.

## Liste der Zielgruppen durchsuchen und sortieren {#search-sort}

Verwenden Sie das Suchfeld, um die Liste **[!UICONTROL Zielgruppen]** zu durchsuchen. Eine Suche kann einen beliebigen Teil eines Zielgruppennamen oder eine bestimmte Zeichenfolge in Anführungszeichen verwenden.

Die Liste **[!UICONTROL Zielgruppe]** kann nach Zielgruppenname oder nach dem Datum ihrer letzten Änderung sortiert werden. Um nach Name oder Datum zu sortieren, klicken Sie auf die Spaltenüberschrift und wählen Sie dann aus, um die Zielgruppen in auf- oder absteigender Reihenfolge anzuzeigen.

## Schulungsvideo {#training-video}

+++ Erstellen von Zielgruppen

Dieses Video enthält Informationen zur Verwendung von Zielgruppenkategorien:

* Erstellen von Zielgruppen
* Festlegen von Zielgruppenkategorien

>[!VIDEO](https://video.tv.adobe.com/v/3507777?captions=ger)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-target-rules.md}}
