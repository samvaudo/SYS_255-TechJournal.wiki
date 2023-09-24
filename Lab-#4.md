DHCPDISCOVER
* This is a system-side broadcast, looking for networks to connect to. In most cases, this is going to be picked up by DHCP servers. This is the only broadcast in the DHCP interactions
DHCPOFFER
* This is the DHCP server offering an address to a computer. This is normally a targeted packet in response to a DHCPREQUEST
DHCPREQUEST
* This is the system-side telling the DHCP server that they accept the DHCPOFFER (this is different than DHCPACK, as this is done system-side)
DHCPACK
* This is the server acknowledging to the system that the address is registered in its address table and is ready to be used. This is in response to a DHCPREQUEST

Reminders from this lab
* ALWAYS RESTART A SERVICE WHEN MODIFYING IT
* DHCP connections to a workstation need the workstation to have a variable IP

