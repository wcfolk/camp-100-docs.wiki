Each document is stored within it's own folder in the repository. Different versions of the same document are also stored in the same folder - as to keep all of one document in one place.

## Document Folder Structure
Within each documents folder, the main document which gets compiled should be called `main.tex`, to achieve consistency between the documents. It's up to the person who is typesetting to decide if they want to place all the document's content into the `main.tex` file or to make a folder called `sections` and put the content in suitably named `.tex` files within there. Generally good practice is to use the subfolder method for long documents as this keeps the project tidy.

Assets for each document are to be stored within a `assets` folder within the document's folder.

There are a number of assets which all the documents will require access to, for example the logos used on the front & back pages as well as the global preamble. These are stored in the root of the repository with their names prepended with `global-`. 

Names of all files and folders should be lowercase with hyphens used in place of spaces where required. 

## Additional Folders
Additional folders, for development or templates, should have a name prepended with `00-` which will isolate them away from the rest of the folders in the repo.