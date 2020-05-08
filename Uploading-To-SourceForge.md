Binary installers for Tellurium Spyder and Tellurium Notebook should be distributed through [SourceForge](https://sourceforge.net/projects/pytellurium/).

## On Windows

On Windows, the easiest way to upload binary installers is to use softwares like [WinSCP](https://winscp.net/eng/download.php). 
1. Once installed, configure a session using SFTP (port 22) with host name of `frs.sourceforge.net`. User name should be a comma separated value of `<username>,<projectname>` (`<projectname>` would be `pytellurium` for Tellurium purposes).
2. Once logged in, uploading files is as simple as making a folder and drag-and-dropping .exe files. Just make sure to create folders with correct version number. 
3. For a major release, create a toplevel folder with `Tellurium-<version>`. For Tellurium notebooks, installers are uploaded to `notebook` folder. 
4. Also make sure to set the default downloads for Windows, Mac, and Linux, which can be done by pressing `i` button next the a binary installer. 