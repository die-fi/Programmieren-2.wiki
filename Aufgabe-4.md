###Aufgabe 4

Jetzt geht es darum das Börsenspiel auch spielbar zu machen, d. h. Benutzereingaben und Antworten des Programms mit unseren bisherigen Mitteln zu realisieren.

**1. Teil: Eine strukturierte Steuerung über Shell-Kommandos**

Bereits im letzten Semester wurde eine kommandozeilen-orientierte Steuerung eines Programms entwickelt (Editor-Aufgabe!). Vielleicht hat es jemand nicht erwarten können, dies auch schon für das Börsenspiel zu tun (dann vermutlich per Copy-And-Paste vom Editor ausgehend und Anpassung). Nun wollen wir das Thema gemeinsam mit ein paar gründlicheren Überlegungen angehen, um zum Schluss eine möglichst saubere, eventuell sogar wiederverwendbare Lösung zu finden (Das nächste Programm braucht vielleicht wieder eine Konsolen-Steuerung und da hätten wir statt Copy-And-Paste und mühselige Anpassung gerne einfach ein Import, oder so ähnlich).

Wir beginnen die Überlegungen mit der naheliegenden Frage: Was ist denn immer (fast) dasselbe, wenn so eine Konsolensteuerung entwickelt wird?
Im Groben: Kommandozeile einlesen, das zugehörige Kommando ermitteln, die Syntax der Parameter prüfen (Validierung) und von der String-Repräsentation auf die im Backend gebrauchten Datentypen umwandeln (Konvertierung).
Als erstes stellt sich somit die Frage, wie diese Syntax-orientierten Aufgaben in einen (allgemeinen) CommandScanner ausgelagert werden könnten. Welche Kommandos es für eine Anwendung geben soll, wieviele Parameter jedes davon hat und welchen Typ diese haben sollen, will man dabei möglichst nicht irgendwo im Anweisungsteil verstecken (schlecht wartbar!), sondern (deklarativ) in einer Tabelle ablegen. Da wir Excel- und sonstige Dateien mit Java noch nicht lesen können, soll dies übersichtlich in einer Quellcode-Datei passieren, etwa so für den Anwendungsfall Börsenspiel:

`HELP         ("help", "  * list all commands"),`  
`EXIT         ("exit", "  * exit program"),`  
`CREATEPLAYER ("crp",  "<name> * create a new player by name", String.class),`  
`BUYSHARE     ("bs",  "<playername> <sharename> <amount> * buy that amount of shares", String.class, String.class, int.class),`  
`...`  

Man sieht, in der ersten Spalte steht eine Art Identifizierer, in der zweiten der Kommandoname, so wie er vom Anwender eingegeben wird, in der dritten ein erläuternder Hilfstext für das Kommando und in den weiteren Spalten die Typen der Kommando-Parameter (als Java-Metaobjekte).

Wer hat es (nicht) erkannt? Die Schreibweise in dieser Tabelle erklärt sich daraus, dass die Zeilen als Deklarationen der Werte eines Aufzählungstyps angesehen werden können (mit den zugehörigen Konstruktoraufrufen). Definieren Sie solch ein enum, in dem diese und weiter Definitionen stehen können, also die entsprechenden Daten vorgehalten werden.

Um die Eingaben des Benutzers validieren zu können, also entscheiden zu können, welches Kommando der Benutzer ausgewählt hat, ist es nötig dem CommandScanner die Liste der erlaubten Kommandos zu übergeben. Dazu wäre das Enum an sich gut geeignet, würde aber damit den CommandScanner auf den einzigen Anwendungsfall festlegen. Um das allgemeiner zu gestalten, führen wir ein Interface CommandTypeInfo ein, das die entsprechenden Zugriffsmethoden definiert und je nach Anwendungsfall verschieden implementiert werden kann. An den CommandScanner soll (für die erlaubten Kommandos) ein Array von CommandTypeInfo-Objekten übergeben werden.

Diese und die nachfolgenden Ausführungen werden durch folgendes Diagramm illustriert (nicht vollständig!).

UIa

Zurückliefern soll der CommandScanner neben der Aussage, welches Kommando eingegeben wurde auch die Liste der vom Benutzer eingegebenen Parameter zum Kommando (schon mit dem richtigen Typ für den nachfolgenden Methodenaufruf) , also bei BUYSHARE den Namen des Käufers (als String), den Namen der Aktie (als String) und die Anzahl (als Integer). Dazu stellt der Aufrufer ein Objekt vom Typ CommandDescriptor zur Verfügung, in den der Scanner seine Erkenntnisse per Setter-Methoden eintragen kann. Die Implementierung des Scanners ist "straight forward", sprich nur Fleißarbeit.

