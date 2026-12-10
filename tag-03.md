# Tag 03 - CIA-Triade, Datenschutz vs. Datensicherheit & Online-Anonymität

<details>
  <summary>
	Block: CIA-Triade – Schutzziele der Informationssicherheit (~30')
  </summary>

## Die CIA-Triade

> 🤖 **Copilot-Agent:** [M231 T03a CIA-Triade](https://copilot.cloud.microsoft/chat/?titleId=T_ee6f652f-82e3-c68f-3ea1-d51c6decaac9&source=embedded-builder) — mit dem TBZ-Konto öffnen und **Start** tippen.

Bevor wir Datenschutz und Datensicherheit einander gegenüberstellen, brauchen wir eine gemeinsame Basis: die drei klassischen Schutzziele der Informationssicherheit.

```mermaid
flowchart TD
  CIA["Informationssicherheit"]
  C["Confidentiality\nVertraulichkeit\n\nNur Befugte haben\nZugriff auf Daten"]
  I["Integrity\nIntegritaet\n\nDaten sind korrekt\nund unveraendert"]
  A["Availability\nVerfuegbarkeit\n\nDaten sind zugaenglich,\nwenn gebraucht"]
  CIA --> C
  CIA --> I
  CIA --> A
```

| Ziel | Bedeutung | Beispiel für eine Verletzung |
|---|---|---|
| **Confidentiality** (Vertraulichkeit) | Nur befugte Personen haben Zugriff auf Daten | Ein Mitarbeiter liest Kundendaten ohne dienstlichen Grund |
| **Integrity** (Integrität) | Daten sind korrekt und unverändert | Eine Rechnung wird unbemerkt manipuliert |
| **Availability** (Verfügbarkeit) | Daten/Systeme sind bei Bedarf zugänglich | Ein Server ist wegen eines Angriffs nicht erreichbar |

> **Merksatz:** Die CIA-Triade beschreibt, *was* Datensicherheit technisch erreichen will. Sie ist die technische Grundlage, auf der Datenschutz – der rechtliche Schutz von Personendaten – aufbaut. Dazu gleich mehr im nächsten Block.

*(Vertiefung – reale Fälle, Risikomanagement und technische Massnahmen zu CIA folgen an Tag 8.)*

---

### Kurzübung: Welches CIA-Ziel ist betroffen?

> Sozialform: Einzelarbeit → Plenum
> Dauer: 10min

**Teil A:** Welche Schutzziele sind betroffen? Mehrfachnennung möglich. Begründen Sie jede Zuordnung in einem Satz.

| Nr. | Situation | Betroffene Schutzziele | Begründung |
|---|---|---|---|
| 1 | Ransomware verschlüsselt die Daten eines Spitals. Die Angreifer drohen zusätzlich, die Daten zu veröffentlichen. | | |
| 2 | Ein Angreifer ändert in der Patientendatenbank unbemerkt die Blutgruppen. | | |
| 3 | Eine Mitarbeiterin schickt die Lohnliste versehentlich an alle Angestellten. | | |
| 4 | Nach einem fehlerhaften Update ist der Checkout eines Online-Shops stundenlang nicht erreichbar. | | |

**Teil B:** Welches Schutzziel ist hier am wichtigsten? Begründen Sie Ihre Wahl.

| | Situation | Wichtigstes Schutzziel | Begründung |
|---|---|---|---|
| a | Notfallstation eines Spitals | | |
| b | Überweisung im E-Banking | | |
| c | Personalakten im Lohnbüro | | |

Bearbeiten Sie beide Teile allein. Im Plenum werden die Zuordnungen besprochen.

</details>


<details>
  <summary>
	Block: Datenschutz vs. Datensicherheit (~35')
  </summary>

## Datenschutz und Datensicherheit – wo ist der Unterschied?

> 🤖 **Copilot-Agent:** [M231 T03b Schutz/Sicherheit](https://copilot.cloud.microsoft/chat/?titleId=T_1dc16d89-9697-33b8-aac7-7fc4dacd3cb4&source=embedded-builder) — mit dem TBZ-Konto öffnen und **Start** tippen.

```mermaid
flowchart LR
  DS["Datenschutz\n\nSchützt Personen\nvor unerwünschter\nBearbeitung ihrer Daten\n\n→ rechtlich/ethisch"]
  SI["Datensicherheit\n\nSchützt Daten\nvor Verlust, Zerstörung\nund unbefugtem Zugriff\n\n→ technisch/organisatorisch"]
  DS -- "ergänzen sich" --- SI
```

| | Datenschutz | Datensicherheit |
|---|---|---|
| **Ziel** | Persönlichkeitsrechte schützen | Verfügbarkeit, Integrität, Vertraulichkeit sicherstellen |
| **Regelung durch** | Gesetze (DSG, DSGVO) | Technische & organisatorische Massnahmen |
| **Beispiel** | Keine Weitergabe von Kundendaten ohne Einwilligung | Datenverschlüsselung, Backup, Zugriffsschutz |
| **Verantwortlich** | Datenschutzberater (revDSG, für Private freiwillig) bzw. Datenschutzbeauftragter (DSGVO), alle Mitarbeitenden | IT-Abteilung, Systemadministratoren |

> **Merksatz:** Datensicherheit ist eine *Voraussetzung* für Datenschutz. Ohne sichere Systeme kann Datenschutz nicht gewährleistet werden.

---

### Wie eine Datenpanne beide Bereiche betrifft

```mermaid
flowchart LR
  DP["Datenpanne\nz.B. Hackerangriff\nauf Kundendatenbank"]
  DSI["Datensicherheit\nverletzt:\n- Vertraulichkeit gebrochen\n- Integrität gefährdet\n- Verfügbarkeit beeinträchtigt"]
  DSC["Datenschutz\nverletzt:\n- Personendaten unbefugt\n  offenbart\n- Betroffene geschädigt\n- Meldepflicht ausgelöst"]
  F["Folgen:\n- Bussen\n  revDSG: bis CHF 250'000,\n  gegen die verantwortliche Person\n  DSGVO: bis 20 Mio. EUR oder 4% Umsatz,\n  gegen das Unternehmen\n- Reputationsschäden\n- Haftungsklagen\n- Meldepflicht\n  revDSG: so rasch als möglich\n  DSGVO: möglichst innert 72h"]

  DP --> DSI
  DP --> DSC
  DSI --> F
  DSC --> F
```

---

### Think-Pair-Share: Klassifizieren Sie die Situation

Ordnen Sie jede Situation einer Kategorie zu: **Datenschutz** / **Datensicherheit** / **Beides** / **Keines**

| Nr. | Situation | Ihre Einschätzung | Begründung |
|---|---|---|---|
| 1 | Ein Mitarbeiter notiert Passwörter auf einem Post-it am Monitor. | | |
| 2 | Eine Arztpraxis speichert Patientenakten unverschlüsselt in einer Cloud, ohne die Patientinnen und Patienten darüber zu informieren. | | |
| 3 | Aus dem Netzwerk einer Firma werden Konstruktionspläne gestohlen. Personendaten sind keine darin. | | |
| 4 | Eine App fragt beim Signup nach dem Geburtsdatum, braucht es aber nicht. | | |
| 5 | Ein Restaurant veröffentlicht seine Menükarte auf der Webseite. | | |

**Think:**
> Sozialform: Einzelarbeit
> Dauer: 5min

Bearbeiten Sie die Tabelle zunächst allein und still – ohne sich mit anderen abzusprechen.

**Pair:**
> Sozialform: Partnerarbeit
> Dauer: 8min

Vergleichen Sie Ihre Einschätzungen mit Ihrer Sitznachbarin / Ihrem Sitznachbarn. Wo sind Sie unterschiedlicher Meinung – und warum?

Erfinden Sie danach zu zweit für jede der vier Kategorien (Datenschutz, Datensicherheit, Beides, Keines) ein eigenes Beispiel.

**Share:**
> Sozialform: Plenum
> Dauer: 7min

Auflösung im Plenum: Reihum wird jede Situation kurz besprochen.

---

### Diskussionsaufgabe (Vertiefung)

> Sozialform: Einzelarbeit – wenn Sie mit der Lernstrecke früher fertig sind

Ein Krankenhaus speichert Patientendaten unverschlüsselt auf einem freigegebenen Netzlaufwerk.
- Welches Prinzip wird verletzt – Datenschutz, Datensicherheit oder beides?
- Welche Konsequenzen können entstehen?

</details>


<details>
  <summary>
	Block: Datenschutz vs. Datensicherheit – Anwendung & Transfer (~20')
  </summary>

### Konkrete Szenarien aus der Praxis (Vertiefung)

> Sozialform: Einzelarbeit – wenn Sie mit der Lernstrecke früher fertig sind

Bestimmen Sie für jedes Szenario zusätzlich: Welches **CIA-Ziel** und welcher **Datenschutzgrundsatz** sind verletzt?

**Szenario 1: Arztpraxis**
Eine Arztpraxis speichert Patientenakten auf einem unverschlüsselten USB-Stick, der verloren geht.
- *Datensicherheit*: Keine Verschlüsselung, kein Zugriffsschutz → technisches Versagen
- *Datenschutz*: Gesundheitsdaten (besonders schützenswert) wurden offenbart → Meldepflicht, potenzielle Bussgelder

**Szenario 2: Online-Shop**
Ein Online-Shop verkauft Kundendaten (Name, E-Mail, Kaufhistorie) an Werbepartner ohne Einwilligung.
- *Datenschutz*: Verletzung der Zweckbindung und des Einwilligungsprinzips → klarer Verstoss gegen DSG/DSGVO
- *Datensicherheit*: Technisch funktioniert alles – die Verletzung ist rein rechtlich/ethischer Natur

**Szenario 3: Schulverwaltung**
Die Schulverwaltung verwendet dieselbe Software seit 15 Jahren, ohne Updates einzuspielen. Eine bekannte Sicherheitslücke ermöglicht Angreifern den Zugriff auf Schülerdaten.
- *Datensicherheit*: Fehlende Updates = vermeidbare Schwachstelle → organisatorisches Versagen
- *Datenschutz*: Schülerdaten wurden gefährdet. Minderjährige sind besonders schutzbedürftig, ihre Daten zählen aber nicht schon deshalb zu den besonders schützenswerten Personendaten (abschliessende Liste in Art. 5 lit. c revDSG)

---

### Transferaufgabe: Auskunftsbegehren (LB3-Vorbereitung)

> Sozialform: Einzelarbeit → Partnerarbeit
> Dauer: 10min + 5min + 5min
> Abgabe: im Lernjournal festhalten

Das Auskunftsbegehren ist ein Formular, mit dem Sie von einem Unternehmen Auskunft verlangen können, welche Daten es über Sie gespeichert hat.

**Allein (10min):**

1. Suchen Sie online nach «Auskunftsbegehren Muster Schweiz» (z. B. edöb.ch).
2. Was muss ein Auskunftsbegehren beinhalten?
3. An welches Unternehmen würden Sie es schicken – und warum?

**Zu zweit (5min):**

4. Vergleichen Sie Ihre Liste aus Punkt 2 mit der Ihrer Sitznachbarin / Ihres Sitznachbarn und prüfen Sie beide Listen am gefundenen Muster: Was fehlt? Ergänzen Sie es.
5. Nennen Sie sich gegenseitig in einem Satz das Unternehmen und den Grund.

**Was tun Sie, wenn …? (5min, zu zweit)**

6. Beantworten Sie mit Hilfe der Seite [Auskunftsrecht des EDÖB](https://www.edoeb.admin.ch/de/auskunftsrecht):
   - a) Das Unternehmen verlangt CHF 50 Bearbeitungsgebühr.
   - b) Das Unternehmen will per E-Mail eine Kopie Ihres Passes.
   - c) Nach drei Wochen haben Sie noch keine Antwort.

Halten Sie das Ergebnis danach im Lernjournal fest.

*(Das vollständige Ausfüllen und Versenden folgt als LB3-Kriterium Nr. 5 am Checkpoint Tag 7.)*

</details>


<details>
  <summary>
	Block: Online-Anonymität & Datenschutztools (~30', Kernteil – Vertiefung als Selbststudium)
  </summary>

## Online-Anonymität

> 🤖 **Copilot-Agent:** [M231 T03c Online-Anonymität](https://copilot.cloud.microsoft/chat/?titleId=T_e48bfecd-0a79-b9bf-94ba-807e9b392571&source=embedded-builder) — mit dem TBZ-Konto öffnen und **Start** tippen.

### Warum Anonymität?
- Schutz der Privatsphäre
- Vermeidung von Profiling durch Werbenetze
- Schutz vor Stalking, Belästigung
- Pressefreiheit / Whistleblowing

### Daten die beim Surfen hinterlassen werden

| Datenspur | Wer sieht es? |
|---|---|
| IP-Adresse | Webserver, ISP, Behörden |
| Browser-Fingerprint | Webserver, Werbenetze |
| Cookies | Webseite, Drittanbieter |
| DNS-Anfragen | ISP, DNS-Provider |
| Metadaten (Zeit, Ort) | Viele Beteiligte |

---

### Wie ein VPN funktioniert

Ein VPN (Virtual Private Network) verschlüsselt den gesamten Datenverkehr zwischen dem Gerät des Nutzers und dem VPN-Server.

```mermaid
sequenceDiagram
  participant U as Nutzer
  participant V as VPN-Server
  participant I as Internet / Webserver

  Note over U,V: Verbindung verschlüsselt (Tunnel)
  Note over V,I: Verbindung mit IP des VPN-Servers

  U->>V: Verschlüsselte Anfrage\n(echte IP verborgen)
  V->>I: Weiterleitung mit VPN-IP\n(unverschlüsselt zum Ziel)
  I-->>V: Antwort an VPN-IP
  V-->>U: Entschlüsselte Antwort

  Note over U,I: Ohne VPN: echte IP sichtbar,\nkeine Verschlüsselung auf dem Weg
```

> **Wichtig:** Der VPN-Anbieter selbst kann Ihren Datenverkehr einsehen. Ein VPN schützt vor dem ISP und Webservern – nicht vor dem VPN-Anbieter selbst. Vertrauenswürdige Anbieter mit Keine-Logs-Richtlinie wählen (z. B. ProtonVPN, Mullvad).

---

### Wie das Tor-Netzwerk funktioniert

Tor leitet den Datenverkehr durch drei zufällig gewählte Knoten. Jeder Knoten kennt nur seinen direkten Vor- und Nachfolger – nie den gesamten Pfad.

```mermaid
flowchart LR
  U["Nutzer\n(Tor Browser)"]
  N1["Eingangsknoten\n(Entry/Guard Node)\nkennt: echte IP\ndes Nutzers"]
  N2["Mittlerer Knoten\n(Middle Node)\nkennt: nur\nEin- und Ausgang"]
  N3["Ausgangsknoten\n(Exit Node)\nkennt: Ziel-URL,\nnicht den Nutzer"]
  D["Ziel-Webserver\nsieht nur IP\ndes Exit-Nodes"]

  U -- "3-fach\nverschlüsselt" --> N1
  N1 -- "2-fach\nverschlüsselt" --> N2
  N2 -- "1-fach\nverschlüsselt" --> N3
  N3 -- "unverschlüsselt\n(wenn kein HTTPS)" --> D
```

> **Tor + HTTPS:** Auch beim Tor-Netzwerk sollte die Zielseite HTTPS verwenden, da der Exit-Node den unverschlüsselten Traffic sehen kann.

---

### Tools für mehr Datenschutz

| Tool | Schutz | Einschränkungen |
|---|---|---|
| **VPN** | Versteckt IP, verschlüsselt Traffic zum VPN-Server | VPN-Anbieter kennt Ihre Aktivitäten |
| **Tor Browser** | Anonymisiert durch mehrere Knoten | Langsam, nicht für alle Dienste geeignet |
| **Browser-Erweiterungen** (uBlock, Privacy Badger) | Blockiert Tracker & Werbung | Kann Webseiten beeinträchtigen |
| **Privacy-Browser** (Firefox, Brave) | Weniger Tracking als Chrome | Kein vollständiger Schutz |
| **Suchmaschinen** (DuckDuckGo, Startpage) | Kein Nutzerprofil | Weniger personalisierte Ergebnisse |
| **Wegwerf-E-Mail** | Keine Registrierung mit Haupt-Mail | Temporär, kein Antworten |

---

### Erweiterte Schutzmassnahmen (Referenz)

Im Unterricht nur kurz gestreift – dient als Nachschlagewerk fürs Lernjournal und die Transferaufgabe.

| Massnahme | Kurzbeschreibung |
|---|---|
| **DNS-over-HTTPS (DoH)** | Verschlüsselt DNS-Anfragen (sonst sieht der ISP, welche Domains besucht werden). Firefox: *Einstellungen → Allgemein → DNS über HTTPS*. Anbieter: Cloudflare (1.1.1.1), NextDNS, Quad9 |
| **E-Mail-Verschlüsselung** | ProtonMail (Ende-zu-Ende, Schweizer Recht) oder PGP/GPG (eigene Schlüssel, clientübergreifend) |
| **Browser-Härtung (Firefox)** | `about:config` → `privacy.resistFingerprinting = true`; Erweiterungen uBlock Origin, LocalCDN, Canvas Blocker |

---

### Grenzen der Anonymität
- Vollständige Anonymität ist im Internet kaum erreichbar
- Kombination von Daten («Browser-Fingerprinting») kann eindeutig sein
- Eigenes Verhalten (Posting, Login) hebt Anonymität auf

---

### Transferaufgabe: Datenschutz-Check

> Sozialform: Einzelarbeit
> Dauer: 10min
> Abgabe: Lernjournal-Eintrag

**Teil 1 – Ihr Browser:**
1. Testen Sie Ihren Browser-Fingerprint auf: https://coveryourtracks.eff.org
2. Welche **zwei Merkmale** machen Ihren Browser am ehesten erkennbar?
3. Welche Massnahme würden Sie als nächstes umsetzen – und warum?

**Teil 2 – Welches Werkzeug passt?** Begründen Sie jeweils.

| | Situation | Werkzeug | Begründung |
|---|---|---|---|
| a | Eine Journalistin will mit einer Quelle kommunizieren, ohne dass jemand die Verbindung nachvollziehen kann. | | |
| b | Sie machen im Hotel-WLAN E-Banking. | | |
| c | Sie wollen weniger personalisierte Werbung sehen. | | |

**Teil 3:** Widerlegen Sie mit zwei Argumenten: «Ich nutze ein VPN, also bin ich anonym.»

</details>
