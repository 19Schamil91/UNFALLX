# Funktionale Karte: UNFALLX

Bezogen auf die **öffentliche Webseite der Marke UNFALLX** beschreibt diese Datei **was** die Webseite aus Sicht der Nutzerinnen und Nutzer **kann** — **ohne** Programmiersprache, Datenbanken oder konkrete Buttons.

**Abgleich mit der Global Spec:** Geografie (**Berlin und Umland**), **Vor-Ort** und **Büro**, **Kommunikationston** (ruhig, sachlich, modern, menschlich; keine Angstkommunikation) sowie die **Priorität** (zuerst **qualifizierte Anfragen**, dann **Vertrauen/Image**) wirken auf **alle Wege und Texte** — hier nur auf **funktionaler** Ebene beschrieben. *(Die Global Spec bleibt die ausführlichere Quelle; diese Karte soll auch **für sich** lesbar bleiben.)*

## 1. Kernversprechen der Webseite

> „Ich verstehe nach einem Unfall schnell, was ein Kfz-Gutachten bringt — weiß, **ob ihr für meine Gegend und meine Situation** überhaupt der richtige Ansprechpartner seid — und kann in wenigen Minuten eine **seriöse Anfrage** stellen **oder direkt anrufen**.“

## 2. Qualifizierte Anfragen und Kontaktwege (Leitidee)

### 2.1 Was „qualifiziert“ hier funktional heißt

Ziel ist **nicht** möglichst viele anonyme oder leere Kontakte, sondern **brauchbare** Erstkontakte: **lieber weniger, aber nutzbar** für den Gutachter.

**Minimum, das der Nutzer grob mitliefern soll** (über Formular **und/oder** Gesprächsvorbereitung):

- **Unfall / Schaden** zumindest in Kurzform (was ist passiert, grobe Einordnung),
- **Fahrzeug** grob (z. B. Marke, Kennzeichen — wie in der Feature-Spec zur Anfrage konkretisiert),
- **mindestens eine Kontaktmöglichkeit** (z. B. Telefon und/oder E-Mail).

Die **konkreten Felder, Pflichtregeln und Validierung** stehen in **`feature-spec-anfrage-gutachten.md`**. Diese Karte definiert nur die **funktionale Erwartung**: ohne diese Grobinformationen zählt eine Anfrage **inhaltlich** nicht als „qualifiziert“ im Sinne der Global Spec.

### 2.2 Telefon / direkter Kontakt — gleichwertig zum Formular

Viele Nutzerinnen und Nutzer sind nach einem Unfall **gestresst** oder unter **Zeitdruck** und wollen **sofort telefonieren**, statt ein Formular zu suchen oder auszufüllen.

**Funktional gilt:** Der **Anruf** ist ein **gleichwertiger** Erstkontaktweg zur **schriftlichen Anfrage** — kein „Nebenweg“ nur im Footer. Die Webseite soll **ohne lange Suche** eine **klare Rufnummer** ermöglichen (z. B. sichtbar auf der Startseite und/oder in der Navigation — **genaue Platzierung** ist später UX/Design; hier nur das **Ziel**: **schnell erreichbar**, auf dem Smartphone **anklickbar**).

---

## 3. Hauptwege (User Journeys)

### Weg A: „Ich will direkt anfragen“

1. Landet auf **Startseite** (oder direkt auf der **Anfrage**-Seite, falls verlinkt).
2. Liest **kurz** Vertrauenshinweise (Qualifikation, Erfahrung — Inhalte aus echten Betriebsdaten; **ohne** Druck-Rhetorik).
3. Optional: prüft in einem Satz **Region / Erreichbarkeit** (Berlin & Umland), damit die Erwartung zu **Vor-Ort** oder **Büro** passt.
4. Entscheidet sich für **Formular** **oder** für **direkten Anruf** (beides gleichwertig sinnvoll erreichbar).
5. **Formular:** ausfüllen, absenden, **Bestätigung** mit realistischem Hinweis aufs nächste Vorgehen. **Telefon:** Gespräch — die Webseite liefert nur den **Zugang** zur Nummer, keinen Anruf im Browser.

### Weg B: „Ich will erst verstehen, was ihr macht“

1. Liest **Leistungen** und den **typischen Ablauf** (einfache Sprache, sachlich).
2. Optional: **Häufige Fragen** oder Kurzinfos zum Gutachten (wenn ihr sie editorial pflegt — keine Pflicht für Version 1).
3. Versteht **für wen und wo** ihr tätig seid (**Schwerpunkt Berlin & Umland**; Formulierungen dürfen **leicht variieren**, solange der Fokus **klar** bleibt und **kein** falscher „bundesweit ohne Einschränkung“-Eindruck entsteht).
4. Wechselt zu **Weg A** (Formular oder Telefon).

### Weg C: „Ich brauche Kontakt, Standort oder nur Orientierung“

