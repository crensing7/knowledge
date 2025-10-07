- void exit(60) 
```
int status

// exit with status code
```
- int read(0)
```
int fd
void *buf
size_t count

// read from fd to mem
```
- int write(1)
```
int fd
const void *buf
size_t count

// write to mem to fd
```
- int open(2) 
```
char *pathname
int flags
mode_t mode

// returns next available fd not currently in use
// subsequent syscalls use this fd to read/write
```
- int socket(41)
```
int domain
int type
int protocol 

AF_INET
SOCK_STREAM
IPPROTO_IP
// creates an endpoint for communication and returns an fd to endpoint
```
- int bind(49)
```
int sockfd
struct sockaddr *addr
socklen_t addrlen

// assigns the address specified by addr to the socket referred to by the fd
```
- int listen(50)
```
int sockfd
int backlog

// marks sockfd as a passive socket, used to accept incoming connection requests
```
- int accept(43)
```
int sockfd
struct sockaddr *addr
socklen_t *addrlen

// extracts first connection request on the queue
// creates a new connected socket
// returns a new fd referring to that socket
```
- fork(57)
```
// creates a new process by duplicating the calling process
// new process is child process
	- returned 0
// calling process is parent process
	- returned PID of child
```
- execve(59)
```
const char *filename
const char *const argv[] // argument vector
const char *const envp[] // pointer to environment variables
```
