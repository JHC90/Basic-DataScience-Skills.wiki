# Aktivierungsfunktion

Eine Änderung der verwendeten Aktivierungsfunktion kann je nach
Aufgabe sinnvoll sein.

<hr>

## Einfache Function die enweder 1 oder 0 ausgibt
Dies ist eine ziemlich dramatische Funktion, da kleine Änderungen
nicht berücksichtigt werden.

![](imgs/2020-04-24-09-13-04.png)

hier erhalten wir 

<hr>

## Erweitung zur Sigmoid-Fct
Diese ist etwas Smoother = wir erhalten auch werte zwischen 0 & 1. damit ist diese Funktion etwas dynamischer

![](imgs/2020-04-24-09-15-03.png)

<hr>

## hyperbolische Tangens: tanh(z)

![](imgs/2020-04-24-09-15-59.png)

hier ist der Outcome.Bereich von -1 bis +1

<hr>

## Rectified Linear Unit, (ReLU)

Rectified Linear Unit (Gleichgerichtete Lineareinheit):
Dies ist eigentlich eine relativ einfache Funktion: max(0,z).

![](imgs/2020-04-24-09-16-50.png)

ziemlich einfache Funktion .... wir können keine negativen Werte haben


<hr>
ReLu und tanh haben in der Regel die beste Leistung, daher werden
wir uns auf diese beiden konzentrieren.
Deep-Learning-Libraries haben diese für uns eingebaut, so dass wir
uns keine Sorgen machen müssen, sie manuell zu implementieren.
<hr>

**Activation**
![](imgs/2020-05-09-10-34-22.png)

https://towardsdatascience.com/complete-guide-of-activation-functions-34076e95d044
