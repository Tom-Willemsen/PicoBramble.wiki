# Running a cluster

To run a PicoBramble cluster, assuming you have already exported two runnable `.jar` archives, run the following commands in order:

- `java -jar mnode.jar` on the master node.

- `java -jar node.jar 123.123.123.123` on each slave node you wish to run. The argument is the IP address **of the SLAVE node**. This should be an IP address on which the master/controller nodes can talk to the slave node (it is possible for a slave node to have many IP addresses, only one of which is suitable).

To access the API, navigate to [http://localhost:5802/api/total_job_slots](http://localhost:5802/api/total_job_slots) in a web browser. If everything has been set up correctly, you will see a non-zero number here. If the page doesn't load, then the master/controller nodes haven't been created properly. If you see `0`, then your slave nodes haven't been created properly or haven't been able to communicate with the master node.

To see the API in a web browser, navigate to `PicoBramble\PicoBrambleWebGUI` and run `python simplewebserver.py`. This should report that it's serving on port 8000. You can now navigate to [http://localhost:8000](http://localhost:8000) in a web browser to see the web interface. Note that `simplewebserver.py` is included for convenience, but any webserver that can serve static files to `localhost` is suitable.