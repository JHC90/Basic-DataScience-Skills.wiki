# Varianz

## Englsich
Variance

## Erklärung
• Varianz berücksichtigt im Gegensatz zur Range jeden Datenpunkt
• Wir beginnen mit der Berechnung der Summe der Abstände im
Quadrat von jedem Punkt zum Mittelwert
• Es gibt einen Unterschied zwischen der Stichprobenvarianz und der Varianz der Grundgesamtheit
• Faktor der Bessel-Korrektur (𝒏-𝟏) => wenn man auf einer Stichprobe die Kalkulation aufbaut
• ist die quadrierte Standardabweichung


## Formel

### Stichprobenvarianz
$$s^2=\frac{\sum_{i=1}^{n}(x_{i}-\bar{x})^{2}}{n-1}$$


### Populationsvarianz
$$\sigma^2 = \frac{\sum (X-\mu)^2}{N}$$ 


## Anwendung
Bsp regression. nachdem man eine Regression erstellt hat und diese für predictions nutzt kann man zwischen dem realen wert(supervised Model) & dem predicteten wert eine Abweichung berechnen(Ŷ-Y = ɛ) . Wir wollen jetzt für die gesammelten preciteten Daten den gesamt Σɛ haben. die individuellen ɛ können nun jedoch entweder größer oder kleiner als die realen werte sein. würden wir diese lediglich aufsummieren, so würden sich positive mit negativen Abweichungen aufheben. Ziel ist es eine Abweichung so nah wie möglich oder gleich 0 zu haben. 
Daher werden die indiviuellen ɛ für jeden predicteten wert zunächst quadriert. Dieser wird dann aufsummiert => MSE, um wieder zurück in die Skalierung der zugrundeliegenden Datenbasis zu switchen, wird der MSE dann mit 0.5 potenziert => Wurzeln wird gezogen. 

Bezogen nun auf das BSP varianz. Wir untersuchen die ɛ werte. diese variieren um die reale Funktion. Wir versuchen diese Streung so gering wie möglich zu halten. 

## Einbetten im Kontext MSE
Im Gegensatz zur Streuung werden bei der Varianz alle Datenpunkte ber&uuml;cksichtigt. Von jedem Punktwird hierbei der Mittelwert abgezogen. Da bei dieser Subtraktion negative Ergebnisse positive Werte aufheben w&uuml;rden, wird jedes Einzelergebnis zun&auml;chst mit 2 potenziert/quadriert. Somit werden alle Abweichungen um den Mittelwert<br />erfasst. Die entstehende Summe wird daraufhin durch die Anzahl der beteiligtenDatenpunkte dividiert.
Der MSE misst somit die streung der Summe aller quadrierten Fehler

## Verwendung
[PythonImplementierung](https://github.com/JHC90/Basic-DataScience-Skills/blob/master/Statistic-Basics/0_Basic-Lagema%C3%9FeAndDispersion.ipynb)
