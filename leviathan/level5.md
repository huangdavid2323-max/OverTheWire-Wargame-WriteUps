# Leviathan Level 5
## Initial observations
![Observation5](images/observation5.png)

## Unsuccessful Approach Documentation
I checked the files present in the root directory after I SSH into level 5 and there was a `leviathan5` executable file. I ran the program and it prompted that the file located in the path `tmp/file.log` is missing. I then created that file in that path by using `echo “hi” > /tmp/file.log` to create the file to see what the program does and I realised that the program just outputs the content in the file located at the hardcoded path “/tmp/file.log”. I used ltrace to see what library calls are performed by the program and it just opens the file and print out the content in the file, one character at a time, closes the file and unlinks the file at the end.

![LtraceOutput](images/level5Image1.png)

I looked at each of these C operations fopen(), fclose(), getuid(), setuid() and I didnt really see any attack angle I can use from looking at how they work internally by simply just at the manual page for each of these   library calls but when I looked at unlink(), it was a little unique to me once I looked at the manual page. It stated that when given a filename, link or symbolic link, the unlink() function will delete the name or the file it refers to.

## Successful Approach
When I was viewing the unlink() method, I wasn’t exactly sure what a symbolic link was so I started researching it. I also knew that in this case the program calls the filename which then deletes it from the path, however this was the only thing that came up out of all the other system calls.

I realised that a symbolic link is what links one file to another, where by linking an empty fileA with fileB, opening fileA is essentially the same as opening fileB.  I recognised that the program leviathan5 executes the program as leviathan6, therefore i thought if I can create a symbolic link between an empty file in the path “/tmp/file.log” and link it to “/etc/leviathan_pass/leviathan6”, I can essentially open and allow the program to print out the password of leviathan6. I tested this theory and it worked.

![CorrectApproach](images/level5image2.png)

## Security concept and reflection
Leviathan5 explores the symbiotic link vulnerability where a program does not check whether the hardcoded path is a regular file or a symlink, allowing an attacker to simply point a regular file to a protected file. The executable program has elevated permissions, which allowed the attacker to gain access to unauthorised information such as the password for the next stage. A secure design should instead reject symbiotic links and block attackers from manipulating the file which the program opens during runtime. 