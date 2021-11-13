Install latest version of WALinuxAgent (2.4.0.2), it's done in configureopnsense.sh script (from line 57 until 62) you can check the change here:
opnazure/scripts/configureopnsense.sh

 # Add Azure waagent 
Python2 it's no longer supported and was removed from OPNsense. I had to add a symbolic link for python 3 (line 65):
opnazure/scripts/configureopnsense.sh

 ln -s /usr/local/bin/python3.8 /usr/local/bin/python 

There is a static route been added somewhere that breaks the communication with the local gateway of Trusted interface which was blocking the WALinuxAgent communication. I added a startup script to keep removing this broken route (from line 72 until 77):
opnazure/scripts/configureopnsense.sh

 # Remove wrong route at initialization 
By default OPNsense doesn't force the traffic coming from one interface to be returned using the same interface. It was breaking Azure Load Balancer for Active-Active scenario and also the communication to WALinuxAgent. To fix this problem I had to do the following steps:
Create a Gateway in OPNsense for Trusted Nic in config.xml (line 652 ultil 664):
opnazure/scripts/config.xml


 <gateways> 
Disable Anti-lockout rules because it was been applied before the Firewall Rules that requires "reply-to" (line 221):
opnazure/scripts/config.xml


 <noantilockout>1</noantilockout> 
Created a Firewall rule for Trusted nic with reply-to using Trusted nic gateway created above to force the reply of an Azure Internal Load balancer to the right nic (line 350 until 376):
opnazure/scripts/config.xml


 <rule> 
Those were all the changes I had to do to make WALinuxAgent to work with OPNsense. It also fix a communication with Azure Load Balancer.