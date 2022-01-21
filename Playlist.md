## Create playlist
When creating a playlist, you must provide a name and a description. You can also optionally add a picture, using a local image, a URL or a pixabay image (see <a href='https://github.com/juliensouki/Louki/wiki/Local-setup#pixabay'>this guide</a>). It will call `/api/v1/create-playlist` endpoint.

## Update playlist
To update a playlist, you need to go inside of the desired playlist, and click on the three dots on the top right corner of your screen, then click "update playlist". A modal will appear, allowing you to update the name or the description of the playlist. This will call `/api/v1/playlist/:playlistId/update-playlist`.

## Delete playlist
To delete a playlist, you need to go inside of the desired playlist, and click on the three dots on the top right corner of your screen, then click "delete". This will call `/api/v1/playlist/:playlistId/delete-playlist` endpoint.

## Add music to playlist
> Note: you cannot add a music to a playlist while being in another playlist. You need to be in /all-music, or in a specific artist/album playlist

You can add a music to a playlist, by clicking on the three dots next to the desired music, and then click on "add to playlist". This will open a modal allowing you to choose in which playlist you want to add this music. This will call `/api/v1/playlist/:playlistId/add-music` endpoint.

## Remove music from playlist
In order to remove a music from a playlist, navigate to the playlist, and click on the three dots of the music you want to remove. Then click on "remove from playlist". This will call `/api/v1/playlist/:playlistId/remove-music` endpoint.

## Search
> Note: The search algorithm is very basic, and doesn't work well with very short music titles

Just above your playlist, you will notice a search field. You can type in it, and it will search for music that contains the string you just typed. This will call `/api/v1/search-music` endpoint.