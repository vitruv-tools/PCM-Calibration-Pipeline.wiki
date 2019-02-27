# Setup

There are two ways how the Calibration Pipeline can be used.

If you only want to use the Calibration Pipeline we **recommend** using the Docker image.

If you want to extend the Calibration Pipeline it makes sense to fork the repository and modify the Docker image so it loads the current version of the Pipeline from **your** Repository. Then you can import the Gradle projects, perform changes and add extensions, push your changes to your repository and the Docker Container automatically pulls the changes). --> The big advantage is that you do not need to Setup an Eclipse Version with the PCM plugins (The Docker Image does that for you).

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
(For testing purposes you can use the PCM and the monitoring data from the cocome-casestudy project which is contained in this repository - Location: [Casestudy Data](https://github.com/vitruv-tools/PCM-Calibration-Pipeline/tree/master/modelrefinement.parameters.root/modelrefinement.parameters.casestudy/casestudy-data))

Then go to the webinterface and create the configuration (http://localhost:8080/create).
The result should look similar to:
![Configuration](https://raw.githubusercontent.com/vitruv-tools/PCM-Calibration-Pipeline/master/images/create-overview.png)

After that you can start the pipeline (http://localhost:8080/) and watch the results (http://localhost:8080/results) as soon as the pipeline finished.

## 2. Gradle
The second method is a bit more complicated as you need to clone the repository, import the projects and also download Eclipse and Eclipse projects.

1. The import is very easy you only need to clone the project and import the root Gradle project in your favorite IDE.
2. Please consult the Dockerfile for the next setup steps as it documents all parts that need to be installed and configured (Maybe we will add detailed steps later).