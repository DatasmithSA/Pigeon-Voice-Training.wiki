The Pigeon Voice Agents will be required to query data out of the demo database for this picking application. There are various ways that performing the queries from .NEt, such as using SQL queries or writing stored procedures and calling them ADO.NET, or using the Entity Framework, or LINQ to SQL. To keep it simple, in this demo we will use LINQ to SQL in combination with the EntityContext class provided in the Figlut Tookit.

In your Pigeon Voice Agents library, add a LINQ to SQL context, add a connection to your database and drag and drop the database tables to the LINQ to SQL context:

[[/images/demo/Pigeon-Voice-LINQ-TO-SQL-Context.png]]