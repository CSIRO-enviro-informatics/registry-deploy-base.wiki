1. Why do I get errors when the build tries to update apt-get repo and how do I fix it?

Disabling dnsmasq in NetworkManager by following these steps:
```
$ sudo nano /etc/NetworkManager/NetworkManager.conf
----
# Change:
dns=dnsmasq
# to
#dns=dnsmasq
```

NetworkManager and Docker need to be restarted afterwards:
```
$ sudo restart network-manager
$ sudo restart docker
```