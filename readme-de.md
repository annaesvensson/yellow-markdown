# Markdown 1.0.1

Textformatierung für Menschen und Maschinen. Erweiterung für Yellow. Entwickelt von Anna Svensson.

<p align="center"><img src="screenshot.png" alt="Bildschirmfoto" /></p>

## Wie man eine Erweiterung installiert

[ZIP-Datei herunterladen](https://github.com/annaesvensson/yellow-markdown/archive/refs/heads/main.zip) und in dein `system/extensions`-Verzeichnis kopieren. [Weitere Informationen zu Erweiterungen](https://github.com/annaesvensson/yellow-update/tree/main/readme-de.md).

## Wie man Text formatiert

Markdown ist eine praktische Art um Webseiten zu bearbeiten. Schreibe Text wie in einer E-Mail und daraus wird eine Webseite. Nach einer kurzen Zeit passiert das ganz natürlich, ohne dass man darüber nachdenkt. Das vorrangige Designziel der Markdown-Syntax besteht darin, den Text so lesbar wie möglich zu machen. Hier sind die [Markdown-Syntax](http://commonmark.org/help/), [Markdown-Extra-Funktionen](https://michelf.ca/projects/php-markdown/extra/) und [GitHub-Flavored-Markdown](https://help.github.com/en/articles/basic-writing-and-formatting-syntax).

Der Standard-Inhaltsparser wird in den [Systemeinstellungen](https://github.com/annaesvensson/yellow-core/tree/main/readme-de.md#einstellungen-system) in der Datei `system/extensions/yellow-system.ini` festgelegt. Ein anderer Inhaltsparser lässt sich in den [Seiteneinstellungen](https://github.com/annaesvensson/yellow-core/tree/main/readme-de.md#einstellungen-seite) ganz oben auf jeder Seite festlegen, zum Beispiel `Parser: markdown`.

## Wie man Text mit Blockelementen formatiert

Markdown ist eine flexible Art um Webseiten zu bearbeiten. Neben einzelnen Wörtern, kann es auch verwendet werden um ganze Absätze zu formatieren. Beginne jede Zeile mit dem Zeichen `?` um ein ausklappbares Blockelement zu erstellen. Beginne jede Zeile mit dem Zeichen `!` um ein allgemeines Blockelement zu erstellen. Das gibt dir beispielsweise die Möglichkeit einen ganzen Absatz in einer besonderen Farbe oder Schriftart hervorzuheben. Blockelemente können mit CSS angepasst werden. Als Webentwickler fragst du dich wahrscheinlich, kann ich damit `<div>...</div>` zu einer Webseite hinzufügen und wo warst du mein ganzes Leben lang? Die Antwort lautet ja und wie ein Diamant im Boden wartete er darauf gefunden zu werden.

## Wie man Text mit Abkürzungen formatiert

Markdown ist eine schnelle Art um Webseiten zu bearbeiten. Markdown-formatierter Text kann mit jedem [Texteditor](https://github.com/annaesvensson/yellow-core/tree/main/readme-de.md) geöffnet werden. Oder es kann im [Webbrowser](https://github.com/annaesvensson/yellow-edit/tree/main/readme-de.md) bearbeitet werden. Die meisten Anwendungen unterstützen die grundlegende Markdown-Syntax, einige Anwendungen bieten Abkürzungen mit zusätzlichen Funktionen für Webseiten. Das gibt dir beispielsweise die Möglichkeit [Bilder](https://github.com/annaesvensson/yellow-image/tree/main/readme-de.md), [Bildergalerien](https://github.com/annaesvensson/yellow-gallery/tree/main/readme-de.md) und [Bilderschieber](https://github.com/annaesvensson/yellow-slider/tree/main/readme-de.md) einzubinden. Abkürzungen sind praktisch für Leute die HTML und CSS nicht kennen. Die verfügbaren Abkürzungen hängen von den installierten Erweiterungen ab. Für eigene Abkürzungen gibt es eine [API für Entwickler und Designer](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-api-for-developers-and-designers.md).

## Beispiele

Inhaltsdatei mit Seitentitel und Text:

    ---
    Title: Beispielseite
    ---
    Das ist eine Beispielseite.

    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod 
    tempor incididunt ut labore et dolore magna pizza. Ut enim ad minim veniam, 
    quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo.

Text formatieren:

    Normal **Fettschrift** *Kursiv* ~~Durchgestrichen~~ `Code`

Eine Liste erstellen:

    * Punkt eins
    * Punkt zwei
    * Punkt drei

Eine sortierte Liste erstellen:

    1. Punkt eins
    2. Punkt zwei
    3. Punkt drei

Eine Aufgabenliste erstellen:

    - [x] Punkt eins
    - [ ] Punkt zwei
    - [ ] Punkt drei

Eine Überschrift erstellen:

    # Überschrift 1
    ## Überschrift 2
    ### Überschrift 3

Links erstellen:

    [Link zu Seite](/wiki/wiki-example-page)
    [Link zu Datei](/media/downloads/yellow.pdf)
    [Link zu Webseite](https://mayberg.se/yellow-content-management-system)

Bilder hinzufügen:

    [image photo.jpg Beispiel]
    [image photo.jpg "Dies ist ein Beispielbild"]
    [image photo.jpg "Dies ist eine besonders lange Beschreibung"]

Tabellen erstellen:

    | Kaffee     | Milch | Stärke  |
    |------------|-------|---------|
    | Espresso   | nein  | stark   |
    | Cortado    | ja    | mittel  |
    | Cappuccino | ja    | schwach |

Fußnoten erstellen:

    Text mit einer Fußnote[^1] und noch weiteren Fußnoten.[^2] [^3]
    
    [^1]: Hier ist die erste Fußnote
    [^2]: Hier ist die zweite Fußnote
    [^3]: Hier ist die dritte Fußnote

Absätze erstellen:

    Hier ist der erste Absatz. Der Text kann über mehrere Zeilen gehen
    und kann durch eine Leerzeile vom nächsten Absatz getrennt werden.

    Hier ist der zweite Absatz.

Zeilenumbrüche erstellen:

    Hier ist die erste Zeile⋅⋅
    Hier ist die zweite Zeile⋅⋅
    Hier ist die dritte Zeile⋅⋅
    
    Leerzeichen am Zeilenende sind dargestellt durch Punkte (⋅)

Zitate erstellen:

    > Zitat
    
    >> Zitat im Zitat
    
    >>> Zitat im Zitat im Zitat

Codeblöcke benutzen:

    ```
    <div class="content">
    <p>Hello world</p>
    </div>
    ```

Ausklappbare Blöcke benutzen:

    ? Zusätzliche Informationen
    ?
    ? Hier ist ein ausklappbares Blockelement. Es wird
    ? nur angezeigt, wenn man auf den ersten Absatz klickt
    ? und kann Markdown-Textformatierungen beinhalten.

    ? {open=1}
    ? Neuste Informationen
    ?
    ? Hier ist ein ausklappbares Blockelement das
    ? standardmässig angezeigt wird. Man kann es einklappen
    ? indem man auf den ersten Absatz klickt.

Allgemeine Blöcke benutzen:

    ! Hier ist ein allgemeines Blockelement.
    ! Der Text kann über mehrere Zeilen gehen
    ! und kann Markdown-Textformatierung beinhalten.

    ! {.important}
    ! Hier sind Informationen die Aufmerksamkeit erfordern.

    ! {.example}
    ! Hier ist ein eigenes Blockelement, es kann mit CSS angepasst werden.

CSS für eigenes Blockelement:

    .content .example {
        padding: 0.15em;
        background-color: #ffeeaa;
        color: #333;
    }

Abkürzungen benutzen:

    [image photo.jpg] = Bild oder Miniaturbild hinzufügen
    [gallery photo]   = Bildergalerie mit Popup hinzufügen
    [slider photo]    = Bildergalerie mit Schieber hinzufügen

Erweiterungsdatei für eigene Abkürzung, [siehe Beispiel-Erweiterung](https://github.com/annaesvensson/yellow-example):

```
<?php
// Example extension, https://github.com/annaesvenson/yellow-example

class YellowExample {
    const VERSION = "1.0.2";
    public $yellow;         // access to API
    
    // Handle initialisation
    public function onLoad($yellow) {
        $this->yellow = $yellow;
    }
    
    // Handle page content element
    public function onParseContentElement($page, $name, $text, $attributes, $type) {
        $output = null;
        if ($name=="example" && $type=="inline") {
            if (is_string_empty($text)) $text = "Hello World";
            $output = "<span class=\"example\">".htmlspecialchars($text)."</span>";
        }
        return $output;
    }
}
```

## Danksagung

Diese Erweiterung enthält [Markdown Extra 1.9.1](https://github.com/michelf/php-markdown) von Michel Fortin. Danke für die nützliche Bibliothek.
