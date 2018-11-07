### Running with Docker Toolbox and without Hyper-V

The following instructions have been tested on:
```
Windows 10 Home Version 10.0.17134 Build 17134
Docker version 18.03.0-ce, build 0520e24302
docker-machine version 0.14.0, build 89b8332
docker-compose version 1.20.1, build 5d8c71b2
```

1. Download the Docker Toolbox [here](https://docs.docker.com/toolbox/overview/#ready-to-get-started) and follow the installation instructions.
2. Run "Docker Quickstart Terminal" to setup the docker daemon.
3. Open a console (`cmd` or `Git Bash`). Make sure the docker daemon is running by checking `docker-machine status`. This should print "Running". Run `docker-machine ip` to check the IP. The IP should be `192.168.99.100`. If this is not the case the following port forwards must be changed to the IP address printed by `docker-machine ip`.
4. Open "Oracle VM VirtualBox" and modify the port forwarding settings according to this screenshot (make sure to use your Guest IP printed by `docker-machine ip`). Add both, the `api` and `swagger` rule:
![windows-port-forwarding](https://raw.githubusercontent.com/englhardt/OcalAPI.jl/master/example/port_forwarding_windows.png)
5. In the console restart the docker daemon: `docker-machine restart`

After completing these instructions you should be able to run the API:
```
docker run -it aengl/ocal-api
```
The API is then available at [http://localhost:8081](http://localhost:8081).

To run the API with the Swagger UI follow the instructions in the Readme [here](https://github.com/englhardt/OcalAPI.jl).
Clone the repository and move to the clone location in a console.
Then run the following command:
```
docker-compose up
```
The API documentation is then available at http://localhost:8080 and the API itself at http://localhost:8081.