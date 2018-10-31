This page contains the technical documentation about how to set up/customize a model in the framework. It may be obvious but I'd still mention, that the examples are taken from file handling use cases as that's the default model delivered with the framework. The previous content about the real technical details of classes are gone forever. Anyone who could understand that, can anyway check the code:)

NOTE: This page is under construction. Lots of explanation and examples need to be added to make it clear how the framework can be used for modeling.

### The concept:

To put it fairly simple, using the techniques of formal semantics I'm trying to treat verbs as functions (command like 'ls'), adverbs as modifiers of verbs (options to the command like 'ls -l'), nouns as arguments on which the function operates (e.g. file A) and adjectives as modifiers of the noun (e.g. executable). This is somewhat similar to what dependency grammars/semantics do. The difference here is that I describe the grammar by means of a mixture of categorial grammar and [distributed morphology](http://www.ling.upenn.edu/~rnoyer/dm) and map each syntactic rule (if applicable) to a semantic rule. Based on the semantic rule, the so called main (or head) functors and their dependent functors (arguments) are looked up in the parse tree. Each word has a functor which is almost treated like a function. Therefore, technically speaking they have their own signatures which I call in the framework dependencies. Each functor has zero or more dependencies, which are stored in the table depolex -even zero dependencies must be explicitly entered for a functor. The dependencies of a functor consists of other functors so that they're typed. This means that a functor expects as input parameters zero or more functors and its output is typed by the functor name itself. For example, here are two functors where one depends on the other:

list(file);  
file(constant);  
constant(null);  

A more complex example is:

list(file);  
list(directory);  
file(in[optional] or constant[optional]);  
directory(in[optional] or constant[optional]);  
in(directory[optional] or constant[optional]);  
constant(null);  

### Lexical analysis:

