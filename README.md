# Datenschutz Grundlagen – Anki-Karten (inoffiziell)

> **Stand: 14. Dezember 2026 · Version 1.1 · wird weiter bearbeitet**
> Der Stapel deckt alle Themen der Grundlagen ab (DSGVO, BDSG, TOM, Betroffenenrechte, Auftragsverarbeitung, Datenpannen). Kommen weitere Unterlagen oder Übungsaufgaben dazu, werden Karten ergänzt und nachgeschärft. Neue Versionen einfach erneut importieren, dein Lernstand bleibt erhalten. Was sich geändert hat, steht unter [Versionen](../../releases).

74 Lernkarten zu den Grundlagen von Datenschutz und Datensicherheit nach DSGVO und BDSG, sortiert in 5 Themen. Gedacht für Umschulung und Ausbildung in den IT-Berufen. Kostenlos, zum Lernen mit der App [Anki](https://apps.ankiweb.net).

**Direkt zum Download:** [sj-data-lab.github.io/datenschutz-grundlagen-anki](https://sj-data-lab.github.io/datenschutz-grundlagen-anki/)

> **Inoffiziell und mit KI erstellt.** Karten, Prüfungen und Texte wurden mit KI-Modellen erstellt und geprüft, u. a. mit Claude (Anthropic). Kein Material einer IHK, Schule oder eines Bildungsträgers. Die Karten können Fehler enthalten und sind keine Rechtsberatung. Im Zweifel gilt, was im Unterricht und im Gesetz steht. Wie gut die Karten geprüft sind, steht [weiter unten](#wie-zuverlässig-sind-die-karten).

## So kommst du zu den Karten

1. **Anki installieren:** [apps.ankiweb.net](https://apps.ankiweb.net). Kostenlos für Windows, Mac, Linux und Android (AnkiDroid). Die iPhone-App AnkiMobile kostet Geld.
2. **Datei herunterladen:** [Datenschutz_Grundlagen_inoff.apkg](https://github.com/sj-data-lab/datenschutz-grundlagen-anki/releases/latest/download/Datenschutz_Grundlagen_inoff.apkg) (immer die neueste Version, ohne Anmeldung).
3. **Öffnen:** Am PC doppelklicken oder in Anki *Datei → Importieren*. Am Handy die Datei antippen und mit Anki öffnen.

Danach erscheint der Stapel „Datenschutz Grundlagen (inoff.)“ mit 5 Unterstapeln.

**Neue Version?** Einfach genauso herunterladen und importieren. Geänderte Karten werden aktualisiert, dein Lernstand bleibt erhalten. Der Stapel ist technisch genauso gebaut wie der [AP1-Stapel](https://github.com/sj-data-lab/ap1-fi-anki), bei dem das am PC getestet ist.

## Die 5 Themen

| Nr. | Thema | Karten |
|---|---|---|
| 1 | Grundbegriffe & Grundsätze | 21 |
| 2 | Verantwortliche & Betroffenenrechte | 11 |
| 3 | TOM, Folgenabschätzung & Datensicherheit | 17 |
| 4 | Beschäftigte, Kunden & Auftragsverarbeitung | 18 |
| 5 | Datenpannen & Datenschutzmanagement | 7 |

**Kern und Extra:** 62 Karten tragen das Schlagwort `kern`, 12 das Schlagwort `extra` (Vertiefung). Wer wenig Zeit hat, lernt nur den Kern: in Anki *Extras → Gefilterten Stapel erstellen*, Suche `deck:"Datenschutz Grundlagen (inoff.)" tag:kern`.

**Passt zum AP1-Stapel:** Der [AP1-Stapel](https://github.com/sj-data-lab/ap1-fi-anki) hat 16 Karten zu Datenschutz und Recht und 40 zu IT-Sicherheit. Dieser Stapel geht beim Datenschutz deutlich tiefer. Ein paar Themen kommen in beiden vor.

## Wie zuverlässig sind die Karten?

**Wie geprüft wurde**

- **Drei fachliche Durchgänge über alle 74 Karten** (Dezember 2026). Dabei wurden Karten präzisiert, z. B. zu Fristen, Beispielen und Paragrafen. Den Stand beschreibt [`pruefung/PRUEFSTAND.md`](pruefung/PRUEFSTAND.md).
- **Aktueller Rechtsstand:** Zahlen und Gesetzesnamen, die sich in den letzten Jahren geändert haben, wurden mit Quellen abgeglichen: TDDDG statt TTDSG, DDG statt TMG, EU-US Data Privacy Framework, Bußgeld nach § 20 UWG, Aufbewahrung von Buchungsbelegen, EuGH-Urteil zu § 26 BDSG.
- **Gegenprobe mit dem Gesetz:** Alle 23 zitierten DSGVO-Artikel sowie § 7 UWG und § 25 TDDDG wurden mit dem öffentlichen Gesetzestext abgeglichen. Dabei wurden 4 Karten genauer gefasst.
- **Eigene Formulierungen:** Alle Karten sind neu geschrieben. Ein automatischer Abgleich mit dem vollständigen Text des Lehrmaterials fand keine wörtliche Übereinstimmung ab 5 Wörtern, abgesehen von Normzitaten wie „Art. 6 Abs. 1 DSGVO“.
- **Technik:** Die Datei wird automatisch aus einer lesbaren Kartenliste gebaut und dabei geprüft. Sie enthält nur Text, keine Programme, Bilder oder Links. Ob die Prüfung funktioniert, wird jedes Mal mit 29 absichtlich manipulierten Testdateien kontrolliert. Einzelheiten: [TECHNIK.md](TECHNIK.md).

**Grenzen**

- **Geprüft hat eine KI.** Anders als beim AP1-Stapel ist nicht jede Karte einzeln mit einer Quelle belegt, sondern vor allem die Karten mit Zahlen, Fristen und Paragrafen.
- **Bisher hat keine Lehrkraft und keine Juristin oder kein Jurist die Karten durchgesehen.** Die Prüfungen ersetzen keine Prüfung durch Fachleute.
- **Recht ändert sich.** Stand ist Dezember 2026.
- **Handy:** Der Import auf Android und iPhone ist nicht getestet.

## Fehler gefunden?

Am einfachsten: **im Kurs Bescheid sagen.** Wer ein (kostenloses) GitHub-Konto hat, kann unter **[Issues](../../issues/new/choose)** ein kurzes Formular ausfüllen. Jede Korrektur kommt mit der nächsten Version zu allen, ohne dass Lernstände verloren gehen.

Lehrkräfte können alle Karten direkt in [`karten/karten.csv`](karten/karten.csv) lesen, GitHub zeigt sie als Tabelle.

Wer Karten selbst bearbeiten will: [CONTRIBUTING.md](CONTRIBUTING.md).

## Rechtliches

- **Urheberrecht:** Alle Karten sind neu formuliert. Es wurden keine Texte aus Lehrbüchern, Unterrichtsmaterial, IHK-Prüfungen oder anderen Kartenstapeln übernommen. Gesetzestexte selbst sind nicht urheberrechtlich geschützt (§ 5 UrhG).
- **Keine Rechtsberatung:** Die Karten sind Lernstoff in vereinfachter Form. Für echte Fälle gelten das Gesetz und die Auskunft von Fachleuten.
- **KI-Transparenz:** Inhalte, Prüfskripte und Doku sind KI-generiert. Die Commits in diesem Repository stammen von KI und tragen den Autor „Claude (KI)“.
- **Kein amtliches Material:** Der Stapel ist inoffiziell und stammt nicht von einer IHK, Schule oder einem Bildungsträger.
- **Datenschutz:** Die Karten enthalten keine personenbezogenen Daten. Die Datei bringt keinen Lernverlauf mit, dein Lernstand bleibt nur in deinem Anki.
- **Lizenz:** [CC BY-SA 4.0](LICENSE). Du darfst die Karten teilen und verändern, wenn du die Quelle nennst und Änderungen unter derselben Lizenz weitergibst.
