# Changelog

Alle nennenswerten Änderungen an Global Rescue Multiplayer (GR-MP) werden hier festgehalten.
Neueste Version zuerst.

## 1.1.8 — 2026-12-13

- **Neue Nexus-Fassung ohne eingebautes Update:** `GR-MP-v1.1.8-nexus-windows.zip` / `-nexus-linux.zip` (hier im Release und auf Nexus Mods). Ihre Mod-DLL enthält keine Update-Funktion: kein Update-Hinweis im Hauptmenü, kein Update-Knopf in der Lobby, keine Internet-Abfrage. Neue Versionen installierst du mit ihr von Hand. Läuft beim Host eine andere Version, wirst du gebeten, dieselbe Version von Hand zu installieren.
- **Normale Fassung unverändert:** `GR-MP-v1.1.8-windows.zip` / `-linux.zip` behalten das eingebaute Update.
- **Gleiche Version, gleicher Mod-Abgleich:** Beide Fassungen haben dieselbe Mod-Version und dieselbe Protokoll-Version; der Mod-Abgleich in der Lobby vergleicht nur die Version und behandelt sie deshalb gleich.
- **Spiel-Build 27320811:** Die Mod ist an das Spiel-Update vom 12.12.2026 angepasst. Am Spiel ändert sich dadurch nichts.
- Protokoll-Version 11, **beide Spieler sollten dieselbe Mod-Version (1.1.8) verwenden.** Spielstände und Einstellungen bleiben erhalten.

### English

- **New Nexus edition without the built-in updater:** `GR-MP-v1.1.8-nexus-windows.zip` / `-nexus-linux.zip` (in this release and on Nexus Mods). Its mod DLL has no update function: no update notice in the main menu, no update button in the lobby, no internet check. With it you install new versions by hand. If the host runs another version, you are asked to install the same version by hand.
- **Regular edition unchanged:** `GR-MP-v1.1.8-windows.zip` / `-linux.zip` keep the built-in updater.
- **Same version, same mod check:** both editions have the same mod version and protocol version; the lobby mod check compares only the version and so treats them alike.
- **Game build 27320811:** The mod is adapted to the game update of 2026-12-12. Nothing changes in the game.
- Protocol version 11, **both players should run the same mod version (1.1.8).** Saves and settings are kept.

## 1.1.7 — 2026-12-11

- **Gleiche Einsätze bei Host und Gast:** Der Gast würfelt keine eigenen Zusatzaufgaben (z. B. „Feuer löschen“) und keine eigenen 2x/3x-Multiplikatoren mehr; er übernimmt beides vom Host. Aufgaben und Verletztenzahl sind damit auf beiden Seiten gleich.
- **Zug- und Buseinsätze:** Der entgleiste Zug bzw. Bus steht jetzt auch beim Gast und wird mit dem Einsatz wieder freigegeben.
- **Helfer-Mods:** Kehrt ein Helfer des Gasts ein zweites Mal heim, kommt das jetzt auch beim Host an.
- **Spiel-Build 27264375:** Die Mod ist an den Patch vom 10.12.2026 (Content Update 4) angepasst; der Build-Hinweis im Log entfällt auf diesem Build.
- Protokoll-Version 11, **beide Spieler sollten dieselbe Mod-Version (1.1.7) verwenden.** Spielstände und Einstellungen bleiben erhalten.

### English

- **Same missions for host and guest:** The guest no longer rolls its own extra tasks (such as an added fire to put out) or its own 2x/3x multipliers; it takes both from the host. Tasks and patient counts now match on both sides.
- **Train and bus missions:** The derailed train or bus now also stands on the guest's side and is released when the mission ends.
- **Helper mods:** When a guest's helper goes home a second time, the host now sees that too.
- **Game build 27264375:** The mod is adapted to the patch of 2026-12-10 (Content Update 4); the build note in the log is gone on this build.
- Protocol version 11, **both players should run the same mod version (1.1.7).** Saves and settings are kept.

## 1.1.6 — 2026-12-11

Diese Version fasst die internen Versionen seit 1.0.0 zusammen (1.0.1 bis 1.1.6). Sie ist an **Content Update 4** des Spiels angepasst.

