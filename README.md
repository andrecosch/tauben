# Pigeon Massacre: Essen

A game for the eternal fight against zombie pigeons.

Ich-Shooter in einer Tiefgarage in Essen. Irgendwas stimmt mit den Tauben nicht.

## Starten

Unter **Releases** (rechts auf der Repo-Seite) die neueste Version öffnen, dort `PigeonMassacreEssen.exe`
herunterladen und doppelklicken. Mehr braucht es nicht (Windows 64 Bit, Grafikkarte mit Vulkan, rund 200 MB).

Windows zeigt beim ersten Start eventuell „Der Computer wurde durch Windows geschützt“, weil die Datei nicht
signiert ist: „Weitere Informationen“ › „Trotzdem ausführen“.

## Steuerung

| Taste | Wirkung |
| --- | --- |
| W A S D | gehen |
| Maus | zielen |
| Linksklick | schießen |
| Mausrad oder 1 / 2 | Waffe wechseln (Schrotflinte, Nagelpistole) |
| F | Taschenlampe |
| Esc | Pause |

Nachgeladen wird von selbst: sofort, wenn die Waffe leer ist, sonst nach kurzer Feuerpause.

Ruckelt das Spiel, im Start- oder Pausenmenü **GRAFIK** auf MITTEL oder NIEDRIG stellen (wird gespeichert).

Eine Runde dauert drei Minuten. Im Licht ist man halbwegs sicher, im Düsteren wohnen die Zombietauben. Im Dreck
sinkt die Energie. Der Hochdruckreiniger macht alles sauber, bringt aber keine Punkte.

## Quellen und Lizenzen

- Taubenmodell: „Pigeon Rigged“ von Dragon_monkey (https://skfb.ly/opwyE), Lizenz CC BY 4.0
  (https://creativecommons.org/licenses/by/4.0/). Verändert: Skelett vereinfacht, Gefieder, Zombie-Varianten und
  Animationen ergänzt.
- Oberflächen (Asphalt, Putz, Beton, Metall): https://ambientcg.com, CC0.
- Alle Geräusche sind per Skript erzeugt.
- Gebaut mit der Godot Engine (https://godotengine.org), die in der .exe enthalten ist; Lizenz siehe `LIZENZEN.md`.
