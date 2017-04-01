# AWS ECS Integration
## Container Instance Configuration
* Container instances must use Weave to enable multi-host networking and DNS resolving using the container host name.

## Task Definitions
* Within a Task Definition one of the containers will be used as the server for the backend.
* This container must:
  * Have the name `server`;
  * Specify a unique host name ending with `.weave.local`;
  * Specify the port on which the server is listening by adding a Docker label named `com.off-sync.platform.proxy.port`. The default port used when this label is not present is 8080.

## Tasks
* Task must specify a group name starting with `com.off-sync.platform.proxy.backend:` and followed by the name of the backend.