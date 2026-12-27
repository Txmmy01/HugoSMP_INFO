# HugoSMP – Der komplette Überblick

Dieser Guide fasst die wichtigsten Funktionen von HugoSMP für neue Spieler zusammen. Die Informationen orientieren sich am offiziellen HugoSMP-Guide. Serverfunktionen und Preise können sich durch Updates ändern. Die aktuellen Angaben stehen im Spiel mit `/guide` und online unter [hugosmp.net/guide](https://www.hugosmp.net/guide/).

## 1. Was ist HugoSMP?

HugoSMP ist ein Survival-Multiplayer-Server von LetsHugo. Spieler bauen eigene Bases, sammeln Ressourcen, farmen, handeln miteinander und können PvP spielen. Zum SMP gehören unter anderem eine große Welt, ein Auktionshaus, Orders, Clans, Spawner und Maparts.

Neben dem SMP gibt es im Netzwerk auch HugoPVP und HugoWorld.

## 2. Server beitreten

**Serveradresse:** `HugoSMP.net`

- **Java Edition:** Die Adresse `HugoSMP.net` in der Serverliste eintragen.
- **Bedrock Edition:** Ebenfalls `HugoSMP.net`, dazu den Port **19132** eintragen.
- Java und Bedrock spielen gemeinsam auf derselben Welt.

Auf Java werden laut offizieller Webseite Versionen von 1.21.4 bis 26.4.1 unterstützt. Als empfohlene Version wird 26.4.1 genannt. Da sich Versionen ändern können, vor dem Beitritt die aktuelle Angabe auf der [offiziellen Webseite](https://www.hugosmp.net/) prüfen.

Bei Bedrock wird das Server-Resourcepack automatisch geladen. Einige Menüs sehen anders aus als auf Java: Bedrock verwendet bei manchen Funktionen Formulare und Chat-Befehle statt anklickbarer Java-Menüs. Für Konsolen können zusätzliche Schritte nötig sein; dazu hilft der offizielle Discord.

## 3. Erste Schritte und die Welt

Die Overworld ist 300.000 × 300.000 Blöcke groß. Mit `/rtp` öffnet sich ein Menü, in dem Overworld, Nether oder End ausgewählt werden. Die Reise ist kostenlos und führt an einen sicheren zufälligen Ort.

Am Spawn gibt es außerdem eine RTP-Zone. Spieler, die beim Ablauf des Countdowns darin stehen, werden gemeinsam teleportiert. Dabei können auch unbekannte Spieler mitreisen.

Nach der Ankunft empfiehlt es sich, direkt ein Home zu setzen:

```
/sethome base
```

Mit `/home base` geht es später zurück. Ohne Premium gibt es drei Homes, mit Premium sechs. Mit `/spawn` geht es zurück zum Spawn.

Homes lassen sich über `/home` verwalten. In bestimmten Bereichen wie Duell-Arenen, Events, HugoWorld und der AFK-Welt können keine Homes gesetzt werden.

## 4. Base, Griefing und Sicherheit

Auf HugoSMP gibt es **keinen Grundstücksschutz**. Außerhalb des geschützten Spawns können andere Spieler Bases raiden oder griefen: Sie können Gebäude abbauen, Kisten öffnen und Items mitnehmen. Deshalb:

- Eine Base möglichst versteckt bauen.
- Koordinaten nur mit vertrauten Spielern teilen.
- Fremde nicht leichtfertig mit `/tpahere` zur Base holen.
- Wertvolle Items in der Enderchest lagern.
- Vor einem Kampf wertvolle Ausrüstung sicher verstauen.

Die Enderchest ist besonders wichtig: Ihr Inhalt ist an den Spieler gebunden und bleibt auch dann sicher, wenn die Base ausgeraubt wird. Sie hat standardmäßig 27 Plätze; mit Premium sind es 54. Eine Enderchest kann normal gecraftet oder im `/shop` für 1.000 Ingame-Geld gekauft werden.

## 5. Geld verdienen

Es gibt mehrere Wege, Geld zu verdienen:

### Direkt an den Server verkaufen

Mit `/sell` werden geeignete Items an den Server verkauft. `/worth` zeigt den Verkaufspreis. Nicht jedes Item wird angekauft.

### Sellmulti

Der Sellmulti erhöht den Verkaufspreis in den jeweiligen Kategorien, wenn genug Items verkauft wurden. Der Bonus kann laut offiziellem Guide bis zum 3,0-fachen steigen. `/sellmulti` zeigt Kategorien und Fortschritt. Der Fortschritt wird stufenweise gesammelt; für die nächste Stufe zählt jeweils der Verkauf ohne Bonus.

### Monatliche Sell-Meta

Ungefähr jeden Monat gibt es eine neue Meta: Bei einem bestimmten Item wird der Preis in `/sell` deutlich angehoben. Dadurch kann es sich besonders lohnen, genau dieses Item zu farmen und zu verkaufen. Die betroffenen Items wechseln. Deshalb regelmäßig die aktuellen Server-News und den Preis mit `/worth` prüfen.

### Orders

Mit `/order` beziehungsweise `/orders` lassen sich Bestellungen anderer Spieler ansehen. Gesuchte Items können geliefert werden; nach erfolgreicher Lieferung wird das Geld direkt gutgeschrieben. Es können Gebühren und Steuern anfallen. Die genauen Bedingungen werden im Order-Menü angezeigt.

### Auktionshaus

Mit `/ah` öffnet sich das Auktionshaus. Dort werden Items von Spielern zu festen Preisen angeboten. Es gibt keine Auktion mit Geboten: Der Käufer bezahlt den eingestellten Preis.

Zum Suchen kann `/ah <Suchbegriff>` verwendet werden. Zum Verkaufen kann ein Item über das Menü eingestellt oder mit `/ah sell <Preis>` angeboten werden. Eine Auktion läuft 24 Stunden. Beim Einstellen fällt eine Gebühr von 1 % an, die nicht erstattet wird. Beim Verkauf kommt eine zusätzliche Steuer hinzu. Die Höhe hängt vom Betrag ab und wird im Menü angezeigt.

### Weitere Einnahmen

Für jede Stunde Spielzeit gibt es einen Key. Mit `/common` kann dieser gegen ein verzaubertes Diamant-Item der eigenen Wahl eingetauscht werden. Weitere Informationen zu Geld, Keys und Sellmulti stehen im [Wirtschafts-Guide](https://www.hugosmp.net/guide/wirtschaft/).

## 6. Shop, Stars, Gems und Premium

Der Ingame-Shop wird mit `/shop` geöffnet. Dort gibt es ausgewählte Items, die mit Ingame-Geld gekauft werden können. Im Shop gibt es außerdem einen Bereich, in dem Stars gegen Spawner getauscht werden können.

Stars können mit `/afk` gesammelt werden; diese Funktion ist laut Guide nur auf Java verfügbar und benötigt ein HugoAuth-Konto.

Gems und Premium gehören zum Echtgeld-Shop und sind nicht dasselbe wie Ingame-Geld. Der offizielle Shop ist [shop.hugosmp.net](https://shop.hugosmp.net/). Ingame-Geld wird vom Server nicht gegen Echtgeld verkauft. Angebote von fremden Spielern, die Ingame-Geld gegen echtes Geld verkaufen, sind nicht offiziell.

`/trash` öffnet einen Mülleimer und ist eine Premium-Funktion. Items, die beim Schließen darin liegen, sind endgültig weg.

## 7. Spawner

HugoSMP-Spawner erzeugen Drops, ohne dass dafür normale Mobs erscheinen müssen. Die Items werden im Lager des Spawners gesammelt. Ein Spieler muss sich in der Nähe befinden, ungefähr innerhalb von 64 Blöcken.

Ein Rechtsklick öffnet das Spawner-Menü. Dort können Drops entnommen, verworfen oder über „Sell all“ verkauft werden. Wichtig: Beim direkten Verkauf aus dem Spawner zählt der Sellmulti nicht. Für den Sellmulti müssen die Drops entnommen und mit `/sell` verkauft werden.

Spawner desselben Typs können gestapelt werden. Bis zu 640 Spawner passen auf einen Block. Jeder weitere Spawner erhöht die Produktion und den Lagerplatz. Ist das Lager voll, werden keine weiteren Items gespeichert.

Zum Abbauen müssen die Drops vorher entnommen werden. Außerdem wird eine Spitzhacke mit Behutsamkeit benötigt. Spawner sind nicht über das Auktionshaus oder Orders handelbar; sie müssen direkt übergeben werden.

## 8. Star-Tools

Star-Tools sind besondere Werkzeuge, die jeweils drei Tage ab Kauf nutzbar sind. Laut Guide kosten sie je 750 Gems:

- **Star Pickaxe:** baut Blöcke in einem 3×3-Bereich ab.
- **Star Shovel:** gräbt einen 3×3-Bereich aus.
- **Star Axe:** fällt Bäume samt Blättern.
- **Star Bucket:** nimmt bis zu 27 Wasser- oder Lava-Blöcke in einem 3×3×3-Bereich auf.
- **Star Sell Axe:** verkauft den Inhalt einer abgebauten Kiste; die Kiste selbst bleibt stehen. Der Sellmulti zählt dabei mit.

Bei Star Pickaxe und Star Axe kann Behutsamkeit durch Schleichen und Rechtsklick beziehungsweise mit `/toggle` umgeschaltet werden.

## 9. Maparts

Ein Mapart ist ein Bild, das aus Blöcken gebaut und auf einer Minecraft-Karte gespeichert wird. Die Fläche beträgt 128 × 128 Blöcke; jeder Block entspricht einem Pixel.

Für ein Mapart wird eine freie Fläche gesucht. Mit einer leeren Karte in der Haupthand und einem Rechtsklick wird der angezeigte Bereich festgelegt. Danach wird das Motiv in diesem Bereich gebaut und mit einer weiteren leeren Karte aufgenommen.

Das erste Bild ist das Original. Kopien können am Kartentisch mit dem Original und einer leeren Karte erstellt werden. Nur vom Original lassen sich weitere Kopien herstellen. Kopien können im Auktionshaus verkauft werden. Das Original sollte deshalb nicht unüberlegt verkauft werden. Am Spawn und in der AFK-Welt können keine Maparts aufgenommen werden.

## 10. Clans

Ein Clan ist eine Gruppe mit eigenem Kürzel, Clan-Chat und gemeinsamem Home. Das Clan-Menü öffnet sich mit `/clan`.

Ein Clan kann über das Menü oder mit `/clan create <Name> <Kürzel>` gegründet werden. Der Name hat 3 bis 16 Zeichen, das Kürzel 2 bis 5. Die Gründung ist kostenlos. Ohne Premium passen bis zu 10 Spieler in einen Clan, mit Premium bis zu 30.

Mitglieder können je nach Rang unterschiedliche Rechte haben. Einladungen werden mit `/clan invite <Spieler>` verschickt. Das gemeinsame Home wird mit `/clan home` erreicht. Clan-Duelle sind ebenfalls verfügbar.

## 11. Freunde, Chat und Voice

Mit `/friend add <Spieler>` wird eine Freundschaftsanfrage verschickt. Nach Annahme erscheint der Spieler in der Freundesliste. Ohne Premium sind bis zu 20 Freunde möglich, mit Premium 50.

Private Nachrichten funktionieren mit `/msg <Spieler> <Nachricht>`. Mit `/r <Nachricht>` wird auf die letzte private Nachricht geantwortet. Wer private Nachrichten senden darf, lässt sich in den Einstellungen regeln.

Auf Java kann optional Simple Voice Chat verwendet werden. Dafür wird die Mod benötigt. Der Voice-Chat ist freiwillig; ohne Mod funktioniert das normale Spielen weiterhin. Für Voice-Gruppen gibt es Einladungsfunktionen im Spiel.

Mit `/language` wird die Sprache eingestellt. HugoSMP bietet laut Guide 27 Sprachen und kann Chat-Nachrichten automatisch übersetzen.

## 12. PvP, Duelle und Kopfgeld

Außerhalb des geschützten Spawns können Spieler einander angreifen. Bei einem Tod im PvP fällt das Inventar auf den Boden.

Nach einem Treffer befindet sich ein Spieler 20 Sekunden im Kampf. Jeder weitere Treffer setzt die Zeit zurück. Während des Kampfes sind Teleports sowie bestimmte Funktionen wie Enderchest, Auktionshaus und `/sell` gesperrt. Wer sich im Kampf ausloggt, verliert sein Inventar an der Stelle.

Mit `/duel` kann nach einem passenden Gegner gesucht werden. Dabei wird mit der Ausrüstung gekämpft, die sich gerade im Inventar befindet. Wer verliert, verliert sein Inventar. Es gibt außerdem direkte Herausforderungen mit `/duel <Spieler>`. Die Annahme erfolgt innerhalb von 60 Sekunden.

Mit `/bounty` können Kopfgelder angesehen und ausgesetzt werden. Wer das Ziel tötet, erhält das Kopfgeld abzüglich 5 % Steuer. Die genauen Regeln stehen im [PvP-Guide](https://www.hugosmp.net/guide/pvp/).

## 13. Einstellungen

Mit `/settings` wird das Einstellungsmenü geöffnet. Dort lassen sich unter anderem Privatsphäre, Chat, Teleport-Anfragen, Kontostand-Anzeige, Enderchest-Zugriff, Clan-Leuchten und Mob-Spawns einstellen.

Besonders nützlich für neue Spieler:

- Festlegen, wer private Nachrichten senden darf.
- Festlegen, wer TPA-Anfragen schicken darf.
- Entscheiden, ob andere den Kontostand sehen.
- Prüfen, ob Monster in der Nähe spawnen dürfen.
- Sprache und Chat-Übersetzung anpassen.

## 14. Sicherheit, Regeln und Support

Mit `/regeln` wird das Regelwerk geöffnet. Die Regeln gelten auch im Voice-Chat und auf dem Discord.

Verdächtige Spieler können über `/report <Spieler>` gemeldet werden. Chat-Nachrichten lassen sich mit `/chatreport <Spieler>` melden. Bugs können mit `/bug` gemeldet werden. Für Beweise und weitere Hilfe kann über das HugoAuth-Konto ein Ticket erstellt werden.

Zum Schutz des Kontos sollte die Zwei-Faktor-Sicherung eingerichtet werden. Der Befehl dafür ist `/2fa`. Passwörter und Login-Codes gehören niemals in den Chat oder an andere Spieler.

## 15. Voten

Mit `/vote` wird der Vote-Link angezeigt. Für HugoSMP kann einmal täglich auf einer Serverliste abgestimmt werden. Zum Voten wird kein Microsoft-Passwort benötigt. Vote-Links am besten direkt über den Ingame-Befehl oder die offizielle Webseite öffnen.

## Offizielle Links

- [HugoSMP-Webseite](https://www.hugosmp.net/)
- [Kompletter offizieller Guide](https://www.hugosmp.net/guide/)
- [Offizieller Discord](https://discord.gg/hugosmp)
- [Offizieller Shop](https://shop.hugosmp.net/)
