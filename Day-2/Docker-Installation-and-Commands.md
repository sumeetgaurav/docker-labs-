# Docker Installation & Docker Commands

## Installation (Amazon Linux / RHEL-based)

| #   | Command                             | Usage / Explanation                                                                             |
| --- | ------------------------------------ | ------------------------------------------------------------------------------------------------ |
| 1   | `yum update -y`                      | Updates all installed packages on the system (Amazon Linux/RHEL-based) to their latest versions. |
| 2   | `sudo dnf install -y docker`         | Installs the Docker package using the dnf package manager, auto-confirming prompts.              |
| 3   | `sudo systemctl enable --now docker` | Enables Docker to start on boot AND starts the Docker service immediately.                       |
| 4   | `docker --version`                   | Prints the installed Docker version.                                                             |

## Installation (Ubuntu / Debian-based)

| #   | Command                             | Usage / Explanation                                                                           |
| --- | ------------------------------------ | ------------------------------------------------------------------------------------------------ |
| 1   | `sudo apt update -y`                 | Updates the list of available packages on the system (Ubuntu/Debian-based) to their latest versions. |
| 2   | `sudo apt install -y docker.io`      | Installs the Docker package using the apt package manager, auto-confirming prompts.              |
| 3   | `sudo systemctl enable --now docker` | Enables Docker to start on boot AND starts the Docker service immediately.                       |
| 4   | `docker --version`                   | Prints the installed Docker version.                                                             |

## Docker Commands

| #   | Command                                           | Usage / Explanation                                                                                                           |
| --- | --------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| 1   | `docker images`                                     | Lists all Docker images stored locally.                                                                                           |
| 2   | `docker ps`                                         | Lists currently running containers.                                                                                               |
| 3   | `docker ps -a`                                      | Lists all containers, including stopped ones.                                                                                     |
| 4   | `docker search amazonlinux`                         | Searches Docker Hub for images matching "amazonlinux".                                                                            |
| 5   | `docker pull amazonlinux`                           | Downloads the amazonlinux image from Docker Hub to the local machine.                                                             |
| 6   | `docker run -it --name container1 amazonlinux`      | Creates and starts a new container named `container1` from the amazonlinux image in interactive mode (`-i`) with a terminal (`-t`). |
| 7   | `docker stop container1`                            | Gracefully stops the running container `container1`.                                                                              |
| 8   | `docker start container1`                           | Starts an existing (stopped) container `container1`.                                                                              |
| 9   | `docker pull ubuntu`                                | Downloads the ubuntu image from Docker Hub.                                                                                        |
| 10  | `docker run -it -d --name container2 ubuntu`        | Creates and starts `container2` from ubuntu in detached mode (`-d`), running in the background.                                   |
| 11  | `docker attach 0bc023974388`                        | Attaches the terminal to the running container's main process (by container ID), letting you interact with its primary process directly. |
| 12  | `docker exec -it 0bc023974388 /bin/bash`            | Opens an interactive bash shell inside the running container (by ID) without affecting its main process.                         |
| 13  | `docker pause 0bc023974388`                         | Freezes (suspends) all processes inside the specified container.                                                                  |
| 14  | `docker exec -it container2 /bin/bash`              | Opens an interactive bash shell inside `container2` (by name).                                                                     |
| 15  | `docker unpause container2`                         | Resumes a previously paused container.                                                                                            |
| 16  | `docker inspect container2`                         | Shows detailed low-level configuration/metadata (JSON) about the container (network, mounts, state, etc.).                       |
| 17  | `docker kill container2`                            | Forcefully and immediately stops the container (sends SIGKILL, unlike the graceful stop).                                        |
| 18  | `docker rm container1`                              | Removes a stopped container. Fails if the container is still running.                                                             |
| 19  | `docker rm container2`                              | Removes the stopped container `container2`.                                                                                       |
| 20  | `docker rm -f container1`                           | Forcefully removes a container even if it's currently running (`-f` = force).                                                     |
| 21  | `docker rmi amazonlinux`                            | Removes the amazonlinux image from local storage.                                                                                 |
| 22  | `docker rmi ubuntu`                                 | Removes the ubuntu image from local storage.                                                                                      |
| 23  | `docker top container1`                             | Displays the running processes inside a container (like Linux `top`).                                                             |
| 24  | `docker stats container1`                           | Shows a live stream of resource usage (CPU, memory, network, I/O) for the container.                                              |
| 25  | `docker system prune -a`                            | Removes all unused data: stopped containers, unused networks, dangling and unused images, and build cache - to free up disk space. |
| 26  | `docker stop -t 30 container1`                      | Stops the container, waiting up to 30 seconds before force-killing it (`-t` = timeout).                                           |
| 27  | `docker rename container1 container001`             | Renames an existing container from `container1` to `container001`.                                                                |
| 28  | `docker image prune`                                | Removes unused/dangling images (images not referenced by any container) to free up space.                                        |
| 29  | `docker kill $(docker ps -aq)`                      | Kills all containers at once - `docker ps -aq` lists all container IDs, which are passed as arguments to kill.                    |
| 30  | `docker rmi -f $(docker images -q)`                 | Force-removes all local images - `docker images -q` lists all image IDs.                                                          |
| 31  | `docker run -itd --name linux-container amazonlinux`| Creates and runs a container named `linux-container` from amazonlinux, combining interactive + TTY + detached flags in one.       |

## Keyboard Shortcuts (not Docker commands)

| Shortcut             | Usage                                                                                                    |
| --------------------- | ----------------------------------------------------------------------------------------------------------- |
| `Ctrl+P` then `Ctrl+Q` | Detaches from a container's terminal without stopping it - the container keeps running in the background. |
| `Ctrl+D`               | Exits the container's shell - but if it's the main process (PID 1), this stops/kills the container. NOT RECOMMENDED for exec sessions. |
