![Volgan lautturit](https://github.com/KUMOS/Kumos/blob/master/assets/Ilia_Efimovich_Repin_%281844-1930%29_-_Volga_Boatmen_%281870-1873%29.jpg)

## Documentation about Execution

This page shall contain documentation about the execution of the Cloud. It will tell you how the Cloud is formed and how it stays in one piece.

**Sprint 1**

On this second week of whole Project we finally had access to our Server Room. We started of by installing Ubuntu 14.04 to five or six computers and got them running fine. Next job was to install Docker and Rancher services to our machines. This was all done manually, so it took a good long time to do. 

We decided what computer the Rancher Master was going to be and gave very 'original names' to all our Slaves, like 'Kone3 and Kone4'.

Next step was to write a Script, which could be used to install Docker and Rancher automatically. This also worked, and soon we had a Script that automatically activated our Slaves and they appeared into Rancher. Script was still modified, but it worked as it was expected.

Our Server was now running legitimately and we were happy about it. The next thing was to add some Services to it. IoTitude had some demands about the Services they wanted, for example Kaa, Cassandra, MariaDB and Baasbox. These features were examined but not executed during this second week.

On the third week of the whole Project we started to look at these Services demanded by IoTitude, mostly the Kaa. It was some tough nut to crack. Finally it was installed on the computer, but it never made its way into Container.