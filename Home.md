# DWMgmt Overview

The object of this project is to create my own robotic DBA so I don't have to spend time maintaining my systems; and to create a robust, self-managing research assistant both utilizing server automation, and machine learning*.

DWMgmt is a server management tool used for gathering fundamental statistics about enterprise information systems. It is an integrated tool collection which mimics the function of many of the now built-in services in SQL Server and with SSIS. 
Where these are seperate services and in some cases snap-shots of data, the DWMgmt tool combines this data, and maintains a history which is integral to it's learning capability. From the time it is turned on it maintains a history of code, structure, and content on an interval that can be customized, or even turned over to agent that can optimize the auditing process to accommodate a live server environment*. 


## Features

Code structure in this project is dense, and frequently dynamic. This is to optimize the use of @SQL declarations, and to maintain uniform style. Some queries push the upper limits of NVARCHAR, so all code conforms to this dense standard. Independent, and shorter sub-procedures may be more reader-oriented.

Other features of code include support for a variety of execution modes, such as manual user execution, debug, automated (fast), or embedded. This may print out the code, run with debugging text and logging*, run with no counts and messages, and possibly in parallel/out-of-sequence, or to be presented to an SSIS variable with appropriate formatting and markup.

The use of dynamic SQL and mixed execution modes allows it the code to be managed in one place, with guaranteed parity across platforms. Currently the code it setup for SQL Server by default. Support for both version and distribution dynamic SQL is planned for a later release. 

The fundamental process of the project is the collection of metadata from the sys schema. Although it is no longer a supported product, code in this project supports this primary analysis for SQL Server 2005 and later directly via linked-server.There is a related SSDT project which includes the SSIS package/SSRS reports; the SQL Server Agent can run either the SQL based procedures, or the (recommended) SSIS packages. SSIS packages are available for VS 2010 with project-deployment configuration.

Built on top of this are some primary analysis; current structure, historic structure, dependencies, object disparities between databases or schemas, utilization counts. All object structure data is represented in denormalized current form via views. Users can query these to quickly identify entire collections of content across the enterprise.

One of the weaknesses of earlier versions of the SQL server catalogs is that object dependencies between databases are not always accurate. In this project dependencies to the column level between objects can be tracked. It has a more robust and frequently more performant data-quality analysis package than offered by SSIS tools in VS 2012 and earlier. 

The code/text shredding capabilities allow for high-volume SQL code analysis for entire enterprises. This can be used to quickly detect broken objects, identify all queries looking for some type of data, or identify potential areas of high contention. And can be used to trace changes and evaluate ad-hoc queries written by users against historic data.

By combining an analysis of user code with data about the structure, quality, utilization, and integrity of the data, models and data-marts can be identified and setup, leaving developers and product owners to simply customize some reporting, and measures.*

_* Some features are currently in development with initial release expected by 7/2016.__
