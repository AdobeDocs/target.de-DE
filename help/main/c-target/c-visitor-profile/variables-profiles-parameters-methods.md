---
keywords: Variablen; Profile; Parameter; eingebaute Profile; Methoden; URL-Variablen; Geo-Profile; Drittanbieterprofile; Mbox-Variablen; Kampagnenvariablen; Kundenattribute
description: Eine Liste verschiedener Profile, Variablen und Parameter anzeigen, die in Profilskripten in Adobe Target nützlich sind.
title: Welche Profile, Variablen und Parameter werden in [!DNL Target] verwendet?
feature: Audiences
role: User, Developer
level: Experienced
exl-id: 96ef9a56-fe76-428e-a164-c01829fdf45d
TQID: https://experienceleague.adobe.com/YMF4eXnu758kloK--c2mBzP-rwLBNRO2jLoV6s-P5JM
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '743'
ht-degree: 42%
---
# Nützliche Variablen, Profile, Parameter und Methoden {#profile-variable-glossary}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Suchen Sie nach den integrierten Profilen, Variablen und Parametern, die in Profilskripten in [!DNL Adobe Target] nützlich sind.

>[!ENDSHADEBOX]

Auf dieser Seite werden Profile, Variablen und Parameter aufgelistet, die in Profilskripten nützlich sind.

## Integrierte Profile {#built-in-profiles}

### Benutzerprofile {#user-profiles}

| Profil | Hinweise |
|--- |--- |
| user.activeActivities<br>user.activeCampaigns | Gibt die Kampagnen-ID für alle Kampagnen/Aktivitäten zurück, in denen sich der Benutzer befindet, auch wenn der Benutzer in der aktuellen Sitzung nicht mit der Kampagne/Aktivität interagiert hat. |
| user.pcId |  |
| user.sessionId |  |
| user.categoryAffinity |  |
| user.categoryAffinities | Gibt ein Array der Präferenzen zurück, die für den Benutzer vorhanden sind |
| user.isFirstSession |  |
| user.isNewSession |  |
| user.daysSinceLastVisit |  |
| user.browser | Der Benutzeragent |
| user.browserType | Gibt den Browser-Typ zurück, z. B. Safari, Chrome usw. |
| user.parameter | Aus Profilskripten erstellte beständige Profilattribute. Verweist auch auf „Systemprofile“ wie Geolokalisierung, Besuchsanzahl usw. |

### Header-Profile anfordern {#header-profiles}

