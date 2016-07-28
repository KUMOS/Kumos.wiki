![](https://github.com/KUMOS/Kumos/blob/master/assets/goodpic_smaller_reso.png)

# Documents of the Project

The official documents of the Project can be found below.

##1. The official Technical Documentation can be found **[here](https://github.com/KUMOS/Kumos/wiki/Technical-Documentation)**.

##2. Documentation about Cloud Setup can be read [**here**](https://github.com/KUMOS/Kumos/wiki/Cloud-setup).

***
<!--
## Documentation about Execution
This page contains the unofficial documentation about our part in the Project. It shall tell you how the Cloud was constructed and managed and also what was made on each Sprint.


***
## Sprint 1
On this second week of Project we finally had access to our Server Room. We started of by installing Ubuntu 14.04 to six computers and got them running fine. Next job was to install Docker and Rancher services to our machines. This was all done manually, so it took a good long time to do. 

We decided what computer the Rancher Master was going to be and gave very 'original names' to all our Slaves, like 'Kone3 and Kone4'.

Next step was to write a Script, which could be used to install Docker and Rancher automatically. This also worked, and soon we had a Script that automatically activated our Slaves and they appeared into Rancher. Script was still modified, but it worked as it was expected.

Our Server was now running legitimately and we were happy about it. The next thing was to add some Services to it. IoTitude had some demands about the Services they wanted, for example Kaa, Cassandra, MariaDB and Baasbox. These features were examined but not executed during this second week.

On the third week of the whole Project we started to look at these Services demanded by IoTitude, mostly the Kaa. It was some tough nut to crack. Finally it was installed on the computer, but it never made its way into Container. We tried hard though, but Kaa was not ready to be installed in the Container. We abandoned Kaa at this point and continued on our way onwards to develop our Server.

Netboot was one of the biggest things on the agenda. Our dream was to install Linux, Docker and Rancher with just one click. The idea was that when you turn on a computer, the Netboot automatically starts installing all the mentioned features. However, this worked only, if the Netboot was active on the computers BIOS, which still needed to be adjusted manually. Other than that, Netboot seemed to work fine. It was only later discovered that Netboot we used actually wiped out the Hard Drive of that computer, which was less than optimal.

During this week we also made the Server Room look like a real Server Room. We rearranged some computers to create an illusion about a real Server Room. It was just an illusion though. The rest of this third week was about making the Netboot work correctly and examine Kaa-in-the-Container possibilities. Third week was coming to an end and the first review was just around the corner.
***
Business model, 1st version, in Finnish
![](https://github.com/KUMOS/Kumos/blob/master/assets/business_model.png)  
***
## Sprint 2 and 3
The second Sprint started on the next Monday with a review of the Sprint 1. In the morning we discovered that half of our Rancher-Slaves were down, again. We rebooted them up again so that we could show some kind of Demo about our work we had accomplished during the first weeks. The review went well and soon it was time to start thinking about the coming Sprint, the Sprint 2.

The second Sprint started by breaking almost everything. We noticed that the Rancher had some difficulties keeping our Slaves alive over the night. Every morning we faced the broken Slaves and we had to reboot them, which also made them lose all of their Services and not only that, but also removing all the contents from the Hard Drive.

We started to investigate what caused our Slaves to crash overnight. We did not find any connections between the ones that had crashed, but still they managed to do it. All Slaves had the same OS though, except one, which still had manual installation of Ubuntu 14.04 from the second week. All other slaves had GRML installed. We thought that this OS might have something to do with our crashed Slaves. We found many potential possibilities for our new OS, but the problem was to find the correct one. We tried the UbuntuServerOS, but this did not make it much better. A few errors later we finally tried RancherOS and this seemed to work fine, but it had issues detecting it's hard drives. Soon we found out that RancherOS really wasn't meant for our purposes. It did not work correctly with our PXE booting, which was supposed to make it into Slave.

We returned to Ubuntu 14.04 Server version and found it the best we could get. Our Server was now as good as it would ever be and with a special automatic booting system it was quite effective. This automatic boot was designed to boot a Slave that was trying to reconnect to Rancher Master. After booting the Slave would rise again and connect to the Rancher Master.

During the third Sprint we finally got the Kaa working. However, it did not work properly with Cassandra, at least not yet. This was some problem we needed to discuss with IoTitude's Kaa experts. The answers for this problem were nowhere to be found, and so we decided to continue with our work on Rancher and other things.

We made DockerHub account to store our Dockerfiles and to easily use Rancher to deploy our Services. This proved very useful later when we had to make Services available in the Rancher Catalog. This was done in Sprint 4.
***
Here is a picture of our Server Room arrangement.
![](https://github.com/KUMOS/Kumos/blob/master/assets/server.png)
***
## Sprint 4
The fourth Sprint came with new possibilities. During this Sprint our job was to work on the Rancher stability and also provide access for IoTitude to our Cloud. This was done with NAT port forwarding on our Router.

NAT port forwarding allowed us to create access to Services in the Rancher Cloud for the IoTitude. A Service in the Cloud, behind a certain IP address can be connected via another IP address of the Overflow network, which was present in the other Project room. This way people in the other room could access our Cloud from their own computers, just like it works in the real world. But this is how it basically works.
-->