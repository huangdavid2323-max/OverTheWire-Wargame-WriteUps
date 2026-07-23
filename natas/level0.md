# Natas Level 0
## Initial observations
![Level0](images/observation0.png)

## Unsuccessful Approach Documentation
None.

## Sucessful Approach Documentation
I began this wargame by reading over the instructions for how this game will be conducted where each stage is accessed via a URL link with a login page, where the username will be a concatenation of the game name along with the level I am trying to access, and the password will be available on the previous level’s stage. I realised that this is a web security game, and that it doesnt require a virtual environment or SSH and I logged into level 0 via the a URL link. On the page I wasn’t sure what to expect with no prior knowledge in these type of games but it was an empty page saying “You can find the password for the next level on this page.” in the middle of the screen. I was aware that this game will be about web security so I began taking a look at the web page using the inspect element feature. By digging into the HTML document, I was seeing if there were any signs of “password". I then viewed the page content and I was able to find a commented out text that contains the password for the next level.

## Security concept and reflection
This level focuses on the vulnerabilty of private information that may remain in the HTML document can be easily exploited as the construction of a web page is accessible to the public.