
- [**Install, Update, Run the NLP Suite**](#Install-Update-Run-the-NLP-Suite)  
  This page contains information on how to **INSTALL** the NLP Suite, on how to keep your local package constantly up-to-date with the latest release on GitHub (**UPDATE**), and on how **RUN** the NLP Suite. Read these pages carefully and follow the instructions; it will save you a lot of grief later.  
  - [**Troubleshooting**](https://github.com/NLP-Suite/NLP-Suite/wiki/Troubleshooting)  
    You have run into errors with the installation. Visit the Troubleshooting page for common problems and solutions.
- [**Install External Software**](https://github.com/NLP-Suite/NLP-Suite/wiki/External-Software-Installation)  
  The NLP Suite relies on a number of external software to do specialized things, from JAVA JDK to Stanford CoreNLP, SENNA, MALLET, WordNet, Gephi, Google Earth Pro. You will need to install these **free** software packages. JAVA JDK and Stanford CoreNLP are a must; the others, you can download as needed.
- [**Anaconda and Python**](https://github.com/NLP-Suite/NLP-Suite/wiki/Anaconda-and-Python)  
  The algorithms of the NLP Suite are mostly written in **Python**. Python, in its turn, relies on **Anaconda**. It will help you a great deal reading the Anaconda and Python page!
## Install, Update, Run the NLP Suite  

- [Unzip the downloaded NLP-Suite file](#Unzip-the-downloaded-NLP-Suite-file)  
  [setup Mac/setup Windows folders](#setup-Macsetup-Windows-folders)  
  [Mac/Windows executable files](#MacWindows-executable-files)  
 [Run executable files](#Run-executable-files)  
- [Install NLP Suite](#Install-NLP-Suite)  
  [Verify installation](#Verify-installation)    
- [Update NLP Suite](#Update-NLP-Suite)  
- [Run NLP Suite](#Run-NLP-Suite)  

---

## Unzip the downloaded NLP-Suite file  

 Once you download the zipped NLP Suite file, unzip it. 
1. The folder should be called **NLP-Suite**. 
2. You can place the NLP-Suite folder **anywhere you want on your laptop** (e.g., C:\Program Files (x86) or Desktop).

The extracted content should be like this.

![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/images/image002.png?raw=true)  

---

### setup Mac/setup Windows folders  

Depending upon your machine, Mac or Windows, enter the *setup_Mac* or *setup_Windows* folder. They will look like this, with a handful of **executable files** that you will need to run to setup the NLP Suite.  
  - **Mac**  
    ![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/images/Mac_setup_folder.png?raw=true)  
  - **Windows**  
   ![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/images/Windows_setup_folder.png?raw=true)  

### Mac/Windows executable files  

What are executable files? Executable files are files that can run in command prompt/terminal. They have different extensions in Mac and Windows: **.command** for *Mac*, **.bat** for *Windows*.  

### Run executable files

How do you run executable files? Mac and Windows run their executable files (.bat and .command) differently.  
- **Mac** You execute a .command file by *right-clicking* on it, selecting *open*, and clicking *install* if prompted.  
- **Windows** You execute a .bat file by *double clicking* on it.

---

## Install NLP Suite    

- [Run STEP1-install_anaconda](#Run-STEP1-install_anaconda)
- [Run STEP2-install_components](#Run-STEP2-install_components)
  - [Verify installation](#Verify-installation)

---

### Run STEP1-install_anaconda  

Depending upon your machine, Mac or Windows, enter the *setup_Mac* or *setup_Windows* folder and run *STEP1-install_anaconda.command* (Mac) or *STEP1-install_anaconda.bat* (Windows).  
*STEP1-install_anaconda.bat* (Windows) to install Anaconda. **STEP1 will install Anaconda (and only Anaconda).**
  **Anaconda** is a distribution required by Python - the main programming language of the NLP Suite - to simplify package management and deployment.

---

### Run STEP2-install_components   

Depending upon your machine, Mac or Windows, run *STEP2-install_components.command* (Mac) or *STEP2-install_components.ps1* (Windows). For Windows, the extension ps (Powershell) is required because the file installs an icon shortcut at the end. You will need to run *STEP2-install_components.ps1* through right-click -> run using Powershell  

![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/images/image005.png?raw=true)

  **STEP2 will install all Python modules/packages as well as all Java files. It will take several minutes, please be patient.**
      
  **The Python packages SENNA and wordcloud require the freeware computer language C++ installed on your machine. On a Mac, C++ typically comes already installed. In Wondows, it may or may not. If you do not have C++ already installed, the installation of the package will fail, with errors. Please, read the page on Installing External Software.**
 
Step2, in Windows (but not in Mac!), will also create the **NLP Suite icon** on desktop for easy running of the NLP Suite.  

![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/images/image006.png?raw=true)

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

There are three ways of running the NLP Suite. You can do one or the other to get the same result.  
- **Windows**  
  - double click the **NLP_Suite** icon created by the Windows STEP2-install_components.ps1 installation script on your desktop.

    ![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/images/image006.png?raw=true) 

  - Enter the setup_Windows folder and run *run.bat*.  

  - in command prompt/terminal  
    You can run any of the NLP Suite _main.py scripts (not the _util.py scripts!) directly from command prompt/terminal.  

    ![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/images/run_GUIscript_interminal.png?raw=true)  

- **Mac**  
  Enter the setup_Mac folder and run *run.command*.