- **Content Update 4:** GR-MP 1.1.6 läuft auf dem aktuellen Spiel-Build **27228721** (Content Update 4, getestet). Die interne Spielversion hat sich mit dem Update mehrfach geändert; Fahrzeugkauf, Einsatzanzeige und Sprachansage beim Gast und die Forschung sind angepasst. Die Build-Prüfung der Lobby kennt intern noch den Beta-Build 27205259; deshalb steht auf 27228721 einmal ein Hinweis im Log. Das ist harmlos, beide Spieler brauchen nur dieselbe Spielversion. **GR-MP 1.0.0 und älter funktionieren auf Content Update 4 nicht mehr.**
- **Mit Sonderrechten fahren:** In den Fahrzeug-Aktionen (neben Waschen, Tanken und Schneeketten) gibt es den neuen Knopf **„Mit Sonderrechten fahren“**. Er schaltet für die gewählten fahrenden Fahrzeuge Blaulicht und Martinshorn mit den Sonderrechten des Spiels ein: das Fahrzeug fährt schneller zu seinem aktuellen Ziel, der Verkehr weicht aus. Am Ziel endet das automatisch; **„Sonderrechte aus“** schaltet vorher ab. Im Koop wirkt der Knopf nur auf eigene Fahrzeuge (der Host darf alle); der andere Spieler sieht und hört Blaulicht und Martinshorn. Auch im Einzelspieler verfügbar.
- **Alarmierung „Nächstes zuerst“:** Das Alarmierungsmenü (F8) schickt das nächste freie Fahrzeug, egal ob es in der Wache steht oder frei unterwegs ist; bei gleicher Entfernung geht das Wachenfahrzeug vor. Auch Fahrzeuge, die per „zu Ort schicken“ an einem Standort warten, sind alarmierbar. Die Ergebniszeile zeigt die Entfernung, z. B. „1× Löschfahrzeug (FW Nord, 3,8 km)“.
- **Skins und Schneeketten im Koop:** Lackiert ein Spieler ein Fahrzeug um, sieht der andere den neuen Skin. Gekaufte Schneeketten hat das Fahrzeug auch beim anderen Spieler; kauft der Gast Ketten, zieht der Host 800 je Fahrzeug vom gemeinsamen Geld ab.
- **Wetter im Koop:** Nur der Host wählt Klima und Extremwetter; der Gast übernimmt dieselben Werte und sieht dazu kurz einen Hinweis.
- **Showroom ohne Pause:** Der Fahrzeug-Showroom pausiert das Koop-Spiel nicht mehr (im Einzelspieler unverändert).
- **Schnittstelle für Zusatz-Mods:** Die Mod bringt eine dritte Datei mit, `GrMp.Extensions.dll`. Darüber können andere Mods im Koop eigene Daten zwischen Host und Gast austauschen. Jede angemeldete Zusatz-Mod steht mit ihrer Version in der Mod-Liste der Lobby; haben Host und Gast unterschiedliche Zusatz-Mods oder Versionen, ist der Start gesperrt (ohne „Trotzdem laden“). Ohne Zusatz-Mod ändert sich nichts.
- **Fehlerbehebungen:** Im **Einzelspieler** mit installierter Mod werden Einsätze wieder abgearbeitet (die Mod hatte die Einsatz-Simulation angehalten). Vom Gast gekaufte Fahrzeuge, die beim Gast unter der Karte hängen blieben, setzt die Mod nach 10 Sekunden auf einen freien Stellplatz der Basis. Entlassungen erzeugen beim anderen Spieler keine Kündigungs-Meldung mehr.
- Benötigt **Content Update 4 (Game-Build 27228721)**. Protokoll-Version 11 — **nicht mit 1.0.0 spielbar; beide Spieler sollten dieselbe Mod-Version (1.1.6) verwenden.** Spielstände und Einstellungen bleiben erhalten.

### English

This release collects the internal versions since 1.0.0 (1.0.1 to 1.1.6). It is adapted to the game's **Content Update 4**.

- **Content Update 4:** GR-MP 1.1.6 runs on the current game build **27228721** (Content Update 4, tested). The game's internals changed several times with this update; vehicle purchase, the guest's mission list and voice announcement and research are adapted. Internally the lobby build check still knows the beta build 27205259; on 27228721 the log therefore shows one note. This is harmless; both players just need the same game version. **GR-MP 1.0.0 and older no longer work on Content Update 4.**
- **Drive with special rights:** The vehicle actions (next to wash, refuel and snow chains) have a new button **"Drive with special rights"**. It turns on blue lights and siren with the game's special rights for the selected moving vehicles: the vehicle drives faster to its current target and traffic gives way. It ends automatically at the target; **"Special rights off"** turns it off earlier. In co-op the button only acts on your own vehicles (the host may use all); the other player sees and hears lights and siren. Also available in single player.
- **Alarm "nearest first":** The alarm menu (F8) sends the nearest free vehicle, whether it stands at its station or drives free; on a tie the station vehicle goes first. Vehicles waiting at a spot after "send to location" can be alarmed too. The result line shows the distance, e.g. "1× fire engine (FW Nord, 3.8 km)".
- **Skins and snow chains in co-op:** If a player repaints a vehicle, the other player sees the new skin. Snow chains bought for a vehicle are on it for the other player too; if the guest buys chains, the host deducts 800 per vehicle from the shared money.
- **Weather in co-op:** Only the host picks climate and extreme weather; the guest takes over the same values and sees a short note.
- **Showroom without pause:** The vehicle showroom no longer pauses the co-op game (single player unchanged).
- **Interface for add-on mods:** The mod ships a third file, `GrMp.Extensions.dll`. Through it other mods can exchange their own data between host and guest in co-op. Every registered add-on mod is listed with its version in the lobby mod list; if host and guest have different add-on mods or versions, the start is blocked (no "Load anyway"). Without add-on mods nothing changes.
- **Fixes:** In **single player** with the mod installed, missions are processed again (the mod had paused the mission simulation). Vehicles bought by the guest that got stuck under the map on the guest's side are moved to a free parking spot of the base after 10 seconds. Dismissals no longer show a resignation message on the other player's side.
- Requires **Content Update 4 (game build 27228721)**. Protocol version 11 — **not playable with 1.0.0; both players should run the same mod version (1.1.6).** Saves and settings are kept.

