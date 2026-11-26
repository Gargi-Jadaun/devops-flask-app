# DevOps Flask App

Small Flask app running in a Docker container, with a GitHub Actions workflow
that builds the image on every push.

## Build and run

    docker build -t myapp .
    docker run -d -p 5000:5000 --name myapp myapp

## Health check

    $ curl localhost:5000/health
    {"status":"ok"}
