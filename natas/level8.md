# Natas Level 8

## Initial observations
![Observation8](images/observation8.png)
**Source Code**
```
$encodedSecret = "3d3d516343746d4d6d6c315669563362";

function encodeSecret($secret) {
    return bin2hex(strrev(base64_encode($secret)));
}

if(array_key_exists("submit", $_POST)) {
    if(encodeSecret($_POST['secret']) == $encodedSecret) {
    print "Access granted. The password for natas9 is <censored>";
    } else {
    print "Wrong secret";
    }
}
```
## Methodology
This level had a similar format to level 6 -> level 7 because of the input textbox. I viewed the source code where it was also similar to the previous stage as well, except it now shows us an encoding algorithm to how a secret is encoded. I then attempted to reverse the algorithm, where the algorithm would encode a secret by doing the following in order:
1. Encode secret using Base64
2. Reverse the string of the encoded secret
3. Convert binary format to hexadecimal format

## Unsuccessful Approach
Since they gave us the encoded secret in plaintext “3d3d516343746d4d6d6c315669563362”, it should have been trivially easy to decode this and get the original secret with the knowledge of the encoding algorithm, where it involves reversing the steps starting from the last step and working backwards to the first step. I was still unable to decode because I had a very flawed misconception, I initially thought that the first step was to turn the hexadecimal format into binary based on the function name `bin2hex()`, where the reverse wouldve been `hex2bin()`, except I later realised this was incorrect when I typed the final result into the input box.

## Successful approach
The correct first step shoudlve been converting hexadecimal format to plaintext instead and I was only able to realise this after I inputed the final result of my initial methodology. I then followed the followed step to decode the secret:

1. Convert hexadecimal format to plaintext
2. Reverse the string
3. Decode using Base64

I then typed the result into the input box and received the password to the next level.
## Security concept and reflection
The security vulnerability in this level is its reliance on a reversible encoding algorithm combined with source code disclosure. The source code revealed the encoding algorithm of the secret key, allowing the user to simply reverse it easily, however this is also just security through obscurity. A secure system should not depend on hiding the encoding algorithm but also make it computationally unfeasible to reverse, such as using one-way password hashing algorithms. 