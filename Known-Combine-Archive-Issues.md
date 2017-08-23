# The SBML Array Package is Not Supported

This is due to an [upstream issue](https://github.com/fbergmann/libSEDML/issues/44) that requires legacy math to be enabled.

# SED-ML with master="false" is Ignored

This is by design. When running a COMBINE archive, only the SED-ML entries with `master="true"` are executed.