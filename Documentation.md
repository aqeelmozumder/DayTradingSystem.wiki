
# Introduction

The purpose of this final project report on the Day Trading System is to provide documentation on what has been developed for the project in University of Victoria’s SENG 468: Software System Scalability.

This report will outline the final and upgraded changes that were made to the system architecture throughout the development of the project, in part due to the continued learning of group members, but also in trying to improve performance and discovering new methods that were more performant.

The day trading application is successfully able to execute all commands from a workload file, though there are certainly performance considerations and gains to be made that will also be discussed in this report. The application uses a Load balancer to distribute each request from the client to the server using TCP connections that are wrapped in SSL with TLS protocol.

The Objective of this project is to provide better performance with scalability and provide servers for availability.

![DFD](https://user-images.githubusercontent.com/80500844/164178838-4d39d757-c63c-4f52-bd06-8fb38d045d0a.jpg)


# Requirements

The application developed in this project was designed to run nearly fully dockerized. Therefore, for the application to execute as it currently is, the only hardware requirement for the application is to have Docker installed, and then the application can be used through the machine’s command line or terminal using various Docker commands.

To run the tests developed, pytest must be installed on the machine. This can be installed from the command line of any modern machine which has python installed using `pip install pytest`

Before Running the application, make sure ports 27017, 5100, 65432 are free. Make Sure download the necessary python packages: pytest, pymongo, numpy, yahoo-fin etc.

**If ports are not free then you can check the PID number by:**
 _lsof -i tcp:port_num _

**And then kill the process by:**
 _kill -9 PID_num_

**To run the application:**

_docker-compose up --scale webserver=6 --build_

**To retrieve/check the generated log file in one of the servers:**

After you are in the container, type “ls” to check if the testLOG file has been generated.

_docker exec -it webserver_1 sh_
or
_docker exec -it webserver_2 sh_
or
_docker exec -it webserver_3 sh_
or
_docker exec -it webserver_4 sh_
or
_docker exec -it webserver_5 sh_
or
_docker exec -it webserver_6 sh_


