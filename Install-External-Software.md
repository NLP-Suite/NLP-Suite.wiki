The NLP Suite relies on a set of **external freeware software** to run specialized algorithms. Without Java and Stanford CoreNLP you will not be able to do much with the NLP Suite.  

**When you first run the NLP Suite, you will be directed to the appropriate websites for downloading external software so there is reaally no need to bother with these instructions. But... just in case, you can also follow the instructions on this page to download the various required pieces of software ahead of time.**

- [JAVA JDK](#JAVA-JDK)
- [Stanford CoreNLP](#Stanford-CoreNLP)
- [SENNA](#SENNA)
- [MALLET](#MALLET)
- [WordNet](#WordNet)
- [Gephi](#Gephi)
- [Google Earth Pro](#google-earth-pro)
- [Microsoft C++](#Microsoft-C)  

You will need to download and install each package, as shown below. Once installed, in the NLP_menu_main GUI you can setup each package to let the NLP Suite know where each package is saved on your machine (you will only need to do this once).   

![NLP Suite software check](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/external_software_check.png?raw=true)  

#### Where To Install External Software

In a **Windows machine**, you can install Stanford CoreNLP, SENNA, WordNet, Gephi in `C:\Program Files` or `C:\Program Files (x86)` or `Desktop`.
On a **Mac**, you can install the external software in `Applications` or `/opt`.

**WARNING: Do not install external software inside the NLP Suite folder.**
For Mallet installation location, see the warning instruction below under MALLET.

---

### JAVA JDK

  Several scripts in the NLP Suite (e.g., Stanford CoreNLP, Ngram Viewer, Sentence complexity, WordNet) are written in Java. You will need to download 
  and install the Java Standard Edition (SE) Development Kit **JDK** from the Oracle Java website. Currently, CoreNLP requires a Java release at least 
  8 or above, although ... **Stanford CoreNLP seems to work best with JAVA JDK 8**.  So...  

**Install JAVA JDK 8**  

  **STEP 1** JAVA JDK [Download here](https://www.oracle.com/java/technologies/javase-downloads.html)  
  When the Oracle JAVA page opens  
  ![JAVA](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/JAVA1.png?raw=true)  
  **STEP 2** scroll down to **JAVA SE 8** and click on JDK Download (item circled in the picture). **Java 8 seems to work best with Stanford CoreNLP.**  
  ![JAVA](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/JAVA2.png?raw=true)  
  **STEP 3** When the new JAVA JDK opens, you will need to scroll down and select the Java JDK version appropriate for your machine (Windows or Mac).  
  ![JAVA for Mac](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/JAVA3.png?raw=true)  
  **STEP 4** Scroll down to macOSx64 Click if you have a Mac machine and click on the download button (item circled in the picture).  
  ![JAVA for Mac](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/JAVA4_Mac.png?raw=true)  
  **STEP 5** Scroll down to Windows x86 or Windows x64 if you have a Windows machine.  
  **STEP 6** How do you know which Windows system you are running? Click Start, type system in the search box, and, under Control Panel, click System. 
  In the right pane, look at the System Type entry. For a 32-bit version operating system, it will say X86-based PC. For a 64-bit version, you'll see 
  X64-based PC.  
  **STEP 7** Click on either download button (X86 or X64) depending upon your system (items circled in the picture).  
  ![JAVA for Windows](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/JAVA4_Windows.png?raw=true)  
  **STEP 8** After clicking on the download button, you will be required to accept the Oracle License Agreement to continue (item circled in the picture).  
  ![JAVA License Agreement](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/JAVA5_Accept.png?raw=true)  
  **STEP 9** You will be required to sign in in your Oracle account or create a **free** account if you do not have one.  
  ![JAVA Sign in](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/JAVA6_Sign_in.png?raw=true)  
  **STEP 10 AT LONG LAST!** After signing in, the download starts, at long last!  
  ![JAVA download](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/JAVA7_download.png?raw=true)  
  **STEP 11** The downloaded file is an executable file, of type exe. Just click on it to install JAVA JDK.  

To ensure and test that you installed **Java JDK 8**, go to command prompt/terminal and type
**Java - version**  

  ![JAVA download](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/JAVA8_version.png?raw=true)  

---

### Stanford CoreNLP

  **Stanford CoreNLP** The main NLP parser and annotator [Download here](https://stanfordnlp.github.io/CoreNLP/download.html)  

  When the Stanford CoreNLP webpage opens, scroll down and click on Download CoreNLP 4.2.2 (item circled in the picture, last line in the picture)  
  ![CoreNLP](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/CoreNLP.png?raw=true)  

  **WARNING!!!**  

  Stanford CoreNLP downloads an archived zip file. Make sure that when you unarchive the file, you do not end up creating the same folder inside a folder. If your unarchived Stanford CoreNLP folder looks like this, for instance, you will have a problem running the Stanford CoreNLP algorithms. The NLP Suite does check such incorrect installation, warning the user, but... you must as well make sure you have installed these archives correctly.  

  **Incorrect installation** of the Stanford CoreNLP archive (item circled in the picture)  
  ![CoreNLP incorrect folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/CoreNLP_incorrect_folder.png?raw=true)  

  **Correct installation** of the Stanford CoreNLP archive.  
  ![CoreNLP correct folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/CoreNLP_correct_folder.png?raw=true)  

---

### SENNA

  **SENNA** SVO extractor (Subject-Verb-Object) [Download here](https://ronan.collobert.com/senna/)  

  When the SENNA webpage opens, click on download page (item circled in the picture, last line in the picture)  
  ![SENNA](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/SENNA1.png?raw=true)  
  Scroll all the way down and click on I AGREE  
  ![SENNA](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/SENNA2.png?raw=true)  
  At this point the SENNA archive will start downloading  
  ![SENNA](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/SENNA3.png?raw=true)  
  SENNA downloads the file as a tgz archive (rather than zip). How do you unzip such archive? 
  ![SENNA tgz](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/unzip_tgz_mac.png?raw=true)  
  ![SENNA tgz](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/unzip_tgz_windows.png?raw=true)  

  **WARNING!!!**  

  SENNA downloads an archived tgz file. Make sure that when you unarchive the file, you do not end up creating the same folder inside a folder. If your unarchived SENNA folder looks like this, for instance, you will have a problem running the SENNA algorithms. The NLP Suite does check such incorrect installation, warning the user, but... you must as well make sure you have installed these archives correctly.  

  **Incorrect installation** of the SENNA archive (item circled in the picture)  
  ![SENNA incorrect folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/SENNA_incorrect_folder.png?raw=true)  

  **Correct installation** of the SENNA archive.  
  ![SENNA correct folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/SENNA_correct_folder.png?raw=true)  

---

### WordNet

  **WordNet** Lexical database [Download here](https://wordnet.princeton.edu/download/current-version)  

  WordNet provides separate download archives for Windows and Mac. When the WordNet webpage opens, scroll down and click on Download: WordNet-2.1.exe if you have a Windows machine (item circled in the picture)  
  ![WordNet_Windows](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/WordNet_Windows.png?raw=true)  
  click on Download: WordNet-2.1.exe if you have a Windows machine (item circled in the picture)  

  **If nothing happens when you try to download from the WordNet page, the web browser (e.g., Chrome) will have blocked the download. Copy this link into a browser new tab to download** http://wordnetcode.princeton.edu/2.1/WordNet-2.1.exe  

  Scroll further down and click on Download tar-gzipped: WordNet-3.0.tar.gz if you have a Mac machine (item circled in the picture)  
  ![WordNet_Mac](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/WordNet_Mac.png?raw=true)  

  **If nothing happens when you try to download from the WordNet page, the web browser (e.g., Chrome) will have blocked the download. Copy this link into a browser new tab to download** http://wordnetcode.princeton.edu/3.0/WordNet-3.0.tar.gz  

  The downloaded file is an executable file, of type exe. Just click on it to install WordNet.  

---

### MALLET

  **Mallet** LDA topic modeling [Download here](http://mallet.cs.umass.edu/download.php)  

  When the Mallet webpage opens, scroll down and click on either the tar.gz or zip archives (items circled in the picture, last line in the picture)  
  ![Mallet](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/Mallet.png?raw=true)  
  The Mallet download page gives the following advise for Windows users:  
  ![Mallet](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/Mallet_HOME.png?raw=true)  
  You can safely ignore the instruction, if you wish. The NLP Suite Mallet implementation will automatically set the HOME environment variable programmatically, albeit temporarily for the Mallet run.

  **WARNING!!!**  

The Mallet code will break if there blanks (i.e., spaces) in its path. Thus, in a Windows machine, installing Mallet under **C:\Program Files (x86)\Mallet** will result in errors since the path contains a blank. In a **Windows machine**, the safest approach would be to install Mallet directly under C: **C:\Mallet**. On a **Mac** you can install it in `/opt`.

---

### GEPHI

  **Gephi** Network visualization [Download here](https://gephi.org/users/download/)  

  When the Gephi webpage opens, click on the main green button Download Gephi for Windows, if you have a Windows machine, otherwise scroll further down to Download Gephi for Mac OS, if you have a Mac machine (item circled in the picture)  
  ![Gephi](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/Gephi.png?raw=true)  
  The downloaded file is an executable file, of type exe. Just click on it to install Gephi.  

---

### Google Earth Pro

  Geographic Information System (GIS) maps [Download here](https://www.google.com/earth/download/gep/agree.html?hl=en-GB)  

  When the Google Earth Pro webpage opens, scroll down then click on the blue button Agree and Download (item circled in the picture)  
  ![Google Earth Pro](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/Google_Earth_Pro.png?raw=true)
  The downloaded file is an executable file, of type exe. Just click on it to install Google Earth Pro.  

---

### Microsoft C++  

  Some Python packages in he NLP Suite (e.g., SENNA or **wordcloud**) require the **freeware** computer language C++ installed on your machine. A compiler for C++ is already built into Mac. But not all Windows machines will have C++ installed. If you do not have C++ already installed, the installation of the wordcloud package will fail, with errors. C++ is installed via the **freeware Visual Studio**.  

  Visual Studio [Download here](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2019). You need to download **Build Tools for Visual Studio 2019** (Community edition) as shown in the image below. 
  
  ![Visual Studio](https://i.imgur.com/pb5J0rv.png)  

  The downloaded file is an executable file that opens an installer.
