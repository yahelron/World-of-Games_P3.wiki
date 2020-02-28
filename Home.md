Welcome to my learning project :)

Inside you can find an app written in python, using a flask framework. 
this project presents many DevOps technologies and can help you to understand better how to use each of them.

The WOG DevOps learning app:
Contains of two web games:
1.	Memory Game - a sequence of numbers will appear for 1 second and you have to guess it back
2.	Guess Game - guess a number and see if you chose like the computer
After every win, points will be added to a MySQL database. 1 point per difficulty level (difficulty 3 = 3 points).

# App components:
* 	App.py will – run the webserver, control the app and also contains the memory game.
* 	GuessGame.py – contains the guest game. run in a separate flask webserver. returns result via REST API.
* 	Score.py – connect to the Database and manage the scores.
Building options:
* 	[Dockerfile](https://www.docker.com/resources/what-container) - build the containers of the project.
* 	[docker-compose.yml](https://docs.docker.com/compose/) run the orchestration
* 	k8s – build 
will be used to test the webserver
* 	[Kubernetes](https://kubernetes.io/docs/concepts/overview/what-is-kubernetes/) folder – contains all the yamel files to build the project with kubernetes orchestration.
* 	[Helm](https://helm.sh/) (kubernetes/helm folder) – easy build of the project in kubernetes with helm Package Manager.
*	[Terraform](https://www.terraform.io/)folder -  terraform script will install &  configure an AWS instance, docker & docker-compose and run the project.

# [CI](https://en.wikipedia.org/wiki/Continuous_integration) Components:
* e2e_guest.py (located in test folder) – based on [selenium](https://www.selenium.dev/), confirm the flow of the guest app, flask webservers and the database.
* e2e_memory.py (located in test folder)  - based on [selenium](https://www.selenium.dev/), confirm the flow of the memory app, flask webserver and the database.
* [Jenkinsfile](https://jenkins.io/) – based on Jenkins, deploy the project using docker-compose, run the tests files and confirm flow and integrity.


![](https://raw.githubusercontent.com/yahelron/World-of-Games_P3/master/WOG_P3-Architecture1.png)