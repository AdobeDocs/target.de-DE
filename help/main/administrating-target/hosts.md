---
keywords: Host;Hosts;Hostgruppe;Fehlerbehebung;Best Practices;ubox;Umleitungen;Umleitung;Whitelist;Zulassungsliste;Blacklist;Blockierungsliste
description: Erfahren Sie, wie Sie Ihre Websites und Vorproduktionsumgebungen organisieren, um die Verwaltung und das separate Reporting in Adobe Target zu erleichtern.
title: Was sind Hosts und wie verwende ich sie?
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: 31c661c0-686d-440e-ad58-864fb853b1c4
TQID: 'https://experienceleague.adobe.com/xgqNVseu3l-0JjsJuUp74zkyYDAs3klz1YllL64vHWo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 3c19f1871b617d86c6ba2ce7842db3aa6e03edab
workflow-type: tm+mt
source-wordcount: '1097'
ht-degree: 21%
---
# Hosts

Organisieren Sie Ihre Sites und Vorproduktionsumgebungen für einfache Verwaltung und separates Reporting in [!DNL Adobe Target].

Das Hauptziel bei der Hostverwaltung besteht darin, dafür zu sorgen, dass auf der Seite nicht versehentlich inaktive Inhalte erscheinen. Mit der Host-Verwaltung können Berichtsdaten auch nach [Umgebung](/help/main/administrating-target/environments.md) getrennt werden.

Ein Host ist jede Domain, von der eine [!DNL Target]-Anfrage gesendet wird. Auf einer Website ist dies normalerweise die Eigenschaft `location.hostname` der URL, die die [!DNL Target]-Anfrage stellt.

Standardmäßig beschränkt [!DNL Target] keinen Host, der [!DNL Target] Anfragen stellen und [!DNL Target] Antworten erhalten kann. Wenn neue Hosts Anfragen stellen, funktionieren sie automatisch. Dieser Prozess ermöglicht auch Tests in verschiedenen Domains, die Sie nicht kennen oder nicht vorhersehen können. Wenn Sie dieses Standardverhalten überschreiben möchten, können Sie eine Zulassungsliste oder eine Blockierungsliste einrichten, um zu begrenzen, welche Hosts mit [!DNL Target] funktionieren.

{{permissions-update}}

Um Hosts zu verwalten, klicken Sie auf **[!UICONTROL Administration]** > **[!UICONTROL Hosts]**.

## Erkennen von Hosts {#concept_0D4B43E23AA9408F8B28A57ED754BF65}

Um einen Host zu erkennen und ihn zur Liste [!UICONTROL Hosts] hinzuzufügen, müssen die folgenden Bedingungen erfüllt sein:

* Mindestens eine [!DNL Target]-Anfrage muss auf dem Host vorhanden sein
* Eine Seite auf dem Host muss Folgendes enthalten:

  * Eine genaue at.js-Referenz
  * Eine [!DNL Target]-Anfrage oder eine automatisch generierte globale [!DNL Target]-Anfrage

* Die Seite mit der [!DNL Target]-Anfrage muss in einem Browser angezeigt werden

Nachdem die Seite angezeigt wurde, wird der Host in der Liste [!UICONTROL Hosts] aufgeführt, sodass Sie ihn in einer Umgebung verwalten und Aktivitäten und Tests in der Vorschau anzeigen und starten können.

>[!NOTE]
>
>Dies umfasst sämtliche persönlichen Entwicklungsserver.

Stellen Sie nach dem Hinzufügen eines Hosts zur [!UICONTROL Hostgruppenliste] sicher, dass der Host erkannt wird.

1. Klicken Sie auf **[!UICONTROL Administration]** > **[!UICONTROL Hosts]**.
1. Wird der Host nicht angezeigt, aktualisieren Sie den Browser.

   Standardmäßig wird ein neu erkannter Host in der [!UICONTROL Produktionsumgebung] platziert. Die [!UICONTROL Produktionsumgebung] ist die sicherste Umgebung, da sie die Anzeige inaktiver Aktivitäten von diesen Hosts nicht zulässt.

1. (Bedingt) Klicken Sie auf das Symbol **[!UICONTROL Verschieben]** ( ![Verschieben-Symbol](/help/main/assets/icons/MoveTo.svg) ), um den Host in die [!UICONTROL Entwicklungs-], [!UICONTROL Staging] oder eine andere Umgebung zu verschieben.

