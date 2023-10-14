This page outlines the functioning of the Docker features implemented.


# Introduction


## Docker

### Run

With arguments

```sh
docker build -t your_image_name \
             --build-arg BUILD_IMAGE=<image> \
             --build-arg USER_NAME=<user> \
             --build-arg APP_WORKDIR=<workdirectory> .
```

| Parameter         | Description                                                                                                           |
|-------------------|-----------------------------------------------------------------------------------------------------------------------|
| `<image>`         | Refers to the base image to be used for the build step. For this API, the base image is "mcr.microsoft.com/dotnet/sdk:7.0," which contains the .NET Core SDK. |
| `<user>`          | The non-root user that will execute the instructions contained in the Dockerfile. [Docker official documentation about user](https://docs.docker.com/engine/security/rootless/) |
| `<workdirectory>` | The working directory in which commands listed in the Dockerfile will be executed.                                  |

 
## Docker-Compose

