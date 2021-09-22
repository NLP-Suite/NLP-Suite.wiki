# NLP Suite  ![GitHub release (latest by date)](https://img.shields.io/github/v/release/NLP-Suite/NLP-Suite?color=Green&label=Latest%20Version)  

The current release version of the NLP Suite is displayed on every single GUI on the top, left-hand corner of the GUI. The release version should always be reported when raising a GitHub Issue.  

![NLP Suite Folder](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/GitHub/release_number.png?raw=true)  

---

| Release Version  | Date | Changes | 
| ---------------- | ---- | ------- |
| 1.6.5 | 9/22/2021 | 1. Added further checks on Java and Stanford CoreNLP; 2. Added reminders to SVO and Stanford CoreNLP GUIs; 3. Changed file type of SQL queries saved and imported in DB_SQL_main from .txt to .sql |
| 1.6.4 | 9/21/2021 | 1. Changed the CoreNLP annotator for OpenIE output; 2. Changed the release version check function. |
| 1.6.3 | 9/20/2021 | Added a check and reminder for Java JDK 8 when running Stanford CoreNLP annotators. |
| 1.6.2 | 9/19/2021 | Completely rewritten the Python wordclouds GUI with many user options. |
| 1.6.1 | 9/16/2021 | Improved the release version user message. | 
| 1.6.0 | 9/15/2021 | 1. Added files under lib/OpenIE for SVO extraction; 2. Added the release_version.txt file under lib and the relative code in GUI_util to read the version_number in order to allow GitHub to check the version_number the user is using and compare it against the version on GitHub; 3. completed the redesign of reminders_util to take the messages of all reminders from reminders_util and to allow automatic rewriting of reminders messages that differ from the ones listed in reminders_util. 4. Added a version number check that gives a warning when the software version is not the latest.  5. Fixed a few issues in STEP2 installation. 6. The shortcut is now NLP instead of nlp (Mac users will have to run remove/add shortcut again). |
| 1.5.9 | 9/12/2021 | 1. Added GitHub image files 2. added error trapping for Gensim 4.0 version for Mallet and added a reminder. |
| 1.5.8 | 9/10/2021 | Fixed a permission error bug in setup executables.|
| 1.5.7 | 9/9/2021 | Added a check for Anaconda3 in STEP2 of installation for Mac to avoid an installation error when Anaconda3 is already installed.|
| 1.5.6 | 9/9/2021 | 1. Added TIPS files to several scripts 2. changed location and names of image files displayed in GitHub 3. added reminder in wordcloud 4. improved the installation files.|
| 1.5.5 | 9/6/2021 | 1. New TIPS files added 2. improved the pip install warning 3. changed file names in Mac setup folder to uniform with Windows file names.|
| 1.5.4 | 9/3/2021 | Improved the NLP_menu_main, displaying a checkbox to visualize whether all I/O options and external software have been setup.| 
| 1.5.3 | 9/2/2021 | 1. Further improved the handling of I/O configurations and related user messages. 2. Improved ?HELP commands for the DB_SQL_main GUI.|
|1.5.2 | 9/1/2021 | Further improved the handling of I/O configurations and related user messages.|
|1.5.1 | 8/30/2021 | 1. Improved the user interface of I/O configuration options for first-time users; added new reminders for all GUIs and for IO_setup_util. 2.  Fixed a bug in saving the Stanford CoreNLP coreferenced files.|
|1.5.0  | 8/7/2021     | **BETWEEN RELEASE 1.3.9 AND THE CURRENT 1.5.0 THERE HAVE BEEN VARIOUS RELEASES TO IMPROVE A NUMBER OF MINOR ISSUES. WE HAVE NOT KEPT TRACK OF EACH CHANGE. SORRY! THE CURRENT 1.5.0 RELEASE INCLUDES THE FOLLOWING CHANGES.** 1. New approach to I/O setup, in NLP_menu_main and all GUIs 2. Completed the work for the generalized CoreNLP annotator 3. Added several new TIPS and edited others 4. Improved a large number of different scripts 5. Added new approach to reminders to allow the same reminder to be used for multiple GUIs 7. Added new reminders 8. Fixed bug in shape of stories due to wrong filename 9. Added auto install/update/read scripts for Mac and Windows 10. Updated Readme file 11. Updated Wiki 12. Improved the OpenIE SVO extractor to take into account more complex clausal structures 13. Extended to SENNA the OpenIE approach to SVO extraction 14. Improved the CoreNLP pronominal coreference resolution 15. Improved the manual edit of CoreNLP pronominal coreference resolution results| 
|1.3.9  | 5/8/2021     | 1. Trap Excel bug when when the number of rows in input file exceeds the maximum number allowed by Excel 2. Trap pandas bug in sentence complexity 3. Improved the WordNet GUI 4. Improved the code behind SVO 5. Improved the code behind Shape of Stories | 
| 1.3.8 | 4/20/2021 | 1. Fixed nominalization Excel chart bug 2. Fixed sentence complexity Excel chart bug 3. Fixed text readability Excel chart bug 4. Fixed Record ID CoreNLP generalized annotator bug (leading to errors in the CoNLL table analyzer) 5. Fixed an SVO SENNA bug 6. Improved the code of SVO script 7. Improved Shape of Stories user interactions |
