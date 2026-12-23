# MacBook Pro 3D · Labor für Rechnerarchitektur und Betriebssysteme

Ein browserbasierter Lehrsimulator für eine Referenzkonfiguration des 14-Zoll-MacBook-Pro (2021, A2442), gebaut mit React 18, TypeScript, Three.js, Zustand, Vite und Vitest. Die Anwendung simuliert Hardware- und Betriebssystemmechanismen; sie führt kein echtes macOS aus und steuert keine reale Hardware.

## Start

Node.js 18+ und npm werden benötigt:

```bash
npm ci
npm run dev
npm test           # 85 Vitest-Fälle
npm run build      # Ausgabe in dist/
```

Öffne <http://127.0.0.1:5191>. Im Audit wurden nur die npm-Befehle geprüft: `npm ci`, `npm test`, `npm run typecheck` und `npm run build` waren in einer Linux-Cloud-Umgebung erfolgreich. Es gibt zusätzlich eine pnpm-Lockdatei, deren Pfad nicht geprüft wurde. Kein GitHub-Actions-Workflow ist vorhanden; die Ergebnisse sind lokal/manuell.

## Inhalte

Enthalten sind eine codegenerierte MacBook-Demontage, Boot-/Datenfluss-Szenarien, ein didaktischer M1-Pro/AArch64-Simulator, CPU-/Speicher-/SSD-/GPU-Experimente sowie Scheduler- und Wärmemodelle. Provenance-Badges unterscheiden offizielle Angaben, iFixit-Beobachtungen, abgeleitete Werte und Lehrabstraktionen. Die Modelle sind erklärende Näherungen, keine Messungen oder Produktionssimulatoren.

## Grenzen der Prüfung

`npm test` meldet aktuell 3 Testdateien und 85 erfolgreiche Tests. `scripts/browser-smoke.mjs` definiert 13 CDP-/Chrome-Prüfungen für WebGL, Datenflüsse, AArch64, Speicher, SSD, GPU, Scheduler/Temperatur und drei schmale Layouts. Die historische 12/12-Prüfung bleibt von der noch nicht vollständig ausgeführten 13er-Prüfung getrennt; aus dem Skript folgt kein 13/13-Ergebnis. Eine vollständige Browser-/WebGL-Abnahme wird nicht behauptet.

CPU-, Boot-, Adress-, Cache-, Zeit- und Wärmemodelle sind vereinfacht. Die Anwendung führt kein echtes macOS aus; als abgeleitet oder didaktisch markierte Werte müssen keinem physischen Gerät entsprechen.

## Lizenz

MIT License; siehe [LICENSE](LICENSE).
