To join a domain, with Realmd, you first have to install it with:

`sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd`

Note: HTTP and HTTPS must be enabled and restarted if changes were made before this.

Then, to join the domain, type the command:

`realm join --user=<domain_admin_user>@<domain_address> <domain_address>`

Followed by:

`realm list`

This will have `<domain_address>` shown under `domain_name`.

Getting this to start was a bit hard since I forgot that my format for the admin username was firstname.lastname-adm, instead of just firstname-adm. 

Other than that, the process was very self-intuitive. 
