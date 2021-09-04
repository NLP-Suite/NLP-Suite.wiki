# Troubleshooting NLP Installation

- [Verify Installation](#verify-installation): **MUST READ**
- [Common Errors](#common-errors)
  - [Corrupt or Rushed Installation](#corrupt-or-rushed-installation)
    - [Missing Python Module or Package](#missing-python-module-or-package)
    - [Anaconda Directory Already Exists](#anaconda-directory-already-exists)
- [Troubleshooting Mac](#troubleshooting-mac)
- [Troubleshooting Windows](#troubleshooting-windows)
  - [Microsoft C++ Required](#microsoft-visual-c-plus-plus)

### Verify Installation

Use these steps to see which Python script may have caused an error during your installation.

1. **Verify Python Package Installation**  

    STEP2 will always end the installation with the line 'Process completed' or 'Installation complete'. HOWEVER, ERRORS COULD HAVE OCCURRED IN THE INSTALLATION OF SPECIFC PACKAGES. CHECK THE LONG LIST IN TERMINAL/COMMAND LINE FOR ANY ERRORS. You can use the CTRL+F command to search for such words as "error," "fail." Check the items in the Troubleshooting page and raise an Issue in GitHub.**  

2. **Verify Anaconda Installation**  

  - Open a command prompt/terminal and type `conda activate`
    - If this gives you an error, you did not install Anaconda correctly. Try running STEP 1 again and verify for any errors
  - In the same command prompt/terminal, type `conda activate NLP` NLP must be in caps since the conda activate command is **case sensitive**. 
    - If this gives you an error, you most likely did not run STEP 2 successfully. Try again and look for any errors  

3. **Verify NLP Startup**  

   Double click your appropriate "run" script and ensure you are able to see the following welcome message:  

   ![image](https://user-images.githubusercontent.com/79026295/115375823-26a13000-a19c-11eb-98cc-6726e3eaf7b8.png)  
   (The NLP Graphical User Interface (GUI) after downloading, installing, and running the `NLP_welcome_main.py`)

### Common Errors

#### Corrupt or Rushed Installation

When installing, there are various software programs that are being downloaded in the background and may take time to install properly. You **must wait before moving on to the next step/script** until you see that the current installation has completed. You can notice that the script has completed when you see the terminal is prompting you for another command:

![mac](https://code2care.org/zsh/move-from-zsh-to-bash-shell-macos/images/Move%20from%20Zsh%20to%20Bash%20Shell%20macOS%20Terminal%20Example.png)

![windows](https://upload.wikimedia.org/wikipedia/commons/b/b3/Command_Prompt_on_Windows_10_RTM.png)

#### Anaconda Directory Already Exists

While running STEP 1, if you see `ERROR: File or Directory already exists: <PATH>`:
1. Vist that path by opening a terminal and paste `open <PATH>`
2. Delete that main folder

EX: So if I get the error: `ERROR: File or Directory already exists: /Users/NLP-Suite/anaconda`
Then I should delete the `anaconda` folder in `/Users/NLP-Suite/anaconda`

#### Missing Python Module or Package

When running the NLP Suite, you may run into "package does not exist" errors or something similar. To fix this problem open your terminal/command prompt and type the following (each line followed by a RETURN):  

   **CD C:\Program Files (x86)\NLP** - to change directory (CD) to the directory where you installed the NLP Suite  
   **conda activate NLP** - to activate the right NLP environment; NLP must be in caps since the conda activate command is **case sensitive**.  
   **pip install <PACKAGE_NAME>** or **pip3 install <PACKAGE_NAME>** - where <PACKAGE_NAME> is the name of the package that prompted the error. 

### Troubleshooting Mac

Please review the [Verify Installation](#verify-installation) section to better diagnose which steps may be prompting an error. Some common solutions that have fixed other extraneous errors:

- Ensure you are running ZSH([What Is ZSH?](https://en.wikipedia.org/wiki/Z_shell))
  - You can do this on Mac by opening a terminal and typing `chsh -s /bin/zsh`
![mac](https://i.imgur.com/PCyT9Af.png)
- Visit ["The App Is From an Unidentified Developer"](https://support.apple.com/en-us/HT202491) to fix:
![mac](https://support.apple.com/library/content/dam/edam/applecare/images/en_US/macos/Big-Sur/macos-big-sur-alert-unverified-developer.png)


### Troubleshooting Windows

#### Microsoft C++ Required  

In order to correctly install some of the Python packages (e.g. SENNA or wordclouds), you may be required to install Microsoft Visual C++ 14.0 or greater. Please, read the **Installation instructions** section for C++ [Microsoft C+](https://github.com/NLP-Suite/NLP-Suite/wiki/External-Software-Installation)#Microsoft-C).

the You can install C++ through the [Microsoft Visual Build Tools](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2019).
![mac](https://support.apple.com/library/content/dam/edam/applecare/images/en_US/macos/Big-Sur/macos-big-sur-alert-unverified-developer.png)

