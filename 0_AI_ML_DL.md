# Terminologie Abgrenzung

![](imgs/2020-04-25-09-49-38.png)


Die obenstehende Grafik veranschaulicht die Entwicklung der Begriffe anhand der zeitlichen Historie.
## Artificial Intelligence (AI / KI)
AI / KI zielt darauf ab menschliches Verhalten durch Verwendung der Gesetze aus der Logiklehre, den Entscheidungsbäumen und den Konditionalverzweigungen zu imitieren. Berühmte Beispiele sind IBM’s Deep Blue (Schachautomatisierung| Schlug im Jahr 1996 den damaligen Weltmeister Garry Kasparov) oder Googles AlphaGo, welches ausschließlich für die Automatisierung des Spiels Go dient, und ebenfalls erfolgreiche Go-Titel-Inhaber schlug. Der Unterschied der beiden Technologien lag darin, dass IBM’s Deep Blue jeden weiteren möglichen Spielzug im Laufe eines Schachspiels „brute-forcte“. Dieser „einfache“ Ansatz war jedoch durch die höhere Komplexität des Spieles Go nicht in dieses übertragbar. Die „Intelligenz“ von Alpha Go liegt in der Art wie das Spiel gelernt wurde. Hierbei wurde ein Reinformen-Algorithmus implementiert, in welchem Alpha-Go lernte Go effizient zu spielen. 
## Machine-Learning (ML)
ML bietet für ein System die Möglichkeit aus bestehenden Daten zu lernen, ohne explizit auf den möglichen Output hin programmiert zu sein. Dabei werden die Vorgehensweise der Algorithmik praktisch implementiert. 
Im Gegensatz zum Deep-Learning kann im Machine-Learning ein Mensch in die Datenanalyse (noch) eingreifen. 
## Deep-Learning (DL)
DL ist die ein Teilbereich des ML. Hierbei werden Muster aus Datensätze mithilfe von Neuronalen Netzwerken extrahiert. (Konkret liegt ein DL-NN vor sobald, ein hidden Layer im System vorliegt => Sprich ein Single-Layer Preceptrton ist noch kein DL, aber sobald wir input, hidden und Output Layer haben liegt ein DL Vor => Identifier für ein DL ist der Hidden-Layer) Neuronale Netze wiederum basieren auf der Funktionsweise des biologischen Nervensystems. Somit kann der Prozess des Lernens automatisiert werden. Neuronale Netze adaptieren die eigenen Parameter (Gewichte) während des Lernvorgangs, dem sogenannten „Trainings“. Diese entstehenden Modelle werden anschließend in der Verwendung Neuronaler Netze für die Prognose verwendet.
 
Der Kern der vorliegenden Arbeit befasst sich mit dem Thema Neuronale Netze und im Speziellen mit Convolutional Neuronal Networks (CNN). CNN ist ein Vertreter des Deep-Learning. Mit diesem Setup bietet sich grundsätzlich die Analyse von Bilddaten an.	
Im praktischen Teil werden zu den Beispiel-Datensätzen MNIST und CIFAR10 entsprechend zunächst Multilayer-Perzeptrone und anschließend CNNs aufgebaut. 
