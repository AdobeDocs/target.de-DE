---
keywords: Zielgruppe; Zielgruppenregeln; Zielgruppe erstellen; Erstellen von Zielgruppen; Zielgruppentargeting; Zielgruppenberichterstellung; Zielgruppenbericht; Segment; benutzerdefinierte Profilparameter; Zielgruppendefinition; Zielgruppenliste
description: Erfahren Sie, wie Sie Zielgruppen in [!DNL Adobe Target] verwenden.
title: Wie verwende ich die Audience-Liste?
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 7af7f101-f550-4fdc-bcd9-90e4107b0415
TQID: https://experienceleague.adobe.com/nILXQc8jdwte7CL1S0v7NDmyeh72N8yeI-gwBP2wz8g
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
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: e779571d172abdb677f6deaa92b790a422097fda
workflow-type: tm+mt
source-wordcount: '1039'
ht-degree: 22%
---
# Erste Schritte mit dem Erstellen von Zielgruppen

Zielgruppen in [!DNL Adobe Target] bestimmen, wer Inhalte und Erlebnisse in einer zielgerichteten Aktivität sieht.

Zielgruppen werden überall dort eingesetzt, wo Targeting zur Verfügung steht. Beim Targeting einer Aktivität stehen die folgenden Optionen zur Verfügung:

