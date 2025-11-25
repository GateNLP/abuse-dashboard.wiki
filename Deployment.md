# Deploying the Dashboard

## Configuration Files


## Building and Running the Docker Container

The dashboard has been designed to be deployed as a Docker container. We do not currently publish images but assuming you have Docker installed then you can easily build an image using the correct tags etc. via Docker Compose with the command:

```
docker compose build
```

Once the image has been built then the dashboard can be brought up using the standard compose command

```
docker compose up -d
```