>[!NOTE]
>
>Die [!UICONTROL Produktionsumgebung &#x200B;] kann nicht gelöscht werden, auch nicht, wenn sie umbenannt wird. Es wird davon ausgegangen, dass in dieser Umgebung die endgültigen, aktiven Aktivitäten und Tests durchgeführt werden. In der Standardumgebung ist es nicht zulässig, inaktive Kampagnen anzuzeigen.

## Sortieren oder Durchsuchen der Hosts-Liste {#section_068B23C9D8224EB78BC3B7C8580251B0}

Um die Liste [!UICONTROL Hosts] zu sortieren, klicken Sie auf eine beliebige Spaltenüberschrift ([!UICONTROL Name], [!UICONTROL Umgebung] oder [!UICONTROL Zuletzt angefordert]), um die Liste in auf- oder absteigender Reihenfolge zu sortieren.

Um die Liste [!UICONTROL Hosts] zu durchsuchen, geben Sie einen Suchbegriff in das Feld [!UICONTROL Hosts suchen] ein.

## Erstellen Sie Zulassungslisten mit Hosts, die autorisiert sind, [!DNL Target] Anfragen an [!DNL Target] zu senden. {#allowlist}

Sie können eine Zulassungsliste erstellen, die Hosts (Domains) angibt, die autorisiert sind, [!DNL Target] Anfragen an [!DNL Target] zu senden. Alle anderen Hosts, die Anfragen generieren, erhalten eine auskommentierte Autorisierungsfehlerantwort. Standardmäßig registriert sich jeder Host, der eine [!DNL Target]-Anfrage enthält, bei [!DNL Target] in der [!UICONTROL Produktionsumgebung] und hat Zugriff auf alle aktiven und genehmigten Aktivitäten. Wenn dieser Ansatz nicht erwünscht ist, können Sie stattdessen die Zulassungsliste verwenden, um bestimmte Hosts aufzuzeichnen, die für [!DNL Target] Anfragen und den Empfang von [!DNL Target] Inhalten geeignet sind. Alle Hosts werden weiterhin in der Liste [!UICONTROL Hosts] angezeigt. Umgebungen können weiterhin verwendet werden, um diese Hosts zu gruppieren und jedem unterschiedliche Ebenen zuzuweisen, z. B. ob der Host aktive und/oder inaktive Aktivitäten sehen kann.

So erstellen Sie eine Zulassungsliste:

1. Klicken Sie in der Liste [!UICONTROL Hosts] auf **[!UICONTROL Hosts autorisieren]**.
1. Aktivieren Sie den Umschalter **[!UICONTROL Autorisierte Hosts für die Inhaltsbereitstellung aktivieren]**.
1. Fügen Sie die gewünschten Hosts nach Bedarf in das Feld **[!UICONTROL Host enthält]** ein.

   Es können mehrere Hosts, einer pro Zeile, aufgeführt sein.

1. Fügen Sie die gewünschten Hosts in das Feld **[!UICONTROL Host enthält]** nicht wie gewünscht hinzu.

   Es können mehrere Hosts, einer pro Zeile, aufgeführt sein.

1. Klicken Sie auf **[!UICONTROL Speichern]**.

Wenn eine [!DNL Target]-Anfrage auf einem nicht autorisierten Host erfolgt, antwortet der Aufruf mit `/* no display - unauthorized mbox host */`.

>[!IMPORTANT]
>
>**Best Practices für die Sicherheit**: Wenn Sie die Ubox-Funktion von [!DNL Target] verwenden, steuert diese Zulassungsliste auch die Liste der Domains, zu denen Ihre [Weiterleitungen](https://experienceleague.adobe.com/docs/target-dev/developer/implement-email/working-with-redirectors.html?lang=de){target=_blank} navigieren können. Stellen Sie sicher, dass Sie alle Domains hinzufügen, zu denen Sie umleiten möchten, wenn Sie ubox als Teil Ihrer Implementierung verwenden. Wenn die Zulassungsliste nicht angegeben ist, kann [!DNL Adobe] die Umleitungs-URLs nicht überprüfen und vor potenziellen böswilligen Umleitungen schützen.
>
>Die Zulassungsliste hat Vorrang vor Umgebungen. Löschen Sie alle Hosts, bevor Sie die Zulassungsliste-Funktion verwenden, dann werden nur die von der -Hosts zulässigen Hosts in Ihrer Hosts-Liste angezeigt. Anschließend können Sie die Hosts in die gewünschten Umgebungen verschieben.

Manchmal erscheinen Hosts anderer Sites in Ihren Umgebungen. Eine Domain wird in der Liste angezeigt, wenn die Domain at.js aufruft. Wenn beispielsweise eine Ihrer Webseiten auf den Server eines anderen kopiert wird, wird diese Domain in Ihrer Umgebung angezeigt. Es können auch Domänen von Spider-Engines, Übersetzungssites oder lokalen Festplatten angezeigt werden.

In Fällen, in denen `mboxHost` an einen API-Aufruf weitergegeben wird, wird die Konversion für die weitergegebene Umgebung aufgezeichnet. Wenn keine Umgebung übergeben wird, ist für den Host im Aufruf standardmäßig [!UICONTROL Produktion] eingestellt.

Sie können auch eine Blockierungsliste erstellen, die Hosts (Domains) angibt, die keine [!DNL Target] Anfragen an [!DNL Target] senden können, indem Sie die gewünschten Hosts im Feld [!UICONTROL Host enthält nicht] hinzufügen.

>[!NOTE]
>
>Die Liste [!UICONTROL Autorisierte Hosts] wird sowohl für [!DNL Target] Hosts als auch für Standard-Weiterleitungs-Hosts verwendet. Fügen Sie alle vorhandenen Domains hinzu, die für die Verwendung der [!DNL Adobe Target] JavaScript SDK (at.js) *genehmigt wurden, UND* alle Domains, die in den Standard-Umleitungs-URLs des Posteingangs verwendet werden. Fügen Sie der Zulassungsliste in Zukunft alle neuen ähnlichen Domains hinzu.

## Löschen eines Hosts {#section_F56355BA4BC54B078A1A8179BC954632}

Sie können einen Host, der nicht mehr gebraucht wird, löschen.

1. Klicken Sie in der Liste [!UICONTROL Hosts] auf das Symbol **[!UICONTROL Löschen]** ( Symbol ![Löschen](/help/main/assets/icons/DeleteOutline.svg) ).
1. Klicken Sie auf **[!UICONTROL Löschen]**, um den Löschvorgang zu bestätigen.

>[!NOTE]
>
>Der Host wird erneut aufgelistet, wenn jemand zu einer Seite navigiert, die eine [!DNL Target]-Anfrage auf dem Host enthält.

## Fehlerbehebung für Hosts {#concept_B3D7583FA4BB480382CC7453529FE1B7}

Probieren Sie folgende Methoden zur Fehlerbehebung aus, falls Probleme mit Ihren Hosts auftreten:

**Host wird für Ihr Konto nicht in der Liste angezeigt.**

* Aktualisieren Sie die Seite [!UICONTROL Hosts] Ihres Browsers.
* Vergewissern Sie sich, dass die [!DNL Target]-Anfrage korrekt ist, einschließlich der at.js-Referenz.
* Versuchen Sie, zu einer der [!DNL Target] Anfragen auf dem Host zu navigieren. Möglicherweise wurde nie eine [!DNL Target]-Anfrage auf dem Host in einem Browser gerendert.

**In der [!UICONTROL Hostgruppenliste] werden zufällige oder unbekannte Domänen angezeigt.**

Eine Domain wird in der Liste angezeigt, wenn von der Domain eine Anfrage an [!DNL Target] gesendet wurde. Häufig werden Domänen von Spider-Engines, Übersetzungssites oder lokalen Festplatten angezeigt. Wenn eine aufgeführte Domain von Ihrem Team nicht verwendet wird, können Sie auf [!UICONTROL Löschen] klicken, um sie zu entfernen.

**Meine [!DNL Target]-Anfrage gibt /&#42; keine Anzeige zurück - Nicht autorisierter Mbox-Host &#42;/.**

Wenn eine [!DNL Target]-Anfrage auf einem nicht autorisierten Host erfolgt, antwortet die Anfrage mit /&#42; Keine Anzeige - Nicht autorisierter Mbox-Host &#42;/.

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-hosts.md}}
