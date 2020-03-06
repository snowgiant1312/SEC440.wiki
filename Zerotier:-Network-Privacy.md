# **ZeroTier Proposal**

ZeroTier is an open source software that utilizes software-defined networking (SDN). It has the capability to act as a peer-to-peer VPN that establishes connectivity through UDP hole punching.

https://www.zerotier.com/

https://en.wikipedia.org/wiki/ZeroTier

# Overview
For the project, I am going to install ZeroTier on one of my CentOS machines leveraging a mysql database and client machines. Using ZeroTier will allow me to encrypt the data exchanged between client and server. Unencrypted mysql data being exchanged between machines on an insecure network is the security flaw I am trying to address.  Endpoints connections are peer-to-peer and end-to-end encrypted.  ZeroTier is also relatively new and I have had issues with setting up VPNs in the past so using ZeroTier will be a good learning opportunity for me.

![image](https://user-images.githubusercontent.com/31745210/76041549-65384480-5f20-11ea-90d6-2f2c3af2772a.png)

![image](https://user-images.githubusercontent.com/31745210/76041892-59994d80-5f21-11ea-821c-49f9a2751b4e.png)

![image](https://user-images.githubusercontent.com/31745210/76041982-91a09080-5f21-11ea-9cca-c2fec5687f6e.png)

## References

https://www.digitalocean.com/community/tutorials/getting-started-software-defined-networking-creating-vpn-zerotier-one

https://ezplatform.com/blog/remote-database-server-zerotier-mysql-mariadb

# Build

### SDN Creation

my.zerotier.com

A ZeroTier account is required to utilize the service. Once the account is created, log into it and click the **Networks** tab and then click **Create**. A network ID will be generated along with a network name. The network ID will be necessary later on to connect clients to the ZeroTier network. Set Access Controls to private.

In the next section choose an IPv4 address range that ZeroTier will run on. Keep Auto-Assign checked.

### ZeroTier Client Installation

Zerotier is installed on clients machines using a script.
`curl -s 'https://pgp.mit.edu/pks/lookup?op=get&search=0x1657198823E52A61' | gpg --import && if z=$(curl -s 'https://install.zerotier.com/' | gpg); then echo "$z" | sudo bash; fi`






