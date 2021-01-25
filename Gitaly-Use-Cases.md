# Git push over ssh
## per session
* git client connects to gitlab via ssh,
* sshd spawns gitlab-shell
* gitlab-shell parses original ssh command and make API call to /api/v4/internal
* API response with: 
  * gitaly address
  * gitaly authentication token
  * repository objects such as storage name, relative path
  *  callback information such as logial username GL_ID, logical project name GL_REPOSITORY)
* gitlab-shell uses this metadata to establish SSHReceivePack session
* gitaly spawn 'git receive-pack' in the right repository directory, with environment variables GL-ID and GL_REPOSITORY

## git session 
* git client send git pack data
* ssh client ships to ssh server
* ssh server copies to stdin of gitlab-shell
* gitlab-shell packages data into protobuf message 
* protobuf message goes across gRPC connection to gitaly 
* gitaly server receives chunk and writes to stdin of git-receive-pack
* at the same tie, git-receive-pack on server prints status information to stderr and stdout 
* status information get proxied back all the way to git client 

* git-receive-pack receives git transport data from git client
* gitlab-shell reads from stdin, chunks data and forwards across gRPC connection
* gitaly server receives chunck and writes to stdin of git-receive-pack 

# after pack data is sent
* git-receive-pack tries to update refs
* hooks run
* hooks make pre-receive checks (g.g. to block force push, for protected branches, ...) 
  * make HTTP callback request to rails
* on success, git-receive pack prints some messages and exit with 0
* gitlab-shall exits with 0
* git client knows push is done