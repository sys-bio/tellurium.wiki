1. Increase version number from [VERSION.txt](https://github.com/sys-bio/tellurium/blob/develop/tellurium/VERSION.txt).
1. Make sure documentation is up to date.
1. Pull changes from the `develop` branch to the `master` branch.
1. Make a Github release targeting the `master` branch.
1. Build and upload binary wheel to PyPI. (see [Building Binary Wheels](https://github.com/sys-bio/tellurium/wiki/Building-Binary-Wheels))
1. Build and upload binary installers to SourceForge. (see [Building Binary Installers](https://github.com/sys-bio/tellurium/wiki/Building-Binary-Installers))
1. Update download links to binaries in README.md.
1. Update tellurium homepage (http://tellurium.analogmachine.org/), i.e. links, versions, news, etc.
1. Run the BioSimulators workflow at https://github.com/biosimulators/Biosimulators_tellurium/actions/workflows/ci.yml to update Tellurium in BioSimulators.