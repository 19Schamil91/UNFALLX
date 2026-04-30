# Funktionale Karte: UNFALLX

Bezogen auf die **öffentliche Webseite der Marke UNFALLX** beschreibt diese Datei **was** die Webseite aus Sicht der Nutzerinnen und Nutzer **kann** — **ohne** Programmiersprache, Datenbanken oder konkrete Buttons.

**Abgleich mit der Global Spec:** Geografie (**Berlin und Umland**), **Vor-Ort** und **Büro**, **Kommunikationston** (ruhig, sachlich, modern, menschlich; keine Angstkommunikation) sowie die **Priorität** (zuerst **qualifizierte Anfragen**, dann **Vertrauen/Image**) wirken auf **alle Wege und Texte** — hier nur auf **funktionaler** Ebene beschrieben.

## 1. Kernversprechen der Webseite

> „Ich verstehe nach einem Unfall schnell, was ein Kfz-Gutachten bringt — weiß, **ob ihr für meine Gegend und meine Situation** überhaupt der richtige Ansprechpartner seid — und kann in wenigen Minuten eine **seriöse Anfrage** stellen.“

## 2. Hauptwege (User Journeys)

### Weg A: „Ich will direkt anfragen“

1. Landet auf **Startseite** (oder direkt auf der **Anfrage**-Seite, falls verlinkt).
2. Liest **kurz** Vertrauenshinweise (Qualifikation, Erfahrung — Inhalte aus echten Betriebsdaten; **ohne** Druck-Rhetorik).
3. Optional: prüft in einem Satz **Region / Erreichbarkeit** (Berlin & Umland), damit die Erwartung zu **Vor-Ort** oder **Büro** passt.
4. Füllt das **Anfrageformular** aus und sendet ab.
5. Sieht **Bestätigung**, dass die Anfrage eingegangen ist, und **was als Nächstes** passiert (z. B. Rückmeldung, keine unrealistischen Zeitversprechen).

### Weg B: „Ich will erst verstehen, was ihr macht“

1. Liest **Leistungen** und den **typischen Ablauf** (einfache Sprache, sachlich).
2. Optional: **Häufige Fragen** oder Kurzinfos zum Gutachten (wenn ihr sie editorial pflegt — keine Pflicht für Version 1).
3. Versteht **für wen und wo** ihr tätig seid (Anschluss an Global Spec: **kein** Eindruck „bundesweit ohne Einschränkung“, wenn das nicht stimmt).
4. Wechselt zu Weg A (**Anfrage**).

### Weg C: „Ich brauche Kontakt, Standort oder nur Orientierung“

1. Findet **Kontakt** (Telefon, E-Mail, Adresse/Anfahrt — je nach realem Angebot).
2. Kann **Standort des Büros** und **Erreichbarkeit** (Region, Vor-Ort) einordnen.
3. Optional: **Impressum** und **Datenschutz** (Footer oder verlinkt).

### Weg D: „Ich bin unsicher, ob ich ein Gutachten brauche“ (kurz)

1. Startet oft auf der **Startseite** oder bei **Leistungen**.
2. Sucht **Klärung in wenigen Sätzen** („Wann lohnt sich ein Gutachten?“ — redaktionell, ohne Rechtsberatung).
3. Endet entweder bei **Anfrage** (Weg A) oder bei **Kontakt** (Weg C) — beides ist ein **Erfolg**, wenn die Erwartung **ehrlich** bleibt.

## 3. Funktionsliste (funktional, nicht technisch)

| Bereich | Funktion |
|---------|----------|
| **Orientierung** | Startseite mit klarer Botschaft und Wegweis zu **Anfrage** und **Leistungen** |
| **Region & Erreichbarkeit** | Verständliche Info: **Schwerpunkt Berlin & Umland**; **Vor-Ort-Termin** und/oder **Bürobesuch** möglich — ohne falsche Reichweiten-Erwartung |
| **Leistungen** | Erklärung der Gutachten-Leistungen und typischer Ablauf |
| **Anfrage** | Formular mit Pflichtfeldern, Absenden, Bestätigung nach Versand |
| **Vertrauen** | Darstellung von Qualifikation, Erfahrung, ggf. Referenzen (Text/Bild — redaktionell; Ton laut Global Spec) |
| **Recht & Transparenz** | Impressum, Datenschutzerklärung, erreichbar vom Footer und wo nötig beim Formular |
| **Navigation** | Menü oder klare Links zwischen den Hauptbereichen |

## 4. Situationen, die wir abdecken wollen

| Situation | Gewünschtes Verhalten |
|-----------|------------------------|
| Nutzer ist auf dem **Smartphone** | Inhalte lesbar, Formular ausfüllbar, keine winzigen Klickflächen |
| Nutzer kommt **außerhalb** von Berlin / üblichem Umland | **Ehrliche** Erwartung: klar kommunizieren, was möglich ist (z. B. „in erster Linie …“ oder Einzelfall — **kein** Versprechen, das der Betrieb nicht halten kann) |
| Nutzer **bricht Formular ab** | Kein Pflichtsystem für „Zwischenspeichern“ in Version 1; Seite bleibt bedienbar |
| Nutzer sendet **unvollständige** Daten | Validierung: fehlende Pflichtfelder werden **verständlich** markiert |
| Nutzer hat **kein JavaScript** (selten) | Grundlegende Nutzbarkeit: Formular-Konzept soll später technisch so gewählt werden, dass ein sinnvoller Fallback möglich ist *(Detail in Technical Spec, wenn ihr sie schreibt)* |
| **Spam** oder leere Massenanfragen | Mindestens einfacher Schutz (z. B. Honeypot oder Rate-Limit) — genaue Lösung später technisch festlegen |

## 5. Abhängigkeiten zwischen Bereichen

```text
Startseite ──► Leistungen
    │              │
    ├──► Region / Erreichbarkeit (auch auf Startseite oder Kontakt gebündelt möglich)
    │
    └──────► Anfrage ◄──── (Vertrauenselemente überall sinnvoll; Ton konsistent)
                │
                ▼
          Bestätigungsseite / Hinweis

Footer überall: Kontakt · Impressum · Datenschutz
```

## 6. Nicht in dieser funktionalen Karte

- Konkrete **Farben, Schriften, Komponentenbibliothek** (gehört zu Design-/AI-Regeln oder Technical Spec).
- **E-Mail-Server**, **Hosting** — später technisch.

---

*Version: 1.1 — An global-spec (Geografie, Ton, Priorität) angeglossen. Brücke zu den feature-spec-*.md Dateien.*
