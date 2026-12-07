---
keywords: Profilskript;Profilskriptattribute;sich gegenseitig ausschließende Aktivitäten
description: Erfahren Sie, wie Sie mit Profilattributen Tests in Adobe [!DNL Target] einrichten können, bei denen mehrere Aktivitäten verglichen werden, aber nicht dieselben Besucher an jeder Aktivität teilnehmen können.
title: Kann ich Profilskripte verwenden, um sich gegenseitig ausschließende Aktivitäten zu testen?
feature: Audiences
role: User, Developer
level: Intermediate, Experienced
exl-id: b0b23887-3339-411e-9f5c-64f9d1ba778c
TQID: https://experienceleague.adobe.com/9BA1U7UXUyrBWjUohZpXj-v-O-DepEISMFgkaDnVuPU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '750'
ht-degree: 22%
---
# Verwenden von Profilskripten zum Testen sich gegenseitig ausschließender Aktivitäten {#mutually-exclusive-activities}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie in [!DNL Adobe Target] Profilattribute verwenden, um Tests einzurichten, die zwei oder mehr Aktivitäten vergleichen, ohne denselben Besuchern die Teilnahme an jeder Aktivität zu ermöglichen.

>[!ENDSHADEBOX]

Hierdurch wird verhindert, dass ein Besucher einer Aktivität die Testergebnisse der anderen Aktivitäten beeinflusst. Wenn ein Besucher an mehreren Aktivitäten teilnimmt, kann es schwierig sein festzustellen, ob eine positive oder negative Steigerung aus dem Erlebnis des Besuchers mit einer Aktivität resultierte oder ob Interaktionen zwischen mehreren Aktivitäten die Ergebnisse einer oder mehrerer Aktivitäten beeinflussten.

So können beispielsweise zwei Bereiche eines E-Commerce-Systems getestet werden: So wird die Schaltfläche „Zum Warenkorb hinzufügen“ rot statt blau und ein neuer Checkout-Prozess, der die Anzahl der Schritte von fünf auf zwei reduziert. Wenn beide Aktivitäten dasselbe Erfolgsereignis aufweisen (ein abgeschlossener Kauf), kann es schwierig sein festzustellen, ob die rote Schaltfläche die Konversionen verbessert oder ob dieselben Konversionen aufgrund des verbesserten Checkout-Prozesses ebenfalls erhöht wurden. Durch die Trennung der Tests in sich gegenseitig ausschließende Aktivitäten kann jede Änderung unabhängig getestet werden.

## Bevor Sie beginnen {#before-you-begin}

Beachten Sie bei der Verwendung dieser Profilskripte die folgenden Informationen:

* Das Profilskript muss vor dem Start der Aktivität ausgeführt werden und für die Dauer der Aktivität unverändert bleiben.
* Durch diese Technik wird der Traffic in der Aktivität reduziert, wodurch die Aktivität möglicherweise länger ausgeführt werden muss. Berücksichtigen Sie diese Tatsache bei der Schätzung der Dauer der Aktivität.

## Einrichten von zwei Aktivitäten {#two-activities}

Richten Sie zwei Aktivitäten ein, die jeweils eine andere Besuchergruppe sehen, sodass kein Besucher an beiden Aktivitäten teilnimmt.

1. Um Besucher in Gruppen zu sortieren, die jeweils eine andere Aktivität sehen, erstellen Sie ein Profilattribut. Mit einem Profilattribut lassen sich Besucher auf mehrere Gruppen verteilen. Zur Einrichtung des Profilattributs „twogroups“ erstellen Sie folgendes Skript:

   ```javascript
   if (!user.get('twogroups')) { 
       var ran_number = Math.floor(Math.random() * 100); 
       if (ran_number <= 49) { 
           return 'GroupA'; 
       } else { 
           return 'GroupB'; 
       } 
   }
   ```

   Die folgenden Zeilen des Skripts bestimmen die Gruppe des Besuchers:

   | Zeile | Funktion |
   | --- | --- |
   | `if (!user.get('twogroups'))` | Bestimmt, ob das Profilattribut *twoGroups* für den aktuellen Besucher festgelegt ist. Wenn das Attribut bereits festgelegt ist, ist keine weitere Aktion erforderlich. |
   | `var ran_number=Math.floor(Math.random() *100)` | Deklariert eine neue Variable namens ran_number, legt ihren Wert auf eine zufällige Dezimalzahl zwischen 0 und 1 fest, multipliziert sie dann mit 100 und rundet sie ab, um einen Bereich von 100 (0-100) zu erstellen. Dieser Bereich ist nützlich, um einen Prozentsatz der Besucherinnen und Besucher anzugeben, die die Aktivität sehen. |
   | `if (ran_number <= 49)` | Startet eine Routine, die bestimmt, zu welcher Gruppe der Besucher gehört. Wird eine Zahl zwischen 0 und 49 ausgegeben, wird der Besucher Gruppe A zugewiesen. Wenn die Zahl 50-100 ist, wird der Besucher der Gruppe B zugewiesen. Welche Aktivität der Besucher angezeigt bekommt, wird durch seine Gruppenzugehörigkeit bestimmt. |

