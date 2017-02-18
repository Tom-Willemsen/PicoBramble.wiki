# Running a cluster

To run a PicoBramble cluster, assuming you have already exported two runnable `.jar` archives, run the following commands in order:

- `java -jar mnode.jar` on the master node.

- `java -jar node.jar` on each slave node you wish to run. Note: If the IP is obtained as a command line argument, you will need to pass it in as `java -jar node.jar 123.123.123.123`!

To access the API, navigate to [http://localhost:5802/api/total_job_slots](http://localhost:5802/api/total_job_slots) in a web browser. If everything has been set up correctly, you will see a non-zero number here. If the page doesn't load, then the master/controller nodes haven't been created properly. If you see `0`, then your slave nodes haven't been created properly or haven't been able to communicate with the master node.

Navigate to [http://localhost:8000/status.html](http://localhost:8000/status.html) in a web browser to see the web interface.