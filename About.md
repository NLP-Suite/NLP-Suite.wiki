- [Mission Statement & Target Audience](#Mission-Statement--Target-Audience)  
- [NLP Suite Architecture](#NLP-Suite-Architecture)  
  [_main files](#_main-files)  
  [_util files](#_util-files)  
  [Filename suffixes and prefixes](#Filename-suffixes-and-prefixes)  
[The look of the NLP Suite](#The-look-of-the-NLP-Suite)

## Mission Statement & Target Audience

In an age of BIG DATA, the purpose of the NLP Suite is rather to provide humanists and social scientists a wide range of **computational tools for the analysis and visualization of smaller datasets,** the more typical datasets humanists and social scientists use (e.g., the works of one Nobel Prize winner, a handful of in-depth interviews, a few thousand newspaper articles).

Furthermore, the NLP Suite is designed for non-specialists, for scholars with **no knowledge or little knowledge of Natural Language Processing.**

The NLP Suite was developed by **Roberto Franzosi** at **Emory University** with the help of many current and past **Emory undergraduate students**. Visit [**The Team**](https://github.com/NLP-Suite/NLP-Suite/wiki/The-Team) page for more information.

## NLP Suite Architecture

**The NLP Suite is expanding in functions and help files on a weekly basis.** The current release consists of:

  1. Nearly 150 Python3 files with several hundred functions, 
  2. 6 Java files (we are slowly converting Java files to Python), 
  3. Nearly 130 TIPS (help) files.

The TIPS complement, with far more extensive explanations, the online HELP, ReadMe, and reminder messages available for each script.

The Python scripts in the NLP Suite have filenames that clearly identify the Suite architecture.
Filename suffixes designate three different types of files: main, and util.

## *_main* files

_main files are the only ones that you can run in command line independently of others. Each _main file includes the tkinter Graphical User Interface (GUI) that make complex tasks available to non-specialists at the click of a button. Each GUI comes with a set of ?HELP buttons that provide minimal help for a specific line in the GUI, a ReadMe button for overall help on the tools available for the GUI, a set of pdf TIPS files for detailed help, and reminders for the novice. Over 100 (and growing) TIPS files accompany the NLP suite.

## *_util* files

The _util files do all the computational heavy lifting behind each _main script.

## *Filename* suffixes and prefixes
 
Filename prefixes cluster together scripts used for the same purpose. Thus, annotator identifies all files dealing with html annotation, via DBpedia, YAGO, or dictionary files.

ALL SCRIPTS SUFFIXED BY `main` CAN BE RUN INDIPENDENTLY OF THE `NLP_menu_main.py`. Thus, on command line you can type, for instance, `python3 annotator_main.py` and it will spawn the annotator GUI independently of `NLP_menu_main.py`.

## The look of the NLP Suite

## Welcome to the NLP Suite Window

When you fire up the `NLP_welcome_main.py` script you will see the following window with the rolling banner Go from texts to visuals at the simple click of a button! and rotating images of what the NLP Suite produces in output.

![NLP Suite Welcome Page](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/images/lib/nlp-welcome.png)

## NLP Suite Menu Window

Upon entering the Suite, the menu window visualizes the range of options available to the user and for different tasks. The linguistic analysis tools are divided into 

1. Tools that can only work for large corpora (e.g., topic modeling, Word2Vec, Ngram and Co-Occurrence Viewer, data reduction algorithms to compute and visualize the “shape of stories”) 

2. Tools that can deal indifferently with large sets of text files or a single file (e.g., the Stanford CoreNLP parser and annotators, knowledge-base annotators such as DBpedia or YAGO, WordNet, word clouds, sentence complexity and text readability, nominalization, Subject_Verb_Object extractor).

The NLP Suite heavily relies on [Stanford CoreNLP](https://stanfordnlp.github.io/CoreNLP/), an open source, freeware natural language processing package (originally in Java and more recently also in Python, [Stanza](https://stanfordnlp.github.io/stanza/). CoreNLP provides the basic parser and a variety of annotators for gender, quote, Name Entity Recognition, NER normalized date, sentiment analysis, coreference).

More generally, the Suite relies on a wide variety of Python 3 packages stitched together to provide a hassle-free experience for non-experts.

Several GUIs provide seamless pipelines, going from to text to geographic maps, from text to SVOs mapped in network graphs and maps, from text to narrative elements and their visualization.

3. Tools that work at the sentence level.

 ![NLP Suite Tools](https://github.com/NLP-Suite/NLP-Suite/blob/current-stable/lib/images/nlp-tools.png)
