Create a group
* groupadd <name>

Add users to group
* usermod -aG [groupname] [username]

Modify group permissions
* chmod [rwx convention] [file or directory]
> * Note that rwx convention has:
> > *  Read as 4, write as 2, and execute as 1, with each number of the rwx convention being owner, group and user
> > * Full perms is 7, readonly is 4, and no perms is 0, as well as any combination in between

Modifying the owner of a file
* chown [username] [file or directory]