What is Sphinx?

In simplest terms, the sphinx takes in your .rst files and converts them to HTML, and all that is done using just a bunch of commands! Major Python libraries like [Django](https://docs.djangoproject.com/en/4.0/), [NumPy](https://numpy.org/doc/stable/reference/), [SciPy](https://docs.scipy.org/doc/scipy/reference/), [Scikit-Learn](https://scikit-learn.org/stable/), [Matplotlib](https://matplotlib.org/), and many more are written using Sphinx. Now, it’s our turn to use it, let’s dive in.

Installing Sphinx:

pip install sphinx sphinx_rtd_theme
This will install the sphinx package and along with it the theme(optional) which will make our website shine out.

Folder Structure:

To begin with, you can clone my [Github repository](https://github.com/Raxy45/sphinx_basics) which has a structure given below. In it, the maths houses our python code, which needs to be documented and our documentation will go inside our docs folder.

📦sphinx_basics
 ┣ 📂docs
 ┗ 📂maths
 ┃ ┣ 📜add.py
 ┃ ┣ 📜divide.py
 ┃ ┣ 📜multiply.py
 ┃ ┣ 📜subtract.py
 ┃ ┗ 📜__init__.py
Generally, this is the convention being used in which your code will be in a source directory(in our case maths directory) and docs will house your documentation. Now that you’re all wired up. Follow the steps given below:

Step 1: Sphinx-quickstart

Run the below command inside your docs folder

sphinx-quickstart
After running the command, accept the defaults. It’ll look something like this:


Example of sphinx-quickstart
sphinx-quickstart is an interactive tool that asks some questions about your project and then generates a complete documentation directory along with a make.bat file, which will be used later to generate HTML.

Step 2: Editing conf.py file

Go to your conf.py file and uncomment line numbers 13,14 and 15. Change the os.path.abspath('.') to os.path.abspath('..'). Here, we tell sphinx that the code is residing outside of the current docs folder.

Now go to the extensions part and add the extensions given below


Updated extensions list
Lastly, go to themes and replace ‘alabaster’ with ‘sphinx_rtd_theme’, The complete updated conf.py file is given below:


Final conf.py file
Step 3: Generating .rst files

Till now, your docs folder has index.rstwhich’ll be the landing page of your documentation. But we haven’t generated maths.rst, which has our python code.

Go to the parent folder sphinx_basics, and run the command:

sphinx-apidoc -o docs maths/

In this command, we tell sphinx to grab our code from the maths folder and output the generated .rst files in the docs folder. After this command, you’ll see the maths.rst and modules.rst generated in your docs.

Step 4: Including module.rst and generating html

Now, include the generated modules.rst file in your index.rst


The [index.rst](https://gist.github.com/Raxy45/ea71369fa0345113534b2911ea667557) file
And then we’re all set to generate the beautiful documentation, go inside of your docs folder and run the command

make html

That’s it!!!. You can see the HTML files generated inside of your _build folder in docs and the HTML will look like


The landing page of your documentation website

The maths package
Also, in addition to this, you can search for any methods, sub-packages, etc on the search page


The search page
That was it! All the heavy lifting of creating the HTML documentation was done by Sphinx.

Now, suppose you did some changes to your code and now you want to rebuild that HTML, Go to your docs folder and write

make clean html
followed by

make html
This will rebuild your HTMLs while taking into consideration your changes.

Also, you can change the [themes](https://sphinx-themes.org/#themes) and try different ones; change the documentation format by formatting docstrings and many more!