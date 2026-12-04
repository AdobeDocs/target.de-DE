---
keywords: Erlebnisvorschau;Erlebnis-URLs;URLs generieren;Erlebnis-URLs anzeigen
description: Erfahren Sie, wie Sie mit Erlebnisvorschau-URLs für Adobe [!DNL Target] Automated Personalization-Aktivitäten Erlebnisinhalte direkt auf Ihrer Site anzeigen können, bevor die Aktivität live ist.
title: Wie kann ich Erlebnisvorschau-URLs in Automated Personalization-Aktivitäten verwenden?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="Hier finden Sie Informationen zum Lieferumfang von Target Premium."
feature: Automated Personalization
role: User
level: Intermediate
exl-id: 9f329b8a-5f86-4cae-a3be-eed24fa0a9cd
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '774'
ht-degree: 39%
---
# Vorschau von Automated Personalization-Aktivitäten mit Erlebnisvorschau-URLs {#experience-preview}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Erlebnisvorschau-URLs für **[!UICONTROL Automated Personalization]**-Aktivitäten generieren, um die Erlebnisse auf Ihrer Site anzuzeigen, bevor die Aktivität live ist.

>[!ENDSHADEBOX]

Für [!DNL Target] **[!UICONTROL Automated Personalization]**-Aktivitäten können Erlebnisvorschau-URLs generiert werden, um Erlebnisinhalte direkt auf Ihrer Site zu sehen, bevor die Aktivität zu Vorschau- und QA-Zwecken live ist. Erlebnisvorschau-URLs umgehen die Zielgruppenbestimmung, um die Anzeige eines bestimmten Erlebnisses zu erzwingen.

