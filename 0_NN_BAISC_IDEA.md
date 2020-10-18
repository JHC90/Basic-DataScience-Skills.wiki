<h1>Basics NN bsp Classification</h1>

Eine Neuronales Netz ist eine Verallgemeinerung einer logistischen Regression mit den Ergänzungen Nichtlinearität und Wiederholung des linearen Grundmodell gemäß der Anzahl der Hidden Layer.

Im Trainingsschritt eines neuronalen Netzes werden die Gewichte W und b des Neuronalen Netzes so gewählt, dass der Fehler zwischen dem Modell-Output und dem wirklichen Output minimal ist. 


![](imgs/2020-10-06-10-14-48.png)


Output = labels, mensch, tier, Pflanze

x = input

- Input Layer

  - Basic lineares Modell = wx+b

- Layer 1
  - aus diesem kommt ein y raus = layer 1
  - das interpreieren wir als logit = LN (p/(1-p))

layer Softmax = Exponential Funktion
wir kommen über softmax von den logits zu wahrschienlichkeinten

- Layer 2 hilft gibt eine P was für ein objekt es sein könnte
  - zu 0.7 ist es ein Mensch
  - zu 02 ist eine Tier
  - zu 0.10 ist es eine landschaft

- mit der Cross Entropy
  - ist eien Fehlerfunktion

Basis von der logistischen Regression zu Neuronalem netz
![](imgs/2020-10-06-10-21-46.png)

nich linear = "keine Striche, sondern funktion mit ecke bzw Kante" = künstliches Einbauen der nicht linearität,

Wiederholung der Modelles = Mehrere Stufen = Layer

![](imgs/2020-10-06-10-25-07.png)
