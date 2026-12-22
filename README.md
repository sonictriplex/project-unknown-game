# Project Unknown

Ein Stealth-Spiel mit zwei Rollen: **Viper** schleicht im Feld, **Shadow** hackt vom Terminal aus. Ohne den anderen kommt keiner weit.

![Die belebte Lobby](bilder/lobby-gaeste.jpg)

> **Früher Prototyp.** Diese Testversion enthält die erste Mission im Firmengebäude. Vieles fehlt oder ist nur angedeutet, es kann Fehler, Abstürze und Platzhalter geben.

## Worum es geht

Viper und Shadow kennen sich nur durch den Auftrag und trauen einander nicht ganz. Ein unbekannter Auftraggeber schickt sie in ein Firmengebäude: fünf Terminals, fünf Stücke eines Zugangscodes, überall Wächter und Kameras.

- **Allein:** Du wechselst mit `Tab` zwischen beiden Rollen.
- **Zu zweit (Koop):** Wer hostet, spielt Viper, die zweite Person Krait. Beitreten geht mit einem sechsstelligen Code.

| Sichtkegel der Wächter | Shadows Terminal |
|---|---|
| ![Sichtkegel](bilder/sichtkegel.jpg) | ![Terminal](bilder/terminal.jpg) |

## Herunterladen

Die Dateien liegen unter **[Releases](../../releases/latest)**, je etwa 1 GB.

**Windows** (64 Bit, Grafikkarte mit Vulkan)
1. `ProjectUnknown-Windows.zip` entpacken. Beide Dateien müssen im selben Ordner bleiben.
2. `project-unknown.exe` starten.
3. Die Datei ist nicht signiert. Warnt Windows: erst die [Prüfsumme vergleichen](#download-prüfen-sha-256), dann „Weitere Informationen“ und „Trotzdem ausführen“.

**Linux** (64 Bit, Grafikkarte mit Vulkan)
1. `ProjectUnknown-Linux.zip` entpacken.
2. Im Ordner: `chmod +x "Project Unknown.x86_64"` und `./"Project Unknown.x86_64"`.
3. Optional: `sh setup-linux.sh` legt einen Eintrag im Anwendungsmenü an.

Eine Version für macOS gibt es nicht.

## Download prüfen (SHA-256)

Das Spiel ist nicht mit einem kostenpflichtigen Zertifikat signiert, deshalb warnt Windows beim ersten Start. Mit der Prüfsumme kannst du feststellen, dass deine Datei unverändert die von hier ist.

| Datei | SHA-256 |
|---|---|
| `ProjectUnknown-Windows.zip` | `c5299fa6666f51c21e61ae386f914ed38af98f3ecc381ff3a5ab462a4512fa8b` |
| `ProjectUnknown-Linux.zip` | `b74025e5dfb27e9fd1f3de64f68bffcefe3d58b1a29c4d5d850d0a3544a787ed` |
| `project-unknown.exe` (entpackt) | `a55e2318fe689351d6f1f830cf68d5e44ade8ce4e4a4527b8ec88ce8520b00b2` |

**Windows** (PowerShell, im Download-Ordner):

```powershell
Get-FileHash .\ProjectUnknown-Windows.zip -Algorithm SHA256
```

**Linux:**

```sh
sha256sum ProjectUnknown-Linux.zip
```

Die ausgegebene Zeichenfolge muss mit der in der Tabelle übereinstimmen (Groß- und Kleinschreibung egal). Stimmt sie nicht, starte die Datei nicht und lade sie neu.

## Updates

Das Spiel lädt neue Versionen beim Start selbst, meist nur wenige MB. Danach einmal neu starten. Im Koop brauchen beide denselben Stand.

## Mehr

Videos, weitere Bilder und der Stand der Entwicklung: <https://project-unknown.media-matrix.de>

Rückmeldungen und Fehlerberichte gern unter [Issues](../../issues).

## English

A stealth game with two roles: **Viper** sneaks through the field, **Shadow** hacks from the terminal. Play solo (switch with `Tab`) or in two-player co-op. Early prototype; this test version contains the first mission. Download the ZIP for Windows or Linux from [Releases](../../releases/latest); the game is available in German and English and updates itself. The files are not code-signed; verify them with the SHA-256 checksums listed above.

## Rechtliches

Ein Projekt von sONiCtripleX, entwickelt mit Claude Code. Die Mitwirkenden und Lizenzen stehen im Spiel im Info-Fenster. Die enthaltenen Inhalte sind zum Spielen bestimmt und dürfen nicht herausgelöst oder weiterverwendet werden, soweit ihre jeweilige Lizenz nichts anderes erlaubt.
