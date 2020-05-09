# Kostenfunktion - Costfunction

## Abgrenzung Cost Loss Error Function
Eigene Definition:
Loss function computes the error for a single training example while cost function is the average of loss functions of the entire training set. ... The loss function computes the error for a single training example; the cost function is the average of the loss funcitons of the entire training set.

Mit einer Kostenfunktion können wir messen, wie weit wir vom
erwarteten Wert entfernt sind.

Wir verwenden die folgenden Variablen:
• y, um den wahren Wert darzustellen
• a zur Darstellung der Vorhersage des Neurons

In Bezug auf Gewichte und Bias:
• w*x + b = z
• Übergebe z in die Aktivierungsfunktion σ(z)


## Kostenfunktionen
hier werden möglichen Kosten dargestellt:

* Quadratische Kosten:
  
$$C=\Sigma(y-a)^{2} / n$$
Wir können sehen, dass größere Fehler durch die Quadratur
deutlicher sichtbar werden.
Leider kann diese Berechnung zu einer Verlangsamung der
Lerngeschwindigkeit führen.

* Kreuz-Entropie
  $$C=(-1 / n) \Sigma(y \cdot \ln (a)+(1-y) \cdot \ln (1-a)$$

Diese Kostenfunktion ermöglicht ein schnelleres Lernen.
Je größer der Unterschied, desto schneller kann das Neuron lernen.


**Loss**
![](imgs/2020-05-09-10-33-35.png)
[Link](https://www.kdnuggets.com/2018/04/right-metric-evaluating-machine-learning-models-1.html)
[Link](https://www.kdnuggets.com/2018/04/right-metric-evaluating-machine-learning-models-1.html)
![](imgs/2020-05-09-10-33-51.png)


## BSP
![](imgs/2020-05-09-11-24-29.png)
![](imgs/2020-05-09-11-24-40.png)
