---
keywords: Host;Hosts;Hostgruppe;Fehlerbehebung;Best Practices;ubox;Umleitungen;Umleitung;Whitelist;Zulassungsliste;Blacklist;Blockierungsliste
description: Erfahren Sie, wie Sie die Websites und Vorproduktionsumgebungen organisieren, um die Verwaltung und das separate Reporting in Adobe zu vereinfachen [!DNL Target].
title: Hosts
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
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1016'
ht-degree: 6%
---
# Hosts {#hosts}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie [!DNL Target] Hosts erkennt, wie Sie sie mit Sortieren, Suchen, Zulassungslisten und Löschen verwalten und wie Sie gängige Host-Probleme beheben können.

>[!ENDSHADEBOX]

Organisieren Sie die Sites und Vorproduktionsumgebungen, um die Verwaltung und das Reporting in [!DNL Adobe Target] zu vereinfachen. Das Hauptziel bei der Hostverwaltung besteht darin, dafür zu sorgen, dass auf der Seite nicht versehentlich inaktive Inhalte erscheinen. Die Hostverwaltung trennt Berichtsdaten auch nach [Umgebung](/help/main/administrating-target/environments.md).

Ein Host ist jede Domain, von der eine [!DNL Target]-Anfrage gesendet wird. Auf einer Website ist dies normalerweise die Eigenschaft `location.hostname` der URL, die die [!DNL Target]-Anfrage stellt.

Standardmäßig beschränkt [!DNL Target] nicht die Hosts, die [!DNL Target] Anfragen stellen und [!DNL Target] Antworten erhalten können. Wenn neue Hosts Anfragen stellen, funktionieren sie automatisch. Dieser Prozess ermöglicht auch Tests für verschiedene Domains, die unbekannt sind oder nicht vorhergesehen werden können. Um dieses Standardverhalten zu überschreiben, richten Sie eine -Zulassungsliste oder -ein, um zu begrenzen, welche Hosts mit [!DNL Target] funktionieren.

{{permissions-update}}

Um Hosts zu verwalten, klicken Sie auf **[!UICONTROL Administration]** > **[!UICONTROL Hosts]**.

## Erkennen von Hosts {#recognizing-hosts}

>[!NOTE]
>
>Die **[!UICONTROL Produktionsumgebung]** kann nicht gelöscht werden, selbst wenn sie umbenannt wurde. Es wird davon ausgegangen, dass in dieser Umgebung die endgültigen, aktiven Aktivitäten und Tests bereitgestellt werden. In der Standardumgebung ist es nicht zulässig, inaktive Kampagnen anzuzeigen.

Um einen Host zu erkennen und ihn zur Liste **[!UICONTROL Hosts]** hinzuzufügen, müssen die folgenden Bedingungen erfüllt sein:

* Mindestens eine [!DNL Target]-Anfrage muss auf dem Host vorhanden sein.
* Eine Seite auf dem Host muss eine genaue at.js-Referenz und eine [!DNL Target]-Anfrage oder eine automatisch generierte globale [!DNL Target]-Anfrage haben.
* Die Seite mit der [!DNL Target]-Anfrage muss in einem Browser angezeigt werden.

Nachdem die Seite angezeigt wurde, wird der Host in der Liste **[!UICONTROL Hosts]** aufgeführt. Dadurch kann der Host in einer Umgebung verwaltet werden und Aktivitäten und Tests können in der Vorschau angezeigt und gestartet werden. Dies umfasst sämtliche persönlichen Entwicklungsserver.

So stellen Sie sicher, dass ein Host erkannt wird, nachdem er der Liste **[!UICONTROL Hosts]** hinzugefügt wurde:

1. Klicken Sie auf **[!UICONTROL Administration]** > **[!UICONTROL Hosts]**.

   ![Host-Menü](assets/hosts.png)

