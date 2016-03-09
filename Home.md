### Overview
The StoredProcedureDAL is a special data access framework targeting development teams that do all of their data access through Stored Procedures. 

### Why
I've run into a number of customers with this requirement and decided to develop a framework targeting their chosen method of data access. Regardless of your opinion on this methodology, it's not always an option to throw away years worth of work on stored procedures and move to a more dynamic system. 

The primary thing that most frameworks lack is the ability to handle stored procedure features like custom table type parameters and multiple result sets. They also don't have a strongly typed mechanism for parameter input and rarely support output parameters. This framework supports most of those scenarios.

### Code Generation
The real special thing about this framework is the code generator that generates the command classes. While I haven't yet checked it into GitHub, the code generator for this framework is unique because it can actually generate classes for multiple result sets. I will add the code generator as a separate GitHub project in the future.
