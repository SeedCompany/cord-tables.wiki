Welcome to the CordField.org wiki!

## Known issues with setting up your development environment 

1. `testcontainers` doesn't work on some Linux distros. Remove the `testcontainers` lines in the `build.gradle.kts` file and remove or comment out whatever is needed in the test suites to get the code to compile.

## Development Setup

1. Clone the repo.
1. Install Docker Desktop
1. `cd` into the `docker` folder. Run `docker-compose up`.
1. Run `docker ps` to get a list of your running containers.
1. Run `docker inspect fcc97e066cc8 | grep IPAddress` but use the container ID from your postgres database container.
1. Copy the IP address to your clipboard.
1. Access pgAdmin4 via localhost:5050
1. Create a new server connection using the IP address you copied and the username and password in the docker compose file
1. Open VS Code in the `/frontend` folder.
1. Create a `.env` file in the `/frontend` folder. 
1. Go to [MapBox](https://www.mapbox.com/) and create an account to get an API key.
1. Go to [Tiny MCE](https://www.tiny.cloud/) and create an account to get an API key.
1. Add the lines to your `.env` files: 
```
SERVER_URL=http://localhost:8080/
TINY_KEY={{your api key for Tiny MCE}}
MAPBOX_KEY={{ your api key for MapBox}}
```
1. Run `yarn`.
1. Run `yarn start`.
1. From the repo root, run `./scripts/buildFEandUpdateAPI.sh` to put the front end build output into the API's `resources/static` folder. You may need to grant execute permissions on the `scripts/*` files.
1. Open Intellij Community Edition in the `/api` folder.
1. It should run a gradle task to install dependencies.
1. On the vertical `Gradle` menu on the far right column click and find the `application` menu then double click `bootRun`.
1. Then modify the run configuration, find the dropdown menu that runs your code, usually with `api [bootRun]` in it and click on it to `Edit Configuration`.
1. Rename the run config to `LOCAL`
1. Paste the following on the `Environment variables:` line:  
```
SERVER_PORT=8080;  
SERVER_URL=http://localhost:8080;   
DB_DOMAIN=localhost;    
DB_USERNAME=postgres;  
DB_DATABASE=cordfield;  
DB_PASSWORD=asdfasdf;  
DB_PORT=5432;  
CORD_ADMIN_PASSWORD=asdfasdf;   
CORD_API_GRAPHQL_URL=https://api.dev.cordfield.com/graphql;  
CORD_API_EMAIL=ask;   
CORD_API_PASSWORD=michael;  
SWAGGER_URL=http://localhost:8080;  
AWS_ACCESS_KEY_ID=asdf;  
AWS_SECRET_ACCESS_KEY=asdf;  
EMAIL_SERVER=http://localhost:8080;  
```
1. Click on `wrench` icon in the gradle tab and use the wizard to download `openjdk-16` or Oracle JDK 17.
1. Click the play but on the `LOCAL` dropdown to start the api.

1. Install live reload chrome extension [here](https://chrome.google.com/webstore/detail/livereload/jnihajbhpnppcggbcgedagnkighmdlei)

1. View the frontend from the yarn process, usually localhost:3333. Use the API on the Spring process, usually localhost:8080.

### Development Setup using WSL: 

Follow the above instructions, but with a modified step 15: 
* Click on wrench icon in the gradle tab and use the wizard to download openjdk-16 (JDK-17 will give an error) 
* Disable Android Plugin by going to File > Settings > Plugins > Android 

To be able to run tests, make sure you have followed all instructions given over here:
[WSL Docker Setup](https://docs.docker.com/desktop/windows/wsl/)