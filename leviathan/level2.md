# Leviathan Level 2
## Initial observations
![Observation2](images/observation2.png)
## Methodology
In this exercise the root directory contained one executable file called “printfile”. I performed the same steps as the previous stage to dissassemble the main to see whether the program performs the “print file” task based off the program name. After translating the assembly code to C, I got:
![TranslatedCode](images/level2Image1.png)

From the source code, line 12 tells me that the program performs a check to see whether the first argument I give the program is readable before executing  a shell command at line 18 that formats the content of the file located at the path as a string.
## Unsuccessful Approach Documentation
Since the way the command is built is directly executed as system command with root level privileges, I thought that this might be the attack angle of this program I’ll be targeting.

Just to be sure that I might be overcomplicating this level, I attempted to see if I can access the password for leviathan3 directly with the printfile program to see if I can make the program print out the password through the program rather than using `cat` and it didn’t work as I suspected.

Continuing with the initial attack strategy, I made a temporary file in a temporary directory, and tried to see if I could give the program a readable file called hi.txt, and then follow the valid file path with an injected command that prints out the content of the file that stores leviathan3’s password.

This also didnt work and I realised it was probably because I was creating the file as leviathan2 but the program reads files as leviathan3, causing program to print “permission denied”.
![IncorrectAttempt](images/level2Image2.png)

## Successful Approach
I then adjusted this method by choosing a directory or file that can be accessed by both leviathan2 and leviathan3 users, which in this case an example is “/tmp/“ because this folder is accessible to others with read, write and execute permissions. I then changed the path to just be “/tmp/“ followed by the command injection, in the following format `./printfile "/tmp/; cat etc/leviathan_pass/leviathan3 #"`. This then succcessfully printed out the password for leviathan3.

## Security concept and reflection
Leviathan2 demonstrates the concept of operating-system command injection, where the program allowed unsanitised user input to be passed as system command directly. Since the translated C code exposed the fact no sanitisation was performed before executing the user input, I realised that upon giving a valid readable file as leviathan2, the program will execute my input. This allowed me to inject a second command to just print out the contents of in the path "etc/leviathan_pass/leviathan3" since the system treats me as leviathan3.