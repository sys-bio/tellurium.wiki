# Release Checklist
1. Increase version number from [VERSION.txt](https://github.com/sys-bio/tellurium/blob/develop/tellurium/VERSION.txt).
1. Make sure all the packages listed in [Packages](https://github.com/sys-bio/tellurium/wiki/Packages) are present in the release.
1. Make sure documentation is up to date.
1. Pull changes from `develop` branch to `master` branch.
1. Make a Github release with targeting `master` branch.
1. Upload binary wheel to PyPI.
1. Upload binary installers to SourceForge.
1. Update README.md links to binaries.
1. Update tellurium homepage (http://tellurium.analogmachine.org/), i.e. links, versions, news, etc.