## 1.0.0 — 2026-12-01

**Erste Vollversion.** Diese Version fasst die internen Versionen seit 0.8.57 zusammen (0.9.0 bis 1.0.0). Kern ist der **Mod-Abgleich in der COOP-Lobby**.

- **Mod-Abgleich in der Lobby:** Die COOP-Lobby vergleicht die GR-MP-Version und die abonnierten Steam-Workshop-Mods von Host und Gast. Unter jedem Spieler steht, ob alles passt; Unterschiede stehen mit ihren Workshop-Namen in einer scrollbaren Liste, eine Mod pro Zeile. Andere BepInEx-Plugins werden nicht verglichen.
- **Start gesperrt bei Unterschieden:** Weichen die Mods ab, ist der Start gesperrt, bis alles passt. Der Host kann mit **„Trotzdem laden“** bewusst trotzdem starten; das gilt nur für genau den angezeigten Unterschied.
- **Mods des Hosts abonnieren, GR-MP angleichen:** Fehlen dem Gast Mods des Hosts, abonniert **„Fehlende Mods abonnieren“** genau diese Mods, erst nach deiner Bestätigung. Hat der Host die neueste veröffentlichte GR-MP-Version und du eine ältere, aktualisierst du direkt aus der Lobby mit dem eingebauten Updater. Nichts wird ohne deine Bestätigung abonniert oder deabonniert.
- **Neustart-Pflicht mit Knopf:** Nach jedem Abonnieren, Deabonnieren und GR-MP-Update muss das Spiel neu starten; bis dahin ist der Start gesperrt und der Gast kann sich nicht bereit melden. Unter **Windows** startet **„Spiel jetzt neu starten“** das Spiel über Steam neu. Unter **Linux/Proton** heißt der Knopf **„Spiel beenden“**: Er beendet das Spiel, danach startest du GR selbst. Als Gast kommst du danach automatisch zurück in dieselbe Lobby (unter Proton, wenn du GR innerhalb von 15 Minuten startest); als Host öffnest du die Lobby neu und lädst erneut ein. Der Hinweis dazu steht vollständig lesbar unter dem Knopf.
- **„Meine Mods wiederherstellen“:** GR-MP merkt sich genau die Mods, die es für den Koop abonniert hat, nie die, die du schon hattest. Zurück im Hauptmenü bietet es an, diese wieder zu deabonnieren; jede Mod lässt sich einzeln abwählen.
- Benötigt das aktuelle Spiel-Update (**Game-Build 25930144**). Protokoll-Version 10 — **beide Spieler müssen dieselbe Mod-Version (1.0.0) verwenden.**

### English

**First full version.** This release collects the internal versions since 0.8.57 (0.9.0 to 1.0.0). Its core is the **mod check in the COOP lobby**.

- **Mod check in the lobby:** The COOP lobby compares the GR-MP version and the subscribed Steam Workshop mods of host and guest. Under each player you see whether everything matches; the differences are listed by their Workshop names in a scrollable list, one mod per row. Other BepInEx plugins are not compared.
- **Start blocked on differences:** If the mods differ, the start is blocked until everything matches. The host can still start with **"Load anyway"**, which applies only to exactly the difference shown.
- **Subscribe to the host's mods, match GR-MP:** If you lack mods of the host, **"Subscribe missing mods"** subscribes to exactly these mods, only after you confirm. If the host runs the latest published GR-MP and you run an older one, you can update right from the lobby with the built-in updater. Nothing is ever subscribed or unsubscribed without your confirmation.
- **Restart with a button:** After subscribing, after removing mods and after a GR-MP update the game must be restarted; until then the start is locked and the guest cannot report ready. On **Windows**, **"Restart game now"** starts the game again through Steam. Under **Linux/Proton** the button is **"Quit game"**: it quits the game, and you start GR again yourself. As a guest you then return to the same lobby automatically (under Proton if you start GR again within 15 minutes); as the host, open the lobby again and invite again. A note under the button says exactly what to do and is fully readable.
- **"Restore my mods":** GR-MP remembers exactly the Workshop mods it subscribed for the co-op, never the ones you already had. Back in the main menu it offers to unsubscribe them again; you can untick every single mod to keep it.
- Requires the current game update (**game build 25930144**). Protocol version 10 — **both players must run the same mod version (1.0.0).**

