---
keywords: Recommendations;Markt;Multi-Markt;Region;regional;Umgebung;Sammlung;Elementattribut;Profilattribut;Backup
description: Erfahren Sie, wie Sie in Adobe Target Recommendations Besucherempfehlungen anzeigen, die ihrem Markt entsprechen.
title: Bereitstellung marktspezifischer Empfehlungen
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=de#premium newtab=true" tooltip="Hier finden Sie Informationen zum Lieferumfang von Target Premium."
hide: hide-from-toc
feature: Recommendations
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 9278d86974eaa7ae441b4a2f8da62d22f93f1e39
workflow-type: tm+mt
source-wordcount: '2425'
ht-degree: 0%
---
# Bereitstellung marktspezifischer Empfehlungen

Unternehmen, die in mehreren Ländern oder Regionen verkaufen, benötigen oft jeden Markt, um ihre eigenen Produkte zu sehen, die nach dem gereiht werden, was die Käufer auf diesem Markt tatsächlich sehen und kaufen. Ohne zusätzliche Konfiguration erstellt [!DNL Adobe Target Recommendations] einen Kandidatenpool für den gesamten Katalog, sodass ein Besucher ein Produkt erhalten kann, das nicht lokal verkauft wird, oder einen leeren Slot, wenn der lokale Katalog klein ist.

Sie können dies mit den vorhandenen Funktionen von [!DNL Recommendations] beheben. Auf dieser Seite können Sie entscheiden, welcher Ansatz für Ihren Katalog und Ihre Sites geeignet ist. Anschließend erfahren Sie, wie Sie ihn konfigurieren und Märkte mit wenigen Daten behandeln.

## Bevor Sie beginnen

* Ihr Konto enthält [!DNL Target Premium], die **[!UICONTROL Recommendations]**-Aktivitäten bereitstellt.
* Ihre Implementierung kann erkennen, in welchem Markt ein Besucher einkauft. Dies basiert auf der Storefront oder der Versandregion, die der Besucher ausgewählt hat, anstatt auf dem physischen Standort.
* Der Katalog, die Anfrageparameter, die Profilattribute und die Aktivitätseinstellungen verwenden dieselben Marktwerte. Die Beispiele auf dieser Seite verwenden `UK` und `FR`, und die Attributnamen sind veranschaulichend.

Allgemeine Implementierungsanforderungen finden Sie unter [Empfehlungen planen und implementieren](/help/main/c-recommendations/plan-implement.md).

## Festlegen des zu verwendenden Ansatzes

Eine marktspezifische Erfahrung beantwortet zwei verschiedene Fragen:

* Die Berechtigung entscheidet, welche Produkte ein Besucher erhalten darf.

* Die Rangfolge entscheidet, welche dieser Produkte zuerst angezeigt werden und welches Verhalten diese Reihenfolge bestimmt.

Jeder der folgenden Ansätze beantwortet eine oder beide Fragen.

