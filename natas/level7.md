# Natas Level 7
## Initial observations
![Observation7](images/observation7.png)

## Methodology/Unsuccessful Approach
This level had two links. A “home” page link and an “about” page link. I went to  both links and found that there was no extra information with these two pages compared to the original login page. I then began using the inspect element to see if there was any other hints provided for this level and there was a comment saying that level 8’s password is located at the following path “/etc/natas_webpass/natas8”, I then navigated directly to the path via “http://natas7.natas.labs.overthewire.org/etc/natas_webpass/natas8” and got a Server not found response.

## Successful approach
I went back to the inspect page and was confused why they put the “home” and “about” page, but i realised that between these two, they had the same path to access thoses pages following a `index.php?page=<page_name>` format, I then appended the commented out hint path where page_name is located, and I was then able to find the password for level 8.
![Level7Image1](images/Level7Image1.png)

## Security concept and reflection
This level focuses on the security concept of path traversal without proper authentication. This describes the Local File Inclusion (LFI) vulnerability where an attacker is able to manipulate user input to decide which files to display. This is not secure because the application is trusting the path supplied in the URL instead of limiting users to approved pages. A secure application should verify whether the user has authorisation to the path being supplied rather than approving all paths.