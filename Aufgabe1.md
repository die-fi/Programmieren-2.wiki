
###Aufgabe 1

Im Laufe des Semesters soll ein einfaches Börsenspiel entwickelt werden, d. h. die "Marktteilnehmer" (Spieler) sollen spekulativ die Möglichkeit haben, durch geschickten Kauf und Verkauf von Aktien ihr Kapital zu vermehren oder "pleite" zu gehen.

Zum "warm werden" nach den langen Semesterferien definieren wir uns erst einmal ein paar grundlegende Klassen.

Erinnern Sie sich bitte daran, dass Sie im 1. Sem. auch schon in der UML modelliert haben und erstellen Sie sich - am besten vor der Codierung - ein Klassendiagramm mit den wichtigsten Attributen, Methoden und Abhängigkeiten. Dieses ist auch zur Abnahme mitzubringen!

Eine Aktie, die gekauft oder verkauft werden kann (`Share`), wird repräsentiert durch einen eindeutigen, unveränderlichen Namen (Siemens, BMW, ...) und einen aktuellen Kurs (in Cent als `long`). Zwei Aktien sollen in Standardweise auf Gleichheit überprüft werden können. Gleichheit sei dann gegeben, wenn sowohl Name als auch Kurs übereinstimmen.

Jeder Mitspieler hat verschiedene Vermögenswerte (`Asset`), ein Geldkonto (`CashAccount`) und ein Aktiendepot. Im Aktiendepot liegen verschiedene (einmal gekaufte) Aktienpakete (`ShareItem`). Jedes Aktienpaket subsummiert genau die gehaltenen Aktien einer Firma. Es wird die Stückzahl und der Gesamteinkaufswert aller dieser Aktien vorgehalten (Teile des Pakets können zu unterschiedlichen Zeiten, bei unterschiedlichem Kurs gekauft worden sein!). Um etwas Vererbung zu üben, sollen die Klassen `CashAccount `und `ShareItem `von einer gemeinsamen `Basisklasse` `Asset` abgeleitet sein. Jedes Asset hat zumindest einen (eindeutigen) Namen und es kann der aktuelle Wert des Assets abgefragt werden (abstrakte Methode?). Versehen Sie die Klassen mit den Methoden, die man braucht, wenn Aktien gekauft oder verkauft werden sollen (zu Lasten bzw. Gunsten des Geldkontos). Der (Ver-)Kaufvorgang als solches wird später implementiert. Es geht hier nur um die dazu benötigte Funktionalität in den Asset-Klassen. Ferner sollen die Klassen je eine `toString()`-Methode haben.  

Realisieren Sie nun auch die Klasse `ShareDepositAccount` für das Aktiendepot. Da wir die Collection-Klassen aus dem API noch nicht kennen (und somit nicht verwenden dürfen!), müssen wir ein Array (mit Resize-Möglichkeit) benutzen, um die Menge der gehaltenen Aktienpakete zu verwalten. Auch hier gilt es, die `ShareDepositAccount` betroffenen Vorgänge auf Grund von Kauf/Verkauf in entsprechenden Methoden zu realisieren. Und, ein gesamtes Depot kann man auch als Asset ansehen, also von der zugehörigen Klasse ableiten. Eine `toString()`-Methode ist auch hier nützlich.

Testen Sie die implementierten Klassen informell in einer `main()`-Methode aus, indem Sie entsprechende Instanzen erzeugen, Methoden aufrufen und sich die Zustände der Objekte zu verschiedenen Zeiten auf dem Bildschirm ausgeben lassen. 