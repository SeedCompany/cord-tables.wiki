Welcome to the CordField.org wiki!

## Development Setup

1. Clone the repo.
1. Install Docker Desktop
    1. run `docker run --name cfdotorgdb -p 5432:5432 -e POSTGRES_PASSWORD=asdfasdf -d postgres` in a terminal to start a Postgres database.
    1. Use pgAdmin or similar and create a database called `cordfield`.
1. Open VS Code in the `/frontend` folder.
    1. Create a `.env` file in the `/frontend` folder. Add a line to it: `SERVER_URL=http://localhost:8080/`
    1. Run `yarn`.
    1. Run `yarn start`.
1. From the repo root, run `./scripts/buildFEandUpdateAPI.sh` to put the front end build output into the API's resources/static folder. You may need to grant execute permissions on the `scripts/*` files.
1. Open Intellij Community Edition in the `/api` folder.
    1. It should run a gradle task to install dependencies.
    1. Modify the gradle bootRun task by clicking on the right-side edge tab `Gradle`.
    1. Find the dropdown menu that runs your code, usually with `api [bootRun]` in it and click on it to `Edit Configuration`.
    1. Rename the run config to `LOCAL`
    1. Paste the following on the `Environment variables:` line:  
SERVER_PORT=8080;  
SERVER_URL=http://localhost:8080;   
DB_DOMAIN=localhost;    
DB_USERNAME=postgres;  
DB_DATABASE=cordfield;  
DB_PASSWORD=asdfasdf;  
DB_PORT=5432;  
CORD_ADMIN_PASSWORD=admin;   
CORD_API_GRAPHQL_URL=https://api.dev.cordfield.com/graphql;  
CORD_API_EMAIL=ask;   
CORD_API_PASSWORD=michael;  
    1. Click on `wrench` icon in the gradle tab and use the wizard to download `openjdk-16` or Oracle JDK 17.
    1. Double click the `bootRun` to start the api.

1. Install live reload chrome extension [here](https://chrome.google.com/webstore/detail/livereload/jnihajbhpnppcggbcgedagnkighmdlei)