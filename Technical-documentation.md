This page contains the technical documentation until I make doxygen work:)

General note: though the development language is C due to the constraint posed by Lex, the code mostly resembles C++ since I'm rather having an oo programming mindset. I don't really intend to reinvent the wheel it's just easier for me to think this way. Therefore, I'm using structs and function pointers heavily to mimick classes so that I can rewrite the code later in C++.

## DB layer:

Data types:

    struct cl_db;
    typedef struct cl_db db;
    struct cl_db{
        struct public_db{
            int (*open)(db *, const char *);
            int (*close)(db *);
            const char *(*get_errmsg)(db *);
            int (*exec_sql)(db *, const char *, char **);
            char **query_result_fields;
            char **query_result_values;
            unsigned int result_size;
        }public;
        struct private_db{
            int (*store_row_data)(void *, int, char **, char **);
            void (*destroy_result)(db *);
            sqlite3 *db;# 
        }private;
    };

The declaration above creates the type db for the class cl_db.

Data structures:

    typedef struct{
        unsigned int rowid;
        char word[255];
        char gcat[12];
        char lexeme[32];
    }lexicon;

The type _lexicon_ reflects the structure of the DB table LEXICON including row id. Row id is used as token for words found in the lexicon.

There are two functions to create and delete instances of the class:

    db *new_db(void);

Takes care of allocating memory for the instance, setting function pointers and initializing attributes.

    void destroy_db(db **);

Deallocates memory for the instance pointed by the incoming double pointer. Double pointer is used to be able to set the actual parameter to NULL, so that by checking the pointed incoming variable one can decide whether the instance still exists or not.

Public attributes:

    char **query_result_fields;

Array containing the column names of the result set returned by the SQL query.

    char **query_result_values;

Array containing the values in the columns of the result set returned by the SQL query.

    unsigned int result_size;

The result of the multiplication of the lines and columns in the result set returned by the SQL query.
