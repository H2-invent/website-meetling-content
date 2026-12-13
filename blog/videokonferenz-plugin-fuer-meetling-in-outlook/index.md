---
title: "Meetling für Outlook: Einfache Videokonferenzen direkt im Kalender"
description: "Das Outlook-Plugin ergänzt das Meetling-Dashboard um die direkte Kalenderplanung. Der Ersteller bleibt Moderator, weitere Gäste nehmen ohne Moderationsrechte teil."
date: 2026-12-13
tags: ["Outlook", "Videokonferenzen", "Kalenderintegration", "KI-Generiert"]
related:
  - "/tutorials/videokonferenz-erstellen"
  - "/funktionen/teilnehmer-management"
  - "/funktionen/teamwork-tools"
image: ./header.png
imageAlt: "Skizze eines Schreibtischs mit Outlook-Kalender, eingefügtem Menüband mit der Schaltfläche Neues Meetling und einer Meetling-Einladung auf einem Monitor sowie drei Videoteilnehmenden auf einem Laptop."
author: "Emanuel Holzmann"
---

## Meetling direkt aus Outlook einladen

Für eine Projektabstimmung brauchen Sie einen Termin, die eingeladenen Personen und einen Videolink. Mit dem Meetling Outlook-Plugin bereiten Sie diese Besprechung direkt in Outlook Classic unter Windows vor. Das Plugin ergänzt das Meetling-Dashboard um einen weiteren Weg, Videokonferenzen zu organisieren.

Die Planung im Dashboard bietet Ihnen viele Möglichkeiten, eine Konferenz auf Ihre Anforderungen abzustimmen. Für eine einfache Besprechung werden diese zusätzlichen Einstellungen häufig nicht gebraucht. Hier können Sie jetzt direkt aus Outlook einladen: Termin erstellen, Meetling-Link hinzufügen und die Einladung verschicken.

Wer Videokonferenzen mit Zoom, Microsoft Teams oder Google Meet aus Outlook plant, kennt diesen Ablauf bereits. Diese direkte Kalenderplanung bieten wir mit dem Plugin nun auch für Meetling an.

## Vom Outlook-Termin zur Einladung mit Meetling-Link

Nach der Einrichtung und Anmeldung öffnen Sie den Outlook-Kalender und klicken im Reiter „Start“ auf „Neues Meetling“. Stehen in Ihrer Organisation mehrere Konferenzserver zur Verfügung, wählen Sie den gewünschten Server aus. Meetling erzeugt den Teilnahmelink und einen zusätzlichen Bearbeitungslink für Moderatoren. Das Plugin fügt beide in den Einladungsentwurf ein.

![Menüband des Outlook-Kalenders mit ausgewähltem Reiter Start und der Schaltfläche Neues Meetling.](./outlook-plugin.png)

