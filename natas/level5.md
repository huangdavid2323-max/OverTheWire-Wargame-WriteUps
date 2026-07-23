# Natas Level 5
## Initial observations
![Observation5](images/observation5.png)

## Methodology
This levels hint was that I wasn’t logged in. I wasn’t familiar with where to login exactly, so I went to research how a website checks if a user is logged in. I then came across three options:
- Local storage ->  Permanent storage where JWT Token is not required
- Session storage -> Stores JWT Token where cookies are automatically deleted when user closes the tab which deletes the cookies
- Cookie storage -> Data is stored in cache which is contained inside the website.

In my opinion, I ruled out local storage because I never downloaded anything from this level, session storage is only possible if I logged in, in the first place and from a recent experience of participating in an “Hack the Harbour” event, I began searching at the cookie storage first.

## Unsucessfuly Approach
None.

## Successful approach
I navigated to the Cookie tab and I found a cookie called “loggedIn”, the value was set initially to 0, so I edited the value to be 1 instead, and refreshed the page. Then the page showed the password to level 6.
![Level5Image1](images/Level5Image1.png)

## Security concept and reflection
The vulnerability in Natas5 is client-side authorization. The problem in this level's authorisation process is that the application trusts a value controlled by the user instead of securely verifying the user’s identity on the server. Cookies are stored in the browser and can easily be viewed or modified, so they should not contain an unprotected authorization decision. A secure application would use a random session identifier in the cookie and store the actual login status on the server or alternatively, the cookie is cryptogtaphically signed to maintain integrity such that data tampering is detected.