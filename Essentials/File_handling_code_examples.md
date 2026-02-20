# File Handling Code Examples

Remark:

For a good design when creating the individual, programmer-defined database, follow these steps:

One. Rows of cells with only data in them should be organized in a consistent manner so that results for each potential field in the database lines up under each other in the table.

Two. The rows of data should have a heading row at the top. This saves a lot of time when compared to naming each column later used in the database table individually. Follow good naming conventions and avoid spaces or special characters in the field name.

Three. A column with unique row identifiers (key field) should be built into the table.

### Example 1: Microsoft Excel File

Input: Excel file test.xls, table Table1

| FName | LName | PNumber |
| Beni | Andenmatten | 255 |
| Rene | Keller | 256 |
| Thomas | Benz | 257 |
| Joerg | Jenal | 413 |
| Linus | Jegher | 257 |

```csharp
method Main()
{
    variable rc(0), row (0);
    variable fname("FName"); // column header, first name
    variable lname("LName"); // column header, last name
    variable pnumber("PNumber"); // column header, phone number

    variable xlsDataSource("test.xls Table1$");
    variable xlsSQLSelect1("SELECT LName FROM [Table1$] WHERE LName LIKE 'J%'");
    variable xlsSQLSelect2("SELECT * FROM [Table1$]");
    file f;

    Trace("+Main");

    // add the LName-column to the record
    rc = f.AddField(lname, lname, hslString);
    Trace("AddField, rc = ", rc);

    // query all last names beginning with J
    rc = f.Open(xlsDataSource, hslAppend, xlsSQLSelect1);
    Trace("Open, rc = ", rc);

    // trace all last names beginning with J
    f.Seek(0, hslFirst);
    while (!f.Eof())
    {
        rc = f.ReadRecord();
        Trace("ReadRecord, rc = ", rc);
        Trace("lname = ", lname);
    }

    // add the FName-column to the record
    rc = f.AddField(fname, fname, hslString);
    Trace("AddField, rc = ", rc);

    // add the PNumber-column to the record
    rc = f.AddField(pnumber, pnumber, hslInteger);
    Trace("AddField, rc = ", rc);

    // requery all records
    rc = f.Open("", hslAppend, xlsSQLSelect2);
    Trace("Open, rc = ", rc);

    // trace all records
    f.Seek(0, hslFirst);
    while (!f.Eof())
    {
        rc = f.ReadRecord();
        Trace("ReadRecord, rc = ", rc);
        Trace("fname = ", fname);
        Trace("lname = ", lname);
        Trace("pnumber = ", pnumber);
    }

    // add a new record to the adress list
    fname = "Stephan";
    lname = "Gieriet";
    pnumber = 300;
    rc = f.WriteRecord();
    Trace("WriteRecord, rc = ", rc);

    // trace all records with phone number 257
    for (row = f.Seek(0, hslFirst, "PNumber = 257");
        row != 0;
        row = f.Seek(0, hslCurrent, "PNumber = 257"))
    {
        rc = f.ReadRecord();
        Trace("ReadRecord, rc = ", rc);
        Trace("fname = ", fname);
        Trace("lname = ", lname);
        Trace("pnumber = ", pnumber);
    }

    // close the file data source
    rc = f.Close();
    Trace("Close, rc = ", rc);

    Trace("-Main");
}
```

Output: Excel file test.xls, table Table1

| FName | Lname | PNumber |
| Beni | Andenmatten | 255 |
| Rene | Keller | 256 |
| Thomas | Benz | 257 |
| Joerg | Jenal | 413 |
| Linus | Jegher | 257 |
| Stephan | Gieriet | 300 |

### Example 2: Text File

Input: Text file test.txt:

| "FName", | "LName", | "PNumber" |
| "Beni", | "Andematten", | 255 |
| "Rene", | "Keller", | 256 |
| "Thomas", | "Benz", | 257 |
| "Joerg", | "Jenal", | 257 |

