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
Let und const begrenzen die Gültigkeit immer auf den zugehörigen Block, in dem die Variable deklariert wurde. Z. B. eine Variable, die innerhalb einer if-Anweisung eingeführt wurde, lässt sich außerhalb nicht verwenden. Der zugehörige Block ist immer durch ein geschweiftes Klammerpaar zu erkennen, das zu der Ebene gehört, in der die Variable deklariert wurde. 
