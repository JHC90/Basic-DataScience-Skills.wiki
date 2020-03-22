# Variance

<table style="width: 100%;">
<tbody>
<tr>
<th>Englisch</th>
<th>Deutsch</th>
<th>Beschreibung</th>
</tr>
</tr>
<tr>
<td>Variance, MSE</td>
<td>Mean</td>
<td>Im Gegensatz zur Streuung werden bei der Varianz alle Datenpunkte ber&uuml;cksichtigt. Von jedem Punkt<br />wird hierbei der Mittelwert abgezogen. Da bei dieser Subtraktion<br />negative Ergebnisse positive Werte aufheben w&uuml;rden, wird jedes Einzelergebnis<br />zun&auml;chst mit 2 potenziert/quadriert. Somit werden alle Abweichungen um den Mittelwert<br />erfasst. Die entstehende Summe wird daraufhin durch die Anzahl der beteiligten<br />Datenpunkte dividiert.</td></tr>
</table>

# Formel

$$\sigma ^{^{2}}=\frac{\sum_{i=1}^{n}(x_{i}-\bar{x})^{2}}{n-1}$$
oder <br>
$$\sigma ^{^{2}}=\frac{\sum_{i=1}^{n}(x_{i}-\bar{x})^{2}}{n}$$


# Erklärung und Anwendung
Bsp regression. nachdem man eine Regression erstellt hat und diese für predictions nutzt kannman zwischen dem realen wert(supervised Model) & dem predicteten wert eine Abweichung berechnen(Ŷ-Y = ɛ) . Wir wollen jetzt für die gesammelten preciteten Daten den gesamt Σɛ haben. die individuellen ɛ können nun jedoch entweder größer oder kleiner als die realen werte sein. würden wir diese lediglich aufsummieren, so würden sich positive mit negativen Abweichungen aufheben. Ziel ist es eine Abweichung so nah wie möglich oder gleich 0 zu haben. 
Daher werden die indiviuellen ɛ für jeden predicteten wert zunächst quadriert. Dieser wird dann aufsummiert => MSE, um wieder zurück in die Skalierung der zugrundeliegenden Datenbasis zu switchen, wird der MSE dann mit 0.5 potenziert => Wurzeln wird gezogen. 

Bezogen nun auf das BSP varianz. Wir untersuchen die ɛ werte. diese variieren um die reale Funktion. Wir versuchen diese Streung so gering wie möglich zu halten. 