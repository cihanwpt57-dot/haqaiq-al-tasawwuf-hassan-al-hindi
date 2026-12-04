# Hinweise für Claude

Dieses Repo enthält die Transkripte einer arabischen (Fusha) Erläuterung von *Ḥaqāʾiq ʿan al-Taṣawwuf*
von Shaykh Abd al-Qadir Isa durch فضيلة الشيخ حسان الهندي (Shaykh Hassan al-Hindi) (128 Vorträge, rund 60.4 Stunden Audio (vollständig)).
Der Nutzer fragt meist auf Deutsch. Vom selben Sprecher: `sifat-al-safwa-hassan-al-hindi`,
`shamail-hassan-al-hindi`.

## Wo was steht

- `vortraege/<playlist-nr>-….md` – ein Vortrag pro Datei; das Thema laut Videotitel steht in der
  ersten Zeile und in `INHALT.md`.
- Die Folgennummer im Videotitel weicht leicht von der Playlist-Position ab; maßgeblich ist die Playlist-Position.
- `vortraege.json` – Liste aller Vorträge mit Titel, Video-ID und Dateipfad.
- `lesen/` enthält dieselben Texte als Sammeldateien; zum Suchen `vortraege/` verwenden.

## Wie suchen

- Für ein Thema (z. B. „الذكر“, „الصحبة“, „المراقبة“, „التوبة“) zuerst in `INHALT.md` nach dem Titel
  suchen, dann im Text. Ohne Vokalzeichen suchen.
- Whisper schreibt Hamza und Ta marbuta nicht immer einheitlich (أ/ا, ة/ه) – Varianten probieren.

## Wie antworten

- Antworte in der Sprache der Frage (meist Deutsch). Arabische Zitate wörtlich aus dem Transkript
  übernehmen und übersetzen; Fachbegriffe zusätzlich in Umschrift.
- Nenne zu jeder Aussage den Vortrag (Nummer und Titel) und den Zeitstempel als Link,
  so wie er im Transkript steht, z. B. [12:34](https://www.youtube.com/watch?v=ID&t=754s).
- Die Transkripte sind automatisch erzeugt (Whisper) und enthalten Hörfehler, besonders bei
  Namen. Erkennbare Fehler stillschweigend richtig deuten, bei Unklarheit darauf hinweisen.
  Nichts erfinden, was nicht im Transkript steht.