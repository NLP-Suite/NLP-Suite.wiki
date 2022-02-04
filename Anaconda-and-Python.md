Nearly all algorithms in the NLP Suite are written in Python. You need to install Python on your machine (and Anaconda which manages Python) in order to be able to run the NLP Suite.

**STEP1 of the NLP Suite installation process installs both Anaconda and Python.**

- [What is an Anaconda environment?](#What-is-an-Anaconda-environment)  
  [Useful conda commands](#Useful-conda-commands)  
- [What is pip?](#What-is-pip)  
  [Useful pip commands](#Useful-pip-commands)  

## What is an Anaconda environment?  

An **Anaconda environment** is a directory that contains a specific collection of installed packages, such as the NLP Suite. Anaconda environments are located in /Users/.../anaconda3/envs/.

**Environments are unique to a specific project, such as the NLP Suite. When you install new Python packages, you must put them in the right NLP Suite environment or you will get an error when using these packages within the NLP Suite.**  

**Two ways to be in the right NLP environment.**  

- **conda activate**  

  Open terminal/command prompt and type 

  `conda activate NLP`  

  and return. **conda environments are case sensitive. Make sure NLP is in caps.**

- **add environment shortcut**  

  Enter the set up_Mac or setup_Windows folder. Run the `NLP_environment_shortcut_add.command` (Mac) or `NLP_environment_shortcut_add.bat` (Windows) by double-clicking it. **You need to run this command only once.** This command will add a shortcut to your command prompt\terminal. In terminal you will need `type NLP` (caps) to automatically:  
  - be placed in your NLP Suite Directory (the equivalent of CD NLP Suite directory)
  - be placed in your NLP Anaconda environment (the equivalent of conda activate NLP). 

  **Remove environment shortcut**  

  If you wish to remove the alias that the `NLP_environment_shortcut_add.command` (Mac) or `NLP_environment_shortcut_add.bat` (Windows) script has created, run the `NLP_environment_shortcut_remove.command` (Mac) or `NLP_environment_shortcut_remove.bat` (Windows). 

### Useful conda commands

Besides the `conda activate NLP` command, conda has several other commands you may find useful. Open command prompt/terminal and type any of the following commands.  

- `conda info --envs`  
  will give you a list of the environments on your machine; you will see at least two environments, **base** and **NLP**.  
- `conda list`  
  will give you a list of all packages installed in an environment; make sure to be in the right environment by sing conda activate).  
- `conda env remove --name NLP Suite`  
  will delete an environment (i.e., NLP Suite) wrongly created or no longer necessary. 
- `conda create -n NLP -y`  
  will re-create the NLP environment that you may have accidentally deleted. You will then need to run `conda activate NLP` and CD to the NLP folder then `python -m pip install -r requirements.txt` or `python3 -m pip install -r requirements.txt` to reinstall all packages and be back to where you were before deleting the NLP environment.  
 
## What is pip?  

Occasionally, you may be required by the NLP Suite to install a Python package. The NLP Suite will tell you that you need to use the **pip install** package command for that specific package. To install packages you will need to be in the right **environment**. 


  pip is a package-management system written in Python used to install and manage software packages. 

### Useful pip commands  

pip commands, to work as expected, require that you are in the right NLP environment, by either methods illustrated [above](#What-is-an-environment) to avoid installing/uninstalling a package in the wrong environment (e.g., base). Once in the proper environment, in command prompt/terminal, type any of the following commands.

- **pip install**  
  to install a package in the selected environment  

  pip install <PACKAGE_NAME>** or **pip3 install <PACKAGE_NAME> - where <PACKAGE_NAME> is the name of the Python package you wish to install.  

  e.g., `pip install pandas`  

- **pip install package version**  
  to install a specific version of a package in the selected environment  

  e.g., `pip install pandas~=1.2.1`  

- **pip uninstall**  
  to uninstall a package in the selected environment  

  e.g., `pip uninstall pandas`
