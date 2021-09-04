## Installation  

- [Unzip the downloaded file](#Unzip)
- [Run STEP1](#Run-STEP1)
- [Run STEP2](#Run-STEP2)
- [Run setup_auto_update.bat](#Run-update)
- [Run add_shortcut.bat](#Run-add-shortcut)

### Unzip the downloaded file  

 and enter the extracted folder

![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/images/image001.png?raw=true)

- The folder should be called NLP-Suite followed by the version number. The extracted content should be like this:

![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/images/image002.png?raw=true)

### Run STEP1  

2. Enter the setup_Windows folder. Run "STEP1-install_anaconda" by double-clicking on it. **This will install Anaconda (and only Anaconda).**
- **SKIP THIS STEP IF YOU ALREADY HAVE ANACONDA INSTALLED ON YOUR MACHINE** 
- If you would like to skip this step, make sure you have Anaconda in $PATH. One way to check if you do is to type conda in a command-line window, press enter, and see if there is an error.

![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/images/image003.png?raw=true)
Example of properly installed Anaconda in PATH
 
![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/images/image004.png?raw=true)
Example of missing Anaconda in PATH  

### Run STEP2  
 
3.	Run "STEP2-install_components" through right-click -> run using Powershell 

    STEP2 will install all Python modules/packages as well as all Java files. It will take several minutes, please be patient.
      STEP2 will end printing 'Process completed' or 'Installation complete.' HOWEVER, ERRORS COULD HAVE OCCURRED IN THE INSTALLATION OF SPECIFC PACKAGES. Please, read the **Troubleshooting** sections [Verify Installation](https://github.com/NLP-Suite/NLP-Suite/wiki/Troubleshooting#verify-installation) and [Missing Python Module or Package](https://github.com/NLP-Suite/NLP-Suite/wiki/Troubleshooting#missing-python-module-or-package).  

    **The Python package wordcloud requires the freeware computer language C++ installed on your machine. If you do not have C++ already installed, the installation of the package will fail, with errors. Please, read the page on Installing External Software.**
 
![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/images/image005.png?raw=true)

## Run setup_auto_update.bat  

Run the setup_auto_update.bat by Double clicking on it.  Running this command will ensure that you are always running the latest release of the NLP Suite available on GitHub. The latest release will be checked and updated automatically every time you exit the NLP Suite.

- **The auto-update feature relies on Git.** Please download Git through [this link](https://git-scm.com/downloads) if it hasn’t been installed.

## Run add_shortcut.bat  

Run the add_shortcut.bat file by double-clicking it. This will add a shortcut to your command prompt that will allow you to type nlp and automatically be placed into your NLP Anaconda environment as well as in your NLP Suite Directory. 

## Run remove_shortcut.bat

You can remove the alias this script creates by running the remove_shortcut.bat.

![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/images/image006.png?raw=true)