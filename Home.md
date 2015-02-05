How useful this library is to you will depend on how you like writing your Transact-Sql. I'm a fast typist so it's much better for me to have my coding tools in the SSMS text interface. I don't want to change windows or take my hand off the keyboard to click the mouse. 

I prefer utilities that are "fit and forget", in the sense that they don't require maintenance. These procedures live in the database, so you don't have to set them up for individual users. I put them in a schema called "Dev" so that they don't distract attention from application code.

I've been working with this library for probably ten to twelve years and don't change it much these days as it does what I want. Here are a few of the items I use most frequently (incidentally, the parameters of these procedures are often defined as "sysname". The practical benefit is that most of the time you don't then have to wrap your value in single quotes):

* c	(in repository)	: prints column-separated list of columns in a table for use in sql
* ct	(in repository)	: as above with column definition, use to define new table based on an existing one
* udtc			: prints column-separated list of columns for a User-Defined Type (a table type, naturally)
* udtct			: as above but with column definition
* pk		    	: list columns in the primary key of a table
* pkt			: as above with column definition and fully-qualified name of constraint
* spcea		       	: prints an EXEC statement for a stored procedure with an explicit parameter list and no values specified
* spp			: prints stored procedure parameters
* sppt			: as above with data types

...and so on. It would be bad manners I think to push all of these into the repository without tidying them up, which will take me a little while, so I'm going add them bit-by-bit, 
depending on the time available and the level of interest.



