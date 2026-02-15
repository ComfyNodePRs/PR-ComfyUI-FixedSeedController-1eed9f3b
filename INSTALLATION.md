# Schnell-Installation

## Für Portable ComfyUI Installation

1. Öffne ein Terminal/Eingabeaufforderung
2. Navigiere zu deinem ComfyUI custom_nodes Ordner:
   ```bash
   cd C:\Pfad\zu\deiner\ComfyUI_windows_portable\ComfyUI\custom_nodes
   ```

3. Clone das Repository:
   ```bash
   git clone https://github.com/DEIN-USERNAME/ComfyUI-FixedSeedController.git
   ```

4. Starte ComfyUI neu

## Manuelle Installation (ohne Git)

1. Lade das Repository als ZIP herunter
2. Entpacke es in `ComfyUI/custom_nodes/`
3. Der Ordner sollte heißen: `ComfyUI-FixedSeedController`
4. Starte ComfyUI neu

## Verifikation

Nach dem Neustart sollte die Node "Fixed Seed Controller" im Node-Menü unter der Kategorie "utils" verfügbar sein.

## Keine Dependencies!

Diese Node benötigt keine zusätzlichen Python-Pakete. Sie verwendet nur die Python Standard-Bibliothek.
