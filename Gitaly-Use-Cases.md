# Git push over ssh
* git client connects to gitlab via ssh,
* sshd spawns gitlab-shell
* gitlab-shell parses original ssh command and make API call to /api/v4/internal
* API response with: 

* * gitaly address
* * gitaly authentication token
* * repository objects such as storage name, relative path
* *  callback information such as logial username GL_ID, logical project name GL_REPOSITORY)

* gitlab-shell uses this metadata to establish SSHReceivePack session
* gitaly spawn 'git receive-pack' in the right repository directory, with environment variables GL-ID and GL_REPOSITORY
* git-receive-pack receives git transport data from git client
* gitlab-shell reads from stdin, chunks data and forwards across gRPC connection
* gitaly server receives chunck and writes to stdin of git-receive-pack 