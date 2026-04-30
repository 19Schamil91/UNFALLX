# Feature-Spezifikation: Startseite & erste Orientierung

## 1. Zweck

Die **Startseite** soll in wenigen Sekunden klar machen: **Wer** ist dieses Gutachten-Angebot, **wem** es hilft, und **was** der nächste sinnvolle Schritt ist (meist: **Anfrage** oder **Leistungen lesen**).

## 2. Nutzer und Kontext

- Nutzer kommen oft **emotional** oder **gestresst** nach einem Unfall — kurze Sätze, wenig Fachjargon.
- Viele Nutzer sind auf dem **Handy**.

## 3. Sichtbare Inhalte (redaktionell, Platzhalter erlaubt)

- **Kopfzeile:** Logo/Name des Betriebs, Navigation (Leistungen, Anfrage, Kontakt).
- **Hauptbotschaft:** eine klare Überschrift + ein kurzer Untertitel (Nutzen, nicht Werbeblabla).
- **Primärer Aufruf (Call-to-Action):** z. B. Button „Gutachten anfragen“.
- **Sekundär:** Link zu „Leistungen“ oder „So läuft’s ab“.
- **Vertrauen (kurz):** 2–4 knackige Punkte (z. B. Erfahrung, Unabhängigkeit, regionale Nähe — nur was **wahr** ist).
- **Footer:** Kontakt, Impressum, Datenschutz.

## 4. Nutzeraktionen

| Aktion | Ergebnis |
|--------|----------|
| Klick „Gutachten anfragen“ | Wechsel zur Anfrage-Seite (oder Anker zum Formular, je nach Informationsarchitektur) |
| Klick Navigation | Wechsel zu Leistungen, Kontakt, ggf. FAQ |
| Klick Impressum / Datenschutz | Öffnet die jeweilige rechtliche Seite |

## 5. Grenzfälle und Ausnahmen

- **Sehr kleines Display:** Navigation darf zu einem **Menü-Icon** (Hamburger) werden — Inhalte bleiben lesbar.
- **Lange Firmennamen:** Logo und Titel umbrechen sauber, nichts abgeschnitten.
- **Keine echten Bilder in Phase 1:** Platzhalter-Grafiken sind in der Entwicklung ok, Spec bleibt gültig.

## 6. Abhängigkeiten

- Texte und echte **Zertifikats-/Qualifikationsangaben** kommen vom **Auftraggeber / Betrieb** (du bzw. das Unternehmen).
- Verlinkung zu **Impressum** und **Datenschutz** muss zu den Seiten aus der Feature-Spec „Kontakt & Rechtliches“ passen.

## 7. Akzeptanzkriterien („fertig“ für diese Feature-Spec)

- [ ] Ein neuer Besucher versteht **innerhalb 10 Sekunden**, dass es um **Kfz-Gutachten** geht.
- [ ] Der Weg zur **Anfrage** ist **maximal zwei Klicks** von der Startseite erreichbar.
- [ ] Footer-Links zu **Impressum** und **Datenschutz** sind vorhanden.
