# Werbekennzeichnungs-Checker

**🇩🇪 Deutsch** · [🇬🇧 English](#english)

> ⚖️ **Keine Rechtsberatung.** Dieses Tool ist eine Prüfhilfe und Demo-Projekt. Es ersetzt keine Rechtsberatung und berücksichtigt nicht alle Umstände des Einzelfalls.

## Was macht das Tool?

Der Checker prüft den Text (Caption) eines Instagram-Posts darauf, ob er **Werbesignale** enthält und ob er **ausreichend als Werbung gekennzeichnet** ist. Das Ergebnis erscheint als Ampel:

| Ampel | Bedeutung |
|---|---|
| 🟢 Grün | Keine Werbesignale gefunden **oder** korrekt am Anfang mit „Werbung“ / „Anzeige“ gekennzeichnet |
| 🟡 Gelb | Kennzeichnung vorhanden, aber versteckt (Ende des Textes, zwischen Hashtags) oder nur auf Englisch (#ad, sponsored, #collab …) |
| 🔴 Rot | Werbesignale gefunden, aber keine Kennzeichnung |

Darunter listet das Tool jede Fundstelle mit einer kurzen Begründung auf.

**Erkannte Werbesignale:**
- Markennennungen per @-Tag
- Rabattcodes und Preisvorteile („Code“, „Rabatt“, „%“, „spare“ …)
- Affiliate- und Shop-Links (amzn.to, „Link in Bio“, LTK, rstyle …)
- Kooperations-Formulierungen („in Kooperation mit“, „zur Verfügung gestellt“, „PR-Sample“, „gesponsert“ …)

## Welches rechtliche Problem löst es?

Influencer-Marketing ist eines der häufigsten Themen bei Abmahnungen und Beanstandungen durch die Medienanstalten. Viele Creator kennzeichnen gar nicht, zu spät oder mit englischen Begriffen, die auf deutschsprachigen Kanälen als nicht ausreichend deutlich gelten. Das Tool macht die wichtigsten Anforderungen schnell und niedrigschwellig überprüfbar:

- **§ 5a Abs. 4 UWG**: Der kommerzielle Zweck einer geschäftlichen Handlung muss kenntlich gemacht werden.
- **§ 6 DDG** (Digitale-Dienste-Gesetz): Kommerzielle Kommunikation muss klar als solche erkennbar sein.
- **§ 22 MStV** (Medienstaatsvertrag): Werbung in Telemedien muss klar erkennbar und vom übrigen Inhalt getrennt sein.
- **Leitfaden der Medienanstalten „Werbekennzeichnung bei Online-Medien“**: empfiehlt „Werbung“ oder „Anzeige“, gut sichtbar am Anfang.

Die Erläuterungen beziehen sich auf deutsches Recht. In Österreich und der Schweiz gelten eigene, teils ähnliche Regeln.

## Wie wurde es gebaut?

- Eine einzige Datei `index.html` mit **HTML, CSS und JavaScript**: kein Server, keine Datenbank, keine KI
- Die Prüfung arbeitet mit **regulären Ausdrücken** (Suchmustern) und einfachen Regeln, etwa: Steht „Werbung“ in den ersten 80 Zeichen und nicht zwischen vielen Hashtags?
- **Datenschutz:** Der eingegebene Text verlässt den Browser nicht.
- Veröffentlicht über **GitHub Pages**
- Responsives Design für Smartphone und Desktop

## Grenzen

Das Tool analysiert nur Text. Es erkennt keine Bilder, Videos, Story-Sticker oder das Instagram-Label „Bezahlte Partnerschaft“. Es weiß auch nicht, ob tatsächlich eine Gegenleistung geflossen ist. Ob eine Kennzeichnungspflicht besteht, hängt immer vom Einzelfall ab.

## Lokal ausprobieren

Repository herunterladen und `index.html` im Browser öffnen. Fertig.

---

<a id="english"></a>

# Advertising Disclosure Checker (DACH)

> ⚖️ **Not legal advice.** This tool is a checking aid and demo project. It does not replace legal advice and does not take all circumstances of the individual case into account.

## What does it do?

The checker analyses the caption of an Instagram post for **advertising signals** and checks whether the post is **sufficiently labelled as advertising** under German-speaking (DACH) standards. The result is shown as a traffic light:

| Light | Meaning |
|---|---|
| 🟢 Green | No advertising signals **or** properly labelled with “Werbung” / “Anzeige” at the beginning |
| 🟡 Yellow | A label exists but is hidden (end of text, between hashtags) or only in English (#ad, sponsored, #collab …) |
| 🔴 Red | Advertising signals found, but no label |

Each finding is listed with a short explanation.

**Detected signals:** brand @-mentions, discount codes, affiliate and shop links (amzn.to, “link in bio”, LTK, rstyle …), and cooperation phrases (“in Kooperation mit”, “zur Verfügung gestellt”, “PR sample”, “gesponsert” …).

## Which legal problem does it address?

Influencer marketing is a frequent subject of warning letters and regulatory complaints in Germany. Many creators don't label sponsored posts, place the label where nobody sees it, or use English terms that German media regulators consider not clear enough for German-speaking audiences. The tool makes the key requirements easy to check:

- **Section 5a(4) UWG** (Unfair Competition Act): the commercial purpose must be made recognisable.
- **Section 6 DDG** (Digital Services Act, German implementation): commercial communication must be clearly identifiable.
- **Section 22 MStV** (Interstate Media Treaty): advertising in telemedia must be clearly recognisable and separated from other content.
- **Guidelines of the German state media authorities** (“Werbekennzeichnung bei Online-Medien”): recommend “Werbung” or “Anzeige”, clearly visible at the beginning.

## How was it built?

- One single `index.html` file with **HTML, CSS and JavaScript**: no server, no database, no AI
- Rule-based checks using **regular expressions**
- **Privacy by design:** the text never leaves your browser
- Hosted on **GitHub Pages**, responsive for mobile and desktop

## Limitations

Text only: images, videos, story stickers and Instagram's “Paid partnership” label are not analysed, and the tool cannot know whether any consideration was actually received.

---

*Demo project for a legal tech portfolio. Not legal advice.*
