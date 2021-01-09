### Images

We have Docker images published into:
- https://hub.docker.com/u/everco
- https://github.com/orgs/ever-co/packages

To build such images on each release (push to `master` branch), we are using relevant [Github Action](https://github.com/ever-co/gauzy/blob/develop/.github/workflows/docker.yml).

### Using local images
Run `docker-compose up -d --build` to build the Docker images and run in detached mode(`-d`).

### Using latest images from GitHub Releases
Run `docker-compose -f docker-compose.demo.yaml up -d` to use the latest image from GitHub. You may have to run `docker-compose -f docker-compose.demo.yaml pull` to update your images.

### Configuration Notes

Currently, you need to setup a `.env` file containing all the necessary environment variables. You can use the existing `.env.sample`.
Set up `.env` using `cp .env.sample .env`.
