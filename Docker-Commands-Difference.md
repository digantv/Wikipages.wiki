### Docker Image Save vs Docker Container Export

| Command Pair               | Docker Image Save                | Docker Container Export         |
|----------------------------|---------------------------------|---------------------------------|
| **Description**            | Saves Docker images as tar archives. | Creates a tarball of a container's filesystem. |
| **Command Example**        | `docker image save -o image.tar image_name` | `docker container export -o container.tar container_id` |
| **Use Case**               | Useful for backing up Docker images and transferring them between environments. | Useful for sharing a container's filesystem snapshot without Docker-specific metadata. |
| **Additional Notes**       | Preserves all image layers and metadata intact. | Exports only the filesystem contents, excluding Docker runtime configuration. |


### Docker Image Rm vs Docker Image Prune

| Command Pair               | Docker Image Rm                  | Docker Image Prune              |
|----------------------------|---------------------------------|---------------------------------|
| **Description**            | Deletes specific Docker images from the local machine. | Cleans up unused Docker images. |
| **Command Example**        | `docker image rm image_name`     | `docker image prune`            |
| **Use Case**               | Used to remove Docker images by their names or IDs. | Automatically removes dangling (untagged) images and optionally unused ones to free up disk space. |
| **Additional Notes**       | Requires explicit specification of image names or IDs. | Helps in maintaining a clean Docker environment by reclaiming disk space occupied by unused images. |

### Docker Container Stop vs Docker Container Kill

| Command Pair               | Docker Container Stop            | Docker Container Kill           |
|----------------------------|---------------------------------|---------------------------------|
| **Description**            | Gracefully stops a running container. | Forces a container to stop immediately. |
| **Command Example**        | `docker container stop container_id` | `docker container kill container_id` |
| **Use Case**               | Allows the container to shut down gracefully, allowing processes to clean up. | Terminates the container abruptly, useful when immediate termination is necessary. |
| **Additional Notes**       | Sends a `SIGTERM` signal to the container's main process. | Sends a `SIGKILL` signal to forcefully terminate all processes in the container. |


### Docker Container Pause vs Docker Container Stop

| Command Pair               | Docker Container Pause           | Docker Container Stop           |
|----------------------------|---------------------------------|---------------------------------|
| **Description**            | Pauses all processes within a running container. | Stops a running container.      |
| **Command Example**        | `docker container pause container_id` | `docker container stop container_id` |
| **Use Case**               | Temporarily suspends container processes without terminating them. | Halts all container processes, allowing for further management or cleanup. |
| **Additional Notes**       | Container remains in a paused state until resumed or stopped. | Initiates a graceful shutdown by first sending a `SIGTERM` signal. |


### Docker Container Unpause vs Docker Container Start

| Command Pair               | Docker Container Unpause         | Docker Container Start          |
|----------------------------|---------------------------------|---------------------------------|
| **Description**            | Resumes execution of processes within a paused container. | Starts a stopped container.     |
| **Command Example**        | `docker container unpause container_id` | `docker container start container_id` |
| **Use Case**               | Restores normal operation of a paused container's processes. | Launches a container's main process(es) to initiate its execution. |
| **Additional Notes**       | Requires the container to be in a paused state beforehand. | Can be used to restart a previously stopped container with its previous state intact. |
