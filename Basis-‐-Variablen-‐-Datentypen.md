## Variablen und Datentypen
Mit der Aktualisierung von Javascript in 2015 (Ecmascrpt 6) wurden zusätzlich zu **var** zwei weitere **Schlüsselwörter** eingeführt, um Variablen zu deklarieren: **let** und **const**.

Ein guter Weg ist es nun let und const zu nutzen. Diese sorgen dafür, dass in einem Gültigkeitsbereich ein Variablenname nur einmal **deklariert** werden kann, wie man in der Tabelle unten sieht. 

Bei **let** können Variablen später neu zugewiesen werden, während **const** auch die Neuzuweisung verhindert. 


| var               | let               | const                |
|-------------------|-------------------|----------------------|
| var name="Müller" | let name="Müller" | const  name="Müller" |
| var name ="Meier" | ~~let name ="Meier"~~ ❗ | ~~const name ="Meier"~~❗|
| name = "Berger"   | name = "Berger"   | ~~const = "Berger"~~❗     |
| *global scope*           | *block scope* | *block scope* |

Ein weiterer Unterschied ist der **Gültigkeitsbereich** der deklarierten Variable. 

### Übersicht über die Datentypen in Javascript
In JavaScript gibt es einfache und zusammengesetzte Datentypen, die verwendet werden, um verschiedene Arten von Informationen zu speichern. 
#### Einfache Typen
1. **Number (Zahl)**: Dieser Datentyp repräsentiert sowohl Ganzzahlen als auch Fließkommazahlen. Beispiele: 5, 3.14, -10.
Allerdings kann nicht wie in der Mathematik jede beliebige Zahl dargestellt werden, sondern es gibt eine maximal und minimal darstellbare Zahl und auch die Genauigkeit ist begrenzt. 

2. **BigInt**: BigInt ermöglicht die Darstellung von Ganzzahlen, die größer sind als der maximale Wert, den der Datentyp Number darstellen kann.

3. **String (Zeichenkette)**: Zeichenketten repräsentieren z. B: Texte und werden mit einfachen ('') oder doppelten ("") Anführungszeichen umschlossen. Beispiel: "Hallo, Welt!".

4. **Boolean (Wahrheitswert)**: Dieser Datentyp hat nur zwei mögliche Werte: true (wahr) und false (falsch). Er wird für logische Ausdrücke und Bedingungen verwendet.

5. **Null**: Der Wert null repräsentiert die Abwesenheit eines Wertes oder das Fehlen eines Objekts.

6. **Undefined:** Eine Variable, die deklariert, aber nicht initialisiert wurde, hat den Wert undefined, was darauf hinweist, dass der Wert nicht festgelegt wurde.

#### Zusammengesetzte Datentypen

7. **[[Array]] (Array)**: Ein Array ist eine geordnete Liste von Werten. Die Elemente in einem Array können verschiedene Datentypen haben. Arrays werden durch eckige Klammern dargestellt. Beispiel: [1, 2, 3, 4].

8. **[[Object]] (Objekt)**: Objekte sind Sammlungen von Schlüssel-Wert-Paaren. Sie werden mit geschwungenen Klammern definiert. Beispiel: { name: "Max", age: 30 }.



8. **Function (Funktion)**: In JavaScript können Funktionen sowohl als Werte behandelt als auch deklariert werden. Sie ermöglichen es, Codeblöcke auszuführen und können als Argumente an andere Funktionen übergeben werden.

BigInt: BigInt ermöglicht die Darstellung von Ganzzahlen beliebiger Größe, die größer sind als der maximale Wert, den der Datentyp Number darstellen kann.

Diese Datentypen ermöglichen es Entwicklern, unterschiedliche Arten von Informationen in JavaScript zu verarbeiten und zu manipulieren. Oftmals erfolgt die Wahl des richtigen Datentyps je nach dem Verwendungszweck und den Anforderungen des Codes.

>❗ **Wichtig: Die richtige Wahl des Gültigkeitsbereichs**  
> Ein Gültigkeitsbereich sollte immer so klein wie möglich sein. Nur wenn eine Variable von mehreren Funktionen und/oder Blöcken genutzt  
> wird, werden diese außerhalb definiert.

#### ✏️Weitere Hinweise
Variablennamen beginnen immer mit einem Buchstaben. Darauf können dann weitere Buchstaben, Ziffern oder ein Unterstrich folgen. Mit der Kamel-Schreibweise verbessert sich die Lesbarkeit. Z.B. PreisProStück.
Mit englischen Begriffen können Umlaute wie ä, ö und ü vermieden werden.
Let und const begrenzen die Gültigkeit immer auf den zugehörigen Block, in dem die Variable deklariert wurde. Z. B. eine Variable, die innerhalb einer if-Anweisung eingeführt wurde, lässt sich außerhalb nicht verwenden. Der zugehörige Block ist immer durch ein geschweiftes Klammerpaar zu erkennen, das zu der Ebene gehört, in der die Variable deklariert wurde. 
