## API Design
Gitaliy expose high-level Git operations, not low-level Git object/ref storage lookups.

Reasons:
- GitLab requests should use as few Gitaly gRPC calls as possible.
- Defining new gRPC calls is cheap. It is better to define a new 'high level' gRPC call and save gRPC round trips than to chain / combine 'low level' gRPC calls.
- Many interesting Git operations involve an unbounded number of Git object lookups. For example, the number of Git object lookups needed to generate a diff depends on the number of changed files and how deep those files are in the repository directory structure. It is not feasible to make each of those Git object lookups a remote procedure call.

## API Implementation
Gitaly intentionally isolates Git queries in individual processes. So it doesn't use a Git library like [git2go](https://github.com/libgit2/git2go) or [go-git](https://github.com/src-d/go-git)

Reason:

> We could (and may) use Git libraries to make custom query executables but we seem to get by well enough with regular `git`.

see all Gitaly design decisions [here](https://gitlab.com/gitlab-org/gitaly/-/blob/master/doc/DESIGN.md#decisions)

However with [commit](https://gitlab.com/gitlab-org/gitaly/-/commit/a062f17c598c7bd91a44e480e2bc79883bc0917d) Gitaly has new gitaly-git2go command under /cmd/gitaly-git2go directory.
According to its commit message It doesn't do much except demonstrating it's possible to link against Git2Go and its bundled lbigit2 static archive and use its functionality. At a later point, this is going to be the entrypoint for any Git functionality that we want to implement via Git2Go.
Nowdays Gitaly still doesn't use git2go.

### Example:

Let's consider CommitDiff RPC from [/proto/diff.proto](https://gitlab.com/gitlab-org/gitaly/-/blob/master/proto/diff.proto)

```
rpc CommitDiff(CommitDiffRequest) returns (stream CommitDiffResponse) {
    option (op_type) = {
      op: ACCESSOR
    };
  }

```
Go implementation for CommitDiff RPC is in [internal/gitaly/service/diff/commit.go](https://gitlab.com/gitlab-org/gitaly/-/blob/master/internal/gitaly/service/diff/commit.go#L21) You can dive in code, but long story short, it execute Git queries via Go SDK Package os/exec and then parse output with a self-made parse function.
os/exec has good documentation and examples, please check it [here](https://golang.org/pkg/os/exec/).