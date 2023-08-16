# Objekte erstellen und ändern

In JavaScript sind Objekte eine Möglichkeit, Daten zu strukturieren und zu organisieren. Sie ermöglichen es, verwandte Informationen und Eigenschaften in einer einzigen Einheit zu speichern. Wollen wir zum Beispiel Produkte auf einer Produktseite anzeigen, so interessiern uns immer dieselben Eigenschaften, z. B. ArtikelId, Beschreibung und Preis.

**Schritt 1: Objekte erstellen**

Um ein Objekt in JavaScript zu erstellen, verwenden wir geschwungene Klammern `{}` und definieren darin die Eigenschaften und Werte des Objekts. Hier sind zwei Beispiele für Produktobjekte:

```javascript 
// Produkt 1 
const produkt1 = {   
	ArtikelId: 1,   
	Beschreibung: "T-Shirt",   
	Preis: 19.99 }; 
// Produkt 2 
const produkt2 = {   
	ArtikelId: 2,   
	Beschreibung: "Jeans",   
	Preis: 49.99 };
```  


**Schritt 2: Auf Objekteigenschaften zugreifen**

Um auf die Eigenschaften eines Objekts zuzugreifen, verwenden wir den den **Punkt-Operator** (`.`) der zwischen den Namen des Objekts und seiner Eigenschaft gesetzt wird. 

```javascript
console.log(produkt1.ArtikelId);     // Ausgabe: 1
console.log(produkt1.Beschreibung);  // Ausgabe: T-Shirt 
console.log(produkt1.Preis);         // Ausgabe: 19.99  
console.log(produkt2.ArtikelId);     // Ausgabe: 2 
console.log(produkt2.Beschreibung);  // Ausgabe: Jeans 
console.log(produkt2.Preis);         // Ausgabe: 49.99`
```  



**Schritt 3: Objekteigenschaften aktualisieren**

Sie können die Werte der Eigenschaften eines Objekts aktualisieren, indem Sie einfach die Eigenschaft erneut zuweisen:

```javascript
produkt1.Preis = 24.99; console.log(produkt1.Preis); // Ausgabe: 24.99
```


#### Anmerkung:
- Eigenschaftswerte können auch selbst wieder Objekte sein.
- Objekte sind eine leistungsstarke Möglichkeit, Daten zu organisieren und strukturierte Informationen in JavaScript zu verarbeiten.
- Wenn Objekte immer denselben Aufbau haben, kann man diesen gleichartigen Aufbau beschreiben, ähnlich einer Dokumentenvorlage, die immer für den gleichen Aufbau z.B. eines Berichts sorgt. Solche Objektvorlagen heißen [[Klassen]] 