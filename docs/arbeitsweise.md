# Arbeitsweise

Extended ist Submodul von [minecraft-cyberente](https://github.com/keksgauner/minecraft-cyberente)
(`other/minecraft-cyberente-extended`). Die allgemeinen Regeln stehen dort in `docs/next-steps.md`,
Abschnitt „Arbeitsweise im Repo“ (Feature-Branch + PR nach `master`, Commits ohne GPG-Signatur, Version nur
auf Wunsch anheben). Hier nur das, was Extended betrifft.

- **Nur Bibliotheken:** Extended liefert Hibernate (mit HikariCP), den MariaDB-Treiber, Hypersistence, Jakarta
  Persistence und exp4j für CyberEnte. Spiel-Funktionen gehören nach CyberEnte.
- **Gleiche Versionen:** CyberEnte bindet dieselben Bibliotheken `compileOnly` mit denselben Versionen ein und
  importiert sie unter ihren Originalpaketen. Versionen nur in beiden Repos zusammen ändern, kein `relocate`.
- **Mindest-Version:** Braucht CyberEnte etwas Neues aus Extended, dort `ExtendedVersion.MINIMUM` anheben.
- **Build:** Java 25, `./gradlew build` (Spotless formatiert, danach den Diff prüfen), Jar
  `build/libs/CyberEnte-Extended-paper.jar`.
