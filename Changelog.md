
**Diese Seite listet bereits implementierte, zu 95% funktionale Features auf. Sie soll bei einem Release des Updates als Changelog-Basis dienen.**

### Fraktionen:
* **Ausbreitung:** Ein Wert, der sich unter anderem aus der Größe aller Regionen einer Fraktion zusammensetzt. Erhöht verschiedene Kosten wie Claim, Einfluss-Erneuerung, Core-Erstellung und mehr. Ein Ausbreitungs-Wert, der zu weit über der eigenen Power liegt, reduziert die Stabilität. Dies soll der übermäßigen flächenmäßigen Ausbreitung auf der Map vorbeugen. Todo: Mehr Mitglieder -> Weniger Mali.
* Reichtum (Wealth) zählt nun temporär nicht mehr zur Stabilität, da das Wirtschaftssystem aktuell fehlt.
* Stabilität ist nun relevant für Kriege

### Regionen:
* **/f claim:** Erzeugt nun einen richtigen Claim. Ein Claim ist ein _Anspruch_ auf ein Gebiet. Claims können auch auf feindliches Gebiet gesetzt werden, wenn dieses direkt an eigenes Gebiet angrenzt. Wenn das Gebiet niemandem gehört, geht es direkt in euren Besitz über.
* **Claim-Decay:** Claims laufen nach einer gewissen Zeit ab und verschwinden. Claims verschwinden nicht, wenn man mit der Besitzer-Fraktion im Krieg ist.
* **Cores:** Ein Core ist eine besondere Region, sozusagen das Kerngebiet einer Fraktion. Ein Core wird mittels _Coring_ über Zeit erstellt. Das Erstellen wird mittels /f core gestartet.
* **Coring:** Ein Prozess, der mehrere Tage dauert. Bei erfolgreichem Abschluss wird die Region zum Kerngebiet (Core) der Fraktion. Wird pausiert, wenn sich die Fraktion im Krieg befindet.
* **Einfluss:** Einfluss ist eine neue Mechanik, die die Kontrolle des Besitzers über eine Region angibt. Core-Regionen haben maximal 100 Einfluss, einfache Claims 50. Fällt der Einfluss des Besitzers unter einen bestimmten Wert, kann die Region im Krieg besetzt werden. 

###  Krieg:
* **Casus Belli:** Ein Casus Belli (CB) ist ein Kriegsgrund. Aktuell sind vier mögliche Gründe implementiert: Raid (Überfall), Conquest (Eroberung), Liberation (Unabhängigkeit) und Resubjagation (Unterwerfung eines ehemaligen Vassalen).
* **Kriegsbeginn:** Ein Krieg wird mit /f war [Fraktion] begonnen. Es kann ein CB ausgewählt werden und Verbündete herbeigerufen. Der Krieg beginnt mit einem Waffenstillstand von 24 Stunden. Währenddessen können Forderungen gestellt (und erfüllt) werden.
* **Region besetzen:** Eine Region kann besetzt werden (/f occupy), wenn der Einfluss ihres eigentlichen Besitzers unter einen bestimmten Wert gefallen ist. Einfluss wird reduziert, in dem Mitglieder der Besitzer-Fraktion in der Region getötet werden. Der Besitzer wiederum kann Einfluss gewinnen, in dem er Eindringlinge tötet. Einfluss wird pro Region gezählt, unterscheidet sich also von der Power-Mechanik. Der Preis, eine Region zu besetzen hängt davon ab, wieviel Einfluss noch verbleibt und ob es eine Core-Region ist (Preis x 2).
* **/f peace:** Öffnet das Fenster für Friedensverhandlungen mit den Kriegsgegnern. Ermöglicht es, Forderungen zu stellen.
* Wenn man im Krieg getötet wird, spawnt man nun am /f home statt am Home. 

### Befehle:
* **/f claim:** Ermöglicht nun das claimen von  Regionen, die direkt an die eigenen angrenzen, auch wenn diese bereits einen Besitzer haben. 
* **/f togglepublic:** Schaltet den globalen Chat an/aus. Fraktions, Lokal & Allianzchat werden weiterhin empfangen.
* **/f who:** Zeigt nun Ausbreitung an.
* **/f influence:** Ermöglicht das wiederherstellen von Einfluss, wenn man sich im Frieden befindet. Temporär gegen Heronen aus der Fraktionskasse.
* **/f region:** Zeigt nun Einfluss an.
* **/f war [Fraktion]:** Öffnet das Menü zur Auswahl von Kriegsgründen, beginnt einen Krieg.
* **/f occupy:** Besetzt ein Gebiet im Krieg.
* **/f peace:** Öffnet das Menü für Forderungen. Wenn die Forderungen angenommen werden, endet der Krieg.

### Internes:
* /f payday beschleunigt nun Coring & Claim-Decay.

