---
title: "Sicherer Mailclient mit Meetling und SIP-Telefonie"
description: "Der Open-Source-Mailclient von H2 invent verbindet E-Mail, Kalender, Meetling-Konferenzplanung und SIP-Telefonie. So funktionieren Integration und Schutz."
date: 2026-12-29
tags: ["E-Mail-Sicherheit", "Meetling", "SIP-Telefonie", "Open Source", "KI-Generiert"]
related:
  - "/funktionen/teamwork-tools"
  - "/blog/open-source-videokonferenz-digitale-souveraenitaet"
image: ./header.png
imageAlt: "Relay-Einstellungen mit aktivierter Weiterleitung, fiktiver Serveradresse und einem als ungültig gekennzeichneten Beispieltoken."
author: "Emanuel Holzmann"
---

## Aus einer E-Mail wird ein Gespräch

Eine E-Mail wirft Rückfragen auf. Manchmal reicht ein kurzer Anruf, manchmal braucht es einen gemeinsamen Termin. Unser Open-Source-Mailclient verbindet diese Schritte jetzt enger: Sie können Meetling-Videokonferenzen direkt in Kalenderterminen anlegen und über ein integriertes SIP-Telefon aus der Anwendung heraus telefonieren.

Damit ergänzen wir bei H2 invent die vorhandenen Bereiche für E-Mail, Kalender und Kontakte um Konferenzplanung und Telefonie. Die geschützte lokale Ablage und das optional unternehmenseigene Relay bleiben Teil des Konzepts. Für die IT zählt dabei auch, welcher Dienst welchen Verbindungsweg nutzt: Mail und Meetling-Schnittstelle können über das Relay laufen; das SIP-Telefon verbindet sich direkt mit dem Telefonanbieter.

## Mailclient und Relay gemeinsam bei H2 invent