## 0.8.57 — 2026-12-01

Diese Version fasst die internen Versionen seit 0.8.54 zusammen (0.8.55 bis 0.8.57).

- **Englische Mod-Texte:** Die Texte der Mod folgen jetzt der Spielsprache: Deutsch, wenn das Spiel auf Deutsch steht, sonst Englisch. Das gilt für das Alarmierungsmenü (F8) mit Statusbrett, Alarmergebnis und Stichwort-Editor, für die COOP-Lobby mit den Sitzungsregeln, die Abfrage, wenn der Host gegangen ist, den Update-Hinweis und die Spieleranzeige. Auch „Was ist neu“ zeigt die Änderungen dann auf Englisch; ältere Versionen ohne englischen Text erscheinen auf Deutsch mit dem Hinweis „(German only)“. Gespeicherte Stichworte behalten ihre Namen, nur eine neu angelegte Stichwortliste bekommt englische Namen.
- **Neues Design für das Alarmierungsmenü (F8):** Das Fenster sieht jetzt aus wie eine Leitstellen-Software, dunkel und mit drei Reitern: **Alarmierung**, **Statusbrett** und **Stichworte**. Das X oben rechts schließt es wie F8. Die laufenden Einsätze stehen als scrollende Tabelle mit der Zeit, seit der sie in deiner Liste stehen, und einem Farbbalken für das Alter (blau unter 2 Minuten, gelb unter 10, danach rot). **Verfügbar** zeigt deine Fahrzeuge, die losfahren könnten, in den Spalten Polizei, Feuerwehr, Rettung und SEK; Fahrzeuge auf der Rückfahrt sind mit „(unterwegs)“ markiert. Im Stichwort-Editor sind die Fahrzeugtypen nach Abteilung gruppiert.
- **Geändert — so wird alarmiert:** Ein Klick auf ein Stichwort wählt es jetzt nur aus. Alarmiert wird mit dem großen Button **„Alarmieren: <Stichwort>“**, sobald ein Einsatz und ein Stichwort gewählt sind. Die Alarmierung selbst ist unverändert.
- **Fenster verschiebbar, keine Klicks ins Spiel:** Das F8-Fenster lässt sich an der Titelleiste verschieben, bleibt immer ganz auf dem Bildschirm und behält seine Position bis zum Ende der Sitzung. Klicks und das Mausrad im Fenster erreichen die Karte dahinter nicht mehr; wie bei den Fenstern des Spiels pausiert dabei auch die Kamerasteuerung per Tastatur, solange die Maus über dem Fenster steht.
- Benötigt das aktuelle Spiel-Update (**Game-Build 25930144**). Protokoll-Version 10 — **beide Spieler müssen dieselbe Mod-Version (0.8.57) verwenden.**

## 0.8.54 — 2026-11-03

- **Statusbrett nach Status sortiert (F8):** Das Statusbrett ordnet deine Fahrzeuge jetzt nach Status statt nach Wache: 2 Einsatzbereit auf Wache, 3 Alarmiert / Anfahrt, 4 Am Einsatzort, 1 Frei / Rückfahrt, 7 Transport, 6 Nicht einsatzbereit. Jede Gruppe zeigt ihre Anzahl, und ein Fahrzeug wandert bei einem Statuswechsel von selbst in die passende Gruppe. Jede Zeile nennt weiter die Wache des Fahrzeugs, oben steht je eigener Wache eine Zeile wie „Wache Nord 3/5 einsatzbereit“. Die Besatzungsstärke wird nicht mehr angezeigt.
- **Fahrzeuge auf der Rückfahrt alarmierbar (F8):** Ein Stichwort-Alarm kann jetzt auch eigene Fahrzeuge schicken, die frei unterwegs sind oder zur Wache zurückfahren (Status 1). Fahrzeuge auf der Wache gehen immer zuerst; reichen sie nicht, kommt das nächste Fahrzeug auf der Rückfahrt dran, gemessen ab der Stelle, an der es gerade ist. Fahrzeuge mit Pause nötig oder mit Patient oder Festgenommenem an Bord werden nie geschickt. Im Ergebnis sind sie markiert, z. B. „1× Löschfahrzeug (Wache Nord, unterwegs)“.
- Benötigt das aktuelle Spiel-Update (**Game-Build 25930144**). Protokoll-Version 10 — **beide Spieler müssen dieselbe Mod-Version (0.8.54) verwenden.**

