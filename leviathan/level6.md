# Leviathan Level 6
## Initial observations
![Observation](images/observation6.png)

## Unsuccessful Approach Documentation
None.

## Successful Approach
This level contained an executable file `leviathan6` and I just ran the program first to see what type of program this was. It then prompted a usage error saying it required a command line argument with a four digit number as the passcode. I used ltrace and a random generic four digit passcode to see if I can see the implementation logic of the program but it just converts my input from ascii string to integer and outputs that I was wrong. This prevented me from simply just seeing if they do a string comparison with a hardcoded string.

![LtraceOutput](images/level6Image1.png)

I then used gdb to view the assembly code and translated it to C code that is more readable to me.

![AssemblySnippet](images/level6Image2.png)

After translating the specific snippet of line 20, I realised that the program hardcodes the password into that line to be the integer equivalent of 0x1bd3. I used a hexadecimal to integer translator and translated the hardcoded section to the four digit code 7123. I executed the program and provided the following code and I gained access to the shell terminal as leviathan7 user, which allowed me to simply print out the content stored in “/etc/leviathan_pass/leviathan7”.

## Security concept and reflection
This level's security concept focuses on hardcoded credentials and a weak keyspace. My approach of using `gdb` to view the source code allowed me to directly check for hardcoded passcodes but the other vulnerability of this level was that a four digit number pin code only has a 10,000 possible combinations. The other computationally feasible approach was to create a script that executes every 10,000 combination to find the correct password, making this system susceptible to a brute-force atack as well. A secure design should avoid hard-coded passwords stored in plain sourcecode, and instead be stored in cryptographic hashes. This system should also use a larger keyspace rather than a four digit integer pincode to make it computationally unfeasible to brute-force the password.
