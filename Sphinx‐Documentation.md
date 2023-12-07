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

