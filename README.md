# Klangbild Schwell

Blendet jeden Anschlag automatisch weich ein, wie mit dem Volume-Poti gespielt – die Gitarre klingt nach Geige oder Pedal-Steel.
Dazu ein Freeze, der Akkorde als endlose Fläche stehen lässt.
Audio Unit für Logic Pro (außerdem VST3 und Standalone), gebaut mit [JUCE](https://juce.com).

![Klangbild Schwell](docs/screenshot.png)

## Bedienung

| Element | Wirkung |
|---|---|
| **Schwellzeit** | 10 ms (nur das Zupfen weg) bis 3 s (Streicher) |
| **Tiefe** | 0 = kein Einschwellen, MAX = jeder Ton beginnt in der Stille |
| **Empfindlich** | wie leicht ein neuer Anschlag erkannt wird |
| **Freeze HALTEN** | friert den Klang dieses Augenblicks ein und hält ihn, bis du wieder ausschaltest. Lässt sich in Logic automatisieren |
| **AUTO-FREEZE** | jeder neue Anschlag wird zur Fläche. Nach 1,5 s Spielpause klingt sie aus. HALTEN hält dabei die jetzige Fläche fest |
| **Fläche** | Lautstärke der eingefrorenen Fläche |
| **Übergang** | wie schnell Flächen ein-, aus- und ineinander überblenden |
| **Schimmer** | gibt der Fläche eine hohe Oktave dazu |
| **Ton Fläche** | dunkel ↔ hell |
| **Ausgang** | ±12 dB |

Das Fenster läuft wie ein Papierstreifen: grau der Anschlag, orange die Einblendung, blau die Fläche.

**Tipps:** Am besten vor Hall und Echo einsetzen. Zum Solieren über einem Akkord: Preset *Freeze – Akkord halten*, Akkord anschlagen,
kurz warten und HALTEN einschalten. Das Plugin verzögert um 3 ms (damit auch das Zupfgeräusch verschwindet); Logic gleicht das aus.

### Presets
Geige · Kurz · Pedal-Steel · Streicher · Halbe Tiefe · Freeze – Akkord halten · Fläche unter dem Spiel · Orgel-Fläche · Schimmer · Nur Fläche

## Installation in Logic Pro

Am einfachsten über den [Klangbild-Installer](https://github.com/Guitoli1/KlangbildInstaller):

```bash
curl -fsSL https://raw.githubusercontent.com/Guitoli1/KlangbildInstaller/main/install.sh | bash
```

## Selbst bauen

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```
