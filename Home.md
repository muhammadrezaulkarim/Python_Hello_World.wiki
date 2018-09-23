Remote debugging with Microsoft visual Studio code and ptvsd debugger

***command to run the sample program in a Docker container***

docker run -it -p 8082:8082 -p 5678:5678 mrkcse/python_hello_world_remote_debugging

python_hello_world_remote_debugging is the image name


***Use Visual studio code for remote debugging ***

*** Enter the necessary inputs in the container terminal***

*** The first four lines of the program PythonHelloWorld.py (realted to the ptvsd debugger)
needs to be disabled on the visual studio code side)


Remote debugging debug configuration:
....................................

     {
            "name": "Attach (Remote Debuging)",
            "type": "python" ,
            "request": "attach",
            "logToFile": true,
            "port": 5678,
            "host": "192.168.99.100",
            "pathMappings": [{
                "localRoot": "${workspaceFolder}",
                "remoteRoot": "/usr/src/app"
            }]
        }







