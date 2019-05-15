uCPE use case and deployment models:
====================================
Edge cloud deployment challenges in customer locations:
Onboarding of uCPE itself require lot of IT integration work.
Operational challanges.

1.SNMP:
===============
-CPE should support SNMP trap monitoring, where customer will integrate the traps to their ticketing system for UCPE monitoring.(Currently we dont have source IP configuration for the traps)

2.TACACS:
================
-Authentication of the CPE, TACACS integration to provide user authentication and autherization and monitoring of events(AAA). 
Here we need to validate all type of user a/c s example administrator, security, superuser,readonly, operator with AAA.
Be carefull with Authentication order local,tacacs, tacacs,local and local as MANO may have to work as per the auth order.

3.RADIUS:
==============
-We are establishing ipsec tunnels with secGW using RADIUS with protocol EAP, so EAP user name and password will make a trick
-With secGW IKE establishes tunnel based on certificate based(self signed or third party signed)
We need to have certificate created may be using a linux machine and share that certificate iwth clients and assosited configuration should be done on secGW.
once IKE initiates a request certificate based, it will try to match with secGW certificate, if it matches then it will pass the EAP- username and password to RADIUS and get authenticated.
Initial authentication would be with username:serialnumber@advaoptical.com, password serial number
flat_file authentication would be with hostname password:can be set according customer wish.

4.SYSLOG server:
================
The cpe events are monitored through remote syslog server, cpe should be able to send the system logs (everything) with a specific source-ip , so that customer can put a filter to specific IP to filter the logs and monitor the logs accordingly.
currently with cpe we dont have sorce-ip configuration option.

5.NTP client:
================
The NTP client configuration will make sure, you are synching your device with a centralised NTP server and clock is upto date always.
We should be able to configure multiple NTP IPs
The NTP server reachability could be through ipsec-tunnel, as the centralized NTP server may be running in customer private network.
If teh NTP server is hosted in a pulbic network, then we should have option to make NTP config with apassword, which is called as secure NTP. (currently we dont have password option in NTP config)

6.DNS Client:
====================
DNS client Domain name will be used to resolve the IP of the GWs, idealy for the secGW.
Client will send a DNS query to reachable DNS server and get the corresponding IP and get it resolved and kept in /etc/resolve.conf file.
IPSEC-Tunells are using DNS name to resolve the GW IP and establish the tunnel with GWs.
available on all name space.

7.License server:
======================
License server will be hosted in customer private network, Basic license for 60 days will be available by default.
CPE will try to establish the connectivity with the FNE license server and get the correct license and it will get applied.
License srevre can be configured in HA proxy mode, during primary license server  unavailability it will try to reach teh secondary (proxy) license server.
License server will be installed on a linux machine and adva can provide the license in a bin format.











