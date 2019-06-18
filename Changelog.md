# Changelog

This is the changelog for all versions prior to 2.0. Newer changelogs may be found [here](https://github.com/Nathan2055/pydown/releases).

## 1.4 - July 5, 2013
* All of the code now exists in separate files
* Add the function library, see `https://github.com/Nathan2055/pydown/wiki/Functions <https://github.com/Nathan2055/pydown/wiki/Functions>`_
* Fixed the wrappers, ``import pydown`` and ``python -m pydown`` should work fine now
* Added a ``debug.py`` file which contains the old functions and old interface in one file, will be removed in the future

## 1.3 - June 19, 2013
* This update was an accident, and contained nothing different.

## 1.2.2 - June 19, 2013
* Updated README
* Fixed issues is the ``setup.py`` file

## 1.2.1 - May 14, 2013
* Updated ``setup.py``, the install now requires ``setuptools`` or ``distribute`` but also now includes a Python Egg

## 1.2 - May 13, 2013
* Added downloading functions, will document in a few days, for now I've commented the code in the source
* Removed unused code files to clean distro

## 1.1 - April 23, 2013
* The main script has been completely rewritten, it now collects all of the info it needs and THEN works on the download
* The package has been revamped, it will now execute properly when called
* Two unused code files, ``natfun.py`` and ``oldCode.py``, have been added to the package (they contain some unused functions and the pre 1.1 code, respectively)
* Implemented new packaging structure which began development back in 1.0.1

## 1.0.1 - April 17, 2013
* Updated documentation to remove old mentions of the working name "pyget" and generally clean it up
* Added gzip package, planned to become the only distributed package

## 1.0.0 - April 16, 2013
* Initial release
