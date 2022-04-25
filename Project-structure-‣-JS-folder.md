## Folders
* **/electron** - here is located some electron-only code.
* **/lib** - some specific scripts from project init.
* **/peertube** - peertube hooks folder.
* **/vendor** - as it goes from name of the folder, from project init it was created to keep static scripts created by other devs from whole world. Now, this is a folder with customized vendor code that is difficult to refactor. Custom code separation and refactoring recommended.

## Files
* **_map.js** - this is custom builder map. Contains some sort of mapping for custom builder. Mainly used on website release as it doesn't support require/import.
* **_modules.js** - compiled from sources. Purpose unknown.
* **app.js** - huge script with main logic. Very complicated structure. Description will be added soon.
* **effects.js** - functions related to JS animations.
* **electron-execute.js** - some sort of electron init script. Not use, so considered here as obsolete.
* **elnotifications.js** - electron script. Purpose unknown.
* **file-hash.js** - functions to get a `File` unique hash. Used in transcoding and resumable video upload.
* **functions.js** - huge file with helpers.
* **functionsfirst.js** - helpers that are needed on page start.
* **image-uploader.js** - peertube image uploader.
* **index.js** - main script? Not sure. Contains `app` object initializer, important thing in current code base.
* **kit.js** - used in Proxy16. Purpose unknown. Will be described soon.
* **localization.js** - localization functions and mappings.
* **logger.js** - looks like a script to log errors and crytical events occurred in application work.

Will be proceeded...