## Note
The project has a complex and complicated structure with many irregularities. At the moment, the purpose of this section is to describe the role of a particular file in the project for future restructuring and refactoring. The list may not be complete or accurate. The owner of the fork does not take any responsibility for the material described.

### Folder description
### Code and scripts
* **/components** - Web page components. Sorted into their folders and containing both HTML model and JS logic.
* **/js** - JS application scripts. Absolutely all application logic is concentrated in this folder. In the future, a separate wiki page will be created with a description of all the files and folders inside it.
* **/php** - PHP scripts for the site. The exact purpose is unknown and will be updated later.
* **/proxy16** - traffic proxy module. Formed as a separate module and is recommended to be separated from the project or included as a component in the application.

### Styles, images, sounds
* **/css** - style libraries and the project's own styles. A number of violations were noted when the libraries are rewritten by the project's own code, which makes it impossible to update third-party style libraries. In violation of logic, contains several images.
* **/images, /img** - contains images. It is recommended to merge the folders together.
* **/res** - images and icons for electron and cordova.
* **/sounds** - audio files for notifications. Project [ion.sound](http://ionden.com/a/plugins/ion.sound/en.html).

### Packer files
* **/cordova** - cordova plugins, options, cordova packaging files.
* **/build** - files for packing electron application.

### Other folders and files
* **/localization** - interface localizations in different languages.
* **/dcs** - data processing policy and agreement pages.
* **/assets/icons** - icons for the application. Used either in electron or cordova.
* **/chat** - packed chat component [pocketnetteam/bastyon-chat](https://github.com/pocketnetteam/bastyon-chat)
* **/peertube** - packed component [zanhesl/Peertube-Player](https://github.com/zanhesl/Peertube-Player)