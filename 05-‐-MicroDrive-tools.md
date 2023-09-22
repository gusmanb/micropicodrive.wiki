# The tools

As part of the mpd development a tool to manipulate MDV images has also been created.
<img src="https://github.com/gusmanb/micropicodrive/assets/4086913/7dae3caa-7f83-4057-911d-d30bc8d3b9ef" width="50%" height="50%" />

With the tools you can create new images, import ZIP files (it supports the QL format with extended attributes for data space), MDV files, add/remove/rename files in a cartridge, export files from cartridges and so on.

# File menu

![imagen](https://github.com/gusmanb/micropicodrive/assets/4086913/502980dc-8414-485e-b604-b82ff4057c3a)

* Import ZIP/MDV
  - Imports a ZIP or MDV image into the current cartridge image or replaces the content of the current image (it asks what to do when the file is selected),.

* Add file
  - Adds a file to the current image.
* Remove file
  - Removes the selected file from the current image
* Rename file
  - Renames the selected file in the image
* Set executable
  - Flags (or removes the flag) as an executable a file. When it is flagged it will also ask for the data space of the file.

* Export file
  - Exports the selected file from the image to your computer
* Save cartridge
  - Saves the current cartridge to your computer

* Quit
  - Closes the application

# Tools menu

![imagen](https://github.com/gusmanb/micropicodrive/assets/4086913/90d399d6-dab3-46a0-bf33-db15bd54e72f)

* Fix drive name
  - Searches in the files for drive names like 'flpx_' 'dskx_' and replaces them with 'mdvx_'
* Batch convert
  - Converts automatically the selected files to MDV images. It can also fix drive names in the images automatically.