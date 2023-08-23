### Erstellen eines Header-Navigationsmenüs mit Flexbox in JavaScript

Erläuterungen zum grundsätzlichen Umgang mit Flexbox finden Sie hier: [[Flexbox]].

Angenommen eine Webseite hat die  Unterseiten  `index.html`, `neu.html` und `cart.html` und wir möchten zwischen diesen Seiten hin und her navigieren.  Zu diesem Zweck wird oft mit einer **ungeordnete Liste (`<ul>`)** gearbeitet, um die Navigationselemente darzustellen, und **Flexbox**, um das Layout zu gestalten.

#### Schritt 1: HTML-Struktur erstellen

Erstellen Sie in jeder der HTML-Dateien (`index.html`, `neu.html` und `cart.html`) die gleiche Header-Struktur mit einer ungeordneten Liste.
*Wir werden später diese Struktur im Javascript-Code erstellen, damit wir nicht den gleichen Code an drei Stellen stehen haben*


```html
<!-- index.html --> 
<html> 
  <!--  Head-Elemente hier --> 
  <body>   
	  <header>     
		  <nav>       
			  <ul class="navbar">        
			   <li><a href="index.html">Produkte</a></li> 
			   <li><a href="neu.html">Erweitern</a></li>
				<li><a href="cart.html">Warenkorb</a></li> 
			</ul>    
		 </nav>   
		</header>   
		<!-- Weiterer  Seiteninhalt hier -->
	</body> 
</html>
```  

#### Schritt 2: Layout mit Flexbox erstellen

Erstellen Sie eine separate CSS-Datei (z.B. `style.css`) und verwenden Sie Flexbox, um das Layout des Navigationsmenüs zu gestalten:

```css
body {
	padding: 0;   
	margin: 0;
}
.navbar {   
	display: flex;  
	list-style: none;
}  
	 
.navbar li {  
	margin-right: 20px; 
}  

.navbar a {   text-decoration: none;   color: #333;   font-weight: bold; }
```

**Schritt 3: JavaScript für aktiven Link hinzufügen**

Um den aktiven Link im Navigationsmenü zu kennzeichnen, fügen Sie JavaScript hinzu, das die aktuelle Seite erkennt und den entsprechenden Link hervorhebt:

Hierzu binden Sie den Script-Tag ` <script src="script.js"></script>` in allen drei HTML-Dateien am Ende des body-Tags ein. 
**script.js**
```javascript
const currentPath = window.location.pathname.split('/').pop();   const navLinks = document.querySelectorAll('.navbar a');    navLinks.forEach(link => { 
		if (link.getAttribute('href') === currentPath) { 
		      link.classList.add('active');    
		 }   
		}); 
```  

**Schritt 4: Aktiven Link hervorheben**

Passen Sie Ihre CSS-Datei an, um den aktiven Link im Navigationsmenü hervorzuheben:

```css
.navbar a.active {   color: #ff6600; }
```  

Diese css-Anweisung sorgt zusammen mit dem Script dafür, dass der aktive Link automatisch hervorgehoben wird, basierend auf der aktuellen Seite.

#### Impulse zur vertieften Auseinandersetzung

✏️ Der Schritt 3 enthält gleich eine ganze Reihe verwandter Konzepte. 
Nutzen Sie die Suche, AI und/oder den Debugger und analysieren Sie diesen Code so, dass Sie sich möglichst viel erklären können. Formulieren Sie Fragen zu allen Dingen, die Ihnen unklar bleiben. 

✏️ NUn könne nSie weitere Anpassungen wür Ihren Shop vornehmen. Sie können im Header auch noch ein Logo und/oder ein Hintergrundbild erstellen und können auch den Font anpassen.
Für das Logo können Sie mit marign auto arbeiten, wenn das logo ganz links und die Navigationselemente rechtsangeordnet werden sollen. Mit gap können Sie die Abstände zwischen den Items angeben, z.B. so:
```css
  ul {
    display: flex;
    gap: 15px;
  }
  li.logo {
    margin-right: auto;
  }
```




