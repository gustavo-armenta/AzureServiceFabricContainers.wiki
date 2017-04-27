This info comes from watching the video: 
[What Have Namespaces Done for You Lately?](https://www.youtube.com/watch?v=MHv6cWjvQjM&index=9&t=1427s&list=PLkA60AVN3hh_nihZ1mh6cO3n-uMdF7UlV)

Namespaces
* Container has a root directory that is a leaf directory on host file system
* Container can mount a temporary file system to write files in memory. Files are not visible to host but can be leaked by reading /proc/pid/mounts
* Container has its own list of processes and it is visible to host
* Container has its own environment variables but can be leaked to host by reading /proc/pid/environ

CGroups
* Limit CPU usage
* Limit memory usage
* Limit number of processes
