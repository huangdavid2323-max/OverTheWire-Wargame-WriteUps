# Krypton Level 0
## Provided Resources
![Level0](images/Level0Image1.png)

## Methodology
This was a basic introduction stage that involved decoding a ciphertext encoded with Base64. It was quite easy to solve given I decoded it using an online Base64 decoder and ssh into the Krypton environment with the password that was encoded in Base64.
## Cipher Explanation
Base64 is designed to be an encoding method to make binary data safe to transmit through systems that expect plain text, and are typically used in:
- Basic HTTP authentication headers
- Encoded values in URLs or cookies
- Images stored inside JSON

Base64 uses an alphabet consisted of 64 characters being {A-Za-z0-9+/} and '=' used as padding.

The way it processes data is as followed:
1. Converts each character into its 8-bit binary value.
2. Groups the binary data into blocks of 24 bits.
3. Splits each 24-bit block into four groups of 6 bits.
4. Each 6-bit value, ranging from 0–63, maps to one Base64 character.