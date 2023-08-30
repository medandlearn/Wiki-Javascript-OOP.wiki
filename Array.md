## Arraymethoden
Angenommen, wir haben das oben genannte Array `articles`:

```js
const articles = [     {   
	artId: 'a10010', 
	prodName: 'airSole', 
	description: 'Sportschuh AirSole',         
	price: 149   
	  },     
	  {         
	  artId: 'a10020',         
	  prodName: 'airStride',         
	  description: 'Sportschuh AirStride',         
	  price: 169     },     
	  {         
	  artId: 'a10030', 
	   prodName: 'flexNew', 
	   description: 'Sportschuh FlexNew', 
	   price: 179,    
	} ];`
```

### 1. **Zugriff auf Array-Elemente:**
    
   Auf die Elemente eines Arrays kann man über die Position im Array den sogenannten  Index zugreifen. Der Index beginnt bei 0 für das erste Element.
    
    ```js
    const firstArticle = articles[0]; console.log(firstArticle); 
    // Ausgabe: { artId: 'a10010', prodName: 'airSole', description: 'Sportschuh AirSole', price: 149 }`
    ```
    
    
### 2. **Ermitteln der Länge des Arrays:**
    
    Die Länge eines Arrays kannst mit der `length`-Eigenschaft ermittelt werden.
    
```js

   const arrayLength = articles.length; console.log(arrayLength); // Ausgabe: 3`
   ```

  
### 3. **`forEach`-Funktion:**
    Die `forEach`-Funktion führt eine übergebene Funktion für jedes Element im Array aus.
    ```js
    articles.forEach(article => {     console.log(article.prodName); }); // Ausgabe: // airSole // airStride // flexNew`
    ```
### 4. **`map`-Funktion:**
    Die `map`-Funktion erstellt ein neues Array, indem sie eine übergebene Funktion auf jedes Element anwendet und das Ergebnis speichert. D.h. das Array wird  gemäß der übergebenen Funktion in ein neues Array **transformiert** . Dabei bleibt die ursprüngliche Länge erhalten.
    ```js
    const productNames = articles.map(article => {
    return article.prodName
    });
    console.log(productNames); 
    // Ausgabe: [ 'airSole', 'airStride', 'flexNew' ]`
    ```

##### ✏️ ToDo 1
Schreibe den Beispielcode so um, dass stattdessen nur die Preise ausgegeben werden. Diese sollen jedoch um 5% erhöht werden gegenüber den Ausgangswerten. 
    
### 5. **`reduce`-Funktion:**
   Die `reduce`-Funktion reduziert ein Array auf einen einzelnen Wert, indem sie eine Funktion auf jedes Element anwendet, so dass ein Gesamtergebnis entsteht. (Kumulationsfunktion). Der erste Parameter steht immer für den bereits schon akkumulierten Wert und das zweite Argument für das jeweils aktuelle Arrayelement (current). Nach der Funktion wird noch der Startwert übergeben (hier im Beispiel ist er 0).
    
   ```js
   const totalPrice = articles.reduce((total, article) => {
return total + article.price
}, 0);
   console.log(totalPrice); 
   // Ausgabe: 497
   ```


    
### 6. **`filter`-Funktion:**
    
    Die `filter`-Funktion erstellt ein neues Array, das nur die Elemente enthält, die eine gegebene Bedingung erfüllen. D.h. die hier übergebene Funktion ist ein Testausdruck, der entweder *true* oder *false* zurückgibt. Das neue Array enthält nur diejenigen Elemente des ursprünglichen Arrays, die diesen Test bestehen. 

    
    ```js
    const expensiveArticles = articles.filter(article => {
return article.price > 160
});
    console.log(expensiveArticles); 
    // Ausgabe: 
    // [ 
    //     { artId: 'a10020', prodName: 'airStride', description: 'Sportschuh AirStride', price: 169 }, 
    //     { artId: 'a10030', prodName: 'flexNew', description: 'Sportschuh FlexNew', price: 179 } // ]`
    ```

##### ✏️ ToDo 2
Man kann auch mehrere Arrayfunktionen hintereinanderschalten. Versuchen Sie für alle Artikel die unter 160 EUR liegen, den Preis um 6% zu erhöhen. 

##### ✏️ ToDo 3
Aus dem Video zu Arrays aus der IsLearning-Plattform kennen Sie noch die Funktionen pop, push und splice. Bitte beschreiben Sie analog zu den oberen Funktionen auf, was diese leisten und geben Sie jeweils ein illustrierendes Beispiel an. 

##### ✏️ ToDo 4
Übertragen Sie das hier gelernte auf Ihr eigenes Produkt. Erfassen Sie mindestens drei Beispielprodukte aus Ihrem Shop in einem Array, wobei Sie die Eigenschaften verwenden, auf die Sie später auch zurückgreifen möchten. 
Überlegen Sie sich Fragestellungen, die Sie untersuchen könnten, die Sie mit Hilfe der bisher gelernten Mittel bearbeiten können. Stellen Sie sich darauf ein, ein Beispiel zu präsentieren. 