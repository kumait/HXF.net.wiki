_In this tutorial we are going to use HXFUtil application to generate data access layer to SQL Server database_

### Downloading Files
HXFUtil 1.2 can be downloaded [here](https://github.com/kumait/HXF.net/blob/master/Releases/HXFUtil_1.2.zip).

### Creating Test Database

Create a new SQL Server database and name it something like "HXF_TEST", create a new table in the database using the SQL below.

```sql
CREATE TABLE STUDENT (
	[ID] INT PRIMARY KEY IDENTITY(1,1),
	[INTERNAL_ID] INT NOT NULL UNIQUE,
	[NAME] NVARCHAR(60) NOT NULL,
	[BIRTH_DATE] DATETIME2 NOT NULL,
	[COLLEGE] INT NOT NULL,
	[EMAIL] NVARCHAR(60) NOT NULL UNIQUE,
	[TOTAL_RATE] FLOAT NOT NULL, 
	[NOTES] NVARCHAR(MAX) NULL
)
```

HXF (more accurately HXF-P) is not an [ORM](https://en.wikipedia.org/wiki/Object-relational_mapping) tool and it is not trying to be one, the idea is to interact with the RDBMS through stored procedures only. The HXF-P generator will map each stored procedure to a C# method, and each table in the database will be represented as a simple class that serves as a data container only. Furthormore, it is possible to generate common (CRUD) procedures in the database automatically which in return will be mapped as C# methods.

### Generating Common (CRUD) Stored Procedures
To generate the database [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) stored procedures (and data access layer later) we are going to use "HXFUtil" which is a GUI tool that allows the developer to manage the generation and update of the generated source code. The image below shows the main interface of HXFUtil.

<main interface image>

Start HXFUtil, in the Data Access group set the connection string for your database, you can do that manually or by openning the connection dialog. Next, select the location where you want the generated source code to be saved. Save your configuration by clicking the save icon in the main toolbar.

To generate CRUD stored procedures in your database go to "Operations" menu and then click on "Update Database". HXF-P will analyze your database tables and generate some stored procedures according to them. After the operation is done, goto your database and have a look at the generated stored procedures.

As you may notice, the CRUD generator generates a set of stored procedures that would cover most of the normal operations you do on a table. However, you are not obligated to use any of these generated procedures, you can even skip the step of generating CRUD procedures totally. You can change, delete and add stored procedures the way you like, the important thing to know is that all the procedures in your database whether auto-generated or written manually by you will be mapped to C# methods when you generate the data access layer source code in the next step. The image below shows the generated stored procedures.


### Generating Data Access Layer Source Code


### Testing The application