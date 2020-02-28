CI Components:
e2e_guest.py (located in test folder) – based on selenium, confirm the flow of the guest app, flask webservers and the database.
e2e_memory.py (located in test folder)  - based on selenium, confirm the flow of the memory app, flask webserver and the database.
Jenkinsfile – based on Jenkins, deploy the project using docker-compose, run the tests files and confirm flow and integrity.
