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

