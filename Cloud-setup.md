![]()

# Cloud setup

This documentation shall contain information about how the Cloud was constructed. The scripts needed for the Cloud are described here.

Please, see our official [**Technical Documentation**](https://github.com/KUMOS/Kumos/wiki/technical-documentation) for more information.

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

The script to install **Rancher master** is shown below. It can be found [**here**](https://github.com/KUMOS/Kumos/blob/master/files/rancher-master.sh).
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

Next we take a look how the Rancher slaves were made and activated as part of Rancher Cloud.

We had 13 slaves total, one of them being a real server machine and the rest normal computers. The operating system was Ubuntu 14.04 Server-version and it was installed with PXE boot, together with Rancher agent to make them slaves.

The script below shows how the new **Rancher slaves** were installed to the Cloud.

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