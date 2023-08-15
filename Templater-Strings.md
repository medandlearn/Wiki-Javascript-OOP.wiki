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

Bei dem neuen Weg mit Hilfe von Backticks (Templater-String) ist es leicht und übersichtlich vorgegeben Texte und dynamische Werte aus Variablen zu kombinieren. Ein weiterer wichtiger Vorteil ist, dass ein Sting über mehrere Zeilen eingegeben werden kann. Auch das Formatieren der Ausgabe von Werten kann hier integriert werden (Datum, Zeit, Währung, lokale Anpassungen)
Werte die aus einer Variablen übernommen werden, werden durch geschweifte Klammern gekennzeichnet, denen ein Dollar-Zeichen vorangestellt wird. 