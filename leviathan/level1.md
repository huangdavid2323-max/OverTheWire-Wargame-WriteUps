# Leviathan Level 1
## Initial observations
![observation](images/observation1.png)
## Unsuccessful Approach Documentation
None.

## Successful Approach
When I SSH into this level with the password, I realised that I could’ve completed stage 0 so much quicker, if I didnt navigate out of leviathan and into other sections of the server since the previous file’s solution was just in the root directory and I also realised that I shouldn’t do that for the remaining stages of this wargame.

For this level, I began by checking all the files available at the root of leviathan1 and the only noticable file was `check` where it was an executable file owned by leviathan2 and is also accessible to levathan1. From the current information of the program, I can see that the setuid bit is on, where if I was to gain access to this program, I can have leviathan2 permissions to view leviathan2’s password directly from etc/leviathan_pass/leviathan2. Since the formatting of permissions was very similar to how I found the password for leviathan1, This was where I first looked to find the password. I printed out the content of the file first but alot of the text were just garbage characters so instead I executed the program. This was when I realised this was a program that required a password to gain access to something. I wasn’t sure of the internal struture of the code and how it checks for correct password input so I researched how I can view the sourcecode. A method that stood out to me was gdb because it was suggested when I researched how to view sourcecode and it was also one of the tools suggested by OverTheWire for the leviathan wargame. I ran gdb when executed the program and I dissassembled the main function using `dissaessmble main`. I then got the following assembly code:
![Assembly](images/level1Image1.png)

I did not understand assembly code but I took many computer science courses that involved coding in C so I translated the above code to C. The C translation spelt “sex secret god” backwards and I tried that first since it was readable and I was given admin-level access as leviathan2. I then navigated to etc/leviathan_pass/leviathan2 and gain accessed to the password since the system recognises me as leviathan2 due to the setuid bit.

## Security concept and reflection
Levithan1 exposes the concept of hardcoded credentials where the password was stored inside the executable file to perform a direct string comparison. This leaves the program suspetible to attackers who inspect the binary code or use publically accessible tools such as `gdb` reverse engineer the executable file.