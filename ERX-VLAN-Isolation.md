## VLAN isolation on the ERX.

This explains the process of setting up isolated vlans and how to access services that lives inside the secure network with limitations.

First a huge thank you to Crosstalk Solutions for making the videos for this, links found at the bottom of the article.


1. Set up mdns:
[[images/erx_mdns.png]]

2. Create a Firewall/NAT Groups:
[[images/erx_lan_group.png]]

3. Add the required information for RFC1918:
[[images/erx_lan_group_conf.png]]

4. Create new rulesets under the Firewall Policies tab:
[[images/erx_firewall_rulesets.png]]

We require 2 rulesets, one for what is allowed via the Router and one for the vlan local.

5. Set the interface for the *_In ruleset:
[[images/erx_fw_interface.png]]

6. Add Ruleset Rules:
[[images/erx_fw_ruleset.png]]

7. Add rule to allow Related/Established.
[[images/erx_fw_allow_related_basic.png]]

8. Advanced tab for Allow Related/Established.
[[images/erx_fw_allow_related_advanced.png]]

9. Destination tab for Allow Related/Established.
[[images/erx_fw_allow_related_destination.png]]