![](https://github.com/KUMOS/Kumos/blob/master/assets/bugs.png)
***
This page contains all the bugs we have found, bugs to be found and even the non-existing bugs that have somewhat affected our work on the Cloud Infrastructure. All the bugs are reported right below this gibberish.
***
***All the bugs shall be reported like this example below***
- **Bug no. # - *name of the bug***
  - Where or when found
    - *where or when the bug was found*
  - Description
    - *small description about bug symptoms*
  - Possible fixes
    - *what possible fixes were used/can be used*

**Don't remove this one!**
***
### Reported bugs
- **Bug no. 1 - GRML unable to install with PXE boot**
  - Where or when found
    - Bug found during PXE boot.
  - Description
    - PXE boot did not find graphic-card drivers.
  - Possible fixes
    - Override the graphic-card driver search when booting.

- **Bug no. 2 - RancherOS unable to join Rancher cattle**
  - Where or when found
    - Bug found when attempting to use RancherOS in slaves.
  - Description
    - RancherOS unable to join Rancher cattle.
  - Possible fixes
    - None.

- **Bug no. 3 - Unable to connect the web interface of Wordpress using Mozilla Firefox**
  - Where or when found
    - Bug found during NAT testing.
  - Description
    - Firefox was unable to connect to Wordpress' web interface over NAT. Possibly due to forcing https instead of http.
  - Possible fixes
    - Chancing port used by Wordpress.

- **Bug no. 4 - Slave keeps reconnecting the Rancher**
  - Where or when found
    - Found while watching the Rancher.
  - Description
    - One Slave tries to reconnect after loosing the IP address.
  - Possible fixes
    - Script that reboots the Slave automatically, while Network is not reachable.
    - Manual reboot of the Slave.

- **Bug no. 5 - Slave keeps removing itself from Rancher**
  - Where or when found
    - Found while removing Slave from Rancher.
  - Description
    - Slave is stuck with removing cycle.
    - Slave is removed but still removing at the same time.
  - Possible fixes
    - Setting up a new Rancher environment.

- **Bug no. 6 - Cassandra container keeps restarting**
  - Where or when found
    - Bug found while watching the containers in Rancher.
    - This only happened when multiple containers activated.
  - Description
    - One Cassandra container for Kaa keeps restarting constantly.
  - Possible fixes
    - Use Cassandra as a sidekick for Kaa.
    - Problem could be with our Docker Compose.

- **Bug no. 7 - Cassandra and Kaa communication error**
  - Where or when found
    - Error found while trying to push data to tables in Cassandra.
  - Description
    - Cassandra creates tables correctly, but data cannot find its way into them.
  - Possible fixes
    - Probably nothing to do with our config. Could be something wrong with either Kaa or Cassandra, links should work fine between them, because it does create the tables as it should.