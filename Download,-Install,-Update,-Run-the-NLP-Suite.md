# NLP Suite  ![GitHub release (latest by date)](https://img.shields.io/github/v/release/NLP-Suite/NLP-Suite?color=Green&label=Latest%20Version)  
- [Download the NLP Suite](#Download-the-NLP-Suite)  
- [Unzip the downloaded NLP-Suite file](#Unzip-the-downloaded-NLP-Suite-file)  
  [setup Mac/setup Windows folders](#setup-Macsetup-Windows-folders)  
  [Mac/Windows executable files](#MacWindows-executable-files)  will i
 [Run executable files](#Run-executable-files)  
- [Install Anaconda](#Install-Anaconda)  
  [Verify Anaconda installation](#Verify-Anaconda-installation)  
- [Install NLP Suite](#Install-NLP-Suite)  
  [Verify NLP Suite installation](#Verify-NLP-Suite-installation)  
  [Troubleshoooting](#Troubleshooting)
- [Update NLP Suite](#Update-NLP-Suite)  
- [Run NLP Suite](#Run-NLP-Suite)  

Click [here](https://github.com/NLP-Suite/NLP-Suite/wiki/Install-External-Software) to **install external freeware software** (JAVA JDK, Stanford CoreNLP, SENNA, WordNet, Gephi, Google Earth Pro). Without these software **you will not be able to do very much with the NLP Suite**.  **Stanford CoreNLP**, in particular, is the basic engine of the NLP Suite analysis of language.
 
---

## Download the NLP Suite  

Click **[here](https://github.com/NLP-Suite/NLP-Suite/archive/refs/heads/current-stable.zip)** to download the complete **current release** of the NLP Suite.  
  Click [here](https://github.com/NLP-Suite/NLP-Suite/releases) to view the **NLP Suite Download** page.  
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

Depending upon your machine, Mac or Windows, enter the *setup_Mac* or *setup_Windows* folder. They will look like this, with a handful of **executable files** that you will need to run to setup the NLP Suite.  
  - **Mac**  
    ![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/Mac_setup_folder.png?raw=true)  
  - **Windows**  
   ![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/Windows_setup_folder.png?raw=true)  

### Mac/Windows executable files  

What are executable files? Executable files are files that can run in command prompt/terminal. They have different extensions in Mac and Windows: **.command** for *Mac*, **.bat** for *Windows*.  

### Run executable files

How do you run executable files? Mac and Windows run their executable files (.bat and .command) differently.  
- **Mac** You execute a .command file by *right-clicking* on it, selecting *open*, and clicking *install* if prompted.  
- **Windows** You execute a .bat file by *double clicking* on it.

---

## Install Anaconda   
  [Run STEP1-install_anaconda](#Run-STEP1-install_anaconda)  
  The executable will install Anaconda. You will need Anaconda to run the NLP Suite, in case Anaconda is not installed on your machine. **No Anaconda, no NLP Suite.** Running STEP1 if Anaconda is already installed will not do anything. The script will simply exit. **No harm done!**   

  Depending upon your machine, Mac or Windows, enter the *setup_Mac* or *setup_Windows* folder and run *STEP1-install_anaconda.command* (Mac) or *STEP1-install_anaconda.bat* (Windows).  
*STEP1-install_anaconda.bat* (Windows) to install Anaconda. **STEP1 will install Anaconda (and only Anaconda).**
  **Anaconda** is a distribution required by Python - the main programming language of the NLP Suite - to simplify package management and deployment.

  [Verify Anaconda installation](#Verify-Anaconda-installation)  

---

## Install NLP Suite   

  [Run STEP2-install_components](#Run-STEP2-install_components)  
  The executable will install all the NLP Suite Python and Java scripts. **No STEP2, no NLP Suite.** You can run STEP2 multiple times, if you wish. **No harm done!**  

Depending upon your machine, Mac or Windows, run *STEP2-install_components.command* (Mac) or *STEP2-install_components.ps1* (Windows). For Windows, the extension ps (Powershell) is required because the file installs an icon shortcut at the end. You will need to run *STEP2-install_components.ps1* through right-click -> run using Powershell  

![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/Windows_Powershell.png?raw=true)

  **STEP2 will install all Python modules/packages as well as all Java files. It will take several minutes, please be patient.**
      
  **The Python packages SENNA and wordcloud require the freeware computer language C++ installed on your machine. On a Mac, C++ typically comes already installed. In Wondows, it may or may not. If you do not have C++ already installed, the installation of the package will fail, with errors. Please, read the page on Installing External Software.**
 
Step2, in Windows (but not in Mac!), will also create the **NLP Suite icon** on desktop for easy running of the NLP Suite.  

![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/Windows_NLP_desktop_icon.png?raw=true)

  [Verify NLP Suite installation](#Verify-NLP-Suite-installation)  

---
## Troubleshooting  

Visit the [**Troubleshooting**](https://github.com/NLP-Suite/NLP-Suite/wiki/Troubleshooting) page if you run into errors with the installation.  
  
---

### Run STEP1-install_anaconda  

Depending upon your machine, Mac or Windows, enter the *setup_Mac* or *setup_Windows* folder and run *STEP1-install_anaconda.command* (Mac) or *STEP1-install_anaconda.bat* (Windows).  
*STEP1-install_anaconda.bat* (Windows) to install Anaconda. **STEP1 will install Anaconda (and only Anaconda).**
  **Anaconda** is a distribution required by Python - the main programming language of the NLP Suite - to simplify package management and deployment.

---

### Run STEP2-install_components   

Depending upon your machine, Mac or Windows, run *STEP2-install_components.command* (Mac) or *STEP2-install_components.ps1* (Windows). For Windows, the extension ps (Powershell) is required because the file installs an icon shortcut at the end. You will need to run *STEP2-install_components.ps1* through right-click -> run using Powershell  

![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/Windows_Powershell.png?raw=true)

  **STEP2 will install all Python modules/packages as well as all Java files. It will take several minutes, please be patient.**
      
  **The Python packages SENNA and wordcloud require the freeware computer language C++ installed on your machine. On a Mac, C++ typically comes already installed. In Wondows, it may or may not. If you do not have C++ already installed, the installation of the package will fail, with errors. Please, read the page on Installing External Software.**
 
Step2, in Windows (but not in Mac!), will also create the **NLP Suite icon** on desktop for easy running of the NLP Suite.  

![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/Windows_NLP_desktop_icon.png?raw=true)

---

#### Verify installation  

The installation of all Python packages in STEP2 will end with the line 'Process completed' or 'Installation complete.' HOWEVER, **ERRORS COULD HAVE OCCURRED IN THE INSTALLATION OF SPECIFC PYTHON PACKAGES.** Please, read the **Troubleshooting** sections [Verify Installation](https://github.com/NLP-Suite/NLP-Suite/wiki/Troubleshooting#verify-installation) and [Missing Python Module or Package](https://github.com/NLP-Suite/NLP-Suite/wiki/Troubleshooting#missing-python-module-or-package).  

---

## Update NLP Suite    

### Run setup_auto_update/update  

The NLP Suite is continuously updated by the development team. To ensure that you are always running the latest release of the NLP Suite available on GitHub, run the *setup_auto_update.command* (Mac) or update.command* (Mac) or *setup_auto_update.bat* (Windows) or update.bat* (Windows). The two commands are **mutually exclusive**. Run one or the other.  

**Both update features rely on Git. Please download Git through [this link](https://git-scm.com/downloads) if it hasn’t already been installed.**  

- setup_auto_update.command (Mac) or setup_auto_update.bat (Windows)   
  You need to run this command only once. **The latest release of NLP Suite will be checked on GitHub and updated automatically every time you exit the NLP Suite.**  
- update.command (Mac) or update.bat (Windows) 
  Run this command if you do not want to check for updates automatically. The command will check and update the NLP Suite only when you run it. But... you will need to remember to run it!  

---

## Run NLP Suite    

There are two ways of running the NLP Suite. You can do one or the other to get the same result.  
- **Windows**  
  - double click the **NLP_Suite** icon created by the Windows STEP2-install_components.ps1 installation script on your desktop.

    ![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/Windows_NLP_desktop_icon.png?raw=true) 

  - Enter the setup_Windows folder and run *run.bat*.  

- **Mac**  
  Enter the setup_Mac folder and run *run.command*.

- **Mac & Windows**  
  In both Mac and Windows you can run any of the NLP Suite _main.py scripts (not the _util.py scripts!) directly from command prompt/terminal.  

    ![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/run_GUIscript_interminal.png?raw=true)  
