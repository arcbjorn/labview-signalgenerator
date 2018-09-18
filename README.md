# LabVIEW Signalgenerator

Universeller Signalgenerator für Test- und Simulationszwecke.

## Version
- LabVIEW 2017 (17.0)

## Funktionen

- Sinus, Rechteck, Dreieck, Sägezahn
- Beliebige Frequenz und Amplitude
- DC-Offset einstellbar
- Phase verschiebbar
- Rauschen hinzufügen
- Mehrkanal-Ausgabe

## VIs

### SigGen_Sine.vi
Generiert Sinus-Signal

**Eingänge:**
- Frequenz (Hz)
- Amplitude (V)
- Phase (Grad)
- Abtastrate (Hz)
- Anzahl Samples

**Ausgänge:**
- Waveform
- Array (Rohdaten)

### SigGen_Square.vi
Generiert Rechteck-Signal

**Eingänge:**
- Frequenz (Hz)
- Amplitude (V)
- Duty Cycle (%)
- Abtastrate (Hz)
- Anzahl Samples

**Ausgänge:**
- Waveform
- Array (Rohdaten)

### SigGen_Triangle.vi
Generiert Dreieck-Signal

**Eingänge:**
- Frequenz (Hz)
- Amplitude (V)
- Symmetrie (%)
- Abtastrate (Hz)
- Anzahl Samples

**Ausgänge:**
- Waveform
- Array (Rohdaten)

### SigGen_Sawtooth.vi
Generiert Sägezahn-Signal

**Eingänge:**
- Frequenz (Hz)
- Amplitude (V)
- Richtung (Aufsteigend/Absteigend)
- Abtastrate (Hz)
- Anzahl Samples

**Ausgänge:**
- Waveform
- Array (Rohdaten)

### SigGen_Noise.vi
Generiert Rausch-Signal

**Eingänge:**
- Rausch-Typ (Weiß/Rosa/Braun)
- Amplitude (V)
- Seed (für Reproduzierbarkeit)
- Abtastrate (Hz)
- Anzahl Samples

**Ausgänge:**
- Waveform
- Array (Rohdaten)

### SigGen_Arbitrary.vi
Generiert beliebiges Signal aus Formel

**Eingänge:**
- Formel (String)
- Parameter (Array)
- Zeitbereich (Start/Ende)
- Abtastrate (Hz)

**Ausgänge:**
- Waveform
- Array (Rohdaten)

### SigGen_MultiChannel.vi
Generiert mehrere Signale gleichzeitig

**Eingänge:**
- Kanal-Konfiguration (Cluster Array)
- Synchronisation (Boolean)
- Abtastrate (Hz)
- Dauer (s)

**Ausgänge:**
- Multichannel Waveform
- Kanal Arrays

## Signaltypen

### Sinus
```
y(t) = A × sin(2πft + φ) + DC

A  = Amplitude
f  = Frequenz
φ  = Phase
DC = Offset
```

### Rechteck
```
        ┌──┐   ┌──┐
        │  │   │  │
     ───┘  └───┘  └───

Duty Cycle: Verhältnis High/Periode
```

### Dreieck
```
       /\    /\
      /  \  /  \
     /    \/    \

Symmetrie: Position des Peaks
```

### Sägezahn
```
    /|  /|  /|
   / | / | / |
  /  |/  |/  |

Richtung: Aufsteigend/Absteigend
```

## Rauscharten

### Weißes Rauschen
- Gleichmäßiges Spektrum
- Alle Frequenzen gleich stark
- Verwendung: Systemanalyse, Tests

### Rosa Rauschen (1/f)
- -3 dB pro Oktave
- Natürlicher Klang
- Verwendung: Audio, Akustik

### Braunes Rauschen (1/f²)
- -6 dB pro Oktave
- Sehr tiefes Spektrum
- Verwendung: Entspannung, Simulation

## Abtastung

### Nyquist-Theorem
```
f_abtast ≥ 2 × f_max

Beispiel:
Signal: 1 kHz
Mindest-Abtastrate: 2 kHz
Empfohlen: 10 kHz (Oversampling)
```

### Aliasing vermeiden
- Mindestens 2× Nyquist-Frequenz
- Anti-Aliasing Filter verwenden
- Überabtastung (10×-20×)

## Anwendungen

### Elektronik-Tests
- Verstärker-Frequenzgang
- Filter-Charakteristik
- ADC/DAC Tests
- Impedanzmessung

