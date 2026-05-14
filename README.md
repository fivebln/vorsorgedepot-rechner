# Altersvorsorgedepot-Rechner 2027 · Dein Finanzupdate

Lead-Generator und Beratungs-Rechner für das neue staatlich geförderte **Altersvorsorgedepot**, das ab 1. Januar 2027 die Riester-Rente ersetzt.

> **Stack:** Pure HTML/CSS/JS. Kein Build. Kein Server. Drei Dateien zum Deployen: `index.html`, `impressum.html`, `datenschutz.html` + Portrait.

---

## Projekt-Struktur

```
vorsorge depot/
├── index.html              ← Hauptseite (Rechner + Funnel)
├── impressum.html          ← Unterseite Impressum
├── datenschutz.html        ← Unterseite Datenschutz
├── portrait.jpg            ← Felix-Foto mit Petrol-Hintergrund
├── portrait-transparent.png ← Alternative ohne Hintergrund (Backup)
├── sm2x.jpg                ← Originalfoto (Backup)
├── README.md               ← Diese Datei
└── CALC_SPEC.md            ← Rechen-Spezifikation
```

---

## Schnellstart in VS Code (lokal)

1. Ordner `vorsorge depot` in VS Code öffnen.
2. Extension **Live Server** installieren (von Ritwick Dey).
3. Rechtsklick auf `index.html` → **Open with Live Server**.
4. Browser öffnet sich mit Auto-Reload bei jeder Änderung.

---

# 🚀 Go-Live in 4 Schritten

Du hast bereits **GitHub**, **Vercel** und **Formspree** Accounts. Hier ist der Workflow von leerem Account bis Live-Domain.

## Schritt 1 · Formspree konfigurieren (5 Min)

