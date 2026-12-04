---
keywords: Remote-Angebot;zwischengespeicherte Inhalte;dynamischer Inhalt;URL-Typ
description: Erfahren Sie, wie Sie Remote-Angebote erstellen, die außerhalb von [!DNL Target] gehostete Inhalte bereitstellen, und wie Sie zwischen zwischengespeicherten und dynamischen Remote-Angeboten wählen können.
title: Remote-Angebote erstellen
feature: Experiences and Offers
role: User, Developer
level: Intermediate
exl-id: 6a5283ee-c1fb-49f7-8e7f-c23ccde26ade
TQID: 'https://experienceleague.adobe.com/maKcis5ROOKMcc3-axxGv1qJIQzC6o-Qc-Cjl8clQ1I'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1278'
ht-degree: 6%
---
# Remote-Angebote erstellen {#create-remote-offers}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Remote-Angebote erstellen, die außerhalb von [!DNL Target] gehostete Inhalte bereitstellen, und wie Sie zwischen zwischengespeicherten und dynamischen Remote-Angeboten wählen können.

>[!ENDSHADEBOX]

Ein Remote-Angebot enthält Inhalte, die außerhalb von [!DNL Adobe Target] gehostet werden. [!DNL Target] verweist auf diesen Inhalt und stellt ihn für Websites bereit. Die Inhalte können sich aus Gründen der Benutzerfreundlichkeit oder aus Sicherheitsgründen in einem Content-Management-System (CMS) oder in einem anderen System befinden.

Beispiele für Remote-Angebote:

* Verschiedene Versionen von Crosssell
* Dynamische Warenkorbmeldungen
* Formulare
* Rechner
* Zinsänderungen
* E-Mails
* Kiosks
* Sprachassistenten

>[!NOTE]
>
>Remote-Angebote können auf der Seite **[!UICONTROL Angebote]** > **[!UICONTROL Code-Angebote]** oder im [formularbasierten Experience Composer](/help/main/c-experiences/form-experience-composer.md) erstellt werden. Sie können nicht in **[!UICONTROL Visual Experience Composer]** (VEC) erstellt oder angewendet werden, da Inhalte an den [!DNL Target] Anfragespeicherorten eingefügt werden, die für eine globale [!DNL Target]-Anfrage höchstwahrscheinlich nicht geeignet sind.

## Best Practices für die Verwendung von Remote-Angeboten {#section_7718512D08E14121B6F6B8C38134F4BC}

Die folgenden Best Practices gelten für Remote-Angebote in -Aktivitäten.

* Remote-Angebote werden unterstützt in:

  * A/B-Aktivitäten
  * Experience Targeting-(XT)-Aktivitäten
  * Formularbasierte Workflows

