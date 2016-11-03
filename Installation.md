## Installation

Before you can use this generator, you need to create a _main ebook repositories folder_ that will host this starter generator along with all the following ebook projects, and install the node packages needed by this generator into that folder.

To do this you have to:

- create a _main ebook repositories folder_
- clone _this repository_ into your main ebook repositories folder
- moving the file _main-repo-package.json_ from the ebook-generator folder up one level to the _main ebook repo folder_
- run `npm install` to install the required packages

You can do this with the following commands, providing a real path where you read `'MAIN/EBOOKS/FOLDER'`:
```
mkdir -p 'MAIN/EBOOKS/FOLDER'
cd 'MAIN/EBOOKS/FOLDER'
git clone https://github.com/Libedizioni/ebook-generator
mv 'MAIN/EBOOKS/FOLDER/ebook-generator/main-repo-package.json' 'MAIN/EBOOKS/FOLDER/package.json'
npm install
```
