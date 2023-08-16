# Klassen 
Klassen sind ein fundamentales Konzept in der objektorientierten Programmierung (OOP), das dazu dient, Daten und Verhalten zu organisieren. Sie fungieren als Blaupause für die Erstellung von Objekten, die ähnliche Eigenschaften und Verhaltensweisen teilen. Klassen ermöglichen es, den Code in logische Einheiten zu strukturieren und die Wiederverwendbarkeit von Code zu fördern.

### Klassenaufbau

1. **Attribute (Eigenschaften):** Klassen definieren Attribute, die die Objekte beschreiben. Zum Beispiel kann eine Klasse "Auto" Attribute wie "Farbe", "Marke" und "PS" haben.
    
2. **Methoden (Verhalten):** Klassen definieren Methoden, um die Aktionen oder Verhaltensweisen eines Objekts zu beschreiben. Diese Methoden sind Funktionen, die auf die Attribute und Daten der Klasse zugreifen können. In der Klasse "Auto" könnten Methoden wie "Starten" und "Bremsen" definiert sein.
    
3. **Konstruktoren:** Konstruktoren sind sprezielle Methoden, die zum Erstellen eines neuen Objekts aufgerufen werden. Ein Konstruktor initialisiert die Attribute eines Objekts mit den übergebenen Werten. 

#### Beispiel einer Klasse

Nehmen wir an, wir wollen in einer Anwendung Artikel beschreiben mit den Attributen ArtikelId, Beschreibung und Preis. Außerdem soll es eine Methode geben, die den Bruttppreis berechnet.

```javascript
// article.js
class Produkt {   
constructor(ArtikelId, Beschreibung, Preis) {    
	this.ArtikelId = ArtikelId;     
	this.Beschreibung = Beschreibung;     
	this.#preis = Preis; // Privates Preisfeld   
}   

get preis() {
	return this.#preis; 
}

bruttoPreis(mwStSatz) {     
	const nettoPreis = this.#preis;    
	const brutto = nettoPreis * (1 + mwStSatz / 100);    
	return brutto;   
	} 
}  
	
// Export der Klasse für die Verwendung in anderen Dateien 
export default Produkt;
```  
Mit dieser Klasse können wir nun Objekte erstellen, die Artikel darstellen.

```javascript
import Produkt from './product.js'; 
// Stellen Sie sicher, dass der Pfad korrekt ist 
// Artikelobjekte erstellen  
const artikel1 = new Produkt(1, 'T-Shirt', 19.99); 
const artikel2 = new Produkt(2, 'Jeans', 49.99); 
// Bruttopreis berechnen für Artikel 1 
const mwStSatz = 19; // Mehrwertsteuersatz in Prozent 
const brutto1 = artikel1.bruttoPreis(mwStSatz); 
// Bruttopreis berechnen für Artikel 2 
const brutto2 = artikel2.bruttoPreis(mwStSatz); 
console.log(`Der Bruttopreis für ${artikel1.Beschreibung} beträgt ${brutto1.toFixed(2)} Euro.`); 
console.log(`Der Bruttopreis für ${artikel2.Beschreibung} beträgt ${brutto2.toFixed(2)} Euro.`);
```  

Klassen ermöglichen es, ähnliche Objekte in einem Programm zu modellieren und zu organisieren. Sie erleichtern die Wartung, Erweiterung und Wiederverwendbarkeit von Code, indem sie Daten und Verhalten in einer logischen Einheit zusammenfassen.