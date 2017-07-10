# Introduction
NickXML follows the same construction of a PDF as Android does with it's use of Views. The following document lists the elements with their corresponding attributes. The default value for each attribute is bolded. All values are case-insensitive.

Each NickXML document must begin with a `<Document>` tag and end with a `</Document>` tag. Between the `<Document>` tags lie various `<Page>` elements, each describing a specific page.

# Document
A document specifies the general layout of the PDF.
* type: **letter** | legal | A3 | A4 | A5 | B4 | B5 | executive

This sets the default page type, which can be overridden through the `<Page>` type attribute.
* orientation: **portrait** | landscape

This sets the default orientation, again, can be overridden through the `<Page>` orientation attribute.
* units: **in** | cm | px

Sets the default units used in the rest of the document. Text is always in pixels.
* font: [path_to_font_file] | [font_name]

Sets the default font used in the rest of the document.

# Page
A page corresponds to a page in the PDF.
* type: **inherit** | letter | legal | A3 | A4 | A5 | B4 | B5 | executive

Inherits from the base Document object.
* orientation: **inherit** | portrait| landscape

Inherits from the base Document object.
* margin: (left) (top) (right) (bottom)

# Views and ViewGroups
Every View and ViewGroup listed below has these attributes:
* height: (number) | **wrap_content** | match_parent
* width: (number) | **wrap_content** | match_parent
* padding: (left) (top) (right) (bottom) | (all)
* margin: (left) (top) (right) (bottom) | (all)

# ViewGroups
A ViewGroup is an element that allows for child Views. There are two types of ViewGroups: a **FrameLayout**, and a **LinearLayout**. 

## FrameLayout
A FrameLayout is a Flat ViewGroup that aligns all children relative to the top left corner, one on top of another.

## LinearLayout
A LinearLayout aligns all the children in the given orientation, side by side, or one above the other. 
* orientation: **vertical** | horizontal

# Views
## TextView
A TextView displays text.
* size: **16** | (number)
* style: **none** | bold | italic | bolditalic
* text: (string)
* font: [path_to_font_file] | [font_name]