## 0.8.53 — 2026-11-02

Diese Version fasst alle internen Versionen seit 0.8.32 zusammen (0.8.33 bis 0.8.53).

- **COOP-Lobby im Hauptmenü:** Mit **COOP starten** öffnet der Host eine Steam-Freunde-Lobby und lädt per Steam-Overlay ein. Die Lobby zeigt Mitspieler mit Avatar und Mod-Version, jeder Gast klickt **Bereit**, und erst dann lädt der Host über **Spielstand laden** den Spielstand. Unten rechts im Spiel zeigt ein kleiner Hinweis, wer mitspielt; im Hauptmenü steht die installierte Mod-Version. **F9** aus dem laufenden Spiel geht weiterhin.
- **Sitzungsregeln in der Lobby:** Der Host schaltet zusätzliche Wachen-Typen (Polizei, SWAT, Feuerwehr, Rettung) kostenlos frei und stellt **Basen teilen** ein. Die Änderungen wirken sofort, ohne Neustart.
- **Host weg:** Verlässt der Host die Sitzung, kann der Gast **Weiterspielen** (lokal allein) oder **Zurück ins Hauptmenü** wählen.
- **„Was ist neu“ im Spiel:** Ein Knopf im Hauptmenü zeigt die Neuerungen der installierten Version direkt im Spiel. Der Knopf im Update-Hinweis funktioniert jetzt auch unter Proton (Steam-Overlay, sonst Browser).
- **Neu: Alarmierungsmenü (F8):** Einen laufenden Einsatz auswählen und ein **Stichwort** (z. B. „Brand klein“, „Verkehrsunfall“) anklicken: Die Mod schickt passende Fahrzeuge aus deinen **eigenen Wachen**, die nächstgelegene Wache zuerst (Luftlinie, wie im Spiel). Das Ergebnis nennt die Wache je Fahrzeuggruppe, z. B. „Alarmiert: 2 von 2 — 1× Löschfahrzeug (Wache Nord), 1× RTW (Wache Süd)“, und was fehlt. Stichworte lassen sich im Menü anlegen und ändern. Eingehende Anrufe nehmen wie im Einzelspieler die Disponenten im Spiel an.
- **Neu: Statusbrett deiner Wachen (F8):** Je eigene Wache siehst du, wie viele Fahrzeuge einsatzbereit sind, und jedes Fahrzeug mit Status-Ziffer, Text und Farbe: 1 frei unterwegs oder Rückfahrt, 2 einsatzbereit auf der Wache, 3 alarmiert oder auf Anfahrt, 4 am Einsatzort, 6 nicht einsatzbereit (Pause, Tanken, Waschen, Streife), 7 Transport ins Krankenhaus oder Gefängnis. Dazu Besatzung und die Hinweise „Pause“ oder „beschädigt“.
- **Fahrzeuge beim Gast fahren zuverlässig los:** Drückte der Gast „Bereit“, während seine Karte noch lud, bewegte sich bei ihm danach kein Fahrzeug mehr. Behoben.
- **Keine hängenden Einsätze mehr durch die Besatzung:** Ein umgesetzter Mitarbeiter steigt beim Mitspieler auch wirklich um, und alarmierte Fahrzeuge bleiben nicht mehr in der Wache stehen.
- **Einsätze beim Gast:** Neue Einsätze zeigen beim Gast sofort Titel und Aufgaben (statt einer leeren Anzeige), und Aufgaben vor Ort sind sichtbar.
- **Gefängnis und Krankenhaus:** Fahrzeuge mit Festgenommenen oder Patienten fahren auf beiden Seiten zum richtigen Ziel und danach wieder heim.
- **Bauen:** Mehrstöckige Gebäude und das Abreißen von Einrichtungsgegenständen kommen beim Mitspieler richtig an; Bauen auf der Basis des Mitspielers ruckelt nicht mehr.
- **Beta — bekannte Probleme (in Arbeit):** **Rutschstangen** können im Mehrspieler vorerst nicht gebaut werden (für beide Spieler, mit Hinweis; Treppen und das Abreißen bestehender Stangen gehen); gleichzeitiges Bauen auf **dieselbe Stelle** kollidiert (das Geld wird automatisch erstattet); Basis **verkleinern** ist im Mehrspieler gesperrt.
- Benötigt das aktuelle Spiel-Update (**Game-Build 25930144**). Protokoll-Version 10 — **beide Spieler müssen dieselbe Mod-Version (0.8.53) verwenden.**

## 0.8.32 — 2026-10-26

Diese Version fasst die internen 0.8.31 und 0.8.32 zusammen (0.8.32 ist der Versions-Bump für den Update-Test). Die 0.8.30-Fixes sind weiterhin enthalten.

