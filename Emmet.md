## Emmet in Visual Studio Code nutzen 
Hilfreiche Abkürzungen beim Code schreiben.  

# Emmet in VS-Code

### Mini Cheatsheet
| Symbol | Bedeutung                            | Beispiel           | Ergebnis                                                                                                                                 |
|--------|--------------------------------------|--------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| >      | Kind-Element (eingebettetes Element) | ```ul>li.item$*``` | ```<ul> <li class="item1"></li> <li class="item2"></li> <li class="item3"></li> <li class="item4"></li> <li class="item5"></li> </ul>``` |
| +      | Geschwister-Element (Gleiche Stufe)  | ```div+p+bq```     | ```<div></div><br/><div><br/>    <p><span></span><em></em></p><br/>    <blockquote></blockquote><br/></div>```                           |
| ^      | Üergeordnete Stufe                   |                    |                                                                                                                                          |
| ()     | Gruppierung                          |                    |                                                                                                                                          |
| $      | Automatische Nummer                  | ```ul>li.item$*``` | s.o.                                                                                                                                     |
| *      | Vervielfachen                        | ```ul>li.item$*``` | s.o.                                                                                                                                     |
| {}     | Text hinzufügen                      | ```a{Click me}```  | ```<a href="">Click me</a>```                                                                                                            |
| .      | css-Klasse hinzufügen                | ```ul>li.item$*``` | s.o.                                                                                                                                     |
| #      | ID einfügen                          |

### Komplexeres Beispiel
```emmet
h1{air slides}+h2{begeisternder Sportschuh}+p>lorem^ul>li{item $5}*5^p>lorem
```

Nach Klicken der Tab-Taste setzt Emmet dieses in html-Code um:
```html
    <h1>air slides</h1>
    <h2>begeisternder Sportschuh</h2>
    <p>Lorem ipsum dolor sit amet consectetur, adipisicing elit. Assumenda blanditiis quam quidem repudiandae pariatur distinctio repellendus alias recusandae debitis vero reprehenderit exercitationem, impedit, architecto a fuga. Ut nobis earum voluptatem!</p>
    <ul>
        <li>item 1</li>
        <li>item 2</li>
        <li>item 3</li>
        <li>item 4</li>
        <li>item 5</li>

    </ul>
    <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Non est cumque quibusdam nam ipsam. Voluptas adipisci animi cupiditate ex molestiae nemo? Expedita dolores modi dolorem ab nemo eligendi sequi. Aperiam.</p>    
```
Auch in css-Dateien lässt sich Emmet nutzen.

[Ausführliches Cheatsheet mit Beispielen](https://docs.emmet.io/cheat-sheet/)



