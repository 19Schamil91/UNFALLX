# Feature-Spezifikation: Gutachten-Anfrage (Formular)

**Abgleich:** `functional-map.md` §2 (*qualifizierte Anfragen*: lieber weniger, aber **Unfall grob**, **Fahrzeug grob**, **Kontakt**; Details hier). `global-spec.md` (Ton, keine unrealistischen Zeitversprechen).

## 1. Zweck

Interessenten können **strukturiert eine schriftliche Anfrage** stellen. Das Büro erhält **genug Basisinfos**, um den Fall **einzuordnen** und zurückzumelden — im Sinne **qualifizierter** Anfragen (siehe funktionale Karte), **nicht** möglichst vieler leerer Kontakte. **Ziel:** Kundengewinnung mit professionellem erstem Eindruck.

> **Hinweis:** Der **Anruf** bleibt ein gleichwertiger Weg (Startseite, Kontakt). Diese Spec betrifft nur das **Formular**.

## 2. Nutzer und Kontext

- Nutzer will **schnell** fertig werden, aber genug Felder, dass das Büro den Fall **einordnen** kann.
- Datenschutz: Nutzer muss **informiert** sein, wozu die Daten dienen (Verweis auf Datenschutzerklärung).

## 3. Sichtbare Daten und Felder (Vorschlag Version 1)

**Pflichtfelder (inhaltlich):**

| Feld | Zweck |
|------|--------|
| Name | Ansprache |
| E-Mail **und/oder** Telefon | Mindestens **eine** Rückmelde-Route klar als **Pflicht** regeln (z. B. „mindestens eines ausfüllen“ mit verständlicher Validierung) |
| Kurzbeschreibung des Schadens / Unfalls | Erste Einordnung (**qualifiziert**: grober Sachverhalt) |
| **Fahrzeug (grob)** | Mind. **Marke/Modell** **oder** **Kennzeichen** — **mindestens eine** dieser Angaben **Pflicht**, damit das Fahrzeug zuordenbar ist |
| Einverständnis-Datenschutz | Checkbox mit Link zur Datenschutzerklärung |

**Optional:**

| Feld | Zweck |
|------|--------|
| Versicherung / Aktenzeichen | falls schon bekannt |
| Bevorzugte Kontaktzeit | Rückruf planen |
| Weitere Details zum Fahrzeug | wenn Pflichtfeld nur Kennzeichen o. ä. war |

**Nach dem Absenden:**

- **Bestätigungsseite** oder klarer Hinweis auf derselben Seite: „Ihre Anfrage wurde gesendet.“
- **Erwartung setzen:** realistischer Hinweis auf Rückmeldung (z. B. Werktage — Text muss zum **echten** Prozess passen; **keine** unrealistischen Festversprechen, siehe Global Spec).

## 4. Nutzeraktionen

| Aktion | Ergebnis |
|--------|----------|
| „Absenden“ mit gültigen Daten | Anfrage wird **übermittelt** (technisch: z. B. E-Mail an Büro oder Eintrag in System — *noch nicht festgelegt*) |
| „Absenden“ mit fehlenden Pflichtfeldern | **Hinweise** pro Feld, Formular wird nicht „still“ verworfen |
| Datenschutz-Checkbox nicht gesetzt | Absenden **nicht** möglich, Hinweis sichtbar |

## 5. Grenzfälle und Ausnahmen

- **Sehr lange Freitexte:** sinnvolle **Zeichenbegrenzung** mit Hinweis (z. B. 2000 Zeichen), damit Mails/Postfächer stabil bleiben.
- **Ungültige E-Mail:** Formatprüfung, verständliche Fehlermeldung (nur wenn E-Mail angegeben).
- **Nur Telefon im Formular angegeben:** erlaubt, wenn so definiert — dann **keine** harte E-Mail-Pflicht.
- **Spam / Bots:** in der technischen Planung ein einfacher Schutz vorsehen (Details später).
- **Übermittlung fehlgeschlagen** (Serverfehler): **freundliche Fehlermeldung**, Vorschlag: „Bitte später erneut oder **telefonisch** kontaktieren“ + **Anzeige der Büro-Nummer** (gleicher Stand wie auf Startseite/Kontakt).

## 6. Abhängigkeiten

- **Impressum / Datenschutz** müssen existieren und verlinkbar sein.
- **Empfänger-Prozess** im Betrieb: Wer liest Anfragen? Beeinflusst Texte auf der Bestätigungsseite — konsistent halten.
- **Telefonnummer** auf der Fehler-/Fallback-Anzeige = dieselbe wie auf **Startseite** und **Kontakt**.

## 7. Akzeptanzkriterien

- [ ] Ohne Pflichtangaben (inkl. **Unfalltext**, **Fahrzeug grob**, **Kontaktkanal**, Datenschutz) **kein** erfolgreiches Absenden.
- [ ] Mit gültigen Pflichtangaben: Nutzer sieht **eindeutige Erfolgsbestätigung**.
- [ ] Datenschutz-Checkbox mit **funktionierendem Link** zur Datenschutzerklärung.
- [ ] Formular auf dem **Smartphone** ohne horizontales Scrollen nutzbar (normale Inhaltsbreite).
- [ ] Bei technischem Fehler: Nutzer sieht **Telefon** als Alternative.

---

*Version: 1.1 — Qualifizierte Anfrage (Fahrzeug-Pflicht grob); Abgleich Ton & Telefon-Fallback.*
