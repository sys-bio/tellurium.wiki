# Does Tellurium support constraint-based modeling?
* Tellurium does not have built-in support for constraint-based modeling *per se*. However, [cobrapy](https://github.com/opencobra/cobrapy) is a Python package which does support constraint-based modeling and can be installed in Tellurium via:
```python
import tellurium as te
te.installPackage('cobra')
```

# Can notebooks saved with the Tellurium notebook viewer be viewed with Jupyter?
* The Tellurium notebook viewer supports special features such as [inline OMEX](http://tellurium.readthedocs.io/en/latest/notebooks.html#combine-inline-omex) cells. These notebooks cannot be read by Jupyter.

# Are the Tellurium packages signed?
* The PyPI packages are signed with Kyle Medley's GPG key: `9BE0E97B`

# Which SBML packages are supported?
* Due to [an issue in libSEDML](https://github.com/fbergmann/libSEDML/issues/44), we currently build libSBML with legacy math. This precludes the Arrays, Multi, and Spatial packages. All other packages are available.