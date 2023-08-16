## Functions and Arrow-Functions

Funktionen kann man in Javascript mittlerweile auf sehr unterschiedliche Weise definieren. Eine sehr elegante und schlanke Methode sind die sogenannten Arrow-Funktionen, die mit ES 6 eingeführt wurden.

```Javascript
// Funktionen mit function-Keyword

function sum(a,b) {
  return a+b;
}

document.write(sum(2,3));

// Funktionen mit function-Keyword
// Funktionen als Zuweisung
let sum1 = function(a,b) {
  return a+b;
}
document.write('<br>');
document.write(sum1(4,3));

//Funktionen als Arrowfuunctions (seit ES 6)

let sum2=(a,b)=>a+b;

document.write('<br>');
document.write(sum2(4,5));

```

