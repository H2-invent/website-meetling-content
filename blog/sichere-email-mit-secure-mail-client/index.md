---
title: "Sicherer Open-Source-Mailclient: E-Mail unter eigener Kontrolle"
description: "H2 invent verbindet einen sicheren Open-Source-Mailclient mit eigenem Relay, geschützter Mailanzeige und verschlüsselter lokaler Ablage."
date: 2026-12-22
tags: ["E-Mail-Sicherheit", "Open Source", "Digitale Souveränität", "KI-Generiert"]
related:
  - "/blog/open-source-videokonferenz-digitale-souveraenitaet"
image: ./header.png
imageAlt: "Relay-Einstellungen mit aktivierter Weiterleitung, fiktiver Serveradresse und einem als ungültig gekennzeichneten Beispieltoken."
author: "Emanuel Holzmann"
---

## E-Mails lesen, ohne die Kontrolle über Datenwege abzugeben

Eine Nachricht öffnen, einen Anhang speichern, einen Termin übernehmen: E-Mail gehört zum Arbeitsalltag. Für die IT hängt daran mehr als ein funktionierendes Postfach. Sie muss auch festlegen können, welche Verbindungen der Mailclient aufbaut, wie er mit fremden Inhalten umgeht und wo Nachrichten auf dem Rechner liegen.

Mit unserem eigenen Open-Source-Mailclient setzen wir bei H2 invent genau dort an. Er führt E-Mails, Kalender und Kontakte zusammen und verbindet die geschützte lokale Ablage mit einem unternehmenseigenen Relay. Damit können Unternehmen die Verbindungswege des Clients zentral steuern, ohne die verschlüsselte Verbindung zum Mailserver an dieser Zwischenstation aufzubrechen.

## Mailclient und Relay gemeinsam bei H2 invent

