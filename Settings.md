## Update username and picture
You can edit your username and your profile picture. The purpose is simply to display them on the top right of your screen and give you a personalized experience.

## Local storage
Louki uses local storage for its very basic statistics system. It's meant to be improved, with adding a lot more of interesting stats. Right know it's very basic, but it's in the code, as an implementation suggestion. For this, it uses the local storage, and that's why it asks for user authorization. This preference can be changed at any moment.

## Internet usage
During the playlist creation process, Louki provides a way to search for images on the web directly in music manager, thanks to <a href="https://www.pixabay.com">pixabay</a>. You can choose to allow or not this feature. If you would like to use this feature, follow the <a href='https://github.com/juliensouki/Louki/wiki/Local-setup#pixabay'>guide here</a>.

## Load music from a folder
Click on the "browse" folder and a modal will appear, allowing you to add an absolute path of the folder you want to import music from. When clicking on the "add folder" button, it will try to retrieve it, by calling `/api/v1/add-folder` endpoint. You will notice a notification in the top right corner of your screen, telling you if it succeeded or not. If it worked, all of the supported music inside of this folder will be loaded by Louki. You will find more information about how it works, in <a href='https://github.com/juliensouki/Louki/wiki/Server#loading-music'>this guide</a>.

## Unload music from a folder
Click on the "browse" folder and a modal will appear, with all existing folders imported. You can click on the trash can icon of the folder you want to unload, and the server will remove all existing music located inside and will stop watching for file changes. This is accomplished using `/api/v1/remove-folder` endpoint.

## Language
Louki currently supports two languages, English and French. Since the translation system is already setup, new languages can easily be added.

## Reset
This button erases all information stored by Louki, and will redirect you to the <a href='https://github.com/juliensouki/Louki/wiki/Setup-modal'>setup modal</a>. Note that all data will be lost, and Louki won't be able to get it back.