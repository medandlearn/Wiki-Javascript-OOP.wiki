Auf ein HTML-Dokument zuzugreifen, um Elemente zu manipulieren:

Zunächst ein Beispiel, welches häufig vorkommt. Auf das Klicken eines Buttons soll im Code reagiert werden. 
Hierzu muss das Script den Button "kennen". Hierzu wird die DOM-Schnittstelle verwendet. 

```html
<!DOCTYPE html>
<html>
<head>
	<title>Uhrenshop</title>
</head>
<body>
	<h1>Uhrenshop</h1>
	<button id="newProductButton">Neues Produkt anzeigen</button>
	<script src="script.js"></script>
</body>
</html>
```

```js
document.getElementById("newProductButton").addEventListener("click", showNewProduct);

function showNewProduct() {
	var newProduct = document.createElement("div");
	newProduct.innerHTML = "Hier ist das neue Produkt!";
	document.body.appendChild(newProduct);
}
```





* `document.getElementById`: Gibt das Element mit der angegebenen ID zurück.
* `document.SelectByClass`: Gibt eine Liste von Elementen zurück, die der angegebenen Klasse entsprechen.
* `document.createElement`: Erstellt ein neues Element.
* `parentNode`: Gibt das Elternelement des angegebenen Elements zurück.
* `parentNode.querySelector`: Gibt das erste Element zurück, das dem angegebenen Selektor entspricht und ein Kind des angegebenen Elternelements ist.
* `childNode`: Gibt das erste Kind des angegebenen Elements zurück.
* `getAttribute`: Gibt den Wert des angegebenen Attributs zurück.ument.SelectByClass`: Gibt  wir schon hocument.createElement`: Erstellt ein neues Element.
* `parentNode`: Gibt das Elternelement des angegebenen Elements zurück.
* `parentNode.querySelector`: Gibt das erste Element zurück, das dem angegebenen Selektor entspricht und ein Kind des angegebenen Elternelements ist.
* `childNode`: Gibt das erste Kind des angegebenen Elements zurück.
* `getAttribute`: Gibt den Wert des angegebenen Attributs zurück.