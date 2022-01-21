## Improvements
Here is a non-exhaustive list of possible improvements:

- Add new languages (Louki has English and French)
- Improve the search algorithm (it's very basic)
- Parse more metadata from music files (right now it's only title, album and artist)
- Allow users to update the image of a playlist (currently, only the name and description can be updated)
- Allow users to edit music information (could be any metadata, change artist, album)
- Allow users to remove a single music from Louki (right now, you need to delete the folder path which contains the music, but that means that all music located inside will be removed from Louki)
- Add interesting statistics
- Improve image responsiveness
- Any UI improvement

## Advanced improvements

### Optimze playlist display
To optimize Louki's playlists, I started to implement <a href='https://github.com/bvaughn/react-window/'>react-window</a>. It's a great library that allows you to use components that only render visible elements within a scrollable container.

The problem here is that I pass the height to the `FixedSizeList` component this way: `height={ROW_SIZE * playlist.length}` which is... useless. This makes the `FixedSizeList` container the height of the playlist and as a result, this container is not scrollable, depriving us from the benefits of the library. 

I tried to use flex-box `flex-grow: 1` property, to have the playlist take the rest of the space, and then use a `ref` object to get the correct height and pass it to the `FixedSizeList` component, but the result was very shaky when scrolling down, everything seemed fine when scrolling up. I got the same result when I tried to use the `AutoSizer` component from <a href='https://github.com/bvaughn/react-virtualized'>react-virtualized</a>. You can check it out on <a href="https://github.com/juliensouki/Louki/tree/fix/LOU-2-set-container-height">this branch</a>.

I decided to leave it as it, in case someone ever wants to give a try since it does not seem to be causing any issues this anyway.

### Web scrap missing metadata

This is something I was thinking about doing but I never had the time. I think it would be interesting to automatically get information about the music, especially images. I was not able to find a source of information to reuse (looked for APIs, databases, tried a wikipedia parsing library...).