Previously Lex was used directly but got replaced by a function that interacts with the foma library that carries out both the lexical analysis and the morphological one. In order to set up your own lexical rules, you need to edit the english.foma file. To be able to interpret the following example used in this project, please, refer to the original [documentation](http://code.google.com/p/foma/wiki/MorphologicalAnalysisTutorial) how lexical rules can be set up with foma:

`# Vowels`  
`define V [ a | e | i | o | u ];`  

`# Consonant doubling: 1-letter consonant doubled before -ing/-ed (beg/begging)`  
`#define ConsonantDoubling g -> g g || _ "^" [i n g | e d ];`  

`# E deletion: silent e dropped before -ing and -ed (make/making)`  
`#define EDeletion e -> 0 || _ "^" [ i n g | e d ] ;`  

`# E insertion e added after -s, -z, -x, -ch, -sh before s (watch/watches)`  
`define EInsertion [..] -> e || s | z | x | c h | s h _ "^" s ;`  

`# Y replacement: -y changes to -ie before -s, -i before -ed (try/tries) `  
`define YReplacement y -> i e || _ "^" s ; `  
`#define YReplacement y -> i e || _ "^" s    ,, `  
`#                    y -> i   || _ "^" e d  ;`  

`# K insertion: verbs ending with vowel + -c add -k (panic/panicked)`  
`#define KInsertion [..] -> k || V c _ "^" [e d | i n g];`  

`# Cleanup: remove morpheme boundaries`  
`define Cleanup "^" -> 0;`  

`read lexc english.lexc`  
`define Lexicon`  

`define Grammar Lexicon           .o. `  
`#               ConsonantDoubling .o. `  
`#               EDeletion         .o. `  
               `EInsertion        .o. `  
               `YReplacement      .o. `  
`#               KInsertion        .o. `  
               `Cleanup;`  

`define Grammarup Lexicon           .o. `  
`#               ToUpcase          .o. `  
`#               ConsonantDoubling .o. `  
`#               EDeletion         .o. `  
               `EInsertion        .o. `  
               `YReplacement      .o. `  
`#               KInsertion        .o. `  
               `Cleanup;`  

`regex Grammar | Grammarup;`  


### Morphology:

Morphological analysis is carried out by the foma library. To set up your own morphological rules, you need to edit the english.lexc file. For the time being, I just refer to its [documentation](http://code.google.com/p/foma/wiki/MorphologicalAnalysisTutorial) to be able to interpret the example below used in this project. There's only one thing to keep in mind when setting up morphological rules for this framework: you need to tag the stems (but not the morphemes or grammatical category any more) if you want to have morphosyntactic rules in the yacc source. Currently, the stem tag is hardcoded which looks as like: [stem]. All other tags are gone now which comes with the price that the set of grammatical categories and that of other linguistic features must be disjunct.

`Multichar_Symbols [stem] +N[gcat] +V[gcat] +Sg[lfea] +Pl[lfea] +PREP[gcat] +ADV[gcat] +A[gcat]`

`LEXICON Root`

`Noun ;`
`Verb ;`
`Preposition ;`
`Adverb ;`
`Adjective ;`

`LEXICON Noun`

`file Ninf;`
`directory Ninf;`

`LEXICON Verb`

`change Vinf;`
`copy   Vinf;`
`delete Vinf;`
`list   Vinf;`
`make   Vinf;`
`move   Vinf;`
`remove Vinf;`
`shut   Vinf;`

`LEXICON Ninf`

`[stem]+N[gcat]+Sg[lfea]:0   #;`
`[stem]+N[gcat]+Pl[lfea]:^s  #;`

`LEXICON Vinf`

`[stem]+V[gcat]:0 #;`

`LEXICON Preposition`

`to   Pinf;`
`in   Pinf;`
`from Pinf;`

`LEXICON Pinf`

`[stem]+PREP[gcat]:0 #;`

`LEXICON Adverb`

`down Advinf;`

`LEXICON Advinf`

`[stem]+ADV[gcat]:0 #;`

`LEXICON Adjective`

`executable Adjinf;`

`LEXICON Adjinf`

`[stem]+A[gcat]:0 #;`

### Syntactic rules:

Syntactic rules can be set up in the bison source of which some has been presented on the main wiki page. The best way is to generate the bison source from your db file containing the grammar as described in the main wiki page at the modelling section. However, if you are about to code your grammar manually, it's still possible but don't forget to copy the sections from the C_declarations.cpp, bison_declarations.cpp and C_code.cpp files in the gensrc subdirectory. You can use a generated bison source as an example to see how the final bison source should look like. If you need help on Yacc to understand/write your own rules, please refer to a good Yacc [documentation](http://dinosaur.compilertools.net/yacc/index.html). An important thing is that not only pure syntactic but morphosyntactic rules can be added as well if the morphological rules are set up in a tagged way. The tokens for the terminal symbols need to be entered in the gcat table which is used as reference for the words entered in the lexicon table where the lexemes are assigned to them. To make the framework react on a syntactic rule, two different methods of the interpreter class can be called: set_node_info() or combine_nodes(). These can actually be almost copy pasted in each case. For example:

`ENG_N	:	ENG_N_Sg`  
`{`  

				`const node_info& ENG_N_Sg=sparser->get_node_info($1);`  
				`$$=sparser->set_node_info("ENG_N",ENG_N_Sg);`  
				`std::cout<<"ENG_N->ENG_N_Sg"<<std::endl;`  
`};`  

Set_node_info() needs to be called whenever a symbol is transformed. This creates a new node in the semantic parser tree which is necessary to be able to carry such information like the dependencies of the word or the dependency validation matrix.

`ENG_Vbar1	:	ENG_V ENG_NP`  
`{`  

				`const node_info& ENG_V=sparser->get_node_info($1);`  
				`const node_info& ENG_NP=sparser->get_node_info($2);`  
				`$$=sparser->combine_nodes("ENG_VBAR1",ENG_V,ENG_NP);`  
				`std::cout<<"ENG_Vbar1->ENG_V ENG_NP"<<std::endl;`  
`};`  

Combine_nodes() needs to be called always, when two nodes are combined i.e. when a phrase needs to be validated semantically. The framework only handles binary branching rules so the syntactic rules must be set up in such a way. Whenever combine_nodes() is called, the semantic checks are carried out based on the semantic rules in the rule_to_rule_map table which are assigned to the triggering syntactic rule. Based on the semantic rules, the framework looks up if the dependent node can be found among the dependencies of the main node. All such possibilities are then registered in a so called dependency validation matrix of the main node. If none is found, the phrase is considered invalid and the interpretation stops.

### Semantic rules:

Semantic rules are stored in the rule_to_rule_map table where each syntactic rule that combines two nodes must be entered for which you want a semantic check to be carried out. In case of such combinations, one of the nodes are considered the main node and the other one the dependent node. E.g. when combining a verb and a noun, the noun is the dependency of the verb as the functor of the verb operates on the noun as its argument. At least, usually that makes sense to set up the dependencies in a way in the depolex table that e.g. 'file' is an argument of 'list'.

### Customizing tables:
GCAT(/*Eventually, table for terminal symbols, i.e. to which yacc tokens can be assigned*/  
gcat varchar(12),  
feature varchar(12),  
lid varchar(3) references LANGUAGES(lid),  
token smallint,  
description varchar(128),  
);

DEPOLEX(  
lexeme varchar(47),  
d_key smallint, /*smallest value: 1*/  
d_counter smallint, /*smallest value: 1*/  
d_failover smallint, /*smallest value: 1; a failover dependency is only executed if the previous d_failover fails*/  
manner smallint,/*0-absent, 1-mandatory: exactly once; 2-optional: if exists, exactly once; 3-mandatory: at least once; 4-optional: if exists, at least once; 5-mandatory: more than once; 6-optional: if exists, more than once;*/  
semantic_dependency varchar(47), /*dependencies must be stored explicitly (which means if a word has no dependencies i.e. can stand on its own, must be stored with full key entry with NULL semantic_dependecy value), otherwise noone can tell if a functor (word) can stand on its own or only together with other words*/  
ref_d_key smallint,/*belongs to the field semantic_dependency in this table*/  
);

RULE_TO_RULE_MAP(  
parent_symbol varchar(12),  
head_root_symbol varchar(12),  
non_head_root_symbol varchar(12),  
step smallint, /*smallest value: 1*/  
substep smallint, /*smallest value: 1;a substep is only executed if the previous substep failed (i.e. symbols are not found)*/  
optional smallint, /*Refers to the complete step NOT the substep i.e. handled at step level. 0: false, otherwise: true*/  
main_node_symbol varchar(12),  
main_lookup_root varchar(1) references ROOT_TYPE(root_type),   
dependent_node_symbol varchar(12),  
dependency_lookup_root varchar(1) references ROOT_TYPE(root_type),  
lid varchar(3) references LANGUAGES(lid),  
);

LEXICON(  
word varchar(256),  
lid varchar(3) references LANGUAGES(lid),  
gcat varchar(12),  
lexeme varchar(47),  
);

FUNCTORS(  
functor varchar(47),  
d_key smallint,  
functor_id int,  
);