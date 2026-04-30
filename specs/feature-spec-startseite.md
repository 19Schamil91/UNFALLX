# Feature-Spezifikation: Startseite & erste Orientierung

**Abgleich:** `global-spec.md` (Marke UNFALLX, Berlin & Umland, Ton, Zielpriorität) und `functional-map.md` (u. a. **Telefon gleichwertig** zum Formular, **qualifizierte** Erstkontakte).

## 1. Zweck

Die **Startseite** soll in wenigen Sekunden klar machen: **Wer** ist dieses Gutachten-Angebot (**Marke / Auftritt UNFALLX**), **wem** es hilft, **wo** der Schwerpunkt liegt (**Berlin & Umland** — kurz und ehrlich), und **was** der nächste sinnvolle Schritt ist: **Anfrage (Formular)** oder **direkter Anruf** (gleichwertig), alternativ **Leistungen lesen**.

## 2. Nutzer und Kontext

- Nutzer kommen oft **emotional** oder **gestresst** nach einem Unfall — **kurze Sätze**, wenig Fachjargon (**Ton:** ruhig, sachlich, modern, menschlich; **keine** Angstkommunikation — siehe Global Spec).
- Viele Nutzer sind auf dem **Handy**; manche wollen **sofort telefonieren** statt zu scrollen.

## 3. Sichtbare Inhalte (redaktionell, Platzhalter erlaubt)

- **Kopfzeile:** Logo/Name (**UNFALLX** bzw. Markenauftritt), Navigation (**Leistungen**, **Anfrage**, **Kontakt**).
- **Direktkontakt:** **Telefonnummer** in der Kopfzeile **oder** unmittelbar im sichtbaren **oberen Bereich** der Seite (Ziel: **ohne lange Suche** erreichbar — vgl. functional-map). Auf Mobilgeräten **anklickbar** (`tel:`).
- **Hauptbotschaft:** eine klare Überschrift + ein kurzer Untertitel (Nutzen, nicht Werbeblabla).
- **Region (kurz):** ein Satz oder Zeile zum **Schwerpunkt Berlin & Umland** und dazu, dass **Vor-Ort** und/oder **Büro** möglich sind — **ohne** falschen bundesweiten Eindruck (Wortlaut darf leicht variieren, Fokus muss klar sein).
- **Primärer Aufruf (CTA):** z. B. Button „Gutachten anfragen“ (führt zur Anfrage-Seite bzw. Formular).
- **Gleichwertiger zweiter Einstieg:** dieselbe Kopf-/Hero-Zone macht den **Anruf** sichtbar (nicht nur ein kleiner Link im Footer); **kein** Zwang, zuerst den Button „Anfragen“ zu nutzen.
- **Sekundär:** Link zu „Leistungen“ oder „So läuft’s ab“.
- **Vertrauen (kurz):** 2–4 knackige Punkte (z. B. Erfahrung, Qualifikation, regionale Nähe — nur was **wahr** ist).
- **Footer:** Kontakt, Impressum, Datenschutz.

## 4. Nutzeraktionen

| Aktion | Ergebnis |
|--------|----------|
| Klick „Gutachten anfragen“ (o. ä.) | Wechsel zur Anfrage-Seite (oder Anker zum Formular, je nach Informationsarchitektur) |
| Klick / Tap auf **Telefonnummer** | Startet Anruf auf dem Gerät (`tel:`) |
| Klick Navigation | Wechsel zu Leistungen, Kontakt, Anfrage, ggf. FAQ |
| Klick Impressum / Datenschutz | Öffnet die jeweilige rechtliche Seite |

## 5. Grenzfälle und Ausnahmen

- **Sehr kleines Display:** Navigation darf zu einem **Menü-Icon** (Hamburger) werden — **Telefon** soll in der mobilen Variante **trotzdem** ohne tiefe Menü-Tiefe erreichbar sein (z. B. Sticky-Leiste, Icon in der Kopfzeile, oder sichtbarer Eintrag im aufgeklappten Menü **oben** — genaue UX später).
- **Lange Firmennamen:** Logo und Titel umbrechen sauber, nichts abgeschnitten.
- **Keine echten Bilder in Phase 1:** Platzhalter-Grafiken sind in der Entwicklung ok, Spec bleibt gültig.

## 6. Abhängigkeiten

- Texte und echte **Zertifikats-/Qualifikationsangaben** kommen vom **Betrieb** (du bzw. Auftraggeber).
- Verlinkung zu **Impressum** und **Datenschutz** muss zu den Seiten aus der Feature-Spec „Kontakt & Rechtliches“ passen.
- **Rufnummer** muss mit der auf der **Kontakt-Seite** übereinstimmen (eine „Wahrheit“ für die Nummer).

## 7. Akzeptanzkriterien („fertig“ für diese Feature-Spec)

- [ ] Ein neuer Besucher versteht **innerhalb von etwa 10 Sekunden**, dass es um **Kfz-Gutachten** geht und dass der **Schwerpunkt Berlin & Umland** gemeint ist (ohne Täuschung über Reichweite).
- [ ] Der Weg zur **Anfrage** ist **maximal zwei Klicks** von der Startseite erreichbar.
- [ ] Die **Telefonnummer** ist von der Startseite aus **ohne Umweg** nutzbar (funktional gleichwertig zum Einstieg „Anfrage“; nicht nur im Footer versteckt).
- [ ] Footer-Links zu **Impressum** und **Datenschutz** sind vorhanden.

---

*Version: 1.1 — An global-spec & functional-map (Region, Telefon, Ton).*
