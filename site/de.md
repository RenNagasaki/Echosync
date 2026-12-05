---
tagline: Gleicht den Dialogfortschritt mit deinen Freunden ab, damit ihr die Geschichte wirklich gemeinsam erlebt.
summary: Echosync ist ein kostenloses, inoffizielles Dalamud-Plugin für Final Fantasy XIV. Ein NPC-Dialog geht erst weiter, wenn alle in deiner Gruppe weitergeklickt haben.
---

## features

- **Gemeinsamer Dialog:** Sprecht ihr mit demselben NPC, geht der Dialog erst weiter, wenn alle in der Gruppe weitergeklickt haben, so überspringt niemand etwas.
- **Bereit-Anzeige:** Ein kleiner Zähler wie `1/2` am Dialogfenster zeigt, wie viele schon weitergeklickt haben.
- **Automatische Gruppen:** Spieler werden nach NPC und Dialogzeile zusammengefasst; bist du allein, läuft der Dialog ganz normal weiter.
- **Kein Hängenbleiben:** Klickt jemand 30 Sekunden lang nicht weiter, gibt der Server den Schritt für ihn frei.
- **Private Kanäle:** Jeder Kanal hat ein Passwort, damit nur deine Gruppe beitreten kann.
- **Vier Sprachen:** Die Oberfläche gibt es auf Englisch, Deutsch, Französisch und Japanisch.

## details

Echosync ist ein kostenloses, inoffizielles Drittanbieter-Plugin für das Plugin-Framework Dalamud und steht in keiner Verbindung zu Square Enix. Ein Sync-Server entscheidet, wann ein Dialog weitergeht, sodass kein Client allein vorspringen kann.

Du kannst den öffentlichen Server des Projekts nutzen, dessen Adresse voreingestellt ist, oder einen eigenen Server betreiben, als Download für Windows oder als Docker-Image. Der öffentliche Server protokolliert nur die IP-Adressen der Verbindungen und sammelt keine Charakter- oder Spieldaten.

Auf Wunsch synchronisiert Echosync nur NPCs mit einer Markierung über dem Kopf, etwa Auftraggeber, und verbindet sich beim Laden des Plugins automatisch mit dem Server.

## install

1. Füge diese eigene Quelle zu den experimentellen Plugin-Quellen von Dalamud hinzu:

```
https://raw.githubusercontent.com/RenNagasaki/MyDalamudPlugins/master/pluginmaster.json
```

2. Suche im Dalamud-Plugin-Installer nach Echosync und installiere es.
3. Öffne die Einstellungen mit `/es`, gib einen Kanalnamen und ein Passwort ein und teile beides mit deinen Freunden.
4. Klicke auf Verbinden und sprich mit einem NPC, den Rest übernimmt das Plugin.

## requirements

- Final Fantasy XIV mit XIVLauncher und Dalamud
- Freunde, die Echosync ebenfalls nutzen und demselben Kanal beitreten
- Für einen eigenen Server: Windows oder Docker und ein für deine Gruppe erreichbarer Port

## faq

### Muss ich einen eigenen Server betreiben?

Nein. Die Adresse des öffentlichen Servers ist voreingestellt; einen eigenen Server brauchst du nur, wenn du ihn selbst betreiben möchtest.

### Was passiert, wenn ich allein mit einem NPC spreche?

Ist niemand aus deinem Kanal in der Nähe, läuft der Dialog ganz normal weiter.

### Welche Daten sieht der öffentliche Server?

Er protokolliert nur die IP-Adressen der Verbindungen und sammelt keine Charakter- oder Spieldaten.
