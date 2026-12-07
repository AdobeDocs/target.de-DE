---
keywords: Übersicht und Referenz
description: Erfahren Sie, wann ein Besucherprofil in Adobe Target abläuft und wie Sie die Profillebensdauer verlängern.
title: Lebensdauer des Besucherprofils
feature: Audiences
role: Admin
level: Beginner
exl-id: 70cb5e3b-ed6d-450d-8c6e-f1bfe8d26e54
TQID: https://experienceleague.adobe.com/yMfacKgQthOmpfhFiuO-jGGPWZh5VrliOSi0TQ-uis0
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
source-wordcount: '150'
ht-degree: 35%
---
# Lebensdauer des Besucherprofils {#visitor-profile-lifetime}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wann ein Besucherprofil in [!DNL Adobe Target] abläuft und wie Sie die Profillebensdauer verlängern können.

>[!ENDSHADEBOX]

Standardmäßig läuft ein Besucherprofil in [!DNL Adobe Target] nach 14 Tagen Inaktivität für diesen Besucher ab. Diese Profillebensdauer kann ohne zusätzliche Kosten auf bis zu 90 Tage verlängert werden. Um sie zu erweitern, [wenden Sie sich an die Kundenunterstützung oder den Adobe-Berater](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

Für eine Verlängerung der Profillebensdauer ist kein Herunterladen einer neuen [!DNL Platform Web SDK]- oder at.js-Datei erforderlich.

Das Ablaufdatum wird für vorhandene Profile nicht zurückgesetzt:

* Wenn ein früherer Besucher nicht innerhalb von 15 Tagen zurückkehrt, läuft das Profil ab.
* Wenn ein früherer Besucher vor Ablauf des ursprünglichen zweiwöchigen Profils zurückkehrt, wird das Profil auf die verlängerte Lebensdauer zurückgesetzt.
* Für alle neuen Besucherprofile wird die verlängerte Profillebensdauer festgelegt.
