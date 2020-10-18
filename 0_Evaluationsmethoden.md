# Evaluationsmethoden

Es gibt unterschiedliche Fehlerfunktionen (diese sollen optimiert werden). Abhängig von Art der Aufgabenstellung:

![](imgs/2020-10-06-10-08-21.png)

## Gedanke zu Fehlerfunktionen
![](imgs/2020-10-06-10-08-48.png)

Unterscheidung von lokalen und gloablen Minima, man sucht nach dem globalen Minima... daher random search bei

## Regression

* MAE
* MSE
* RMSE

Alle sind ein Maß für die Fragestellung:
**Wie weit ist das Ergbnis im Durchschnitt vom richtigen kontinuierlichen Wert entfernt** 

## Klassifikation
* Accuracy | Treffergenauigkeit<br>
  = Richitige Klassifizierung / Gesamtzahl der Samples
* Recall | TrefferQuote
* Precision | Genauigkeit

Check [Confusion-Matrix](./Klassifikation_ConfusionMatrix.md)


Welche die wichtigste Metrik ist, hängt vom Usecase ab

## Evaluation von Neuronalen Netzten
NNs verfolgen die klassischen Ziele aus Regression / Klassifiaktion...somit können für die "Overall-implementierung" auch diese Methoden so verwendet werden.

Innerhalb Neuronalen Netze wird versucht, durch die die Loss Function zu optimieren(minimieren). Ziel ist es mit jedem Update der Gewichte innerhalb der Epochen die Loss-Function so niedrig wie möglich zu gestalten. Dazu werden gezielt innerhalb der Backpropagation die entsprechend „fehlerhaften“ Neuronen adaptiert.



## Evaluation von unsupervised
Keine Labels => somit kein Vergleich

* Clusterhomogenität
* Rand-Index

**Bsp für USL-Probleme**
mit blosem auge kann man zuordnen, das sind die 
![](imgs/2020-04-24-08-40-27.png)

## Evaluation von Reinforcment
Deutlich, da Auswertung bereits im training eingebaut...

Wie gut erfüllt das Modell die Aufgabe??

## Evaluation Neuron

Mit einer [Kostenfunktion](./NN_1_Costfunction.md) können wir messen, wie weit wir vom
erwarteten Wert entfernt sind. => natürlich dann erweiterung in das Neuronale Netz hinein


---
# Slides
Modell evaluation bei SL-Fragestllungen
![](imgs/2020-04-24-08-25-44.png)

ggf kann man noch das Hold-Out-Set einbauen => Validation Set
![](imgs/2020-04-24-08-26-39.png)


