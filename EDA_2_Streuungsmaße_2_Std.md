# Standardabweichung


## Deutsch
Standardabweichung, L2-norm, Euclidean Norm

## Englsich
Standard Deviation

## Erklärung
Wie bereits bei der Varianz erwähnt ist das Problem der Varianz, dass diese nicht das gleiche Skalenniveau wie die zugrundeliegende wie die zugrundliegenden Daten beinhaltet. Dieses Problem löst die Standardabweichung.
Sie ist wiederum die Wurzel der Varianz.

• Quadratwurzel der Varianz
• Vorteil: gleiche Einheiten wie die Stichprobe (sample)

Die Standardabweichung gibt Aufschluss darüber wie weit Daten verteilt sind.
Im kommenden BSP haben die beiden den gleichen Mittelwert von 10, sind jedoch unteschiedlich verteilt:
a) 1 10 5 24
b) 7 9 11 13
Die Standardabweichung spiegelt die summierte durchschnittliche Abweichung der einzelnen Datenpunkte.

# Formel
## Stichproben Standardabweichung
$$std = s=  \sigma = \sqrt{\frac{\sum_{i=1}^{n}(x_{i}-\bar{x})^{2}}{n-1}}$$
## Populations Standardabweichung
$$\sigma = \sqrt{\frac{\sum_{i=1}^{n}(x_{i}-\bar{x})^{2}}{n}}$$



# Erklärung und Anwendung
Bsp regression. nachdem man eine Regression erstellt hat und diese für predictions nutzt kannman zwischen dem realen wert(supervised Model) & dem predicteten wert eine Abweichung berechnen(Ŷ-Y = ɛ) . Wir wollen jetzt für die gesammelten preciteten Daten den gesamt Σɛ haben. die individuellen ɛ können nun jedoch entweder größer oder kleiner als die realen werte sein. würden wir diese lediglich aufsummieren, so würden sich positive mit negativen Abweichungen aufheben. Ziel ist es eine Abweichung so nah wie möglich oder gleich 0 zu haben. 
Daher werden die indiviuellen ɛ für jeden predicteten wert zunächst quadriert. Dieser wird dann aufsummiert => MSE, um wieder zurück in die Skalierung der zugrundeliegenden Datenbasis zu switchen, wird der MSE dann mit 0.5 potenziert => Wurzeln wird gezogen. 

Bezogen nun auf das BSP varianz. Wir untersuchen die ɛ werte. diese variieren um die reale Funktion. Wir versuchen diese Streung(Varianz und somit die Standardabweichung) so gering wie möglich zu halten. 

## Verwendung
[PythonImplementierung](https://github.com/JHC90/Basic-DataScience-Skills/blob/master/Statistic-Basics/0_Basic-Lagema%C3%9FeAndDispersion.ipynb)