# Flexbox-Layout

Mit Flexbox lassen sich komplexe Layouts auf einfache Weise erstellen und Elemente flexibel anzuordnen.  Außerdem hilft das Konzept Seiten zu erstellen, die responsive sind. Auch bei der Gestaltung von Navigationsleisten hilft Flexbox  Elemente horizontal oder vertikal zu organisieren und z. B. zu zentrieren.

**Einführung in Flexbox:**

Flexbox (Flexibles Box Layout) ist ein Layout-Modell, das die Ausrichtung, Reihenfolge und Größenverteilung von Elementen in einem Container oder Block-Element  steuert. Es ermöglicht, komplexe Layout-Herausforderungen zu bewältigen, Flexbox verwendet Container- und Elementeigenschaften, um die Anordnung zu definieren.

![Schaubild für die Layouteigenschaften von Flexbox-Content](https://github.com/medandlearn/Wiki-Javascript-OOP/blob/main/images/Flexbox-layout-2023-08-23.png)

Entlang der Hauptrichtung sind alle Items entlang einer Perlenschnur gezogen, daher kann man auch nicht ein einzelne item positionieren (denn dann könnten dort ja schon Items i mWeg sein. Das ist der Grund, warum es keine justify-items gibt. Entlang der Kreuzrichtung hingegen ist kein weiteres Element angeordnet, daher lassen sich hier auch einzelne Items positionieren. 

**Eigenschaften `flex-wrap` und `justify-content`:**

1. **`flex-wrap`:** Diese Eigenschaft bestimmt, ob Flex-Elemente in einer einzigen Zeile oder in mehreren Zeilen angeordnet werden, wenn der Platz im Container nicht ausreicht.
    
2. **`justify-content`:** Diese Eigenschaft definiert, wie Flex-Elemente innerhalb eines Containers entlang der Hauptachse ausgerichtet werden. Wenn keine flex-direction vorgegeben ist, ist die Hauptrichtung immer zeilenweise. 
    

**Beispiel: Navbar mit Flexbox** s. [[Header mit Navigation]]

**Erklärung des Beispiels:**

- Die Klasse `.navbar` wird mit `display: flex` versehen, um die Flexbox-Eigenschaften zu aktivieren.
- `justify-content: space-between` sorgt dafür, dass die Navbar-Elemente gleichmäßig im Container verteilt werden, wobei der verfügbare Raum zwischen den Elementen ausgenutzt wird.
    

Mit Flexbox können Sie die Elemente Ihrer Navbar auf einfache Weise horizontal oder vertikal ausrichten, den verfügbaren Platz optimal nutzen und das Layout flexibel an verschiedene Bildschirmgrößen anpassen.