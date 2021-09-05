- [Install NLP Suite](#Install-NLP-Suite)  
- [Update NLP Suite](#Update-NLP-Suite)  
- [Run NLP Suite](#Run-NLP-Suite)  

---

## Install NLP Suite    

- [Unzip the downloaded file](#Unzip-the-downloaded-file)
- [Run STEP1-install_anaconda.bat](#Run-STEP1-install_anacondabat)
- [Run STEP2-install_components.ps1](#Run-STEP2-install_componentsps1)
  - [Verify installation](#Verify-installation)
- [Run setup_auto_update.bat/update.bat](#Run-setup_auto_updatebatupdatebat)
- [Run add_shortcut.bat/remove_shortcut.bat](#Run-add_shortcutbatremove_shortcutbat)  

---

### Unzip the downloaded file  

 Once you download the zipped NLP Suite file, unzip it. 
1. The folder should be called NLP-Suite followed by the version number. 
2. You can place the NLP-Suite folder anywhere you want on your laptop (e.g., C:\Program Files (x86) or Desktop).

![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/images/image001.png?raw=true)

The extracted content should be like this:

![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/images/image002.png?raw=true)  

---

### Run STEP1-install_anaconda.bat  

Enter the setup_Windows folder. Double click on "STEP1-install_anaconda.bat" to install Anaconda. **STEP1 will install Anaconda (and only Anaconda).**
  **Anaconda** is a distribution required by Python - the main programming language of the NLP Suite - to simplify package management and deployment.

---

### Run STEP2-install_components.ps1  

Run "STEP2-install_components.ps1" through right-click -> run using Powershell 

  STEP2 will install all Python modules/packages as well as all Java files. It will take several minutes, please be patient.
      
  **The Python package wordcloud requires the freeware computer language C++ installed on your machine. If you do not have C++ already installed, the installation of the package will fail, with errors. Please, read the page on Installing External Software.**
 
![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/images/image005.png?raw=true)

Step2 will also create the NLP Suite icon on desktop for easy running of the NLP Suite.  

![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/images/image006.png?raw=true)

---

### Verify installation  

The installation of all Python packages in STEP2 will end with the line 'Process completed' or 'Installation complete.' HOWEVER, ERRORS COULD HAVE OCCURRED IN THE INSTALLATION OF SPECIFC PYTHON PACKAGES. Please, read the **Troubleshooting** sections [Verify Installation](https://github.com/NLP-Suite/NLP-Suite/wiki/Troubleshooting#verify-installation) and [Missing Python Module or Package](https://github.com/NLP-Suite/NLP-Suite/wiki/Troubleshooting#missing-python-module-or-package).  

---

## Update NLP Suite    

### Run setup_auto_update.bat/update.bat  

The NLP Suite is continuously updated by the development team. To ensure that you are always running the latest release of the NLP Suite available on GitHub, run the setup_auto_update.bat or update.bat. The two commands are **mutually exclusive**. Run one or the other.  

**Both update features rely on Git. Please download Git through [this link](https://git-scm.com/downloads) if it hasn’t already been installed.**  

- setup_auto_update.bat  
  You need to run this command only once. **The latest release of NLP Suite will be checked on GitHub and updated automatically every time you exit the NLP Suite.**  
- update.bat  
  Run this command if you do not want to check for updates automatically. update.bat will check and update the NLP Suite only when you run it. But... you will need to remember to run it!  

---

## Run NLP Suite    

There are wo ways of running the NLP Suite. You can do one or the other to get the same result.  
- Double click the **NLP_Suite icon** created by the Windows STEP2-install_components.ps1 installation script on your desktop.

  ![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/images/image006.png?raw=true) 

- Enter the setup_Windows folder. Double click on the **run.bat** file.

---

## Run add_shortcut.bat/remove_shortcut.bat

There may times when you need to in the right Anaconda NLP environment and in the right directory where you put your NLP Suite. This will be particularly useful if you need to pip install new Python packages, since these will need to be installed in the correct NLP environment or they will not be recognized by the NLP Suite. 

- Add shortcut

Enter the setup_Windows folder. Run the add_shortcut.bat file by double-clicking it. This will add a shortcut to your command prompt\terminal. In terminal you will need type nlp to automatically: 
  - be placed in your NLP Suite Directory (the equivalent of CD <NLP Suite directory>)
  - be placed in your NLP Anaconda environment (the equivalent of conda activate NLP). 
**You need to run this command only once.** 

- Remove shortcut  

If you wish to remove the alias that the add_shortcut.bat script has created, run the remove_shortcut.bat file by double-clicking it. 
