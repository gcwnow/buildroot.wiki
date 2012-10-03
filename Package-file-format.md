# Structure of the package
## Requirements
Base requirements:
* Package installation must be possible without an internet connection to the device
* Package installation should be quick and simple for end users
* Developers must have a quick and easy way to test packages that are in development
* Run-time performance must be good enough

To satisfy the offline installation requirement:
* A package must be easy to transfer: one file per package
* A package must be self-contained: no inter-package dependencies

To satisfy the end user installation requirement:
* No unpack step necessary: package file has to be mountable

To satisfy the development requirement:
* A plain directory with the same structure as a mounted package should also be accepted by the launcher

The run-time performance of a proposed solution should be benchmarked versus the performance of a plain directory. We can accept a small performance drop for the sake of convenience, but not a large drop.

## ZIP based file format
### Advantages:
* Very easy to use; a lot of libraries already exist
* Packages can be created with widely available tools
* ZLIB based compression
* Can be mounted with FUSE

### Drawbacks:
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
* Packages can only be created with dedicated tools

## Custom package format
We could use a ZIP or SquashFS file with a header that contains a "magic" code as well as the meta-data for fast access. However, those images would not be mountable directly.

# File type detection
Windows doesn't look at file contents to determine the type, it looks only at the file name extension. So we can create our own type for Windows by just enforcing a naming convention. I'm not sure what OS X and graphical file managers on Linux/BSD use; I think a combination of file name extension and file contents.

Note that the "magic" file type detection system can tell apart OpenDocument files from plain ZIP files. It seems to do so by looking for an uncompressed file named "mimetype" at the start of the archive. We could do the same trick if we pick ZIP files; it might be possible for SquashFS as well but I don't know what that format looks like inside.

# The meta-data
The meta-data is structured using the .desktop file format.
* **Name**: the title of the app on the menu.
* **Category**: the app will be displayed on the selected category of the menu.
* **Icon**: defines the name of the PNG that should be used for that application. The PNG file is first searched on the user local directory, then on the root of the package, then on the system directory.
* **Exec**: the command to execute the program.
* **Terminal**: tell the menu to launch the app in a framebuffer console if enabled.
* **MimeType**: Semicolon-separated list of MIME types the emulator / application can open. If no "MimeType" parameter is provided, the application is started without any file.
* **StartupNotify**: if enabled, the menu should notify the user that the app is being launched (ie. with a loading screen).

## Additional parameters
* **X-OD-Emulated-Hardware**: lowercase name of the emulated console, eg. "snes". This may be useful to deduce the path to ROM files.
* **X-OD-Use-FPU**: can be used to know if the app will run on A320. Also, this can allow us to power down the FPU at runtime if not needed.