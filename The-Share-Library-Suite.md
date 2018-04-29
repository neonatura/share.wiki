
<h4>Networking / IPC</h4>
Provides simplified standard socket processing in addition to a proprietary ESL (encoded stream layer) protocol for encryption communications.

A "peer tracking" interface provides the ability to keep track of peer connections based on their reliability.

The network routines are compatible with operating systems which can handle more than 64k socket buffer size and more than 1024 sockets per process.

The share library provides simulated block devices in order to stream file data between multiple endpoints. Permissions allow control of whether the stream is readable, writeable, or executable. 

The share library supports POSIX style share memory mapping, message queues, and memory mapped files. The mapped files may preside on a local file system or a shared file.

<h4>Memory Handling</h4>
A full set of SHA, ECDSA, and other encryption methods are supplied. Binary encoding methods are also provided for base32, base58, base64, and more. See the shalg utility program for example usage.

Hierarchial objects storage methods for B-Tree, JSON, SHZ (share compression), common zlib, and more is provided.

Integrated support for big numbers is provided using the libshare proprietary method or the standard MPI functionality.

Memory buffers and pools are provided for dynamic storage.

<h4>File-system</h4>
A proprietary embedded file-system is provided which includes extended attributes such as milli-second precision, multiple computer file-sharing, file compression, file encryption, sqlite databases, source code revision history, and more.

The share library introduces a flexible approach to inter-process communication by combining a shared memory map with a versioned file system.

The sharefs file system utilitizes the operating system file cache in order to simulate a shared memory segment. 

File data is saved persistently with access rights based on the peer reading or writing the file. Several version of the same file may exist, and based on the trust level with another sharefs peer multiple copies of the same file may exist.

The structure of the file system is designed in order to allow for multiple hierarchies simutaneously. The file system contains "meta file" definitions which allow for a program dynamically interpret how to handle file data. 

<h4>System/Process</h4>
A proprietary set of certification routines are provided which are compatible with the X509 standard.

A PAM (password authentication module) with extended validation (such as 2fa) and remote access support.

The ability to manage and communicate with a set of spawned processes.

A package manager which supports light-weight DRM using the libshare certification module.

A message queue IPC communication interface is provided which has optimized delivery speeds and larger than typical payload allowances. 

Geodetic manipulation routines including a pre-supplied database of over one-million common locations. 

A simplified buffered logging with severity level filter is provided.

