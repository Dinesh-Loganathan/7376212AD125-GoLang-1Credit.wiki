## Open Docker Desktop and check the Docker engine statrts.
### To verify whether docker is installed and check the version of the docker

    Use `docker version` in cmd.

![docker_desktop](https://github.com/Dinesh-Loganathan/7376212AD125-GoLang-1Credit/assets/114507602/14df73e5-d02d-45fa-b065-bff0c544e39c)

  To list the docker images in the local system.

   `docker images`

![image](https://github.com/Dinesh-Loganathan/7376212AD125-GoLang-1Credit/assets/114507602/286eaeb2-486c-4b37-89f7-46ceed894a3d)

  To view the process status.

   `docker ps`

![image](https://github.com/Dinesh-Loganathan/7376212AD125-GoLang-1Credit/assets/114507602/8317a83f-17d1-4146-b8fb-733dcd29d98b)

  To pull the image in the docker

   `docker pull nginx`

![image](https://github.com/Dinesh-Loganathan/7376212AD125-GoLang-1Credit/assets/114507602/3f96c1d5-932f-4cfa-8fc2-ec2f53e22142)

   Use 'docker run -idt nginx' , in this -idt is a flag (where -i is interactive , 
                                                                -d is detach (doesn't block the terminal, run in background) , 
                                                                -t is tele type writing (TTY)).

  To run this command to create a interactive, detach and tty images.

   `docker run -idt nginx`

![image](https://github.com/Dinesh-Loganathan/7376212AD125-GoLang-1Credit/assets/114507602/4f2114dd-8a14-4e04-82c6-41d217b2f71e)

 To view the docker images and process system after creating docker image

![image](https://github.com/Dinesh-Loganathan/7376212AD125-GoLang-1Credit/assets/114507602/0b2485b6-647c-45ae-a29b-537fe057786e)

### Create a 'DockerFile' in VS code and use this code.
```

# Create build stage based on buster image
FROM golang:1.16-buster AS builder

# Create working directory under /app
WORKDIR /app

# Copy over all go config (go.mod, go.sum etc.)
COPY go.* ./

# Install any required modules
RUN go mod download

# Copy over Go source code
COPY *.go ./

# Run the Go build and output binary under hello_go_http
RUN go build -o /hello_go_http
            
# Make sure to expose the port the HTTP server is using
EXPOSE 8080

# Run the app binary when we run the container
ENTRYPOINT ["/hello_go_http"]
```
  To create a image dinesh554/7376212ad125
      
  dinesh554 - this ia username of my docker account.

   `docker build . -t dinesh554/7376212ad125`


![image](https://github.com/Dinesh-Loganathan/7376212AD125-GoLang-1Credit/assets/114507602/991f9b03-d4b7-43ad-a2dd-63a647997487)


  Now use 'docker images' to see whether the image is built or not.

![image](https://github.com/Dinesh-Loganathan/7376212AD125-GoLang-1Credit/assets/114507602/0b14bbe3-e4d4-499c-8410-d39e20ec27d6)


 The size of the image is very large so we cannot push the image

 So, we rename the old DockerFile as `DockerFile-old` and create a new `DockeFile`.

 In the new DockerFile write this code

```
FROM golang:1.16-buster AS builder

WORKDIR /app

COPY go.* ./

RUN go mod download

COPY *.go ./

RUN go build -o /hello_go_http
# Create a new release build stage
FROM gcr.io/distroless/base-debian10

# Set the working directory to the root directory path
WORKDIR /

# Copy over the binary built from the previous stage
COPY --from=builder /hello_go_http /hello_go_http

EXPOSE 8080

ENTRYPOINT ["/hello_go_http"]
```

  To create a image dinesh554/7376212ad125-manifest after the new DockerFile is created

   `docker build . -t dinesh554/7376212ad125-multistage`

![image](https://github.com/Dinesh-Loganathan/7376212AD125-GoLang-1Credit/assets/114507602/915c5b71-faf3-4de8-9c2b-cb376eb2fa3c)

 Now `use docker image` to check the size of the image.

![image](https://github.com/Dinesh-Loganathan/7376212AD125-GoLang-1Credit/assets/114507602/689b4c77-32e3-4137-98c8-6b324cc989f0)


 To push the docker image into DockerHub use this command

  `docker push dinesh554/7376212ad125-multistage`

![image](https://github.com/Dinesh-Loganathan/7376212AD125-GoLang-1Credit/assets/114507602/da080096-0ffe-4888-9ab5-762b671b0c78)


 The image is pushed in the DockerHub 

![image](https://github.com/Dinesh-Loganathan/7376212AD125-GoLang-1Credit/assets/114507602/e5673c84-d76e-4d1d-ac72-379a6d321c8f)
   