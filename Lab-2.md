During this lab, I set up a server where there's a firewall, workstation, and a server station.

First attempt through, the naming scheme between 'sam' and 'samuel' messed me up, as conflicts in those two were confusing and I ended up having to restart the ad01 VM.


Useful Tips:

* For AD, an AD password is different than the user password
* When adding a forest to a set up server, the DNS server defaults to 127.0.0.1 (home)
* You need to change the DNS of the workstation to the AD gateway
* Set up both forward and backward pointers (such as IP --> name & name --> IP)
