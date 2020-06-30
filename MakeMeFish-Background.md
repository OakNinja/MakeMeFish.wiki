# <img src="https://github.com/OakNinja/MakeMeFish/raw/master/docs/logo.png" width="350" title="MakeMeFish Logo">


_Makefiles_ is super useful to create cross platform, flexible, and language agnostic operations. However, in projects with more than just a handful of make targets, or with really verbose targets, it's really hard to know what make targets to run, even if you know what to look for. Using grep or just cat'ing the whole file is time consuming.

**MakeMeFish solves the biggest usability problem with Makefiles** by making it quick and easy to list all the make targets without any clutter, and provides type ahead to make it easy to find what you are looking for without the requirement of reading the whole Makefile.

Just type `mm` in the current working directory, and if there is a Makefile present in the directory, MakeMeFish parses the file, puts all the make targets in a list, and displays them with an fzf powered interface. Pure targets show a preview upon selection. Targets is sorted alphabetically within three sections - pure targets, file / path targets, and lastly generated targets.

The goal of MakeMeFish is to solve the UX problem of Makefiles, and I believe it does!