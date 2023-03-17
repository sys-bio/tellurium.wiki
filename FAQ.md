### General

* [Does the Tellurium installation make any changes to my Python installation?](https://github.com/sys-bio/tellurium/wiki/FAQ#does-the-tellurium-installation-make-any-changes-to-my-python-installation)
* [Does Tellurium support constraint-based modeling?](https://github.com/sys-bio/tellurium/wiki/FAQ#does-tellurium-support-constraint-based-modeling)
* [I can't import libsbml, libsedml, or libcombine in Tellurium.](https://github.com/sys-bio/tellurium/wiki/FAQ#i-cant-import-libsbml-libsedml-or-libcombine-in-tellurium)
* [Which SBML packages are supported?](https://github.com/sys-bio/tellurium/wiki/FAQ#which-sbml-packages-are-supported)

### Tellurium Spyder

* [I would like to use Tellurium on Anaconda. What should I do?](https://github.com/sys-bio/tellurium/wiki/FAQ#i-would-like-to-use-tellurium-on-anaconda-what-should-i-do)
* [I tried to use Tellurium on Anaconda, but Spyder IDE crashes with `Segmentation fault (core dumped)`!](https://github.com/sys-bio/tellurium/wiki/FAQ#i-tried-to-use-tellurium-on-anaconda-but-spyder-ide-crashes-with-segmentation-fault-core-dumped)
* [I have a problem with the Tellurium Spyder IDE not covered here. What should I do?](https://github.com/sys-bio/tellurium/wiki/FAQ#i-have-a-problem-with-the-tellurium-spyder-ide-not-covered-here-what-should-i-do)

### Tellurium Notebook

* [After installing Tellurium notebook a second time, I get a message saying `The Tellurium Python kernel failed to start. It may be missing or non-functional. Your Tellurium installation may be corrupt`](https://github.com/sys-bio/tellurium/wiki/FAQ#after-installing-tellurium-notebook-a-second-time-i-get-a-message-saying-the-tellurium-python-kernel-failed-to-start-it-may-be-missing-or-non-functional-your-tellurium-installation-may-be-corrupt)
* [Can notebooks saved with the Tellurium notebook viewer be used with Jupyter?](https://github.com/sys-bio/tellurium/wiki/FAQ#can-notebooks-saved-with-the-tellurium-notebook-viewer-be-used-with-jupyter)
* [How do I uninstall Tellurium notebook?](https://github.com/sys-bio/tellurium/wiki/FAQ#how-do-i-uninstall-tellurium-notebook)
* [I have a problem with the Tellurium notebook viewer not covered here. What should I do?](https://github.com/sys-bio/tellurium/wiki/FAQ#i-have-a-problem-with-the-tellurium-notebook-viewer-not-covered-here-what-should-i-do)

### Mac OS X

* [I am a Mac user and I want Tellurium Spyder but it's not supported anymore!](https://github.com/sys-bio/tellurium/wiki/FAQ#i-am-a-mac-user-and-i-want-tellurium-spyder-but-its-not-supported-anymore)
* [Importing Tellurium raises `AttributeError: dlsym: symbol not found`!](https://github.com/sys-bio/tellurium/wiki/FAQ#importing-tellurium-raises-attributeerror-dlsym-symbol-not-found)
* [On Mac, after downloading Tellurium, I can't open it because it is from an unidentified developer.](https://github.com/sys-bio/tellurium/wiki/FAQ#on-mac-after-downloading-tellurium-i-cant-open-it-because-it-is-from-an-unidentified-developer)

### Misc.

* [Are the Tellurium packages signed?](https://github.com/sys-bio/tellurium/wiki/FAQ#are-the-tellurium-packages-signed)
* [A number of the simulation examples in the textbook "Systems Biology: Introduction to Pathway Modeling" no longer appear to work? What can I do?](https://github.com/sys-bio/tellurium/wiki/FAQ#a-number-of-the-simulation-examples-in-the-textbook-systems-biology-introduction-to-pathway-modeling-no-longer-appear-to-work-what-can-i-do)


***


## I can't import libsbml, libsedml, or libcombine in Tellurium.
* These packages are available under the names `tesbml`, `tesedml`, and `tecombine` so as not to conflict with the official packages.

## After installing Tellurium notebook a second time, I get a message saying "The Tellurium Python kernel failed to start. It may be missing or non-functional. Your Tellurium installation may be corrupt"
* Please wipe out or move your app data directory:
  * On Windows, it is `C:\Users\<username>\AppData\Roaming\Tellurium` (or something similar).
  * On Mac, it is `~/Library/Application Support/Tellurium` (please note the space, which needs to be escaped if using the shell)
  * On Linux, it is `~/.config/Tellurium`

## On Mac, after downloading Tellurium, I can't open it because it is from an unidentified developer.
![Mac OS X Gatekeeper Screenshot](https://raw.githubusercontent.com/wiki/sys-bio/tellurium/img/osx-gk.png)
* Apple requires all developers to pay $100/year for an account. This poses a problem for academic free/open-source software, which is typically maintained on a *pro bono* basis. You can bypass this message as follows:
  * Open the Terminal app from the /Applications/Utilities/ folder and then enter the following command:
    * `sudo spctl --master-disable`
  * Hit return and authenticate with an admin password

## How do I uninstall Tellurium notebook?

* On Mac, simply drag the Tellurium icon from your Applications folder to the trash.
* On Windows, go to Control Panel, then Add / Remove Programs, then select Tellurium and click "Uninstall."
* On Linux, use the package manager to remove the package: `sudo dnf remove Tellurium` (Red Hat) or `sudo apt-get remove Tellurium` (Debian).
* **In all cases** this will still leave Tellurium's Python installation on your system, which must be manually removed.
  * On Mac, delete the directory `~/Library/Application Support/Tellurium`
  * On Windows, delete the directory `C:\Users\<username>\AppData\Roaming\Tellurium` (the directory may be different if you have a non-standard system configuration)
  * On Linux, delete the directory `~/.config/Tellurium`

## Does the Tellurium installation make any changes to my Python installation?

* The Notebook and IDE frontends are designed to not interfere with any pre-existing Python installations. They each install a private Python environment on your storage drive. The pip packages install into your Python site-packages directory, like all pip packages.

## Does Tellurium support constraint-based modeling?

* Tellurium does not have built-in support for constraint-based modeling *per se*. However, [cobrapy](https://github.com/opencobra/cobrapy) is a Python package which does support constraint-based modeling. It can be installed in Tellurium by running the following Python code:

```python
import tellurium as te
te.installPackage('cobra')
```

After installing `cobra`, you can import it like so:

```python
import cobra
```
The windows version of Tellurium comes bundled with cobrapy already.

## Can notebooks saved with the Tellurium notebook viewer be used with Jupyter?

* The Tellurium notebook viewer supports special features such as [inline OMEX](http://tellurium.readthedocs.io/en/latest/walkthrough.html#combine-archive-cells) cells. These notebooks cannot be read by Jupyter. The Tellurium notebook viewer can [export notebooks to a Jupyter-compatible format](http://tellurium.readthedocs.io/en/latest/walkthrough.html#exporting-to-jupyter).

## I would like to use Tellurium on Anaconda. What should I do?

* Installing Tellurium on [Anaconda](https://www.anaconda.com/) requires mixing conda packages with pip packages, but we have not run into issues with this recently.  First, install Anaconda for [Windows, Mac OS X, or Linux](https://www.anaconda.com/download/). Installation instructions are available for [Windows](https://docs.anaconda.com/anaconda/install/windows), [Mac OS X](https://docs.anaconda.com/anaconda/install/mac-os), and [Linux](https://docs.anaconda.com/anaconda/install/linux). **If you are using Mac OS X or Linux, make sure to enter `yes` to `Do you wish the installer to prepend the Anaconda install location to PATH?` if asked.** 

* Once Anaconda is installed, open `Anaconda Prompt` (Windows) or a Terminal window (Mac OS X, Linux) and run the following command:
```
conda install python
```
This will install Python, if it's not already installed. Finally, you can install Tellurium with the following command:

```
pip install tellurium
```
which will install tellurium as a package. 

You may want to install tellurium (and its dependencies) as a separate conda environment; see [Managing Conda Environments](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html).

* Anaconda comes with Spyder IDE. To run it, open `Anaconda Navigator` and launch Spyder IDE. To know more about `Anaconda Navigator`, refer to [Getting started with Navigator](https://docs.anaconda.com/anaconda/navigator/getting-started) and [Anaconda Navigator](https://docs.anaconda.com/anaconda/navigator/). You may also launch Spyder IDE by running `spyder` command in `Anaconda Prompt` or a Terminal window. **If you are having issue running Spyder IDE, check [this section](#i-tried-to-use-tellurium-on-anaconda-but-spyder-ide-crashes-with-segmentation-fault-core-dumped).**

* That's it! Now you should be able to use Tellurium and assorted packages on Anaconda.

## I tried to use Tellurium on Anaconda, but Spyder IDE crashes with `Segmentation fault (core dumped)`!

* Try installing `pyopengl` on Anaconda by running the following command on `Anaconda Prompt` (Windows) or a Terminal window (Mac OS X, Linux):
```
conda install pyopengl
```
* Once installed, try to run Spyder IDE again.

## Which SBML packages are supported?

* It is possible to create and simulate models with Hierarchical Model Composition (comp) and Distributions (distrib).  The packages Layout and Render do not affect simulations, but cannot be manipulated directly with Antimony (our model-creation language).  Flux Balance Constraint models (fbc) can be created and manipulated in Antimony, but cannot be simulated with roadrunner, our underlying simulator, so pysces (included but not created by us) is recommended for those models. All other packages are currently not supported.

## I have a problem with the Tellurium notebook viewer not covered here. What should I do?

* You can find more [troubleshooting information for the notebook viewer here.](https://tellurium.readthedocs.io/en/latest/walkthrough.html#notebook-troubleshooting)

## I have a problem with the Tellurium Spyder IDE not covered here. What should I do?

* You can find more [troubleshooting information for the Tellurium Spyder here.](https://tellurium.readthedocs.io/en/latest/walkthrough.html#tellurium-spyder-troubleshooting)

## I am a Mac user and I want Tellurium Spyder but it's not supported anymore!

* Currently, we only provide legacy support for Tellurium Spyder on Mac OS X. From Tellurium version 1.3.5 and onwards, no new binaries will be built and distributed. However, you can still configure your Python distribution to enjoy similar experience. We suggest you to install Tellurium on an [Anaconda](https://www.anaconda.com) distribution. For a detailed instruction on how to setup Tellurium on Anaconda, please check [this section](https://github.com/sys-bio/tellurium/wiki/FAQ#i-would-like-to-use-tellurium-on-anaconda-what-should-i-do).

## A number of the simulation examples in the textbook "Systems Biology: Introduction to Pathway Modeling" no longer appear to work? What can I do?

* There have been a number of API changes since the book's publication and this is what is causing the model scripts to fail. At present there are two options to fix this: 1) Install an older version of Tellurium that is compatible, eg 1.2 (https://sourceforge.net/projects/pytellurium/files/Tellurium-1.2/). 2) Wait for a new edition of the book in 2018, this will be compatible with the latest Tellurium edition. 

## Importing Tellurium raises `AttributeError: dlsym: symbol not found`!

* If you have installed libRoadRunner manually before, make sure that `DYLD_LIBRARY_PATH` environment variable is not pointing to the path to the old version of the library. To check, run `echo $DYLD_LIBRARY_PATH` in terminal. 