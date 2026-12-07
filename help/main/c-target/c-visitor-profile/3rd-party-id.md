---
keywords: Mbox;mbox3rdPartyId;Profilsynchronisierung;Profil synchronisieren
description: Erfahren Sie, wie Sie die mbox3rdPartyId verwenden, welche die Besucher-ID Ihres Unternehmens darstellt, z. B. die Zugehörigkeits-ID oder das Treueprogramm Ihres Unternehmens.
title: Wie verwende ich die Echtzeit-Profilsynchronisierung für mbox3rdPartyId?
feature: Audiences
role: Developer
level: Intermediate, Experienced
exl-id: ed409225-fa35-49da-87d1-1770221f2ae0
TQID: https://experienceleague.adobe.com/72tenrUdLD52p36hO1O70-zhr1Cg0jTVLfKXUR7iNhU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '781'
ht-degree: 31%
---
# Echtzeit-Profilsynchronisierung für mbox3rdPartyId {#real-time-profile-syncing}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie [!DNL Adobe Target] das Profil eines Besuchers, der sich bei `mbox3rdPartyId` anmeldet, zusammenführt und wie Kunden-IDs an [!DNL Target] gesendet werden.

>[!ENDSHADEBOX]

Die `mbox3rdPartyId` in [!DNL Adobe Target] ist die Besucher-ID eines Unternehmens, wie z. B. die Mitgliedschafts-ID für das Treueprogramm des Unternehmens.

Wenn sich ein Besucher auf der Website eines Unternehmens anmeldet, erstellt das Unternehmen in der Regel eine ID, die mit dem Konto, der Treuekarte, der Mitgliedschaftsnummer oder anderen zutreffenden Kennungen des Besuchers verknüpft ist.

Wenn ein Besucher auf eine Seite zugreift, auf der [!DNL Target] aktiviert ist, wird diesem eine [!DNL Target]-PCID zugewiesen. Wenn sich der Besucher dann anmeldet und die Implementierung die `mbox3rdPartyId` an [!DNL Target] übergibt, verknüpft [!DNL Target] die `mbox3rdPartyId` dieses Besuchers mit der [!DNL Target]-PCID.

## Zusammenführen von Profilen {#how-merged}

Die folgenden Regeln gelten, wenn die PCID und die `mbox3rdPartyId` eines Besuchers verbunden sind:

* Aktualisierungen werden alle 5 bis 10 Minuten mit dem Profilspeicher synchronisiert.
* Wenn die Sitzung des Besuchers endet, ersetzen die zusammengeführten Daten die früheren, der `mbox3rdPartyId` zugeordneten Daten, wodurch ein vollständiger Datensatz der Aktionen dieses Besuchers erstellt wird.
* Wenn dasselbe Attribut in beiden IDs vorhanden ist, überschreibt das in `mbox3rdPartyId` gespeicherte Attribut das Attribut der PCID. Beispielsweise verfügt die PCID über „category=hats“ und die `mbox3rdPartyId` über „category=skis“, oder der Besucher sah Erlebnis A, bevor er sich anmeldete, jedoch wird Erlebnis B in `mbox3rdPartyId` gespeichert.
* Wenn sich der Besucher in einer Aktivität oder einem Erlebnis befand, bevor er sich angemeldet hat, in der `mbox3rdPartyId` jedoch eine andere Aktivität oder ein anderes Erlebnis gespeichert ist, wird dieser Besucher nach der Anmeldung der Aktivität und dem Erlebnis von `mbox3rdPartyId` zugeordnet.

| PCID (nicht angemeldet) | mbox3rdPartyId (angemeldet) | Zusammengeführt und in der mbox3rdPartyId gespeichert |
|---|---|---|
| category=hats | category=skis | category=skis |
|   | store=94103 | store=94103 |
| Aktivität 1, Erlebnis A | Aktivität 1, Erlebnis B | Aktivität 1, Erlebnis B |
| Aktivität 1 |  | Aktivität 1 |

Wenn der Besucher sich anmeldet, wird das zusammengeführte Profil beibehalten.

## Einschränkungen bei anderen Kennungen {#limitations}

Um zwischen authentifizierten (angemeldeten) Benutzern und nicht authentifizierten Benutzern zu unterscheiden, verwenden Sie die [!DNL Adobe Experience Cloud Identity Service] (ECID) anstelle der mbox3rdPartyID. Nachdem ein Benutzer mit mbox3rdPartyID verknüpft wurde, bleibt die Verknüpfung mit dem Benutzer auch nach dem Abmelden bestehen.

