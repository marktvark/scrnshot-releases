# scrnShot releases

Builds of **scrnShot**, a small screenshot tool for Windows 10 and 11 by Marek Veselý. This repository holds only the
released files, no source code.

## Download

Get `scrnShot.exe` from the [latest release](https://github.com/marktvark/scrnshot-releases/releases/latest), run it
and choose **Install**. No admin rights are needed. It needs the
[.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0).

Windows may warn that the file isn't commonly downloaded (it isn't code-signed): choose **More info → Run anyway**.

## Updates

The installed scrnShot looks for a new release here, downloads it in the background and offers **Restart to update**.
Nothing is installed without your click. Every release's `latest.yml` is signed with the author's key, and scrnShot
ignores a release without a valid signature.