1. Login auf [formspree.io](https://formspree.io).
2. „**+ New Form**" klicken → Name z. B. `Vorsorgedepot-Rechner`.
3. Du bekommst eine URL der Form `https://formspree.io/f/XXXXXXXX`. **Diese ID kopieren.**
4. In `index.html` mit „Suchen & Ersetzen" (`Ctrl/Cmd + H`) ersetzen:
   ```
   Suchen:  https://formspree.io/f/DEIN-FORMSPREE-ID
   Ersetzen durch:  https://formspree.io/f/XXXXXXXX
   ```
5. Speichern.
6. **Wichtig:** Bei Formspree → „Form Settings" → **Notification Email** auf `vorsorgedepot@deinfinanzupdate.de` setzen.
7. Optional aber empfohlen: **Auftragsverarbeitungsvertrag (DPA)** mit Formspree abschließen — in Formspree unter Account → „Compliance" → „DPA". Ohne DPA ist die DSGVO-Konformität wackelig.

## Schritt 2 · GitHub-Repo anlegen (5 Min)

1. Auf [github.com](https://github.com) → „**New repository**".
2. Name: `vorsorgedepot-rechner` (oder beliebig). Visibility: **Privat** (du willst nicht, dass jemand deinen Code forkt).
3. Lokal in VS Code (oder über die GitHub-Desktop-App):
   ```bash
   cd "C:\Users\GilMiguel\Desktop\vorsorge depot"
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/DEIN-USERNAME/vorsorgedepot-rechner.git
   git push -u origin main
   ```
4. Falls du Git noch nie benutzt hast: Stattdessen einfach **GitHub Desktop** verwenden (download.github.com) — du ziehst den Ordner per Drag & Drop rein, klickst „Publish repository", fertig.

## Schritt 3 · Vercel deployen (3 Min)

1. Login auf [vercel.com](https://vercel.com).
2. „**Add New… → Project**".
3. „**Import Git Repository**" → GitHub verbinden (falls noch nicht geschehen) → das gerade erstellte Repo auswählen.
4. **Framework Preset:** „Other".
5. **Root Directory:** `./` (Standard).
6. **Build Settings:** alles leer lassen.
7. „**Deploy**" klicken.
8. Nach ~30 Sekunden ist die Seite live unter `https://vorsorgedepot-rechner.vercel.app` (oder ähnlicher Vercel-Subdomain).

## Schritt 4 · Eigene Domain verbinden (optional, 5 Min)

Falls du eine eigene Domain hast (z. B. `vorsorgedepot.deinfinanzupdate.de` oder eine neue):

1. In Vercel: Projekt → „**Settings**" → „**Domains**".
2. Domain eintragen → Vercel zeigt dir die nötigen DNS-Einträge (meist ein `CNAME` auf `cname.vercel-dns.com`).
3. Bei deinem Domain-Anbieter (Strato, IONOS, GoDaddy …) den DNS-Record eintragen.
4. Nach 5–60 Minuten ist die Domain live mit automatischem SSL-Zertifikat.

**Pro-Tipp:** Wenn du eine Subdomain unter `deinfinanzupdate.de` nutzen willst (z. B. `vorsorgedepot.deinfinanzupdate.de`), beim Domain-Anbieter einen `CNAME`-Eintrag setzen:
```
Name:   vorsorgedepot
Type:   CNAME
Value:  cname.vercel-dns.com
TTL:    Auto
```

---

## ✅ Was bereits fertig ist

| Bereich | Status |
|---|---|
| Vollständiger Berechnungsalgorithmus (Zulagen, Steuervorteil, Endkapital, Auszahlplan) | ✓ |
| 2-Ebenen-Funnel: Free-Rechner → Lead-Gate → Detail-Auswertung | ✓ |
| Über-mich-Sektion mit echtem Portrait und Petrol-Hintergrund | ✓ |
| 6 Kundenstimmen + Trust-Bar (Google 4,8/5 + Geprüfter Vermittler) | ✓ |
| Outlook-Buchung an 3 Stellen integriert | ✓ |
| Impressum als separate Seite mit § 34d/§ 34f, IHK-Berlin, Bezirksamt Lichtenberg | ✓ |
| Datenschutzerklärung als separate Seite (8 Abschnitte DSGVO) | ✓ |
| YouTube, Google-Reviews, Telefon `+49 176 6312 9196` verlinkt | ✓ |
| Mobile-first responsive | ✓ |
| 14 Unit-Tests der Berechnungslogik (`test_calc.js`) — alle grün | ✓ |
| Disclaimer & rechtliche Hinweise | ✓ |

## ❓ Was ich noch von dir brauche

Damit der Live-Gang glatt läuft, gib mir bitte folgende Infos zurück oder erledige sie selbst:

### Pflicht (für Live-Gang)

1. **Formspree-ID** — sobald du das Formular angelegt hast, schick mir die ID (oder ersetze sie selbst nach Schritt 1 oben).
2. **Wunsch-Domain** — soll die Seite unter `vorsorgedepot-rechner.vercel.app` (Vercel-Subdomain) oder einer eigenen Domain laufen? Falls eigene Domain: welche?
3. **Compliance-Check tecis** — bitte intern bestätigen lassen, dass die Seite unter deinem Namen als selbstständiger tecis-Berater so live gehen darf. Der Outlook-Buchungslink zeigt bereits auf `@tecis.de`.

### Optional, aber empfohlen

4. **Berufshaftpflicht-Versicherung** — Name des Versicherers + Geltungsbereich (EU/Welt). Sollte ins Impressum, ist Best Practice für Versicherungsvermittler.
5. **Steuernummer / USt-ID** — falls du als Kleinunternehmer firmierst, nicht zwingend; ansonsten Pflicht im Impressum.
6. **Datenschutz: AVV mit Formspree** — innerhalb von Formspree → Compliance → DPA abschließen (kostenfrei).
7. **Datenschutzbeauftragter** — bei mehr als 20 Mitarbeitern oder bestimmten Verarbeitungen Pflicht. Bei dir als Einzelperson nicht erforderlich.
8. ~~**Google Analytics**~~ ✓ Cookie-Banner + GA4-Hooks bereits eingebaut. Der Spezialist muss am Samstag nur noch die Measurement-ID einsetzen (siehe Briefing-Abschnitt unten).
9. ~~**Open-Graph-Bild**~~ ✓ `og-image.jpg` (1200×630) wurde generiert und ist in allen drei HTML-Dateien als `og:image` referenziert. **Wichtig:** Nach dem Vercel-Deploy musst du in allen drei HTML-Dateien `https://DEINE-DOMAIN.vercel.app/` durch die echte Vercel-URL ersetzen — sonst sehen Social-Media-Crawler das Bild nicht.

---

---

# 📊 Briefing für den Google-Analytics-Spezialisten (Samstag)

Die komplette technische Infrastruktur ist bereits eingebaut. Der Spezialist muss nur zwei Dinge tun:

## Schritt 1: GA4 Measurement-ID einsetzen

In **allen drei HTML-Dateien** (`index.html`, `impressum.html`, `datenschutz.html`) gibt es genau eine Stelle:

```js
const GA_MEASUREMENT_ID = 'G-XXXXXXXXXX';  // ← HIER ECHTE ID EINFÜGEN
```

Diese durch die echte Property-ID aus GA4 ersetzen (Format `G-` plus 10 Zeichen).
Mit „Suchen &amp; Ersetzen" über alle drei Dateien geht das in 5 Sekunden.

## Schritt 2 (optional): Custom Events

Sinnvolle Custom-Events sind in den HTML-Hooks bereits identifiziert und im Code kommentiert. Der Spezialist muss sie nur über `gtag('event', ...)` instrumentieren, z. B. nach dem Lead-Submit in `index.html`:

```js
// Beispiel: nach erfolgreichem Lead-Submit
if (window.gtag) {
  gtag('event', 'lead_unlocked', {
    event_category: 'engagement',
    event_label: 'Detailauswertung freigeschaltet'
  });
}
```

Empfohlene Events zum Tracken:
- `lead_unlocked` — Klick auf „Detailauswertung freischalten"
- `contact_submit` — Kontaktformular abgeschickt
- `booking_click` — Klick auf Outlook-Termin-Buchung
- `phone_click` — Klick auf Telefonnummer
- `rechner_interact` — Erste Slider-Bewegung (Bounce-Erkennung)

## Was bereits drin ist (vom Spezialisten nicht mehr nötig)

| Komponente | Status |
|---|---|
| Cookie-Consent-Banner (Petrol+Mint, responsive) | ✓ |
| LocalStorage-Persistenz (Schlüssel `vd-consent-v1`) | ✓ |
| Conditional Loading: GA wird NUR nach Einwilligung geladen | ✓ |
| IP-Anonymisierung (`anonymize_ip: true`) | ✓ |
| Default Consent State: denied (DSGVO-konform) | ✓ |
| Opt-Out-Button in Datenschutzerklärung (Abschnitt 6) | ✓ |
| GA-Klauseln in Datenschutzerklärung (DSGVO Art. 6 Abs. 1 lit. a, § 25 TDDDG) | ✓ |
| Referenzen auf Google-DPA / Privacy Framework | ✓ |
| Hinweis auf Google-Browser-Add-On für Opt-Out | ✓ |

## Konsens-Architektur (für Spezialisten zum Nachvollziehen)

```
Erstbesuch
   │
   ▼
[Cookie-Banner zeigt sich nach 800ms]
   │
   ├── User klickt "Akzeptieren"
   │      → localStorage.setItem('vd-consent-v1', 'accepted')
   │      → loadGoogleAnalytics() → gtag.js wird geladen
   │      → gtag('config', GA_ID, {anonymize_ip: true})
   │
   └── User klickt "Nur Notwendige"
          → localStorage.setItem('vd-consent-v1', 'rejected')
          → GA wird NICHT geladen
          → keine weiteren Requests an googletagmanager.com

Folgebesuche
   │
   ▼
[Banner bleibt versteckt, Entscheidung wird respektiert]
   │
   └── Falls 'accepted' gespeichert: GA wird sofort geladen
```

## Optional fortgeschritten: Consent Mode v2

Falls der Spezialist **Google Consent Mode v2** für besseres Conversion-Tracking nutzen möchte (empfohlen für Google Ads-Kampagnen), kann er den `gtag('consent', 'default', ...)`-Aufruf vor dem ersten `gtag('config', ...)` ergänzen. Aktuell ist Consent Mode bewusst nicht aktiviert, da ohne Werbekampagnen nicht erforderlich.

---

## Datei-Anpassungen, die du eigenständig machen kannst

| Anpassung | Wo |
|---|---|
| Telefonnummer ändern | Suchen-&-Ersetzen `+4917663129196` und `+49 176 6312 9196` in allen 3 HTML-Dateien |
| E-Mail-Adresse ändern | Suchen-&-Ersetzen `vorsorgedepot@deinfinanzupdate.de` in allen 3 HTML-Dateien |
| Adresse ändern | Suchen-&-Ersetzen `Kurfürstendamm 194` in allen 3 HTML-Dateien |
| Portrait austauschen | `portrait.jpg` durch neues Foto ersetzen (gleichen Dateinamen verwenden) |
| Testimonials anpassen | In `index.html` nach `<!-- Testimonial 1 -->` suchen, Texte editieren |

---

## Datenschutz / DSGVO – Wichtige Hinweise

- Es werden **keine Cookies** gesetzt → **kein Cookie-Banner** erforderlich.
- Es werden **keine Tracker** (Google Analytics, Meta Pixel etc.) eingebunden. Wenn du sie später hinzufügst, brauchst du zwingend einen Cookie-Consent-Banner.
- **Formspree** und **Vercel** sind in der Datenschutzerklärung bereits erwähnt — DPAs musst du in deren jeweiligen Account-Settings abschließen.
- Die DSGVO-Einwilligungs-Checkbox im Kontaktformular ist implementiert und Pflicht.

---

## Technischer Hintergrund

| Komponente | Quelle |
|---|---|
| Tailwind CSS 3 (JIT) | `cdn.tailwindcss.com` |
| Chart.js 4.4 | `cdn.jsdelivr.net/npm/chart.js` |
| Inter + Playfair Display | Google Fonts |
| Background-Removal (Portrait) | `rembg` mit u2netp-Modell (vorab gemacht) |

**Performance:** index.html ~52 KB unkomprimiert. Drei externe CDN-Requests. First-Paint < 1 s. Lighthouse-Performance erwartet > 90/100.

**Browser-Support:** Alle modernen Browser (Chrome 90+, Firefox 88+, Safari 14+, Edge 90+). IE11 nicht unterstützt (irrelevant).

---

## Roadmap-Ideen (V2)

- [ ] PDF-Export der Detailauswertung mit Branding (`html2pdf.js`)
- [ ] A/B-Test verschiedener Lead-Gate-Wordings via Vercel Edge Config
- [ ] CRM-Anbindung (HubSpot, Pipedrive) via Zapier-Webhook auf Formspree-Submit
- [ ] Mehrsprachigkeit (EN für expat-affine Zielgruppe in Berlin)
- [ ] Server-Side-Rendering / Astro-Migration für besseres SEO und Open-Graph-Sharing

---

## Lizenz

Persönliches Tool für Felix Kropp · Dein Finanzupdate. Bei Weitergabe an Dritte bitte Rücksprache.
