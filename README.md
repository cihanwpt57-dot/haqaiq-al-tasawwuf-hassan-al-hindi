# شرح حقائق عن التصوف – Shaykh Hassan al-Hindi – Transkripte

Automatische Transkripte der YouTube-Playlist
[حقائق عن التصوف](https://www.youtube.com/playlist?list=PLr7X7rIaev6KjlUpRQBAz8BD-WtreQbKU)
von فضيلة الشيخ حسان الهندي (Shaykh Hassan al-Hindi): Erläuterung des Buches *Ḥaqāʾiq ʿan al-Taṣawwuf*
von الشيخ عبد القادر عيسى (Shaykh Abd al-Qadir Isa), auf Arabisch (Fusha).

- **128 Vorträge, rund 60.4 Stunden Audio (vollständig)**
- Transkribiert mit faster-whisper **large-v3** (Arabisch), Dezember 2026
- Nur für den privaten Gebrauch. Die Rechte an den Vorträgen liegen beim Sprecher bzw. Kanal.

## Aufbau

| Pfad | Inhalt |
|---|---|
| [INHALT.md](INHALT.md) | Alle Vorträge in Playlist-Reihenfolge (Thema laut Videotitel), mit Links zu Text und Video |
| [vortraege/](vortraege/) | **Eine Datei pro Vortrag**, `vortraege/<nr>-….md` (Nummer = Playlist-Position). Durchsuchbar mit der GitHub-Suche. |
| [lesen/](lesen/) | Dieselben Texte in Sammeldateien zu je 20 Vorträgen zum Durchlesen |
| [rohdaten/](rohdaten/) | Unveränderte Whisper-Ausgabe pro Vortrag (JSON) mit Segment- und Wortzeiten |
| [werkzeuge/](werkzeuge/) | `transcribe.py` (Kaggle-Skript) und `repo-reihe.py` (erzeugt das Repo aus den Rohdaten) |
| [vortraege.json](vortraege.json) | Maschinenlesbare Liste: Playlist-Nr., Titel, Video-ID, Dauer, Datei, Rohdaten |
| [CLAUDE.md](CLAUDE.md) | Hinweise für Claude, wie Fragen zur Reihe beantwortet werden sollen |

Jeder Absatz beginnt mit einem Zeitstempel, der direkt zur Stelle im YouTube-Video springt.

**Nummerierung:** Die Dateinummer ist die Playlist-Position (1–128). Die Folgennummer im Videotitel
weicht leicht davon ab (die Reihe zählt bis 129). Die letzten Folgen behandeln „شهادات العلماء في التصوف“.

## Entstehung

- Audio: yt-dlp, `-x --audio-format mp3 --audio-quality 5`
- Transkription: faster-whisper, Modell large-v3, `compute_type="float16"`, Kaggle mit 2× Tesla T4
- Parameter: `language="ar"`, `beam_size=5`, `word_timestamps=True`, `condition_on_previous_text=False`,
  `vad_filter=False`, kein `initial_prompt`, `temperature` Standard
- Whisper setzt im Arabischen kaum Satzzeichen; die Absätze werden daher meist nach 120 s umbrochen.
  Die Zeitmarke ist der Start des ersten Segments.
- Entfernt (nur in `vortraege/` und `lesen/`, nicht in `rohdaten/`): typische Whisper-Erfindungen in Stille
  wie „ترجمة نانسي قنقر“ und „اشتركوا في القناة“.
- Zeitraum: Dezember 2026

## Hinweise zur Qualität

- Automatisch erzeugt, nicht korrekturgelesen, ohne Vokalzeichen (Tashkil). Namen, Begriffe und
  Zitate (Koranverse, Hadithe, Gedichte) sind gelegentlich fehlerhaft geschrieben.
- Automatisch geprüft: Wörter pro Minute, Lücken, `avg_logprob`, erfundene Schlusszeilen, Wiederholungen.
  Es wurde nichts angehört.