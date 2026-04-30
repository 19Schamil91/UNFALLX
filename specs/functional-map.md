# Funktionale Karte: UNFALLX

Bezogen auf die **öffentliche Webseite der Marke UNFALLX** beschreibt diese Datei **was** die Webseite aus Sicht der Nutzerinnen und Nutzer **kann** — **ohne** Programmiersprache, Datenbanken oder konkrete Buttons.

## 1. Kernversprechen der Webseite

> „Ich verstehe nach einem Unfall schnell, was ein Kfz-Gutachten bringt — und kann in wenigen Minuten eine **seriöse Anfrage** stellen.“

## 2. Hauptwege (User Journeys)

### Weg A: „Ich will direkt anfragen“

1. Landet auf Startseite (oder Anfrage-Seite).
2. Liest kurz Vertrauenshinweise (Zertifikate, Erfahrung — Inhalte folgen aus echten Betriebsdaten).
3. Füllt **Anfrageformular** aus und sendet ab.
4. Sieht **Bestätigung**, dass die Anfrage eingegangen ist, und was als Nächstes passiert.

### Weg B: „Ich will erst verstehen, was ihr macht“

1. Liest **Leistungen** und typische Abläufe (in einfacher Sprache).
2. Optional: **Häufige Fragen** oder Kurzinfos zu Gutachten.
3. Wechselt dann zu Weg A (Anfrage).

### Weg C: „Ich brauche nur Kontakt / Standort“

1. Findet **Kontakt** (Telefon, E-Mail, ggf. Adresse).
2. Optional: Link zu **Impressum** und **Datenschutz**.

## 3. Funktionsliste (funktional, nicht technisch)

| Bereich | Funktion |
|---------|----------|
| **Orientierung** | Startseite mit klarer Botschaft und Wegweis zu Anfrage und Leistungen |
| **Leistungen** | Erklärung der Gutachten-Leistungen und typischer Ablauf |
| **Anfrage** | Formular mit Pflichtfeldern, Absenden, Bestätigung nach Versand |
| **Vertrauen** | Darstellung von Qualifikation, Erfahrung, ggf. Referenzen (Text/Bild — redaktionell) |
| **Recht & Transparenz** | Impressum, Datenschutzerklärung, erreichbar vom Footer und wo nötig beim Formular |
| **Navigation** | Menü oder klare Links zwischen den Hauptbereichen |

## 4. Situationen, die wir abdecken wollen

| Situation | Gewünschtes Verhalten |
|-----------|------------------------|
| Nutzer ist auf dem **Smartphone** | Inhalte lesbar, Formular ausfüllbar, keine winzigen Klickflächen |
| Nutzer **bricht Formular ab** | Kein Pflichtsystem für „Zwischenspeichern“ in Version 1; Seite bleibt bedienbar |
| Nutzer sendet **unvollständige** Daten | Validierung: fehlende Pflichtfelder werden **verständlich** markiert |
| Nutzer hat **kein JavaScript** (selten) | Grundlegende Nutzbarkeit: Formular-Konzept soll später technisch so gewählt werden, dass ein sinnvoller Fallback möglich ist *(Detail in Technical Spec, wenn ihr sie schreibt)* |
| **Spam** oder leere Massenanfragen | Mindestens einfacher Schutz (z. B. Honeypot oder Rate-Limit) — genaue Lösung später technisch festlegen |

## 5. Abhängigkeiten zwischen Bereichen

```text
Startseite ──► Leistungen
    │              │
    └──────► Anfrage ◄──── (Vertrauenselemente überall sinnvoll einsetzbar)
                │
                ▼
          Bestätigungsseite / Hinweis

Footer überall: Kontakt · Impressum · Datenschutz
```

## 6. Nicht in dieser funktionalen Karte

- Konkrete **Farben, Schriften, Komponentenbibliothek** (gehört zu Design-/AI-Regeln oder Technical Spec).
- **E-Mail-Server**, **Hosting** — später technisch.

---

*Diese Karte ist die Brücke zwischen global-spec und den einzelnen feature-spec-*.md Dateien.*
