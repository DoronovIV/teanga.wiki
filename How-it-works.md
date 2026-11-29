# Structure
I'm trying to reproduce a classic web-app structure for this project. A client-server idea seems fair to me, even though it feels like serverless app could also be quite enough.

## Infrastructure
Due to certain cultural and societal procedures taking place in my local area, I've decided for the app to be able to run fully locally. Both server, application and database(s) are located at the same machine (at least at the time of writing this). Not only does this save time for me on dealing with the infrastructure setup, it also ensures once's autonomy and security.

## Server
A REST API listening for the requests, performing certain operations upon a serverless database.

- `NodeJS`
- `TypeScript`,
- `fastify`,
- `better-sqlite3`,
- `jest`.

### Main Project
Started with plain JS, has been eventually switched into typescript. Although I've also made a NestJS setup branch, I've decided to keep it simple for now as I need `word-module` ready ASAP. Built around fastify, app ultimately talks to a database using pre-built SQL scripts.

### Database
As application is in a single user mode at the time being, there is an sqlilte database file to store information. Instead of DBMS, `better-sqlite3` library package is used to operate CRUD. 

## Application
I've decided to start a valid Angular client project instead of relying on CLI, MCP or other ways of pushing input to the API. There's no third-party ui-kit provided since it's going to be a small app. Although I'd like to use NGRX state as I'm personally fond of frontend technology.