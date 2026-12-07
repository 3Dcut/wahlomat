# Wahl-O-Mat: Plan für den Umbau mit WarEra Verify

Stand: 2026-12-07, ergänzt um die Antworten des Inhabers vom selben Tag. Erstellt im Koordinationsthread, der alle Community-Repos sieht. Wer den Umbau umsetzt, sieht nur dieses Repo; alles Nötige über Verify und die WarEra-Daten steht deshalb hier.

## Entscheidungen des Inhabers (2026-12-07)

- **Beide Wahlen:** Präsidentschafts- und Kongresswahlen.
- **Alle Länder** von Anfang an.
- **Keine Redaktion:** Übernommen werden die Fragen mit den meisten Stimmen der Bürgerinnen und Bürger.
- **Keine Frist:** fertig, wenn fertig. Umgesetzt wird nach Verify und Betera.
- Verify verknüpft nur WarEra-Konten ab Stufe 10 (gilt für alle Apps).

## Heute

- Statische Seite auf GitHub Pages unter wahl.warera.de (Datei `CNAME`): `index.html`, `app.js` (Ablauf und Abgleich), `data.js` (Fragen, Parteien, Kandidierende), `style.css`. Der Launcher bettet die Seite unter warera.de/wahl per Iframe ein.
- Die Antworten der Kandidierenden kommen aus einem Google-Formular: CSV-Export → `import_candidates.py` (mit `corrections.json` für Korrekturen) → `candidates_data.json` → `update_data_js.py` → `data.js`. Fragenideen stehen in `fragen.md`.
- Zugeschnitten auf Deutschland und auf Deutsch. Wer im Formular antwortet, wird nicht geprüft; Pflege und Korrekturen laufen von Hand.

## Ziel (Wunsch des Inhabers)

1. **Kandidierende pflegen ihr Profil selbst.** Sie melden sich mit Discord an; WarEra Verify bestätigt, welches WarEra-Konto dazugehört; der Wahl-O-Mat prüft über die WarEra-API, ob dieses Konto in der anstehenden Wahl kandidiert oder auf einer Parteiliste steht. Dann bearbeitet es seine Antworten (1 bis 5 je Frage), Begründungen und eine kurze Vorstellung bis zu einem Stichtag; danach wird das Profil für diese Wahl eingefroren.
2. **Bürgerinnen und Bürger schlagen Fragen vor.** Wer verifiziert ist und laut WarEra die Staatsbürgerschaft des Landes hat, schlägt Fragen vor (zwei Pole und eine Erläuterung) und stimmt über Vorschläge ab. Eine Redaktion gibt es nicht: Zum Ende der Vorschlagsphase werden die Fragen mit den meisten Stimmen übernommen.
3. **Wählerinnen und Wähler** nutzen den Wahl-O-Mat wie heute ohne Anmeldung; der Abgleich läuft weiter im Browser.

## WarEra Verify in Kürze

Verify (verify.warera.de, Repo `3Dcut/Warera-verify`) verknüpft Discord-Konten mit WarEra-Konten und stellt den eigenen Apps eine interne API bereit (`/internal/v1`, Bearer-Schlüssel). Für den Wahl-O-Mat reichen zwei Aufrufe:

- `POST /internal/v1/users/ensure` nach jeder Discord-Anmeldung (legt den Nutzer an oder aktualisiert ihn und liefert ihn zurück, darin `warera: { userId, username, verifiedAt, method }` oder `null`),
- `GET /internal/v1/users/by-discord/{discordId}` zum Nachlesen.

Ohne Verknüpfung schickt der Wahl-O-Mat zur Verifizierung: `https://verify.warera.de/verify?return=<URL-kodierte Rücksprungadresse>&app=Wahl-O-Mat&expect=<discordId>`. In Verify werden dafür der Schlüssel `CLIENT_KEY_WAHLOMAT` und die Rücksprungadresse in `ALLOWED_RETURN_ORIGINS` eingetragen. Den vollständigen Vertrag (`docs/INTERNAL-API.md` im Verify-Repo) legt der Koordinationsthread vor Beginn der Umsetzung als `docs/VERIFY-INTERNAL-API.md` in dieses Repo. Gems braucht der Wahl-O-Mat nicht.

## WarEra-Daten

Recherchiert im Koordinationsthread (Live-Abfragen und der API-Explorer von RealMarijn, Stand 2026-12-07). Die WarEra-API ist rein lesend im tRPC-Stil: `GET https://api2.warera.io/trpc/<procedure>?input=<URL-kodiertes JSON>`. Als Dokumentation dient der Explorer unter https://warera.realmarijn.nl/api-explorer; die offizielle Beschreibung unter `/openapi.json` ist veraltet.

| Prozedur | Nutzen |
|---|---|
| `election.getElections {countryId, limit}` | Wahlen eines Landes mit Typ `president`, `congress` oder `congressList` |
| `election.getElection {electionId}` | Kandidierende (`candidates[].user`, `party`, `isElected`), Stimmen (`votes`), Status, `votesStartAt`, `votesEndAt`; beim Typ `congressList` die Listen `lists[]` mit `party`, `members` und `seats` |
| `party.getById {partyId}` | Partei, darunter die Kongressliste (`congressList`) |
| `government.getByCountryId {countryId}`, `government.getCongressSeats {countryId}` | Regierung und Sitze |
| `user.getUserById {userId}` | Profil, darin `country` (Staatsbürgerschaft) |