[!DNL Adobe Analytics] Ziele werden nicht verfolgt, wenn sich die [!DNL Adobe Experience Cloud]-ID (ECID) ändert (z. B. wenn der Besucher das Gerät wechselt), auch wenn das [!DNL Target]-Profil möglicherweise auf der Grundlage der mbox3rdPartyId zusammengeführt wird und trotzdem über Aktivitätsinformationen verfügt. Für Besucher, die mit derselben ECID identifiziert werden (diejenigen, die mit demselben Gerät auf die Seite zugreifen), sollte [!DNL Analytics for Target] (A4T) wie erwartet funktionieren.

## Zu beachten {#considerations}

### Seiten mit mehreren Mboxes {#several-mboxes}

Wenn eine Seite mehrere Mboxes enthält und nur einige davon `3rdPartyID` verwenden, hat [!DNL Target] nicht für jede Besucheranfrage ein separates Besucherprofil/einen separaten Kontext. Der `3rdPartyID`-Kontext hat Vorrang vor dem PCID-Kontext. Es reicht aus, wenn eine Mbox `3rdPartyId` weiterleitet, damit der Kontext Vorrang vor PCID erhält.

Ein Besucher greift beispielsweise auf eine Seite zu, bevor er sich anmeldet, und er sieht ein Erlebnis. Die globale Mbox verwendet keine `3rdPartyID`. Nach der Anmeldung sieht der Besucher eines von drei Erlebnissen mit untergeordneten Mboxes, von denen einige die `3rdPartyID` verwenden. Der Besucher besucht verschiedene Seiten auf der Site und verwendet dann die Schaltfläche „Zurück“, um zur Hauptseite zurückzukehren, auf die er vor seiner Anmeldung zugegriffen hat. Dort wird ihm ein anderes Erlebnis angezeigt. In diesem Szenario gab die globale Mbox die `3rdPartyID` nicht weiter, aber eine oder mehrere der untergeordneten Mboxes haben das getan. `3rdPartyID` hatte Vorrang vor PCID.

### Kunden-IDs an [!DNL Target] senden {#send-customer-ids}

Die Kunden-IDs von Besuchern können über zwei Methoden an [!DNL Target] gesendet werden:

| | `mbox3rdPartyId`/`thirdPartyId` | `setCustomerId`/`customerIds` |
| --- | --- | --- |
| **Parameternamen** | `mbox3rdPartyId` ist der Parametername bei Verwendung von `targetPageParams` oder `targetPageParamsAll`. `thirdPartyId` ist der Parametername, der direkt in der Payload der Bereitstellungs-API festgelegt wird. | `setCustomerId` ist eine Funktion, die in Client-seitigen Implementierungen (Browser) verwendet werden kann, wenn VisitorAPI.js auf der Seite verfügbar ist. `customerIds` ist der Parametername, der verwendet wird, wenn er direkt in der Payload der Bereitstellungs-API festgelegt wird, normalerweise auf Server-seitigen oder IOT-Implementierungen (Internet der Dinge). |
| **Anzahl der IDs** | Dieser Parameter kann nur einen Wert enthalten. | Mehrere IDs können als Liste gesendet werden. [!DNL Target] unterstützt nur eine einzige Kunden-ID pro TnT-ID, verwendet also die erste ID in der Liste mit einem bekannten Alias (Alias, der in der Benutzeroberfläche „Kundenattribute“ konfiguriert ist). |
| **Verwendungszeitpunkt** | Wenn [!DNL Target] die einzige [!DNL Adobe Experience Cloud]-Lösung ist und keine Kundenattribute verwendet werden. | In allen anderen Fällen können Sie `setCustomerId`/`customerIds` verwenden, um Kunden-IDs zu senden. |

>[!IMPORTANT]
>
>Die Verwendung beider Ansätze für einen einzelnen Besucher kann zu falschen Profilzusammenführungen der nicht authentifizierten und authentifizierten [!DNL Target] Profile führen.
>
>Es wird von Adobe nicht empfohlen, `mbox3rdPartyId`/`thirdPartyId` und `setCustomerID`/`customerIds` gemeinsam zu verwenden.
>
>Wenn beide Ansätze synonym verwendet werden müssen, stellen Sie sicher, dass die erste ID in der von `setCustomerID`/`customerIds` verwendeten Liste der von `thirdPartyId`/`mbox3rdPartyId` verwendeten entspricht und umgekehrt.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-3rd-party-id.md}}
