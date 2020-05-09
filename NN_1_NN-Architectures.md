# NN-Architekturen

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

Ab 3 Schichten reden wir von Deep-Learning. = wenn ein Hidden Layer existiert


<hr>
<hr>
<hr>
## Bsp aus meiner Seminararbeit


Ähnlich den [biologischen Neuronen](./NN_1_Neuron.md) können technische Neuronen ebenfalls parallel und sequentiell aufgespannt werden, dabei entstehen Neuronale Netzwerke. Auch wenn sich hierdurch unterschiedliche Architekturen bilden können, gibt es folgende Gemeinsamkeiten: „Die Neuronen (auch Knotenpunkte) eines künstlichen neuronalen Netzes sind schichtweise in sogenannten Layern angeordnet und in der Regel in einer festen Hierarchie miteinander verbunden. Die Neuronen sind dabei zumeist zwischen zwei Layern verbunden (Inter-Neuronlayer-Connection), in selteneren Fällen aber auch innerhalb eines Layers (Intra-Neuronlayer-Connection).“(Moser, KÜNSTLICHE NEURONALE NETZE – AUFBAU & FUNKTIONSWEISE)

![](imgs/2020-04-25-10-09-50.png)

Werden die beiden obenstehenden NNs verglichen, so werden folgende Gemeinsamkeiten ersichtlich:
a)	Jedes Neuronale Netz hat ein Input-Layer. Dieser Layer kann beispielsweise ein Vektor oder eine Matrix sein. 
b)	Architektur
a.	Einerseits besteht die Architektur aus der Anzahl der Hidden-Layer (Hidden Layer = weder Input noch Output-Layer).
b.	Jeder Layer wiederum besteht aus einer Anzahl von Neuronen.
c)	Jedes Neuronale Netz hat einen Output-Layer. 
a.	Dies kann ein Single-Output (bspw. Implementierung einer binären Klassifikation) …
b.	…oder ein Multioutput (bspw. Implementierung einer Multi-Output-Klassifikation/ MultiClass-Klassifikation) sein.
Vice-Versa können folgende Unterschiede von Neuronalen Netzen detektiert werden:
a)	Anzahl der Hidden Layer
b)	Anzahl der einkommenden Dendriten eines individuellen Neurons
c)	Anzahl der ausgehenden Axone eines individuellen Neurons.
Des Weiteren können Neuronalen Netze auf unterschiedliche Arten, abhängig vom Status Ihrer Verwendung, genutzt werden. Hierzu fokussiert man sich zunächst auf folgende Durchlaufmöglichkeiten:
a)	Forward-Propagation
Innerhalb der Forward-Propagation wird das Neuronale Netz vom Input bis hin zum Output einmalig durchlaufen. Hierbei bleiben werden die Gewichte des Neuronalen Netzes nicht verändert.
b)	Backward-Propagation
Bei der Backward-Propagation wird das Neuronale Netz rückwärts ausgehend vom Output hin zum Input durchlaufen. Hierbei werden die Gewichte des Neuronalen Netzes adaptiert. Dies ist ein zentrales Element des Lernens. 
Diese Möglichkeiten des Durchlaufens kommen unterschiedlich zum Einsatz:
Verwendung von Forward- & Backward-Propagation im Training	
Das Training eines Neuronalen Netzes ist der Prozess, in welchem die Gewichte des Neuronalen Netzes angepasst werden. Dies geschieht nach dem folgenden Konzept:
1)	Die Gewichte eines neuronalen Netzes werden randomized gesetzt. Diesen Prozess wird auch als die Initialisierung des Netzwerkes bezeichnet. 
2)	Gelabelte Trainingsdaten durchlaufen das Neuronale Netzwerk (Zentrale Parameter Input X, Gewicht w, gewählte Aktivierungsfunktion f).
3)	Der entstehende Output y wird innerhalb der Cost- / Loss-Function ausgewertet. Konkret bedeutet dies, dass der vorhergesagte Wert mit dem tatsächlich bekannten Wert der gelabelten Trainingsdaten verglichen wird.
4)	Die Cost-Function wird mittels der Backward-Propagation und einer Optimierungsfunktion (Anpassung der Gewichte der Neuronen) optimiert. Mögliche Optimierungsfunktionen werden in untenstehender Grafik veranschaulicht.	
Dies bedeutet konkret, dass auf Basis der Ergebnisse der Cost-Function durch das NN mittels der Backpropagation geprüft wird, welche Neuronen, für den Fehler verantwortlich waren. Diese Neuronen werden anschließend adaptiert, sodass der Fehlerwert der Loss-Function geringer wird. Diese Suche nach der idealen Aktivierung bedeutet mathematisch das Finden von Minimalwerten im Fehlerraum.	
Folgende Grafik veranschaulicht unterschiedliche Optimierungsstrategien grafisch (sofern diese nicht animiert ausgegeben wird, kann sie unter „https://github.com/JHC90/SoftwareDev-Huber/blob/master/Sources/Loss-Functions.gif“ eingesehen werden):

![](imgs/Loss-Functions.gif)

5)	Dieser Vorgang wiederholt sich iterativ für alle Instanzen der Trainingsdaten, ist der gesamte Trainingsdatensatz einmalig durch das Neuronale Netz „geflossen“, so ist eine Epoche abgeschlossen.
6)	Innerhalb des Trainings des Neuronalen Netzes können mehrere Epochen vorkommen.
Dieser Prozess der Anpassung der Gewichte wird das „Lernen“ eines Neuronalen Netzes genannt. 

