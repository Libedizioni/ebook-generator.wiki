## Docx Formatting Shortcuts

To allow text formatting in the resulting ebook, the generator uses a series of shortcuts directly written in docx.
These shortcuts are in the form {prefixTAG} where the prefix can be "+" or "-", indicating opening and closing for the tag they are applied to.

#### The currently implemented tags are:

1. **Document Structure :**

    | .docx tag  |           formatting result            |
    | ---------: | -------------------------------------- |
    | {+NEWLINE} | insert a blank new line                |
    | {+NEWPAGE} | insert a blank new page                |
    | {+TAB}     | add one indent to paragraph start      |
    | {-TAB}     | remove one indent from paragraph start |

2. **Sections and/or Divs :**

    | .docx tag |          formatting result           |
    | --------: | ------------------------------------ |
    | {+RIGHT}  | start a right-aligned section / div  |
    | {-RIGHT}  | end a right-aligned section / div    |
    | {+LEFT}   | start a left-aligned section / div   |
    | {-LEFT}   | end a left-aligned section / div     |
    | {-CENTER} | start a center-aligned section / div |
    | {-CENTER} | end a center-aligned section / div   |

3. **Single Paragraphs :**

    | .docx tag |                   formatting result                   |
    | --------: | ----------------------------------------------------- |
    | {:LEFT}   | left align a single following paragraph               |
    | {:RIGHT}  | right align a single following paragraph              |
    | {:CENTER} | center align a single following paragraph             |
    | {:QUOTE}  | wrap and style a single paragraph in a blockquote tag |
    | {:CITE}   | wrap and style a single paragraph in a citation tag   |

4. **Text dimensions for a section :**

    | .docx tag  |         formatting result          |
    | ---------: | ---------------------------------- |
    | {+SMALLER} | start a smaller text section / div |
    | {-SMALLER} | end a smaller text section / div   |
    | {+SMALL}   | start a small text section / div   |
    | {-SMALL}   | end a small text section / div     |
    | {+BIG}     | start a big text section / div     |
    | {-BIG}     | end a big text section / div       |
    | {+BIGGER}  | start a bigger text section / div  |
    | {-BIGGER}  | end a bigger text section / div    |

5. **Text dimensions for a single paragraph :**

    | .docx tag  |              formatting result             |
    | ---------: | ------------------------------------------ |
    | {:SMALLER} | style a single paragraph with smaller text |
    | {:SMALL}   | style a single paragraph with small text   |
    | {:BIG}     | style a single paragraph with big text     |
    | {:BIGGER}  | style a single paragraph with bigger text  |
