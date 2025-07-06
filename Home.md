<span style="font-family: 'Segoe UI', sans-serif; font-size: 16px; color: #333;">
  SQL (Structured Query Language) is a standard language for accessing and manipulating databases.
</span>


SQL - Structured Query Language

Free SQL:
| PLATFORM | LINK |
|-----|-----|
Web Browser | https://sqliteonline.com/
Web Browser | https://www.db-fiddle.com/
Cloud | https://supabase.com/
OS | https://sqlitebrowser.org/

## INTRO ##

DB (Database) is a tool to electronically organize & manage info (like images, videos, files, etc.), enable efficient storage, retrieval & manipulation of data for different purposes. 
DBMS (Database Management System) is a software app that provides users with the tools to create, manage & access data stored in a DB. Example... MySQL, Oracle, etc.
DBS (Database System) is a broader term that refers to the entire system involved in storing & managing data. It includes the DBMS software, the actual DB & the hardware (like servers, storage, etc.) where the data resides.

Simply speaking... DBMS is like a car's engine & DBS is the entire car having that engine, wheels, etc.

## SQL ##

* SQL lets you access, store & manipulate a DB.
* Though standardized in ANSI (1986) & ISO (1987), there are different versions.
* Most actions are done on a DB using SQL statements with easy-to-understand keywords.
* These keywords are NOT case sensitive; example... select & SELECT is the same.
* SQL can:
> * Execute queries against a DB.
> * Retrieve data from a DB.
> * Insert/update/delete records from a DB.
> * Create new DB.
> * Create new tables, stored procedures & views in a DB.
> * Set permissions on tables/procedures/views.

## RDBMS ##

Stands for Relational Database Management System.
It is the basis for SQL & all DBMS like MySQL, SQL Server, Microsoft Access, Oracle, etc.
Data is stored in DB objects called tables. A table is a collection of related data entries & it consists of rows/records (horizontal) & columns (vertical). Every table is broken up into smaller entities called fields (columnized data).
Some DBS require a semicolon (;) at the end of each SQL statement to separate it in the DBS that allows for more than one SQL statement to be executed in the same call to the server.
SQL requires single (' ') quotes around text values; [many DBS also allow double quotes (" "). But numeric fields must be without quotes.