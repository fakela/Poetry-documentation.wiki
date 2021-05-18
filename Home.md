## Welcome to the Poetry-documentation wiki!

Poetry is a tool for dependency management and packaging in Python. It allows you to declare the libraries your project depends on and it will manage (install/update) them for you. Keeping track of all these packages and making sure they are up to date (or set to the specific versions you need) is tricky. Bower to the rescue!



Poetry comes with all the tools you might need to manage your projects in a deterministic way.
SHARE YOUR WORK
Publish
Make your work known by publishing it to PyPI

CHECK THE STATE OF YOUR DEPENDENCIES
Track
Having an insight into your project's dependencies is just one command away.

Assume your reader is an experienced Python developer who has developed and published Python
packages to PyPi in the past using a standard toolchain, but they have never heard of Poetry before.
You may assume they’re familiar with more common Python package management tools (e.g. Conda,
virtualenv, pipenv, pip) as well as the steps involved in publishing a package to PyPI. 


Dependency management#
Composer is not a package manager in the same sense as Yum or Apt are. Yes, it deals with "packages" or libraries, but it manages them on a per-project basis, installing them in a directory (e.g. vendor) inside your project. By default, it does not install anything globally. Thus, it is a dependency manager. It does however support a "global" project for convenience via the global command.

This idea is not new and Composer is strongly inspired by node's npm and ruby's bundler.

Suppose:

You have a project that depends on a number of libraries.
Some of those libraries depend on other libraries.
Composer:

Enables you to declare the libraries you depend on.
Finds out which versions of which packages can and need to be installed, and installs them (meaning it downloads them into your project).
You can update all your dependencies in one command.
See the Basic usage chapter for more details on declaring dependencies.

System Requirements#
Composer requires PHP 5.3.2+ to run. A few sensitive php settings and compile flags are also required, but when using the installer you will be warned about any incompatibilities.

To install packages from sources instead of plain zip archives, you will need git, svn, fossil or hg depending on how the package is version-controlled.

Composer is multi-platform and we strive to make it run equally well on Windows, Linux and macOS.

