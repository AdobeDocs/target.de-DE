---
keywords: QS;Vorschau;Bookmarklet;Vorschaulinks
description: Erfahren Sie, wie Sie mit der Adobe-[!DNL Target]-QA-Lesezeichenliste erzwingen können, dass [!DNL Target] Sie aus dem QA-Modus freigibt.
title: Wie verwende ich die Lesezeichenliste für Aktivitäts-QA?
feature: Activities
role: User, Developer
level: Intermediate
exl-id: dbfe59eb-6853-4909-abf1-e5630e979a98
TQID: 'https://experienceleague.adobe.com/kOQcdF2WgiAGkOS3rrLWfDSFTvRJX8jb-IeaahWnM0c'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 6efa6b7a-8062-5c41-aef4-b4853cc306ae
    internal-label: Activities
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '356'
ht-degree: 6%
---
# Lesezeichenliste für Aktivitäts-QA {#activity-qa-bookmarklet}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie mit der Lesezeichenliste für die [!DNL Target]-Qualitätssicherung den Modus für die **[!UICONTROL Aktivitäts-QA]** beenden und Ihre Site wie einen typischen Besucher anzeigen können.

>[!ENDSHADEBOX]

Nachdem Sie eine Website im [QA-Modus](/help/main/c-activities/c-activity-qa/activity-qa.md) durchsucht haben, bleibt der QA-Modus seitenübergreifend erhalten, bis Ihre [!DNL Target]-Sitzung abläuft. Eine Lesezeichenliste ist ein Browser-Lesezeichen, das JavaScript ausführt. Die Lesezeichenliste für die [!DNL Target]-QS erzwingt, dass [!DNL Target] Sie aus dem QS-Modus freigibt, sodass Sie nicht warten müssen, bis die Sitzung abläuft. Verwenden Sie die Version, die der auf Ihrer Site bereitgestellten at.js-Version entspricht.

>[!NOTE]
>
>Der Prozess zum Erstellen eines Bookmarklets variiert je nach Browsertyp und -version. Ziehen Sie die Hilfe Ihres Browsers in Anspruch oder suchen Sie im Internet nach bestimmten Richtungen.

## Lesezeichen für Aktivitäts-QA für at.js 1.*x*

Um die Lesezeichenliste für die [!DNL Target]-Qualitätssicherung zu verwenden, erstellen Sie eine Lesezeichenliste mit dem folgenden JavaScript-Code und fügen Sie sie der Lesezeichen-Symbolleiste Ihres Browsers hinzu:

```javascript
javascript:(
    function () {
        if (window.location.href.indexOf('?') != -1) {
            var parts = window.location.href.split('at_preview_token',2);
            if (parts.length > 1) {
                window.location.href = parts[0].concat('at_preview_token=');
            } else {
                window.location.href = window.location.href.concat("&at_preview_token=")
            }
        } else {
            window.location.href = window.location.href.concat("?at_preview_token=")
        }
    }
)();
```

Sie können den QA-Modus auch manuell deaktivieren, indem Sie eine Seite Ihrer Site laden, deren Parameter `at_preview_token` auf einen leeren Wert gesetzt ist. Beispiel:

`https://www.mysite.com/?at_preview_token=`

## Lesezeichen für Aktivitäts-QA für at.js 2.*x*

Im Gegensatz zu at.js 1.*x* unterstützt at.js 2.*x* keine Drittanbieter-Cookies. Der QA-Modus wird nur für die Erstanbieter-Domain mithilfe eines von at.js gesetzten Erstanbieter-Cookies beibehalten. Daher wird die QA-Modus-Sitzung nur auf Client-Seite verwaltet und es werden keine QA-Modus-Cookies an [!DNL Target] gesendet.

Um die Lesezeichenliste für die [!DNL Target]-Qualitätssicherung zu verwenden, erstellen Sie eine Lesezeichenliste mit dem folgenden JavaScript-Code und fügen Sie sie der Lesezeichen-Symbolleiste Ihres Browsers hinzu:

```javascript
javascript:(
    function () {
        var AT_QA_MODE = 'at_qa_mode=';
        var isSet = document.cookie.split(';').some(function (cookie) {
            return cookie.trim().startsWith(AT_QA_MODE);
        });
        if (isSet) {            
            document.cookie = AT_QA_MODE + ';domain='+window.location.hostname+";Path=/; Max-Age=-0;";
            var token = window.location.href.indexOf("?at_preview_token")<0? "&at_preview_token" : "?at_preview_token";
            var url = window.location.href.split(token,2)[0];
            window.open(url, '_self', 'noreferrer');
        }
    })(); 
```

## Lesezeichenliste für Aktivitäts-QA verwenden

Nachdem Sie die Lesezeichenliste, die Ihrer at.js-Version entspricht, zu Ihrem Browser hinzugefügt haben, verwenden Sie sie, wenn Sie den QA-Modus verlassen möchten:

1. Öffnen Sie eine beliebige Seite Ihrer Site, während Sie sich im QA-Modus befinden.
1. Klicken Sie in der Symbolleiste „Lesezeichen“ Ihres Browsers auf die Lesezeichenliste.
1. Laden Sie eine Seite Ihrer Site. [!DNL Target] gibt die Sitzung aus dem QA-Modus frei, und die Site wird so angezeigt wie für einen typischen Besucher.

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-c-activity-qa-activity-qa-bookmark.md}}
