_Looking for the [technical documentation](https://github.com/r0ller/alice/wiki/Technical-documentation--...under-construction-due-to-shift-from-C-to-C++)?_

***
###What is this project about?

In a nutshell, it is about natural language processing. Alice stands for 'A Language Interpreter as semantiC Experiment'. As it's stated in the [abstract of Yacc](http://dinosaur.compilertools.net/yacc/index.html): "Computer program input generally has some structure; in fact, every computer program that does input can be thought of as defining an input language which it accepts. An input language may be as complex as a programming language, or as simple as a sequence of numbers."

Instead of learning such program specific input languages I'm trying to build a reusable library which acts as a human interface -simply called 'hi'- to translate natural languages to a language that can be understood by computers. The translation is currently done only from English to UNIX shell script and the supported syntax is also limited to imperatives while the underlying dictionary contains only a handful of words.

NOTE: Since the first commit the framework has changed a lot and the current version is not capable of translating the commands into shell scripts but simply validates their feasibility according to the model set up in customizing. However, the feature will be back as soon as possible.

***
###Project history

The initial version of the interpreter was the thesis for my degree done in programming and it is still under development.

In the autumn of 2014, managed to screw up the whole repository and had to restore it from the available versions so the changes between the initial commits are not that gradual any more.

***
###Disclaimer

This software is provided "as is" and without any warranty. Use it at your own risk under the license of GPL v3.

***
###How does it work?

The interpreter itself is relying on the following components: a lexical analyzer, a syntactic parser (call it parser), a morphological analyser, a semantic parser (call it interpreter) and a database connector. The lexical analyzer used to be built with [Lex](http://dinosaur.compilertools.net/lex/index.html) but later got replaced with a hi specific function, the morphological analyser is built with [foma](http://code.google.com/p/foma/), the syntactic parser is built with [Yacc](http://dinosaur.compilertools.net/yacc/index.html) while the database connector is based on [SQLite3](http://sqlite.org/).

The lexical analyzer scans the input and validates the words in that with the stems returned by foma, which are checked against the lexicon i.e. the dictionary in the database. The parser validates the input against syntactic rules while the interpreter checks the semantics and translates the command.

The library itself contains only one function to which one needs to pass the command and it returns the UNIX shell script equivalent of it. To execute the shell script I created a main program which can take the commands from CLI, passes it to the mentioned library function and executes the returned shell script in a child process. This way it really feels like talking to a machine. One simply invokes the executable by typing 'hi' and after hitting enter the command can be formulated in English.

***
###Development platform

The interpreter is developed and tested on [Minix3](http://www.minix3.org) -usually using the latest stable release. The development language has changed in the meantime from C to C++. However, the C heritage can still be seen here and there. The UNIX shell scripts are aimed to be POSIX compliant but it may not always be the case -which is then considered as bug.

NOTE: The current version is still developed on minix3.2.1 as there are some hickups on 3.3.0 which need to be figured out soon.

***
###How to build

Unfortunately, I didn't have time to create configure and make files so the whole project is a bit handicapped from this aspect. Nevertheless, there are only two steps to get it up and running if Yacc, SQLite3 and g++ (or any other C++ compiler) are available on the target system:

* Execute the createlib script in the project directory.
* Execute the buildhi script as well.

***
###How to use

Once the executable is built, you just need to invoke it and it will be waiting for your command. The accepted input is limited to only one command at a time. Punctuation is not checked so hitting enter indicates the end of the sentence and triggers execution. The dictionary currently contains the following words:

Verbs:  

* list  
* copy  
* remove  
* delete  
* change  
* move  
* make  

Nouns:  

* file  
* files  
* directory  
* directories  

Adjectives:  

* executable  
* non-executable  

Pronouns:  

* all  

Prepositions:  

* to  
* from  
* in  

The supported syntax in which the commands need to be formulated is the syntax of English imperatives which is implemented as follows:

`S---->NP VP`  
`VP--->Vt`  
`VP--->Vdt`  
`VP--->Vdt PP`  
`Vt--->V NP`  
`Vdt-->Vt PP`  
`PP--->Prep NP`  
`NP--->CNP`  
`NP--->QPro CNP`  
`NP--->Pro`  
`CNP-->A CNP`  
`CNP-->N`  
`V---->t`  
`QPro->t`  
`N---->t`  
`N---->t Con`  
`N---->Con`  
`A---->t`  
`Prep->t`  
`Pro-->e`  
`Con-->t`

Symbols:

S - Start symbol  
NP - Noun Phrase  
VP - Verb Phrase  
Vt - Verb (transitive)  
Vdt - Verb (ditransitive)  
PP - Prepositional Phrase  
Prep - Preposition  
CNP - Common Noun Phrase  
QPro - Quantified Pronoun  
Pro - Pronoun  
Con - Constant  
V - Verb  
A - Adjective  
N - Noun  
t - terminal symbol  
e - empty word

***
###Near term goals

* Introducing adverbs and supporting more syntactic categories*
* Enhancing the lexicon*
* Handling compound sentences
* Supporting noun specific adjective interpretation (getting rid of classification problems posed by the semantic tree)*
* Reengineering Yacc source to avoid recompiling if only dictionary changes but syntactic rules aren't changed*
* Resolving conflicting adjectives*

###Long term goals

* Handling questions
* Introducing interaction (Did you mean ...?)
* Context handling (e.g. Copy all non-executable files to directory abc. Copy _those_ files to def as well.)
* Machine learning
* Support any language as source of translation (just by technically providing the possibility in DB) and adopt the principles of Universal Grammar*

*=Under development