- **Auto-Update:** Die Mod prüft beim Start einmal, ob eine neuere Version veröffentlicht ist, und zeigt im Hauptmenü einen Hinweis. Mit **Jetzt aktualisieren** wird das Release geladen, per SHA-256 geprüft und installiert; danach das Spiel über **Spiel beenden** schließen und normal neu starten. Ändert ein Release BepInEx selbst, bittet der Hinweis um ein manuelles Update.
- **Deine Mitspieler bleiben synchron (0.8.30):** keine „Geister-Insassen" mehr; erledigte Aufgaben bleiben erledigt; der automatische Abgleich beruhigt sich auch bei Zusatzaufgaben und Großereignissen.
- **Beta — bekannte Probleme (in Arbeit):** gleichzeitiges Bauen auf **dieselbe Stelle** kollidiert (das Geld wird automatisch erstattet); Basis **verkleinern** ist im Mehrspieler gesperrt.
- Benötigt das aktuelle Spiel-Update (**Game-Build 25930144**). Protokoll-Version 10 — **beide Spieler müssen dieselbe Mod-Version (0.8.32) verwenden.**

## 0.8.30 — 2026-10-26

- **Keine „Geister-Insassen" mehr.** Bringt ein Fahrzeug des Mitspielers Patienten oder Festgenommene ab, zeigt es danach auf beiden Seiten wieder die richtige Insassen-Zahl an (bisher blieb beim Mitspieler manchmal ein Insasse stehen).
- **Erledigte Aufgaben bleiben erledigt.** Der automatische Abgleich setzt beim Mitspieler abgeschlossene Aufgaben eines Einsatzes nicht mehr fälschlich auf „aktiv" zurück.
- **Automatischer Abgleich auch bei Zusatzaufgaben und Großereignissen.** Während einer Zusatzaufgabe oder eines Großereignisses (z. B. Kirmes) liefen Host und Mitspieler beim Einsatz-Abgleich bisher dauerhaft auseinander. Jetzt vergleichen beide dieselben Einsätze, der Abgleich kommt zur Ruhe.
- **Beta — bekannte Probleme (in Arbeit):** gleichzeitiges Bauen auf **dieselbe Stelle** kollidiert (das Geld wird automatisch erstattet); Basis **verkleinern** ist im Mehrspieler gesperrt.
- Benötigt das aktuelle Spiel-Update (**Game-Build 25930144**). Protokoll-Version 10 — **beide Spieler müssen dieselbe Mod-Version (0.8.30) verwenden.**

## 0.8.29 — 2026-10-20

Diese Version fasst die interne 0.8.28 und 0.8.29 zusammen.

- **Der Mitspieler kann seine eigene Basis vergrößern.** Vergrößert der Client seine Basis, passiert das jetzt auch beim Host; die Kosten bucht wie üblich der Host von der gemeinsamen Kasse. Kostet die Erweiterung im Spiel nichts (z. B. bei manchen Vorlage- oder Spielstand-Basen), ist sie auch im Mehrspieler kostenlos. Das Vergrößern durch den Host kommt wie bisher beim Mitspieler an.
- **Bekannte Einschränkung: Basis verkleinern ist im Mehrspieler vorerst gesperrt (für beide Spieler).** Nur das Vergrößern wird bisher synchronisiert; ein Verkleinern wird mit einem Hinweis abgelehnt.
- **Automatischer Abgleich während der Sitzung.** Laufen Fahrzeuge oder Einsätze zwischen Host und Mitspieler auseinander, gleicht die Mod das jetzt selbstständig wieder an. Abweichungen bei Gebäuden werden vorerst nur erkannt und im Log vermerkt, noch nicht automatisch repariert.
- **Flüssiger:** Wenn der Mitspieler seine Basis vergrößert oder eine neue gründet, gibt es beim Host keinen kurzen Hänger mehr.
- **Bessere Fehlerberichte:** Das Log nennt bei Einsätzen und Aufgaben jetzt deren Namen — das hilft uns, gemeldete Probleme schneller zu finden.
- **Beta — bekannte Probleme (in Arbeit):** gleichzeitiges Bauen auf **dieselbe Stelle** kollidiert (das Geld wird automatisch erstattet); Basis **verkleinern** ist im Mehrspieler gesperrt (siehe oben).
- Benötigt das aktuelle Spiel-Update (**Game-Build 25930144**). Protokoll-Version 10 — **beide Spieler müssen dieselbe Mod-Version (0.8.29) verwenden**; mit einer älteren Version beim Mitspieler kommt das Vergrößern der Basis nicht an.

## 0.8.27 — 2026-10-19

