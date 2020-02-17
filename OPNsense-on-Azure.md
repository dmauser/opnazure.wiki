# Scenarios deploying OPNsense in Azure

New deployment options have been added:

## 1) Single NIC on existing Virtual Network.
In this option no Public IP is created. You need to access OPNsense using its internal IP.

**Note:** A NSG is not created as part of this deployment.

<a href="https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fdmauser%2Fopnazure%2Fmaster%2Fazuredeploy-SingleNIC.json" target="_blank">
    <img src="http://azuredeploy.net/deploybutton.png"/>
</a>
<a href="http://armviz.io/#/?load=https%3A%2F%2Fraw.githubusercontent.com%2Fdmauser%2Fopnazure%2Fmaster%2Fazuredeploy-SingleNIC.json" target="_blank">
    <img src="http://armviz.io/visualizebutton.png"/>
</a>

## 2) Two NICs on existing Virtual Network.
This scenario is exact as the original one https://github.com/dmauser/opnazure but you can attach to existing VNET and Subnets. In that case you need at least two Subnets to represent Untrusted and Trusted.
On this template a NSG is not created, in case you need to access using public IP you need to add a Security Rule to allow 443 (HTTPS) manually.

**Note:** A NSG is not created as part of this deployment.

<a href="https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fdmauser%2Fopnazure%2Fmaster%2Fazuredeploy-TwoNICs.json" target="_blank">
    <img src="http://azuredeploy.net/deploybutton.png"/>
</a>
<a href="http://armviz.io/#/?load=https%3A%2F%2Fraw.githubusercontent.com%2Fdmauser%2Fopnazure%2Fmaster%2Fazuredeploy-SingleNIC.json" target="_blank">
    <img src="http://armviz.io/visualizebutton.png"/>
</a>
