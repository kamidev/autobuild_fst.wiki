_Note! The current release of FST does not have detailed documentation for production use._

##Demo use and working with the demo database##

The file path to the demo database is: "fst/fst_web/database/fst_demo.db". 
The demo database manager is Sqlite and the complete database is stored as one file. 
The database does NOT store documents, only links to documents on disk.

For demo installations, documents are saved in the folder "fst/fst_web/uploads". 
There are several subfolders for different kinds of legal documents. 

A fresh copy of demo data can be found in the folder "fst_web/fs_doc/fixtures". 
This is the state of the demo database that comes with the current release.
The demo database comes with two users: admin and editor. 
It has a handfull of documents, some of which have been published.

Use the deploy script "fst/deploy/reset_testdb.sh" to reset the database to this state 