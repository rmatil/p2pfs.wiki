Filename Conventions
====================

As the filesystem can only maintain the type of a path segment on the local disk and we did not introduce a value for the type of the file in the DHT, we build path segments based on their filename. The following conventions are assumed over the filenames of the path segments (dirs, files, symlinks):

## Directories
* If the segment does _not_ contain any dot
* If the segment _does_ contain a dot and the dot is the first character (hidden directory)

## Files
* If the segment _does_ contain a dot

## Symlink
* If the path stored in the DHT does not match the content key