# Can notebooks saved with the Tellurium notebook viewer be viewed with Jupyter?
* The Tellurium notebook viewer supports special features such as [inline OMEX](http://tellurium.readthedocs.io/en/latest/notebooks.html#combine-inline-omex) cells. These notebooks cannot be read by Jupyter. However, the Tellurium notebook viewer supports exporting to regular Jupyter notebooks.

# Are the Tellurium packages signed?
* The PyPI packages are signed with Kyle Medley's GPG key: `9BE0E97B`

# Which SBML packages are supported?
* Due to [an issue in libSEDML](https://github.com/fbergmann/libSEDML/issues/44), we currently build with `LIBSBML_USE_LEGACY_MATH`. This precludes the Arrays, Multi, and Spatial packages. All other packages are available.