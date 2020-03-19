# BV-Tradeoff in Regression

expected test(MSE) = Bias^2 +Variance von f(x) + variance(ɛ) 

Bias^2<br>
Fehler wenn man ein zu einfachen Algorithmus auf ein dafür zu komplex Problem loslässt. Ergo ist der Bias ein systemtischer Fehler der gewählten Methode. Modell kann den Trend nicht erfassen. BSP lineare regression mit nicht linearer Problemstellung. => Underfitting


Variance von f(x)<br>
Betrag um den sich fDach ändert, wenn wir mit einem anderen Trainingsdatensatz schätzen. Modell mit hoher Varianz und geringem Bias = Overfitting = Das Modell lernt den trend der gegenwärtigen Daten auswendig. Das Modell pass sich zu stark dem Rauschen des Gegeben Trainingsdaten an.

Über die Analyse dieser drei Komponenten kann man detektierten ob man das Modell verbessern kann. 
# BV-Tradeoff in Klassification