* Remote-Angebote werden in nicht unterstützt:

  * [Premium-Funktionen](/help/main/c-intro/intro.md#premium): Automated Personalization (AP), Automatisches Targeting und Recommendations
  * Multivariate Testing (MVT), das auf dem VEC basiert, und der VEC unterstützt keine Remote-Angebote

* Wenn sich das Angebot in derselben Domain wie die [!DNL Target] Anfragen befindet, lässt die Option **[!UICONTROL Onsite zwischengespeichert]** relative URLs für den Angebotsspeicherort zu. Wenn die Aktivität von den Staging-Servern zur Produktion wechselt, bleibt der Inhalt ohne manuelle Änderung der URL zugänglich.

* Für einen Test, bei dem vom Server dynamisch generierte Daten einbezogen werden, ist die Option **[!UICONTROL Dynamisch vor Ort]** möglicherweise die richtige Wahl.
* Um nur das Erscheinungsbild vorhandener Remote-Angebotsinhalte zu testen, verwenden Sie den **[!UICONTROL Visual Experience Composer]**, um das Erscheinungsbild der vom Content-Management-System zurückgegebenen Inhalte zu ändern.
* Die [Remote-Angebotsauswahlmatrix](#reference_B23BEDD29DDD47709A7651AFD27E776B) hilft bei der Auswahl des für einen bestimmten Fall am besten geeigneten Angebotstyps. Bei Fragen wenden Sie sich an den Kundenbetreuer.

## [!UICONTROL Onsite zwischengespeichert] und [!UICONTROL Onsite Dynamic] URLs {#url-type}

Der URL-Typ eines Remote-Angebots bestimmt, ob der Inhalt von [!DNL Target] oder vom System bereitgestellt wird, das ihn hostet.

### [!UICONTROL Onsite zwischengespeichert] URL {#onsite-cached}

Der Inhalt eines zwischengespeicherten Remote-Angebots wird von [!DNL Target] bereitgestellt.

Alle zwei Stunden ruft [!DNL Target] den Inhalt von der Remote-URL ab und speichert ihn innerhalb von [!DNL Target]. Wenn Besucher eine Website mit einem Erlebnis laden, das das Remote-Angebot enthält, stellt [!DNL Target] das Angebot bereit.

Zwischengespeicherte Remote-Angebote bieten mehr Sicherheit: Ein Benutzer, der bei [!DNL Target] angemeldet ist, kann den Inhalt nicht ändern. Um Inhalte ändern zu können, müssen Sie sich beim Content-Management-System oder einem anderen System anmelden und dort ändern.

Ein zwischengespeichertes Remote-Angebot akzeptiert eine absolute oder relative URL.

### [!UICONTROL Onsite Dynamic]-URL {#onsite-dynamic}

Ein dynamisches Remote-Angebot wird vom Content-Management-System oder einem anderen System bereitgestellt statt von [!DNL Target].

Anstelle von Inhalten, die regelmäßig zwischengespeichert und von [!DNL Target] bereitgestellt werden, wenn Besucher die Site laden, ruft ein dynamisches Remote-Angebot das System auf, das den Inhalt hostet. In diesem Aufruf können bestimmte Informationen übergeben werden, sodass das zurückgegebene Angebot für jeden Benutzer dynamisch oder anders sein kann. Wenn sich ein Benutzer beispielsweise auf einer Kreditkarten-Website mit einem Erlebnis anmeldet, das ein dynamisches Remote-Angebot enthält, können Parameter mit den Kontoinformationen des Benutzers an die URL übergeben werden. Die Website kann dann benutzerspezifische Informationen bereitstellen, z. B. den Kontostand.

Um eine oder mehrere [!DNL Target] Anfragen oder Anfrageparameter hinzuzufügen, klicken Sie auf **[!UICONTROL Parameter hinzufügen]**.

### Funktionsweise dynamischer Remote-Angebote {#concept_CC2A969420B34364A9FA78C1CE251818}

Dynamische Remote-Angebote verwenden die dynamische Seitentechnologie der Site, um Werte an das Angebot zu übergeben.

Das Angebot wird ausgeführt, nachdem die Seite gerendert wurde. Ein unsichtbarer iFrame sammelt die Daten, kopiert sie aus dem Frame und fügt sie mit den übergebenen Werten auf der Seite ein.

![Abbildung der fünf Schritte eines dynamischen Remote-Angebots zwischen dem Browser des Besuchers, der Website und Target](assets/remote_offer_howitworks_2.png)

1. Der Browser des Besuchers fordert eine Seite vom Server an.
1. Der Browser rendert die Seite einschließlich der Mboxes.
1. Der Aufruf `mboxCreate` enthält die Parameter, die zum Rendern des dynamischen Inhalts erforderlich sind.
1. [!DNL Target] gibt eine URL mit dem Speicherort des dynamischen Inhalts und seiner Parameter zurück und legt einen iFrame im Mbox-Bereich fest.
1. Der Browser fordert die URL an und rendert den Inhalt auf der Seite.

### Remote-Angebotsauswahlmatrix {#reference_B23BEDD29DDD47709A7651AFD27E776B}

Die Matrix zur Remote-Angebotsauswahl hilft bei der Entscheidung, welcher Typ des Remote-Angebots ausgewählt werden soll: **[!UICONTROL Onsite zwischengespeichert]** oder **[!UICONTROL Onsite Dynamic]**.

| Funktion | Onsite zwischengespeichert | Dynamische Onsite-Bereitstellung |
|--- |--- |--- |
| Wird bei jeder Anforderung eines Besuchers aktualisiert | Nein | Ja |
| Inhaltsaktualisierungen | Alle zwei Stunden zwischengespeichert | Sofort nach jeder Anforderung aktualisiert |
| Ladezeit | Schneller | Langsamer aufgrund Anforderungsverarbeitung |
| JavaScript wird auf Seite angezeigt | Ja | Nein, aber kann per URL übergeben werden |
| Angebote können JavaScript enthalten. | Ja | Ja |
| Angebots-URL | Absolut oder relativ | Relativ |
| Anfordernder Computer | Adobe-Server | Der Computer des Besuchers, der die Cookies des Besuchers trägt |

## Remote-Angebot über die Seite [!UICONTROL Code-Angebote] erstellen {#create-from-code-offers}

Ein auf der Seite **[!UICONTROL Code-Angebote]** erstelltes Remote-Angebot verweist auf Inhalte, die in einer CMS oder in einem anderen System gehostet werden, damit [!DNL Target] diese Inhalte in Aktivitäten bereitstellen kann.

1. Klicken Sie auf **[!UICONTROL Angebote]** und wählen Sie anschließend die Registerkarte **[!UICONTROL Code-Angebote]** aus.
1. Klicken Sie auf **[!UICONTROL Angebot erstellen]** > **[!UICONTROL Remote-Angebot]**.

   ![Dialogfeld „Umleitungsangebot ändern“ mit einem ausgewählten Umleitungsangebot und der Schaltfläche Hinzufügen](assets/remote_offer_2.png)

1. Geben Sie im Dialogfeld **[!UICONTROL Remote-Angebot erstellen]** einen beschreibenden Namen für das Angebot ein.

   Ein beschreibender Name hilft Benutzern, das Angebot schnell in der Bibliothek **[!UICONTROL Angebote]** zu finden.

1. (Bedingt) Wählen Sie für ein [[!DNL Target Premium] Konto](/help/main/c-intro/intro.md#premium) den [Arbeitsbereich](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#create-workspace) aus.

1. Wählen Sie den URL-Typ aus: **[!UICONTROL Onsite zwischengespeichert]** oder **[!UICONTROL Onsite Dynamic]**. Siehe [Zwischengespeicherte und dynamische Onsite-URLs](#url-type).

   ![Dialogfeld „Umleitungsangebot ändern“ mit einem ausgewählten Umleitungsangebot und der Schaltfläche Hinzufügen](assets/remote_offer_1.png)

1. Geben Sie die Remote-URL des Angebots ein.

1. Klicken Sie auf **[!UICONTROL Erstellen]**.

## Erstellen eines Remote-Angebots im [!UICONTROL formularbasierten Experience Composer] {#create-from-form-composer}

Ein Remote-Angebot kann auch erstellt werden, während eine Aktivität im [formularbasierten Experience Composer](/help/main/c-experiences/form-experience-composer.md) erstellt wird, um den gehosteten Inhalt direkt an einem Speicherort dieser Aktivität zu verwenden.

1. Wählen Sie beim Erstellen der Aktivität den Speicherort aus, um den Abschnitt **[!UICONTROL Inhalt]** anzuzeigen.

1. Klicken Sie auf die Dropdown-Liste **[!UICONTROL Inhalt]**, klicken Sie auf das Symbol **[!UICONTROL Weitere Aktionen]** ( Symbol ![Weitere Aktionen](/help/main/assets/icons/MoreSmallList.svg) ) und dann auf **[!UICONTROL Remote-Angebot ändern]**.

   ![Dialogfeld „Umleitungsangebot ändern“ mit einem ausgewählten Umleitungsangebot und der Schaltfläche Hinzufügen](assets/remote_offer_3.png)

1. Klicken Sie auf **[!UICONTROL Angebot erstellen]** > **[!UICONTROL Remote-Angebot]**.

   ![Dialogfeld „Umleitungsangebot ändern“ mit einem ausgewählten Umleitungsangebot und der Schaltfläche Hinzufügen](assets/remote_offer_4.png)

1. Geben Sie einen beschreibenden Namen für das Angebot ein.

   Ein beschreibender Name hilft Benutzenden, das Angebot schnell in der Bibliothek **[!UICONTROL Assets]** zu finden.

1. (Bedingt) Wählen Sie für ein [[!DNL Target Premium] Konto](/help/main/c-intro/intro.md#premium) den [Arbeitsbereich](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#create-workspace) aus.

1. Wählen Sie den URL-Typ aus: **[!UICONTROL Onsite zwischengespeichert]** oder **[!UICONTROL Onsite Dynamic]**. Siehe [Zwischengespeicherte und dynamische Onsite-URLs](#url-type).

   ![Dialogfeld „Umleitungsangebot ändern“ mit einem ausgewählten Umleitungsangebot und der Schaltfläche Hinzufügen](assets/remote_offer_1.png)

1. Geben Sie die Remote-URL des Angebots ein.

1. Klicken Sie auf **[!UICONTROL Erstellen]**.

## Remote-Angebote in Aktivitäten verwenden {#use-remote-offers}

Remote-Angebote werden mit dem [[!UICONTROL formularbasierten Experience Composer]](/help/main/c-experiences/form-experience-composer.md) angewendet, einer nicht visuellen Benutzeroberfläche zum Erstellen von Erlebnissen und Angeboten. Der Composer ist nützlich bei **[!UICONTROL A/B-Tests]**, **[!UICONTROL Erlebnis-Targeting]** (XT), **[!UICONTROL Automated Personalization]** (AP) und **[!UICONTROL Recommendations]**, wenn der **[!UICONTROL Visual Experience Composer]** nicht verfügbar oder praktisch ist, z. B. um Erlebnisse zu erstellen, die Remote-Angebote verwenden. Remote-Angebote können derzeit nicht in **[!UICONTROL Visual Experience Composer]** (VEC) angewendet werden.

1. Erstellen oder bearbeiten Sie eine Aktivität im **[!UICONTROL formularbasierten Experience Composer]**.

   Eine detaillierte schrittweise Anleitung finden Sie unter [Form-Based Experience Composer](/help/main/c-experiences/form-experience-composer.md).

1. Geben Sie den Speicherort an und fügen Sie ggf. Zielgruppenverfeinerungen hinzu.

1. Klicken Sie auf die Dropdown-Liste **[!UICONTROL Inhalt]**, klicken Sie auf das Symbol **[!UICONTROL Weitere Aktionen]** ( Symbol ![Weitere Aktionen](/help/main/assets/icons/MoreSmallList.svg) ) und dann auf **[!UICONTROL Remote-Angebot ändern]**.

   ![Dialogfeld „Umleitungsangebot ändern“ mit einem ausgewählten Umleitungsangebot und der Schaltfläche Hinzufügen](assets/remote_offer_3.png)

1. Wählen Sie das Remote-Angebot im Dialogfeld **[!UICONTROL Remote-Angebot ändern]** aus und klicken Sie dann auf **[!UICONTROL Hinzufügen]**.

1. Schließen Sie die Konfiguration der Aktivität ab.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-about-remote-offers.md}}
