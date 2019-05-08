Welcome to the DECSYS Survey Platform wiki.

These pages contain primarily technical information regarding the platform itself, and its future roadmap from a technical perspective.

More general project information may be found on the project's main site (`//TODO`) or the public [Azure DevOps Project](https://dev.azure.com/UniversityOfNottingham/DECSYS) overview.

Technical information on other areas of the project may typically be found in those areas' own git repositories here on GitHub.

## Brief Technical Overview of the Platform

The current Survey Platform consists of an **ASP.NET Core** back-end API which also hosts a **React** client application in the same process.

The client application is capable of loading external React Components at runtime, and the Platform uses this capability to allow drop-in Question Response Components for Surveys. All Question Response Components that ship with the Platform are developed and loaded in this manner.

The Application currently provides Administrator access on `localhost` only. Remote connections to the server are never Administrators at this time.

The API uses **LiteDB** for data storage, which is a lightweight in-process document database - like SQLite but for No-SQL.

Everything currently runs in the single .NET Core Kestrel server process, as this was conducive to meeting the project's original requirements.

## Brief Future Roadmap

1. Further Questionnaire Builder work
    - new Internal Page Components such as Separators, Borders etc...
    - Single Whole Page previews
    - fewer page reloads
1. Provide a Single process Docker image
1. Remote Administration (identity driven access)
1. Alternative Participant access methods, e.g. identity driven
1. Allow other (out of process) No-SQL stores
    - Redis?
    - Arbitrary KeyValue stores?
    - Mongo
1. Docker image works with out of process stack elements
1. Docker compose stack of DECSYS + out of process elements?