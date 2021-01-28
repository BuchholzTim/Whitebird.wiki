## Development Setup

1. Clone the repo  `git clone https://github.com/BuchholzTim/Whitebird.git`.

### MongoDB

1. Navigate to the `docker` folder in the project. There are two folders `whitebird_dev` and  `whitebird_prod`. For development we only need the `whitebird_dev`. For development purposes we only need a running MongoDB.

2. In the `whitebird_dev` folder you can find a `docker-compose.yml`. You can customize the parameter in that file for your need or use the default values. 

3. To start the application just use `docker-compose up -d` to run the MongoDB.

4. Our project structure is parted in two folders `frontend` and `backend`.

   

### Frontend

1. Navigate to the frontend folder `cd frontend`.

2. Install the dependencies with `yarn install`.

3. Copy `.env.bak` to `.env` in the same folder and change its contents to match your configuration:

   ```shell
   # Backend Server Location
   API_URL='http://backend:3001/' # the ip and the port of api of our backend
   SOCKET_URL='http://backend:3002/' # the ip and the port of the socket in our backend
   
   # Frontend Host
   FRONTEND_HOST='http://localhost:40000' # the ip and the port needed for for the link shown to share a whiteboard
   ```

4. Run the frontend with `yarn dev`.

5. The frontend is now reachable under [http://localhost:3000](http://localhost:3000)



### Backend

1. Install the dependencies with `yarn install`.

2. Run the backend with `yarn start:dev`.

3. Copy `.env.bak` to `.env` in the `src/config`-folder and change its contents to match your configuration:

   ```shell
   # ---------------------- MONGO DB ---------------------------
   mongo_uri=mongodb://root:asdasd@mongodb  # the db connection string
   mongo_dbname=backend  # the name of our mongodb
   
   
   # -------------------- APP SETTINGS -------------------------
   app_backend_port=3001  # the port of our backend
   app_joincode_length=8  # the length of our joincodes
   
   ```

4. The API-Swagger documentation is now reachable under [http://localhost:3001/api](http://localhost:3001/api).



## Used Development Tools

### Package Manager:

- [Yarn](https://classic.yarnpkg.com/en/docs/install/#windows-stable) -> You can still use `npm`. But we decided to use `yarn` as it produces a cleaner output and generally seems to be faster than `npm`. Though, if you decide to go with `npm` you might need to change some things regarding the  `Dockerfiles`, which we won't cover here.

### VSCode Extensions for developing:

required:

- [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) -> Code Formatting
- [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) -> Code Linting
- [Vetur](https://marketplace.visualstudio.com/items?itemName=octref.vetur) -> Typescript Server for Vue

recommended:

- [Env](https://marketplace.visualstudio.com/items?itemName=IronGeek.vscode-env) -> Highlighting .env-Files



## Used Technologies

### Frontend:

[Nuxtjs](https://github.com/nuxt/nuxt.js) is a client-side JavaScript web framework for building single-page web applications following the MVVM (model-view viewmodel) pattern, but it can also be used in multipage web pages for single sections.

### CSS

[Bulma](https://bulma.io/) is a free, open source CSS framework based on Flexbox and used by more than 200,000 developers.

### Canvas

[Fabric.js](https://github.com/fabricjs/fabric.js) is a framework that makes it easy to work with HTML5 canvas element. It is an interactive object model on top of canvas element. It is also an SVG-to-canvas parser.

### Backend:

[Nestjs](https://github.com/nestjs/nest) is a framework for building efficient, scalable server-side Node.js application. The framework uses progressive JavaScript and is built with TypeScript. It also combines elements of OOP (Object Oriented Programming), FP (Functional Programming) and FRP (Functional Reactive Programming).

### Sockets

[Socket.IO](https://socket.io/) enables real-time, bidirectional and event-based communication.
It works on every platform, browser or device, focusing equally on reliability and speed.

### Database

[MongoDB](https://www.mongodb.com/) is a source-available cross-platform document-oriented database program. Classified as a NoSQL database program, MongoDB uses JSON-like documents with optional schemas.



## Architecture

<img src="./images/architecture/create-room.png" style="zoom:110;" />



1. Client requests a new a new whiteboard via HTTP `GET /whiteboard/create`.
2. Whiteboard gets persisted in Database.
3. Backend responses to Client with reference to whiteboard (join-code).

---



<img src="./images/architecture/refresh-join.png" style="zoom:110%;" />

1. Client requests an existing whiteboard with a join-code `GET /whiteboard/{id}`.
2. Backend retrieves existing whiteboard (including all existing objects on the whiteboard).
3. Backend responds with whiteboard.
4. Frontend redirects to whiteboard-page.
5. Objects from the whiteboard are drawn (`enlivened`) onto the fabric.js canvas.
6. Client joins socket.io room (via join-code) to receive live-updates from other connected clients

---



<img src="./images/architecture/create_update_delete_objects.png" style="zoom:110%;" />

1. Client creates, updates or deletes an object on the fabric.js canvas.
2. Client sends the created, changed, updated object via socket.io to its connected room.
3. The created, updated or changed object gets in database.
4. The creation, update or change is send to all connected clients except sender.
5. On each client the received object gets rendered by the `enliven`-function of fabric.js.