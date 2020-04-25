# Lernen mit Gradient Descent & Backpropagation

Wir haben jetzt 2 Schlüsselaspekte des Lernens mit neuronalen
Netzen, die Neuronen mit ihrer [Aktivierungsfunktion](./NN_1_AcitvationFunction.md) und die
[Kostenfunktion](./NN_1_Costfunction.md).
Uns fehlt noch ein wichtiger Schritt, nämlich das "Lernen".

Wir müssen herausfinden, wie wir unsere Neuronen und die Messung
des Fehlers (unsere Kostenfunktion) nutzen können und dann
versuchen, unsere Vorhersage zu korrigieren, mit anderen Worten,
"lernen"!

Dieses "Lernen" wird mit dem Gradientenverfahren (Eng.:Gradient Descent) erreicht.

**Ablauf GradientDescent & Backpropagation**

* Random Weight und Bias initialisieren
* Einen Input durch das Netzwerk leiten und Werte von der Ausgabeschicht holen
* Fehler zwischen Istwert und Prognosewert berechnen
* Gehe zu jedem Neuron, das zum Fehler beiträgt, und ändere seine jeweiligen Werte, um den Fehler zu reduzieren.
* Wiederholen, bis die besten Gewichte des Netzes gefunden wurden


<hr>

## Gradientenverfahren / Gradient Descent




**Begriffe**

Gradientenverfahren ist ein Optimierungsalgorithmus, um das
Minimum einer Funktion zu finden. Um ein lokales Minimum zu finden, unternehmen wir Schritte proportional zum Negativ des Gradienten.

<hr>

Gradientenverfahren in einer Dimension
auf x = Gewicht w
auf y = Cost c

=> check die grafik => wir suchen das Minimum

1)
![](imgs/2020-04-24-09-32-25.png)

in diesem Schritt wählen wir einen beliebiges Gewicht Punkt ...

1) 
![](imgs/2020-04-24-09-32-45.png)

und suchen dann das Minimum, indem wir eien Steigungslinie auswählen. Ziel dieser Steigungslinie ist es dass diese eine Stigung von 0 erhält. Ergo wir änderen dieses Solange bis wir das Minimum finden...
3)
![](imgs/2020-04-24-09-33-17.png)
...
4)
![](imgs/2020-04-24-09-33-39.png)
...
5)
![](imgs/2020-04-24-09-33-49.png)
...bis wir es gefunden haben

<hr>

Dieses Minimum zu finden ist für 1 Dimension einfach. Allerdings
werden unsere Fälle viel mehr Parameter haben. Das bedeutet, dass wir die eingebaute lineare Algebra verwenden müssen, die unsere Deep Learning Bibliothek bieten wird.
Mit Hilfe der Gradientenabsenkung können wir die besten Parameter zur Minimierung unserer Kosten ermitteln, z.B. die besten Werte für die Gewichte der Neuroneneingänge.

<hr>

## Backpropagation
Wie können wir schnell die optimalen Parameter oder Gewichte in unserem gesamten Netzwerk einstellen? Backpropagation wird verwendet, um den Fehlerbeitrag jedes
Neurons nach der Verarbeitung eines Datenstapels zu berechnen. Es stützt sich stark auf die Kettenregel, um durch das Netzwerk
zurückzugehen und diese Fehler zu berechnen.

Backpropagation arbeitet mit der Berechnung des Fehlers am
Ausgang und verteilt sich dann wieder über die Netzwerkschichten. Du benötigst für jeden Eingabewert einen bekannten Sollwert
(überwachten Lernen / Supervised Learning).

