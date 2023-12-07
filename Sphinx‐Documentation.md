  Installing Sphinx — Sphinx documentation               {"ad\_free": true, "api\_host": "https://readthedocs.org", "builder": "sphinx", "canonical\_url": null, "docroot": "/doc/", "features": {"docsearch\_disabled": false}, "global\_analytics\_code": "UA-17997319-1", "language": "en", "page": "usage/installation", "programming\_language": "py", "project": "sphinx", "proxied\_api\_host": "/\_", "source\_suffix": ".rst", "subprojects": {}, "theme": "sphinx13", "user\_analytics\_code": "UA-72398003-3", "version": "master"} READTHEDOCS\_DATA = JSON.parse(document.getElementById('READTHEDOCS\_DATA').innerHTML); 

[![logo](./Installing Sphinx — Sphinx documentation_files/sphinx-logo.svg)](https://www.sphinx-doc.org/en/master/index.html)

Sphinx
======

### Navigation

*   [Documentation](https://www.sphinx-doc.org/en/master/index.html) »
*   [Installing Sphinx](https://www.sphinx-doc.org/en/master/usage/installation.html)

 document.getElementById('searchbox').style.display = "block"

### On this page

*   [Installing Sphinx](https://www.sphinx-doc.org/en/master/usage/installation.html#)
    *   [Overview](https://www.sphinx-doc.org/en/master/usage/installation.html#overview)
    *   [Linux](https://www.sphinx-doc.org/en/master/usage/installation.html#linux)
        *   [Debian/Ubuntu](https://www.sphinx-doc.org/en/master/usage/installation.html#debian-ubuntu)
        *   [RHEL, CentOS](https://www.sphinx-doc.org/en/master/usage/installation.html#rhel-centos)
        *   [Other distributions](https://www.sphinx-doc.org/en/master/usage/installation.html#other-distributions)
    *   [macOS](https://www.sphinx-doc.org/en/master/usage/installation.html#macos)
        *   [Homebrew](https://www.sphinx-doc.org/en/master/usage/installation.html#homebrew)
        *   [MacPorts](https://www.sphinx-doc.org/en/master/usage/installation.html#macports)
        *   [Anaconda](https://www.sphinx-doc.org/en/master/usage/installation.html#anaconda)
    *   [Windows](https://www.sphinx-doc.org/en/master/usage/installation.html#windows)
        *   [Chocolatey](https://www.sphinx-doc.org/en/master/usage/installation.html#chocolatey)
        *   [Other Methods](https://www.sphinx-doc.org/en/master/usage/installation.html#other-methods)
    *   [Installation from PyPI](https://www.sphinx-doc.org/en/master/usage/installation.html#installation-from-pypi)
        *   [Using virtual environments](https://www.sphinx-doc.org/en/master/usage/installation.html#using-virtual-environments)
    *   [Docker](https://www.sphinx-doc.org/en/master/usage/installation.html#docker)
    *   [Installation from source](https://www.sphinx-doc.org/en/master/usage/installation.html#installation-from-source)

### Site navigation

Get started

*   [Getting Started](https://www.sphinx-doc.org/en/master/usage/quickstart.html)
*   [Installing Sphinx](https://www.sphinx-doc.org/en/master/usage/installation.html#)
*   [Tutorial: Build your first project](https://www.sphinx-doc.org/en/master/tutorial/index.html)

User Guides

*   [Using Sphinx](https://www.sphinx-doc.org/en/master/usage/index.html)
*   [Writing Sphinx Extensions](https://www.sphinx-doc.org/en/master/development/index.html)
*   [LaTeX customization](https://www.sphinx-doc.org/en/master/latex.html)
*   [Sphinx Extensions API](https://www.sphinx-doc.org/en/master/extdev/index.html)

Community

*   [Get support](https://www.sphinx-doc.org/en/master/support.html)
*   [Contribute to Sphinx](https://www.sphinx-doc.org/en/master/internals/index.html)
*   [Sphinx FAQ](https://www.sphinx-doc.org/en/master/faq.html)
*   [Sphinx authors](https://www.sphinx-doc.org/en/master/authors.html)

Reference

*   [Command-Line Tools](https://www.sphinx-doc.org/en/master/man/index.html)
*   [Configuration](https://www.sphinx-doc.org/en/master/usage/configuration.html)
*   [Extensions](https://www.sphinx-doc.org/en/master/usage/extensions/index.html)
*   [reStructuredText](https://www.sphinx-doc.org/en/master/usage/restructuredtext/index.html)
*   [Glossary](https://www.sphinx-doc.org/en/master/glossary.html)
*   [Changelog](https://www.sphinx-doc.org/en/master/changes.html)
*   [Projects using Sphinx](https://www.sphinx-doc.org/en/master/examples.html)

Installing Sphinx[¶](https://www.sphinx-doc.org/en/master/usage/installation.html#installing-sphinx "Link to this heading")
===========================================================================================================================

*   [Overview](https://www.sphinx-doc.org/en/master/usage/installation.html#overview)
    
*   [Linux](https://www.sphinx-doc.org/en/master/usage/installation.html#linux)
    
*   [macOS](https://www.sphinx-doc.org/en/master/usage/installation.html#macos)
    
*   [Windows](https://www.sphinx-doc.org/en/master/usage/installation.html#windows)
    
*   [Installation from PyPI](https://www.sphinx-doc.org/en/master/usage/installation.html#installation-from-pypi)
    
*   [Docker](https://www.sphinx-doc.org/en/master/usage/installation.html#docker)
    
*   [Installation from source](https://www.sphinx-doc.org/en/master/usage/installation.html#installation-from-source)
    

Overview[¶](https://www.sphinx-doc.org/en/master/usage/installation.html#overview "Link to this heading")
---------------------------------------------------------------------------------------------------------

Sphinx is written in [Python](https://docs.python-guide.org/) and supports Python 3.9+. It builds upon the shoulders of many third-party libraries such as [Docutils](https://docutils.sourceforge.io/) and [Jinja](https://jinja.palletsprojects.com/), which are installed when Sphinx is installed.

Linux[¶](https://www.sphinx-doc.org/en/master/usage/installation.html#linux "Link to this heading")
---------------------------------------------------------------------------------------------------

### Debian/Ubuntu[¶](https://www.sphinx-doc.org/en/master/usage/installation.html#debian-ubuntu "Link to this heading")

Install either `python3-sphinx` using **apt-get**:

$ apt-get install python3-sphinx

If it not already present, this will install Python for you.

### RHEL, CentOS[¶](https://www.sphinx-doc.org/en/master/usage/installation.html#rhel-centos "Link to this heading")

Install `python-sphinx` using **yum**:

$ yum install python-sphinx

If it not already present, this will install Python for you.

### Other distributions[¶](https://www.sphinx-doc.org/en/master/usage/installation.html#other-distributions "Link to this heading")

Most Linux distributions have Sphinx in their package repositories. Usually the package is called `python3-sphinx`, `python-sphinx` or `sphinx`. Be aware that there are at least two other packages with `sphinx` in their name: a speech recognition toolkit (_CMU Sphinx_) and a full-text search database (_Sphinx search_).

macOS[¶](https://www.sphinx-doc.org/en/master/usage/installation.html#macos "Link to this heading")
---------------------------------------------------------------------------------------------------

Sphinx can be installed using [Homebrew](https://brew.sh/), [MacPorts](https://www.macports.org/), or as part of a Python distribution such as [Anaconda](https://www.anaconda.com/download/#macos).

### Homebrew[¶](https://www.sphinx-doc.org/en/master/usage/installation.html#homebrew "Link to this heading")

$ brew install sphinx-doc

For more information, refer to the [package overview](https://formulae.brew.sh/formula/sphinx-doc).

### MacPorts[¶](https://www.sphinx-doc.org/en/master/usage/installation.html#macports "Link to this heading")

Install either `python3x-sphinx` using **port**:

$ sudo port install py39-sphinx

To set up the executable paths, use the `port select` command:

$ sudo port select \--set python python39
$ sudo port select \--set sphinx py39-sphinx

For more information, refer to the [package overview](https://www.macports.org/ports.php?by=library&substr=py39-sphinx).

### Anaconda[¶](https://www.sphinx-doc.org/en/master/usage/installation.html#anaconda "Link to this heading")

$ conda install sphinx

Windows[¶](https://www.sphinx-doc.org/en/master/usage/installation.html#windows "Link to this heading")
-------------------------------------------------------------------------------------------------------

Sphinx can be install using [Chocolatey](https://chocolatey.org/) or [installed manually](https://www.sphinx-doc.org/en/master/usage/installation.html#windows-other-method).

### Chocolatey[¶](https://www.sphinx-doc.org/en/master/usage/installation.html#chocolatey "Link to this heading")

$ choco install sphinx

You would need to [install Chocolatey](https://chocolatey.org/install) before running this.

For more information, refer to the [chocolatey page](https://chocolatey.org/packages/sphinx/).

### Other Methods[¶](https://www.sphinx-doc.org/en/master/usage/installation.html#other-methods "Link to this heading")

Most Windows users do not have Python installed by default, so we begin with the installation of Python itself. To check if you already have Python installed, open the _Command Prompt_ (⊞Win\-r and type **cmd**). Once the command prompt is open, type **python --version** and press Enter. If Python is installed, you will see the version of Python printed to the screen. If you do not have Python installed, refer to the [Hitchhikers Guide to Python’s](https://docs.python-guide.org/) Python on Windows installation guides. You must install [Python 3](https://docs.python-guide.org/starting/install3/win/).

Once Python is installed, you can install Sphinx using **pip**. Refer to the [pip installation instructions](https://www.sphinx-doc.org/en/master/usage/installation.html#install-pypi) below for more information.

Installation from PyPI[¶](https://www.sphinx-doc.org/en/master/usage/installation.html#installation-from-pypi "Link to this heading")
-------------------------------------------------------------------------------------------------------------------------------------

Sphinx packages are published on the [Python Package Index](https://pypi.org/project/Sphinx/). The preferred tool for installing packages from _PyPI_ is **pip**. This tool is provided with all modern versions of Python.

On Linux or MacOS, you should open your terminal and run the following command.

$ pip install \-U sphinx

On Windows, you should open _Command Prompt_ (⊞Win\-r and type **cmd**) and run the same command.

C:\\> pip install -U sphinx

After installation, type **sphinx-build --version** on the command prompt. If everything worked fine, you will see the version number for the Sphinx package you just installed.

Installation from _PyPI_ also allows you to install the latest development release. You will not generally need (or want) to do this, but it can be useful if you see a possible bug in the latest stable release. To do this, use the `--pre` flag.

$ pip install \-U \--pre sphinx

### Using virtual environments[¶](https://www.sphinx-doc.org/en/master/usage/installation.html#using-virtual-environments "Link to this heading")

When installing Sphinx using pip, it is highly recommended to use _virtual environments_, which isolate the installed packages from the system packages, thus removing the need to use administrator privileges. To create a virtual environment in the `.venv` directory, use the following command.

$ python \-m venv .venv

You can read more about them in the [Python Packaging User Guide](https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/#creating-a-virtual-environment).

Warning

Note that in some Linux distributions, such as Debian and Ubuntu, this might require an extra installation step as follows.

$ apt-get install python3-venv

Docker[¶](https://www.sphinx-doc.org/en/master/usage/installation.html#docker "Link to this heading")
-----------------------------------------------------------------------------------------------------

Docker images for Sphinx are published on the [Docker Hub](https://hub.docker.com/). There are two kind of images:

*   [sphinxdoc/sphinx](https://hub.docker.com/r/sphinxdoc/sphinx)
    
*   [sphinxdoc/sphinx-latexpdf](https://hub.docker.com/r/sphinxdoc/sphinx-latexpdf)
    

Former one is used for standard usage of Sphinx, and latter one is mainly used for PDF builds using LaTeX. Please choose one for your purpose.

Note

sphinxdoc/sphinx-latexpdf contains TeXLive packages. So the image is very large (over 2GB!).

Hint

When using docker images, please use `docker run` command to invoke sphinx commands. For example, you can use following command to create a Sphinx project:

$ docker run \-it \--rm \-v /path/to/document:/docs sphinxdoc/sphinx sphinx-quickstart

And you can use the following command to build HTML document:

$ docker run \--rm \-v /path/to/document:/docs sphinxdoc/sphinx make html

For more details, please read [README file](https://hub.docker.com/r/sphinxdoc/sphinx) of docker images.

Installation from source[¶](https://www.sphinx-doc.org/en/master/usage/installation.html#installation-from-source "Link to this heading")
-----------------------------------------------------------------------------------------------------------------------------------------

You can install Sphinx directly from a clone of the [Git repository](https://github.com/sphinx-doc/sphinx). This can be done either by cloning the repo and installing from the local clone, on simply installing directly via **git**.

$ git clone https://github.com/sphinx-doc/sphinx
$ cd sphinx
$ pip install .

$ pip install git+https://github.com/sphinx-doc/sphinx

You can also download a snapshot of the Git repo in either [tar.gz](https://github.com/sphinx-doc/sphinx/archive/master.tar.gz) or [zip](https://github.com/sphinx-doc/sphinx/archive/master.zip) format. Once downloaded and extracted, these can be installed with **pip** as above.

© Copyright 2007-2023, the Sphinx developers. Created using [Sphinx](https://www.sphinx-doc.org/) 7.3.0.

  v: master

Languages

[en](https://www.sphinx-doc.org/en/master/usage/installation.html)

[ar](https://www.sphinx-doc.org/ar/master/usage/installation.html)

[ca](https://www.sphinx-doc.org/ca/master/usage/installation.html)

[de](https://www.sphinx-doc.org/de/master/usage/installation.html)

[ru](https://www.sphinx-doc.org/ru/master/usage/installation.html)

[es](https://www.sphinx-doc.org/es/master/usage/installation.html)

[fr](https://www.sphinx-doc.org/fr/master/usage/installation.html)

[it](https://www.sphinx-doc.org/it/master/usage/installation.html)

[ja](https://www.sphinx-doc.org/ja/master/usage/installation.html)

[ko](https://www.sphinx-doc.org/ko/master/usage/installation.html)

[pl](https://www.sphinx-doc.org/pl/master/usage/installation.html)

[pt-br](https://www.sphinx-doc.org/pt-br/master/usage/installation.html)

[sr](https://www.sphinx-doc.org/sr/master/usage/installation.html)

[zh-cn](https://www.sphinx-doc.org/zh-cn/master/usage/installation.html)

[zh-tw](https://www.sphinx-doc.org/zh-tw/latest/usage/installation.html)

Versions

[master](https://www.sphinx-doc.org/en/master/usage/installation.html)

Downloads

[PDF](https://www.sphinx-doc.org/_/downloads/en/master/pdf/)

On Read the Docs

[Project Home](https://readthedocs.org/projects/sphinx/)

[Builds](https://readthedocs.org/projects/sphinx/builds/)

[Downloads](https://readthedocs.org/projects/sphinx/downloads/)

On GitHub

[View](https://github.com/sphinx-doc/sphinx/blob/master/doc/usage/installation.rst)

[Edit](https://github.com/sphinx-doc/sphinx/edit/master/doc/usage/installation.rst)

Search

* * *

Hosted by [Read the Docs](https://readthedocs.org/) · [Privacy Policy](https://docs.readthedocs.io/page/privacy-policy.html)