```csharp
method Main()
{
    variable rc(0), row(0);
    variable fname("FName");.   // column header, first name
    variable lname("LName");    // column header, last name
    variable pnumber("PNumber"); // column header, phone number

    variable txtDataSource("test.txt");
    variable txtSQLSelect1("SELECT LName FROM [test#txt] WHERE LName LIKE 'J%'");
    variable txtSQLSelect2("SELECT * FROM [test#txt]");

    file f;

    Trace("+Main");

    // add the LName-column to the record
    rc = f.AddField(lname, lname, hslString);
    Trace("AddField, rc = ", rc);

    // query all last names beginning with J
    rc = f.Open(txtDataSource, hslAppend, txtSQLSelect1);
    Trace("Open, rc = ", rc);

    // trace all last names beginning with J
    f.Seek(0, hslFirst);
    while (!f.Eof())
    {
        rc = f.ReadRecord();
        Trace("ReadRecord, rc = ", rc);
        Trace("lname = ", lname);
    }

    // add the FName-column to the record
    rc = f.AddField(fname, fname, hslString);
    Trace("AddField, rc = ", rc);

    // add the PNumber-column to the record
    rc = f.AddField(pnumber, pnumber, hslInteger);
    Trace("AddField, rc = ", rc);

    // requery all records
    rc = f.Open("", hslAppend, txtSQLSelect2);
    Trace("Open, rc = ", rc);

    // trace all records
    f.Seek(0, hslFirst);
    while (!f.Eof())
    {
        rc = f.ReadRecord();
        Trace("ReadRecord, rc = ", rc);
        Trace("fname = ", fname);
        Trace("lname = ", lname);
        Trace("pnumber = ", pnumber);
    }

    // add a new record to the adress list
    fname = "Stephan";
    lname = "Gieriet";
    pnumber = 300;
    rc = f.WriteRecord();
    Trace("WriteRecord, rc = ", rc);

    // trace all records with phone number 257
    for ( row = f.Seek(0, hslFirst, "PNumber = 257");
        row != 0;
        row = f.Seek(0, hslCurrent, "PNumber = 257"))
    {
        rc = f.ReadRecord();
        Trace("ReadRecord, rc = ", rc);
        Trace("fname = ", fname);
        Trace("lname = ", lname);
        Trace("pnumber = ", pnumber);
    }

    // close the file data source
    rc = f.Close();
    Trace("Close, rc = ", rc);

    Trace("-Main");
}
```

Output: Text file test.txt

| "FName", | "LName", | "PNumber" |
| "Beni", | "Andematten", | 255 |
| "Rene", | "Keller", | 256 |
| "Thomas", | "Benz", | 257 |
| "Joerg", | "Jenal", | 257 |
| "Stephan", | "Gieriet", | 300 |

### Example 3: Microsoft Jet Database

Input: Microsoft Access data source Nordwind.mdb

Table: Employees

| Employee ID | Last Name | First Name | Title | Birth Date |
| 1 | Davolio | Nancy | Sales Representative | 08.12.48 |
| 2 | Fuller | Andrew | Vice President, Sales | 19.02.52 |
| 3 | Leverling | Janet | Sales Representative | 30.08.63 |
| 4 | Peacock | Margaret | Sales Representative | 19.09.37 |
| 5 | Buchanan | Steven | Sales Manager | 04.03.55 |
| 6 | Suyama | Michael | Sales Representative | 02.07.63 |
| 7 | King | Robert | Sales Representative | 29.05.60 |
| 8 | Callahan | Laura | Inside Sales Coordinator | 09.01.58 |
| 9 | Dodsworth | Anne | Sales Representative | 27.01.66 |

