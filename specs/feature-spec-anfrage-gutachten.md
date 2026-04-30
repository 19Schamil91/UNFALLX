# Feature-Spezifikation: Gutachten-Anfrage (Formular)

## 1. Zweck

Interessenten können **strukturiert eine Anfrage** stellen. Das Büro erhält **alle nötigen Basisinfos**, um zurückzurufen oder zu mailen — **Ziel: Kundengewinnung** mit professionellem ersten Eindruck.

## 2. Nutzer und Kontext

- Nutzer will **schnell** fertig werden, aber genug Felder, dass das Büro den Fall **einordnen** kann.
- Datenschutz: Nutzer muss **informiert** sein, wozu die Daten dienen (Verweis auf Datenschutzerklärung).

## 3. Sichtbare Daten und Felder (Vorschlag Version 1)

**Pflichtfelder (inhaltlich):**

| Feld | Zweck |
|------|--------|
| Name | Ansprache |
| E-Mail **oder** Telefon (mindestens eines klar als Pflicht regeln) | Rückmeldung |
| Kurzbeschreibung des Schadens / Unfalls | Erste Einordnung |
| Einverständnis-Datenschutz | Checkbox mit Link zur Datenschutzerklärung |

**Optional:**

| Feld | Zweck |
|------|--------|
| Fahrzeug (Marke/Modell, Kennzeichen) | Vorbereitung Gutachten |
| Versicherung / Aktenzeichen | falls schon bekannt |
| Bevorzugte Kontaktzeit | Rückruf planen |

**Nach dem Absenden:**

- **Bestätigungsseite** oder klarer Hinweis auf derselben Seite: „Ihre Anfrage wurde gesendet.“
- **Erwartung setzen:** z. B. „Wir melden uns werktags innerhalb von 24–48 Stunden“ (Text muss zum echten Prozess passen).

## 4. Nutzeraktionen

| Aktion | Ergebnis |
|--------|----------|
| „Absenden“ mit gültigen Daten | Anfrage wird **übermittelt** (technisch: z. B. E-Mail an Büro oder Eintrag in System — *noch nicht festgelegt*) |
| „Absenden“ mit fehlenden Pflichtfeldern | **Hinweise** pro Feld, Formular wird nicht „still“ verworfen |
| Datenschutz-Checkbox nicht gesetzt | Absenden **nicht** möglich, Hinweis sichtbar |

## 5. Grenzfälle und Ausnahmen

- **Sehr lange Freitexte:** sinnvolle **Zeichenbegrenzung** mit Hinweis (z. B. 2000 Zeichen), damit Mails/Postfächer stabil bleiben.
- **Ungültige E-Mail:** Formatprüfung, verständliche Fehlermeldung.
- **Spam / Bots:** in der technischen Planung ein einfacher Schutz vorsehen (Details später).
- **Übermittlung fehlgeschlagen** (Serverfehler): **freundliche Fehlermeldung**, Vorschlag: „Bitte später erneut oder telefonisch kontaktieren“ + Anzeige der Büro-Nummer.

## 6. Abhängigkeiten

- **Impressum / Datenschutz** müssen existieren und verlinkbar sein.
- **Empfänger-Prozess** im Betrieb: Wer liest Anfragen? Das beeinflusst Texte auf der Bestätigungsseite — nicht Sache der Webseite allein, aber konsistent halten.

## 7. Akzeptanzkriterien

- [ ] Ohne Pflichtangaben **kein** erfolgreiches Absenden.
- [ ] Mit gültigen Pflichtangaben: Nutzer sieht **eindeutige Erfolgsbestätigung**.
- [ ] Datenschutz-Checkbox mit **funktionierendem Link** zur Datenschutzerklärung.
- [ ] Formular auf dem **Smartphone** ohne horizontales Scrollen nutzbar (normale Inhaltsbreite).