1. Richten Sie nach der Erstellung des Profilattributs die erste Aktivität ein, um die gewünschte Population anzusprechen. Dazu muss der Benutzerprofilparameter `user.twogroups` mit dem für GroupA angegebenen Wert übereinstimmen.

   >[!NOTE]
   >
   >Wählen Sie am Seitenanfang eine Mbox aus. Dieser Code bestimmt, ob ein Besucher die Aktivität wahrnimmt. Solange zuerst beim Browser eine Mbox auftritt, kann sie zum Festlegen dieses Werts verwendet werden.

1. Richten Sie die zweite Aktivität so ein, dass der Benutzerprofilparameter `user.twogroups` mit dem für Gruppe B angegebenen Wert übereinstimmt.

## Einrichten von drei oder mehr Aktivitäten {#three-or-more}

Das Einrichten von drei oder mehr sich gegenseitig ausschließenden Aktivitäten ähnelt dem Einrichten von zwei Aktivitäten. Das Profilattribut JavaScript muss jedoch geändert werden, um eine separate Gruppe für jede Aktivität zu erstellen und zu bestimmen, wer jede Aktivität sehen kann. Die Erzeugung der Zufallszahl ist unterschiedlich, je nachdem, ob eine ungerade oder gerade Anzahl von Gruppen erstellt wird.

Zum Erstellen von vier Gruppen verwenden Sie z. B. folgendes JavaScript:

```javascript
if (!user.get('fourgroups')) { 
    var ran_number = Math.floor(Math.random() * 100); 
    if (ran_number <= 24) { 
        return 'GroupA'; 
    } else if (ran_number <= 49) { 
        return 'GroupB'; 
    } else if (ran_number <= 74) { 
        return 'GroupC'; 
    } else { 
        return 'GroupD'; 
    } 
}
```

In diesen Beispiel wird die Zufallszahl, nach der ein Besucher einer Gruppe zugewiesen wird, nach dem gleichen Prinzip berechnet wie bei zwei Gruppen: Es wird eine Zufallszahl erzeugt, die dann auf eine Ganzzahl abgerundet wird.

### Verwenden einer ungeraden Anzahl von Gruppen {#odd-groups}

Wenn eine ungerade Anzahl von Gruppen oder eine Zahl erstellt wird, in die 100 nicht gleichmäßig unterteilt wird, wird die Dezimalzahl nicht auf eine Ganzzahl abgerundet. Wenn die Dezimalzahl nicht gerundet wird, können Bereiche angegeben werden, die keine Ganzzahlen sind. Ändern Sie dazu die folgende Zeile:

| | Zeile |
| --- | --- |
| Ersetzen | `var ran_number=Math.floor(Math.random()*100);` |
| Mit | `var ran_number=Math.random()*100;` |

Zur Aufteilung der Besucher in drei gleiche Gruppen verwenden Sie beispielsweise folgenden Code:

```javascript
if (!user.get('threegroups')) { 
    var ran_number = Math.random() * 100; 
    if (ran_number <= 32.33) { 
        return 'GroupA'; 
    } else if (ran_number <= 65.66) { 
        return 'GroupB'; 
    } else { 
        return 'GroupC'; 
    } 
}
```

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-use-profile-scripts-to-test-mutually-exclusive-activities.md}}