```csharp
method Main()
{
    file f;
    variable fname;  // First Name
    variable lname;  // Last Name
    variable bdate;  // Birth Date
    variable mdbDataSource("\\Temp\\Nordwind.mdb Employees");
    variable accSQLSelect("SELECT * FROM Employees");

    // add the FirstName, LastName and BirthDate-column to the record
    f.AddField("FirstName", fname, hslString);
    f.AddField("LastName", lname, hslString);
    f.AddField("BirthDate", bdate, hslString);

    // query all records
    f.Open(mdbDataSource, hslAppend, accSQLSelect);

    // trace all records
    f.Seek(0, hslFirst);
    while (!f.Eof())
    {
        f.ReadRecord();
        Trace("fname = ", fname);
        Trace("lname = ", lname);
        Trace("bdate = ", bdate);
    }

    // add a new record to the table Employees
    fname = "Beni";
    lname = "Andenmatten";
    bdate = "28.11.63";
    f.WriteRecord();

    // close the data source
    f.Close();
}
```

Output: Table: Employees

| Employee ID | Last Name | First Name | Title | Birth Date |
| 1 | Davolio | Nancy | Sales Representative | 08.12.48 |
| 2 | Fuller | Andrew | Vice President, Sales | 19.02.52 |
| 3 | Leverling | Janet | Sales Representative | 30.08.63 |
| 4 | Peacock | Margaret | Sales Representative | 19.09.37 |
| 5 | Buchanan | Steven | Sales Manager | 04.03.55 |
| 6 | Suyama | Michael | Sales Representative | 02.07.63 |
| 7 | King | Robert | Sales Representative | 29.05.60 |
| 8 | Callahan | Laura | Inside Sales Coordinator | 09.01.58 |
| 9 | Dodsworth | Anne | Sales Representative | 27.01.66 |
| 10 | Andenmatten | Beni |  | 28.11.63 |

### Example 4: Fundamental Microsoft Jet SQL for HSL

This method demonstrates the basic mechanims of using SQL (Structured Query Language) to work with data in HSL. It delves into using SQL to

* Retrieving Records
* Restricting the Result Set
* Sorting the Result Set
* Using Aggregate Functions to Work with Values
* Updating Records in a Table
* Grouping Records in a Result Set
* Inserting Records into a Table
* Deleting Records from a Table

This method is a good place to start for inexperienced users for querying data with SQL in a database.

Step over the statements in the method and read the comments to learn the most basic and most often used SQL statements. As a data source, the method uses the table shown below.

This table is stored in an ASCII text file, a Microsoft Excel file and a Microsoft Access database. The method demonstrates how to access the table in each of these databases.

Input: Text file FundamentalSQL.txt or Excel file FundamentalSQL.xls, table PipettingData

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| Labware ID | Position ID | Barcode | OD | Volume |
| Plate\_1 | 1 | B0003 | 1.2 | 0 |
| Plate\_1 | 2 | A0003 | 0.8 | 0 |
| Plate\_1 | 3 | C0002 | 0.9 | 0 |
| Plate\_1 | 4 | B0002 | 1.5 | 0 |
| Plate\_1 | 5 | A0002 | 1 | 0 |
| Plate\_1 | 6 | C0001 | 1.1 | 0 |
| Plate\_1 | 7 | B0001 | 0.7 | 0 |
| Plate\_1 | 8 | A0001 | 0.5 | 0 |
| Plate\_2 | 1 | B0006 | 1.1 | 0 |
| Plate\_2 | 2 | A0006 | 1.8 | 0 |
| Plate\_2 | 3 | C0005 | 0.9 | 0 |
| Plate\_2 | 4 | B0005 | 1 | 0 |
| Plate\_2 | 5 | A0005 | 1 | 0 |
| Plate\_2 | 6 | C0004 | 1.1 | 0 |
| Plate\_2 | 7 | B0004 | 0.7 | 0 |
| Plate\_2 | 8 | A0004 | 0.9 | 0 |

