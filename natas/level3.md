# Natas Level 3
## Initial observations
![Observation3](images/observation3.png)
## Unsuccessful Approaches
This level had no other easy observation in the content page when I used the inspect element so I looked from cookies to network layer and found nothing. In the network layer i saw this directory that apended css to the url link of the home page and so i search it up and got nothing, i got a “Not Found” status 404 message

## Successful approach
I kept looking back at the contents page where i realised these past 3 levels that usually thats the biggest hint for this Natas game but i couldn’t make sense of anything in it at all, the only odd thing I found about it was that it said “Not even Google will find it this time...”. I searched what this meant and it pointed me to look at the robots.txt page. After doing research on what this file is for during web development, I realised that this is a publicly accessible file for Google where they use web robots to find pages and index the internet and this file is public. The purpose of robots.txt file is to tell Google which files can and cannot be indexed, and I realised the hint is trying to tell us that if Google cannot find this file where the password may be stored, it must be in the robots.txt file.

I then indexed the robots.txt file from the natas level 3 and i message saying “Disallow: /s3cr3t/“, I was very confused when I first saw this page because I expected the challenge of this stage was knowing there was a file called robots.txt and that by accessing this file, I will just find the password to access level 4 natas.
![Level3Image1](images/level3Image1.png)

Instead i was just confused so I looked at the HTML document for any commented out passwords but there was nothing of that. The value of “Disallow” key reminded me of a directory path and I realised that maybe it was trying to say this is a disallowed file index that may lead to finding the password, and after attempting that I realised I was correct and I found the users.txt file which contained the next level's password.

## Security concept and reflection
This challenge reflects that private urls that should not be accessed publically should be protected by password and logins such as the login page for each Natas level or potentially IP whitelisting can be an alternative as well to protect private information from being accessible to everybody.