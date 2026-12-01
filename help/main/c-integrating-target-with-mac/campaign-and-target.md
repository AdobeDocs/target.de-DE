---
keywords: Übersicht und Referenz
description: Erfahren Sie, wie Sie mit Adobe [!DNL Target] mit Adobe Campaign E-Mail-Inhalte optimieren können.
title: Integration von Target in Adobe Campaign
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 605b8fe4-e32f-43bc-9131-245008b655e1
TQID: https://experienceleague.adobe.com/RMW9ijj8UqzrDr1-PKwwfw5aWfH4YmtSi1HR7rLDSZ4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '422'
ht-degree: 29%
---
# [!DNL Target] mit Adobe Campaign integrieren {#campaign-target-integration}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie [!DNL Target] und [!DNL Adobe Campaign] zusammenarbeiten, um den E-Mail-Inhalt zu optimieren, einschließlich der Einschränkungen und Schritte zum Einschließen eines [!DNL Target]-Angebots in eine E-Mail.

>[!ENDSHADEBOX]

[!DNL Target] mit [!DNL Adobe Campaign] optimiert E-Mail-Inhalte. In [!DNL Target] wird ein Umleitungsangebot erstellt, und [!DNL Adobe Campaign] verwaltet die E-Mail-Angebote. Beispielsweise können für männliche und weibliche Empfänger unterschiedliche Angebote angezeigt werden.

## So funktioniert die Integration {#how-it-works}

Die Integration erfolgt, wenn die E-Mail geöffnet wird. Wenn der Kunde die E-Mail öffnet, wird [!DNL Target] aufgerufen und eine dynamische Version des Inhalts wird angezeigt. Der Inhalt besteht aus einem statischen Bild, das von allen Browsern unterstützt wird. [!DNL Target] verfolgt die Reaktion auf das Angebot auf Audience- oder Sitzungsebene, und diese Daten sind in [!DNL Target] Berichten verfügbar.

[!DNL Target] kann die folgenden Daten verfolgen:

* Benutzeragent
* IP-Adresse
* Geografischer Standort
* Segment, das mit der Besucher-ID in [!DNL Target] verknüpft ist (vorbehaltlich der gesetzlichen Genehmigung)
* Daten vom Datamart [!DNL Campaign]

Beide Lösungen werden verwendet, um verschiedene Teile der Integration einzurichten:

| Lösung | Teil der Integration |
|---|---|
| [!DNL Target] | Die Raw Box und das Erlebnis |
| [!DNL Campaign] | Der Versand |

>[!NOTE]
>
>Wenn Sie eine Rawbox mit [!DNL Target] verwenden, lesen Sie den wichtigen Sicherheitshinweis unter [Erstellen von Zulassungslisten mit Hosts, die autorisiert sind, Mbox-Aufrufe an Target zu senden](/help/main/administrating-target/hosts.md#allowlist).

## Einschränkungen {#limitations}

Die Integration weist die folgenden Einschränkungen auf:

* Inhalte können nicht personalisiert werden, da nur ein Bild verwendet werden kann.
* Tracking ist in [!DNL Adobe Campaign] nicht konsolidiert.
* Es gibt kein einheitliches Benutzererlebnis.

## Bevor Sie beginnen {#section_FF19BF1BCA064260930BF6C141313B0E}

Bevor [!DNL Adobe Campaign] zum Einrichten der zielgerichteten E-Mail-Angebote verwendet wird, richten Sie Folgendes in [!DNL Target] ein:

* Zwei oder mehr [!DNL Target] Umleitungsangebote

  Siehe [Umleitungsangebot erstellen](/help/main/c-experiences/c-manage-content/offer-redirect.md).

* Eine [!DNL Target]-Aktivität mit einem Erlebnis für jedes Angebot und der gewünschten [Erfolgsmetrik](/help/main/c-activities/r-success-metrics/success-metrics.md).

  Weitere Informationen finden Sie unter [Zu einer URL umleiten](/help/main/c-experiences/c-visual-experience-composer/redirect-offer.md).

Starten Sie die Aktivität in [!DNL Target], bevor Sie den [!DNL Campaign]-Teil der Integration einrichten.

## [!DNL Target] Angebot in eine [!DNL Adobe Campaign]-E-Mail einschließen {#section_B201BBE27A704E18AF0D553F35695837}

Ein [!DNL Target]-Angebot ist in einer E-Mail in [!DNL Adobe Campaign] als dynamisches Bild enthalten, das von [!DNL Adobe Target] bereitgestellt wird.

1. E-Mail in [!DNL Adobe Campaign] erstellen.

1. Klicken Sie in den E-Mail-Eigenschaften auf **[!UICONTROL Einschließen]** > **[!UICONTROL Dynamisches Bild bereitgestellt von Adobe Target]**.

1. Wählen Sie aus den gemeinsamen Assets das Standardbild aus.

1. Geben Sie den Speicherort an (Rawbox).

1. Geben Sie andere entscheidende Parameter an, zum Beispiel das Geschlecht des Empfängers.

1. Erstellen Sie eine Vorschau für die E-Mail und wählen Sie mindestens einen Empfänger für jedes Angebot aus (in diesem Fall einen männlichen und einen weiblichen Empfänger).

1. Definieren Sie in [!DNL Campaign] den Edge-Server [!DNL Target], der zur Steuerung der Aktivität und des Mandantennamens verwendet wird.

1. Geben Sie das für [!DNL Adobe Experience Cloud] verwendete externe Konto an, damit auf die Ressourcen in der [!DNL Experience Cloud] zugegriffen werden kann.

Weitere Informationen finden Sie in der Dokumentation zu [!DNL Adobe Campaign].

## Video: Integrieren von [!DNL Target] mit [!DNL Campaign] {#video}

>[!VIDEO](https://video.tv.adobe.com/v/3508013?captions=ger)

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-campaign-and-target.md}}
