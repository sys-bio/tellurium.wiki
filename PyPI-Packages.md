# Using PyPI

First, sign up for an account at pypi.org and test.pypi.org. Have one of the existing maintainers add you to the tellurium packages. Next, create the following `.pypirc` file in your home directory and substitute your own user name and password.

```
[distutils]
index-servers=
    pypi
    staging

[staging]
repository = https://test.pypi.org/legacy/
username = ...
password = ...

[pypi]
repository = https://upload.pypi.org/legacy/
username = ...
password = ...
```

## Uploading to test.pypi.org

Before releasing the final version of your software, you can upload it to the PyPI testing site to verify that it works on different computers. To do this, first install `twine`:

```bash
/path/to/python -m pip install twine
```

Then, run the following command for each of your `.whl` files:

```bash
/path/to/python -m twine upload --repository staging /path/to/.whl
```

If this command is successful, your package should show up when you browse test.pypi.org. Finally, to install your test.pypi.org package:

```bash
/path/to/python  -m pip install --index-url https://test.pypi.org/simple --extra-index-url https://pypi.org/simple package==<version>
```

## Building libsbml / tesbml

Build libsbml by following the official libsbml instructions. When it comes time to select which packages need to be built, use the following:
```bash
cmake -G"Visual Studio XX" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/path/to/install/libsbml -DLIBBZ_LIBRARY="BZLIP2-LIBRARY" -DLIBBZ_INCLUDE_DIR="/path/to/bzip2" -DLIBXML_LIBRARY="LIBXML2-LIBRARY" -DLIBXML_INCLUDE_DIR="/path/to/include/libxml2" -DLIBZ_LIBRARY="ZLIB-LIBRARY" -DLIBZ_INCLUDE_DIR="/path/to/include/zlib" -DENABLE_ARRAYS=ON -DENABLE_COMP=ON -DENABLE_DISTRIB=ON -DENABLE_DYN=ON -DENABLE_FBC=ON -DENABLE_GROUPS=ON -DENABLE_LAYOUT=ON -DENABLE_MULTI=OFF -DENABLE_QUAL=ON -DENABLE_RENDER=ON -DENABLE_REQUIREDELEMENTS=ON -DENABLE_SPATIAL=OFF -DWITH_CPP_NAMESPACE=OFF -DWITH_PYTHON=ON -DPYTHON_EXECUTABLE=/path/to/python -DPYTHON_INCLUDE_DIR=/path/to/python/include -DPYTHON_INSTALL_WITH_SETUP=ON -DPYTHON_USE_DYNAMIC_LOOKUP=ON (except Windows) -DSWIG_EXECUTABLE=/path/to/swig /path/to/src/libsbml
```

libSBML does not come with its own `setup.py` file, so you can create one manually. Copy the following into `/path/to/install/libsbml/bindings/python`:

