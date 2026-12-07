# Wahl-O-Mat - Hinweise für KI-Agenten

- Der Inhaber kommuniziert auf Deutsch. Code, Bezeichner und Commits auf Englisch.
- Heute eine statische Seite auf GitHub Pages (wahl.warera.de); Daten in `data.js`, gepflegt über `import_candidates.py` und `update_data_js.py`. Der Launcher (warera.de/wahl) bettet die Seite per Iframe ein.
- **Der geplante Umbau steht in `docs/ZUKUNFT.md`** (Anmeldung mit Discord, Verknüpfung über WarEra Verify, Profile der Kandidierenden, Fragevorschläge). Neue Arbeit daran richtet sich nach diesem Plan; Abweichungen dort dokumentieren.
- WarEra Verify ist ein eigener Dienst mit eigenem Repo. Der Vertrag mit Verify ist im Verify-Repo maßgeblich; dieses Repo erhält eine Kopie, bevor der Umbau beginnt. Keine eigenen Endpunkte von Verify erfinden.
- WarEra-API: rein lesend, `GET https://api2.warera.io/trpc/<procedure>?input=<URL-kodiertes JSON>`. Dokumentation: der API-Explorer von RealMarijn (https://warera.realmarijn.nl/api-explorer); die offizielle `/openapi.json` ist veraltet.
- Neutralität ist Pflicht: keine Gewichtung oder Hervorhebung einzelner Parteien oder Kandidierender.
- Keine persönlichen Daten ins Repo; Impressum und Datenschutz künftig über Umgebungsvariablen.
