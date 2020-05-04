# RNN

Wir haben Neuronale Netze verwendet, um [Klassifizierungs- und
Regressionsprobleme(https://github.com/JHC90/Basic-DataScience-Skills/blob/master/NN_NeuronaleNetze_Tensorflow.ipynb)] zu lösen, aber wir haben noch nicht gesehen, wie
Neuronale Netze mit Sequenzinformationen umgehen können.


## BSP für Sequenzen

• Zeitreihen-Daten (Verkauf)
• Sätze
• Audio/Musik
• Auto Trajektorien
• Maschinendaten => Netzwerk

~ Bilddaten = schöne Show, in der Praxis viel mehr Zeitreihen

## Anwendungen
• Predictive Maintainance
• Predictive Sales

## Vgl "normales" Neuron && Rekurrentes Nueron

![](imgs/2020-05-04-14-38-08.png)

**Rolling-Times**
![](imgs/2020-05-04-14-38-45.png)

• Zellen, die eine Funktion von Inputs aus früheren Zeitschritten sind,
werden auch als memory cells (Speicherzellen) bezeichnet.
• RNN sind auch in ihren Ein- und Ausgängen flexibel, sowohl für
Sequenzen als auch für einzelne Vektorwerte.

• Wir können auch ganze Schichten von Rekurrenten Neuronen
erzeugen....
![](imgs/2020-05-04-14-40-08.png)

![](imgs/2020-05-04-14-40-26.png)

## BSP-Verwendungen

* Sequenz zu zu Sequent
  ![](imgs/2020-05-04-14-41-22.png)

  Bsp: Verkaufs & Produktions zahlen


* Sequenz zu Vektor
  ![](imgs/2020-05-04-14-41-49.png)

  Bsp: Analyse eines Text-Reviews

* Vektor zu sequenz
  ![](imgs/2020-05-04-14-43-08.png)

  Bsp: Textuelle Beschreibung eines Bildes // "Mann steht am Strand"

