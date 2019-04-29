# Edgerouter X and UniFi guest network configuration.

## ER-X configuriaton.

First start by creating the vlan from the dashboard shown below:
[[images/Dashboard_Create_Vlan.png]]

Fill in the fields according to your desire or follow what is shown below:
[[images/vlan_create.png]]

Next we should see the vlan showing up in the dashboard:
[[images/vlan_dash.png]]

When the vlan is created it's time to add the dhcpd for the range:
[[images/dhcp_add.png]]

## UniFi Controller configration.
Start by navigating to the settings on the Unifi controller (cogwheel at the bottom):
[[images/settings.png]]

The go and create a new network in the Networks tab:
[[images/Unifi_Network_create.png]]

Next step is to create the User group and impose desired limitations for bandwidth in the User Groups tab:
[[images/User_Group_Creation.png]]

And finally we create the guest wifi network on the Wireless Networks tab:
[[images/Wifi_Creation.png]]

With all that set you should now have a fully working and isolated guest wireless network.