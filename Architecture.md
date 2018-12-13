# Architecture

The architecture of the Maximal system will follow the architecture of a loosely coupled, application with a web front-end (FE), a .NET back-end (BE), and a SQL Server database (SDB). The FE will communicate bidirectionally and asynchronously with the BE via structured JSON. The BE will communicate with SDB using SQL.

For development, the system will be broken up into two distinct projects. For the FE, the project repository will be maximal-client. For the rest of the system which includes the BE and SDB, the project repository will be maximal-server.

`Front-end <-- JSON (Ajax) --> Back-end <-- SQL --> SQL Server`