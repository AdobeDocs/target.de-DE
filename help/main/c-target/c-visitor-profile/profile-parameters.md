---
keywords: Profilskript;Profilskriptattribute;Best Practices für Profilskripte;Debugging;Skripte;Profilskripte;Attribute;Attribut;Parameter
description: Erfahren Sie mehr über besucherspezifische Attribute, die im Besucherprofil gespeichert sind, um Informationen bereitzustellen, die bei Ihren Adobe-[!DNL Target]-Aktivitäten verwendet werden können.
title: Was sind Profilattribute?
feature: Audiences
role: User, Developer
level: Intermediate, Experienced
exl-id: 6c689629-bbd3-461e-9a68-5b16d4eb4250
TQID: https://experienceleague.adobe.com/jW4BCxf12N2GRN4ZsxNR1xBd0upkEc-FjuTEQ4KvKis
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '2439'
ht-degree: 53%
---
# Profilattribute {#profile-attributes}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie mehr über die besucherspezifischen Profilattribute in [!DNL Adobe Target], das Erstellen und Debuggen von Profilskripten und die Best Practices und die JavaScript-Referenz für Skripte.

>[!ENDSHADEBOX]

Profilattribute in [!DNL Adobe Target] sind Parameter, die speziell für einen Besucher gelten. Diese Attribute werden im Besucherprofil gespeichert. Sie enthalten Informationen über den Besucher, die in -Aktivitäten verwendet werden können.

Ein Benutzerprofil enthält demografische und Verhaltensinformationen zu einem Website-Besucher. Diese Informationen können Alter, Geschlecht, gekaufte Produkte, den letzten Besuch usw. umfassen. [!DNL Target] verwendet diese Informationen, um den Inhalt zu personalisieren, der diesem Besucher bereitgestellt wird. Wenn ein Besucher auf der Website surft oder zu einer anderen Sitzung zurückkehrt, können die gespeicherten Profilattribute verwendet werden, um Inhalte auszuwählen oder Informationen zur Segmentfilterung zu protokollieren.

## Profilattributtypen {#attribute-types}

Die folgenden Typen von Profilattributen sind verfügbar:

