## Scaffold a new custom Book

Ebook Generator has a special grunt task which **scaffolds a new custom ebook** based on it, but **with its own specific info and metadata** changed and replaced in all the book's source files and intro templates.

To scaffold a new ebook, you will first need to _setup your new book name and infos **before**_ running the grunt task.


#### 1 - Create a _book-config.json_ file

First, make a copy of _**book-config-sample.json**_ and rename it _**book-config.json**_ before editing.
Now open _**book-config.json**_ with a text or code editor, and replace all placeholder text with your real ebook informations, details and metadata.

A lot of the fields are self-explanatory and can be edited as required by the project. No particular skill is required to edit those tags, just pay attention not to break json formatting, or the fields and all metadata extracted from this config will not work, thus the ebook(s) will not build.

Starting from _version_ field, just pay attention, if you change a path or a file reference, that this point to an **existing resource or path**, or things will break _badly and sadly_ for everyone... **:boom:**


#### 2 - Run the _scaffold_new_ebook_ grunt task

Once editing all the fields in _book-config.json_ is complete, you can scaffold a new ebook project by typing the following in a terminal:
```
grunt scaffold_new_ebook
```

When you run this task, it will create a _**new-ebook-project**_ inside the _**ebook-generator**_ parent's folder, and will initialize a _**new bare git repository**_ in it, extracting the slugs and names from _book-config.json_.
It will also reset the _Changelog_ and initialize a clean and minimal _Readme_ file containing the ebook title, author and a few other info taken also from  _book-config.json_
This new repository is still missing all the assets required to correctly generate the ebook, so you need to add:
- custom fonts used in the ebook
- a `cover.jpg` file inside the `images` folder is required to add a book cover
- all source docx. from which the ebook will be generated
- any additional intro txt file, which will be processed and added to the title.yaml page - you can also use all the .docx formatting tags in this intro txt files
