# About MooseFS
![image](https://github.com/HarryNChamp/MooseFS-Documentation/assets/112408779/6cc266f0-2474-464c-969c-f72b9997aeed)

**MooseFS** is a file system service with high fault tolerance that makes data stored across multiple servers accessible on one system, minimizing clutter. 
It was initially released on May 30th, 2008
**MooseFS** supports these OSs:

Ubuntu 16/18/20/22

Debian 8/9/10/11

RHEL/CentOS 7/8/9 

FreeBSD 11/12/13

macOS 10.11+ 

### MooseFS' Functionality
![image](https://github.com/HarryNChamp/MooseFS-Documentation/assets/112408779/0da5a296-4069-4ac9-9bac-d569402576b9)

There are three base packages that are **needed** in order for MooseFS to function, those being:
* `moosefs-master`
* `moosefs-chunkserver`
* `moosefs-client`

**MooseFS** uses a server hierarchy to function. These parts being:

### The Master Server(s)
The Master server is responsible for managing where files are stored, who can access them and how they can be accessed, storing metadata for each file and client requests. 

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
* Files are stored in several copies on separate servers with the number of copies being a configurable parameter
* All hardware and software components may be redundant
* Many clients can access many files concurrently
* New servers/disks are able to be added on the fly
* Deleted files are retained for a configurable period of time
* Snapshots of files can be taken even while they being written/read
* Wide variety of security options
* Supports different storage policies for different files/directories
* Per-directory, "project" quotas
* Provides block storage
* Ethernet support

**Pros**
* Flexible
* High Performance
* _Mostly_ free

**Cons**
* Dependent on DNS
* No GUI
* Doesn't support Windows unless you pay up