>[!NOTE]
>
>Sie können Erlebnisvorschau-URLs für andere Typen von [!DNL Target] Aktivitäten erstellen. Der Prozess ist jedoch etwas anders. Weitere Informationen finden Sie unter [Aktivitäts-QA](/help/main/c-activities/c-activity-qa/activity-qa.md#section_1C59BAA247B247BDB125D1BE8EAD4547).

Verwenden Sie URLs für die Erlebnisvorschau, um Erlebnisse für Team-Mitglieder freizugeben und um Erlebnisse in der Qualitätssicherung Browser- und umgebungsübergreifend zu prüfen, ohne eine separate QS-Aktivität zu erstellen. Diese Funktion ist besonders nützlich, wenn eine Site komplex ist oder Ihre Sicherheitsrichtlinien das Anzeigen der Site in einem Simulator nicht zulassen.

1. Erstellen Sie eine [automatisierte Personalisierungsaktivität](/help/main/c-activities/t-automated-personalization/create-ap-activity.md#create-ap-activity) oder klicken Sie auf die Aktivität, um sie zu öffnen.

   Diese Aktivität muss nicht live sein, um eine Vorschau eines Erlebnisses anzeigen zu können.

1. Klicken Sie auf der Seite Aktivitätsübersicht auf die drei vertikalen Punkte und dann auf **[!UICONTROL Erlebnis-URLs anzeigen]**.

1. Überprüfen bzw. geben Sie Ihre URLs an.

   * Wenn Sie **[!UICONTROL Visual Experience Composer]** (VEC) verwenden, wird die für die Aktivität angegebene Standard-URL automatisch eingegeben und für jedes Erlebnis in Ihrer Aktivität wird ein Link generiert. Sie können diese URL nach Wunsch ändern oder weitere hinzufügen.
   * Wenn Sie den **[!UICONTROL formularbasierten Experience Composer]** verwenden, wird automatisch keine Standard-URL eingegeben. Wenn Sie noch keine Erlebnisvorschau-URLs erstellt haben, klicken Sie auf **Neue URL hinzufügen**. Sie müssen alle URLs, für die Sie eine Vorschau anzeigen möchten, sowie einen Namen für jede URL angeben.

   Sie können mehrere URLs angeben, was besonders bei mehrseitigen Tests oder Vorlagentests nützlich ist, wenn Sie eine Vorschau der Aktivität auf mehr als einer Seite anzeigen möchten.

   In einem modalen Fenster werden Links zu Ihren Erlebnissen auf Ihrer Site angezeigt, um eine „echte Vorschau“ der Erlebnisse außerhalb des [!DNL Target] VEC zu erhalten. Sie müssen die Links in der Nachricht freigeben, um die Vorschau freigeben zu können. Das Klicken auf einen Link und das anschließende Kopieren der resultierenden URL von der Seite funktioniert nicht, da die URL einen Parameter enthält, der die Seite nur dann korrekt anzeigt, wenn Sie über den Link in der Nachricht auf die Seite zugreifen. Kopieren Sie stattdessen den Text im modalen Fenster und senden Sie den ganzen Text per E-Mail an Ihr Team.

1. Klicken Sie auf **[!UICONTROL Alle generieren]** und anschließend auf jedes Erlebnis, um eine Vorschau anzuzeigen.

   Wenn Sie dann Änderungen am Erlebnis vornehmen, stellen Sie sicher, dass Sie neue Vorschau-Links für Ihr Team generieren, indem Sie zum modalen Fenster zurückkehren und auf **Links erneuern** klicken, um neue Links zu erhalten.

   >[!NOTE]
   >
   >Vorschau-Links werden in neuen Registerkarten geöffnet und erfordern, dass der Popup-Blocker in Ihrem Browser deaktiviert ist.

1. Klicken Sie auf den jeweiligen Erlebnisnamen, um eine Vorschau der Aktivität anzuzeigen.

   Die Seite mit der Aktivität wird geöffnet.

1. Klicken Sie auf **[!UICONTROL Fertig]**, um zur Aktivitätszusammenfassung zurückzukehren.

## Zu beachten {#example_9F2B333BC63143FF99AE331F57E8BA4C}

**Erlebnisvorschau-URLs werden generiert**

* Die Erlebnisvorschau-URL ist von der Traffic-Aufteilung zwischen Erlebnissen nicht betroffen.
* Die Ausrichtung auf die Zielgruppe wirkt sich nicht auf die Vorschau aus.
* Sie können höchstens 300 Erlebnis-URLs pro Aktivität automatisch generieren. Darüber hinaus müssen Sie die URLs manuell generieren.
* Je nach Anzahl der Erlebnisse kann die Generierung von URLs bis zu fünf Minuten dauern. Das Dialogfeld nicht schließen, da sonst die generierten URLs verloren gehen.
* Die generierten Vorschaulinks sind zwei Monate lang gültig. Danach müssen Sie Ihre Vorschau-URLs neu generieren.
* Sie müssen bei jeder Änderung eines Erlebnisses neu generieren.

**Erlebnisvorschau-URLs werden freigegeben**

* Sie können ein Erlebnis auch dann zur Vorschau anzeigen, wenn Sie nicht zur Targeting-Zielgruppe gehören.
* Sie können Erlebnisvorschau-URLs für Kollegen freigeben, die keinen Zugriff auf [!DNL Adobe Target] haben.

**Erlebnisse mit Erlebnisvorschau-URLs anzeigen**

* Die Vorschau funktioniert für jede gespeicherte Aktivität, solange die Seite nicht geändert wurde.
* Die Erlebnisvorschau-URL ist unabhängig davon verfügbar, ob die Aktivität aktiv oder inaktiv ist.
* Ein Erlebnis mit dem Status **[!UICONTROL Entwurf]** kann nicht in der Vorschau angezeigt werden.
* Die Anzeige von Erlebnisvorschau-URLs hat keinen Einfluss auf das Reporting.

**Fehlerbehebung bei Erlebnisvorschau-URLs**

* Wenn Sie die Vorschau nicht auf der neuen Registerkarte anzeigen können (aufgrund des Browser-Caches), aktualisieren Sie die Seite zwei- oder dreimal oder kopieren Sie den Link und öffnen Sie ihn in einem neuen Browser, einer neuen Sitzung oder in einem privaten Surfmodus.

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-automated-personalization-experience-preview.md}}