Beobachtete Zeitleiste: Die Präsidentschaftswahl wird am 1. eines Monats angelegt (Kandidatur), die Abstimmung läuft 24 Stunden ab dem Folgetag; die Kongresswahl wird am 5. angelegt, Abstimmung am 6. und 7. Seit Dezember 2026 wird der Kongress über Parteilisten gewählt (`congressList`). Die nächsten Termine laut Spielkonfiguration: Präsidentschaftswahl ab 2027-01-01, Kongresswahl ab 2027-01-05.

## Architektur (Vorschlag)

- **Ein Dienst bei Railway** im selben Stack wie Verify und Betera: Node 22, TypeScript, Hono mit serverseitigem JSX, Drizzle ORM, Postgres (lokal PGlite), Vitest. Er liefert die bisherige Oberfläche aus, stellt eine kleine API bereit und übernimmt Anmeldung und Bearbeitung. wahl.warera.de zeigt dann per CNAME auf Railway statt auf GitHub Pages; eine einzige Adresse hält Cookies, Sicherheitsrichtlinien und Deploy einfach.
- **Öffentliche API für die Oberfläche:** `GET /api/elections/current?country=<id>` und `GET /api/elections/{id}` liefern Fragen, Parteien und Kandidierende samt Antworten. `app.js` liest diese Daten statt `data.js`; der Abgleich im Browser bleibt, wie er ist.
- **Datenmodell:** Wahlen (WarEra-Wahl-ID, Land, Typ, Phasen, Status), Fragen je Wahl, Fragevorschläge mit Stimmen (eine Stimme je Person und Vorschlag), Kandidatenprofile (Wahl, WarEra-ID, Partei, Vorstellung, Antworten, Begründungen, Zeitpunkt des Einfrierens), Nutzer (Discord-ID, Verify-ID, Rolle).
- **Ein Profil gehört zum WarEra-Konto.** Wechselt in Verify das Discord-Konto zu einem WarEra-Konto, bearbeitet das neue Discord-Konto dasselbe Profil weiter.

## Regeln und Schutz

- Bearbeiten darf nur, wessen verknüpftes WarEra-Konto in der Wahl kandidiert oder auf einer Liste steht. Die Prüfung wiederholt sich beim Speichern, weil Kandidaturen zurückgezogen werden können.
- Fragen vorschlagen und abstimmen dürfen nur verifizierte Bürgerinnen und Bürger des Landes, mit einer Obergrenze an Vorschlägen je Person und Wahl. Eine Stimme je Person und Vorschlag; abgestimmt wird bis zum Ende der Vorschlagsphase, die vor der Kandidatur endet, damit die Kandidierenden die Fragen rechtzeitig kennen.
- Auswahl ohne Redaktion: Am Ende der Vorschlagsphase übernimmt der Dienst die Vorschläge mit den meisten Stimmen, bis die Zahl der Fragen erreicht ist (Einstellung je Wahl, Vorschlag: zehn wie in der heutigen `data.js`). Bei Gleichstand entscheidet der frühere Vorschlag. Die Auswahl läuft automatisch und ist mit den Stimmenzahlen öffentlich nachvollziehbar.
- Admins greifen nur bei Missbrauch ein (Beleidigungen, Spam, Doppelungen, Verstöße gegen die Regeln): Sie blenden einen Vorschlag mit Begründung aus, die im Protokoll bleibt. Sie wählen keine Fragen aus und ändern keine Stimmen. Begründungen und Vorstellungen haben Längengrenzen und werden als reiner Text gespeichert.
- Neutralität: Kandidierende erscheinen in zufälliger oder alphabetischer Reihenfolge; alle Antworten sind öffentlich, darauf weist die Bearbeitungsseite hin.
- Impressum und Datenschutz ausschließlich über Umgebungsvariablen (`LEGAL_NAME`, `LEGAL_ADDRESS`, `LEGAL_EMAIL`), weil dieses Repo öffentlich ist. Verify und Betera tragen dieselben Angaben im Code, weil ihre Repos privat sind; die Werte kopiert der Inhaber bei der Einrichtung in die Variablen des Dienstes.

## Übergang

- Die bisherigen Daten (`data.js`, `candidates_data.json`) werden als abgeschlossene Wahl „Kongresswahlen 2026“ ins Archiv übernommen.
- Formular, CSV und die Python-Skripte bleiben, bis die erste Wahl über das neue System gelaufen ist.

## Phasen

1. **W1:** Dienst, Discord-Anmeldung, Verify-Anbindung, Profilbearbeitung für Kandidierende bei Präsidentschafts- und Kongresswahlen aller Länder, Oberfläche liest aus der API und ist von Anfang an zweisprachig (de/en).
2. **W2:** Fragevorschläge und Abstimmung mit automatischer Übernahme der Fragen mit den meisten Stimmen.
3. **W3:** Archiv vergangener Wahlen, weitere Sprachen nach Bedarf.

## Noch festzulegen (beim Umbau, mit dem Inhaber)

- Zahl der Fragen je Wahl (Vorschlag: zehn) und Obergrenze der Vorschläge je Person.
- Beginn und Ende der Vorschlagsphase im Verhältnis zu den Wahlterminen (siehe beobachtete Zeitleiste oben).
- Sprache der Fragen: Vorschläge stehen in der Sprache, in der sie eingereicht werden; ob Übersetzungen nötig sind, zeigt der Betrieb.