```python
## @file    setup.py
## @brief   Python distutils code for libSBML Python module
## @author  Michael Hucka
## @author  Ben Bornstein
## @author  Ben Kovitz
## @author  Frank Bergmann (fbergman@caltech.edu)
## @author  J Kyle Medley
##
##<!---------------------------------------------------------------------------
## This file is part of libSBML.  Please visit http://sbml.org for more
## information about SBML, and the latest version of libSBML.
##
## Copyright (C) 2013-2016 jointly by the following organizations:
##     1. California Institute of Technology, Pasadena, CA, USA
##     2. EMBL European Bioinformatics Institute (EMBL-EBI), Hinxton, UK
##     3. University of Heidelberg, Heidelberg, Germany
##
## Copyright 2005-2010 California Institute of Technology.
## Copyright 2002-2005 California Institute of Technology and
##                     Japan Science and Technology Corporation.
##
## This library is free software; you can redistribute it and/or modify it
## under the terms of the GNU Lesser General Public License as published by
## the Free Software Foundation.  A copy of the license agreement is provided
## in the file named "LICENSE.txt" included with this software distribution
## and also available online as http://sbml.org/software/libsbml/license.html
##----------------------------------------------------------------------- -->*/

from setuptools import setup, Distribution

class BinaryDistribution(Distribution):
    """Distribution which always forces a binary package with platform name"""
    def has_ext_modules(foo):
        return True

setup(name             = "tesbml",
      version          = "5.18.0",
      description      = "LibSBML Python API",
      long_description = ("LibSBML is a library for reading, writing and "+
                          "manipulating the Systems Biology Markup Language "+
                          "(SBML).  It is written in ISO C and C++, supports "+
                          "SBML Levels 1, 2 and 3, and runs on Linux, Microsoft "+
                          "Windows, and Apple MacOS X.  For more information "+
                          "about SBML, please see http://sbml.org."),
      classifiers=[
          'Intended Audience :: Science/Research',
          'Operating System :: MacOS :: MacOS X',
          'Operating System :: Microsoft :: Windows',
          'Operating System :: POSIX',
          'Programming Language :: C++',
          ],
      license          = "LGPL",
      author           = "SBML Team",
      author_email     = "libsbml-team@googlegroups.com",
      url              = "http://sbml.org",
      packages         = ["tesbml"],
      package_dir      = {'tesbml': 'libsbml'},
      package_data     = {'tesbml': ['*.so*', '*.dll', '*.dylib*', '*.pyd']},
      distclass=BinaryDistribution,
)
```

## Building Antimony

First, check out the Antimony sources via SVN. Change to your source code directory and execute the following command:

```bash
svn checkout https://svn.code.sf.net/p/antimony/code/antimony antimony
```

Next, build Antimony with CMake using the following flags. You will need to specify the path to libSBML, which you built above.

```bash
cmake -G"Your Generator" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/path/to/install/antimony -DWITH_SBML=ON -DWITH_STATIC_SBML=ON -DWITH_LIBSBML_LIBXML=ON -DWITH_PYTHON=ON -DLIBSBML_INSTALL_DIR="/path/to/libsbml" -DWITH_LIBSBML_COMPRESSION=ON -DPYTHON_EXECUTABLE="/path/to/python" -DPYTHON_INCLUDE_DIR="/path/to/python/include" -DPYTHON_LIBRARY="/path/to/python-lib" (Windows only) -DWITH_QTANTIMONY=OFF -DWITH_CELLML=OFF -DPYTHON_LOCAL_INSTALL=ON -DPYTHON_SYSTEM_INSTALL=OFF -DWITH_CONDA_BUILDER=OFF -DBZIP_LIBRARY="/path/to/bzip2" -DICONV_LIBRARY="/path/to/iconv" (Windows only) -DLIBXML_LIBRARY="/path/to/libxml2" -DZDLL_LIBRARY="/path/to/zlib" -DSWIG_EXECUTABLE=/path/to/swig /path/to/src/antimony
```

## Building libnuml

libnuml requires that libsbml be built with namespaces enabled. You can build a separate copy of libsbml with `-DWITH_CPP_NAMESPACE=ON` and link libnuml against this separate copy. Obtain the libnuml sources from https://github.com/NuML/NuML.

```bash
cmake -G"Your Generator" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/path/to/install/libnuml -DLIBSBML_LIBRARY=/path/to/libsbml-static.? -DLIBSBML_INCLUDE_DIR=/path/to/libsbml/include -DLIBSBML_STATIC=ON -DEXTRA_LIBS="xml2;bz2;z" -DWITH_CPP_NAMESPACE=ON -DWITH_PYTHON=ON -DPYTHON_EXECUTABLE=/path/to/python -DPYTHON_INCLUDE_DIR=/path/to/python/include -DPYTHON_USE_DYNAMIC_LOOKUP=ON -DSWIG_EXECUTABLE=/path/to/swig /path/to/src/NuML/libnuml
```