| Wenn Ihre Situation… | Verwenden | IT-Steuerung |
|---|---|---|
| Produkte haben ein Attribut, das ihren Markt benennt, und Sie möchten beliebte Produkte von diesem Markt | [Beliebtheit nach Elementattribut](#item-attribute) | Rangfolge innerhalb einer Produktgruppe |
| Jeder Markt verfügt über eigene Domains, z. B. `example.co.uk` und `example.fr` | [Separate Umgebungen](#environments) | Eignung und Rangfolge, da jede Umgebung ihre eigenen Ergebnisse berechnet |
| Nur einige Produkte werden in einem bestimmten Markt verkauft, und Sie können die Besucher dieses Marktes ansprechen | [Sammlungen mit Zielgruppen](#collections) | Nur Eignung |
| Sie möchten Produkte, die bei den Käufern eines Marktes beliebt sind, wo auch immer die Produkte herkommen | [Beliebtheit nach Profilattribut](#profile-attribute) | Rangfolge nach Einkäufermarkt |

Die beiden Beliebtheitsansätze unterscheiden sich in ihrer Gruppierung. Nehmen wir an, ein Produkt wird sowohl in Großbritannien als auch in Frankreich verkauft und französische Käufer kaufen es deutlich häufiger. **[!UICONTROL Popularität nach Elementattribut]** stellt die Frage, welche Produkte in der britischen Produktgruppe insgesamt beliebt sind, und das französische Verhalten zählt weiterhin. **[!UICONTROL Beliebtheit nach Profilattribut]** fragt, welche Produkte bei britischen Käufern beliebt sind, sodass nur das Verhalten in Großbritannien zählt. Eine Sammlung ändert nie das Ranking. Es werden nur Produkte entfernt, die der Markt nicht sehen darf.

Man kann Ansätze kombinieren. Verwenden Sie beispielsweise **[!UICONTROL Popularität nach Profilattribut]** für die Rangfolge und eine Sammlung für die Eignung, damit Käufer Produkte sehen, die sowohl in ihrem Markt beliebt als auch dort verfügbar sind.

Die attributbasierten Ansätze gelten nur für die Kriterien **[!UICONTROL Am häufigsten angezeigt]** und **[!UICONTROL Topverkäufe]**. Sie machen andere Algorithmen nicht marktsensitiv.

## Option 1: Beliebtheit nach Elementattribut verwenden {#item-attribute}

Wählen Sie diesen Ansatz, wenn jedes Produkt ein Attribut trägt, das seinen Markt oder seine Region benennt, und Sie die am häufigsten angezeigten oder meistverkauften Produkte des Marktes des Besuchers möchten.

Dieser Ansatz verwendet:

Ein Katalogartikelattribut, das den Markt des Artikels darstellt.
Ein Besucherprofilattribut, das den ausgewählten Markt des Besuchers darstellt.

1. Füllen Sie das Marktattribut in den Katalogelementen aus.

1. Füllen Sie ein Besucherprofilattribut mit dem Markt, wobei dieselben Werte wie für den Katalog verwendet werden.

1. Rufen Sie das Menü **[!UICONTROL Recommendations]** > **[!UICONTROL Kriterien]** auf und wählen Sie **[!UICONTROL Kriterien erstellen]** aus.

   ![](assets/uc-reco-3.png)

1. Wählen Sie **[!UICONTROL Beliebtheitsbasiert]** als **[!UICONTROL Algorithmustyp]**.

1. Wählen Sie aus der Dropdownliste **[!UICONTROL Algorithmus]** **[!UICONTROL Am häufigsten angezeigt nach Artikelattribut]** oder **[!UICONTROL Topverkäufe nach Artikelattribut]**.

   ![](assets/uc-reco-4.png)

1. Select das **[!UICONTROL Elementattribut]** und das **[!UICONTROL Profilattribut auf Übereinstimmung]** bringen und dann die verbleibenden Einstellungen abschließen.

   Siehe [Kriterien erstellen](/help/main/c-recommendations/c-algorithms/create-new-algorithm.md).

1. Verwenden Sie die Kriterien in einer Aktivität und testen Sie Besucher mit unterschiedlichen Marktwerten.

Beispielsweise wird ein Element, dessen Marktattribut `UK` ist, anhand des Besucherprofilwerts `UK` ausgewertet. Validieren Sie die resultierenden Empfehlungen, anstatt sich allein auf die Attributnamen zu verlassen.

Beachten Sie diese Punkte:

* Die Einstellung gilt nur für die oben aufgeführten Beliebtheitskriterien. Andere Algorithmen bleiben global.

* Die beiden Attribute spielen unterschiedliche Rollen: das Elementattribut kennzeichnet das Produkt, und das Profilattribut liefert den Wert, mit dem die Kennzeichnung übereinstimmen muss.

* Die Gruppierung folgt dem Markt des Produkts, nicht dem Markt des Käufers, der es angesehen oder gekauft hat. Um eine Rangfolge nach dem Verhalten der Käufer in einem Markt zu erstellen, verwenden Sie stattdessen [Popularität nach Profilattribut](#profile-attribute).

* Bestätigen Sie mit Ihrem Implementierungs-Team, wie Produkte, die zu mehreren Märkten gehören, gespeichert und abgeglichen werden.

* Testen Sie Besucher und Artikel mit fehlendem oder unerwartetem Marktwert und entscheiden Sie, was sie erhalten sollen.

* Die Rangfolge deckt das von Ihnen festgelegte Lookback-Fenster ab, und die Datenquelle bestimmt, wie oft sie aktualisiert wird. Daher dauert es einige Zeit, bis das neue Verhalten die Liste ändert.

Weitere Informationen zu diesem Kriterientyp finden Sie unter [Stützen der Empfehlung auf einen Empfehlungsschlüssel](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md).

## Option 2: Verwenden separater Umgebungen {#environments}

Eine [Umgebung](/help/main/administrating-target/environments.md) ist eine benannte Gruppe von Hosts in Ihrem [!DNL Target]-Konto. Es handelt sich nicht um ein separates Konto, und es kopiert nicht Ihre Aktivitäten oder Zielgruppen. Jeder Algorithmus berechnet seine Empfehlungen für jede Umgebung separat, was dies zur stärksten Form der Trennung macht. Es sorgt auch für die größte Pflege, da jeder Markt seine eigene Host-Zuordnung, Katalogaktualisierungen und Validierung benötigt.

Dieser Ansatz eignet sich schlecht, wenn Märkte einen Host gemeinsam nutzen und sich nur nach URL-Pfad oder Besucherwahl unterscheiden.

So richten Sie es ein:

1. Ordnen Sie jeden Market-Host einer Umgebung zu, einschließlich Entwicklungs- und Staging-Hosts.

1. Rufen Sie das Menü **[!UICONTROL Administration]** > **[!UICONTROL Umgebungen]** auf und wählen Sie **[!UICONTROL Umgebung hinzufügen]**.

   Wählen Sie für kundenorientierte Hosts **[!UICONTROL Aktive Aktivitäten]** als **[!UICONTROL Aktivitätsmodus]** aus.

   ![](assets/uc-reco-1.png)

1. Weisen Sie dann die Hosts unter **[!UICONTROL Administration]** > **[!UICONTROL Hosts]** zu. Siehe [Hosts](/help/main/administrating-target/hosts.md).

1. Legen Sie fest, wie die Elemente in die einzelnen Umgebungen gelangen. Neue Elemente sind in allen Hostgruppen verfügbar, es sei denn, Sie geben beim Erstellen oder Aktualisieren eine Umgebungs-ID an. Richten Sie daher gemeinsam mit Ihrem Implementierungs-Team eine marktspezifische Aufnahme ein.

1. Greifen Sie auf **[!UICONTROL Recommendations]** > **[!UICONTROL Katalogsuche]** zu, wählen Sie eine Umgebung aus und bestätigen Sie, dass sie die erwarteten Elemente enthält. Siehe [Katalogsuche](/help/main/c-recommendations/c-products/catalog-search.md).

   ![](assets/uc-reco-2.png)

1. Konfigurieren Sie die Kriterien, Sammlungen und das Aktivitäts-Targeting für jeden Markt. Die Mitgliedschaft in einer Umgebung ersetzt nicht die Aktivitätsqualifikationsregeln.

1. Fordern Sie Empfehlungen vom tatsächlichen Host jedes Marktes an und bestätigen Sie, dass die Anfrage in der gewünschten Umgebung aufgelöst wird.

Beachten Sie diese Punkte:

* Hostzuweisung ist keine Elementzuweisung. Vorhandene Elemente bleiben dort, wo sie sich befinden, und kein Element wird aufgrund der von Ihnen zugewiesenen Hosts exklusiv für eine Umgebung.

* Die Standard-Hostgruppe legt nur die Umgebung fest, die von der **[!UICONTROL Katalogsuche]** in der Vorschau angezeigt wird. Eine Versandanfrage verwendet weiterhin die Umgebung des Hosts, der sie gesendet hat, sodass die Vorschau nicht bestätigt, was Besucher erhalten.

* Das Verschieben eines vorhandenen Hosts in eine andere Hostgruppe erzwingt einen Neuaufbau der Recommendations- und Produktdatenbanken. Planen Sie diese Änderung mit Ihrem Implementierungs-Team, bevor Sie sie vornehmen.

* Wenn Ihre Site die Umgebung mit einer ID im Bereitstellungs-API-Aufruf anstelle des Hosts auswählt, validieren Sie dieses Routing eigenständig.

Informationen zum Katalog- und Vorschauverhalten finden Sie unter [Konfigurieren von Einstellungen für Recommendations](https://experienceleague.adobe.com/de/docs/target-dev/developer/recommendations#configure-recommendations-settings).

## Option 3: Verwenden von Sammlungen mit Audiences {#collections}

Wählen Sie diesen Ansatz, wenn der Katalog bereits den Markt für jedes Produkt identifiziert, und Sie die Besucher der einzelnen Märkte erkennen können. Die Zielgruppe wählt aus, wer das Erlebnis erhält. Die [Sammlung](/help/main/c-recommendations/c-products/collections.md) wählt aus, welche Produkte geeignet sind.

1. Identifizieren Sie das Katalogattribut, das ein Produkt als auf einem Markt verfügbar markiert, und überprüfen Sie die Regel mit echten Katalogelementen.

1. Rufen Sie das Menü **[!UICONTROL Recommendations]** > **[!UICONTROL Sammlungen]** auf und klicken Sie auf **[!UICONTROL Sammlung erstellen]**.

1. Erstellen Sie dann eine Sammlung, deren Bedingungen die Produkte des Marktes auswählen.

1. Zeigen Sie eine Vorschau in der richtigen Umgebung an und bestätigen Sie, dass Produkte aus anderen Märkten fehlen.

1. Legen Sie in der Aktivität **[!UICONTROL Recommendations]** die Zielgruppe auf die Besucher des Marktes fest und wählen Sie die Sammlung in den Aktivitätsoptionen aus. Siehe [Erstellen einer Recommendations-Aktivität](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md).

1. Fügen Sie die Einschlussregeln und Sicherungseinstellungen hinzu, die für Ihre Verfügbarkeitsregeln erforderlich sind.

1. Testen Sie mit einem Besucher, der zur Zielgruppe gehört, und einem Besucher, der nicht gehört.

Beachten Sie diese Punkte:

* Eine Sammlung reagiert auf die Elemente, die die Kriterien zurückgeben. Das Ranking selbst bleibt global, sodass eine Sammlung Produkte aus anderen Märkten ausblenden kann, aber das Ranking kann nicht nur das lokale Verhalten widerspiegeln.

* Durch Filtern bleiben möglicherweise weniger Elemente als vom Design benötigt. Planen Sie das Backup- und Standardverhalten für diesen Fall.

* Der Schlüssel **[!UICONTROL Kürzlich angezeigte Artikel]** berücksichtigt auch die von Ihnen ausgewählte Sammlung, sodass dieselbe Marktsammlung für sie gilt. Schließen Sie diesen Schlüssel in Ihre Tests ein.

* Eine Sammlung wird bei jeder Ausführung ihrer Kriterien aktualisiert, sodass ein Produkt, das die Verfügbarkeit ändert, bis zur nächsten Ausführung sichtbar oder ausgeblendet bleibt. Vergleichen Sie diese Verzögerung mit der Häufigkeit von Änderungen der Marktverfügbarkeit.

* Überprüfen Sie die Sammlungsregeln, wenn sich der Katalog oder die Marktabdeckung ändern. Überprüfen Sie bei Produkten, die auf mehreren Märkten verkauft werden, wie das Attribut mehr als einen Wert speichert, bevor Sie sich auf eine Regel verlassen, die einen einzelnen Wert erwartet.

## Option 4: Beliebtheit nach Profilattribut verwenden {#profile-attribute}

Wählen Sie diesen Ansatz, wenn Sie Beliebtheitslisten wünschen, die nach einer Besuchereigenschaft gruppiert sind, z. B. nach dem Markt, in dem der Besucher einkauft.

Sie basiert auf den Kriterien **[!UICONTROL Am häufigsten angezeigt nach Profilattribut]** und **[!UICONTROL Topverkäufe nach Profilattribut]**. [!DNL Target] ordnet Produkte für jeden Wert des Profilattributs separat ein. Zur Versandzeit wird die Liste zurückgegeben, die dem für den Besucher gespeicherten Wert entspricht.

1. Erstellen und aktivieren Sie ein Profilskript, das den Markt erfasst. Der Skriptname muss mit `recsAttribute` beginnen, z. B. `recsAttributeRegion`, und [!DNL Target] speichert das Ergebnis als `user.recsAttributeRegion`. Der Wert kann aus einem Anforderungsparameter, einem Cookie oder einer anderen Quelle stammen, die das Skript lesen kann. Gibt konsistente Werte zurück.

1. Wenn der Wert von einem Anforderungsparameter stammt, passen Sie das Skriptbeispiel in [Profilattributalgorithmen](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md#profile-attribute-algorithms) an.

1. Rufen Sie das Menü **[!UICONTROL Recommendations]** > **[!UICONTROL Kriterien]** auf und wählen Sie **[!UICONTROL Kriterien erstellen]** aus.

   ![](assets/uc-reco-3.png)

1. Wählen Sie **[!UICONTROL Beliebtheitsbasiert]** als **[!UICONTROL Algorithmustyp]**.

1. Wählen Sie aus der Dropdown-Liste **[!UICONTROL Algorithmus]** die Option **[!UICONTROL Am häufigsten angezeigt nach Profilattribut]** oder **[!UICONTROL Topverkäufe nach Profilattribut]**.

   ![](assets/uc-reco-4.png)

1. Attribut aus der Liste Select. Bei der Bezeichnung wird das Präfix `recsAttribute` nicht angezeigt.

1. Legen Sie die Datenquelle und das Lookback-Fenster fest, fügen Sie eine Sammlung oder Einschlussregeln für die Produkteignung hinzu und konfigurieren Sie das Sicherungsverhalten.

1. Testen Sie jeden unterstützten Marktwert, Besucher, die Märkte wechseln, und Besucher ohne Marktwert.

Beachten Sie diese Punkte:

* Eine Liste, die die Käufer eines Marktes widerspiegelt, beweist nicht, dass jedes Produkt dort verkauft wird, also koppeln Sie sie mit Eignungsregeln wie einer Sammlung.

* Die Kriterien akzeptieren nur Attribute, die ein Profilskript unter der Benennungsregel `recsAttribute` bereitstellt. Ein vorhandenes Profilattribut, einschließlich eines aus Adobe Experience Platform, ist erst verfügbar, nachdem Sie dieses Skript erstellt haben.

* Bevor Sie ein Produktionsprofilskript umbenennen oder kopieren, überprüfen Sie, welche Aktivitäten und gespeicherten Profildaten davon abhängen.

* Ein Markt mit wenig Traffic oder wenig relevantem Verhalten kann weniger Artikel zurückgeben als die Design-Anforderungen. Richten Sie das Fallback-Verhalten ein und testen Sie es, anstatt von Anfang an eine vollständige Liste zu erwarten.

## Umgang mit fehlenden Marktwerten in Eignungsregeln

Wenn Sie dynamische Einschlussregeln verwenden, um die Marktverfügbarkeit durchzusetzen, konfigurieren Sie das Verhalten explizit für leere Werte. **[!UICONTROL Übereinstimmende Profilattribute]** und **[!UICONTROL Parameterübereinstimmung]** standardmäßig auf **[!UICONTROL Ignorieren Sie diese Filterregel]**, wenn der übereinstimmende Wert leer ist.

Wählen Sie für eine erforderliche Marktbeschränkung eine vorsätzliche Alternative aus, z. B. **[!UICONTROL Für diese Kriterien keine Ergebnisse anzeigen]** oder **[!UICONTROL Statischen Wert verwenden]**, der einen genehmigten Fallback-Markt darstellt. Testen Sie auch das Sicherungs- und Standardverhalten von Inhalten. Ein fehlender Marktwert darf eine Zulässigkeitsbeschränkung nicht stillschweigend aufheben.

Siehe [Verwenden dynamischer und statischer Einschlussregeln](/help/main/c-recommendations/c-algorithms/use-dynamic-and-static-inclusion-rules.md).

## Fallback-Verhalten für dünn besiedelte Märkte konfigurieren

Ein Markt kann zu wenig infrage kommende Inhalte oder Verhaltensdaten haben, um das Design auszufüllen. Entscheiden Sie, was Besucher in dieser Situation sehen sollen.

### Empfehlungen für Backups

Die integrierte Sicherungsfunktion verwendet die am häufigsten angezeigten Produkte aus der gesamten Site. Backup-Empfehlungen werden daher nicht so nach Markt gruppiert, wie es der primäre Algorithmus sein kann.

Gehen Sie wie folgt vor, um Backups für einen Markt geeignet zu halten:

* Verwenden Sie die Marktsammlung, sofern unterstützt. Die Backup-Empfehlungen verwenden die für die Aktivität ausgewählte Sammlung.
* Select **[!UICONTROL Wenden Sie Einschlussregeln auf Backup-Empfehlungen an]**, wenn diese Regeln die Markteignung erzwingen.
* Behalten Sie die entsprechenden globalen Ausschlüsse bei.
* Testen Sie, welche Produkte tatsächlich als Backups für jeden Markt angezeigt werden. Backups dürfen eine erforderliche Marktbeschränkung nicht lockern, nur um mehr Slots zu füllen.

Wenn die Eignungsregeln zu wenige Backup-Elemente hinterlassen, kann das Design weiterhin unterfüllt sein oder auf Standardinhalte zurückgreifen. Backup-Inhalte garantieren keine vollständige Ergebnismenge.

### Teilweises Rendering und Standardinhalt

In der folgenden Tabelle werden die Ergebnisse jeder Kombination der Optionen **[!UICONTROL Teilweises Design-Rendering]** und **[!UICONTROL Sicherungsinhalt anzeigen]** angezeigt.

| [!UICONTROL Teilweises Design-Rendering] | [!UICONTROL Sicherungsinhalt anzeigen] | Ergebnis |
|---|---|---|
| Deaktiviert | Deaktiviert | Wenn die primären Empfehlungen das Design nicht ausfüllen können, wird stattdessen der Standardinhalt angezeigt. |
| Aktiviert | Deaktiviert | Das Design wird mit den verfügbaren Empfehlungen gerendert und kann Leerzeichen enthalten. |
| Aktiviert | Aktiviert | Sicherungen füllen nach Möglichkeit die verbleibenden Slots. Wenn die Einschlussregeln zu wenige Sicherungen zulassen, wird das Design teilweise gerendert. Wenn es keine primären Empfehlungen gibt und die Einschlussregeln keine Backups enthalten, wird der Standardinhalt angezeigt. |
| Deaktiviert | Aktiviert | Sicherungen füllen nach Möglichkeit die verbleibenden Slots. Wenn die Einschlussregeln zu wenige Backups zum Ausfüllen des Designs zulassen, wird stattdessen der Standardinhalt angezeigt. |

Wählen Sie ein Design aus, das Teilergebnisse toleriert, oder stellen Sie Standardinhalte für den Markt bereit. Siehe [Erstellen von Kriterien](/help/main/c-recommendations/c-algorithms/create-new-algorithm.md#content) und [Verwenden einer Reserve-Recommendation](/help/main/c-recommendations/c-algorithms/backup-recs.md).

## Vor dem Start testen

Testen Sie das gesamte Erlebnis und nicht nur die Zielgruppe oder die Katalogregel.

Bestätigen Sie für jeden Markt Folgendes:

* Ein Besucher erhält das erwartete Erlebnis und nur geeignete Produkte.
* Ein Besucher, der den Markt wechselt, erhält die Ergebnisse des neuen Marktes.
* Ein Besucher mit einem fehlenden oder nicht erkannten Markt erhält einen beabsichtigten Fallback und keine Produkte vom falschen Markt.
* Ein Produkt, das zu mehreren Märkten gehört, stimmt erwartungsgemäß überein.
* Ein Markt mit wenigen Daten oder einem kleinen Katalog verhält sich wie für Backups, partielles Rendering und Standardinhalte konfiguriert.
* Backups bleiben für den Markt geeignet, wenn die primären Kriterien zu wenige Elemente zurückgeben.
* Bei einer Änderung der Produktverfügbarkeit werden die Empfehlungen gemäß dem benötigten Zeitplan angezeigt.
* Bei Umgebungen sind sowohl die Hostgruppe der Anfrage als auch die für die Vorschau ausgewählte Umgebung korrekt.

Wenn eine Ergebnismenge leer oder kleiner als erwartet ist, überprüfen Sie den Marktwert in der Anfrage oder im Profil, die Katalogattribute, die ausgewählte Umgebung, die Sammlungsmitgliedschaft, Einschlussregeln, Verhaltensdaten und Sicherungseinstellungen. Wenn keiner dieser Ansätze auf Ihre Situation zutrifft, wenden Sie sich an Ihr Adobe-Account-Team oder Implementierungsteam.
