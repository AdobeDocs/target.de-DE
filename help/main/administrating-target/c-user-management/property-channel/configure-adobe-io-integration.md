---
keywords: Integration; Rollen; Benutzerberechtigungen; Admin Console
description: Erfahren Sie, wie Sie bestehenden Adobe I/O-Integrationen Zugriff auf alle Arbeitsbereiche mit der gewünschten Rolle in Adobe Target gewähren.
title: Wie gewähre ich Adobe I/O Zugriff auf Arbeitsbereiche und weise Rollen zu?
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
source-git-commit: 3c19f1871b617d86c6ba2ce7842db3aa6e03edab
workflow-type: tm+mt
source-wordcount: '648'
ht-degree: 50%
---
# Zugriff von Adobe I/O-Integrationen auf Arbeitsbereiche gewähren und Rollen zuweisen

[!UICONTROL Enterprise-Berechtigungen] ermöglichen es [!DNL Target]-Kunden, eine einzelne Organisation zu verwenden, sie jedoch in Arbeitsbereiche für ihre verschiedenen Teams oder Workflows aufzuteilen.

>[!NOTE]
>
>Die Funktionalitäten für Eigenschaften und Berechtigungen sind als Bestandteil der Lösung [Target Premium](/help/main/c-intro/intro.md#premium) verfügbar. In [!DNL Target Standard] sind sie nur mit einer [!DNL Target Premium]-Lizenz verfügbar.

Die Funktion [!UICONTROL Unternehmensberechtigungen] ermöglicht eine effektive Skalierung von Optimierungsprogrammen über Teams hinweg. Die Funktion war zwar in der [!DNL Target]-Benutzeroberfläche verfügbar, die Admin-APIs werden aber erst seit Anfang 2019 unterstützt. In der [!DNL Target]-Version vom Februar 2019 aktualisierte Adobe die Admin-APIs, sodass Sie über das Integrationskonto auf alle in Ihrem Unternehmen erstellten Arbeitsbereiche zugreifen können. Während Admin-APIs früher nur auf den Standardarbeitsbereich beschränkt waren, gewährte die Aktualisierung vom Februar 2019 Zugriff auf alle Arbeitsbereiche mit [!UICONTROL Zugriff auf Genehmigende Person].

Mit der Version vom [!DNL Target] September 2019 bieten [!DNL Target] [!UICONTROL Unternehmensberechtigungen] den Kunden die folgenden Zugriffssteuerungen:

* Sie können die Arbeitsbereiche auswählen, auf die die Integration angewendet wird.
* Sie können der Adobe I/O-Integration eine Rolle zuweisen: [!UICONTROL Genehmigende Person], [!UICONTROL Bearbeiter] oder [!UICONTROL Beobachter].

Dieses Update unterstützt die folgenden Anwendungsfälle:

* Gewähren Sie der Adobe I/O-Integration zu Berichtszwecken Zugriff auf alle Arbeitsbereiche mit der Rolle [!UICONTROL Beobachter] ohne Rechte zum Erstellen oder Bearbeiten von Ressourcen.
* Sie können der Adobe I/O-Integration Zugriff auf ausgewählte Arbeitsbereiche mit der entsprechenden Rolle gewähren, damit ein zentrales Team API-basierte Änderungen in nur wenigen Arbeitsbereichen vornehmen kann.
* Sie können jedem Team, das seinen eigenen Arbeitsbereich hat und APIs nutzen möchte, seine eigene Integration bereitstellen und eine entsprechende Rolle dafür auswählen.
* Sie können die obigen Szenarien beliebig kombinieren.

**Erforderliche Aktion**: Diejenigen Kunden, die derzeit APIs für CRUD-Vorgänge für Ressourcen (Aktivitäten, Zielgruppen, Angebote und Berichte) in allen Arbeitsbereichen verwenden, müssen ihrer vorhandenen Adobe I/O-Integration Zugriff auf alle Arbeitsbereiche erteilen und die entsprechende Rolle gemäß dem Anwendungsfall zuweisen. Wählen Sie dazu jedes [!DNL Target] [!UICONTROL Produktprofil] in der [!DNL Adobe Admin Console] aus und fügen Sie die Integration(en) auf der Registerkarte [!UICONTROL Integration] hinzu. Vor der Version vom September verwendeten alle Integrationen Zugriff auf [!UICONTROL Genehmigende Person], unabhängig von der Auswahl aus der Dropdown-Liste [!UICONTROL Produktrolle]. Jetzt können Sie die gewünschte Rolle auswählen.

>[!NOTE]
>
>Wenn diese Aktion nicht ausgeführt wird, werden nach der Version vom [!DNL Target]. September 2019 die Zugriffssteuerungen aktiviert und Sie sehen den Zugriff auf nur den Standardarbeitsbereich, wenn Sie derzeit so eingerichtet sind. Das vorzeitige Einrichten von Integrationen hat keine Nachteile. Je früher Sie diese Änderung vornehmen, desto besser. Je nach der Anzahl der Arbeitsbereiche in Ihrer Organisation dauert dieser Prozess nur wenige Klicks, um eine vorhandene Integration in Arbeitsbereiche mit der gewünschten Rolle hinzuzufügen.

**So gewähren Sie Adobe I/O-Integrationen Zugriff auf Arbeitsbereiche und weisen eine Rolle zu:**

1. Öffnen Sie die **[Adobe Admin Console](https://adminconsole.adobe.com)**.

1. Klicken Sie auf die Registerkarte **[!UICONTROL Produkte]** und wählen Sie dann den Namen des gewünschten Produkts aus.

   ![Produkt in Adobe Admin Console auswählen](/help/main/administrating-target/c-user-management/property-channel/assets/io-choose-product.png)

1. Wählen Sie den gewünschten Arbeitsbereich (Produktprofil) aus.

   ![Produktprofil auswählen](/help/main/administrating-target/c-user-management/property-channel/assets/io-select-product-profile.png)

1. Klicken Sie auf die Registerkarte **[!UICONTROL Integrationen]**.

   ![Tab „Integrationen“](/help/main/administrating-target/c-user-management/property-channel/assets/integrations-tab.png)

1. (Bedingt) Um eine neue Integration hinzuzufügen, klicken Sie auf **[!UICONTROL Integration hinzufügen]**, wählen Sie die gewünschte Integration aus und klicken Sie dann auf **[!UICONTROL Speichern]**.

1. Wählen Sie in der Dropdown-Liste **[!UICONTROL Produktrolle]** die gewünschte Rolle für diesen Arbeitsbereich aus:

   | Rolle | Beschreibung |
   |--- |--- |
   | Genehmiger | Kann Aktivitäten erstellen, bearbeiten, aktivieren oder stoppen. |
   | Bearbeiter | Kann Aktivitäten erstellen und bearbeiten, bevor sie live sind, kann aber nicht den Start einer Aktivität genehmigen. |
   | Beobachter | Kann Aktivitäten anzeigen, aber nicht erstellen oder bearbeiten. |
   | Publisher | Ähnlich wie die Beobachterrolle (kann Aktivitäten anzeigen, aber nicht erstellen oder bearbeiten). Jedoch verfügt die Publisher-Rolle zusätzlich über die Berechtigung zum Aktivieren von Aktivitäten. |

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-configure-adobe-io-integration.md}}
