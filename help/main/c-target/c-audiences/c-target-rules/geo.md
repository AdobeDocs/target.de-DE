---
keywords: Targeting; a4t;geo; geotargeting; Genauigkeit von Geotargeting; Land; Bundesland; Stadt; Postleitzahl; dma; Mobilnetzbetreiber; Stadtvorwahl; Regionalcode; Landesvorwahl; Metrocode; Profilskripts; Geotargeting Profilskripts; Geotargeting mobiler Geräte
description: Erfahren Sie, wie Sie in [!DNL Adobe Target] Zielgruppen erstellen, um Benutzer basierend auf ihrer geografischen Position anzusprechen.
title: Kann ich Besuchende nach Standort auswählen?
feature: Audiences
role: User, Developer
level: Intermediate
solution: Target,Analytics
exl-id: e4a71a4d-e8f3-4f94-a1a7-fd250f4d5095
TQID: https://experienceleague.adobe.com/1ksd0-jtTMia-wqAfr6SxPqGVgd9t17dKSEyYrfYp1U
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: fd307ce7-56f5-4ee3-af68-a7833ff6e85e
    internal-label: API
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1106'
ht-degree: 21%
---
# Geo {#geo}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Benutzende in einer Zielgruppe anhand ihrer geografischen Lage ansprechen können, wie präzise Geotargeting ist und wie Sie Geoinformationen in Profilskripten und Token verwenden können.

>[!ENDSHADEBOX]

Geografische Standortparameter zielen auf Aktivitäten und Erlebnisse ab, die auf der Geografie der Besucher basieren. Besucher können je nach Land, Bundesland/Provinz, Stadt, Postleitzahl, Breitengrad, Längengrad, DMA oder Mobilnetzbetreiber ein- oder ausgeschlossen werden. Diese Daten werden mit jeder [!DNL Target]-Anfrage gesendet und basieren auf der IP-Adresse des Besuchers. Diese Parameter werden wie alle anderen Zielgruppenbestimmungswerte ausgewählt.

## Erstellen einer Zielgruppe mit Geo-Targeting {#create}

Erstellen Sie die Zielgruppe, um Besucher je nachdem, von wo aus sie auf eine Aktivität zugreifen, ein- oder auszuschließen.

1. Klicken Sie in der [!DNL Target]-Benutzeroberfläche auf **[!UICONTROL Zielgruppen]** > **[!UICONTROL Zielgruppe erstellen]**.

1. Benennen Sie die Zielgruppe und fügen Sie eine optionale Beschreibung hinzu.

1. Ziehen Sie **[!UICONTROL Geo]** per Drag-and-Drop in den Audience Builder-Bereich.

1. Klicken Sie auf **[!UICONTROL Auswählen]** und wählen Sie anschließend eine der folgenden Optionen aus:

   * **[!UICONTROL Land/Region]**
   * **[!UICONTROL Bundesland]**
   * **[!UICONTROL Stadt]**
   * **[!UICONTROL Postleitzahl]**
   * **[!UICONTROL Längengrad]**
   * **[!UICONTROL Breitengrad]**
   * **[!UICONTROL DMA]**
   * **[!UICONTROL Mobilnetzbetreiber]**

1. Geben Sie einen Operator und den entsprechenden Wert an.

1. (Optional) Richten Sie zusätzliche Regeln für die Zielgruppe ein.

1. Klicken Sie auf **[!UICONTROL Fertig]**.

Die folgende Abbildung zeigt eine Zielgruppe für Benutzer, die von einem Breitengrad größer als 44° und einem Längengrad kleiner als 22° auf die Aktivität zugreifen.

![target_geo-Bild](assets/target_geo.png)

### Wie Geoinformationen bestimmt werden {#geo-determined}

Die Geoinformationen eines Besuchers werden anhand der Ursprungs-IP-Adresse einer [!DNL Target]-Standortanfrage (Mbox-Anfrage) bestimmt. Die IP-zu-Geo-Auflösung erfolgt beim ersten Aufruf einer neuen Sitzung. Das bedeutet, dass, wenn sich die IP-Adresse eines Besuchers während einer Sitzung ändert, die Geoinformationen weiterhin auf der IP-Adresse des ersten Aufrufs basieren.