1. Wenn der Host nicht aufgeführt ist, aktualisieren Sie den Browser.

   Standardmäßig wird ein neu erkannter Host in der **[!UICONTROL Produktionsumgebung]** platziert. Die **[!UICONTROL Produktionsumgebung]** ist die sicherste Umgebung, da sie die Anzeige inaktiver Aktivitäten von diesen Hosts nicht zulässt.

1. Klicken Sie bei Bedarf auf das Symbol **[!UICONTROL Verschieben]** ( ![Verschieben-Symbol](/help/main/assets/icons/MoveTo.svg) ), um den Host in die **[!UICONTROL Entwicklungs-]**, **[!UICONTROL Staging]** oder eine andere Umgebung zu verschieben.

1. Um die Liste **[!UICONTROL Hosts]** zu sortieren, klicken Sie auf eine beliebige Spaltenüberschrift (**[!UICONTROL Name]**, **[!UICONTROL Umgebung]** oder **[!UICONTROL Zuletzt angefordert]**), um die Liste in auf- oder absteigender Reihenfolge zu sortieren.

1. Um die Liste **[!UICONTROL Hosts]** zu durchsuchen, geben Sie einen Suchbegriff in das Feld **[!UICONTROL Hosts suchen]** ein.

1. Klicken Sie in der Liste **[!UICONTROL Hosts]** auf das Symbol **[!UICONTROL Löschen]** ( Symbol ![Löschen](/help/main/assets/icons/DeleteOutline.svg) ).

1. Klicken Sie auf **[!UICONTROL Löschen]**, um den Löschvorgang zu bestätigen.

   >[!NOTE]
   >
   >Der Host wird erneut aufgelistet, wenn jemand zu einer Seite navigiert, die eine [!DNL Target]-Anfrage auf dem Host enthält.

## Erstellen einer Zulassungsliste {#allowlist}

Eine Zulassungsliste gibt die Hosts (Domains) an, die autorisiert sind, [!DNL Target] Anfragen an [!DNL Target] zu senden. Alle anderen Hosts, die Anfragen generieren, erhalten eine auskommentierte Autorisierungsfehlerantwort.

Standardmäßig registriert sich jeder Host, der eine [!DNL Target]-Anfrage enthält, bei [!DNL Target] in der **[!UICONTROL Produktionsumgebung]** und hat Zugriff auf alle aktiven und genehmigten Aktivitäten. Wenn dieser Ansatz nicht erwünscht ist, verwenden Sie die -Zulassungsliste, um die spezifischen Hosts aufzuzeichnen, die für [!DNL Target]-Anfragen und den Empfang von [!DNL Target]-Inhalten geeignet sind. Alle Hosts werden weiterhin in der Liste **[!UICONTROL Hosts]** angezeigt, und Umgebungen können diese Hosts gruppieren und ihnen unterschiedliche Ebenen zuweisen, z. B. ob der Host aktive und inaktive Aktivitäten sehen kann.

