# Markdown 1.0.1

Textformatering för människor och maskiner. Tillägg för Yellow. Utvecklad av Anna Svensson.

<p align="center"><img src="screenshot.png" alt="Skärmdump" /></p>

## Hur man installerar ett tillägg

[Ladda ner ZIP-filen](https://github.com/annaesvensson/yellow-markdown/archive/refs/heads/main.zip) och kopiera den till din `system/extensions` mapp. [Läs mer om tillägg](https://github.com/annaesvensson/yellow-update/tree/main/readme-sv.md).

## Hur man formaterar text

Markdown är ett praktiskt sätt att redigera webbsidor. Skriv text som i ett e-postmeddelande och det blir en webbsida. Efter en kort stund händer det naturligt utan att du ens tänker på det. Det övergripande designmålet för Markdown-syntaxen är att göra texten så läsbar som möjligt. Här är [Markdown-syntaxen](http://commonmark.org/help/), [Markdown Extra funktioner](https://michelf.ca/projects/php-markdown/extra/) och [GitHub Flavored Markdown](https://help.github.com/en/articles/basic-writing-and-formatting-syntax).

Standard innehållsparsern definieras i [systeminställningarna](https://github.com/annaesvensson/yellow-core/tree/main/readme-sv.md#inställningar-system) i filen `system/extensions/yellow-system.ini`. En annan innehållsparser kan definieras i [sidinställningarna](https://github.com/annaesvensson/yellow-core/tree/main/readme-sv.md#inställningar-page) högst upp på varje sida, till exempel `Parser: markdown`.

## Hur man formaterar text med blockelement

Markdown är ett flexibelt sätt att redigera webbsidor. Förutom enskilda ord kan det också användas för att formatera hela paragrafer. Börja varje rad med tecknet `?` för att skapa ett hopfällbart blockelement. Börja varje rad med tecknet `!` för att skapa ett allmänt blockelement. Detta ger dig möjlighet att till exempel framhäva en hel paragraf i en speciell färg eller teckensnitt. Blockelement kan anpassas med CSS. Om du är webbutvecklare frågar du förmodligen, betyder det att jag kan lägga till `<div>...</div>` på en webbsida och var har du varit hela mitt liv? Svaret är ja och som en diamant i marken väntade den på att bli hittad.

## Hur man formaterar text med förkortningar

Markdown är ett snabbt sätt att redigera webbsidor. Markdown-formaterad text kan öppnas med vilken [textredigerare](https://github.com/annaesvensson/yellow-core/tree/main/readme-de.md) som helst. Eller så kan den redigeras i en [webbläsare](https://github.com/annaesvensson/yellow-edit/tree/main/readme-de.md). De flesta applikationer stöder den grundläggande Markdown-syntaxen, vissa applikationer tillhandahåller förkortningar med ytterligare funktioner för webbsidor. Detta ger dig möjlighet att till exempel lägga till [bilder](https://github.com/annaesvensson/yellow-image/tree/main/readme-sv.md), [bildgallerier](https://github.com/annaesvensson/yellow-gallery/tree/main/readme-sv.md) och [bildreglage](https://github.com/annaesvensson/yellow-slider/tree/main/readme-sv.md). Förkortningar är praktiska för människor som inte kan HTML och CSS. De tillgängliga förkortningar beror på installerade tillägg. För egna förkortningar finns det ett [API för utvecklare och formgivare](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-api-for-developers-and-designers.md).

## Exempel

Innehållsfil med namn på sidan och text:

    ---
    Title: Exempelsida
    ---
    Detta är en exempelsida.

    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod 
    tempor incididunt ut labore et dolore magna pizza. Ut enim ad minim veniam, 
    quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo. 

Formatera text:

    Normal **fet** *kursiv* ~~struken~~ `code`

Skapa en lista:

    * objekt ett
    * objekt två
    * objekt tre

Skapa en sorterad lista:

    1. objekt ett
    2. objekt två
    3. objekt tre

Skapa en uppgiftslista:

    - [x] objekt ett
    - [ ] objekt två
    - [ ] objekt tre

Skapa en rubrik:

    # Rubrik 1
    ## Rubrik 2
    ### Rubrik 3

Skapa länkar:

    [Länk till sidan](/wiki/wiki-example-page)
    [Länk till fil](/media/downloads/yellow.pdf)
    [Länk till webbplats](https://mayberg.se/yellow-content-management-system)

Lägga till bilder:

    [image photo.jpg Exempel]
    [image photo.jpg "Detta är en exempelbild"]
    [image photo.jpg "Detta är en särskilt lång beskrivning"]

Skapa tabeller:

    | Kaffe      | Mjölk | Styrka  |
    |------------|-------|---------|
    | Espresso   | nej   | stark   |
    | Cortado    | ja    | medium  |
    | Cappuccino | ja    | svag    |

Skapa fotnoter:

    Text med en fotnot[^1] och några fler fotnoter.[^2] [^3]
    
    [^1]: Här är den första fotnoten
    [^2]: Här är den andra fotnoten
    [^3]: Här är den tredje fotnoten

Skapa paragraf:

    Här är första paragrafen. Text kan sträcka sig över flera rader
    och kan separeras med en tom rad från nästa paragrafen.

    Här är andra paragrafen. 

Skapa radbrytningar:

    Här är första raden⋅⋅
    Här är andra raden⋅⋅
    Här är tredje raden⋅⋅
    
    Mellanslag i slutet av raden representeras av prickar (⋅)

Skapa citat:

    > Citat
    
    >> Citat i citat
    
    >>> Citat i citat i citat

Använda kodblock:

    ```
    <div class="content">
    <p>Hello world</p>
    </div>
    ```

Använda hopfällbara block:

    ? Ytterligare information
    ?
    ? Här är ett hopfällbart blockelement. Det visas
    ? endast när du klickar på första paragrafen
    ? och kan innehålla Markdown-textformatering.

    ? {open=1}
    ? Senaste information
    ?
    ? Här är ett hopfällbart blockelement som visas
    ? som standard. Man kan fälla ihop den genom att
    ? klicka på första paragrafen.

Använda allmänna block:

    ! Här är ett allmänt blockelement.
    ! Text kan sträcka sig över flera rader
    ! och kan innehålla Markdown-textformatering.

    ! {.important}
    ! Här är information som kräver uppmärksamhet.

    ! {.example}
    ! Här är ett eget blockelement, det kan anpassas med CSS.

CSS för eget blockelement:

    .content .example {
        padding: 0.15em;
        background-color: #ffeeaa;
        color: #333;
    }

Använda förkortningar:

    [image photo.jpg] = lägga till en bild eller miniatyrbild
    [gallery photo]   = lägga till ett bildgalleri med popup
    [slider photo]    = lägga till ett bildgalleri med reglaget

Tillägsfil för egen förkortning, [se exempel-tilläg](https://github.com/annaesvensson/yellow-example):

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

## Tack

Detta tillägg innehåller [Markdown Extra 1.9.1](https://github.com/michelf/php-markdown) av Michel Fortin. Tack för det användbara biblioteket.
