# Feature-Spezifikation: Kontakt, Impressum, Datenschutz

**Abgleich:** `functional-map.md` (**Telefon** als gleichwertiger Erstkontakt; **Region** Berlin & Umland, Vor-Ort/Büro). `global-spec.md` (rechtlicher Rahmen DACH/DE).

## 1. Zweck

- **Kontakt:** zentrale Stelle für **Telefon**, **E-Mail**, **Adresse** und Einordnung **Erreichbarkeit** (**Schwerpunkt Berlin & Umland**; **Vor-Ort-Termine** und/oder **Bürobesuch** — inhaltlich klar, Formulierung darf leicht von anderen Seiten abweichen).
- **Impressum:** **Pflicht** für geschäftsmäßige Webseiten in Deutschland (rechtliche Pflichtangaben).
- **Datenschutz:** **Transparenz**, wie personenbezogene Daten verarbeitet werden — **Pflicht**, sobald z. B. ein Kontaktformular Daten speichert oder per E-Mail versendet.

> **Hinweis:** Rechtstexte müssen vom **Betrieb** geprüft oder durch **Fachperson (Recht)** erstellt werden. Die Spec beschreibt **was** vorhanden sein muss, **keine** fertigen Rechtstexte.

## 2. Nutzer und Kontext

- Nutzer sucht **Telefonnummer** (häufig **sofort** nach Unfall) oder **Adresse** fürs Büro.
- Behörden, Partner oder skeptische Besucher prüfen **Impressum**.

## 3. Sichtbare Inhalte

### 3.1 Kontakt-Seite (oder Bereich)

- Firmenname / Markenauftritt (**UNFALLX** wie im übrigen Auftritt)
- **Telefon** — **prominent** (nicht nur Kleingedrucktes); auf Mobilgeräten **anklickbar** (`tel:`)
- E-Mail (klickbar `mailto:`)
- Vollständige Postadresse (Büro, Anfahrt — falls Besuche / Termine am Ort)
- Kurzblock **Einzugsgebiet / Erreichbarkeit:** Berlin & Umland; Vor-Ort möglich; Bürotermin — **ehrlich**, ohne überzogene Reichweite
- Optional: Öffnungszeiten, Anfahrt (Karte optional, später)

### 3.2 Impressum

- Alle **gesetzlich erforderlichen** Angaben für die jeweilige Rechtsform (GmbH, Einzelunternehmen, Freiberufler … — **vom Betrieb zu klären**).
- Kontakt für **rechtliche** Anfragen (z. B. E-Mail an Inhaber:in oder Geschäftsführung, je nach Vorgabe).

### 3.3 Datenschutzerklärung

- **Verantwortlicher**
- **Zwecke** der Verarbeitung (z. B. Bearbeitung von Anfragen über das Formular)
- **Speicherdauer** (sofern bekannt / oder Verweis auf Löschkonzept)
- **Rechte** der Betroffenen (Auskunft, Löschung, … — übliche Struktur)
- Bei Nutzung von **Drittanbietern** (Hosting, Analytics, E-Mail-Versand): später im Text ergänzen, sobald Technik steht

## 4. Nutzeraktionen

| Aktion | Ergebnis |
|--------|----------|
| Klick „Impressum“ / „Datenschutz“ im Footer | Öffnet die jeweilige Seite |
| Klick Telefon / E-Mail | Standard-Verhalten des Geräts (Anruf / Mail-Programm) |

## 5. Grenzfälle und Ausnahmen

- **Mehrere Standorte:** klar strukturieren, welcher Standort für welche Region zuständig ist (falls relevant).
- **Formular + Datenschutz:** die Datenschutzerklärung muss die **Formular-Datenverarbeitung** abdecken, sobald das Formular live geht.
- **Nur Telefon, kein Formular:** Kontaktseite muss die **Nummer** so zeigen, dass sie auch **ohne** vorherige Navigation von anderen Seiten **direkt** nutzbar ist, wenn Nutzer per Link/Titel hier landen.

## 6. Abhängigkeiten

- **Anfrage-Feature:** Checkbox im Formular verlinkt hierher (Datenschutz).
- Globale Navigation / Footer: **immer** erreichbar (außer in Sonderfällen wie Druck-Layout — optional).
- **Telefonnummer** einheitlich mit **Startseite** und **Leistungen** (gleiche Ziffern).

## 7. Akzeptanzkriterien

- [ ] **Impressum** ist eine eigene Seite (oder klar eigener Abschnitt) und vom **Footer jeder Hauptseite** erreichbar.
- [ ] **Datenschutz** ebenso erreichbar.
- [ ] **Kontakt** enthält **Telefon** und mindestens **eine** weitere Rückmeldemöglichkeit (E-Mail und/oder Adresse, je nach Betrieb) — **Telefon** ist **prominent** sichtbar.
- [ ] **Region / Erreichbarkeit** (Berlin & Umland, Vor-Ort/Büro) ist auf der Kontakt-Seite **verständlich** beschrieben.
- [ ] Keine toten Links von der Checkbox im Formular zur Datenschutzerklärung.

---

*Version: 1.1 — Telefon-Prominenz, Region, konsistente Rufnummer.*
