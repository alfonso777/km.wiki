## Cloudera Docker
* Objective: Installation of a cloudera quickstart environment.
* References: 
  * https://hub.docker.com/r/cloudera/quickstart/
  * http://msoliman.me/2017/04/24/hadoop-inside-docker-the-easiest-way-in-5-minutes/
  * https://dzone.com/articles/docker-how-to-get-started-with-cloudera
* Steps:
  * Install docker: 
    
    ```sudo apt-get install docker.io```
  * Import the Cloudera QuickStart image from Docker Hub:
 
    `docker pull cloudera/quickstart:latest`
  * Check the cloudera image name, neste caso seria `cloudera/quickstart`.
   
    `docker images`
  * Running:

    `docker run --hostname=quickstart.cloudera --privileged=true -t -i -p 8888:8888 -p 7180:7180 -p 80:80 -p 50070:50070 cloudera/quickstart /usr/bin/docker-quickstart`
    * Here are the most of the common ports in hadoop are listed below, if you need more you can just add it in 
      this format `-p hostPort:containerPort`:

      ```
      - 8888      expose hue interface
      - 7180      expose cloudera manager
      - 80        expose cloudera examples 
      - 8983      expose port of Web UI solr search 
      - 50070     expose name node web ui interface
      - 50090     expose secondary name node
      - 50075     expose data  node
      - 50030     expose job tracker
      - 50060     expose task trackers
      - 60010     expose hbase master status
      - 60030     expose hbase region server
      - 9095      expose hbase thrift server
      - 8020      expose hdfs port
      - 8088      expose job tracker port
      - 4040      expose port of spark
      - 18088     expose history server web interface
     ```
* Testing installation
  * Your terminal will automatically attach to that of the container when you didn't use `-d` flag. But, if you need to attach to the container use:
    
   `docker attach <container_id>`, where `<container_id>` can be just first three letters. To see the container id use  `docker ps`   
  * Run cloudera manager:
   ```
    cd /home/cloudera/
    ./cloudera-manager
   ```
 * Access via browser at:
  `http://localhost:7180/`

* Remarks:
When there are problems with bad health, probably the cause is about NTP service. So, to solve this issue consult:
  * http://community.cloudera.com/t5/Cloudera-Manager-Installation/How-do-I-resolve-clock-offset-issue/td-p/14602/page/2
  * To install NTP: https://www.digitalocean.com/community/tutorials/how-to-set-up-time-synchronization-on-ubuntu-12-04
  * https://weidongzhou.wordpress.com/2015/09/23/configurations-after-cdh-installation/