1. Findet **Kontakt** (Telefon, E-Mail, Adresse/Anfahrt — je nach realem Angebot) **schnell**.
2. Kann **Standort des Büros** und **Erreichbarkeit** (Region, Vor-Ort) einordnen.
3. Optional: **Impressum** und **Datenschutz** (Footer oder verlinkt).

### Weg D: „Ich bin unsicher, ob ich ein Gutachten brauche“ (kurz)

1. Startet oft auf der **Startseite** oder bei **Leistungen**.
2. Sucht **Klärung in wenigen Sätzen** („Wann lohnt sich ein Gutachten?“ — redaktionell, ohne Rechtsberatung).
3. Endet bei **Anfrage** (Weg A), **Telefon** (Weg A/C) oder **Kontakt** (Weg C) — **Erfolg**, wenn die Erwartung **ehrlich** bleibt.

## 4. Funktionsliste (funktional, nicht technisch)

| Bereich | Funktion |
|---------|----------|
| **Orientierung** | Startseite mit klarer Botschaft und Wegweis zu **Anfrage**, **Kontakt/Telefon** und **Leistungen** |
| **Region & Erreichbarkeit** | Verständliche Info: **Schwerpunkt Berlin & Umland**; **Vor-Ort-Termin** und/oder **Bürobesuch** möglich — ohne falsche Reichweiten-Erwartung; **Wortlaute dürfen leicht variieren**, wenn der Schwerpunkt klar bleibt |
| **Leistungen** | Erklärung der Gutachten-Leistungen und typischer Ablauf |
| **Anfrage (schriftlich)** | Formular mit Pflichtfeldern, Absenden, Bestätigung nach Versand |
| **Direktkontakt (Telefon)** | Rufnummer **prominent genug**, dass sie **ohne Umweg** nach dem Öffnen der Seite nutzbar ist; auf Mobilgeräten **anklickbar**; **gleichwertig** zur schriftlichen Anfrage als Erstkontakt |
| **Vertrauen** | Darstellung von Qualifikation, Erfahrung, ggf. Referenzen (Text/Bild — redaktionell; Ton laut Global Spec) |
| **Recht & Transparenz** | Impressum, Datenschutzerklärung, erreichbar vom Footer und wo nötig beim Formular |
| **Navigation** | Menü oder klare Links zwischen den Hauptbereichen |

## 5. Situationen, die wir abdecken wollen

| Situation | Gewünschtes Verhalten |
|-----------|------------------------|
| Nutzer ist auf dem **Smartphone** | Inhalte lesbar, Formular ausfüllbar, **Telefon mit einem Tap** startbar, keine winzigen Klickflächen |
| Nutzer will **sofort telefonieren** (Stress, Eile, Unsicherheit) | Rufnummer **ohne lange Suche**; **kein** Zwang, zuerst ein Formular zu „finden“ |
| Nutzer ist **gestresst** oder hat **wenig Zeit** | Kurze, klare Texte; **wenig** Pflicht-Hürden **vor** dem Wesentlichen (Orientierung oder Kontakt) |
| Nutzer wechselt zwischen **Lesen** und **Anruf** | Beides **ohne Umweg** möglich (z. B. nach Leistungs-Text wieder schnell Telefon) |
| Nutzer kommt **außerhalb** von Berlin / üblichem Umland | **Ehrliche** Erwartung: klar kommunizieren, was möglich ist — **kein** Versprechen, das der Betrieb nicht halten kann |
| Nutzer **bricht Formular ab** | Kein Pflichtsystem für „Zwischenspeichern“ in Version 1; Seite bleibt bedienbar; **Telefon** bleibt Alternative |
| Nutzer sendet **unvollständige** Daten | Validierung: fehlende Pflichtfelder werden **verständlich** markiert |
| Nutzer hat **kein JavaScript** (selten) | Grundlegende Nutzbarkeit: Formular-Konzept soll später technisch so gewählt werden, dass ein sinnvoller Fallback möglich ist *(Detail in Technical Spec, wenn ihr sie schreibt)* |
| **Spam** oder leere Massenanfragen | Mindestens einfacher Schutz (z. B. Honeypot oder Rate-Limit) — genaue Lösung später technisch festlegen |

## 6. Abhängigkeiten zwischen Bereichen

```text
Startseite ──┬──► Kontakt / Telefon (gleichwertiger Erstkontakt)
             ├──► Leistungen
             │         │
             ├──► Region / Erreichbarkeit (Startseite, Kontakt o. ä. gebündelt möglich)
             │
             └──────► Anfrage (Formular)
                          │
                          ▼
                    Bestätigungsseite / Hinweis

Footer überall: Kontakt · Impressum · Datenschutz
```

## 7. Nicht in dieser funktionalen Karte

- Konkrete **Farben, Schriften, Komponentenbibliothek** (gehört zu Design-/AI-Regeln oder Technical Spec).
- **E-Mail-Server**, **Hosting** — später technisch.

---

*Version: 1.2 — Qualifizierte Anfragen explizit; Telefon gleichwertig; Situationen erweitert; Region pragmatisch (klarer Fokus, Wortlaut darf variieren).*
