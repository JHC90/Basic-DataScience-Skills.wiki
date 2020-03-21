Wir müssen die Predicition messen können.<br>
ergo geht es hier um ein Supervised Problem. Die Abstände = Fehlerwerte(im bild rote Linien) zwischen realen werten(violette Kreise) und predicteten werten(entlang der blauen Linie) würden sich aufheben, da manch zu gut und ander zu schlecht predicted wurden, wenn man diese lediglich aufsummiert => man quadriert die Fehler werte


![Link to Interpretability](https://cdn-media-1.freecodecamp.org/images/MNskFmGPKuQfMLdmpkT-X7-8w2cJXulP3683)



* MSE = Mean Squared error<br>
** Train MSE &RMSE= Soll minimiert werden. Jedoch overfittet das Modell dadurch entlang der Testdaten, nicht notgedrunger das Modell mit dem niedrigsten trainMSE = das Model mit den Geringsten TestMSE <= das soll letztlich minimiert werden => Split in train & testdaten || je komplexer das Modell desto näher passt sich das Modell an die Trainingsdaten an => man muss den Sweet-Spot finden an dem Das modell nicht zu sehr an die Trainingsdaten fittet & zeitgleich der Test MSE minimiert wird
** Test MSE&RMSE = Soll soweit wie möglich minimiert werden
* RMSE = Rooted Mean Squared Error<br>

Anwendungsrezept in ML<br>
Normalerweise wird ein Modell auf den Trainingsdaten trainiert. Wir interessieren uns jedoch in erster Linie für die Performance (gemessen am RMSE bzw MSE) des Modelles auf den Testdaten. [Erklräung test Train Valdiation](https://github.com/JHC90/Basic-DataScience-Skills/wiki/0_Definitions)

<br>
Take-Away<br>
RMSE & MSE sollen so niedrig wie möglich sein


[Erklärung RMSE MSE](https://www.freecodecamp.org/news/machine-learning-mean-squared-error-regression-line-c7dde9a26b93/)

# Erklärung und Anwendung
Bsp regression. nachdem man eine Regression erstellt hat und diese für predictions nutzt kannman zwischen dem realen wert(supervised Model) & dem predicteten wert eine Abweichung berechnen(Ŷ-Y = ɛ) . Wir wollen jetzt für die gesammelten preciteten Daten den gesamt Σɛ haben. die individuellen ɛ können nun jedoch entweder größer oder kleiner als die realen werte sein. würden wir diese lediglich aufsummieren, so würden sich positive mit negativen Abweichungen aufheben. Ziel ist es eine Abweichung so nah wie möglich oder gleich 0 zu haben. 
Daher werden die indiviuellen ɛ für jeden predicteten wert zunächst quadriert. Dieser wird dann aufsummiert => MSE, um wieder zurück in die Skalierung der zugrundeliegenden Datenbasis zu switchen, wird der MSE dann mit 0.5 potenziert => Wurzeln wird gezogen. 