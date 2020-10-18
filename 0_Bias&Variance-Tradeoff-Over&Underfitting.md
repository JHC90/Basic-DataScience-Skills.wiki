# BV-Tradeoff in Regression

expected test(MSE) = Bias² +Variance von f(x) + variance(ɛ) 

**Bias²**<br>
Fehler wenn man ein zu einfachen Algorithmus auf ein dafür zu komplex Problem loslässt. Ergo ist der Bias ein systemtischer Fehler der gewählten Methode. Modell kann den Trend nicht erfassen. 
BSP lineare regression mit nicht linearer Problemstellung. => Underfitting

# Underfitting
Problem wird nicht erkannt, Overfitting = modell wird zu stark an den Trainingsdaten erlernt




**Variance von f(x)**<br>
Betrag um den sich fDach ändert, wenn wir mit einem anderen Trainingsdatensatz schätzen. Modell mit hoher Varianz und geringem Bias = Overfitting = Das Modell lernt den trend der gegenwärtigen Daten auswendig. Das Modell pass sich zu stark dem Rauschen des Gegeben Trainingsdaten an.

Über die Analyse dieser drei Komponenten kann man detektierten ob man das Modell verbessern kann. 


----

**Slides**

![](imgs/2020-04-23-17-49-56.png)

<hr>

![](imgs/2020-04-23-17-50-58.png)<br><br>

<hr>

overfitten = Daten werden entlagn der Traindaten auswendig gelernt
underfitten = Muster kann nicht erkannt werden<br><br>


<hr>

![](imgs/2020-04-23-17-53-48.png)

je weiter wir von der roten 100% zielscheibe weg sind, desto höher ist die verzerrung = Je höher ist das Bias

die 4 Modelle stellen die Ergebnisse von 4 unterschiedlichen Modellen mit den gleichen Input daten dar.

1. low Bias & Low Variance  = Optimalbild<br>
   Daten treffen den Kern, das wollen wir erreichen<br><br>

2. low Bias & high Variance <br>
   Daten streuen um das mögliche Ergebnis, jedoch gleichverteilt<br><br>
3. High Bias & Low Variance <br>
    Daten sind kaum verteilt, aber eben um einen Bias verschoben<br><br>
4. high Bias & high Variance = Worst case <br>
   Streut & Ist in eine Richtung verschoben<br><br>


<hr>

![](imgs/2020-04-23-17-53-08.png)

<hr>

![](imgs/2020-04-23-17-55-45.png)

<hr>

![](imgs/2020-04-23-17-56-04.png)

Wenn wir Daten haben, die relativ valide die Realität abbilden, werden die Vorhersagen gut sein

<hr>


Wie kann man nun die Bias & Variance beeinflussen?

Über die Modellkomplexität. Je Komplexer ein Modell, desto eher werden die Train-Daten 

![](imgs/2020-04-23-18-08-04.png)



=> aus diesem Grund haben wir die Train & Testdaten

<hr>

![](imgs/2020-04-23-18-09-48.png)

<hr>

![](imgs/2020-04-23-18-10-08.png)

Ziel ist es das Minimum an den Test-Daten zu finden.

<hr>

![](imgs/2020-04-23-18-11-11.png)

ziel ist es soweit komplexität reinbrauen, bis man das Minimum im Test-Data trifft. Das macht man in dem man solange Komplexität hinzufügt und an den Testdaten austestet, bis der Fehlerwert gemessen an [MAE /MSE /RMSE ](./Lineare-Regression_4_MeasureQuality_MSE_RMSE.md) oder Der Accuracy  oder whatever auf ein Minimum reduziert ist. Die kunst ist fürh genug aufzuhören = Early Stopping

<hr>

Ein hoher Fehler sowohl bei den Trainings-Daten als auch bei den Test-Daten deutet auf undefitting hin
Ein hoher Fehler  bei den Test-Daten aber nicht bei den Trainings-Daten deutet auf overfitting hin
![](imgs/2020-05-09-11-35-13.png)