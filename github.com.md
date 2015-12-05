[Here](https://github.com/dwnusbaum/bricks) is the source code for our updated version of Bricks.

If you just want to test it, there is a demo version [here](http://onefish.cs.unc.edu:2527).

If you want to install Bricks yourself, you will first need to install [NodeJS](https://nodejs.org/en/download/) and [MongoDB](https://docs.mongodb.org/manual/installation/).  

#### Installing NodeJS, Sails, and Bower, and other top-level JavaScript dependencies
1. Download and run the installer for your system from [here](https://nodejs.org/en/download/).
2. In the terminal, run `npm install -g sails bower grunt`

#### Installing MongoDB
1. Download and run the installer for MongoDB from [here](https://docs.mongodb.org/manual/installation/).
2. In the terminal, run `mkdir -p /data/db`. You can replace /data/db with any path you choose.
3. `mongod --dbpath /data/db`. Must be the same as the directory from the previous command.
4. In another terminal window type `mongo`.
5. `use Comp523Bricks`
6. Close the terminal windows for `mongod` and `mongo`

#### Installing Bricks
1. Clone the Bricks Git repository to your desired directory.
2. In the terminal, `cd` to the previous directory.
3. `npm install`
4. `bower install`
5. `cd pair-programming`
6. `npm install`

#### Running Bricks
To run Bricks, you have to run MongoDB and two additional servers.
1. MongoDB
    1. `mongod --dbpath /data/db`
2. Pair Programming Server
    1. `cd bricks/pair-programming`
    2. `node server.js`
3. Bricks Web Server
    1. `cd bricks`
    2. sails lift --port DESIRED_PORT
4. Open your browser and visit 127.0.0.1:DESIRED_PORT.
    