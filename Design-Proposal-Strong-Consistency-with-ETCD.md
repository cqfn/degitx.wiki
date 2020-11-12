# System Design in One Single Region Deployment

The frontend server will offer the same gRPC APIs that are fully compatible with Gitaly, to serve three different clients:
1. gitlab-shell
2. gitlab-workhorse
3. gitlab-web

In additional the three client above, a new client named ops web will be developed for the administration jobs and data analysis. 