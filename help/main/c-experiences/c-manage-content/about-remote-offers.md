---
keywords: Remote-Angebot;zwischengespeicherte Inhalte;dynamischer Inhalt;URL-Typ
description: Erfahren Sie, wie Sie Remote-Angebote in [!DNL Target] nutzen können, um externe Inhalte von einem CMS oder anderen Systemen zu hosten.
title: Wie erstelle ich Remote-Angebote?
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
source-git-commit: 28d8fe7a7465ca7b725f504720045ec4bf0519d9
workflow-type: tm+mt
source-wordcount: '1148'
ht-degree: 23%
---
# Remote-Angebote erstellen

Verwenden Sie Remote-Angebote, um Inhalte außerhalb von [!DNL Adobe Target] zu hosten, sodass [!DNL Target] auf Benutzer-Websites verweisen und diese Inhalte bereitstellen kann. Diese Inhalte können sich aus Gründen der Benutzerfreundlichkeit oder der Sicherheit in einem Content-Management-System (CMS) oder einem anderen System befinden.

Remote-Angebote können auf der Seite [!UICONTROL Angebote] > [!UICONTROL Code-Angebote] oder im [Forms-basierten Experience Composer](/help/main/c-experiences/form-experience-composer.md) erstellt werden. Remote-Angebote können im [!UICONTROL Visual Experience Composer] (VEC) nicht erstellt oder angewendet werden. Inhalte werden an den Stellen der [!DNL Target]-Anfrage eingefügt, sodass diese Stellen wahrscheinlich nicht für eine globale [!DNL Target]-Anfrage geeignet sind.

Einige Beispiele für Remote-Angebote sind:

* Verschiedene Versionen Ihrer Querverkäufe
* Dynamische Warenkorbmeldungen
* Formulare
* Rechner
* Zinsänderungen
* E-Mails
* Kiosks
* Sprachassistenten

## Best Practices für die Verwendung von Remote-Angeboten {#section_7718512D08E14121B6F6B8C38134F4BC}

Best Practices für die Verwendung von Remote-Angeboten in Ihren Aktivitäten:

* Remote-Angebote werden unterstützt in:

  * A/B-Aktivitäten
  * Experience Targeting-(XT)-Aktivitäten
  * Formularbasierte Workflows

