# Leviathan Level 3
## Initial observations
![Observation](images/observation3.png)

## Unsuccessful Approach Documentation
None.

## Successful Approach
This level consisted of a single executable file so I began by running the program first. The program requires an input from the command line where upon correct password input, I am able to access something that the program stores but I wasnt yet aware of what it was yet. I then decided to disassemble the main function using gdb and after translating the assembly code to C, I realised that the program does a hard-coded string comparison of two strings, and calls an internal function called “do_stuff”.
![do_stuff](images/level3Image1.png)

Since the rest of the code is hard-coded, I assume the password input is checked inside the “do_stuff” function so I also disassembled that function using gdb and translated it to C.

![assemblyForDoStuff](images/level3Image2.png)

Based off the translated C of the above assembly code, I was able to recognise that the password was hardcoded and stored in the do_stuff function. I executed the program and gave the password upon input and I was given shell access as leviathan4 where I was able to read the file that stored leviathan4’s password.

## Security concept and reflection
Leviathan3 shares the same security concept of insecure credential storage as Leviathan1. Passwords should instead be stored as salted cryptographic hashes, not plaintext and when a user enters a password, the system should hash the input using the stored salt and compares the result with the saved hash.