## Show your favorites
You can click on the favorites button, located in the left navigation bar, on simply access `http://localhost:3000/favorites`. This will bring you a new page, which will call `/api/v1/list-musics` endpoint and get all of your favorite music.

## Add to favorites
When you are in a playlist, you will see an empty heart next to each title. You can add any music to your favorites by clicking on it. You will notice a confirmation message on the right of you screen, and the heart will now be filled with yellow.

On the technical aspect, when you click on this heart icon, the endpoint `/api/v1/add-bookmark` is called and adds the music you chose to your favorites.

## Remove from favorites
You have two ways to achieve this. You can either click on a filled heart, which will make it empty again, or you can go to the favorites page, click on the three dots of the music you want to remove, and then click on "Remove from bookmarks". In both cases, you will a confirmation message in the top right of you screen, and `/api/v1/remove-bookmark` will be called and do the necessary work.