| Parametertyp | Beschreibung |
|--- |--- |
| mbox | Direkt über den Seiten-Code beim Erstellen der Mbox weitergegeben Siehe [Parameter an eine globale Mbox übergeben](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html?lang=de){target=_blank}.<P>**Hinweis**: [!DNL Target] erlaubt pro Mbox-Aufruf maximal 50 eindeutige Profilattribute. Wenn mehr als 50 Profilattribute an [!DNL Target] übergeben werden müssen, übergeben Sie sie mithilfe der **[!UICONTROL API zur Aktualisierung von Profilen]**. Weitere Informationen finden Sie unter [Profile aktualisieren](https://experienceleague.adobe.com/docs/target-dev/developer/api/profile-apis/profile-api-overview.html?lang=de){target=_blank}. |
| Profil | Direkt mit einem JavaScript-Code-Snippet definiert. Mit diesen Snippets können laufende Gesamtsummen wie das insgesamt von Verbrauchenden ausgegebene Geld gespeichert werden. Die Skripte werden bei jeder mBox-Anfrage ausgeführt. Siehe [Profilskripte](#profile-scripts). |

## Profilskripte {#profile-scripts}

Definieren Sie ein Profilskriptattribut mit dem zu diesem gehörigen JavaScript-Code-Snippet. Profilskripte erfassen Besucherattribute für mehrere Besuche. Es handelt sich um Code-Snippets, die in [!DNL Target] definiert werden und eine Form von Server-seitigem JavaScript verwenden. Beispielsweise kann ein Profilskript erfassen, wie oft ein Besucher die Website besucht und wann dieser Besucher zuletzt besucht hat.

Profilskripte sind nicht das Gleiche wie Profilparameter. Profilparameter zeichnen mithilfe der Implementierung des Mbox-Codes von [!DNL Target] Benutzerdaten auf.

### Profilskript erstellen {#create}

Erstellen Sie ein Profilskript, um ein Besucherattribut mit einem JavaScript-Codeausschnitt zu erfassen. Profilskripte sind auf der Registerkarte **[!UICONTROL Zielgruppen]** in der Benutzeroberfläche von [!DNL Target] verfügbar.

1. Klicken Sie auf **[!UICONTROL Zielgruppen]** > **[!UICONTROL Profilskripte]**.

   ![Registerkarte „Profilskripte“](/help/main/c-target/c-visitor-profile/assets/create-script.png)

1. Wählen Sie eine der folgenden Optionen:

   * **Neues Profilskript erstellen:** Klicken Sie auf **[!UICONTROL Skript erstellen]** und schreiben Sie dann das Skript.

     ![Dialogfeld „Profilskript erstellen“](/help/main/c-target/c-visitor-profile/assets/profile-script.png)

   * **Vorhandenes Profilskript kopieren:** Klicken Sie in der Liste **[!UICONTROL Profilskripte]** auf das erweiterte Menü für das gewünschte Skript und dann auf **[!UICONTROL Duplizieren]**. Die Kopie kann dann bearbeitet werden, um ein ähnliches Profilskript zu erstellen.

     ![Dialogfeld „Profilskript erstellen“](/help/main/c-target/c-visitor-profile/assets/profile-script-2.png)

### Ausführen von Profilskripten {#how-scripts-run}

Profilskripte führen bei jeder Ortsanfrage Profilattribut-„Fänger“ aus. Wenn eine Ortsanfrage eingeht, bestimmt [!DNL Target], welche Aktivität ausgeführt werden soll, und zeigt Inhalte an, die für diese Aktivität und das jeweilige Erlebnis geeignet sind. [!DNL Target] verfolgt auch den Erfolg der Aktivität und führt dafür relevante Profilskripte aus. Dieser Prozess ermöglicht es, Informationen über den Besuch nachzuverfolgen, z. B. Ort des Besuchers, Tageszeit, Anzahl der Besuche auf der Website, ob der Besucher zuvor einen Kauf getätigt hat usw. Diese Informationen werden dann zum Besucherprofil hinzugefügt, um die Aktivität dieses Besuchers auf der Website besser verfolgen zu können.

Profilskriptattribute haben das `user.`-Tag vor dem Attributnamen eingefügt. Beispiel:

```
if (mbox.name == 'Track_Interest') { 
    if (profile.get('model') == "A5" &&; profile.get('subcat') == "KS6") { 
        return (user.get('A5KS6') || 0) + 1; 
    } 
}
```

Berücksichtigen Sie Folgendes:

* Verweisen Sie auf Profilskriptattribute (einschließlich es selbst) im Code mit `user.get('parameterName')`.
* Speichern Sie Variablen, die beim nächsten Ausführen des Skripts (bei der nächsten Mbox-Anfrage) aufgerufen werden können, mit `user.setLocal('variable_name', 'value')`. Verweisen Sie auf die Variable mit `user.getLocal('variable_name')`. Dieser Prozess ist für Situationen nützlich, in denen Datum und Uhrzeit der letzten Anfrage erforderlich sind.

  Diese Werte bleiben wie ein Profilskript erhalten, aber auf sie kann nur innerhalb des Skripts zugegriffen werden, in dem sie festgelegt wurden.

* Bei Parametern und Werten wird zwischen Groß- und Kleinschreibung unterschieden. Achten Sie auf die Groß- und Kleinschreibung der Parameter und Werte, die während der Aktivität oder des Tests empfangen wurden.
* Weitere Informationen zur JavaScript-Syntax finden Sie in der [JavaScript-Referenz für Skriptprofilparameter](#javascript-reference).
* Der Parameter verbleibt auch nach der Deaktivierung des Skripts im Profil. Benutzer, deren Profile bereits einen Parameter enthalten, der in der Zielgruppe einer Aktivität verwendet wird, sind in dieser Aktivität qualifiziert.
* Profilskripte können nicht gelöscht werden, während sie in einer Aktivität verwendet werden.
* Eine Erstellung abhängiger Profilskripte, die das Ergebnis eines Profilskripts in einem anderen Profilskript verwenden, wird nicht empfohlen. Die Reihenfolge der Ausführung von Profilskripten ist nicht garantiert.

### Informationskarten zu Profilskripten {#info-cards}

Auf Pop-up-Karten mit Profilskriptinformationen werden, ähnlich wie auf Angebotsinformationskarten, die Aktivitäten angezeigt, die auf das ausgewählte Profilskript verweisen, zusammen mit anderen Metadaten. Klicken Sie zum Öffnen einer Karte auf das Symbol **[!UICONTROL Info]** für das gewünschte Profilskript in der Liste (**[!UICONTROL Zielgruppen]** > **[!UICONTROL Profilskripte]**).

Die Registerkarte **[!UICONTROL Skript-Info]** enthält den Namen, die Beschreibung und den Skript-Code des Profilskripts.

![Informationskarte „Profilskript“](assets/profile_script_info_card.png)

Die Registerkarte **[!UICONTROL Skriptnutzung]** zeigt die Zielgruppen und Aktivitäten an, die auf das ausgewählte Profilskript verweisen. Klicken Sie auf **[!UICONTROL Vollständige Details anzeigen]**, um sie zu öffnen.

![Informationskarte „Profilskript“ > Registerkarte „Skriptnutzung“](assets/profile_script_info_card_usage_tab.png)

>[!NOTE]
>
>Auf der Registerkarte **[!UICONTROL Skriptnutzung]** werden in folgenden Situationen keine Aktivitäten angezeigt, die auf das ausgewählte Profilskript verweisen:
>
> * Die Aktivität befindet sich im Status **[!UICONTROL Entwurf]**.
> * Die in der Aktivität verwendeten Inhalte oder Angebote verwenden Skriptvariablen (entweder ein Inline-Angebot innerhalb der Aktivität oder ein Angebot in der Angebotsbibliothek).

### Profilskripte durch Target deaktiviert {#disabled}

[!DNL Target] deaktiviert in bestimmten Situationen automatisch Profilskripte, beispielsweise wenn diese für die Ausführung zu lang sind oder über zu viele Anweisungen verfügen.

Wenn ein Profilskript deaktiviert ist, wird in der Target-Benutzeroberfläche neben dem Profilskript ein gelbes Warnsymbol ![profile_script_invalid Bild](assets/profile_script_invalid.png) angezeigt, wie unten dargestellt:

Halten Sie den Mauszeiger darüber, werden Fehlerdetails angezeigt, wie unten dargestellt:

![profile_script_hover Bild](assets/profile_script_hover.png)

Typische Gründe für die Deaktivierung von Profilskripten durch das System sind unter anderem folgende:

* Eine nicht definierte Variable wird referenziert.
* Ein ungültiger Wert wird referenziert. Dieser Fehler tritt häufig aufgrund des Bezugs auf URL-Werte und anderer vom Benutzer eingegebener Daten auf, die nicht ordnungsgemäß validiert wurden.
* Zu viele JavaScript-Anweisungen wurden verwendet. [!DNL Target] erlaubt einen Maximalwert von 2.000 JavaScript-Anweisungen pro Skript. Dieser Maximalwert kann jedoch nicht durch manuelles Lesen der JavaScript berechnet werden. Rhino beispielsweise behandelt alle Funktionsaufrufe und „neuen“ Aufrufe als 100 Anweisungen. Jeder Aufruf einer Funktion verbraucht 100 Anweisungen. Außerdem kann sich die Größe der eingegebenen Daten (beispielsweise der URL-Werte) auf die Anzahl der Anweisungen auswirken.
* Die im Abschnitt [Best Practices](#best) hervorgehobenen Elemente werden nicht befolgt.

## Best Practices {#best}

Die folgenden Richtlinien helfen beim Schreiben vereinfachter Profilskripte, die problemlos fehlschlagen, sodass die Skripte verarbeitet werden, ohne dass ein System-Script-Stopp erzwungen wird. Diese Leitlinien sind das Ergebnis bewährter Verfahren, die sich als effizient erwiesen haben und zusammen mit den Grundsätzen und Empfehlungen der Entwicklungsgemeinschaft für Nashörner angewendet werden müssen.

### Schreiben einfacher Skripte {#write-simple}

* Legen Sie den aktuellen Skriptwert auf eine lokale Variable im Benutzerskript und einen Failover auf eine leere Zeichenfolge fest.
* Validieren Sie die lokale Variable, indem Sie sicherstellen, dass sie kein leerer String ist.
* Verwenden Sie anstelle von regulären Ausdrücken Zeichenfolgen-basierte Manipulationsfunktionen.
* Verwenden Sie limited for-Schleifen anstelle von open-end for- oder while-Schleifen.
* Halten Sie Profilskripte klein und so einfach wie möglich.
* Vermeiden Sie reguläre Ausdrücke oder verwenden Sie nur einfache reguläre Ausdrücke. Sogar einfache Ausdrücke können viele Anweisungen benötigen, die evaluiert werden müssen.
* Bei einem Regex ist fast nie Punkt-Stern am Beginn erforderlich (z. B.: `/.*match/`, `/a|.*b/`). Die Regex-Suche beginnt auf allen Positionen in einer Zeichenfolge (außer wenn durch `^` begrenzt), sodass Punkt-Stern bereits vorausgesetzt wird. Die Skriptausführung kann unterbrochen werden, wenn ein solcher Regex mit langen Eingabedaten abgeglichen wird (kann auch mehrere hundert Zeichen lang sein).
* Vermeiden Sie Rekursionen.
* Wenn Profilskripte zu komplex werden, sollten Sie stattdessen [Antwort-Token](/help/main/administrating-target/response-tokens.md) verwenden.

### Innerhalb der Grenzen bleiben {#limits}

Profilskripte können nur eine begrenzte Anzahl von Anweisungen ausführen. Die Anzahl der Anweisungen zu zählen, ist nicht offensichtlich, aber Skripte, die 2.000 Anweisungen überschreiten, werden automatisch deaktiviert.

| Grenze | Wert |
| --- | --- |
| Zeichen in einem Script | 1.300 nicht überschreiten |
| Wiederholungen in einem Skript wiederholen | Höchstens 50 |
| JavaScript-Anweisungen pro Skript | Nicht mehr als 2.000. Unter [Von Target deaktivierte Profilskripte](#disabled) finden Sie Informationen zur Zählung von Anweisungen. |
| JavaScript-Anweisungen insgesamt | [!DNL Adobe] empfiehlt weniger als 5.000 |
| Aktive Profilskripts | Sollte 300 nicht überschreiten |

Achten Sie nicht nur auf die Leistung eines Skripts, sondern auch auf die kombinierte Leistung aller Skripte. Jedes Skript wird mit jedem einzelnen Mbox-Aufruf ausgeführt, führen Sie also nur so viele Skripte aus wie benötigt.

### Fehler testen und beheben {#test-failures}

* Leistungstest-Profilskripte, bevor sie zu [!DNL Target] hinzugefügt werden. Alle Profilskripte werden bei jeder Mbox-Anfrage ausgeführt. Wenn Profilskripte nicht ordnungsgemäß ausgeführt werden, dauert die Ausführung von Mbox-Anfragen länger, was sich auf den Traffic und die Konversion auswirken kann.
* Wenn alle fehlschlagen, schließen Sie das Skript in einen try/catch-Schritt ein.

Weitere Informationen finden Sie in der JS Rhino Engine-Dokumentation.

## Profilskripte debuggen {#debug}

>[!NOTE]
>
>Die Verwendung von [!DNL console.log] in einem Profilskript gibt nicht den Profilwert aus, da Profilskripte Server-seitig ausgeführt werden.

Folgende Methoden können Sie zum Debugging von Profilskripten verwenden:

* **Profilskripte als Antwort-Token hinzufügen:** Klicken Sie in [!DNL Target] auf **[!UICONTROL Administration]**, klicken Sie auf **[!UICONTROL Antwort-Token]** und aktivieren Sie dann das Profilskript, um das Debugging durchzuführen.

  Jedes Mal, wenn eine Seite der Site geladen wird, die [!DNL Target] enthält, enthält ein Teil der Antwort von [!DNL Target] den Wert für das angegebene Profilskript, wie unten dargestellt:

  ![debug_profile_script_1 Bild](assets/debug_profile_script_1.png)

* **Verwenden des mboxTrace-Debugging-Tools:** Für diese Methode ist ein Autorisierungs-Token erforderlich, das durch Klicken auf **[!UICONTROL Target]** > **[!UICONTROL Administration]** > **[!UICONTROL Implementierung]** > **[!UICONTROL Autorisierungs-Token generieren]** im Abschnitt **[!UICONTROL Debugger-Tools]** generiert werden kann.

  Fügen Sie dann diese beiden Parameter der Seiten-URL nach dem &quot;?“ hinzu: `mboxTrace=window&authorization=YOURTOKEN`.

  Das Hinzufügen dieser Parameter ist etwas aussagekräftiger als das Antwort-Token, da es einen Snapshot des Profils vor und nach der Ausführung anzeigt. Außerdem werden alle verfügbaren Profile angezeigt.

  ![debug_profile_script_2 Bild](assets/debug_profile_script_2.png)

## Erfassen von Daten aus einer Datenschicht {#data-layer}

Profilskripte können eine Seite nicht direkt lesen, auch nicht eine Seite, die sich in einer Datenschicht befindet, da sie Server-seitig ausgeführt werden. Die Daten müssen über eine Mbox-Anfrage oder andere [&#x200B; Methoden übergeben werden, um Daten in Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=de){target=_blank} zu importieren. Sobald die Daten in [!DNL Target] verfügbar sind, können sie von Profilskripten als Mbox- oder Profil-Parameter ausgelesen werden.

## JavaScript-Referenz für Skript-Profilparameter {#javascript-reference}

Grundlegende JavaScript-Kenntnisse sind erforderlich, um Skriptprofilparameter effektiv zu verwenden. Dieser Abschnitt dient als Kurzübersicht für diese Funktion.

Skript-Profilparameter befinden sich auf der Registerkarte „mboxes/profile“. JavaScript-Programme können geschrieben werden, die einen beliebigen JavaScript-Typ zurückgeben (Zeichenfolge, Ganzzahl, Array usw.).

### Beispiele für Skript-Profilparameter {#examples}

**Name:** *user.recency*

```
var dayInMillis = 3600 * 24 * 1000;
if (mbox.name == 'orderThankyouPage') {
    user.setLocal('lastPurchaseTime', new Date().getTime());
}
var lastPurchaseTime = user.getLocal('lastPurchaseTime');
if (lastPurchaseTime) {
    return ((new Date()).getTime() - lastPurchaseTime) / dayInMillis;
}
```

Erstellt eine Variable für den Tag in Millisekunden. Wenn der Mbox-Name `orderThankyouPage` lautet, richten Sie ein lokales (unsichtbares) Benutzerprofilattribut mit dem Namen `lastPurchaseTime` ein, um den Wert des aktuellen Datums und der aktuellen Uhrzeit anzuzeigen. Der Wert der letzten Kaufzeit wird gelesen. Wenn definiert, gibt [!DNL Target] die Zeit zurück, die seit dem letzten Kauf vergangen ist, dividiert durch die Anzahl der Millisekunden eines Tages (was die Anzahl der Tage seit dem letzten Kauf ergibt).

**Name:** *user.frequency*

```
var frequency = user.get('frequency') || 0;
if (mbox.name == 'orderThankyouPage') {
    return frequency + 1;
}
```

Erstellt eine Variable namens `frequency` und initialisiert sie entweder für den vorherigen Wert oder 0, wenn kein vorheriger Wert vorhanden ist. Wenn der mbox-Name `orderThankyouPage` lautet, wird der inkrementierte Wert zurückgegeben.

**Name:** *user.monetaryValue*

```
var monetaryValue = user.get('monetaryValue') || 0;
if (mbox.name == 'orderThankyouPage') {
    return monetaryValue + parseInt(mbox.param('orderTotal'));
}
```

Erstellt eine Variable namens `monetaryValue`, die den aktuellen Wert für einen bestimmten Besucher ermittelt (oder auf 0 setzt, wenn kein vorheriger Wert vorhanden war). Wenn der mbox-Name `orderThankyouPage` lautet, wird der neue Geldwert zurückgegeben, indem der vorherige und der Wert des an die Mbox übergebenen `orderTotal` Parameters hinzugefügt werden.

**Name:** adobeQA

```
if (page.param("adobeQA"))
     return page.param("adobeQA");
else if (page.param("adobeqa"))
     return page.param("adobeqa");
else if (mbox.param("adobeQA"))
     return mbox.param("adobeQA");
```

Erstellt eine Variable namens `adobeQA` zum Tracken eines Benutzers für [Aktivitäts-QA](/help/main/c-activities/c-activity-qa/activity-qa.md).

### Objekte und Methoden {#objects}

Die folgenden Objekte und Methoden können durch Skript-Profilparameter referenziert werden:

| Objekt oder Methode | Details |
| --- | --- |
| `page.url` | Die aktuelle URL |
| `page.protocol` | Das für die Seite verwendete Protokoll (http oder https). |
| `page.domain` | Die aktuelle URL-Domäne (alles vor dem ersten Schrägstrich). Zum Beispiel `www.acme.com` in `http://www.acme.com/categories/men_jeans?color=blue&size=small`. |
| `page.query` | Die Abfragezeichenfolge für die aktuelle Seite. Alles nach dem „?“. Zum Beispiel `blue&size=small` in `http://www.acme.com/categories/mens_jeans?color=blue&size=small` |
| `page.param('<par_name>')` | Der durch `<par_name>` angegebene Wert des Parameters. Für die URL `http://www.google.com/search?hl=en& q=what+is+asdf&btnG=Google+Search` gibt `page.param('hl')` beispielsweise „en“ zurück. |
| `page.referrer` | Dieselben Schritte wie oben gelten für Referrer und Landing Manager (z. B. ist referrer.url die URL-Adresse des Referrers). |
| `landing.url`, `landing.protocol`, `landing.query`, und `landing.param` | Ähnlich wie die Seite, aber für die Landingpage.<P>Damit die Landingpage-URL erwartungsgemäß funktioniert, legen Sie `context` > `browser` > `host` fest. |
| `mbox.name` | Der Name der aktiven Mbox. |
| `mbox.param('<par_name>')` | Ein mbox-Parameter nach dem angegebenen Namen in der aktiven Mbox. |
| `profile.get('<par_name>')` | Der vom Kunden erstellte Benutzerprofilparameter durch den Namen `<par_name>`. Wenn der Benutzende z. B. einen Profilparameter namens „Gender“ festgelegt hat, kann der Wert mit „profile.gender“ extrahiert werden. Gibt den Wert des `profile.<par_name>`-Sets für die aktuelle Besucherin oder den aktuellen Besucher zurück; gibt null zurück, wenn kein Wert festgelegt wurde. Beachten Sie, dass `profile.get(<par_name>)` als Funktionsaufruf qualifiziert ist. |
| `user.get('<par_name>')` | Gibt den Wert des `user.<par_name>`-Sets für die aktuelle Besucherin oder den aktuellen Besucher zurück; gibt null zurück, wenn kein Wert festgelegt wurde. |
| `user.categoryAffinity` | Gibt den Namen der besten Kategorie zurück. |
| `user.categoryAffinities` | Gibt ein Array mit den besten Kategorien zurück. |
| `user.isFirstSession` | Gibt „true“ zurück, wenn es sich um die erste Sitzung des Besuchers handelt. |
| `user.browser` | Gibt den Benutzeragenten im HTTP-Header zurück. Beispielsweise kann ein Ausdrucksziel nur Safari-Benutzer ansprechen: `if (user.browser != null && user.browser.indexOf('Safari') != -1) { return true; }` |

### Allgemeine Operatoren {#operators}

Alle standardmäßigen JavaScript-Operatoren sind vorhanden und können verwendet werden. JavaScript-Operatoren können für Zeichenfolgen und Zahlen (sowie andere Datentypen) verwendet werden. Ein schnelles Briefing:

| Benutzerin oder Benutzer | Beschreibung |
| --- | --- |
| `==` | Gibt Gleichheit an. Behält den Wert „true“ bei, wenn Operanden auf beiden Seiten gleich sind. |
| `!=` | Gibt Ungleichheit an. Behält den Wert „true“ bei, wenn Operanden auf beiden Seiten nicht gleich sind. |
| `<` | Gibt an, dass die Variable auf der linken Seite kleiner als die Variable auf der rechten Seite ist. Wird als „false“ bewertet, wenn die Variablen gleich sind. |
| `>` | Gibt an, dass die Variable auf der linken Seite größer als die Variable auf der rechten Seite ist. Wird als „false“ bewertet, wenn die Variablen gleich sind. |
| `<=` | So wie `<`, außer wenn die Variablen gleich sind, dann wird sie als „true“ ausgewertet. |
| `>=` | So wie `>`, außer wenn die Variablen gleich sind, dann wird sie als „true“ ausgewertet. |
| `&&` | Fügt die Ausdrücke links und rechts daneben logisch mit „AND“ zusammen – nur „true“, wenn beide Seiten „true“ sind (andernfalls „false“). |
| `\|\|` | Fügt die Ausdrücke links und rechts daneben logisch mit „OR“ zusammen – nur „true“, wenn beide Seiten „true“ sind (andernfalls „false“). |
| `//` | Prüft, ob die Quelle alle Elemente aus dem booleschen Zielwert enthält (Array-Quelle, Array-Ziel).<br>`//` Extrahiert Teilzeichenfolge aus dem Ziel (entspricht regexp) und dekodiert sie `Array/*String*/ decode(String encoding, String regexp, String target)`.<br>Die Funktion unterstützt auch die Verwendung konstanter Zeichenfolgenwerte, Gruppierung (`condition1 \|\| condition2) && condition3`) und regulärer Ausdrücke (`/[^a-z]$/.test(landing.referring.url)`). |

## Schulungsvideo {#training-video}

+++ Profilskripte

Dieses Video enthält Informationen zur Verwendung und Erstellung von Profilskripten:

* Erläuterung von Profilskripten
* Erläuterung der Unterschiede zwischen Profilskripten und Profilparametern
* Erstellen eines einfachen Profilskripts
* Verwenden des Menüs „Verfügbare Token“ für den Zugriff auf verfügbare Optionen
* Aktivieren und Deaktivieren von Profilskripten

>[!VIDEO](https://video.tv.adobe.com/v/3507914?captions=ger)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-profile-parameters.md}}
