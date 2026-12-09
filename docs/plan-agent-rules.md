# Plan: Regeln für KI-Agenten

Status: **Plan, noch nicht umgesetzt.** Extended ist Submodul von `minecraft-cyberente`
(`other/minecraft-cyberente-extended`). Die allgemeinen Regeln stehen dort (Plan in
`minecraft-cyberente/docs/plan-agent-rules.md`); hier nur der Verweis und die Besonderheiten von Extended.

## Entscheidungen des Users (2026-12-09)

Die Regeln von CyberEnte gelten auch hier: Feature-Branch + PR nach `master`, nie selbst mergen; semantische
Commits ohne `[AI]`; Commits ohne GPG-Signatur (`--no-gpg-sign`); bei Unklarheiten fragen; keine Releases ohne
Ansage; Clean Code, Felder `private`, kurzes Javadoc für Öffentliches.

## Zielstruktur

| Datei | Inhalt |
|---|---|
| `AGENTS.md` (neu, Repo-Wurzel) | Verweis auf die Regeln in `minecraft-cyberente` (GitHub-Link, da Extended einzeln klonbar ist) und die Regeln unten |
| `CLAUDE.md` (neu, Repo-Wurzel) | Ein Verweis auf `AGENTS.md` |

Extended hat nur eine Klasse (`CyberEnteExtended`); eine eigene `docs/agents/` lohnt sich nicht.

## Regeln für Extended (`AGENTS.md`)

- **Zweck:** Extended liefert nur Bibliotheken für CyberEnte (Hibernate, MariaDB-Treiber, Hypersistence,
  Jakarta Persistence, exp4j) als Paper-Plugin. Keine Spiel-Funktionen hier; die gehören nach CyberEnte.
- **Kopplung mit CyberEnte:** CyberEnte bindet dieselben Bibliotheken `compileOnly` mit **denselben Versionen** ein
  (`build.gradle` beider Repos) und importiert sie unter ihren Originalpaketen. Daraus folgt:
  - Versionen nur gemeinsam in beiden Repos ändern; Major-Updates (z. B. Hibernate) vorher fragen.
  - Kein `relocate` einschalten (der Block in `shadowJar` ist bewusst auskommentiert) – sonst findet CyberEnte
    die Klassen nicht mehr.
  - Bibliotheken nur entfernen, wenn CyberEnte sie nachweislich nicht mehr nutzt.
  - Neue Bibliothek für CyberEnte (z. B. Connection-Pool, siehe `findings.md` in CyberEnte): hier
    `implementation`, in CyberEnte `compileOnly`; Hinweis „Classloader des Plugins übergeben“ (ADR-024 in
    CyberEnte) beachten.
  - Ausrollen: Extended und CyberEnte zusammen installieren und testen.
- **Paper/Folia:** `paper-plugin.yml` mit `api-version` passend zur gebauten API (`folia-api` in `build.gradle`),
  `folia-supported: true` bleibt nur, solange Extended keinen eigenen Code mit Scheduler-/Weltzugriff hat.
- **Build:** Java 25, `./gradlew build` (formatiert mit Spotless um → Diff vor dem Commit prüfen),
  Jar `build/libs/CyberEnte-Extended-paper.jar`. Lizenzkopf aus `LICENSE_HEADER`.
- **Dependencies ohne Grund nicht anheben;** Updates als eigener Commit `chore(deps): …` bzw. wie bisher
  `update: dependencies`.

## Bestehendes ändern

- README: Schritt „4.“ in der Installation heißt „3.“; Release-Badge verlinkt auf die Releases von
  `minecraft-cyberente` statt `-extended`; License-Badge zeigt auf Branch `main` statt `master`. Beim Umsetzen
  korrigieren (reine Doku-Fehler).
- `build.gradle`: auskommentierte Zeilen (`paper-api`, `item-nbt-api`, `archiveFileName`) – löschen, wenn sie
  nicht mehr gebraucht werden (vorher fragen, `relocate`-Block bleibt als Hinweis).
