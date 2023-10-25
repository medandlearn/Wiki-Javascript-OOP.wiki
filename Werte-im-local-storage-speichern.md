## Speichern im LocalStorage

```javascript
// Überprüfen, ob der Local Storage leer ist
if (localStorage.getItem('Produkte') === null) {
    // Wenn leer, erstelle drei Lebensmittelartikel und speichere sie im Local Storage
    const produkt1 = new Artikel(1, 'Produkt 1', 'Beschreibung 1', 10.99);
    const produkt2 = new Artikel(2, 'Produkt 2', 'Beschreibung 2', 15.49);
    const produkt3 = new Artikel(3, 'Produkt 3', 'Beschreibung 3', 7.99);

    const produkte = [produkt1, produkt2, produkt3];

    // Produkte im Local Storage speichern
    localStorage.setItem('Produkte', JSON.stringify(produkte));
}
```


