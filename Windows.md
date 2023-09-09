## Install the tools

**Important: Install the tools one after the other as instructed.**

The following tools must be installed for compiling:

> Git

Download Git for Windows from the following link: [Git for Windows](https://git-scm.com/download/win)

<img width="1062" alt="Bildschirmfoto 2023-07-17 um 22 28 25" src="https://github.com/fr3ak2402/GalaxySlicer/assets/96239814/a81462cf-d552-469e-a33f-8fabe9ff052a">

After downloading, run the exe and follow the installation steps, importantly accept the **default settings**.

> gettext

Download gettext for Windows from the following link: [gettext for Windows](https://mlocati.github.io/articles/gettext-iconv-windows.html)

<img width="886" alt="Bildschirmfoto 2023-09-09 um 16 20 37" src="https://github.com/fr3ak2402/GalaxySlicer/assets/96239814/098a8d58-0ffe-4799-b15a-63a1989125ea">

After downloading, run the exe and follow the installation steps, importantly accept the default settings.

> Strawberry Perl

Download Strawberry Perl for Windows from the following link: [Strawberry Perl for Windows](https://git-scm.com/download/win)

<img width="699" alt="Bildschirmfoto 2023-07-17 um 22 33 20" src="https://github.com/fr3ak2402/GalaxySlicer/assets/96239814/078d8beb-d6c5-4649-89f2-64688805406f">

After downloading, run the msi and follow the installation steps, importantly accept the **default settings**.

> Cmake

Download Cmake from the following link: [Cmake](https://cmake.org/download/)

Note: Download the latest version and not a release candidate!!!

<img width="1124" alt="Bildschirmfoto 2023-07-17 um 22 36 49" src="https://github.com/fr3ak2402/GalaxySlicer/assets/96239814/98e80587-5645-455e-93ec-2a9d74831bd5">

After downloading, run the msi and follow the installation steps, importantly accept the **default settings**.

> Visual Studio 2022

Download Visual Studio Community 2022 from the following link: [Visual Studio Community 2022](https://visualstudio.microsoft.com/vs/)

<img width="1165" alt="Bildschirmfoto 2023-07-17 um 22 41 55" src="https://github.com/fr3ak2402/GalaxySlicer/assets/96239814/364f72de-4c5c-4b98-9134-6ab14d8214bd">

After downloading, run the exe and follow the installation steps, importantly accept the **default settings**.

After installing the Visual Studio Launcher, VS 2022 is installed. When VS2022 is installed, a window appears showing the modules of VS 2022. It is essential to select the **`Desktop Development with C++`** in this window, as they are not selected by default. After these have been selected, the installation of VS 2022 can be executed.

<img width="637" alt="vs2022-installer-workloads" src="https://github.com/fr3ak2402/GalaxySlicer/assets/96239814/0e8fb4dd-f301-44e2-8352-38e780fb0cea">

***
After installing all the tools, your computer is ready for compiling.

## Download slicer source code

The source code of the slicer is deposited in the repository, the code can be downloaded under the following link: [GalaxySlicer source code](https://github.com/fr3ak2402/GalaxySlicer)

Make sure you are in the `main branch` of the repository. On the website there is a green button called Code click on this button to download the source code as a zip.

<img width="928" alt="Bildschirmfoto 2023-07-17 um 23 25 28" src="https://github.com/fr3ak2402/GalaxySlicer/assets/96239814/4d28cd1a-4160-478e-98c4-2682035edd03">

After the zip has been downloaded, folders must be created. Create a folder on the C: drive called `src`. Change to the `src` folder and create a folder called `GalaxySlicer`. In the folder `GalaxySlicer` the downloaded zip should be extracted. 

***
After downloading the source code and unpacking it to the following folder. You can continue with the next step for compiling.

## Building the dependencies

Dependencies are needed to build a programme. These contain libraries that contain a specific function or data for compiling the source code.

To build the dependencies, the x64 Developer Command Prompt for VS 2022 must be opened.

**Important: Perform the steps one after the other as follows, no other order is possible.**

The following commands are entered in the console:

`cd C:\src\GalaxySlicer\GalaxySlicer`

`build_release_vs2022.bat deps`

Building the deps can take a while, depending on the computing power it can take shorter or longer.

On a computer with an `AMD Ryzen 9 5950X with DDR4 64GB`, it takes about 5 minutes to build the deps.

***
After the deps have been built, the next step can be performed.

## Building the slicer

In order to build the slicer, the folder must first be changed again if a build of the dependencies was previously carried out. If no dependencies have been built before, the following steps can be skipped.

`cd ..`

`cd ..`

After the folder has been changed again and the following path is displayed as the position in the console, you can start building the slicer: `C:\src\GalaxySlicer\GalaxySlicer`

To build the slicer, enter the following command in the console: 

`build_release_vs2022.bat studio`

Building the slicer can take a while, depending on the computing power it can take shorter or longer.

On a computer with an `AMD Ryzen 9 5950X with DDR4 64GB`, it takes about 12 minutes to build the slicer.

***
After the slicer has been built, you will find the slicer in the following folder in your Explorer:

`C:\src\GalaxySlicer\GalaxySlicer\build\GalaxySlicer`

The `GalaxySlicer` folder in the `build` folder can then be copied anywhere on the computer.

## Notes

If the deps or slicer are to be built again, folders must be deleted beforehand.

When rebuilding the dependencies, the following folder must be deleted previously:

`C:\src\GalaxySlicer\GalaxySlicer\deps\build`

When rebuilding the slicer, the following folder must be deleted previously:

`C:\src\GalaxySlicer\GalaxySlicer\build`