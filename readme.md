# Markdown 1.0.1

Text formatting for humans and machines. Extension for Yellow. Developed by Anna Svensson.

<p align="center"><img src="screenshot.png" alt="Screenshot" /></p>

## How to install an extension

[Download ZIP file](https://github.com/annaesvensson/yellow-markdown/archive/refs/heads/main.zip) and copy it into your `system/extensions` folder. [Learn more about extensions](https://github.com/annaesvensson/yellow-update).

## How to format text

Markdown is a practical way to edit web pages. Write text like you would in an email and it becomes a web page. After a short while, it happens naturally without you even thinking about it. The overriding design goal for the Markdown syntax is to make the text as readable as possible. Here are the [Markdown syntax](http://commonmark.org/help/), [Markdown Extra features](https://michelf.ca/projects/php-markdown/extra/) and [GitHub Flavored Markdown](https://help.github.com/en/articles/basic-writing-and-formatting-syntax).

The default content parser is defined in the [system settings](https://github.com/annaesvensson/yellow-core#settings-system) in file `system/extensions/yellow-system.ini`. A different content parser can be defined in the [page settings](https://github.com/annaesvensson/yellow-core#settings-page) at the top of each page, for example `Parser: markdown`.

## How to format text with block elements

Markdown is a flexible way to edit web pages. In addition to individual words, it can also be used to format entire paragraphs. Start each line with a `?` character to make a collapsible block element. Start each line with a `!` character to make a general block element. This allows you, for example, to emphasise an entire paragraph in a special color or font. Block elements can be customised with CSS. If you are a web developer you are probably asking, does this mean I can add `<div>...</div>` to a web page and where have you been all my life? The answer is yes and like a diamond in the ground it was waiting to be found.

## How to format text with shortcuts

Markdown is a quick way to edit web pages. Markdown-formatted text can be opened with any [text editor](https://github.com/annaesvensson/yellow-core). Or it can be edited in a [web browser](https://github.com/annaesvensson/yellow-edit). Most applications support the basic Markdown syntax, some applications provide shortcuts with additional features for web pages. This allows you, for example, to add [images](https://github.com/annaesvensson/yellow-image), [image galleries](https://github.com/annaesvensson/yellow-gallery) and [image sliders](https://github.com/annaesvensson/yellow-slider). Shortcuts are convenient for people who don't know HTML and CSS. The available shortcuts depend on extensions installed. For custom shortcuts there's an [API for developers and designers](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-api-for-developers-and-designers.md).

## Examples

Content file with page title and text:

    ---
    Title: Example page
    ---
    This is an example page.

    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod 
    tempor incididunt ut labore et dolore magna pizza. Ut enim ad minim veniam, 
    quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo. 

Formatting text:

    Normal **bold** *italic* ~~strikethrough~~ `code`

Making a list:

    * item one
    * item two
    * item three

Making an ordered list:

    1. item one
    2. item two
    3. item three

Making a task list:

    - [x] item one
    - [ ] item two
    - [ ] item three

Making a heading:

    # Heading 1
    ## Heading 2
    ### Heading 3

Making links:

    [Link to page](/wiki/wiki-example-page)
    [Link to file](/media/downloads/yellow.pdf)
    [Link to website](https://mayberg.se/yellow-content-management-system)

Adding images:

    [image photo.jpg Example]
    [image photo.jpg "This is an example image"]
    [image photo.jpg "This is an especially long description"]

Making tables:

    | Coffee     | Milk | Strength |
    |------------|------|----------|
    | Espresso   | no   | strong   |
    | Cortado    | yes  | medium   |
    | Cappuccino | yes  | weak     |

Making footnotes:

    Text with a footnote[^1] and some more footnotes.[^2] [^3]
    
    [^1]: Here's the first footnote
    [^2]: Here's the second footnote
    [^3]: Here's the third footnote

Making paragraphs:

    Here's the first paragraph. Text can span over several lines
    and can be separated by a blank line from the next paragraph.

    Here's the second paragraph.

Making line breaks:

    Here's the first line⋅⋅
    Here's the second line⋅⋅
    Here's the third line⋅⋅
    
    Spaces at the end of the line are shown with dots (⋅)

Making quotes:

    > Quote
    
    >> Quote of a quote
    
    >>> Quote of a quote of a quote

Using code blocks:

    ```
    <div class="content">
    <p>Hello world</p>
    </div>
    ```

Using collapsible blocks:

    ? Additional information
    ?
    ? Here's a collapsible block element. It's only
    ? shown when you click on the first paragraph
    ? and can contain Markdown text formatting.

    ? {open=1}
    ? Latest information
    ?
    ? Here's a collapsible block element that is
    ? shown by default. You can collapse it by
    ? clicking on the first paragraph.

Using general blocks:

    ! Here's a general block element.
    ! Text can span over several lines
    ! and can contain Markdown text formatting.

    ! {.important}
    ! Here's information that needs attention.

    ! {.example}
    ! Here's a custom block element, it can be customised with CSS.

CSS for custom block element:

    .content .example {
        padding: 0.15em;
        background-color: #ffeeaa;
        color: #333;
    }

Using shortcuts:

    [image photo.jpg] = adding an image or image thumbnail
    [gallery photo]   = adding an image gallery with popup
    [slider photo]    = adding an image gallery with slider

Extension file for custom shortcut, [see example extension](https://github.com/annaesvensson/yellow-example):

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

## Acknowledgements

This extension includes [Markdown Extra 1.9.1](https://github.com/michelf/php-markdown) by Michel Fortin. Thank you for the useful library.
