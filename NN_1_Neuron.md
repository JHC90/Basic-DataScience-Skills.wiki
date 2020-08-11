# Neuron

## Biologisches Neuron

![](imgs/2020-04-24-08-51-03.png)


Vereinfacht gesprochen werden im Nervensystem Reize in Form von elektrischen Signalen aufgenommen, über das „Neuronengeflecht“ mittels elektrischer Signale zu den entsprechenden Destinationen hin weitergeleitet und zuletzt an entsprechender Stelle verarbeitet ausgeben. Dabei bilden die Neuronen in unserer Betrachtung in dieser Arbeit die kleinsten individuellen Einzelsysteme für diese Signal-Weiterleitung. 
In einem nächsten Schritt wird, vor der Betrachtung des „großen Ganzen“, bzw. der Funktionsweise des Nervensystems, auf die Funktionsweise eines einzelnen biologisch bipolaren Neurons eingegangen.
Ein einzelnes biologisches Neuron vereint die nachfolgenden Bestandteile mit den entsprechenden Funktionen in sich:
1)	Nervenzelle | Neuron	
Diese Bezeichnung beschreibt eine Zusammensetzung bestehend aus den folgenden Komponenten:
a.	Dendriten | Input	
Dendriten sind die Teilbereiche bei welchen die elektrischen Signale (bspw. kommend von vorgelagerten Neuronen) eintreffen und zum Zellkern weitergeleitet werden. In unsere Betrachtungsweise hat ein Neuron mehr als ein eingehendes Dendrit. Die eintreffenden Signale können reizend oder hemmend sein. 
b.	Zellkörper | Schoma | Verarbeitung	
Alle eintreffenden Signale von den Dendriten werden in der Zelle verarbeitet. Abhängig von dem Outcome dieser Verarbeitung wird der Status des Zellkörpers entweder in Form des Aktionspotentials aktiviert oder deaktiviert über das Axon ausgegeben. Die Höhe des Schwellwerts für die Zustandsänderung ist anhängig von dem jeweiligen Neuron. Die Ausgabe eines Neurons hängt somit einerseits von den eintreffenden Signalen und der Verarbeitung der jeweiligen Nervenzelle ab. 
c.	Axon | Output	
Axonen sind Teilbereiche des Neurons welche das Signal des gegenwärtig fokussierten Neurons ausgeben. 
2)	Synapse 
Als Synapsen bezeichnet man die Schnittstellen zwischen Axon und Dendrit.
![](imgs/2020-04-25-09-58-03.png)
Zusammenfassend kommt über eine Synapse ein eingehendes elektrisches Signal am Dendriten unseres betrachteten Neurons an. Dieses Signal (und alle weiteren eintreffenden Signale kommend von weiteren dritten Neuronen) wird an den verarbeitenden Zellkern weitergeleitet. Abhängig von der Aktivierung des Zellkerns gibt dieser ein entsprechendes Aktionspotential an das Axon, welches wiederum über eine Synapse mit der nachgelagerten Nervenzelle verbunden ist. 
Biologische Neuronale Netze | Nervensysteme
Wie oben geschildert können Neuronen über die Synapsen an dem Axon und Dendriten miteinander verbunden sein. Durch entsprechende parallele und sequentielle Anordnung von Neuronen entstehen somit komplexe Neuronen-Netzwerke, die sogenannten Nervensysteme. „Das menschliche Gehirn besteht aus etwa 1010 bis 1012 miteinander vernetzten Nervenzellen, den Neuronen“. (Selle, Künstliche Neuronale Netze, S.1)

**Lernen biologischer Nervensysteme**
„Synapsen übertragen nicht nur elektrische Signale von einer Nervenzelle zur nächsten, sie können die Intensität des Signals auch verstärken oder abschwächen. Diese sogenannte synaptische Plastizität ist die Grundlage von Lernen und Gedächtnis“ (Max-Plank-Institut, SYNAPTISCHE PLASTIZITÄT - WIE DAS GEHIRN LERNT). Konkret bedeutet dies das, wenn ein biologisches Individuum einen Vorgang (gleich ob kognitiver oder motorischer Art) übt, währenddessen die entsprechenden Synapsen und somit der nachgelagerte Zellkern häufiger getriggert werden. Durch diese frequente Reizung lassen diese Neuronen, durch das Üben und somit häufigere Nutzung der entsprechenden Synapse und Nervenzelle, ein Signal schneller durch das Neuron „passieren“. Dieses Phänomen nennt man Langzeitpotenzierung. Lernen findet somit in den Synapsen und dem Zellkern statt und bewirkt das Impulse effizienter von einem Neuron zum nächsten übertragen werden. 

