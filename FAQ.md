# Are the Tellurium packages signed?
* The PyPI packages are signed with Kyle Medley's GPG key: `9BE0E97B`

# Which SBML packages are supported?
* Due to [an issue in libSEDML](https://github.com/fbergmann/libSEDML/issues/44), we currently build with `LIBSBML_USE_LEGACY_MATH`. This precludes the Arrays, Multi, and Spatial packages. All other packages are available.