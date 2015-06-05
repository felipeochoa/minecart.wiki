# Fonts in PDF

With the goal of getting `tests\viewer.py` to render fonts appropriately, I've been reading about how to extract font programs from PDF documents so that they can be displayed on `tkinter`. Loading fonts into `tkinter` is a non-trivial task, but I have a solution for loading fonts on Windows, provided they are in a recognized format and we have the name of the family. (see [my stackoverflow answer](http://stackoverflow.com/questions/11993290/truly-custom-font-in-tkinter/30631309#30631309) for details).

The question then becomes: **how do we extract the font family name and the embedded font program (if any) from the PDF document?** I'm putting together this wiki page to keep track of my efforts towards that question.

## How are fonts stored/referenced in PDF?

When drawing text on a PDF page, the application keeps track of what's known as the _text state_. In the text state, there is a parameter `T_f` called _text font_. Whenever text is drawn on the page, it is drawn using the font stored in the `T_f` field of the text state. The _text font_ is set and updated through the use of the `Tf` graphics operator.

When using the `Tf` operator, the first argument is "the name of a font resource in the `Font` subdictionary of the current resource dictionary" (p. 398). These font resources are themselves dictionaries, identified by having their 'Type' set to `/Font` <a name="reference1"></a>[\[1\]](#footnote1). Using `minecart` and `pdfminer`, we can explore these structures with the following code:

```python
import minecart
import pdfminer.pdfpage
doc = minecart.Document(open("path/to/sample.pdf", 'rb'))
page = next(pdfminer.pdfpage.PDFPage.create_pages(doc.doc))
fonts = page.resources['Font']
print fonts
# {'F0': <PDFObjRef:7>}
font = fonts['F0'].resolve()
print font
# {'Encoding': /Identity-H,
#  'BaseFont': /HDIABS+AlbanyWTTC-Identity-H,
#  'DescendantFonts': [<PDFObjRef:26>],
#  'Subtype': /Type0,
#  'ToUnicode': <PDFObjRef:25>,
#  'Type': /Font}
```

At this point, the exercise become more of a choose-your-own-adventure, since it will largely depend on the fonts that are referenced in your document. 

More to come soon...

## Footnotes

1. <a name="footnote1"></a>Strictly speaking, it's not sufficient, since Type 2 CIDFonts
   also have '/Type' set to '/Font', but aren't actually `PDFFont` instances. _([back](#reference1))_
2. <a name="footnote2"></a>asdf