# Krypton Level 1
## Provided Resources
![Level1](images/Level1Image1.png)

## Methodology
I was abit confused on the SSH environment because it was a bit difficult for me to navigate to the file where the ciphertext is located for this level because when I tried listing all the files and directories from the current path using “ls” but there was nothing that showed up. I looked online to why there was nothing and I realised it was just because I was at the root directory, and I needed to navigate to “/krypton/krypton1” to locate the ciphertext. The ciphertext for this stage is “YRIRY GJB CNFFJBEQ EBGGRA”. The level explained that is a rotation cipher, or in other words a caeser cipher, therefore I went online to a ROT decoder and trial-and-errored keys from 0-26 for the alphabet. After this, the only one that matched valid words and a grammatically correct sentence was key shift 13.

## Cipher Explanation
A rotation cipher is a simple encryption method that shifts letters in the alphabet by a fixed number of positions.
This is a classical cipher that was very effective for the time, however in comparison with modern ciphers, this cipher is very easy to break because there are only 25 possible shifts since the alphabet consists of only 26 letters. Because of the limited possibilities of key shifts, an attacker can very easily brute force and systematically try every 25 options to find the secret key shift value and decrypt the cipher.