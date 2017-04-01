# AWS ECS Integration
## Container Instance Configuration
* Container instances must use Weave to enable multi-host networking and DNS resolving using the container host name.

## Task Definitions
* Containers must specify a unique host name ending with `.weave.local`
* Containers can specify the port on which HTTP is served by adding a Docker label named `com.off-sync.platform.proxy.port`. The default port is 8080.

## Tasks
* Task must specify a group name starting with `com.off-sync.platform.proxy.backend:` and followed by the name of the backend.