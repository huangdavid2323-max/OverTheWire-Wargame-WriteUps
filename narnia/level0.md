# Narnia Level 0
## Initial observations
Prior to this wargame, I did some pre-reading on what type of wargame this involves and the type of exploitations methods this game specialises in and I realised it focuses on buffer overflow expoits. Specifically I need to understand the structure of the stack to then manipulate hard coded values in the source code.

![SourceCode](images/observation0.png)

## Unsuccessful Approach Documentation
I began by navigating to /narnia/ folder and looking at the source code of narnia0. This level required me to correct a hard-coded variable’s value from “0x41414141” to “0xdeadbeef”. I then researched how buffer overflow attacks work and its relation with this source code specifically but the key points I’ve noticed is that the string buffer size is 20 bytes, however, the scanf() call is able to receive 24 bytes string, which signifies I’d likely overflow the buffer with 20 bytes, before manipulating the last 4 bytes to somehow make the variable equivalent to the hexadecimal format “0xdeadbeef”. I then attempted this by directly appending “deadbeef” at the end of the buffer padding.

![IncorrectFormat](images/level0Image1.png)

The val is now just “dead” but reversed. This implies that the system uses little endian format, such that I need to give “deadbeef” in reverse. I also realised that deadbeef is 8 bytes when supply each character individually, rather than 4 bytes. This was when I realised I had a huge misunderstanding realising the required value was in hexadecimal format, meaning I'd have to somehow give my input as hexadecimal format.

## Sucessful Approach Documentation
I searched online how to do this and I realised I can just use `echo` to format my input as hexadecimal format using `/x<letters>` and pipe it into the program.

![CorrectFormat](images/level0Image2.png)

I successfuly modified val variable to 0xdeadbeef but I was still not given a new shell terminal like the source code suggested and “WAY OFF!!!!” wasn’t outputed this time. I inspected the source code again and I knew for sure, that I was going into the correct if-statement chain because “WAY OFF!!!!” wasn’t printed so I had to conclude that `system(“bin/sh”)` was executing correctly but It wasn’t left open and just instantly closes. I then searched methods to keep the shell terminal open and there was a method involve leaving a `cat` command without any arguments, causing it to read from stdin and also gain shell access. Performing this `cat` method and wrapping the echo around parenthesis will chain the `cat` command and I tested if this would work.

![CorrectResult](images/level0Image3.png)

I was then given a new shell terminal and I checked that I gained access to the shell as narnia1 to just print out the next stage’s password located in the path "/etc/narnia_pass/narnia1".

## Security concept and reflection
Narnia0 demonstrates the security concept of stack buffer overflow. This is because the program is storing user input in a buffer but allows more data to be written than the buffer's capacity. These extra bytes that "overflow" from the buffer will then overwrite another variable that is next to the buffer within the stack, thus allowing an attacker to overwrite a hardcoded variable without directly having access to it. A secure design should instead use length-checked functions and validate input size to mitigate a buffer overflow attack.