* Wählen Sie in der Liste [!UICONTROL Zielgruppen] eine wiederverwendbare Zielgruppe aus
* [Erstellen Sie eine aktivitätsspezifische Zielgruppe](/help/main/c-target/creating-activity-only-audience.md) und sprechen Sie sie an
* [Mehrere Zielgruppen kombinieren](/help/main/c-target/combining-multiple-audiences.md#concept_A7386F1EA4394BD2AB72399C225981E5), um eine Ad-hoc-Zielgruppe zu erstellen

Sie können auch die von [!DNL Adobe Analytics] erfassten Zielgruppendaten für das Targeting und die Personalisierung in Echtzeit in [!DNL Target] und anderen [!DNL Adobe Experience Cloud]-Programmen verwenden. Siehe [Experience Cloud-Zielgruppen](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html?lang=de) im Handbuch *Zentrale Komponenten der Experience Cloud-Benutzeroberfläche*.

Es gibt zwei Arten von Zielgruppen in [!DNL Target]:

* **Zielgruppen-Targeting:** Wird verwendet, um verschiedene Inhalte für verschiedene Besuchertypen bereitzustellen.
* **Berichterstellungs-Zielgruppen:** Wird verwendet, um zu bestimmen, wie verschiedene Besuchertypen auf denselben Inhalt reagieren, damit Sie Ihre Testergebnisse analysieren können.

  In [!DNL Target] können Sie Berichtszielgruppen nur dann konfigurieren, wenn Sie [!DNL Target] als Berichtsquelle verwenden. Wenn Sie [Adobe Analytics als Berichtsquelle](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T) verwenden, müssen Sie Ihre Berichterstellungs-Zielgruppen in [!DNL Analytics] konfigurieren.

## [!UICONTROL Audiences]-Liste verwenden {#use-list}

Wenn Sie auf die Liste [!UICONTROL Zielgruppen] zugreifen möchten, klicken Sie in der oberen Menüzeile auf **[!UICONTROL Zielgruppen]**:

![[!UICONTROL Audiences]-Liste](assets/audiences_list.png)

Die Liste [!UICONTROL Zielgruppen] enthält die Zielgruppen, die Sie in Ihren Aktivitäten verwenden können. Mit der Liste [!UICONTROL Zielgruppen] können Sie Zielgruppen erstellen, bearbeiten, duplizieren, kopieren oder kombinieren. Jede Zielgruppe kann bearbeitet werden, einschließlich über die API [!DNL Adobe Target] oder den [[!DNL Adobe Target] MCP-Server](/help/main/c-integrating-target-with-mac/mcp/target-mcp.md) erstellter Zielgruppen. In der Liste wird auch die Quelle angezeigt, in der die Zielgruppe erstellt wurde:

* [!DNL Adobe Target]
* [!DNL Adobe Target]-API
* [!DNL Adobe Target] MCP-Server
* [!DNL Adobe Target Classic]
* [!DNL Experience Cloud]
* [!DNL Adobe Experience Platform]

  >[!NOTE]
  >
  >Die Quelle [!DNL Adobe Experience Platform] steht allen [!DNL Target] Kunden zur Verfügung, die die [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=de){target=_blank} verwenden. Zielgruppen, die in [!DNL Adobe Experience Platform] verfügbar sind, können unverändert oder [&#x200B; in Kombination mit vorhandenen Zielgruppen verwendet werden](/help/main/c-target/combining-multiple-audiences.md).
  >
  >Benutzende müssen in [!DNL Target] über den Status [!UICONTROL Genehmigende Person] oder höher verfügen, um [!DNL Target] [!UICONTROL Ziele]-Karten in AEP/RTCDP ([!DNL Real-time Customer Data Platform]) zu konfigurieren.
  >
  >Weitere Informationen finden Sie unter [Verwenden von Zielgruppen aus Adobe Experience Platform](#aep).

Vordefinierte Zielgruppen, z. B. &quot;[!UICONTROL Neue Besucher]&quot; und &quot;[!UICONTROL wiederkehrende Besucher]&quot;, können nicht umbenannt werden.

Beim Arbeiten mit Zielgruppen, die ursprünglich in [!DNL Experience Cloud] oder [!DNL Adobe Experience Platform] erstellt wurden, werden Sie von [!DNL Target] benachrichtigt, wenn Sie in [!DNL Target] Aktivitäten auf eine Zielgruppe verweisen, die später in [!DNL Experience Cloud] oder [!DNL Adobe Experience Platform] gelöscht wurden.

* Wenn eine Zielgruppe in [!DNL Experience Cloud] oder [!DNL Adobe Experience Platform] gelöscht wurde, wird ein Warnsymbol sowohl in der Liste [!UICONTROL Zielgruppe] als auch in der Zielgruppenauswahl angezeigt. Eine QuickInfo in der [!DNL Target]-Benutzeroberfläche zeigt auch an, dass die Zielgruppe in [!DNL Experience Cloud] oder [!DNL Adobe Experience Platform] gelöscht wurde.
* Wenn Sie versuchen, mehrere Zielgruppen mit einer gelöschten Zielgruppe zu kombinieren oder eine Aktivität zu speichern, die auf eine gelöschte Zielgruppe verweist, wird eine Warnmeldung angezeigt.

Sie können auch benutzerdefinierte Profilparameter und `user.`-Parameter als Ziel auswählen. Ziehen Sie beim Erstellen einer Zielgruppe die Attribute, die Sie für Ihre Aktivität verwenden möchten, in das Fenster des Zielgruppen-Builders. Wenn das gewünschte Attribut nicht angezeigt wird, wurde das Attribut nicht von einer Mbox ausgelöst. In der Dropdownliste [!UICONTROL Benutzerdefinierte Parameter] sind weitere benutzerdefinierte Mbox-Parameter verfügbar.

Verwenden Sie die Schaltfläche [!UICONTROL Filter], um die Liste [!UICONTROL Zielgruppen] nach Quelle zu filtern: [!DNL Adobe Target], [!DNL Adobe Target Classic], [!DNL Experience Cloud] und [!DNL Adobe Experience Platform].

![Filteroption in der Liste [!UICONTROL Zielgruppen]](assets/filters.png)

Verwenden Sie das Feld [!UICONTROL Zielgruppen suchen], um Ihre Liste [!UICONTROL Zielgruppen] zu durchsuchen. Sie können nach einem beliebigen Teil des Zielgruppennamens suchen oder eine bestimmte Zeichenfolge in Anführungszeichen setzen.

Sie können die [!UICONTROL Zielgruppenliste] nach Zielgruppennamen oder dem Datum der letzten Änderung sortieren. Wenn Sie eine Sortierung nach Name oder Datum vornehmen möchten, klicken Sie auf die Spaltenüberschrift und wählen Sie dann die Anzeige der Zielgruppen in aufsteigender oder absteigender Reihenfolge aus.

## Verwenden von Kollegen aus der Liste „Zielgruppen“ {#coworker}

Wenn Sie mit Ihrer Organisation Zugriff auf [!DNL Coworker] haben, enthält die Liste [!UICONTROL Zielgruppen] neben jeder in [!DNL Target] erstellten Zielgruppe ein Menü **[!UICONTROL Mitarbeiter fragen]**. Das Menü ist nicht für importierte Zielgruppen, reine Aktivitätszielgruppen oder die Zielgruppenauswahl einer Aktivität verfügbar.

![Menü „Mitarbeiter“ für die Liste der Zielgruppen](assets/audience_coworker.png){zoomable="yes"}

Wählen Sie eines der folgenden Elemente aus, um [!DNL Coworker] mit einer Frage zu dieser Zielgruppe zu öffnen:

* **[!UICONTROL Die Regeln dieser Zielgruppe erläutern]**: [!DNL Coworker] die Regeln der Zielgruppe in einfacher Sprache erläutern lassen.
* **[!UICONTROL Eine verbesserte Kopie erstellen]**: [!DNL Coworker] soll auf der Grundlage der ausgewählten eine neue Audience mit Verbesserungsvorschlägen erstellen. Dieses Element ist nur verfügbar, wenn Sie Zielgruppen bearbeiten und duplizieren können.
* **[!UICONTROL Doppelte oder sich überschneidende Zielgruppen finden]**: Bitten Sie [!DNL Coworker], die Regeln der Zielgruppe mit den anderen Zielgruppen in der Bibliothek zu vergleichen und zu empfehlen, sie zusammenzuführen, beizubehalten oder zu löschen.
* **[!UICONTROL Verwendungsort dieser Zielgruppe überprüfen]**: [!DNL Coworker] die Aktivitäten auflisten lassen, die diese Zielgruppe verwenden, und die Live-Aktivitäten kennzeichnen, die von einer Änderung an der Zielgruppe betroffen wären.
* **[!UICONTROL Kollegen nach dieser Zielgruppe fragen]**: [!DNL Coworker] mit der Zielgruppe als Kontext öffnen und dann Ihre eigene Frage stellen.


Weitere Informationen zu den verfügbaren Kenntnissen finden Sie unter [Mitarbeiterqualifikationen für Adobe Target](/help/main/c-intro/coworker-skills.md).

## Anzeigen von Zielgruppendefinitionen {#section_11B9C4A777E14D36BA1E925021945780}

Sie können Details zur Zielgruppendefinition auf einer Popup-Karte an verschiedenen Stellen in der [!DNL Target]-Benutzeroberfläche anzeigen, ohne die Zielgruppe zu öffnen. Diese Funktion gilt für Zielgruppen, die in [!DNL Target Standard/Premium] erstellt wurden, und Zielgruppen, die aus [!DNL Target Classic] importiert oder über die API erstellt wurden.

Beispielsweise kann die folgende Karte für die Zielgruppendefinition aufgerufen werden, indem Sie auf das Symbol [!UICONTROL Details anzeigen] für die gewünschte Zielgruppe klicken:

![Aktivitäten > Zielgruppendefinition](assets/audience_definition_list.png)

Sie können auf die folgende Karte zur Zielgruppendefinition zugreifen, indem Sie auf das Symbol [!UICONTROL Details anzeigen] auf der Seite [!UICONTROL Übersicht] einer Aktivität klicken:

![Aktivitäten > Zielgruppendefinition](assets/view-details-activity-overview.png)

Die Karte zur Zielgruppendefinition zeigt den Typ, die Quelle und die Attribute der Zielgruppe an. Klicken Sie auf **[!UICONTROL Vollständige Details anzeigen]**, um ggf. andere Aktivitäten anzuzeigen, die auf diese Zielgruppe verweisen. Wenn Sie eine Karte zur Zielgruppendefinition auf der Seite [!UICONTROL Übersicht] einer Aktivität anzeigen, klicken Sie auf **[!UICONTROL Zielgruppennutzung]**.

Mithilfe der Informationen zur Zielgruppennutzung können Sie beim Bearbeiten von Zielgruppen versehentliche Auswirkungen auf andere Aktivitäten vermeiden. Die Informationen umfassen [!UICONTROL Live-Aktivitäten], [!UICONTROL Inaktive Aktivitäten], [!UICONTROL Archivierte Aktivitäten] und [!UICONTROL Synchronisierungsaktivitäten]. Diese Funktion ist für alle Zielgruppen verfügbar (Bibliotheks-Zielgruppen und [Zielgruppen, die nur Aktivitäten umfassen](/help/main/c-target/creating-activity-only-audience.md#concept_A6BADCF530ED4AE1852E677FEBE68483)).

Wenn eine Zielgruppe [&#x200B; mit einer anderen Zielgruppe kombiniert](/help/main/c-target/combining-multiple-audiences.md) wird und die kombinierte Zielgruppe zum Erstellen einer Aktivität verwendet wird, werden in den Nutzungsinformationen für beide Zielgruppen diese neu erstellte Aktivität aufgeführt.

![audience_definition_list_usage Bild](assets/audience_definition_list_usage.png)

<!--
The following audience definition card is for an audience imported from the Adobe Experience Cloud. In this instance, the audience was imported from Adobe Audience Manager (AAM).

![Usage tab on Audience Definition card](assets/audience_definition_mc.png)

The following details are available for these imported audience types:

| Audience Type | Details |
|--- |--- |
|Mobile audience|Marketing Name, Vendor, and Model.<br>The `matches | does not match` operator displays instead of `equals | does not equal`<br>![Imported Mobile Audience](/help/main/c-target/c-audiences/assets/imported_mobile_audience.png).|
|Visitor-behavior audience|**user.categoryAffinity:** `categoryAffinity` with `FAVORITE` parameter.<br>![Imported Category Affinity](/help/main/c-target/c-audiences/assets/imported_category_affinity.png)<br>**Monitoring:** Monitoring service equals true.<br>**No Monitoring Service:** Monitoring service equals false.<br>![Imported Monitoring](/help/main/c-target/c-audiences/assets/imported_monitoring.png)|
|Audiences using the NOT operator|**Single Rule:** Target displays the audience in the format `[All Visitor AND [NOT [rule]`. Single NOT rule displays with AND with `AllVisitor` audience.<br>![Imported Not Audience](/help/main/c-target/c-audiences/assets/imported_not_audience.png)|

Keep the following points in mind as you work with imported audiences:

* Expression target audiences are no longer supported in Target Standard/Premium. 
* Target Standard/Premium does not support some deprecated audiences or has improved operators for ease of use. Because of this, the definition of an imported audience, although working as per definition, does not mean that same is now available for creation in the Standard/Premium interface. For example, Social Audiences are visible with their rules but Target Standard/Premium does not allow social audiences to be created.
-->

## Verwenden von Zielgruppen aus [!DNL Adobe Experience Platform] {#aep}

Die Verwendung der in [!DNL Adobe Experience Platform] erstellten Zielgruppen liefert umfassendere Kundendaten, die zu einer wirkungsvolleren Personalisierung führen.

Weitere Informationen finden Sie unter [Verwenden von Zielgruppen aus [!DNL Adobe Experience Platform]](/help/main/c-integrating-target-with-mac/integrating-with-rtcdp.md#aep).

## Schulungsvideo: Verwenden von Zielgruppen ![Tutorial-Badge](/help/main/assets/tutorial.png)

Dieses Video enthält Informationen zur Verwendung von Zielgruppen.

* Erläuterung des Begriffs „Zielgruppe“
* Erläuterung der beiden Arten, auf die Zielgruppen zur Optimierung eingesetzt werden
* Auffinden von Zielgruppen in der Zielgruppenliste
* Zuordnung einer Aktivität zu einer Zielgruppe
* Verwenden von Zielgruppen für die passive Berichterstattung zu einer Aktivität

>[!VIDEO](https://video.tv.adobe.com/v/29395?captions=ger)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-audiences.md}}
