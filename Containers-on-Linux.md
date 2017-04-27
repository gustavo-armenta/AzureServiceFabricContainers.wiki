This info comes from watching the video: 
[What Have Namespaces Done for You Lately?](https://www.youtube.com/watch?v=MHv6cWjvQjM&index=9&t=1427s&list=PLkA60AVN3hh_nihZ1mh6cO3n-uMdF7UlV)

Namespaces
* Container has a root directory that is a leaf directory on host file system
* Container has its own list of processes
* Container can mount a temp filesystem to write files in memory. Those files are not visible to host.
* Container has its own environment variables but can be leaked to host by reading /proc/pid/environ

CGroups
* 