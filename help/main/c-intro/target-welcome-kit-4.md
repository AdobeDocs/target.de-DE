---
keywords: Welcome Kit;Target Welcome Kit;Intro; Einführung;Erste Schritte
description: Lesen Sie Tipps unserer Experten zur Verwendung von Adobe [!DNL Target] im Rahmen Ihrer Test- und Personalisierungsstrategie.
title: 'Kapitel 4: Tipps zur Verwendung von Target'
feature: Overview
role: User, Admin
level: Beginner, Intermediate
exl-id: 86437ad1-83ea-4670-b503-6c3c1fff0c16
TQID: 'https://experienceleague.adobe.com/c7wWYsy-0l8BCAlmPxtqthYjD1R6CiCsHEBrTYCjOR0'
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
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2296997-5d79-4905-b32e-99b5aa892429
    internal-label: Search optimization
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: ff2b9b37-92e0-45fc-b853-379d44c08c89
    internal-label: Audience segmentation
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '2881'
ht-degree: 11%
---

# Kapitel 4: Tipps zur Verwendung von Target {#welcome-kit-4}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie 22 Tipps, wie Sie [!DNL Target] noch besser nutzen können, von der Verwendung von Besucherdaten und Zielgruppen bis hin zum Entwerfen von Tests und zur Optimierung für Mobilgeräte.

>[!ENDSHADEBOX]

Basierend auf der Arbeit mit vielen [!DNL Target] Benutzern fasst dieses Kapitel die Möglichkeiten zusammen, [!DNL Target] effektiver zu nutzen. Nicht alle diese Ideen kommen sofort zur Anwendung, halten Sie also diese Liste bereit: Wenn das Erlebnis wächst und das Programm sich weiterentwickelt, helfen diese Tipps, mit [!DNL Target] mehr zu erreichen.

## Daten und Audiences

Die folgenden Tipps erläutern, wie Sie die Personalisierung durch die Anreicherung von Besucherdaten und die Erstellung besserer Zielgruppen vertiefen können.

+++ Optimieren Sie die Personalisierung durch zusätzliche Daten im Besucherprofil

Personalization mit [!DNL Target] Daten ist vorkonfiguriert. Eine tiefergehende Personalisierung ist durch Hinzufügen anderer Daten möglich. Das Profil kann mit historischen Daten von [!DNL Adobe Analytics] und Echtzeitdaten von [!DNL Adobe Audience Manager] erweitert werden. Kundenattribute, eine Funktion des People Core Service von [!DNL Adobe Experience Cloud], bringt außerdem CRM-Daten, Partnerdaten von Zweitanbietern und zugekaufte Daten von Drittanbietern in [!DNL Target].

Beispielsweise können Kaufdaten aus einem Point-of-Sale-System mit einem Besucherprofil verknüpft werden. Erstellen Sie dazu eine CSV-Datei mit bis zu 200 Offline-Variablen und laden Sie diese Datei über einen Datei-Upload entweder direkt in [!DNL Adobe Experience Cloud] hoch oder verwenden Sie FTP, um die Datei zu hosten und regelmäßige Aktualisierungen zu planen. Sobald sich die Kundenattribute in [!DNL Adobe Experience Cloud] befinden, können sie [!DNL Experience Cloud] Lösungen wie [!DNL Adobe Analytics] und [!DNL Target] zugeordnet werden, wo sie für Analysen, Tests und für die Personalisierung verfügbar sind.

