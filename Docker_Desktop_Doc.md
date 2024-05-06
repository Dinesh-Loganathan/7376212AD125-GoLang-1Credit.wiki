## Open Docker Desktop and check the Docker engine statrts.
### To verify whether docker is installed and check the version of the docker

    Use 'docker version' in cmd.

![docker_desktop](https://github.com/Dinesh-Loganathan/7376212AD125-GoLang-1Credit/assets/114507602/14df73e5-d02d-45fa-b065-bff0c544e39c)

   use 'docker images' command to list the docker images in the local system.

![image](https://github.com/Dinesh-Loganathan/7376212AD125-GoLang-1Credit/assets/114507602/286eaeb2-486c-4b37-89f7-46ceed894a3d)

    use 'docker ps' command to view the process status

![image](https://github.com/Dinesh-Loganathan/7376212AD125-GoLang-1Credit/assets/114507602/8317a83f-17d1-4146-b8fb-733dcd29d98b)

    use 'docker pull nginx' to pull the image in the docker

![image](https://github.com/Dinesh-Loganathan/7376212AD125-GoLang-1Credit/assets/114507602/3f96c1d5-932f-4cfa-8fc2-ec2f53e22142)

    use 'docker run -idt nginx' , in this -idt is a flag (where -i is interactive , 
                                                                -d is detach (doesn't block the terminal, run in background) , 
                                                                -t is tele type writing (TTY))

![image](https://github.com/Dinesh-Loganathan/7376212AD125-GoLang-1Credit/assets/114507602/4f2114dd-8a14-4e04-82c6-41d217b2f71e)

    use 'docker images' & 'docker ps' to view the docker images and process system after creating docker image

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
      use 'docker build . -t dinesh554/7376212ad125' to create a image dinesh554/7376212ad125.
      
      dinesh554 - this ia username of my docker account

![image](https://github.com/Dinesh-Loganathan/7376212AD125-GoLang-1Credit/assets/114507602/991f9b03-d4b7-43ad-a2dd-63a647997487)


      Now use 'docker images' to see whether the image is built or not.

![image](https://github.com/Dinesh-Loganathan/7376212AD125-GoLang-1Credit/assets/114507602/0b14bbe3-e4d4-499c-8410-d39e20ec27d6)
