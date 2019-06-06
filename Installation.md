1. There is no automatic setup of the database, however there is a database project that can be used to publish the databases
2. The connection string to the database must be configured appsettings.json file
3. The application was written on Visual Studio 2019 community (.Net core 2.1)
4. SSL has not been configured – automatically generated certificates have been used.
5. The database contains a single table :
CREATE TABLE [dbo].[Appointment] (
    [Id]        INT           IDENTITY (1, 1) NOT NULL,
    [Summary]   VARCHAR (255) NOT NULL,
    [Location]  VARCHAR (255) NOT NULL,
    [StartDate] DATETIME      NOT NULL,
    [EndDate]   DATETIME      NOT NULL,
    PRIMARY KEY CLUSTERED ([Id] ASC)
);