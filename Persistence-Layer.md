Persistence
===========



![path-persistence.png](https://bitbucket.org/repo/aA44GK/images/108707251-path-persistence.png)

We store currently two different main elements in the DHT. On the first hand, it is the data of a file which always gets stored on the key generated of hashing its path (this leads also to consistency while overwriting, renaming, etc). But to allow a fast overview, which elements are saved already in the DHT (e.g. for the `SyncFileEventListener`) we store also the paths of the files. This information is stored on the location key (by us called `masterLocationKey` and configured [here](https://bitbucket.org/raccc/comsys_challenge_task/src/baa3c44d7fc466e239987df02fcdad177f0ab9e1/src/net/f4fs/config/Config.java?at=master#cl-71)). 


## Data Persistence

The persistence to the DHT is specified by `IPersistence`. This interface provides access to

* `getData`: Fetch data with given location key
* `getDataOfVersion`: Fetch data with a given location key and version key
* `putData`: Put data to given location key
* `removeData`: Remove data with given location key
* `removeDataOfVersion`: Remove data with given location key and version key

***Note***: Although this interface provides methods to use version keys it is currently not stable released to maintain the stored data using different versions. Because of that, all implementations just **ignore** the version key.

## Path Persistence

Additionally, a path persistence interface is specified in `IPathPersistence`. It provides access to store the path to a certain filesystem segment (dir, file, symlink). As per convention defined, the corresponding key of such a path is the hash for the same value (i.e. `Number160.createHash(<path>)` -> `path`). These paths are stored in the path `Config::getMasterLocationPathsKey()`. 
Each implementation of this interface provide the following methods:

* `getAllPaths`: Returns all paths currently stored for for the `masterLocationPathsKey`
* `getPath`: Returns the path as string for the given location key (which is the hash of the string, for example obtained by invoking `getAllPaths`)
* `putPath`: Put a new path for the given locationKey (must be the hash of the string value)
* `removePath`: Removes the path of the given location key
