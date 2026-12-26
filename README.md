# WHAMDESTRUCTOR (Beta — Local)

**Nemesis DSP** — Pédale virtuelle de Pitch Shifting / Whammy ultime (**Standalone & VST3**, Windows & macOS).

> Concept : réunir **toutes** les fonctions d'une vraie pédale Whammy (Classique, Chords, Drop, Harmony) **plus** des modes exclusifs inédits (*Auto-Whammy LFO/Step, Dual Pitch, Glitch, Fuzz intégré, Shimmer, courbe d'expression personnalisée*) dans un châssis rouge réaliste dont **la pédale d'expression 3D bouge en temps réel à 60 FPS** avec n'importe quelle pédale physique MIDI.

## Structure du projet
- `Source/DSP/` — Moteur Pitch/Formant ultra-faible latence + modes Destructor
- `Source/UI/` — Châssis rouge Whammy + pédale d'expression 3D animée + sélecteur rotatif LED
- `Source/MIDI/` — MIDI Learn (Expression CC, Bypass, Mode Select, Auto-Calibrate 0–127)
- `Source/Licensing/` — Réutilisation du `LicenseManager` RSA de NEMESIS
- `Assets/` — Textures métal brossé, pédale 3D, LEDs, logos
- `Docs/DESIGN.md` — Cahier des charges complet, modes & roadmap
- `Installer/` — Packaging futur Windows (`.exe`) & macOS (`.dmg`)

## Statut
- **Phase actuelle** : Conception & maquette (local uniquement, aucun push Git).
- **Stack cible** : JUCE 8.0.4 + CMake + C++20 (réutilisation directe de la base NEMESIS).