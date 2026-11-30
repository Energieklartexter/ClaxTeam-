# Stand der Fassungen

Eine Zeile pro Fassung. Quelle ist die Git-Historie dieses Repos
(Commits, Pull Requests, Tags), gemessen am 30.11.2026 auf main
`f3f6f4c`. Aktiv ist, was auf main in `skills/clax-framework/SKILL.md`
steht.

| Fassung | Status | Datum | PR | Tag | Teststand |
|---|---|---|---|---|---|
| 5.1 | abgelöst | 15.11.2026 | #4 | `v5.1` → `3d40e29` | nicht erprobt |
| 5.2 | abgelöst, nur in der Historie | 19.11.2026 | #5 | `v5.2` → `b7a3cd6` | vermutlich ein Durchgang mit drei fiktiven Gesprächsproben (gefolgert aus #6); Praxis offen |
| 6.0 | Entwurf, nur in der Historie; ob bewusst verworfen: OFFEN | 19.11.2026 | #6 | `v6.0-entwurf` → `05fdec9` | ein Durchgang mit drei fiktiven Gesprächsproben (laut #6); Stabilitätsvorsprung offen |
| 5.3 | aktiv auf main | 27.11.2026 | #7 | `v5.3` → `67368d9` | drei Prüfrunden am Text, nicht erprobt (kein Lauf, kein Modell) |

## Anmerkungen

- **5.3** baut laut Commit `335476d` auf 5.1 auf, nicht auf 5.2.
  Schadensbegrenzung und Frage nach der Priorität stehen in 5.3 in
  eigener Fassung. Die Gefühl-Definition aus 5.1 und 5.2 steht in 5.3
  nicht mehr. Ob das gewollt ist: OFFEN.
- **5.3** wurde mit PR #7 gemergt, mit GO des Inhabers am 27.11.2026.
  Laut PR ist der Merge die Freigabe fürs Repo, das Plugin ist ein
  eigener Schritt. Die README nennt 5.3 seit PR #8 als aktiv.
- **5.3** verweist in den Commits auf die Prüfdokumente
  `07_rueckgabe_an_hauptsitzung.md` und `10_verdichtung.md`. Beide liegen
  nicht in diesem Repo.
- **6.0** hat einen eigenen Commit `06afe73` (nur 6.0, 38 Zeilen). Der
  Tag `v6.0-entwurf` zeigt auf `05fdec9`: Dort stehen 6.0 und 5.2
  hintereinander in derselben Datei. Wer 6.0 allein lesen will, nimmt
  `06afe73`.
- PR #6 spricht von "beide Fassungen" im Durchgang mit drei
  Gesprächsproben, ohne sie zu nennen. Dass 6.0 und 5.2 gemeint sind, ist
  gefolgert, nicht belegt.

## Frühere Fassungen

| Fassung | Datum | PR | Teststand |
|---|---|---|---|
| 3 | 12.11.2026 | #1 | einmal getestet in Fassung 2, gefundener Fehler behoben |
| 4 | 15.11.2026 | #2 | Gefühl-Definition und Nachsehen: ein Lauf, ein Modell |
| 5 | 15.11.2026 | #3 | Postfach-Grenze: ein Lauf, ein Modell, Grenze hat gehalten |

Rückmeldungen, auch kritische, sind willkommen. Am hilfreichsten ist die
Antwort der KI selbst, nicht nur der Eindruck dazu.
