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

---

### Unzip the downloaded file  

1. Double click to unzip the downloaded file and enter the extracted folder

![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/images/image007.png?raw=true)

- The folder should be called NLP-Suite followed by the version number. The extracted content should be like this.

![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/images/image008.png?raw=true)
  
---

### Run STEP1-install_anaconda.bat  

Enter the setup_Mac folder. Run "STEP1-install_anaconda" by right-clicking on it and select "open." Click "install" if prompted.

---

### Run STEP2-install_components.ps1  

 
Run "STEP2-install_components" by right-clicking on it and select "open."

    **STEP2 will install all Python modules/packages as well as all Java files. It will take several minutes, please be patient.
      STEP2 will end printing Process completed or Installation complete. HOWEVER, ERRORS COULD HAVE OCCURRED IN THE INSTALLATION OF SPECIFC PACKAGES. CHECK THE LONG LIST IN TERMINAL/COMMAND LINE FOR ANY ERRORS. You can use the CTRL+F command to search for such words as "error," "fail." Check the Troubleshooting page and raise an Issue.**

---

### Verify installation  

The installation of all Python packages in STEP2 will end with the line 'Process completed' or 'Installation complete.' HOWEVER, ERRORS COULD HAVE OCCURRED IN THE INSTALLATION OF SPECIFC PYTHON PACKAGES. Please, read the **Troubleshooting** sections [Verify Installation](https://github.com/NLP-Suite/NLP-Suite/wiki/Troubleshooting#verify-installation) and [Missing Python Module or Package](https://github.com/NLP-Suite/NLP-Suite/wiki/Troubleshooting#missing-python-module-or-package).  

---

## Run add_shortcut.bat/remove_shortcut.bat

Run the add_terminal_shortcut.command file by right-clicking it and select "open." This will add a shortcut to your terminal that will allow you to type nlp and automatically be placed into your NLP Anaconda environment as well as in your NLP Suite Directory. You can remove the alias this script creates by running the remove_terminal_shortcut.command.

---

## Update NLP Suite

There are two ways of updating to the newest NLP Suite version.
1.	Double click update.command on your local machine every time you want to get new/changed files from GitHub.
2.	Double click on setup_auto_update.command and, from then on, when exiting the NLP Suite new/changed files will be automatically pulled from GitHub. You only need to click on setup_auto_update.command once.

---

## Run NLP Suite

To run the NLP Suite, once installed or updated, please double click the Mac_run.command under setup_Mac folder. 

![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/images/image011.png?raw=true)