- **Update-Pflicht nach dem Spiel-Update vom 16.10.: bitte beide Spieler auf 0.8.27 aktualisieren.** Das Spiel-Update (Build 25930144) hat interne Namen geändert, auf die die Mod angewiesen ist. Ältere Mod-Versionen (bis 0.8.26) laufen darauf nur eingeschränkt — u. a. kann der Mitspieler keine Fahrzeuge zu Einsätzen alarmieren. 0.8.27 behebt das.
- **Mitspieler kann wieder Einsätze fahren.** Fahrzeuge des Mitspielers lassen sich wieder zu Einsätzen alarmieren.
- **Forschung funktioniert wieder korrekt.** Durch Forschung freigeschaltete Fahrzeuge kommen beim Mitspieler an; Forschung kaufen bleibt wie bisher Sache des Hosts.
- **Verkehrskontrollen wieder korrekt.** Kontrollen, Verstöße und Bußgelder werden wieder nur beim Host gezählt (keine doppelte Wertung).
- **Weitere Korrekturen für den neuen Spiel-Build:** Abteilungen, Fahrzeugkauf, Abriss-Erstattung und Parkplatz-Zuweisung beim Mitspieler. Außerdem läuft das Übernehmen großer Bauten des Mitspielers noch etwas flüssiger.
- **Beta — bekannte Probleme (in Arbeit):** gleichzeitiges Bauen auf **dieselbe Stelle** kollidiert (das Geld wird automatisch erstattet); das **Vergrößern der Basis durch den Client** wird noch nicht synchronisiert.
- Benötigt das aktuelle Spiel-Update (**Game-Build 25930144**). Protokoll-Version 10 — **beide Spieler müssen dieselbe Mod-Version (0.8.27) verwenden.**

## 0.8.26 — 2026-10-19

- **0.8.25-Mitspieler: bitte unbedingt auf 0.8.26 aktualisieren.** Ein Mitspieler, der auf 0.8.25 bleibt, behält bei sich lokal eigene „Phantom-Absperrungen", die beim Host gar nicht existieren. Erst das Update auf **0.8.26** entfernt diese. Am besten fahren wie immer **beide Spieler dieselbe Version**.
- **Großeinsatz-Absperrungen sind wieder nur beim Host.** Straßensperrungen bei einem Großeinsatz plant jetzt wieder **nur der Host**; der Knopf „Straßensperrung planen" ist beim Mitspieler nicht mehr vorhanden. Die vom Host gesetzten Absperrungen (Pfosten/Band) sieht der Mitspieler weiterhin ganz normal.
- **Einheiten fahren nach dem Schichtende eines Großeinsatzes wieder heim.** Nach dem Ende eines Großeinsatzes (z. B. Stadtfest) kehren die Fahrzeuge des Mitspielers jetzt wieder zur Wache zurück, statt an der Einsatzstelle stehen zu bleiben.
- **Beta — bekannte Probleme (in Arbeit):** gleichzeitiges Bauen auf **dieselbe Stelle** kollidiert (das Geld wird automatisch erstattet); das **Vergrößern der Basis durch den Client** wird noch nicht synchronisiert.
- Benötigt weiterhin das aktuelle Spiel-Content-Update (Game-Build 25882902). Protokoll-Version 10 — **beide Spieler müssen dieselbe Mod-Version (0.8.26) verwenden.**

## 0.8.25 — 2026-10-19

