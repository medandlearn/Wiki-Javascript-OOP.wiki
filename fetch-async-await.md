### Einleitung

Nun werden wir uns mit einem zentralen Konzept der modernen JavaScript-Programmierung beschäftigen: **Asynchrone Programmierung**. Wir werden lernen, wie man die `fetch`-Methode und das `async`/`await`-Konstrukt verwendet, um auf Daten von einer öffentlichen API (public API) zuzugreifen. Zudem werden wir die Vorteile dieser modernen Technik gegenüber älteren Methoden wie der Verwendung von `Promises` und verketteten `.then`-Anweisungen aufzeigen.

### Was ist asynchrone Programmierung?

In JavaScript läuft der Code normalerweise von oben nach unten (synchron), Befehl für Befehl. Das funktioniert gut, solange alle Befehle sofortige Antworten liefern. Aber was passiert, wenn ein Befehl einige Zeit benötigt, wie zum Beispiel beim Abrufen von Daten aus dem Internet? Hier kommt die asynchrone Programmierung ins Spiel. Sie erlaubt es uns, solche "langsameren" Aufgaben auszuführen, ohne den restlichen Code zu blockieren oder fehlerhafte DInge zu produzieren, weil die schnelleren Code-Anweisungen vor der vollständigen Erledigung der Aufgabe ausgeführt werden sollen, obwohl man hier dann die Ergebnisse bräuchte. 

### Die `fetch`-Methode

Die `fetch`-Methode ist eine moderne Art, um [[HTTP]]-Anfragen durchzuführen. Sie ermöglicht es uns, Daten von einer URL abzurufen und verspricht (Promise), eine Antwort zurückzugeben, sobald diese verfügbar ist.

### Beispiel: Eine einfache API-Anwendung

In diesem Beispiel werden wir Daten von der öffentlichen API ["JSONPlaceholder"](https://jsonplaceholder.typicode.com/) abrufen. Diese API stellt uns beispielhafte Ressourcen zur Verfügung, wie z.B. eine Liste von Benutzern oder Posts. 

#### 1. Nutzung von `fetch` mit `.then`-Verkettung

Zunächst sehen wir uns an, wie wir `fetch` mit `.then`-Verkettung verwenden können.

```javascript
// Abrufen von Benutzerdaten mit .then-Verkettung
fetch('https://jsonplaceholder.typicode.com/users')
  .then(response => response.json()) // Konvertieren der Antwort in JSON
  .then(data => {
    console.log('Benutzer-Daten:', data);
  })
  .catch(error => {
    console.error('Fehler:', error);
  });
```

**Was passiert hier?**
- Wir rufen die `fetch`-Methode mit der URL der API auf.
- `fetch` gibt ein `Promise` zurück, das die Antwort der API enthält.
- Das erste `.then` konvertiert die Antwort in ein JSON-Format.Aber erst, wenn die Antwort auch da ist! Diese Erledigung heißt im Englischen "resolved"
- Das zweite `.then` erhält die konvertierten Daten und gibt sie aus.
- Wenn ein Fehler auftritt, wird dieser im `.catch`-Block behandelt.

#### 2. Nutzung von `fetch` mit `async`/`await`

Seit ca. 2018 gibt es eine weitere Art, wie wir das gleiche mit `async`/`await` umsetzen können. Dieses ist ein neueres Feature was in den Sprachumfang von Vanilla Javascript integriert wurde (Neueres Ecamscript ES8, seit 2017).

```javascript
// Abrufen von Benutzerdaten mit async/await
async function fetchUserData() {
  try {
    const response = await fetch('https://jsonplaceholder.typicode.com/users');
    const data = await response.json();
    console.log('Benutzer-Daten:', data);
  } catch (error) {
    console.error('Fehler:', error);
  }
}

fetchUserData();
```

**Was passiert hier?**
- Wir haben eine asynchrone Funktion `fetchUserData` erstellt, indem wir das Schlüsselwort `async` voranstellen.
- Innerhalb dieser Funktion verwenden wir `await` vor dem `fetch`, um auf die Antwort zu warten, bevor der Code weiter ausgeführt wird.
- Das Schlüsselwort `await` kann nur innerhalb einer **asynchronen Funktion** verwendet werden.
Es wartet auf ein Promise (Versprechen).
Es bewirkt, dass die asynchrone Funktion pausiert wird, bis das Versprechen aufgelöst wird (resolve) oder ein Fehler auftritt.
- Auch vor der Umwandlung der Antwort in JSON verwenden wir `await`.
- Falls ein Fehler auftritt, wird dieser im `try`/`catch`-Block behandelt.
s. [[try catch]].

### Vorteile von `async`/`await` gegenüber `.then`

1. **Lesbarkeit**: Der Code mit `async`/`await` sieht fast so aus, als ob er synchron ist, was ihn leichter verständlich und wartbar macht.
2. **Weniger Verschachtelung**: Mit `async`/`await` vermeiden wir tiefe `.then`-Verschachtelungen, was besonders bei komplexeren Abläufen von Vorteil ist.
3. **Fehlerbehandlung**: Fehler können direkt mit `try`/`catch` behandelt werden, ohne separate `.catch`-Anweisungen.

### Fazit

Wir haben nun erfahren, wie man mit `fetch` Daten von einer API abruft und wie man dies sowohl mit `.then`-Verkettung als auch mit `async`/`await` umsetzen kann. Dabei haben wir die Vorteile der Verwendung von `async`/`await` herausgearbeitet. In modernen JavaScript-Projekten wird `async`/`await` oft bevorzugt, da es den Code einfacher und lesbarer macht. Da wir gut und modern lernen wollen zu programmieren, verwenden wir künftig 
in der Regel `async`und `await`