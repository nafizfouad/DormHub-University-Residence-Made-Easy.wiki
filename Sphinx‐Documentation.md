<a name="br1"></a> 

2

Table of Contents 

[Quickstart ](#br4)

[5](#br4)

[Installation ](#br5)

[6](#br5)

[6](#br5)

[6](#br5)

[6](#br5)

[6](#br5)

[6](#br5)

[7](#br6)

[• ](#br5)

[From PyPi ](#br5)

[• ](#br5)

[From source ](#br5)

[Requirements ](#br5)

[• ](#br5)

[• ](#br6)

[• ](#br5)

[macOS installation ](#br5)

[• ](#br5)

[Windows installation ](#br5)

[Using Sphinx-SimplePDF directives ](#br6)

[ReadTheDocs conﬁguration ](#br6)

[• ](#br6)

[7](#br6)

[Building PDF ](#br7)

[8](#br7)

[Conﬁguration ](#br7)

[8](#br7)

[8](#br7)

[• ](#br7)

[simplepdf_vars ](#br7)

[• ](#br9)

[Conﬁg vars ](#br9)

[Examples ](#br10)

[10](#br9)

[11](#br10)

[11](#br10)

[11](#br10)

[11](#br10)

[11](#br10)

[12](#br11)

[12](#br11)

[13](#br12)

[13](#br12)

[13](#br12)

[13](#br12)

[• ](#br10)

[• ](#br10)

[Color selection ](#br10)

[File references ](#br10)

[SimplePDF docs ](#br10)

[• ](#br10)

[• ](#br10)

[• ](#br10)

[simplepdf_ﬁle_name ](#br10)

[• ](#br11)

[simplepdf_debug ](#br11)

[• ](#br11)

[simplepdf_use_weasyprint_api ](#br11)

[simplepdf_weasyprint_ﬂags ](#br12)

[simplepdf_weasyprint_timeout ](#br12)

[simplepdf_theme ](#br12)

[• ](#br12)

[• ](#br12)

[• ](#br12)

[• ](#br12)

[simplepdf_theme_options ](#br12)

[Directives ](#br13)

[14](#br13)

[14](#br13)

[15](#br14)

[• ](#br13)

[if-builder ](#br13)

[if-include ](#br14)

[• ](#br14)

[PDF only ](#br15)

[16](#br15)

[16](#br15)

[16](#br15)

[• ](#br15)

[pdf-include ](#br15)

[• ](#br15)

[Options ](#br15)



<a name="br2"></a> 

3

[• ](#br15)

[width / height ](#br15)

[page ](#br16)

[16](#br15)

[17](#br16)

[17](#br16)

[• ](#br16)

[• ](#br16)

[toolbar ](#br16)

[CSS voodoo ](#br16)

[17](#br16)

[18](#br17)

[18](#br17)

[18](#br17)

[19](#br18)

[19](#br18)

[19](#br18)

[20](#br19)

[20](#br19)

[• ](#br17)

[Predeﬁned css classes ](#br17)

[• ](#br17)

[Page breaks ](#br17)

[• ](#br17)

[Page Orientation ](#br17)

[Table content wrap ](#br18)

[Table size ](#br18)

[• ](#br18)

[• ](#br18)

[• ](#br18)

[Sphinx-Needs elements ](#br18)

[• ](#br19)

[Customizing theme ](#br19)

[• ](#br19)

[conﬁg() functions ](#br19)

[Technical details ](#br19)

[20](#br19)

[20](#br19)

21

[• ](#br19)

[Workﬂow ](#br19)

• 

DEMO project 

Changelog 

21

21

22

22

23

23

23

23

• 

Release 1.6 

Release 1.5 

Release 1.4 

Release 1.3 

Release 1.2 

Release 1.1 

Release 1.0 

• 

• 

• 

• 

• 

• 

License 

23



<a name="br3"></a> 

4

**Sphinx-SimplePDF** 

This Sphinx extension provides an easy way to build beautiful PDFs based on CSS rules. 

It contains: 

• A PDF speciﬁc, CSS based Sphinx theme:  sphinx\_simplepdf . 

• A Sphinx builder, called  simplepdf 

• [Directives ](#br13)to 

◦ control diﬀerent structures and content for  HTML and  PDF builds. 

◦ embed PDF inside HTML views. 

It is using [weasyprint ](https://weasyprint.org/)as PDF generator. 

Z  **Note** 

This extension is in a beta phase. 

It is not bug free and documentation is also missing some minor stuﬀ. You can help us to

make it better by reporting bugs or by providing code/docs changes via a PR. The code is

available on github: [useblocks/sphinx-simplepdf ](https://github.com/useblocks/sphinx-simplepdf)



<a name="br4"></a> 

5

Showcase

Showcase 

Sphinx-SimplePDF Documentation 

The PDF is based on the current HTML documentation. 

Download PDF 

Sphinx-SimplePDF Demo 

A PDF containing diﬀerent content types to check the handling of them by Sphinx-SimplePDF. 

Download PDF 

Quickstart 

Install via  pip install sphinx-simplepdf . 

Then inside your Sphinx documentation folder run  make simplepdf . Your PDF is available under

\_build/simplepdf . 

Color and images can be changed by setting  simplepdf\_vars inside your  conf.py ﬁle: 

simplepdf\_vars = {

'primary': '#333333',

'links': '#FF3333',

}

For more conﬁguration options take a look into [Conﬁguration ](#br7). 

For PDF/HTML speciﬁc content, use the  if-builder directive. 

\# conf.py

extensions = ['sphinx\_simplepdf']

\# rst file

.. **if-builder**:: simplepdf

.. **toctree**::

my\_files

specific\_pdf\_file



<a name="br5"></a> 

6

Showcase

.. **if-builder**:: html

.. **toctree**::

my\_files

Other HTML specific content, which will not be part of the PDF.

Installation 

From PyPi 

pip install sphinx-simplepdf

From source 

git clone git@github.com:useblocks/sphinx-simplepdf.git

cd sphinx-simplepdf

pip install .

Requirements 

Sphinx-SimplePDF requires Sphinx version >= 4.4.4 to properly render the Table of Content with

page counts. 

macOS installation 

If you are using macOS as operating system, the chance is high that the package pango gets not

automatically installed when installing Sphinx-SimplePDF . 

In this case please run also  brew install pango . 

Windows installation 

Sphinx-SimplePDF is based on WeasypPrint, which is not so easy to get installed on Windows. 

Please follow their instructions about [how to install WeasyPrint on Windows ](https://doc.courtbouillon.org/weasyprint/stable/first_steps.html#windows). 



<a name="br6"></a> 

7

Showcase

Using Sphinx-SimplePDF directives 

Sphinx-SimplePDF can be called directly after the installation. 

However,   if   you   want   to   use   the   included   directives,   like  [if-builder](#br13) ,   you   need   to   add   Sphinx-

SimplePDF to the list of extensions in your  conf.py ﬁle: 

extensions = [

'sphinx\_simplepdf',

\# additional extensions

]

ReadTheDocs conﬁguration 

Sphinx-SimplePDF can be also used on [Read](https://readthedocs.io) [The](https://readthedocs.io) [Docs](https://readthedocs.io) [(RTD)](https://readthedocs.io) to generate your PDF. As it is not

supported by RTD by default, you need to create a  .readthedocs.yaml conﬁguration ﬁle on the

root level of our project. 

You can take the one from Sphinx-SimplePDF as a good example: 

\# .readthedocs.yaml

\# Read the Docs configuration file

\# See https://docs.readthedocs.io/en/stable/config-file/v2.html for

details

\# Required

version: 2

\# Set the version of Python and other tools you might need

build:

os: ubuntu-22.04

apt\_packages:

\- default-jre # This seems to be ignored

tools:

python: "3.9"

\# We can only define the content of the final deployment, if we do

the complete build on our own.apt\_packages:

\# So we need to handle package installation, build start and

copying the right files for deployment.

commands:

\- pip install .

\- pip install -r demo/doc-requirements.txt

\- sphinx-build -M simplepdf demo demo/\_build # Use a different

build-folder for a really clean build

\- pip install -r docs/doc-requirements.txt

\- sphinx-build -M simplepdf docs docs/\_build2 # Use a different



<a name="br7"></a> 

8

Showcase

build-folder for a really clean build

\- cp demo/\_build/simplepdf/Sphinx-SimplePDF-DEMO.pdf docs/

\_static/Sphinx-SimplePDF-DEMO.pdf

\- cp docs/\_build2/simplepdf/Sphinx-SimplePDF.pdf docs/\_static/

Sphinx-SimplePDF.pdf

\- sphinx-build -M html docs docs/\_build # HTML latest, because

it needs the built PDF files

\- mkdir -p \_readthedocs/html/

\- cp -r docs/\_build/html/\* \_readthedocs/html/

Building PDF 

Inside your  docs folder, run: 

make simplepdf

or for more control: 

sphinx-build -M simplepdf . \_build

Conﬁguration 

simplepdf\_vars 

Sphinx-SimplePDF provides the conﬁg variable  simplepdf\_vars , which must be a dictionary. The

key is used as identiﬁer inside scss-ﬁles and the value must be a css/scss compatible string. 

Example conf.py 

simplepdf\_vars = {

'primary': '#FA2323',

'secondary': '#379683',

'cover': '#ffffff',

'white': '#ffffff',

'links': 'FA2323',

'cover-bg': 'url(cover-bg.jpg) no-repeat center',

'cover-overlay': 'rgba(250, 35, 35, 0.5)',

'top-left-content': 'counter(page)',



<a name="br8"></a> 

9

Showcase

'bottom-center-content': '"Custom footer content"',

}

This values are used then inside the scss ﬁles, which deﬁne the PDF layout. 



<a name="br9"></a> 

10

Showcase

Conﬁg vars 

primary : 

Primary color 

primary\_opaque : 

Primary



color



with



opaqueness.



Example

rgba(150, 26, 26, .

\5)



secondary : 

cover : 

Secondary color 

Text color on the cover 

white : 

A color representing white 

Color for links 

links : 

cover-bg : 

Cover   background   image.   Can   be   a   single   color   or   even   an

image path. 

cover-overlay : 

RBG   based   color   overlay   for   the   cover-image.   Example:

rgba(250, 35, 35, 0.5) 

top-left-content : 

Text   or   css   function   to   display   on   pdf   output.   Example:

counter(page) 

top-center-content : 

top-right-content : 

Text or css function to display on pdf output. 

Text or css function to display on pdf output. 

Text or css function to display on pdf output. 

Text or css function to display on pdf output. 

Text or css function to display on pdf output. 

bottom-left-content : 

bottom-center-content : 

bottom-right-content : 

All



variables



are



deﬁned

. 



inside

/themes/sphinx\_simplepdf/sttuc/stles/sources/

\_variables.scss



<a name="br10"></a> 

11

Showcase

Z  **Hint** 

If a content-string shall be set, please make sure to use extra *“* around the string. Example:

*‘bottom-center-content’: ‘“Custom footer content”’* . 

Examples 

The values from the conﬁguration are taken as they are and injected into  scss ﬁles, which are

used to generate the css ﬁles. So each value or command, which is supported by  scss , can be

set. 

Color selection 

simplepdf\_vars = {

'primary': '#FA2323',

'cover-overlay': 'rgba(250, 35, 35, 0.5)',

}

File references 

simplepdf\_vars = {

'cover-bg': 'url(cover-bg.jpg) no-repeat center'

}

The ﬁle path must be relative to the Sphinx \_static folder. So in the above example the image is

/\_static/cover-bg-

stored under  jpg

. 

SimplePDF docs 

This is  simplepdf\_vars as it is used inside the Sphinx-SimplePDF  conf.py ﬁle: 

simplepdf\_vars = {

'cover-overlay': 'rgba(150, 26, 26, 0.7)',

'cover-bg': 'url(cover-bg.jpg) no-repeat center'

}



<a name="br11"></a> 

12

Showcase

simplepdf\_ﬁle\_name 

New in version 1.5. 

File name of the resulting PDF ﬁle in the  simplepdf build folder. If not set, the project name is

used. 

File name and extension can be set. But it should not be used to manipulate the output path. 

Example: 

simplepdf\_file\_name = "my\_cool.pdf"

Default: project name 

simplepdf\_debug 

A boolean value. If set to  True , Sphinx-SimplePDF will add some debug information add the end

of the PDF. 

This contains data about the used Python Environment and the Sphinx project. It is mainly used if

any problems occur and extra information is needed. 

simplepdf\_debug = True 

You can see an example in our  PDF Demo at the end of the ﬁle. 

q  **Warning** 

The debug output contains absolute ﬁle paths and maybe other critical information. Do not

use for oﬃcial PDF releases. 

simplepdf\_use\_weasyprint\_api 

New in version 1.6. 

This forces simplepdf to use the weasyprint [python](https://doc.courtbouillon.org/weasyprint/stable/api_reference.html#python-api) [API](https://doc.courtbouillon.org/weasyprint/stable/api_reference.html#python-api) instead of calling the binary via subproces.

simplepdf\_use\_weasyprint\_api = True 



<a name="br12"></a> 

13

Showcase

q  **Warning** 

Other variables like [simplepdf_weasyprint_ﬂags ](#br12)will not work when using the API. 

simplepdf\_weasyprint\_ﬂags 

New in version 1.5. 

List of ﬂags to pass to weasyprint subprocess. This may be helpfull in debugging the pdf creation 

simplepdf\_weasyprint\_flags = ['-v'] 

q  **Warning** 

The ﬂags should only pass switches to weasyprint , input and output ﬁle names are appended

by Sphinx-SimplePDF 

simplepdf\_weasyprint\_timeout 

New in version 1.5. 

In rare cases weasyprint seems to run into inﬁnite loops during processing of the input ﬁle. To

avoid   blocking   CI   jobs   a   timeout   can   be   conﬁgured.   The   build   is   aborted   with   a

subprocess.TimeoutExpired exception. 

simplepdf\_weasyprint\_timeout = 300 

simplepdf\_theme 

New in version 1.5. 

Add custom theme for simplepdf. This overrides the default theme  simplepdf\_theme 

simplepdf\_theme\_options 

New in version 1.5. 



<a name="br13"></a> 

14

Showcase

Additional options for the theme. The default theme  simplepdf\_theme inherits all options from

the Sphinx Basic Theme . 

simplepdf\_theme options: 

nocover : 

Do not display cover pages (front and back cover) 

Directives 

q  **Warning** 

To use the directives, your  conf.py ﬁle must contain Sphinx-SimplePDF in the extension list: 

extensions = [

'sphinx\_simplepdf',

\# additional extensions

]

if-builder 

if-builder can be used to deﬁne builder speciﬁc content. 

The   content   of   the   directive   gets   added   to   the   documentation   only,   if   the   provided   directive

argument matches the chosen builder name. The argument is case-insensitive. 

Example 

.. **if-builder**:: simplepdf

.. **toctree**::

my\_files

specific\_pdf\_file

.. **if-builder**:: html

.. **toctree**::



<a name="br14"></a> 

15

Showcase

my\_files

Other HTML specific content, which will not be part of the PDF.

\# Call examples

make simplepdf

sphinx-build -M html . \_build

q  **Warning** 

if-builder may not be taken into account, if a Sphinx incremental build is performed. Be

sure to always use a clean ﬁrst build, after a builder switch. 

Z  **Note** 

Why not using the  .. only:: directive? 

The  only directive works diﬀerently and does not support for instance  toctree and other

mechanism for controlling the documentation structure. 

if-include 

if-include can be used to include ﬁles only when the speciﬁed builder is used. This is the same

as using a include nested in a if-builder statement. You can list multiple ﬁles and use diﬀerent

builders. 

.. **if-builder**:: simplepdf

.. **include**:: ./path/to/my/file.xy

.. **include**:: ./path/to/my/other/file.xy

is the same as 

.. **if-include**:: simplepdf



<a name="br15"></a> 

16

Showcase

./path/to/my/file.xy

./path/to/my/other/file.xy

q  **Warning** 

in some cases content meant for html only builds will get included in the PDF if you build the

html documentation and do not delete the build ﬁles. 

Always make sure to use  make clean or similar to delete build ﬁles before building the PDF. 

The following chapter should only be visible in the PDF version of this documentation 

PDF only 

only visible in PDF 

pdf-include 

Includes   a   PDF   ﬁle   inside   the   the   HTML   code.   The   browser   decides   mostly,   what   kind   of   PDF-

viewer. 

.. **pdf-include**:: \_static/SimplePDF\_test.pdf

Options 

For   more   options   of   how   to   conﬁgure   the   PDF   viewer,   take   a   look   into   the   documentation   of

[sphinxcontrib-pdfembed ](https://github.com/SuperKogito/sphinxcontrib-pdfembed#parameters)

width / height 

Provide a number and unit for width/height. 

Examples:  :width: 50% ,  height: 800px . 

Defaults: 

:width: 100% 

:height: 400px . 



<a name="br16"></a> 

17

Showcase

.. **pdf-include**:: \_static/SimplePDF\_test.pdf

**:width:** 40%

**:height:** 200px

page 

Specify the page to show when PDF gets loaded. 

Default: *None* 

If not given the browser decides what page to open (normally page 1) and may also reuse the last

seen page number. 

.. **pdf-include**:: \_static/SimplePDF\_test.pdf

**:page:** 2

toolbar 

If set to  0 , the toolbar is hidden in most browsers (seems not to work on Firefox). 

Default:  1  

.. **pdf-include**:: \_static/SimplePDF\_test.pdf

**:toolbar:** 0

CSS voodoo 

The PDF layout is conﬁgured via CSS ﬁles and their deﬁnitions. 

You can use some Sphinx mechanism to set speciﬁc CSS class inside the rst, so that you can

control the output a little bit. 



<a name="br17"></a> 

18

Showcase

Predeﬁned css classes 

Page breaks 

Some Sphinx directives allow to use the option  :class: . 

If this is set to  break , then a page break will be introduced in front of the element. 

Example : 

.. csv-table:: CSV Table

:file: example.csv

:class: **break**

Page Orientation 

The default orientation is portrait. To change the page orientation for a side, you can add the css

class  ssp-landscape to 

• directives supporting the option  :class: 

• or by using the  .. rst-class:: directive in the document with classes as arguments 

• or by using the  .. container:: directive with the options for the used classes 

Examples : 

.. rst-class:: break\_before, ssp-landscape, break\_after

.. csv-table:: CSV Table

:file: example.csv

.. **or as** alternaitve

.. container:: break\_before ssp-landscape

\*\*Landscape page orientation\*\*

.. csv-table:: CSV Table

:file: /\_static/example.csv

:header-rows: 2

If the default page orientation is changed to landscape, you can use  ssp-portrait to change to

portrait. 



<a name="br18"></a> 

19

Showcase

Table content wrap 

By default table content is wrapped at whitespaces. If you have table content that can not be

wrapped due to side limitations, the table is drawn out of the margins. This behaviour can be

changed   by   using   the   css   class   ssp-table-wrap  .   This   allows   the   table   to   break   the   content

anywhere. 

This   requires   a   ﬁxed   table   layout,   so   you   have   to   set   the   widths  options   (or   e.g.   colwidths

option in needtable) to get good results. 

This   option   is   by   default   added   to   all   Sphinx-Needs  elements   or   could   be   explicitly   set   by

applying the  ssp-table-wrap as  style option to  Sphinx-Needs directives. 

Example : 

.. list-table::

:widths: 10,80

:class: ssp-table-wrap

Table size 

ssp-tinier and  ssp-tiny can be set for a table to reduce the font-size and the internal padding

of rows and columns. Together with [Page Orientation ](#br17)huge tables can be presented inside a PDF. 

Example : 

.. container:: break\_before ssp-landscape

.. csv-table:: CSV Table

:file: /\_static/example.csv

:class: ssp-tiny

Take a look into our [Demo PDF ](file:///_static/Sphinx-SimplePDF-DEMO.pdf)for some examples of how tables could look like. 

Sphinx-Needs elements 

This works also for most Sphinx-Needs elements. 

Example : 

.. spec:: Specification Example

:id: SPEC\_001

:style: **break**

or for  needtable : 



<a name="br19"></a> 

20

Showcase

.. needtable::

:filter: 'sphinx' **in** tags

:class: **break**

Customizing theme 

conﬁg() functions 

Inside   scss  ﬁles   you   can   use   config(name, default)  to   get   access   to   the   values   from

simplepdf\_vars . 

The default values is used, if the name can not be found inside  simplepdf\_vars , which is the

normal case, as  simplepdf\_vars is an empty dictionary by default. 

Technical details 

The sphinx-simplepdf registers the following stuﬀ: 

/builders/

A sphinx builder, called  simplepdf . Code inside  simplepdf.py

. 

/themes/

A sphinx theme, called  sphinx-simplepdf . Files under  sphinx\_simplepdf

. 

During package installation, builder and theme get registered for Sphinx. This is done via the

enytry\_\_points mechanism. 

'static/js/\*.js',

'static/fonts/\*.\*'

]},

include\_package\_data=**True**,

\# See http://www.sphinx-doc.org/en/stable/

theming.html#distribute-your-theme-as-a-python-package

entry\_points={

'sphinx.html\_themes': [

'simplepdf\_theme =

sphinx\_simplepdf.themes.simplepdf\_theme',

Workﬂow 

1\. User calls  make simplepdf . 

