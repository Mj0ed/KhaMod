# KhaMod
Alles zum Mod zum Spiel "Life is Feudal - Your Own" auf dem Server [DE] Khasandria

Der eigene Mod des Life-is-Feudal-Servers **[DE] Khasandria**. Er läuft auf den Standard-LiF-x-Mods
(Jorvik1-2 und weitere) und enthält nur, was es so nur auf Khasandria gibt:

- **Fährmann** (Objekttyp 3000) und **Holzschuppen** (Objekttyp 3001) mit ihren Rezepten,
- die Einstellungen des Servers an Spielobjekten (Lagergrößen, Stapelgrößen, Rezepte u. a.),
- einige Werte von Jorvik-Objekten, die auf Khasandria anders sind als im Standard-Jorvik.

Der Mod wird als letzter geladen, damit diese Einstellungen gelten.

## Aufbau

| Pfad | Inhalt |
|---|---|
| `rampart.mod.json` | Beschreibung des Mods für das Panel: Version, Abhängigkeiten, Objekt-IDs, Dateien |
| `mods/Khasandria/mod.cs` | Das Server-Skript: Objekttypen, Rezepte, Einstellungen |
| `transforms/` | Änderungen an `data/cm_objects.xml` und `data/skill_types.xml` |
| `yolauncher/` | Dateien, die die Spieler über den Launcher bekommen (Modell des Holzschuppens) |

## Änderungen

1. Datei hier auf GitHub ändern und die Änderung speichern („Commit changes").
2. In `rampart.mod.json` die `version` erhöhen (z. B. `2.0.0` → `2.0.1`).
3. Feudal.Tools prüft jede neue Version automatisch.
4. Im Panel unter **Mods** die neue Version auf den Server spielen. Die Spieler bekommen sie über den Launcher.

Neue eigene Objekte brauchen eine eigene Objekt-ID. Diese vorher unter https://feudal.tools/lifx/ids
für dieses Repository beanspruchen, sonst schlägt die Prüfung fehl.

**Wichtig:** Dieses Repository ist öffentlich. Keine Passwörter oder anderen privaten Daten hineinschreiben.