## The Human Brain

![](imgs/2020-05-09-08-00-30.png)
![](imgs/2020-05-09-10-26-20.png)
![](imgs/2020-05-09-10-26-55.png)


<hr>
<hr>
<hr>

## Übergang von biologischem zu technischem NN
Auf Basis des Grundverständnisses biologischer Netzwerke werden nachfolgend technische Neuronale Netzwerke betrachtet. Der Transfer des zuvor gewählten Beispiels - der Beschreibung der Funktionsweise eines einzelnen biologischen Neurons - in das technische Umfeld, lässt das „einfachste“ Perzeptron-Neuronale-Netzwerk entstehen. Die weitere Ausarbeitung und somit folgende Erklärung befasst sich mit der Annahme von einem Supervised-Learning Ansatz. Die anschließende praktische Ausarbeitung verwendet das in den vorliegenden Kapiteln beschriebene Setup.

![](imgs/2020-07-07-08-47-31.png)

<hr>
<hr>
<hr>

## technsiches/künstliches/Aritficial Neuron



**Funktionsweise / BspAblauf**
1. Gewichte des Perzeptrons zufällig initialisieren
2.  Berechne eine Ausgabe für eine Beispiel-Eingabe(mit gegeben Gewichten & Bias)
3.  Wenn die Vorhersage nicht mit der Ausgabe übereinstimmt, ändere die Gewichte.
4. Zum nächsten Datensatz springen

**Ablauf eine "1-Neuronalen Perceptrons":**
* Basic-Aufbau:

![](imgs/2020-04-24-08-51-24.png)

es gibt zwei Eingägne und einen Ausgang.<br>
es gibt Gewichte<br>
es gibt einen Ausgang<br>
es gibt eien Aktivierungsfunktion<br>

<hr>

* die Eingangsdaten sind gegeben = Fix //Zufallswert der Gewichtie initialisieren // der Putput ist ebenfalls gegeben:

![](imgs/2020-04-24-08-56-07.png)

<hr>

* Gewichte mit Eingänge multiplizieren
   
![](imgs/2020-04-24-08-56-25.png)

<hr>

* Die "Summe der Produkte aus Gewichten und Eingaben" in eine Aktivierungsfunktion übergeben. Hierbei gibt es einige Funktionen (Sigmoid / Relu)

![](imgs/2020-04-24-08-56-52.png)

BSP-Aktivierungsfunktion-text(simpel gehalten): <br>
Wenn die Summe der Eingänge positiv ist, wird 1 zurückgegeben,
wenn die Summe negativ ist, wird 0 ausgegeben.Wenn die Summe der Eingänge positiv ist, wird 1 zurückgegeben,
wenn die Summe negativ ist, wird 0 ausgegeben.

In diesem Fall 6-4=2, also gibt die Aktivierungsfunktion 1 zurück.

<hr>

**Sonderfall**

Es gibt ein mögliches Problem. Was ist, wenn die ursprünglichen
Eingaben mit Null beginnen? => Dann würde jedes Gewicht, multipliziert mit der Eingabe, immer noch
Null ergeben.

*Lösung*
Wir beheben dies, indem wir einen Bias-Begriff (Verzerrung)
hinzufügen, in diesem Fall wählen wir 1.

![](imgs/2020-04-24-09-01-08.png)

<hr>

**Wie sieht das jetzt mathematisch aus?**

Mathematische Darstellung:

$$\sum_{i=0}^{n} w_{i} x_{i}+b$$

Diese Formel kann jetzt gut in einer Programmiersprache dargestellt werden


<hr>
<hr>
<hr>