- **Fahrzeug-Besatzung wird beim Mitspieler wieder stabil angezeigt.** Welche Mitarbeiter einem Fahrzeug zugeteilt sind, zeigt der Mitspieler jetzt wieder direkt und zuverlässig an (wie in früheren Versionen). Dazu weitere interne Stabilitäts-Korrekturen.
- **Großeinsätze (Beta, in Arbeit):** An der Darstellung und Bedienung der Großeinsatz-**Absperrungen** beim Mitspieler wird weiter gearbeitet (u. a. der Knopf „Straßensperrung planen"). Diese Punkte sind **noch nicht abschließend getestet** — bitte als Beta betrachten.
- **Beta — bekannte Probleme (in Arbeit):** gleichzeitiges Bauen auf **dieselbe Stelle** kollidiert (das Geld wird automatisch erstattet); das **Vergrößern der Basis durch den Client** wird noch nicht synchronisiert.
- Benötigt weiterhin das aktuelle Spiel-Content-Update (Game-Build 25882902). Protokoll-Version 10 — **beide Spieler müssen dieselbe Mod-Version (0.8.25) verwenden.**

## 0.8.20 — 2026-10-14

- **Leistung: flüssigeres Bauen und Umbauen von Basen beim Mitspieler.** Große Räume oder Flächen, die der Host baut, wurden beim Mitspieler bisher in einem Rutsch übernommen und verursachten kurze Standbilder. Das wird jetzt über mehrere Einzelbilder verteilt und läuft spürbar glatter. Dazu weitere interne Stabilitäts-Korrekturen.
- **Beta — bekannte Probleme (in Arbeit):** gleichzeitiges Bauen auf **dieselbe Stelle** kollidiert (das Geld wird automatisch erstattet); das **Vergrößern der Basis durch den Client** wird noch nicht synchronisiert.
- Benötigt weiterhin das aktuelle Spiel-Content-Update (Game-Build 25882902). Protokoll-Version 10 — **beide Spieler müssen dieselbe Mod-Version (0.8.20) verwenden.**

## 0.8.19 — 2026-10-14

- **Großeinsätze (R73): bessere Darstellung beim Mitspieler.** Bei den **Absperrungen** eines Großeinsatzes erscheinen die roten Markierungen „wo absperren“ jetzt schon **während der Planung**, und das **Absperr-Fahrzeug fährt beim Mitspieler sichtbar zur Sperrstelle**, statt in der Basis zu stehen. Zusätzlich sind **Ruckler in der Endphase** eines Großeinsatzes beim Mitspieler behoben.
- **Basis: Löschen und Straßen-Anbindung werden synchronisiert.** Das **Löschen einer Basis** wird jetzt zum Mitspieler übertragen, und die **Straße einer neu gegründeten Basis** erscheint wieder auf beiden Seiten.
- Benötigt weiterhin das aktuelle Spiel-Content-Update (Game-Build 25882902). Protokoll-Version 10 — **beide Spieler müssen dieselbe Mod-Version (0.8.19) verwenden.**

## 0.8.18 — 2026-10-14

- **Leistungs-Hotfix (R72):** Beim Anklicken von Fahrzeugen entstand ein Schwall an Besatzungs-Updates, der den Host kurz einfrieren ließ und beim Mitspieler sekündliche Ruckler verursachte. Das ist behoben — Besatzungs-Änderungen werden gebündelt und sparsamer übertragen.
- Hinweis: Besatzungs-Änderungen (zuweisen/freigeben) erscheinen beim Mitspieler jetzt bis **~1,5 s verzögert** (bewusst, gegen den Update-Schwall).
- Benötigt weiterhin das aktuelle Spiel-Content-Update (Game-Build 25882902). Protokoll-Version 10 — **beide Spieler müssen dieselbe Mod-Version (0.8.18) verwenden.**

## 0.8.17 — 2026-10-14

- **Angepasst an das aktuelle Spiel-Content-Update (Game-Build 25882902).** Diese Version benötigt das aktuelle Update von Global Rescue. Die alte Version 0.8.5 war für die vorherige Spielversion und funktioniert seit dem Content-Update **nicht mehr** — bitte auf 0.8.17 aktualisieren.
- Seit 0.8.5 zahlreiche Stabilitäts- und Synchronisations-Verbesserungen (Bauen/Abriss, Einsätze, Crew, Kredite, Blitzer/Großeinsätze u. a.).
- **Beta — bekannte Probleme (in Arbeit):** gelegentliche Mikroruckler im Multiplayer; gleichzeitiges Bauen auf **dieselbe Stelle** kollidiert (das Geld wird automatisch erstattet); das **Vergrößern der Basis durch den Client** wird noch nicht synchronisiert.
- Hinweis: Protokoll-Version 10. **Beide Spieler müssen dieselbe Mod-Version (0.8.17) verwenden.**

## 0.8.5 — 2026-10-12

- **Verkehrs-, Geschwindigkeits- und Alkoholkontrollen** werden jetzt zwischen Host und Mitspieler synchronisiert — beide sehen dieselben laufenden Kontrollen, und die Zähler (geprüft / Verstöße / Bußgelder) gleichen sich ab.
- Hinweis: Protokoll-Version 9. **0.8.5 ist nicht mit 0.8.4 oder älter kompatibel** — ein älterer Mitspieler kann sich nicht verbinden, **beide müssen auf 0.8.5 aktualisieren**.

## 0.8.4 — 2026-10-12

- Die Freischaltung „Einsatzgebiet vergrößern" (zusätzliche Karten-Kacheln) kommt jetzt **live beim Mitspieler** an — beide sehen dasselbe erweiterte Einsatzgebiet.
- Hinweis: Protokoll-Version 8. 0.8.4 ist mit 0.8.3 kompatibel, aber **nicht** mit 0.8.2 oder älter — beide Spieler müssen mindestens auf 0.8.3 aktualisieren.

## 0.8.0 — 2026-10-12

Erste öffentliche Version.

- Koop-Multiplayer für zwei Spieler: gemeinsam eine Welt spielen — zusammen bauen, Einsätze fahren und die Wache managen.
- Ein Spieler ist Host (maßgeblich für Einsätze und Geld), der andere tritt als Client bei und erhält den Spielstand des Hosts.
- Installation und Download: siehe [Releases](https://github.com/muhzn1991/GlobalRescue-MP/releases) und die README.
