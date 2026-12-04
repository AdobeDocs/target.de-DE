---
keywords: IP-Adresse; IP-Adressen; Whitelist; Zulassungsliste; Firewall; Datensätze; Feed; Server; Adobe Experience Cloud; Recommendations
description: Eine Liste der IP-Adressen anzeigen, die von Feed-verarbeitenden [!DNL Target] Recommendations-Servern verwendet werden. Diese benötigen Sie, um Ihre Firewall so zu konfigurieren, dass sie von Adobe-Servern ausgehende IP-Adressen durchlässt.
title: Welche IP-Adressen verwenden feed-verarbeitende Target Recommendations-Server?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=de#premium newtab=true" tooltip="Hier finden Sie Informationen zum Lieferumfang von Target Premium."
feature: Recommendations
role: Admin
level: Intermediate
exl-id: a666cfc4-ed74-44e8-9ff5-212e4fd65c03
TQID: 'https://experienceleague.adobe.com/-EhfjK6jTuHX33utQig-XYhf-nzkWlxb58VRmK9fLWo'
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
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '193'
ht-degree: 34%
---
# Von [!DNL Recommendations] Feed-verarbeitenden Servern verwendete IP-Adressen {#recs-ip-addresses}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Finden Sie die IP-Adressen, die die [!DNL Adobe Target] [!DNL Recommendations] Feed-verarbeitenden Server verwenden, um eine Firewall zu konfigurieren, die die von [!DNL Adobe] Servern ausgehenden IP-Adressen zulässt.

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>Das [!DNL Target]-Team aktualisiert derzeit die NAT-Gateway-Adressen für das Herunterladen von [!DNL Recommendations]-Feeds. Wenn die IP-Zulassungsauflistung implementiert ist, werden die folgenden neuen AWS-Hosts auf die Zulassungsliste gesetzt. Die bestehenden Hosts werden am 30. Juni 2024 eingestellt. Um einen reibungslosen Übergang zu gewährleisten, setzen Sie alle neun Adressen auf die Zulassungsliste. Es ist nicht dringend, die vorhandenen Adressen zu entfernen.

[!DNL Target] **[!UICONTROL Recommendations]**-Aktivitäten verwenden beim Zugriff auf die FTP-Server von Kunden die folgenden AWS-Hosts.

**Neue Hosts**:

| Standort | Host |
| --- | --- |
| Oregon | `52.40.124.129` |
| Oregon | `54.148.219.69` |
| Oregon | `54.189.208.212` |
| Oregon | `44.230.236.35` |
| Oregon | `54.190.78.243` |
| Oregon | `52.41.73.133` |

**Vorhandene Hosts**:

| Standort | Host |
| --- | --- |
| Oregon | `44.241.237.28` |
| Oregon | `44.232.167.82` |
| Oregon | `52.41.252.205` |

Die [!DNL Target] **[!UICONTROL Recommendations]**-APIs verwenden dieselben AWS-Hosts.
