---
keywords: Umsatzsteigerung;Umsatz;Schätzung der Umsatzsteigerung;Steigerung berechnen;geschätzter Wert
description: Schätzen Sie den Anstieg, der erzielt werden könnte, wenn jeder Besucher das erfolgreichste Erlebnis sieht und die Trends so weitergehen wie während des Tests.
title: Geschätzte Umsatzsteigerung
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: a3c5e20e-f5d5-4b6f-b169-59d5916584ab
TQID: 'https://experienceleague.adobe.com/eWWLgz5vRvlFKz5k52nASWHGRx4uzbxbPqcWD8sSzBE'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '510'
ht-degree: 11%
---
# Geschätzte Umsatzsteigerung {#estimating-lift}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie [!DNL Target] die Umsatzsteigerung schätzt, wenn alle Besucher das erfolgreichste Erlebnis sehen, und wann die Schätzung nicht angezeigt wird.

>[!ENDSHADEBOX]

>[!NOTE]
>
>Die geschätzte Steigerung ist derzeit nicht für **[!UICONTROL Erlebnis-Targeting]**(XT)-Aktivitäten verfügbar.

[!DNL Adobe Target] kann schätzen, welche Umsatzsteigerung erzielt würde, wenn alle Besucher das erfolgreichste Erlebnis sehen und die Trends so weiterlaufen wie beim Test. Die Schätzung basiert auf der Steigerung, die durch das erfolgreichste Erlebnis erzielt wird, sowie auf der Gesamtzahl der Besucher während der gesamten Lebensdauer der Aktivität.

>[!IMPORTANT]
>
>Die geschätzte Steigerung stellt nur eine Schätzung dar. Die Genauigkeit hängt von verschiedenen Faktoren ab, einschließlich prognostizierter Zahlen, wenn sich aktuelle Trends fortsetzen. Die Werte basieren auf der bisherigen Leistung und sollten nicht als finanzielle Orientierungshilfe verwendet werden. Zukünftige Ergebnisse können abweichend ausfallen.

Die Funktion zur Schätzung der Steigerung ist standardmäßig deaktiviert. Nur [!DNL Experience Cloud] Admin-Benutzer können sie in den Kontovoreinstellungen aktivieren oder deaktivieren. Weitere Informationen finden Sie unter [Konfigurieren von Berichten](/help/main/administrating-target/reporting.md). Wenn die Funktion deaktiviert ist, werden die entsprechenden Felder nicht in der Benutzeroberfläche angezeigt. Die Deaktivierung führt nicht zu einem Datenverlust, auch nicht bei den für die Schätzungen verwendeten Daten, da diese Daten unabhängig davon erfasst werden, ob die Funktion aktiviert ist oder nicht.

## Berechnen der Schätzung

Die geschätzte Steigerung des Umsatzes basiert auf dem Umsatz pro Besuch (RPV) der **[!UICONTROL Primären Zielmetrik]**. Dabei wird die folgende Formel verwendet:

`(<winning experience RPV> - <control experience RPV>) * <total number of visitors in the activity>`

Das Ergebnis wird verkürzt und auf maximal eine Dezimalstelle gerundet, wenn die verkürzte Form nur eine Ziffer vor der Dezimalstelle hat. Beispiel: $1.6M, $60K, $900, $8.5K, $205K.

Sehen Sie sich folgende Beispiele an:

* Das erfolgreichste Erlebnis weist eine Steigerung von 0,59 USD auf und das Kontrollerlebnis eine Steigerung von 0,15 USD auf, was einer Differenz von 0,44 USD pro Besucher entspricht. Bei 75.000 Besuchern beträgt der Umsatzanstieg 33.000 US-Dollar, wenn alle Besucher das erfolgreichste Erlebnis sehen und die aktuellen Trends anhalten.
* Das erfolgreichste Erlebnis zeigt eine Steigerung von 0,17 USD im Vergleich zum Kontrollerlebnis, und der Test hatte 192.000 Besucher. Die erwartete Umsatzsteigerung liegt bei 32.640 US-Dollar, wenn der aktuelle Trend anhält.

Der geschätzte Umsatz, wenn 100 % der Besucher das erfolgreichste Erlebnis sehen, wird oben in den [!DNL Target] Berichten angezeigt.

## Geschätzter Wert eines Ziels

Beim Einrichten der Ziele einer Aktivität liefert das Feld **[!UICONTROL Geschätzter Wert]** einen monetären Wert für das Ziel. Dieser Wert ermöglicht es [!DNL Target], die geschätzte Steigerung des Umsatzes zu berechnen. Das Feld ist optional, aber der inkrementelle Umsatz einer anderen Metrik kann ohne dieses Feld nicht berechnet werden. Der Datentyp ist „Währung“, und das Feld wird progressiv angezeigt, nachdem der Benutzer die Aktion angegeben hat, die zum Erreichen des Ziels durchgeführt wurde.

Die geschätzte Steigerung im Feld „Umsatz“ zeigt &quot;—&quot; unter folgenden Umständen:

* Es gab nicht genug Besucher, um eine vernünftige Schätzung zu berechnen.
* Für die Metrik wurde auf der Seite zur Einrichtung der Metrik kein geschätzter Wert angegeben.
* Das beste Erlebnis ist die Kontrolle.

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-r-target-account-preferences-estimating-lift-in-revenue.md}}
