Binary installer for Tellurium Spyder is only available for Windows. For all other OSs, it is encouraged to install Tellurium Notebook or install through `pip` on Anaconda distros.

Windows version of Tellurium Spyder utilizes [WinPython](https://winpython.github.io/). 
If you are starting to configure Tellurium Spyder or wish to update WinPython, check [Setting Up](https://github.com/sys-bio/tellurium/wiki/Building-Tellurium-Spyder/#setting-up). If you are simply updating few packages, check [Maintenance](https://github.com/sys-bio/tellurium/wiki/Building-Tellurium-Spyder/#maintenance).

## Setting Up


### Manual Customizations

After adding specified packages, the following steps must be taken in either Windows or Mac version of Tellurium to ensure compatibility.

[Spyder](https://www.spyder-ide.org/) manual customization:
* Contents of [tellurium/spyder_mod](https://github.com/sys-bio/tellurium/tree/master/spyder_mod/spyderlib) should be placed accordingly. Splash image from [tellurium/spyder_mod/img_src](https://github.com/sys-bio/tellurium/tree/master/spyder_mod/img_src) must be placed in `spyderlib/images`. Also, some of the [txt files](https://github.com/sys-bio/tellurium) (i.e. VERSION.txt) should be in tellurium `site-packages` folder, and the distribution should also contain [tellurium-files](https://github.com/sys-bio/tellurium/tree/master/examples/tellurium-files).
* Make sure that the example files from [rrPlugins](https://github.com/sys-bio/rrplugins/tree/master/examples/python) are also in the `tellurium-files` folder.
* For import plugins, place following [plugins](https://github.com/sys-bio/spyderplugins) in `spyderplugins` folder.
* For Network Viewer, get the latest release from [here](https://github.com/0u812/sbnw) and place files accordingly.
* For Rate Law plugin, get the latest files from [here](https://github.com/sys-bio/Spyderplugin_ratelaws). Put `ratelawgui.py` and `ratelaw2_0_3.xml` in `spyderplugins/widgets`, `ratelaw.png` in `spyderplugins/images`, and `p_ratelaw.py` in `spyderplugins`.

### Required Packages

Following list the bare minimum number of packages required for Tellurium Spyder. 

* `tellurium`
* `libroadrunner`
* `antimony`
* `rrplugins`
* `tesbml`
* `tesedml`
* `tenuml`
* `tecombine`
* `phrasedml`
* `netplotlib`
* `pySBOL`
* `sbml2matlab`
* `spyder`
* `jupyter`
* `ipywidgets`
* `bioservices`
* `numpy`
* `scipy`
* `sympy`
* `matplotlib`
* `pandas`
* `seaborn`
* `bokeh`
* `statsmodels`
* `plotly`
* `control`
* `simplesbml`
* `matplotlib2tikz`
* `lmfit`
* `cobra`
* `biopython`
* `spyder-ratelaw`
* `spyder-teimport`
* `spyder-opensbml`

## Maintenance

In many cases, updating WinPython version is not necessary. In such case, simply update packages you wish to update, build the installer and release.

To do so, use `WinPython Command Prompt` that comes with WinPython to install packages.
