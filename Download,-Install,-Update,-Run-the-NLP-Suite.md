### NLP Suite  ![GitHub release (latest by date)](https://img.shields.io/github/v/release/NLP-Suite/NLP-Suite?color=Green&label=Latest%20Version)  
- [Download the NLP Suite](#Download-the-NLP-Suite)  
- [Unzip the downloaded NLP-Suite file](#Unzip-the-downloaded-NLP-Suite-file)  
  [setup Mac/setup Windows folders](#setup-Macsetup-Windows-folders)  
  [Mac/Windows executable files](#MacWindows-executable-files)  
 [Run executable files](#Run-executable-files)  
- [Install Anaconda (STEP1)](#Install-Anaconda-STEP1)  
  [Verify Anaconda installation](#Verify-Anaconda-installation)  
- [Install NLP Suite (STEP2)](#Install-NLP-Suite-STEP2)  
  [Install Git](#Install-Git)  
  [Verify NLP Suite installation](#Verify-NLP-Suite-installation)  
- [Update NLP Suite](#Update-NLP-Suite)  
- [Run NLP Suite](#Run-NLP-Suite)  
  [Verify NLP Suite Startup](#Verify-NLP-Suite-startup)  
- [NLP environment shortcut (STEP3)](#NLP-environment-shortcut-STEP3)
- [External freeware software](#External-freeware-software)
- [Troubleshooting](https://github.com/NLP-Suite/NLP-Suite/wiki/Troubleshooting)

## Download the NLP Suite  

Click **[here](https://github.com/NLP-Suite/NLP-Suite/releases)** to open the download page and download the complete **current release** of the NLP Suite.  
  Click [here](https://github.com/NLP-Suite/NLP-Suite/wiki/NLP-Suite-Release-History) to view the **NLP Suite Release History**.  

---

## Unzip the downloaded NLP-Suite file  

 Once you download the zipped NLP Suite file, unzip it. 
1. The folder should be called **NLP-Suite**. 
2. You can place the NLP-Suite folder **anywhere you want on your laptop** (e.g., C:\Program Files (x86) or Desktop).

The extracted content should be like this in Mac and Windows.

- **Mac**  
  ![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/NLP_folder_Mac.png?raw=true)  
- **Windows**  
  ![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/NLP_folder_Windows.png?raw=true)  

---

### setup Mac/setup Windows folders  

Depending upon your machine, Mac or Windows, enter the `setup_Mac` or `setup_Windows` folder. They will look like this, with a handful of **executable files** that you will need to run to setup the NLP Suite.  
  - **Mac**  
    ![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/Mac_setup_folder.png?raw=true)  
  - **Windows**  
   ![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/Windows_setup_folder.png?raw=true)  

### Mac/Windows executable files  

What are executable files? Executable files are files that can run in command prompt/terminal. They have different extensions in Mac and Windows: `.command for Mac`, `.bat for Windows`.  

### Run executable files

How do you run executable files? Mac and Windows run their executable files (.bat and .command) differently.  
- **Mac** You execute a .command file by *right-clicking* on it, selecting *open*, and clicking *install* if prompted.  
- **Windows** You execute a .bat file by *double clicking* on it.

---

## Install Anaconda (STEP1)  

Depending upon your machine, Mac or Windows, enter the `setup_Mac` or `setup_Windows` folder and run `STEP1-install_anaconda.command` (Mac) or `STEP1-install_anaconda.bat` (Windows).  

The STEP1 executable will install Anaconda. **Anaconda** is a distribution required by Python - the main programming language of the NLP Suite - to simplify package management and deployment. You will need Anaconda to run the NLP Suite, in case Anaconda is not installed on your machine. **No Anaconda, no NLP Suite.** Running STEP1 if Anaconda is already installed will not do anything. The script will simply exit. **No harm done!**   

---

## Verify Anaconda installation  

Click [here](https://github.com/NLP-Suite/NLP-Suite/wiki/Troubleshooting#Verify-Anaconda-installation-STEP1) to make sure all went well with the installation of Anaconda. **No Anaconda, no NLP Suite.**

---

## Install NLP Suite (STEP2)  

Depending upon your machine, Mac or Windows, run `STEP2-install_NLP-Suite.command` (Mac) or `STEP2-install_NLP-Suite.ps1` (Windows). For Windows, the extension ps (Powershell) is required because the file installs an icon shortcut at the end. You will need to run `STEP2-install_NLP-Suite.ps1` through right-click -> run using Powershell  

![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/Windows_Powershell.png?raw=true)

  The STEP2 executable will install all the NLP Suite Python and Java scripts. **No STEP2, no NLP Suite.** You can run STEP2 multiple times, if you wish. **No harm done!**  

  **Running STEP2 may take several minutes, please be patient.**  

  STEP2 of the NLP Suite installation process requires the freeware **Git** installed on your machine. 

  **The Python package WordCloud requires the freeware computer language C++ installed on your machine. On a Mac, C++ typically comes already installed. In Windows, it may or may not. If you do not have C++ already installed, the installation of the package will fail, with errors. Please, read the page on Installing External Software.**
 
Step2, in Windows (but not in Mac!), will also create the **NLP Suite icon** on desktop for easy running of the NLP Suite.  

![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/Windows_NLP_desktop_icon.png?raw=true)

---

## Install Git

STEP2 requires the freeware **Git** installed on your machine. You will need to install it, unless it has already been installed on your machine.

### Git for Mac

Please `download Git for Mac` through [this link](https://git-scm.com/download/mac). The webpage will look like this. Install **Xcode** if you do not have problems with disk space on your machine; otherwise, select the **Binary installer**.

![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/Git_download_Mac.png?raw=true)

### Git for Windows

Please `download Git for Windows` through [this link](https://git-scm.com/download/win). The webpage will look like this. The Git website should automatically detect whether you are running a 32-bit or 64-bit machine and just Click here to download the latest. Otherwise, select the 32-bit Git or 64-bit Git installer depending upon your machine. After the download run the exe file.  

![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/Git_download_Windows.png?raw=true)

---

## Verify NLP Suite installation  

The installation of all Python packages in STEP2 will end with the line 'Process completed' or 'Installation complete.' HOWEVER, **ERRORS COULD HAVE OCCURRED IN THE INSTALLATION OF SPECIFC PYTHON PACKAGES.** Please, read the **Troubleshooting** sections [Verify NLP Suite Installation (STEP2)](https://github.com/NLP-Suite/NLP-Suite/wiki/Troubleshooting#Verify-NLP-Suite-installation-STEP2) and [Missing Python Module or Package](https://github.com/NLP-Suite/NLP-Suite/wiki/Troubleshooting#missing-python-module-or-package).  

---

## Update NLP Suite    

The NLP Suite is continuously upgraded by the development team with bug fixes and new scripts and functions and made available on GitHub. To ensure that you are always running the latest release of the NLP Suite, the script will automatically check on GitHub for the latest release and update your release every time you exit the NLP Suite main GUI.  

---

## Run NLP Suite    

There are two ways of running the NLP Suite. You can do one or the other to get the same result.  
- **Windows**  
  - double click the **NLP_Suite** icon created by the Windows STEP2-install_NLP-Suite.ps1 installation script on your desktop.

    ![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/Windows_NLP_desktop_icon.png?raw=true) 

  - Enter the setup_Windows folder and run `run_NLP-Suite.bat`.  

- **Mac**  
  Enter the setup_Mac folder and run `run_NLP-Suite.command`.

- **Mac & Windows**  
  In both Mac and Windows you can run any of the NLP Suite `_main.py` scripts (not the `_util.py` scripts!) directly from command prompt/terminal.  

    ![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/run_GUIscript_interminal.png?raw=true)  

---

##  Verify NLP Suite startup

After installing Anaconda and NLP Suite, click [here](https://github.com/NLP-Suite/NLP-Suite/wiki/Troubleshooting#Verify-NLP-Suite-startup) to make sure that the NLP Suite fires up correctly.

---

## NLP environment shortcut (STEP3)  

**You are nearly there.** You have installed Anaconda and the NLP Suite. There are two more very useful executable files in the setup_Mac and setup_Windows folders: `STEP3-NLP_environment` and `NLP_environment_shortcut_remove`.  

STEP3 will add a shortcut to your command prompt that will allow you to type NLP and automatically be placed into your NLP Anaconda environment as well as in your NLP Suite Directory. THIS COMMAND IS VERY HELPFUL IF YOU NEED TO USE pip TO INSTALL PYTHON PACKAGES; THESE PYTHON PACKAGES MUST BE INSTALLED IN THE NLP ENVIRONMENT, RATHER THAN base, FOR THE NLP SUITE TO WORK. You can remove the NLP alias this script creates by running the NLP_environment_shortcut_remove.bat.

---

## External freeware software  

You will need a handful of freeware external software (JAVA JDK, Gephi, Google Earth Pro, Stanford CoreNLP, WordNet). **No external software, no NLP Suite.** Without these software **you will not be able to do very much with the NLP Suite**.  **Stanford CoreNLP**, in particular, is the basic engine of the NLP Suite analysis of language. And Stanford CoreNLP, in its turns, needs JAVA JDK. **After installing the NLP Suite, a GUI will makke it very easy for you to install these software packages.** 

Click [here](https://github.com/NLP-Suite/NLP-Suite/wiki/Install-External-Software) to **install external freeware software.** 
 
---

