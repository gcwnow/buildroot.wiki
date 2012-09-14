# Structure of the package
## Requirements
* Has to be mountable
* Must provide a good enough performance

## ZIP based file format
### Advantages:
* Very easy to use; a lot of libraries already exist
* Packages can be created on windows
* ZLIB based compression
* Can be mounted with FUSE

### Drawbacks:
* No "magic": packages will be recognized as ZIP
* Unable to seek contained files

### Storage of meta-data:
1. The meta-data could be stored as a single file on the top directory of the ZIP file. However, in that case there is no quick way to retrieve the meta-data file out of a ZIP file without reading all filenames until found.
2. The meta-data could be stored as plain text in the comment section of the ZIP file. That permits a very fast access to the meta-data, but is not very standard.

## SquashFS based format
### Advantages:
* Designed for ROM images
* ZLIB and LZO compression
* Can be mounted without FUSE
* Very good performance
* Possible to seek in contained files

### Drawbacks:
* No existing library to read SquashFS images
* Packages can only be created on Linux
* No "magic": packages will be recognized as SquashFS images

## Custom package format
We could use a ZIP or SquashFS file with a header that contains a "magic" code as well as the meta-data for fast access. However, those images would not be mountable directly.

# The meta-data
The meta-data is structured using the .desktop file format.
* **Name**: the title of the app on the menu.
* **Category**: the app will be displayed on the selected category of the menu.
* **Icon**: defines the name of the PNG that should be used for that application. The PNG file is first searched on the user local directory, then on the root of the package, then on the system directory.
* **Exec**: the command to execute the program.
* **Terminal**: tell the menu to launch the app in a framebuffer console if enabled.
* **MimeType**: Semicolon-separated list of MIME types the emulator / application can open. If no "MimeType" parameter is provided, the application is started without any file.

## Additional parameters
* **X-OD-Emulated-Hardware**: lowercase name of the emulated console, eg. "snes". This may be useful to deduce the path to ROM files.
* **X-OD-Use-FPU**: can be used to know if the app will run on A320. Also, this can allow us to power down the FPU at runtime if not needed.