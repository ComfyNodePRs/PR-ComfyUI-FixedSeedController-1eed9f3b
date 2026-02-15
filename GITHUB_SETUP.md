# GitHub Setup Anleitung

## Schritt 1: GitHub Repository erstellen

1. Gehe zu [GitHub](https://github.com) und logge dich ein
2. Klicke auf das "+" Symbol oben rechts und wähle "New repository"
3. Benenne das Repository: `ComfyUI-FixedSeedController`
4. Beschreibung: "A ComfyUI custom node for generating and maintaining fixed seeds in iterative workflows"
5. Wähle "Public" (damit andere es nutzen können)
6. **NICHT** "Initialize this repository with a README" ankreuzen (wir haben bereits eines)
7. Klicke "Create repository"

## Schritt 2: Lokales Repository initialisieren und pushen

Öffne ein Terminal im `ComfyUI-FixedSeedController` Ordner und führe folgende Befehle aus:

```bash
# Git initialisieren
git init

# Alle Dateien zum Staging hinzufügen
git add .

# Ersten Commit erstellen
git commit -m "Initial commit: Fixed Seed Controller v1.0.0"

# Hauptbranch benennen
git branch -M main

# Remote Repository hinzufügen (ersetze DEIN-USERNAME mit deinem GitHub Username)
git remote add origin https://github.com/DEIN-USERNAME/ComfyUI-FixedSeedController.git

# Code zu GitHub pushen
git push -u origin main
```

## Schritt 3: README auf GitHub anpassen

1. Gehe zu deinem Repository auf GitHub
2. Bearbeite die README.md und ersetze `DEIN-USERNAME` mit deinem echten GitHub Username in der Installation-Sektion
3. Ersetze auch `[Dein Name]` in der LICENSE Datei

## Schritt 4: Optional - Release erstellen

1. Gehe zu deinem Repository auf GitHub
2. Klicke auf "Releases" → "Create a new release"
3. Tag: `v1.0.0`
4. Title: `Fixed Seed Controller v1.0.0`
5. Beschreibung:
   ```
   Initial release of Fixed Seed Controller for ComfyUI
   
   Features:
   - Random seed generation
   - Fixed seed mode (keeps seed until manually changed)
   - Persistent seed storage
   - Manual seed input option
   - Customizable seed range
   ```
6. Klicke "Publish release"

## Fertig! 🎉

Deine Node ist jetzt auf GitHub verfügbar. Andere Nutzer können sie installieren mit:

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/DEIN-USERNAME/ComfyUI-FixedSeedController.git
```

## Zukünftige Updates

Wenn du Änderungen machst:

```bash
git add .
git commit -m "Beschreibung deiner Änderungen"
git push
```