| Profil | Hinweise |
|--- |--- |
| user.header | Alle `user.header`-Profile werden von den Kopfzeilendaten einer Mbox-Anfrage integriert |
| user.header(&#39;x-forwarded-for&#39;) | Die öffentliche IP-Adresse der Netzwerkverbindung des Besuchers.<br>Diese Adresse kann auf verschiedene Weise abgerufen werden, z. B. [whatismyip.com](https://www.whatismyip.com/). Die IP-Adresse ist nicht die NAT-Adresse (interne Adresse), beginnend mit 10., 192.168. oder 172.<br>Hinweis: user.header(&#39;x-cluster-client-ip&#39;) wird nicht mehr unterstützt. |
| user.header(&#39;host&#39;) | Website-Hostname |
| user.header(&#39;cookie&#39;) | Cookie-Daten des Besuchers |
| user.header(&#39;user-agent&#39;) | Benutzeragent des Benutzer-Browsers |
| user.header(&#39;accept-language&#39;) | Besuchersprache |
| user.header(&#39;accept-encoding&#39;) | Besucher-Zeichenkodierung |
| user.header(&#39;accept&#39;) | Besuchersprache und Zeichenkodierung |
| user.header(&#39;connection&#39;) | Serververbindung. Beispiel: keep-live |
| user.header(&#39;referrer&#39;) | Website-URL der aktuellen Seite des Besuchers. Funktioniert nicht im Internet Explorer. |

### Methoden {#methods}

| Methode | Hinweise |
|--- |--- |
| user.getLocal(&#39;param_name&#39;); | Rufen Sie den Wert ab, der mithilfe von `user.setLocal` festgelegt wurde. |
| user.setLocal(&#39;param_name&#39;,&#39;value&#39;) | Erstellen persistenter Profilwerte in einem Profilskript. Diese Werte bleiben wie ein Profilskript erhalten, aber auf sie kann nur innerhalb des Skripts zugegriffen werden, in dem sie festgelegt wurden. |
| user.get(&#39;param_name&#39;) |  |
| profile.get(&#39;param_name&#39;) | Der richtige Weg, einen Profilparameter für ein Profilskript abzurufen, ist die Methode profile.get(&#39;param_name&#39;). |
| profile.param(&#39;param_name&#39;); |  |
| profile.parameter(&#39;parameter_name&#39;); | mbox-Parameter, die aufgrund ihres Profil.  -Präfix als beständig festgelegt wurden. |

### Sonstige Profile {#other-profiles}

| Profil | Hinweise |
|--- |--- |
| „profile.browserTime“ | Die lokale Browserzeit des Besuchers. Erstellen Sie für die Systemzeit ein neues Datenobjekt im Profilskript. |
| profile.averageDaysBetweenVisits |  |
| profile.sessionCount |  |
| profile.mobile.isTablet | Das Besuchergerät ist ein Tablet.<P>**HINWEIS**: Dieses Profil ersetzt den veralteten Browser der Zielgruppenkategorie &quot;iPad&quot;. Weitere Informationen finden Sie unter [Browser](/help/main/c-target/c-audiences/c-target-rules/browser.md#profile-scripts). |
| profile.mobile.isMobilePhone | Besuchergerät ist ein Mobiltelefon.<P>**HINWEIS**: Dieses Profil ersetzt den veralteten Browser der Zielgruppenkategorie &quot;iPhone&quot;. Weitere Informationen finden Sie unter [Browser](/help/main/c-target/c-audiences/c-target-rules/browser.md#profile-scripts). |
| parameter= | Allgemeiner Begriff für zusätzliche Werte, die mit einer Mbox weitergegeben werden, zum Beispiel Namen-/Werte-Paare. Nicht beständig, sofern nicht mit `profile.parameter` oder `user.parameter` so festgelegt. |

## URL-Variablen {#url-variables}

| `landing` | `referrer` | `page` |
|---|---|---|
| `landing.url` | `referrer.url` | `page.url` |
| `landing.domain` | `referrer.domain` | `page.domain` |
| `landing.protocol` | `referrer.protocol` | `page.protocol` |
| `landing.param` | `referrer.param` | `page.param` |
| `landing.query` | `referrer.query` | `page.query` |

## Geografische und mobile Provider-Profile {#geo-profiles}

Die folgenden Profile sind verfügbar. Weitere Informationen finden Sie unter [Geo](/help/main/c-target/c-audiences/c-target-rules/geo.md#profile-scripts-tokens).

* `profile.geolocation.country`
* `profile.geolocation.state`
* `profile.geolocation.city`
* `profile.geolocation.zip`
* `profile.geolocation.dma`
* `profile.geolocation.domainName`
* `profile.geolocation.ispName`
* `profile.geolocation.connectionSpeed`
* `profile.geolocation.mobileCarrier`
* `profile.geolocation.latitude`
* `profile.geolocation.longitude`

## Mbox-Variablen {#mbox-variables}

| Variable | Hinweise |
|--- |--- |
| `mbox.name` |  |
| mbox.param(&#39;param_name&#39;) |  |
| Automatisch mit jeder Anfrage weitergegebene Parameter:<ul><li>mbox.param(&#39;browserHeight&#39;)</li><li>mbox.param(&#39;browserTimeOffset&#39;)</li><li>mbox.param(&#39;browserWidth&#39;)</li><li>mbox.param(&#39;colorDepth&#39;)</li><li>mbox.param(&#39;mboxXDomain&#39;)</li><li>mbox.param(&#39;mboxTime&#39;)</li><li>mbox.param(&#39;screenHeight&#39;)</li><li>mbox.param(&#39;screenWidth&#39;)</li></ul> |  |
| Parameter, die mit Bestellaufgabe-Mboxes weitergegeben werden:<ul><li>mbox.param(&#39;orderId&#39;)</li><li>mbox.param(&#39;orderTotal&#39;)</li><li>mbox.param(&#39;productPurchasedId&#39;)</li></ul> |  |
| mbox3rdPartyId | Ein Parameter „mbox“ zum Synchronisieren einer Kunden-ID mit der mboxPC-ID in Target. Eine Kunden-ID ist eine ID, mit der ein Unternehmen Besucher verfolgt, z. B. eine CRM-ID, eine Mitgliedschafts-ID oder etwas Ähnliches. Mit dieser ID können dann über die Profil-APIs und [Kundenattribute](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/customer-attributes.html?lang=de){target=_blank} Informationen hinzugefügt werden. |
| mboxPageValue | Bei jeder Mbox-Anfrage wird der Seite ein Wert zugewiesen. |
| mboxDebug | Wird nur für Debug-Informationen verwendet. Wurde zur Seiten-URL hinzugefügt, wo at.js danach sucht. |
| mboxOverride.browserIp | Legt eine andere Geografie als die tatsächliche Position fest, um zu testen, wie etwas an einer anderen Position aussehen würde. Siehe den Hinweis unten. |

>[!NOTE]
>
>Die Verwendung von `mboxOverride` Parametern sollte nur während des Testens der Aktivität und nicht in der Produktion erfolgen. Die Verwendung von `mboxOverride`-Parametern kann bei der Verwendung von [Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T) zu Diskrepanzen im Reporting führen. Verwenden Sie den [Aktivitäts-QA-Modus](/help/main/c-activities/c-activity-qa/activity-qa.md) beim Testen, um sicherzustellen, dass die Aktivität wie erwartet funktioniert, bevor Sie sie in die Live-Umgebung verschieben.

## Kundenattribute {#customer-attributes}

Kundenattribute können in Profilskripts referenziert werden, formatiert als `crs.get('<Datasource Name>.<Attribute name>')`.

Diese Attribute stehen auch als Tokens in Profilskripts und direkt in Angeboten zur Verfügung, ohne dass zunächst ein Profilskript erforderlich ist. Das Token sollte die folgende Form haben: `${crs.datasourceName.attributeName}`. Beachten Sie, dass Leerzeichen in `datasourceName` bei jedem API-Aufruf entfernt werden sollten.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-variables-profiles-parameters-methods.md}}
