---
keywords: Arbeitsbereiche;Eigenschaft verwalten;Berechtigungen;Produktkonfiguration;Produktprofil;Rollen;Projekt;Beobachter;Editor;Genehmiger;Publisher
description: Erfahren Sie, wie Sie separate Arbeitsbereiche (Produktprofile) erstellen und dann Benutzern verschiedene Rollen und Berechtigungen für einzelne Seiten, Eigenschaften oder Websites zuweisen.
title: Berechtigungen für Unternehmensbenutzer
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=de#premium newtab=true" tooltip="Hier finden Sie Informationen zum Lieferumfang von Target Premium."
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: 838abe87-dba7-4274-97b4-31a7905846dc
TQID: https://experienceleague.adobe.com/-BGfedOu33CmhLMoKT543SebVtnp-H3DiWhmwO9OkCw
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: cf6b8469-14d0-4c0e-90ee-fb54066a035e
    internal-label: Roles and permissions
  - id: e22d67ea-317b-44f8-abd1-52e07f636ca8
    internal-label: Reporting
  - id: faed1c89-faf7-4df1-910d-a88263e03b15
    internal-label: Target UI
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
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
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fc950ec2e0a310083200c85bfbfa5a8c977b094a
workflow-type: tm+mt
source-wordcount: '2994'
ht-degree: 21%
---
# Berechtigungen für Unternehmensbenutzer {#enterprise-permissions}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Berechtigungen für Unternehmensbenutzer in [!DNL Target Premium] funktionieren: die Begriffe, das Berechtigungsmodell, Beispielszenarien, Einschränkungen und Antworten auf häufige Fragen.

>[!ENDSHADEBOX]

>[!NOTE]
>
>Die Funktionen für **[!UICONTROL Eigenschaften und Berechtigungen]** sind als Teil der [!DNL Target] Premium-Lösung verfügbar. Für [!DNL Target] Standard sind sie nicht ohne [!DNL Target] Premium-Lizenz verfügbar.
>
>Die Implementierung von [!DNL Target] kann jede Version von at.js oder [!DNL Adobe Experience Platform Web SDK] verwenden.

Enterprise-Benutzerberechtigungen sind eine Möglichkeit, den unternehmensweiten Benutzerzugriff auf [!DNL Adobe Target] formell zu verwalten. Benutzer zu [!DNL Target] hinzufügen, Berechtigungen auf Grundlage ihrer Rollen zuweisen und Workspaces für Teams basierend auf verschiedenen Abteilungen, globalen Standorten, Kanälen und anderen logischen Gruppierungen erstellen. Benutzern können die Rollen **[!UICONTROL Beobachter]**, **[!UICONTROL Bearbeiter]**, **[!UICONTROL Genehmiger]** oder **[!UICONTROL Veröffentlicher]** zugewiesen werden.

{{permissions-update}}

[!DNL Target Premium] Kundinnen und Kunden befolgen die Anweisungen in diesem Artikel und in [Konfigurieren von Unternehmensberechtigungen](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md). Informationen dazu, welche Lizenz für die Organisation gilt, finden Sie unter [Benutzer verwalten](/help/main/administrating-target/c-user-management/c-user-management/user-management.md).

