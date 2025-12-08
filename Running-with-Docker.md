## Running with Docker

_At the time of writing, Docker appears to work on all modern Operating Systems with the exception of Windows 10 Home Edition (they are hoping you will upgrade to 'Windows Pro').  Update: It seems it may be possible now to run Docker in Windows Home using WSL, according to the official Docker instructions [here](https://docs.docker.com/docker-for-windows/install-windows-home/). However we have not tested this route ourselves, so your mileage may vary._

## First time only

If this is your first time running the tool (and not yet downloaded this repo) then the full set of commands to download and run would be:

```
git clone git@github.com:Talis-Aspire-Developer-Community/bulk_tools.git
```

The above example is using a commandline git client on MacOS. You can do the equivalent clone command in any GIT client.

Or alternatively, if you do not have git installed, follow the instructions from [Putting the tool in the right place](https://github.com/Talis-Aspire-Developer-Community/bulk_tools?tab=readme-ov-file#putting-the-tool-in-the-right-place) in the main README file.

## Starting the docker container

If you already have [Docker](https://docs.docker.com/get-docker/) installed/running on your machine and you have already downloaded the bulk tools code too. Run the following command from the root directory of this project to start this tool:

The exact command you will run is going to refer to or quote the current working directory in different ways, so do pick the one suited to your environment.

```
# bash (macos, linux)
docker run -d -p 80:80 -v "$PWD:/var/www/html" php:7.2-apache

# windows powershell
docker run -d -p 80:80 -v "${PWD}:/var/www/html" php:7.2-apache

# windows CMD
docker run -d -p 80:80 -v "%cd%:/var/www/html" php:7.2-apache
```

_This will mount your current directory into the docker image, so any changes will be reflected both-ways._
The first run will spend a few moments downloading the php-apache image.  

After it has completed simply navigate to "localhost" in your browser, and skip to [Running the tool](https://github.com/Talis-Aspire-Developer-Community/bulk_tools?tab=readme-ov-file#running-the-tool) in the main README file.