### Signal-Simulation
- Sensorsignale
- Störsignale
- Modulierte Signale
- Burst-Signale

### Audio
- Tonprüfung
- Frequenzgang
- Verzerrungsmessung
- Kalibrierung

### Steuerungstechnik
- Sollwert-Vorgabe
- Rampen-Generator
- PWM-Simulation
- Testsequenzen

## Frequenzbereiche

| Bereich | Frequenz | Anwendung |
|---------|----------|-----------|
| Infra-Sound | < 20 Hz | Vibrationen, Erdbeben |
| Audio | 20 Hz - 20 kHz | Hörbereich |
| Ultraschall | > 20 kHz | Sonar, Medizin |
| RF | kHz - GHz | Funk, WLAN |

## Amplitude und Pegel

### Spannungspegel
```
dBV = 20 × log₁₀(V / 1V)

Beispiele:
1 V    = 0 dBV
10 V   = 20 dBV
0.1 V  = -20 dBV
```

### Leistungspegel
```
dBm = 10 × log₁₀(P / 1mW)

Beispiel:
1 mW  = 0 dBm
10 mW = 10 dBm
```

## Modulationsarten

### Amplitudenmodulation (AM)
```
y(t) = A × [1 + m × sin(2πf_mt)] × sin(2πf_ct)

m  = Modulationsgrad (0-1)
f_m = Modulationsfrequenz
f_c = Trägerfrequenz
```

### Frequenzmodulation (FM)
```
y(t) = A × sin(2πf_ct + β × sin(2πf_mt))

β = Modulationsindex
```

## Synchronisation

### Mehrkanal-Ausgabe
- Gemeinsamer Trigger
- Phasenbeziehung
- Gleichzeitige Ausgabe

### Externe Triggerung
- Steigende/Fallende Flanke
- Level-Trigger
- Gate-Modus

## Performance

- **Erzeugungsrate**: > 1 MS/s pro Kanal
- **Frequenzgenauigkeit**: ± 0.01%
- **Amplitudengenauigkeit**: ± 0.1%
- **THD**: < 0.05% @ 1 kHz
- **SNR**: > 90 dB

## Ausgabeformate

### Waveform
- Zeit-gekoppelt
- Metadaten enthalten
- Plot-fähig
- Standard LabVIEW-Typ

### Array
- Rohdaten
- Schneller Zugriff
- Weiterverarbeitung
- Export-fähig

### Datei-Export
- TDMS Format
- CSV
- WAV (Audio)
- Binary

## Systemanforderungen

- LabVIEW 2017 oder höher
- Min. 4 GB RAM
- Windows 7/8/10
- Optional: DAQ-Hardware für Ausgabe

## Einschränkungen

- Max. Frequenz: f_abtast / 2 (Nyquist)
- Max. Samples: 10 Millionen
- Kontinuierliche Ausgabe: Hardware-abhängig

## Best Practices

### Frequenzauswahl
- Nicht-harmonische Frequenzen für Tests
- Primzahlen vermeiden Aliasing

### Abtastrate
- 10× Signalfrequenz minimum
- Power-of-2 für FFT-Analysen
- Hardware-Limits beachten

### Pufferung
- Ausreichend Samples vorab generieren
- Kontinuierliche Ausgabe buffern
- Speicher-Management

## Beispiele

### Einfacher Sinus
```
1. SigGen_Sine.vi
   - Frequenz: 1000 Hz
   - Amplitude: 1 V
   - Phase: 0°
   - Abtastrate: 10 kHz
   - Samples: 10000 (1 Sekunde)
```

### Moduliertes Signal
```
1. SigGen_Sine.vi (Träger)
   - Frequenz: 10 kHz

2. SigGen_Sine.vi (Modulation)
   - Frequenz: 100 Hz

3. Multiplizieren für AM
```

### Mehrkanal-Ausgabe
```
1. SigGen_MultiChannel.vi
   - Kanal 1: Sinus 1 kHz
   - Kanal 2: Rechteck 500 Hz
   - Kanal 3: Rauschen
   - Synchron
```

## Kalibrierung

- Amplitude mit Multimeter prüfen
- Frequenz mit Zähler verifizieren
- THD mit Analyzer messen
- Offset auf 0 V trimmen

## Erweiterungen

- AWG-Hardware Integration
- Burst-Modus
- Sweep-Generator
- Chirp-Signale
- Pulsgenerator