* Remote-Angebote werden in nicht unterstützt:

  * [Premium-Funktionen](/help/main/c-intro/intro.md#premium) (Automated Personalization (AP), Automatisches Targeting und Recommendations)
  * Multivariate Testing (MVT), da der VEC keine Remote-Angebote unterstützt.

* Wenn sich Ihr Angebot in derselben Domain wie die [!DNL Target] Anfragen befindet, können Sie mit der Option [!UICONTROL Zwischengespeichert] relative URLs zur Beschreibung Ihres Angebotsspeicherorts verwenden.

  Das bedeutet, dass beim Verschieben Ihrer Aktivität von Ihren Staging-Servern in die Produktion automatisch auf die Inhalte zugegriffen werden kann, ohne dass die URL manuell geändert werden muss.

* Sollten in Ihrem Test dynamisch vom Server generierte Daten enthalten sein, ist die Option [!UICONTROL Dynamisch] möglicherweise die richtige Wahl.
* Sollten Sie lediglich planen, die Darstellung des Inhalts Ihres bestehenden Remote-Angebots zu prüfen, verwenden Sie den [!UICONTROL Visual Experience Composer], um Aussehen und Eindruck des Inhalts anzupassen, der vom Inhaltsverwaltungssystem ausgegeben wird.
* Verwenden Sie die [Matrix zur Remote-Angebotsauswahl](#reference_B23BEDD29DDD47709A7651AFD27E776B) (unten), um das Angebot auszuwählen, das für Ihren spezifischen Fall am besten geeignet ist. Wenden Sie sich an Ihren Kundenbetreuer, wenn Sie Fragen haben.

## Remote-Angebot über die Seite [!UICONTROL Code-Angebote] erstellen

1. Klicken Sie auf **[!UICONTROL Angebote]** und wählen Sie anschließend die Registerkarte **[!UICONTROL Code-Angebote]** aus.

1. Klicken Sie auf **[!UICONTROL Angebot erstellen]** > **[!UICONTROL Remote-Angebot]**.

1. Geben Sie im Dialogfeld [!UICONTROL Remote-Angebot erstellen] einen beschreibenden Namen für das Angebot ein.

   Ein beschreibender Name hilft Ihnen und anderen, das Angebot schnell in der Bibliothek [!UICONTROL Angebote] zu finden.

1. (Bedingt) Wenn Sie über ein [Target Premium-Konto](/help/main/c-intro/intro.md#premium) verfügen, wählen Sie den gewünschten [Arbeitsbereich](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md##section_B82EB409B67C4D9D9D20CE30E48DB1DC) aus.

1. Geben Sie den Umleitungs-URL-Typ an.

   Siehe [Umleitungs-URL-Typ: [!UICONTROL Onsite-Cached] oder [!UICONTROL Onsite-Dynamic]](#url-type) unten für weitere Informationen.

1. Geben Sie die absolute Remote-URL für das Remote-Angebot an.

1. Klicken Sie auf **[!UICONTROL Erstellen]**.

## Erstellen eines Remote-Angebots mit dem [!UICONTROL formularbasierten Experience Composer]

1. Wählen Sie beim Erstellen einer Aktivität mit dem [formularbasierten Experience Composer](/help/main/c-experiences/form-experience-composer.md) den Speicherort aus, um den Abschnitt **[!UICONTROL Inhalt]** anzuzeigen.
1. Klicken Sie auf die Dropdown-Liste **[!UICONTROL Inhalt]**, klicken Sie auf das Symbol **[!UICONTROL Liste]** ( ![Liste](/help/main/assets/icons/MoreSmallList.svg) ) und dann auf **[!UICONTROL Remote-Angebot ändern]**.

1. Klicken Sie auf **[!UICONTROL Angebot erstellen]** > **[!UICONTROL Remote-Angebot]**.

1. Geben Sie einen beschreibenden Namen für das Angebot an.

   Ein beschreibender Name unterstützt Sie und andere dabei, das Angebot problemlos in der Bibliothek [!UICONTROL Assets] aufzufinden.

1. (Bedingt) Wenn Sie über ein [Target Premium-Konto](/help/main/c-intro/intro.md#premium) verfügen, wählen Sie den gewünschten [Arbeitsbereich](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md##section_B82EB409B67C4D9D9D20CE30E48DB1DC) aus.

1. Geben Sie den Umleitungs-URL-Typ an.

   Siehe [Umleitungs-URL-Typ: [!UICONTROL Onsite-Cached] oder [!UICONTROL Onsite-Dynamic]](#url-type) unten für weitere Informationen.

1. Geben Sie die Remote-URL für das Remote-Angebot an.

1. Klicken Sie auf **[!UICONTROL Erstellen]**.

## Umleitungs-URL-Typ: [!UICONTROL Onsite zwischengespeichert] oder [!UICONTROL Onsite-Dynamic] {#url-type}

Die folgenden Informationen helfen Ihnen, die Unterschiede zwischen den beiden Optionen zu verstehen:

### [!UICONTROL Onsite zwischengespeichert] URL

Der Inhalt für ein zwischengespeichertes Remote-Angebot wird von [!DNL Target] bereitgestellt.

Alle zwei Stunden ruft [!DNL Target] den Inhalt von der Remote-URL ab und speichert dann den Inhalt in [!DNL Target]. Wenn Besucher eine Site mit einem Erlebnis laden, das ein Remote-Angebot enthält, stellt [!DNL Target] das Angebot bereit.

Zwischengespeicherte Remote-Angebote bieten mehr Sicherheit, da jemand, der bei [!DNL Target] angemeldet ist, den Inhalt nicht ändern kann. Um den Inhalt zu ändern, muss sich jemand beim Content Management oder einem anderen System anmelden und den Inhalt dort ändern.

Sie können für zwischengespeicherte Remote-Angebote eine absolute oder relative URL angeben.

### [!UICONTROL Onsite Dynamic]-URL

Ein dynamisches Remote-Angebot wird vom Content-Management-System oder einem anderen System bereitgestellt statt von [!DNL Target].

Möglicherweise möchten Sie nicht, dass der Inhalt regelmäßig zwischengespeichert und dann von [!DNL Target] bereitgestellt wird, wenn Besucher eine Site mit einem Erlebnis laden, das ein Remote-Angebot enthält. Stattdessen sollten Sie das System aufrufen, das den Inhalt hostet, und möglicherweise bestimmte Informationen übergeben, damit das zurückgegebene Angebot für jeden Benutzer dynamisch (oder anders) sein kann. Meldet sich ein Benutzer beispielsweise auf einer Kreditkarten-Website an, auf der ein dynamisches Angebot enthalten ist, können Sie in die URL Parameter für die Kontoinformationen des Benutzers einfügen. In diesem Fall zeigt die Webseite benutzerspezifische Daten an, beispielsweise den Kontostand.

Sie können auf **[!UICONTROL Parameter hinzufügen]** klicken, um eine oder mehrere [!DNL Target] Anfragen oder Anfrageparameter hinzuzufügen.

## Remote-Angebote in Aktivitäten verwenden

Anwenden von Remote-Angeboten mit dem [!UICONTROL formularbasierten Experience Composer]. Mit dem [!UICONTROL Visual Experience Composer] (VEC) können Sie derzeit keine Remote-Angebote anwenden.

Der [!DNL Adobe Target] [!UICONTROL formularbasierte Experience Composer] ist eine nicht visuelle Oberfläche zur Erlebnis- und Angebotserstellung, die beim Erstellen von Erlebnissen für die Aktivitäten [!UICONTROL A/B-Tests], [!UICONTROL Erlebnis-Targeting] (XT), [!UICONTROL Automated Personalization] (AP) und [!UICONTROL Recommendations] nützlich ist, wenn der [!UICONTROL Visual Experience Composer] nicht verfügbar oder unpraktisch in der Anwendung ist. Beispielsweise können Sie den [!UICONTROL formularbasierten Experience Composer] verwenden, um Erlebnisse zu erstellen, die Remote-Angebote verwenden.

1. Erstellen oder bearbeiten Sie eine Aktivität im [!UICONTROL formularbasierten Experience Composer].

   Eine detaillierte schrittweise Anleitung finden Sie unter [Form-Based Experience Composer](/help/main/c-experiences/form-experience-composer.md).

1. Geben Sie den gewünschten Speicherort an und fügen Sie gegebenenfalls Zielgruppenverfeinerungen hinzu.

1. Klicken Sie auf die Dropdown-Liste **[!UICONTROL Inhalt]**, klicken Sie auf das Symbol **[!UICONTROL Liste]** ( ![Liste](/help/main/assets/icons/MoreSmallList.svg) ) und dann auf **[!UICONTROL Remote-Angebot ändern]**.

1. Wählen Sie das gewünschte Remote-Angebot aus dem Dialogfeld [!UICONTROL Remote-Angebot ändern] und klicken Sie dann auf **[!UICONTROL Angebot erstellen]** > **[!UICONTROL Remote-Angebot erstellen]**.

1. Schließen Sie die Konfiguration der Aktivität ab.

## Funktionsweise dynamischer Remote-Angebote {#concept_CC2A969420B34364A9FA78C1CE251818}

Auf dynamischen Seiten können Werte an dynamische Remote-Angebote übergeben werden.

Das Angebot wird ausgeführt, nachdem Sie die Seite gerendert haben. Ein unsichtbarer iFrame sammelt die Daten, kopiert sie aus dem Frame und fügt sie auf der Seite ein, wobei die übergebenen Werte geladen werden.

![remote_offer_howitworks_2 Bild](assets/remote_offer_howitworks_2.jpeg)

1. Der Browser des Besuchers fordert eine Seite von Ihrem Server an.

2. Browser rendert die Seite, einschließlich Mboxes.

3. Der Aufruf `mboxCreate` enthält Parameter, die zum Rendern dynamischer Inhalte erforderlich sind.

4. [!DNL Target] gibt eine URL mit dem Speicherort des dynamischen Inhalts und seiner Parameter zurück. Legt einen iFrame im mbox-Bereich fest.

5. Der Browser fordert die URL an und rendert sie in der -Seite.

## Remote-Angebotsauswahlmatrix {#reference_B23BEDD29DDD47709A7651AFD27E776B}

Die Matrix zur Remote-Angebotsauswahl hilft Ihnen bei der Auswahl des Remote-Angebots: [!UICONTROL Onsite zwischengespeichert] oder [!UICONTROL Onsite Dynamic].

| Funktion | Onsite zwischengespeichert | Dynamische Onsite-Bereitstellung |
|--- |--- |--- |
| Wird bei jeder Anforderung eines Besuchers aktualisiert | Nein | Ja |
| Inhaltsaktualisierungen | Alle zwei Stunden zwischengespeichert | Sofort nach jeder Anforderung aktualisiert |
| Ladezeit | Schneller | Langsamer aufgrund Anforderungsverarbeitung |
| JavaScript wird auf Seite angezeigt | Ja | Nein, aber kann per URL übergeben werden |
| Angebote können JavaScript enthalten. | Ja | Ja |
| Angebots-URL | Absolut oder relativ | Relativ |
| Anfordernder Computer | Adobe-Server | Der Computer des Besuchers, auf dem die Cookies des Besuchers gespeichert sind |

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-about-remote-offers.md}}
