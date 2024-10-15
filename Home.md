Welcome to the test-repository wiki!

# SPMDaddies
Group project component of SMU IS212 Software Project Management module 

## Frontend Installation
Make sure you have `nodejs v21.7.1` or higher installed and you are in `frontend` folder . Install dependencies with:
```
npm install
```
Once it's done start up a local server with:
```
npm run dev
```
To create a production build:
```
npm run build
```

## Microservices installation
Ensure you have Docker Desktop installed and all `.env` files configured for each microservice. Once that done, spin up microservices with: 
```
docker compose up --build
```

## Accessing redis cache cluster
Access list of active docker containers:  
```
docker ps
```
Find redis container and run the following command:
```
 docker exec -it <redis docker container name or ide

