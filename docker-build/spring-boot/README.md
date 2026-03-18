# Checkpoint and Restore during Docker Build

In this example we will create a container image that will include the CRaC image; rather than starting the application from scratch the container would resume from checkpoint.

```sh
docker build -t azul-crac-example:docker-spring-boot -f docker-build/spring-boot/Dockerfile .
```

Now you can run the image:

```sh
docker run -it --name crac-app --rm azul-crac-example:docker-spring-boot
```

The process won't react to SIGINT (Ctrl+C), therefore to stop the application open another terminal and run

```sh
docker kill crac-app
```
