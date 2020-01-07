# VPN Gateway
https://docs.microsoft.com/en-us/azure/vpn-gateway/create-routebased-vpn-gateway-portal

* Creating a gateway can often take 45 minutes or more, depending on the selected gateway SKU.
* The virtual network gateway uses specific subnet called the gateway subnet
* We recommend that you create a gateway subnet that uses a /27 or /28.

## Gateway SKUs
https://docs.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpn-gateway-settings#gwsku
* Select the SKU that satisfies your requirements based on the types of workloads, throughputs, features, and SLAs.


https://www.cloudflare.com/learning/security/glossary/what-is-bgp/

### Point-to-Site VPN
* Securely connect individual clients running Windows, Linux, or Mac OS X to an Azure VNet.
* Point-to-Site VPN connections are useful when you want to connect to your VNet from a remote location, such when you are telecommuting from home or a conference.
* You can also use P2S instead of a Site-to-Site VPN when you have only a few clients that need to connect to a VNet.
* Point-to-Site connections **do not require a VPN device or a public-facing IP address**. P2S creates the VPN connection over either SSTP (Secure Socket Tunneling Protocol), or IKEv2



