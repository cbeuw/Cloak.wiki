Cloak requires its underlying proxy software to route its traffic to and from Cloak client and server; this generally requires a minor reconfiguration to existing setups. This page covers OpenVPN, Shadowsocks and Tor. Any other proxy can be configured in similar fashions.

# OpenVPN
## Server
Make sure the following lines are in your .conf file
```
local 127.0.0.1
proto tcp
dev tun
```
## Client
In your client side .ovpn (or .conf on Linux) file:

Make sure dev is set to tun

`dev tun`

Change the remote server to 127.0.0.1:1984 (unless you have changed the ck-client listening port to another port) like this

`remote 127.0.0.1 1984`

Then add a line

`route <actual IP of the remote server> 255.255.255.255 net_gateway`