```csharp
method Main()
{
    file f;
    variable delim(", ");
    variable labwareID;
    variable positionID;
    variable barcode;
    variable od;
    variable volume;
    variable numberOfRecords;
    variable totalOD;
    variable averageOD;
    variable minimumOD;
    variable maximumOD;

    // RETRIEVING RECORDS

    // The most basic and most often used SQL statement is the
    // SELECT statement. SELECT statements are the workhorses of
    // all SQL statements, and they are commonly referred to as
    // select queries. Use the SELECT statement to retrieve
    // data from the database tables, and the results are usually
    // returned in a set of records (or rows) made up of any number
    // of fields (or columns). The table or tables to select from,
    // using the FROM clause, must be designated. The basic
    // structure of a SELECT statement is:
    // SELECT field list FROM table list

    // To select all the fields from a table, use an asterisk (*).
    // For example, the following statement selects all the fields
    // and all the records from the table:

    f.AddField("Labware ID", labwareID, hslString, 20);
    f.AddField("Position ID", positionID, hslString, 20);
    f.AddField("Barcode", barcode, hslString, 20);
    f.AddField("OD", od, hslFloat, 0);
    f.SetDelimiter(hslCSVDelimited);
    f.Open("FundamentalSQL.txt", hslRead,
            "SELECT * FROM [FundamentalSQL#txt]");
    Trace(">>>>", "SELECT * FROM [FundamentalSQL#txt]");
    while (!f.Eof())
    {
        f.ReadRecord();
        Trace(labwareID, delim, positionID, delim, barcode, delim, od);
    }
    f.RemoveFields();

    // To limit the fields retrieved by the query, use the
    // field names instead. For example:

    f.AddField("Position ID", positionID, hslString, 20);
    f.AddField("Barcode", barcode, hslString, 20);
    f.Open("FundamentalSQL.txt", hslRead,
            "SELECT [Position ID], Barcode FROM [FundamentalSQL#txt]");
    labwareID = positionID = barcode = od = "";
    Trace(">>>>", "SELECT [Position ID], Barcode FROM [FundamentalSQL#txt]");
    while (!f.Eof())
    {
        f.ReadRecord();
        Trace(labwareID, delim, positionID, delim, barcode, delim, od);
    }
    f.RemoveFields();

    // To designate a different name for a field in the result set,
    // use the AS keyword to establish an alias for that field.

    f.AddField("Position Number", positionID, hslString, 20);
    f.Open("FundamentalSQL.txt", hslRead,
            "SELECT [Position ID] AS [Position Number] FROM [FundamentalSQL#txt]");
    labwareID = positionID = barcode = od = "";
    Trace(">>>>", "SELECT [Position ID] AS [Position Number] FROM [FundamentalSQL#txt]");
    while (!f.Eof())
    {
        f.ReadRecord();
        Trace(labwareID, delim, positionID, delim, barcode, delim, od);
    }
    f.RemoveFields();

    // RESTRICTING THE RESULT SET

    // More often than not, it is not desired to retrieve all records
    // from a table rather than only a subset of those records
    // based on some qualifying criteria. To qualify a SELECT
    // statement, use a WHERE clause, which specifies
    // exactly which records to retrieve.
    // A WHERE clause can contain up to 40 such expressions, and
    // they can be joined with the And or Or logical operators.
    // Using more than one expression allows to further filter
    // out records in the result set.

    f.AddField("Labware ID", labwareID, hslString, 20);
    f.AddField("Position ID", positionID, hslString, 20);
    f.AddField("Barcode", barcode, hslString, 20);
    f.AddField("OD", od, hslFloat, 0);
    f.Open("FundamentalSQL.txt", hslRead,
            "SELECT * FROM [FundamentalSQL#txt] WHERE OD < 0.8 OR 1.2 < OD");
    labwareID = positionID = barcode = od = "";
    Trace(">>>>", "SELECT * FROM [FundamentalSQL#txt] WHERE OD < 0.8 OR 1.2 < OD");
    while (!f.Eof())
    {
        f.ReadRecord();
        Trace(labwareID, delim, positionID, delim, barcode, delim, od);
    }
    f.RemoveFields();

    // SORTING THE RESULT SET

    // To specify a particular sort order on one or more fields in
    // the result set, use the optional ORDER BY clause. Records
    // can be sorted in either ascending (ASC) or descending (DESC)
    // order; ascending is the default. Fields referenced in the
    // ORDER BY clause do not have to be part of the SELECT statement's
    // field list, and sorting can be applied to string and numeric
    // values. Always place the ORDER BY clause at the end of the
    // SELECT statement.

    f.AddField("Labware ID", labwareID, hslString, 20);
    f.AddField("Position ID", positionID, hslString, 20);
    f.AddField("Barcode", barcode, hslString, 20);
    f.AddField("OD", od, hslFloat, 0);
    f.Open("FundamentalSQL.txt", hslRead,
            "SELECT * FROM [FundamentalSQL#txt] ORDER BY OD DESC, [Position ID] ASC");
    labwareID = positionID = barcode = od = "";
    Trace(">>>>", "SELECT * FROM [FundamentalSQL#txt] ORDER BY OD DESC, [Position ID] ASC");
    while (!f.Eof())
    {
        f.ReadRecord();
        Trace(labwareID, delim, positionID, delim, barcode, delim, od);
    }
    f.RemoveFields();

    // USING AGGREGATE FUNCTIONS TO WORK WITH VALUES

    // Aggregate functions are used to calculate statistical and
    // summary information from data in tables. These functions
    // are used in SELECT statements, and all of them take fields
    // or expressions as arguments.

    // To count the number of records in a result set, use the
    // Count function. Using an asterisk with the Count function
    // causes Null values to be counted as well.

    f.AddField("Number of Records", numberOfRecords, hslInteger, 0);
    f.Open("FundamentalSQL.txt", hslRead,
            "SELECT Count(*) AS [Number of Records] FROM [FundamentalSQL#txt]");
    Trace(">>>>", "SELECT Count(*) AS [Number of Records] FROM [FundamentalSQL#txt]");
    f.ReadRecord();
    Trace("numberOfRecords = ", numberOfRecords);
    f.RemoveFields();

    // To find the average value for a column or expression of
    // numeric data, use the Avg function.

    f.AddField("Average OD", averageOD, hslFloat, 0);
    f.Open("FundamentalSQL.txt", hslRead,
            "SELECT Avg(OD) AS [Average OD] FROM [FundamentalSQL#txt]");
    Trace(">>>>", "SELECT Avg(OD) AS [Average OD] FROM [FundamentalSQL#txt]");
    f.ReadRecord();
    Trace("averageOD = ", averageOD);
    f.RemoveFields();

    // To find the total of the values in a column or expression of
    // numeric data, use the Sum function.

    f.AddField("Total OD", totalOD, hslFloat, 0);
    f.Open("FundamentalSQL.txt", hslRead,
            "SELECT Sum(OD) AS [Total OD] FROM [FundamentalSQL#txt]");
    Trace(">>>>", "SELECT Sum(OD) AS [Total OD] FROM [FundamentalSQL#txt]");
    f.ReadRecord();
    Trace("totalOD = ", totalOD);
    f.RemoveFields();

    // To find the minimum value for a column or expression, use
    // the Min function.

    f.AddField("Minimum OD", minimumOD, hslFloat, 0);
    f.Open("FundamentalSQL.txt", hslRead,
            "SELECT Min(OD) AS [Minimum OD] FROM [FundamentalSQL#txt]");
    Trace(">>>>", "SELECT Min(OD) AS [Minimum OD] FROM [FundamentalSQL#txt]");
    f.ReadRecord();
    Trace("minimumlOD = ", minimumOD);
    f.RemoveFields();

    // To find the maximum value for a column or expression, use
    // the Max function.

    f.AddField("Maximum OD", maximumOD, hslFloat, 0);
    f.Open("FundamentalSQL.txt", hslRead,
            "SELECT Max(OD) AS [Maximum OD] FROM [FundamentalSQL#txt]");
    Trace(">>>>", "SELECT Max(OD) AS [Maximum OD] FROM [FundamentalSQL#txt]");
    f.ReadRecord();
    Trace("maximumOD = ", maximumOD);
    f.RemoveFields();

    // UPDATING RECORDS IN A TABLE

    // Updating data in a linked table is not supported by the Text
    // ISAM driver. Therefore this example continues with the identical
    // table, named PipettingData, in a Microsoft Excel file.

    // To update all the records in a table, specify the table name,
    // and then use the SET clause to specify the field or fields to
    // be changed.

    // Note: Updating a record in a table, commonly referred to as action
    // query, does not really open the data source. So, the data source
    // must not be closed.

    f.Open("FundamentalSQL.xls PipettingData", hslAppend,
            "UPDATE PipettingData SET Volume = 100");

    // In most cases, the UPDATE statement needs to be qualified with a
    // WHERE clause to limit the number of records changed.

    f.Open("FundamentalSQL.xls PipettingData", hslAppend,
            "UPDATE PipettingData SET Volume = 120 WHERE OD > 1.2");

    // Trace all records

    f.AddField("Labware ID", labwareID, hslString, 20);
    f.AddField("Position ID", positionID, hslString, 20);
    f.AddField("Barcode", barcode, hslString, 20);
    f.AddField("OD", od, hslFloat, 0);
    f.AddField("Volume", volume, hslFloat, 0);
    f.Open("FundamentalSQL.xls PipettingData", hslRead);
    labwareID = positionID = barcode = od = volume = "";
    Trace(">>>>", "UPDATE PipettingData SET Volume = 100");
    Trace(">>>>", "UPDATE PipettingData SET Volume = 120 WHERE OD > 1.2");
    while (!f.Eof())
    {
        f.ReadRecord();
        Trace(labwareID, delim, positionID, delim, barcode, delim, od, delim, volume);
    }
    f.RemoveFields();

    // GROUPING RECORDS IN A RESULT SET

    // The key to grouping records is that one or more fields in each
    // record must contain the same value for every record in the
    // group. To create a group of records, use the GROUP BY clause
    // with the name of the field or fields to group with.

    f.AddField("Labware ID", labwareID, hslString, 20);
    f.AddField("Number of Records", numberOfRecords, hslInteger, 0);
    f.AddField("Average OD", averageOD, hslFloat, 0);
    f.Open("FundamentalSQL.txt", hslRead,
            "SELECT [Labware ID], Count(*) AS [Number of Records], Avg(OD) AS [Average OD] \
            FROM [FundamentalSQL#txt] GROUP BY [Labware ID]");
    labwareID = numberOfRecords = averageOD = "";
    Trace(">>>>", "SELECT [Labware ID], Count(*) AS [Number of Records], Avg(OD) AS \
                [Average OD] FROM [FundamentalSQL#txt] GROUP BY [Labware ID]");
    while (!f.Eof())
    {
        f.ReadRecord();
        Trace(labwareID, delim, numberOfRecords, delim, averageOD);
    }
    f.RemoveFields();

    // INSERTING RECORDS INTO A TABLE

    // Deleting data in a linked table is not supported by the Text and
    // Excel ISAM driver. In order to delete the record, now insert
    // in a table (in this exmple the identical table named
    // PipettingData) in a Microsoft Jet database.

    // There are essentially two methods for adding records to a table.
    // The first is to add one record at a time; the second is to add
    // many records at a time. In both cases, use the SQL statement
    // INSERT INTO to accomplish the task. INSERT INTO statements are
    // commonly referred to as append queries.

    // To add one record to a table, use the field list to define
    // which fields to put the data in, and then supply the data
    // itself in a value list. To define the value list, use the VALUES
    // clause.

    // Note: Updating a record in a table, commonly referred to as action
    // query, does not really open the data source. So, the data source
    // must not be closed.

    f.Open("FundamentalSQL.mdb PipettingData", hslAppend,
            "INSERT INTO PipettingData VALUES ('Plate_3', '1', 'H0001', 0, 0)");

    f.AddField("Labware ID", labwareID, hslString, 20);
    f.AddField("Position ID", positionID, hslString, 20);
    f.AddField("Barcode", barcode, hslString, 20);
    f.AddField("OD", od, hslFloat, 0);
    f.AddField("Volume", volume, hslFloat, 0);
    f.Open("FundamentalSQL.mdb PipettingData", hslRead);
    labwareID = positionID = barcode = od = "";
    Trace(">>>>", "INSERT INTO PipettingData VALUES ('Plate_3', '1', 'H0001', 0, 0)");
    while (!f.Eof())
    {
        f.ReadRecord();
        Trace(labwareID, delim, positionID, delim, barcode, delim, od);
    }
    f.RemoveFields();

    // DELETING RECORDS FROM A TABLE

    // To delete the data currently in a table, use the
    // DELETE statement, which is commonly referred to as a delete
    // query, also known as truncating a table. The DELETE statement
    // can remove one or more records from a table and generally takes
    // this form: DELETE FROM table list

    // The DELETE statement does not remove the table structure, only
    // the data that is currently being held by the table structure.
    // To remove all the records from a table, use the DELETE statement
    // and specify from which table or tables to delete all records.
    // In most cases, the DELETE statement needs to be
    // qualified with a WHERE clause to limit the number of records
    // to be removed.

    // Note: Deleting a record from a table, commonly referred to as action
    // qurey, does not really open the data source. So, the data source
    // must not be closed.

    f.Open("FundamentalSQL.mdb PipettingData", hslAppend,
            "DELETE FROM PipettingData WHERE [Labware ID] = 'Plate_3'");

    f.AddField("Labware ID", labwareID, hslString, 20);
    f.AddField("Position ID", positionID, hslString, 20);
    f.AddField("Barcode", barcode, hslString, 20);
    f.AddField("OD", od, hslFloat, 0);
    f.Open("FundamentalSQL.mdb PipettingData", hslRead);
    labwareID = positionID = barcode = od = "";
    Trace(">>>>", "DELETE FROM PipettingData WHERE [Labware ID] = 'Plate_3'");
    while (!f.Eof())
    {
        f.ReadRecord();
        Trace(labwareID, delim, positionID, delim, barcode, delim, od);
    }
    f.RemoveFields();

    return;
}
```

Output: Excel file FundamentalSQL.xls, table PipettingData

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| Labware ID | Position ID | Barcode | OD | Volume |
| Plate\_1 | 1 | B0003 | 1.2 | 100 |
| Plate\_1 | 2 | A0003 | 0.8 | 100 |
| Plate\_1 | 3 | C0002 | 0.9 | 100 |
| Plate\_1 | 4 | B0002 | 1.5 | 120 |
| Plate\_1 | 5 | A0002 | 1 | 100 |
| Plate\_1 | 6 | C0001 | 1.1 | 100 |
| Plate\_1 | 7 | B0001 | 0.7 | 100 |
| Plate\_1 | 8 | A0001 | 0.5 | 100 |
| Plate\_2 | 1 | B0006 | 1.1 | 100 |
| Plate\_2 | 2 | A0006 | 1.8 | 120 |
| Plate\_2 | 3 | C0005 | 0.9 | 100 |
| Plate\_2 | 4 | B0005 | 1 | 100 |
| Plate\_2 | 5 | A0005 | 1 | 100 |
| Plate\_2 | 6 | C0004 | 1.1 | 100 |
| Plate\_2 | 7 | B0004 | 0.7 | 100 |
| Plate\_2 | 8 | A0004 | 0.9 | 100 |