libnuml requires a setup.py script because it does not come with one. You can use the following as a template (you may want to adjust the version number and list of authors):

```python
#! /usr/bin/env python

from setuptools import setup, Distribution

class BinaryDistribution(Distribution):
    """Distribution which always forces a binary package with platform name"""
    def has_ext_modules(foo):
        return True

setup(name='tenuml',
      version='1.1.1.2',
      description='Library for reading/writing data in COMBINE archives',
      classifiers=[
          'Intended Audience :: Science/Research',
          'Operating System :: MacOS :: MacOS X',
          'Operating System :: Microsoft :: Windows',
          'Operating System :: POSIX',
          'Programming Language :: C++',
          ],
      author='Frank Bergmann, Kyle Medley (packaging)',
      url='https://github.com/NuML/NuML',
      packages=['tenuml'],
      package_dir= {'tenuml': 'libnuml'},
      package_data={'tenuml': ['*.so*','*.dylib*','*.pyd','lib*','*.dll']},
      distclass=BinaryDistribution,
)
```

## Building libsedml

As with libnuml, libsbml namespaces must be enabled. Obtain the libsedml sources from https://github.com/fbergmann/libSEDML.

```bash
cmake -G"Your Generator" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/path/to/install/libsedml -DLIBSBML_LIBRARY=/path/to/libsbml/libsbml-static.? -DLIBSBML_INCLUDE_DIR=/path/to/libsbml/include -DLIBSBML_STATIC=ON -DEXTRA_LIBS="xml2;bz2;z" -DWITH_CPP_NAMESPACE=ON -DWITH_PYTHON=ON -DPYTHON_EXECUTABLE=/path/to/python -DPYTHON_INCLUDE_DIR=/path/to/python/include -DPYTHON_USE_DYNAMIC_LOOKUP=ON (except Windows) -DLIBNUML_LIBRARY=/path/to/libnuml-static.? -DLIBNUML_INCLUDE_DIR=/path/to/libnuml/include -DPYTHON_LIBRARY="/path/to/python-lib" (Windows only) -DSWIG_EXECUTABLE=/path/to/swig /path/to/src/libsedml
```

As with libnuml, libsedml lacks a setup.py script. You can use the following:

```python
## @file    setup.py
## @brief   Python distutils code for libsedml Python module
## @author  Michael Hucka
## @author  Ben Bornstein
## @author  Ben Kovitz
## @author  Frank Bergmann (fbergman@caltech.edu)
## @author  J Kyle Medley
##
##<!---------------------------------------------------------------------------
## This file is part of libsedml.  Please visit http://sbml.org for more
## information about SBML, and the latest version of libsedml.
##
## Copyright (C) 2013-2016 jointly by the following organizations:
##     1. California Institute of Technology, Pasadena, CA, USA
##     2. EMBL European Bioinformatics Institute (EMBL-EBI), Hinxton, UK
##     3. University of Heidelberg, Heidelberg, Germany
##
## Copyright 2005-2010 California Institute of Technology.
## Copyright 2002-2005 California Institute of Technology and
##                     Japan Science and Technology Corporation.
##
## This library is free software; you can redistribute it and/or modify it
## under the terms of the GNU Lesser General Public License as published by
## the Free Software Foundation.  A copy of the license agreement is provided
## in the file named "LICENSE.txt" included with this software distribution
## and also available online as http://sbml.org/software/libsedml/license.html
##----------------------------------------------------------------------- -->*/

from setuptools import setup, Distribution

class BinaryDistribution(Distribution):
    """Distribution which always forces a binary package with platform name"""
    def has_ext_modules(foo):
        return True

setup(name             = "tesedml",
      version          = "0.4.5.0",
      description      = "LibSEDML Python API",
      long_description = ("libSEDML is a library for reading, writing and "+
      "manipulating SEDML. It is written in ISO C and C++, supports SEDML "+
      "Levels 1, Version 1-3, and runs on Linux, Microsoft Windows, and Apple "+
      "MacOS X. For more information about SEDML, please see http://sed-ml.org/."),
      classifiers=[
          'Intended Audience :: Science/Research',
          'Operating System :: MacOS :: MacOS X',
          'Operating System :: Microsoft :: Windows',
          'Operating System :: POSIX',
          'Programming Language :: C++',
          ],
      license          = "LGPL",
      author           = "Frank T. Bergmann, J Kyle Medley (packaging)",
      url              = "http://sed-ml.org/",
      packages         = ["tesedml"],
      package_dir      = {'tesedml': 'libsedml'},
      package_data     = {'tesedml': ['*.so*', '*.pyd', '*.dll', '*.dylib*']},
      distclass=BinaryDistribution,
)
```