Danach ergänzen Sie Betreff, Uhrzeit, Empfänger und Ihre Nachricht und versenden die Einladung aus Outlook. Auch ein bestehender Termin lässt sich um einen Meetling-Link erweitern. Tagesordnung und übrige Angaben bleiben dabei erhalten. Die Einrichtung beschreibt die [Projektseite des Outlook-Plugins](https://github.com/H2-invent/outlook_plugin_meetling/blob/main/README.md).

Datum, Uhrzeit und Teilnehmer pflegen Sie weiterhin vollständig in Outlook. Verschiebt sich die Besprechung, ändern Sie den Kalendereintrag und senden die Aktualisierung wie gewohnt an die eingeladenen Personen. Ein zusätzlicher Kalendereintrag in Meetling ist dafür nicht nötig.

Ist auf Ihrer Meetling-Plattform die Telefoneinwahl eingerichtet und werden die Einwahldaten bereitgestellt, übernimmt das Plugin außerdem Telefonnummern und Einwahl-PIN. Die verfügbaren Zugänge stehen damit zusammen in der Einladung.

## Der Ersteller bleibt Moderator

Auch bei einer über das Plugin angelegten Videokonferenz sind die Rollen klar verteilt: **Wer die Konferenz erstellt, ist Moderator und behält die Moderationsrechte.** Die weiteren eingeladenen Personen nehmen als reguläre Teilnehmer ohne Moderationsrechte teil.

Die [Outlook-Anbindung](https://github.com/H2-invent/jitsi-admin/blob/0e9244c28ff85edb3151fa6fcb39fb8a45f92a5c/src/Controller/OutlookPluginController.php) ordnet die Konferenz dem Meetling-Konto zu, mit dem sich der Ersteller im Plugin angemeldet hat. Ein Gast erhält durch den Teilnahmelink keine Moderationsrechte.

Zusätzlich enthält die Einladung den Bearbeitungslink für Moderatoren. Er führt zur Bearbeitungsansicht der Videokonferenz in Meetling. Die Kalenderangaben verwalten Sie weiterhin in Outlook.

## Für zusätzliche Sicherheitsfunktionen planen Sie im Dashboard

Wenn Sie den vollen Umfang der Sicherheits- und Verwaltungsfunktionen nutzen möchten, planen Sie Ihre Konferenz über das Meetling-Dashboard. Dort können Sie etwa Zutrittskontrollen, die Lobby und individuelle Teilnehmerberechtigungen gezielt einrichten. In der Lobby warten Gäste vor dem Beitritt, bis eine berechtigte Person sie in die Konferenz lässt.

Das ist zum Beispiel sinnvoll, wenn Sie für eine Besprechung vorab festlegen möchten, wer Zutritt erhält und welche Rechte die einzelnen Personen haben. Die [Anleitung zum Erstellen einer Videokonferenz](https://meetling.de/tutorials/videokonferenz-erstellen) erläutert die Planung im Dashboard. Weitere Möglichkeiten zeigt die Übersicht zum [Teilnehmer- und Rechtemanagement](https://meetling.de/funktionen/teilnehmer-management).

Für die alltägliche Abstimmung bietet das Outlook-Plugin die direkte Einladung aus dem Kalender. Für Besprechungen mit zusätzlichen Sicherheitsvorgaben steht Ihnen das Dashboard mit seinen ausführlichen Einstellungen zur Verfügung. Sie wählen den passenden Weg für den jeweiligen Termin.

## Die IT kann das Plugin zentral bereitstellen

In Unternehmen und Verwaltungen kann die IT das Plugin über Windows-Gruppenrichtlinien den vorgesehenen Benutzern zuweisen und die Adresse der Meetling-Installation zentral vorgeben. Beschäftigte melden sich anschließend mit ihrem persönlichen Zugang an.

Das [Wiki zum Outlook-Plugin](https://github.com/H2-invent/outlook_plugin_meetling/wiki/Gruppenrichtlinien-Rollout) beschreibt diese Bereitstellung ebenso wie die Servervorgabe und den Umgang mit Updates. Für den Einstieg bietet sich eine kleine Gruppe an, die den Ablauf von der Anmeldung bis zur verschickten Einladung ausprobiert. Anschließend kann die IT das Plugin weiteren Beschäftigten bereitstellen.

Wenn Sie Meetling in Ihre Outlook-Umgebung einbinden möchten, unterstützen wir Sie bei der Einrichtung. Schreiben Sie uns an [info@h2-invent.com](mailto:info@h2-invent.com).

## Häufige Fragen zum Meetling Outlook-Plugin

### Wie kann ich in Outlook eine Videokonferenz mit Meetling anlegen?

Nach Einrichtung und Anmeldung wählen Sie im Kalender von Outlook Classic unter Windows im Reiter „Start“ die Aktion „Neues Meetling“. Das Plugin fügt den Teilnahmelink und den Bearbeitungslink für Moderatoren in den Einladungsentwurf ein. Sie ergänzen die Termindaten und verschicken die Einladung aus Outlook.

### Ersetzt das Outlook-Plugin das Meetling-Dashboard?

Das Plugin ergänzt die Planung im Meetling-Dashboard. Es bietet einen direkten Weg für einfache Videokonferenzen aus dem Outlook-Kalender. Das Dashboard nutzen Sie für die ausführliche Konferenzplanung mit zusätzlichen Sicherheits- und Verwaltungsfunktionen.

### Wer hat bei einer über das Plugin erstellten Konferenz Moderationsrechte?

Der Ersteller der Konferenz ist Moderator und behält die Moderationsrechte. Die weiteren eingeladenen Personen nehmen als reguläre Teilnehmer ohne Moderationsrechte teil. Der Teilnahmelink verleiht Gästen keine Moderationsrechte.

### Wann sollte ich eine Videokonferenz über das Dashboard planen?

Nutzen Sie das Meetling-Dashboard, wenn Sie zusätzliche Sicherheitsfunktionen wie Zutrittskontrollen, Lobby oder individuelle Teilnehmerberechtigungen einrichten möchten. Dort stehen Ihnen die ausführlichen Einstellungen für die Konferenzplanung zur Verfügung.

### Kann ich bestehende Outlook-Termine ergänzen und später bearbeiten?

Ja. Über „Neues Meetling“ können Sie einen eigenen Outlook-Termin um die Videolinks ergänzen. Datum, Uhrzeit, Teilnehmer und Einladungstext bearbeiten Sie anschließend weiterhin in Outlook und versenden Änderungen wie gewohnt.

### Wofür ist der Bearbeitungslink für Moderatoren gedacht?

Der zusätzliche Link führt zur Bearbeitungsansicht der Videokonferenz in Meetling und ist für Moderatoren vorgesehen. Für die Teilnahme am Gespräch verwenden die eingeladenen Personen den Teilnahmelink.

### Können eingeladene Personen auch per Telefon teilnehmen?

Ja, wenn die Telefoneinwahl auf der angebundenen Meetling-Plattform eingerichtet ist und die Einwahldaten bereitgestellt werden. Das Outlook-Plugin übernimmt dann Telefonnummern und Einwahl-PIN in die Einladung.

### Kann die IT das Meetling Outlook-Plugin zentral verteilen?

Ja. Die IT kann das Plugin über Windows-Gruppenrichtlinien den vorgesehenen Benutzern zuweisen und die Adresse der Meetling-Installation zentral vorgeben. Die persönliche Anmeldung erfolgt anschließend durch die jeweilige Person. Das Vorgehen steht im [Wiki zur zentralen Bereitstellung](https://github.com/H2-invent/outlook_plugin_meetling/wiki/Gruppenrichtlinien-Rollout).
