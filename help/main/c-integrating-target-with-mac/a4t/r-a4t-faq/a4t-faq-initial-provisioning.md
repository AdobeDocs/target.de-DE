---
keywords: FAQ; häufig gestellte Fragen; Analytics für Target; a4t; Bereitstellung; Bereitstellen; Adobe Experience Cloud
description: Hier finden Sie Antworten auf Fragen, die häufig zur Bereitstellung von Analytics für [!DNL Target] (A4T) gestellt werden, wodurch das Analytics-Reporting für [!DNL Target]-Aktivitäten aktiviert wird.
title: Erste Bereitstellung – Häufig gestellte Fragen zu A4T
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate
exl-id: 4b098444-3e5b-45e3-b635-1857c2c8d183
TQID: 'https://experienceleague.adobe.com/O2NhhiytLUaXarno3zH4DHi4EechHxUCMr8QifbEltw'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '410'
ht-degree: 9%
---
# Erste Bereitstellung – Häufig gestellte Fragen zu A4T {#a4t-faq-initial-provisioning}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie eine mehrseitige A4T-Aktivität einrichten, überprüfen, ob A4T aktiviert ist, und wie Sie Bereitstellungsprobleme beheben.

>[!ENDSHADEBOX]

Auf dieser Seite werden häufig gestellte Fragen zur Bereitstellung von [!DNL Adobe Analytics] als Berichtsquelle für [!DNL Adobe Target] (A4T) beantwortet.

+++ Einrichten einer mehrseitigen A4T-Aktivität

Ein grundlegender mehrseitiger A4T-Anwendungsfall wird wie folgt implementiert:

* Implementieren Sie die JavaScript-Bibliotheken für [!DNL Target] und [!DNL Analytics] in der Aktivitäts-Landingpage oder -URL. Durch die Implementierung beider Lösungen werden die Daten von [!DNL Target] mit den Daten von [!DNL Analytics] für jeden Besucher zusammengefügt. Diese Daten verbleiben in [!DNL Analytics], bis sie ablaufen, wobei die Standardgültigkeit auf 90 Tage festgelegt ist.

* Implementieren Sie für die übrigen Seiten der Site, auf denen nur die [!DNL Analytics] Metriken verfolgt werden sollen, [!DNL Analytics]. Es ist nicht erforderlich, [!DNL Target] auf diesen Seiten zu implementieren. Die auf diesen Seiten erfassten [!DNL Analytics] Metriken werden automatisch mit der Aktivität [!DNL Target] verknüpft, für die sich der Besucher ursprünglich qualifiziert hat, basierend auf den [!DNL Target] Informationen, die von der Landingpage an diesen Besucher angehängt wurden.

+++

+++ Überprüfen, ob A4T für ein Target-Konto aktiviert ist {#section_4437D284448F4313BF953D4B6EDBACA6}

Bevor bei der Definition einer [!DNL Analytics]-Aktivität eine Report Suite ausgewählt werden kann, sind sowohl ein [!DNL Analytics]-Benutzerkonto als auch ein [!DNL Target]-Benutzerkonto erforderlich. Die Benutzerkonten müssen wie in [Berechtigungen für A4T](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md#a4t-permissions) beschrieben konfiguriert werden.

Nachdem der Benutzer Mitglied in einer oder mehreren [!DNL Experience Cloud] Gruppen ist, die Zugriff auf [!DNL Analytics] und [!DNL Target] haben, und Zugriff auf alle Report Suites hat, sollte die Option zum Erstellen eines A/B-Tests, der [!DNL Analytics] verwendet, unter **[!UICONTROL Aktivität erstellen]** angezeigt werden.

Sollten Probleme bei der Bereitstellung auftreten, überprüfen Sie, ob A4T richtig bereitgestellt wird.

+++

+++ Report Suites werden nicht geladen, Analytics-Optionen oder A4T-Berichte fehlen oder Target-Berichte sind leer

Die folgenden Probleme haben dieselbe Grundursache:

* Die Report Suites werden nicht geladen.
* Die [!DNL Analytics] Optionen werden in [!DNL Target] nicht angezeigt.
* Die A4T-Berichte werden nicht in [!DNL Analytics] angezeigt.
* Die Berichte in [!DNL Target] sind leer.

Überprüfen Sie Folgendes, wenn eines dieser Probleme auftritt:

* Stellen Sie sicher, dass die Konten [!DNL Analytics] und [!DNL Target] in den Konten [!DNL Experience Cloud] verknüpft sind.
* Einige Kunden verwenden mehrere [!DNL Analytics] Unternehmensanmeldungen in derselben [!DNL Experience Cloud] Firma. Stellen Sie bei mehreren Anmeldungen sicher, dass das letzte [!DNL Analytics] Unternehmen, das sich bei angemeldet hat, mit dem [!DNL Target]-Konto für die Integration verknüpft ist.
* Nach mehreren Stunden Anmeldung bei der [!DNL Experience Cloud] kann die Sitzung [!DNL Analytics] manchmal ablaufen. Melden Sie sich ab und dann wieder an und versuchen Sie es dann erneut.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-initial-provisioning.md}}
