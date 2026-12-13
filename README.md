# Global Rescue Multiplayer (GR-MP)

Koop-Multiplayer-Mod für **Global Rescue**. Zwei Spieler spielen gemeinsam in einer Welt: zusammen bauen, Einsätze fahren und die Wache managen. Ein Spieler ist **Host**, der andere **Client**. Der Host ist dabei für Einsätze und Geld maßgeblich (host-autoritativ), damit beide Seiten denselben Spielstand sehen.

> **Beta.** Bisher mit zwei Spielern getestet. Es können Fehler auftreten — Bugreports sind willkommen (siehe unten).

## Installation

1. Das Release-Zip herunterladen (siehe [Releases](https://github.com/muhzn1991/GlobalRescue-MP/releases)).
2. In das **Spielverzeichnis** von Global Rescue entpacken (dort, wo die Spiel-Programmdatei liegt).
3. Spiel normal starten — **fertig**.

**BepInEx ist im Zip enthalten** (Version 5.4.23) — keine separate Installation nötig.

**Beide Spieler müssen exakt dieselbe Mod-Version verwenden.** Unterschiedliche Versionen können sich nicht verbinden.

**Normale oder Nexus-Fassung (ab 1.1.8):** Die normalen Zips (`…-windows.zip` / `…-linux.zip`) enthalten ein eingebautes Update: Die Mod prüft beim Start einmal, ob eine neuere Version veröffentlicht ist, und bietet sie im Hauptmenü an. Die Nexus-Fassung (`…-nexus-windows.zip` / `…-nexus-linux.zip`, hier in den Releases und auf Nexus Mods) hat diese Funktion nicht; neue Versionen lädst du dann von Hand herunter und entpackst sie wie oben. Sonst sind beide Fassungen gleich: dieselbe Version gilt im Mod-Abgleich der Lobby als gleich, egal welche Fassung.

**Kompatibilität:** aktuelles Spiel-Update, **Game-Build 27320811** (Update vom 12.12.2026) → Mod **v1.1.8**. Die ältere **v1.0.0** war für den Build 25930144 vor Content Update 4 und funktioniert seit Content Update 4 **nicht mehr**; **v0.8.5** (Build 24991330) ist ebenfalls veraltet (deprecated). Immer die neueste Version aus den [Releases](https://github.com/muhzn1991/GlobalRescue-MP/releases) verwenden.

## Verbindung

- Der **Host** startet eine Sitzung aus dem laufenden Spiel heraus.
- Der **Client** tritt der Sitzung bei und erhält den Spielstand des Hosts übertragen.

Die genauen Schritte stehen in der dem Release beiliegenden Kurzanleitung.

## Mehr Wachen-Typen von Anfang an (optional)

Standardmäßig startet ihr nur mit der Fachrichtung, mit der der geladene Spielstand begonnen hat. Der **Host** kann weitere Wachen-Typen von Anfang an **kostenlos** freischalten.

Die Konfigurationsdatei `BepInEx/config/globalmp.spectator.cfg` wird von BepInEx erst beim **ersten Spielstart mit installiertem Mod** angelegt. Also zuerst die Mod installieren, das Spiel einmal starten und wieder beenden — danach ist die Datei da und kann bearbeitet werden.

Dort im Abschnitt `[Gr27]` die Zeile `StartDepartments` setzen, z. B.:

```
StartDepartments = Rescue,Police
```

- Gültige Werte (kommagetrennt): `Police`, `Swat`, `FireDepartment`, `Rescue`.
- Leer (Standard) = keine zusätzliche Fachrichtung.
- Diese Einstellung macht nur der **Host**; die Freischaltung gilt für **beide** Spieler (der Shop des Clients öffnet sich, sobald der Host sie spiegelt).
- Jede so freigeschaltete Fachrichtung erhöht zusätzlich das Basen-Limit um **+1**.

## Bekannte Einschränkungen

- Beta-Stand; getestet mit zwei Spielern.
- Der Host bleibt für Einsätze und Geld die maßgebliche Seite.

## Fehler melden

- Nutze die [Issues](https://github.com/muhzn1991/GlobalRescue-MP/issues) (Vorlage „Bug Report").
- **Logs:** `BepInEx/LogOutput.log` auf **beiden** Seiten. Die Datei wird **bei jedem Spielstart überschrieben** — bitte **vor einem Neustart sichern** und beide Logs an den Bugreport anhängen.

---

## English summary

**Global Rescue Multiplayer (GR-MP)** is a cooperative multiplayer mod for *Global Rescue*. Two players share one world — build together, run missions, manage the station. One player **hosts**, the other **joins** as a client; the host is authoritative for missions and money so both sides stay in sync.

**Install:** download the release zip and unzip it into the game directory (where the game executable lives), then launch the game — done. **BepInEx is bundled in the zip** (5.4.23), no separate install needed. Both players must run the **exact same mod version**. Requires the **current game update (build 27320811, update of 2026-12-12)** → mod **v1.1.8**; the older **v1.0.0** was for build 25930144 before Content Update 4 and no longer works since Content Update 4; **v0.8.5** (build 24991330) is deprecated as well. Always use the latest [release](https://github.com/muhzn1991/GlobalRescue-MP/releases).

**Regular or Nexus edition (since 1.1.8):** the regular zips (`…-windows.zip` / `…-linux.zip`) have a built-in updater (one check per launch, offered in the main menu). The Nexus edition (`…-nexus-windows.zip` / `…-nexus-linux.zip`, in these releases and on Nexus Mods) has no updater; download new versions by hand and unzip them the same way. Otherwise both editions are the same: the same version counts as equal in the lobby mod check, whichever edition.

**More station types from the start (optional):** the **host** can unlock extra department types for free at session start. BepInEx only writes `BepInEx/config/globalmp.spectator.cfg` on the **first launch with the mod installed**, so install the mod, start the game once and quit, then edit it: in section `[Gr27]`, set `StartDepartments` to a comma list of `Police`, `Swat`, `FireDepartment`, `Rescue` (e.g. `StartDepartments = Rescue,Police`; empty = none). It applies to **both** players, and each unlock also raises the base limit by **+1**.

**Connect:** the host starts a session in-game; the client joins and receives the host's save.

**Beta** — tested with two players; expect rough edges. Report bugs via [Issues](https://github.com/muhzn1991/GlobalRescue-MP/issues). Logs live at `BepInEx/LogOutput.log` on **both** sides and are **overwritten on every launch — save them before restarting** and attach both.

---

Lizenz: MIT (nur der Mod — das Spiel Global Rescue gehört seinen Entwicklern). Siehe [LICENSE](LICENSE).
