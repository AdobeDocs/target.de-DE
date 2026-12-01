---
keywords: Umsatzsteigerung;Umsatz;Schätzung der Umsatzsteigerung;Steigerung berechnen;geschätzter Wert
description: Schätzen Sie die Steigerung, die Sie erreichen können, wenn jeder Besucher das erfolgreichste Erlebnis sieht und die Trends so weitergehen wie während des Tests.
title: Was schätze ich die Umsatzsteigerung?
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
source-git-commit: 3c19f1871b617d86c6ba2ce7842db3aa6e03edab
workflow-type: tm+mt
source-wordcount: '536'
ht-degree: 84%
---
# Geschätzte Umsatzsteigerung

Schätzen Sie mit [!DNL Adobe Target] die Umsatzsteigerung, die Sie erzielen würden, wenn alle Benutzer das erfolgreichste Erlebnis sehen.

>[!NOTE]
>
>Die geschätzte Steigerung ist derzeit nicht für [!UICONTROL Erlebnis-Targeting]&#x200B;(XT)-Aktivitäten verfügbar.

Die Funktion zur Schätzung der Steigerung ist standardmäßig deaktiviert. Sie kann über die Kontovoreinstellungen aktiviert werden. Experience Cloud-Administratoren können diese Funktion aktivieren bzw. deaktivieren. Wenn die Schätzung der Steigerung deaktiviert ist, werden die entsprechenden Felder nicht auf der Benutzeroberfläche angezeigt. Durch die Deaktivierung der Funktion gehen keine Daten verloren, auch nicht die Daten, die für Ihre Schätzungen verwendet werden. Die Schätzungen basieren auf den erfassten Daten, unabhängig davon, ob die Funktion aktiviert ist oder nicht.

>[!IMPORTANT]
>
>Die geschätzte Steigerung stellt nur eine Schätzung dar. Die Genauigkeit hängt von verschiedenen Faktoren ab, einschließlich prognostizierter Zahlen, wenn sich aktuelle Trends fortsetzen. Bei diesen Werten handelt es sich um Schätzungen, die auf Leistungsdaten aus der Vergangenheit beruhen, weshalb sie nicht als finanzielle Richtlinien angesehen werden sollten. Zukünftige Ergebnisse können abweichend ausfallen.

Für diese Schätzung werden das Ausmaß der Steigerung durch das erfolgreichste Erlebnis und die Gesamtanzahl Ihrer Besucher über den Testzeitraum der Aktivität berücksichtigt. Sie zeigt die Steigerung an, die möglicherweise erzielt werden könnte, wenn alle Besucher das erfolgreichste Erlebnis zu Gesicht bekämen, sofern sich die Trends fortsetzen, die während des Tests herrschten.

Die geschätzte Umsatzsteigerung wird auf Basis von „Umsatz pro Besuch (RPV)“ berechnet, was wiederum von der Metrik für das primäre Ziel abgerufen wird.

Die geschätzte Steigerung wird anhand der folgenden Formel berechnet: (&lt;erfolgreichste Erlebnis-RPV> - &lt;Kontrollerlebnis-RPV&lt;)&#42;&lt;Gesamtanzahl der Besucher in der Aktivität>

Das Ergebnis wird auf maximal eine Dezimalstelle gerundet, wenn die gekürzte Form vor der Dezimalstelle nur eine Ziffer enthält. Beispiele: 1,6 Mio. $, 60 K $, 900 $, 8,5 K $, 205 K $

Wenn Ihr erfolgreichstes Erlebnis beispielsweise eine Steigerung von 0,59 $ und die Kontrollerfahrung eine Steigerung von 0,15 $ aufweist, wird eine Steigerung von 0,44 $ pro Besucher berechnet. Wenn Sie 75.000 Besucher hatten, beträgt die die Umsatzsteigerung 33.000 $, wenn alle Besucher das erfolgreichste Erlebnis sehen und sich die aktuellen Trends fortsetzen.

Ebenso verhält es sich, wenn Ihr erfolgreichstes Erlebnis eine Steigerung von 0,17 $ gegenüber der Kontrollerfahrung zeigt und Sie während des Testzeitraums 192.000 Besucher hatten. Wenn sich die aktuellen Trends fortsetzen, können Sie mit einer Umsatzsteigerung von 32.640 $ rechnen.

Das Feld für die geschätzte Umsatzsteigerung wird unter folgenden Bedingungen als „---“ angezeigt:

* Wenn es nicht genügend Besucher gab, um eine vernünftige Schätzung abzugeben
* Wenn der geschätzte Wert der Metrik nicht auf der Setup-Seite der Metriken bereitgestellt wurde
* Wenn das leistungsstärkste Erlebnis die Kontrolle ist

Beim Festlegen eines Ziels für die Aktivität zeigt das Feld „Geschätzter Wert“ einen Wert für Ihr Ziel. Mit diesem Wert kann Target die geschätzte Umsatzsteigerung berechnen. Dieses Feld ist optional, ohne Eintrag kann jedoch kein Umsatzwachstum für eine nicht umsatzbezogene Metrik berechnet werden. Der Datentyp ist eine Währung. Dieses Feld wird progressiv angezeigt, nachdem der Benutzer die Maßnahme, die zur Erfüllung des Ziels ergriffen wurde, angibt.

Der Umsatz, der geschätzt wird, wenn 100 % der Besucher das erfolgreichste Erlebnis anzeigen, wird oben in Ihren Target-Berichten angezeigt.

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-r-target-account-preferences-estimating-lift-in-revenue.md}}
