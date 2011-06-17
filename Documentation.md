This page contains the documentation of the current functions until I make doxygen work:)

General note: though the development language is C due to the constraint posed by Lex, the code mostly resembles C++ since I'm rather having an oo programming mindset. I don't really intend to reinvent the wheel it's just easier for me to think this way.

DB layer:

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
            sqlite3 *db;
        }private;
    };