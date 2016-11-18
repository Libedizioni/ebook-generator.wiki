## Docx Formatting Shortcuts

To allow text formatting in the resulting ebook, the generator uses a series of shortcut _TAGS_ directly written in docx.
These shortcut _TAGS_ are in the form _{prefixTAGsuffix}_ for divs, sections and paragraphs, where the _prefix/suffix_ can be:
- `+` or `-` indicates the opening and closing for a **div** tag, which have both to be specified in order to avoid parsing errors
- `:` indicates the opening for a **p** tag and it will automatically close the tag it is applied to.

`NEWLINE` and `NEWPAGE` commands are left without a _prefixTAG_ and a _suffixTAG_ to keep a visual difference as they do not change text directly, but only act over the layout.

The only exception is given by `{:+TAB:}` and `{:-TAB:}`, which are actually applied only to a paragraph ( with the opening and closing `:` ) while the following `+` or `-` are set to _add_ or _remove_ the initial paragraph indent and they have **only an effect** to style paragraph indents.

---

The shortcut _TAGS_ are parsed when building the ebook, and replaced with their actual **css classes** counterparts in all markdown sources used to build the ebook.
Those _TAGS_ **can be chained** to apply different styles to a single document _selector_, e.g. element, so that as an example `{+CENTER SMALL+}` tag will be parsed and replaced by `<div class="aligncenter small">`

#### The currently implemented tags are:

1. **Document Structure :**

    | .docx tag  |           formatting result            |
    | ---------: | -------------------------------------- |
    | {NEWLINE}  | insert a blank new line                |
    | {NEWPAGE}  | insert a blank new page                |

2. **Sections and/or Divs :**

    | .docx tag   |          formatting result                     |
    | --------:   | ---------------------------------------------- |
    | {+RIGHT+}   | start a right-aligned section / div            |
    | {-RIGHT-}   | end a right-aligned section / div              |
    | {+LEFT+}    | start a left-aligned section / div             |
    | {-LEFT-}    | end a left-aligned section / div               |
    | {+CENTER+}  | start a center-aligned section / div           |
    | {-CENTER-}  | end a center-aligned section / div             |
    | {+MIDDLE+}  | start a vertical-centered section / div        |
    | {-MIDDLE-}  | end a vertical-centered section / div          |
    | {+BLOCK+}   | start a section / div without page breaks      |
    | {-BLOCK-}   | end a section / div without page breaks        |
    | {+COMPACT+} | start a section / div with smaller line height |
    | {-COMPACT-} | end a section / div with smaller line height   |

3. **Single Paragraphs :**

    | .docx tag  |                   formatting result                   |
    | --------:  | ----------------------------------------------------- |
    | {:LEFT:}   | left align a single following paragraph               |
    | {:RIGHT:}  | right align a single following paragraph              |
    | {:CENTER:} | center align a single following paragraph             |
    | {:QUOTE:}  | wrap and style a single paragraph in a blockquote tag |
    | {:CITE:}   | wrap and style a single paragraph in a citation tag   |
    | {:+TAB:}   | add one indent to paragraph start                     |
    | {:-TAB:}   | remove one indent from paragraph start                |

4. **Text dimensions for a section :**

    | .docx tag   |         formatting result          |
    | ---------:  | ---------------------------------- |
    | {+SMALLER+} | start a smaller text section / div |
    | {-SMALLER-} | end a smaller text section / div   |
    | {+SMALL+}   | start a small text section / div   |
    | {-SMALL-}   | end a small text section / div     |
    | {+BIG+}     | start a big text section / div     |
    | {-BIG-}     | end a big text section / div       |
    | {+BIGGER+}  | start a bigger text section / div  |
    | {-BIGGER-}  | end a bigger text section / div    |

5. **Text dimensions for a single paragraph :**

    | .docx tag  |              formatting result             |
    | ---------: | ------------------------------------------ |
    | {:SMALLER:} | style a single paragraph with smaller text |
    | {:SMALL:}   | style a single paragraph with small text   |
    | {:BIG:}     | style a single paragraph with big text     |
    | {:BIGGER:}  | style a single paragraph with bigger text  |
