# Feature-Spezifikation: Leistungen & Ablauf

**Abgleich:** `global-spec.md` (Ton: ruhig, sachlich, modern, menschlich; **keine** Angstkommunikation / **keine** unrealistischen Versprechen) und `functional-map.md` (nach dem Lesen **schnell** zu **Anfrage** oder **Telefon**).

## 1. Zweck

Besucher verstehen **konkret**, welche **Kfz-Gutachten-Leistungen** angeboten werden und **wie der typische Ablauf** aussieht — damit sie informiert zu **Anfrage** oder **direktem Kontakt (Telefon)** wechseln können.

## 2. Nutzer und Kontext

- Laien kennen oft den Unterschied zwischen **Kostenvoranschlag**, **Schadensschätzung** und **Gutachten** nicht — Erklärungen sollen **verständlich** sein (kein Juristen-Deutsch in der ersten Fassung).
- Texte folgen dem **Ton** der Global Spec (sachlich, **nicht** druckvoll).

## 3. Sichtbare Inhalte (redaktionell)

Vorgeschlagene Gliederung (Texte kommen vom Betrieb / von dir):

1. **Überschrift** Leistungen (oder „Was wir für Sie tun“).
2. **Kurz zum Einzugsgebiet:** **Schwerpunkt Berlin & Umland**; **Vor-Ort** und/oder **Büro** — **ein** klarer Hinweis (Wortlaut darf leicht von der Startseite abweichen, Aussage konsistent).
3. **Leistungsblöcke** (jeweils kurz): z. B. Unfallgutachten, Wertermittlung, Beweissicherung — **nur was real angeboten wird**.
4. **Ablauf in Schritten** (3–6 Schritte): z. B. Anfrage / Kontakt → Termin / Begutachtung → Gutachten → ggf. Kommunikation mit Versicherung *(anpassen an echte Praxis)*.
5. **Handlungsaufforderungen:** mindestens ein klarer Weg zur **Anfrage** (Button/Link); **zusätzlich** ein **sichtbarer Hinweis auf Telefon** (z. B. „Lieber direkt anrufen?“ + Nummer oder Link zur Kontakt-Seite mit `tel:`) — damit der **gleichwertige** Erstkontakt aus der funktionalen Karte abgedeckt ist.

Optional für spätere Ausbaustufe (nicht Pflicht für Mindest-Spec, aber vorgemerkt):

- **FAQ** (häufige Fragen).
- **Downloads** (Muster-PDF nur wenn rechtlich ok).

## 4. Nutzeraktionen

| Aktion | Ergebnis |
|--------|----------|
| Lesen / Scrollen | Kein spezieller Zustand nötig |
| Klick auf CTA „Anfragen“ | Wechsel zur Anfrage-Seite |
| Klick auf **Telefon** / „Anrufen“ / Kontakt-Link | `tel:` oder Wechsel zur Kontakt-Seite mit Nummer |
| Interne Anker-Links (optional) | Sprung zu Abschnitt auf derselben Seite |

## 5. Grenzfälle und Ausnahmen

- **Sehr viele Leistungen:** Gruppierung in **Unterüberschriften**, nicht eine endlose Liste.
- **Region:** Fokus **Berlin & Umland** klar halten; **kein** Eindruck „bundesweit ohne Grenzen“, wenn das nicht stimmt.

## 6. Abhängigkeiten

- Inhalte müssen mit **global-spec** und **Marketing-Wahrheit** übereinstimmen (keine überzogenen Versprechen).
- Navigation von **Startseite** zu dieser Seite muss vorhanden sein.
- **Telefonnummer** konsistent mit **Startseite** und **Kontakt-Spec**.

## 7. Akzeptanzkriterien

- [ ] Mindestens **drei** inhaltlich unterschiedliche Leistungsbausteine oder klar getrennte Angebotsbereiche (sofern der Betrieb das fachlich so hat).
- [ ] Ein **Ablauf** in nummerierten oder klar getrennten Schritten.
- [ ] Mindestens ein **sichtbarer Link/Button** zur **Anfrage**.
- [ ] **Telefon** (oder unmittelbarer Sprung dorthin) von dieser Seite aus **ohne Umweg** auffindbar — nicht nur im Footer.

---

*Version: 1.1 — Region, Ton, paralleler Kontakt Telefon.*
