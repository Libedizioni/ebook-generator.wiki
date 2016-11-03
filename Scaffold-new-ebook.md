## Scaffold a new custom Book

Ebook Generator has a special grunt task which **scaffolds a new custom book** based on it, but **with its own specific info and metadata** changed and replaced in all the book's source files and intro templates.

To scaffold a new ebook, you will first need to _setup your new book name and infos **before**_ running the grunt task.


#### 1 - Edit book config.json

Open _**book-config.json**_ with a text or code editor, and replace all placeholder text with your book informations, details and metadata.

A lot of the fields are self-explanatory and can be edited as required by the project to scaffold. No special or particular skill is required to edit those tags, just pay attention not to break json formatting rules, or the fields and all metadata extracted from this config will not work, and the ebook will not build.

Starting from _version_ field, you have to pay attention, if you change a path or a file reference, that what you change points to an **existing resource or path**, or things will break _badly and sadly_ for everyone... **:boom:**


#### 2 - Run the _scaffold_new_ebook_ grunt task

You can scaffold a new ebook project by typing the following in a terminal:
```
grunt scaffold_new_book
```

When you run this task, it will create a _**new-book-project**_ inside the _**ebook-generator**_ parent's folder, and will initialize a _**new bare git repository**_ in it.
It will also reset the _Changelog_ and initialize a clean and minimal _Readme_ file containing the ebook title, author and a few other info.