Den [Secure Mailclient](https://github.com/h2-invent-smc/secure-mail-client) und das zugehörige [Secure Mail Relay](https://github.com/h2-invent-smc/secure-mail-relay) entwickeln wir in der GitHub-Organisation `h2-invent-smc`. Beide Repositories sind öffentlich einsehbar. So können Unternehmen sowohl die Anwendung auf dem Arbeitsplatz als auch die zentrale Weiterleitung der Verbindungen nachvollziehen.

Der Client übernimmt die Arbeit mit Nachrichten, Terminen und Kontakten sowie die Anbindung an Meetling und den SIP-Zugang. Das Relay kann die Verbindungen zu Mail-, Kalender- und Kontaktservern sowie zur Meetling-Schnittstelle über eine Infrastruktur führen, die das Unternehmen selbst betreibt. Die vorhandenen Server bleiben die jeweiligen Zielsysteme. Telefonverbindungen und die im Systembrowser geöffnete Videokonferenz haben eigene Datenwege.

## Mail, Kalender und Kontakte im selben Fenster

Über die Bereiche „Mail“, „Kalender“ und „Kontakte“ wechseln Sie innerhalb des Clients zwischen Postfach, Terminplanung und Adressbuch. Die Kalenderansicht ergänzt das Postfach um eine Monatsübersicht. Das folgende Bild zeigt sie mit fiktiven Kalendern und Beispielterminen.

![Monatsansicht des Secure Mailclients mit farblich unterschiedenen Beispielkalendern und fiktiven Terminen im Tagesraster.](./kalender.png)

## Meetling-Videokonferenzen direkt im Kalender erstellen

Die native Meetling-Anbindung sitzt in der Terminbearbeitung des Mailclients. Sie legen Ihre Besprechung im Kalender an und aktivieren bei Bedarf „Meetling-Konferenz“. Beim Speichern erstellt der Client den Konferenzraum und ergänzt die Notiz um den Teilnahmelink. Liefert der Konferenzserver Telefoneinwahldaten, stehen diese ebenfalls im Termin. Die eingeladenen Personen erhalten den Link mit der Einladung.

Dafür melden Sie sich unter „Einstellungen → Meetling“ bei Ihrer Meetling-Installation an. Der Client verwendet deren Anmeldeseite, einschließlich einer dort eingerichteten zentralen Anmeldung (Single Sign-on, SSO) oder eines zweiten Faktors. Stehen Ihrem Konto mehrere Konferenzserver zur Verfügung, können Sie den passenden auswählen. Die Anbindung nutzt dieselbe Schnittstelle wie das Outlook-Add-in. Zum Teilnehmen öffnen Sie den Link aus dem Termin; die Videokonferenz startet im Systembrowser.

Beim Anlegen überträgt der Client an die Meetling-Schnittstelle das Anmeldetoken und die Kennung des gewählten Konferenzservers. Titel, Uhrzeit, Notiz und Teilnehmerliste des Kalendertermins gehören nicht zu diesem Aufruf. Die Einladung mit den Termindaten versenden Sie über Ihr Mailkonto.

Eine Grenze der aktuellen Schnittstelle sollten Sie kennen: Löschen Sie den Kalendertermin, bleibt die Konferenz in Meetling bestehen. Die Integration bietet dafür keine automatische Löschung. Einrichtung und Verhalten beschreibt die [Dokumentation zur Meetling-Anbindung](https://github.com/h2-invent-smc/secure-mail-client/blob/d34e32bd6b5a29669f1a0e37a6ed3b887c3bc2f1/docs/meetling.md). Weitere Möglichkeiten der Kalenderanbindung finden Sie bei den [Meetling-Teamwork-Tools](/funktionen/teamwork-tools).

## Direkt aus dem Mailclient telefonieren

Der zusätzliche Bereich „Telefon“ macht den Client zu einem SIP-Telefon. SIP steht für Session Initiation Protocol und dient dem Aufbau von Telefonverbindungen über IP-Netze. Sie benötigen einen passenden Zugang bei Ihrem Telefonanbieter oder an Ihrer eigenen Telefonanlage. Den Server, Benutzernamen und das Passwort hinterlegen Sie unter „Einstellungen → Telefon“.

Anschließend wählen Sie eine Rufnummer oder suchen einen Namen aus Ihren Kontakten. Sie können Anrufe entgegennehmen, das Mikrofon stummschalten, Tasten für Sprachmenüs senden und auflegen. Die Anrufliste hält geführte und verpasste Gespräche fest. Unbekannte Nummern lassen sich als neuer Kontakt speichern oder einem vorhandenen Kontakt hinzufügen.

![Telefonansicht mit Anrufliste, Wähltasten, SIP-Verbindungsstatus und einem eingehenden Beispielanruf mit den Schaltflächen Annehmen und Ablehnen.](./telefon.png)

Auch der Weg von der Nachricht zum Anruf wird kürzer. Der Client erkennt Telefonnummern aus `tel:`-Links und entsprechend bezeichnete Nummern im Nachrichtentext, etwa hinter „Telefon“ oder „Mobil“. Er zeigt sie als Schaltflächen oberhalb der E-Mail an. Bei eingerichtetem SIP-Zugang startet ein Klick den Anruf an die angezeigte Nummer.

![Beispielnachricht mit Telefonnummern in der Signatur und zwei passenden Anrufschaltflächen oberhalb des Nachrichtentextes.](./nummer-in-mail.png)

Als Telefonprogramm des Betriebssystems kann der Client außerdem `tel:`-Links aus anderen Anwendungen übernehmen. Dabei füllt er zunächst das Wählfeld. Erst Ihr Klick auf „Anrufen“ startet das Gespräch. Einrichtung und weitere Funktionen erläutert die [Telefon-Dokumentation](https://github.com/h2-invent-smc/secure-mail-client/blob/d34e32bd6b5a29669f1a0e37a6ed3b887c3bc2f1/docs/telefon.md).

### Wann sind Telefongespräche verschlüsselt?

Der aktuelle Quellcode unterstützt Transport Layer Security (TLS) für die Verbindung zum SIP-Server und zusätzlich das Secure Real-time Transport Protocol (SRTP) für den Gesprächston. TLS schützt die Signalisierung, zu der Anmeldung und Rufnummern gehören. SRTP verschlüsselt die Audiodaten. Für beides muss der Anbieter die entsprechenden Verfahren unterstützen; im Client wählen Sie „TLS (verschlüsselt)“ und aktivieren „Gespräche verschlüsseln (SRTP)“.

![Telefoneinstellungen mit der Beispieladresse sip.example.org, TLS als Verbindungsart und aktivierter Option Gespräche verschlüsseln (SRTP).](./telefon-einstellungen.png)

Standardmäßig verwendet das Telefon UDP ohne diese Verschlüsselung. Auch TCP allein verschlüsselt die Verbindung nicht. TLS und SRTP schützen den Weg zwischen Client und Telefonanbieter. Eine Ende-zu-Ende-Verschlüsselung bis zum Gesprächspartner ergibt sich daraus nicht. Haben Sie TLS und SRTP gewählt, weicht der Client bei Problemen nicht automatisch auf eine unverschlüsselte Verbindung aus.

SIP-Anmeldung und Gesprächston laufen direkt zum Anbieter, auch bei aktiviertem Mail-Relay. Der Anbieter sieht deshalb die IP-Adresse des Geräts. Für den Betrieb müssen die passenden Netzwerkfreigaben und die zum Anbieter passende Verschlüsselung eingerichtet sein. Der Client unterstützt derzeit ein Gespräch gleichzeitig; Halten oder Vermitteln aus der Anwendung gehören noch nicht zum Funktionsumfang.

## Eigenes Mail-Relay: Verbindungen steuern, Inhalte geschützt lassen

Ein Relay ist eine Zwischenstation für Netzwerkverbindungen. Das Unternehmen kann vorgeben, welche Server und Ports darüber erreichbar sein dürfen. So lassen sich beispielsweise der eigene Mailserver sowie freigegebene Kalender- und Kontaktserver als erlaubte Ziele festlegen.

Die Verschlüsselung zum jeweiligen Zielserver beginnt im Client und endet erst dort. Das Relay reicht den Datenstrom weiter, ohne die geschützten Mailinhalte dafür zu entschlüsseln. Sichtbar bleiben technische Verbindungsdaten wie Zielserver, Zeitpunkt und übertragene Datenmenge. Unternehmen erhalten damit einen zentralen Punkt zur Steuerung der Verbindungen, ohne an dieser Stelle Mailinhalte mitlesen zu müssen. Die Funktionsweise beschreibt das [Relay-Protokoll](https://github.com/h2-invent-smc/secure-mail-relay/blob/fd3735425f9edb185f31f117d2bbd7f8f1dc691c/PROTOCOL.md).

Die Freigabeliste bestimmt, welche Zielserver der Client erreichen darf: Nur wenn die IT erlaubte Hostnamen ausdrücklich hinterlegt, begrenzt das Relay die Verbindungen auf diese Ziele. Ohne eine solche Liste schränkt es die Hostnamen nicht ein. Die entsprechenden Einstellungen beschreibt die [Relay-Dokumentation](https://github.com/h2-invent-smc/secure-mail-relay/blob/fd3735425f9edb185f31f117d2bbd7f8f1dc691c/README.md#konfiguration).

Die Relay-Einstellungen bündeln Verbindungsadresse, Zugang und den Abruf der Kontokonfiguration. Die Abbildung verwendet eine fiktive Serveradresse und einen ungültigen Beispieltoken. Die Weiterleitung betrifft die dafür unterstützten Client-Dienste; die SIP-Telefonie nutzt den oben beschriebenen direkten Verbindungsweg.

![Relay-Einstellungen mit aktivierter Weiterleitung, der Beispieladresse wss://relay.example.org/v1/tunnel und einem ausdrücklich ungültigen Beispieltoken.](./header.png)

Dieser Schutz reicht vom Client bis zum jeweiligen Server. Für eine zusätzliche Verschlüsselung der Nachricht selbst unterstützt der Mailclient OpenPGP, sofern die erforderlichen Schlüssel vorhanden sind.

## Verbindliche Datenwege für Unternehmen

Der Relay-Betrieb ist zunächst eine wählbare Einstellung. Übernimmt der Client erfolgreich vom Relay bereitgestellte Konten, legt er den Relay-Zugang fest. Nach dem vorgesehenen Neustart können Nutzer seine Adresse und die Nutzung des Relays über die Client-Einstellungen nicht mehr ändern oder abschalten.

Ist das aktivierte Relay nicht erreichbar, weicht der Client nicht automatisch auf eine direkte Verbindung zum Zielserver aus. Die betroffene Verbindung scheitert. Eine Störung führt damit nicht unbemerkt an dem vorgesehenen Verbindungsweg vorbei. Dieses Verhalten setzt die [Relay-Steuerung des Clients](https://github.com/h2-invent-smc/secure-mail-client/blob/d34e32bd6b5a29669f1a0e37a6ed3b887c3bc2f1/src-tauri/src/relay.rs) um.

Der Verbindungsstatus steht in der Fußzeile. Ein grüner Punkt und der Text „Relay verbunden“ zeigen den verbundenen Zustand an.

![Ausschnitt aus der Fußzeile mit Schloss-Symbol, grünem Statuspunkt, dem Text „Relay verbunden“ und einem Zahnrad für die Einstellungen.](./relay-status.png)

Die Weiterleitung umfasst neben Mailabruf und Versand auch clientinterne Verbindungen für Kalender, Kontakte, Online-Schlüsselsuche, ausdrücklich nachgeladene Bilder, Updates und die Meetling-Schnittstelle. Für die Anmeldung bei Meetling müssen im Relay auch die benötigten Anmelde- und SSO-Hosts freigegeben sein. Unter macOS steht bei aktiviertem Relay für diese Anmeldung nur der Weg über den Systembrowser zur Verfügung. Dessen Verbindungen und die spätere Videokonferenz laufen außerhalb des Client-Tunnels. Für verbindliche Vorgaben im Unternehmen gehören passende Geräte- und Netzwerkregeln dazu.

## Eine E-Mail darf keine Anwendung steuern

Eine empfangene Nachricht ist fremder Inhalt. Der Client soll sie darstellen, ohne ihr Rechte über die Anwendung einzuräumen. Deshalb zeigt er E-Mails standardmäßig als Text an. Für formatierte Nachrichten bietet er eine bereinigte HTML-Ansicht.

Diese Ansicht läuft in einem abgeschirmten Bereich, einer sogenannten Sandbox. Der Client entfernt Skripte und Formulare; der Nachrichteninhalt erhält keinen Zugriff auf die Konten oder das Dateisystem der Anwendung. Die Ansicht darf keine automatischen Netzwerkabrufe auslösen. Die technische Umsetzung lässt sich im [Quellcode der Mailanzeige](https://github.com/h2-invent-smc/secure-mail-client/blob/d34e32bd6b5a29669f1a0e37a6ed3b887c3bc2f1/src-tauri/src/html.rs) nachvollziehen.

Externe Bilder lädt der Client erst auf ausdrücklichen Wunsch. Das bloße Öffnen einer Nachricht löst dadurch keinen Abruf solcher Bilder aus. Wer ein externes Bild bewusst nachlädt, kann dem Zielserver allerdings weiterhin ein Abrufsignal geben.

Weblinks öffnet der Client nicht unmittelbar aus dem Mailinhalt. Er zeigt das Ziel außerhalb der Nachricht an und übergibt es erst nach Bestätigung an den Systembrowser. Für dessen anschließende Verbindungen gelten die Regeln des Browsers und der Unternehmensumgebung. Die Schaltflächen für erkannte Telefonnummern stehen ebenfalls außerhalb des Nachrichteninhalts; sie nutzen das integrierte SIP-Telefon.

![Mailansicht mit Beispielkonto, fiktiver Nachricht von Kim Muster, separater Linkliste und Hinweis auf die abgeschottete HTML-Darstellung.](./mailansicht.png)

Die Mailansicht trennt Ordner, Nachrichtenliste und Lesebereich. Im Bild enthält die geöffnete Beispielnachricht einen Anhang und einen Weblink. Der Hinweis über dem Lesebereich erläutert die abgeschottete HTML-Ansicht; die separate Linkliste zeigt die Ziele außerhalb des Nachrichtentextes. Sämtliche Kontodaten und Nachrichteninhalte im Bild sind fiktiv.

## Lokale Maildaten gehören in einen geschützten Tresor

Sicherheit endet nicht am Mailserver. Nachrichten, Kalender, Kontakte und Suchindex liegen im Client in einer verschlüsselten lokalen Datenbank. Das Master-Passwort entsperrt diesen Datentresor. Bei Inaktivität und beim Sperren des Betriebssystems sperrt sich auch der Client; dabei schließt er die Mail- und Kalenderansichten, sperrt den Tresor und leert die Zugangsdaten der Mail-Sitzung aus dem Zwischenspeicher.

Die Passwörter für Mail- und Kalenderkonten verwaltet der Client getrennt davon im Schlüsselbund des Betriebssystems. Ein geeigneter Hardware-Token bietet einen alternativen Weg zum Entsperren. Das Master-Passwort bleibt weiterhin nutzbar. Die Grundlagen zu Tresor, Sperre und Hardware-Token erläutert die [Client-Dokumentation](https://github.com/h2-invent-smc/secure-mail-client/blob/d34e32bd6b5a29669f1a0e37a6ed3b887c3bc2f1/README.md).

Für das Telefon können Sie festlegen, ob es bei gesperrtem Client erreichbar bleibt. Dann klingeln eingehende Anrufe weiter und lassen sich annehmen; sichtbar ist nur die Rufnummer, kein Kontaktname. Dafür liegen Server, Benutzername und gewählte Audiogeräte in einer Einstellungsdatei außerhalb des Tresors. Das SIP-Passwort bleibt im Systemschlüsselbund und steht dem Telefon auch im gesperrten Zustand zur Verfügung. Die Anrufliste ist nur entsperrt zugänglich. Diese Erreichbarkeit können Sie in den Telefoneinstellungen abschalten.

## Konten über das Relay zentral bereitstellen

Über das Relay kann die IT Mailkonten, Kalender- und Kontaktserver, die Meetling-Adresse und den SIP-Zugang bereitstellen. Für das Telefon lassen sich im aktuellen Konfigurationsformat auch Verbindungsart und SRTP vorgeben. Der Client schützt verwaltete Einträge gegen manuelle Änderungen. Bei Meetling gibt die IT damit die Installation vor; die persönliche Anmeldung übernimmt weiterhin der Nutzer. Die [Relay-Dokumentation](https://github.com/h2-invent-smc/secure-mail-relay/blob/fd3735425f9edb185f31f117d2bbd7f8f1dc691c/PROTOCOL.md) beschreibt die Formate und die nötigen Client-Versionen.

Der aktuelle Client übernimmt solche Kontodaten ausschließlich aus verschlüsselten Konfigurationen. Die IT bereitet die Dateien vor und hinterlegt sie für den jeweiligen Client auf dem Relay. Das schützt die gespeicherten Konfigurationsdateien einschließlich der enthaltenen Zugangsdaten vor dem bloßen Auslesen des Datenträgers. Der aktive Relay-Betreiber bleibt dabei eine Vertrauensstelle. Die Verschlüsselung schützt nicht vor ihm. Das [dokumentierte Vertrauensmodell des Relays](https://github.com/h2-invent-smc/secure-mail-relay/blob/fd3735425f9edb185f31f117d2bbd7f8f1dc691c/README.md#sicherheit) erläutert diese Grenze.

## Lokale Daten per Fernlöschanweisung entfernen

Außerdem unterstützt der Client Fernlöschanweisungen über das Relay. Der Betreiber kann das Entfernen der bereitgestellten Konten oder aller Konten samt lokalem Tresor anfordern. Den Umfang legt die IT auf Relay-Seite fest; der Client bietet keine lokale Obergrenze für eine gültige Anweisung.

Der aktuelle Client akzeptiert dafür nur verschlüsselt verpackte und auf Unverändertheit geprüfte Anweisungen. Eine Einmal-Kennung verhindert, dass er dieselbe Anweisung mehrfach ausführt. Diese Schutzmaßnahmen ergänzen die zentrale Verwaltung, ohne den Relay-Betreiber aus seiner Verantwortung zu entlassen.

Der Client prüft solche Anweisungen beim Entsperren und danach stündlich im entsperrten Zustand. Voraussetzung ist, dass er das Relay erreichen und die Anweisung abrufen kann. Auf einem ausgeschalteten oder dauerhaft unerreichbaren Gerät wirkt die Anweisung deshalb nicht sofort. Das [Relay-Protokoll zur Fernlöschung](https://github.com/h2-invent-smc/secure-mail-relay/blob/fd3735425f9edb185f31f117d2bbd7f8f1dc691c/PROTOCOL.md) beschreibt die Voraussetzungen und Abläufe.

## Open Source für selbstbestimmte E-Mail-Kommunikation

Der Mailclient steht unter der [GPL-3.0](https://github.com/h2-invent-smc/secure-mail-client/blob/d34e32bd6b5a29669f1a0e37a6ed3b887c3bc2f1/LICENSE). Unternehmen und unabhängige Fachleute können die Umsetzung prüfen und die Entwicklung verfolgen. Dahinter steht derselbe Anspruch an nachvollziehbare Kommunikation, den wir bei Meetling verfolgen. Mehr dazu erläutert unser Beitrag über [Open Source und digitale Souveränität](/blog/open-source-videokonferenz-digitale-souveraenitaet).

Die Schutzmaßnahmen greifen an unterschiedlichen Stellen: Sie begrenzen Netzwerkziele, schirmen Nachrichteninhalte ab und schützen die lokale Ablage. Das Relay bewertet jedoch keine Mailinhalte. Eine vertrauliche Datei, die jemand über ein erlaubtes Postfach versendet, lässt sich damit allein nicht zurückhalten. Für Unternehmen entsteht der Nutzen aus dem Zusammenspiel von Client, Relay und den eigenen Betriebsregeln.

Mit der Meetling-Anbindung und dem integrierten Telefon wächst aus dem Mailclient eine gemeinsame Anwendung für weitere Aufgaben im Kommunikationsalltag. Sie planen die Videobesprechung im Kalender, rufen aus einer Nachricht heraus an und verwenden Ihre vorhandenen Server und Zugänge.

Der Beitrag beschreibt den Quellcode im Hauptzweig `main` vom 29. Dezember 2026, einschließlich der neuen TLS- und SRTP-Unterstützung. Einzelne Vorabbuilds können einen älteren Funktionsstand enthalten. Der Client für Windows, macOS und Linux ist weiterhin ein früher Prototyp; die Projektdokumentation sieht Tests ausschließlich mit Beispieldaten vor. Wenn Sie die Entwicklung verfolgen oder Anforderungen einbringen möchten, finden Sie den [Secure Mailclient](https://github.com/h2-invent-smc/secure-mail-client) und das [Secure Mail Relay](https://github.com/h2-invent-smc/secure-mail-relay) auf GitHub.
