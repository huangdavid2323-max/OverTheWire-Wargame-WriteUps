# Leviathan Level 0
## Initial observations
![Observation0](images/observation0.png)
## Unsuccessful Approach Documentation
I started this exercise by SSH into level 0 of this wargame and navigated to the file that contained all the passwords for all levels of leviathan, I tried to access the level 1’s password but when i tried to print the contents of the file using `cat`, it said `cat: leviathan1: Permission denied`. I then checked the permissions of all the files containing the password and I also realiesd that they are all only readable to the owners of the file based off the permission format:
![Image1](images/level0Image1.png)
I first attempted to the see if I could use permission modification commands such as chmod to see whether I could change the permissions directly but then that command was not permitted by the server.
![Image2](images/level0Image2.png)
## Successful Approach
I began searching for files that were readable from leviathan0 and thats when I came across a .backup file in the root directory. This file was owned by leviathan1 but readable for leviathan0 user. so then I looked into this folder. The folder then contained a large html file called bookmarks and it was also readable for leviathan0. I used the grep command `cat bookmarks.html | grep leviathan` to see if there was anything relevant to leviathan wargame in this large html file and then thats when I found the password for leviathan1.

## Security concept and reflection
Levithan0 demonstrates an insecure credential storage where confidential information is stored in a html file that was inside a hidden directory. Hidden directories only achieve security through obscurity, however it is still easy to find these by using a simple `ls -la` command rather than the typical `ls` command. Storing data in hidden folders does not make the system secure, and security through obscurity should be avoided. 