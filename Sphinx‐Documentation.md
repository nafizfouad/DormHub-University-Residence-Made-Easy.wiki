# Getting Started
Sphinx focuses on documentation, in particular handwritten documentation, however, Sphinx can also be used to generate blogs, homepages and even books. Much of Sphinx’s power comes from the richness of its default plain-text markup format, [reStructuredText](https://www.sphinx-doc.org/en/master/usage/restructuredtext/index.html), along with its [significant extensibility capabilities](https://www.sphinx-doc.org/en/master/development/index.html).
# Quick guide
### 1. 
```
pip install -r requirements.txt
```
Note: Sphinx and Rinohtype are already inside the requirements.txt file. If you wish to install them in the virtual environment of the project you’re working on use the following commands below.
```
pip install Sphinx
pip install rinohtype
```
### 2.Create a docs directory and cd into this directory.
```
mkdir docs
cd docs
```
### 3. Setup Sphinx
```
Setup Sphinx
```
### 4. Open source/conf.py
Configure path to root directory. The path should point to the root directory of the project and looking at the project structure, from conf.py we should reach the root by going up two parent directories.
![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*OlJexT1WRuXWltzXRfy1Ug.png)

# Sphinx-Simple PDF
This Sphinx extension provides an easy way to build beautiful PDFs based on CSS rules. 
It contains: 
* A PDF specific, CSS based Sphinx theme: sphinx_simplepdf. 
* A Sphinx builder, called simplepdf
## Building PDF
```
make simplepdf
```
## if-builder
if-builder can be used to define builder specific content. 
The content of the directive gets added to the documentation only, if the provided directive
argument matches the chosen builder name. The argument is case-insensitive. 
```
.. if-builder:: simplepdf
 .. toctree::
 my_files
 specific_pdf_file
.. if-builder:: html
 .. toctree::
```
## if-include 
if-include can be used to include files only when the specified builder is used. This is the same
as using a include nested in a if-builder statement. You can list multiple files and use different
builders. 
```
.. if-include:: simplepdf
```
## pdf-include
includes a PDF file inside the the HTML code. The browser decides mostly, what kind of PDFviewer. 
```
.. pdf-include:: _static/SimplePDF_test.pdf
```
## Predefined css classes 

### Page-Breaks
Some Sphinx directives allow to use the option :class: . 
If this is set to break , then a page break will be introduced in front of the element. 
```
.. csv-table:: CSV Table
 :file: example.csv
 :class: break
```
### Page Orientation
The default orientation is portrait. To change the page orientation for a side, you can add the css
class ssp-landscape to 
* directives supporting the option :class:
* or by using the .. rst-class:: directive in the document with classes as arguments 
* or by using the .. container:: directive with the options for the used classes 
```
.. rst-class:: break_before, ssp-landscape, break_after
.. csv-table:: CSV Table
 :file: example.csv
.. or as alternaitve
.. container:: break_before ssp-landscape
 **Landscape page orientation**
 .. csv-table:: CSV Table
 :file: /_static/example.csv
 :header-rows: 2
```
## Table content wrap 
```
.. list-table::
 :widths: 10,80
 :class: ssp-table-wrap
```
## Table Size
```
.. container:: break_before ssp-landscape
 .. csv-table:: CSV Table
 :file: /_static/example.csv
 :class: ssp-tiny
```
