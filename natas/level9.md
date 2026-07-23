# Natas Level 9
## Initial observations
![Observation9](images/observation9.png)
**Source Code**
```
$key = "";

if(array_key_exists("needle", $_REQUEST)) {
    $key = $_REQUEST["needle"];
}

if($key != "") {
    passthru("grep -i $key dictionary.txt");
}
```
## Unsuccessful Approach
This level was designed to be a dictionary searcher where upon input, the website will search words that contain the following word or letters in the input order. Initially i thought that the password may have been in dictionary.txt based off the source code but the file only contains words from the dictionary. I looked at other aspects of the code, especially needle and key variable but the only I noticed is that needle is the input of what users type into the input box and key is a variable initialised to store no letters. Prior to this, Ive taken a course that taught me shell commands, so initially the method which they use to find a particular word in the dictionary was easily brushed off when I saw it, but because the rest of the source code didnt really have much information other the existence of a dictionary.txt file, I was abit stuck on this exercise compared to the previous activities.

## Successful approach
I then realised that, if the source code executed the shell command directly, and the word doesnt wrap the user input into a string, I can actually inject any shell command of my choosing. I researched online a refresher on shell commands and realised that grep can be supplied with multiple files, therefore if i supply “.*”, it will also tell me all files in the current path. I was then testing different directory paths to find the one that contains level 10’s password, where i tested “natas10”, “password”, but I was stuck on it until I flipped back to previous stages on which file the password was located. Looking back at level 7 -> level 8, the password was stored in “/etc/natas_webpass/natas8”, I then copied this format by changing the name to natas10 rather than natas8, and used `; cat /etc/natas_webpass/natas10` to see if this was where the password was located and it successfully printed out the password for the next level.

## Security concept and reflection
Natas9 focuses on operating-system command injection vunerability where unsanitised user input was being converted directly to shell command. The source code reveals that `passthru("grep -i $key dictionary.txt");` allows user to control what is inputed into `$key`, making this vulnerable to shell characters such as '`;`' or '`|`', that allow the user to execute another command with web server permissions. The application should instead avoid passing user input into shell commands.