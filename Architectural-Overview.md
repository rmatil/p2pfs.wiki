Architectural overview
======================


![p2pfs.png](https://bitbucket.org/repo/aA44GK/images/744782660-p2pfs.png)



## FSFileMonitor
The `FSFileMonitor` is responsible to monitor the filesystem for changes. It maintains a map of file paths to file contents and a corresponding counter. Each time a method on the filesystem is invoked, which changes any kind of data, the `FSFileMonitor` map is updated and the counter reset. The need of this monitor results in preventing the filesystem to write on each chunk to the DHT when calling `write`. As it is not possible to detect the last call to `write`, and these invocations are called fast after each other, we assume that after 2 seconds from the last modifying call, the file is complete and the `CompleteWriteEvent` gets dispatched.

Based on this counter, different events get dispatched:

* `BeforeWriteEvent`: Gets dispatched before any file gets possibly written to the DHT
* `BeforeCompleteWriteEvent`: Dispatched before the complete file gets written to the DHT
* `CompleteWriteEvent`: Dispatched to write the complete file to the DHT by an EventListener
* `AfterCompleteWriteEvent`: Dispatched after the complete file is written to the DHT
* `AfterWriteEvent`: Gets dispatched after any file was possibly written to the DHT

## EventDispatcher
This class maintains a list of EventListeners along with the event types they are registered to. Once a certain Event is dispatched, all EventListeners for this event are called and they get invoked one-by-one.
The order of invocation is the same as they were registered for the event.

## SyncFileEventListener
This listener is registered to the `AfterWriteEvent` and compares the local path segments with the one in the DHT. It first gets all missing paths and calls `P2PFS::create` for them. After this, all paths which are on the local disk but not in the DHT anymore are removed. 

## WriteFileEventListener
Is registered to the `CompleteWriteEvent`. Puts the file attached to the event into the DHT.

## P2PFS

This class represents the filesystem on a certain peer. It extends from the `FuseFilesystemAdapterFull` from FuseJna and its methods get invoked from FUSE. On creating a new instance of `FSFileMonitor` gets created in a new Thread. 

* `create`: Once this method is called, a new path element (Directory, File, Symlink) in the filesystem is created by invoking `mkfile` or `mkdir` (based on the filename). Additionally, the content of the newly written file is added to the `FSFileMonitor`, which resets the counter for calling a write of the file to the DHT.
* `open`: If the file was not accessed yet, it does not wasting any disk space and gets lazy loaded by this method. The decision to place this functionality here rather than in `read` is based on the fact, that read is multiple times called during an opening and `open` only once before the actual read to check for access permissions.
* `read`: The read method itself first checks if the requested file is still in the `FSFileMonitor` to prevent an access before the write is done. If it is not contained anymore, it requests the file content directly from the DHT.
* `write`: Appends the given content chunk to the the file and resets the counter in the `FSFileMonitor`.
* `symlink`: Creates a symlink and resets the counter in the `FSFileMonitor`.
* `unlink`: Removes the file in the DHT and all corresponding versions.

### Size

The size of the file system is proportional to the number of connected peers.