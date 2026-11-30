# Backlog – Soulwick

Eingang für Ideen, damit nichts im Chat verloren geht. Eine Zeile pro Idee: **Titel** – worum es geht (Datum, Quelle).
**Keine Checkboxen** (Ideen sind keine Zusagen, werden nicht gezählt). Wird es ernst: Konzept als `docs/KONZEPT_<THEMA>.md`
(Status Idee → VORSCHLAG → beschlossen → umgesetzt | verworfen) oder direkt als Punkt in [ROADMAP.md](ROADMAP.md) bzw. der passenden `ROADMAP_*.md`. Was dort schon unter „Später“ steht, bleibt dort (keine doppelte Planung).

## Ideen

- **Flint aktiv vorausschicken** – Taste schickt Flint ein Stück voraus, um dunkle Ecken auszuleuchten (22.10.2026, KONZEPT §7.1).
- **Trank-Platz im Run** – eigener Platz für Tränke neben Waffen und Zauber; zum Release reichen Proviant und Händler-Heilung (22.10.2026, KONZEPT §6.2).
- **Gefahr-Zeichen ab Gefahrenstufe 9** – je Zyklus eine Regel über den Dungeon-RNG, Vorschlag aus KE2: schnelle Quellen, tiefe Dunkelheit (Licht −20 %), unruhige Tote, Elite-Glut (jeder vierte Elite), flinke Geschosse, Verstärkung nach der letzten Welle, wütender Champion (Phase 2 bei 75 %), brüchiger Boden, Seelenhunger (Heilung halb), flüchtiges Gold (8 s); je Zeichen ein Symbol und ein Flint-Satz (22.10.2026, D-197).

- **Kampf-Pets** – Pets, die im Dungeon mitkämpfen; nach dem Release wie der Party-Modus, braucht eigenes Konzept (22.10.2026, D-196, KONZEPT §11).
- **Verknüpfungscode im Spiel verdecken** – der Code aus `/me/link-code` (D-121) steht offen im Bild; auf einem Stream kann ein Zuschauer mit leerem Gastkonto damit übernehmen. Vorschlag: verdeckt („antippen zum Zeigen“) und Warnhinweis, oder ganz durch den Web-Login aus KF5 ersetzen (03.11.2026, zweite Sicherheitsprüfung KF5).
- **Steinwächter schwerer, Flint zündet an** – heute steht der Steinwächter nach einmal Licht für immer; Vorschlag des Projektmitglieds: zum Anzünden kurz E halten, dann fliegt Flint hin und zündet die Kerze an; dazu prüfen, ob „im Licht sicher vor Sprüngen“ reicht (22.10.2026, Meldung #a98d661e).
- **Balance-Bot nutzt Treppen und Leitern** – heute klettert der Bot nicht auf Plateaus und hängt in manchen Räumen 150–240 s fest; frühe Runs misst er dadurch schlecht (22.10.2026, D-200).
- **Fernkampf gegen Bosse** – Bogen und Stab brauchen am Knochenkönig über 40 s und nehmen kaum Schaden; eher Waffen- als Boss-Thema (22.10.2026, D-200).
- **Zwei Gegnerwellen ab Raum 16** – stärkster Hebel für den mittleren Run, verdoppelt aber Modus-Räume und Nebenweg-Gold; Designfrage (22.10.2026, D-200).
- **Seelen sammeln zu dritt in L-Räumen** – der Bot schafft dort nur 7 von 12, vermutlich wegen der Seelen auf der Empore; Balance prüfen (22.10.2026, D-207).
- **Mehr Sprungprobe-Pläne je Stufe** – in der Krypta bleibt auf Stufe 3 nur `crypt_gauntlet` im Pool (keine Stufe-2-Pläne); mehr Abwechslung (22.10.2026, D-208).

- **Heilung bei Tötung begrenzen** – stapelt ohne Grenze und heilt im späten Run fast jeden Raum voll; Grenze je Raum wie beim Schild (D-091) (22.10.2026, D-210).
- **Knochenkönig II mit Fernkampf-Druck** – kostet den Bogen in Raum 75 kaum Schaden; `BossPressure` wie beim Glutgolem (22.10.2026, D-210).
- **Gold im späten Run** – Mensch 840 Gold in Raum 63, mehr Shop-Käufe als geplant; eigene Meta-Ökonomie-Runde mit KE9 (22.10.2026, D-210).

- **Übersprungene Major-Updates** – GitHub Actions `checkout` v5→v7, `setup-java` v5→v6, `upload-artifact` v4→v7, `download-artifact` v4→v8, `cache` v4→v6 (Upload und Download nur gemeinsam); Debian `bookworm` → `trixie` in der Godot-Stufe des Dockerfile; Godot 4.8 erst als stable (heute RC, ändert Hashes, Vorlagen und NDK) (30.11.2026, Abhängigkeits-Update).

## In Ausarbeitung


## Übernommen

- **Tasten-Tab: Zeile „Seitenansicht: Springen/Dash“** → ROADMAP SP1 (22.10.2026).
- **Bewegte Plattformen in der Seitenansicht** → ROADMAP SV2 (22.10.2026, D-195).
- **Seitenansicht als Jump'n'Run und Sonic-artiger Sturmlauf** → ROADMAP Strang S (22.10.2026, D-195).

## Verworfen
<!-- mit Grund, damit sie nicht wiederkommt -->

- **Sturmlauf mit Zeitwertung, Medaillen, Bestzeit und Rangliste** – Projektmitglied: „Ohne Medaillen“ (22.10.2026, D-195).
- **Krone für den Ersten im Ziel (Koop) im Hindernislauf** – mit dem Sturmlauf entfallen, später vielleicht an der Tür (26.10.2026, D-216).
