# NestAgain

**Schnelles Nesting für den Laserzuschnitt – kostenlos für Windows.** · [nestagain.stolzki.de](https://nestagain.stolzki.de)
*Fast nesting for laser cutting – free for Windows. [English below](#english)*

NestAgain ordnet Teile aus SVG-Dateien materialsparend auf Platten an – als Alternative zu
Deepnest. SVG rein (z. B. aus CorelDRAW), genestete SVG raus (z. B. für LightBurn).

![NestAgain](img/screen-de.png)

## Funktionen

- Exakte Konturen, Kurven und Farben bleiben im Export erhalten (Farben = LightBurn-Ebenen)
- Export als SVG oder DXF (für andere Lasersoftware und CNC)
- Teile in Löchern großer Teile, gemeinsame Schnittlinien, Füllmodus („Wie oft passt das Teil?“)
- Drehungen automatisch je Teil, Abstand und Randabstand in mm
- Startecke wählbar (z. B. unten links), passend zum Laser
- Mehrere Plattengrößen und Reststücke – auf Wunsch wählt NestAgain die sparsamste Kombination
- Laufend verbesserte Vorschläge, die besten 10 als Miniaturen
- Projekte speichern und öffnen
- Deutsch und Englisch
- Arbeitet vollständig offline – es werden keine Daten übertragen

## Download und Installation

1. Unter **[Releases](../../releases)** die neueste `NestAgain-<Version>-Setup.exe` laden
2. Ausführen – Administratorrechte sind nicht nötig
3. Optional: Prüfsumme vergleichen (`certutil -hashfile NestAgain-<Version>-Setup.exe SHA256`
   gegen die `.sha256`-Datei des Releases)

Falls Windows „Der Computer wurde durch Windows geschützt“ meldet: **Weitere Informationen →
Trotzdem ausführen**. Die Meldung erscheint bei neuen, wenig verbreiteten Programmen.

## Rückmeldungen

Fehler, Verbesserungsvorschläge und Wünsche nach neuen Funktionen sind herzlich willkommen –
bitte als **[Issue](../../issues/new/choose)**. Die Weiterentwicklung liegt ausschließlich beim Urheber;
Pull Requests werden nicht angenommen (siehe [CONTRIBUTING.md](CONTRIBUTING.md)).

## Unterstützen

NestAgain ist und bleibt kostenlos. Wer Danke sagen möchte: [Einen Kaffee spendieren auf Ko-fi](https://ko-fi.com/stefanstolzki) ☕
Freiwillige Zahlungen sind ein Dankeschön ohne Gegenleistung und keine Spenden im steuerlichen Sinn.

## Lizenz und Haftungsausschluss

Freeware – Copyright © 2026 Stefan Stolzki, alle Rechte vorbehalten. Verbindlich ist die
[Lizenz](LICENSE.txt). Kurz gefasst:

- **Erlaubt:** Nutzung auf beliebig vielen eigenen Geräten, privat und gewerblich;
  die erzeugten Dateien gehören Ihnen.
- **Nicht erlaubt:** Verändern, Dekompilieren, Weiterentwickeln, Verkaufen oder Verbreiten
  außerhalb der offiziellen Download-Seiten. Verlinken ist erwünscht.
- **Ohne Gewähr:** Die Software wird unentgeltlich und „wie besehen“ überlassen, ohne Zusage
  von Fehlerfreiheit, Eignung oder Support. **Prüfen Sie jedes Nesting-Ergebnis vor dem
  Zuschnitt selbst.** Für Fehlschnitte, Material-, Maschinen-, Daten- und Folgeschäden wird
  nicht gehaftet. Ausgenommen sind nur die Fälle, in denen das Gesetz eine Haftung zwingend
  vorschreibt (Vorsatz, grobe Fahrlässigkeit, Verletzung von Leben, Körper oder Gesundheit,
  Produkthaftungsgesetz).

Enthaltene Komponenten Dritter (u. a. Qt for Python/PySide6 unter LGPL-3.0) stehen unter
ihren eigenen Lizenzen, siehe `THIRD_PARTY_NOTICES.txt` im Programmordner.
CorelDRAW, LightBurn und Deepnest sind Namen bzw. Marken ihrer jeweiligen Inhaber;
NestAgain steht mit ihnen in keiner Verbindung.

---

<a id="english"></a>
## English

NestAgain arranges parts from SVG files on sheets to save material – an alternative to
Deepnest. SVG in (e.g. from CorelDRAW), nested SVG out (e.g. for LightBurn). Exact contours,
parts in holes, common cut lines, fill mode, automatic rotations, selectable start corner, multiple sheet sizes with automatic sheet choice,
projects, SVG or DXF export, German and English UI. Works fully offline.

**Download:** latest `NestAgain-<Version>-Setup.exe` under [Releases](../../releases).
If Windows SmartScreen appears: *More info → Run anyway*.

**Feedback:** bug reports, suggestions and feature requests are welcome as
[issues](../../issues). Development rests solely with the author.

**Support:** NestAgain is free. If you'd like to say thanks: [buy me a coffee on Ko-fi](https://ko-fi.com/stefanstolzki) ☕

**License and disclaimer:** Freeware, © 2026 Stefan Stolzki, all rights reserved; see
[LICENSE.txt](LICENSE.txt). Free to use privately and commercially; no modification,
decompiling, redistribution or resale. Provided "as is" without warranty of any kind.
**Always check nesting results before cutting.** No liability for miscuts, material,
machine, data or consequential damage, except where mandatory law provides otherwise.
CorelDRAW, LightBurn and Deepnest are trademarks of their respective owners; NestAgain is
not affiliated with them.
