# Leviathan Level 4
## Initial observations
![Observation4](images/observation4.png)

## Unsuccessful Approach Documentation
None.

## Successful Approach
Before I began this exercise I felt like there has to be a way for me to not always disassemble the main and translate the assembly code to C code because before I bagan this wargame, it said there is little to no background coding knowledge and its mainly just knowing linux commands to navigate and execute commands in the path. Since I completed level 3 -> 4 already, I was looking online on how other people who have completed that level tackled that stage and I realised that alot of them used `ltrace` command that basically intercepts and records the library calls that were executed by the program being executed. This allows the user to see the general flow of the program such as what strings are being compared. I decided to use this command for this level before I tried disassembling the main function into assembly directly.

I first checked what files were present in the environment after I SSH into level 4 and there was nothing. I then ran `ls -la` to search for hidden directories and there was an extra `.trash`, this trash folder stored a executable file called `bin` which I then just executed the program and it outputed the following string “01000010 01110101 01100010 00111001 01100111 01011010 00110011 01000010 01000111 01010101 00001010”, I was abit confused so I wanted to see what libraries or implementation logic the program was performing so I ran `ltrace ./bin`.
![LtraceOutput](images/observation4.png)

The output suggested that it opens the file that stores the password for the next level before exiting. I then thought that the output string is in binary format, and the program opens and reads the password file of the next level so I thought maybe if I decode the binary to string format, It may be the password  to the next level. I used an online binary to string converter and it translated to “Bub9gZ3BGU”. I tried to sign into the next level with this password and it was correct.

## Security concept and reflection
Leviathan4 reflects the vulnerabilities of a weak encoding algorithm. The format of the output made it very obvious it was encoded in binary format rather than cipher-text, because of the unique 0 and 1 pattern. This made the password for this level very easy to decode using a simple binary to plaintext online converter. Passwords should instead be stored using a salted password-hashing algorithm to protect data. This is because hashing is designed to be one-way, so the original password cannot simply be decoded.