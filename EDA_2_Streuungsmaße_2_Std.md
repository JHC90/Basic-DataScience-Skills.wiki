# Standardabweichung

<table style="width: 100%;">
<tbody>
<tr>
<th>Englisch</th>
<th>Deutsch</th>
<th>Beschreibung</th>
</tr>
</tr>
<tr>
<td>STD</td>
<td>Standard Deviation, L2-norm, Euclidean Norm</td>
<td>Wie bereits erwähnt ist das Problem der Varianz, dass diese nicht das gleiche Skalenniveau
wie die zugrundliegenden Daten beinhaltet. Dieses Problem löst die Standardabweichung.
Sie ist wiederum die Wurzel der Varianz.</td></tr>
</table>

# Formel

$$\sqrt{\frac{a}{b}}$$

$$\\begin{align*} f(x) &= x^2\\ g(x) &= \frac{1}{x}\\ F(x) &= \int^a_b \frac{1}{3}x^3 \end{align*}$$\


You can use $$\LaTeX$$ to typeset formulas. A formula can be displayed inline, e.g. $$e=mc^2$$, or as a block:
$$\int_\Omega \nabla u \cdot \nabla v~dx = \int_\Omega fv~dx$$
Also check out this [LaTeX introduction](https://en.wikibooks.org/wiki/LaTeX/Mathematics).



# Erklärung und Anwendung
Bsp regression. nachdem man eine Regression erstellt hat und diese für predictions nutzt kannman zwischen dem realen wert(supervised Model) & dem predicteten wert eine Abweichung berechnen(Ŷ-Y = ɛ) . Wir wollen jetzt für die gesammelten preciteten Daten den gesamt Σɛ haben. die individuellen ɛ können nun jedoch entweder größer oder kleiner als die realen werte sein. würden wir diese lediglich aufsummieren, so würden sich positive mit negativen Abweichungen aufheben. Ziel ist es eine Abweichung so nah wie möglich oder gleich 0 zu haben. 
Daher werden die indiviuellen ɛ für jeden predicteten wert zunächst quadriert. Dieser wird dann aufsummiert => MSE, um wieder zurück in die Skalierung der zugrundeliegenden Datenbasis zu switchen, wird der MSE dann mit 0.5 potenziert => Wurzeln wird gezogen. 

Bezogen nun auf das BSP varianz. Wir untersuchen die ɛ werte. diese variieren um die reale Funktion. Wir versuchen diese Streung(Varianz und somit die Standardabweichung) so gering wie möglich zu halten. 