# Kostenfunktion - Costfunction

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