Für **[!UICONTROL Mobilnetzbetreiber]** verwendet [!DNL Target] die IP-Adressregistrierungsdaten (der Eigentümer des Blocks von IP-Adressen ist), um den entsprechenden Mobilnetzbetreiber mithilfe von [Ländercodes für Mobilgeräte (MCC) und Mobilfunknetzcodes (MNC)](https://www.mcc-mnc.com) zu ermitteln.

## Genauigkeit {#accuracy}

Die Genauigkeit des Geotargetings hängt von mehreren Faktoren ab:

* WLAN-Verbindungen sind genauer als Mobilfunknetze. Durch Mobilfunkmasten gestützte Netzwerkverbindungen sind in der Regel weniger genau als kabelgebundene oder WLAN-Verbindungen.
* Wenn ein Besucher eine zellulare Datenverbindung verwendet, kann die Genauigkeit der Geo-Suche durch den Standort, die Datenbeziehung des Anbieters mit [DeviceAtlas](https://deviceatlas.com/device-data/user-agent-tester) und andere Faktoren beeinflusst werden.
* Die IP-Adresse eines Besuchers wird möglicherweise dem Standort des ISP des Besuchers zugeordnet, der möglicherweise nicht mit dem tatsächlichen Standort des Besuchers übereinstimmt.

Einige Probleme mit der geografischen Lage auf Mobilgeräten können mithilfe der [Geolocation-API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API) gelöst werden.

In der folgenden Tabelle finden Sie Informationen zur Genauigkeit IP-basierter Standortdaten von [DigitalEnvoy](https://www.digitalelement.com/solutions/) für kabelgebundene oder WLAN-Internetverbindungen. Die globale Genauigkeit liegt bei mehr als 99,9 Prozent auf Landesebene und bis zu 97 Prozent auf Stadtebene. Die Daten zur Genauigkeit sind nicht für durch Mobilfunkmasten gestützte Netzwerke gültig.

| Land | Land | Stadt | Region |
|--- |--- |--- |--- |
| USA | 99,99 % | 96 % | 94 % |
| Kanada | 99,99 % | 96 % | 94 % |
| Europa | 99,99 % |  |  |
| GB | 99,99 % |  | 87 % |
| Deutschland | 99,99 % | 95 % | 93 % |
| Skandinavien | 99 % | ~ 91-93 % | ~ 85 % |
| Spanien | 99,99 % | ~ 90 % | ~ 85-99 % |
| Asien | 99 % | ~ 95 % | ~ 91-93 % |
| Japan | 99,99 % | ~ 95 % | ~ 91-93 % |
| Australien | 99,99 % | 94 % | 91 % |

## Verwenden von Geoinformationen in Profilskripten und Token {#profile-scripts-tokens}

Geoinformationen können in Profilskripten verwendet werden und die `profile.geolocation`-Werte können direkt als Token in Angeboten, Plug-ins und anderen Orten verwendet werden.

| Wert | Profilskript | Token |
| --- | --- | --- |
| Land | `profile.geolocation.country` | `${profile.geolocation.country}` |
| Land | `profile.geolocation.state` | `${profile.geolocation.state}` |
| Stadt | `profile.geolocation.city` | `${profile.geolocation.city}` |
| Postleitzahl | `profile.geolocation.zip` | `${profile.geolocation.zip}` |
| DMA | `profile.geolocation.dma` | `${profile.geolocation.dma}` |
| Domain-Name | `profile.geolocation.domainName` | `${profile.geolocation.domainName}` |
| ISP-Name | `profile.geolocation.ispName` | `${profile.geolocation.ispName}` |
| Verbindungsgeschwindigkeit | `profile.geolocation.connectionSpeed` | `${profile.geolocation.connectionSpeed}` |
| Mobilnetzbetreiber | `profile.geolocation.mobileCarrier` | `${profile.geolocation.mobileCarrier}` |
| Breitengrad | | `${profile.geolocation.latitude}` |
| Längengrad | | `${profile.geolocation.longitude}` |

Beispielsweise kann ein Zielausdruck namens „From North America“ mit dem folgenden Code geschrieben werden:

`return profile.geolocation.country == 'united states' || profile.geolocation.country == 'canada' || profile.geolocation.country == 'mexico';`

## Häufig gestellte Fragen zum Geotargeting {#faq}

Die folgenden Fragen werden häufig zum Geo-Targeting gestellt.

+++ Wie gebe ich den Breiten- und Längengrad an?

* Der Wert für Breiten- und Längengrad sollte ein numerischer Wert in Grad sein.
* Der Wert für Breiten- und Längengrad kann eine maximale Genauigkeit von fünf Dezimalstellen haben.
* Der Wert für den Breitengrad muss zwischen -90 und 90 liegen.
* Der Wert für den Längengrad muss zwischen -180 und 180 liegen.

+++

+++ Wie funktioniert Geotargeting für Mobilgeräte?

Die meisten Benutzer von Mobilgeräten greifen über WLAN auf Inhalte zu, was bedeutet, dass das IP-basierte Geotargeting von [!DNL Target] genauso präzise ist wie auf einem Desktop. Verbindungen auf Basis von Mobilfunkmasten sind möglicherweise weniger genau, da die IP-Adresse des Besuchers auf dem Tower basiert, in dem das Signal aufgenommen wird. Einige Probleme mit der geografischen Lage auf Mobilgeräten können mithilfe der [Geolocation-API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API) gelöst werden.

+++

+++ Wie behandelt die Geo-Funktion Besucher von AOL?

Aufgrund der Art und Weise, wie AOL seinen Traffic weiterleitet, kann [!DNL Target] ihn nur auf Länderebene ansprechen. So richtet sich beispielsweise eine an Frankreich gerichtete Kampagne erfolgreich an AOL-Nutzer in Frankreich. Doch eine auf Paris ausgerichtete Kampagne richtet sich nicht erfolgreich an alle Pariser Nutzer. Um AOL-Benutzer gezielt anzusprechen, setzen Sie das Feld Region auf „aol“. Beispielsweise können AOL-Benutzende in den USA durch die Angabe von zwei Zielgruppenbestimmungsbedingungen angesprochen werden: Land stimmt genau mit „Vereinigte Staaten“ überein und Region stimmt genau mit „aol“ überein.

+++

+++ Welche Standort-Granularität bietet Geo-Targeting?

* Land - global
* Bundesland/-staat/Region - global
* Ort - global
* Postleitzahl - USA, Deutschland, Kanada
* DMA/ITV (GB) - USA, GB
* Mobilnetzbetreiber - global

+++

+++ Wie können Aktivitäten getestet werden, als ob der Besucher von einem anderen Standort kommt?

* **at.js 1.*x***: Überschreiben Sie die IP-Adresse mit einer IP-Adresse von einem anderen Speicherort, indem Sie den URL-Parameter `mboxOverride.browserIp` verwenden. Wenn sich beispielsweise ein Unternehmen in Großbritannien befindet, seine globale Kampagne jedoch auf Besucher in Auckland, Neuseeland, ausgerichtet ist, verwenden Sie diesen URL-Stil, vorausgesetzt, `60.234.0.39` ist eine IP-Adresse in Auckland:

  `https://www.mycompany.com?mboxOverride.browserIp=60.234.0.39`

  Löschen Sie die Cookies, bevor Sie die Aktivität testen.

  >[!NOTE]
  >
  >`mboxOverride.browserIp` wird nur in at.js 1.*x* unterstützt. Diese Funktion wird in at.js 2.*x* nicht unterstützt.

* **at.js 2.*x***: Um die IP-Adresse mit at.js 2.*x* zu überschreiben, installieren Sie eine Browser-Erweiterung/-Plug-in (z. B. die Kopfzeile „X-Forwarded-For“ für Chrome oder Firefox). Diese Erweiterung übergibt den Header „x-forwarded-for“ in Seitenanfragen.

+++

+++ Wie werden Gebiete wie Puerto Rico und Hongkong in die Geo-Targeting-Struktur eingeordnet?

Puerto Rico, Hongkong und andere Gebiete werden als separate Länderwerte verarbeitet.

+++

+++ Erfasst (und speichert) [!DNL Target] Informationen wie Postleitzahl, wenn die Aktivität auf Funktionen zum Targeting von geografischen Orten abzielt?

Nein, [!DNL Target] verwendet Geodaten nur während der Sitzung, dann werden die Daten verworfen.

+++

## Schulungsvideo {#training-video}

+++ Erstellen von Zielgruppen

Dieses Video enthält Informationen zur Verwendung von Zielgruppenkategorien:

* Erstellen von Zielgruppen
* Festlegen von Zielgruppenkategorien

>[!VIDEO](https://video.tv.adobe.com/v/3507777?captions=ger)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-geo.md}}
