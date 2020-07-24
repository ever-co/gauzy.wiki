Currently, you need to setup a `.env` file containing all the necessary environmental variables. You can use the existing `.env.sample`.
Set up `.env` using `cp .env.sample .env`.


### Using local images
Run `docker-compose up -d --build` to build the Docker images and run in detached mode(`-d`).

### Using latest images from GitHub Releases
Run `docker-compose -f docker-compose.demo.yaml up -d` to use the latest image from GitHub. You may have to run `docker-compose -f docker-compose.demo.yaml pull` to update your images.