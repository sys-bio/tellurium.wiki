Tellurium comes with multiple customization for systems and synthetic biology simulations. After adding specified packages, following steps must be taken in either Windows or Mac version of Tellurium to ensure compatibility.

Spyder customization:
* Contents of [tellurium/spyder_mod](https://github.com/sys-bio/tellurium/tree/master/spyder_mod/spyderlib) should be placed accordingly. Splash image from [tellurium/spyder_mod/img_src](https://github.com/sys-bio/tellurium/tree/master/spyder_mod/img_src) must be placed in spyderlib/images. Also, some of the [txt files](https://github.com/sys-bio/tellurium) (i.e. VERSION.txt) should be in tellurium site-packages folder, and the distribution should also contain [tellurium-files](https://github.com/sys-bio/tellurium/tree/master/examples/tellurium-files).
* Make sure that the example files from [tePlugins](https://github.com/sys-bio/telPlugins/tree/master/examples/python) are also in the tellurium-files folder.
* For import plugins, make sure that [SedmlToRr.py](https://github.com/sys-bio/sedml2py) is placed in spyderplugins/widgets. Place following [plugins](https://github.com/sys-bio/spyderplugins) in spyderplugins folder.
* For Network Viewer, get the latest release from [here](https://github.com/0u812/sbnw) and place files accordingly.
* For Rate Law plugin, get the latest files from [here](https://github.com/sys-bio/Spyderplugin_ratelaws). Put ratelawgui.py and ratelaw2_0_3.xml in spyderplugins/widgets, ratelaw.png in spyderplugins/images, and p_ratelaw.py in spyderplugins.
