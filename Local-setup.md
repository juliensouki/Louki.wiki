## Mongodb

To start Louki, you need to have mongodb running, and to create a database called `Louki`. Once you're done, create an environment variable `DATABASE_URL` with the URL to your database as a value. It will look similar to:

```
DATABASE_URL=mongodb://localhost:27017/louki?readPreference=primary&appname=MongoDB%20Compass&directConnection=true&ssl=false
```

The database will be used to store data about musics, artists and albums as well as user preferences.

## Pixabay

Louki provides the ability to search for images within the application when creating a new playlist. It uses pixabay for this, but requires an API key. If you want to be able to use this feature, you must create an account on their [website](http://pixabay.com/), and add your API key to the `.env` file:
```
PIXABAY_API_KEY=YOUR_API_KEY
```

## WSL

If you are using the windows subsystem for linux, it is recommended to add this to your `.env` file:
```
WEBPACK__WATCH__USE_POLLING=true
```
This will allow you to use webpack polling correctly. Without this, you might have to restart the app every time you make a change.