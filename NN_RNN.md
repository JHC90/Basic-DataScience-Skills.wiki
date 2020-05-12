# RNN

Wir haben Neuronale Netze verwendet, um [Klassifizierungs- und
Regressionsprobleme](https://github.com/JHC90/Basic-DataScience-Skills/blob/master/NN_NeuronaleNetze_Tensorflow.ipynb) zu lösen, aber wir haben noch nicht gesehen, wie
Neuronale Netze mit Sequenzinformationen(=~Zeitreihen) umgehen können.
RNN-Short-Dirty.
The learning algorithm then determines whether the history context plays a role or not. Vorgehen wie bei jedem NN 

![](imgs/2020-05-09-11-50-13.png)

![](imgs/2020-05-09-11-50-31.png)

![](imgs/2020-05-09-11-51-18.png)


## BSP für Sequenzen

• Zeitreihen-Daten (Verkauf)
• Sätze
• Audio/Musik
• Auto Trajektorien
• Maschinendaten => Netzwerk

~ Bilddaten = schöne Show, in der Praxis viel mehr Zeitreihen

## Anwendungen
• Predictive Maintainance
• Predictive Sales

## Vgl "normales" Neuron && Rekurrentes Nueron

![](imgs/2020-05-04-14-38-08.png)

**Rolling-Times**
![](imgs/2020-05-04-14-38-45.png)

• Zellen, die eine Funktion von Inputs aus früheren Zeitschritten sind,
werden auch als memory cells (Speicherzellen) bezeichnet.
• RNN sind auch in ihren Ein- und Ausgängen flexibel, sowohl für
Sequenzen als auch für einzelne Vektorwerte.

• Wir können auch ganze Schichten von Rekurrenten Neuronen
erzeugen....
![](imgs/2020-05-04-14-40-08.png)

![](imgs/2020-05-04-14-40-26.png)

## BSP-Verwendungen

* Sequenz zu zu Sequent
  ![](imgs/2020-05-04-14-41-22.png)

  Bsp: Verkaufs & Produktions zahlen


* Sequenz zu Vektor
  ![](imgs/2020-05-04-14-41-49.png)

  Bsp: Analyse eines Text-Reviews

* Vektor zu sequenz
  ![](imgs/2020-05-04-14-43-08.png)

  Bsp: Textuelle Beschreibung eines Bildes // "Mann steht am Strand"


  ## Vanishing Gradients / verschwindende Gradienten
• Die Backpropagation (Rückführung) erfolgt rückwärts von der
Ausgabe- zur Eingabeschicht, wodurch sich der Fehlergradient
ausbreitet.
• Bei tieferen Netzwerken (Deep Networks) können Probleme durch
Backproagation, Vanishing und Exploding Gradienten entstehen• Die Backpropagation (Rückführung) erfolgt rückwärts von der
Ausgabe- zur Eingabeschicht, wodurch sich der Fehlergradient
ausbreitet.
• Bei tieferen Netzwerken (Deep Networks) können Probleme durch
Backproagation, Vanishing und Exploding Gradienten entstehen
• Wenn man zu den "unteren" Schichten zurück geht, werden die
Gradienten oft kleiner, was dazu führt, dass sich die Gewichtungen
auf den unteren Ebenen nie ändern.
• Das Gegenteil kann auch vorkommen, Gradienten „explodieren“ auf dem Rückweg und verursachen Probleme.

Warum passiert das?
![](imgs/2020-05-04-15-31-29.png)

Bei sehr großen Inputs wir die Slope dann gegen 0 gehen. Wir können einfach stattdessen bspw die RelU nehmen

Mögliche Lösungen:
1. Unterschiedliche Aktivierugsfunktionen
   - Exponential Linear Unit (ELU)
   - Exponential Linear Unit (ELU)
   - ReLu
   

2. Chargennormalisierung
   Eine andere Lösung ist die Chargennormalisierung, bei der das Modell jede Charge anhand des Chargenmittelwerts und der Standardabweichung normalisiert.
3. Gradient Clipping
   Neben der Chargennormalisierung haben die Entwickler auch das "Gradienten-Clipping" eingesetzt, bei dem Gradienten vor erreichen einer vorgegebenen Grenze abgeschnitten werden (z.B. Gradienten zwischen -1 und 1)


## LSTM / GRU
LongShortTermMemory / GatedRecurrentUnits

@ verschiedene Aktivierungsfunktionen, Chargennormalisierungen,  
Aufgrund der Dauer der Zeitreiheneingabe können diese jedoch das
Trainieren verlangsamen.

Eine mögliche Lösung wäre, nur die Zeitschritte für die Vorhersage zu verkürzen, aber das macht das Modell schlechter bei der Vorhersage längerer Trends

Ein weiteres Problem von RNN‘s ist, dass nach einer Weile das
Netzwerk beginnt die ersten Eingänge zu "vergessen", da
Informationen bei jedem Schritt durch die RNN verloren gehen

Wir brauchen eine Art **„Langzeitgedächtnis“** (long-term-memory) für unsere Netzwerke.

Die LSTM-Zelle (Long Short-Term Memory) wurde entwickelt, um
diese RNN-Probleme zu lösen.
Gehen wir die Funktionsweise einer LSTM-Zelle durch!

**Funktionsweise einer LSTM-Zelle am Chroonlogischwen BSP:**

---

**BSP typisches RNN**

![](imgs/2020-05-04-15-45-48.png)

simples RNN, Output eines layer in den nächsten als Input

![](imgs/2020-05-04-15-46-53.png)

Output von t-1 mittels aktivierungsfunkition zu t => dieser "t"-Output wird auch hidden geannt

---

Vergelich LSTM Zelle zu RNN

---
# Erklärung LSTM1:

Schnittpunkt zu RNN:
![](imgs/2020-05-04-15-59-27.png)

---

![](imgs/2020-05-04-15-48-16.png)

input aus vorherige Zelle  ht-1 = output vorherige Zelle
x(t) aktueller Input
c = zellzustand bzw memory, dieser kann sich verändern

links der Input
rechts der Output



---

Funktionsweise LSTM Schritt 1:


![](imgs/2020-05-04-15-49-38.png)
auf den output der vorherigen zellen entscheiden wir ob wir den Output verwenden oder vergessen. Die Funktion ft entscheided ob wir den Output der vorherigen Zelle vewenden oder Vergessen. Dazu gibt es die sigumoid funktion ( = Ausgabe zwischen  & 1) => 0 = vergessen && 1 = behalten und verwenden


![](imgs/2020-05-04-15-50-50.png)
it = gatelayer<br>
ct = Zellzustand

---

Funktionsweise LSTM Schritt 2:

![](imgs/2020-05-04-16-04-15.png)

it = Gatelayer wieder sigmoid => auch 0 oder 1 ob neuer wert gespeichert oder nicht
Ct = Zellzustand






---

Funktionsweise LSTM Schritt 3:

![](imgs/2020-05-04-15-54-15.png)

wenn ft = 0 ist das produkt 0 => vergessen // --''--1 => beibehalten

---
Funktionsweise LSTM Schritt 3:

Output=ht berechnen:
![](imgs/2020-05-04-15-55-11.png)


---

**Variante von LSTM // Peepholes**
![](imgs/2020-05-04-15-56-02.png)

Hat die Zustände der Vorherigen Zellen inkludiert

---

**Variante von LSTM // Gated Recurrent Unit(GRU)**
![](imgs/2020-05-04-15-56-28.png)

Wurde 2014 eingeführt
* kombiniert das Vergessen und erinnern in einen => update state
* Wesentlich einfacher => häufiger als LSTM in Verwendung
 
 ---
 ---
 ---
 # Erklärung LSTM2:
 ![](imgs/2020-05-09-11-55-00.png)
![](imgs/2020-05-09-11-55-17.png)
![](imgs/2020-05-09-11-55-46.png)
---

# Application of RNN / LSTM

![](imgs/2020-05-09-11-51-59.png)

![](imgs/2020-05-09-11-51-50.png)

![](imgs/2020-05-09-11-56-29.png)
