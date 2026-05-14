# Altersvorsorgedepot 2027 – Berechnungs-Spezifikation

> Stand: Mai 2026. Gesetz vom Bundestag am 27.03.2026 beschlossen, vom Bundesrat am 08.05.2026 bestätigt. Inkrafttreten: 01.01.2027.
> Quellen: Bundesfinanzministerium, justETF, Württembergische, finanzen.net, LV1871. Alle Werte sind nach besten Wissen recherchiert – bei Produktivnutzung gegen finalen Gesetzestext prüfen.

## 1. Förderkreis

- Alle Pflichtversicherten der GRV (Angestellte, Beamte, rentenversicherungspflichtige Selbstständige)
- **Neu**: Alle weiteren Selbstständigen, Freiberufler, Gewerbetreibende (unabhängig von GRV-Pflicht)
- Mindestalter: 18 Jahre

## 2. Beitrags-Eckdaten

| Kennzahl | Wert |
|---|---|
| Maximaler Jahresbeitrag (einzahlbar) | 6.840 € |
| Förderwirksamer Eigenbeitrag (Höchstbetrag) | 1.800 € |
| Sockelbetrag (Mindestbeitrag für volle Förderung) | 120 € / Jahr (analog Riester) |

## 3. Grundzulage (Staffel)

```
Stufe 1: 0 € – 360 €    → 50 % Zulage   → max. 180 €
Stufe 2: 361 € – 1.800 € → 25 % Zulage   → max. 360 €
                            ───────────────────────
Maximale Grundzulage:                      540 € / Jahr
```

### Berechnungsformel (JS)

```javascript
function calcGrundzulage(eigenbeitrag) {
  const stufe1 = Math.min(eigenbeitrag, 360) * 0.50;
  const stufe2 = Math.max(0, Math.min(eigenbeitrag, 1800) - 360) * 0.25;
  return Math.round((stufe1 + stufe2) * 100) / 100;
}
```

## 4. Kinderzulage

- 100 % Zulage auf bis zu 300 € Eigenbeitrag **pro Kind und Jahr**
- Max. 300 € pro Kind und Jahr
- Voraussetzung: Kindergeldbezug
- Kinderzulage **erhöht den Förderhöchstbetrag NICHT**, sondern ist on top

```javascript
function calcKinderzulage(anzahlKinder) {
  return anzahlKinder * 300;
}
```

## 5. Sonderausgabenabzug & Günstigerprüfung

- Eigenbeiträge + zustehende Zulagen können als Sonderausgaben in der Steuererklärung angesetzt werden
- Finanzamt führt automatisch **Günstigerprüfung** durch:
  - Variante A: Direktzulage(n)
  - Variante B: Steuerersparnis durch Sonderausgabenabzug
- Höherer Betrag wird gewährt

### Vereinfachte Formel (für Rechner)

```javascript
function calcSteuervorteil(eigenbeitrag, zulagen, grenzsteuersatz) {
  const sonderausgaben = Math.min(eigenbeitrag, 1800) + zulagen;
  const steuerErsparnisAbzug = sonderausgaben * grenzsteuersatz;
  // Günstigerprüfung
  return Math.max(zulagen, steuerErsparnisAbzug);
  // Der gewählte Variantenwert wird zusätzlich zum bereits geflossenen Zulagen-Cashflow gerechnet:
  // Effektiv = zulagen + max(0, steuerErsparnisAbzug - zulagen)
}
```

## 6. Anlage

- Direkt am Kapitalmarkt: ETFs, Fonds, Aktien (gemäß Anlagekatalog)
- **Keine Garantiepflicht** mehr (Unterschied zu Riester!)
- Steuerfreie Umschichtungen / Erträge in Ansparphase (EET-Prinzip)

## 7. Auszahlungsphase

- Frühestens ab 65 (Bestandsverträge ggf. 62)
- **30 % Einmalauszahlung** zum Rentenbeginn möglich (steuerpflichtig nachgelagert)
- Restliche 70 %: **Auszahlplan bis mindestens 85. Lebensjahr**
- **Keine lebenslange Verrentungspflicht** mehr (Hauptunterschied zu Riester)
- Nachgelagerte Besteuerung mit persönlichem Steuersatz in Rente

## 8. Riester-Bestandsschutz

- Vor 01.01.2027 abgeschlossene Riester-Verträge: Weiterführung mit alter Förderung möglich
- **Förderunschädlicher Übertrag** ins Altersvorsorgedepot ab 2027 möglich
- Beratungs-Trigger: Riester-Übertrag prüfen lassen

## 9. Endkapital-Berechnung (Ansparphase)

Annuität nachschüssig mit Zinseszins (jährliche Sparrate):

```javascript
function calcEndkapital(jahresbeitrag, jahre, renditeProzent) {
  const r = renditeProzent / 100;
  if (r === 0) return jahresbeitrag * jahre;
  return jahresbeitrag * ((Math.pow(1 + r, jahre) - 1) / r);
}
```

Für realistischere Modellierung mit monatlicher Sparrate und konservativen Kosten:

```javascript
function calcEndkapitalMonatlich(monatsrate, jahre, renditeProzent, ter = 0.002) {
  const rNet = (renditeProzent / 100) - ter; // TER-Abzug
  const monate = jahre * 12;
  const rMonat = rNet / 12;
  if (rMonat === 0) return monatsrate * monate;
  return monatsrate * ((Math.pow(1 + rMonat, monate) - 1) / rMonat);
}
```

## 10. Renditeannahmen (für UI-Slider)

| Szenario | Rendite p.a. |
|---|---|
| Konservativ | 4 % |
| Realistisch (Default) | 6 % |
| Chancenorientiert | 8 % |

Hinweis: MSCI World 30-Jahre-Durchschnitt liegt bei ~7-8 % nominal. Standard-Default: 6 % (konservativ-realistisch nach Inflation).

## 11. Test-Szenarien (für QA Zyklus 1)

| # | Profil | Erwartung |
|---|---|---|
| T1 | Single, 0 Kinder, 1.800 €/J Eigenbeitrag | Grundzulage = 540 €, gesamt geförderter Sparbetrag 2.340 €/J |
| T2 | Verheiratet, 2 Kinder, 1.800 €/J | Grundzulage 540 € + 600 € Kinderzulage = 1.140 € Zulagen |
| T3 | Geringverdiener, 1.800 €/J, GrSt 14 % | Zulage 540 € > Sonderausgabenabzug 1.800 × 0,14 = 252 € → Zulage gewinnt |
| T4 | Gutverdiener Single, 1.800 €/J, GrSt 42 % | Sonderausgabenabzug 1.800 × 0,42 = 756 € > Zulage 540 € → Abzug gewinnt, +216 € on top |
| T5 | 30 J. Sparzeit, 150 €/Monat, 6 % p.a. | Endkapital ≈ 142.000 € (Anhaltspunkt) |

## 12. Disclaimer-Wording (rechtlich)

> „Die hier dargestellte Berechnung ist eine unverbindliche Beispielprojektion auf Basis der zum Stichtag bekannten gesetzlichen Förderparameter des Altersvorsorgedepots. Sie stellt keine Anlageberatung, Steuerberatung oder Rechtsberatung dar. Tatsächliche Erträge unterliegen Kapitalmarktrisiken und können von der Projektion abweichen. Für eine individuelle Empfehlung ist ein persönliches Beratungsgespräch erforderlich."
