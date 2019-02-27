# Setup

There are two ways how the Calibration Pipeline can be used.

## 1. Docker
This is the easier way. You only need docker installed on your machine.

1. Clone (or fork and clone) this repository.
2. Navigate to the "docker" folder in the root directory.
3. Build the docker image with `docker build -t pcm-pipeline .`.
--> This may take some time, it needs to download Java/Eclipse/Eclipse Plugins and build the Gradle project.
4. Now you can run the docker image with `docker run --name pipe -p 8080:8080 pcm-pipeline`.
5. You can access the web interface on http://localhost:8080/

The next step is to transfer the data (PCM models and monitoring) to the docker container.
This can be done with the following command: `docker cp LOCALPATH/docker-data/ pipe:/etc/docker-data/`.
(For testing purposes you can use the PCM and the monitoring data from the cocome-casestudy project which is contained in this repository - Location: [Casestudy Data](https://github.com/vitruv-tools/PCM-Calibration-Pipeline/tree/master/modelrefinement.parameters.root/modelrefinement.parameters.casestudy/casestudy-data)

Then go to the webinterface and create the configuration (http://localhost:8080/create).
The result should look similar to:
![Configuration](https://raw.githubusercontent.com/vitruv-tools/PCM-Calibration-Pipeline/master/images/create-overview.png)

Afterwards you can start the pipeline (http://localhost:8080/) and watch the results (http://localhost:8080/results) as soon as the pipeline finished.