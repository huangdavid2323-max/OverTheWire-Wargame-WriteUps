# Natas Level 10
## Initial observations
![Observation10](images/observation10.png)
**Source Code**
```
$key = "";

if(array_key_exists("needle", $_REQUEST)) {
    $key = $_REQUEST["needle"];
}

if($key != "") {
    if(preg_match('/[;|&]/',$key)) {
        print "Input contains an illegal character!";
    } else {
        passthru("grep -i $key dictionary.txt");
    }
}
```

## Unsuccessful Approach
This level was the exact same as the last level except, now they have a regex check that the $key does not contain any of the following characters “/[;|&]/“. At first I thought this preg_match() function may be susceptible to vulnerabilities but I went to research it and realise it will only show an error when an array is passed in, so I attempted to enclose the previous shell command I used to get the password inside an array as input `[ ‘; cat /etc/natas_webpass/natas11’ ]`, but it didnt bypass the check and still printed “Input contains an illegal character”.
![Level10Image1](images/level10Image1.png)

## Successful approach
I continued researching what other shell commands I can use to cat the content of the file in the path ‘etc/natas_webpass/natas11’, but I realised grep can still tell me the content of a file. grep takes in at least two arguments, where the first argument is the regex pattern, followed by the file name that the system checks the pattern against, but when more than two arguments are given, every argument after the second argument is treated as a file. From this knowledge if I pass in two arguments as input, and choose the input to be “.* etc/natas_webpass/natas11”, it will match any input, and check the regex pattern against the file located in etc/natas_webpass/natas11 and dictionary.txt, treating my second argument as a file so it can print out the password stored in the file. I executed the following command and I was able to get the password for the next level.

## Security concept and reflection
The security vulnerability of this level is operating system command injection, but with a weak sanitiser. This level attempts to solve the vulnerability present in level 9, however the weak sanitiser only stops an attacker from executing a second command, but here I was able to exploit the `grep` command's usage case to allow multiple file input. The lesson I think the level wants to teach is that blocking a few dangerous characters is not enough when user input is still inserted into a system command. The safer and more secure design approach would be to not turn user input into OS commands and instead search the dictionary using the programming language's implement the dictionary function.