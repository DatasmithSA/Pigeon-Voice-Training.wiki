Now that you have created the [database](Pigeon-Agents-Development-Demo-Database) for this demo, we will need to insert some dummy data into the database which the Pigeon Voice agents and Voice Application can make use of. You could manually insert the data into the database using Microsoft SQL Server Management Studio, or writing a SQL script for inserting the data. For this demo however, we will use [LINQPad](https://www.linqpad.net)LINQPad and use a LINQ to SQL script to reset the dummy data.

1. Download and install LINQPad from here: [https://www.linqpad.net](https://www.linqpad.net)
2. Start up LINQPad and click on "Add connection" and create a connection that points to SQL Server Instance.
   [[/images/demo/Pigeon-Voice-Demo-LINQPad-Connection-01.png]]
   [[/images/demo/Pigeon-Voice-Demo-LINQPad-Connection-02.png]]
3. The LINQ to SQL script is available in this repository in the linq