Zusammenfassend kann für den Lernprozess eines Perzeptrons folgendes beschrieben werden:

„ -Wenn die Ausgabe eins (aktiv) ist und eins sein soll oder wenn sie null (inaktiv) ist
und null sein soll, dann werden die Gewichtungen nicht verändert.
- Wenn die Ausgabe null ist, aber eins sein sollte, werden die Gewichtungen für alle
aktiven Eingabeverknüpfungen erhöht.
- Wenn die Ausgabe eins ist, aber null sein sollte, werden die Gewichtungen für alle
aktiven Eingabeverknüpfungen verringert.“ (Selle, Künstliche Neuronale Netze, S.15)

a)	Verwendung der Forward-Propagation im trainierten Modell zur Prognose	
Wurde ein Neuronales Netz trainiert, so wird dieses trainierte Modell in der Regel für die Prognose verwendet. Prognostizieren bedeutet in diesem Fall, dass keine gelabelten Daten vorhanden sind. Ziel ist es mit den Input-Daten den Output vorherzusagen.	
Technisch ausgedrückt bedeutet dies, dass das trainierte Neuronale Netzwerk einmalig mit der Forward-Propagation durchläuft und eine Prognose für den Output Y liefert.



**Arten Neuronaler Netze**
Wie aufgezeigt wurde, unterscheiden sich Neuronale Netze in der Tiefe (Anzahl der Hidden Layer) und in der Höhe (Anzahl der Neuronen in einem Layer).
Je nach Anordnung entstehen somit unterschiedliche Architekturen, welche wiederum anwendungsspezifisch verwendet werden. Eine Auflistung und Veranschaulichung geläufiger Architekturen findet sich in nachfolgender Grafik:

![](imgs/2020-04-25-10-15-49.png)

Anwendung Neuronaler Netze im Kontext Data-Science
Wie bereits einleitend erwähnt, sind die Ziele des Deep-Learning entweder innerhalb der Regression, Assoziation, Klassifikation, Clustering oder Anomalie-Detection. Im Vergleich zu den [Machine-Learning](./0_AI_ML_DL.md) Technologien werden im Deep-Learning leistungsstärkere Ansätze mittels Neuronaler Netze verwendet. Diese individuell auf den Anwendungsfall angepassten Netzwerke besitzen die Charakteristik, dass sie autark von Datensätzen lernen. Lernen heißt im konkreten Beispiel, dass die Gewichte der einzelnen Neuronen innerhalb des Netzwerkes entsprechend angepasst werden.
Somit bieten Neuronal- & Deep-Networks durch das charakteristische Konzept des Lernens eine „andere“ Herangehensweise an die genannten Problemstellungen als die Algorithmen des Machine-Learnings. 


# Unterscheidung Feed-Froward Backpropagation und RNN

**Feed-Forward RNN**
![](imgs/2020-05-09-10-31-56.png)

**Forwardpropagation**
![](imgs/2020-05-09-10-32-14.png)
https://www.kdnuggets.com/2018/04/

**Backpropagation**
![](imgs/2020-05-09-10-45-49.png)


# BSP Run eines Perceptron
![](imgs/2020-05-09-10-33-25.png)



**Activation**
![](imgs/2020-05-09-10-44-45.png)






