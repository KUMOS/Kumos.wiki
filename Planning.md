![](https://github.com/KUMOS/Kumos/blob/master/assets/planning_smaller_reso.png)
## Planning of our mighty Cloud

The planning of our Cloud was made during the first two weeks of the Project. The first week were mainly for learning some basic stuff about the technologies what we were about to use. This learning mainly consisted of Docker and Rancher as we needed to know these things inside and out.

The Server Room was unavailable during the first week for there was Military Cyber exercise going on, which prevented our access to our future Server Room. Therefore planning of the Server itself was a bit hard and this was moved to the next week when we actually had access to our Server Room.

Once we gained access to the room we started to plan the Server topology. The plan was to have one Rancher-Master and some Rancher-Slaves to run our Services on the Rancher application. Each Slave, or a Host, would run one or more Services that would be needed by our client IoTitude. Services could be added either from the Rancher itself, or from the image either created manually or from the DockerHub. The first option was clearly the easiest way to do this, but some Services were nowhere to be found. Nothing was made too easy, we understood that now.

To be more precise, we did find almost everything we needed from the Rancher Catalog. The only ones that weren't there were the Baasbox and Kaa. Wondering how we could get them working did our head in. The planning continued, this can be read from the [Executing documentation](executing).

***

Next we shall see what Technologies we are about to use in the future. Technologies are described below.
- Used Technologies
   - Operating Systems
     - RancherOS
     - GRML
     - Ubuntu 14.04.4 Desktop-version
     - Ubuntu 14.04.4 Server-version
     - Cisco Internetwork Operating System
     - PfSense
    - Software
     - Docker
     - Rancher 
        - Cassandra
        - Zeppelin
        - Kaa
        - Zookeeper
        - BaasBox
        - Jenkins
        - MariaDB
    - The following were used in PXEboot:
      - Dnsmasq
      - Nfs-kernel-server
      - Xinet/Xinet-hd
      - Tftp-hpa

***

Next you'll see the Topology of our Server. This set is valid until further notice.

![](https://github.com/KUMOS/Kumos/blob/master/assets/topokatti.jpg)

***