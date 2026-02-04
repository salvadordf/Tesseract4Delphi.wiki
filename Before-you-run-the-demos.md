# Windows

The Tesseract binaries found in the _bin32_ and _bin64_ directories were built in Windows 11 and they also work fine in Windows 10 but you will need to build the Tesseract project again if your application needs to support older Windows versions.

[Read this document](https://tesseract-ocr.github.io/tessdoc/Compiling.html) to know all the information about building the Tesseract binaries.

The Tesseract project also requires having the _Microsoft Visual C++ 2017 Redistributable_ package which is [available here](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170#latest-supported-redistributable-version). 

The installer of that package only works in recent Windows versions and you might have to install an older redistributable package version if your application needs to run in older Windows versions. Older versions can be downloaded from [here](https://visualstudio.microsoft.com/vs/older-downloads/) or [here](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170).


# Linux

The Tesseract binaries for Linux can be installed using the following command in Debian, Ubuntu or Linux Mint: 

`sudo apt install libtesseract-dev libleptonica-dev`

If your distribution doesn't have a package for the Tesseract binaries you can build them using [this guide.](https://tesseract-ocr.github.io/tessdoc/Compiling.html)
