# Jenkins Installation
1. docker pull jenkins/jenkins:lts
2. docker run -p 8080:8080 -p 50000:50000 -v /local/jenkins/home:/var/jenkins_home jenkins/jenkins:lts
    1. Select recommended plugins
    2. Set admin user & password