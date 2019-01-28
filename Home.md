Welcome to the DECSYS wiki!

Here are some quick notes on intended development roadmap.

1. Aim to reach feature parity with the private versions up to `0.28.x` in the new API+CRA driven app.
1. Client App first in React, loads modified DECSYS question components, supports `rating-scales`.
1. Backend is ASP.NET Core API, serves the Client App from a single process.
1. Localhost Admin access
1. SQLite for relational DB (Identity, EF Core) because it's embedded - single process
1. LiteDB for No-SQL (event sourcing etc.) because it's embedded - single process

## Future

1. Make components in questionnaire builder more modular, configurable, new Questionnaire builder.
1. Single process Docker image (as private versions)
1. Identity driven auth, other access methods

1.0 is somewhere around here

## Further Future

1. Allow other (out of process) EF Core providers for relational data.
1. Allow other (out of process) No-SQL stores for events etc.
    - Redis?
    - Arbitrary KeyValue stores?
    - Mongo
1. Docker image works with out of process stack elements
1. Docker compose stack of DECSYS + out of process elements?