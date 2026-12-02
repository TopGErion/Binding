# Ruderer Prototype (Unity 6)

Der Spielercharakter heißt **Ruderer**. Seine Pfeiltasten-Schüsse verwenden das freigestellte Motiv aus `Assets/Art/ShotReference.png`.

## Starten

1. Öffne diesen Ordner (`the binding of isaac`) im Unity Hub. Das Projekt wurde mit Unity `6000.6.11f1` angelegt.
2. Öffne `Assets/Scenes/SampleScene.unity` und drücke **Play**.
3. Beim Start erscheint zuerst der Titelbildschirm. Drücke **Enter**, **Leertaste** oder klicke, um die Charakterauswahl zu öffnen.

Nach dem Titelbild wischt das Bild diagonal nach links. Danach erscheint eine einzelne Charakterauswahl im Papierstil der Vorlage: Ruderer in der Mitte, mit Herzsymbol plus drei Strichen für Leben, Schuh plus zwei Strichen für Tempo und Schwert plus drei Strichen für Stärke. Mit **←/→** wählst du einen Charakter, **Enter** startet den Lauf. Aktuell ist Ruderer verfügbar: 3 Leben, Tempo 2 und Stärke 3.

## Steuerung

- **WASD**: bewegen
- **Pfeiltasten**: in die jeweilige Richtung schießen
- **Strg+H**: schwarzen Strahl sofort auslösen

## Visual Setup (Unity 6)

Das Projekt nutzt URP `17.6.0` und den 2D Renderer. Sobald Unity die Package- und Skriptänderungen importiert hat, erzeugt der Editor-Installer die Assets automatisch. Falls nötig, kannst du ihn über **Tools → Ruderer → Install Isaac 2D Visual Setup** erneut ausführen. Das erzeugt den URP-2D-Renderer, das warme Global Volume, die Pixel-Icons unter `Assets/Resources/Isaac/HUD` sowie `IsaacHUD`- und `GroundShadow`-Prefabs unter `Assets/Resources/Isaac/Prefabs`. Der Setup-Befehl weist die erzeugten Standard-Icons automatisch zu und setzt URP als Render Pipeline.

Das In-Game-HUD liest Herzen, Münzen, Bomben und Schlüssel direkt aus `PlayerController`; neue Ressourcen kann Gameplay-Code über `AddCoins`, `AddBombs` und `AddKeys` vergeben. Herz-Sprites für voll/halb/leer und Symbole für Münze/Bombe/Schlüssel/Minimap werden mit Isaac-inspiriertem Pixel-Fallback erzeugt. Im `IsaacHUD`-Prefab kannst du sie optional im Inspector durch eigene Sprites ersetzen. Eine passende Pixel-/Comic-Font kann ebenfalls optional im Feld **Comic Pixel Font** gesetzt werden. Der Bodenschatten wird automatisch aus einem weichen Ellipsen-Sprite erzeugt.

## Aktueller Umfang

Der erste Raum nutzt die abgedunkelte, beschädigte Kachelhalle aus `Assets/Art/FirstRoomReference.png`, verkleinert und mit Point-Filtering im Isaac-Pixelstil dargestellt. Dazu kommen Bewegung mit Beschleunigung, getrennte WASD-Bewegung und Pfeiltasten-Schüsse mit leichtem Laufdrift, **Strg+H** für einen schwarzen One-Hit-Strahl in Blickrichtung, drei Flaschen als Lebensanzeige mit Halbherz-Schaden, Ruderer-Projektile, an die Wandgrafik angepasste Raumgrenzen mit Wandgleiten, verfolgende und schießende Gegner, Treffer-Unverwundbarkeit und einfacher Kill-Zähler. Noch nicht enthalten sind Raumwechsel, prozedurale Floors, Items und Meta-Progression.
