Mit Kontrollstrukturen wird der Programmablauf über Wiederholungen und Verzweigungen gesteuert.

# Wiederholungen
Schleifen (_loops_) erlauben, Listen effizient abzuarbeiten. Beim sogenannten Iterieren wird eine bestimmte Operation **für jedes Element in einer Liste einmal** ausgeführt.

```python
liste = [1, 2, 3, 4, 5]
for zahl in liste:
    quadratzahl = zahl ** 2
    print(quadratzahl)
```

Im Beispiel wird bei jedem Schleifendurchlauf die Quadratzahl der aktuellen Zahl berechnet und angezeigt, bis alle Zahlen aus der Liste einmal an der Reihe waren.  

***
_Den eingerückten Codeabschnitt nennt man **Anweisungsblock**. Dieser ist immer genau **vier Leerschläge** eingerückt._  
_Python ist hier sehr strikt und verzeiht es nicht, wenn diese Regel nicht eingehalten wird. Zum Glück unterstützt uns hier die IDE._
***

## `for`-Schleifen
Das Beispiel oben nennt man `for`-Schleife, da der Schleifendurchlauf **für eine bestimmte Anzahl Elemente** ausgeführt wird.  
Die Anzahl Elemente ergibt sich aus der Listenlänge.

> **Übung: `for`-Schleife**  
> `summe.py`
>
> Berechne mit einer `for`-Schleife die Summe der Elemente in der Liste `[1, 2, 3, 4, 5, 6]`.  
>
> _Tipp_:  
> Innerhalb eines Anweisungsblocks können wir auf Variablen von ausserhalb des Blocks zugreifen und diese verändern. Dazu wird eine Variable vor dem Block initialisiert (z.B. `summe = 0`) und dieser Wert bei jedem Schleifendurchlauf um die aktuelle Zahl erhöht.

## `while`-Schleife
Häufig gibt es auch den Fall, dass wir zu Beginn nicht genau wissen, wie oft eine Anweisung ausgeführt werden soll. Die Anzahl Durchläufe hängt dann von einer Bedingung ab.

```python
zahl = 1
while zahl <= 10:
    print(zahl)
    zahl += 0.0123456
print("Schleife fertig")
```

Eine `while`-Schleife wird ausgeführt, **solange eine Bedingung erfüllt ist**. Danach geht es im Skript ausserhalb des Anweisungsblocks weiter.

***
_`while`-Schleifen sind sehr anfällig für Programmierfehler. Wenn nämlich das Abbruchkriterium fehlt, bleibt das Skript im Block gefangen und befindet sich in einer Endlos-Schleife.  
Abgebrochen werden kann eine Endlos-Schleife mit `Ctrl+C`._
***

# Verzweigungen
Die Prüfung, ob eine Bedingung erfüllt ist oder nicht, ist einer der wichtigsten Mechanismen bei der Programmierung. Damit werden die Weichen gestellt, was das Programm unter gewissen Umständen tun soll.  

Verzweigungen werden mit `if`, `elif` und `else` gesteuert. Es ist erlaubt, dass `if` alleine steht und keine weiteren Prüfungen stattfinden sollen. Beliebig viele alternative Bedingungen können mit `elif` geprüft werden. Falls bis dahin noch keine der Bedingungen erfüllt wurde, wird der Anweisungsblock nach `else` ausgeführt. 
```python
for zahl in range(10):
    if zahl == 3:
        print(zahl, "juhee, drei")
    elif zahl == 7:
        print(zahl, "yepee, sieben")
    elif zahl == 9:
        print(zahl, "yes, neun")
    else:
        print(zahl, "eine andere Zahl")
```

`range(10)` ist eine Kurzschreibweise für eine Liste `[0,1,2,3,4,5,6,7,8,9]`. Auch hier gilt wieder: Die Nummerierung beginnt bei `0`, dafür ist die `10` nicht inklusive.  
Im Gegensatz zur Initialisierung einer Variablen `=` besteht der Vergleichsoperator aus zwei Gleichheitszeichen `==`.

# Vergleichsoperatoren
Neben dem ist-gleich-Operator gibt es zahlreiche weitere Vergleichsoperatoren:  

| Operator | Bedeutung | Beispiel |
| :---: | :---: | :---: |
| `==` | ist gleich | `"a" == "b"` |
| `!=` | ist ungleich | `"a" == "b"` |
| `<` | ist kleiner als | `1 < 2` |
| `<=` | ist kleiner gleich | `2 <= 2` |
| `>` | ist grösser als | `1 > 2` |
| `>=` | ist grösser gleich | `4 >= 3` |
| `in` | ist in einer Collection enthalten | `"e" in "Hello"`<br>`7 in range(10)`<br>`"a" in ["b","c","d"]`

Das Resultat eines Vergleichs ist immer entweder `True` oder `False`. Diese Booleans sind im Code häufig nicht direkt als solche ersichtlich, sondern verstecken sich hinter der eigentlichen Expression.

Artverwandt sind spezielle Funktionen, die als Resultat einen Boolean zurückgeben:

| Funktion | Bedeutung | Beispiel |
| :---: | :---: | :---: |
| `.startswith()` | String beginnt mit | `"Hello".startswith("h")` |
| `.endswith()` | String endet mit | `"World".endwith("d")` |
	
Die verschiedenen Vergleichsoperatoren lassen sich beliebig kombinieren oder negieren. Dazu werden die Befehle `and`, `or` und `not` verwendet. Einzelne Bedingungen können mit Klammern gruppiert werden.

Bei einer Kombination von Schleifen und Bedingungen kann der Schleifendurchlauf mit dem Befehl `break` aktiv unterbrochen werden.  

```python
zahl = 1
while zahl <= 10:
    print(zahl)
    if zahl == 5:
        print("Abbruchkriterium erfuellt")
        break
    zahl += 1
print("Schleife fertig")
```

Artverwandt ist der Befehl `continue`. Damit werden allfällige restliche Befehle im Anweisungsblock übersprungen, und die Schleife startet mit dem nächsten Element von vorne neu.  

