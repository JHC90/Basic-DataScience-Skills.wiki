# Neuron

## Biologisches Neuron

![](imgs/2020-04-24-08-51-03.png)

## technsiches/künstliches/Aritficial Neuron



**Funktionsweise / BspAblauf**
1. Gewichte des Perzeptrons zufällig initialisieren
2.  Berechne eine Ausgabe für eine Beispiel-Eingabe(mit gegeben Gewichten & Bias)
3.  Wenn die Vorhersage nicht mit der Ausgabe übereinstimmt, ändere die Gewichte.
4. Zum nächsten Datensatz springen

**Ablauf eine "1-Neuronalen Perceptrons":**
* Basic-Aufbau:

![](imgs/2020-04-24-08-51-24.png)

es gibt zwei Eingägne und einen Ausgang.<br>
es gibt Gewichte<br>
es gibt einen Ausgang<br>
es gibt eien Aktivierungsfunktion<br>

<hr>

* die Eingangsdaten sind gegeben = Fix //Zufallswert der Gewichtie initialisieren // der Putput ist ebenfalls gegeben:

![](imgs/2020-04-24-08-56-07.png)

<hr>

* Gewichte mit Eingänge multiplizieren
   
![](imgs/2020-04-24-08-56-25.png)

<hr>

* Die "Summe der Produkte aus Gewichten und Eingaben" in eine Aktivierungsfunktion übergeben. Hierbei gibt es einige Funktionen (Sigmoid / Relu)

![](imgs/2020-04-24-08-56-52.png)

BSP-Aktivierungsfunktion-text(simpel gehalten): <br>
Wenn die Summe der Eingänge positiv ist, wird 1 zurückgegeben,
wenn die Summe negativ ist, wird 0 ausgegeben.Wenn die Summe der Eingänge positiv ist, wird 1 zurückgegeben,
wenn die Summe negativ ist, wird 0 ausgegeben.

In diesem Fall 6-4=2, also gibt die Aktivierungsfunktion 1 zurück.

<hr>

**Sonderfall**

Es gibt ein mögliches Problem. Was ist, wenn die ursprünglichen
Eingaben mit Null beginnen? => Dann würde jedes Gewicht, multipliziert mit der Eingabe, immer noch
Null ergeben.

*Lösung*
Wir beheben dies, indem wir einen Bias-Begriff (Verzerrung)
hinzufügen, in diesem Fall wählen wir 1.

![](imgs/2020-04-24-09-01-08.png)

<hr>

**Wie sieht das jetzt mathematisch aus?**

Mathematische Darstellung:

$$\sum_{i=0}^{n} w_{i} x_{i}+b$$

Diese Formel kann jetzt gut in einer Programmiersprache dargestellt werden


<hr>
<hr>
<hr>

# Mehrlayer NN

Wir haben gesehen, wie sich ein einzelnes Perzeptron verhält, nun wollen wir dieses Konzept auf die Idee eines neuronalen Netzwerkes erweitern!


![](imgs/2020-04-24-09-08-35.png)

* Input = in oberer Grafik die fliederfarbenen<br>
  Bspw im Housing ist ein Peceptron im Input die Zimmeranzahl, das zweite die Squm, das dritte die area....usw
  <br>
  Reale Werte aus den Daten 
* hidden = alles dazwischen 
  Im Housing bsp sind die Hidden Layer abstrakte Layer, die wir so nicht begreifen<br>Ebenen zwischen Eingang und Ausgang

* Output = das rote = engültige Schätzung
  im Housing-Bsp ist das die Outcome Variable mit einem stetigen Wert<br>
  Endgültige Schätzung der Ausgabe

Ab 3 Schichten reden wir von Deep-Learning

