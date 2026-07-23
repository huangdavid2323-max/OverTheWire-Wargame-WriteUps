# Natas Level 6
## Initial observations
![Observation6](images/observation6.png)
**Source Code**
```
include "includes/secret.inc";

    if(array_key_exists("submit", $_POST)) {
        if($secret == $_POST['secret']) {
        print "Access granted. The password for natas7 is <censored>";
    } else {
        print "Wrong secret";
    }
    }
```
## Unsucessful Approach
This level begun by showing me a input text box to submit the “Input Secret” and there was also a link to view the source code to the code associated with how the input secret is verified to be the correct input, where incorrect inputs do not give lvl 7’s password and vice versa. I feel like the reason it is showing me the source code is for me to do something related to SQL injection? I’ve only known what an SQL injection is but dont know how to execute it in practice so I decided to research into it. After some more research, I realised the source code is not susceptible to SQL injections because it doesnt make an SQL query (E.g. `SELECT`, `INSERT`, `UPDATE`), therefore the payload i enter will just be plaintext.

## Successful approach
I started looking at other aspects of the source code and I realised I missed the biggest hint. at the beginning of the source code, it references a include statement `include "includes/secret.inc”;`. Since the source code has no other variables of how the secret is stored, it likely references the secret token from the secret.inc file, located inside the folder “includes”. I navigated to the directory and found that it did store the secret token. I copy and pasted the secret into the input box and got the password for level 7.
![Level6Image1](images/Level6Image1.png)

## Security concept and reflection
Natas6 main security concept is information disclosure where the source code revealed publically-accessible files that stored the secret keys. The application incorrectly relied on the file being “hidden” because it wasn't linked on the webpage, however a secure design would store secrets outside the public web directory, restrict file access and avoid exposing secrets through client-viewable source code.