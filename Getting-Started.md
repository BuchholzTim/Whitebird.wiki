# Setup with docker

1. Clone the repo `git clone https://github.com/BuchholzTim/Whitebird.git`.
2. Navigate to the `docker` folder in the project. There are two folders `whitebird_dev` and  `whitebird_prod`. For production we only need the `whitebird_prod`.
3. In the `whitebird_prod` folder you can find a `docker-compose.yml` and two config files `backend.env` and `frontend.env`.
3. Configure all files to your needs or just use the default settings.
4. To start the application just use `docker-compose up -d` to run the application.
5. After successful building go to [http://localhost:40000](http://localhost:40000) (with default settings) and start collaborating!



# Config-Files

## docker-compose.yml

```yaml
services:
  mongodb:
    container_name: WhitebirdDatabase  # Name of the database container
    restart: 'no'
    image: mongo:latest
    environment:
      MONGO_INITDB_ROOT_USERNAME: root  # Root Username MongoDB 
      MONGO_INITDB_ROOT_PASSWORD: asdasd  # Password of the MongoDB
    volumes:
      - mongodb_data:/data/db
  backend:
    container_name: WhitebirdBackend  # Name of the backend container
    restart: 'no'
    build: ../../backend
    env_file: ./backend.env
    depends_on:
      - mongodb
    ports:
      - '40001:3001' # Backend Port API
      - '40002:3002' # Backend Port Socket
  frontend:
    container_name: WhitebirdFrontend
    restart: 'no'
    build: ../../frontend
    env_file: ./frontend.env
    ports:
      - '40000:5000' # Frontend Port

volumes:
  mongodb_data:
```





## frontend.env

```shell
# Backend Server Location
API_URL='http://backend:3001/'  # the ip and the port of api of our backend
SOCKET_URL='http://backend:3002/'  # the ip and the port of the socket in our backend

# Frontend Host
FRONTEND_HOST='http://localhost:40000'  # the ip and the port needed for for the link shown to share a whiteboard
```



## backend.env

```shell
# ---------------------- MONGO DB ---------------------------
mongo_uri=mongodb://root:asdasd@mongodb  # the db connection string
mongo_dbname=backend  # the name of our mongodb


# -------------------- APP SETTINGS -------------------------
app_backend_port=3001  # the port of our backend
app_joincode_length=8  # the length of our joincodes
```