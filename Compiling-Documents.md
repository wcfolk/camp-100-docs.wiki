The documents are to be compiled using LuaLaTeX. The documents will require a compile chain of at least two compiles, as this ensures cross-references (page numbering, table of contents, etc) and the graphics are correct. The compiler should complain if it thinks you need to re-run the compilation.

The documents are setup to use the Quicksand font, as in line with the Camp 100 style guides. You will need to install this font on your computer to be able to compile the document and ensure that LuaLaTeX is able to identify where the font has been installed. If this is in a non-standard place, you will need to indicate this in the preamble. 

## Installing Quicksand
It is suggested to install the Dafont distributed variant of Quicksand as this comes with a Light-Oblique variant of the font which replicates italics to an acceptable degree. Quicksand does not come with an italic variant from any font distributor; and the Google Docs implementation of Quicksand does not contain a italic variant, rather it leans the font slightly - replicating italics. [Download Quicksand from Dafont](https://www.dafont.com/quicksand.font).

On a Fedora 39 (KDE) machine, the Quicksand default installation path, which LuaLaTeX was able to identify is as follows:
```sh
/usr/local/share/fonts/q
```
