Welcome to the platform-proxy wiki!

# AWS ECS Integration
## Container Instance Configuration

## Task Definitions
* Containers must specify a unique host name ending with `.weave.local`
* Containers can specify the port on which HTTP is served by adding a Docker label named `com.off-sync.platform.proxy.port`. The default port is 8080.

## Tasks
* Task must specify a group name starting with `com.off-sync.platform:` and followed by the name of the backend.