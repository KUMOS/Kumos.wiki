![Company logo](https://github.com/KumosOy/Kumos/blob/master/assets/kumos_logo_horizontal.png)

# Cloud setup

This documentation shall contain information about how the Cloud was constructed and how it can be done again. The scripts needed for the Cloud are described here.

Please, see the [**Technical Documentation**](https://github.com/KUMOS/Kumos/wiki/technical-documentation) too.

## Setting up the Cloud
The Cloud was first setup on six computers, which were connected to a switch that was connected to our router and DHCP (Dynamic Host Configuration Protocol). This was soon updated to ten machines, which were setup as the ones before, and soon after this to 12 computers. This last setup was then maintained till the end of the Project.

Physically the machines were located on four tables next to each other. This was suitable for our purposes, because the access to all machines was easy, if such need arose. Small size of our Cloud was perfect, for the needed services weren't that many; they could easily be ran on our Cloud.

Here is a top-down picture of our **Server Room**.
![](https://github.com/KUMOS/Kumos/blob/master/assets/server.png)

The machines used Linux operating system. To be more precise, we used Ubuntu 14.04 Server-version on our the Cloud machines. Computers that were used by us had Ubuntu 14.04 installed, with graphical user interface.

The OS installation was made with PXE boot from our DHCP with a special script, which installed the operating system and made them part of the Rancher environment. This was done automatically, if the computers boot order was set to netboot.

The script to **install the OS** can be seen [**here**](https://github.com/KUMOS/Kumos/blob/master/files/ubuntu.preseed) in total of 500 rows. The added feature is in the last rows, and can be seen below.
```
d-i preseed/late_command string \
    cd /target; \
    wget --no-check-certificate https://raw.githubusercontent.com/KUMOS/Kumos/master/files/DockerNA.sh; \
    chmod +x ./DockerNA.sh; \
    chroot ./ ./DockerNA.sh
```

The network for the Cloud came from our operator Overflow. This was connected to our Router machine and then to the DHCP machine. This then continued to a switch that distributed the network to all machines.

## Cloud platform
The Cloud was constructed on Rancher environment. The main idea of the Rancher is the following:

One computer acts as a Rancher master. This is a certain 'administrator' that handles the traffic in Rancher. Rancher master has other computers, which run the containers, made with Docker, on them. These computers are called 'slaves'. All services (containers) run on these computers, and so they form a Cloud. Once the connection between the internal network of the Cloud and some other network has been established, the Cloud is officially alive and working. 

This is the basic idea at least. The reality can be different, however.

### Constructing the Rancher
Rancher is a special platform to run Docker containers on. This platform is quite new, maybe a few years old, and is still in development. Rancher was chosen as a platform for the Cloud Infrastructure, for it was new and no one knew anything about it.

#### Rancher master

The script to install Rancher master is shown below. It can be found [**here**](https://github.com/KUMOS/Kumos/blob/master/files/rancher-master.sh).
```
sudo apt-get update
sudo apt-get upgrade -y
sudo apt-get install apt-transport-https ca-certificates -y
sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
mkdir /etc/apt
mkdir /etc/apt/sources.list.d
sudo touch /etc/apt/sources.list.d/docker.list
sudo cat > /etc/apt/sources.list.d/docker.list << EOF
deb https://apt.dockerproject.org/repo ubuntu-trusty main
EOF
sudo apt-get update
sudo apt-get purge lxc-dockery
sudo apt-cache policy docker-engine
sudo apt-get upgrade -y
sudo apt-get update
sudo apt-get install linux-image-extra-$(uname -r) -y
sudo apt-get update
sudo apt-get install docker-engine -y
sudo docker run -d --restart=always -p 8080:8080 rancher/server:latest
```
As you can see from the script, on the last row we make a container of the Rancher master. This container runs on one computer (Rancher master). Multiple masters were not tested and something bad could happen, should this happen at some point. One master can handle everything and anything for our purposes, within reason.

Rancher is based on Java and sometimes the java process on our Rancher master could get quite large. To show you how large exactly, see the photo below.

![](https://github.com/KUMOS/Kumos/blob/master/assets/rancher-master-after-47-days.jpg)

As you can see, Java has taken nearly 400% of Rancher masters 4 CPU cores and over a third of RAM, which is quite bad. When this happens, Rancher wont actually work at all. The Cloud is working during this episode, but you can not do anything in the Rancher admin. Therefore it is advised to reboot the master every now and then. This won't brake the Cloud, the slaves manage by themselves for awhile.

***

#### Rancher slave

Next we take a look how the Rancher slaves were made and activated as part of Rancher Cloud.

We had 13 slaves total, one of them being a real server machine and the rest normal computers. The operating system was Ubuntu 14.04 Server-version and it was installed with PXE boot, together with Rancher agent to make them slaves.

The script below shows how the new Rancher slaves were installed to the Cloud.

```
#!/bin/bash
sudo apt-get update
sudo apt-get upgrade -y
sudo apt-get install apt-transport-https ca-certificates -y
sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
sudo mkdir /etc/apt
sudo mkdir /etc/apt/sources.list.d
sudo touch /etc/apt/sources.list.d/docker.list
sudo cat > /etc/apt/sources.list.d/docker.list << EOF
deb https://apt.dockerproject.org/repo ubuntu-trusty main
EOF
sudo apt-get update
sudo apt-get purge lxc-dockery
sudo apt-cache policy docker-engine
sudo apt-get upgrade -y
sudo apt-get update
sudo apt-get install linux-image-extra-$(uname -r) -y
sudo apt-get update
sudo apt-get install docker-engine -y
sudo usermod -aG docker root
sudo usermod -aG docker asd
touch /etc/init.d/myscript.sh
sudo cat > /etc/init.d/myscript.sh << EOF
sudo docker run -d --privileged -v /var/run/docker.sock:/var/run/docker.sock -v /var/lib/rancher:/var/lib/rancher rancher/agent:v1.0.1 http://rancher.master.ip.address:8080/v1/scripts/8FD1B57205383841D6C6:1465902000000:K7K3C5C5hUHt4yeP3PIO79ELsc
sudo mkdir /mos
sudo wget -P /mos/ --no-check-certificate https://raw.githubusercontent.com/KUMOS/Kumos/master/files/ping.sh
sudo chmod +x /mos/ping.sh
sudo rm /etc/init.f/myscript.sh
EOF
sudo chmod +x /etc/init.d/myscript.sh
sudo update-rc.d myscript.sh defaults
sudo cat > /etc/crontab << EOF
SHELL=/bin/sh
PATH=/usr/local/sbin:usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin

*/15 * * * * root /mos/ping.sh
EOF
```

## Inside the Rancher
Once the Rancher master and some slaves have been installed you can move on to the Rancher itself. Rancher can be accessed via your browser at *rancher.master.ip.address:8080*. Once inside you should see the Rancher panel opening. From here you can do anything and everything related to Rancher.

### Preconditions
In order to add a Service to Rancher, you need to have DockerHub and Github account. Github account is linked to the one in DockerHub. The needed *Dockerfile* for the Containers are stored in Github, but they are built in DockerHub. You can read instructions how to do this from [DockerHub](hub.docker.com).

Here is an example of a *Dockerfile*; this one was used to build our Kaa containers.
```
FROM nimmis/java:oracle-8-jdk

#Install build dependencies
RUN apt-get update && apt-get install -y maven gcc cmake wget

#ADD https://github.com/kaaproject/kaa/releases/download/v0.9.0/kaa-#deb-0.9.0.tar.gz /deb
RUN mkdir -p /kaa \
    && wget --no-check-certificate https://github.com/kaaproject/kaa/releases/download/v0.9.0/kaa-deb-0.9.0.tar.gz -P /kaa 
RUN tar -xvzf /kaa/kaa-deb-0.9.0.tar.gz -C /kaa
RUN dpkg -i /kaa/deb/kaa-node.deb

RUN service kaa-node stop

#Don't prompt for password
RUN sudo echo 'kaa     ALL=(ALL) NOPASSWD: ALL' >> /etc/sudoers
RUN sed -i '3s/.*/nosql_db_provider_name=cassandra/' /etc/kaa-node/conf/nosql-dao.properties
# Set mariadb host
RUN sed -i "s/\(jdbc_url *= *\).*/\1jdbc\:mysql\:failover\:\/\/mariadb\:3306\/kaa/" /usr/lib/kaa-node/conf/admin-dao.properties
RUN sed -i "s/\(jdbc_password *= *\).*/\1adminkadmin/" /usr/lib/kaa-node/conf/admin-dao.properties
RUN sed -i "s/\(jdbc_host_port *= *\).*/\1mariadb\:3306/" /usr/lib/kaa-node/conf/sql-dao.properties
RUN sed -i "s/\(jdbc_password *= *\).*/\1adminkadmin/" /usr/lib/kaa-node/conf/sql-dao.properties
# Set zookeeper host
RUN sed -i "s/\(zk_host_port_list *= *\).*/\1zookeeper\:2181/" /usr/lib/kaa-node/conf/kaa-node.properties
RUN sed -i "s/\(transport_public_interface *= *\).*/\1localhost=kaa/" /usr/lib/kaa-node/conf/kaa-node.properties

EXPOSE 8080 25 20 9888 9889 9997 9999
RUN service kaa-node start
RUN /bin/bash
```
For more information about used *Dockerfile*s, please check out our [DockerHub profile](hub.docker.com/u/supermies). You can also check out [IoTitude's DockerHub](hub.docker.com/u/iotitude).

### Adding services
Adding Services to Rancher is easy once you have the preconditions all working. 

To add Service you need to create a Stack and give a name for the Service. You also need to make a docker compose for the Service. Here is an example of *docker-compose.yml* for Baasbox:
```
baasbox:
  ports:
  - 9000:9000/tcp
  labels:
    io.rancher.sidekicks: baasbox-data
  image: iotitude/baasbox
  volumes_from:
  - baasbox-data
baasbox-data:
  labels:
    io.rancher.container.start_once: 'true'
  image: iotitude/baasbox-data
```
Basically, all you need for the compose is the name, image and ports the Service uses. Image is the one you have in your DockerHub, for example *iotitude/baasbox* in the example above.

Now your Service should be starting fine and in no time you should have your first Service up and running.

### Creating your own Catalog
The Rancher Catalog can be a smart way of doing things, if you have a lot of Services to add. This can be done quite easily.

To achieve this, a special folder construction must be done. To make it easier to understand we shall show you how it is done.

The folders MUST be done as the following:

***Master branch***
- templates
  - *some name for the folder*
    - 0 (folder)
      - docker-compose.yml
      - rancher-compose.yml
    - catalogIcon-*something*.png
    - config.yml

Next we explain what these folders and files are.

The *0* folder is the place for docker- and rancher-composes. We have already seen how the *docker-compose.yml* is made, but the rancher.compose.yml might be something new. It can, for example, be something like this:
```
.catalog:
  name: *desired service name*
  version: 0.1
  description: |
    This is just some description for the Service.
  uuid: *service_name*-0
  questions:
    - variable: "exo-scale"
      description: "Number of exosphere nodes"
      label: "Number of Exosphere Nodes:"
      required: true
      default: 1
      type: "int"
```
It is important to have the *.catalog:* correctly, otherwise it won't work properly.

The *catalogIcon-something.png* is just a picture you want the Service to have in the Catalog.

The final thing is the *config.yml*. It goes something like this:
```
name: *Service name*
description: | 
  Description of the Service for the Catalog.
version: 0.1
category: *Category of the Service.
```
Once this is done, head on into Rancher and go to Admin and Settings. In there you can *Add Catalog URL*. Give a name for the Catalog and the link for the Github repository, for example *https://github.com/your_repo_name.git*. It must be in *.git* in order to work.
The Rancher updates the Catalog template every now and then, if some modifications have been made in Github.

For more information, please check the official Rancher Documentation on their [**website**](http://rancher.com/building-rancher-catalog-templates).