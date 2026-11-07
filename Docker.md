Docker Examples
---------------

MODEST can create Ubuntu Docker instances, list Docker containers, and delete instances. An instance
is an Ubuntu container kept running, so it can be managed like a VM. The Docker server side (building
an image that serves install files) is not finished.

Requirements
------------

- The `docker` command and a running Docker daemon. Docker Desktop, Colima or Homebrew's `docker` all
  work. MODEST checks this with `docker info` and stops with a message if it fails.
- Creating an instance pulls an image from Docker Hub, so the machine needs network access.

Create an Ubuntu instance
-------------------------

    ./modest.rb --action create --vm docker --os ubuntu --release 26.04.1 --name ubuntu26041

This runs `docker run` with an Ubuntu image for the requested release, kept running with
`sleep infinity`.

- `--os` is a short form of `--os-type`.
- Ubuntu tags such as `26.04.1` are not always published as Docker images. If the exact release is
  not published, the release line is used (for example `26.04`), and MODEST prints a warning saying so.

### Architecture

By default the image platform is the architecture of the host: `linux/arm64` on an Apple Silicon Mac,
or `linux/amd64` on an Intel machine. To choose another, give `--arch`:

    ./modest.rb --action create --vm docker --os ubuntu --release 26.04 --name ubuntu2604 --arch amd64

`amd64` and `x86_64` mean the same thing. On an Apple Silicon Mac, an `amd64` instance runs under
emulation, so it is slower than an `arm64` one.

### Existing instances

If an instance with the same name already exists, MODEST reports that and does not create another:

    Information:    Docker instance 'ubuntu2604' already exists

Use `--dryrun` to see the command without running it:

    ./modest.rb --dryrun --action create --vm docker --os ubuntu --release 26.04.1 --name ubuntu26041

List containers
---------------

    ./modest.rb --action list --vm docker

This runs `docker ps` and prints the running containers, and `docker image list` lists the images.

Delete an instance
------------------

    ./modest.rb --action delete --vm docker --name ubuntu26041

This runs `docker rm -f` on the instance, which removes the container. Use `--dryrun` to see the command
without running it.

Status
------

- Create has been run for real: `ubuntu26041` was created from `ubuntu:26.04` on an Apple Silicon Mac,
  and `docker exec` reports Ubuntu 26.04 with the host architecture.
- `--arch amd64` has been checked in dry-run only. A real create with `--arch amd64` has not been run.
- Listing has been run for real, and the list output is checked.
- Delete has been run for real: `ubuntu26041` was removed with `docker rm -f`, and a second delete reports
  that it does not exist.
- The Docker server side is not finished: the Dockerfile it generates is not valid, and it does not
  build an image.