Der grobe Rahmen (main loop) in der process()-Methode des StockGameCommandProcessor (als Zentrum des kommanozeilenorientierten UI) könnte also so aussehen.

 CommandScanner commandScanner = new CommandScanner(StockGameCommandType.values(), shellReader);
        
 while (true) { // the loop over all commands with one input line for every command
     ...
     CommandDescriptor commandDescriptor = new CommandDescriptor();
     ...
     commandScanner.inputLine2CommandDescriptor(commandDescriptor);
     ...         

     Object[] params = commandDescriptor.getParams();

     StockGameCommandType commandType = (StockGameCommandType)commandDescriptor.getCommandType();
     switch (commandType) {
        case EXIT: { ... }
        case HELP: { ... }
        case CREATEPLAYER: {
     ... 

Die Fälle im CommandProcessor sind durch entsprechende Code-Blöcke (ggf. mit Aufrufen an den AccountManager) zu realisieren. Achten Sie dabei darauf, dass die "Reaktionen" des Programms sinnvoll in der Konsole ausgegeben werden, insbesondere sollten die Fehlerfälle sauber in Ihrem UI (User Inferface) abgehandelt werden. In den Kern-Klassen wie AccountManagerImpl, Player etc. sollte kein UI-Code "vergraben" sein, insbes. sollten auch alle Ausgaben mit System.out.println() daraus verschwinden.

Die Implementierung der Kommandos help und exit sollte evident sein.

Noch ein paar ergänzende Bemerkungen:

    Dem CommandScanner wird nur ein Array von CommandInfos übergeben. Dieses muss nicht notwendig aus einer enum hervorgehen. (Allgemeinheit).
    Klassen, die nicht spezifisch für den Anwendungsfall Börsenspiel sind, sollten auch in entsprechenden allgemeinen Packages abgelegt werden.
    Für die einzelnen Parameter könnten neben dem Typ auch noch weitere Vorgaben in Form eines regulären Ausdrucks gefordert werden.
    Bisher sind alle Kommandoparameter obligatorisch. Wie könnte man mit optionalen Parametern verfahren?

2. Teil: Mapping von Kommandos auf Methodenaufrufe durch Introspection und Reflection

Wir haben im 1. Teil nun eine Lösung gefunden, die ein Stück Wiederverwendbarkeit beinhaltet und per Verwendung eines Enums die Kommandos schön in einem Päckchen verschnürt.
Aber wenn wir uns jetzt einmal kurz zurücklehnen und aus der Sicht des OOP-Experten unser Werk betrachten, irritiert uns vielleicht doch das mit der Zahl der Kommandos ausufernde switch-Konstrukt, bei dem in den meisten Fällen ein Kommando auf einen Methodenaufruf in AccountManager abgebildet wird. Zudem müssen wir bei jedem neuen Kommando mind. an zwei Stellen anpacken, beim enum selbst und im switch. Jetzt wird uns richtig unwohl, wenn wir daran denken, dass wir solchen Code bei der Abnahme verteidigen sollen. Die Lösung bei solchen Gewissensbissen findet sich ja meist beim Erinnern an eine der letzten Vorlesungen (oder etwa nicht?). Klar, Methoden, hieß es da, können auch dynamisch aufgerufen werden, wenn man den Namen als String (und ein paar weitere Infos) vorliegen hat. Könnten wir nicht die Aufzählung so gestalten, dass entweder der jeweilige Enum-Value oder ein Attribut im Enum den Methoden-Namen darstellt? Verarbeiten Sie diese Erkenntnisse in Richtung einer Verbesserung des Command-Processors.

Alternativ können Sie auch in folgender Art und Weise eine verbesserte Implementierung erreichen, die Reflection vermeidet: Jedes CommandTypeInfo-Objekt besitzt eine execute()-Methode mit geeigneter Parameterliste, die den zum Kommando gehörigen Methodenaufruf auf dem Zielobjekt ausführt (Ob dann der Name CommandTypeInfo noch gerechtfertigt wäre, sei dahingestellt)
3. Teil: Introspection und Reflection in voller Schönheit

Dieser Teil ist freiwillig. Wer am Ende des Sem. zum "oberen Drittel" hinsichtlich Programmierkenntnisse gehören will, sollte sich aber frohgemut auch hier an die Arbeit machen.

Wir analysieren weiter in Richtung Allgemeinheit, Eleganz und Vermeidung von Redundanz.

Zunächst was ist redundant?
Die meisten der Kommandos entstehen daraus, dass man nachsieht, was in dem Interface AccountManager an Methoden (mit welchen Parametern) angeboten wird. Diese Info muss mühselig auf das enum übertragen werden. Das könnten wir mit Introspection doch auch programmatisch machen. Eine Möglichkeit besteht also darin, dass wir (entlang der Vorgehensweise in SourceReconstruct, siehe Vorlesung, aha wieder mal!) den Source-Code für das enum auf Basis der Informationen im Interface erzeugen, compilieren und wie in Teil 1 und 2 weiterverfahren.

Dazu zwei Einwände:

    Unser Konzept mit den Interfaces ist schon so angelegt, dass wir den Zwischen-Code (sprich Enum) einsparen und alles im Hauptspeicher machen können sollten (Enums haben wir ja jetzt schon geübt, grins!)
    Zum anderen: Wo kriegen wir den Kommandonamen (Methodenname ist wohl zu unpraktisch) und den Hilfetext pro Kommando her?

Punkt 2 können wir erneut per Erinnerung an die Vorlesung lösen. Wir führen eine Annotation AsCommand ein (mit entsprechenden Attributen), die dazu dient, (selektiv) Methoden in einem (beliebigen!) Interface als "Soll ein Shell-Kommando werden" zu markieren. Nach dem Instanziieren des UniversalCommandProcessor sollen für das übergebene Interface die annotierten Methoden ermittelt und daraus das Array von CommandType (verfügbare Kommandos) erstellt werden (Methode gatherCommandTypeInfoObjects()) . Man beachte, dass CommandTypeInfo jetzt sowohl ein Target- als auch Method-Objekt vorhält.

Wieder einmal dient ein Klassendiagramm zur Illustration des Textes.

Klassen Reflection

Hinsichtlich Ausführung des Kommandos werden wir radikal (nix mehr spezielle Kommandos und switch): Wir fordern von einem universellen Kommando (welches auch immer es sei) selbst ein, dass es sich ausführen können soll, indem es das Interface Executable, also die Methode execute() implementieren muss. Die Main-Loop in UniversalCommandProcessor sieht somit in etwa folgendermaßen aus:

 CommandScanner commandScanner = new CommandScanner(commandTypeInfos, shellReader);
        
 while (true) { // die Schleife über alle Kommandos, jeweils ein Durchlauf pro Eingabezeile
     ...
     Command command = new Command();
     ...
     commandScanner.inputLine2CommandDescriptor(command);
     ...        

     Object result = command.execute();
     ...

Nach getaner Arbeit wieder einmal zurücklehnen, dieses Mal genüsslich:
Wir haben im Infrastruktur-Code unserer UI alle Abhängigkeiten zum konkreten Anwendungsfall Börsenspiel beseitigt. Allein der Launcher "stöpselt" alles zusammen. Die nächste Anwendung, die auch eine Kommandozeileneingabe braucht, kann ruhig kommen.
Ist das jetzt nicht eine imposante Vereinfachung gegenüber den Lösungen in Teil 1 und 2?
4. Teil: Auf zum Zocken

Der Rahmen steht. Jetzt sollte es Sie in den Fingern jucken, endlich einen Reibach an der Börse zu machen.

Implementieren Sie alle Anwendungsfälle, die man dafür braucht, z. B.

    Spieler registrieren,
    Aktuelles Vermögen abfragen,
    Aktien kaufen und verkaufen,
    Nachsehen, ob man beim Verkauf von Aktien im Bestand gegenüber dem Kauf Gewinn machen würde,

Wer den 3. Teil bearbeitet hat, wird sich bei jeder neuen Aktion darüber freuen, wie einfach es ist, das zugehörige UI-Kommando hinzuzufügen.
5. Teil: High-Speed-Trading

Mit der Zeit wird es Ihnen vielleicht zu aufwendig, durch "händische Eingabe" von Kauf- und Verkauf-Aufträgen reicher zu werden.

Schaffen Sie die Möglichkeit, den Computer für sich arbeiten (sprich Geld verdienen) zu lassen, indem Sie einem Spieler (natürlich per UI-Kommando) einen Agenten zuordnen können, der in Abwesenheit des Spielers eigenständig Aktien kauft und verkauft. Dazu ist natürlich ein geeigneter Algorithmus zu implementieren. Hier können Sie sich nach Lust und Laune austoben. Minimalanforderung ist, dass Ihr Agent zumindest solange eventuell "wirr" Aktien kauft und verkauft, bis Sie pleite sind.

Denken Sie in dem Kontext daran, dass wir in Aufgabe 3 schon einen Timer eingeführt haben, der auch Ihren Agenten antreiben kann.

 

Wie immer gilt: Bitte Klassendiagramm von Ihrem bisher erreichten Stand bereit halten!

 


Abnahme: i. d. R. am 27 . 4., spätestens am 4. 5.! 