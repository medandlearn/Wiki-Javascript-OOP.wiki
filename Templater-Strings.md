### Templater-Strings
```js
let anrede = 'Frau'
let vorname = 'Andrea'
let nachname = 'Branco'
// Alte Form strings zu bilden
console.log('Sehr geehrte '+anrede+' '+vorname+' '+nachname)
//Nachteil: unübersichtlich sperrig

// Neu seit ES6: Template strings mit Back-Tics
console.log(`Sehr geehrte ${anrede} ${vorname} ${nachname}`)
// liefert dasselbe Ergebnis
```
Die Backtics findet sich bei Windows-Tastaturen oben rechts neben der Rückwärtstaste:  

![Schaubild für den Backtic auf der Tastatur](https://github.com/medandlearn/Wiki-Javascript-OOP/blob/main/images/14-08-2023_08-43-46.png)

Bei dem neuen Weg mit Hilfe von Backticks (Templater-String) ist es leicht und übersichtlich vorgegeben Texte und dynamische Werte aus Variablen zu kombinieren. Ein weiterer wichtiger Vorteil ist, dass ein Sting über mehrere Zeilen eingegeben werden kann. Auch das Formatieren der Ausgabe von Werten kann hier integriert werden (Datum, Zeit, Währung, lokale Anpassungen)
Werte die aus einer Variablen übernommen werden, werden durch geschweifte Klammern gekennzeichnet, denen ein Dollar-Zeichen vorangestellt wird. 