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
* docker run -d -p 4444:4444 --shm-size 2g selenium/standalone-chrome 
* [docker-selenium](https://github.com/SeleniumHQ/docker-selenium)
* Command to start Jenkins to support [Extent Report](https://www.qaautomation.co.in/2018/12/fix-for-broken-ui-issue-extent-jenkins.html). `/usr/local/opt/openjdk@11/bin/java -Dmaismtp.starttls.enable=true -Dhudson.model.DirectoryBrowserSupport.CSP="" -jar /usr/local/opt/jenkins-lts/libexec/jenkins.war --httpListenAddress=127.0.0.1 --httpPort=9090`