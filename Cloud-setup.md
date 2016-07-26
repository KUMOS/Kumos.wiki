![]()

# Cloud setup

This documentation shall contain information about how the Cloud was constructed. The scripts needed for the Cloud are described here.

Please, see our official [**Technical Documentation**](https://github.com/KUMOS/Kumos/wiki/technical-documentation) for more information.

## Setting up the Cloud
The Cloud was first setup on six computers, which were connected to a switch that was connected to our router and DHCP (Dynamic Host Configuration Protocol). This was soon updated to ten machines, which were setup as the ones before, and soon after this to 12 computers. This last setup was then maintained till the end of the Project.

Physically the machines were located on four tables next to each other. This was suitable for our purposes, because the access to all machines was easy, if such need arose. Small size of our Cloud was perfect, for the needed services weren't that many; they could easily be ran on our Cloud.

Here is a top-down picture of our Server Room.
![](https://github.com/KUMOS/Kumos/blob/master/assets/server.png)

The machines used Linux operating system. To be more precise, we used Ubuntu 14.04 Server-version on our the Cloud machines. Computers that were used by us had Ubuntu 14.04 installed, with graphical user interface.

The OS installation was made with PXE boot from our DHCP with a special script, which installed the operating system and made them part of the Rancher environment. This was done automatically, if the computers boot order was set to netboot.

The script to achieve this can be seen [**here**](https://github.com/KUMOS/Kumos/blob/master/files/ubuntu.preseed) in total 500 rows. The added feature is in the last rows, and can be seen below.
```
d-i preseed/late_command string \
    cd /target; \
    wget --no-check-certificate https://raw.githubusercontent.com/KUMOS/Kumos/master/files/DockerNA.sh; \
    chmod +x ./DockerNA.sh; \
    chroot ./ ./DockerNA.sh
```

The network for the Cloud came from our operator Overflow. This was connected to our Router machine and then to the DHCP machine. This then continued to switch that distributed the network for all machines.

The Cloud was constructed on Rancher environment. The main idea of the Rancher is the following:

One computer acts as a Rancher master. This is a certain 'administrator' that handles the traffic in Rancher. Rancher master has other computers, which run the containers, made with Docker, on them. These computers are called 'slaves'. All services (containers) run on these computers, and so they form a Cloud. Once the connection between the internal network of the Cloud and some other network has been established, the Cloud is officially alive and working. 

This is the basic idea at least. The reality can be different, however.

## Constructing the Rancher
Rancher is a special platform to run Docker containers on. This platform is quite new, maybe a few years old, and is still in development. Rancher was chosen as a platform for the Cloud Infrastructure, for it was new and no one knew anything about it.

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

As you can see from the script, on the last row we make container of the Rancher master. This container runs on one computer. Multiple masters were not tested and something bad could happen, should this happen at some point.