# About MooseFS

**MooseFS** is a file system service with high fault tolerance that makes data stored across multiple servers accessible on one system, minimizing clutter. **MooseFS** uses a server hierarchy to function. These parts being:

### The Master Server(s)
The Master server is responsible for managing where files are stored, who and how they can be accessed, storing metadata for each file and client requests. 

### The Chunk Servers
The chunk servers are in charge of storing file data and synchronizing it among themselves. In order to enact fault tolerance, each server uses a portion of data that is shared amongst the entire file system. This ensures that if one of the servers loses data on the file, the other servers already have data for it.

### The Metalogger Server
This can be set up in your master server/servers and is in charge of storing metadata and periodically downloading the main metadata file.

### The Clients
These are any number of machines that are properly setup with MooseFS and are able to communicate with the managing server.

## How Does it Work?
MooseFS works by having the OSs kernel transfer all file operations to the FUSE (Filesystem in Userspace), which communicates with the mfsmount process. 

The mfsmount process communicates with the managing server whenever a process such as the following is executed:
* Creating files
* Deleting files
* Reading directories
* Reading and changing attributes
* Changing file sizes

## Features of MooseFS that Set it Apart
* High reliability – files are stored in several copies on separate servers. The number of copies is a configurable parameter, even per each file
* No Single Point of Failure – all hardware and software components may be redundant
* Parallel data operations – many clients can access many files concurrently
* Capacity can be dynamically expanded by simply adding new servers/disks on the fly
* Retired hardware may be removed on the fly
* Deleted files are retained for a configurable period of time (a file system level "trash bin")
* Coherent, "atomic" snapshots of files, even while the files are being written/accessed
* Access to the file system can be limited based on IP address and/or password (similarly as in NFS)
* Data tiering – supports different storage policies for different files/directories in Storage Classes mechanism
* Per-directory, "project" quotas – configurable per RAW space, usable space, number of inodes with hard and soft quotas support
* Apart from file system storage, MooseFS also provides block storage (mfsbdev)
* Efficient, pure C implementation
* Ethernet support