>[!IMPORTANT]
>
>Lesen Sie den Abschnitt [Einschränkungen](#caveats), bevor Sie mit Enterprise-Berechtigungen fortfahren.

## Begriffe und Definitionen {#terms}

Die folgenden Begriffe werden in diesem Artikel verwendet und sind möglicherweise neu für Benutzer, die die Funktionen „Eigenschaften“ und „Berechtigungen“ in [!DNL Target] Premium verwenden möchten.

| Begriff | Definition |
|---|---|
| Eigenschaft | Eigenschaften ähneln Eigenschaften innerhalb von [!DNL Adobe Experience Platform] insofern, als sie ein eindeutiges Code-Fragment verwenden, um sie zu unterscheiden. Eine Web-Eigenschaft ist eine Regelbibliothek mit einem Einbettungs-Code. Sie kann eine beliebige Gruppierung aus einer oder mehreren Domains und Subdomains sein.<br><br>Eigenschaften werden aktiviert, indem ein bestimmtes Name/Wert-Paar als Parameter bei jedem Aufruf (Target-Aufruf, API-Aufruf usw.) an [!DNL Target] hinzugefügt wird. Eigenschaften sind bestimmten Kanälen (Web, mobil, E-Mail oder API/Sonstige) zugeordnet. |
| Arbeitsbereich (Produktprofil) | Mithilfe eines Arbeitsbereichs können Organisationen bestimmte Benutzergruppen bestimmten Eigenschaftsgruppen zuweisen. Arbeitsbereiche ähneln auf vielerlei Weise den Report Suites in [!DNL Adobe Analytics]. Arbeitsbereiche werden in den [!DNL Adobe Admin Console for Enterprise] als **[!UICONTROL Produktprofile]** bezeichnet.<br><br>Benutzer können Teil mehrerer Arbeitsbereiche sein und in jedem Arbeitsbereich sogar unterschiedliche Rollen haben. Benutzer können unterschiedliche Ansichten von [!DNL Adobe Target] haben, indem sie zwischen Arbeitsbereichen wechseln, ähnlich wie [!DNL Analytics] Benutzer unterschiedliche Ansichten von [!DNL Analytics] haben, wenn sie zwischen Report Suites wechseln. Arbeitsbereiche können völlig unterschiedliche Zielgruppen, Code-Angebote und Aktivitäten enthalten.<br><br>Alle Zielgruppen und Aktivitäten, die vor der Migration auf das neue Enterprise-Berechtigungsmodell erstellt wurden, werden in der „Standard-Workspace&quot; gruppiert. Alle Aktivitäten, die über [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services] und [!DNL Adobe Target Classic] erstellt wurden, sind ebenfalls Teil der „Standard-Workspace&quot;. |
| Standardarbeitsbereich | Alle bestehenden Arbeitsbereiche (Produktprofile) in [!DNL Admin Console] werden bei der Migration einer Organisation auf das neue Enterprise-Berechtigungsmodell in einem einzigen Arbeitsbereich namens „Standard-Workspace&quot; zusammengeführt. Alle Benutzerrollen und der Zugriff auf alle [!DNL Target]-Funktionen bleiben unverändert wie vor der Migration. |
| Benutzergruppen | Es können Benutzergruppen wie Entwickler, Analysten, Marketing-Experten und Führungskräfte erstellt und dann Berechtigungen für mehrere Adobe-Produkte und -Arbeitsbereiche zugewiesen werden. Die Zuweisung eines neuen Teammitglieds mit allen entsprechenden Berechtigungen für verschiedene Adobe-Produkte kann so einfach sein wie das Hinzufügen des Teammitglieds zu einer bestimmten Benutzergruppe. |
| Rollen und Berechtigungen | Rollen und Berechtigungen legen die Zugriffsebenen fest, über die Benutzer in der Implementierung von [!DNL Target] Aktivitäten erstellen und verwalten müssen. Die Rollen werden in der folgenden Tabelle beschrieben. |
| Kanal | Kanal bezieht sich auf den Inhaltstyp der Aktivitäten, die für [!DNL Target] bereitgestellt werden: Web-Seiten, Mobile Apps, E-Mail-Nachrichten usw. Im aktuell ausgewählten Arbeitsbereich wird eine Aktivität erstellt. Im ersten Dialogfeld stehen Optionen zur Kanalauswahl zur Auswahl des gewünschten Kanals für die Aktivität zur Verfügung: Web, Mobile App, E-Mail oder Sonstige/API. |

>[!IMPORTANT]
>
>Löschen Sie den Standardarbeitsbereich nicht.

In [!DNL Target] umfassen die Rollen Folgendes:

| Rolle | Beschreibung |
|---|---|
| **[!UICONTROL Genehmigende Person]** | Kann Aktivitäten erstellen, bearbeiten, aktivieren oder stoppen. |
| **[!UICONTROL Bearbeiter]** | Kann Aktivitäten erstellen und bearbeiten, bevor sie live sind, kann aber nicht den Start einer Aktivität genehmigen. |
| **[!UICONTROL Beobachter]** | Kann Aktivitäten anzeigen, aber nicht erstellen oder bearbeiten. |
| **[!UICONTROL Herausgeber]** | Ähnlich wie die Rolle **[!UICONTROL Beobachter]** (kann Aktivitäten anzeigen, aber nicht erstellen oder bearbeiten). Die Rolle **[!UICONTROL Publisher]** verfügt jedoch zusätzlich über die Berechtigung zum Aktivieren von Aktivitäten. |

## Berechtigungen - Übersicht {#permissions-overview}

In den folgenden Informationen wird erläutert, wie Berechtigungen zuvor in [!DNL Target] erzwungen wurden und wie sie mit den Funktionen **[!UICONTROL Eigenschaften]** und **[!UICONTROL Berechtigungen]** erzwungen werden.

Das Modell [!DNL Target] **[!UICONTROL Berechtigungen]** hat die folgenden Berechtigungsrollen: Beobachter, Bearbeiter und Genehmiger. Die Beobachterrolle wird in den Abbildungen in diesem Artikel nicht angezeigt.

![permissions_1 Bild](assets/permissions_1.png)

Jede Rolle verfügt über verschiedene Berechtigungsebenen, wie in [Begriffen und Definitionen](#terms) beschrieben.

### Previously {#permissions-previous}

Die Rolle jedes Benutzers, die auf jede Seite, Eigenschaft oder Website im Konto mit [!DNL Target] Tags angewendet wird, wie unten dargestellt:

![permissions_2 Bild](assets/permissions_2.png)

### Jetzt {#permissions-now}

Die neue Funktion **[!UICONTROL Berechtigungen]** ermöglicht das Erstellen verschiedener Projekte (in [!DNL Adobe Admin Console for Enterprise] als „Produktprofile“ bezeichnet). In Projekten ist es möglich, einem einzelnen Benutzer unterschiedliche Berechtigungen zuzuweisen, die die Zugriffsrechte dieses Benutzers für jedes Projekt festlegen. Diese voneinander unabhängigen Projekte funktionieren ähnlich wie Report Suites in [!DNL Adobe Analytics]. Jedes Projekt verfügt über bestimmte Benutzer mit bestimmten Rollen, die einer bestimmten Reihe Berechtigungen entsprechen. Dies hat zur Folge, dass Kundinnen und Kunden die Anzeige-, Bearbeitungs- und Genehmigungszugriffe ihrer Benutzenden auf der Grundlage von Region, Umgebung (Entwicklung/Staging/Produktion), Kanal oder anderen benutzerdefinierten Kriterien einschränken können, wie unten dargestellt:

![Bild für Berechtigungen](assets/permissions.png)

Ein bestimmter Benutzer verfügt beispielsweise über Genehmigungszugriff auf die Websites für Nord- und Südamerika, jedoch nur auf Ansichtszugriff auf die mobile App für Europa. Dieser Benutzer verfügt möglicherweise nicht über die nötigen Rechte, die in Web- und Mobileigenschaften angebotenen Aktivitäten der APAC-Region einzusehen.

Das neue Modell [!DNL Target] **[!UICONTROL Berechtigungen]** verfügt über dieselben drei Berechtigungsrollen (Beobachter, Bearbeiter und Genehmiger). Die Berechtigungsrollen eines Benutzers können jedoch separat für einzelne Seiten, Eigenschaften oder Sites zugewiesen werden, wie unten dargestellt:

![permissions_3 Bild](assets/permissions_3.png)

In diesem Beispiel besitzt Jan Genehmigerrechte für die US-Homepage und die US-Site und Beobachterrechte für die französische Site.

Darüber hinaus kann Jan keine Seiten, Eigenschaften oder Websites in [!DNL Target] sehen, für die sie nicht berechtigt ist, sie anzuzeigen, wie unten dargestellt:

![permissions_4 Bild](assets/permissions_4.png)

In diesem Beispiel kann Jan die Produktseiten, die russische Site und die Karriere-Site nicht sehen.

## Anwendungsfälle {#use-cases}

Die folgenden Anwendungsfälle können hilfreich sein, um zu verstehen, wie Eigenschaften, Projekte, Rollen und Berechtigungen dazu beitragen können, Marketing-Ziele mit [!DNL Target] zu erreichen:

### Multinationale Organisation

Eine multinationale Organisation könnte über einen Arbeitsbereich für ihre europäischen Webseiten, Eigenschaften oder Sites und einen anderen für ihre amerikanischen Webseiten, Eigenschaften oder Sites verfügen. Nach einer Umstrukturierung können Arbeitsbereiche und Berechtigungen unter Verwendung der in den obigen Abbildungen gezeigten Rollen wie folgt eingerichtet werden:

* **Jan:** Jan ist die Leiterin des Zentrums für Optimierung für die Webseiten, Eigenschaften und Seiten ihrer Organisation in den USA. Sie verfügt höchstwahrscheinlich über Systemadministratorrechte in den [!DNL Adobe Experience Cloud].

  In ihrer Rolle hat sie Genehmigerberechtigungen für die US-Homepage und die US-Site. Mit der Berechtigung Genehmigende Person kann sie Aktivitäten erstellen, bearbeiten und aktivieren oder stoppen.

  Jan berät sich auch mit dem Optimierungsteam in Frankreich und verfügt daher über Beobachterberechtigungen für die France-Site, die ihr schreibgeschützten Zugriff auf Aktivitäten gewähren. Jan kann Aktivitäten anzeigen, sie aber nicht erstellen oder bearbeiten.

  Da Jan keine Rolle besitzt, für die sie die Produktseiten, die russische Site oder die Karriere-Site sehen muss, kann sie für diese Sites keine Aktivitäten sehen.

* **Ernie:** Ernie ist Marketingleiter der Organisation für das Marketing in den USA.

  Da Ernie recht neu in der Organisation ist und mit [!DNL Target] noch nicht vertraut ist, verfügt er über Editor-Berechtigungen für die US-Homepage, die US-Site und die Produktseiten. Mit Editor-Berechtigungen kann Ernie Aktivitäten erstellen und bearbeiten, bevor sie live sind. Er kann die Aufnahme einer Aktivität nicht genehmigen. Jemand mit der Berechtigung Genehmigung, z. B. Jan, muss die Aktivität genehmigen, bevor sie in die Produktion aufgenommen werden kann.

  Da Ernie keine Rolle besitzt, für die er die russische Site, die französische Site oder die Karriere-Site sehen muss, kann er für diese Sites keine Aktivitäten sehen.

* **Diana:** Diana ist jetzt Analystin für die Organisation und hat Beobachterberechtigungen für die US-Homepage, die US-Website, die Produktseiten, die Russland-Website und die Frankreich-Website erhalten, die ihr schreibgeschützten Zugriff auf Aktivitäten gewähren. Diana kann Aktivitäten anzeigen, sie aber nicht erstellen oder bearbeiten.

  Da Diana keine Rolle hat, die es erforderlich macht, dass sie die Karriereseite aufruft, kann sie keine Aktivitäten für diese Seite sehen.

### Organisation mit mehreren Marken

Ein Unternehmen mit mehreren Marken kann für die Web-Seiten, Eigenschaften oder Websites jeder Marke über einen separaten Arbeitsbereich verfügen. Nach einer Umstrukturierung können unter Verwendung der in den obigen Abbildungen gezeigten Rollen Projekte und Berechtigungen wie die folgenden eingerichtet werden:

* **Jan:** Jan ist Leiter der Abteilung Optimierung im Exzellenzzentrum für eine Gesundheitsorganisation, die in den Bereichen Krankenhaus-Produkt und Konsumgüter tätig ist. Sie verfügt höchstwahrscheinlich über Systemadministratorrechte in den [!DNL Adobe Experience Cloud].

  In ihrer Rolle besitzt sie Genehmigerrechte für die Krankenhaus-Site. Mit der Berechtigung Genehmigende Person kann sie Aktivitäten erstellen, bearbeiten und aktivieren oder stoppen.

  Jan berät sich auch mit dem Optimierungsteam im Bereich Consumer-Products und verfügt daher über Beobachterberechtigungen für diese Site, die ihr schreibgeschützten Zugriff auf Aktivitäten gewähren. Jan kann Aktivitäten anzeigen, sie aber nicht erstellen oder bearbeiten.

* **Ernie:** Ernie ist Marketingleiter der Organisation für das Marketing des Produktbereichs für Endverbraucher.

  Da Ernie recht neu in der Organisation ist und über keine Erfahrung mit [!DNL Target] verfügt, verfügt er über die Berechtigung des Editors für die Verbraucher-Site. Mit Editor-Berechtigungen kann Ernie Aktivitäten erstellen und bearbeiten, bevor sie live sind. Er kann die Aufnahme einer Aktivität nicht genehmigen. Eine Person mit Berechtigungen zum Genehmigen für die Verbraucher-Site, in diesem Szenario jedoch nicht Jan, muss die Aktivität genehmigen, bevor sie in die Produktion aufgenommen werden kann.

  Da Ernie keine Rolle besitzt, für die er die Krankenhaus-Site sehen muss, kann er für diese Site keine Aktivitäten sehen.

* **Diana:** Diana ist jetzt Analystin für die Organisation und hat Beobachterberechtigungen für den Krankenhausstandort und den Verbraucherstandort erhalten, die ihr schreibgeschützten Zugriff auf Aktivitäten gewähren. Diana kann Aktivitäten anzeigen, sie aber nicht erstellen oder bearbeiten.

## [!DNL Target] Touchpoints der Benutzeroberfläche für Eigenschaften und Berechtigungen {#touch-points}

Die neue Berechtigungsfunktion wird an verschiedenen Stellen in der Benutzeroberfläche von [!DNL Target] angezeigt:

* **Dropdownliste „Arbeitsbereich“ (Produktprofil):** Die Dropdownliste „Arbeitsbereich“ wird am oberen Rand der Seiten **[!UICONTROL Aktivitäten]**, **[!UICONTROL Zielgruppen]** und **[!UICONTROL Angebote]** angezeigt. Select verwendet den gewünschten Arbeitsbereich, um die Liste so zu filtern, dass nur die Elemente in diesem Arbeitsbereich angezeigt werden.
* **Aktivitätserstellung:** Eine Aktivität wird im aktuell ausgewählten Arbeitsbereich erstellt. Das erste Dialogfeld enthält Optionen zur Kanalauswahl, über die der gewünschte Kanal für die Aktivität ausgewählt werden kann: Web, Mobile App, E-Mail oder Sonstige/API.
* **Zielgruppenerstellung:** Im aktuell ausgewählten Arbeitsbereich wird eine Zielgruppe erstellt.
* **Audience-Liste:** Audiences können mithilfe der Option **[!UICONTROL Weitere Aktionen]** > [!DNL Move] auf der Seite **[!UICONTROL Audiences]** zwischen Arbeitsbereichen verschoben werden.
* **Angebotserstellung:** Im aktuell ausgewählten Arbeitsbereich wird ein Angebot erstellt.
* Seite **Eigenschaften (Administration > Eigenschaften):** Verwenden Sie das Feld **[!UICONTROL Suchen]**, um die Liste **[!UICONTROL Eigenschaft]** zu durchsuchen.

## Einschränkungen {#caveats}

Beachten Sie Folgendes, wenn Sie Eigenschaften und Berechtigungen in [!DNL Target] Premium verwenden oder konfigurieren.

**Arbeitsbereiche**

* **Wichtig:** Löschen Sie keine Arbeitsbereiche mit Aktivitäten. Wenn ein Arbeitsbereich mit Aktivitäten gelöscht wird, wenden Sie sich an die Kundenunterstützung, um diese Aktivitäten wiederherzustellen.
* Benutzer können keine Ressourcen zwischen Arbeitsbereichen (Produktprofilen) verschieben. Das Kopieren wird jedoch unterstützt.
* Bei der Verwendung der Ansicht „Alle meine Arbeitsbereiche“ gilt Folgendes:

  * Aktivitäten, Audiences und Angebote sind für alle Arbeitsbereiche sichtbar, für die Benutzende über die entsprechenden Rollen und Zugriffsberechtigungen verfügen.
  * Wenn Sie die Ansicht **[!UICONTROL Alle meine Arbeitsbereiche]** auswählen, wird eine Spalte zu den Seiten „Aktivitäten“, „Zielgruppen“ und „Angebote“ hinzugefügt. In dieser Spalte werden der Arbeitsbereich des Elements und die mit diesem Element verknüpfte Benutzerberechtigung (Beobachter, Bearbeiter oder Genehmiger) aufgeführt.
  * Wenn Sie eine Aktivität, eine Zielgruppe oder ein Angebot in der Ansicht Alle meine Arbeitsbereiche erstellen, muss der Arbeitsbereich ausgewählt werden, in dem das Element erstellt werden soll. Es können nur Arbeitsbereiche ausgewählt werden, für die der Benutzer über die Berechtigung Bearbeiter oder Genehmiger verfügt.
  * Beim Kopieren einer Aktivität, einer Audience oder eines Angebots in der Ansicht „Alle meine Arbeitsbereiche“ muss der Arbeitsbereich ausgewählt werden, in den das Element kopiert werden soll. Es können nur Arbeitsbereiche ausgewählt werden, für die der Benutzer über die Berechtigung Bearbeiter oder Genehmiger verfügt.

**Administrationseinstellungen**

* Jede Einstellung auf den folgenden **[!UICONTROL Administrations-]**-Seiten kann von jedem **[!UICONTROL Genehmiger]** in jedem Arbeitsbereich gesteuert werden: **[!UICONTROL Visual Experience Composer]**, **[!UICONTROL Reporting]**, **[!UICONTROL Scene7-Konfiguration]**, **[!UICONTROL Implementierung]**, **[!UICONTROL Eigenschaften]**, **[!UICONTROL Hosts]**, **[!UICONTROL Umgebungen]**, **[!UICONTROL Antwort-Token]** und **[!UICONTROL Benutzer]**.

**Ressourcen im Enterprise-Berechtigungsmodell**

* In [!DNL Target Standard] oder [!DNL Target Premium] erstellte Aktivitäten, Zielgruppen und Code-Angebote sind verfügbar, nachdem der Kunde bzw. die Kundin die Berechtigungen aktiviert hat. Kunden müssen berechtigt sein, [!DNL Target Premium] zu verwenden.
* Eigenschaften können zu bestehenden Aktivitäten in der Standard-Workspace hinzugefügt werden. Dieser Ansatz kann sich jedoch ändern.
* Nur neue Ressourcen (wie Aktivitäten, Code-Angebote und Zielgruppen), die innerhalb von [!DNL Target Premium] erstellt wurden, nachdem Enterprise-Berechtigungen aktiviert wurden, können durch Berechtigungen eingeschränkt werden.
* Externe Ressourcen sind nur für Benutzer im Standardarbeitsbereich verfügbar. Die Rolle eines Benutzers in der Standard-Workspace gilt global (für alle [!DNL Target] Anfragen und alle [!DNL Target] Ressourcen).

**Ressourcen außerhalb des Enterprise-Berechtigungsmodells**

* Bildangebote. Assets, das unter `https://[tenantName].marketing.adobe.com/content/mac/[tenantName]/target/offers.html#image-library` gespeichert ist, kann derzeit nicht vom Enterprise-Berechtigungsmodell gesteuert werden.
* Alle Recommendations-Ressourcen, einschließlich Kriterienbibliothek, Design-Bibliothek, Katalog und Einrichtung von Recommendations.
* Vorhandene Ressourcen (z. B. Aktivitäten, Code-Angebote und Zielgruppen), die innerhalb von [!DNL Target Premium] vor der Aktivierung von Enterprise-Berechtigungen erstellt wurden, können kopiert, aber nicht in andere Arbeitsbereiche verschoben werden.
* Aktivitäten, Audiences, Code-Angebote, Bildangebote oder andere Ressourcen, die mit den folgenden Lösungen oder Methoden erstellt wurden, können nicht vom Enterprise-Berechtigungsmodell gesteuert werden, sind jedoch Teil der Standard-Workspace: [!DNL Target Classic], [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services] und Ressourcen, die über die API erstellt wurden. Zu den über die API erstellten Ressourcen gehören Aktivitäten, Zielgruppen, Code-Angebote und Bildangebote.
* Die Enterprise-Benutzerberechtigungen werden in Adobe Developer-API-Aufrufen nicht unterstützt.

**Klick-Tracking und Weiterleitungen**

* Die `clickTracking`- und -Umleitungen funktionieren, wenn der Ziel-Link oder die Zielseite Teil einer Eigenschaft ist, die in der Aktivität enthalten ist. Außerdem funktioniert `clickTracking` bei Verwendung der Funktion `targetPageParams()` möglicherweise nicht. Die Funktion `targetPageParamsAll()` wird empfohlen.
* Für [!DNL Target] ist es derzeit erforderlich, dass auf jeder Seite, auf der Tracking stattfindet, ein `at_property`-Token vorhanden ist. Wenn das Token (1) nicht vorhanden ist, (2) zum Zeitpunkt der Aktivitätseinrichtung (innerhalb des VEC) nicht erkannt wurde oder (3) nicht über die Funktion `targetPageParamsAll()` an den Aufruf `clickTracking` [!DNL Target] übergeben wurde, wird die Metrik nicht inkrementiert und als „0“ angezeigt.
* Dasselbe gilt für Aktivitäten, die Umleitungen verwenden. Auf der Zielseite muss ein `at_property`-Token vorhanden sein, das beim Einrichten in VEC erkannt wird.
* In einer zukünftigen Version funktioniert [!DNL Target] auf Seiten, auf denen kein `at_property`-Token vorhanden ist, oder auf Seiten, auf denen ein anderes `at_property`-Token vorhanden ist.

**Bekanntes Problem**

* Bei Einsicht der Zielgruppen über die Seite **[!UICONTROL Zielgruppen]** lädt die Seite langsamer als erwartet. Durch die Interaktion mit der Suchleiste auf beliebige Weise werden Zielgruppen schneller angezeigt. Dieses Problem ist bekannt und wird in einer kommenden Aktualisierung behoben. Die Auswahl von Audiences während des Arbeitsablaufs für die Erstellung von Aktivitäten ist davon nicht betroffen.

## Häufig gestellte Fragen {#faqs}

+++ Was passiert, wenn ein Benutzer über mehrere Rollen und Berechtigungen verfügt? {#multiple-roles}

Wenn ein Benutzer über mehrere Rollen und Berechtigungen verfügt, wird die Rolle mit der höheren Berechtigung angewendet. Wenn ein Benutzer beispielsweise über die Rollen **[!UICONTROL Beobachter]** und **[!UICONTROL Genehmiger]** verfügt, wird die Rolle **[!UICONTROL Genehmiger]** angewendet.

+++

+++ Kann ich eine Aktivität von einem Arbeitsbereich in einen anderen verschieben?

Aktivitäten können nicht von einem Arbeitsbereich in einen anderen verschoben werden. Eine Aktivität kann jedoch in jeden beliebigen Arbeitsbereich kopiert werden, aber die Berichtsdaten werden nicht übernommen. Weitere Informationen finden Sie unter [Kopieren/Bearbeiten einer Aktivität bei Verwendung von Arbeitsbereichen](/help/main/c-activities/edit-activity.md#section_45A92E1DD3934523B07E71EF90C4F8B6).

Aktivitäten, die vor der Migration angelegt wurden, laufen im Standardarbeitsbereich auf die gleiche Weise weiter, es sei denn, sie werden bearbeitet und mit Eigenschaften versehen. Aktivitäten unter einem bestimmten Arbeitsbereich berücksichtigen die Eigenschaft, die diesem Arbeitsbereich zugewiesen wurde, und daher bleibt das Verhalten möglicherweise nicht dasselbe wie vor der Migration.

+++

+++ Kann ich eine Zielgruppe von einem Arbeitsbereich in einen anderen verschieben? {#move-audience}

Ja, Zielgruppen können mithilfe der Option **[!UICONTROL Weitere Aktionen]** auf der Seite **[!UICONTROL Zielgruppen]** zwischen Arbeitsbereichen verschoben werden.

1. Klicken Sie auf die Schaltfläche **[!UICONTROL Weitere Aktionen]** (die drei Ellipsen) und dann auf **[!UICONTROL Verschieben]**.

   ![Weitere Aktionen > Verschieben](/help/main/administrating-target/c-user-management/property-channel/assets/move-audience.png)

1. Select den gewünschten Arbeitsbereich aus der Dropdown-Liste **[!UICONTROL Workspace]** aus und klicken Sie dann auf **[!UICONTROL Verschieben]**.

   ![Die gewünschte Zielgruppe auswählen, um in einen neuen Arbeitsbereich zu wechseln](/help/main/administrating-target/c-user-management/property-channel/assets/workspace-move.png)

>[!NOTE]
>
>Der Benutzer muss über die entsprechenden Berechtigungen zum Bearbeiten einer Zielgruppe verfügen. Darüber hinaus darf die Zielgruppe nicht in anderen Aktivitäten verwendet werden. Wenn die Zielgruppe in anderen Aktivitäten verwendet wird und dennoch in einen anderen Arbeitsbereich verschoben werden muss, entfernen Sie die Zielgruppe aus den anderen Aktivitäten, in denen sie verwendet wird.

+++

+++ Warum wird eine Fehlermeldung angezeigt, die besagt, dass keine Eigenschaft mit dieser Aktivität verknüpft ist, auch wenn eine Eigenschaft zugewiesen ist?

Wenn [!DNL Target] mit Tags in [!DNL Adobe Experience Platform] implementiert wurde und eine Fehlermeldung anzeigt, dass mit der Aktivität keine Eigenschaft verknüpft ist, übergeben Sie den Parameter `at_property` mit der Funktion `targetPageParams`.

+++

+++ Werden Klick-Tracking-Konversionen aufgezeichnet, wenn eine umgeleitete Seite und die Aktivitäts-URL zu unterschiedlichen Eigenschaften gehören?

Klick-Tracking wird nicht auf Seiten aufgezeichnet, auf denen die Seite und die Aktivitäts-URL zu unterschiedlichen Eigenschaften gehören.

Betrachten wir das folgende Szenario:

* Seite 1 gehört zu Präsenz1.
* Seite 2 gehört zu Präsenz2.
* In der Aktivität leitet Seite 1 auf Seite 2 weiter, die Klick-Tracks enthält.

Wenn ein Besucher Page1 in einem Browser öffnet, wird der Besucher zu Page2 weitergeleitet. Da Page2 nicht für die Bereitstellung der Aktivität qualifiziert ist, enthält der [!DNL Target]-Aufruf in seiner Antwort keine Clicktracks.

Wenn die Weiterleitungsseite und die Aktivitäts-URL zu derselben Eigenschaft gehören, funktionieren die Klick-Tracks erwartungsgemäß. Weitere Informationen finden Sie unter [Klick-Tracking](/help/main/c-activities/r-success-metrics/click-tracking.md).

+++

## Schulungsvideos {#training-videos}

In den folgenden Videos erhalten Sie weitere Informationen zu den in diesem Artikel behandelten Konzepten.

+++ Schulungsvideo zu Unternehmensberechtigungen

Lernziele:

* Die drei Rollenebenen, die [!DNL Adobe Target] Benutzerinnen und Benutzer haben können
* Die Konzepte von Eigenschaften und Arbeitsbereichen und wie diese Grenzen und Gruppierungen funktionieren, um die Kontrolle über die Zugriffsebenen von Benutzern zu ermöglichen
* Verschiedene Eigenschaftenbeispiele, die eine Organisation berücksichtigen muss

>[!VIDEO](https://video.tv.adobe.com/v/19042/)

+++

+++ Office Hours: Target Premium-Arbeitsbereiche

Dieses Video ist eine Aufzeichnung von Office Hours, einer Initiative, die vom Team der Adobe-Kundenunterstützung geleitet wird. Es werden folgende Themen behandelt:

* Erstellen von Arbeitsbereichen (Produktprofilen)
* Erstellen von Eigenschaften
* Hinzufügen von Benutzern
* Aktualisieren der Implementierung

Die Menüoberfläche [!DNL Target] **[!UICONTROL Administration]** (früher **[!UICONTROL Setup]**) wurde neu gestaltet, um eine verbesserte Leistung zu erzielen, die Wartungszeit bei der Veröffentlichung neuer Funktionen zu reduzieren und das Benutzererlebnis im gesamten Produkt zu verbessern. Die Informationen im folgenden Video sind korrekt, aber die Optionen können sich an etwas anderen Stellen befinden.

>[!VIDEO](https://video.tv.adobe.com/v/23643/)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-property-channel.md}}
