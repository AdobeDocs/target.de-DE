---
keywords: Integration; Rollen; Benutzerberechtigungen; Admin Console
description: Erfahren Sie, wie Sie bestehenden Adobe I/O-Integrationen Zugriff auf alle Arbeitsbereiche mit der gewünschten Rolle in Adobe Target gewähren.
title: Zugriff von Adobe I/O-Integrationen auf Arbeitsbereiche gewähren und Rollen zuweisen
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=de#premium newtab=true" tooltip="Hier finden Sie Informationen zum Lieferumfang von Target Premium."
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: 62f6399f-c590-470c-ac3b-e0c84db63112
TQID: 'https://experienceleague.adobe.com/8WUCeb4ztjDdWUEtawLYeC-4FDgn1SiGarmS1hqGNgI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '397'
ht-degree: 16%
---
# Zugriff von Adobe I/O-Integrationen auf Arbeitsbereiche gewähren und Rollen zuweisen {#grant-io-access}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie bestehenden Adobe I/O-Integrationen Zugriff auf die Arbeitsbereiche einer Organisation gewähren und ihnen in [!DNL Target Premium] eine Rolle zuweisen.

>[!ENDSHADEBOX]

**[!UICONTROL Enterprise-Berechtigungen]** ermöglichen es [!DNL Target]-Kunden, eine einzelne Organisation zu verwenden, sie jedoch in Arbeitsbereiche für ihre verschiedenen Teams oder Workflows aufzuteilen. Die Funktion ermöglicht eine effektive Skalierung von Optimierungsprogrammen über Teams hinweg.

>[!NOTE]
>
>Die Funktionalitäten für Eigenschaften und Berechtigungen sind als Bestandteil der Lösung [Target Premium](/help/main/c-intro/intro.md#premium) verfügbar. In [!DNL Target Standard] sind sie nur mit einer [!DNL Target Premium]-Lizenz verfügbar.

## Aktion erforderlich {#action-needed}

Kunden, die derzeit APIs für CRUD-Vorgänge für Ressourcen (Aktivitäten, Zielgruppen, Angebote und Berichte) in allen Arbeitsbereichen verwenden, müssen ihrer bestehenden Adobe I/O-Integration je nach Anwendungsfall Zugriff auf alle Arbeitsbereiche mit der gewünschten Rolle gewähren. Wählen Sie dazu jedes [!DNL Target] **[!UICONTROL Produktprofil]** in der [!DNL Adobe Admin Console] aus und fügen Sie die Integrationen in der Registerkarte **[!UICONTROL Integration]** hinzu. Vor der Version vom September hatten alle Integrationen Zugriff auf **[!UICONTROL Genehmigende Person]**, unabhängig von der Auswahl aus der Dropdown-Liste **[!UICONTROL Produktrolle]**. Die gewünschte Rolle kann jetzt ausgewählt werden.

>[!NOTE]
>
>Wenn diese Aktion nach der Version vom [!DNL Target]. September 2019 nicht ausgeführt wird, werden die Zugriffssteuerungen aktiviert und der Zugriff ist auf den Standardarbeitsbereich beschränkt, sofern die Organisation derzeit auf diese Weise eingerichtet ist. Es gibt keine unerwünschte Reaktion auf die Einrichtung von Integrationen im Voraus, sodass je früher diese Änderung vorgenommen wird, desto besser. Je nach Anzahl der Arbeitsbereiche in der Organisation dauert dieser Prozess nur wenige Klicks, um eine vorhandene Integration in Arbeitsbereiche mit der gewünschten Rolle hinzuzufügen.

## Zugriff gewähren und Rollen zuweisen {#grant-access}

1. Öffnen Sie die **[Adobe Admin Console](https://adminconsole.adobe.com)**.

1. Klicken Sie auf die Registerkarte **[!UICONTROL Produkte]** und wählen Sie dann den Namen des gewünschten Produkts aus.

   ![Produkt in Adobe Admin Console auswählen](/help/main/administrating-target/c-user-management/property-channel/assets/io-choose-product.png)

1. Wählen Sie den gewünschten Arbeitsbereich (Produktprofil) aus.

   ![Produktprofil auswählen](/help/main/administrating-target/c-user-management/property-channel/assets/io-select-product-profile.png)

1. Klicken Sie auf die Registerkarte **[!UICONTROL Integrationen]**.

1. (Bedingt) Um eine neue Integration hinzuzufügen, klicken Sie auf **[!UICONTROL Integration hinzufügen]**, wählen Sie die gewünschte Integration aus und klicken Sie dann auf **[!UICONTROL Speichern]**.

1. Wählen Sie in der Dropdown-Liste **[!UICONTROL Produktrolle]** die gewünschte Rolle für diesen Arbeitsbereich aus. Eine Beschreibung der einzelnen Rollen finden Sie unter [Begriffe und Definitionen](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#terms).

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-configure-adobe-io-integration.md}}
