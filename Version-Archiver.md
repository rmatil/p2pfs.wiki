Version Archiver and Conflict Resolution Strategy
================================================

Each time a file is updated (through FSFileMonitor), a new version of it will be stored. Each of these versions (currently a maximum of 5 is defined) are written to a hidden directory, following the following naming conventions:

* `.<filename>_<fileExtension>` for the hidden directory
* `.<filename>_<fileExtension>_<yyyy-MM-dd-HHmmss>.<fileExtension>` for the version file

_Note:_ Currently, the version archiver gets only called while unlinking a certain path segment (dir, file, symlink) to remove all versions of it and while writing the whole file in `WriteFileEventListener`.