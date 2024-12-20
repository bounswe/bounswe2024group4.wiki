## System Requirements

We are using a 4 GB RAM 2 vCPU 80 GB disk space AMD machine on DigitalOcean, which is sufficient for the application to be run. While weaker machines can be enough for the application's regular operation, we found that the time necessary for frontend compilation significantly increases with a weaker machine, so we opted for this one.

## Docker installation

Follow [this guide](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04) to install Docker on a DigitalOcean machine. 

## Installing the app

Whole application can be run either with Docker compose or by running each component on its own. 

### Docker compose approach

1) Install `docker compose` by following [this guide](https://docs.docker.com/compose/install/linux/#install-using-the-repository).

2) 