Den [Secure Mailclient](https://github.com/h2-invent-smc/secure-mail-client) und das zugehörige [Secure Mail Relay](https://github.com/h2-invent-smc/secure-mail-relay) entwickeln wir in der GitHub-Organisation `h2-invent-smc`. Beide Repositories sind öffentlich einsehbar. So können Unternehmen sowohl die Anwendung auf dem Arbeitsplatz als auch die zentrale Weiterleitung der Verbindungen nachvollziehen.

Die Aufgaben verteilen sich auf zwei Bausteine: Der Client übernimmt die Arbeit mit Nachrichten, Terminen und Kontakten. Das Relay führt die dafür benötigten Verbindungen über eine Infrastruktur, die das Unternehmen selbst betreiben kann. Vorhandene Mail-, Kalender- und Kontaktserver bleiben die jeweiligen Zielsysteme. Das Relay ersetzt diese Dienste nicht, sondern vermittelt die Verbindungen zwischen ihnen und dem Client.

## Mail, Kalender und Kontakte im selben Fenster

Über die Bereiche „Mail“, „Kalender“ und „Kontakte“ wechseln Sie innerhalb des Clients zwischen Postfach, Terminplanung und Adressbuch. Die Kalenderansicht ergänzt das Postfach um eine Monatsübersicht. Das folgende Bild zeigt sie mit fiktiven Kalendern und Beispielterminen.

![Monatsansicht des Secure Mailclients mit farblich unterschiedenen Beispielkalendern und fiktiven Terminen im Tagesraster.](./kalender.png)

## Eigenes Mail-Relay: Verbindungen steuern, Inhalte geschützt lassen

Ein Relay ist eine Zwischenstation für Netzwerkverbindungen. Das Unternehmen kann vorgeben, welche Server und Ports darüber erreichbar sein dürfen. So lassen sich beispielsweise der eigene Mailserver sowie freigegebene Kalender- und Kontaktserver als erlaubte Ziele festlegen.

Die Verschlüsselung zum jeweiligen Zielserver beginnt im Client und endet erst dort. Das Relay reicht den Datenstrom weiter, ohne die geschützten Mailinhalte dafür zu entschlüsseln. Sichtbar bleiben technische Verbindungsdaten wie Zielserver, Zeitpunkt und übertragene Datenmenge. Unternehmen erhalten damit einen zentralen Punkt zur Steuerung der Verbindungen, ohne an dieser Stelle Mailinhalte mitlesen zu müssen. Die Funktionsweise beschreibt das [Relay-Protokoll](https://github.com/h2-invent-smc/secure-mail-relay/blob/2229d68aade50327f31e935085e6a23ad452802b/PROTOCOL.md).

Die Freigabeliste bestimmt, welche Zielserver der Client erreichen darf: Nur wenn die IT erlaubte Hostnamen ausdrücklich hinterlegt, begrenzt das Relay die Verbindungen auf diese Ziele. Ohne eine solche Liste schränkt es die Hostnamen nicht ein. Die entsprechenden Einstellungen beschreibt die [Relay-Dokumentation](https://github.com/h2-invent-smc/secure-mail-relay/blob/2229d68aade50327f31e935085e6a23ad452802b/README.md#konfiguration).

Die Relay-Einstellungen bündeln Verbindungsadresse, Zugang und den Abruf der Kontokonfiguration. Die Abbildung verwendet eine fiktive Serveradresse und einen ungültigen Beispieltoken.

![Relay-Einstellungen mit aktivierter Weiterleitung, der Beispieladresse wss://relay.example.org/v1/tunnel und einem ausdrücklich ungültigen Beispieltoken.](./header.png)

Dieser Schutz reicht vom Client bis zum jeweiligen Server. Für eine zusätzliche Verschlüsselung der Nachricht selbst unterstützt der Mailclient OpenPGP, sofern die erforderlichen Schlüssel vorhanden sind.

## Verbindliche Datenwege für Unternehmen

Der Relay-Betrieb ist zunächst eine wählbare Einstellung. Übernimmt der Client erfolgreich vom Relay bereitgestellte Konten, legt er den Relay-Zugang fest. Nach dem vorgesehenen Neustart können Nutzer seine Adresse und die Nutzung des Relays über die Client-Einstellungen nicht mehr ändern oder abschalten.

Ist das aktivierte Relay nicht erreichbar, weicht der Client nicht automatisch auf eine direkte Verbindung zum Zielserver aus. Die betroffene Verbindung scheitert. Eine Störung führt damit nicht unbemerkt an dem vorgesehenen Verbindungsweg vorbei. Dieses Verhalten setzt die [Relay-Steuerung des Clients](https://github.com/h2-invent-smc/secure-mail-client/blob/2f49c52387b90f004c308b94aac01bbb34bb7657/src-tauri/src/relay.rs) um.

Der Verbindungsstatus steht in der Fußzeile. Ein grüner Punkt und der Text „Relay verbunden“ zeigen den verbundenen Zustand an.

![Ausschnitt aus der Fußzeile mit Schloss-Symbol, grünem Statuspunkt, dem Text „Relay verbunden“ und einem Zahnrad für die Einstellungen.](./relay-status.png)

Die Weiterleitung umfasst neben Mailabruf und Versand auch clientinterne Verbindungen für Kalender, Kontakte, Online-Schlüsselsuche, ausdrücklich nachgeladene Bilder und Updates. Für verbindliche Vorgaben im Unternehmen gehören passende Geräte- und Netzwerkregeln dazu: Eine Einstellung innerhalb des Clients ersetzt keine Absicherung des Betriebssystems.

## Eine E-Mail darf keine Anwendung steuern

Eine empfangene Nachricht ist fremder Inhalt. Der Client soll sie darstellen, ohne ihr Rechte über die Anwendung einzuräumen. Deshalb zeigt er E-Mails standardmäßig als Text an. Für formatierte Nachrichten bietet er eine bereinigte HTML-Ansicht.

Diese Ansicht läuft in einem abgeschirmten Bereich, einer sogenannten Sandbox. Der Client entfernt Skripte und Formulare; der Nachrichteninhalt erhält keinen Zugriff auf die Konten oder das Dateisystem der Anwendung. Die Ansicht darf keine automatischen Netzwerkabrufe auslösen. Die technische Umsetzung lässt sich im [Quellcode der Mailanzeige](https://github.com/h2-invent-smc/secure-mail-client/blob/2f49c52387b90f004c308b94aac01bbb34bb7657/src-tauri/src/html.rs) nachvollziehen.

Externe Bilder lädt der Client erst auf ausdrücklichen Wunsch. Das bloße Öffnen einer Nachricht löst dadurch keinen Abruf solcher Bilder aus. Wer ein externes Bild bewusst nachlädt, kann dem Zielserver allerdings weiterhin ein Abrufsignal geben.

Auch Links öffnet der Client nicht unmittelbar aus dem Mailinhalt. Er zeigt das Ziel außerhalb der Nachricht an und übergibt es erst nach Bestätigung an den Systembrowser. Für dessen anschließende Verbindungen gelten die Regeln des Browsers und der Unternehmensumgebung.

![Mailansicht mit Beispielkonto, fiktiver Nachricht von Kim Muster, separater Linkliste und Hinweis auf die abgeschottete HTML-Darstellung.](./mailansicht.png)

Die Mailansicht trennt Ordner, Nachrichtenliste und Lesebereich. Im Bild enthält die geöffnete Beispielnachricht einen Anhang und einen Weblink. Der Hinweis über dem Lesebereich erläutert die abgeschottete HTML-Ansicht; die separate Linkliste zeigt die Ziele außerhalb des Nachrichtentextes. Sämtliche Kontodaten und Nachrichteninhalte im Bild sind fiktiv.

## Lokale Maildaten gehören in einen geschützten Tresor

Sicherheit endet nicht am Mailserver. Nachrichten, Kalender, Kontakte und Suchindex liegen im Client in einer verschlüsselten lokalen Datenbank. Das Master-Passwort entsperrt diesen Datentresor. Bei Inaktivität und beim Sperren des Betriebssystems sperrt sich auch der Client; dabei leert er die Inhaltsansichten und entfernt zwischengespeicherte Zugangsdaten aus der aktiven Sitzung.

Die Passwörter für Mail- und Kalenderkonten verwaltet der Client getrennt davon im Schlüsselbund des Betriebssystems. Ein geeigneter Hardware-Token bietet einen alternativen Weg zum Entsperren. Das Master-Passwort bleibt weiterhin nutzbar. Die Grundlagen zu Tresor, Sperre und Hardware-Token erläutert die [Client-Dokumentation](https://github.com/h2-invent-smc/secure-mail-client/blob/2f49c52387b90f004c308b94aac01bbb34bb7657/README.md).

## Konten über das Relay zentral bereitstellen

Über das Relay kann die IT Mailkonten sowie Kalender- und Kontaktserver bereitstellen. Der Client schützt übernommene Einträge gegen manuelle Änderungen. Das vereinfacht eine einheitliche Einrichtung und begrenzt abweichende Servereinstellungen.

Der aktuelle Client übernimmt solche Kontodaten ausschließlich aus verschlüsselten Konfigurationen. Die IT bereitet die Dateien vor und hinterlegt sie für den jeweiligen Client auf dem Relay. Das schützt die gespeicherten Konfigurationsdateien einschließlich der enthaltenen Zugangsdaten vor dem bloßen Auslesen des Datenträgers. Der aktive Relay-Betreiber bleibt dabei eine Vertrauensstelle. Die Verschlüsselung schützt nicht vor ihm. Das [dokumentierte Vertrauensmodell des Relays](https://github.com/h2-invent-smc/secure-mail-relay/blob/2229d68aade50327f31e935085e6a23ad452802b/README.md#sicherheit) erläutert diese Grenze.

## Lokale Daten per Fernlöschanweisung entfernen

Außerdem unterstützt der Client Fernlöschanweisungen über das Relay. Der Betreiber kann das Entfernen der bereitgestellten Konten oder aller Konten samt lokalem Tresor anfordern. Den Umfang legt die IT auf Relay-Seite fest; der Client bietet keine lokale Obergrenze für eine gültige Anweisung.

Der aktuelle Client akzeptiert dafür nur verschlüsselt verpackte und auf Unverändertheit geprüfte Anweisungen. Eine Einmal-Kennung verhindert, dass er dieselbe Anweisung mehrfach ausführt. Diese Schutzmaßnahmen ergänzen die zentrale Verwaltung, ohne den Relay-Betreiber aus seiner Verantwortung zu entlassen.

Der Client prüft solche Anweisungen beim Entsperren und danach stündlich im entsperrten Zustand. Voraussetzung ist, dass er das Relay erreichen und die Anweisung abrufen kann. Auf einem ausgeschalteten oder dauerhaft unerreichbaren Gerät wirkt die Anweisung deshalb nicht sofort. Das [Relay-Protokoll zur Fernlöschung](https://github.com/h2-invent-smc/secure-mail-relay/blob/2229d68aade50327f31e935085e6a23ad452802b/PROTOCOL.md) beschreibt die Voraussetzungen und Abläufe.

## Open Source für selbstbestimmte E-Mail-Kommunikation

Der Mailclient steht unter der [GPL-3.0](https://github.com/h2-invent-smc/secure-mail-client/blob/2f49c52387b90f004c308b94aac01bbb34bb7657/LICENSE). Unternehmen und unabhängige Fachleute können die Umsetzung prüfen und die Entwicklung verfolgen. Dahinter steht derselbe Anspruch an nachvollziehbare Kommunikation, den wir bei Meetling verfolgen. Mehr dazu erläutert unser Beitrag über [Open Source und digitale Souveränität](/blog/open-source-videokonferenz-digitale-souveraenitaet).

Die Schutzmaßnahmen greifen an unterschiedlichen Stellen: Sie begrenzen Netzwerkziele, schirmen Nachrichteninhalte ab und schützen die lokale Ablage. Das Relay bewertet jedoch keine Mailinhalte. Eine vertrauliche Datei, die jemand über ein erlaubtes Postfach versendet, lässt sich damit allein nicht zurückhalten. Für Unternehmen entsteht der Nutzen aus dem Zusammenspiel von Client, Relay und den eigenen Betriebsregeln.

Der Client für Windows, macOS und Linux befindet sich derzeit in Entwicklung. Wenn Sie die Umsetzung verfolgen oder Anforderungen aus Ihrer Organisation einbringen möchten, finden Sie beide Projekte in unserer GitHub-Organisation `h2-invent-smc`: den [Secure Mailclient](https://github.com/h2-invent-smc/secure-mail-client) und das [Secure Mail Relay](https://github.com/h2-invent-smc/secure-mail-relay).
