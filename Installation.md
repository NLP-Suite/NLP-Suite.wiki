# Installation of NLP Suite

To install NLP Suite:

1. Ensure your operating system is supported (listed supported architectures are below)
2. Download the [latest release](https://github.com/NLP-Suite/NLP-Suite/releases/latest) of NLP Suite (both **Python** and **Java** files).
3. After downloading, open the setup folder for your operating system and run the install scripts by double clicking on them.
    - Instructions for [Windows](https://github.com/NLP-Suite/NLP-Suite/wiki/Installation#setup-instructions-for-windows)
    - Instructions for [Mac](https://github.com/NLP-Suite/NLP-Suite/wiki/Installation#setup-instructions-for-mac)
5. Follow the installation by reading any terminal or console output. 

## Supported Systems

The following systems have been tested on:

- OS X (intel)
- Windows 10


The following systems are not officially supported, but have been proven to work:

- OS X (Apple Silicon - using Rosetta)


# Setup Instructions for Windows

1. Unzip (extract) the downloaded zip folder

2. Open the `NLP/setup_Windows/` subfolder

3. If you don't have [Anaconda](https://www.anaconda.com/products/individual#windows) installed yet, please download the `exe` and place the `exe` in the `NLP/setup_Windows/` subfolder.

3. Run "STEP1-install_anaconda" by double-clicking on it.
    - SKIP THIS STEP IF YOU ALREADY HAVE ANACONDA INSTALLED ON YOUR MACHINE
    - If you'd like to skip this step, make sure you have Anaconda in $PATH. One way to check is to type conda in a command-line window, press enter, and see if there is an error. [See here on how to add Anaconda to $PATH if already installed](https://www.geeksforgeeks.org/how-to-setup-anaconda-path-to-environment-variable/)

4. Run "STEP2-install_components" through: right-click -> run using Powershell

5. Double click to run setup_auto_update.bat
    - The auto update feature relies on GitHub. Please download Git through [this link](https://git-scm.com/downloads).

If you encounter any problems, feel free to [start a new issue](https://github.com/NLP-Suite/NLP-Suite/issues/new/choose). For a list of current issues with the NLP Suite, [click here](https://github.com/NLP-Suite/NLP-Suite/issues).

## Update Instructions

There are two ways of updating to the newest NLP Suite version (**requires [git](https://github.com/git-guides/install-git**):
1. Double click `update.bat` on your local machine every time you want to get new/changed files from GitHub.
2. Double click on `setup_auto_update.bat` and, from then on, when exiting the NLP Suite new/changed files will be automatically pulled from GitHub. You only need to click on setup_auto_update.bat once to configure the auto updates.

### Shortcuts

Run the `add_shortcut.bat` file by double clicking it. This will add a shortcut to your command prompt that will allow you to type `nlp` and automatically be placed into your NLP Anaconda environment as well as in your NLP Suite Directory. You can remove the alias this script creates by running the `remove_shortcut.bat`.


# Setup Instructions for Mac

1. Unzip (extract) the downloaded zip folder

2. Open the `NLP/setup_Windows/` subfolder 

3. Run "STEP1-install_anaconda" by double-clicking on it. Click "install" if prompted.
    - SKIP THIS STEP IF YOU ALREADY HAVE ANACONDA INSTALLED ON YOUR MACHINE.
    - If you'd like to skip this step, make sure you have Anaconda in $PATH. One way to check is to type conda in a terminal window, press enter, and see if there is an error. [See here on how to add Anaconda to $PATH if already installed](https://www.geeksforgeeks.org/how-to-setup-anaconda-path-to-environment-variable/)

4. Run "STEP2-install_components" by double-clicking on it

5. Double click to run setup_auto_update.command

WARNING: The NLP suite relies on many Python packages, so it may not work on macs with Apple Silicon (M1 Chip). 

If you encounter any problems, feel free to [start a new issue](https://github.com/NLP-Suite/NLP-Suite/issues/new/choose). For a list of current issues with the NLP Suite, [click here](https://github.com/NLP-Suite/NLP-Suite/issues).

# Update Instructions

There are two ways of updating to the newest NLP Suite version (**requires [git](https://github.com/git-guides/install-git**):
1. Double click update.command on your local machine every time you want to get new/changed files from GitHub.
2. Double click on setup_auto_update.command and, from then on, when exiting the NLP Suite new/changed files will be automatically pulled from GitHub. You only need to click on setup_auto_update.command once.

## Shortcuts

Run the `add_terminal_shortcut.command` file by double clicking it. This will add a shortcut to your terminal that will allow you to type `nlp` and automatically be placed into your NLP Anaconda environment as well as in your NLP Suite Directory. You can remove the alias this script creates by running the `remove_terminal_shortcut.command`.

