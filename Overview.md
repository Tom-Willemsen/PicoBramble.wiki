## Project setup
The core project consists of two main components which must be launched by the user. Components in **bold** denote that that the user must provide an implementation.

### Manager
The manager node is responsible for launching the various components of PicoBramble:
- **Master node** (Collates the data that comes back from each job)
- **Controller node** (Defines a problem in such a way that it can be distributed across a number of computers)
- Web API (Publishes information about the cluster)
- Web server (Serves a simple website which reads the Web API and displays the results)

### Slave
- A **slave node** runs on each computer that can be used to run jobs. It accepts data from the controller node, performs the job, and sends the result back to the master node.