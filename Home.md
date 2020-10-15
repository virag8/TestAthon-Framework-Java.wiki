Welcome to the TestAthon-Framework-Java wiki!

## Jenkins Setup
Sample commands:
* Install the latest LTS version: brew install jenkins-lts
* Install a specific LTS version: brew install jenkins-lts@YOUR_VERSION
* Start the Jenkins service: brew services start jenkins-lts
* Restart the Jenkins service: brew services restart jenkins-lts
* Update the Jenkins version: brew upgrade jenkins-lts
* After starting the Jenkins service, browse to http://localhost:8080 and follow the instructions to complete the installation. Also see the external materials for installation guidelines. For example, this blogpost describes the installation process.

## Docker setup for selenium chrome
* docker pull selenium/standalone-chrome
* docker run -d -p 4444:4444 --shm-size 2g selenium/standalone-chrome [docker-selenium](https://github.com/SeleniumHQ/docker-selenium)