**Hier eine Wissenschaftliche Darstellung des oberen OneLayerPerceptron**<br>
Diese Beschreibung stammt aus meiner Seminararbeit

![](imgs/2020-04-25-10-02-38.png)

Input values X come from other neurons and are multiplied with a weight value W. The core sums up all weighted X values and applies a non-linear activation function A. The resulting value is sent out as Y value to other neuron inputs. Function is very similar to a logistic regression function if the activation function is the sigmoid function.

---

Die gerichteten Bestandteile eines Perzeptron-Neuronalen-Netzwerks lauten wie folgt:
a)	Input-Layer
Dies ist der Startpunkt eines Neuronalen Netzes. In diesem Punkt werden die ggf. bereits vorverarbeiteten Daten in das NN „gespeist“. Neuronale Netze erwarten meist eine Anordnung der eingehenden Elemente ausgedrückt durch einen mathematischen Vektor oder einer Matrix.
b)	Input eines Neurons | X	
Der Input eines spezifischen Neurons ist die Summe aller einkommenden Signale multipliziert mit dem Gewicht, welches spezifisch für das einkommende Dendrit / Synapse gilt.
c)	Gewicht | w
Technische Neuronale Netze sind durch die Gewichtung der gerichteten Dendriten geprägt. Diese Gewichte werden während des Trainings von Neuronalen Netzen adaptiert. 
d)	Zellkörper | Activation-Function f 	
In der Aktivierungsfunktion fließen alle einkommenden Produkte (Input * Gewicht) aus den existenten Dendriten zusammen. Abhängig von der Höhe der Summe aller Produkte und der gewählten Aktivierungsfunktion (bspw.- „Sigmoid-Function“, Hyperbolic Tangent, „Rectified Linear Unit“) wird ein Signal weitergeben oder nicht. Je nachdem wie stark ein Neuron aktiviert wurde gibt es ein entsprechend hohes oder niedriges Output-Signal weiter.
![](imgs/2020-04-25-10-04-23.png)


e)	Output Axon | y	
Ob und in welcher Höhe ein Neuron ein Signal weitergibt (feuert) hängt von der Höhe des Inputs in Zusammenhang mit der Activation-Function ab. Die Weitergabe an das nachgelagerte Neuron erfolgt auf dem Output-Axon. 	
Im konkreten Fall des Perzeptron-Neuronalen-Netzwerkes können lediglich die Werte 0 oder 1 weitergegeben werden.
f)	Hidden Layer | Zwischenschicht
Zwischen Input und Output Layer befindet sich in einem Neuronalen Netzwerk mindestens ein Hidden-Layer. Je mehr Hidden Layer innerhalb eines Neuronalen Netzes bestehen, desto tiefer ist das Modell. Dabei hat jedes Hidden-Layer während des Lifecycles des Modelles eine konstante Anzahl an Neuronen parallel geschaltet. Innerhalb eines Modells mit mehreren Hidden Layern können die einzelnen Hidden-Layer eine unterschiedliche Anzahl an Neuronen besitzen. „Wenn jedes Neuron mit jedem Neuron des nächsten Layers verbunden ist, dann spricht man von ‘Fully Connected Layer’ (auch ‘Dense-Layer’). Es gibt dann so viele Gewichte w, wie es Verbindungen gibt “ (Balzer, Neuronale Netze einfach erklärt).

g)	Der Output-Layer 
Der Output-Layer „liegt hinter den Zwischenschichten und bildet die letzte Schicht in einem künstlichen neuronalen Netzwerk“(Moser, KÜNSTLICHE NEURONALE NETZE – AUFBAU & FUNKTIONSWEISE). Ob lediglich ein einzelner Output-Wert oder mehrere mögliche Output-Werte ausgegeben werden, hängt von der Art der Implementierung bzw. des zugrundeliegenden Use-Cases ab.

<hr>
<hr>
<hr>

# Next-Step
Ein single-Neuron Modell wird kaum implementiert. Daher werden Neuronen, nach unterschiedlichen Architekturen Seuquenziell und parallel geschalten, sodass hierbei überhautp ein Benefit ensteht. Hier sind einige [Architektur-Erklärungen](./NN_1_NN-Architectures.md)
