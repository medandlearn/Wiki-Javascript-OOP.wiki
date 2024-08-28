### Was ist HTTP?

**HTTP** steht für **HyperText Transfer Protocol**. Es ist das grundlegende Protokoll, das verwendet wird, um Daten zwischen einem Webbrowser (wie Chrome oder Firefox) und einem Webserver auszutauschen. Wenn du eine Webseite besuchst, sendet dein Browser eine HTTP-Anfrage an den Webserver, und der Server antwortet mit der Webseite, die du sehen möchtest.

- **Beispiel**: Wenn du in deinem Browser `https://www.example.com` eingibst, verwendet dein Browser HTTP, um eine Anfrage an den Server von Example.com zu senden und die Webseite abzurufen.

### Was ist eine HTTP-Anfrage?

Eine **HTTP-Anfrage** ist die Anfrage, die dein Browser (oder eine Anwendung) an einen Webserver sendet, um bestimmte Daten abzurufen oder zu senden. Diese Anfrage besteht aus verschiedenen Teilen, darunter:

- **Methode**: Gibt an, was du mit der Anfrage tun möchtest (z.B. Daten abrufen oder senden). Häufige Methoden sind `GET` (Daten abrufen) und `POST` (Daten senden).
- **URL**: Die Adresse, an die die Anfrage gesendet wird.
- **Header**: Zusätzliche Informationen zur Anfrage (z.B. Informationen über deinen Browser oder den Typ der gesendeten Daten).
- **Body**: Der Inhalt der Anfrage (wird oft bei `POST`-Anfragen verwendet, um Daten wie Formulardaten zu senden).

- **Beispiel**: Wenn du in einem Online-Shop nach einem Produkt suchst, sendet dein Browser eine HTTP-Anfrage an den Server des Shops, um die Suchergebnisse abzurufen.

### Was ist eine API?

Eine **API** (Application Programming Interface) ist eine Sammlung von Regeln und Werkzeugen, die es verschiedenen Softwareprogrammen ermöglicht, miteinander zu kommunizieren. Eine API definiert, wie eine Software-Anwendung mit einer anderen über das Internet oder innerhalb eines Systems interagieren kann. 

- **Beispiel**: Stellen dir vor, du möchtest in einer App die Wetterdaten für deine Stadt anzeigen. Die App kann eine API eines Wetterdienstes nutzen, um aktuelle Wetterinformationen abzurufen, die dann in der App angezeigt werden.

### Wie hängen diese Begriffe zusammen?

- Wenn du eine Webseite oder eine App nutzt, geschieht die Kommunikation oft über HTTP.
- HTTP-Anfragen sind die Art und Weise, wie dein Browser oder deine App Informationen von einem Server anfordert oder an ihn sendet.
- APIs bieten eine strukturierte Möglichkeit, um auf bestimmte Daten oder Funktionen auf einem Server zuzugreifen, oft über HTTP-Anfragen.


Mit diesen Begriffen wird es einfacher, zu verstehen, wie Webanwendungen und -dienste funktionieren und wie du Daten von verschiedenen Quellen in deine eigene Anwendung integrieren kannst. Eine JavaScript-Methode, die es dir ermöglicht, HTTP-Anfragen zu senden und Antworten von APIs oder Servern zu erhalten, ist die fetch-Methode, s. [[fetch async await]].