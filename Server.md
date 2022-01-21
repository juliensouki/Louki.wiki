## Database
Louki uses a mongodb database, and the package mongoose to interact with it. The server retrieves the database URL using `DATABASE_URL` environment variable. All schemas are defined in <a href='https://github.com/juliensouki/Louki/tree/master/src/server/db/schemas'>src/server/db/schemas</a>, and the methods to handle database operations are all in the same file: <a href='https://github.com/juliensouki/Louki/blob/master/src/server/db/index.ts'>src/server/index.ts</a>.

## Loading music
When a user tries to import music from a folder, the server will first make sure that the folder exists: `fs.existsSync(music.path)`. If it does, it will watch for changes in this folder:
```
const fileWatcher = chokidar.watch('file', {
  ignored: /(^|[\/\\])\../,
  persistent: true,
  depth: 1,
});
fileWatcher.add(this.buildWatchArray(folder));
```
Set listeners for new and deleted files:
```
fileWatcher.on('add', (path: string) => {
  this.newMusicDetected(path, folder);
});
fileWatcher.on('unlink', (deletedSongPath: string) => {
  this.detectDeletedSong(deletedSongPath);
});
```
Every time a new music with a supported extension is detected, the server will retrieve metadata information (album, artist) from this file and save it in the database. In order to update the client, the server will get up to date data from the database, and send it to the client:
```
const musics = await db.getCollectionContent(MusicSchema);
const artists = await db.getCollectionContent(ArtistSchema);
const albums = await db.getCollectionContent(AlbumSchema);

io.emit('refresh_all', {
  musics: musics,
  artists: artists,
  albums: albums,
});
```

## Image upload
Images can be uploaded in three different ways:
- Using <a href='https://github.com/expressjs/multer'>mutler</a>, to upload a picture locally
- Using <a href='https://github.com/request/request'>request</a> to download a picture from a URL
- Using <a href='https://github.com/dderevjanik/pixabay-api'>pixabay-api</a> to download a picture from <a href='https://www.pixabay.com'>pixabay</a>