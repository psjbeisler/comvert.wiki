# Comvert User Guide

## Defaults

By default Comvert will convert all .CBR files to .CBZ, if ran without any switches.

By default Comvert will write 1 log file in the working directory:

1) suspicious_files.txt - Files that are named like scan credits, but might not be

## Switches

There are several switches to help get the most out of Comvert:

 ` -s [ source directory ]`

  `-i [ input file type {cbr,cbz,cbt,cb7} ]`

  `-o [ output file type {cbz,cbt,cb7} ]`

      7-Zip doesn't support .rar ouput

### Extras

While working with archives Comvert will also search for junk files we don't need and remove them.

1) Removes Thumbs.db

2) Removes .DS_Store