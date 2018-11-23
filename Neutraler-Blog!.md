## Star Wurst - es geht um die Wurst

Das Endergebnis soll ein Multiplayerspiel für zwei Personen sein, die jeweils die
Kontrolle und Steuerung über eine Wurst haben und diese über den Bildschirm vorbei
an sich bewegenden Hindernissen ins Ziel führen müssen. Der erste, der den „Zielteller“
passiert, hat das Spiel gewonnen.

[1. Schritt 1] (#1)

[2. Schritt 2] (#2)

[3. Schritt 3] (#3)

[4. Schritt 4] (#4)

<img width="691" alt="greenfoot2" src="https://user-images.githubusercontent.com/43174249/48954308-370c3c80-ef49-11e8-822b-60f891d1f418.png">


Dabei starten die Würste jeweils in einer Pfanne am unteren Rand des Bildschirmes und
werden dann mit den Tasten w,a,d beziehungsweise für den zweiten Mitspieler mit den
Pfeiltasten oben, rechts, links gesteuert. Um die den Zielweg zu erschweren, fliegen 8
Raketen quer über denn Weltraumbildschirm. Bei Kontakt mit diesen explodiert die
Wurst und wird von Yoda von unten wieder ausgegeben. Dieser Spieler muss dann
erneut starten. Um dennoch eine Gewinnchance zu haben, bietet das schwerelose
Schwein, dass sich ähnlich wie die Rakete bewegt, noch einen Powerboost, der die
Wurst bei Berührung für ein kurzen Moment schneller bewegen lässt. Bei Kontakt mit
dem Teller am oberen Spielrand erscheint Konfetti und das Spiel ist gewonnen und
somit vorbei.

### <a name="1"></a>Schritt 1: 

Zunächst wird ein Spielhintergrund erstellt auf dem sich die Akteure bewegen können. In
diesem Fall handelt es sich um einen Weltraumhintergrund. Um diesen einzustellen wird
in der Klasse von myWorld ein Bild festgelegt. Dieser Hintergrund ist bei den bereits
vorinstallierten Varianten bei Greenfoot dabei.
*wie heißt der Hintergrund?*
Danach wird auch die Größe der Spielfläche eingestellt.
Da sich das Spielgeschehen nach oben hin bewegt, muss das Spielfeld wesentlich
höher als weiter sein. Dafür wird der editor von myWorld geöffnet und im constructor
zuerst die Breite (500) und dann die Höhe (700) eingestellt.

<img width="627" alt="bildschirmfoto 2018-11-23 um 18 17 22" src="https://user-images.githubusercontent.com/43174249/48955119-ac2d4100-ef4c-11e8-8e8d-362969fdb3d5.png">

Als weitere Methode wird prepare () verwendet, die der Welt beim Starten des Spiels
vorgibt, den Inhalt der Methode prepare (), die darunter steht, vorzubereiten, also alle
Objekte an die angegebene Stelle zu setzen. Mehr dazu in LINK SCHRITT 3 .

### <a name="2"></a>Schritt 2:
Nun werden 9 Objekt- Klassen erstellt, die im Spielgeschehen eine Rolle spielen.
Folgende Klassen sind notwendig :
*Bild von Klassen*
Fast alle Klassen sind mit einem Bild eingestellt, das die Klasse im Spiel darstellt.
Dies sind die Quellen der Bilder der Klassen:

• Wurst (Sausage) ~ https://pixabay.com/de/essen-lebensmittel-fleisch-
wurst-1295234/

• Pfanne (Pan) ~ https://www.iconspng.com/image/114422/tango-style-frying-
pan

• Teller (Plate) ~ https://www.iconspng.com/image/2750/plain-grey-plate

• Raketen (Rocket) ~ Aus den vorinstallierten Greenfoot- Bildern

• Schwein (Bullet) ~ https://pixabay.com/de/schwein-tier-sau-2147992/

• Yoda (Yoda) ~ https://de.kisspng.com/png-icsmru/

• Explosion (Eyplosion) ~ http://deathbattle.wikia.com/wiki/File:Explosion.png

• Konfetti ( Confetti) ~ http://aphmau.wikia.com/wiki/File:Events_Confetti.png

Die letzte Klasse „Vorsichtig“ ist lediglich der Text, der bei einer Kollision erscheint und
hat somit kein Bild.

### <a name="3"></a>Schritt 3:
Als nächstes werden die Objekte der Klassen auf der Welt festgesetzt, damit die Actor
beim Starten der Spieloberfläche direkt an der gewünschten Stelle stehen. Hier wird nun
die Methode prepare (), die in 1 schon eingeführt worden ist, wichtig.

<img width="607" alt="bildschirmfoto 2018-11-23 um 18 17 43" src="https://user-images.githubusercontent.com/43174249/48955132-b8b19980-ef4c-11e8-8ccd-c9d967b77a89.png">

Jede Actor Klasse, die von Anfang an einen festen Startpunkt hat wird hier aufgelistet
und quasi von der Welt vorbereitet wenn diese erstellt wird. Zu den Actor Klassen mit
den dazugehörigen Startpunkten gehören :
• —8 Raketen— Rocket:

◦(10, 500)
◦(400, 300)
◦(700, 100)
◦(999, 600)
◦(300, 500)
◦(640, 400)
◦(30, 200)
◦(100, 70)

• —2 Würste— Sausage:

◦(365,663)
◦(120, 663)

• —2 Pfannen— Pan:

◦(375, 660)
◦(125, 660)

• —1 Teller— Plate:

◦(250, 35)

• —1 Schwein— Bullet:

◦(20, 400)

Am Beispiel einer Rakete:

<img width="605" alt="bildschirmfoto 2018-11-23 um 18 17 56" src="https://user-images.githubusercontent.com/43174249/48955142-c2d39800-ef4c-11e8-993f-d5ca62047bf3.png">

Zunächst wird die Variable mit unserem Klassennamen der Objekte definiert und dabei
wird sich auf die jeweilige Actorklasse bezogen, die das Bild gespeichert hat. Mit der
Bezeichnung „new“ wird dann ein neues Objekt mit dem definierten Bild auf die Welt
gesetzt. Die Zahlen geben jeweils den Ort an, an dem die Objekte auf der Welt
erscheinen sollen.

### <a name="4"></a>Schritt 4:
Jetzt werden die einzelnen Actorklassen programmiert.
Raketen :
<img width="611" alt="bildschirmfoto 2018-11-23 um 18 18 16" src="https://user-images.githubusercontent.com/43174249/48955283-6a50ca80-ef4d-11e8-86c9-678b93821c63.png">

In der Constructormethode wird die Größe für die Raketen eingestellt, die bei allen 30 x 20 beträgt.
Dabei wird sich auf myWorld bezogen, die letztlich die Bilder der Objekte herausgibt.
Dann wird in der Actmethode beschrieben, wie sich die Rakete bewegen soll und zwar sollen sich alle
mit einer konstanten Geschwindigkeit quer über den Bildschirm bewegen. Diese Gesxwhindigkeit wird
mit move (2) festgelegt. Wenn sie den Rand berühren sollen sie sich dann in die andere Richtung
zurückbewegen, was mit der if- Methode geregelt wird, die besagt, dass wenn eine Rakete den Rand
berührt sich um 90 Grad dreht.
Bullet:
Wie in dem nächsten Abschnitt noch näher erläutert gibt es einen möglichen Powerboost, der in der
Klasse „Bullet“ eingeführt wird. Da jedoch die Funktion in der Sausage Klasse schon deklariert wird, ist
diese Klasse nur zum Festlegen der Größe des Objektes von 95 x 65, der gleiche. Die Vorgehensweise
ist dieselbe wie bei der Raketen- Klasse, da die Bewegungsabläufe die gleichen sind. Deshalb ändert
sich auch bei der Programmierung außer der Klassenname nichts.
<img width="619" alt="bildschirmfoto 2018-11-23 um 18 18 07" src="https://user-images.githubusercontent.com/43174249/48955319-979d7880-ef4d-11e8-8ca9-96ad0c95b038.png">

Pan:
In dieser Klasse wird lediglich die Größe des Bildes eingestellt, da der Ort in der myWorld - Klasse
vorbereitet wird.
<img width="595" alt="bildschirmfoto 2018-11-23 um 18 18 39" src="https://user-images.githubusercontent.com/43174249/48955337-b3088380-ef4d-11e8-851f-12cca399d71b.png">


Würstchen:
<img width="622" alt="bildschirmfoto 2018-11-23 um 18 18 49" src="https://user-images.githubusercontent.com/43174249/48955348-c3b8f980-ef4d-11e8-8310-288c40384c32.png">

Die Sausageklasse behinhaltet die beiden Spieler. Auch in dieser Klasse wird zunächst die Größe des
Actors eingestellt, die bei *Größe liegt . Dann werden in der Act Methode die Bewegungsabläufe
eingestellt. Grundsätzlich soll die Wurst sich nicht von alleine bewegen sondern lediglich durch die
Steuerung des Spielers. Deshalb werden in dieser Klasse die Tasten w,a,d und die Pfeiltasten definiert.
Dafür werden zunäachst die Variablen deklariert, also quasi Speicherplatz für die Variable reserviert
wird.
Im Constructor wird das Bild der richtigen Größe zugeordnet und die richtige Ausrichtung bestimmt
(dafür : turn(270)). Mit der richtigen Ausrichtung wird abgesichert, dass die wurst auch wirklich
senkrecht nach oben fliegt, wenn der Spieler einen upKey betätigt. Außerdem werden die Variablen
von eben beschrieben.
MoveKey = MKey
LeftKey = LKey
RightKey = RKey

<img width="618" alt="bildschirmfoto 2018-11-23 um 18 18 59" src="https://user-images.githubusercontent.com/43174249/48955358-d7fcf680-ef4d-11e8-9282-6c0d886849cf.png">

In der Act Methode wird dann die Bewegung des Objekts beschrieben. Dabei wird auf die steuerung()
und die collision() in zwei weiteren Methoden verwiesen. Dazu wird auch eingestellt , was passiert ,
wenn die Wurst das Schwein berührt: und zwar soll es eine Art Power boost geben, also das Objekt bei
Berührung für einen kurzen Moment schneller werden. Erreicht wird das durch eine if Methode, die
einsetzt, wenn sich beide Objekte berühren und dazu führt , dass sich die Wurst danach 5 Pixel
bewegt und nicht nur einen wie vorher .

<img width="618" alt="bildschirmfoto 2018-11-23 um 18 19 19" src="https://user-images.githubusercontent.com/43174249/48955378-f3680180-ef4d-11e8-9dc6-c8dfe0c4c182.png">

Mit der Methode Steuerung () werden die Variablen nun erklärt, also was passiert wenn eben diese
Tasten gedrückt werden. Hier steht nur , was die Tastenanschläge jeweils für eine Funktion
beziehungsweise Aktion hervorrufen.
MoveKey : bewegt sich einen Pixel bei Tastenanschlag
Right Key : dreht sich um 5 Grad nach rechts
LeftKey : dreht sich um 5 Grad nach links (355 Grad, weil sich das Objekt nur im Uhrzeigersinn
drehen kann , und sich dann eben einmal fast komplett drehen muss. Beim drücken der Taste fällt das
aber nicht auf)
Welche Tasten das sind, wird in der myWorld Klasse festgelegt. Dabei wird die Reihenfolge der
Variablen im Constructor der Sausage- Klasse berücksichtigt. Folglich ist MKey up/ w, LKey left/ a und
RKey right/ d.

<img width="620" alt="bildschirmfoto 2018-11-23 um 18 19 31" src="https://user-images.githubusercontent.com/43174249/48955402-0bd81c00-ef4e-11e8-9de2-e7306d69449b.png">

Mit her Methode collision () wird beschrieben, was passiert, wenn eine Wurst mit einer Rakete kollidiert.
Das Ziel ist eine Explosion , dass die Wurst am unteren Rand in der Spielfeldmitte neu startet und
Yoda erscheint und dem Spieler einen Text zeigt.
Mit var World myWorld = getWorld ()
Explosion Explosion = new Explosion()
Wird die Welt „angesprochen“, da diese dafür zuständig ist, eine Explosion herauszugeben. Dasselbe
Vorgehen ist auch bei dem Objekt Yoda der Fall.
Die Koordinaten getX(), getY() beschreiben den derzeitigen Ort, an dem die Kollision stattfindet, denn
genau dort soll auch die Explosion rübergelegt werden. Yoda hingegen wurde einfach mit den
Koordinaten (230,670) an einen Ort festgesetzt. Damit die Explosion nicht mehrere Male hintereinander
an der gleichen Stelle erscheint, ist es wichtig, dass diese komplette if- Schleife nur passiert, wenn es
noch keine Explosion gab vorher. Dies ist mit der Beschreibung
if (isTouching(Rocket.class) && !Explosion)
geregelt. Der Inhalt der if- Methode wird also nur abgerufen, wenn es noch keine Explosion gab.
<img width="620" alt="bildschirmfoto 2018-11-23 um 18 19 31" src="https://user-images.githubusercontent.com/43174249/48955421-2611fa00-ef4e-11e8-8e97-58239d5593a6.png">

Explosion:
<img width="622" alt="bildschirmfoto 2018-11-23 um 18 19 40" src="https://user-images.githubusercontent.com/43174249/48955460-49d54000-ef4e-11e8-963d-ed082422face.png">

Die Explosion wird in wieder wie gewohnt in einer extra Klasse festgelegt.
Yoda:
Unmittelbar zu dem Vorgang der Kollision gehört also auch das Bild von Yoda, dass dabei erscheint.
Wann das Objekt wo erscheint, wird wie eben erläutert, in der Sausage Klasse beschrieben. Wie groß
dieses Bild jedoch sein soll und dass es überhaupt zur Auswahl für die Welt steht wird in der eigenen
Yoda- Klasse geschrieben. Erneut wird also nur die Größe von 200x200 festgelegt.

Text: „ Vorsichtig sein du musst“

Nur bei dem Yoda bleibt es aber nicht, denn dazu soll noch ein Text erscheinen. Dieser Text wird in
einer neuen Klasse mit Namen „Vorsichtig“ definiert. Um überhaupt auf Farben zugreifen zu können
wird in dem Part mit der Überschrift „Imports“ mit „Java.awt.color“ auf die voreingestellten regulären
Farben von Java zurückgegriffen, die für die Schrift benötigt wird.
In der Act- Methode wird der Text wie ein Bild behandelt. Dabei wird der Text geschrieben und die
Größe festgesetzt. Danach werden die Farben verwendet, die durch den Import dargelegt werden.
Color.WHITE beschreibt dabei die Schriftfarbe an sich, während Color.BLACK den Umriss der weißen
Buchstaben bedeutet.

Wo der Text genau erscheint wurde in der if- Methode der Sausage- Klasse festgelegt.
Siehe collision() in Sausage
Die Aktion der Kollision ist somit programmiert und hat den oben genannten Ablauf. Nun ist geregelt,
dass sich die Spieler mit den Würsten überhaupt bewegen können und was passiert, wenn eine Wurst
mit einer Rakete in Kontakt gerät. Bis zum Ende des Spiels sind also alle Methoden gesetzt.
Das Ende
Plate:
Obwohl der Teller ein statisches Objekt ist, was sich die ganze Zeit an einer Stelle aufhält,
hat er trotzdem die Aufgabe, zu prüfen, wann eine Wurst den Teller berührt, denn dann soll ein
Konfettiregen erscheinen. Dieses Konfetti wird mithilfe einer if-Schleife in der Act-Methode erzeugt.
Auch hier ist es wichtig, dass das Konfetti nur einmal erscheint und sich nicht unendlich oft
übereinanderlegt. Da wird der bereits bekannte Befehl
&& !hadParty
verwendet. Also erscheint das Objekt eben nur, wenn der Befehl
hadParty = true also wahr ist.

Confetti:
Da die Aktion in der Plate-Klasse beschrieben wird, wird hier lediglich das Bild des Objektes eingeführt.


## Star Wurst - es geht um die Wurst

Das Endergebnis soll ein Multiplayerspiel für zwei Personen sein, die jeweils die
Kontrolle und Steuerung über eine Wurst haben und diese über den Bildschirm vorbei
an sich bewegenden Hindernissen ins Ziel führen müssen. Der erste, der den „Zielteller“
passiert, hat das Spiel gewonnen.

<img width="691" alt="greenfoot2" src="https://user-images.githubusercontent.com/43174249/48954308-370c3c80-ef49-11e8-822b-60f891d1f418.png">


Dabei starten die Würste jeweils in einer Pfanne am unteren Rand des Bildschirmes und
werden dann mit den Tasten w,a,d beziehungsweise für den zweiten Mitspieler mit den
Pfeiltasten oben, rechts, links gesteuert. Um die den Zielweg zu erschweren, fliegen 8
Raketen quer über denn Weltraumbildschirm. Bei Kontakt mit diesen explodiert die
Wurst und wird von Yoda von unten wieder ausgegeben. Dieser Spieler muss dann
erneut starten. Um dennoch eine Gewinnchance zu haben, bietet das schwerelose
Schwein, dass sich ähnlich wie die Rakete bewegt, noch einen Powerboost, der die
Wurst bei Berührung für ein kurzen Moment schneller bewegen lässt. Bei Kontakt mit
dem Teller am oberen Spielrand erscheint Konfetti und das Spiel ist gewonnen und
somit vorbei.

### Schritt 1
Zunächst wird ein Spielhintergrund erstellt auf dem sich die Akteure bewegen können. In
diesem Fall handelt es sich um einen Weltraumhintergrund. Um diesen einzustellen wird
in der Klasse von myWorld ein Bild festgelegt. Dieser Hintergrund ist bei den bereits
vorinstallierten Varianten bei Greenfoot dabei.
*wie heißt der Hintergrund?*
Danach wird auch die Größe der Spielfläche eingestellt.
Da sich das Spielgeschehen nach oben hin bewegt, muss das Spielfeld wesentlich
höher als weiter sein. Dafür wird der editor von myWorld geöffnet und im constructor
zuerst die Breite (500) und dann die Höhe (700) eingestellt.

<img width="627" alt="bildschirmfoto 2018-11-23 um 18 17 22" src="https://user-images.githubusercontent.com/43174249/48955119-ac2d4100-ef4c-11e8-8e8d-362969fdb3d5.png">

Als weitere Methode wird prepare () verwendet, die der Welt beim Starten des Spiels
vorgibt, den Inhalt der Methode prepare (), die darunter steht, vorzubereiten, also alle
Objekte an die angegebene Stelle zu setzen. Mehr dazu in LINK SCHRITT 3 .

### Schritt 2
Nun werden 9 Objekt- Klassen erstellt, die im Spielgeschehen eine Rolle spielen.
Folgende Klassen sind notwendig :
*Bild von Klassen*
Fast alle Klassen sind mit einem Bild eingestellt, das die Klasse im Spiel darstellt.
Dies sind die Quellen der Bilder der Klassen:

• Wurst (Sausage) ~ https://pixabay.com/de/essen-lebensmittel-fleisch-
wurst-1295234/

• Pfanne (Pan) ~ https://www.iconspng.com/image/114422/tango-style-frying-
pan

• Teller (Plate) ~ https://www.iconspng.com/image/2750/plain-grey-plate

• Raketen (Rocket) ~ Aus den vorinstallierten Greenfoot- Bildern

• Schwein (Bullet) ~ https://pixabay.com/de/schwein-tier-sau-2147992/

• Yoda (Yoda) ~ https://de.kisspng.com/png-icsmru/

• Explosion (Eyplosion) ~ http://deathbattle.wikia.com/wiki/File:Explosion.png

• Konfetti ( Confetti) ~ http://aphmau.wikia.com/wiki/File:Events_Confetti.png

Die letzte Klasse „Vorsichtig“ ist lediglich der Text, der bei einer Kollision erscheint und
hat somit kein Bild
### Schritt 3
Als nächstes werden die Objekte der Klassen auf der Welt festgesetzt, damit die Actor
beim Starten der Spieloberfläche direkt an der gewünschten Stelle stehen. Hier wird nun
die Methode prepare (), die in 1 schon eingeführt worden ist, wichtig.

<img width="607" alt="bildschirmfoto 2018-11-23 um 18 17 43" src="https://user-images.githubusercontent.com/43174249/48955132-b8b19980-ef4c-11e8-8ccd-c9d967b77a89.png">

Jede Actor Klasse, die von Anfang an einen festen Startpunkt hat wird hier aufgelistet
und quasi von der Welt vorbereitet wenn diese erstellt wird. Zu den Actor Klassen mit
den dazugehörigen Startpunkten gehören :
• —8 Raketen— Rocket:

◦(10, 500)
◦(400, 300)
◦(700, 100)
◦(999, 600)
◦(300, 500)
◦(640, 400)
◦(30, 200)
◦(100, 70)

• —2 Würste— Sausage:

◦(365,663)
◦(120, 663)

• —2 Pfannen— Pan:

◦(375, 660)
◦(125, 660)

• —1 Teller— Plate:

◦(250, 35)

• —1 Schwein— Bullet:

◦(20, 400)

Am Beispiel einer Rakete:

<img width="605" alt="bildschirmfoto 2018-11-23 um 18 17 56" src="https://user-images.githubusercontent.com/43174249/48955142-c2d39800-ef4c-11e8-993f-d5ca62047bf3.png">

Zunächst wird die Variable mit unserem Klassennamen der Objekte definiert und dabei
wird sich auf die jeweilige Actorklasse bezogen, die das Bild gespeichert hat. Mit der
Bezeichnung „new“ wird dann ein neues Objekt mit dem definierten Bild auf die Welt
gesetzt. Die Zahlen geben jeweils den Ort an, an dem die Objekte auf der Welt
erscheinen sollen.

### Schritt 4
Jetzt werden die einzelnen Actorklassen programmiert.
Raketen :
<img width="611" alt="bildschirmfoto 2018-11-23 um 18 18 16" src="https://user-images.githubusercontent.com/43174249/48955283-6a50ca80-ef4d-11e8-86c9-678b93821c63.png">

In der Constructormethode wird die Größe für die Raketen eingestellt, die bei allen 30 x 20 beträgt.
Dabei wird sich auf myWorld bezogen, die letztlich die Bilder der Objekte herausgibt.
Dann wird in der Actmethode beschrieben, wie sich die Rakete bewegen soll und zwar sollen sich alle
mit einer konstanten Geschwindigkeit quer über den Bildschirm bewegen. Diese Gesxwhindigkeit wird
mit move (2) festgelegt. Wenn sie den Rand berühren sollen sie sich dann in die andere Richtung
zurückbewegen, was mit der if- Methode geregelt wird, die besagt, dass wenn eine Rakete den Rand
berührt sich um 90 Grad dreht.
Bullet:
Wie in dem nächsten Abschnitt noch näher erläutert gibt es einen möglichen Powerboost, der in der
Klasse „Bullet“ eingeführt wird. Da jedoch die Funktion in der Sausage Klasse schon deklariert wird, ist
diese Klasse nur zum Festlegen der Größe des Objektes von 95 x 65, der gleiche. Die Vorgehensweise
ist dieselbe wie bei der Raketen- Klasse, da die Bewegungsabläufe die gleichen sind. Deshalb ändert
sich auch bei der Programmierung außer der Klassenname nichts.
<img width="619" alt="bildschirmfoto 2018-11-23 um 18 18 07" src="https://user-images.githubusercontent.com/43174249/48955319-979d7880-ef4d-11e8-8ca9-96ad0c95b038.png">

Pan:
In dieser Klasse wird lediglich die Größe des Bildes eingestellt, da der Ort in der myWorld - Klasse
vorbereitet wird.
<img width="595" alt="bildschirmfoto 2018-11-23 um 18 18 39" src="https://user-images.githubusercontent.com/43174249/48955337-b3088380-ef4d-11e8-851f-12cca399d71b.png">


Würstchen:
<img width="622" alt="bildschirmfoto 2018-11-23 um 18 18 49" src="https://user-images.githubusercontent.com/43174249/48955348-c3b8f980-ef4d-11e8-8310-288c40384c32.png">

Die Sausageklasse behinhaltet die beiden Spieler. Auch in dieser Klasse wird zunächst die Größe des
Actors eingestellt, die bei *Größe liegt . Dann werden in der Act Methode die Bewegungsabläufe
eingestellt. Grundsätzlich soll die Wurst sich nicht von alleine bewegen sondern lediglich durch die
Steuerung des Spielers. Deshalb werden in dieser Klasse die Tasten w,a,d und die Pfeiltasten definiert.
Dafür werden zunäachst die Variablen deklariert, also quasi Speicherplatz für die Variable reserviert
wird.
Im Constructor wird das Bild der richtigen Größe zugeordnet und die richtige Ausrichtung bestimmt
(dafür : turn(270)). Mit der richtigen Ausrichtung wird abgesichert, dass die wurst auch wirklich
senkrecht nach oben fliegt, wenn der Spieler einen upKey betätigt. Außerdem werden die Variablen
von eben beschrieben.
MoveKey = MKey
LeftKey = LKey
RightKey = RKey

<img width="618" alt="bildschirmfoto 2018-11-23 um 18 18 59" src="https://user-images.githubusercontent.com/43174249/48955358-d7fcf680-ef4d-11e8-9282-6c0d886849cf.png">

In der Act Methode wird dann die Bewegung des Objekts beschrieben. Dabei wird auf die steuerung()
und die collision() in zwei weiteren Methoden verwiesen. Dazu wird auch eingestellt , was passiert ,
wenn die Wurst das Schwein berührt: und zwar soll es eine Art Power boost geben, also das Objekt bei
Berührung für einen kurzen Moment schneller werden. Erreicht wird das durch eine if Methode, die
einsetzt, wenn sich beide Objekte berühren und dazu führt , dass sich die Wurst danach 5 Pixel
bewegt und nicht nur einen wie vorher .

<img width="618" alt="bildschirmfoto 2018-11-23 um 18 19 19" src="https://user-images.githubusercontent.com/43174249/48955378-f3680180-ef4d-11e8-9dc6-c8dfe0c4c182.png">

Mit der Methode Steuerung () werden die Variablen nun erklärt, also was passiert wenn eben diese
Tasten gedrückt werden. Hier steht nur , was die Tastenanschläge jeweils für eine Funktion
beziehungsweise Aktion hervorrufen.
MoveKey : bewegt sich einen Pixel bei Tastenanschlag
Right Key : dreht sich um 5 Grad nach rechts
LeftKey : dreht sich um 5 Grad nach links (355 Grad, weil sich das Objekt nur im Uhrzeigersinn
drehen kann , und sich dann eben einmal fast komplett drehen muss. Beim drücken der Taste fällt das
aber nicht auf)
Welche Tasten das sind, wird in der myWorld Klasse festgelegt. Dabei wird die Reihenfolge der
Variablen im Constructor der Sausage- Klasse berücksichtigt. Folglich ist MKey up/ w, LKey left/ a und
RKey right/ d.

<img width="620" alt="bildschirmfoto 2018-11-23 um 18 19 31" src="https://user-images.githubusercontent.com/43174249/48955402-0bd81c00-ef4e-11e8-9de2-e7306d69449b.png">

Mit her Methode collision () wird beschrieben, was passiert, wenn eine Wurst mit einer Rakete kollidiert.
Das Ziel ist eine Explosion , dass die Wurst am unteren Rand in der Spielfeldmitte neu startet und
Yoda erscheint und dem Spieler einen Text zeigt.
Mit var World myWorld = getWorld ()
Explosion Explosion = new Explosion()
Wird die Welt „angesprochen“, da diese dafür zuständig ist, eine Explosion herauszugeben. Dasselbe
Vorgehen ist auch bei dem Objekt Yoda der Fall.
Die Koordinaten getX(), getY() beschreiben den derzeitigen Ort, an dem die Kollision stattfindet, denn
genau dort soll auch die Explosion rübergelegt werden. Yoda hingegen wurde einfach mit den
Koordinaten (230,670) an einen Ort festgesetzt. Damit die Explosion nicht mehrere Male hintereinander
an der gleichen Stelle erscheint, ist es wichtig, dass diese komplette if- Schleife nur passiert, wenn es
noch keine Explosion gab vorher. Dies ist mit der Beschreibung
if (isTouching(Rocket.class) && !Explosion)
geregelt. Der Inhalt der if- Methode wird also nur abgerufen, wenn es noch keine Explosion gab.
<img width="620" alt="bildschirmfoto 2018-11-23 um 18 19 31" src="https://user-images.githubusercontent.com/43174249/48955421-2611fa00-ef4e-11e8-8e97-58239d5593a6.png">

Explosion:
<img width="622" alt="bildschirmfoto 2018-11-23 um 18 19 40" src="https://user-images.githubusercontent.com/43174249/48955460-49d54000-ef4e-11e8-963d-ed082422face.png">

Die Explosion wird in wieder wie gewohnt in einer extra Klasse festgelegt.
Yoda:
Unmittelbar zu dem Vorgang der Kollision gehört also auch das Bild von Yoda, dass dabei erscheint.
Wann das Objekt wo erscheint, wird wie eben erläutert, in der Sausage Klasse beschrieben. Wie groß
dieses Bild jedoch sein soll und dass es überhaupt zur Auswahl für die Welt steht wird in der eigenen
Yoda- Klasse geschrieben. Erneut wird also nur die Größe von 200x200 festgelegt.
<img width="624" alt="bildschirmfoto 2018-11-23 um 18 19 48" src="https://user-images.githubusercontent.com/43174249/48955567-d7189480-ef4e-11e8-9713-5aa52195ecb3.png">

Text: „ Vorsichtig sein du musst“
<img width="611" alt="bildschirmfoto 2018-11-23 um 18 19 56" src="https://user-images.githubusercontent.com/43174249/48955606-fca59e00-ef4e-11e8-90f0-ec5daf91b53c.png">


Nur bei dem Yoda bleibt es aber nicht, denn dazu soll noch ein Text erscheinen. Dieser Text wird in
einer neuen Klasse mit Namen „Vorsichtig“ definiert. Um überhaupt auf Farben zugreifen zu können
wird in dem Part mit der Überschrift „Imports“ mit „Java.awt.color“ auf die voreingestellten regulären
Farben von Java zurückgegriffen, die für die Schrift benötigt wird.
In der Act- Methode wird der Text wie ein Bild behandelt. Dabei wird der Text geschrieben und die
Größe festgesetzt. Danach werden die Farben verwendet, die durch den Import dargelegt werden.
Color.WHITE beschreibt dabei die Schriftfarbe an sich, während Color.BLACK den Umriss der weißen
Buchstaben bedeutet.

Wo der Text genau erscheint wurde in der if- Methode der Sausage- Klasse festgelegt.
Siehe collision() in Sausage
Die Aktion der Kollision ist somit programmiert und hat den oben genannten Ablauf. Nun ist geregelt,
dass sich die Spieler mit den Würsten überhaupt bewegen können und was passiert, wenn eine Wurst
mit einer Rakete in Kontakt gerät. Bis zum Ende des Spiels sind also alle Methoden gesetzt.
Das Ende
Plate:
Obwohl der Teller ein statisches Objekt ist, was sich die ganze Zeit an einer Stelle aufhält,
hat er trotzdem die Aufgabe, zu prüfen, wann eine Wurst den Teller berührt, denn dann soll ein
Konfettiregen erscheinen. Dieses Konfetti wird mithilfe einer if-Schleife in der Act-Methode erzeugt.
Auch hier ist es wichtig, dass das Konfetti nur einmal erscheint und sich nicht unendlich oft
übereinanderlegt. Da wird der bereits bekannte Befehl
&& !hadParty
verwendet. Also erscheint das Objekt eben nur, wenn der Befehl
hadParty = true also wahr ist.

<img width="621" alt="bildschirmfoto 2018-11-23 um 18 20 07" src="https://user-images.githubusercontent.com/43174249/48955630-13e48b80-ef4f-11e8-8141-acab2f22196a.png">

Confetti:
Da die Aktion in der Plate-Klasse beschrieben wird, wird hier lediglich das Bild des Objektes eingeführt.

