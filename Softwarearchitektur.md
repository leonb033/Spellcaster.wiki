_Verfasst von Leon Bißdorf._

# Interactable System
Das Interactable System `Interactable.cs` ist eine abstrakte Klasse, von der alle Interactables ableiten.
Interactables sind jene Objekte mit denen die Spielenden interagieren kann und somit essentielller Bestandteil des Gameplays.

Neben allgemeinen Informationen wie Titel, Beschreibung und Sprite definieren Interactables die Methoden `Inspect()`, `Use()`, `PickUp()` und `Enchant()`.
`PickUp()` gibt den Spieler die Möglichkeit das Objekt in das Inventar aufzunehmen. Diese Funktion ist bei jedem Interactable identisch und wird daher in der Elternklasse definiert. Die anderen 3 Methoden sind als `virtual` definiert und werden von jedem Interactable in der Unterklasse individuell implementiert. Interactables müssen jedoch nicht alle Methoden definieren, weshalb durch 4 Booleans angegeben wird welche Funktionen über das Interaction Menu aufgerufen werden können.

Interactables implementieren benötigte Components selbstständig. Jedem Interactable wird automatisch ein Button mit entsprechender Funktion hinzugefügt. Außerdem werden Collider bei der Initialisierung eigenständig auf die Maße des Sprites angepasst.

# Vocabulary System
Das Vocabulary System `Vocabulary.cs` wird von verschiedenen Game Mechanics als zentrale Schnittstelle für den Zugriff auf das Vokabelverzeichnis genutzt. Das Vokabelverzeichnis `levels` enthält die Vokabeln der jeweiligen Levels und kann in der Start-Szene über den Inspector bearbeitet werden.

Dabei wird für jedes Level eine neue Liste des Typs `Word` angelegt. `Word` wird in `Vocabulary.cs` als Struct definiert und enthält die englische und deutsche Version des Worts als String sowie ein Sprite zur Darstellung. Die Methode `Translate(string word)` kann genutzt werden um Wörter aus dem Verzeichnis zu übersetzen.

Das Vokabel-System wird beispielsweise durch den Ingame-Vokabeltest genutzt, um zufällige Antwortmöglichkeiten zu generieren. Auch das Magic Book bezieht die angezeigten Wörter aus dem Vokabelverzeichnis. Der eigenständige Vokabeltrainer von Cristina wurde nachträglich angepasst, um ebenfalls das Vocabulary System zu nutzen.

# Scene Manager
Der Scene Manager `Manager.cs` ist für die Weiterleitung von Szene zu Szene und das Speichern des Spielstandes zuständig.
Das GameObject des Scene Managers wird in der Start-Szene initialisiert und bleibt auch nach dem Szenenwechsel erhalten, sodass in allen Szenen jederzeit auf die Funktionen des Scene Managers zugegiffen werden kann.

Der Scene Manager kann beispielsweise mit der Methode `LoadNextScene()` in die nachfolgende Szenen wechseln. Dadurch kann an einer zentralen Schnittstelle der Szennenwechsel kontrolliert werden. Über die beim Szenenwechsel mit `LoadScene(...)` automatisch angelegte Scene History kann nachvollzogen werden, wie der Spielende zur aktuellen Szene gelangt ist und wohin weitergeleitet werden soll.

Auch das automatische Speichern beim erfolgreichen Abschließen eines Levels wird vom Scene Manager übernommen.

# Window System
Das Window System ist eine abstrakte Klasse, von der alle Ingame-Menüs ableiten. Somit verfügt jedes Fenster über die Methoden `Open()`, `Close()` & `Toggle()`.

## Interaction Menu

## Inventory

## Magic Book

## Enchantment Menu

## Vocabulary Test
_Verfasst von Cristina Nichita._

Die Softwarearchitektur des Vokabeltests besteht aus mehreren Skripten, die für verschiedene Aufgaben zuständig sind. Das "VocabularyMenu-Script" ist für die Zuweisung der Lektionen an die Buttons verantwortlich. Das "Vocabulary-Script" erstellt die Wörter und Bilder des Quizes und weist jeder Lektion einen Index zu. Die Erstellung des Quizes erfolgt durch die manuelle Eingabe im Inspector des Vocabulary Managers.

Es wurden verschiedene technische Aspekte im Vokabeltest integriert. Ein RoundCounter zählt jede beantwortete Frage, bis der Spieler zur letzten Frage gelangt. Ein Skip- und Beenden-Button ermöglicht es dem Spieler, die aktuelle Frage zu überspringen oder das Quiz vorzeitig zu beenden. Um Spamming zu verhindern, werden alle Buttons nach dem Klicken für eine Sekunde deaktiviert und nach jeder neu erstellten Frage wieder aktiviert.

Wenn eine Frage richtig beantwortet wird, leuchtet der Button mit einer Verzögerung von einer Sekunde grün, bei einer falschen Antwort leuchtet er rot. Es werden auch Popup-Texte angezeigt, die im Inspector zugewiesen und im Skript gesteuert werden. Jede eingegebene Antwort hat ihren eigenen Counter, um am Ende des Quizes die Anzahl der gesammelten Punkte zu berechnen und zu entscheiden, ob der Spieler das Quiz geschafft hat oder es wiederholen muss. Wenn der Spieler 80% der Fragen richtig beantwortet, darf er zum nächsten Level wechseln, ansonsten ist er gezwungen den Test zu wiederholen.