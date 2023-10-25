Setting Up DHCP on a windows server

First, make sure you are in PowerShell. If you can't (Maybe due to GUI-less environment), put `powershell` before all of the following commands

Then, run the following to set up the DHCP feature on Windows

`Install-WindowsFeature DHCP -IncludeManagementTools`

If you are simply replacing a DHCP server for an Active Directory, there should be a message up by the "DHCP" tab on the manager if the server is on the network at the time. If you are setting up the DHCP server from scratch, then run the following to let the user control the DHCP server

`Add-DhcpServerInDC -DnsName <DHCP Name> -IPAddress <current IP address>`

Then 

`Get-DhcpServerInDC` 

To verify that your DHCP is up and running

Adding a Scope

To add a scope to your DHCP run the following

`Add-DhcpServerv4Scope -Name <name of network, in quotation marks> -StartRange <start of scope> -EndRange <end of scope> -SubnetMask <your subnet mask>`

To access the current leases, run the following:

`Get-DhcpServerv4Lease -ComputerName <name of computer> -ScopeId <network address>`

Source: [https://learn.microsoft.com/](https://learn.microsoft.com/)

When completing this lab, looking at the Microsoft help pages and quick start guides helped significantly. Honestly you have to do some digging to set this up.

