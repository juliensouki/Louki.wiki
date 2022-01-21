## Database
Louki uses a mongodb database, and the package mongoose to interact with it. The server retrieves the database URL using `DATABASE_URL` environment variable. All schemas are defined in <a href='https://github.com/juliensouki/Louki/tree/master/src/server/db/schemas'>src/server/db/schemas</a>, and the methods to handle database operations are all in the same file: <a href='https://github.com/juliensouki/Louki/blob/master/src/server/db/index.ts'>src/server/index.ts</a>.

## Loading music


## Image upload
Images can be uploaded in three different ways:
- Using <a href='https://github.com/expressjs/multer'>mutler</a>, to upload a picture locally
- Using <a href='https://github.com/request/request'>request</a> to download a picture from a URL
- Using <a href='https://github.com/dderevjanik/pixabay-api'>pixabay-api</a> to download a picture from <a href='https://www.pixabay.com'>pixabay</a>