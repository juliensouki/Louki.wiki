## Frameworks

The client is written with React and the server with node.js. Both are using Typescript.

## Client dependencies

- <a href='https://github.com/mobxjs/mobx'>mobx</a> and <a href='https://github.com/mobxjs/mobx-react'>mobx-react</a> to handle the state management
- <a href='https://github.com/socketio/socket.io-client'>socket.io-client</a> to receive new music information from the server once its loaded

## Server dependencies

Here is a list of the main packages used by Louki and their purpose:

- <a href='https://github.com/paulmillr/chokidar'>chokidar</a> to watch for file/folder change
- <a href='https://github.com/motdotla/dotenv'>dotenv</a> to retrieve environment variables
- <a href='https://github.com/expressjs/express'>express</a> to setup a server
- <a href='https://github.com/sindresorhus/leven'>leven</a> used by the (very basic) search alogrithm
- <a href='https://github.com/Automattic/mongoose'>mongoose</a> to intereact with the database
- <a href='https://github.com/expressjs/multer'>multer</a> to upload pictures
- <a href='https://github.com/Borewit/music-metadata'>music-metadata</a> to load files metadata
- <a href='https://github.com/dderevjanik/pixabay-api'>pixabay-api</a> to search for pictures on [pixabay](https://www.pixabay.com)
- <a href='https://github.com/request/request'>request</a> to download an image from a URL
- <a href='https://github.com/darrylwest/simple-node-logger'>simpleNodeLogger</a> used by the server to log information and errors
- <a href='https://github.com/socketio/socket.io'>socket.io</a> is by the server to let the client know when new music is loaded
- <a href='https://github.com/uuidjs/uuid'>uuid</a> to generate random ids in the db
