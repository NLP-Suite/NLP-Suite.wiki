### NLP Suite  ![GitHub release (latest by date)](https://img.shields.io/github/v/release/NLP-Suite/NLP-Suite?color=Green&label=Latest%20Version)  

## Troubleshooting NLP Installation
- [Verify Installation](#verify-installation): **MUST READ**
  - [Verify Anaconda Installation (STEP1)](#Verify-Anaconda-Installation-STEP1)
  - [Verify NLP Suite Installation (STEP2)](#Verify-NLP-Suite-Installation-STEP2)
  - [Verify NLP Suite Startup](#Verify-NLP-Suite-Startup)
- [Common Errors](#common-errors)
  - [Corrupt or Rushed Installation](#corrupt-or-rushed-installation)
  - [Missing Python Module or Package](#missing-python-module-or-package)
  - [Anaconda Directory Already Exists](#anaconda-directory-already-exists)
- [Troubleshooting Mac](#troubleshooting-mac)  
  - [zsh vs bash](#zsh-vs-bash)
  - [Developer cannot be verified warning](#Developer-cannot-be-verified-warning)
- [Troubleshooting Windows](#troubleshooting-windows)
  - [Microsoft C++](#Microsoft-C)

---

## Verify Installation

Use these steps to check that the installation of STEP1 and STEP2 have performed correctly.

### Verify Anaconda Installation (STEP1)**  

Open a command prompt/terminal and type `conda activate`  
- **Correct Anaconda installation**  
  Depending upon your machine, Mac or Windows, if Anaconda is **correctly installed**, you should see this. 
  - **Mac**  
    ![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/Anaconda_OK_Mac.png?raw=true)  
  - **Windows**  
    ![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/anaconda_OK_Windows.png?raw=true)  

- **Incorrect Anaconda installation**  
  Depending upon your machine, Mac or Windows, if Anaconda is **not correctly installed**, you should see this. Run STEP1 again and look for any errors.
  - **Mac**  
  ![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/Anaconda_not_OK_Mac.png?raw=true)  
  - **Windows**  
  ![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/anaconda_not_OK_Windows.png?raw=true)  
  
**If something went fundamentally wrong in installing Anaconda in STEP1, you may need to delete Anaconda all together and start over. HOW DO YOU DO THAT? Open command line/prompt and type**  
rm -rf ~/anaconda  
Press Enter to execute the command and run STEP1 again.  

### **Verify NLP Suite Installation (STEP2)**  

STEP2 will always end the installation with the line 'Process completed' or 'Installation complete'. HOWEVER, ERRORS COULD HAVE OCCURRED IN THE INSTALLATION OF SPECIFC PACKAGES. CHECK THE LONG LIST IN TERMINAL/COMMAND LINE FOR ANY ERRORS. You can use the CTRL+F command to search for such words as "error," "fail."   

Open a command prompt/terminal and type `conda activate NLP`
NLP must be in caps since the conda activate command is **case sensitive**. Click [here](https://github.com/NLP-Suite/NLP-Suite/wiki/Anaconda-and-Python#What-is-an-Anaconda-environment) for **information on conda commands and environments**.
If the conda activate NLP command gives you an error, you most likely did not run STEP 2 successfully. Try again and look for any errors. **Raise an Issue in GitHub**.  

### **Verify NLP Suite Startup**  

   Double click your appropriate "run" script and ensure you are able to see the following welcome message:  

   ![image](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/nlp-welcome.png)  
   (The NLP Graphical User Interface (GUI) after downloading, installing, and running the `NLP_welcome_main.py`)

---

## Common Errors

### Corrupt or Rushed Installation

When installing, there are various software programs that are being downloaded in the background and may take time to install properly. You **must wait before moving on to the next step/script** until you see that the current installation has completed. You can notice that the script has completed when you see the terminal is prompting you for another command:

![mac](https://code2care.org/zsh/move-from-zsh-to-bash-shell-macos/images/Move%20from%20Zsh%20to%20Bash%20Shell%20macOS%20Terminal%20Example.png)

![windows](https://upload.wikimedia.org/wikipedia/commons/b/b3/Command_Prompt_on_Windows_10_RTM.png)

---

### Anaconda Directory Already Exists

While running STEP 1, if you see `ERROR: File or Directory already exists: <PATH>`:
1. Visit that path by opening a terminal and paste `open <PATH>`
2. Delete that main folder

EX: So if I get the error: `ERROR: File or Directory already exists: /Users/NLP-Suite/anaconda`
Then I should delete the `anaconda` folder in `/Users/NLP-Suite/anaconda`

---

### Missing Python Module or Package

When running the NLP Suite, you may run into "package does not exist" errors or something similar. To fix this problem open your terminal/command prompt and type the following (each line followed by a RETURN):  

Please, read the wiki section on [pip install packages & NLP environment](https://github.com/NLP-Suite/NLP-Suite/wiki/Anaconda-and-Python).

---

## Troubleshooting Mac

### zsh vs bash

  Since macOS 10.15 (Catalina) the default macOS shell has been switched from `bash` to `zsh`, and the NLP-Suite setup script has been optimized for zsh not bash. If you encounter errors with the installation of Python packages (e.g., Stacy), most likely you are running bash. Open command line/terminal and run
  `conda init bash`
  Then run `STEP2` again.
  Ensure you are running ZSH [What Is ZSH?](https://en.wikipedia.org/wiki/Z_shell)
  - You can do this on Mac by opening a terminal and typing `chsh -s /bin/zsh`  
  ![mac](https://i.imgur.com/PCyT9Af.png)

### Developer cannot be verified warning  

  Visit [The App Is From an Unidentified Developer](https://support.apple.com/en-us/HT202491) to fix the problem:  

  ![mac](https://support.apple.com/library/content/dam/edam/applecare/images/en_US/macos/Big-Sur/macos-big-sur-alert-unverified-developer.png)

---

## Troubleshooting Windows

### Microsoft C++  

Some of the Python packages (e.g. SENNA or wordclouds) require the freeware (Community edition) Microsoft Visual C++ 14.0 or greater. If the installation of these packages gives an error because you do not have C++ on your machine, you will need to install it. Please, read the wiki section [Microsoft C++](https://github.com/NLP-Suite/NLP-Suite/wiki/Install-External-Software#Microsoft-C) under **Installing External Software**.
