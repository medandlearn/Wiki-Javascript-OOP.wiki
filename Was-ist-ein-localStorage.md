Das **localStorage-Objekt** ermöglicht es, Daten **lokal im Browser** des Benutzers zu speichern. Dies ist besonders nützlich, wenn kleine Mengen an Daten zu speichern sind, die über verschiedene Sitzungen hinweg oder sogar nach dem Schließen des Browsers verfügbar sein sollen. 
Da es nur lokal ist, können nicht mehrere Personen darauf zugreifen.

Da der localStorage nur Zeichenketten (Strings) speichern kann. muss man vor dem Speichern die Daten zuerst in [[JSON]]-Strings umwandeln und beim Abrufen wieder zurückkonvertieren