>[!IMPORTANT]
>
>**Best Practices für die Sicherheit:** Wenn die Ubox-Funktion von [!DNL Target] verwendet wird, steuert diese Zulassungsliste auch die Liste der Domains, zu denen die [Weiterleitungen](https://experienceleague.adobe.com/docs/target-dev/developer/implement-email/working-with-redirectors.html?lang=de){target=_blank} navigieren können. Fügen Sie alle Domains hinzu, zu denen Umleitungen gewünscht werden, wenn ubox Teil der Implementierung ist. Wenn die Zulassungsliste nicht angegeben ist, kann [!DNL Adobe] die Umleitungs-URLs nicht überprüfen und vor potenziellen böswilligen Umleitungen schützen.
>
>Die Zulassungsliste hat Vorrang vor Umgebungen. Löschen Sie alle Hosts, bevor Sie die Funktion Zulassungsliste verwenden, sodass nur die von der Zulassungsliste zugelassenen Hosts in der Liste der Hosts angezeigt werden. Die Hosts können dann in die gewünschte Umgebung verschoben werden.

So erstellen Sie eine Zulassungsliste:

1. Klicken Sie in der Liste **[!UICONTROL Hosts]** auf **[!UICONTROL Hosts autorisieren]**.

   ![Host-Menü](assets/host_create.png)

1. Aktivieren Sie den Umschalter **[!UICONTROL Autorisierte Hosts für die Inhaltsbereitstellung aktivieren]**.

1. Fügen Sie die gewünschten Hosts in das Feld **[!UICONTROL Host enthält]** ein.

   Es können mehrere Hosts, einer pro Zeile, aufgeführt sein.

   ![Host-Menü](assets/host_create_2.png)

1. Um eine Blockierungsliste von Hosts (Domains) zu erstellen, die [!DNL Target] Anfragen an [!DNL Target] nicht senden können, fügen Sie die gewünschten Hosts in das Feld **[!UICONTROL Host enthält nicht]** hinzu.

   Es können mehrere Hosts, einer pro Zeile, aufgeführt sein.

1. Klicken Sie auf **[!UICONTROL Speichern]**.

Wenn eine [!DNL Target]-Anfrage auf einem nicht autorisierten Host erfolgt, antwortet der Aufruf mit `/* no display - unauthorized mbox host */`.

Wenn `mboxHost` in einem API-Aufruf übergeben wird, wird die Konversion für die übergebene Umgebung aufgezeichnet. Wenn keine Umgebung übergeben wird, ist für den Host im Aufruf standardmäßig **[!UICONTROL Produktion]** eingestellt.

>[!NOTE]
>
>Die Liste **[!UICONTROL Autorisierte Hosts]** wird sowohl für [!DNL Target] Hosts als auch für Standard-Weiterleitungs-Hosts verwendet. Fügen Sie alle vorhandenen Domains hinzu, die für die Verwendung der [!DNL Adobe Target] JavaScript SDK (at.js) *genehmigt wurden, und* alle Domains, die in den Standard-Umleitungs-URLs des Posteingangs verwendet werden. Fügen Sie der Zulassungsliste in Zukunft alle neuen ähnlichen Domains hinzu.


## Fehlerbehebung bei Hosts {#troubleshooting-hosts}

Geben Sie die folgenden Tipps zur Fehlerbehebung, wenn Probleme mit Hosts auftreten:

* **Der Host wird nicht in der Liste für das Konto angezeigt.**

  * Aktualisieren Sie die Seite **[!UICONTROL Hosts]** im Browser.
  * Vergewissern Sie sich, dass die [!DNL Target]-Anfrage korrekt ist, einschließlich der at.js-Referenz.
  * Versuchen Sie, zu einer der [!DNL Target] Anfragen auf dem Host zu navigieren. Möglicherweise wurde nie eine [!DNL Target]-Anfrage auf dem Host in einem Browser gerendert.

* **In der Liste der Hosts werden zufällige oder unbekannte Domains angezeigt.**

  Eine Domain wird in der Liste angezeigt, wenn eine Anfrage an [!DNL Target] von der Domain gesendet wird, d. h. wenn die Domain at.js aufruft. Wenn beispielsweise jemand eine Web-Seite auf einen anderen Server kopiert, wird diese Domain in der Liste angezeigt. Auch Domains von Spider-Engines, Sprachübersetzer-Sites oder lokalen Laufwerken können angezeigt werden. Wenn die aufgelistete Domain nicht vom Team verwendet wird, klicken Sie auf **[!UICONTROL Löschen]**, um sie zu entfernen.

* **Eine [!DNL Target]-Anfrage gibt `/* no display - unauthorized mbox host */` zurück.**

  Diese Antwort bedeutet, dass die Anfrage auf einem nicht autorisierten Host durchgeführt wurde. Siehe [Erstellen einer Zulassungsliste](#allowlist).

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-hosts.md}}
