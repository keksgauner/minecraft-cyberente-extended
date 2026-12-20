# CyberEnte-Extended – Hinweise für KI-Agenten

Extended ist Submodul von [minecraft-cyberente](https://github.com/keksgauner/minecraft-cyberente). Es gelten dessen
Regeln: [rules.md](https://github.com/keksgauner/minecraft-cyberente/blob/master/docs/agents/rules.md) und [conventions.md](https://github.com/keksgauner/minecraft-cyberente/blob/master/docs/agents/conventions.md). Hier nur, was
Extended betrifft.

- **Nur Bibliotheken:** Hibernate (mit HikariCP), MariaDB-Treiber, Hypersistence, Jakarta Persistence und exp4j für
  CyberEnte. Spiel-Funktionen gehören nach CyberEnte.
- **Gleiche Versionen:** CyberEnte bindet dieselben Bibliotheken `compileOnly` mit denselben Versionen unter ihren
  Originalpaketen ein. Versionen nur in beiden Repos zusammen ändern, kein `relocate`.
- **Mindest-Version:** Braucht CyberEnte etwas Neues aus Extended, dort `ExtendedVersion.MINIMUM` anheben.
- **Build:** Java 25, `./gradlew build`, Jar `build/libs/CyberEnte-Extended-paper.jar`.
