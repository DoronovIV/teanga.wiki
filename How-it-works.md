# Structure
I'm trying to reproduce a classic web-app structure for this project. A client-server idea seems fair to me, even though I feel like serverless app could also be quite enough.

## Infrastructure
Due to certain cultural and societal procedures taking place in my local area, I've decided for the app to be able to run fully locally. Both server, application and database(s) are located at the same machine (at least at the time of writing this). Not only does this save time for me on dealing with the infrastructure setup, it also ensures once's autonomy and security.

## Server
A REST API listening for the requests, performing certain operations upon a serverless database.

- `NodeJS`
- `TypeScript`,
- `fastify`,
- `better-sqlite3`,
- `jest`.