## Building phrasedml

After building libsbml, libnuml, and libsedml with namespaces enabled, you can build [phrasedml](https://sourceforge.net/projects/phrasedml/). Please get the source code from [SourceForge](https://sourceforge.net/projects/phrasedml/) using SVN and use the following CMake flags to build phrasedml:

```
cmake -G"Your Generator" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/path/to/install/phrasedml -DPHRASEDML_ENABLE_XPATH_EVAL=ON -DLIBSBML_LIBRARY=/path/to/libsbml/lib/libsbml.static -DLIBSBML_INCLUDE_DIR=/path/to/libsbml/include -DBZIP_LIBRARY=/path/to/libbz2 -DICONV_LIBRARY=/path/to/libiconv (Windows only) -DLIBXML_LIBRARY=/path/to/libxml2/lib/libxml2.static -DZDLL_LIBRARY=/path/to/zlib/libz.static -DEXTRA_LIBS="bz2;z;xml2" (use full paths for Windows) -DLIBNUML_LIBRARY=/path/to/libnuml -DLIBNUML_INCLUDE_DIR=/path/to/libnuml/include -DLIBSEDML_LIBRARY=/path/to/libsedml/lib/libsedml.static -DLIBSEDML_INCLUDE_DIR=/path/to/libsedml/include -DWITH_PYTHON=ON -DPYTHON_EXECUTABLE=/path/to/python -DPYTHON_INCLUDE_DIR=/path/to/python/include -DPYTHON_LOCAL_INSTALL=ON -DPYTHON_SYSTEM_INSTALL=OFF -DSWIG_EXECUTABLE=/path/to/swig /path/to/src/phrasedml
```

## Building libcombine

[libcombine](https://github.com/sbmlteam/libCombine) requires the [zipper](https://github.com/fbergmann/zipper) library, which can be built using the following CMake flags:

```bash
cmake -G"Your Generator" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/path/to/install/zipper -DLIBZ_LIBRARY=/path/to/zlib -DLIBZ_INCLUDE_DIR=/path/to/zlib/include /path/to/src/zipper
```

libcombine also lacks a setup.py script. You can use the following:

```python
#! /usr/bin/env python

from setuptools import setup, Distribution

class BinaryDistribution(Distribution):
    """Distribution which always forces a binary package with platform name"""
    def has_ext_modules(foo):
        return True

setup(name='tecombine',
      version='0.2.3.0',
      description='A library for working with COMBINE archives',
      classifiers=[
          'Intended Audience :: Science/Research',
          'Operating System :: MacOS :: MacOS X',
          'Operating System :: Microsoft :: Windows',
          'Operating System :: POSIX',
          'Programming Language :: C++',
          ],
      author='Frank Bergmann, Kyle Medley (packaging)',
      url='https://github.com/sbmlteam/libCombine',
      packages=['tecombine'],
      package_dir={'tecombine': 'libcombine'},
      package_data={'tecombine': ['*.so*','*.dylib*','*.pyd','lib*','*.dll']},
      distclass=BinaryDistribution,
)
```

You can use the following CMake flags for building libcombine:

```
cmake -G"Your Generator" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/path/to/install/libcombine -DLIBSBML_LIBRARY=/path/to/libsbml-static -DLIBSBML_INCLUDE_DIR=/path/to/libsbml/include -DEXTRA_LIBS="xml2;bz2;z" -DZIPPER_LIBRARY=/path/to/zipper-library -DZIPPER_INCLUDE_DIR=/path/to/zipper/include -DLIBZ_LIBRARY=/path/to/zlib -DWITH_PYTHON=ON -DPYTHON_EXECUTABLE=/path/to/python -DPYTHON_INCLUDE_DIR=/path/to/python/include -DPYTHON_USE_DYNAMIC_LOOKUP=ON (except Windows) -DPYTHON_LIBRARY=/path/to/python-lib (Windows only) -DSWIG_EXECUTABLE=/path/to/swig -DWITH_CPP_NAMESPACE=ON /path/to/src/libCombine
```

## Building [rrplugins](https://github.com/sys-bio/rrplugins)

You can use the following CMake flags for building rrplugins:

```bash
cmake -G"Your Generator" -DCMAKE_INSTALL_PREFIX=/path/to/install/roadrunner -DCMAKE_BUILD_TYPE=Release -DTLP_DEPENDENCIES_PATH=/path/to/install//roadrunner -DBZ2_LIBRARY=/path/to/bzip2-library -DICONV_LIBRARY=/path/to/libiconv (Windows only) -DZLIB_LIBRARY=/path/to/zlib -DLIBXML2_LIBRARIES=/path/to/libxml2 -DLIBXML2_INCLUDE_DIR=/path/to/libxml2/include /path/to/src/rrplugins
```

## Building sbml2matlab

sbml2matlab is a script to convert SBML models into executable Matlab code for simulating them. The source code can be obtained [here](https://github.com/sys-bio/sbml2matlab). Please use the following CMake flags to build sbml2matlab:

```bash
cmake -G"Your Generator" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/path/to/install/sbml2matlab -DLIBSBML_PREFIX=/path/to/libsbml -DLIBSBML_STATIC_LIBRARY=/path/to/libsbml/lib/libsbml.static -DLIBSBML_INCLUDE_DIR=/path/to/libsbml/include -DWITH_LIBSBML_COMPRESSION=ON -DEXTRA_LIBS="bz2;z;xml2" (on Windows use full paths) -DSWIG_EXECUTABLE=/path/to/swig -DICONV_LIBRARY=/path/to/libiconv/lib/libiconv.static -DLIBXML_LIBRARY=/path/to/libxml/lib/libxml2.static -DZDLL_LIBRARY=/path/to/zlib/lib/libz.static -DBZIP_LIBRARY=/path/to/libbz2/lib/libbz2.static -DWITH_PYTHON=ON -DPYTHON_EXECUTABLE=/path/to/python -DPYTHON_INCLUDE_DIR=/path/to/python/include /path/to/src/sbml2matlab
```

Finally, sbml2matlab does not come with its own setup.py so one must be created. The following can be used as a template:

```python
#!/usr/bin/env python

from setuptools import setup, Distribution

class BinaryDistribution(Distribution):
    """Distribution which always forces a binary package with platform name"""
    def has_ext_modules(foo):
        return True

setup(name='sbml2matlab',
      version='0.9.1',
      description='An SBML to MATLAB translator',
      author='Stanley Gu, Lucian Smith',
      url='https://github.com/stanleygu/sbml2matlab',
      packages=['sbml2matlab'],
      package_data={
          "sbml2matlab": ["_sbml2matlab.pyd", "*.dll", "*.txt",
                          "*.lib", "*.so*", "*.dylib*"]
      },
      distclass=BinaryDistribution,
)
```

# NOW USING [THIS SHEET](https://docs.google.com/spreadsheets/d/1Ys8YgSPBoMtkoLDAsRZmJqB0Rq4Wh5qL8VzYKlltHaI/edit?usp=sharing)
