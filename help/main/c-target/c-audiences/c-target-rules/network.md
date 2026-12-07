---
keywords: Targeting; Netzwerk; Zielnetzwerk; ISP; Domänenname; Verbindungsgeschwindigkeit; Target ISP; Zieldomänenname; Zielverbindungsgeschwindigkeit
description: Erfahren Sie, wie Sie in [!DNL Adobe Target] Zielgruppen basierend auf Netzwerkdetails erstellen.
title: Kann ich Besuchende auf der Grundlage von Netzwerkoptionen ansprechen?
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 0a479d6d-ca17-43b8-9a42-8e68f31d4d54
TQID: https://experienceleague.adobe.com/x6w2aeBu4enUJGJOFRIMidl2RaXRf-ZEwUErbB95yrY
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
source-wordcount: '603'
ht-degree: 35%
---
# Netzwerk {#network}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie in [!DNL Adobe Target] eine Zielgruppe basierend auf Netzwerkdetails wie ISP, Domain-Name und Verbindungsgeschwindigkeit erstellen.

>[!ENDSHADEBOX]

Die Kategorie [!UICONTROL Netzwerk] des Audience Builders richtet sich anhand von Netzwerkdetails wie ISP, Domain-Namen und Verbindungsgeschwindigkeit an Besucher.

## Erstellen einer Zielgruppe basierend auf Netzwerkdetails {#create}

Erstellen Sie die Zielgruppe, um Besucher basierend auf dem Netzwerk, das sie für den Zugriff auf die Website verwenden, ein- oder auszuschließen.

1. Klicken Sie in der [!DNL Target]-Benutzeroberfläche auf **[!UICONTROL Zielgruppen]** > **[!UICONTROL Zielgruppe erstellen]**.

1. Benennen Sie die Zielgruppe und fügen Sie eine optionale Beschreibung hinzu.

1. Ziehen Sie **[!UICONTROL Netzwerk]** per Drag-and-Drop in den Audience Builder-Bereich.

1. Klicken Sie auf **[!UICONTROL Select]** und wählen Sie dann eine der folgenden Optionen aus. Weitere Informationen finden Sie unter [Netzwerkoptionen](#network-options).

   * **ISP:** Die Organisation, die dem Besucher Internetzugang bereitstellt.
   * **Domain-Name:** Der Domain-Name für die IP-Adresse des Besuchers.
   * **Verbindungsgeschwindigkeit:** Der Typ der Internetverbindung des Besuchers.

1. (Optional) Richten Sie zusätzliche Regeln für die Zielgruppe ein.

1. Klicken Sie auf **[!UICONTROL Fertig]**.

Die folgende Abbildung zeigt eine Zielgruppe, die Besuchende mit AT&amp;T mit einer Verbindungsgeschwindigkeit von **[!UICONTROL Mobile]** anspricht.

![Netzwerk als Zielgruppe](assets/target_network.png)

## Netzwerkoptionen {#network-options}

### ISP {#isp}

Ein ISP ist eine Organisation, die ihren Abonnenten Internetzugang ermöglicht, in der Regel gegen eine monatliche oder jährliche Gebühr. Viele ISPs bieten weitere Services, wie Webhosting oder E-Mail. Das ISP-Feld enthält entweder einen kommerziellen ISP (beispielsweise Telekom oder Vodafone) oder eine andere Entität, wie beispielsweise ein Unternehmen oder eine Bildungseinrichtung.

>[!NOTE]
>
>Verwenden Sie beim ISP-basierten Targeting den ISP-Namen, nicht den bekannten Namen. Stellen Sie sicher, dass die Regel so erstellt wurde, dass nicht zwischen Groß- und Kleinschreibung unterschieden wird, oder verwenden Sie immer das Kleinbuchstabenformat.

Die Werte für den ISP und den Domain-Namen können getestet werden. [https://www.whoismyisp.org](https://www.whoismyisp.org) ist eine gute Ressource für Targeting-Zwecke. Verwenden Sie die in der folgenden Tabelle angegebenen Beispiel-IP-Adressen oder geben Sie eine andere IP-Adresse ein. Verwenden Sie dann den URL-Parameter `mboxOverride.browserIp=`, um diese IP-Adresse zu imitieren.

Die folgenden ISPs sind einige der beliebten ISPs in den USA:

| Beliebter Name | ISP-Name | Domänenname | Beispiel-IP-Address |
|---|---|---|---|
| Cablevision | Cablevision Systems Corp. | &#42;.optonline.net | 68.196.130.239 |
| CenturyLink | Qwest Communications Company, LLC | &#42;.centurylink.net | 64.40.65.0 |
| Charter Communications | Charter Communications | &#42;.charter.com | 71.85.225.124 |
| Comcast | Comcast Cable Communications, Inc. | &#42;.comcast.net | 76.27.24.28 |
| Cox | Cox Communications Inc. | &#42;cox.net | 68.224.174.22 |
| Speakeasy | MegaPath Corporation | &#42;.speakeasy.net | 66.93.240.0 |
| Time Warner | Time Warner Cable Internet LLC | &#42;.res.rr.com | 72.229.28.185 |
| Verizon FiOS | MCI Communications Services, Inc. d/b/a Verizon Business | &#42;.fios.verizon.net | 173.68.112.34 |
| Vivint | Smartrove Inc. | &#42;.vivintwireless.net | 170.72.26.105 |
| AT&amp;T Wireless | AT | &#42;.mycingular.net |  |
| Sprint mobile | Sprint Personal Communications Systems | IP-Adresse |  |
| T-Mobile | T-Mobile USA, Inc. | IP-Adresse | 208.54.86.0 |
| Verizon Wireless | Cellco Partnership DBA Verizon Wireless | &#42;.myvzw.com | 70.195.74.199 |

### Domänenname {#domain-name}

Der Domain-Name ist der Domain-Name für die IP-Adresse des Besuchers. Es ist nicht der Domain-Name der mit [!DNL Target] verwendeten Website. Dieser Domain-Name ist mit der IP-Adresse des Besuchers verknüpft und wird manchmal auch als Host-Name bezeichnet. Er ähnelt dem Namen des ISPs. Manchmal verweist der Hostname auf ältere Namen von Unternehmen, die ihren ISP-Namen umbenannt haben, aber nicht auf den Domain-Namen.

### Verbindungsgeschwindigkeit {#connection-speed}

Die Verbindungsgeschwindigkeit ist die Geschwindigkeit der Verbindung des Besuchers mit dem Internet. Zu den Optionen gehören: Breitband, Kabel, DFÜ, Mobil, OC3, OC12, Satellit, T1, T2, Wireless und XDSL.

Dieses Feld basiert auf dem Verbindungstyp, nicht auf der tatsächlichen Geschwindigkeit. [!DNL Target] kann die genauen Geschwindigkeiten von Verbindungen nicht ermitteln. Der Breitband-Verbindungstyp wird verwendet, wenn keine Angabe anderer Verbindungstypen vorhanden ist. Daher kann kein bestimmter Typ ausgewählt werden.

## Schulungsvideo {#training-video}

+++ Erstellen von Zielgruppen

Dieses Video enthält Informationen zur Verwendung von Zielgruppenkategorien:

* Erstellen von Zielgruppen
* Festlegen von Zielgruppenkategorien

>[!VIDEO](https://video.tv.adobe.com/v/3507777?captions=ger)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-network.md}}
