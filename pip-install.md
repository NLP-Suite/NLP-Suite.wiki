**STEP2** will install all Python packages required to run the NLP Suite. But new algorithms are constantly added to the NLP Suite. These new algorithms may require Python packages not originally listed in requirements.txt when you ran STEP2.

When that happens, the NLP Suite detects a missing package and will warn you that you need to use the `pip install` command in command line/terminal to install that specific package (e.g., `pip install pandas`).

But... for the package installation to be successful, you must be in the right NLP environment. 

Run **STEP3** to place you in the right environment (**you only have to this once but no harm if you accidentally do that repeatedly**). From then on, whenever you open command line/prompt and type NLP you will be placed automatically in the NLP environment and in the NLP Suite/src directory, ready for a new `pip install'.
