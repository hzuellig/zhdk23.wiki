# Schleifen
## Schleifen und Schleifen: zeitlich und räumlich
`draw()`
Die Funktion `draw()` funktioniert als zeitliche Endlosschleife. Nehmen wir an, wir zeichnen einen Pixel von links nach rechts auf dem Bildschirm. Wir möchten als den horizontalen Pixelwert bei jedem Durchlaufen der Schleife um 1 erhöhen. [Beispiel](https://editor.p5js.org/hzuellig/sketches/9WDhrYypG)
Die Zeit für einen Durchlauf der draw Funktion hängt von verschiedenen Faktoren ab (Prozessor-Geschwindigkeit, Browser, etc..), aber per Standard-Einstellung versucht p5js 60 mal pro Sekunde auf den Canvas zu zeichnen. Wir können die Geschwindigkeit allerdings mit einem Programmierbefehl `frameRate()` selbst einstellen. Innerhalb der Klammern (das Argument) steht die Anzahl der Frames pro Sekunde:<br/>
Dabei zeichnet p5js in jedem Durchlauf bloss einen einzigen Pixel. Dies wird klar, wenn die Funktion `background()` in den `draw()` Loop eingefügt wird. 
Möchtet ihr jedoch eine Form in einem einzigen Frame mehrfach gezeichnet haben, so braucht ihr ein neues Programmierkonzept: Schleifen.

### video
Daniel Shiffmann erklärt while und for loop <br/>
https://www.youtube.com/watch?v=cnRD9o6odjk&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA&t=0s <br/><br/>

Schaut euch einmal dieses [Beispiel](https://editor.p5js.org/hzuellig/sketches/UoEpeDeKj) an. <br/>
Wir zeichnen hier eine vertikale Linie in regelmässigem Abstand. <br/>
Wie am ersten Tag benutzen wir eine Variable und zählen diese in Schritten hoch, hier um 20 Pixel. Diese benutzen wir für die x-Position. <br/>
Wenn ihr den Code anschaut, so seht ihr, dass sich diese beiden Befehle immer wiederholen:<br/>
`x=x+20;`<br/>
`line(x,0,x,height);`<br/>

Wir schauen uns nun an, wie wir diesen Code einfacher schreiben könnten. Es gibt zwei Arten, wie man die Terminierung (=wann ist sie fertig?) von Schleifen beschreiben kann: in der `while` Schleife ist nicht bekannt, wie **oft** die Schleife laufen soll – es ist bloss die Abbruchbedingung bekannt. 
In der `for` Schleife ist bekannt, wie oft die Schleife laufen soll. Wir schauen uns die beiden Arten an und schreiben das Beispiel oben um. 

## for
Bevor wir uns diese im Detail anschauen, überlegen wir, welche Angaben wir dazu brauchen. Wenn du zum Beispiel 10 Liegestützen machen musst, so zählst du mit 1,2,3,4,5.... bis 10. Schauen wir uns das genauer an, so sehen wir da drei Angaben. <br/>
1. Angabe: wo beginnst du zu zählen? Theoretisch könntest du auch bei 10 oder 11 beginnen und von dort hochzählen. <br/>
2. Angabe: wann hörst du auf? Wenn du etwas nicht unendlich machen willst, brauchst du einen Schwellenwert. Wenn der überschritten ist, hört du auf.<br/>
3. Angabe: um wieviel erhöhst du bei jedem Schritt? Hier erhöhst du um 1. Theoretisch könntest du auch so zählen: 1,3,5,7.... und dann bei 20 aufhören. <br/>
Mit diesen drei Angaben haben wir nun die Konzepte angesehen, die wir auch für die for Schleife benötigten. <br/>

In Programmiersprache sagt man:<br/>
1. Angabe: wo beginnst du zu zählen? **Initialisierung der Laufvariable**.<br/>
2. Angabe: wann hörst du auf? **Durchlauf-Bedingung** <br/>
3. Angabe: um wieviel erhöhst du bei jedem Schritt? **Laufvariable updaten** <br/>
In Pseudocode:<br/>
`for (init; test; update) {`<br/>
`// Teil der Schleife`<br/>
`}`<br/>
<br/>
[[images/for_schleife_fluss.png]]
<br/>
Mit init deklarieren wir eine neue Variable, die im Schleifenblock for verwendet wird. Normalerweise verwenden wir den Variablennamen i, aber ihr könnt jeden anderen Namen dafür verwenden. Der mittlere Teil test prüft, ob die Variable i einen bestimmten Wert erreicht hat. Der letzte Teil update ändert den Variablenwert bei jedem Durchlauf (d.h. die Variable wird entweder erhöht oder verkleinert). Auf unsere vorherige Linienzeichnung angewendet, würde eine for-Schleife wie folgt aussehen: <br/>
[Beispiel für eine for Schleife](https://editor.p5js.org/hzuellig/sketches/g5Od3jCtM)  <br/>
Ihr seht, der Code wird durch das Schleifenkonstrukt einfacher und übersichtlicher.<br/><br/>


Um zu sehen was mit `i` bei jeder Iteration der Schleife passiert, schreibt mal ein `console.log(i)`; in den Schleifenblock.<br/><br/>

Die Kondition die man in den runden Klammern überprüft nennt man auch Durchlauf-Bedingung (relational expression). Es vergleicht zwei Werte (in unserem Fall i und die Grösse der Skizze eq. width) mit einem Vergleichsoperator. In unserem Beispiel haben wir `i < width` verwendet. Der Operator ist kleiner als  (<). Die gebräuchlichsten Operatoren sind dieselben wie bei den Bedingungen:
<br/>
`<` Weniger als<br/>
`<=` Kleiner oder gleich und kleiner als<br/>
`>=` Grösser oder gleich und grösser als<br/>
`>` Grösser als<br/>
`!=` nicht gleich<br/>
Die Durchlauf-Bedingung gibt immer true oder false zurück. Wir können uns bei jedem Durchlauf fragen:<br/>

Ist i mit dem Wert 10 kleiner oder gleich width? Ja….. Schleife weitermachen.<br/>
Ist i mit dem Wert 20 kleiner oder gleich width? Ja….. Schleife weitermachen.<br/>
Ist i mit dem Wert 30 kleiner oder gleich width? Ja….. Schleife weitermachen.<br/>
… 10, 20, 30, 40, 50, 60, 70, 80, etc….. Ja….. Schleife weitermachen.<br/>
Ist i mit dem Wert 400 kleiner oder gleich 400 (width ist auf 400 gesetzt)? Ja….. Schleife weitermachen.<br/>
Ist i mit dem Wert 410 kleiner oder gleich 400? Nein…. Stop<br/>
Solange also die Bedingung wahr ist, wird die Schleife ausgeführt. Sobald die Bedingung falsch wird, wird der Code <br/>innerhalb der Schleifenfunktion nicht mehr ausgeführt und die for-Schleife endet.<br/>

### Uebung 
> Mache ein Duplikat von https://editor.p5js.org/hzuellig/sketches/hdH5-ImpJ und ändere schrittweise alle drei Angaben. Beobachte genau, wie sich die Änderung auswirkt.<br/>
> 1. Angabe: wo beginnst du zu zählen? **Initialisierung der Laufvariable**.<br/>
> 2. Angabe: wann hörst du auf? **Durchlauf-Bedingung** <br/>
> 3. Angabe: um wieviel erhöhst du bei jedem Schritt? **Laufvariable updaten** <br/>

### Uebung 
> Entwirf eine eigene Komposition mit einer Schleife. Du kannst dazu auch deine Übung 2 von Tag 1 verwenden und auf dieser Basis arbeiten (eventuell musst du deine Komposition etwas vereinfachen). <br/>
### Uebung 
> Betrachte dieses Beispiel: <br/>
> [Beispiel](https://editor.p5js.org/hzuellig/sketches/1GmmhWQtp)  <br/>
> Mache eine Kopie und versuche, den Code umzuschreiben und eine Schleife zu verwenden. <br/>
> Überlege dir, welche Werte du für die drei Angaben brauchst:
> 1. Angabe: wo beginnst du zu zählen? **Initialisierung der Laufvariable**.<br/>
> 2. Angabe: wann hörst du auf? **Durchlauf-Bedingung** <br/>
> 3. Angabe: um wieviel erhöhst du bei jedem Schritt? **Laufvariable updaten** <br/>
> Tipp: hier benutzt du die Laufzeitvariable für die x- UND y-Position.
> Weiterführend: Benutzt die Laufzeitvariable nebst Position noch für etwas anderes. Zum Beispiel für die Strichdicke oder für die Füllfarbe.

### Uebung 
> Lasst euch von den unten abgebildeten Arbeiten von [Joseph Albers](https://de.wikipedia.org/wiki/Josef_Albers) inspirieren. Er lässt über Strichdicke und Repetition den Eindruck von räumlicher Tiefe entstehen. Könnt ihr mit einem oder mehreren Schlaufen etwas Ähnliches programmieren? <br/>
> Tipp: für die vieleckige Form benutzt ihr am besten `beginShape()` und `endShape()`<br/>

> https://p5js.org/reference/#/p5/beginShape <br/><br/>
> Habt ihr eine Idee, wie ihr die dickeren und dünneren Linien erzeugen könnt?<br/>
> [[images/josef-albers-study-for-graphic-tectonic-(ascension).jpg]] <br/>
> [[images/c1f757f75d28918de8e1f12dc52c6a2b.jpg]] <br/>
> [[images/15Gallery-Albers-I-1_grande.jpg]]<br/>
