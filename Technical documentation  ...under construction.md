This page contains the technical documentation about how to set up/customize a model in the framework. The previous content about the real technical details of classes are gone forever. Anyone who could understand that, can anyway check the code:)

NOTE: This page is under cosntruction.

### Customizing tables:
GCAT(/*Eventually, table for terminal symbols, i.e. to which yacc tokens can be assigned*/  
gcat varchar(12), /*references SYMBOLS(symbol),*/  
feature varchar(12), /*references SYMBOLS(symbol),*/  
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
