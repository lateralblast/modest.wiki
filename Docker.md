Docker Examples
---------------

MODEST has basic Docker support. It can list Docker containers and manage Docker client instances.
The Docker server side (building an image that serves install files) is not finished, so this page
covers only the client commands.

Requirements
------------

- Docker: on macOS, Docker Desktop installed at `/Applications/Docker.app`. The tool stops with a
  message if it is missing when creating a client.
- Client creation and deletion use `docker-machine`. That tool is deprecated and is not installed
  by MODEST, so these commands fail unless you install it yourself.

List containers
---------------

    ./modest.rb --action list --vm docker

This runs `docker ps` and prints the running containers when `--verbose` is given:

    ./modest.rb --verbose --action list --vm docker

Create a client
---------------

    ./modest.rb --action create --vm docker --name dockervm01

This runs `docker-machine create` for the client. Use `--dryrun` to see the steps without
changing anything:

    ./modest.rb --dryrun --action create --vm docker --name dockervm01

Delete a client
---------------

    ./modest.rb --action delete --vm docker --name dockervm01

This runs `docker-machine rm --force` for the client. It needs `docker-machine`, as above.

Status
------

- Listing containers has been run in dry-run only, and the output formatting has been checked with
  stubbed `docker ps` output.
- Creating and deleting clients has been checked in dry-run only. `docker-machine` is not installed
  on the machine used for testing, so a real create or delete has not been run.
- The Docker server side is not finished: the Dockerfile it generates is not valid, and it does
  not build an image.