Eine schrittweise Anleitung finden Sie unter [Benutzerdefinierte Attribute](https://experienceleague.adobe.com/docs/target/using/audiences/visitor-profiles/working-with-customer-attributes.html?lang=de).

**Gut zu wissen:** [!DNL Target] ist eine offene und agnostische Plattform, die mit verschiedenen Technologien gut funktioniert, sodass CRM- oder erworbene Daten auf viele verschiedene Arten hinzugefügt werden können. Auf diese Weise können Sie die Methode auswählen, die für das Unternehmen am besten geeignet ist.

Weitere Informationen finden Sie unter [Methoden für die Datenübernahme in Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=de){target=_blank}.

+++

+++ Optimieren Sie die Personalisierung durch Kombination Ihrer Target-Zielgruppen mit anderen Zielgruppen aus Adobe Experience Cloud

Durch Kombination der Zielgruppen aus unterschiedlichen [!DNL Adobe Experience Cloud]-Lösungen erhalten Sie einen tieferen Einblick in Kunden und wesentlich bessere Optimierungsmöglichkeiten. So stellt Ihnen [!DNL Target] beispielsweise Echtzeitdaten zu Ihren Zielgruppen bereit, aus [!DNL Adobe Analytics] erhalten Sie zusätzlich jedoch auch historische Daten. Die Kombination dieser beiden Faktoren kann dazu beitragen, festzustellen, wann das Verhalten eines Kunden konsistent ist und wann es eine Möglichkeit gibt, auf ein neues Verhalten zu reagieren. Klicken Sie dazu beim Erstellen einer Aktivität auf das Dropdown-Menü neben **[!UICONTROL Alle Besucher]**, aktivieren Sie die Kontrollkästchen von bis zu zwanzig Zielgruppen, klicken Sie auf **[!UICONTROL Mehrere Zielgruppen kombinieren]** und klicken Sie auf **[!UICONTROL Speichern]**.

Eine schrittweise Anleitung finden Sie unter [Mehrere Zielgruppen kombinieren](/help/main/c-target/combining-multiple-audiences.md).

**Gut zu wissen:** [!DNL Adobe Audience Manager] Zielgruppen sind in [!DNL Target] automatisch verfügbar. Die Freigabe von [!DNL Adobe Analytics] Zielgruppen muss manuell eingerichtet werden: Aktivieren Sie das Kontrollkästchen mit der Bezeichnung **[!UICONTROL Experience Cloud-Zielgruppe erstellen]**, während die Zielgruppe in [!DNL Analytics] erstellt wird. Klicken Sie dann in [!DNL Target] auf **[!UICONTROL Experience Cloud-Zielgruppen importieren]**.

+++

+++ Exportieren von Daten aus Target in Programme von Drittanbietern

Mit Antwort-Token können Admins Daten aus [!DNL Target] in Programme von Drittanbietern übertragen. Dies kann hilfreich sein, um [!DNL Target] Daten zu Daten hinzuzufügen, die in einem Umfrage-Tool erfasst wurden. Wenn beispielsweise eine Umfrage zeigt, dass eine Stichprobe einer Population ein Erlebnis mit „9“ Punkten und eine andere Stichprobe dasselbe Erlebnis mit „4“ Punkten bewertete, zeigen die [!DNL Target]-Daten an, wer Erlebnis A und wer Erlebnis B gesehen hat. Antwort-Token können [!DNL Target]-Daten auch in ein internes Data Warehouse exportieren. Klicken Sie dazu auf **[!UICONTROL Administration]** und schalten Sie den Schalter neben dem gewünschten Antwort-Token auf „Ein“. Erstellen Sie danach eine Aktivität. Die Daten können nun an den Drittanbieter übertragen werden. Debugging-Tools überprüfen, ob [!DNL Target] die Daten exportiert.

Eine schrittweise Anleitung finden Sie unter [Antwort-Token](/help/main/administrating-target/response-tokens.md).

**Hilfreicher Hinweis:** Bevor ein Administrator ein einem Drittanbieter zugeordnetes Antwort-Token aktivieren kann, muss ein Entwickler eine Partnerschaft mit diesem Drittanbieterunternehmen einrichten.

**Erster Schritt:** Vergewissern Sie sich, dass at.js Version 1.1 oder höher verwendet wird. Bei einer früheren Version sind die Antwort-Token sichtbar, aber at.js kann sie nicht verwenden.

+++

+++ Erstellen Sie Zielgruppen aus diesen Schlüsselvariablen, um den Wert einer Aktivität zu erhöhen

Beziehen Sie in die Erstellung Ihrer Zielgruppen für das Targeting oder Testen von Promotions und Angeboten die folgenden Variablen ein:

* **Verhalten:** Besuchs- und Kaufmuster auf der Site
* **Referrer:** verweisende Websites und Kampagnen
* **Zeitlich:** Tageszeiten, Wochentage und saisonale Faktoren
* **Offline:** Besuchs- und Kaufmuster in physischen Geschäften
* **Umgebung:** Ursprungsland, Betriebssystem und Browser-Typ

+++

## Einrichtung von Administration und Aktivität

Die folgenden Tipps behandeln den Benutzerzugriff, die Optionen zur Einrichtung von Aktivitäten und die Qualitätssicherung.

+++ Benutzern den Zugriff gewähren, der für ihre Arbeit erforderlich ist

Mit [!DNL Target Premium] können Admins die Zugriffsebene ihrer internen und externen Teams steuern. Dies ermöglicht es, mit den Daten der Organisation zu arbeiten und sie gleichzeitig sicher zu halten.

Weitere Informationen finden Sie unter [Enterprise-Benutzerberechtigungen](/help/main/administrating-target/c-user-management/property-channel/property-channel.md).

**Hilfreicher Hinweis:** Wenn beim Hinzufügen von Benutzern der Name eines Teammitglieds noch nicht zur Organisation hinzugefügt wurde - dies ist häufig der Fall bei Mitarbeitern externer Unternehmen - geben Sie die E-Mail-Adresse und das Kennwort der Trigger ein. Sie erhalten dann eine E-Mail-Einladung zur Teilnahme am Arbeitsbereich eines Teams.

In [!DNL Target Standard] können [weiterhin drei Zugriffsebenen](/help/main/administrating-target/c-user-management/c-user-management/user-management.md) zugewiesen werden, mit schreibgeschütztem Zugriff, Editor und Genehmiger-Rolle.

+++

+++ Erfahren Sie, wie sich ein Angebot auf einer Kunden-Journey auswirkt, indem Sie es auf jeder Seite der Journey testen.

Beim Testen eines Angebots, z. B. eines kostenlosen Versands, auf jeder Seite einer Kunden-Journey wird gezeigt, wie das Angebot während einer Journey funktioniert, die auf mehreren Seiten einer Website stattfindet.

Eine schrittweise Anleitung finden Sie unter [Mehrseitige Aktivität](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md).

**Hilfreicher Hinweis:** Wenn Sie die URL ändern, nachdem ein Seitenbereich angegeben wurde, wird das Erlebnis zurückgesetzt, sodass die angegebenen Varianten nicht mehr angezeigt werden. Wenn sich die URL ändern muss, definieren Sie das Erlebnis neu.

+++

+++ Testen eines Angebots mit verschiedenen Zielgruppen, um festzustellen, ob Zielgruppen unterschiedliche Präferenzen haben

Mit Erlebnisversionen kann ein Test mit Varianten für so viele Zielgruppen wie nötig ausgeführt werden. Beispielsweise kann eine Banneranzeige, die kostenlosen Versand anbietet, Bild- und Währungsvarianten für Kunden in den USA, Großbritannien und den Vereinigten Arabischen Emiraten verwenden, ohne Tests für drei verschiedene Zielgruppen durchzuführen.

Eine schrittweise Anleitung finden Sie unter [Mehrere Erlebniszielgruppen in einem A/B-Test](/help/main/c-activities/t-test-ab/t-test-create-ab/target-experience-to-multiple-audiences.md).

+++

+++ Sparen Sie Zeit durch die Replikation von Aktivitätserlebnissen auf ähnlichen Seiten

Eine auf einer Web-Seite erstellte Variante, z. B. eine neue Schaltflächenfarbe, kann automatisch auf alle Seiten angewendet werden, die dieselbe Vorlage haben. Seiten können angegeben werden, oder die Varianten können auf alle ähnlichen Seiten auf der Website angewendet werden.

Eine schrittweise Anleitung finden Sie unter [Gleiches Erlebnis auf ähnlichen Seiten](/help/main/c-experiences/c-visual-experience-composer/temtest.md).

+++

+++ Verringern Sie die Unordnung in der Zielgruppenbibliothek, indem Sie einmalige Zielgruppen erstellen

Beim Targeting eines Segments, von dem bekannt ist, dass es nicht erneut angesprochen wird, z. B. von einem unerwarteten Wetterereignis betroffene Kunden, hilft eine einmalige Zielgruppe dabei, die Aufgabe zu erledigen, ohne die Zielgruppenbibliothek zu überladen. Dies erleichtert das Auffinden von Zielgruppen, die immer wieder verwendet werden.

Eine schrittweise Anleitung finden Sie unter [Erstellen einer Zielgruppe „Nur Aktivität“](/help/main/c-target/creating-activity-only-audience.md).

**Expliziter Kundenwunsch:** Kunden baten darum, Zielgruppen, die nur einmal verwendet werden, aus der automatischen Speicherung in der Zielgruppenbibliothek ausschließen zu können. Sie müssen Zielgruppen nicht mehr manuell löschen, um ihre Bibliotheken zu organisieren.

+++

+++ Einfache Tests werden schneller ausgeführt, da sie nicht dem standardmäßigen QA-Prozess unterzogen werden.

Das Warten von Wochen auf eine Aktivität, die für den Abschluss des Standard-QA-Prozesses bereit ist, verlangsamt das Testen. Die meisten Aktivitäten können QS-getestet werden, indem Kollegen einige QA-Links übergeben werden, um sie in verschiedenen Browsern auszuprobieren. Bemühungen, die die Site-Funktion drastisch verändern, erfordern wahrscheinlich mehr QA-Tests, aber es sollte weniger dieser Aktivitäten und viel grundlegendere Aktivitäten geben. Auch die Einführung besserer Rechtkontrollen, sodass weniger Menschen Dinge live anstoßen können, setzt sinnvolle Grenzen und ermöglicht es, das Nötige ohne Verzicht auf Geschwindigkeit und Effizienz zu erreichen. Eine weitere Möglichkeit besteht darin, eine IT-Ressource zu bestimmen, die für eine zeitnahe Überwachung des QA-Prozesses sorgt.

Eine schrittweise Anleitung finden Sie unter [Aktivitäts-QA](/help/main/c-activities/c-activity-qa/activity-qa.md).

+++

## Testdesign und Traffic

In den folgenden Tipps wird beschrieben, wo getestet werden soll, wie komplex ein Test sein sollte und wo in der funnel getestet werden soll.

+++ Führen Sie Tests auf Seiten mit hohem Traffic durch, damit sie schneller statistische Signifikanz erreichen

Viele Marketer starten Optimierungsprogramme für die Segmentierung und das Targeting von Zielgruppen, ohne zu prüfen, ob der Traffic und die dargestellten Zielgruppen innerhalb des Testzeitraums zu signifikanten Ergebnissen für ihre Optimierungs- und Konversionsziele führen. Um diesen häufigen Fehler zu vermeiden, stellen Sie Folgendes im Voraus fest:

* Die Anzahl der täglichen Unique Visitors der Seite
* Die Konversionsrate der Seite
* Gibt an, wie lange der Test erwartungsgemäß ausgeführt wird, bevor er mit Sicherheit als abgeschlossen bezeichnet werden kann

**Nützlicher Tipp:** Verwenden Sie den [!DNL Adobe Target] [Rechner für den Stichprobenumfang](/help/main/c-activities/t-test-ab/sample-size-determination.md#section_6B8725BD704C4AFE939EF2A6B6E834E6), um die für einen erfolgreichen Test erforderliche Stichprobengröße zu bestimmen.

+++

+++ Entwerfen Sie einfachere Tests, um sicherzustellen, dass sie erstellt und implementiert werden können

Nachdem alle Aspekte des Testdesigns berücksichtigt wurden, kann ein Plan sehr komplex werden. Entscheiden Sie anhand der geschäftlichen Abläufe im Bereich Tests und der Fähigkeit der Gruppe, die Ergebnisse zu entwerfen, zu codieren, auszuführen und zu analysieren, ob der Test zu ehrgeizig erscheint. Falls ja, reduzieren Sie den Umfang und die Komplexität. Es ist besser, klein anzufangen, als den Test überhaupt nicht durchzuführen, da eine effektive Steigerung nicht erreicht werden kann, wenn der Test nie gestartet wird. Es ist wichtig, die Bestrebungen des Teams mit den Realitäten der Ressourcen und Fähigkeiten in Einklang zu bringen.

+++

+++ Teilen Sie komplexe Tests in kleinere Testaktivitäten auf, um sie erreichbar zu machen.

Statt einen großen Test mit mehreren Variablen und komplexer Entwicklung zu entwickeln, sollten Sie eine Reihe kleinerer, weniger komplexer Tests mit minimalen Variablen entwickeln. Dies ermöglicht ein tieferes Verständnis der Testleistung basierend auf bestimmten Variablen. Außerdem werden die technischen Probleme bei der Entwicklung größerer Projekte reduziert.

![Abbildung: Aufteilung komplexer Tests](/help/main/c-intro/assets/break-complex-tasks.png)

+++

+++ Maximieren Sie die Testwirkung, indem Sie Tests näher am Ende der Konvertierung von funnel durchführen.

Tests möglichst nahe an der Seite, auf der Besucher auf „Kauf abschließen“, „Antrag senden“ oder eine andere Art des Konversionsabschlusses klicken, haben in der Regel die wirkungsvollsten Ergebnisse. Besucherinnen und Besucher, die das Ende der funnel erreichen, sind besser qualifiziert, haben mehr Zeit investiert und sind bereit zu kaufen, sodass das Testen von Einblicken in ihre Präferenzen und Maßnahmen dazu beitragen kann, profitable Änderungen vorzunehmen. Seiten im Kaufpfad sind für Konversionsraten entscheidend. Daher sollten auf diesen Seiten durchgeführte Tests vor dem Rollout mit wichtigen Stakeholdern in Kontakt gebracht werden.

![Abbildung: Konversionstrichter](/help/main/c-intro/assets/conversion-funnel.png)

+++

## Ergebnisse, Iteration und Kommunikation

Die folgenden Tipps beschreiben, wie Sie mit Testergebnissen umgehen und diese freigeben.

+++ Tests werden laufend aktualisiert, um iterative Verbesserungen zu erzielen

Wenn sich die Hypothese nicht als wahr erwiesen hat, denken Sie an Möglichkeiten, den Test zu verbessern. Selbst wenn keines der getesteten Erlebnisse eine bessere Leistung erbrachte, war das Experiment keine Zeitverschwendung. Ein erfolgreicher Test bedeutet nicht immer eine Umsatz- oder Konversionssteigerung. Wenn der Test die Hypothese unterstützt, ist die Arbeit auf dem Weg, eine allgemeine Theorie zu entwickeln. Selbst wenn es ein eindeutiges Gewinnerergebnis gibt, hören Sie damit nicht auf. Zu oft testen Marketer einmal und verlassen sich dann auf diese Ergebnisse, ohne zu verstehen, was zum Erfolg führte. Versuchen Sie stattdessen, die Ergebnisse in einem iterierenden Test zu rekonstruieren, um festzustellen, warum der Front-Läufer vorne war. Dies führt zu tieferen Einblicken für zukünftige Kampagnen.

+++

+++ Tests und Personalisierungsaktivitäten vergleichen, um Ideen für ein verbessertes Targeting zu finden

Der Vergleich der Konversionsleistung verschiedener Zielgruppen in verschiedenen Tests an verschiedenen Orten kann dabei helfen, die Optimierungsstrategie eines Unternehmens zu fokussieren und zu verfeinern. Durch Testvergleiche wird ermittelt, welche Zielgruppen für Tests am wertvollsten sind, welche Zielgruppen zielgerichtete Erlebnisse erhalten sollten und welche Erlebnisse am wahrscheinlichsten eine Antwort hervorrufen.

Ein Kunde aus dem Finanzsektor beispielsweise führte eine Kampagne zur Bewerbung einer Kreditkarte durch, die durch Tickets für professionelle Sportveranstaltungen Konversionsanreize setzte. Durch partielles Multivariate Testing seiner Landingpages gelang es dem Kunden, seine Werbebotschaft zu den Vorteilen der Kreditkarte optimal mit dem Anreiz einer kostenlosen Sportveranstaltung zu erweitern und dadurch bestimmte Zielgruppen seines Kundenstamms gezielt anzusprechen. Mit diesem Ansatz gelang es dem Unternehmen innerhalb eines durch die Sportveranstaltung festgelegten Zeitfensters, seine Konversionsrate zu steigern und die Umsätze zu maximieren.

+++

+++ Tests sollten nützlich sein, indem sie nur gestartet werden, wenn die Daten bearbeitet werden können.

Ein Test ist sinnlos, wenn nicht klar ist, wie die Daten verarbeitet werden sollen. Dazu gehört das Wissen um die wichtigste Erfolgsmetrik, was passieren muss, um einen Gewinner voranzutreiben, wie man Testergebnisse umsetzt und was mit den Zielgruppeninformationen geschehen soll. Für einen schnellen und erfolgreichen Test muss sich jede am Test beteiligte Gruppe (Entwickler, Kreative, Testspezialisten usw.) über ihre Rolle im Klaren sein, bevor der Test gestartet wird.

+++

+++ Bevor Sie einen Test starten, stellen Sie sicher, dass das Unternehmen den Gewinner unterstützt

Erfolgreiche Optimierungsorganisationen glauben an das Konzept des Testens und verstehen, dass professionelle Meinungen darüber, welche Erfahrung einen Test gewinnt, sich nicht immer als wahr erweisen. Sie bestimmen den Gewinner auf einer soliden Datengrundlage und sind bereit, das erfolgreichste Erlebnis nach dem Eintreffen der Ergebnisse live umzusetzen, auch wenn es nicht den Erwartungen entspricht oder widersinnig erscheint.

Beispielsweise demonstrierte ein Kunde von Adobe Healthcare Services kürzlich den Wert von Tests, indem er zeigte, dass ein Hero-Banner, dessen Erfolg das Team als sicher eingeschätzt hatte, die Konversion tatsächlich negativ beeinflusste. Wenn ein Unternehmen Tests noch nicht vollständig angenommen hat, ist es am besten, zunächst einfachere, kleinere Tests durchzuführen, damit Änderungen an Testergebnissen schrittweise vorgenommen werden können.

+++

+++ Kündigen Sie den Start eines Tests an, um Bedenken zu vermeiden, wenn die Site geändert wird

Einer der Vorteile von Aktivitäten, die QA-Parameter verwenden, besteht darin, dass die Links für alle Teammitglieder freigegeben werden können. Dadurch werden die Benutzenden auf die Aktivität aufmerksam gemacht, und es wird sichergestellt, dass sie nicht davon ausgehen, dass die Site nicht richtig funktioniert, wenn sie auf eine Testvariante stoßen.

Wenn die Tests abgeschlossen sind, fördert die Kommunikation von Kampagnenstarts, Testergebnissen und insbesondere gewonnenen Erkenntnissen das Bewusstsein und Interesse an den Testergebnissen. Durch die Weitergabe der Ergebnisse an alle Mitarbeiter des Unternehmens wird auch vermieden, dass eine Hypothese erneut getestet wird. Jeder in der Organisation lernt daraus, was funktioniert, und kann so seine eigenen Vorstellungen dessen, was basierend auf den Ergebnissen funktioniert, grundlegend hinterfragen. Es empfiehlt sich, eine Vorlage vorzubereiten, die jedes Mal für das Teilen von Ergebnissen und wichtigen Erkenntnissen verwendet werden kann. Ziehen Sie auch in Erwägung, die Testerfahrungen Ihres Unternehmens in einem Handbuch oder einer Microsoft PowerPoint-Mappe zusammenzustellen und diese(s) für jeden im Unternehmen freizugeben.

+++

## Mobil

Die folgenden Tipps behandeln Mobile-Aktivitäten, Suche und Kampagnen.

+++ Nutzen Sie mobile Funktionen, um innovativere mobile Aktivitäten zu schaffen.

Benutzererlebnisse auf Tablets und Smartphones finden im Wesentlichen über Touch-Elemente statt – nicht wie auf Desktops über Mausklicks und Tastatureingaben. Nutzen Sie für Erlebnisse auf Mobilgeräten die mobilen Anzeigesteuerelemente einschließlich Streichen, Tippen, Ziehen und mit zwei Fingern Auseinander- und Zusammenziehen. Verwenden Sie einfache, große Schaltflächen, um Interaktionen und Navigation festzulegen, z. B. einen großen Warenkorb oder eine Schaltfläche für die Videowiedergabe. Nutzen Sie beim Design für den mobilen Einzelhandel eine umfangreiche Produktvisualisierung, die für den Gerätetyp optimiert ist. Suchen Sie nach jeder Gelegenheit, das Benutzererlebnis auf eingebettete, große Viewer oder interaktive Zoom- und Schwenkfunktionen im Vollbildmodus, 360-Grad-Rotationen und erweiterte Videofunktionen umzuleiten.

+++

+++ Helfen Sie mobilen Besuchern durch die Optimierung der mobilen Suche, das Gewünschte zu finden

Mobilgerätebenutzer gehen in der Regel sehr zielstrebig vor. Die meisten von ihnen verwenden die Suche, bevor sie etwas Anderes auf m-Commerce-Sites tun, was die Optimierung der mobilen Site-Suche entscheidend macht. Um die Suchmaschinenoptimierung (SEO) für Mobilgeräte zu verbessern, verwenden Sie explizite Navigationshilfen für einfaches Browsen. Implementieren Sie außerdem automatische Vorschläge und Autokorrektur in Sucheingabefeldern, um der Schwierigkeit der mobilen Eingabe zu begegnen. Stellen Sie überzeugende und relevante Suchergebnisse bereit, die an die Bildschirmgröße und -position angepasst sind.

+++

+++ Mobile Audiences mithilfe des tageszeitbezogenen Targeting für mobile AEM-Kampagnen besser erreichen

Die Aufteilung von Mobile-Kampagnen in verschiedene Segmente über den Tag hinweg hilft zu verstehen, wie und wann die Zielgruppe erreicht werden soll und wie die täglichen Werbeausgaben besser verwaltet werden können.

Viele Marketer machen den Fehler, nicht genügend Budget zur Verfügung zu stellen, um diese Share of Voice in den Stunden zu erfassen, in denen die Nutzung bestimmter Geräte am meisten ist, was viele Umsätze und Leads vernachlässigt.

Tablets werden beispielsweise bevorzugt abends genutzt, und viele Benutzer browsen dort während des Fernsehens im Internet. Smartphones werden dagegen eher tagsüber von unterwegs aus genutzt. Spitzenkonversionszeiten variieren ebenfalls je nach Branche. Daher ist es wichtig zu verstehen, wann die Unique Customers eines Unternehmens am ehesten handeln.

+++

## Bitte beachten Sie

Bevor wir zu [Kapitel 5: Ideen für Test- und Personalisierungsaktivitäten](/help/main/c-intro/target-welcome-kit-5.md) übergehen, sollten folgende Ideen berücksichtigt werden.

### Beim Erstellen von Tests ist Vorsatz erforderlich

* Kontrollieren Sie den Fluss mit gezielten Augenwegen, die auf Konversionspunkte ausgerichtet sind.
* Nutzen Sie Immobilien zu Ihrem Vorteil.
* Verwenden Sie den Bildfokus, damit Bilder für den Test funktionieren und nicht dekoriert werden.
* Reduzieren Sie mit einer vereinfachten Kopie Übersichtlichkeit, Reibung und Unschärfe.
* Schließen Sie effektive Aktionsaufrufe ein, wenn der Benutzer Maßnahmen ergreifen muss.
* Gestalten Sie Inhalte nach Möglichkeit benutzerseitig glaubwürdig.

### Vereinfachen der Website

* Kunden nicht zum Lesen zwingen. Das werden sie nicht.
* Inhalte leicht zu scannen.
* Verwenden Sie klar gegliederte Blöcke mit Aufzählungszeichen.
* Stellen Sie sicher, dass die Kopie einem klaren, sequenziellen Gedankenprozess folgt.

### Verwenden effektiver Aktionsaufrufe (CTAs)

* Betrachten Sie die Perspektive des Kunden.
* Verwenden Sie eine aktionsorientierte Sprache.
* Überlegen Sie sich, was den Kunden zur Konversion motivieren könnte.
* Adressieren Sie auch das Ergebnis einer Konversion.
* Stellen Sie sicher, dass CTAs angezeigt werden.

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-welcome-kit-4.md}}
