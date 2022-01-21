## Play/Pause button

When no music is played, you will see the play button. When a music is being played, you will see the pause button. Clicking on it will change the button and play/pause the music accordingly. 

- `@action pauseOrPlay()`
- `@computed playing`
- `@observable isPlaying`


## Previous/Next music buttons
These buttons enable you to play the next or previous music. Note that the previous music button works differently that the next one. In fact, if the current music has been playing for more than five seconds, it will go back to the beginning of the music. Otherwise, it will go to the previous one. These two buttons behave like the playlist never ends, meaning that if you click on the next button while listening to the last music of the playlist, it will play the first one. 

- `@action prevSong()` and `@action nextSong()`
- `@observable musicPlayingIndex`

## Clickable play bar
The play bar is located inside its own component `ProgressBar`. Whenever clicked, it will calculate at what percentage of its width it was clicked, and pass this information to the music player. It will translate this to a milliseconds value, and play the music from there.

- `@action changeTime(percentage)`

## Random order mode
If you click on this button, music will be played in a random order. It also won't play the same music twice, unless the loop playlist mode is activated, and that all previous music have already been played.

- `@action changeRandom()`
- `@computed random`
- `@observable isOrderRandom`

## Loop playlist/music button
If you click on the loop button one time, it will activate the playlist loop mode, meaning that will automatically go back to the first music after the last music has been played. By default, Louki stops playing after the last music of a playlist. If you click on the loop button one more time, you will notice a bubble with a "one" on it. This will activate the loop music mode, which means Louki will keep playing the current music.

- `@action changeRepeatMode()`
- `@computed repeat`
- `@observable repeatMode`


## Volume button
You can either click on the button to mute Louki (and click again to unmute it), or hover it, so that a slider appears, allowing you to adjust the volume.

- `@action muteUnMute()` and `@action setAudioLevel()`
- `@computed mute` and `@computed volume`
- `@observable mute` and `@observable volume`